# Repository guidance

## Purpose

Connectivity Police is a Python service intended for Vercel. It records
device heartbeats and notifies the service owner when a device misses its
configured deadline.

## Development expectations

- Follow the requirements in [specifications/python.md](specifications/python.md).
- Keep changes narrowly scoped and document meaningful design decisions.
- Prefer explicit configuration, typed interfaces, and clear error handling.
- Do not commit credentials, tokens, generated deployment files, or production
  data.
- Update `TODO.md` when a design decision or implementation milestone changes.
- Confirm Vercel's current Python runtime and serverless execution limits before
  committing to an architecture.

## Design-phase questions

The following questions must be answered before implementation is considered
complete:

- What device identity and authentication mechanism should heartbeat requests
  use?
- What heartbeat interval and missed-heartbeat threshold should be supported?
- Are intervals and thresholds global, per device, or configurable by a user?
- Which data must be retained, and for how long?
- Which database is appropriate for durable state on Vercel?
- Which notification channels and providers are required?
- Should missed-device alerts be sent once, repeatedly, or only after recovery?
- How should devices be registered, revoked, renamed, and transferred?
- What owner, device, and administrative roles are needed?
- What API endpoints and response/error formats should be public?
- What availability, latency, rate-limit, and abuse-prevention requirements
  apply?
- How will scheduled detection run, given that Vercel functions are
  request-driven and may have execution limits?
- Which secrets and environment variables are required in development,
  preview, and production?
- What privacy, audit, retention, and deletion requirements apply?
- Which Python and Vercel versions should be supported?
