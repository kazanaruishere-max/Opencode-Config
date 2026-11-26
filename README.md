# Opencode-Config

Backup & restore kit untuk setup [opencode](https://opencode.ai) saya — charter (AGENTS.md), instructions, skills, commands, prompts, docs, dan struktur config. **Tanpa MCP & provider** — keduanya didokumentasikan di README ini saja, jadi kamu bebas pakai provider/MCP versimu sendiri.

## Struktur

```
├── opencode.json                 # config inti (tanpa mcp/provider) — 2 mode warna, 30 agents
├── AGENTS.md                     # Expert Operating Charter + Blok Accountability (WAJIB, 218 lines)
├── instructions/                 # always-on (INSTRUCTIONS, BROWSER-TOOLS, PUTERJS, NO-SLOP — anti-detection + code-quality)
├── commands/                     # slash commands (/plan, /tdd, /verify, /code-review, /security, ...)
├── prompts/agents/               # prompt template per-agent (planner, code-reviewer, pentest, researcher, ...)
├── agents/                       # ~232 subagent definition project-level (.md, community pack)
├── skills/                       # skill kurasi (tdd-workflow, security-review, graphify, no-ai-slop, ...)
├── skills-custom/ctf/            # [arsip] 8 skill CTF Miscellaneous custom (MIT) — restore: docs/ctf-mode-restore.md
├── wsl/                          # wrapper WSL Kali: kali-bash.cmd + kali-bash.ps1
├── examples/ctf-project/         # [arsip] opencode.json shell override (otak Windows → tangan Kali)
└── docs/
    ├── cybersecurity-catalog.md  # katalog 188 skill + workflow 8 kategori (on-demand)
    └── setup-wsl-kali.md         # installer WSL Kali native (manusia & agent)
```

## Restore

1. Clone repo ini, copy seluruh isi ke `~/.config/opencode/` (Windows: `C:\Users\<kamu>\.config\opencode\`).
2. Pasang provider sendiri (lihat section **Providers** di bawah) — config mereferensikan model di bawah provider ID `9router`.
3. (Opsional) Install 180 skill cybersecurity:
   ```bash
   git clone https://github.com/mukul975/Anthropic-Cybersecurity-Skills ~/.agents/skills/cybersecurity
   ```
   lalu copy isi `skills-custom/ctf/` ke dalamnya.
4. Restart opencode → tekan `@` untuk ganti mode (build/plan) — warna Tab membedakan. Cek `opencode mcp list` dan `/models`. Mode `ctf`, `pentest`, `researcher` sudah **dicabut dari config aktif** (hemat token); aset prompt tetap ada di `prompts/agents/`.

### Token diet (default sekarang)

- `skills.paths: []` — 813 skill tidak di-index otomatis; 27 skill inti di `skills/` tetap auto-discover. Skill lain dibaca on-demand via `Read`.
- `instructions` — 5 file (~14k token): `AGENTS.md`, `INSTRUCTIONS.md`, `NO-SLOP.md`, `tdd-workflow`, `security-review`. Aturan TDD & security tetap always-on.
- MCP ON: `context7` + `codegraph`. `filesystem` (redundan dengan tool native) dan `headroom` (0 pemakaian) dimatikan.

### Mode (warna Tab)

| Mode | Warna | Model | Use |
|---|---|---|---|
| `plan` | #AF52DE ungu | `9router/fastcode` | Arsitektur & planning |
| `build` | #34C759 hijau | `9router/deepreasoning` | Dev harian (default) |

> `ctf` (#FF3B30), `pentest` (#FF9500), `researcher` (#5AC8FA) — arsip, tidak dimuat ke context. Aset prompt tetap di `prompts/agents/`; snapshot CTF: tag `ctf-mode-v1` + [docs/ctf-mode-restore.md](docs/ctf-mode-restore.md).

### WSL Kali Native (otak Windows → tangan Kali)

Lihat **[docs/setup-wsl-kali.md](docs/setup-wsl-kali.md)** — panduan 1-copy untuk instal opencode native di Kali Linux (isolasi PATH, tanpa tabrakan). Contoh project config ada di `examples/ctf-project/opencode.json` + wrapper `wsl/kali-bash.*`.

## Providers yang saya pakai

> Config repo ini **strip `provider` by design** (tanpa secret). Clone mentah → `no active credentials for provider: openai`. Fix: tambah blok `provider` di bawah ke `opencode.json` kamu (copy-paste, key via `{env:}`):

```jsonc
// opencode.json — tambah di root, sejajar "model" / "agent"
"provider": {
  "9router": {
    "npm": "@ai-sdk/openai-compatible",
    "options": {
      "baseURL": "http://127.0.0.1:20128/v1",
      "apiKey": "{env:OPENCODE_9ROUTER_KEY}"
    },
    "models": {
      "deepreasoning": { "name": "deepreasoning" },
      "fastcode": { "name": "fastcode" }
    }
  }
}
```
Set env sebelum start: `OPENCODE_9ROUTER_KEY=sk-...` (Windows: `[Environment]::SetEnvironmentVariable("OPENCODE_9ROUTER_KEY","sk-...","User")` lalu restart terminal). Atau ganti `"{env:OPENCODE_9ROUTER_KEY}"` jadi `"sk-..."` langsung (tidak untuk repo publik).

| Provider | Keterangan |
|---|---|
| `9router` | Proxy lokal OpenAI-compatible di `http://127.0.0.1:20128/v1` — router multi-model (pool alias: `deepreasoning`, `fastcode`, `slow`, `plan`, dll). **Semua `agent.*.model` = `9router/...` — id harus persis `9router`.** |
| `nvidia-nim` | NVIDIA NIM API (`integrate.api.nvidia.com`) — model GLM 5.2. Opsional. |

> Jangan pakai `/connect` → OpenAI untuk ini — itu bikin `provider: openai` + `baseURL https://api.openai.com/v1` (salah). Yang benar: `npm` wajib `@ai-sdk/openai-compatible`, `baseURL` harus `http://127.0.0.1:20128/v1`.

### Troubleshooting: `no active credentials for provider: openai`

**Penyebab:** `opencode.json` hasil clone tidak punya `provider.9router` (strip by design), tapi `model: "9router/deepreasoning"` tetap minta provider `9router`. Opencode fallback ke `openai` → error itu.

Checklist: (1) `provider` ada & id persis `9router` (bukan `openai`), (2) `npm` = `@ai-sdk/openai-compatible` & `baseURL` = `http://127.0.0.1:20128/v1` (bukan `api.openai.com`), (3) `apiKey` terisi (`{env:OPENCODE_9ROUTER_KEY}` + env set), (4) cek `opencode mcp list` + `curl http://127.0.0.1:20128/v1/models` → 200.

## MCP servers yang saya pakai

| MCP | Fungsi |
|---|---|
| `context7` | Dokumentasi library/framework up-to-date (remote, streamable HTTP `https://mcp.context7.com/mcp`) — **ON** |
| `codegraph` | Code knowledge graph pre-index (Rust kernel, auto-sync watcher, `codegraph serve --mcp`) — pengganti graphify — **ON** |
| `filesystem` | Akses file terbatas direktori proyek — **OFF default** (redundan dengan tool native `read/write/edit/glob/grep`) |
| `headroom` | Kompresi/ringkas konteks (`headroom.EXE mcp serve`) — **OFF default** (0 pemakaian; ON manual bila sesi sangat panjang) |
| `camofox-browser` | Browser anti-detect untuk scraping/web berbot-detection — **OFF default, ON manual** (`enabled:false`) |
| `github` | GitHub API (PR, issue, repo) — **OFF default** (hemat token, docs warning "adds a lot") |
| `memory` | Knowledge graph memori jangka panjang — **OFF default** |

> Default hemat: 2 ON + 5 OFF. ON manual: ubah `enabled:false`→`true` + restart opencode. Dihapus: `graphify` + `serena` (diganti `codegraph`), `framer`, `tradingview` (niche), `playwright` + `chrome-devtools` (overlap — cukup `camofox-browser`).
>
> Reinstall `serena` bila butuh edit/navigasi live via LSP (1 blok JSON di `mcp`):
> ```json
> "serena": { "type": "local", "command": ["uvx", "--from", "serena-agent", "serena", "start-mcp-server", "--project-from-cwd", "--context", "agent", "--open-web-dashboard", "False"], "enabled": true }
> ```

> Catatan Windows: command local MCP pakai `npx.cmd` (bukan `npx`) — spawn `.cmd` langsung sering menyebabkan `Operation timed out after 30000ms`.

## Lisensi

**CC BY-NC-ND 4.0** — lihat [LICENSE](LICENSE). Intinya: bebas dilihat, dibagikan verbatim, dan dipelajari sebagai referensi non-komersial **dengan atribusi**; dilarang modifikasi/karya turunan. Komponen pihak ketiga (cybersecurity pack: Apache 2.0; folder `agents/`: community pack) tetap mengikuti lisensi aslinya.
