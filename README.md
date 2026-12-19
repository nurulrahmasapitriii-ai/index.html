
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>E-Book Plagiarisme - Nurul Rahma Safitri</title>

<!-- Bootstrap 5 -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

<!-- Font -->
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: 'Poppins', sans-serif;
    background: linear-gradient(135deg, #dcecff, #f5f8ff);
    min-height: 100vh;
    color: #26364b;
}

.navbar {
    background: #102c50;
}

.navbar-brand {
    color: white !important;
    font-weight: 700;
}

.hero {
    text-align: center;
    padding: 35px 15px 15px;
}

.hero h2 {
    color: #102c50;
    font-weight: 700;
}

.book-container {
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px 12px;
}

.book {
    width: 100%;
    max-width: 760px;
    min-height: 560px;
    position: relative;
    perspective: 2000px;
}

.page {
    display: none;
    width: 100%;
    min-height: 560px;
    background: white;
    padding: 40px 45px 75px;
    border-radius: 8px;
    box-shadow: 0 15px 40px rgba(16,44,80,.18);
    position: relative;
    animation: flipIn .45s ease;
}

.page.active {
    display: block;
}

@keyframes flipIn {
    from {
        opacity: 0;
        transform: rotateY(-8deg);
    }
    to {
        opacity: 1;
        transform: rotateY(0);
    }
}

