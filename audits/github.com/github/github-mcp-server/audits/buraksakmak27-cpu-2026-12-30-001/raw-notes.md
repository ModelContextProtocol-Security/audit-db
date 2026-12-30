# Raw Audit Notes: GitHub MCP Server

**Target**: github/github-mcp-server at `abadc771cdadacb4de16dc59dd8faf748ee82ab6`
**First pass**: 2026-12-27
**Second pass**: 2026-12-30

## Method

An AI coding assistant (Anthropic Claude) performed the review under the auditor's direction. It used read-only shell commands on a shallow clone. No target code was built or run, and no request was sent to a running MCP server.

The first pass was time-boxed to a few minutes and formed part of a batch covering several repositories. The second pass re-read each cited control and checked the published advisories.

## Initial Prompt (Excerpt)

Omissions are marked `[...]`. They cover other repositories in the batch, local paths and output formatting.

> Perform a focused, read-only security code audit on [...] official [...] MCP repositories to find REAL code-level security vulnerabilities or concrete hardening bugs (NOT README/docs nitpicks).
>
> [...]
>
> - Do NOT execute target code, [...] and do NOT submit anything externally.
> - Ignore README/docs/unpinned-npx issues completely.
> - For each repo:
>   1. Check if `SECURITY.md` exists and note their disclosure channel (GHSA, HackerOne, email, etc.).
>   2. Inspect actual MCP tool handlers, argument validation, file/URL handling, shell/process execution, auth/scope checks, and default flags.
>   3. Look specifically for verifiable bugs:
>      - Path traversal / arbitrary file read-write (e.g., missing canonical path check or symlink bypass)
>      - SSRF / unsafe URL schemes (`file://`, internal metadata IPs `169.254.169.254`, redirect bypass)
>      - Command or argument injection / unsafe shell invocation
>      - Missing authorization/scope enforcement or destructive actions missing guards/validation
>      - Secret/token leakage into logs, error messages, or tool outputs
>   4. Verify every candidate against the surrounding code and tests so you do NOT report false positives or intentional design choices.
>
> [...]
>
> Spend ~3 minutes per repo; quality over quantity.

## Steps

1. Confirmed that the repository belongs to the `github` organization and is not archived.
2. Read `SECURITY.md`.
3. Searched non-test Go code for process execution, file access, HTTP requests, path formatting and logging.
4. Traced `owner` and `repo` from tool input to request URL.
5. Read the HTTP middleware, token transport, host resolution, raw client and lockdown code.
6. Compared both published advisories with the source.
7. Read the matching upstream tests without running them.

## Key Search Commands

```sh
git clone https://github.com/github/github-mcp-server
cd github-mcp-server
git checkout abadc771cdadacb4de16dc59dd8faf748ee82ab6

# Process execution and file access
grep -rnE 'exec\.Command|os\.(Open|ReadFile|WriteFile|Create|OpenFile)' --include=*.go . | grep -v _test.go

# API paths built with string formatting
grep -rnE 'Sprintf\("/?repos/' --include=*.go pkg | grep -v _test

# Outgoing requests
grep -rnE 'http\.(Get|Post|Head|Client\{|NewRequest)|\.Do\(req' --include=*.go pkg internal | grep -v _test

# Token transport and its allowlist
grep -rnE 'AllowedHosts|BearerAuthTransport\{' --include=*.go pkg internal | grep -v _test
```

## Decision Points

- **Unescaped `owner` and `repo`:** looked like path traversal at first. Dropped after finding the constructor-level middleware and the `go-github` check.
- **Wildcard CORS:** dropped because authentication uses bearer tokens, not cookies.
- **Lockdown mode gaps:** not treated as a vulnerability class because the project documents the mode as best-effort.
- **GHSA-w4q6-qw23-4rg7:** the advisory lists no patched version. The guard and its regression test are present in source, so it was recorded as fixed.

## Not Covered

- Dynamic testing of either transport
- OAuth login flow, UI assets, skills, GraphQL mutations and multi-round-trip state handling in depth
- Dependency vulnerability scanning
- GitHub's hosted remote MCP service
