# Panduan instalasi dan penggunaan

Panduan ini membawa Anda dari nol sampai punya test end-to-end Playwright yang berjalan untuk aplikasi web Anda, dengan bantuan AI coding agent dan skill `playwright-e2e`.

Alurnya:

1. Pasang kebutuhan dasar
2. Pasang skill
3. Minta agent menyiapkan project test
4. Login dan cek sesi
5. Minta agent menulis test
6. Jalankan test
7. Lihat dan simpan hasil

---

## 1. Kebutuhan dasar

| Kebutuhan | Cek | Cara pasang |
|---|---|---|
| Node.js 20.12+ | `node -v` | https://nodejs.org (pilih versi LTS) |
| Git | `git --version` | https://git-scm.com |
| AI coding agent | - | Claude Code: https://claude.com/claude-code, atau agent lain yang mendukung `SKILL.md` |
| Google Chrome | - | Dibutuhkan kalau aplikasi memakai login Google/SSO |
| Aplikasi yang diuji | Buka alamatnya di browser | Harus sudah jalan (localhost, IP, atau domain) |

> Pakai server **development/staging**, bukan production. Test E2E biasanya mengubah data.

## 2. Pasang skill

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

### Cara manual

Kalau tidak ingin memakai npx, unduh repo ini:

```
git clone https://github.com/nan022/e2e-testing.git
cd e2e-testing
```

Lalu salin folder skill ke lokasi yang dibaca agent Anda.

#### Claude Code, berlaku untuk semua project

macOS / Linux / Git Bash:

```
mkdir -p ~/.claude/skills
cp -r .agents/skills/playwright-e2e ~/.claude/skills/
```

Windows PowerShell:

```
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse .agents\skills\playwright-e2e "$HOME\.claude\skills\"
```

#### Claude Code, hanya untuk satu project

Salin ke `<folder-project>/.claude/skills/playwright-e2e/`.

#### Agent lain

Salin folder `.agents` ke root project Anda, atau ikuti lokasi skill di dokumentasi agent tersebut. Yang penting, file akhirnya berada di `.../skills/playwright-e2e/SKILL.md`.

### Cek instalasi

Buka agent di folder project Anda, lalu tanyakan:

```
Skill apa saja yang tersedia untuk testing E2E?
```

Agent seharusnya menyebut `playwright-e2e`. Kalau tidak muncul, tutup lalu buka ulang agent-nya, dan pastikan path file-nya benar.

## 3. Siapkan project test

> Memasang skill **tidak** membuat test apa pun. Skill hanya berisi instruksi untuk agent. Sebelum langkah ini selesai, `npm run test` atau `npx playwright test` akan gagal, misalnya dengan error `Could not read package.json`.

Buka agent di folder **induk** aplikasi Anda (folder yang berisi repo aplikasi), lalu minta:

```
Pakai skill playwright-e2e. Siapkan project Playwright untuk aplikasi saya di
http://localhost:3000. Buat di folder terpisah "myapp-testing", jangan masuk ke repo aplikasi.
Login aplikasinya pakai Google.
```

Sebutkan dengan jelas:
- **alamat aplikasi** (`BASE_URL`);
- **cara login**: form username/password, Google/Microsoft SSO, atau ada fitur "Login As"/impersonate;
- **peran pengguna** yang perlu diuji, mis. staf, supervisor, admin.

Agent akan membuat struktur seperti ini:

```
myapp-testing/
  playwright.config.ts
  .env.example        template variabel (boleh dibagikan)
  .env                isi asli (tidak di-commit)
  .auth/              sesi login (tidak di-commit)
  tests/
    smoke.spec.ts
    helpers.ts
  PANDUAN.md          cara menjalankan test project ini
```

Isi `.env` dari template:

```
cd myapp-testing
cp .env.example .env
```

Lalu buka `.env` dan isi nilainya, mis. `BASE_URL=http://localhost:3000`.

## 4. Login dan cek sesi

Cara login tergantung aplikasi. Agent akan menyiapkan perintah `npm run login`.

**Login form biasa**: agent bisa mengotomasi login dengan akun test. Isi akunnya di `.env`.

**Login Google/SSO**: harus manual, karena Google memblokir login otomatis.

```
npm run login
```

1. Jendela Chrome terbuka di halaman login aplikasi.
2. Login seperti biasa **di jendela itu**.
3. Setelah masuk ke dashboard, **tutup jendela Chrome tersebut**. Sesi tersimpan ke `.auth/` saat jendela ditutup.

Cek sesi:

```
npx playwright test smoke
```

Kalau lulus, sesi siap dipakai. Ulangi login kalau sesi kedaluwarsa atau `BASE_URL` diganti, karena sesi terikat ke alamat aplikasi.

## 5. Minta agent menulis test

Mulailah dari satu alur. Contoh permintaan:

```
Buat test E2E untuk alur pengajuan cuti: staf mengajukan, supervisor menyetujui,
admin melihat rekap. Baca dulu kodenya dan jelaskan alurnya ke saya sebelum menulis test.
```

