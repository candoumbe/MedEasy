# ADR-001: Optional Measurement Pagination Defaults and Server-Side Limits

## Status

Accepted

## Date

2026-11-17T21:55:27.094+00:00

## Context

Physiotrack measurement collection endpoints use zero-based `offset` and `limit` query parameters. Responses use `{ "items": [...], "links": {...}, "total": <int> }`, a `Link` header, `X-Count`, and `X-Total-Count`; they return `200 OK` when all results fit on one page and `206 Partial Content` when results span multiple pages.

Clients may omit pagination parameters. The server resolves omitted values, validates supplied values, and enforces a configurable maximum limit. Navigation links expose the effective `limit` and `offset` so clients can continue with the settings the server actually used.

An offset beyond the available result range remains outside this decision's scope.

## Options Considered

### 1. Require clients to supply pagination parameters

Every request must include valid `limit` and `offset` values.

**Pros:**

- Clients explicitly control their requested page and size.
- Server behavior does not depend on defaults for omitted values.

**Cons:**

- Makes pagination less convenient for clients.
- Does not meet the requirement that clients may omit pagination parameters.

### 2. Resolve omitted values on the server and cap oversized requests

The server defaults omitted `limit` to 50 and omitted `offset` to 0, validates supplied values, and caps a valid requested `limit` at the configured maximum.

**Pros:**

- Supports clients that omit pagination parameters.
- Keeps page-size limits under server control.
- Allows navigation links to reflect the pagination values actually used.

**Cons:**

- Clients should follow the response’s navigation links rather than assume their requested values were applied.

## Decision

We choose **server-resolved defaults with a server-enforced maximum** for Physiotrack measurement collection endpoints.

- Clients may omit `limit` and/or `offset`. An omitted `limit` defaults to `50`; an omitted `offset` defaults to `0`. `offset` is zero-based.
- The maximum limit is configurable through `PHYSIOTRACK_MEASUREMENTS_MAX_LIMIT` and defaults to `200`. The value must be a positive integer; invalid configuration raises an explicit configuration error.
- If a valid requested `limit` exceeds the configured maximum, the server uses the maximum rather than rejecting the request.
- Malformed or non-integer values, zero or negative `limit`, and negative `offset` receive `400 Bad Request`.
- The response body has exactly the top-level fields `items`, `links`, and `total`. `links` contains `prev`, `next`, `first`, and `last` entries, each either `null` or an object with `href` and `rel`. The link URLs include the effective `limit` and the corresponding zero-based `offset`.
- The RFC 5988 `Link` response header contains available `prev` and `next` links. `X-Count` is the number of items in the response and `X-Total-Count` is the total number of matching items.
- Return `200 OK` when the total results fit in one page (`total <= effective limit`) and `206 Partial Content` when they span multiple pages (`total > effective limit`).

## Rationale

1. **Convenient client requests:** Optional parameters let clients use an endpoint without first choosing pagination values.
2. **Server-controlled limits:** Applying the configured maximum when the requested limit is too large keeps page sizes within server-defined limits.
3. **Consistent navigation:** Including effective values in navigation-link URLs lets clients continue with the pagination settings the server actually applied, including after defaulting or capping.
4. **Explicit response contract:** The body, headers, and status distinguish the current page size from the total result count while adding no separate top-level pagination fields.

## Consequences

- The API must resolve omitted values, validate supplied values, and cap oversized `limit` requests consistently.
- Responses must generate navigation links using effective pagination values, not the original request values.
- Clients receiving malformed or non-positive pagination values must correct the request rather than rely on server defaults.
- Behavior for a valid `offset` beyond the available result range remains outside this decision's scope.
