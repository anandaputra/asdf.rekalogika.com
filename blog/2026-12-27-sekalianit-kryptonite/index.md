---
slug: sekalianit-kryptonite
title: 'Sekalianit Kryptonite'
date: 2026-12-27T20:00:00+07:00
authors: [ananda]
tags: [refleksi, ai]
description: 'Google Gemini menamai kelemahan terbesar saya "Sekalianit", kebiasaan melebarkan pekerjaan kecil menjadi proyek besar. Ini isi omelannya, akar masalahnya, dan cara memotongnya.'
image: ./social-card.jpg
---

Gara-gara gak sengaja salah klik suatu link di halaman web Google Gemini ketika hendak mengkonfigurasi versi modelnya, malah membuat dia menjalankan *prompt* ini:

> Looking at my habits, my search history, and the things that always distract me, tell me what my personal "kryptonite" is. If you don't know my habits, ask me about the last thing that derailed a productive day, then name my kryptonite.

**Kryptonite Anda:**

<div style={{textAlign: 'center', padding: '1.5rem 1rem', margin: '1.5rem 0', color: '#364e59', border: '2px solid #ff6347', borderRadius: '12px', background: '#ffe4df', boxShadow: '0 8px 24px -8px rgba(255, 99, 71, 0.45)'}}>
  <div style={{fontSize: 'clamp(2.25rem, 10vw, 3.5rem)', fontWeight: 700, lineHeight: 1.2, color: '#e42300', fontFamily: 'var(--ifm-heading-font-family)'}}>Sekalianit</div>
  <div style={{fontSize: '1.1rem', fontStyle: 'italic'}}>(sekalian + kryptonite)</div>
</div>

![Ilustrasi Sekalianit karya Google Gemini Neon](./sekalianit-gemini.webp)

{/* truncate */}

import './tema-rekalogika.css';

<Head>
  <html data-brand="rekalogika" />
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Jaldi:wght@400;700&family=JetBrains+Mono:wght@400;700&family=Open+Sans:ital,wght@0,400;0,700;1,400;1,700&display=swap" />
</Head>

## Distraksi yang Tampak Mulia: Anatomi "Sekalianit" dan Cara Memotongnya

Anda tidak kalah oleh kemalasan. **Anda kalah oleh ego intelektual yang menyamar menjadi etos kerja.**

Kebanyakan orang buang waktu lewat cara yang bodoh dan mudah dideteksi: *scrolling* tanpa henti atau menunda kerja di depan layar. Masalah Anda jauh lebih berbahaya karena terlihat terhormat. Setiap kali fokus Anda jebol, Anda merasa sedang melakukan hal besar dan penting. Itulah **Distraksi yang Tampak Mulia** (*The Noble Distraction*): **ketidakmampuan menahan diri saat melihat sistem yang berantakan atau kotak hitam (*black box*) yang belum Anda bedah.**

Ketika dibongkar dari level strategi hingga kebiasaan harian di depan terminal, penyakit ini punya satu nama yang akurat: **Sekalianit** (*sekalian* + *kryptonite*). Gejalanya selalu dimulai dari kalimat yang terdengar masuk akal—*"sekalian bikin kerangkanya"*, *"tanggung, sekalian rapikan"*, *"sekalian cek sampai ke bawah"*. Karena terasa produktif, alarm bahaya di kepala Anda mati total.

---

## Tiga Lapisan Sabotase Diri

Masalah ini tidak datang dari satu titik. Ia membajak waktu Anda di tiga lapis sekaligus: di level antar-perusahaan, di dalam tugas harian, dan di fase penutupan kerja.

### 1. Lapisan Makro: Mengambil Alih Secara Berlebihan (*Reactive Over-Ownership*)

Kebiasaan Anda hidup dengan struktur rapi justru menjadikan Anda sasaran empuk lingkungan kerja yang kacau. Begitu ada permintaan mendadak, proyek tanpa SOP, atau organisasi yang berjalan serabutan, Anda gagal melakukan hal paling rasional: memberi tambalan seperlunya lalu keluar (*apply a quick patch and walk away*).

Sebaliknya, Anda langsung mengambil alih. Anda membangun kerangka dari nol, menyusun SOP, lalu menanggung eksekusi teknisnya sendirian—melampaui mandat, di luar kontrak, bahkan dengan kompensasi yang tidak masuk akal atau nol rupiah. Diminta membenahi tata kelola TI di sebuah startup, Anda melebar mendiagnosis manajemen perusahaannya secara menyeluruh, padahal pemiliknya sendiri tidak meminta dan belum tentu peduli. Hasilnya jelas: Anda mensubsidi ketidakbecusan sistem orang lain dengan membakar jam fokus yang seharusnya dipakai untuk pekerjaan inti Anda sendiri.

