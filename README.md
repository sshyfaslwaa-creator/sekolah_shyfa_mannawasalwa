
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>SMK Negeri 7 Batam</title>

  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700;800&display=swap" rel="stylesheet">

  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: "Poppins", Arial, sans-serif; color: #0b0b0b; background: #fff; }

    /* ===== HERO ===== */
    .container {
      position: relative;
      min-height: 200vh;
      background: url('https://uploads.onecompiler.io/43w7wuzdj/43xrs6dfc/skaju.jpg') no-repeat center center/cover;
      color: white;
    }
    .overlay { position: absolute; inset: 0; background-color: rgba(0,0,0,0.6); z-index: 1; }
    .header {
      position: relative; z-index: 2; height: 50px;
      background-color: rgba(31,31,31,0.85);
      display: flex; align-items: center; justify-content: space-between; padding: 0 15px;
    }
    .header img.logo { height: 50px; }
    .hero-content {
      position: relative; z-index: 2; padding: 120px 30px 30px 50px; max-width: 600px;
    }
    .hero-content h2 { font-size: 22px; margin-bottom: 10px; }
    .hero-content h1 { font-size: 32px; color: #FFA500; margin-bottom: 20px; }
    .hero-content p { font-size: 16px; line-height: 1.6; }

    /* garis & bulatan */
    .line-container {
      position: absolute; top: 450px; left: 50px; height: 200px;
      display: flex; flex-direction: column; justify-content: space-between; align-items: center;
      z-index: 2; pointer-events: none;
    }
    .line { width: 5px; flex: 1; background-color: orange; }
    .dot { width: 14px; height: 14px; background-color: orange; border-radius: 50%; }

    /* ===== LATAR ORANYE (ANGKA) ===== */
    .section-orange {
      background: #f0a94a; padding: 60px 20px;
      display: flex; flex-direction: column; align-items: center; gap: 60px;
    }
    .item { display: flex; flex-direction: column; align-items: center; gap: 18px; }
    .zero { font-size: 110px; font-weight: 700; color: #2f7fb0; font-family: 'Arial Rounded MT Bold', Arial, sans-serif; }
    .item .label { font-size: 20px; text-align: center; font-weight: 500; color: #000; }

    /* ===== KATA SAMBUTAN ===== */
    .section-sambutan {
      max-width: 820px; margin: 60px auto; padding: 0 28px; text-align: center;
    }
    .section-sambutan h2 {
      font-size: 22px; color: #6b6b6b; font-weight: 600; margin-bottom: 12px;
    }
    .section-sambutan h1 {
      font-size: 28px; font-weight: 700; margin-bottom: 40px;
    }
    .section-sambutan p { font-size: 20px; font-weight: 600; }

    /* ===== IDENTITAS SEKOLAH ===== */
    .section-identitas {
      max-width: 820px; margin: 40px auto; padding: 0 28px;
    }
    .title { text-align: center; font-weight: 800; font-size: 48px; margin: 18px 0 40px; }
    .tabs {
      display: flex; gap: 36px; margin-bottom: 10px; justify-content: center;
    }
    .tab {
      font-weight: 600; font-size: 20px; color: #6b6b6b;
      padding-bottom: 12px; cursor: pointer;
    }
    .tab.active { color: #1e88ff; }
    .tabs-underline { height: 3px; background: #e9e9e9; position: relative; margin-bottom: 28px; }
    .active-line {
      position: absolute; left: 0; top: -3px; height: 4px; width: 160px;
      background: #1e88ff; border-radius: 2px;
      transition: all .3s ease;
    }
    .rows { margin-bottom: 28px; }
    .row { margin: 18px 0; display: flex; gap: 12px; }
    .row .label { font-weight: 800; font-size: 22px; min-width: 230px; }
    .row .value { font-weight: 400; font-size: 22px; }

    /* ===== VISI NILAI ===== */
    .section-nilai {
      text-align: center;
      margin: 80px auto;
      padding: 0 28px;
    }
    .section-nilai h2 {
      font-size: 32px;
      font-weight: 700;
      color: #555;
      margin-bottom: 10px;
    }
    .section-nilai p {
      font-size: 18px;
      font-weight: 400;
      color: #333;
      margin-bottom: 50px;
    }
    .section-nilai h1 {
      font-size: 28px;
      font-weight: 800;
      margin-bottom: 30px;
    }
    .section-nilai h3 {
      font-size: 22px;
      font-weight: 700;
      margin-bottom: 10px;
    }

    /* ===== SECTION KEUNGGULAN ===== */
    .section-keunggulan {
      max-width: 820px;
      margin: 60px auto;
      padding: 0 28px;
      text-align: center;
    }
    .section-keunggulan h2 {
      font-size: 20px;
      font-style: italic;
      color: #555;
      margin-bottom: 30px;
    }
    .list-keunggulan {
      text-align: left;
      margin: 0 auto 60px;
      max-width: 600px;
    }
    .list-keunggulan li {
      margin: 14px 0;
      font-size: 18px;
      font-weight: 600;
      color: #333;
    }
    .list-keunggulan li::marker {
      color: #b7e000; /* hijau neon seperti di gambar */
      font-size: 24px;
    }

    /* ===== SECTION BERGABUNG ===== */
    .section-bergabung {
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 60px 20px;
      background: #fff;
    }
    .card-bergabung {
      background: #fff;
      border-radius: 20px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
      padding: 40px 20px;
      text-align: center;
      max-width: 420px;
    }
    .card-bergabung h2 {
      color: #d7141a;
      font-size: 28px;
      font-weight: 700;
      margin-bottom: 20px;
      line-height: 1.4;
    }
    .card-bergabung img {
      max-width: 260px;
      height: auto;
    }

    /* ===== SECTION BERITA ===== */
    .section-berita {
      background: #f2f6ff;
      padding: 60px 20px;
      text-align: center;
    }
    .section-berita h2 {
      font-size: 16px;
      font-weight: 500;
      color: #555;
      margin-bottom: 10px;
    }
    .section-berita h1 {
      font-size: 32px;
      font-weight: 800;
      margin-bottom: 30px;
    }
    .section-berita .btn {
      display: inline-block;
      padding: 10px 24px;
      font-size: 16px;
      font-weight: 500;
      color: #1e88ff;
      border: 1.8px solid #1e88ff;
      border-radius: 8px;
      text-decoration: none;
      transition: background 0.3s ease, color 0.3s ease;
    }
    .section-berita .btn:hover {
      background: #1e88ff;
      color: white;
    }

    /* ===== FOOTER ===== */
    .footer {
      position: relative;
      background: url('https://uploads.onecompiler.io/43w7wuzdj/43xrs6dfc/skaju.jpg') no-repeat center center/cover;
      color: white;
      padding: 60px 20px;
      text-align: center;
    }
    .footer-overlay {
      position: absolute;
      inset: 0;
      background: rgba(0,0,0,0.6);
      z-index: 1;
    }
    .footer-content {
      position: relative;
      z-index: 2;
      max-width: 900px;
      margin: 0 auto;
    }
    .footer-logo {
      max-height: 160px;
      margin-bottom: 20px;
    }
    .social-icons {
      display: flex;
      justify-content: center;
      gap: 20px;
      margin-bottom: 30px;
    }
    .social-icons img {
      width: 28px;
      height: 28px;
      filter: brightness(0) invert(1);
      transition: transform 0.3s;
    }
    .social-icons img:hover {
      transform: scale(1.1);
    }
    .footer-section {
      margin-bottom: 30px;
    }
    .footer-section h3 {
      font-size: 18px;
      font-weight: 700;
      margin-bottom: 10px;
    }
    .footer-section ul {
      list-style: none;
      padding: 0;
    }
    .footer-section ul li {
      margin: 6px 0;
    }
    .footer-section ul li a {
      color: #fff;
      text-decoration: none;
      font-size: 16px;
    }
    .footer-section ul li a:hover {
      text-decoration: underline;
    }
    .footer-section p {
      font-size: 15px;
      line-height: 1.6;
    }

    @media (max-width:420px){
      .title{ font-size:36px; margin-bottom:22px; }
      .tab{ font-size:18px; }
      .active-line{ width:100px; }
      .row .label,.row .value{ font-size:20px; }
      .card-bergabung h2{ font-size:22px; }
      .card-bergabung img{ max-width:200px; }
      .footer-logo { max-height: 120px; }
    }
  </style>
</head>
<body>
<!-- Hero -->
<div class="container">
  <div class="overlay"></div>
  <div class="header">
    <img src="https://uploads.onecompiler.io/43w7wuzdj/43xrs6dfc/logo_skaju-removebg-preview%20(1).png" class="logo" />
  </div>
  <div class="hero-content">
    <h2>SELAMAT DATANG di</h2>
    <h1>SMK NEGERI 7 BATAM</h1>
    <p>
      SMK Negeri 7 Batam Mewujudkan Peserta Didik<br />
      yang Beriman, Bertaqwa kepada<br />
      TUHAN YANG MAHA ESA dan Berakhlak Mulia,<br />
      Terampil, Unggul, dan Berdaya Saing<br />
      Global di Era Teknologi Digital.
    </p>
  </div>
  <div class="line-container">
    <div class="dot"></div>
    <div class="line"></div>
    <div class="dot"></div>
  </div>
</div>
  

  <!-- Latar Oranye -->
  <div class="section-orange">
    <div class="item"><div class="zero">0</div><div class="label">GURU DAN TENAGA KEPENDIDIKAN</div></div>
    <div class="item"><div class="zero">0</div><div class="label">ROMBEL</div></div>
    <div class="item"><div class="zero">0</div><div class="label">KONSENTRASI KEAHLIAN</div></div>
    <div class="item"><div class="zero">0</div><div class="label">PESERTA DIDIK</div></div>
  </div>

  <!-- Kata Sambutan -->
  <div class="section-sambutan">
    <h2>KATA SAMBUTAN</h2>
    <h1>KEPALA SMK NEGERI 7 BATAM</h1>
    <p>Kepala SMK Negeri 7 Batam</p>
  </div>

  <!-- Identitas Sekolah -->
  <div class="section-identitas">
    <h1 class="title">IDENTITAS SEKOLAH</h1>
    <div class="tabs">
      <div class="tab active" data-target="identitas">Identitas Sekolah</div>
      <div class="tab" data-target="kontak">Kontak</div>
      <div class="tab" data-target="ketersediaan">Ketersediaan</div>
    </div>
    <div class="tabs-underline"><div class="active-line"></div></div>

    <!-- Identitas Sekolah -->
    <div class="rows tab-content" id="identitas">
      <div class="row"><div class="label">Akreditasi :</div><div class="value">A</div></div>
      <div class="row"><div class="label">Kurikulum :</div><div class="value">Kurikulum Merdeka</div></div>
      <div class="row"><div class="label">NPSN :</div><div class="value">69774885</div></div>
      <div class="row"><div class="label">Status :</div><div class="value">Negeri</div></div>
      <div class="row"><div class="label">Bentuk Pendidikan :</div><div class="value">SMK</div></div>
      <div class="row"><div class="label">Status Kepemilikan :</div><div class="value">Pemerintah Daerah</div></div>
      <div class="row"><div class="label">SK Pendirian Sekolah :</div><div class="value">KPTS.367/HK/IX/2014</div></div>
      <div class="row"><div class="label">Tanggal SK Pendirian :</div><div class="value">2014-09-05</div></div>
      <div class="row"><div class="label">SK Izin Operasional :</div><div class="value">KPTS.367/HK/IX/2014</div></div>
      <div class="row"><div class="label">Tanggal SK Izin Operasional :</div><div class="value">2015-10-23</div></div>
    </div>

    <!-- Kontak -->
    <div class="rows tab-content" id="kontak" style="display:none;">
      <div class="row"><div class="label">Alamat :</div><div class="value">Perum Sekawan Pemko</div></div>
      <div class="row"><div class="label">RT / RW :</div><div class="value">3 / 41</div></div>
      <div class="row"><div class="label">Dusun :</div><div class="value">Belian</div></div>
      <div class="row"><div class="label">Desa / Kelurahan :</div><div class="value">Belian</div></div>
      <div class="row"><div class="label">Kecamatan :</div><div class="value">Batam Kota</div></div>
      <div class="row"><div class="label">Kabupaten / Kota :</div><div class="value">Batam</div></div>
      <div class="row"><div class="label">Provinsi :</div><div class="value">Kepulauan Riau</div></div>
      <div class="row"><div class="label">Kode Pos :</div><div class="value">29463</div></div>
      <div class="row"><div class="label">Lintang / Bujur :</div><div class="value">1 / 104</div></div>
    </div>

    <!-- Ketersediaan -->
    <div class="rows tab-content" id="ketersediaan" style="display:none;">
      <div class="row"><div class="label">Sumber Listrik :</div><div class="value">PLN</div></div>
      <div class="row"><div class="label">Daya Listrik :</div><div class="value">10500</div></div>
      <div class="row"><div class="label">Kecepatan Internet :</div><div class="value">500 Mb</div></div>
      <div class="row"><div class="label">Status BOS :</div><div class="value">Bersedia Menerima</div></div>
      <div class="row"><div class="label">Waku Penyelenggaraan :</div><div class="value">-</div></div>
      <div class="row"><div class="label">Sertifikasi ISO :</div><div class="value">Belum Bersertifikat</div></div>
      <div class="row"><div class="label">Sumber Air :</div><div class="value">PDAM</div></div>
    </div>
  </div>

  <!-- Visi & Nilai -->
  <div class="section-nilai">
    <h2>VISI SEKOLAH</h2>
    <p>Mewujudkan peserta didik yang Beriman, Bertaqwa kepada Tuhan YME dan Berakhlak Mulia, Terampil, Unggul dan Berdaya Saing Global di Era Teknologi Digital.</p>
    <h1>NILAI NILAI UTAMA PROFIL PELAJAR PANCASILA</h1>
    <h3>BERIMAN, BERTAQWA KEPADA TUHAN YME DAN BERAKHLAK MULIA</h3>
    <h3>MANDIRI</h3>
    <h3>BERKEBINEKAAN GLOBAL</h3>
    <h3>GOTONG ROYONG</h3>
    <h3>KRITIS</h3>
    <h3>KREATIF</h3>
  </div>

  <!-- Keunggulan -->
  <div class="section-keunggulan">
    <h2>APA YANG MEMBEDAKAN KAMI DENGAN YANG LAIN</h2>
    <ul class="list-keunggulan">
      <li>Pembelajaran berbasis Digital</li>
      <li>Guru Kompeten dan berpengalaman</li>
      <li>Laboratorium Standar Industri</li>
      <li>Kerjasama dengan Dunia Usaha dan Industri</li>
      <li>Program Pengembangan Karakter</li>
    </ul>
  </div>

  <!-- Bergabung -->
  <div class="section-bergabung">
    <div class="card-bergabung">
      <h2>Mari Bergabung Bersama Kami</h2>
      <img src="https://uploads.onecompiler.io/43w7wuzdj/43xs8u2cu/SBSH-removebg-preview.png" alt="Logo SMK" />
    </div>
  </div>

  <!-- Berita Terbaru -->
  <div class="section-berita">
    <h2>Berita Terbaru</h2>
    <h1>SMK Negeri 7 Batam</h1>
    <a href="#" class="btn">Lihat Semua</a>
  </div>

  <!-- Footer -->
  <footer class="footer">
    <div class="footer-overlay"></div>
    <div class="footer-content">
      <img src="https://uploads.onecompiler.io/43w7wuzdj/43xrs6dfc/logo_skaju-removebg-preview%20(1).png" class="footer-logo" />
      <div class="social-icons">
        <a href="#"><img src="https://cdn-icons-png.flaticon.com/512/733/733547.png" alt="Facebook" /></a>
        <a href="#"><img src="https://cdn-icons-png.flaticon.com/512/733/733579.png" alt="Instagram" /></a>
        <a href="#"><img src="https://cdn-icons-png.flaticon.com/512/733/733635.png" alt="YouTube" /></a>
      </div>
      <div class="footer-section">
        <h3>Alamat</h3>
        <p>Perum Sekawan Pemko, Belian, Batam Kota, Batam, Kepulauan Riau</p>
      </div>
      <div class="footer-section">
        <h3>Kontak</h3>
        <ul>
          <li>Telp: (0778) 123456</li>
          <li>Email: smkn7batam@gmail.com</li>
        </ul>
      </div>
      <div class="footer-section">
        <p>&copy; 2025 SMK Negeri 7 Batam. All Rights Reserved.</p>
      </div>
    </div>
  </footer>
  
  <!-- Lokasi Sekolah -->
<div class="section-lokasi" style="padding:60px 20px; text-align:center; background:#fff;">
  <h2 style="font-size:28px; font-weight:700; margin-bottom:20px;">Lokasi SMK Negeri 7 Batam</h2>
  <div style="max-width:900px; margin:0 auto; border-radius:12px; overflow:hidden;">
    <iframe 
      src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3989.035810453154!2d104.0488330747582!3d1.1178023622900075!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x31d9890b7e13e41f%3A0x58e2aa7d38d4f5d!2sSMK%20Negeri%207%20Batam!5e0!3m2!1sid!2sid!4v1727272727272!5m2!1sid!2sid" 
      width="100%" 
      height="450" 
      style="border:0;" 
      allowfullscreen="" 
      loading="lazy" 
      referrerpolicy="no-referrer-when-downgrade">
    </iframe>
  </div>
</div>

  <script>
    // Tab fungsional
    const tabs = document.querySelectorAll('.tab');
    const contents = document.querySelectorAll('.tab-content');
    const activeLine = document.querySelector('.active-line');

    function setActiveTab(tab){
      tabs.forEach(t=>t.classList.remove('active'));
      tab.classList.add('active');
      contents.forEach(c=>c.style.display='none');
      document.getElementById(tab.dataset.target).style.display='block';
      activeLine.style.width = tab.offsetWidth + "px";
      activeLine.style.left = tab.offsetLeft + "px";
    }

    tabs.forEach(tab=>{ tab.addEventListener('click', ()=>setActiveTab(tab)); });
    window.addEventListener('load', ()=> {
      const activeTab = document.querySelector('.tab.active');
      if(activeTab) setActiveTab(activeTab);
    });
  </script>
</body>
</html>
