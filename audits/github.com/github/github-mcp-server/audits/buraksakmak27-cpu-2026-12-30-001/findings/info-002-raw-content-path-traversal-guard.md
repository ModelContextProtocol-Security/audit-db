# Finding: Raw Content URLs Reject Literal and Encoded Traversal

**Finding ID**: info-002-raw-content-path-traversal-guard
**Severity**: Info (Positive)
**Category**: Input Validation
**Related CWE**: CWE-22 (Path Traversal), mitigated

## Executive Summary

When the server fetches raw file content, it rejects any `..` path segment, including percent-encoded forms. A crafted path therefore cannot redirect the request to a different owner, repository or ref.

## Technical Description

`url.URL.JoinPath` resolves `..` segments, so an unchecked value could change which repository is read. The client checks the owner, repository, ref or SHA, and path before joining them. The check decodes repeatedly, so double-encoded values are also caught.

## Evidence

[`pkg/raw/raw.go` lines 44 to 61](https://github.com/github/github-mcp-server/blob/abadc771cdadacb4de16dc59dd8faf748ee82ab6/pkg/raw/raw.go#L44-L61):

```go
func rejectSegment(segment string) error {
	if segment == "" {
		return nil
	}
	if segment == ".." {
		return errPathTraversal
	}
	decoded, err := url.PathUnescape(segment)
	if err != nil || decoded == segment {
		return nil
	}
	for subsegment := range strings.SplitSeq(decoded, "/") {
		if err := rejectSegment(subsegment); err != nil {
			return err
		}
	}
	return nil
}
```

Both URL builders call the guard first:

[`pkg/raw/raw.go` lines 88 to 96](https://github.com/github/github-mcp-server/blob/abadc771cdadacb4de16dc59dd8faf748ee82ab6/pkg/raw/raw.go#L88-L96):

```go
func (c *Client) refURL(owner, repo, ref, path string) (string, error) {
	if ref == "" {
		ref = "HEAD"
	}
	if err := rejectPathTraversal(owner, repo, ref, path); err != nil {
		return "", err
	}
	return c.url.JoinPath(owner, repo, ref, path).String(), nil
}
```

[`pkg/raw/raw.go` lines 109 to 114](https://github.com/github/github-mcp-server/blob/abadc771cdadacb4de16dc59dd8faf748ee82ab6/pkg/raw/raw.go#L109-L114):

```go
func (c *Client) commitURL(owner, repo, sha, path string) (string, error) {
	if err := rejectPathTraversal(owner, repo, sha, path); err != nil {
		return "", err
	}
	return c.url.JoinPath(owner, repo, sha, path).String(), nil
}
```

The only non-test caller of `GetRawContent` is the repository resource handler, at `pkg/github/repository_resource.go:192`.

## Upstream Tests

Read, not executed: `TestUrlFromOpts` in `pkg/raw/raw_test.go` includes literal, encoded, mixed-case and double-encoded cases, plus an encoded separator in the owner field.

## Reproduction Steps

1. Check out commit `abadc771cdadacb4de16dc59dd8faf748ee82ab6`.
2. Read `pkg/raw/raw.go` lines 19 to 114.
3. Run `grep -rn "GetRawContent(" --include=*.go pkg` to list the callers.

## Limitations

This guard covers the raw content client. Other REST calls rely on info-001 and on the `..` check in `go-github` v92.

## Status Tracking

- [x] Identified: 2026-12-27
- [x] Documented: 2026-12-30
- [x] Positive finding, no remediation required