Yang akan dilakukan agent sesuai skill:

1. **Membaca kode** aplikasi (route/controller, view, model), lalu menuliskan ringkasan alur: tahap, siapa yang berhak, syaratnya, dan efeknya ke data.
2. **Meminta koreksi Anda.** Periksa urutannya dengan teliti. Bagian ini paling sering salah ditebak.
3. **Menanyakan data uji**: data mana yang boleh diubah. Kalau perlu, agent membuat script pemilih data otomatis dan pengecekan hasil di DB.
4. **Menulis spec**: satu skenario dengan satu test per tahap.

Tips:
- Satu alur dulu sampai lulus, baru tambah skenario lain.
- Kalau test akan mengubah data, pastikan Anda paham efeknya sebelum menyetujui.
- Minta agent memperbarui `PANDUAN.md` project setiap kali ada perintah baru.

## 6. Jalankan test

Perintah dasar Playwright:

| Tujuan | Perintah |
|---|---|
| Cek sesi | `npx playwright test smoke` |
| Lihat daftar test tanpa menjalankan | `npx playwright test --list` |
| Jalankan satu file | `npx playwright test <nama-file>` |
| Jalankan satu skenario | `npx playwright test --grep "<nama skenario>"` |
| Jalankan semua | `npx playwright test` |
| Jalankan sambil melihat browser | tambahkan `--headed` |

Biasanya agent juga menambahkan script npm sendiri, mis. `npm run pilih-data` atau `npm run cek-db`. Lihat `PANDUAN.md` di project test Anda.

Selama berjalan, terminal menampilkan setiap langkah beserta durasinya:

```
  ✓  1 › Alur pengajuan › pengajuan oleh staf (12.3s)
     1.1 Login as staf (3.1s)
     1.2 Cari pengajuan (6.0s)
```

Catatan:
- Test tetap berjalan walaupun layar dikunci, tapi **berhenti kalau komputer sleep**.
- Jangan hentikan dengan Ctrl+C di tengah jalan kalau ingin report-nya utuh.
- Kalau test gagal di tahap pertama, data biasanya belum berubah dan bisa dijalankan ulang.

## 7. Lihat dan simpan hasil

Buka report run terakhir:

```
npx playwright show-report <folder-report>
```

Lalu buka http://localhost:9323. Report berisi status tiap test, screenshot, dan **trace** (rekaman langkah demi langkah) yang bisa dibuka per test.

| | |
|---|---|
| **passed** | tahap berhasil |
| **failed** | tahap gagal; lihat pesan error dan screenshot-nya |
| **skipped** | dilewati karena tahap sebelumnya di skenario yang sama gagal |

Report **ditimpa** setiap run. Untuk menyimpannya, minta agent membuatkan script arsip (mis. `npm run arsip`) yang menyalin report ke folder bertanggal, lalu jalankan setelah setiap run penting.

Jangan membuka `index.html` dengan klik dua kali, karena tampilannya rusak dan trace tidak bisa dibuka. Selalu pakai `show-report`. Untuk dibagikan, kirim seluruh folder report (zip).

## Kalau ada masalah

| Masalah | Solusi |
|---|---|
| `npm run test` gagal: `Could not read package.json` | Project test belum dibuat, atau perintah dijalankan di folder yang salah. Lakukan langkah 3, lalu jalankan test dari folder project test (mis. `myapp-testing`) |
| Agent tidak mengenali skill | Cek path `.../skills/playwright-e2e/SKILL.md`, lalu buka ulang agent |
| `npm run login` membuka browser, tapi sesi tidak tersimpan | Login harus di jendela yang dibuka perintah itu, dan jendela browser-nya harus ditutup (bukan jendela Inspector) |
| Test diarahkan ke halaman login | Sesi habis atau `BASE_URL` berubah; jalankan `npm run login` lagi |
| Login Google gagal saat memakai IP | Pakai alamat yang terdaftar di pengaturan OAuth aplikasi (biasanya domain atau localhost) |
| "tidak muncul" / Received: 0 | Data uji tidak tampil di halaman itu; kirim error-nya ke agent, biasanya query pemilih data perlu disesuaikan |
| Received: 2 | Ada data ganda; minta agent membuang kasus itu dari pemilihan data |
| Report "No tests found" | Run belum selesai atau terputus; jalankan ulang sampai selesai |
| Test lambat | Normal untuk server/DB remote; progress per langkah tetap terlihat di terminal |

Kalau gagal, kirim ke agent **pesan error lengkap dari terminal**. Agent akan membaca snapshot halaman di `test-results/` untuk mencari penyebabnya.

## Memperbarui skill

Kalau dipasang lewat npx:

```
npx skills update        # skill project
npx skills update -g     # skill global
```

Kalau dipasang manual: `git pull` di folder repo, lalu salin ulang folder `playwright-e2e` seperti di langkah 2.
