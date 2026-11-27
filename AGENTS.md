# Repository Guidelines

## Project Overview

`unicorncrew-tech/sylius-comgate-plugin` integrates the Czech payment gateway
[Comgate](https://www.comgate.cz/) into Sylius 2.x as a **Payum gateway** named `comgate`. It implements
the standard redirect + server-to-server-webhook flow: the shopper is sent to a Comgate-hosted payment
page, then Comgate confirms the outcome both by redirecting the shopper back and by calling a webhook
("STATUS URL"). The plugin never trusts either callback's payload directly — it always re-verifies the
authoritative status via `Client::getStatus()`.

Architecture deliberately mirrors `sylius/paypal-plugin` and `sylius/mollie-plugin` (Payum gateway
factory + tagged actions), **not** the newer command-bus style used by `sylius/stripe-plugin`.

## Architecture & Data Flow

```
Sylius Capture/Notify controllers (Payum bundle, vendor)
        │
        ▼
ComgateGatewayFactory (src/Payum/ComgateGatewayFactory.php)
  registers: payum.api closure (→ ComgateApi) + 5 tagged actions
        │
        ├─ ConvertPaymentAction   Payment → array details, seeds status=NEW (once, before first Capture)
        ├─ CaptureAction          creates payment at Comgate, throws HttpRedirect to send shopper offsite;
        │                         on return, re-polls status instead of trusting the browser
        ├─ StatusAction           maps details['status'] (ComgateStatus::*) → Payum's canonical
        │                         GetStatusInterface mark*() calls → drives Sylius' payment state machine
        ├─ NotifyAction           webhook handler (payum_notify_do_unsafe/{gateway}); reads the JSON or form
        │                         body, looks up Payment by refId, re-fetches status from Comgate (never
        │                         trusts the webhook body)
        └─ RefundAction           Payum\Request\RefundPayment (Payment + amount) → Comgate refund API
        │
        ▼
Api\ComgateApi (thin wrapper around vendor comgate/sdk Client)
```

Admin refunds reach `RefundAction` through `Refund\ComgatePaymentRefunder` (resolves the payment's own
gateway from the `payum` registry and executes `RefundPayment`):

```
Sylius core payment "Refund" button ─► sylius_payment `refund` transition
        └─ Refund\RefundPaymentListener   full amount; runs before the transition, Comgate failure →
                                          UpdateHandlingException (transition aborted) + own error flash
sylius/refund-plugin (optional) ─► RefundPaymentGenerated event (sylius.event_bus, inside RefundUnits tx)
        └─ Refund\RefundPaymentGeneratedHandler   only when the refund method is Comgate; refunds the
                                          order's completed payment, then completes the RefundPayment;
                                          throwing rolls the whole refund back
```

The shared state store across every action is `Payment::$details` (an array persisted by Payum): keys
`status` (one of `ComgateStatus::{NEW,PENDING,AUTHORIZED,PAID,CANCELLED}`) and `trans_id` (Comgate's
transaction id — also the refId lookup key on the webhook side).

No new Doctrine entities/migrations exist; the plugin only adds services, actions, a form type, and the
admin Twig templates/hooks that render that form type.

## Key Directories

- `src/Api/` — `ComgateApiInterface` (the `payum.api` contract) + `ComgateApi` (wraps `comgate/sdk`'s
  `Client`). This is the only place that talks to Comgate over HTTP.
- `src/Payum/` — `ComgateGatewayFactory` (gateway bootstrap/config validation) and `ComgateStatus`
  (string-constant bag re-exporting `Comgate\SDK\Entity\Codes\PaymentStatusCode`, plus a synthetic `NEW`).
- `src/Payum/Action/` — the five `ActionInterface` implementations described above. Each has a matching
  `supports()` guard and starts `execute()` with `RequestNotSupportedException::assertSupports($this, $request)`.
- `src/Payum/Request/` — `RefundPayment`, a Payum `Refund` request that also carries the amount (Payum's
  own request has none; Comgate supports partial refunds).
- `src/Refund/` — admin refund entry points: `ComgatePaymentRefunder` (shared "is this a refundable
  Comgate payment" check + gateway dispatch), `RefundPaymentListener` (core `sylius_payment` refund
  transition, Symfony Workflow listener *and* winzou callback) and `RefundPaymentGeneratedHandler`
  (sylius/refund-plugin integration).
- `src/Form/Type/` — `ComgateGatewayConfigurationType`, the admin "gateway configuration" form
  (merchant/secret/test) shown when a payment method's gateway is set to `comgate`.
- `src/DependencyInjection/` — `UnicorncrewSyliusComgateExtension` (alias `unicorncrew_sylius_comgate`),
  loads `config/services.yaml`, plus `config/integrations/refund_plugin/services.yaml` only when
  `SyliusRefundPlugin` is in `kernel.bundles`. `Compiler\RegisterRefundPluginGatewayPass` appends `comgate`
  to `sylius_refund.supported_gateways` when that parameter exists. No `Configuration` class — there are
  no bundle-level config keys.
- `config/services/` — `payum.yaml` (gateway factory builder + 5 tagged actions, manual wiring,
  `autowire: false` except `NotifyAction`), `refund.yaml` (refunder + core refund transition listener,
  manual wiring) and `form.yaml` (form type, standard `autowire: true`).
- `config/integrations/` — optional-dependency wiring: `refund_plugin/services.yaml` (loaded by the
  extension, see above) and `winzou_state_machine.php` (imported by `config/config.yaml`; loads the
  `sylius_payment` refund callback only when `winzouStateMachineBundle` is enabled).
- `config/config.yaml` — **consumer-app-facing** config (imported by host apps, not just this plugin):
  imports `config/app/twig_hooks/**/*.yaml` and `config/integrations/winzou_state_machine.php`, whitelists
  `processing` as an allowed checkout payment state and adds an isolated `comgate` Monolog channel/handler.
- `config/app/twig_hooks/admin/payment_method/{create,update}.yaml` — `sylius_twig_hooks` hookables on
  `sylius_admin.payment_method.{create,update}.content.form.sections.gateway_configuration.comgate` (the
  hook Sylius dispatches per `gatewayConfig.factoryName`). Without them the config fields are never
  rendered and their `NotBlank` errors make the admin form fail with an invisible 422.
- `templates/` — Twig namespace `@UnicorncrewSyliusComgatePlugin`;
  `admin/payment_method/form/sections/gateway_configuration/{merchant,secret,test}.html.twig` render
  `hookable_metadata.context.form.gatewayConfig.config.*` (pattern copied from `sylius/paypal-plugin`).
- `translations/` — `messages.{en,cs}.yaml` for the gateway label + form field labels, `flashes.{en,cs}.yaml`
  for the refund failure flash.
- `tests/Unit/` — framework-free PHPUnit tests, one per class in `src/`.
- `tests/Functional/` — container-compilation smoke test, admin gateway configuration rendering test,
  core refund transition test and sylius/refund-plugin integration test (see Testing & QA).
- `tests/TestApplication/` — overlay for the shared `sylius/test-application` dev-dependency kernel
  (`bundles.php`, `.env`, `.env.test`; `refund_plugin/bundles.php` is the extra bundle list used only by
  `RefundPluginIntegrationTest`). Not a bespoke app.
- No `scripts/` directory exists — every command is a raw `composer`/`vendor/bin/*` invocation.

## Development Commands

```shell
composer install                                    # install deps (composer.lock is gitignored: a library, not an app)

php -d memory_limit=-1 vendor/bin/phpunit            # full suite (unit + functional); see Testing & QA for why -d memory_limit=-1
vendor/bin/phpunit --testsuite "Unicorncrew Sylius Comgate Plugin - Unit"        # unit only, no memory flag needed

vendor/bin/phpstan analyse -c phpstan.neon.dist      # static analysis, level 8, src/ only
vendor/bin/ecs check src/ tests/                     # coding standard (sylius-labs/coding-standard via ECS)
vendor/bin/ecs check src/ tests/ --fix               # auto-fix

composer validate --strict                           # composer.json sanity
composer run analyse                                 # validate + phpstan + ecs in one go
```

CI (`.github/workflows/build.yaml`) runs this exact sequence on PHP 8.2, 8.3, 8.4 and 8.5, with
`memory_limit=-1` baked into the PHP setup step (`shivammathur/setup-php`'s `ini-values`) rather than a
per-command flag.

## Code Conventions & Common Patterns

- **Every plugin-authored class is `final`.** No inheritance hierarchies within `src/`.
- **Naming suffixes**: `*Action` (Payum `ActionInterface`), `*Factory` (`GatewayFactory`), `*Status`
  (constant bags), `*Interface` (contracts), `*Api` (external-service adapters), `*Extension`/`*Plugin`
  (Symfony bundle plumbing), `*Type` (Symfony form types).
- **Error handling is deliberate and minimal, no custom exception classes**:
  - Every action's `execute()` opens with `RequestNotSupportedException::assertSupports($this, $request)`
    (fail-fast on gateway misconfiguration).
  - `CaptureAction` throws Payum's `LogicException` for a missing payment/order (programmer error).
  - `ComgateApi`'s constructor uses `Webmozart\Assert\Assert` for option validation (throws
    `Webmozart\Assert\InvalidArgumentException`).
  - `NotifyAction` uses **silent early-return** (no exception, no logging) for malformed/unrecognized
    webhook payloads — webhook callers can't be trusted and there's no way to surface an error back to
    Comgate anyway.
  - Refunds must **abort the state change they back** rather than record money that never moved:
    `RefundPaymentListener` rethrows Comgate SDK errors (`ApiException`, SDK `RuntimeException`) as Sylius'
    `UpdateHandlingException` (the resource controller then skips the transition); `RefundPaymentGeneratedHandler`
    lets them (and its `Webmozart\Assert` guards) propagate so the refund plugin's command transaction rolls back.
- **Never trust callback payloads.** Both `CaptureAction` (on return) and `NotifyAction` (webhook)
  re-fetch status via `ComgateApiInterface::getStatus()` instead of reading the browser query string or
  webhook body's own status field.
- **Manual DI wiring is the default for Payum services** (`config/services/payum.yaml` sets
  `autowire: false` project-wide for that file); the one exception is `NotifyAction`, which sets
  `autowire: true` specifically so its `Sylius\Component\Core\Repository\PaymentRepositoryInterface`
  constructor argument resolves via autowiring — do not wire that dependency by explicit service id
  string, autowiring is the only way it resolves in Sylius' compiled container.
- **Form services use standard Symfony defaults** (`config/services/form.yaml`:
  `autowire: true, autoconfigure: true, public: false`), the opposite of `payum.yaml`.
- **PHPStan**: `@param <ConcreteRequest> $request` docblocks narrow Payum's untyped `execute($request)`
  contract — this is intentional (matches paypal-plugin/mollie-plugin) and the resulting contravariance
  error is explicitly ignored per-path in `phpstan.neon.dist`. Don't "fix" that pattern by widening the
  docblock.

## Important Files

- `src/UnicorncrewSyliusComgatePlugin.php` — bundle entry point (`SyliusPluginTrait`, explicit
  `getContainerExtension()` override to pin the DI alias).
- `src/Payum/ComgateGatewayFactory.php` — where `merchant`/`secret`/`test` options are validated and the
  lazy `payum.api` closure builds `ComgateApi`.
- `src/Payum/Action/CaptureAction.php` — the `HttpRedirect` throw site (offsite redirect) and the
  re-poll-on-return branch.
- `src/Payum/Action/NotifyAction.php` — webhook entry point, `PaymentRepositoryInterface` lookup by
  `refId`.
- `config/services/payum.yaml` / `config/services/form.yaml` — all service wiring; there is no
  attribute-based (`#[AsTaggedItem]` etc.) service registration anywhere in this plugin.
- `config/config.yaml` — what a consuming app imports (see README "Installation" step 3); edit this, not
  `config/services.yaml`, when adding host-app-facing config.
- `phpstan.neon.dist`, `ecs.php`, `phpunit.xml.dist` — excluded from the distributed package via
  `.gitattributes` `export-ignore` (dev-only tooling, never shipped to Packagist consumers).
- `release-please-config.json` / `.release-please-manifest.json` — see Releasing below.

## Runtime/Tooling Preferences

- **PHP 8.2+** (CI matrix: 8.2–8.5). Composer package, no Node/JS toolchain, no `scripts/` wrappers.
- **Composer** is the only package manager; `composer.lock` is intentionally gitignored (library
  convention — Packagist/Composer resolve versions from git tags, not a lockfile or a `version` field).
- Dependency versions are pinned narrower than usual in a few spots to avoid known breakage: e.g.
  `symfony/var-exporter: ^7.4` (newer 8.x renamed a method Doctrine ORM's proxy factory still expects) and
  `extra.symfony.require: ^7.4`. Don't casually bump these without checking `sylius/test-application`
  compatibility.
- `comgate/sdk` floor is **`^1.9`**: 1.9 moved the SDK to Comgate's REST/JSON protocol (1.7/1.8 parse
  form-encoded `code=0&message=OK` bodies). Every SDK response fixture in `tests/` is JSON, so lowering the
  floor breaks the suite under `--prefer-lowest`.
- `sylius/refund-plugin` is **require-dev + `suggest` only**: everything touching `Sylius\RefundPlugin\*`
  lives in `RefundPaymentGeneratedHandler` / `config/integrations/refund_plugin/` and is only loaded when the
  bundle is enabled. Never reference refund-plugin classes from always-loaded services.
- Default branch is **`master`** (not `main`) — both CI workflows trigger on pushes to `master`.
- Commit messages MUST follow **Conventional Commits** (`feat:`, `fix:`, `chore:`, `docs:`, `test:`,
  `ci:`, `refactor:`, `style:`, `feat!:`/`BREAKING CHANGE:` footer for majors) — this is what drives
  `release-please`'s version bump and changelog, documented in README "Releasing".

## Testing & QA

- **PHPUnit 10.5**, two independent testsuites in `phpunit.xml.dist`: `Unit` (`tests/Unit`, no framework
  bootstrap) and `Functional` (`tests/Functional`, boots a real Sylius kernel).
- **Unit tests** construct Payum request objects directly (`Payum\Core\Request\{Capture,Notify,Convert}`,
  `Sylius\Bundle\PayumBundle\Request\GetStatus`) and mock `ComgateApiInterface` with PHPUnit's
  `createMock()`. To simulate real Comgate SDK responses without network calls, tests build the response
  wrapper chain bottom-up: `new Nyholm\Psr7\Response(200, [], json_encode([...]))` → `new
  Comgate\SDK\Http\Response(...)` → the specific SDK entity (`new PaymentCreateResponse(...)` /
  `PaymentStatusResponse(...)`). Follow this exact pattern for any new Comgate-response fixture (see
  `tests/Unit/Payum/Action/CaptureActionTest.php`).
- Sylius entities (`Payment`/`Order`/`Customer`) have no public `id` setter — tests use
  `\ReflectionProperty` to force it (see `createPayment()` helper in `CaptureActionTest`).
- Webhook simulation (`NotifyActionTest`) builds a real `Payum\Core\Gateway` with an inline anonymous
  `ActionInterface` that intercepts `GetHttpRequest` and injects fixture form fields or a JSON body — no
  HTTP layer involved.
- **Functional test** (`tests/Functional/ContainerCompilationTest.php`, extends `KernelTestCase`) is a
  container-compilation smoke test standing in for `bin/console debug:container`: it boots the kernel
  provided by `sylius/test-application` (extended via `tests/TestApplication/bundles.php` +
  `.env`/`.env.test`) and asserts the bundle is registered, the `comgate` Payum gateway factory is
  registered *and actually buildable*, all four action services resolve, the form type is registered, and
  `comgate` appears in the `sylius.gateway_factories` parameter. No database is queried (SQLite path
  configured but unused).
- **Admin form rendering test** (`tests/Functional/GatewayConfigurationFormRenderingTest.php`) builds a
  root form with only the real `GatewayConfigType` child (no DB — the full `PaymentMethodType` needs
  channels/locales), then renders Sylius' own `@SyliusAdmin/.../gateway_configuration.html.twig` with a
  hand-built `HookableMetadata` (prefix `sylius_admin.payment_method.{create,update}.content.form.sections`)
  and the admin form theme, and asserts the Comgate inputs, prefilled values and field-level errors.
- **Refund transition test** (`tests/Functional/PaymentRefundTransitionTest.php`) applies the real
  `sylius_payment` `refund` transition through `sylius_abstraction.state_machine` on in-memory entities,
  with only the `payum` registry replaced in the test container, and asserts the refund reaches the
  gateway / a Comgate failure keeps the payment `completed`.
- Executing a request through a **real** Payum gateway with a Sylius `Payment` *entity* as model triggers
  Payum's Doctrine `StorageExtension` (persist + flush → needs a DB). Functional tests that go through a
  built gateway use a `PaymentInterface` mock as the model instead (see
  `ContainerCompilationTest::testTheComgateGatewayExecutesRefunds`).
- **Refund plugin integration test** (`tests/Functional/RefundPluginIntegrationTest.php`) boots a second
  kernel with sylius/refund-plugin enabled by overriding `$_SERVER` `TEST_APP_BUNDLES_PATH`,
  `CONFIGS_TO_IMPORT` and `APP_CACHE_DIR` (own cache dir, otherwise the cached plain-test container is
  reused) in `setUp()`, restored in `tearDown()`. It asserts Comgate methods are offered by the refund
  plugin's own refund-method provider and that `RefundPaymentGenerated` on `sylius.event_bus` reaches the
  gateway and completes the refund payment (repositories/Payum/applier replaced in the test container).
- **Compiling the real Sylius container needs more than PHP's default 128M CLI `memory_limit`** — always
  run the full suite as `php -d memory_limit=-1 vendor/bin/phpunit`, or scope to
  `--testsuite "Unicorncrew Sylius Comgate Plugin - Unit"` if you don't need the container boot.
  A new PR or test that mysteriously "hangs"/OOMs is almost certainly this.
- Test naming: `final class <Subject>Test extends TestCase`, methods `testIt<BehaviorDescription>(): void`
  (behavior-first, never bare `testExecute`), private `createXxx()` helper factories for fixtures,
  `@dataProvider` static methods yielding `'description' => [...]` for table-driven cases (see
  `StatusActionTest::statusMappingProvider`).
- No Behat/browser-level tests ship with this plugin (mentioned explicitly in README) — coverage stops at
  the container/unit level.
