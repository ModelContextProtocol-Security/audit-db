# Security Assessment: GitHub MCP Server

**Audit ID**: buraksakmak27-cpu-2026-12-30-001
**Target**: github/github-mcp-server
**Commit**: `abadc771cdadacb4de16dc59dd8faf748ee82ab6` (8 commits after v2.4.2)
**Auditor**: buraksakmak27-cpu
**Date**: 2026-12-30 (first pass 2026-12-27)
**Status**: Completed

## Executive Summary

This focused, AI-assisted static review looked for code-level vulnerabilities in GitHub's official MCP server: path traversal, server-side request forgery, command injection, missing authorization, and credential leakage.

**No reportable vulnerability was found in the reviewed scope.** Five informational entries record the controls that were traced in source. This is not a statement that the server is free of vulnerabilities; see [Limitations](#limitations).

| Severity | Count |
|---|---|
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 0 |
| Info (positive) | 5 |

## Threat Model

The server holds a GitHub credential and exposes tools to an AI agent over stdio or HTTP.

- **Primary adversary:** content that reaches the agent, such as issues, pull requests and files, and causes it to call tools with hostile arguments. All tool arguments are therefore treated as untrusted.
- **Second adversary (HTTP mode):** another client of a shared server trying to see or influence a different user's session.
- **Assets:** the GitHub token, private repository data, and write access to repositories.
- **Trusted:** the operator, their configuration, and the GitHub API's own authorization checks.

## Architecture

| Area | Location |
|---|---|
| Tool constructors and per-request clients | `pkg/github/dependencies.go` |
| Tool handlers | `pkg/github/` |
| Raw file client | `pkg/raw/raw.go` |
| Token transport and host resolution | `pkg/http/transport/bearer.go`, `pkg/utils/api.go` |
| HTTP server and middleware | `pkg/http/` |
| Tool filtering | `pkg/inventory/` |
| Untrusted-content filter ("lockdown mode") | `pkg/lockdown/lockdown.go` |

## Findings

| ID | Control |
|---|---|
| [info-001](findings/info-001-repository-identifier-validation.md) | `owner` and `repo` are validated before any tool handler runs |
| [info-002](findings/info-002-raw-content-path-traversal-guard.md) | Raw file URLs reject literal and encoded `..` segments |
| [info-003](findings/info-003-credential-host-scoping.md) | The REST, GraphQL and raw clients send the token only to configured hosts |
| [info-004](findings/info-004-operator-controls-as-upper-bounds.md) | HTTP requests can tighten, but not relax, read-only and lockdown settings |
| [info-005](findings/info-005-published-advisory-fixes-present.md) | Fixes for both published advisories are present at this commit |

## Analysis by Risk Area

| Risk area | Observation at the audited commit |
|---|---|
| Path traversal | Covered by three layers: identifier validation, the raw client guard, and the `go-github` v92 `..` check. |
| Server-side request forgery | API hosts come from operator configuration. No tool argument that selects a request host was identified. Two handlers fetch outside the API client, both without the token: `pkg/github/actions.go:167` uses a log URL returned by the GitHub API, and `pkg/github/files_extension.go:120` uses a fixed host and does not follow redirects. |
| Command execution | Two non-test uses of `exec.Command` were found. `internal/oauth/env.go` opens a browser for login with an argument list and no shell. `cmd/mcpcurl` is a separate test utility. Neither is reached from a tool handler. |
| Local file access | Non-test file operations are in documentation generators, snapshot tooling, logging, translation export, container detection, and an operator-supplied key path. None was found in a tool handler. |
| Authentication (HTTP) | Requests without an `Authorization` header get a 401 before reaching the MCP handler (`pkg/http/middleware/token.go`). Token validity and permissions are enforced by the GitHub API. |
| Resource limits (HTTP) | Request bodies are capped at 5 MiB by default, before parsing (`pkg/http/middleware/body_limit.go`). |
| Logging | Optional tool-call events record name, duration and outcome only (`pkg/github/tool_call_logging.go`). |
| Prompt injection | Inherent to reading public content. Lockdown mode reduces exposure and is documented as best-effort. |
| Supply chain | Docker base images are pinned by digest. Actions in the workflow files are pinned by commit; the local `build-ui` composite action uses major-version tags for two first-party `actions/*` steps. Dependencies were not scanned for known vulnerabilities. |

## False-Positive Analysis

One lead looked like path traversal and was rejected.

- **Lead:** several handlers place `owner` and `repo` into API paths without escaping, for example `pkg/github/code_quality.go:69`, `pkg/github/find_duplicate.go:107` and `pkg/github/issues.go:3680`.
- **Why it is not a vulnerability:** both tool constructors attach validation that rejects `/`, `\`, `?`, `#`, `%`, `.` and `..` before the handler runs (info-001). The remaining path parameters in those examples are integers. `go-github` also rejects `..` segments when it builds a request.

A second candidate was the wildcard CORS header. The server authenticates with bearer tokens rather than cookies, so a cross-origin page has no ambient credential to use. The code documents this choice (`pkg/http/middleware/cors.go:33-36`).

## Deployment Guidance

These points follow documented behavior and are not findings.

- Use a fine-grained token limited to the repositories and permissions the agent needs. The token is the real authorization boundary.
- Enable read-only mode when writes are not needed, and limit toolsets or exclude tools otherwise.
- In HTTP mode, set `--listen-host` for local use. The flag's help text states that an empty value binds to all interfaces.
- Leave `--enable-command-logging` off when handling sensitive content. It is off by default and is documented as logging all requests and responses.
- Do not treat lockdown mode as access control. The README says it is not an authorization boundary.

## Limitations

- **Static only.** The server was not built or run, and its tests were read but not executed.
- **Focused, not exhaustive.** Not every handler was read line by line. The OAuth login flow, UI assets, skills, GraphQL mutations and multi-round-trip state handling were not reviewed in depth.
- **Local server only.** GitHub's hosted remote MCP service is separate and was not assessed.
- **Dependencies** were not audited beyond the `go-github` path check.
- **Point in time.** Results apply only to the commit above.

## Confidence

High for the five controls described, because each was traced to source lines and matching upstream tests. Moderate for the absence of other issues, because of the limits above.

## Conflict of Interest

The auditor is the maintainer of GateZero, an open-source MCP security tool. It was not used in this audit and is not evaluated here.

## Conclusion

Within the reviewed scope, tool input is validated centrally, the main API clients confine the token to configured hosts, and per-request settings cannot weaken operator settings. No issue required disclosure to the maintainers. A follow-up should add dynamic testing of the HTTP transport and a review of the OAuth flow.
