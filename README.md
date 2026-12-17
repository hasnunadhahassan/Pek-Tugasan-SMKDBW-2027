# Pek Tugasan 2027 — SMK Dato' Biji Wangsa

Aplikasi web statik HTML/CSS/JavaScript untuk koleksi kad tugasan guru.

## Kandungan
- `index.html` — aplikasi utama
- `staff-data.js` — data guru dan tugasan yang diekstrak daripada bahagian agihan tugas dalam Buku Pengurusan 2027
- `assets/` — kulit buku pengurusan dan lencana sekolah

## Jalankan secara setempat
Buka `index.html` terus dalam pelayar. Data dibekalkan melalui `staff-data.js`, jadi aplikasi boleh berjalan tanpa pelayan. Semua aset mesti kekal dalam struktur folder asal.

## Terbitkan di GitHub Pages
1. Cipta repositori GitHub baharu, contohnya `pek-tugasan-2027`.
2. Muat naik semua kandungan folder ini ke akar repositori (termasuk `assets/` dan `staff-data.json`).
3. Buka **Settings → Pages**.
4. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, kemudian **Save**.
5. Tunggu proses penerbitan selesai. URL lazimnya `https://USERNAME.github.io/pek-tugasan-2027/`.

## Privasi
Tiada nombor kad pengenalan, hash IC, atau nombor telefon disimpan dalam projek ini. Pemilihan nama ialah kawalan paparan sahaja dan bukan pengesahan identiti. Oleh sebab ini aplikasi statik, sesiapa yang mengakses laman boleh memilih mana-mana nama guru dan melihat tugasan yang diterbitkan.

## Nota kualiti data
Data tugasan diekstrak secara automatik daripada jadual PDF. Susun atur asal mempunyai beberapa teks yang bertindih/terpotong; semak ejaan dan pemisahan tugasan pada kad sebelum penggunaan rasmi. Tahap rarity ialah pengelasan automatik berdasarkan kata kunci dan contoh tahap yang ditetapkan dalam spesifikasi.
