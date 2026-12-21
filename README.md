# claude-plugins

Yuri's Claude Code plugins, written as TypeScript hooks modules ("mods").
One plugin per feature; this repo is also a plugin marketplace named `yurifrl`.
Most are ports of modules from [pi-yuri-extensions](https://github.com/yurifrl/pi-yuri-extensions).

| Plugin | What it does |
| --- | --- |
| `aws` | `/aws login [profiles...]` runs `aws sso login --no-browser` per profile and opens each SSO URL in that profile's Chrome profile; progress shows above the prompt |
| `session-id` | `session_id` tool (`mcp__session-id__session_id`) that returns the current session id |
| `respond` | `/respond` picks a past assistant message and loads it into the prompt; `/respond N` loads the Nth latest directly |
| `save` | `/save [name] [description="..."]` registers the current session via `cly as save` (provider `claude`), named after its `/rename` or auto title by default; never starts a turn |
| `omp-claude-agent` | Drive the real omp TUI: `open` it in a herdr tab inside Tern or `attach` to a running one, `send` prompts, and get woken when its turns end (`mcp__omp-claude-agent__*`); `/omp-claude-agent install` makes every omp attachable. Also an omp extension; see its README |

## Layout

```
.claude-plugin/marketplace.json   # lists every plugin by relative path
plugins/<name>/
  .claude-plugin/plugin.json      # manifest (+ userConfig options)
  hooks/hooks.json                # { "modules": ["./register.ts(x)"] }
  hooks/register.ts(x)            # export const register: Register = (on, options) => { ... }
  types/index.d.ts                # $.state contract, when the plugin keeps state
  skills/<name>/SKILL.md          # a skill the plugin ships, when it has one
```

## Install (declarative, from dotfiles)

In `~/.claude/settings.json`:

```jsonc
"extraKnownMarketplaces": {
  "yurifrl": { "source": { "source": "directory", "path": "/Users/yuri/DotFiles/submodules/claude-plugins" } }
},
"enabledPlugins": { "aws@yurifrl": true, "session-id@yurifrl": true, "respond@yurifrl": true, "save@yurifrl": true, "omp-claude-agent@yurifrl": true },
"pluginConfigs": {
  "aws@yurifrl": { "options": { "profiles": ["nsx"], "chromeProfiles": ["nsx=Profile 3"] } }
}
```

A directory marketplace is read in place: edit a plugin here, run `/reload-plugins`.

`omp-claude-agent` has an omp half too; its declarative install is one symlink into `~/.omp/agent/extensions` (see `plugins/omp-claude-agent/README.md`). DotFiles carries it as `home/.omp/agent/extensions/omp-claude-agent`.

Elsewhere: `/plugin install <name> --marketplace yurifrl/claude-plugins`.

## Develop

```sh
claude plugin validate plugins/<name>
claude --plugin-dir plugins/<name>     # hot-reloads on save
tsc -p plugins/<name>                  # after the engine has loaded it once (lays .claude-plugin/types)
```
