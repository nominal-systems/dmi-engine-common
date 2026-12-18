# Changelog

## 1.8.0

### Security

- Credentials are masked with `***` before they are logged or emitted
  ([#31](https://github.com/nominal-systems/dmi-engine-common/issues/31)).
  `AxiosInterceptor.withParams()` returns the URL with its credential query
  parameters masked, so every log line and the `raw_data` `url` carry the
  masked URL, and `filter()`, `debug()`, `extractAccessionIds()` and
  `handleResponse()` receive it; only a read of a sensitive parameter sees
  `***`. The emitted `raw_data` `headers` are masked too. With
  `HTTP_DEBUG=true`, `BaseApiService` prints the masked URL, headers and POST
  body. The requests themselves are sent unchanged. `raw_data` `body` and
  `payload` are not masked here.

### Fixed

- `AxiosInterceptor` no longer replaces a failed request's error with
  `TypeError: Cannot read properties of undefined (reading 'data')` when the
  request got no response (a timeout, a reset or refused connection, a DNS
  failure). The caller now receives the original axios error, with its `code`
  ([#29](https://github.com/nominal-systems/dmi-engine-common/issues/29)).
- Recording a call can no longer change its outcome. Whatever `filter()`,
  `debug()`, `extractAccessionIds()` or a `handleResponse()` override throws,
  on success or on failure, is logged at warn and the response or the original
  error is passed on; if even that report fails (a `withParams()` override that
  throws, say), the outcome is still passed on. An `extractAccessionIds()` that cannot read a body (an
  error body, typically) no longer costs the record: it is emitted with
  `accessionIds: []`.
- `BaseApiService.get` and `.post` keep the reason a request got no response
  (a timeout, a reset or refused connection, a DNS failure). The
  `HttpException` is still a 500 with `Failed to GET|POST <url>`, and Nest now
  sets its `cause` to an `Error` with the original `message`, `name` and `code`
  (`ECONNABORTED`, `ECONNRESET`, …). The axios error itself is not kept: its
  `config` holds the request headers, params and body. A response error is
  unchanged, with the body in `options` and no `cause`
  ([#34](https://github.com/nominal-systems/dmi-engine-common/issues/34)).

### Added

- A request that got no response is logged at error level
  (`<METHOD> <url> -> <code>: <message>`) and emitted as a `raw_data` record
  with `status: 0` and the error `code`. That record carries no request
  headers and no request body. It goes through `handleNoResponse()`, which an
  engine can override; the response hooks are not called for it. A request
  the caller cancelled is logged at debug level and not recorded. A rejection
  with neither a config nor a response (another interceptor threw, say) is
  logged as an unexpected error in the interceptor chain and not recorded.
- A failed request's url is percent-decoded for its log line and record, as a
  successful one's already was. A url that cannot be decoded (a bare `%`) is
  kept as it is; on success it used to cost the call its record.
- A failed request that did get a response is logged with the same
  `<METHOD> <url> -> <status>` debug line as a successful one (still gated by
  `debug()`). One whose body never arrived (the headers came, then the
  connection stalled or dropped) is logged at error level and recorded as a
  request that got no response, `status: 0` and the error code, whichever
  axios version attached the response.
- `ProviderRawData.code`. `headers` and `body` are now optional: a record for
  a request with no response has neither.
- Request duration
  ([#30](https://github.com/nominal-systems/dmi-engine-common/issues/30)).
  `AxiosInterceptor.onModuleInit()` also registers a request interceptor that
  stamps `config.metadata.startTime` (a copy of the caller's `metadata`, so
  `integrationId` is kept). Every log line above ends its `-> ...` part with
  the elapsed time, e.g. `GET <url> -> 200 (1423ms)`, and every `raw_data`
  record carries `duration` in milliseconds. The duration is also kept on the
  request's metadata (`config.metadata.duration`), so a caller can read it from
  `response.config` or `error.config`. An engine that registers its own
  axios interceptors instead of calling `onModuleInit()` gets no duration;
  nothing else changes for it.
- `ProviderRawData.duration`.
- `redactUrl()`, `redactHeaders()`, `redactObject()` and
  `SENSITIVE_PARAM_NAMES`, exported from the package root. URL parameters
  match by exact name (case ignored); header names and body keys match by
  substring, so `token_type` or `pageToken` are masked too.
- `extraSensitiveNames()` on `AxiosInterceptor` and `BaseApiService` (default
  `[]`), to mask provider-specific parameter, header and key names, and a
  protected `AxiosInterceptor.redactUrl()` for a full override.
- `emitAndWait(client, pattern, data, { timeoutMs })`, `EmitFailedError`,
  `EmitAndWaitOptions` and `DEFAULT_EMIT_TIMEOUT_MS` (10 s)
  ([#36](https://github.com/nominal-systems/dmi-engine-common/issues/36)).
  It emits through a `ClientProxy`, waits for the publish to finish, and
  throws `EmitFailedError` (`pattern`, `cause`, `timedOut`) if the publish
  fails or does not finish in time, so an integration can emit before it
  acknowledges the provider. A test double for `emit` must return an
  observable (`of(undefined)`), not a bare `jest.fn()`.

## 1.3.0

Adds integration context propagation so `raw_data` events (persisted as
`external_requests` by dmi-api) can be traced back to the integration that
originated each HTTP request. See
[dmi-api#302](https://github.com/nominal-systems/dmi-api/issues/302).

### Added

- `RequestContext` AsyncLocalStorage-based request context:
  `runWithRequestContext(context, fn)` and `getRequestContext()`.
- `IntegrationContextInterceptor`: NestJS interceptor that extracts
  `integrationId` from incoming MQTT messages (`data.integrationId` or
  `data.payload.integrationId`) and runs the handler inside the request
  context. Register it as an `APP_INTERCEPTOR` in provider modules.
- `ProviderRawData.integrationId` and `IMetadata.integrationId` (both
  optional).
- `AxiosInterceptor` now emits `integrationId` in `raw_data` events, resolved
  from the per-request axios config (`config.metadata.integrationId`,
  explicit override) or the ambient request context (set at the MQTT handler
  or Bull processor entry point via `IntegrationContextInterceptor` /
  `runWithRequestContext()`).

All new fields are optional: consumers on 1.2.0 behavior are unaffected.

## 1.2.0

Convergence release. Lands the accumulated 1.x work on a single line that all
consumers can adopt, and softens the remaining rough edges from the v0 → v1
split so legacy consumers can upgrade with a version bump plus a handful of
import rewrites.

### Migration for v0.6.x consumers

No runtime code changes are required. To adopt 1.2.0:

1. Bump `@nominal-systems/dmi-engine-common` to `^1.2.0` in `package.json` and
   reinstall.
2. If your code uses the deep import path
   `@nominal-systems/dmi-engine-common/lib/interfaces/*` or `/lib/constants`,
   rewrite it to the root import — every one of those symbols is re-exported
   from `@nominal-systems/dmi-engine-common`.
3. If you have a class that did `implements ProviderIntegration` under v0.x,
   either swap to the new compat alias `ProviderIntegrationV0` (one-line
   change) or split the clause into the individual v1 interfaces
   (`ProviderIntegration`, `ProviderServices`, `ProviderReferenceData`,
   `ProviderOrderCreation`, `ProviderOrderUpdate`, `ProviderIntegrationAdmin`,
   `ProviderApi`).

### Added

- `ProviderIntegrationV0` compat type alias (deprecated, for v0 → v1
  transition only). Equivalent to the pre-split monolithic
  `ProviderIntegration` interface.
- `CHANGELOG.md` (this file).

### Changed

- `ProviderIntegrationAdmin.handleNewIntegration`,
  `handleIntegrationDelete`, and `handleIntegrationUpdate` now accept
  `context?: MqttContext` (was required). Matches the rest of the interface
  and restores compatibility with v0 call sites.
- `ProviderService<T>.acknowledgeOrder`, `acknowledgeOrders`,
  `acknowledgeResult`, and `acknowledgeResults` are now optional. Providers
  that do not implement an acknowledgement flow no longer need to declare
  them. `BaseProviderService<T>` still requires the singular forms as
  abstract and provides default loop implementations of the plural forms, so
  subclasses of the base keep the strict contract.

### Carried over from 1.1.x

For consumers migrating from 0.6.x, these 1.x additions are also available
(no action required):

- New `BaseProviderService<T>` abstract class and `BaseApiService` helper.
- `OrderPatient.weight` (`{ measurement, units }`) alongside the existing
  `weightMeasurement` / `weightUnits`.
- `ClientPayload.contact` (`{ phone?, email? }`).
- `VeterinarianPayload.identifier?: Identifier[]`.
- `PimsIdentifiers.VeterinarianID`.
- `TestResultItemInterpretationCode.POSITIVE`.
- `IdsPayload` batch ID interface.
- `isNumber()` and `mergePicks()` utilities.
- `AxiosInterceptor` now serializes query-parameter information when logging
  request/response URLs.
- `ProviderService<T>.testAuth()`.
- `ProviderRawData.accessionIds` and
  `AxiosInterceptor.extractAccessionIds()`.
