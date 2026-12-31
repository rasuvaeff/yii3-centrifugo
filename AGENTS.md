# AGENTS.md — yii3-centrifugo

Guidance for AI agents working on this package. Read before changing code.

## What this is

Centrifugo v6 integration for Yii3. Three surfaces: `CentrifugoClient` (full OSS HTTP API), `ConnectionTokenIssuer`/`SubscriptionTokenIssuer` (HMAC JWT), and PSR-15 proxy actions (`ConnectAction`, `SubscribeAction`, `PublishAction`, `RefreshAction`, `SubRefreshAction`, `RpcAction`).

Namespace: `Rasuvaeff\Yii3Centrifugo`. Targets Centrifugo **v6** only.

## Golden rules

1. **Verification is mandatory.** Never claim "done" without a fresh green `composer build`. "Should work" does not count.
2. **No suppressions.** No `@psalm-suppress`, no baseline. Fix the root cause.
3. **Centrifugo v6 only.** Wire format (proxy envelope, JWT claims, API paths) changed between majors. Do not add v3/v4/v5 compatibility shims.
4. **Preserve the public contract.** Update README + tests with any API change.
- **CI steps live in [`rasuvaeff/ci`](https://github.com/rasuvaeff/ci).** The
  workflows here keep the jobs, their names and the PHP matrix, and call
  `rasuvaeff/ci/<action>@v1`. Fix a step there, not here. Job names are
  required checks and `release.yml` looks them up: do not rename them. Any
  other `uses:` must reference a 40-char commit SHA with a `# vN` comment.
  Verify with `zizmor --persona=auditor .github/`.

## Commands

No PHP/Composer on the host — run in Docker via the `composer:2` image.

```bash
docker run --rm -v "$PWD":/app -w /app composer:2 composer build
docker run --rm -v "$PWD":/app -w /app composer:2 composer cs:fix
docker run --rm -v "$PWD":/app -w /app composer:2 composer psalm
docker run --rm -v "$PWD":/app -w /app composer:2 composer test
docker run --rm -v "$PWD":/app -w /app composer:2 composer release-check
```

Or with Make:

```bash
make build
make cs-fix
make psalm
make test
make test-coverage
make mutation
make release-check
```

## Invariants & gotchas

- **Proxy response is always HTTP 200.** Centrifugo reads `{"result":{}}`, `{"error":{"code":N,"message":"..."}}`, or `{"disconnect":{"code":N,"reason":"..."}}` from the body. HTTP 4xx/5xx are treated as hard failures by Centrifugo. The one deliberate exception is `ProxySecretMiddleware`: its 403 is a refusal *before* the action for a caller without the shared secret, never a proxy reply. Keep it fail-closed (empty secret = constructor exception).
- **Handler interfaces are NOT bound in `config/di.php`.** The application binds `ConnectProxyHandler::class => AppHandler::class`. Never add handler bindings to the package di.php — `ConfigWiringTest::diKeysDoNotOverlapHandlerInterfaces` enforces this.
- **ProxyError code: 400–1999. ProxyDisconnect code: 4000–4999.** Validated in constructors.
- **Params are validated in `src/Internal/Params.php`, per consuming definition.** `config/di.php` only calls it (it is not covered by cs/psalm/testo). The client checks `api_url`/`api_key`, the issuers check `token_hmac_secret` (≥ 32 bytes) and `token_ttl` (> 0) — never validate a key in a definition that does not use it: the shipped defaults have an empty secret, and a publish-only app must still resolve the client. Empty `api_key` is valid (`api_insecure`). Messages name the key, never the value.
- **PSR-18 client comes from the app.** `CentrifugoClient` is transport-agnostic; no guzzle/curl in `require`.
- Code: `declare(strict_types=1)`, `final readonly class`, `#[\Override]`, explicit types.
- `examples/` is part of the public contract: keep scripts runnable and update `examples/README.md` when example usage changes.

## When you finish

- Update `README.md` (and `examples/` if usage changed); update `CHANGELOG.md` when releasing.
- Re-run `composer build`; if the change affects public API or release safety, also run `make release-check`. Paste the output.
