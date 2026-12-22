# Security Policy

This is the default security policy for every public repository in the Krova Cloud organization. A repository with its own `SECURITY.md` follows that file instead.

## Supported versions

Security fixes are applied to the **latest published version** of each package or release. Please upgrade to the latest before reporting.

## Reporting a vulnerability

If you find a security vulnerability in any of our repositories, or in Krova Cloud itself, please tell us before you tell anyone else, and report it **privately**. Do **not** open a public GitHub issue, discussion or pull request.

Email **security@krova.cloud** with:

- The affected repository, package or service, and the version.
- A description of the issue and its potential impact.
- Steps to reproduce (a minimal proof of concept is ideal).

We'll acknowledge your report and keep you updated while we fix it. Please give us a reasonable window to fix the issue before you publish anything. Once a fix is out, we're happy to credit you if you'd like.

The Krova Cloud platform security policy is at [krova.cloud/security](https://krova.cloud/security).

## Good-faith research

We will not pursue legal action against researchers who act in good faith. Test only against your own account and your own Cubes, don't access, modify or destroy anyone else's data, and don't degrade the service for other customers.

## Scope

In scope: the source and published artifacts of our public repositories, and the Krova Cloud platform and API.

Out of scope: vulnerabilities in third-party dependencies. Please report those upstream, though we appreciate a heads-up.

## Handling API keys and secrets

Krova Cloud API keys (`kro_...`) grant access scoped to a Space, or to one Cube in it. Treat them as secrets:

- Never commit keys to source control or embed them in client-side or browser bundles.
- Load keys from environment variables or a secrets manager.
- Rotate a key immediately if you suspect it has been exposed.

Never paste an API key, a token or a config file that holds one into an issue, pull request or log attachment. If a secret was exposed, **revoke it first** and say so in your report.
