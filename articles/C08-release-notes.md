# TaskQueue 2.0.0 release notes

Release notes for the independent local API.

## Added

The service exposes seven opt-in `/v2/tasks` operations: create, list, retrieve, rename, delete, start and complete. Existing UUIDs identify the same stored tasks through both endpoint versions.

## Breaking representation changes for v2 clients

Requests and responses use `summary` instead of `title`. Responses use `state` instead of `status`, with queued, active and complete replacing pending, running and done. A v1 request body sent to a v2 route returns 422. Update the route, request serializer, response parser and enum comparisons together.

## Compatibility and storage

The v2 service retains `/v1` with its original representation. Storage columns are unchanged; existing rows require no rewrite. Authentication, list limits and allowed transition order are unchanged. A v1-only service does not expose `/v2` routes.

## Known limits and action

This remains a local demonstration with fixed public credentials. There is no optimistic concurrency, idempotent creation or task executor. Repeated transitions return 409. Follow [the migration guide](C08.md) for compatibility cases, validation and rollback limits; consult [the API reference](C01.md) for the retained v1 contract.