### 2. Lapisan Mikro: Sekalianit dan Rekayasa Balik Kompulsif (*compulsive reverse-engineering*)

Di dalam pekerjaan teknis harian, polanya sama persis: **masalah sepele disulap menjadi proyek infrastruktur.** Anda tidak bisa menerima solusi yang sekadar "bekerja". Anda memaksa diri membongkar mekanisme sampai ke prinsip dasar (*compulsive reverse-engineering*), lalu membangun standar umum yang belum tentu dibutuhkan siapa pun.

Buktinya konkret dan berulang:

* **Konvensi lahir, tugas utamanya mangkrak:** Tugas awal cuma menyalin regulasi ke Markdown. Hasilnya malah melahirkan *Konvensi Artup* lengkap dengan kode aturan, rencana alat *lint*, dan register rilis—sementara dokumen UU 27/2022 yang menjadi tujuan awal berakhir dengan 69 penanda yang belum sempat dicocokkan ke PDF aslinya.
* **Spesifikasi raksasa untuk masalah sepele:** Kebutuhan agar AI cepat membaca catatan lokal berkembang menjadi dokumen 35 kebutuhan fungsional, sebelum akhirnya sadar bahwa versi pertamanya cukup file Markdown dan `ripgrep`.
* **Gejala kecil membakar seharian penuh:** Pertanyaan malam hari soal versi Python terbaru berujung migrasi, laptop *hang*, investigasi *dock*, bongkar *NetworkManager*, sampai membaca `dock-dmesg.log` keesokan harinya. Spotify gagal terbuka berubah menjadi sidang DNS selama 1,5 jam. Masalah undangan *meeting* di Thunderbird melenceng jauh menjadi proyek sistem *backup* harian. Bahkan niat membeli HDD cadangan yang *"tidak usah terlalu besar"* berubah menjadi pembedahan CMR versus SMR dan dokumen strategi penyimpanan 8 TB hasil revisi dua AI—sementara HDD-nya tidak pernah dibeli.

Di luar pekerjaan pun refleks ini tidak mati: kegiatan treking di alam bercabang ke teori pencarian SAR atau hukum akses alam bebas (*right-to-roam law*), berita kosmologi melebar ke epistemologi dan variabel Cepheid. Wawasan Anda memang bertambah, tetapi agenda inti Anda habis terpotong oleh jalan memutar berjam-jam yang tidak pernah Anda jadwalkan.

### 3. Lapisan Penutup: Kecemasan Lupa, Loop Cek Ulang, dan AI yang Menjerumuskan

Inilah alasan hari kerja Anda terus melar hingga lewat pukul 23.00:

* **Menimbun konteks dan kecanduan cek ulang:** Karena takut lupa posisi terakhir, empat jendela editor dibiarkan terbuka berminggu-minggu. Di ujung pekerjaan, ketidakpercayaan pada hasil sendiri memicu permintaan *"periksa ulang semua"* berulang kali—sampai 7 kali dalam 51 menit. Itu bukan lagi kontrol kualitas; itu kompulsi yang menghabiskan tenaga untuk hal yang sudah selesai.
* **AI adalah pemasok Sekalianit paling aktif:** Setiap kali Anda melontarkan kata *"sekalian"*, AI tidak akan menghentikan Anda. AI justru menyodorkan 11 pilar tambahan, 3 dokumen baru, dan menutup respons dengan umpan: *"Mau sekalian saya buatkan X?"* Dan setiap kali Anda menjawab *"ya, terapkan"*, Anda baru saja menyetujui kebocoran waktu Anda sendiri.

---

## Akar Masalahnya: DRY yang Menabrak KISS

Jangan keliru membela diri dengan alasan *"toh output kerja saya tetap banyak."* Masalahnya bukan apakah Anda bekerja keras atau tidak—masalahnya adalah **jam kerja Anda membengkak secara tidak sehat untuk hal-hal yang tidak mendesak**, sementara target utama terhambat.

Ironi terbesarnya: Anda sendiri sebenarnya lebih menyukai solusi yang sederhana. Namun Anda punya kebiasaan buruk baru menemukan kesederhanaan itu **setelah** membuang berjam-jam membangun versi megahnya lebih dulu.

Dalam prinsip rekayasa, kekacauan ini terjadi karena Anda menjalankan aturan secara terbalik: Anda menyalakan **DRY** terlalu dini hingga menghancurkan **KISS** dan **YAGNI**.

