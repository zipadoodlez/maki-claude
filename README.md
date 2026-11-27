<h1><img src="assets/claude-logo.svg" alt="Claude" width="40" align="absmiddle"> maki-claude</h1>

Use a Claude Pro or Max subscription in [maki](https://github.com/tontinton/maki).
The package adds a `claude` provider that logs in with the same OAuth flow as
Claude Code. A subscription token is accepted when the system prompt opens with
the Claude Code identity line as its own block, which maki sends as the
provider's system prefix; nothing else about the request has to change.

Fork of [bzzimmy/maki-claude](https://github.com/bzzimmy/maki-claude). This
copy grants no `env` access, sends no `x-cc-atis` experiment header, and keeps
two account slots. The OAuth scope set stays as upstream: Anthropic rejects
anything narrower for this client.

## Requirements

- maki 0.7.0 or newer
- `openssl` on `PATH`, used once per login
- A Claude Pro or Max subscription
- Linux or macOS

## Install

Add the package in `~/.config/maki/init.lua`:

```lua
maki.pack.add({
  { src = "https://github.com/zipadoodlez/maki-claude", version = "main" },
})
```

## Setup

```
maki auth login claude        # prints the URL and opens the browser
maki auth login claude        # paste the code the page shows
```

The first run stores the PKCE verifier and returns, because maki stops a plugin
hook that holds the Lua thread for five seconds and the browser round trip does
not fit in that. Approve the request, copy the code, then run the same command
again and paste it at the prompt. maki stores the tokens in its state directory
with mode 0600 and the plugin refreshes them on its own.

Run the same two steps for `claude-work`. The slots are independent, so log in
to one, the other, or both.

For a third account, add a row to `PROVIDERS` in `plugin/maki_claude.lua` and
its slug to `providers` in `plugin.toml`.

Pick a model with `/model`. The list comes from your subscription at runtime,
under the `claude/` and `claude-work/` prefixes, and the model you pick decides
which account the session uses. Like Claude Code, a model with a 1M context
window is offered only with it, for example `claude/claude-opus-5-5-1m`.

- `maki auth logout claude` and `maki auth logout claude-work` remove the
  stored tokens for that slot.
- maki's own usage display shows the subscription quota.

## Permissions

The package requests exactly what it calls: `net` for the API, the model list, and the
token endpoint at `api.anthropic.com`, and `run` to call `openssl` for the login PKCE
pair.

## Development

Clone the repository and run the checks from its root. The Rust tests load
the package through the real maki Lua host and need `cargo-nextest`.

```sh
git clone https://github.com/zipadoodlez/maki-claude.git
cd maki-claude
just check && just lint && just test
```