.cover {
    background: linear-gradient(145deg, #102c50, #2467a6);
    color: white;
    text-align: center;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    border: 8px solid #d9b96e;
}

.cover h1 {
    font-size: 48px;
    font-weight: 700;
    letter-spacing: 3px;
}

.cover h4 {
    font-size: 18px;
    line-height: 1.7;
}

.cover .symbol {
    font-size: 85px;
    margin: 20px 0;
}

.chapter-title {
    color: #174c7c;
    font-weight: 700;
    border-bottom: 3px solid #d9b96e;
    padding-bottom: 12px;
    margin-bottom: 25px;
}

.page h5 {
    color: #174c7c;
    font-weight: 600;
    margin-top: 22px;
}

.page p, .page li {
    font-size: 14px;
    line-height: 1.9;
    text-align: justify;
}

.page ul, .page ol {
    padding-left: 23px;
}

.page-number {
    position: absolute;
    bottom: 48px;
    right: 35px;
    font-size: 12px;
    color: #8291a4;
}

.footer {
    position: absolute;
    bottom: 15px;
    left: 30px;
    right: 30px;
    border-top: 1px solid #dce3eb;
    padding-top: 9px;
    display: flex;
    justify-content: space-between;
    color: #66788d;
    font-size: 11px;
}

.cover .footer {
    color: white;
    border-color: rgba(255,255,255,.4);
}

.controls {
    text-align: center;
    padding: 15px 10px 35px;
}

.controls button {
    background: #174c7c;
    border: none;
    color: white;
    border-radius: 25px;
    padding: 10px 22px;
    margin: 5px;
    font-size: 14px;
}

.controls button:hover {
    background: #0c2e50;
}

.controls button:disabled {
    background: #9eacbb;
    cursor: not-allowed;
}

.progress {
    max-width: 400px;
    margin: 15px auto;
    height: 7px;
}

.chapter-image {
    width: 100%;
    height: 145px;
    object-fit: cover;
    border-radius: 10px;
    margin-bottom: 15px;
}

.quote {
    background: #edf5ff;
    border-left: 4px solid #2467a6;
    padding: 15px;
    margin: 20px 0;
    font-style: italic;
    font-size: 14px;
}

@media(max-width:576px) {
    .book {
        min-height: 650px;
    }

    .page {
        min-height: 650px;
        padding: 25px 22px 75px;
    }

    .cover h1 {
        font-size: 37px;
    }

    .page p, .page li {
        font-size: 12px;
    }

    .footer {
        left: 18px;
        right: 18px;
        font-size: 9px;
    }
}
</style>
</head>

<body>

<nav class="navbar navbar-expand-lg">
    <div class="container">
        <a class="navbar-brand" href="#">📖 E-BOOK DIGITAL</a>
        <span class="text-white small">Literasi Akademik</span>
    </div>
</nav>

<section class="hero">
    <h2>E-BOOK PLAGIARISME</h2>
    <p class="text-secondary">
        Memahami, Mencegah, dan Menghindari Plagiarisme
    </p>
</section>

<div class="book-container">
<div class="book" id="book">

<!-- HALAMAN 1: COVER -->
<section class="page cover active">
    <p class="text-uppercase">E-Book Edukasi</p>
    <div class="symbol">📚</div>
    <h1>PLAGIARISME</h1>
    <h4>Memahami, Mencegah, dan Menghindari Plagiarisme dalam Dunia Akademik</h4>
    <div class="mt-5">
        <p>Disusun oleh:</p>
        <h5 class="text-white">NURUL RAHMA SAFITRI</h5>
    </div>
    <div class="footer">
        <span>E-Book Literasi Digital</span>
        <span>Nurul Rahma Safitri</span>
    </div>
</section>

<!-- HALAMAN 2 -->
<section class="page">
    <h3 class="chapter-title">KATA PENGANTAR</h3>
    <p>
        Puji syukur ke hadirat Tuhan Yang Maha Esa karena atas rahmat
        dan karunia-Nya, e-book yang berjudul "Plagiarisme: Memahami,
        Mencegah, dan Menghindari Plagiarisme dalam Dunia Akademik"
        dapat disusun dengan baik.
    </p>
    <p>
        E-book ini dibuat untuk memberikan pemahaman kepada mahasiswa,
        pelajar, dan masyarakat mengenai pentingnya menjaga kejujuran
        dalam menghasilkan sebuah karya tulis.
    </p>
    <p>
        Di era digital saat ini, informasi sangat mudah ditemukan
        melalui internet. Namun, kemudahan tersebut juga dapat
        menimbulkan permasalahan, salah satunya adalah plagiarisme.
    </p>
    <p>
        Melalui e-book ini, pembaca akan mempelajari pengertian
        plagiarisme, jenis-jenisnya, dampak yang ditimbulkan,
        serta cara mencegah dan menghindarinya.
    </p>
    <p>
        Semoga e-book ini dapat memberikan manfaat dan menambah
        wawasan bagi para pembaca.
    </p>
    <p class="text-end mt-4"><b>Penulis,<br>Nurul Rahma Safitri</b></p>
    <div class="footer"><span>E-Book Plagiarisme</span><span>Nurul Rahma Safitri</span></div>
</section>

<!-- HALAMAN 3 -->
<section class="page">
    <h3 class="chapter-title">DAFTAR ISI</h3>
    <ol>
        <li>Kata Pengantar</li>
        <li>Bab 1 – Mengenal Plagiarisme</li>
        <li>Bab 2 – Jenis-Jenis Plagiarisme</li>
        <li>Bab 3 – Dampak dan Sanksi Plagiarisme</li>
        <li>Bab 4 – Cara Mencegah dan Menghindari Plagiarisme</li>
        <li>Bab 5 – Membangun Budaya Akademik yang Jujur</li>
        <li>Penutup</li>
        <li>Referensi dan Sumber Belajar</li>
        <li>Tentang Penulis</li>
    </ol>
    <div class="quote">
        "Kejujuran adalah dasar dari setiap karya yang berkualitas."
    </div>
    <div class="footer"><span>E-Book Plagiarisme</span><span>Nurul Rahma Safitri</span></div>
</section>

<!-- BAB 1 -->
<section class="page">
    <h3 class="chapter-title">BAB 1<br>MENGENAL PLAGIARISME</h3>
    <h5>1.1 Pengertian Plagiarisme</h5>
    <p>
        Plagiarisme merupakan tindakan mengambil atau menggunakan ide,
        tulisan, pendapat, maupun karya orang lain tanpa mencantumkan
        sumber aslinya dan mengakuinya sebagai hasil karya sendiri.
    </p>
    <p>
        Dalam dunia pendidikan, plagiarisme sering ditemukan ketika
        seseorang membuat makalah, artikel, jurnal, laporan, maupun
        tugas kuliah.
    </p>
    <h5>1.2 Penyebab Terjadinya Plagiarisme</h5>
    <ul>
        <li>Kurangnya pemahaman tentang cara mengutip sumber.</li>
        <li>Ingin menyelesaikan tugas dengan cepat.</li>
        <li>Kurangnya kemampuan menulis.</li>
        <li>Malas melakukan penelitian sendiri.</li>
        <li>Penyalahgunaan informasi dari internet.</li>
    </ul>
    <div class="footer"><span>Bab 1 – Mengenal Plagiarisme</span><span>Nurul Rahma Safitri</span></div>
</section>

<section class="page">
    <h3 class="chapter-title">BAB 1 – LANJUTAN</h3>
    <h5>1.3 Contoh Plagiarisme</h5>
    <p>
        Contohnya, seorang mahasiswa mendapatkan tugas membuat makalah
        tentang pemasaran digital. Mahasiswa tersebut mencari artikel
        di internet, kemudian menyalin seluruh paragraf ke dalam makalah
        tanpa mencantumkan nama penulis maupun sumber artikel.
    </p>
    <p>
        Tindakan tersebut termasuk plagiarisme karena mahasiswa
        menggunakan karya orang lain seolah-olah merupakan hasil
        pemikirannya sendiri.
    </p>
    <h5>1.4 Pentingnya Memahami Plagiarisme</h5>
    <p>
        Memahami plagiarisme sangat penting karena dapat membantu
        mahasiswa menghasilkan karya yang jujur dan berkualitas.
        Selain itu, mahasiswa juga belajar menghargai pemikiran orang
        lain serta mengembangkan kemampuan menulis secara mandiri.
    </p>
    <div class="quote">
        Kenali sumber informasi sebelum menggunakannya dalam karya tulis.
    </div>
    <div class="footer"><span>Bab 1 – Mengenal Plagiarisme</span><span>Nurul Rahma Safitri</span></div>
</section>

<!-- BAB 2 -->
<section class="page">
    <h3 class="chapter-title">BAB 2<br>JENIS-JENIS PLAGIARISME</h3>
    <p>
        Plagiarisme memiliki beberapa jenis. Setiap jenis memiliki
        cara yang berbeda, tetapi semuanya berkaitan dengan penggunaan
        karya atau pemikiran orang lain tanpa pengakuan yang tepat.
    </p>
    <h5>2.1 Plagiarisme Langsung</h5>
    <p>
        Tindakan menyalin tulisan orang lain secara sama persis tanpa
        memberikan tanda kutip dan mencantumkan sumber aslinya.
    </p>
    <h5>2.2 Plagiarisme Tidak Langsung</h5>
    <p>
        Mengubah beberapa kata atau kalimat dari tulisan orang lain,
        tetapi tidak mencantumkan sumbernya.
    </p>
    <h5>2.3 Plagiarisme Diri Sendiri</h5>
    <p>
        Menggunakan kembali karya yang pernah dibuat atau dipublikasikan
        sebelumnya tanpa memberikan keterangan yang sesuai.
    </p>
    <div class="footer"><span>Bab 2 – Jenis-Jenis Plagiarisme</span><span>Nurul Rahma Safitri</span></div>
</section>

<section class="page">
    <h3 class="chapter-title">BAB 2 – LANJUTAN</h3>
    <h5>2.4 Plagiarisme Ide</h5>
    <p>
        Mengambil gagasan atau pemikiran seseorang tanpa memberikan
        pengakuan kepada pemilik ide tersebut.
    </p>
    <h5>2.5 Plagiarisme Sumber</h5>
    <p>
        Menggunakan informasi atau kutipan dari sumber tertentu
        tanpa memberikan keterangan referensi yang benar.
    </p>
    <h5>2.6 Cara Mengenali Plagiarisme</h5>
    <p>
        Untuk mengenali plagiarisme, kita perlu memperhatikan
        kesamaan kalimat, penggunaan ide tanpa sumber, serta
        kutipan yang tidak memiliki referensi.
    </p>
    <div class="quote">
        Menggunakan ide orang lain bukanlah kesalahan selama sumber
        dan pengakuannya diberikan dengan benar.
    </div>
    <div class="footer"><span>Bab 2 – Jenis-Jenis Plagiarisme</span><span>Nurul Rahma Safitri</span></div>
</section>

<!-- BAB 3 -->
<section class="page">
    <h3 class="chapter-title">BAB 3<br>DAMPAK DAN SANKSI PLAGIARISME</h3>
    <p>
        Plagiarisme bukan hanya tindakan mengambil karya orang lain,
        tetapi juga dapat memberikan dampak negatif terhadap diri
        sendiri maupun lingkungan pendidikan.
    </p>
    <h5>3.1 Dampak bagi Mahasiswa</h5>
    <ol>
        <li>Menurunkan kemampuan berpikir.</li>
        <li>Menghambat kreativitas.</li>
        <li>Mengurangi kepercayaan dosen.</li>
        <li>Merusak reputasi akademik.</li>
    </ol>
    <h5>3.2 Dampak bagi Dunia Pendidikan</h5>
    <p>
        Plagiarisme dapat menurunkan kualitas pendidikan karena
        karya ilmiah tidak lagi mencerminkan kemampuan dan pemikiran
        penulis yang sebenarnya.
    </p>
    <div class="footer"><span>Bab 3 – Dampak Plagiarisme</span><span>Nurul Rahma Safitri</span></div>
</section>

<section class="page">
    <h3 class="chapter-title">BAB 3 – LANJUTAN</h3>
    <h5>3.3 Sanksi Plagiarisme</h5>
    <p>
        Seseorang yang terbukti melakukan plagiarisme dapat menerima
        sanksi sesuai aturan lembaga pendidikan dan ketentuan hukum
        yang berlaku.
    </p>
    <ul>
        <li>Teguran secara lisan atau tertulis.</li>
        <li>Pengurangan nilai tugas.</li>
        <li>Pembatalan hasil tugas atau karya ilmiah.</li>
        <li>Sanksi akademik dari lembaga pendidikan.</li>
        <li>Sanksi lainnya sesuai peraturan yang berlaku.</li>
    </ul>
    <h5>3.4 Mengapa Harus Dihindari?</h5>
    <p>
        Plagiarisme harus dihindari karena setiap karya memiliki nilai
        dan proses pembuatannya sendiri. Menghargai karya orang lain
        merupakan bentuk tanggung jawab dan kejujuran.
    </p>
    <div class="footer"><span>Bab 3 – Dampak Plagiarisme</span><span>Nurul Rahma Safitri</span></div>
</section>

<!-- BAB 4 -->
<section class="page">
    <h3 class="chapter-title">BAB 4<br>CARA MENCEGAH DAN MENGHINDARI PLAGIARISME</h3>
    <h5>4.1 Mencantumkan Sumber Referensi</h5>
    <p>
        Setiap menggunakan informasi, teori, atau pendapat dari orang
        lain, kita harus mencantumkan sumbernya.
    </p>
    <h5>4.2 Menggunakan Teknik Parafrase</h5>
    <p>
        Parafrase merupakan cara menyampaikan kembali informasi dari
        sumber lain menggunakan bahasa sendiri tanpa mengubah makna
        aslinya. Sumber ide tetap harus dicantumkan.
    </p>
    <h5>4.3 Menggunakan Kutipan yang Benar</h5>
    <p>
        Jika mengambil kalimat secara langsung dari tulisan orang lain,
        gunakan tanda kutip dan sertakan sumber sesuai aturan penulisan.
    </p>
    <div class="footer"><span>Bab 4 – Mencegah Plagiarisme</span><span>Nurul Rahma Safitri</span></div>
</section>

<section class="page">
    <h3 class="chapter-title">BAB 4 – LANJUTAN</h3>
    <h5>4.4 Menggunakan Aplikasi Pendeteksi</h5>
    <p>
        Beberapa aplikasi dapat membantu memeriksa kesamaan tulisan,
        seperti Turnitin, Grammarly Plagiarism Checker, dan Quetext.
    </p>
    <p>
        Hasil pemeriksaan perlu ditafsirkan dengan benar karena
        kesamaan teks tidak selalu berarti plagiarisme.
    </p>
    <h5>4.5 Membuat Daftar Pustaka</h5>
    <p>
        Daftar pustaka merupakan bagian penting dalam karya ilmiah.
        Bagian ini berisi sumber-sumber yang digunakan selama proses
        penulisan.
    </p>
    <h5>4.6 Menulis dengan Bahasa Sendiri</h5>
    <p>
        Pahami materi terlebih dahulu, kemudian jelaskan kembali
        menggunakan bahasa sendiri. Kebiasaan ini dapat meningkatkan
        kemampuan berpikir kritis dan keterampilan menulis.
    </p>
    <div class="footer"><span>Bab 4 – Mencegah Plagiarisme</span><span>Nurul Rahma Safitri</span></div>
</section>

<!-- BAB 5 -->
<section class="page">
    <h3 class="chapter-title">BAB 5<br>MEMBANGUN BUDAYA AKADEMIK YANG JUJUR</h3>
    <h5>5.1 Pengertian Kejujuran Akademik</h5>
    <p>
        Kejujuran akademik merupakan sikap jujur dan bertanggung jawab
        dalam kegiatan belajar, penelitian, penulisan, serta penyusunan
        karya ilmiah.
    </p>
    <h5>5.2 Peran Mahasiswa</h5>
    <ol>
        <li>Membuat tugas menggunakan pemikiran sendiri.</li>
        <li>Menghargai hasil karya orang lain.</li>
        <li>Mencantumkan sumber referensi dengan benar.</li>
        <li>Tidak menyalin tulisan dari internet sembarangan.</li>
        <li>Memeriksa tugas sebelum dikumpulkan.</li>
        <li>Mengembangkan kreativitas dan kemampuan menulis.</li>
    </ol>
    <div class="footer"><span>Bab 5 – Budaya Akademik</span><span>Nurul Rahma Safitri</span></div>
</section>

<section class="page">
    <h3 class="chapter-title">BAB 5 – LANJUTAN</h3>
    <h5>5.3 Peran Dosen dan Lembaga Pendidikan</h5>
    <p>
        Dosen dan lembaga pendidikan memiliki tanggung jawab dalam
        mencegah plagiarisme. Dosen dapat memberikan pemahaman
        mengenai teknik mengutip, parafrase, dan penyusunan daftar
        pustaka.
    </p>
    <h5>5.4 Manfaat Budaya Akademik yang Jujur</h5>
    <p>
        Budaya akademik yang jujur dapat meningkatkan kualitas
        pendidikan, melatih tanggung jawab, mengembangkan kemampuan
        berpikir kritis, serta menciptakan lingkungan belajar yang
        saling menghargai.
    </p>
    <h5>5.5 Kesimpulan Bab</h5>
    <p>
        Membangun budaya akademik yang jujur merupakan tanggung jawab
        bersama antara mahasiswa, dosen, dan lembaga pendidikan.
    </p>
    <div class="footer"><span>Bab 5 – Budaya Akademik</span><span>Nurul Rahma Safitri</span></div>
</section>

<!-- PENUTUP -->
<section class="page">
    <h3 class="chapter-title">PENUTUP</h3>
    <p>
        Plagiarisme merupakan tindakan yang perlu dihindari dalam
        dunia pendidikan maupun kehidupan sehari-hari. Kemudahan
        mendapatkan informasi melalui internet seharusnya digunakan
        untuk menambah wawasan, bukan untuk mengambil karya orang lain
        tanpa memberikan pengakuan.
    </p>
    <p>
        Melalui pembahasan dalam lima bab ini, dapat disimpulkan bahwa
        memahami plagiarisme merupakan langkah awal untuk membangun
        kebiasaan menulis yang jujur dan bertanggung jawab.
    </p>
    <p>
        Setiap mahasiswa diharapkan mampu menghargai karya orang lain,
        mencantumkan sumber referensi, menggunakan teknik kutipan yang
        benar, serta mengembangkan pemikiran sendiri.
    </p>
    <div class="quote">
        "Karya yang baik bukan hanya dilihat dari hasil akhirnya,
        tetapi juga dari proses pembuatannya yang jujur dan
        bertanggung jawab."
    </div>
    <div class="footer"><span>Penutup</span><span>Nurul Rahma Safitri</span></div>
</section>

<!-- REFERENSI -->
<section class="page">
    <h3 class="chapter-title">REFERENSI DAN SUMBER BELAJAR</h3>
    <ol>
        <li>
            Kementerian Pendidikan, Kebudayaan, Riset, dan Teknologi
            Republik Indonesia. (2021). Peraturan Menteri Nomor 39
            Tahun 2021 tentang Integritas Akademik dalam Menghasilkan
            Karya Ilmiah.
        </li>
        <li>
            Turnitin. Situs resmi pemeriksaan kemiripan tulisan.
            <br>
            <a href="https://www.turnitin.com/" target="_blank">
                https://www.turnitin.com/
            </a>
        </li>
        <li>
            Purdue Online Writing Lab. Panduan penulisan akademik
            dan kutipan.
            <br>
            <a href="https://owl.purdue.edu/" target="_blank">
                https://owl.purdue.edu/
            </a>
        </li>
        <li>
            Committee on Publication Ethics (COPE).
            Panduan etika publikasi ilmiah.
            <br>
            <a href="https://publicationethics.org/" target="_blank">
                https://publicationethics.org/
            </a>
        </li>
    </ol>
    <div class="footer"><span>Referensi</span><span>Nurul Rahma Safitri</span></div>
</section>

<!-- TENTANG PENULIS -->
<section class="page">
    <h3 class="chapter-title">TENTANG PENULIS</h3>
    <div class="text-center my-4">
        <div style="font-size:80px">👩‍🎓</div>
        <h4 class="fw-bold text-primary">NURUL RAHMA SAFITRI</h4>
        <p class="text-secondary">Mahasiswa | Pembelajar Literasi Digital</p>
    </div>
    <p>
        Nurul Rahma Safitri merupakan mahasiswa yang sedang belajar
        literasi digital. Melalui e-book ini, penulis ingin memberikan
        pengetahuan kepada pembaca mengenai plagiarisme dan pentingnya
        menjaga kejujuran dalam dunia akademik.
    </p>
    <p>
        Penulis berharap buku ini dapat membantu mahasiswa dan pelajar
        agar lebih memahami cara menghasilkan karya tulis yang baik,
        jujur, dan bertanggung jawab.
    </p>
    <div class="footer"><span>Tentang Penulis</span><span>Nurul Rahma Safitri</span></div>
</section>

<!-- COVER BELAKANG -->
<section class="page cover">
    <div class="symbol">📖</div>
    <h2 class="fw-bold">TERIMA KASIH</h2>
    <p class="mt-3">
        Jadilah penulis yang jujur dan bertanggung jawab.
    </p>
    <h5 class="text-white mt-4">Hargai Karya Orang Lain,<br>Kembangkan Ide Sendiri.</h5>
    <div class="mt-5">
        <p>Disusun oleh</p>
        <h5 class="text-white">NURUL RAHMA SAFITRI</h5>
    </div>
    <div class="footer">
        <span>E-Book Plagiarisme</span>
        <span>Nurul Rahma Safitri</span>
    </div>
</section>

</div>
</div>

<!-- KONTROL FLIPBOOK -->
<div class="controls">
    <div class="mb-2">
        <span class="fw-semibold" id="pageInfo">Halaman 1 dari 15</span>
    </div>

    <div class="progress">
        <div class="progress-bar bg-primary" id="progressBar"
             role="progressbar" style="width: 0%">
        </div>
    </div>

    <button id="prevBtn" onclick="changePage(-1)">
        ← Sebelumnya
    </button>

    <button id="nextBtn" onclick="changePage(1)">
        Selanjutnya →
    </button>

    <button onclick="goFirst()" class="btn btn-secondary">
        ⌂ Awal
    </button>
</div>

<footer class="text-center text-white py-4"
        style="background:#102c50">
    <p class="mb-1 fw-semibold">
        E-BOOK PLAGIARISME
    </p>
    <p class="mb-0 small">
        © 2026 Nurul Rahma Safitri | Semua Hak Dilindungi
    </p>
</footer>

<script>
const pages = document.querySelectorAll('.page');
let currentPage = 0;

function showPage() {
    pages.forEach((page, index) => {
        page.classList.toggle('active', index === currentPage);
    });

    document.getElementById('pageInfo').textContent =
        `Halaman ${currentPage + 1} dari ${pages.length}`;

    document.getElementById('progressBar').style.width =
        `${((currentPage + 1) / pages.length) * 100}%`;

    document.getElementById('prevBtn').disabled =
        currentPage === 0;

    document.getElementById('nextBtn').disabled =
        currentPage === pages.length - 1;
}

function changePage(direction) {
    const next = currentPage + direction;

    if (next >= 0 && next < pages.length) {
        currentPage = next;
        showPage();
        window.scrollTo({top: 0, behavior: 'smooth'});
    }
}

function goFirst() {
    currentPage = 0;
    showPage();
    window.scrollTo({top: 0, behavior: 'smooth'});
}

// Navigasi keyboard
document.addEventListener('keydown', function(event) {
    if (event.key === 'ArrowRight') changePage(1);
    if (event.key === 'ArrowLeft') changePage(-1);
});

// Geser halaman di HP
let touchStartX = 0;

document.getElementById('book').addEventListener('touchstart', function(e) {
    touchStartX = e.changedTouches[0].screenX;
}, {passive:true});

document.getElementById('book').addEventListener('touchend', function(e) {
    let touchEndX = e.changedTouches[0].screenX;
    let difference = touchEndX - touchStartX;

    if (difference < -60) changePage(1);
    if (difference > 60) changePage(-1);
}, {passive:true});

showPage();
</script>

</body>
</html>
