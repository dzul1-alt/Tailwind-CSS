# Instagram Profile (Tailwind CSS)

Proyek ini adalah implementasi sederhana dari tampilan **profil Instagram** dengan **Tailwind CSS**.  
Tujuan utamanya adalah mempelajari cara memanfaatkan utility-first framework untuk membangun layout responsif yang mirip dengan Instagram versi dark mode.

---

## Desain & Layout

1. **Header Profil**
   - Foto profil berbentuk bulat (`rounded-full`) dengan ukuran berbeda untuk mobile (`w-24 h-24`) dan desktop (`sm:w-32 sm:h-32`).
   - Username, ikon pengaturan, bio, serta statistik jumlah Post, Followers, Following ditampilkan dalam **flexbox**.
   - Tombol *Edit Profile* dan *View Archive* menggunakan utilitas `border`, `rounded`, dan `hover:bg-gray-100`.

2. **Tombol New (+)**
   - Dibuat dengan lingkaran (`rounded-full`, `border-2`) berisi ikon `+`.
   - Diposisikan di tengah sebagai placeholder untuk fitur menambahkan posting.

3. **Navigasi Tab**
   - Terdiri dari *Feed*, *Reels*, dan *Saved*.
   - Dibuat dengan `flex justify-center space-x-6`.
   - Tab aktif diberi style `font-bold text-white`, sedangkan tab lain berwarna abu (`text-gray-400`).

4. **Grid Postingan**
   - Menggunakan:
     ```html
     grid grid-cols-1 md:grid-cols-3 lg:grid-cols-4 gap-1
     ```
   - **Alasan:**
     - `grid-cols-1`: Mobile, 1 kolom → gambar lebih besar, mudah dilihat.
     - `md:grid-cols-3`: Tablet, 3 kolom → standar Instagram.
     - `lg:grid-cols-4`: Desktop, 4 kolom → memanfaatkan layar lebih lebar.
     - `gap-1`: Memberikan jarak kecil antar gambar agar rapi tanpa menghilangkan nuansa Instagram feed.

---

## Responsivitas

Proyek ini menggunakan **utility responsive Tailwind** (misalnya `sm:`, `md:`, `lg:`) untuk menyesuaikan layout:

- **Mobile-first**: Default adalah tampilan HP (stacked/vertikal).
- **Tablet/Desktop**: Diubah menjadi horizontal dengan `sm:flex-row`, ukuran foto lebih besar, dan grid menjadi 3–4 kolom.

Contoh:
```html
<img class="w-24 h-24 sm:w-32 sm:h-32 rounded-full">

Pertanyaan reflektif
1. Keputusan grid-cols/gap di tiap breakpoint — kenapa begitu?
2. Bagaimana memanfaatkan utility responsive Tailwind untuk memecahkan masalah layout di mobile?
3. Trade-off antara memakai banyak utility classes vs membuat component CSS tersendiri
