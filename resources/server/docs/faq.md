# Tools for the bundled dashboard server

Use these links when a tool is missing from the dashboard. Run the check in the
same environment as the server and restart the server after changing PATH.

## Install Bash

[GNU Bash](https://www.gnu.org/software/bash/) is available from Linux package
managers and included with Git for Windows. Check with `bash --version`.

## Install Git

Choose the [Git installer for your OS](https://git-scm.com/downloads).
Check with `git --version`.

## Install gh

Install the [GitHub CLI](https://cli.github.com/) separately from Git.
Check with `gh --version`.

## Install Node

Use a supported [Node.js](https://nodejs.org/en/download) release meeting the
server's minimum of 22.19.0. CI uses Node 24 and 26. Check with `node --version`.

## Install zrok

Use the [zrok getting started guide](https://docs.zrok.io/) for your system.
Check with `zrok version`.

## Install ngrok

Choose the [ngrok agent for your OS](https://ngrok.com/download).
Check with `ngrok version`.

## Install Tailscale

Choose the [Tailscale client for your OS](https://tailscale.com/download).
Check with `tailscale version` where the CLI is available.

## Install ZeroTier

Choose the [ZeroTier client for your OS](https://www.zerotier.com/download/).
Check with `zerotier-cli -v`.
