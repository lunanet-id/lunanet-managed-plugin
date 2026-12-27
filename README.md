<p align="center">
  <img src="plugins/lunanet-managed-skills/assets/lunanet-symbol-mark.png" alt="LUNANET" width="96">
</p>

# LUNANET Managed Skills

<p align="center">
  <a href="https://github.com/lunanet-id/lunanet-managed-plugin/tree/binding/5.0.0.l6"><img alt="versi: 5.0.0+5.0.0.l6" src="https://img.shields.io/static/v1?label=versi&message=5.0.0%2B5.0.0.l6&color=1f4e79"></a>
  <a href="https://github.com/lunanet-id/lunanet-managed-plugin/tree/binding/5.0.0.l6"><img alt="binding: 5.0.0" src="https://img.shields.io/static/v1?label=binding&message=5.0.0&color=1f4e79"></a>
  <a href="https://github.com/lunanet-id/lunanet-managed-plugin/tree/main/plugins/lunanet-managed-skills/skills"><img alt="skill: 10" src="https://img.shields.io/static/v1?label=skill&message=10&color=1f4e79"></a>
  <a href="#isi"><img alt="MCP: lunanet-msp-governance" src="https://img.shields.io/static/v1?label=MCP&message=lunanet-msp-governance&color=1f4e79"></a>
  <a href="#pemasangan"><img alt="aplikasi: Claude | ChatGPT | Codex | Antigravity" src="https://img.shields.io/static/v1?label=aplikasi&message=Claude%20%7C%20ChatGPT%20%7C%20Codex%20%7C%20Antigravity&color=1f4e79"></a>
  <a href="https://lunanet.id"><img alt="lisensi: proprietary" src="https://img.shields.io/static/v1?label=lisensi&message=proprietary&color=1f4e79"></a>
</p>

