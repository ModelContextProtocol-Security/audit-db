# Finding: Per-Request Settings Cannot Relax Operator Restrictions

**Finding ID**: info-004-operator-controls-as-upper-bounds
**Severity**: Info (Positive)
**Category**: Access Control

## Executive Summary

In HTTP mode, clients can send headers that change server behavior. For read-only mode and lockdown mode, those headers can only make the server stricter than the operator's configuration.

## Technical Description

**Read-only mode.** The operator setting is applied first, and the request path can only turn read-only on. Tools not marked read-only are then removed from the inventory.

**Lockdown mode.** The effective value is a logical OR of the operator setting and the request header.

## Evidence

Operator read-only setting, applied before request filters:

[`pkg/http/handler.go` lines 343 to 346](https://github.com/github/github-mcp-server/blob/abadc771cdadacb4de16dc59dd8faf748ee82ab6/pkg/http/handler.go#L343-L346):

```go
		// Static read-only is an upper bound — enforce before request filters
		if cfg.ReadOnly {
			b = b.WithReadOnly(true)
		}
```

Request filter, which has no branch that turns read-only off:

[`pkg/http/handler.go` lines 457 to 459](https://github.com/github/github-mcp-server/blob/abadc771cdadacb4de16dc59dd8faf748ee82ab6/pkg/http/handler.go#L457-L459):

```go
	if ghcontext.IsReadonly(ctx) {
		builder = builder.WithReadOnly(true)
	}
```

Inventory filter:

[`pkg/inventory/filters.go` lines 38 to 40](https://github.com/github/github-mcp-server/blob/abadc771cdadacb4de16dc59dd8faf748ee82ab6/pkg/inventory/filters.go#L38-L40):

```go
	if r.readOnly && !tool.IsReadOnly() {
		return false
	}
```

Lockdown mode:

[`pkg/github/dependencies.go` lines 468 to 470](https://github.com/github/github-mcp-server/blob/abadc771cdadacb4de16dc59dd8faf748ee82ab6/pkg/github/dependencies.go#L468-L470):

```go
func (d *RequestDeps) effectiveLockdownMode(ctx context.Context) bool {
	return d.lockdownMode || ghcontext.IsLockdownMode(ctx)
}
```

## Upstream Tests

Read, not executed:

- `TestRequestDepsLockdownModeIsUpperBound` and `TestRequestDepsLockdownModeCannotBeDisabledByOmittingHeader` in `pkg/github/dependencies_test.go`
- `TestWithReadOnly` in `pkg/inventory/registry_test.go`
- `TestAllToolRegistrationsExplicitlySetReadOnlyHint` in `pkg/github/tools_static_validation_test.go`

## Reproduction Steps

1. Check out commit `abadc771cdadacb4de16dc59dd8faf748ee82ab6`.
2. Run `grep -rn "WithReadOnly(" --include=*.go pkg/http`.
3. Confirm that no request-derived call passes `false`.

## Limitations

- Read-only filtering depends on each tool's `ReadOnlyHint` being correct. The accuracy of every annotation was not checked.
- Lockdown mode is a content filter. The README states that it is not an authorization boundary.

## Status Tracking

- [x] Identified: 2026-12-27
- [x] Documented: 2026-12-30
- [x] Positive finding, no remediation required
