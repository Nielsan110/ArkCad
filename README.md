# ArkCad

Fan-made **Arknights: Endfield** AIC factory planner & simulator in the browser.

**Live App: https://nielsan110.github.io/ArkCad/**

---

<details open>
<summary><strong>🇬🇧 English</strong> (click to expand / collapse)</summary>

<br>

Design your AIC factory layout with machines, belts, and pipes directly in the browser, then simulate production, power, and bottlenecks before building in-game. No account or installation required.

### What You Can Do
- Build layouts with machines, belts, pipes, Splitters, Convergers, and bridges.
- Simulate factory output: item rates per minute, machine utilization, and power draw.
- Detect broken belts/pipes, overlapping buildings, and unconnected machines.
- Calculate Stock Bills per minute, depot fill times, and raw material sufficiency.
- Plan farm plots (Agricultural Test Site, Eco-Farm, Si's Painting) with Sprinklers, pumps, and Auto-Farmers to estimate daily harvest.
- Export layouts as PNG images, standalone HTML reports, CSV tables, JSON backups, or shareable links/codes.

### Quick Start
1. **Pick a starting point.** Click **Baru** (*New*) and choose a blank grid or a preset layout.
2. **Place machines.** Select a machine from the left list, then click the canvas (`R` to rotate, `Esc` to stop).
3. **Choose a recipe.** Click a placed machine and select its recipe in the **Properti** tab.
4. **Connect routes.** Press `E` for belts or `Q` for pipes. Click an output port, add waypoints, and click an input port.
5. **Inspect results.** Check the right-hand tabs to fix any warnings or bottlenecks.
6. **Build in-game.** Export a PNG via **Unduh dan bagikan** (*Download & Share*) as your visual reference.

### Right Panel Tabs
| Tab | Purpose |
| :--- | :--- |
| **Properti** | Layout settings and details of the selected machine or route |
| **Periksa** | Buildability check, issue list, and how to fix each problem |
| **Neraca** | Output rates, revenue, outposts, materials, pumps, and machine efficiency |
| **Rantai** | Required machines and ingredients for any target item |
| **Jalur** | All belt and pipe segments, highlighting the longest and broken routes |

> Fill in your mining rates per minute and outpost levels in the **Neraca** tab so calculations match your account.

### Farm Mode (*Kebun*)
Click **Kebun** in the top bar to plan crop plots in Agricultural Test Site, Eco-Farm, or Si's Painting (separate from factories, no Planting/Seed-Picking Units needed):
1. Place 4×4 plots from the left panel inside the farm bounds.
2. Place Sprinklers facing the plots and connect pipes from pumps (blue boxes show coverage).
3. Check the **Panen** tab for daily yields and required items.

*(Growth times, yield per plot, Sprinkler range, and plot area are currently estimates — compare with in-game values.)*

### Keyboard Shortcuts
| Action | Key |
| :--- | :--- |
| Select / move | `V` |
| Belt / pipe | `E`, `Q` |
| Splitter / Converger / bridge | `S`, `G`, `B` |
| Control Port | `F` |
| Drag-erase | `H` |
| Rotate / move | `R`, `M` |
| Search machine list | `A` |
| Copy / paste | `Ctrl+C`, `Ctrl+V` |
| Undo / redo | `Ctrl+Z`, `Ctrl+Y` |
| Fit to screen | `Home` |

### Saving & Sharing
Layouts auto-save in your browser (`localStorage`), restoring your last design, zoom level, and active tab when reopened.

> **Note:** Clearing browser data erases saved layouts, and saves do not sync across devices. Back up or share via **Unduh dan bagikan**:

| Format | Use Case |
| :--- | :--- |
| **PNG Image** | Reference blueprint while building in-game |
| **HTML Report** | Full layout and tables viewable offline without ArkCad |
| **CSV Table** | Open in Excel or spreadsheets |
| **JSON File** | Editable backup of your design |
| **Share Link / Code** | Send to friends to open your layout directly |

### Notes & Limitations
- Numbers come from simulation and may differ slightly from in-game results.
- In-game blueprint codes cannot be imported/exported due to proprietary format; rebuild manually from your exported layout.
- Some values (such as pylon range and Protocol Stash rate limits) are estimates; check the **Periksa** tab for items to verify in-game.
- Each area supports only one PAC.

### Credits & Disclaimer
ArkCad is a fan-made tool and is not affiliated with Hypergryph or GRYPHLINE. All names, item icons, and building art belong to the rights holders of *Arknights: Endfield*.

- Machine & recipe data: [endfield-calc](https://github.com/JamboChen/endfield-calc) by JamboChen (MIT License, see [LICENSE-endfield-calc.txt](LICENSE-endfield-calc.txt)).
- Sell prices: [endfield.wiki.gg](https://endfield.wiki.gg).
- Icons and images are loaded dynamically from endfield-calc and endfield.wiki.gg and are not stored in this repository.

</details>

<details>
<summary><strong>🇮🇩 Bahasa Indonesia</strong> (klik untuk buka / tutup)</summary>

<br>

Perancang pabrik AIC **Arknights: Endfield** buatan penggemar. Susun mesin, sabuk, dan pipa langsung di browser, lalu lihat hasil simulasinya sebelum membangun di game. Tidak perlu akun dan tidak perlu dipasang.

### Yang Bisa Dilakukan
- Menyusun denah dengan mesin, sabuk, pipa, Splitter, Converger, dan jembatan.
- Mensimulasikan pabrik: laju tiap barang, persen kerja tiap mesin, dan pemakaian daya.
- Memeriksa jalur putus, bangunan bertumpuk, dan mesin yang belum tersambung.
- Menghitung Stock Bill per menit, kapan depot penuh, dan apakah bahan cukup.
- Merancang kebun di lahan tanam dengan petak, Sprinkler, pompa, dan Auto-Farmer, lalu menghitung hasil panennya.
- Mengunduh hasil sebagai gambar PNG, laporan HTML, tabel CSV, berkas JSON, atau tautan/kode bagi.

### Cara Pakai
1. **Pilih titik awal.** Klik **Baru**, lalu pilih kisi kosong atau salah satu denah yang sudah jadi.
2. **Taruh mesin.** Klik mesin di daftar kiri, lalu klik kanvas. Tombol `R` memutar, `Esc` selesai.
3. **Pilih resep.** Klik mesin di kanvas, lalu pilih resepnya di tab **Properti**.
4. **Sambungkan jalur.** Tekan `E` untuk sabuk atau `Q` untuk pipa. Klik port keluar, klik titik-titik belokannya, lalu klik port masuk untuk menyelesaikan.
5. **Cek hasilnya.** Lihat tab di panel kanan, lalu betulkan yang masih bermasalah.
6. **Bangun di game.** Unduh gambarnya lewat **Unduh dan bagikan**, lalu bangun ulang sambil melihat gambar itu.

### Panel Kanan
| Tab | Isinya |
| :--- | :--- |
| **Properti** | Pengaturan rancangan dan detail mesin atau jalur yang dipilih |
| **Periksa** | Bisa dibangun atau tidak, daftar masalah, dan cara membetulkannya |
| **Neraca** | Produk, pendapatan, pos depan, bahan, pompa, dan kerja mesin |
| **Rantai** | Mesin dan bahan yang dibutuhkan untuk membuat suatu barang |
| **Jalur** | Semua ruas sabuk dan pipa, termasuk yang terpanjang dan yang putus |

> Di tab **Neraca**, isi hasil tambangmu per menit dan level pos depan supaya perhitungannya sesuai akunmu.

### Kebun
Klik **Kebun** di bilah atas untuk merancang lahan tanam di Agricultural Test Site, Eco-Farm, atau Si's Painting. Lahan ini terpisah dari pabrik, jadi tidak memakai Unit Penanam dan Unit Petik Benih.

1. Taruh petak dari daftar kiri. Tiap petak 4×4 dan harus di dalam area.
2. Pasang Sprinkler menghadap petak, lalu sambungkan pipa dari pompa. Kotak biru menunjukkan jangkauannya.
3. Lihat tab **Panen** untuk hasil per hari dan barang yang perlu disiapkan.

*(Waktu tumbuh, hasil per petak, jangkauan Sprinkler, dan luas lahan masih perkiraan, jadi samakan dengan yang kamu lihat di game.)*

### Tombol Pintasan
| Perintah | Tombol |
| :--- | :--- |
| Pilih dan pindah | `V` |
| Sabuk, pipa | `E`, `Q` |
| Splitter, Converger, jembatan | `S`, `G`, `B` |
| Control Port | `F` |
| Hapus dengan seret | `H` |
| Putar, pindah | `R`, `M` |
| Cari di daftar mesin | `A` |
| Salin, tempel | `Ctrl+C`, `Ctrl+V` |
| Urung, ulang | `Ctrl+Z`, `Ctrl+Y` |
| Pas layar | `Home` |

### Menyimpan dan Berbagi
Rancangan tersimpan otomatis di browser yang kamu pakai. Rancangan terakhir, zoom, dan tab yang terbuka kembali saat halaman dibuka lagi.

> **Catatan:** Rancangan bisa hilang kalau data browser dibersihkan, dan tidak ikut pindah ke perangkat lain. Simpan cadangannya lewat **Unduh dan bagikan**:

| Pilihan | Kegunaan |
| :--- | :--- |
| **Gambar PNG** | Acuan saat membangun di game |
| **Laporan HTML** | Denah dan semua tabel, bisa dibuka tanpa ArkCad |
| **Tabel CSV** | Dibuka di Excel |
| **Berkas JSON** | Cadangan rancangan, bisa dibuka dan diubah lagi |
| **Tautan / kode bagi** | Dikirim ke teman supaya denahnya langsung terbuka |

Untuk membuka kiriman, klik tautannya, atau pilih **Buka** lalu tempel kodenya atau pilih berkasnya. Kalau tautannya terpotong di aplikasi chat, kirim berkas JSON saja.

### Yang Perlu Diperhatikan
- Angka berasal dari simulator dan belum tentu sama persis dengan game.
- Kode cetak biru game tidak bisa diimpor atau diekspor karena formatnya tertutup. Denah harus dibangun ulang di game.
- Beberapa nilai masih perkiraan, misalnya jangkauan tiang dan batas laju Protocol Stash. Tab **Periksa** mencantumkan yang perlu dicek di game.
- Satu lahan hanya bisa punya satu PAC.

### Sumber dan Hak
ArkCad adalah alat buatan penggemar dan tidak berafiliasi dengan Hypergryph atau GRYPHLINE. Nama, ikon barang, dan gambar bangunan milik pemegang hak *Arknights: Endfield*.

- Data mesin dan resep: [endfield-calc](https://github.com/JamboChen/endfield-calc) oleh JamboChen, lisensi MIT (lihat [LICENSE-endfield-calc.txt](LICENSE-endfield-calc.txt)).
- Harga jual: [endfield.wiki.gg](https://endfield.wiki.gg).
- Ikon dan gambar dimuat dari endfield-calc dan endfield.wiki.gg saat halaman dibuka, dan tidak disimpan di repositori ini.

</details>
