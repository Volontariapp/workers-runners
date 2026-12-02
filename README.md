# workers-runners

BullMQ workers of Volontariapp: each runner consumes the job queues of one domain and executes the background jobs that the services wrote to their `jobs_outbox` table.

## Overview

- Jobs travel from a service's `jobs_outbox` table to a Redis queue through [outbox-runners](https://github.com/Volontariapp/outbox-runners), then a worker here executes them.
- One runner per domain, each built as a NestJS standalone application context (`NestFactory.createApplicationContext`, no HTTP framework) with `@nestjs/bullmq`.
- Workers extend `BaseWorker` from [`@volontariapp/workers`](https://github.com/Volontariapp/npm-packages/tree/main/packages/workers), which dispatches each job to the handler registered for its job type and records its progress in the `job_audit` table of the domain database.
- Fallback queues (`fallback-*-queue`) receive the jobs written by the `withFallback` method of the `ms-*` gRPC controllers when a synchronous call cannot complete.
- Each runner starts the `DiagnosticServer` of `@volontariapp/workers`: `GET /health` reports PostgreSQL and Redis status.

## Runners

| Runner | Port | Queues | Job types handled |
| :--- | :---: | :--- | :--- |
| `worker-user` | 4102 | `user-queue`, `fallback-user-queue` | `user.send_welcome_email`, `user.reset_password`; user fallback jobs (sign-up, update and delete user, badges, impact score, followers and follows, post likers, event participants) |
| `worker-event` | 4103 | `event-queue`, `fallback-event-queue` | `events.publish_event`; event fallback jobs (create, update, delete event, change state, manage requirements, create, update, delete tag, user event lists) |
| `worker-post` | 4104 | `post-queue` | `post.publish_post` |
| `worker-social` | 4105 | `social-queue` | `social.follow_user`, `social.edge_apply` |
| `worker-storage` | 4106 | `storage-queue` | `storage.scan_file`, `storage.cleanup_files` |
| `worker-ranking` | 4107 | `ranking-queue`, `ranking-feed-queue`, `fallback-ranking-queue` | `ranking.compute_user_ranking`, `ranking.compute_user_feed`, `ranking.fanout` |

Queue names and job types are defined in [`@volontariapp/messaging`](https://github.com/Volontariapp/npm-packages/tree/main/packages/messaging) (`UserQueue`, `EventsQueue`, `PostQueue`, `SocialQueue`, `StorageQueue`, `RankingQueue`, `JobMessagingType`). Ports are the defaults of each `config/default.config.json`.

### What each runner does

- **worker-user**: the welcome email, reset password and user fallback handlers are placeholders for now: they log the job and return without side effects.
- **worker-event**: the write fallbacks (create, update, delete event, change state, manage requirements, tags) replay the command through `EventService` of `@volontariapp/domain-event`. `events.publish_event` and the read fallbacks (user created, participated and wished events) only log.
- **worker-post**: `post.publish_post` only logs for now.
- **worker-social**: `social.edge_apply` applies the desired state of a social relation (`social_edge` table) to Neo4j, then writes the domain event to `event_queue`. Errors are rethrown so that BullMQ retries the job. `social.follow_user` only logs. Concurrency and rate limit come from `social.*` in the configuration.
- **worker-storage**: `storage.scan_file` runs the storage pipeline (scan through the configured scanner, then S3 buckets) on a file in `SCANNING` state. `storage.cleanup_files` purges up to 10 batches of files per job from the quarantine and public buckets.
- **worker-ranking**: computes the per-user event list (`ranking.compute_user_ranking`) and post feed (`ranking.compute_user_feed`), and turns a platform event into one compute request per affected user (`ranking.fanout`). It reads candidates over gRPC from ms-event, ms-post and ms-social with an internal token, and writes the results to the `ms_ranking` database. `ranking-queue` and `ranking-feed-queue` carry background computations; `fallback-ranking-queue` carries the on-demand ones, where a user is waiting for a screen.

### Jev semantic scorer (worker-ranking)

The event list score blends a structural score (distance, tags, friends, popularity...) with an optional semantic score from Jev, a model of TypeSafe AI, called over HTTP.

- The scorer is selected at startup in `src/app.module.ts` (`RANKING_SCORER`): `JevRankingScorer` when `RANKING_JEV_ENABLED` is `true` and `TYPESAFE_API_KEY` is set, `NoopRankingScorer` from `@volontariapp/domain-ranking` otherwise.
- `src/scoring/event-scoring.service.ts` sends the best `RANKING_JEV_CANDIDATES` candidates by structural score to the scorer. The others keep their structural score and are capped below the lowest evaluated one. The post feed does not use Jev.
- `src/scoring/adapters/jev-ranking-scorer.ts` posts to `JEV_URL` (default `https://api.typesafe.ai/v1/systemone`) with `Authorization: Bearer <TYPESAFE_API_KEY>`. The request body (built in `jev-payload.sanitizer.ts`) holds the taste shares and the name, type, tags and summary of past and candidate events, truncated; each candidate is one `noul` question whose answer is a probability between 0 and 1.
- Failure handling:
  - 429 and 529: up to 2 retries with backoff;
  - 422: the batch is split in two, recursively, to drop only the invalid question;
  - 401, other HTTP errors and exhausted retries: structural fallback;
  - a circuit breaker (`src/scoring/adapters/circuit-breaker.ts`) opens after `JEV_CIRCUIT_BREAKER_THRESHOLD` consecutive failures and tries again after `JEV_CIRCUIT_BREAKER_COOLDOWN_MS`.
- Any scorer error yields a structural-only list (`source: STRUCTURAL_ONLY`): ranking never blocks on Jev.

## Getting started

### Prerequisites

- Node.js 24 (the Docker images use `node:24-alpine`)
- Yarn 4 (`corepack enable`)
- PostgreSQL, Redis and, for `worker-social`, Neo4j, provided locally by the `ci-tools` docker-compose stack (the `ci-tools` folder is a Git submodule)

### Command center

There is no root `package.json`: each runner is its own Yarn project. The interactive `command.sh` script runs a command in every `worker-*` folder. It takes no arguments: pick an option from the menu.

```bash
git submodule update --init
./command.sh
```

| Option | Action |
| :---: | :--- |
| 1 | `yarn install` in every runner |
| 2 | `yarn build` in every runner |
| 3 | `yarn lint` in every runner |
| 4 | `yarn test` in every runner |
| 5 | Remove `node_modules`, `dist`, `.yarn/cache` and `yarn.lock` |
| 6 | Bump the internal `@volontariapp/*` dependencies |
| 7 | Add or update a package in every runner |
| 8 | Run every runner locally (`yarn start:local`, through `concurrently`) |
| 9 | Update the `ci-tools` submodule |
| 10 | Safe rebase (stash, rebase, pop) |

### One runner

```bash
cd worker-ranking
yarn install
yarn start:local   # NODE_ENV=local, runs src/index.ts with tsx
yarn build && yarn start
yarn test
yarn lint
```

`worker-event` also has `test:unit`, `test:integration` and `test:e2e`; `worker-social` and `worker-storage` have `test:unit`.

## Configuration

Configuration is loaded by `@volontariapp/config` from `config/<NODE_ENV>.config.json`, then overridden by the environment variables mapped in each runner's `config/custom-env-vars.json`. The schema is `src/config/custom-config.ts`.

### Common

| Variable | Description |
| :--- | :--- |
| `PORT` | Port of the diagnostic server |
| `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME` | PostgreSQL database of the domain |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `REDIS_DB_INDEX` | Redis that holds the BullMQ queues |

### Per runner

| Runner | Variables |
| :--- | :--- |
| `worker-user` | `AUTH_ACCESS_TOKEN_PUBLIC_KEY_PATH`, `AUTH_REFRESH_TOKEN_PUBLIC_KEY_PATH`, `AUTH_INTERNAL_PRIVATE_KEY_PATH`, `AUTH_INTERNAL_EXPIRES_IN`, `EMAIL_ENCRYPTION_SECRET` |
| `worker-post` | `AUTH_INTERNAL_PRIVATE_KEY_PATH`, `AUTH_INTERNAL_EXPIRES_IN` |
| `worker-social` | `AUTH_INTERNAL_PRIVATE_KEY_PATH`, `AUTH_INTERNAL_EXPIRES_IN`, `BOLT`, `NEO4J_HOST`, `NEO4J_PORT`, `NEO4J_USERNAME`, `NEO4J_PASSWORD`, `NEO4J_DATABASE`, `SOCIAL_WORKER_CONCURRENCY`, `SOCIAL_WORKER_LIMITER_MAX`, `SOCIAL_WORKER_LIMITER_DURATION_MS` |
| `worker-storage` | `S3_ENDPOINT`, `S3_PUBLIC_ENDPOINT`, `S3_REGION`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_PUBLIC_BUCKET`, `S3_PRIVATE_BUCKET`, `S3_PUBLIC_BASE_URL`, `S3_PRESIGNED_URL_TTL`, `SCANNER_HOST`, `SCANNER_PORT`, `SCANNER_TIMEOUT_MS` |
| `worker-event` | Common variables only |
| `worker-ranking` | See below |

### worker-ranking

| Variable | Config key | Default | Description |
| :--- | :--- | :--- | :--- |
| `MS_SOCIAL_URL`, `MS_EVENT_URL`, `MS_POST_URL` | `microServices.*` | `localhost:5004`, `localhost:5003`, `localhost:5002` | gRPC addresses |
| `INTERNAL_PRIVATE_KEY_PATH` | `auth.internalPrivateKeyPath` | `certs/internal.key` | Key that signs the internal token |
| `RANKING_LIST_SIZE` | `ranking.listSize` | 100 | Rows kept per user in the event list |
| `RANKING_CANDIDATE_LIMIT` | `ranking.candidateLimit` | 150 | Candidates read from ms-event |
| `RANKING_HISTORY_SIZE` | `ranking.historySize` | 20 | History events used for the taste summary |
| `RANKING_EXCLUDE_LIMIT` | `ranking.excludeLimit` | 500 | Maximum exclusion ids read |
| `RANKING_PASS_COOLDOWN_DAYS` | `ranking.passCooldownDays` | 30 | |
| `RANKING_ACTIVE_DAYS` | `ranking.activeDays` | 30 | Window of active users for a fan-out |
| `RANKING_MAX_FANOUT` | `ranking.maxFanout` | 1000 | Cap of an `EVENT_CREATED` fan-out |
| `RANKING_BUZZ_WINDOW_DAYS` | `ranking.buzzWindowDays` | 14 | |
| `RANKING_REQUEST_TTL_SECONDS` | `ranking.requestTtlSeconds` | 120 | |
| `RANKING_DEBOUNCE_SECONDS` | `ranking.debounceSeconds` | 30 | Delay of background requests, so that they coalesce |
| `RANKING_WORKER_CONCURRENCY` | `ranking.workerConcurrency` | 5 | BullMQ concurrency of each ranking worker |
| `RANKING_LOCATION_KEY` | `ranking.locationKey` | none (required) | 32-byte key that decrypts user locations (sealed secret) |
| `RANKING_FEED_LIST_SIZE` | `ranking.feedListSize` | 100 | Rows kept per user in the post feed |
| `RANKING_FEED_AUTHORS` | `ranking.feedAuthors` | 200 | Maximum candidate authors (signals, then follows) |
| `RANKING_FEED_MAX_AGE_DAYS` | `ranking.feedMaxAgeDays` | 60 | Maximum age of a post not linked to an event |
| `RANKING_FEED_EVENT_POST_MAX_AGE_DAYS` | `ranking.feedEventPostMaxAgeDays` | 30 | Maximum age of a post linked to one of the user's events |
| `RANKING_FEED_MAX_FANOUT` | `ranking.feedMaxFanout` | 200 | Cap of a `POST_CREATED` fan-out |
| `RANKING_FEED_MIN_ITEMS` | `ranking.feedMinItems` | 100 | Personal posts required before the global complement |
| `RANKING_FEED_LIKES_LIMIT` | `ranking.feedLikesLimit` | 200 | Graph likes reconciled per computation |
| `RANKING_FEED_GLOBAL_ENABLED` | `ranking.feedGlobalEnabled` | `true` | Global complement after the personal posts |
| `RANKING_JEV_ENABLED` | `ranking.jevEnabled` | `true` | Enables the Jev semantic scorer |
| `TYPESAFE_API_KEY` | `ranking.jevApiKey` | none (optional) | Jev API key; without it the ranking is structural only |
| `JEV_URL` | `ranking.jevBaseUrl` | `https://api.typesafe.ai/v1/systemone` | Jev endpoint |
| `JEV_TIMEOUT_MS` | `ranking.jevTimeoutMs` | 10000 | Timeout of one Jev call |
| `JEV_MODEL` | `ranking.jevModel` | `jev-latest` | Jev model name |
| `RANKING_JEV_CANDIDATES` | `ranking.jevCandidatesLimit` | 30 | Maximum candidates sent to Jev |
| `JEV_CIRCUIT_BREAKER_THRESHOLD` | `ranking.jevCircuitBreakerThreshold` | 3 | Consecutive failures before the circuit opens |
| `JEV_CIRCUIT_BREAKER_COOLDOWN_MS` | `ranking.jevCircuitBreakerCooldownMs` | 60000 | Open time before a half-open trial |

Boolean flags accept only `true` or the string `"true"` (`src/config/helpers/boolean-flag.helpers.ts`), so `"false"` really disables them.

## Project structure

```text
workers-runners/
├── worker-<domain>/
│   ├── config/              # <env>.config.json and custom-env-vars.json
│   ├── src/
│   │   ├── index.ts         # standalone context and diagnostic server
│   │   ├── app.module.ts    # BullMQ queues, domain providers, workers
│   │   ├── tracing.ts
│   │   ├── config/
│   │   ├── providers/       # database and Redis
│   │   └── workers/         # *.worker.ts and handlers/ (worker-user keeps handlers in src/handlers)
│   └── Dockerfile
├── command.sh
├── ci-tools/                # submodule
└── ARCHITECTURE.md
```

`worker-ranking` adds `src/clients` (gRPC clients), `src/domain` (job writer, repositories) and `src/scoring` (candidate collection, scoring, Jev adapter).

## CI/CD

The workflow `.github/workflows/ci.yml` calls the shared `runner-pipeline.yml` of [ci-tools](https://github.com/Volontariapp/ci-tools) for the changed runners:

- lint, build, integration tests when a runner defines `test:integration`, and package version validation;
- on `main`, a Docker image per changed runner pushed to `ghcr.io/volontariapp/<runner>`, then an update of the [deploy](https://github.com/Volontariapp/deploy) repository, which ArgoCD syncs to the cluster;
- on pull requests labelled `docker-and-e2e`, branch images and the end-to-end suite.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the design notes (in French).

## Related repositories

- [npm-packages](https://github.com/Volontariapp/npm-packages): `@volontariapp/workers`, `@volontariapp/messaging`, `@volontariapp/domain-*`
- [outbox-runners](https://github.com/Volontariapp/outbox-runners): pushes the jobs to the queues
- [post-processors-runner](https://github.com/Volontariapp/post-processors-runner): writes ranking and fan-out jobs, consumes the job status events
- [ms-ranking](https://github.com/Volontariapp/ms-ranking), [ms-event](https://github.com/Volontariapp/ms-event), [ms-post](https://github.com/Volontariapp/ms-post), [ms-social](https://github.com/Volontariapp/ms-social), [ms-storage](https://github.com/Volontariapp/ms-storage), [ms-user](https://github.com/Volontariapp/ms-user)
- [ci-tools](https://github.com/Volontariapp/ci-tools), [deploy](https://github.com/Volontariapp/deploy)
- Organization: https://github.com/Volontariapp
