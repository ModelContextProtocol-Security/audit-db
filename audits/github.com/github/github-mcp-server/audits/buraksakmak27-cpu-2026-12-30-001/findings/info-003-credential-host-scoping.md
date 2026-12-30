# Finding: API Clients Send the Token Only to Configured Hosts

**Finding ID**: info-003-credential-host-scoping
**Severity**: Info (Positive)
**Category**: Credential Handling
**Related CWE**: CWE-522 (Insufficiently Protected Credentials) and CWE-319 (Cleartext Transmission), mitigated

## Executive Summary

The REST, GraphQL and raw content clients attach the GitHub token only to requests for the configured API, GraphQL, upload and raw hosts. If a response redirects elsewhere, the token is not sent. Remote hosts must use HTTPS.

## Technical Description

A custom transport sets the `Authorization` header on every hop, which bypasses the standard library's cross-host header stripping. The transport compensates by comparing each request's host and port with an allowlist and removing the header when there is no match.

## Evidence

[`pkg/http/transport/bearer.go` lines 36 to 46](https://github.com/github/github-mcp-server/blob/abadc771cdadacb4de16dc59dd8faf748ee82ab6/pkg/http/transport/bearer.go#L36-L46):

```go
func (t *BearerAuthTransport) RoundTrip(req *http.Request) (*http.Response, error) {
	req = req.Clone(req.Context())
	token := t.Token
	if t.TokenProvider != nil {
		token = t.TokenProvider()
	}
	if !t.hostAllowed(req.URL.Host) {
		req.Header.Del(headers.AuthorizationHeader)
	} else if token != "" {
		req.Header.Set(headers.AuthorizationHeader, "Bearer "+token)
	}
```

The REST and GraphQL clients set the allowlist in both modes: `internal/ghmcp/server.go:111` and `:163` for stdio, `pkg/github/dependencies.go:376` and `:436` for HTTP. The raw client reuses the REST client's transport.

Cleartext hosts are rejected unless they are loopback:

[`pkg/utils/api.go` lines 268 to 279](https://github.com/github/github-mcp-server/blob/abadc771cdadacb4de16dc59dd8faf748ee82ab6/pkg/utils/api.go#L268-L279):

```go
func requireSecureScheme(u *url.URL) error {
	if u.Scheme == "https" {
		return nil
	}
	if u.Scheme == "http" && isLoopbackHost(u.Hostname()) {
		return nil
	}
	return fmt.Errorf(
		"host must use https to avoid sending credentials over cleartext: %s (http is only permitted for loopback hosts such as localhost, 127.0.0.1, or ::1)",
		u.Scheme+"://"+u.Hostname(),
	)
}
```

## Upstream Tests

Read, not executed: `TestBearerAuthTransport_HostScoping` and `TestBearerAuthTransport_ExactHostScoping` in `pkg/http/transport/bearer_test.go`.

## Reproduction Steps

1. Check out commit `abadc771cdadacb4de16dc59dd8faf748ee82ab6`.
2. Run `grep -rn "BearerAuthTransport{" --include=*.go internal pkg`.
3. Confirm that each non-test use sets `AllowedHosts`.

## Limitations

The token-scope lookup in `pkg/scopes/fetcher.go` does not use this transport. It sends the token to the configured REST host through a standard HTTP client, which applies Go's own cross-host header stripping. The OAuth and GitHub App login code was not reviewed in depth.

An empty allowlist permits every host, as the code documents. All four non-test uses at this commit set one, but code that imports the package must do the same.

## Status Tracking

- [x] Identified: 2026-12-27
- [x] Documented: 2026-12-30
- [x] Positive finding, no remediation required
