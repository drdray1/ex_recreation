# ExRecreation

Elixir client for [recreation.gov](https://www.recreation.gov): live permit and
campground availability, plus trip-planning predicates.

These are the same unauthenticated endpoints the recreation.gov front-end
calls (no API key or session). The official RIDB API only serves static
metadata; this library is for live availability. README has the predicates
and endpoint map.


## Conventions

- HTTP with `Req`, JSON with `Jason`. Return `{:ok, value}` or `{:error, reason}`.
- Tests must not hit the network: use `Req.Test` or `Mimic` stubs already in the suite.
- Do not add dependencies unless asked. Keep the public API stable.
- Run `mix test` and `mix format --check-formatted` before committing.

