## Lazy

Minimal Go project scaffold. Use this README as a starting point for documenting what the service or library does, how it is structured, and how to work with it locally.

- **Requirements**: Go 1.22+, make (optional), Docker (optional for containerised workflows)
- **Install deps**: `go mod tidy`
- **Run locally**: `go run ./...`
- **Lint/test**: add your preferred linters, then run `go test ./...`

### Project Structure

Describe the major packages and their responsibilities here. For example:

- `cmd/` for entrypoints
- `internal/` for service-specific packages
- `pkg/` for shared libraries

Update this list as the codebase evolves so new contributors can navigate quickly.

### Development Workflow

1. Fork or clone the repo.
2. Create a feature branch from `main`.
3. Keep commits small and focused.
4. Run `go test ./...` before opening a pull request.
5. Document new behaviour in this README or in package-level docs.

### Configuration

List environment variables or config files that the project depends on. Example:

```
APP_ENV=local
PORT=8080
DATABASE_URL=postgres://...
```

Explain how to provision these values (e.g., `.env` files, secrets managers) and whether mock values exist for local development.

### Deployment

Outline how builds are produced and deployed (CI pipelines, container registry, etc.). Include links to relevant documentation or scripts once available.

### Contributing

- Adhere to Go's formatting conventions (`gofmt`/`goimports`).
- Add tests for new behaviour.
- Describe changes clearly in pull requests.

### License

Add your project license here (e.g., MIT, Apache 2.0). Update this section once a license is chosen.

