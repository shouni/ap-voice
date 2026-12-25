# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

**AP Voice** is a Go service (Cloud Run + Cloud Tasks) that turns a document (web article or GCS
object) into a narrated WAV: Gemini writes a structured script (JSON: a title plus
speaker/style/text per line), and a VOICEVOX engine speaks it.

**Those two halves are separate jobs.** `generate` stops at the script so that the operator can fix
a line before `synthesize` spends minutes on audio. `generate_and_synthesize` runs both.

One image, deployed as two Cloud Run services (`ap-voice` public / `ap-voice-worker` private)
selected by `SERVER_ROLE`.

**Where things are written down.** This file says what a rule is and what breaks without it. The
reasons, rejected alternatives and past failures are in [docs/design.md](docs/design.md), under the
same headings: **read the matching section before changing a rule.** Measurements behind a constant
are in the comment on that constant. `README.md` has the environment variables, the routes and the
sequence diagram.

## Commands

```bash
go build ./...
go vet ./...
gofmt -l .                                          # CI fails on any output
go test ./...
go test ./internal/pipeline/ -run TestName -v       # a single test
go run .                                            # start the server (SERVER_ROLE required)
```

There is no Makefile. CI calls the shared `shouni/workflows` Go CI (tests with `-race` and
`-shuffle=on`, `golangci-lint`, `govulncheck`, fuzz). `cloudbuild.yaml` deploys the image to **both**
services. The image is `scratch`: prompts, `speakers.json` and the kagome dictionary are compiled in.

## Architecture

```
main.go         logger setup -> config.LoadConfig -> ValidateEssentialConfig -> server.Run
  -> internal/server    chi router + graceful shutdown; routes are registered per role
       -> .../handlers        web face: form, history, detail, regenerate, delete, audio, api
  -> internal/builder   wires everything together (DI root, no business logic)
       -> internal/app        Container: Config, RemoteIO, HTTPClient, Notifier, Pipeline, Speakers
       -> internal/pipeline   orchestrates resolve script -> publish -> notify
            ScriptStep (Gemini) and PublishStep (synthesis + upload)
                 -> internal/adapters   wrappers over external libraries (Gemini, VOICEVOX, Slack, prompts)
       -> internal/repository  reads back what was written (history list, stored script, delete)
       -> internal/domain      ports, models (Request, Script, ScriptLine) and StorageLayout
assets/         embedded prompts, speakers.json, HTML templates and static files (go:embed)
```

## Environment variables

Only the ones carrying a rule that is easy to break by editing.

- `SERVER_ROLE` (`web` / `worker` / `both`) is required. Never default it: unset read as `both` would
  put the worker routes on the public service.
- `GEMINI_MODELS` is required and the first entry is the default. **No model name in the code**, not
  even as a fallback; it would go out of date unnoticed.
- `GCP_PROJECT_ID`: Gemini is called through Vertex AI only. There is no `GEMINI_API_KEY` path.
- `GCP_LOCATION_ID` is the **Cloud Tasks queue region**, not the Vertex endpoint, which is pinned to
  `global` (`adapters.defaultVertexLocationID`).
- `SESSION_FIRESTORE_DATABASE` must name a different database from the job-status one. Sessions are
  stored server-side, so there are no session keys, and the database needs a TTL policy on `expiresAt`.
- The queue and OAuth settings are required for `web`/`both`; `TASK_AUDIENCE_URL` and
  `ALLOWED_TASK_SERVICE_ACCOUNTS` for `worker`/`both`. The allowlist holds the *caller's* (web) SA.
- `VOICEVOX_*` tuning: read the measurements on `VoicevoxConfig` first. The deployment sets none of
  them; they exist to reverse a change quickly.
- `PIPELINE_TIMEOUT` < `TASK_DISPATCH_DEADLINE` <= the Cloud Run timeout, with no defaults in the
  code. The wrong order kills the process mid-job: the record stays `running` and nobody is notified.

Per-run values (command, input, mode, model) are a `domain.Request`, never environment variables.

## Layers and wiring

- `internal/domain` holds ports and models and constructs nothing. It may borrow vocabulary types
  (`jobstatus.Status`), never clients. A new integration is a new adapter + port.
- `internal/builder` is the only place that constructs adapters. Add every opened resource to its
  closers, so a partial failure cleans up.
- Only the worker builds the pipeline: `voicevox.New` calls the engine at construction, which would
  make every web cold start wait for it.
- A role's missing handlers are nil and `registerRoutes` skips them. `AppHandlers.Validate` rejects
  half-built pairs (`TaskAuth`/`Worker`, `Auth`/`Web`). A new role does not touch the router.

## Job state

- State lives in Firestore (`gcp-kit/jobstatus`), outside the job's GCS prefix, so
  `Repository.Delete` removes the record explicitly.
- **Write `queued` before enqueueing.** The worker starts within milliseconds, and the reverse order
  overwrites a live record. It is also what lets a deliberate re-run pass the guard.
- **A job that already reads `succeeded` is not run again** (Cloud Tasks delivers at least once).
- **Give `Recorder` the bare `*jobstatus.Store`, never a wrapper.** A wrapper hides `Store.Modify` and
  silently loses the transaction; nothing fails to compile or test.
