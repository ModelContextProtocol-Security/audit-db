# Finding: Repository Identifiers Are Validated Before Tool Handlers Run

**Finding ID**: info-001-repository-identifier-validation
**Severity**: Info (Positive)
**Category**: Input Validation
**Related CWE**: CWE-22 (Path Traversal), mitigated

## Executive Summary

Tool arguments named `owner` and `repo` are checked centrally before any handler runs. This stops an agent from being steered into altering the API path through those fields.

## Technical Description

Some handlers insert `owner` and `repo` into REST paths without escaping. The protection sits one level up: both shared tool constructors attach a validation middleware, so individual handlers do not need to remember it.

## Evidence

The validator:

[`pkg/github/repository_identifiers.go` lines 20 to 26](https://github.com/github/github-mcp-server/blob/abadc771cdadacb4de16dc59dd8faf748ee82ab6/pkg/github/repository_identifiers.go#L20-L26):

```go
func ValidateRepositoryIdentifier(value string) error {
	if value == "." || value == ".." || strings.ContainsAny(value, `/\?#%`) ||
		strings.ContainsFunc(value, func(r rune) bool { return unicode.IsSpace(r) || unicode.IsControl(r) }) {
		return errors.New("repository path segments cannot be '.' or '..' and must not contain URL delimiters, whitespace, or control characters")
	}
	return nil
}
```

It checks every occurrence of a key, including duplicates and different letter case:

[`pkg/github/repository_identifiers.go` lines 56 to 76](https://github.com/github/github-mcp-server/blob/abadc771cdadacb4de16dc59dd8faf748ee82ab6/pkg/github/repository_identifiers.go#L56-L76):

```go
	// Inspect every occurrence, including duplicate and case-insensitive keys:
	// compatibility decoders can consume values a map-only check would miss.
	for decoder.More() {
		key, err := decoder.Token()
		if err != nil {
			return err
		}
		var value any
		if err := decoder.Decode(&value); err != nil {
			return err
		}
		name := key.(string)
		if !strings.EqualFold(name, "owner") && !strings.EqualFold(name, "repo") {
			continue
		}
		if identifier, ok := value.(string); ok {
			if err := ValidateRepositoryIdentifier(identifier); err != nil {
				return fmt.Errorf("invalid %s: %w", strings.ToLower(name), err)
			}
		}
	}
```

Both constructors attach it, at `pkg/github/dependencies.go:268` and `pkg/github/dependencies.go:291`:

[`pkg/github/dependencies.go` lines 291 to 293](https://github.com/github/github-mcp-server/blob/abadc771cdadacb4de16dc59dd8faf748ee82ab6/pkg/github/dependencies.go#L291-L293):

```go
	st.AddHandlerMiddleware(repositoryIdentifierMiddleware)
	st.ScopeAccess = scopeAccess
	return st
```

A search of non-test code under `pkg`, `internal` and `cmd` found no tool built through the lower-level `inventory` constructors outside these two functions.

## Upstream Tests

Read, not executed, in `pkg/github/repository_identifiers_test.go`:

- `TestRepositoryIdentifiersRejectBeforeAPI` asserts that invalid values cause no API request.
- `TestRepositoryIdentifiersDecoderVariants` covers duplicate and mixed-case keys.
- `TestRepositoryIdentifiersSharedConstructors` covers both constructors.

## Reproduction Steps

1. Check out commit `abadc771cdadacb4de16dc59dd8faf748ee82ab6`.
2. Run `grep -rn "repositoryIdentifierMiddleware" --include=*.go pkg` and confirm both constructors use it.
3. Run `grep -rnE "inventory\.NewServerTool" --include=*.go pkg internal cmd` and confirm the only non-test callers are in `pkg/github/dependencies.go`.

## Limitations

The middleware covers `owner` and `repo` only. Resource URIs do not pass through it; they rely on the guard in info-002 and the check in `go-github`.

## Status Tracking

- [x] Identified: 2026-12-27
- [x] Documented: 2026-12-30
- [x] Positive finding, no remediation required
