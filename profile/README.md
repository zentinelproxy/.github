<p align="center">
  <a href="https://zentinelproxy.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zentinelproxy/design/main/marks/readme/zentinel-dark.webp">
      <img alt="Zentinel: Built to guard the free web." src="https://raw.githubusercontent.com/zentinelproxy/design/main/marks/readme/zentinel-light.webp">
    </picture>
  </a>
</p>

<h3 align="center">A security-first reverse proxy built to guard the free web</h3>

<p align="center">
  <a href="https://zentinelproxy.io">Website</a> &middot;
  <a href="https://docs.zentinelproxy.io">Docs</a> &middot;
  <a href="https://zentinelproxy.io/playground/">Playground</a> &middot;
  <a href="https://registry.zentinelproxy.io">Agent registry</a> &middot;
  <a href="https://zentinelproxy.io/manifesto/">Manifesto</a>
</p>

<table align="center">
<tr>
<td><a href="https://github.com/zentinelproxy/zentinel"><img src="assets/tile-proxy.webp" alt="The proxy: routing, TLS, load balancing and caching" width="260"></a></td>
<td><a href="https://registry.zentinelproxy.io"><img src="assets/tile-agents.webp" alt="The agents: WAF, auth, bots and more" width="260"></a></td>
<td><a href="https://github.com/zentinelproxy/zentinel-modsec"><img src="assets/tile-modsec.webp" alt="The rule engine: the OWASP Core Rule Set in pure Rust" width="260"></a></td>
</tr>
<tr>
<td><a href="#sdks"><img src="assets/tile-sdks.webp" alt="The SDKs: write your own agent" width="260"></a></td>
<td><a href="https://github.com/zentinelproxy/zentinel-control-plane"><img src="assets/tile-control-plane.webp" alt="The control plane for a fleet of proxies" width="260"></a></td>
<td><a href="https://zentinelproxy.io/playground/"><img src="assets/tile-playground.webp" alt="The playground: test a configuration in the browser" width="260"></a></td>
</tr>
</table>

**Zentinel is a reverse proxy and API gateway written in Rust**, built on
Cloudflare's [Pingora](https://github.com/zentinelproxy/pingora). It does what
you run nginx, HAProxy or Envoy for (routing, TLS, load balancing, caching,
health checks) and moves everything risky out of the proxy: WAF, auth, bot
checks and custom logic run as **agents**, separate processes with their own
timeouts and failure modes.

```mermaid
flowchart LR
    C[Clients] --> Z
    subgraph Z[Zentinel]
        direction TB
        P[Routing · TLS · Load balancing · Caching]
    end
    Z --> U[Your services]
    Z <-. agent protocol v2 .-> A1[WAF]
    Z <-. agent protocol v2 .-> A2[Auth]
    Z <-. agent protocol v2 .-> A3[Your own agent]
```

**Why have a look**

- **A plugin can't take the proxy down.** Agents talk to the proxy over a
  versioned protocol (Unix socket or gRPC). A slow or crashing agent is cut off
  by its timeout and handled by its `failure-mode` (`closed` refuses, `open`
  passes); the dataplane keeps serving.
