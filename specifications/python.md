# Python specification

## General standards

- Use a currently supported Python version selected for compatibility with
  Vercel's Python runtime.
- Follow PEP 8 and standard Python naming conventions.
- Prefer the Python standard library unless a dependency provides clear value.
- Use type hints for public functions, request/response models, and important
  internal interfaces.
- Keep functions small, cohesive, and deterministic where practical.
- Validate external input at the application boundary.
- Handle expected failures explicitly and return consistent API errors.
- Never log credentials, authentication tokens, or other sensitive values.
- Use dependency pinning or lockfile practices suitable for reproducible
  deployments.
- Format and lint code with project-selected tools once implementation starts.

## Testing

- Use pytest as the test runner.
- Every testable function must have unit tests generated with pytest.
- Tests should cover normal behavior, invalid input, boundary conditions, and
  expected failure paths where applicable.
- Keep unit tests isolated from the network, clock, notification providers,
  and production databases by using dependency injection and test doubles.
- Add integration tests for database, notification, and deployment adapters
  where unit tests cannot validate their contracts.
- Tests must be runnable locally and in GitHub Actions without production
  credentials.

## Vercel considerations

- Keep request handlers stateless; durable heartbeat and alert state must live
  in an external persistence service.
- Do not rely on an in-process background thread, local filesystem, or process
  memory for missed-heartbeat detection.
- Treat Vercel's request timeout, cron, region, and runtime constraints as
  explicit architecture requirements.
