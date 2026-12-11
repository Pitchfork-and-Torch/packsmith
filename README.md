# Packsmith

A zero-dependency Grok Bot / Agent plugin (stdio MCP server + one skill) that installs and manages **skill packs** for Grok Bots. It moves the capacity limit off the install template and onto a hash-pinned pack you host yourself, so a bot can carry far more skills than the template size cap allows, and it does not depend on the `UpdateSkill` tool.

Homepage: https://bots.jonbailey.xyz
Source: https://github.com/Pitchfork-and-Torch/packsmith

A **skill** is installed by writing `<workflows>/<slug>/SKILL.md` (markdown with `name` + `description` frontmatter). The default workflows root is `/home/box/agent-data/workflows`, overridable with `PACKSMITH_ROOT` (used by the tests so they never touch the real dir).

## Install

Requires Node.js 18 or newer. There are no runtime dependencies.

```bash
git clone https://github.com/Pitchfork-and-Torch/packsmith.git
cd packsmith
npm test
node src/server.js
```

`npm test` runs `node --test` (unit tests plus live tests against the published example packs). `node src/server.js` speaks MCP over stdin and stdout. `mcp.json` is the Agent Plugins config (`${PLUGIN_ROOT}`). `mcp.cursor.json` is the Cursor config (`${CURSOR_PLUGIN_ROOT}`).

## Data shapes
- **Pack**: `{ "version"?: string, "skills": { "<kebab-slug>": "<SKILL.md text>" } }`. A legacy flat map `{ "skills/<slug>/SKILL.md": "<text>" }` (or `{ "<slug>": "<text>" }`) is also accepted.
- **Manifest** (`<workflows>/.packsmith.json`): `[{ url, sha256, version, skills[], installedAt, sealed? }]`.

## Tools
| Tool | What it does |
|------|--------------|
| `install_pack(url, sha256, overwrite=false)` | Fetch pack JSON, verify sha256, validate, write each skill. Per-skill status. |
| `build_pack(names, version?, outPath?)` | Bundle installed skills into a pack JSON file; returns sha256. |
| `seal_pack(names \| skillsDir, passphrase, outPath?)` | Encrypt skills into an openssl-compatible `.enc` blob; returns sha256. |
| `unseal_pack(url, sha256, passphrase, overwrite=false)` | Fetch + verify + decrypt + install. |
| `list_packs()` | List tracked packs from the manifest. |
| `update_packs(trust=false, overwrite=true)` | Re-fetch each tracked URL; report `up-to-date` / `update-available`. `trust:true` applies a plain pack. A sealed pack is left unchanged; run `unseal_pack` with the new sha256. |

**Content is never executed.** Packs are data: Packsmith only writes SKILL.md text.

If a skill file already exists and its text differs, `overwrite:false` writes nothing and does not update the manifest. Pass `overwrite:true` to replace those files. An unchanged file can be skipped while the rest of the pack is still installed.

## Encryption format
`seal_pack`/`unseal_pack` are byte-compatible with:
```
openssl enc -aes-256-cbc -pbkdf2 -iter 200000 -pass env:PASS
```
(`Salted__` + 8-byte salt + AES-256-CBC, key/iv via PBKDF2-SHA256, 200k iterations). Pass the passphrase via env `PACKSMITH_PASSPHRASE` (preferred) or the `passphrase` arg. It is never logged or returned.

## Safety
- https-only (set `PACKSMITH_ALLOW_HTTP=1` for tests), optional host allowlist via `PACKSMITH_ALLOWED_HOSTS`.
- Slugs are kebab-case only, which blocks path traversal. Frontmatter must contain `name` and `description`.
- Size limits: `PACKSMITH_MAX_PACK_BYTES` (1 MiB), `PACKSMITH_MAX_SKILL_BYTES` (64 KiB), `PACKSMITH_MAX_SKILLS` (100).
- No network beyond the exact URL given; redirects are not followed. sha256 mismatch = refuse, no write.

## Publishing a pack (user-side)
1. `build_pack(["my-skill-a","my-skill-b"], "1")` → a pack JSON file + sha256.
2. Upload the JSON to any static host, for example **Cloudflare Pages**, GitHub Pages, S3, or your bot hub.
3. Share the URL + sha256. Recipients run `install_pack(url, sha256)`. For a private drop, `seal_pack` first and share the passphrase out of band; recipients run `unseal_pack`.

## Layout
```
plugin.json  mcp.json  mcp.cursor.json  package.json
README.md  LICENSE  SUBMISSION.md
src/core.js  src/server.js
skills/packsmith-guide/SKILL.md
test/unit.test.js  test/live.test.js
assets/logo.svg  assets/logo.png
```

## Transport note

Packsmith ships as a local **stdio** MCP server (`node src/server.js`, zero dependencies). `mcp.json` follows the Agent Plugins standard (`${PLUGIN_ROOT}`); `mcp.cursor.json` is the Cursor variant (`${CURSOR_PLUGIN_ROOT}`). Hosts that only accept remote (HTTP/SSE) MCP servers will need a hosted endpoint; that is not provided yet.

## License

MIT
