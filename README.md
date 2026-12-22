# ArgusGlobe Releases

Official public distribution repository for **ArgusGlobe APM** downloadable binaries, agents, and helper scripts.

> All downloadable artifacts are published under **[GitHub Releases](https://github.com/linuxoftngl/argusglobe-releases/releases)**—no source code or binaries are stored in the `main` branch.

---

## Available Downloads

| Artifact | Tag Prefix | Description |
| :--- | :--- | :--- |
| **Go Zero-Code CLI (`argus-go-build`)** | `go/v*` | Compile-time instrumentation CLI for Go services (Linux, macOS, Windows) + `otelcol-argus-logs.yaml` |
| **Java Agent (`argusglobe-java-agent.jar`)** | `java/v*` | Zero-code Java agent for traces & correlated logs + `argus-agent.properties`, `argus-java.sh`, `argus-java.ps1` |

---

## Quick Install

### Go Zero-Code CLI (`argus-go-build`)

**Prerequisite:** Install `otelc` in your `PATH`:
```bash
go install go.opentelemetry.io/otelc/tool/cmd/otelc@latest
```

**Linux (x86_64):**
```bash
curl -fsSL -o /usr/local/bin/argus-go-build \
  https://github.com/linuxoftngl/argusglobe-releases/releases/download/go/v0.1.0/argus-go-build-linux-amd64
chmod +x /usr/local/bin/argus-go-build
```

**Linux (ARM64):**
```bash
curl -fsSL -o /usr/local/bin/argus-go-build \
  https://github.com/linuxoftngl/argusglobe-releases/releases/download/go/v0.1.0/argus-go-build-linux-arm64
chmod +x /usr/local/bin/argus-go-build
```

**macOS (Apple Silicon):**
```bash
curl -fsSL -o /usr/local/bin/argus-go-build \
  https://github.com/linuxoftngl/argusglobe-releases/releases/download/go/v0.1.0/argus-go-build-darwin-arm64
chmod +x /usr/local/bin/argus-go-build
```

**Windows (x86_64):**
Download `argus-go-build-windows-amd64.exe` from the [latest `go/v*` release](https://github.com/linuxoftngl/argusglobe-releases/releases).

**Usage:**
```bash
argus-go-build -o /usr/local/bin/<your-service-name> .
```

### Java Agent (`argusglobe-java-agent.jar`)

```bash
curl -fsSL -o /opt/argus/argusglobe-java-agent.jar \
  https://github.com/linuxoftngl/argusglobe-releases/releases/download/java/v0.1.0/argusglobe-java-agent.jar
```

```bash
ARGUS_SERVICE_NAME=<your-service-name> \
ARGUS_ENDPOINT=http://localhost:4318 \
java -javaagent:/opt/argus/argusglobe-java-agent.jar -jar /opt/app/<your-app>.jar
```

---

## Verify Checksums

Each release includes a checksum file (`SHA256SUMS.txt` or `*.sha256`):

```bash
# Linux / macOS
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

---

## Other ArgusGlobe SDKs

| Language / Platform | Package | Registry |
| :--- | :--- | :--- |
| **Python** | `argusglobe-apm` | PyPI (`pip install argusglobe-apm`) |
| **Node.js** | `@argusglobe/apm` | npm (`npm install @argusglobe/apm`) |
| **Browser RUM** | `@argusglobe/browser-rum` | npm (`npm install @argusglobe/browser-rum`) |
| **Go (Manual SDK)** | `github.com/linuxoftngl/argusglobe-apm-go` | Go Module Proxy (`go get github.com/linuxoftngl/argusglobe-apm-go`) |