Plugin resmi [LUNANET](https://lunanet.id) untuk asisten AI: Host Runtime Adapter (`lunanet-hra`), Professional skill LUNANET, layanan operasional CWS, dan koneksi ke LUNANET MSP Governance (server MCP `lunanet-msp-governance`, OAuth).

Repositori ini adalah distribusi hanya-baca yang dihasilkan otomatis oleh LUNANET. Commit tidak pernah ditulis ulang; pull request dan perubahan manual tidak diterima.

## Sebelum mulai

Anda memerlukan akun LUNANET dengan akses MSP. Tanpa akses itu, tool governance menolak permintaan. Login dilakukan di browser (OAuth); tidak ada client ID, secret atau API key yang perlu diisi.

Ada dua metode. Pakai **satu** metode per aplikasi.

| Metode | Yang terpasang | Pakai bila |
|---|---|---|
| **A. Marketplace / plugin** | Skill, hook dan koneksi MCP sekaligus | Aplikasi Anda mendukung plugin. Ini metode utama. |
| **B. MCP Only** | Koneksi MCP saja; skill dibaca dari server, tanpa hook | Plugin atau marketplace tidak tersedia di paket atau workspace Anda. |

Kedua metode dilengkapi **HOST-INSTRUCTION**: instruksi host LUNANET yang ada di satu berkas, [HOST-INSTRUCTION.md](HOST-INSTRUCTION.md). Bila tempat tujuan sudah berisi instruksi lain, tambahkan teksnya tanpa menghapus yang lama.

- Alamat marketplace (metode A): `lunanet-id/lunanet-managed-plugin`
- Alamat server MCP (metode B): `https://msp.luna.net.id/mcp`

## Pemasangan

[Claude.ai dan Claude Desktop](#claudeai-dan-claude-desktop) · [Claude Code](#claude-code) · [ChatGPT](#chatgpt) · [Codex](#codex) · [Google Antigravity](#google-antigravity-belum-diuji)

### Claude.ai dan Claude Desktop

**Metode A: marketplace / plugin**
1. **Customize → Plugins → Add marketplace**, masukkan `lunanet-id/lunanet-managed-plugin`.
2. Pilih **LUNANET Managed Skills**, lalu **Add**.
3. Tab **Connectors**: `lunanet-msp-governance` → **Connect** → login LUNANET di browser → **Connected**.

Plugin yang ditambahkan ke akun Claude juga tersinkron ke Claude Code pada akun yang sama.

**Metode B: MCP Only**
1. Paket Pro atau Max: **Customize → Connectors → Add → Add custom connector**, isi alamat server, pilih **OAuth**, lalu **Add**.
2. Paket Team atau Enterprise: Owner menambahkannya di **Organization settings → Connectors → Add → Custom → Web**; anggota lalu menekan **Connect** di **Customize → Connectors**.
3. Login LUNANET di browser saat diminta.

**HOST-INSTRUCTION** (wajib, untuk metode A maupun B)

Buka [HOST-INSTRUCTION.md](HOST-INSTRUCTION.md), salin seluruh isinya (**Copy raw file**), lalu tempel di **Settings → Your Claude** (atau **Account**) → **Instructions**.

### Claude Code

**Metode A: marketplace / plugin**
```
/plugin marketplace add lunanet-id/lunanet-managed-plugin
/plugin install lunanet-managed-skills@lunanet-managed-skills
```
Mulai sesi baru, jalankan `/mcp`, pilih `lunanet-msp-governance` → **Authenticate** → login di browser.

**Metode B: MCP Only**
```
claude mcp add --transport http --scope user lunanet-msp-governance https://msp.luna.net.id/mcp
```
Di Claude Code jalankan `/mcp`, pilih `lunanet-msp-governance` → **Authenticate** → login di browser.

**HOST-INSTRUCTION** (wajib, untuk metode A maupun B)

Buka [HOST-INSTRUCTION.md](HOST-INSTRUCTION.md), salin seluruh isinya (**Copy raw file**), lalu tempel di `~/.claude/CLAUDE.md` (Windows: `%USERPROFILE%\.claude\CLAUDE.md`).

### ChatGPT

**Metode A: marketplace / plugin** (aplikasi desktop ChatGPT)
1. **Plugins → Add → Add a marketplace**. **Source** = `lunanet-id/lunanet-managed-plugin`; **Git ref** dan **Sparse paths** dikosongkan.
2. Di marketplace **LUNANET Managed Skills**, pasang plugin **LUNANET Managed Skills**.
3. Hubungkan server MCP saat diminta (login LUNANET di browser).
4. **Wajib:** [percayai (trust) hook](#wajib-percayai-trust-hook-chatgpt-dan-codex).

**Metode B: MCP Only** (ChatGPT web)
1. Buka https://chatgpt.com/plugins → tombol tambah → **Add custom MCP server**.
2. Isi nama `lunanet-msp-governance` dan **Server URL** dengan alamat server, pilih autentikasi OAuth.
3. Centang **I understand and want to continue** → **Create as a plugin**, pasang, lalu panggil dengan `@` di kotak pesan.

OpenAI mendokumentasikan server MCP kustom untuk paket Business (hanya admin atau owner yang dapat menambahkan) dan Enterprise/Edu (admin, owner atau anggota yang diberi izin). Di paket lain menu ini dapat tidak muncul.

**HOST-INSTRUCTION** (wajib, untuk metode A maupun B)

Buka [HOST-INSTRUCTION.md](HOST-INSTRUCTION.md), salin seluruh isinya (**Copy raw file**), lalu tempel di **Settings → Personalization → Custom instructions → ChatGPT**, lalu **Save**.

Teksnya hampir 5.000 karakter. Paket Free dan Go hanya menerima 1.500 karakter, jadi teks ini tidak muat; paket Plus, Pro, Business, Enterprise dan Edu menerima 5.000.

### Codex

**Metode A: marketplace / plugin** (Codex CLI)
```
codex plugin marketplace add lunanet-id/lunanet-managed-plugin
```
Lalu di Codex buka `/plugins`, pasang **lunanet-managed-skills**, dan hubungkan `lunanet-msp-governance` saat diminta. Di aplikasi Codex, langkahnya sama dengan metode A ChatGPT desktop.

**Wajib:** [percayai (trust) hook](#wajib-percayai-trust-hook-chatgpt-dan-codex).

**Metode B: MCP Only** (Codex CLI)
```
codex mcp add lunanet-msp-governance --url https://msp.luna.net.id/mcp
codex mcp login lunanet-msp-governance
```
Di aplikasi desktop ChatGPT, aplikasi Codex atau ekstensi IDE: **Settings → MCP servers → Add server → Streamable HTTP**, isi alamat server, **Save**, **Restart**, lalu **Authenticate**. Konfigurasi ini sama dengan yang dipakai Codex CLI.

**HOST-INSTRUCTION** (wajib, untuk metode A maupun B)

Buka [HOST-INSTRUCTION.md](HOST-INSTRUCTION.md), salin seluruh isinya (**Copy raw file**), lalu tempel di `~/.codex/AGENTS.md` (Windows: `%USERPROFILE%\.codex\AGENTS.md`). Bila `AGENTS.override.md` ada di folder yang sama, tempel di berkas itu.

#### Wajib: percayai (trust) hook ChatGPT dan Codex

Hook plugin tidak berjalan sebelum Anda mempercayainya.

1. Codex CLI: buka `/hooks`, periksa kedua hook LUNANET, lalu pilih trust.
2. Aplikasi desktop ChatGPT atau Codex: pilih **Review hooks** di kotak pesan, atau buka **Settings > Hooks**, lalu trust kedua hook.
3. Periksa: mulai sesi baru dan minta *"Kutip teks yang ditambahkan hook LUNANET saat sesi dimulai."* Hook berjalan bila jawabannya mengutip teks yang diawali `LUNANET managed plugin (static bootstrap pointer`. Bila tidak ada, ulangi langkah 1 atau 2.

Hook plugin tidak berjalan di ChatGPT web atau thread cloud; di sana yang bekerja adalah HOST-INSTRUCTION.

### Google Antigravity (belum diuji)

> Langkah Antigravity di bawah ini **belum diuji**.

**Metode A: plugin**
```
git clone https://github.com/lunanet-id/lunanet-managed-plugin
agy plugin install ./lunanet-managed-plugin/plugins/lunanet-managed-skills
```
Lalu **Customizations → LUNANET Managed Skills → Accounts**: `lunanet-msp-governance` → **Connect** → login di browser → tempel kode → **CONNECTED**. Jangan menyalin atau mengubah file plugin secara manual.

**Metode B: MCP Only**
1. Di bagian **MCP Servers**, pilih **Add MCP Server** (**+**) → **+ Custom**.
2. Isi **Server URL** dengan alamat server → **Continue** → periksa nama → **Add**.
3. Tekan **Authenticate** di samping server, lalu login LUNANET di browser.

**HOST-INSTRUCTION** (wajib, untuk metode A maupun B)

Buka [HOST-INSTRUCTION.md](HOST-INSTRUCTION.md), salin seluruh isinya (**Copy raw file**), lalu tempel di `~/.gemini/GEMINI.md` (Windows: `%USERPROFILE%\.gemini\GEMINI.md`).

## Verifikasi

Di sesi baru, minta: *"Panggil `governance_get_binding`."* Hasil benar: `state` = `VALID` dan `pinnedTag` = `5.0.0`. Metode A: halaman plugin juga menampilkan versi `5.0.0+5.0.0.l6` dan 10 skill.

## Pembaruan

| Aplikasi | Metode A |
|---|---|
| Claude.ai dan Claude Desktop | Sinkronkan marketplace di **Customize → Plugins** |
| Claude Code | `/plugin marketplace update lunanet-managed-skills` |
| ChatGPT dan Codex | **Marketplace → Upgrade**, lalu trust ulang kedua hook |
| Antigravity (belum diuji) | `git pull` pada clone, lalu jalankan `agy plugin install` yang sama |

Setelah memperbarui, mulai sesi baru dan ulangi verifikasi. Metode B tidak perlu diperbarui: skill dibaca dari server. Untuk kedua metode, tempel ulang HOST-INSTRUCTION bila isi berkasnya berubah. Hanya Codex versi terbaru yang didukung.

## Isi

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
- [HOST-INSTRUCTION.md](HOST-INSTRUCTION.md): instruksi host, byte-exact dengan binding governance.

Versi `5.0.0+5.0.0.l6` · Binding `5.0.0` · Tag `binding/5.0.0.l6`

## Hook statis

Plugin memasang dua hook statis pada host yang mendukungnya. Saat sesi mulai, dilanjutkan, dibersihkan, atau dipadatkan, hook sesi menampilkan petunjuk untuk memuat HRA. Saat prompt dikirim, hook kedua menampilkan pengingat singkat untuk menerapkan HRA. Hook hanya membaca teks bawaannya; hook tidak membaca prompt atau data pengguna dan tidak mengirim data lewat jaringan.

Sebagian host mewajibkan pengguna meninjau dan menyetujui hook sebelum hook dapat berjalan, dan meminta peninjauan ulang setelah hook atau isi plugin berubah, termasuk saat plugin diperbarui. Di Codex, hook yang belum disetujui tidak berjalan, dan setiap prompt menampilkan `Hook failed: plugin contents changed; hook approval required`. Pesan ini tidak berarti plugin rusak; buka `/hooks` untuk meninjau dan menyetujui hook. Host tanpa dukungan hook memakai instruksi server MCP dan HOST-INSTRUCTION.

## Pemecahan masalah

- **Not connected / 401:** hubungkan ulang dan login LUNANET; pastikan akun memiliki akses MSP.
- **Tool governance tampil ganda:** pastikan hanya satu plugin atau konektor LUNANET yang terpasang.
- **Ikon generik di Claude:** Claude belum menampilkan ikon untuk marketplace yang ditambahkan sendiri; isi plugin tidak terpengaruh.

---

© LUNANET (PT Luna Media Solusi). Seluruh hak dilindungi. Proprietary; tidak ada lisensi untuk menyalin, mengubah, atau mendistribusikan ulang.
