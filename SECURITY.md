# Security Policy

This repository holds the public setup files and client manifests for the Global Database
MCP server. The server itself is hosted at `https://mcp.globaldatabase.com/mcp`; there is
nothing in this repository that runs on your machine beyond the client configuration.

## Reporting a vulnerability

Please report security issues privately by email to **office@globaldatabase.com** with the
subject line `Security report: MCP server`. Do not open a public GitHub issue for a
suspected vulnerability.

Include what you can of the following:

- the affected component (MCP endpoint, OAuth flow, a client manifest in this repository)
- steps to reproduce, or a proof of concept
- the impact you observed

We acknowledge reports within 3 business days and keep you informed while we investigate
and fix the issue. We ask that you give us reasonable time to remediate before any public
disclosure.

## Scope

- `https://mcp.globaldatabase.com/mcp` and its OAuth 2.1 endpoints
  (`/.well-known/oauth-protected-resource/mcp`, `/.well-known/oauth-authorization-server`)
- The manifests and configuration files in this repository

The server uses OAuth 2.1 with PKCE and dynamic client registration. No credentials are
stored in this repository or in the client configurations it ships.
