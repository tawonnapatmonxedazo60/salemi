# Buildkite Agent di dalam Vercel Deployment (Turbo 30 vCPU)

Starter ini menjalankan Buildkite agent **di dalam proses build deployment
Vercel**, supaya job Buildkite kebagian mesin build Turbo:
**30 vCPU dan 60 GB RAM**.

Ini BUKAN Vercel Daemons. Agent hanya hidup selama build deployment
berlangsung, mengambil **satu job**, lalu keluar dan build selesai.

## Syarat

- Plan Vercel berbayar (Pro/Enterprise). Turbo tidak tersedia di Hobby.
- Biaya Turbo sekitar **$0.105 per menit** build, dihitung selama agent
  menunggu dan menjalankan job. Contoh 10 menit = sekitar $1.05.
- Satu build step Vercel maksimum sekitar 45 menit. Job Buildkite di
  starter ini dibatasi 35 menit supaya aman.
- Tidak ada GPU, persistent storage, atau Docker-in-Docker yang terjamin.

## Isi starter

- `vercel.json` — build command menjalankan script agent, output `public/`
- `scripts/run-buildkite-agent.sh` — install agent, lalu start dengan
  `--disconnect-after-job` dan idle timeout 300 detik
- `.buildkite/pipeline.yml` — job tes dengan tag `queue=vercel-turbo`
- `public/index.html` — output statis deployment

## Langkah rinci

### 1. Buat agent token di Buildkite

Organization Settings -> Agents -> New Agent Token.
Simpan tokennya, jangan commit ke repo.

### 2. Push starter ke repo

```bash
cd buildkite-agent-vercel-deployment
git init
git add .
git commit -m "Buildkite agent di Vercel deployment"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main
```

### 3. Import repo ke Vercel

vercel.com/new -> Import Git Repository -> pilih repo.
Framework preset: Other. Root directory: `./`.

### 4. Set environment variable

Project Settings -> Environment Variables:

- `BUILDKITE_AGENT_TOKEN` = token langkah 1
  (centang Production dan Preview bila ingin dipakai di keduanya)
- Opsional `AGENT_IDLE_TIMEOUT` = detik agent menunggu job sebelum keluar
  (default 300). Makin lama menunggu, makin besar biaya Turbo.

### 5. Aktifkan Turbo build machine

Pilih salah satu:

- Project Settings -> Build and Deployment -> Build Machine -> **Turbo**, atau
- tambahkan `#VERCEL_BUILD_MACHINE=TURBO` di pesan commit, atau
- deploy lewat CLI: `vc deploy --turbo`

Tanpa Turbo, agent tetap jalan tetapi CPU-nya mengikuti mesin build biasa
(Standard 4 vCPU / Enhanced 8 vCPU / Elastic otomatis).

### 6. Buat pipeline di Buildkite

New Pipeline -> pilih repo yang sama -> steps dari `.buildkite/pipeline.yml`.
Job wajib memakai:

```yaml
agents:
  queue: "vercel-turbo"
```

### 7. Urutan menjalankan (penting)

Cara paling hemat: **antrekan job dulu, baru trigger deployment**.

1. Di Buildkite, klik New Build. Job akan antre menunggu agent
   `queue=vercel-turbo`.
2. Trigger deployment Vercel: push commit, klik Redeploy, atau
   `vc deploy --turbo`.
3. Build Vercel mulai, script menginstall dan menjalankan agent.
4. Agent mengambil job yang antre dan menjalankannya di mesin Turbo.
5. Job selesai -> agent disconnect -> build command selesai ->
   deployment selesai.

Alternatif: trigger deployment dulu, lalu buat build di Buildkite dalam
jendela idle timeout (default 5 menit). Cara ini membakar biaya Turbo
selama menunggu, jadi cara antre-dulu lebih hemat.

### 8. Verifikasi

- Log build Vercel menampilkan `CPU: 30` dan RAM sekitar 60 GB.
- Output job di Buildkite juga menampilkan `CPU: 30`.
- Setelah job selesai, agent hilang dari Buildkite -> Agents. Itu normal.

## Catatan penting

- Satu deployment = satu agent = satu job. Job paralel butuh deployment
  terpisah untuk tiap agent, masing-masing berbayar per menit.
- Di dalam satu job, proses paralel (make -j30, test runner paralel, dll)
  bisa memakai 30 vCPU itu.
- Deployment bisa berstatus sukses walaupun job Buildkite gagal, karena
  yang dinilai Vercel adalah build command-nya. Selalu cek hasil job di
  Buildkite.
- Setiap deployment project ini akan menjalankan agent dan menunggu job
  sampai idle timeout. Jangan jadikan project ini website production
  biasa; pisahkan project khusus agent ini.
- Token agent bisa dipakai job untuk mendaftarkan agent lain. Perlakukan
  token sebagai rahasia dan rotasi bila bocor.
