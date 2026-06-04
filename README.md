cat > /mnt/user-data/outputs/Ringkasan_SeniBudaya_Kelas8_PSAT.html << 'HTMLEOF'
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ringkasan Seni Budaya Kelas 8 - PSAT 2025/2026</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; }
  body { font-family:'Segoe UI',Arial,sans-serif; background:#fdf6f0; color:#222; }

  .cover {
    background: linear-gradient(135deg,#6d1b7b,#8e24aa,#d81b60);
    color:white; text-align:center; padding:50px 30px;
  }
  .cover h1 { font-size:2em; font-weight:900; margin-bottom:8px; }
  .cover h2 { font-size:1em; opacity:.85; margin-bottom:18px; }
  .badge { display:inline-block; background:rgba(255,255,255,.2); border:2px solid rgba(255,255,255,.4); border-radius:30px; padding:6px 18px; font-size:.85em; margin:4px; }

  .container { max-width:920px; margin:0 auto; padding:20px 18px 50px; }

  /* TOPIC BLOCK */
  .topic {
    background:white; border-radius:12px; margin-bottom:14px;
    box-shadow:0 2px 8px rgba(0,0,0,.07); overflow:hidden;
  }
  .topic-head {
    display:flex; align-items:center; gap:12px;
    padding:13px 18px; background:#fdf0ff;
    border-bottom:2px solid #e1bee7;
  }
  .topic-head .num {
    background:#8e24aa; color:white; border-radius:50%;
    width:30px; height:30px; display:flex; align-items:center;
    justify-content:center; font-size:.82em; font-weight:700; flex-shrink:0;
  }
  .topic-head .title { font-weight:700; font-size:.97em; color:#4a148c; }
  .topic-body { padding:12px 18px 15px 60px; font-size:.92em; line-height:1.72; color:#333; }

  /* BOXES */
  .def { background:#f3e5f5; border-left:4px solid #8e24aa; border-radius:0 6px 6px 0; padding:9px 13px; margin:9px 0; font-weight:600; color:#4a148c; }
  .tip { background:#fffde7; border-left:4px solid #f9a825; border-radius:0 6px 6px 0; padding:7px 13px; margin:8px 0; font-size:.9em; color:#5d4037; }
  .tip::before { content:"💡 "; }
  .info { background:#e8f5e9; border-left:4px solid #43a047; border-radius:0 6px 6px 0; padding:7px 13px; margin:8px 0; font-size:.9em; color:#1b5e20; }
  .info::before { content:"✅ "; }
  .warn { background:#fff3e0; border-left:4px solid #ef6c00; border-radius:0 6px 6px 0; padding:7px 13px; margin:8px 0; font-size:.9em; color:#4e342e; }
  .warn::before { content:"⚠️ "; }
  .eg { background:#fafafa; border:1px dashed #ce93d8; border-radius:6px; padding:7px 12px; margin:8px 0; font-size:.9em; color:#555; }
  .eg::before { content:"📌 "; font-weight:700; color:#6d1b7b; }

  /* TABLE */
  table { width:100%; border-collapse:collapse; margin:10px 0; font-size:.88em; }
  th { background:#7b1fa2; color:white; padding:8px 11px; text-align:left; }
  td { padding:7px 11px; border-bottom:1px solid #e8d5f0; }
  tr:nth-child(even) td { background:#fdf4ff; }

  /* GRID CARDS */
  .grid2 { display:grid; grid-template-columns:1fr 1fr; gap:10px; margin:10px 0; }
  .grid3 { display:grid; grid-template-columns:1fr 1fr 1fr; gap:10px; margin:10px 0; }
  .gcard { border:1px solid #ce93d8; border-radius:8px; padding:11px 13px; background:#fdf4ff; }
  .gcard .ico { font-size:1.6em; margin-bottom:4px; }
  .gcard strong { display:block; color:#6d1b7b; margin-bottom:5px; font-size:.93em; }
  .gcard p { font-size:.87em; color:#444; line-height:1.6; }
  .gcard .eg2 { font-size:.82em; color:#8e24aa; margin-top:5px; font-style:italic; }

  /* SECTION DIVIDER */
  .sec { background:linear-gradient(90deg,#f3e5f5,#fce4ec); border-left:5px solid #ab47bc; border-radius:0 8px 8px 0; padding:10px 16px; margin:28px 0 13px; font-weight:800; font-size:1em; color:#4a148c; }

  /* STEPS */
  .steps { margin:8px 0; }
  .step { display:flex; gap:10px; margin:7px 0; font-size:.91em; }
  .step .snum { background:#8e24aa; color:white; border-radius:50%; width:24px; height:24px; min-width:24px; display:flex; align-items:center; justify-content:center; font-size:.8em; font-weight:700; }
  .step .stxt { line-height:1.65; padding-top:2px; }

  /* WARNA GRID */
  .warna-grid { display:grid; grid-template-columns:1fr 1fr 1fr; gap:8px; margin:10px 0; }
  .warna-card { border-radius:8px; padding:10px 12px; color:white; font-size:.87em; }
  .w-primer { background:linear-gradient(135deg,#d32f2f,#e64a19,#1565c0); }
  .w-sekunder { background:linear-gradient(135deg,#e65100,#6a1b9a,#2e7d32); }
  .w-tersier { background:linear-gradient(135deg,#558b2f,#ef6c00); }
  .warna-card strong { display:block; font-size:1em; margin-bottom:5px; }

  /* SUMMARY */
  .summary { background:linear-gradient(135deg,#4a148c,#6d1b7b,#880e4f); border-radius:14px; padding:28px; margin-top:40px; color:white; }
  .summary h2 { text-align:center; font-size:1.4em; margin-bottom:18px; }
  .sum-grid { display:grid; grid-template-columns:1fr 1fr 1fr; gap:14px; }
  .scard { background:rgba(255,255,255,.13); border-radius:10px; padding:14px; }
  .scard h4 { font-size:.93em; margin-bottom:9px; border-bottom:1px solid rgba(255,255,255,.3); padding-bottom:6px; }
  .scard li { margin:4px 0 4px 15px; font-size:.85em; line-height:1.6; }

  .footer { text-align:center; color:#999; font-size:.82em; padding:26px; border-top:1px solid #e8d5f0; margin-top:30px; }

  @media print {
    .cover,.sec,.topic-head,.summary,.warna-card,th { -webkit-print-color-adjust:exact; print-color-adjust:exact; }
  }
</style>
</head>
<body>

<!-- COVER -->
<div class="cover">
  <h1>🎨 RINGKASAN SENI BUDAYA</h1>
  <h2>Kelas VIII SMP • Kurikulum Merdeka • PSAT 2025/2026 • SMP Yaspen Tugu Ibu 1</h2>
  <div class="badge">🌸 Ragam Hias</div>
  <div class="badge">🎨 Warna Alam</div>
  <div class="badge">✂️ Kolase & Mozaik</div>
  <div class="badge">👁️ Apresiasi Seni</div>
  <br><br>
  <div style="opacity:.75;font-size:.85em;">45 Soal Kisi-Kisi • Padat • Jelas • Mudah Dihafal</div>
</div>

<div class="container">

<!-- ============================== -->
<!-- BAGIAN 1: RAGAM HIAS -->
<!-- ============================== -->
<div class="sec">🌸 BAGIAN 1 — RAGAM HIAS NUSANTARA</div>

<!-- No 1: Pengertian -->
<div class="topic">
  <div class="topic-head"><span class="num">1</span><span class="title">Pengertian & Tujuan Ragam Hias Nusantara</span></div>
  <div class="topic-body">
    <div class="def">Ragam hias = motif/pola dekoratif khas berbagai daerah Indonesia yang mencerminkan budaya dan kearifan lokal setempat.</div>
    <p><strong>Tujuan mempelajarinya:</strong> mengenal warisan budaya, menumbuhkan cinta tanah air, mengembangkan kreativitas seni, dan memahami nilai filosofis di balik setiap motif.</p>
  </div>
</div>

<!-- No 3+42: Jenis Ragam Hias -->
<div class="topic">
  <div class="topic-head"><span class="num">3</span><span class="title">Jenis-Jenis Ragam Hias (4 Jenis Utama)</span></div>
  <div class="topic-body">
    <div class="grid2">
      <div class="gcard">
        <div class="ico">🌸</div>
        <strong>Flora</strong>
        <p>Terinspirasi dari tumbuhan: bunga, sulur, daun, akar. Paling banyak dipakai di berbagai daerah.</p>
        <div class="eg2">→ Ditemukan di: batik, ukiran, kain sulam, tenun, bordir</div>
      </div>
      <div class="gcard">
        <div class="ico">🦚</div>
        <strong>Fauna</strong>
        <p>Terinspirasi dari hewan yang punya makna simbolis. Banyak dipakai di Yogyakarta, Bali, Sumatra, Kalimantan, Sulawesi, Papua.</p>
        <div class="eg2">→ Contoh: burung cendrawasih (Papua), garuda, merak, naga</div>
      </div>
      <div class="gcard">
        <div class="ico">🔷</div>
        <strong>Geometris</strong>
        <p>Bentuk-bentuk matematika: garis lurus, lengkung, segitiga, lingkaran, kotak. Bersifat abstrak & simetris.</p>
        <div class="eg2">→ Contoh: Motif Kawung (lingkaran), Tumpal (segitiga), Pilin (huruf S)</div>
      </div>
      <div class="gcard">
        <div class="ico">👤</div>
        <strong>Figuratif</strong>
        <p>Menampilkan bentuk manusia atau tokoh tertentu. Berkaitan dengan cerita legenda atau kepercayaan.</p>
        <div class="eg2">→ Contoh: motif wayang, topeng, penari, tokoh pewayangan</div>
      </div>
    </div>
    <div class="tip">Cara cepat bedakan: Flora=tumbuhan | Fauna=hewan | Geometris=bentuk math | Figuratif=manusia/tokoh</div>
  </div>
</div>

<!-- No 4: Fungsi -->
<div class="topic">
  <div class="topic-head"><span class="num">4</span><span class="title">Fungsi Ragam Hias sebagai Simbol Budaya</span></div>
  <div class="topic-body">
    <div class="def">Ragam hias bukan sekadar hiasan — setiap motif menyimpan makna, nilai, dan identitas budaya suatu daerah.</div>
    <table>
      <tr><th>Fungsi</th><th>Penjelasan</th></tr>
      <tr><td><strong>Estetis</strong></td><td>Memperindah benda atau ruangan</td></tr>
      <tr><td><strong>Simbolis</strong></td><td>Melambangkan nilai, doa, atau kepercayaan tertentu</td></tr>
      <tr><td><strong>Identitas</strong></td><td>Menunjukkan asal daerah atau kelompok masyarakat</td></tr>
      <tr><td><strong>Ritual</strong></td><td>Digunakan dalam upacara adat atau keagamaan</td></tr>
    </table>
    <div class="eg">Motif batik Parang (Jawa) melambangkan kekuatan dan kewibawaan — dahulu hanya boleh dipakai raja.</div>
  </div>
</div>

<!-- No 6+31: Ragam hias Flora -->
<div class="topic">
  <div class="topic-head"><span class="num">6</span><span class="title">Ragam Hias Flora (Tumbuhan)</span></div>
  <div class="topic-body">
    <div class="def">Ragam hias flora menggunakan bentuk tumbuhan sebagai inspirasi utama. Paling banyak ditemukan hampir di semua daerah Indonesia.</div>
    <p>Wujudnya: bunga, sulur, daun, pohon, akar → ditemukan pada batik, ukiran kayu, kain sulam, kain tenun, bordir.</p>
    <div class="tip">Flora = identik dengan sulur daun yang meliuk-liuk dan bentuk bunga yang simetris.</div>
  </div>
</div>

<!-- No 10+25+36: Ragam hias Fauna -->
<div class="topic">
  <div class="topic-head"><span class="num">10</span><span class="title">Ragam Hias Fauna (Hewan)</span></div>
  <div class="topic-body">
    <div class="def">Ragam hias fauna menggunakan bentuk hewan yang biasanya memiliki makna simbolis khusus di daerah tersebut.</div>
    <p>Hewan yang dipilih biasanya merupakan hewan khas daerah itu.</p>
    <div class="eg">Papua: burung cendrawasih | Jawa: garuda, naga | Bali: burung merak | Kalimantan: burung enggang</div>
    <p style="margin-top:8px;"><strong>Hubungan dengan lingkungan masyarakat:</strong> hewan yang dipilih mencerminkan kehidupan alam sekitar dan kepercayaan masyarakat setempat. Ditemukan pada batik, ukiran, sulaman, anyaman, tenun, kain bordir.</p>
  </div>
</div>

<!-- No 14+33: Ragam Hias Geometris -->
<div class="topic">
  <div class="topic-head"><span class="num">14</span><span class="title">Ragam Hias Geometris — Contoh & Jenisnya</span></div>
  <div class="topic-body">
    <div class="def">Ragam hias geometris dikembangkan dari bentuk geometri yang kemudian distilasi sesuai keinginan pembuatnya. Banyak di Jawa, Sumatra, Kalimantan, Sulawesi, Papua.</div>
    <table>
      <tr><th>Motif</th><th>Bentuk</th><th>Makna</th></tr>
      <tr><td><strong>Kawung</strong></td><td>Lingkaran dibagi 4, garis lengkung berhadapan</td><td>Bersih, berguna bagi banyak orang. Berasal dari buah kolang-kaling.</td></tr>
      <tr><td><strong>Pilin</strong></td><td>Huruf S (pilin berganda = SS)</td><td>Dipakai di bagian tepi hiasan; pada batik berbentuk lengkung spiral</td></tr>
      <tr><td><strong>Tumpal</strong></td><td>Segitiga berjajar</td><td>Melambangkan kesuburan dan harapan</td></tr>
    </table>
  </div>
</div>

<!-- No 18: Figuratif -->
<div class="topic">
  <div class="topic-head"><span class="num">18</span><span class="title">Ragam Hias Figuratif (Manusia/Tokoh)</span></div>
  <div class="topic-body">
    <div class="def">Ragam hias figuratif menampilkan bentuk manusia atau tokoh-tokoh dari cerita legenda, kepercayaan, atau budaya setempat.</div>
    <div class="eg">Contoh: motif wayang orang, penari, tokoh pewayangan (Arjuna, Gatotkaca), topeng barongan.</div>
  </div>
</div>

<!-- No 12: Filosofi -->
<div class="topic">
  <div class="topic-head"><span class="num">12</span><span class="title">Filosofi Ragam Hias & Hubungan dengan Nilai Budaya</span></div>
  <div class="topic-body">
    <div class="def">Filosofi ragam hias = makna tersembunyi di balik motif yang mencerminkan pandangan hidup, kepercayaan, dan harapan masyarakat pembuatnya.</div>
    <table>
      <tr><th>Motif Batik Surakarta</th><th>Makna</th></tr>
      <tr><td>Kawung</td><td>Bersih dan berguna bagi banyak orang</td></tr>
      <tr><td>Parang</td><td>Lereng + ombak saling berhubungan = kehidupan tak terputus</td></tr>
      <tr><td>Sidomukti</td><td>Menjadi makmur, harapan rezeki melimpah</td></tr>
      <tr><td>Truntum</td><td>Penuntun — orang tua menjadi penuntun anak-anaknya</td></tr>
      <tr><td>Semen Rante</td><td>Keterkaitan perempuan dan laki-laki, untuk prosesi pernikahan</td></tr>
      <tr><td>Sekar Jagad</td><td>Bunga sedunia — indah dan cantik bagi siapa saja</td></tr>
      <tr><td>Sawat</td><td>Sayap burung garuda = simbol pelindung</td></tr>
    </table>
  </div>
</div>

<!-- No 27: Unsur pengulangan -->
<div class="topic">
  <div class="topic-head"><span class="num">27</span><span class="title">Fungsi Pengulangan Pola dalam Ragam Hias</span></div>
  <div class="topic-body">
    <div class="def">Pengulangan pola (repetisi) menciptakan ritme visual, keseimbangan, dan kesatuan sehingga motif terlihat harmonis dan estetis.</div>
    <p>Unsur penting ragam hias: <strong>Garis</strong> (kontur), <strong>Bentuk</strong> (motif), <strong>Warna</strong> (makna), <strong>Tekstur</strong> (permukaan), <strong>Repetisi</strong> (pengulangan pola konsisten).</p>
  </div>
</div>

<!-- No 21: Inspirasi -->
<div class="topic">
  <div class="topic-head"><span class="num">21</span><span class="title">Sumber Inspirasi Ragam Hias</span></div>
  <div class="topic-body">
    <div class="def">Ragam hias terinspirasi dari: alam sekitar, kepercayaan/religi, kehidupan sehari-hari, dan pengaruh budaya luar.</div>
    <p>🔹 Alam → tumbuhan, hewan, air, gunung<br>
    🔹 Religi → simbol doa, roh leluhur, kekuatan alam<br>
    🔹 Kehidupan → bertani, menangkap ikan, upacara adat<br>
    🔹 Budaya luar → Hindu-Buddha, Islam, Tiongkok, Eropa</p>
  </div>
</div>

<!-- No 29: Perbedaan ragam hias daerah -->
<div class="topic">
  <div class="topic-head"><span class="num">29</span><span class="title">Faktor Perbedaan Ragam Hias Antardaerah</span></div>
  <div class="topic-body">
    <div class="def">Setiap daerah punya ragam hias berbeda karena dipengaruhi lingkungan alam, kepercayaan, adat istiadat, dan pengaruh budaya luar yang masuk ke daerah itu.</div>
    <div class="eg">Daerah pantai → banyak motif ikan/laut | Daerah hutan → banyak motif tumbuhan | Daerah keraton → motif bermakna filosofis tinggi</div>
  </div>
</div>

<!-- No 23+41: Pelestarian -->
<div class="topic">
  <div class="topic-head"><span class="num">23</span><span class="title">Pentingnya Melestarikan Ragam Hias Nusantara</span></div>
  <div class="topic-body">
    <div class="def">Melestarikan ragam hias penting untuk menjaga identitas budaya bangsa, mewariskan nilai leluhur, dan mencegah hilangnya kekayaan budaya Indonesia.</div>
    <p>Cara melestarikan: mempelajari dan mempraktikkan, menggunakan produk bermotif lokal, mengajarkan ke generasi muda, mendokumentasikan ragam hias langka.</p>
    <div class="warn">Jika tidak dilestarikan, ragam hias bisa punah atau bahkan diklaim negara lain!</div>
  </div>
</div>

<!-- ============================== -->
<!-- BAGIAN 2: BATIK NUSANTARA -->
<!-- ============================== -->
<div class="sec">🏛️ BAGIAN 2 — BATIK NUSANTARA (No. 39)</div>

<div class="topic">
  <div class="topic-head"><span class="num">39</span><span class="title">Batik Nusantara — Motif dari Berbagai Daerah</span></div>
  <div class="topic-body">
    <div class="warn" style="font-size:.97em;">HAFAL INI! Batik Megamendung = dari CIREBON, Jawa Barat. Ciri khas: motif awan bergulung berlapis. Pengaruh budaya Tiongkok. Warna kontras dan terang.</div>
    <table>
      <tr><th>Batik Daerah</th><th>Ciri Khas</th><th>Warna/Bahan</th></tr>
      <tr><td><strong>Surakarta (Solo)</strong></td><td>Motif kawung, parang, sidomukti, truntum — bermakna filosofis</td><td>Coklat sogan, hitam, putih gading</td></tr>
      <tr><td><strong>Cirebon</strong></td><td>Megamendung — motif awan bergulung. Pengaruh Tiongkok.</td><td>Warna kontras & terang</td></tr>
      <tr><td><strong>Pekalongan</strong></td><td>Motif flora dan fauna. Ciri khas daerah pesisir.</td><td>Warna cerah, beragam</td></tr>
    </table>
    <table style="margin-top:10px;">
      <tr><th>Ragam Hias Daerah Lain</th><th>Ciri Khas</th></tr>
      <tr><td><strong>Toraja (Sulawesi Selatan)</strong></td><td>Ukiran bermotif geometris, warna merah-hitam-putih-kuning</td></tr>
      <tr><td><strong>Ukiran Jepara</strong></td><td>Ukiran kayu bermotif tumbuhan, dipakai di furnitur</td></tr>
      <tr><td><strong>Songket Sumatra</strong></td><td>Tenun dengan benang emas dan perak, terlihat mengkilat</td></tr>
      <tr><td><strong>Tenun Lombok (NTB)</strong></td><td>Motif geometris dengan berbagai bentuk</td></tr>
    </table>
  </div>
</div>

<!-- ============================== -->
<!-- BAGIAN 3: BAHAN ALAM -->
<!-- ============================== -->
<div class="sec">🍃 BAGIAN 3 — BERKARYA DENGAN BAHAN ALAM (No. 2, 7, 11, 17, 24, 30, 35, 43)</div>

<!-- No 35: Pengertian bahan alam -->
<div class="topic">
  <div class="topic-head"><span class="num">35</span><span class="title">Pengertian Bahan Alam</span></div>
  <div class="topic-body">
    <div class="def">Bahan alam = bahan yang berasal langsung dari alam (tumbuhan, hewan, mineral) yang belum melalui proses kimia kompleks.</div>
    <div class="eg">Daun kering, ranting, biji-bijian, kerang, batu, kulit kayu, serat alam (rotan, bambu, pandan), tanah liat.</div>
    <div class="tip">Bahan alam = ramah lingkungan + mudah didapat dari sekitar kita!</div>
  </div>
</div>

<!-- No 2+17: Pemilihan bahan -->
<div class="topic">
  <div class="topic-head"><span class="num">2</span><span class="title">Pentingnya Pemilihan Bahan Alam yang Tepat</span></div>
  <div class="topic-body">
    <div class="def">Pemilihan bahan yang tepat menentukan kualitas, keindahan, dan ketahanan karya seni yang dihasilkan.</div>
    <p>Kriteria bahan yang baik: kondisi bagus (tidak rusak/busuk), sesuai teknik yang dipakai, mudah dibentuk, punya nilai estetis (warna/tekstur menarik), dan ramah lingkungan.</p>
  </div>
</div>

<!-- No 11: Pewarnaan -->
<div class="topic">
  <div class="topic-head"><span class="num">11</span><span class="title">Tujuan Pewarnaan Bahan Alam & Nilai Estetis</span></div>
  <div class="topic-body">
    <div class="def">Pewarnaan bahan alam bertujuan meningkatkan nilai estetis (keindahan) karya, memperjelas detail motif, dan memperkuat pesan visual yang ingin disampaikan.</div>
    <div class="info">Pewarnaan juga melindungi bahan dari kerusakan dan memperpanjang umur karya!</div>
  </div>
</div>

<!-- No 24+30: Pemanfaatan & manfaat -->
<div class="topic">
  <div class="topic-head"><span class="num">24</span><span class="title">Pemanfaatan Bahan Alam & Manfaat Berkarya</span></div>
  <div class="topic-body">
    <div class="def">Bahan alam dapat diubah menjadi karya seni melalui proses sederhana: dipotong, dibentuk, diwarnai, atau ditempel.</div>
    <p>🔹 <strong>Ramah lingkungan</strong> → mengurangi limbah<br>
    🔹 <strong>Ekonomis</strong> → murah/gratis<br>
    🔹 <strong>Kreatif</strong> → melatih kreativitas<br>
    🔹 <strong>Bernilai budaya</strong> → melestarikan tradisi kerajinan daerah</p>
  </div>
</div>

<!-- ============================== -->
<!-- BAGIAN 4: WARNA ALAM -->
<!-- ============================== -->
<div class="sec">🎨 BAGIAN 4 — WARNA & PEWARNA ALAM</div>

<div class="topic">
  <div class="topic-head"><span class="num">★</span><span class="title">Jenis-Jenis Warna dalam Seni Rupa</span></div>
  <div class="topic-body">
    <div class="def">Warna = kesan yang ditangkap mata dari cahaya yang dipantulkan benda. Warna adalah unsur visual utama dalam seni rupa.</div>
    <div class="warna-grid">
      <div class="warna-card w-primer">
        <strong>🔴🟡🔵 Warna Primer</strong>
        Warna dasar yang tidak bisa dibuat dari campuran warna lain.<br><br>
        <strong>Merah + Kuning + Biru</strong>
      </div>
      <div class="warna-card w-sekunder">
        <strong>🟠🟣🟢 Warna Sekunder</strong>
        Hasil campuran 2 warna primer:<br><br>
        Merah+Kuning = <strong>Oranye</strong><br>
        Merah+Biru = <strong>Ungu</strong><br>
        Kuning+Biru = <strong>Hijau</strong>
      </div>
      <div class="warna-card w-tersier">
        <strong>🌈 Warna Tersier</strong>
        Hasil campuran 1 warna primer + 1 warna sekunder yang berdekatan di roda warna.<br><br>
        Menciptakan nuansa warna lebih kompleks & halus.
      </div>
    </div>
    <div class="tip">Urutan pencampuran: Primer → Sekunder → Tersier (semakin dicampur, semakin banyak variasi warna!)</div>
  </div>
</div>

<div class="topic">
  <div class="topic-head"><span class="num">★</span><span class="title">Proses Pengolahan Pewarna Alam</span></div>
  <div class="topic-body">
    <div class="def">Pewarna alam = warna yang berasal dari bahan alami (daun, buah, akar, bunga, biji) yang diekstrak melalui proses sederhana.</div>
    <div class="steps">
      <div class="step"><span class="snum">1</span><span class="stxt"><strong>Pembersihan</strong> → cuci bahan dengan air mengalir. Bahan keras (umbi/kulit kayu) bisa direndam + disikat.</span></div>
      <div class="step"><span class="snum">2</span><span class="stxt"><strong>Penghancuran</strong> → ditumbuk (bahan keras: akar/kulit kayu/biji), diblender (buah/sayur lunak), atau diparut halus (kunyit/jahe). Makin halus → makin banyak pigmen keluar.</span></div>
      <div class="step"><span class="snum">3</span><span class="stxt"><strong>Ekstraksi Warna</strong> → masukkan ke wadah + tambah air hangat. Rendam 10–30 menit. Bisa tambahkan cuka/jeruk nipis (perkuat warna merah/ungu/kuning) atau sedikit garam (stabilkan warna).</span></div>
      <div class="step"><span class="snum">4</span><span class="stxt"><strong>Penyaringan</strong> → saring dengan kain muslin/kain saring/saringan kopi. Hasil: cairan pewarna bersih siap pakai.</span></div>
      <div class="step"><span class="snum">5</span><span class="stxt"><strong>Penyimpanan</strong> → simpan di botol kaca/plastik bersih & tertutup rapat, tempat sejuk & teduh. Gunakan dalam 1–2 hari (warna alami mudah basi).</span></div>
    </div>
    <div class="eg">Kunyit direndam 10 menit + air jeruk nipis → kuning pekat | Daun pandan direndam 15 menit → hijau muda</div>
  </div>
</div>

<div class="topic">
  <div class="topic-head"><span class="num">★</span><span class="title">Teknik Berkarya dengan Pewarna Alam</span></div>
  <div class="topic-body">
    <table>
      <tr><th>Teknik</th><th>Cara</th></tr>
      <tr><td><strong>Kuas Basah (Wash)</strong></td><td>Kuas basah disapukan ringan di atas kertas. Cocok untuk latar atau bentuk besar.</td></tr>
      <tr><td><strong>Titik & Garis</strong></td><td>Ujung kuas/cotton bud untuk membuat titik-titik atau garis halus.</td></tr>
      <tr><td><strong>Gradasi</strong></td><td>Campur dua warna dengan intensitas berbeda → efek transisi warna halus.</td></tr>
      <tr><td><strong>Cetak Sederhana</strong></td><td>Celup daun/bunga ke pewarna → cetak langsung ke kertas.</td></tr>
      <tr><td><strong>Cipratan</strong></td><td>Kuas dicipratkan ke kertas → efek tekstur dinamis.</td></tr>
      <tr><td><strong>Kolase Campuran</strong></td><td>Gabung lukisan pewarna alam + tempel bahan alam (daun kering, serat kayu).</td></tr>
    </table>
  </div>
</div>

<!-- ============================== -->
<!-- BAGIAN 5: TEKNIK BERKARYA -->
<!-- ============================== -->
<div class="sec">✂️ BAGIAN 5 — TEKNIK BERKARYA: KOLASE, MOZAIK & SKETSA (No. 5, 9, 13, 20, 28, 34, 37, 38, 44)</div>

<!-- No 38: Sketsa -->
<div class="topic">
  <div class="topic-head"><span class="num">38</span><span class="title">Pengertian Sketsa</span></div>
  <div class="topic-body">
    <div class="def">Sketsa = gambar kasar/awal yang dibuat cepat sebagai perancangan sebelum membuat karya sesungguhnya.</div>
    <p><strong>Fungsi sketsa (No. 9):</strong> sebagai pedoman berkarya, membantu merencanakan komposisi, mempermudah proses, dan menghemat waktu + bahan.</p>
    <div class="tip">Sketsa dibuat dengan pensil tipis agar bisa dihapus dan diperbaiki!</div>
  </div>
</div>

<!-- No 5+20+34+37+44: Kolase -->
<div class="topic">
  <div class="topic-head"><span class="num">5</span><span class="title">Teknik Kolase</span></div>
  <div class="topic-body">
    <div class="def">Kolase = teknik menempelkan potongan-potongan bahan (kertas, kain, daun, biji, dll.) pada bidang datar untuk menciptakan gambar/karya seni.</div>
    <p><strong>Alat perekat (No. 37):</strong> <span style="background:#f3e5f5; border-radius:4px; padding:2px 8px; color:#4a148c; font-weight:700;">LEM</span> — lem putih (PVA/fox), lem kayu, atau glue gun untuk bahan berat.</p>
    <p style="margin-top:8px;"><strong>Fungsi lem (No. 20):</strong> merekatkan dan memperkuat tempelan bahan agar tidak mudah lepas.</p>
    <div class="steps" style="margin-top:10px;">
      <p style="font-weight:700; margin-bottom:6px;">Langkah Membuat Kolase dari Bahan Alam (No. 44):</p>
      <div class="step"><span class="snum">1</span><span class="stxt">Siapkan bidang datar (kertas/karton), bahan alam, lem, gunting, pensil</span></div>
      <div class="step"><span class="snum">2</span><span class="stxt">Buat sketsa pola/motif di bidang karya</span></div>
      <div class="step"><span class="snum">3</span><span class="stxt">Kumpulkan & sortir bahan alam berdasarkan warna dan ukuran</span></div>
      <div class="step"><span class="snum">4</span><span class="stxt">Oleskan lem sesuai pola sketsa</span></div>
      <div class="step"><span class="snum">5</span><span class="stxt">Tempelkan bahan alam satu per satu mengikuti pola</span></div>
      <div class="step"><span class="snum">6</span><span class="stxt">Rapikan + finishing → keringkan sampai sempurna</span></div>
    </div>
  </div>
</div>

<!-- No 13+28: Mozaik -->
<div class="topic">
  <div class="topic-head"><span class="num">28</span><span class="title">Teknik Mozaik</span></div>
  <div class="topic-body">
    <div class="def">Mozaik = teknik menyusun potongan-potongan kecil bahan (kaca, keramik, batu, kertas berwarna) yang dilekatkan berdampingan membentuk gambar/pola.</div>
    <p><strong>Cara menyusun bahan mozaik (No. 13):</strong> potong bahan menjadi potongan kecil seragam → susun rapat berdampingan mengikuti pola → beri jarak kecil (grout) antar potongan → rekatkan dengan lem.</p>
    <table style="margin-top:10px;">
      <tr><th>Aspek</th><th>Kolase</th><th>Mozaik</th></tr>
      <tr><td>Bahan</td><td>Aneka bahan berbeda</td><td>Potongan kecil seragam</td></tr>
      <tr><td>Cara pasang</td><td>Ditempel bebas ikut pola</td><td>Disusun rapat berdampingan</td></tr>
      <tr><td>Contoh bahan</td><td>Daun, biji, kertas, kain</td><td>Keramik, kaca, batu, kertas kecil</td></tr>
    </table>
  </div>
</div>

<!-- ============================== -->
<!-- BAGIAN 6: APRESIASI SENI -->
<!-- ============================== -->
<div class="sec">👁️ BAGIAN 6 — APRESIASI SENI (No. 8, 16, 19, 32, 40, 45)</div>

<div class="topic">
  <div class="topic-head"><span class="num">8</span><span class="title">Pengertian Apresiasi Seni</span></div>
  <div class="topic-body">
    <div class="def">Apresiasi seni = kegiatan mengenali, memahami, menghayati, dan memberikan penilaian terhadap karya seni secara mendalam dengan kepekaan rasa.</div>
    <div class="info">Kata "apresiasi" dari bahasa Latin "appretiare" = menghargai.</div>
  </div>
</div>

<div class="topic">
  <div class="topic-head"><span class="num">16</span><span class="title">Tujuan Apresiasi Seni Rupa</span></div>
  <div class="topic-body">
    <div class="def">Tujuan apresiasi: meningkatkan kepekaan estetis, menumbuhkan cinta terhadap seni budaya, dan mengembangkan kemampuan menilai karya seni secara objektif.</div>
    <p>🔹 Meningkatkan pemahaman nilai estetis<br>
    🔹 Menumbuhkan rasa bangga terhadap budaya bangsa<br>
    🔹 Melatih berpikir kritis dan peka rasa<br>
    🔹 Menghargai kerja keras seniman/pengrajin</p>
  </div>
</div>

<div class="topic">
  <div class="topic-head"><span class="num">45</span><span class="title">Sikap Apresiasi terhadap Karya Seni</span></div>
  <div class="topic-body">
    <div class="def">Sikap apresiasi yang baik = menghargai setiap karya seni tanpa memandang asal daerah, memahami proses pembuatannya, dan menilai dengan pikiran terbuka.</div>
    <p>Wujudnya: menghadiri pameran seni, bangga pakai produk lokal, tidak meremehkan karya orang lain, memberi penilaian jujur dan konstruktif.</p>
    <div class="tip">Menghargai seni = menghargai budaya = menghargai identitas bangsa!</div>
  </div>
</div>

<!-- ============================== -->
<!-- BAGIAN 7: SIKAP BERKARYA -->
<!-- ============================== -->
<div class="sec">🤝 BAGIAN 7 — SIKAP BERKARYA & PELESTARIAN (No. 7, 15, 22, 26, 40)</div>

<div class="topic">
  <div class="topic-head"><span class="num">7</span><span class="title">Sikap Berkarya: Peduli Lingkungan, Kerja Sama, Teliti, Disiplin</span></div>
  <div class="topic-body">
    <table>
      <tr><th>Sikap</th><th>Penerapan dalam Berkarya</th></tr>
      <tr><td><strong>Peduli Lingkungan</strong></td><td>Pilih bahan ramah lingkungan, jangan rusak alam saat ambil bahan, kelola limbah karya</td></tr>
      <tr><td><strong>Kerja Sama</strong></td><td>Pembagian tugas efisien, ide lebih beragam, hasil lebih maksimal</td></tr>
      <tr><td><strong>Teliti</strong></td><td>Perhatikan detail motif, periksa kerapian tempelan, pastikan warna sesuai rencana</td></tr>
      <tr><td><strong>Disiplin</strong></td><td>Ikuti langkah berkarya dengan tertib, selesaikan tepat waktu</td></tr>
      <tr><td><strong>Tanggung Jawab</strong></td><td>Rawat alat-bahan, rapikan tempat kerja, selesaikan karya hingga tuntas</td></tr>
    </table>
  </div>
</div>

<div class="topic">
  <div class="topic-head"><span class="num">40</span><span class="title">Sikap Menghargai Budaya Daerah</span></div>
  <div class="topic-body">
    <div class="def">Sikap menghargai budaya daerah = mengenal, mempelajari, menggunakan, dan mempromosikan warisan budaya kepada orang lain.</div>
    <div class="eg">Memakai batik/pakaian adat, mempelajari kerajinan tradisional, tidak menghina budaya lain, aktif dalam kegiatan seni budaya sekolah.</div>
  </div>
</div>

<!-- ============================== -->
<!-- SUPER RINGKASAN -->
<!-- ============================== -->
<div class="summary">
  <h2>🏆 SUPER RINGKASAN — HAFAL INI SEBELUM UJIAN!</h2>
  <div class="sum-grid">
    <div class="scard">
      <h4>🌸 RAGAM HIAS</h4>
      <ul>
        <li>Flora = motif tumbuhan (bunga, sulur, daun)</li>
        <li>Fauna = motif hewan (khas daerah masing-masing)</li>
        <li>Geometris = bentuk math (kawung, pilin, tumpal)</li>
        <li>Figuratif = manusia/tokoh (wayang, penari)</li>
        <li>Fungsi: estetis, simbolis, identitas, ritual</li>
        <li>Megamendung = dari CIREBON (pengaruh Tiongkok)</li>
        <li>Kawung = simbol bersih & berguna bagi banyak orang</li>
        <li>Perbedaan ragam hias: karena alam, agama, adat</li>
      </ul>
    </div>
    <div class="scard">
      <h4>🎨 WARNA & TEKNIK BERKARYA</h4>
      <ul>
        <li>Warna Primer: Merah, Kuning, Biru</li>
        <li>Warna Sekunder: Oranye, Ungu, Hijau</li>
        <li>Warna Tersier: campuran primer + sekunder</li>
        <li>Sketsa = gambaran awal sebelum berkarya</li>
        <li>Kolase = menempel berbagai bahan pada bidang datar</li>
        <li>Mozaik = susun potongan kecil seragam berdampingan</li>
        <li>Perekat kolase = LEM (fox/glue gun)</li>
        <li>Pewarna alam: kunyit=kuning, bit=merah, daun pandan=hijau</li>
      </ul>
    </div>
    <div class="scard">
      <h4>👁️ APRESIASI & SIKAP</h4>
      <ul>
        <li>Apresiasi = mengenali, memahami, menghayati, menilai</li>
        <li>Tujuan apresiasi: kepekaan estetis + cinta budaya</li>
        <li>Bahan alam = dari alam, ramah lingkungan</li>
        <li>Simpan pewarna alam maks 1-2 hari</li>
        <li>Sikap berkarya: teliti, disiplin, tanggung jawab</li>
        <li>Kerja sama = hasil lebih baik & efisien</li>
        <li>Peduli lingkungan = pilih bahan tak merusak alam</li>
        <li>Pelestarian = pelajari, gunakan, promosikan!</li>
      </ul>
    </div>
  </div>
</div>

</div>
<div class="footer">
  🎨 Ringkasan Materi Seni Budaya Kelas VIII SMP Semester 2 • Kurikulum Merdeka • PSAT 2025/2026<br>
  SMP Yaspen Tugu Ibu 1 Depok • Guru: Wulan Sari Rokiftiyah, S.Pd • Semangat ujiannya! 💪
</div>
</body>
</html>
HTMLEOF
echo "Done"
