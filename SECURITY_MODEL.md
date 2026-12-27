# Security model of Playwright MCP

Playwright MCP gives an MCP client, and the model behind it, control of a browser with the rights of the user who runs the server. Playwright CLI (`playwright-cli`) uses the same tools, and this document applies to it too.

Playwright MCP is built on Playwright and follows the [security model of Playwright](https://github.com/microsoft/playwright/blob/main/SECURITY_MODEL.md). This document adds what is specific to MCP, and lists the reports that we close as "by design" without a fix. To report a vulnerability, see [SECURITY.md](SECURITY.md).

**Playwright MCP is not a security boundary.** Rely on the permissions of your MCP client: it must ask you before it runs a tool. See [MCP Security Best Practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices).

## What Playwright MCP protects

We treat these as vulnerabilities:

- **The server against web pages.** A cross-site web page in your browser cannot connect to the HTTP transport of the server or to the relay of the Playwright Extension.
- Everything in [What Playwright protects](https://github.com/microsoft/playwright/blob/main/SECURITY_MODEL.md#what-playwright-protects).

## What Playwright MCP trusts

A report that only crosses one of the lines below is not a vulnerability. We close it as "by design". We may still fix a gap as a regular bug.

### The MCP client

Each tool does what its description says, with the rights of the server. The MCP client, and the model that drives it, decides which tools to call and with which arguments. A report that a tool does what it says when the client calls it is not a vulnerability.

### Running code

`browser_run_code_unsafe` runs JavaScript in the server process. `browser_evaluate` runs JavaScript in the page. Neither one is a sandbox. `node:vm` does not isolate code, so an escape from it is expected.

### Navigation

`browser_navigate` and the other tools go to the URLs that the client asks for, also internal hosts and cloud metadata endpoints. `--allowed-origins` and `--blocked-origins` guard against mistakes of the model, not against an attack. A way around them is not a vulnerability.

### File access

By default, the tools read and write files only in the workspace roots and the output directory, and do not open `file://` URLs outside of them. This guards against mistakes of the model, not against an attack. A way around it, for example with a symlink, a race or an encoded path, is not a vulnerability. `--allow-unrestricted-file-access` turns the limit off.

### Secrets

`--secrets` hides the values of secrets in tool results on a best-effort basis. A page or a tool that changes a value so that it shows is not a vulnerability.

### Prompt injection

Web pages, and the tools that a page gives with WebMCP, are untrusted input to the model. When a page makes the model call a tool, the MCP client must stop it by asking you. Prompt injection is not a vulnerability of Playwright MCP.

### The HTTP transport

The HTTP transport has no authentication. By default it listens on `localhost`. When you give `--host 0.0.0.0`, or publish the port of the Docker image, every client that can reach the port controls the server, also the endpoints that stop it. Restrict access to the port with your network configuration. `--allowed-hosts` does not replace it.

### Configuration

The configuration file (`--config`), the secrets file, the command line and the environment variables are trusted, as in Playwright.

### The Docker image and the dev container

The Docker image runs Chromium without its sandbox, so that it runs with the default Docker settings. The container is the boundary. The dev container of this repo is a tool for contributors. It is not a part of the product.

### Local processes and other users of the machine

As in Playwright, there is no defense against other processes on the same machine, under any account. The Playwright Extension and its relay protect against web pages, not against local processes.

## Before you report

Show how an attacker gets the result without control of the MCP client, without a change to your configuration, without access to the port of the server, and without a process on your machine. A web page that only puts text in front of the model does not count. Name the line in [What Playwright MCP protects](#what-playwright-mcp-protects) that the attack crosses.
