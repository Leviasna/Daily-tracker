# Daily Tracker — Versi 1

Aplikasi pencatat aktivitas harian yang responsif untuk HP dan laptop. Versi awal menyimpan data di browser dan menyediakan integrasi cloud opsional melalui Supabase.

## Jalankan
- Buka `index.html` di browser, atau unggah file ini ke repositori GitHub.
- Di GitHub: **Settings → Pages → Deploy from a branch → main → /(root) → Save**.
- Buka URL GitHub Pages yang diberikan.

## Aktifkan cloud sync (Supabase)
Cloud belum aktif sampai kamu menghubungkan proyek Supabase milikmu.

1. Buat proyek gratis di https://supabase.com/
2. Buka **SQL Editor → New query**, lalu jalankan:

```sql
create table public.daily_tasks (
  id uuid primary key,
  user_id uuid not null references auth.users(id) on delete cascade,
  title text not null,
  task_date date not null,
  task_time time,
  category text default 'Personal',
  done boolean default false,
  created_at timestamptz default now()
);

alter table public.daily_tasks enable row level security;

create policy "Users can view their own tasks"
on public.daily_tasks for select
using (auth.uid() = user_id);

create policy "Users can insert their own tasks"
on public.daily_tasks for insert
with check (auth.uid() = user_id);

create policy "Users can update their own tasks"
on public.daily_tasks for update
using (auth.uid() = user_id)
with check (auth.uid() = user_id);

create policy "Users can delete their own tasks"
on public.daily_tasks for delete
using (auth.uid() = user_id);
```

3. Di Supabase, buka **Project Settings → API** (atau Data API / API Keys, tergantung tampilan).
4. Salin **Project URL** dan **anon/public/publishable key**. Jangan gunakan `service_role` atau secret key di aplikasi browser.
5. Di aplikasi, klik **Pengaturan**, isi URL dan key, lalu klik **Simpan & hubungkan**.
6. Isi email dan password, pilih **Daftar akun**. Jika verifikasi email aktif, konfirmasi email terlebih dahulu. Setelah itu pilih **Masuk**.
7. Buka URL aplikasi yang sama di HP dan laptop, masukkan konfigurasi dan login dengan akun yang sama. Tugas akan disinkronkan melalui Supabase.

## Catatan versi 1
- Tugas dan catatan tersimpan lokal di browser sebagai cadangan.
- Sinkronisasi cloud untuk daftar tugas aktif setelah Supabase dikonfigurasi dan pengguna login.
- Catatan harian pada versi ini masih tersimpan lokal per browser, belum disinkronkan ke cloud.
- Data tugas yang tampil adalah tugas untuk tanggal hari ini. Versi berikutnya dapat menambahkan kalender/riwayat, catatan cloud, edit tugas, dan pengingat.
- Aktifkan verifikasi email dan gunakan password yang kuat. Jangan bagikan anon key bersama kredensial akun; anon/publishable key memang dirancang untuk frontend, tetapi keamanan data bergantung pada RLS.
