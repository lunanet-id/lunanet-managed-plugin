<p align="center">
  <img src="plugins/lunanet-managed-skills/assets/lunanet-symbol-mark.png" alt="LUNANET" width="96">
</p>

# LUNANET Managed Skills

**Version:** `2.0.0+2.0.0.l6` · **Binding:** `2.0.0` · **Tag:** `binding/2.0.0.l6` · **Website:** https://lunanet.id

[Bahasa Indonesia](#bahasa-indonesia) · [English](#english)

---

## Bahasa Indonesia

Plugin resmi LUNANET untuk asisten AI: Host Runtime Adapter (`lunanet-hra`), Professional skill LUNANET, layanan operasional CWS, dan koneksi ke LUNANET MSP Governance (server MCP `lunanet-msp-governance`, OAuth).

Repositori ini adalah distribusi hanya-baca yang dihasilkan otomatis oleh LUNANET. Commit tidak pernah ditulis ulang; pull request dan perubahan manual tidak diterima.

### Isi

| Skill | Kelas |
|---|---|
| `lunanet-hra` | CONTROL |
| `lunanet-business-solutions` | PROFESSIONAL_DOMAIN |
| `lunanet-project-delivery` | PROFESSIONAL_DOMAIN |
| `lunanet-technical-engineering` | PROFESSIONAL_DOMAIN |
| `lunanet-design-uiux` | PROFESSIONAL_DOMAIN |
| `lunanet-document-operations` | PROFESSIONAL_DOMAIN |
| `lunanet-legal-compliance` | PROFESSIONAL_DOMAIN |
| `lunanet-finance-procurement` | PROFESSIONAL_DOMAIN |
| `lunanet-commercial-sales` | PROFESSIONAL_DOMAIN |
| `lunanet-cws-service` | OPERATIONAL_SERVICE |

- Server MCP `lunanet-msp-governance`: `https://msp.luna.net.id/mcp` (OAuth; login akun LUNANET di browser).
- `plugins/lunanet-managed-skills/bundle/skills.yaml` dan `plugins/lunanet-managed-skills/bundle/releases.yaml`: roster dan metadata rilis, byte-exact dengan binding governance.

### Hook statis

Plugin memasang dua hook statis pada host yang mendukungnya. Saat sesi dimulai, dilanjutkan, dikosongkan, atau diringkas, hook sesi mencetak petunjuk untuk memuat HRA. Saat prompt dikirim, hook kedua mencetak pengingat singkat untuk menerapkan HRA. Hook hanya membaca teks tetap yang dibundel. Keduanya tidak membaca prompt atau data pengguna dan tidak mengirim data melalui jaringan. Sebagian host meminta pengguna meninjau dan menyetujui hook sebelum berjalan, dan meminta peninjauan ulang setelah hook atau isi plugin berubah, termasuk saat plugin diperbarui. Di Codex, selama hook belum disetujui, hook tidak berjalan dan setiap prompt menampilkan `Hook failed: plugin contents changed; hook approval required`. Pesan ini tidak berarti plugin rusak; buka `/hooks` untuk meninjau dan menyetujui hook. Host tanpa dukungan hook memakai instruksi server MCP.

### Prasyarat

1. Akun LUNANET dengan akses MSP. Tanpa akses MSP, skill tetap terpasang tetapi tool governance menolak permintaan.
2. Sumber marketplace untuk semua host: `lunanet-id/lunanet-managed-plugin` (https://github.com/lunanet-id/lunanet-managed-plugin).

### Pemasangan

**Claude (claude.ai dan Claude Desktop)**
1. **Customize → Plugins → Add marketplace**, isi `lunanet-id/lunanet-managed-plugin`.
2. Pilih **LUNANET Managed Skills**, lalu **Add**.
3. Tab **Connectors**: `lunanet-msp-governance` → **Connect** → login LUNANET di browser → status **Connected**.
Plugin di akun Claude juga tersinkron ke Claude Code pada akun yang sama.

**Claude Code**
```
/plugin marketplace add lunanet-id/lunanet-managed-plugin
/plugin install lunanet-managed-skills@lunanet-managed-skills
```
Mulai sesi baru, jalankan `/mcp`, pilih `lunanet-msp-governance` → **Authenticate** → login di browser.

**ChatGPT desktop dan Codex app**
1. **Plugins → Add → Add a marketplace**. **Source** = `lunanet-id/lunanet-managed-plugin`; kosongkan **Git ref** dan **Sparse paths**.
2. Pada marketplace **LUNANET Managed Skills**, pasang plugin **LUNANET Managed Skills**.
3. Hubungkan server MCP saat diminta (login LUNANET di browser).

**Codex CLI**
```
codex plugin marketplace add lunanet-id/lunanet-managed-plugin
```
Lalu di Codex buka `/plugins`, pasang **lunanet-managed-skills**, dan hubungkan `lunanet-msp-governance` saat diminta.

**Google Antigravity**
```
git clone https://github.com/lunanet-id/lunanet-managed-plugin
agy plugin install ./lunanet-managed-plugin/plugins/lunanet-managed-skills
```
Lalu **Customizations → LUNANET Managed Skills → Accounts**: `lunanet-msp-governance` → **Connect** → login di browser → tempel kode → **CONNECTED**. Jangan menyalin atau mengubah file plugin secara manual.

### Verifikasi

Di sesi baru, minta: *"Panggil `governance_get_binding`."* Hasil benar: `state` = `VALID` dan `pinnedTag` = `2.0.0`. Halaman plugin menampilkan versi `2.0.0+2.0.0.l6` dan 10 skill.

### Pembaruan

Claude: sinkronkan marketplace di **Customize → Plugins**. Claude Code: `/plugin marketplace update lunanet-managed-skills`. ChatGPT/Codex: **Marketplace → Upgrade**. Antigravity: `git pull` pada clone, lalu jalankan `agy plugin install` yang sama. Setelah memperbarui, mulai sesi baru dan ulangi verifikasi.

Hanya Codex versi terbaru yang didukung. Jika plugin Codex Anda masih versi `.l5` (dari folder `lunanet-managed-skills-codex`), lepas plugin itu, lalu pasang **lunanet-managed-skills** dari marketplace yang sudah diperbarui. Setiap kali selesai memperbarui plugin di Codex, setujui ulang kedua hook di `/hooks`; sebelum disetujui, hook tidak berjalan.

### Pemecahan masalah

- **Not connected / 401:** hubungkan ulang dan login LUNANET; pastikan akun memiliki akses MSP.
- **Tool governance tampil ganda:** lepas plugin atau konektor lama setelah plugin ini terverifikasi.
- **Ikon generik di Claude:** Claude belum menampilkan ikon untuk marketplace yang ditambahkan sendiri; isi plugin tidak terpengaruh.
- **Hash berbeda di Windows:** instalasi lama dapat memakai akhir baris CRLF. Repositori ini menonaktifkan konversi akhir baris (`.gitattributes`); pasang ulang untuk mendapatkan byte yang sama persis.

---

## English

Official LUNANET plugin for AI assistants: the Host Runtime Adapter (`lunanet-hra`), the LUNANET Professional skills, the CWS operational service, and a connection to LUNANET MSP Governance (MCP server `lunanet-msp-governance`, OAuth).

This repository is a read-only distribution generated by LUNANET. Commits are never rewritten; pull requests and manual changes are not accepted.

### Contents

| Skill | Class |
|---|---|
| `lunanet-hra` | CONTROL |
| `lunanet-business-solutions` | PROFESSIONAL_DOMAIN |
| `lunanet-project-delivery` | PROFESSIONAL_DOMAIN |
| `lunanet-technical-engineering` | PROFESSIONAL_DOMAIN |
| `lunanet-design-uiux` | PROFESSIONAL_DOMAIN |
| `lunanet-document-operations` | PROFESSIONAL_DOMAIN |
| `lunanet-legal-compliance` | PROFESSIONAL_DOMAIN |
| `lunanet-finance-procurement` | PROFESSIONAL_DOMAIN |
| `lunanet-commercial-sales` | PROFESSIONAL_DOMAIN |
| `lunanet-cws-service` | OPERATIONAL_SERVICE |

- MCP server `lunanet-msp-governance`: `https://msp.luna.net.id/mcp` (OAuth; sign in with a LUNANET account in the browser).
- `plugins/lunanet-managed-skills/bundle/skills.yaml` and `plugins/lunanet-managed-skills/bundle/releases.yaml`: roster and release metadata, byte-exact with the governance binding.

### Static hooks

The plugin installs two static hooks on hosts that support them. On session start, resume, clear, or compaction, the session hook prints directions for loading HRA. On prompt submission, the second hook prints a short reminder to apply HRA. The hooks read only their bundled text. They do not read prompts or user data and do not send data over the network. Some hosts require users to review and approve the hooks before they run, and ask for a new review after the hooks or the plugin contents change, including on a plugin update. In Codex, hooks that are not approved do not run, and each prompt shows `Hook failed: plugin contents changed; hook approval required`. This message does not mean the plugin is broken; open `/hooks` to review and approve the hooks. Hosts without hook support use the MCP server instructions.

### Requirements

1. A LUNANET account with MSP access. Without it the skills install, but the governance tools refuse requests.
2. Marketplace source for every host: `lunanet-id/lunanet-managed-plugin` (https://github.com/lunanet-id/lunanet-managed-plugin).

### Installation

**Claude (claude.ai and Claude Desktop)**
1. **Customize → Plugins → Add marketplace**, enter `lunanet-id/lunanet-managed-plugin`.
2. Select **LUNANET Managed Skills**, then **Add**.
3. **Connectors** tab: `lunanet-msp-governance` → **Connect** → sign in with LUNANET in the browser → **Connected**.
A plugin added to a Claude account is also synced to Claude Code on the same account.

**Claude Code**
```
/plugin marketplace add lunanet-id/lunanet-managed-plugin
/plugin install lunanet-managed-skills@lunanet-managed-skills
```
Start a new session, run `/mcp`, select `lunanet-msp-governance` → **Authenticate** → sign in in the browser.

**ChatGPT desktop and the Codex app**
1. **Plugins → Add → Add a marketplace**. **Source** = `lunanet-id/lunanet-managed-plugin`; leave **Git ref** and **Sparse paths** empty.
2. In the **LUNANET Managed Skills** marketplace, install the **LUNANET Managed Skills** plugin.
3. Connect the MCP server when asked (sign in with LUNANET in the browser).

**Codex CLI**
```
codex plugin marketplace add lunanet-id/lunanet-managed-plugin
```
Then open `/plugins` in Codex, install **lunanet-managed-skills**, and connect `lunanet-msp-governance` when asked.

**Google Antigravity**
```
git clone https://github.com/lunanet-id/lunanet-managed-plugin
agy plugin install ./lunanet-managed-plugin/plugins/lunanet-managed-skills
```
Then **Customizations → LUNANET Managed Skills → Accounts**: `lunanet-msp-governance` → **Connect** → sign in in the browser → paste the code → **CONNECTED**. Do not copy or edit plugin files by hand.

### Verification

In a new session ask: *"Call `governance_get_binding`."* Expected: `state` = `VALID` and `pinnedTag` = `2.0.0`. The plugin page shows version `2.0.0+2.0.0.l6` and 10 skills.

### Updating

Claude: sync the marketplace in **Customize → Plugins**. Claude Code: `/plugin marketplace update lunanet-managed-skills`. ChatGPT/Codex: **Marketplace → Upgrade**. Antigravity: `git pull` in the clone, then run the same `agy plugin install`. After updating, start a new session and verify again.

Only the latest Codex version is supported. If your Codex plugin is still an `.l5` version (from the `lunanet-managed-skills-codex` folder), remove that plugin, then install **lunanet-managed-skills** from the updated marketplace. After every plugin update in Codex, approve both hooks again in `/hooks`; the hooks do not run until you approve them.

### Troubleshooting

- **Not connected / 401:** reconnect and sign in with LUNANET; make sure the account has MSP access.
- **Governance tools listed twice:** remove the old plugin or connector once this plugin is verified.
- **Generic icon in Claude:** Claude does not show icons for self-added marketplaces; the plugin content is not affected.
- **Different hashes on Windows:** older installs may have CRLF line endings. This repository disables end-of-line conversion (`.gitattributes`); reinstall to get the exact bytes.

---

© LUNANET (PT Luna Media Solusi). All rights reserved. Proprietary; no license is granted to copy, modify or redistribute. / Seluruh hak dilindungi. Tidak ada lisensi untuk menyalin, mengubah, atau mendistribusikan ulang.