- **Configuration you can check before it runs.** One KDL file, validated by
  `zentinel test` and `zentinel lint`: wrong types, unknown keys and settings
  that would be silently ignored are errors or warnings, not surprises in
  production. A [converter](https://zentinelproxy.io/converter/) translates
  nginx, HAProxy, Traefik, Caddy and Envoy configs.
- **A WAF that runs the OWASP Core Rule Set without C.** The pure-Rust
  [ModSecurity engine](https://github.com/zentinelproxy/zentinel-modsec) passes
  97.7% of the CRS regression suite (5,063 of 5,184 cases); the libmodsecurity
  agent is there when you need the reference engine.
- **Ready for agent and model traffic.** Routes for MCP, A2A and LLM inference,
  with token rate limits and budgets, next to ordinary HTTP and gRPC.
- **The operational basics, explicit.** ACME certificates, configuration reload,
  bounded resources, Prometheus metrics and OpenTelemetry tracing, a Kubernetes
  Gateway API controller, and an SBOM and SLSA provenance with every release.

The mascot is a **shisa**, the guardian that sits at the gate in Okinawa: calm
for ordinary traffic, firm where a rule says so.

## Start here

**Run it.** Install, write a short config, and proxy your first service:

```bash
curl -fsSL https://get.zentinelproxy.io | sh
zentinel test -c zentinel.kdl   # validate
zentinel -c zentinel.kdl        # run
```

The [quick start](https://github.com/zentinelproxy/zentinel#quick-start) has
the config, and the [docs](https://docs.zentinelproxy.io/getting-started/) take
it from there.

**Try it without installing.** The [playground](https://zentinelproxy.io/playground/)
validates a configuration in your browser, and the
[converter](https://zentinelproxy.io/converter/) turns an nginx, HAProxy,
Traefik, Caddy or Envoy config into Zentinel's.

<p align="center">
  <a href="https://zentinelproxy.io/playground/"><img alt="The playground: a KDL configuration marked valid, next to a request builder." src="assets/playground.webp" width="720"></a>
</p>

**Extend it.** Add a WAF, authentication or any of the agents below with
`zentinel bundle install <agent>`, or write your own in Rust, Go, Python,
TypeScript, Kotlin, Elixir or Haskell with the [SDKs](#sdks).

## What we believe

From the [manifesto](https://zentinelproxy.io/manifesto/):

- **Infrastructure should be calm.** Clear limits, predictable timeouts, failure modes you can explain to another human.
- **Security must be explicit.** Every limit and decision is visible in configuration and observable in metrics and logs.
- **The edge is a boundary, not a battleground.** Step in only when necessary, and proportionally.
- **Complexity must be isolated.** The dataplane stays small; anything risky lives in agents, behind process boundaries.
- **The web is a commons.** Read the code, fork it, run it independently. No hidden control planes.

## The repositories

### Core

| Repository | What it does |
|---|---|
| [`zentinel`](https://github.com/zentinelproxy/zentinel) | The proxy: routing, TLS, load balancing, caching and the agent pipeline |
| [`zentinel-modsec`](https://github.com/zentinelproxy/zentinel-modsec) | Pure Rust ModSecurity rule engine with OWASP CRS compatibility |
| [`zentinel-convert`](https://github.com/zentinelproxy/zentinel-convert) | Converts nginx, HAProxy, Traefik, Caddy and Envoy configs to Zentinel KDL ([online](https://zentinelproxy.io/converter/)) |
| [`zentinel-control-plane`](https://github.com/zentinelproxy/zentinel-control-plane) | Fleet management for Zentinel proxies (Elixir/Phoenix) |
| [`zentinel-helm`](https://github.com/zentinelproxy/zentinel-helm) | Helm chart for running Zentinel on Kubernetes |
| [`pingora`](https://github.com/zentinelproxy/pingora) | Zentinel's Pingora fork, published as the `zentinel-pingora-*` crates |
| [`zentinel-hub`](https://github.com/zentinelproxy/zentinel-hub) | Deprecated Go fleet manager, superseded by `zentinel-control-plane` |
| [`zentinel-mcp-server`](https://github.com/zentinelproxy/zentinel-mcp-server) | Serves systems that do not speak MCP as MCP tools, behind a Zentinel MCP route |

### Agents

Each agent has a page in the [agent registry](https://registry.zentinelproxy.io) and installs with `zentinel bundle install <name>`.

<details>
<summary><b>Security agents</b>: WAF, ModSecurity and CRS, auth, bots, IP reputation, API and protocol protection</summary>

| Agent | What it does |
|---|---|
| [`auth`](https://github.com/zentinelproxy/zentinel-agent-auth) | JWT, API keys, Basic, OIDC, SAML, mTLS client certificates, Cedar authorization |
| [`waf`](https://github.com/zentinelproxy/zentinel-agent-waf) | Pure Rust WAF with its own detection rules and anomaly scoring |
| [`zentinelsec`](https://github.com/zentinelproxy/zentinel-agent-zentinelsec) | ModSecurity-compatible WAF that loads the OWASP CRS, built on `zentinel-modsec` (no C dependencies) |
| [`modsec`](https://github.com/zentinelproxy/zentinel-agent-modsec) | ModSecurity WAF through libmodsecurity bindings |
| [`denylist`](https://github.com/zentinelproxy/zentinel-agent-denylist) | Blocks requests by IP, CIDR range and pattern |
| [`ratelimit`](https://github.com/zentinelproxy/zentinel-agent-ratelimit) | Token bucket rate limiting; deprecated, use the rate limiting built into Zentinel |
| [`bot-management`](https://github.com/zentinelproxy/zentinel-agent-bot-management) | Bot detection and management |
| [`ip-reputation`](https://github.com/zentinelproxy/zentinel-agent-ip-reputation) | Checks client IPs against threat intelligence feeds and blocklists |
| [`ai-gateway`](https://github.com/zentinelproxy/zentinel-agent-ai-gateway) | Pattern-based prompt injection, jailbreak and PII checks for LLM API traffic |
| [`graphql-security`](https://github.com/zentinelproxy/zentinel-agent-graphql-security) | GraphQL query depth, complexity and introspection control |
| [`grpc-inspector`](https://github.com/zentinelproxy/zentinel-agent-grpc-inspector) | gRPC authorization, rate limiting and metadata inspection |
| [`websocket-inspector`](https://github.com/zentinelproxy/zentinel-agent-websocket-inspector) | WebSocket content filtering, schema validation and rate limiting |
| [`soap`](https://github.com/zentinelproxy/zentinel-agent-soap) | SOAP/XML validation, WSDL enforcement and XXE protection |
| [`mqtt-gateway`](https://github.com/zentinelproxy/zentinel-agent-mqtt-gateway) | Topic ACLs, client auth and payload inspection for MQTT over WebSocket |
| [`content-scanner`](https://github.com/zentinelproxy/zentinel-agent-content-scanner) | Malware scanning of request bodies with ClamAV |
| [`spiffe`](https://github.com/zentinelproxy/zentinel-agent-spiffe) | SPIFFE/SPIRE workload identity |
| [`policy`](https://github.com/zentinelproxy/zentinel-agent-policy) | Policy evaluation with Rego (OPA) and Cedar; experimental, not yet usable with Zentinel |
| [`audit-logger`](https://github.com/zentinelproxy/zentinel-agent-audit-logger) | Structured audit logging with PII redaction |

</details>

<details>
<summary><b>Extensibility and other agents</b>: Lua, JavaScript, WebAssembly, transforms, testing and resilience</summary>

| Agent | What it does |
|---|---|
| [`lua`](https://github.com/zentinelproxy/zentinel-agent-lua) | Custom request/response logic in Lua |
| [`js`](https://github.com/zentinelproxy/zentinel-agent-js) | Custom request/response logic in JavaScript (QuickJS) |
| [`wasm`](https://github.com/zentinelproxy/zentinel-agent-wasm) | Runs WebAssembly modules in the request pipeline (wasmtime) |
| [`transform`](https://github.com/zentinelproxy/zentinel-agent-transform) | URL rewrites, header changes and JSON body transforms |
| [`image-optimization`](https://github.com/zentinelproxy/zentinel-agent-image-optimization) | On-the-fly JPEG/PNG to WebP/AVIF conversion with caching |
| [`api-deprecation`](https://github.com/zentinelproxy/zentinel-agent-api-deprecation) | `Deprecation`/`Sunset` headers, redirects and blocking for retired endpoints |
| [`mock-server`](https://github.com/zentinelproxy/zentinel-agent-mock-server) | Configurable stub responses for testing |
| [`chaos`](https://github.com/zentinelproxy/zentinel-agent-chaos) | Controlled fault injection for resilience testing |

</details>

### SDKs

Build your own agent against agent protocol v2 ([protocol docs](https://docs.zentinelproxy.io/agents/v2/)).

| Language | Repository |
|---|---|
| Rust | [`zentinel-agent-rust-sdk`](https://github.com/zentinelproxy/zentinel-agent-rust-sdk) |
| Go | [`zentinel-agent-go-sdk`](https://github.com/zentinelproxy/zentinel-agent-go-sdk) |
| Python | [`zentinel-agent-python-sdk`](https://github.com/zentinelproxy/zentinel-agent-python-sdk) (install from the repository; not on PyPI) |
| TypeScript | [`zentinel-agent-typescript-sdk`](https://github.com/zentinelproxy/zentinel-agent-typescript-sdk) |
| Kotlin | [`zentinel-agent-kotlin-sdk`](https://github.com/zentinelproxy/zentinel-agent-kotlin-sdk) |
| Elixir | [`zentinel-agent-elixir-sdk`](https://github.com/zentinelproxy/zentinel-agent-elixir-sdk) |
| Haskell | [`zentinel-agent-haskell-sdk`](https://github.com/zentinelproxy/zentinel-agent-haskell-sdk) |

### Sites and tooling

| Repository | What it does |
|---|---|
| [`zentinelproxy.io`](https://github.com/zentinelproxy/zentinelproxy.io) | The website, [zentinelproxy.io](https://zentinelproxy.io) |
| [`zentinelproxy.io-docs`](https://github.com/zentinelproxy/zentinelproxy.io-docs) | Versioned documentation, [docs.zentinelproxy.io](https://docs.zentinelproxy.io) |
| [`registry.zentinelproxy.io`](https://github.com/zentinelproxy/registry.zentinelproxy.io) | The agent registry, [registry.zentinelproxy.io](https://registry.zentinelproxy.io) |
| [`api.zentinelproxy.io`](https://github.com/zentinelproxy/api.zentinelproxy.io) | Static JSON API for agent registry and bundle metadata, used by `zentinel bundle` |
| [`design`](https://github.com/zentinelproxy/design) | Design tokens and marks shared by the sites |
| [`zentinel-bench`](https://github.com/zentinelproxy/zentinel-bench) | Benchmarks against Envoy, HAProxy and nginx ([results](https://zentinelproxy.io/benchmarks/)) |
| [`wafworth`](https://github.com/zentinelproxy/wafworth) | WAF-agnostic test suite with confusion-matrix metrics and multi-WAF comparison |
| [`.github`](https://github.com/zentinelproxy/.github) | This organization profile |

## Contributors

Zentinel is shaped by everyone who has sent a fix, a review or a release. Thank you.

<p>
<a href="https://github.com/raffaelschneider" title="raffaelschneider"><img src="https://github.com/raffaelschneider.png?size=96" width="48" height="48" alt="raffaelschneider"></a>&nbsp;<a href="https://github.com/dai-yamashita" title="dai-yamashita"><img src="https://github.com/dai-yamashita.png?size=96" width="48" height="48" alt="dai-yamashita"></a>&nbsp;<a href="https://github.com/phihos" title="phihos"><img src="https://github.com/phihos.png?size=96" width="48" height="48" alt="phihos"></a>&nbsp;<a href="https://github.com/Curious-r" title="Curious-r"><img src="https://github.com/Curious-r.png?size=96" width="48" height="48" alt="Curious-r"></a>&nbsp;<a href="https://github.com/PQCrypta" title="PQCrypta"><img src="https://github.com/PQCrypta.png?size=96" width="48" height="48" alt="PQCrypta"></a>&nbsp;<a href="https://github.com/xvchris" title="xvchris"><img src="https://github.com/xvchris.png?size=96" width="48" height="48" alt="xvchris"></a>&nbsp;<a href="https://github.com/timgoh0" title="timgoh0"><img src="https://github.com/timgoh0.png?size=96" width="48" height="48" alt="timgoh0"></a>&nbsp;<a href="https://github.com/Fizcko" title="Fizcko"><img src="https://github.com/Fizcko.png?size=96" width="48" height="48" alt="Fizcko"></a>&nbsp;<a href="https://github.com/trawor" title="trawor"><img src="https://github.com/trawor.png?size=96" width="48" height="48" alt="trawor"></a>&nbsp;<a href="https://github.com/ChrisJr404" title="ChrisJr404"><img src="https://github.com/ChrisJr404.png?size=96" width="48" height="48" alt="ChrisJr404"></a>&nbsp;<a href="https://github.com/DorianNiemiecSVRJS" title="DorianNiemiecSVRJS"><img src="https://github.com/DorianNiemiecSVRJS.png?size=96" width="48" height="48" alt="DorianNiemiecSVRJS"></a>&nbsp;<a href="https://github.com/TechnologyClassroom" title="TechnologyClassroom"><img src="https://github.com/TechnologyClassroom.png?size=96" width="48" height="48" alt="TechnologyClassroom"></a>
</p>

New here? The [open issues](https://github.com/zentinelproxy/zentinel/issues) are a good place to start, and the [contributing guide](https://zentinelproxy.io/contributing/) explains how changes are reviewed.

---

<p align="center">
  <sub>Part of <a href="https://zentinelproxy.io">Zentinel</a>, the security-first reverse proxy. The shisa guards the gate.</sub>
</p>
