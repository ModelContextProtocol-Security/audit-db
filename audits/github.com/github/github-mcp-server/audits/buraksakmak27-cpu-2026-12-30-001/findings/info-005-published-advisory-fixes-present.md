# Finding: Fixes for Published Advisories Are Present

**Finding ID**: info-005-published-advisory-fixes-present
**Severity**: Info (Positive)
**Category**: Vulnerability Management
**Related CWE**: CWE-476 (NULL Pointer Dereference), fixed

## Executive Summary

The repository had two published security advisories on 2026-12-30. Source review shows that the audited commit contains fixes for both.

| Advisory | Severity | Issue | State at audited commit |
|---|---|---|---|
| [GHSA-pjp5-fpmr-3349](https://github.com/github/github-mcp-server/security/advisories/GHSA-pjp5-fpmr-3349) (CVE-2026-48529) | Medium | Lockdown cache shared one user's client across users in HTTP mode | Fixed; advisory lists 1.1.2 as patched |
| [GHSA-w4q6-qw23-4rg7](https://github.com/github/github-mcp-server/security/advisories/GHSA-w4q6-qw23-4rg7) (CVE-2026-47427) | High | Crash on a completion request without `ref` | Fixed in source; advisory lists no patched version |

## Technical Description

**GHSA-pjp5-fpmr-3349.** The process-wide singleton is gone. HTTP mode builds a cache object per request with that request's clients, and shared entries are keyed by a hash of the caller's token.

**GHSA-w4q6-qw23-4rg7.** The completion handler now rejects a missing request, parameters or `ref`. The fix was committed on 2026-05-19 as [`c88d2ec`](https://github.com/github/github-mcp-server/commit/c88d2ecdd3bb07f7bdd75296e3ee676febf14f58). The guard is also in the v1.1.2 and v2.4.2 tags. The empty patched-version field therefore appears to be out-of-date metadata, not an open issue.

## Evidence

Per-request cache with identity scoping:

[`pkg/github/dependencies.go` lines 488 to 497](https://github.com/github/github-mcp-server/blob/abadc771cdadacb4de16dc59dd8faf748ee82ab6/pkg/github/dependencies.go#L488-L497):

```go
	// RepoAccessOpts is shared across requests, so copy before appending the
	// per-request identity scope.
	opts := d.RepoAccessOpts
	if tokenInfo, ok := ghcontext.GetTokenInfo(ctx); ok && tokenInfo.Token != "" {
		opts = append(append([]lockdown.RepoAccessOption{}, d.RepoAccessOpts...), lockdown.WithIdentity(tokenInfo.Token))
	}

	// Create repo access cache
	instance := lockdown.NewRepoAccessCache(gqlClient, restClient, opts...)
	return instance, nil
```

Identity-scoped key:

[`pkg/lockdown/lockdown.go` lines 335 to 341](https://github.com/github/github-mcp-server/blob/abadc771cdadacb4de16dc59dd8faf748ee82ab6/pkg/lockdown/lockdown.go#L335-L341):

```go
func (c *RepoAccessCache) cacheKey(owner, repo string) string {
	key := fmt.Sprintf("%s/%s", strings.ToLower(owner), strings.ToLower(repo))
	if c.identityDigest == "" {
		return key
	}
	return c.identityDigest + ":" + key
}
```

Completion guard:

[`pkg/github/server.go` lines 269 to 273](https://github.com/github/github-mcp-server/blob/abadc771cdadacb4de16dc59dd8faf748ee82ab6/pkg/github/server.go#L269-L273):

```go
func CompletionsHandler(getClient GetClientFn) func(ctx context.Context, req *mcp.CompleteRequest) (*mcp.CompleteResult, error) {
	return func(ctx context.Context, req *mcp.CompleteRequest) (*mcp.CompleteResult, error) {
		if req == nil || req.Params == nil || req.Params.Ref == nil {
			return nil, fmt.Errorf("missing required parameter: ref")
		}
```

## Upstream Tests

Read, not executed:

- `TestRepoAccessCacheIsolatesViewerPerInstance` and `TestRepoAccessCacheIdentityScopingIsolatesWithinOneTable` in `pkg/lockdown/lockdown_test.go`
- `TestCompletionsHandler_RejectsMissingRef` in `pkg/github/server_test.go`

## Reproduction Steps

1. Check out commit `abadc771cdadacb4de16dc59dd8faf748ee82ab6`.
2. Run `grep -rn "NewRepoAccessCache(" --include=*.go pkg internal` and confirm that HTTP mode creates one per request.
3. Read `pkg/github/server.go` lines 269 to 273.

## Limitations

The fixes were confirmed by reading source, not by replaying the original reports.

## Status Tracking

- [x] Identified: 2026-12-30
- [x] Documented: 2026-12-30
- [x] Previously reported by others and published
- [x] Fix available
- [x] Fix present in source at audited commit
