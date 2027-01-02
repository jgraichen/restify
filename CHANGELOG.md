# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## Unreleased

---

### New

### Changes

### Fixes

### Breaks

## 3.0.0 - (2027-01-02)

---

All changes since 2.1.0, including those from the release candidates. See [Upgrading from 2.x](https://github.com/jgraichen/restify#upgrading-from-2x) in the README.

### New

- Add `Restify::Adapter::Ethon` adapter directly using libcurl in a background event loop. The event loop runs in waiting threads if possible, to avoid slow handover between threads.
- Add `restify/webmock` to intercept requests with WebMock for all adapters

### Changes

- Deprecate `Restify::Adapter::Typhoeus`. It will be removed in Restify 4.0.
- Restrict requests and redirects to HTTP(S), as libcurl supports many more protocols such as `file://` or `gopher://`
- Return resources without data for empty response bodies, even with a JSON or MessagePack content type (#31)
- Perf: Avoid parsing/joining URIs when not necessary, e.g., for relations without variables or absolute URIs
- Perf: Optimize parsing of data and relations
- Perf: Replace `Concurrent::IVar` with a lightweight promise implementation
- Remove `concurrent-ruby` and `hitimes` dependencies

### Fixes

- Use the effective URI after redirects for responses and relations
- Encode response bodies using the charset from the `Content-Type` header
- Raise the `ResponseError` for the status code, e.g. `NotFound`, instead of a `JSON::ParserError` for error responses with an empty or invalid JSON body (#31)
- Only create relations from `*_url` fields with string values, e.g. not from numbers, objects, or arrays
- Apply `Restify::Timeout.default_timeout` when waiting on a promise without an explicit timeout, instead of waiting forever
- A timeout while waiting on a promise does not reject the promise anymore. Waiting again, e.g. with a longer timeout, continues where the last wait gave up.
- Honor the timeout of all threads waiting on the same promise, not only of the thread running its `#then` blocks
- Do not deadlock the Typhoeus adapter with `sync: true` when used from multiple threads
- Do not set empty OpenTelemetry attributes for URIs without a port

### Breaks

- Raise minimum Ruby version to 3.3
- Use `Restify::Adapter::Ethon` by default. With WebMock, require `restify/webmock`, as WebMock's Typhoeus integration does not apply anymore.
- `typhoeus` is an optional dependency now. Add it to your Gemfile to use `Restify::Adapter::Typhoeus`.
- Require Ethon 0.19. If libcurl was already used before forking, new requests in a forked child process require calling `Ethon::Curl.allow_handles_after_fork!` first.
- Invalid response bodies do not raise from `#value!` anymore. The resource is returned, e.g. with relations from headers, and accessing its data raises a `Restify::ParseError` with the parser error as its cause (#31).
- `Restify::Request#uri` is always parsed and returned as `Addressable::URI`
- `Restify::Promise` does not inherit from `Concurrent::IVar` anymore
- Remove `activesupport` dependency. `Restify.cache` defaults to `nil`, as the previous default cache did not cache anything (yet).
- Remove `logging` dependency. Set a `Logger`-compatible logger with `Restify.logger = Logger.new(...)`, nothing is logged by default. Restify does not change `Ethon.logger` anymore.

## 3.0.0-rc4 - (2026-11-22)

---

### Breaks

- Require Ethon 0.19. If libcurl was already used before forking, new requests in a forked child process require calling `Ethon::Curl.allow_handles_after_fork!` first.

## 3.0.0-rc3 - (2026-09-27)

---

### Changes

- Perf: Avoid parsing/joining URIs when not necessary, e.g., for relations without variables or absolute URIs.
- Perf: Reuse libcurl handles in the Ethon adapter
- Perf: Optimize libcurl option preparation in the Ethon adapter
- Perf: Optimize parsing of data and relations
- Perf: Replace `Concurrent::IVar` with a lightweight promise implementation
- Remove `concurrent-ruby` dependency

### Fixes

- Apply `Restify::Timeout.default_timeout` when waiting on a promise without
  an explicit timeout, e.g. with the Typhoeus adapter, instead of waiting forever
- A timeout while waiting on a promise does not reject the promise anymore.
  Waiting again, e.g. with a longer timeout, continues where the last wait gave up.
- Honor the timeout of all threads waiting on the same promise, not only of the
  thread running its `#then` blocks
- Only create relations from `*_url` fields with string values, e.g. not from numbers, objects, or arrays

### Breaks

- `Restify::Promise` does not inherit from `Concurrent::IVar` anymore

## 3.0.0.rc2 - (2026-09-25)

---

First release candidate for 3.0. `3.0.0.rc1` was tagged, but not published due to a broken release pipeline.

### New

- Add `Restify::Adapter::Ethon` adapter directly using libcurl in a background event loop
- Perf: Run event loop in waiting threads to avoid slow handover between threads
- Add `restify/webmock` to intercept requests with WebMock for all adapters

### Changes

- Restrict requests and redirects to HTTP(S), as libcurl supports many more
  protocols such as `file://` or `gopher://`
- Drop EOL Ruby versions 3.1 and 3.2
- Drop `hitimes` dependency, using `Process.clock_gettime` for timeouts
- Return resources without data for empty response bodies, even with a JSON
  or MessagePack content type (#31)

### Fixes

- Use the effective URI after redirects for responses and relations
- Do not set empty OpenTelemetry attributes for URIs without a port
- Encode response bodies using the charset from the `Content-Type` header
- Do not share connections of the Ethon adapter with forked child processes
- Do not deadlock the Typhoeus adapter with `sync: true` when used from multiple threads
- Raise the `ResponseError` for the status code, e.g. `NotFound`, instead of a
  `JSON::ParserError` for error responses with an empty or invalid JSON body (#31)

### Breaks

- Raise minimum Ruby version to 3.3
- `Restify::Request#uri` is always parsed and returned as `Addressable::URI`
- Use `Restify::Adapter::Ethon` by default. With WebMock, require
  `restify/webmock`, as WebMock's Typhoeus integration does not apply anymore.
- `typhoeus` is an optional dependency now. Add it to your Gemfile to use
  `Restify::Adapter::Typhoeus`.
- Invalid response bodies do not raise from `#value!` anymore. The resource is
  returned, e.g. with relations from headers, and accessing its data raises a
  `Restify::ParseError` with the parser error as its cause (#31).
- Remove `activesupport` dependency. `Restify.cache` defaults to `nil`, as the
  previous default cache did not cache anything (yet).
- Remove `logging` dependency. Set a `Logger`-compatible logger with
  `Restify.logger = Logger.new(...)`, nothing is logged by default. Restify does
  not change `Ethon.logger` anymore.

## 2.1.0 - (2026-06-20)

---

### New

- Maintenance release

## 2.0.2 - (2025-05-19)

---

### Fixes

- Restore literal false in parameter expansion (#68)

## 2.0.1 - (2025-02-16)

---

### Fixes

- Restore compatibility with WebMocks Typhoeus instrumentation
- Catch WebMock exception and bubble them to the request promises

## 2.0.0 - (2025-02-14)

---

### New

- Support for Ruby 3.4
- Experimental support for OpenTelemetry tracing

### Changes

- Strict keyword handling for request methods

  All request methods take parameters and headers as explicit keyword arguments, not as secondary arguments anymore. Change e.g. `get({}, {headers: ...})` into `get(headers: ...)`, and `head(params)` to `head(params:)`.

  `#post`, `#put`, and `#patch` still take an optional first positional data/body argument. Change `post(body, {}, {headers: ...})` to `post(body, headers: ...)`.

  `#get`, `#head`, and `#delete` accept a hash as the first positional argument, which is merged with `params:`. Therefore, passing parameters as data works too: `get({id: 1})`.

### Breaks

- Remove indifferent access methods (Hashie) from responses
- Removed `em` and `em-pooled` adapters
- Require Ruby 3.1+

## 1.15.2 - (2021-12-23)

---

### Fixes

- ActiveSupport v7.0 issues with cache module

## 1.15.1 - (2021-07-15)

---

### Fixes

- Typhoeus internal exception when request timed out

## 1.15.0 - (2021-07-09)

---

### New

- Improve memory usage when running lots of requests with typhoeus adapter
- Use hydra for synchronous requests
- Increased thread stability of typhoeus adapter (new internal queuing mechanism)

### Changes

- Use Ruby 2.5 as baseline for testing and linting
- Add Ruby 3.0 to automated testing
- Changed timing behavior for multiple requests due to new internal queuing mechanism for the typhoeus adapter

## 1.14.0 - (2020-12-15)

---

### New

- Allow making requests with non-JSON bodies and custom content types (#42)

## 1.13.0 - (2020-06-12)

---

### New

- typhoeus: Support setting per-request libcurl options on adapter
- typhoeus: Enable short TCP keepalive probes by default (5s/5s)

## 1.12.0 - (2020-04-01)

---

### Added

- Explicit exception class for HTTP status code 410 (Gone)

### Changed

### Fixed

- `GatewayError` exception classes introduced in v1.11.0 now properly inherit from `ServerError` (#30)

## 1.11.0 - (2019-07-11)

### Added

- Explicit exception classes for HTTP status codes 500, 502, 503, 504

## 1.10.0 - 2018-12-11

### Changed

- Raise more specific error on a few status codes (#17)
- Complete promises with an empty list (but a list) of dependencies (#18)

## 1.9.0 - 2018-11-13

### Changed

- Do not raise error on 3XX responses but return responses

## 1.8.0 - 2018-08-22

### Added

- Add HEAD request method (#16)

## 1.7.0 - 2018-08-15

### Added

- Introduce promise dependency timeouts (#15)

## 1.6.0 - 2018-08-09

### Changed

- Specify headers on restify clients and individual requests (#14)

## 1.5.0 - 2018-07-31

### Added

- Add MessagePack processor enabled by default

### Changed

- Tune typhoeus adapter to be more race-condition resilent

## 1.4.4 - 2018-07-13

### Added

- Add `#request` to `NetworkError` to ease debugging

### Changed

- Fix race condition in typhoeus adapter

## 1.4.3 - 2017-11-15

### Added

- Add advanced logging capabilities using logging gem

### Changed

- Improve compatibility with webmocks returning `nil` as headers

## 1.4.1 - 2017-11-15

### Changed

- Fix possible deadlock issues

## 1.4.0 - 2017-11-10

### Added

- Add timeout option to requests (only supported by typhoeus adapter)

### Changed

- Fix possible concurrency issue with typhoeus adapter

## 1.3.1 - 2017-11-10

### Changed

- Improve typhoeus adapters initial request queuing
- Disable default pipelining

## 1.3.0 - 2017-11-08

### Changed

- Improve typhoeus adapter to better utilize concurrency
- Default to new typhoeus adapter

## 1.2.1 - 2017-10-30

### Changed

- Fix issue with Ruby 2.2 compatibility

## 1.2.0 - 2017-10-30

### Added

- Add experimental PooledEM adapter (#10)

### Changed

- Improve marshaling of resources

## 1.1.0 - 2017-05-12

### Added

- Add shortcuts for creating fulfilled / rejected promises (#6)

### Changed

- Return response body if no processor matches (#7)

## 1.0.0 - 2016-08-22

### Added

- Experimental cache API doing nothing for now

### Changed

- Use `~> 1.0` of `concurrent-ruby`

## 0.5.0 - 2016-04-04

### Added

- Add `sync` option to typhoeus adapter
- Add registry for storing entry points

### Changed

- Make eventmachine based adapter default

## 0.4.0 - 2016-02-24

### Added

- Add method to explicit access resource data

### Changed

- Use typhoeus as default adapter
- `Restify.new` returns relation now instead of resource

### Removed

- Drop obligation in favor of simple Concurrent::IVar based promise class.
  Notable changes:
  - Returned object us of type `Restify::Promise` now.
  - `value` will not raise exception but return `nil` in case of failure. Use `value!` for old behavior.
