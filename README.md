# RequestBridge

English | [简体中文](README.zh-CN.md)

RequestBridge is a local, browser-based HTTP request parser and command
converter. It starts with browser **Copy as cURL** input and is intended to grow
into a bridge between common download clients, shells, and operating systems.

## Current Status

The current version can:

- Parse multiline `Copy as cURL (bash)` commands.
- Extract the real URL, Cookie, Referer, User-Agent, method, and headers.
- Generate a resumable Linux `nohup curl` download command.
- Preserve useful extra headers while filtering unsafe transport headers.
- Generate log, file-size, process-status, stop, and cleanup commands.
- Safely quote spaces, Unicode, parentheses, and apostrophes for POSIX shells.
- Work without site-specific adapters for ordinary Cookie-authenticated downloads.

Everything runs locally in the browser. The page has no external dependencies,
does not upload pasted data, and uses a Content Security Policy that blocks
network requests from page scripts.

## Planned Features

- Parse browser `Copy as cURL` in more shell dialects.
- Convert cURL to `wget`, `aria2c`, and PowerShell.
- Convert between cURL, wget, aria2c, and PowerShell command formats.
- Convert Windows cURL commands to Linux Bash.
- Detect filenames automatically from URLs and request metadata.
- Remove unnecessary headers automatically with an explainable header report.
- Display Cookie, Referer, User-Agent, Authorization, and other sensitive fields
  separately.
- Warn before copying commands containing Cookie or Authorization credentials.
- Switch generated output between single-line and multiline formats.
- Generate `nohup aria2c` background commands with log redirection.
- Generate `screen` and `tmux` launch, inspect, and stop commands.
- Extract the final download URL from noisy browser requests.

## Usage

Open `index.html` in a modern browser, paste a real file request copied from
browser DevTools, enter a destination directory and filename, then generate and
copy the commands.

Do not commit or share real cookies, account tokens, bearer tokens, or private
download URLs.

## Scope

RequestBridge is designed for ordinary HTTP(S) download requests that can be
reproduced with URL, Cookie, Referer, User-Agent, and headers. It does not bypass
DRM, CAPTCHA, JavaScript challenges, expiring signatures, or IP-bound access
controls.

