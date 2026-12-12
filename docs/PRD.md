# FrostBites — Product Requirements Document
Version 1.0 | Frontend demo | Customer only

## 1. Product vision
FrostBites — Freshness in Every Bite adalah toko frozen food digital berbahasa Indonesia untuk rumah tangga, mahasiswa dan pekerja. Tujuan: menemukan produk, membandingkan harga, dan menyelesaikan simulasi pembelian secara mudah di desktop maupun mobile.

## 2. Scope
React Vite, TypeScript, Tailwind CSS. Customer saja; tidak ada admin, backend, database, API pembayaran, pengiriman nyata, localStorage, sessionStorage atau IndexedDB. JSON menjadi seed immutable; seluruh perubahan hanya di RAM dan hilang ketika reload. Jangan meminta data kartu, OTP, atau pembayaran nyata. Semua transaksi diberi label simulasi.

## 3. Catalog and seed requirements
Sediakan minimal 36 produk individual (4 per kategori) dan 3 bundle. Setiap produk memiliki ID, slug, nama, kategori, harga IDR integer, harga promo opsional, stok integer, berat gram, deskripsi, bahan, alergen (dummy), instruksi penyimpanan dan memasak, gambar relevan, rating dan ulasan dummy. Gunakan merek fiktif; jangan mengklaim sertifikasi nyata. Contoh seed:

| Kategori | Empat produk |
|---|---|
| Nugget | Chicken Original, Crispy Chicken, Cheese Nugget, Spicy Nugget |
| Sosis | Beef Original, Chicken Sausage, Bratwurst, Smoked Sausage |
| Dimsum | Siomay Ayam, Hakau Udang, Gyoza, Dimsum Keju |
| Bakso | Bakso Sapi, Bakso Ayam, Bakso Ikan, Bakso Urat |
| Seafood | Udang Kupas, Fillet Dori, Cumi Ring, Fish Stick |
| Kentang dan camilan | French Fries, Potato Wedges, Hash Brown, Cireng |
| Daging beku | Beef Slice, Chicken Breast, Beef Patty, Minced Beef |
| Ready to cook | Chicken Katsu, Karaage, Chicken Teriyaki, Beef Bulgogi |
| Dessert dan es krim | Vanilla Ice Cream, Chocolate Ice Cream, Mochi, Frozen Waffle |

Bundle: Paket Anak, Paket BBQ, Paket Dimsum. Harga contoh Rp18.000–Rp150.000; stok bervariasi termasuk produk habis. Foto harus sesuai jenis makanan; data bahan/alergen/berat adalah ilustrasi, bukan label pangan resmi.

## 4. Functional requirements and acceptance criteria
| ID | Feature | Requirement / acceptance |
|---|---|---|
| FR01 | Homepage | Hero carousel 3 slide dengan kontrol manual, kategori 9, flash sale, bestseller, bundle, benefit, footer; semua CTA menuju halaman/produk yang relevan. |
| FR02 | Catalog | Grid produk, kategori, filter rentang harga, stok, promo, rating; sorting harga naik/turun, rating, nama, default; pagination 12 item; reset filter dan empty state. |
| FR03 | Search | Pencarian nama/kategori case-insensitive, trim, debounce 250 ms; kombinasi filter AND; reset halaman saat query berubah; query URL dapat dibagikan. |
| FR04 | Detail | Galeri, harga, berat, stok, bahan, alergen, penyimpanan, cara masak, rating, review, related products; quantity 1..available; disable add saat stok nol. |
| FR05 | Cart | Tambah, hapus, ubah jumlah, subtotal, diskon, ongkir, total; gabungkan item sama; quantity tidak boleh melampaui stok termasuk komponen bundle. |
| FR06 | Checkout | Login diperlukan; alamat, nama, telepon, catatan, ringkasan, voucher, metode pembayaran; validasi inline; konfirmasi menghasilkan satu order, snapshot harga, pengurangan stok dan cart clear secara atomik. |
| FR07 | Wishlist | Guest dapat toggle wishlist; daftar item dapat dipindahkan ke cart jika stok cukup; empty state dan CTA katalog. |
| FR08 | Orders | Hanya order akun aktif; daftar dengan status, detail item, total dan tanggal; filter status; tombol tracking. |
| FR09 | Voucher | NUSA tidak digunakan; FROST10 diskon 10% maks Rp20.000 min subtotal Rp75.000; FRESH15 potongan Rp15.000 min Rp120.000; satu voucher per order, dapat dilepas, tidak berlaku pada ongkir. |
| FR10 | Reviews | Tampilkan rating dan komentar; hanya pemilik order delivered dapat memberi satu ulasan per produk per order; rating 1–5, komentar 10–500 karakter; rating agregat diperbarui. |
| FR11 | Profile | Edit nama, telepon dan alamat dummy; validasi; logout; perubahan hanya RAM. |
| FR12 | Flash sale | Countdown 2 jam dari awal sesi; harga promo berlaku sebelum deadline; setelah habis kembali normal dan checkout menghitung ulang; tidak restart saat pindah route. |
| FR13 | Bundles | Detail isi paket, harga paket dan hemat dibanding harga reguler komponen; stok efektif berdasarkan komponen; tidak ada diskon flash tambahan pada bundle. |
| FR14 | Tracking | Timeline status dengan timestamp; tombol demo 'Majukan status' hanya pada order sendiri; urutan tidak dapat dilompati; delivered terminal. |
| FR15 | Auth | Login/register dummy, email unik case-insensitive, password min 8 karakter; akun demo customer@frostbites.test / Demo1234; route guard dan redirect kembali; tidak ada keamanan produksi. |

