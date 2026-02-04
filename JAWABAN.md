Eksperimen 1: 
- Cookies: masih ada
- LocalStorage: masih ada 
- SessionStorage: masih ada 

Eksperimen 2: Tab Isolation
Catat: Berapa nilai counter di tab baru: 5

JAWABAN REFLEKSI:
Mengapa session token TIDAK boleh disimpan di LocalStorage?
Karena LocalStorage bisa diakses JavaScript, rawan dicuri lewat XSS.

Apa keuntungan SessionStorage untuk multi-step form dibanding LocalStorage?
SessionStorage terisolasi per tab dan otomatis hilang saat tab ditutup, cocok untuk multi-step form.

Jika kamu membuat aplikasi todo list offline-first, storage mana yang akan kamu gunakan dan mengapa?
IndexedDB, karena bisa menyimpan data besar, terstruktur, dan mendukung offline-first.

Bonus :
Gunakan cookie saat data perlu ikut terkirim ke server (misalnya sesi login, preferensi ringan) dan butuh kontrol keamanan seperti HttpOnly, Secure, dan SameSite, tapi simpan sekecil mungkin karena rentan dicuri lewat XSS; pakai localStorage untuk menyimpan data non-sensitif yang perlu bertahan lama di sisi klien (tema UI, cache ringan) karena mudah diakses JavaScript dan tidak otomatis terkirim ke server; pilih sessionStorage jika datanya hanya relevan selama satu tab/sesi browser (state form sementara, wizard langkah-langkah) dan otomatis hilang saat tab ditutup; sementara IndexedDB cocok untuk data besar dan terstruktur (offline-first app, cache kompleks) karena kapasitas besar dan query async—tetap hindari menyimpan rahasia di storage yang bisa diakses JS.