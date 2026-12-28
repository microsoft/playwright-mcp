# Security model

Check your report against the list below, and against the [list of Playwright](https://github.com/microsoft/playwright/blob/main/SECURITY_MODEL.md), before you send it to MSRC (see [SECURITY.md](SECURITY.md)). A report that matches an item is not a vulnerability, and we close it as "by design". The lists apply to Playwright CLI too.

## Not a vulnerability

### The MCP client calls a tool

Playwright MCP is not a security boundary. The MCP client and its model are trusted, and each tool does what it says with the rights of the server. The MCP client must ask the user before it runs a tool.

Examples: a tool reads, writes or uploads a file; a tool acts on a page where the user is signed in; a tool with `readOnlyHint` changes a file; a test generator tool reads a seed file.

### Running code

`browser_run_code_unsafe` runs JavaScript in the server process, and `browser_evaluate` runs it in the page. Neither one is a sandbox.

Examples: an escape from `node:vm` through the prototype chain, for example `constructor.constructor`; access to `require` or `process`; page JavaScript that reads data of the page.

### Navigation

The tools go to the URLs that the client asks for. `--allowed-origins` and `--blocked-origins` guard against mistakes of the model, not against an attack.

Examples: SSRF to an internal host or a cloud metadata endpoint; a way around `--allowed-origins` or `--blocked-origins`, for example a redirect or `view-source:`.

### File access

The limit to the workspace roots and the output directory guards against mistakes of the model, not against an attack.

Examples: a symlink, a race, an encoded path or `_meta.cwd` that reaches a file outside of the workspace; a `file://` URL outside of the workspace.

### Secrets

`--secrets` hides secrets in tool results on a best-effort basis.

Examples: a secret shows after a page or a tool encodes or changes it.

### Prompt injection

Web pages are untrusted input to the model. The MCP client must stop the tool calls that they cause.

Examples: the text of a page, a snapshot, a console message or a WebMCP tool makes the model call a tool; a page spoofs the refs of a snapshot.

### Network access to the HTTP transport

The server listens on a non-loopback host, for example `--host 0.0.0.0` or a published port of the Docker image. It has no authentication. Restrict access to the port with your network configuration. `--allowed-hosts` is not access control.

Examples: tool calls without authentication; an endpoint that stops the server; a network client sends a `Host` header that `--allowed-hosts` accepts.

Not covered: a cross-site web page in the user's browser.

### Configuration

The configuration file, the secrets file, the command line and the environment variables are trusted.

Examples: prototype pollution through the configuration file; a configuration that turns off the file limit.

### The Docker image and the dev container

The container is the boundary. The dev container is a tool for contributors to this repo.

Examples: the Docker image runs Chromium with `--no-sandbox`; the dev container is privileged.

### A process on the same machine

The attacker runs a process on the machine, under any account.

Examples: a process connects to the relay of the Playwright Extension or reads its token; a process reads the browser profile.

Not covered: a cross-site web page in the user's browser.
