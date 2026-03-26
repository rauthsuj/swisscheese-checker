# SwissCheese Review Context

## About
AWS Greengrass Nucleus — the core runtime for AWS IoT Greengrass. It provides device-side orchestration of deployments and lifecycle management for Greengrass components and applications. Think of it as a combination of `make`, a lightweight pub/sub system, and a hierarchical key-value config store that continuously adapts to configuration changes.

## Architecture
```
GreengrassSetup (easysetup)
  → Kernel (lifecyclemanager)
    → KernelLifecycle → KernelCommandLine
    → Configuration (config) ← hierarchical key-value store with YAML/JSON/transaction log serialization
    → Context (dependency) ← dependency injection framework
    → GreengrassService / GenericExternalService ← service lifecycle FSM
    → DeploymentService (deployment)
      → IotJobsHelper / ShadowDeploymentListener ← cloud deployment sources
      → DefaultDeploymentTask → ComponentManager → ComponentStore
      → DependencyResolver → KernelConfigResolver → DeploymentConfigMerger
    → IPCEventStreamService (ipc)
      → RpcServer → EventStreamRPCServiceHandler
      → AuthenticationHandler / AuthorizationHandler
      → GreengrassCoreIPCService ← generated IPC operations
    → MqttClient (mqttclient) ← IoT Core connectivity (MQTT 3.1.1 & 5)
    → TokenExchangeService (tes) ← IAM credential vending via IoT role alias
    → SecurityService (security) ← TLS, key management
    → FleetStatusService (status) ← device health reporting
    → TelemetryAgent (telemetry) ← metrics collection and publishing
    → AuthorizationModule (authorization) ← policy-based IPC access control with WildcardTrie matching
```

## Review Priorities
- **Backward compatibility** — This is a public SDK/runtime. Never break public APIs, types, or fields in minor/patch versions. See `COMPATIBILITY.md` for the full policy.
- **Security** — IPC authentication/authorization, TLS handling, credential management (TES), and file permissions are critical paths. Any changes here need extra scrutiny.
- **Concurrency correctness** — Heavy use of `CompletableFuture`, `AtomicBoolean`, `CAS` operations, and concurrent data structures throughout lifecycle management and deployment. Watch for race conditions.
- **Service lifecycle state machine** — State transitions in `Lifecycle.java` and `GreengrassService.java` are complex. Changes must preserve the FSM invariants.
- **Configuration merge logic** — `DeploymentConfigMerger` and `KernelConfigResolver` handle merging cloud deployments into local config. Incorrect merges can brick devices.
- **Resource cleanup** — `AutoCloseable` patterns, CRT native resource management (`ServerListener`, `ServerTlsContext`, `ServerBootstrap`). Leaks cause device instability.

## Known Patterns (don't flag these)
- Lombok annotations (`@Getter`, `@Setter`, `@Builder`, etc.) — generated code won't appear in source
- `@SuppressWarnings` on certain classes — intentional for framework-level code
- Large classes like `Kernel.java`, `DeploymentService.java`, `MqttClient.java` — these are core orchestrators, size is expected
- `GenericExternalService` shell execution — intentional design for running external component lifecycle scripts
- Transaction log replay for config reconstruction — this is the config persistence mechanism, not a code smell
- SpotBugs exclusions in `codestyle/findbugs-exclude.xml` — reviewed and accepted

## Tech Stack
- **Language**: Java 8+ (compiled with JDK 8 compatibility)
- **Build**: Maven, with custom assembly for distribution
- **Key Libraries**: AWS SDK v2 (2.28.x), AWS CRT (event stream RPC), Jackson (YAML/JSON), Lombok, semver4j, javax.inject
- **Testing**: JUnit 5, Mockito 4, Hamcrest, JMH (benchmarks)
- **Static Analysis**: Checkstyle, PMD, SpotBugs
- **Platforms**: Linux, macOS, Windows (cross-platform lifecycle scripts in `conf/recipe.yaml`)
- **IPC**: AWS Event Stream RPC over Unix domain sockets / TCP
- **Cloud Integration**: AWS IoT Core (MQTT), IoT Jobs, IoT Shadow, Greengrass V2 API, STS (via TES)
