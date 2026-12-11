<p align="center"><img src="assets/banner.svg" alt="End2End Testing" width="100%"></p>

# E2E Testing Skills

Skill untuk AI coding agent (Claude Code, Codex, dan agent lain yang membaca format `SKILL.md`). Dengan skill ini, agent bisa menyiapkan, menulis, menjalankan, dan melaporkan **test end-to-end Playwright** untuk aplikasi web apa pun.

Isinya diambil dari pengalaman menguji aplikasi web nyata, termasuk kesalahan yang sering terjadi: login SSO yang tidak bisa diotomasi, sesi yang dibagi antar peran, data uji yang tidak muncul di tabel, test yang menunggu terlalu lama, dan report yang tertimpa.

## Isi

```
README.md         ringkasan (file ini)
assets/banner.svg banner README
PANDUAN.md        panduan instalasi sampai penggunaan
.agents/skills/
  playwright-e2e/
    SKILL.md      panduan untuk agent
```

## Yang dibahas skill ini

| Bagian | Isi |
|---|---|
| Setup | Folder test terpisah dari repo aplikasi, config dasar, `BASE_URL` di `.env`, `.env.example`, `PANDUAN.md` untuk penguji manual |
| Login | Strategi untuk form login, SSO/OAuth (login manual + simpan sesi), dan fitur impersonate/"Login As" |
| Memahami alur | Membaca kode sebelum menulis test, halaman per peran, konfirmasi alur ke user |
| Data uji | Data sekali pakai yang dipilih otomatis, query yang meniru backend, akses DB read-only, pengecekan hasil di DB |
| Menulis spec | Skenario serial dengan satu test per tahap, menunggu respons jaringan, tabel ber-pagination, dialog konfirmasi, gagal cepat untuk data basi |
| Menjalankan | Urutan smoke → satu skenario → semua, membedakan bug aplikasi, data, atau test |
| Bukti & laporan | Arsip report, cara membuka report dan trace, melaporkan hasil apa adanya |
| Kegagalan umum | Tabel gejala → penyebab |

## Instalasi

Panduan lengkap dari instalasi sampai menjalankan dan membaca hasil test ada di [PANDUAN.md](PANDUAN.md).

### Cara cepat: lewat npx (disarankan)

Tidak perlu clone. Jalankan dari folder project Anda:

```
# Hanya untuk project ini (terpasang di folder project)
npx skills add nan022/e2e-testing

# Global, untuk semua project
npx skills add nan022/e2e-testing -g
```

CLI akan menanyakan agent mana yang dipakai (Claude Code, Codex, Cursor, dll.). Untuk langsung memilih tanpa pertanyaan:

```
npx skills add nan022/e2e-testing -g -a claude-code -y
```

> **Pengguna Claude Code:** Claude Code hanya membaca skill dari `.claude/skills/` (project) atau `~/.claude/skills/` (global), bukan dari `.agents/skills/`. Kalau `/playwright-e2e` tidak muncul di menu `/`, cek apakah skill hanya terpasang di `.agents/skills/`. Pasang ulang dengan agent yang disebutkan:
>
> ```
> npx skills add nan022/e2e-testing -a claude-code
> ```
>
> Setelah itu buka sesi Claude Code baru (atau reload window VS Code), karena daftar skill dibaca saat sesi dimulai.

Perintah lain:

| Tujuan | Perintah |
|---|---|
| Lihat skill yang tersedia di repo | `npx skills add nan022/e2e-testing --list` |
| Lihat skill yang terpasang | `npx skills list` (project) atau `npx skills ls -g` (global) |
| Perbarui ke versi terbaru | `npx skills update` (tambahkan `-g` untuk global) |

### Cara manual: salin folder

Salin folder `playwright-e2e` ke lokasi skill agent Anda.

**Claude Code**, untuk semua project:

```
mkdir -p ~/.claude/skills
cp -r .agents/skills/playwright-e2e ~/.claude/skills/
```

**Claude Code**, untuk satu project saja: salin ke `<project>/.claude/skills/playwright-e2e/`.

**Agent lain** yang membaca `.agents/skills/` (mis. Codex): salin folder `.agents` ke root project.

Setelah dipasang, agent memuat skill ini otomatis saat Anda meminta hal terkait test E2E. Anda juga bisa menyebutnya langsung, mis. "pakai skill playwright-e2e".

## Contoh permintaan

- "Siapkan Playwright untuk aplikasi di http://localhost:3000, jangan masuk ke repo."
- "Buat test E2E untuk alur pengajuan sampai approval, login pakai Google."
- "Test-nya gagal 'Received: 2', kenapa?"
- "Bagaimana menyimpan report supaya bisa dibuka lagi nanti?"

## Kebutuhan

- Node.js 20.12 atau lebih baru (config memakai `process.loadEnvFile`)
- Playwright (`npm init playwright@latest`)
- Aplikasi web yang bisa diakses dari komputer penguji (localhost, IP, atau domain)

## Peringatan

Test E2E sering **mengubah data**. Skill ini mengarahkan agent untuk bertanya sebelum menjalankan test yang menulis data dan memastikan target bukan server production. Tetap periksa sendiri `BASE_URL` sebelum menjalankan test.

## Pengembangan

Kalau menemukan pola atau jebakan baru saat memakai skill ini, tambahkan ke `SKILL.md`. Kegagalan yang berulang masuk ke tabel **Kegagalan umum**. Tulis tanpa nama aplikasi, perusahaan, atau data internal, supaya skill tetap bisa dibagikan.