## 5. Business rules
- Harga rupiah integer; harga efektif = promo aktif atau harga reguler. Bundle memakai harga paket tetap. Subtotal = jumlah harga efektif × kuantitas; diskon voucher dihitung dari subtotal, persentase dibulatkan ke bawah; total = subtotal - diskon + ongkir. Ongkir flat Rp15.000 untuk cart nonempty; Rp0 jika kosong. Tidak ada pajak tambahan.
- Contoh: subtotal Rp100.000 + ongkir Rp15.000 - FROST10 Rp10.000 = Rp105.000. Voucher tidak memenuhi minimum harus dilepas dengan pesan jelas.
- Cart tidak mereservasi stok. Saat checkout, hitung ulang seluruh harga dan kebutuhan stok agregat (produk individual + komponen bundle); jika berubah, tampilkan perubahan dan minta konfirmasi ulang. Cegah double submit. Jangan buat order atau kurangi stok jika validasi gagal.
- QRIS: tampilkan ilustrasi non-scannable dan tombol simulasi berhasil/gagal. Transfer: instruksi fiktif tanpa nomor rekening nyata, tombol simulasi berhasil/gagal. Gagal tidak membuat order atau mengurangi stok. COD: status pembayaran unpaid hingga delivered; tidak ada pembayaran nyata.
- Status order: confirmed → packing → shipped → delivered. QRIS/transfer sukses = paid; COD = unpaid sampai delivered lalu paid. Simulasi status hanya melalui tombol demo. Tidak ada pembatalan/refund dalam scope.
- Guest cart/wishlist dipindah ke akun saat login, dengan deduplikasi dan validasi stok. Logout mengosongkan tampilan data akun, tetapi menyimpan state akun di RAM; login ulang memulihkan state akun. Order, profil dan ulasan terikat user ID. Reload menghapus seluruh perubahan termasuk login.
- Alamat wajib 10–250 karakter, nama 2–80, telepon 8–15 digit (boleh awalan +), email valid, catatan maks 250. Gunakan data fiktif saja.

## 6. User flows
Guest → Home → Catalog/search → Detail → Cart → Login/register → Checkout → Payment simulation → Success → Order detail → Tracking → Delivered → Review.
Guest/customer → Wishlist → Detail/cart. Customer → Profile → Edit → Save/logout. Home → Flash sale/bundle → Detail → Cart.

## 7. Nonfunctional requirements
Responsive 360–1440+ px, tanpa horizontal overflow; keyboard navigation, visible focus, label form, alt text, reduced motion, WCAG AA target. Lazy-load gambar nonhero, fallback lokal, skeleton hanya saat proses nyata, error boundary, not-found route. Tidak ada tombol dekoratif yang terlihat aktif tetapi tidak bekerja. UI Indonesia; identifier dan komentar kode Inggris. Format harga Intl.NumberFormat('id-ID', {style:'currency',currency:'IDR',maximumFractionDigits:0}).

## 8. Definition of done
Semua FR lolos pengujian; demo login/register, pencarian/filter, cart/bundle stock, voucher, tiga pembayaran, order tracking, review, profile, reset reload diuji. Tidak ada broken image/link, console error, placeholder page atau data sensitif nyata. npm run lint, npm run test, npm run build sukses. Uji viewport 360, 768, 1024, 1440. Dokumentasikan setup dan batas simulasi di README.
