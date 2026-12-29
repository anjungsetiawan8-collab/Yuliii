# Backend Supabase yang wajib tersedia dan diaudit

File sumber yang diberikan hanya berisi pemanggilan RPC/Edge Function. Implementasi SQL, kebijakan RLS, dan kode Edge Function tidak disertakan. Jangan menganggap alur pembayaran/kuota aman sampai semua kontrak di bawah diverifikasi.

## Kontrak yang dipanggil frontend
- `pengaturan`: baca konfigurasi publik yang aman untuk pelanggan. Perubahan hanya untuk admin yang terautentikasi dan berotorisasi.
- `pesanan`: baca daftar pesanan hanya untuk admin; pelanggan tidak boleh membaca pesanan milik orang lain.
- RPC `cek_akses(p_token)`: validasi token di server dan kembalikan status minimal yang diperlukan. Token harus acak, tidak mudah ditebak, dan disimpan aman (idealnya hash).
- RPC `pakai_strip(p_token)`: dalam satu transaksi, validasi token, status aktif, masa berlaku, dan kuota; tolak bila tidak memenuhi syarat; kurangi kuota tepat satu kali. Lindungi dari request paralel/double-spend.
- RPC `proses_pesanan(p_id,p_setuju)`: hanya admin; validasi status transisi dan catat audit trail.
- RPC `akses_gratis(p_paket)`: hanya admin; batasi penyalahgunaan dan catat pembuat serta alasan.
- Edge Function `bayar`: buat order di server, verifikasi callback/webhook pembayaran dengan signature provider, idempotensi, nominal, mata uang, dan order ID. Jangan mengaktifkan paket hanya berdasarkan redirect browser atau parameter dari client.

## Wajib diuji
1. RLS aktif pada setiap tabel; tidak ada akses anon untuk membaca semua pesanan atau mengubah pengaturan.
2. Admin role berasal dari klaim/relasi yang diverifikasi server, bukan flag atau tampilan frontend.
3. `pakai_strip` atomic di bawah dua request bersamaan dan tidak menerima token yang kedaluwarsa/dicabut.
4. Webhook pembayaran diverifikasi signature-nya dan idempotent.
5. Service-role key hanya berada di secret environment server, tidak pernah di HTML/JS.
6. Log admin, perubahan paket, aktivasi/penolakan, dan akses gratis tercatat.

Jangan menempelkan `service_role` key, password, atau secret provider ke repository GitHub.
