# TODO

This list captures the work required to move Connectivity Police from design
to a production service. Items marked with a question require a product or
architecture decision before implementation.

## Requirements and architecture

- [ ] Decide device identity, registration, authentication, and credential
  rotation.
- [ ] Decide heartbeat interval, grace period, clock tolerance, and whether
  settings are global or per device.
- [ ] Define the public API endpoints, request schemas, response schemas, and
  error format.
- [ ] Select a durable database compatible with Vercel and define its schema,
  indexes, migrations, and retention policy.
- [ ] Design missed-heartbeat detection that works with Vercel's
  request-driven execution model.
- [ ] Choose notification providers and define delivery, retry, deduplication,
  and recovery-alert behavior.
- [ ] Define device lifecycle operations: register, update, disable, delete,
  and restore.
- [ ] Define service-owner authentication, authorization, and account
  management.
- [ ] Define rate limits, abuse prevention, observability, and audit logging.
- [ ] Define privacy, data deletion, export, and regional data requirements.
- [ ] Confirm supported Python version, Vercel runtime, regions, and service
  availability targets.

## Application implementation

- [ ] Create the Python package and Vercel-compatible entrypoint.
- [ ] Add dependency and development-dependency manifests.
- [ ] Add configuration loading and environment-variable validation.
- [ ] Implement device and owner data models.
- [ ] Implement authenticated heartbeat ingestion and timestamp recording.
- [ ] Implement device status and missed-heartbeat evaluation.
- [ ] Implement notification adapters, retries, and alert state tracking.
- [ ] Implement owner/device management endpoints.
- [ ] Add structured logging, metrics, and health checks.
- [ ] Add database migrations and local development configuration.
- [ ] Add focused pytest unit tests for every testable function.
- [ ] Add integration tests for persistence and notifications.
- [ ] Add API documentation and example requests.

## Operations and delivery

- [ ] Add formatting, linting, type checking, and test commands.
- [ ] Add GitHub Actions continuous integration.
- [ ] Add the Vercel deployment workflow described in `README.md`.
- [ ] Configure Vercel environment variables for preview and production.
- [ ] Configure database backups, monitoring, alerting, and incident recovery.
- [ ] Define deployment rollback and secret-rotation procedures.
- [ ] Run a staging deployment and end-to-end heartbeat/alert verification.
- [ ] Document production operations and onboarding a new device.

## Questions to answer

- What is the expected number of devices and heartbeat volume?
- Can a device be offline for a planned maintenance window?
- What happens when a device's clock is incorrect?
- Should the API accept duplicate or late heartbeats idempotently?
- How should a device authenticate without exposing a long-lived secret?
- Who may view device history and alert history?
- Which notification channel is the minimum viable option?
- What happens when the notification provider is unavailable?
- How long should heartbeat history and audit logs be retained?
- Is a custom domain required?