- A value a later write cannot re-derive (`mode`, `input_uri`, `ai_model`, artifact URIs) is carried
  in `JobStatus.CarryFrom` and nowhere else.
- The history list reads no artifacts, only records. The `?state=` filter needs a composite index
  (`state` asc + `queued_at` desc) that the deployment owns.

## Running a job

- `Runner.lifecycle` (`worker.Lifecycle`) is the only orchestration point. Never recover, detach a
  context or time out by hand. The kit records and notifies on an un-cancelled context.
- Keep the error chain intact (`%w`): `SlackAdapter` recognises a timeout by
  `errors.Is(err, context.DeadlineExceeded)`.
- `DefaultPlanner.Plan` is the one mapping from `Command` to steps. An empty command is an error, not
  `generate`.
- `generate` writes no audio and returns no signed URL: signing does not check that the object exists.
- **The script never travels in the task payload** (1 MB limit). Every path saves it first and
  enqueues the job ID alone.
- `PublishStep` writes the script before the audio, so a synthesis timeout loses nothing.
- `domain.StorageLayout` owns every object name and `ScriptURIFor` is the only script-path rule.
- `domain.Request` is the task payload; its `json` tags are a wire contract.
- A signed URL is a bonus: failing to get one is logged, not returned.

## Routes and authentication

- Routes follow the public-docs URL convention: `/jobs/{jobID}` is the one primary resource, with no
  `/api/` prefix. One handler per route picks the representation from `Accept` and the body format
  from `Content-Type`; do not split a handler for browsers and machines.
- The web role enqueues and reads. It never waits for synthesis.
- The authenticated group needs both `Middleware` and `CSRFContextMiddleware`, and every
  `method="post"` form needs the `csrf_token` field. Without either, every POST is rejected.
- Both script-saving paths go through `validateScript`: an impossible speaker/style pair is not
  caught later.
- `/modes` lists front matter only; `/modes/{mode}` assembles the prompt with the worker's builder.

## Screens

- The detail page must open, and offer delete, for a job with no script; otherwise failed jobs are
  stranded in the list. A job with no objects at all must stay deletable too.
- `ErrJobNotFound` means neither objects nor a record. `ErrScriptNotFound` is a missing script, not an
  unreadable one.
- `HasAudio` asks storage while the list trusts the record. The difference is deliberate.
- Saving and synthesizing are one button on the page; `PUT /jobs/{jobID}/script` saves alone.
- A page's scripts are declared in `handlers.pageScripts`, not in the template.
- Templates are evaluated only at request time. Add a new screen to `templates_test.go`, with the real
  view struct rather than a `map`.

## Prompts and the script

- **`assets/prompts/<mode>.md` adds a mode with no code change; no mode name appears in Go code.** The
  filename is the mode key stored in jobs and used by callers, so do not rename it. The front matter
  (`order`, `label`, `direction`, `use_when`, `input`) drives the form.
- Files beginning with `_` are partials. `_writing` is about what the engine can speak, `_clarity`
  about what a listener can follow. `story_reading` and `comedy_manzai` leave `_clarity` out on purpose.
- Opening a term means its name plus an explanation, never a generic substitute; shortening means
  fewer topics, not less detail. Loosening either made scripts lose their technical terms.
- `_writing` pins `style` to `"ノーマル"` for every mode and compensates with wording. Change the two
  together.
- If `ScriptLine` changes, change `internal/pipeline/schema.go` with it. Do not add a per-line
  `direction` field; nothing reads it.
- `assets/speakers.json` is the engine's `/speakers` response saved verbatim (refresh command in
  `assets/assets.go`). Its style IDs are never used.

## What the dependencies do that their names do not say

- `go-voicevox` ships no speaker list, and an impossible speaker/style pair falls back to that
  speaker's default instead of failing.
- `go-http-kit`: `builder` passes `WithSkipNetworkValidation(true)`, which **disables the SSRF guard
  for the whole client**, shared by the VOICEVOX calls and the Slack webhook. `HTTP_TIMEOUT` caps one
  round trip; retries happen inside `VOICEVOX_SEGMENT_TIMEOUT`.
- `go-utils/jobid`: never sort job IDs lexically; use `jobid.SortKey`.
- `go-notify` assembles the message; `adapters/slack.go` only decides *what* to say.
- `gcp-kit` holds what is specific to Google Cloud (`worker`, `auth`, `tasks`, `cloudlog`,
  `cloudrun`); `go-serve-kit` holds HTTP (`serverrole`, `respond`, `secureheaders`).

## Conventions

- Comments, errors, logs and test names are English. Error strings are lowercase without trailing
  punctuation; sentinels carry a package prefix (`domain: unknown command`).
- **Japanese stays** in what a user reads (templates, JS UI strings, handler messages including the
  validation errors that reach a 400, Slack text), in everything sent to Gemini (prompts, the
  `Description`s in `schema.go`) and in narration data. Leave test fixtures and strings compared at
  run time as they are.
- `README.md` and `README.ja.md` change together.
- Do not add a path that only tests call: `deadcode` reports it as live.