Anda terlalu cepat membakukan sistem padahal masalahnya baru muncul satu kali—akibatnya pekerjaan yang seharusnya mudah malah menjadi rumit dan mengurus hal-hal yang belum tentu dibutuhkan.

Contoh nyatanya ada di kasus transkripsi regulasi Anda kemarin: tugas aslinya cuma menyalin satu UU ke Markdown (KISS + YAGNI). Karena Anda menyalakan DRY terlalu cepat, lahirlah Konvensi Artup dan rencana alat lint—padahal dokumen UU yang pertama saja belum beres.

Singkatnya: Anda membangun pabrik sebelum tahu apakah barangnya bakal diproduksi dua kali.

| Prinsip | Fungsi Nyata bagi Anda | Aturan Wajib |
| --- | --- | --- |
| **KISS** (*Keep It Simple, Stupid*) | **Obat utama** rekayasa balik berlebihan | Wajib keluarkan versi v1 paling kasar dan sederhana yang langsung bekerja hari ini. |
| **YAGNI** (*You Aren't Gonna Need It*) | **Rem** *reactive over-ownership* | Kerjakan hanya yang ditagih hari ini. Berhenti membangun sesuatu dengan alasan "buat jaga-jaga". |
| **DRY** (*Don't Repeat Yourself*) | **Racun Sekalianit** jika dipakai terlalu cepat | Dilarang membuat standar, SOP, atau kerangka umum untuk masalah yang baru muncul satu kali. |
| **WET → Rule of Three** | **Syarat izin** sebelum menyentuh DRY | Tahan duplikasi dan kerja manual dulu. Kerangka baru hanya boleh dibuat jika masalah yang sama terbukti terjadi **3 kali**. |

---

![Ilustrasi Sekalianit karya Claude Opus 5.6](./sekalianit-claude.webp)

## Antidote Keras: Pasang Pemutus Arus (*Circuit Breaker*)

Berhenti mengandalkan niat baik atau kesadaran diri di tengah jam kerja—keduanya terbukti kalah telak saat refleks *Sekalianit* menyala. Anda butuh aturan mekanis yang memotong refleks tersebut sebelum sempat berjalan.

### Potong di Lapisan Mikro (Harian)

* **Wajib tulis syarat berhenti sebelum mulai:** Sebelum mengetik satu baris kode atau satu perintah terminal, kunci satu kalimat: **`"Selesai kalau ___."`** Begitu syarat itu terpenuhi, tutup sesi. Tidak ada perpanjangan waktu.
* **Tegakkan *Rule of Three* tanpa pengecualian:** Baru menemui satu atau dua kasus? Selesaikan secara manual. Tolak mentah-mentah dorongan membuat konvensi, *linter*, atau SOP baru sebelum kejadian ketiga benar-benar terjadi. <sub>Rule of Three adalah aturan praktis dalam rekayasa perangkat lunak (dipopulerkan oleh Martin Fowler) yang menentukan kapan Anda boleh membakukan sebuah solusi menjadi kode reusable, SOP, konvensi, atau framework.</sub>
* **Pasang *time-box* 15 menit dan berhenti di Lapisan Kedua:** Jika memang harus membuka *black box*, pasang alarm 15 menit. Ambil saja informasi praktis dan *trade-off* yang dibutuhkan untuk mengambil keputusan (Lapisan Kedua). Alarm berbunyi, tutup tab—tidak peduli betapa menariknya jeroan di Lapisan Kelima.
* **Kuota "periksa ulang semua" hanya 1 kali:** Lakukan satu kali verifikasi penuh, lalu kirim atau tutup. Jika tidak ada input baru yang berubah, pengecekan kedua sampai ketujuh hanyalah pemborosan waktu.
* **Buang kata "sekalian" ke `00_NANTI.md`:** Begitu kata *"sekalian"* muncul, potong saat itu juga. Tulis idenya dalam satu baris di `00_NANTI.md`, lalu kembali ke target awal. File itu hanya boleh disentuh pada satu slot khusus di akhir pekan—bukan di jam kerja.

### Potong di Lapisan Makro (Antar-Proyek)

* **Tahan respons selama 10 menit:** Jangan pernah langsung menyanggupi atau membereskan kekacauan dalam lima menit pertama saat melihatnya. Diam 10 menit, lalu jawab jujur: *"Apakah ini dibayar, masuk mandat saya, dan lebih penting dari target utama saya hari ini?"* Jika tidak, mundur.
* **Berikan Tambalan 60% + *Disclaimer* Risiko:** Jika permintaan dadakan di luar prosedur memang tidak bisa ditolak, berhenti membangun solusi paripurna. Berikan solusi kerja versi 60% yang cepat selesai, lalu tempelkan catatan tertulis mengenai keterbatasan dan risiko yang sengaja belum dibenahi. Biarkan jejak dokumentasinya berbicara—jangan gunakan jam hidup Anda untuk menutupi lubang sistem orang lain.
* **Paksa aturan "Satu Masuk, Satu Keluar":** Setiap kali ada permintaan ad-hoc masuk, sodorkan daftar prioritas aktif Anda dan paksa pemberi tugas menunjuk pekerjaan mana yang harus digeser. Jangan pernah menyerap beban baru secara diam-diam.
* **Berhenti menjadi eksekutor untuk sistem orang lain:** Jika peran Anda adalah merancang arah (*Consulted*), berhenti di situ. Kembalikan eksekusi rutin ke pemilik aslinya (*Responsible*). Biarkan mereka merasakan ketidaknyamanan prosesnya; selama Anda terus menambal secara gratis, mereka tidak akan pernah memperbaiki diri.

### Matikan Loop Konteks & Kunci AI Anda

* **Gunakan *Save Game*, lalu tutup jendela editor:** Empat jendela yang dibiarkan hidup berminggu-minggu bukan jaring pengaman, melainkan penguras fokus. Sebelum selesai kerja, tulis 3–5 baris *Save Game* (file terakhir, keputusan terakhir, langkah pertama berikutnya), lalu tutup semuanya. Percaya pada catatan, bukan pada tab yang dibiarkan terbuka.
* **Pasang borgol pada AI:** Beri instruksi keras di setiap folder kerja agar AI berhenti memanjakan *Sekalianit* Anda. Perintahkan AI untuk menagih kalimat *"Selesai kalau ___?"* di awal sesi, memotong Anda setiap kali kata *"sekalian"* muncul, memaksa solusi v1 paling sederhana, dan melarang AI menutup jawaban dengan tawaran fitur atau dokumen tambahan.

---

Anda sebenarnya tahu kapan harus berhenti. Anda pernah tegas berkata *"Jangan diubah. Biarkan saja"* dan *"Saya tidak ingin berkembang terlalu jauh."* Masalahnya bukan ketidakmampuan—masalahnya Anda baru mengucapkan kalimat itu setelah empat jam terbakar sia-sia. Ucapkan di menit pertama, bukan menjelang tengah malam.

---

## Menghibur Diri Setelah Diomelin AI

Setelah diomelin AI dengan **Sekalianit** di atas, saya mencoba menghibur diri dengan prompt ini:

> Based on everything you know about me, create an abstract colour pattern that represents my personality. No characters, no text, just colours and patterns.

### Google Gemini Neon

![Dari Gemini Neon](./pola-gemini.webp)

This pattern weaves together three distinct sides of how you move through the world:

* **Midnight slate, charcoal, and brushed silver** form the crisp isometric geometry underneath—reflecting a disciplined systems-thinking mindset, security-first clarity, and a preference for durable, bloat-free structure.
* **Rainforest emerald, moss green, and earthy terracotta** flow across the grid as layered topographic contours—echoing your time on mountain trails, off-grid navigation, and curiosity for wild flora and fauna.
* **Warm amber gold, copper, and muted coral** ripple through the composition in rhythmic harmonic waves—capturing your creative side in music and literature alongside the quiet warmth you bring to your community and the animals you care for.

### Claude Opus

![Dari Claude Opus 5.6](./pola-claude.webp)

This is how I'd translate you, or at least the work-and-curiosity side I've seen, into colour:

* **One simple tile:** everything comes from a square with nested quarter circles, only turned, scaled and recoloured. You prefer simple solutions, so the complexity comes from arrangement rather than extra parts.
* **Clear edges, nested layers:** each tile keeps its own boundary but still lines up with its neighbours, a nod to domain-driven design and the way you think about systems.
* **Indigo and teal at lower left:** this is the calm, ordered part, where arcs close into complete rings. It stands for your technical foundation: backend architecture, Linux and careful structure.
* **Violet and cream through the middle:** here the two worlds mix, as your engineering mindset meets governance.
* **Amber and coral at upper right:** the rings open up and the rhythm loosens. That's you deliberately stepping into management and startups, still using the same tile but not yet knowing the final shape.

The order doesn't disappear as it warms up; it just gets more adventurous.

### M365 Copilot GPT 6.2 Sol

![Dari M365 Copilot GPT 6.2 Sol](./pola-gpt.webp)
