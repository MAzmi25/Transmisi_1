<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Itu Transmisi Tenaga Listrik?", "id": "Penyaluran Energi Listrik Jarak Jauh." },
  { "en": "Apa Fungsi Utama Sistem Transmisi?", "id": "Menyalurkan Listrik Dari Pembangkit Ke Gardu." },
  { "en": "Apa Satuan Tegangan Listrik?", "id": "Volt Atau Kilovolt." },
  { "en": "Apa Kepanjangan Dari Saluran Udara Tegangan Ekstra Tinggi (SUTET)?", "id": "Saluran Udara Tegangan Ekstra Tinggi." },
  { "en": "Berapa Tegangan Saluran Udara Tegangan Ekstra Tinggi (SUTET) Di Indonesia?", "id": "Umumnya 500 Kilovolt." },
  { "en": "Apa Kepanjangan Dari Saluran Udara Tegangan Tinggi (SUTT)?", "id": "Saluran Udara Tegangan Tinggi." },
  { "en": "Berapa Tegangan Saluran Udara Tegangan Tinggi (SUTT) Di Indonesia?", "id": "70 Kilovolt Hingga 150 Kilovolt." },
  { "en": "Apa Nama Perusahaan Listrik Negara?", "id": "PT Perusahaan Listrik Negara (PLN)." },
  { "en": "Apa Fungsi Gardu Induk?", "id": "Menurunkan Dan Menaikkan Tegangan Listrik." },
  { "en": "Apa Komponen Utama Menara Transmisi?", "id": "Konduktor, Isolator, Dan Tower." },
  { "en": "Apa Itu Konduktor Listrik?", "id": "Material Yang Menghantarkan Arus Listrik." },
  { "en": "Apa Bahan Umum Konduktor Transmisi?", "id": "Aluminium Atau Tembaga." },
  { "en": "Apa Fungsi Isolator Pada Menara?", "id": "Mencegah Arus Listrik Mengalir Ke Tower." },
  { "en": "Apa Bahan Umum Isolator?", "id": "Porselen Atau Gelas." },
  { "en": "Mengapa Tegangan Transmisi Harus Tinggi?", "id": "Untuk Mengurangi Kerugian Daya Listrik." },
  { "en": "Apa Itu Arus Bolak-Balik (AC)?", "id": "Arus Listrik Yang Arahnya Berubah-Ubah." },
  { "en": "Apa Itu Arus Searah (DC)?", "id": "Arus Listrik Yang Arahnya Tetap." },
  { "en": "Sistem Apa Yang Digunakan Di Indonesia?", "id": "Sistem Arus Bolak-Balik (AC)." },
  { "en": "Apa Kepanjangan Dari Gardu Induk (GI)?", "id": "Gardu Induk." },
  { "en": "Apa Fungsi Transformator Di Gardu Induk?", "id": "Mengubah Level Tegangan Listrik." },
  { "en": "Siapa Yang Mengatur Ketenagalistrikan Indonesia?", "id": "Kementerian Energi Dan Sumber Daya Mineral." },
  { "en": "Apa Itu Jaringan Interkoneksi?", "id": "Jaringan Transmisi Yang Saling Terhubung." },
  { "en": "Apa Keuntungan Jaringan Interkoneksi?", "id": "Meningkatkan Keandalan Pasokan Listrik." },
  { "en": "Apa Itu Right Of Way (ROW)?", "id": "Jalur Bebas Untuk Pembangunan Transmisi." },
  { "en": "Apa Fungsi Ground Wire Di SUTET?", "id": "Melindungi Dari Sambaran Petir Langsung." },
  { "en": "Apa Kepanjangan Dari Gardu Induk Tegangan Ekstra Tinggi (GITET)?", "id": "Gardu Induk Tegangan Ekstra Tinggi." },
  { "en": "Apa Itu Sistem Supervisory Control And Data Acquisition (SCADA)?", "id": "Sistem Pengawasan Dan Pengendalian Jarak Jauh." },
  { "en": "Apa Kepanjangan Dari Supervisory Control And Data Acquisition (SCADA)?", "id": "Supervisory Control And Data Acquisition." },
  { "en": "Apa Itu Gangguan Transmisi?", "id": "Kondisi Abnormal Pada Jaringan Transmisi." },
  { "en": "Apa Penyebab Umum Gangguan Transmisi?", "id": "Sambaran Petir, Pohon Tumbang, Hewan." },
  { "en": "Apa Itu Pemeliharaan Jaringan Transmisi?", "id": "Upaya Menjaga Keandalan Jaringan Listrik." },
  { "en": "Apa Itu Tower Transmisi?", "id": "Struktur Penyangga Konduktor Saluran Udara." },
  { "en": "Apa Jenis Pondasi Tower Transmisi?", "id": "Pondasi Normal, Pancang, Atau Sumuran." },
  { "en": "Apa Itu Jarak Aman (ROW)?", "id": "Jarak Minimal Bangunan Dari Jaringan." },
  { "en": "Apa Itu Efek Korona?", "id": "Pelepasan Muatan Listrik Di Sekitar Konduktor." },
  { "en": "Apa Dampak Negatif Efek Korona?", "id": "Menimbulkan Kerugian Daya Dan Kebisingan." },
  { "en": "Apa Itu Busbar Di Gardu Induk?", "id": "Titik Pertemuan Rangkaian Listrik." },
  { "en": "Apa Fungsi Circuit Breaker (CB)?", "id": "Memutus Arus Listrik Saat Terjadi Gangguan." },
  { "en": "Apa Kepanjangan Dari Circuit Breaker (CB)?", "id": "Circuit Breaker." },
  { "en": "Apa Fungsi Disconnecting Switch (DS)?", "id": "Memisahkan Peralatan Listrik Dari Tegangan." },
  { "en": "Apa Kepanjangan Dari Disconnecting Switch (DS)?", "id": "Disconnecting Switch." },
  { "en": "Apa Itu Lightning Arrester?", "id": "Peralatan Pelindung Dari Tegangan Lebih Petir." },
  { "en": "Apa Itu Gardu Induk Pasangan Dalam?", "id": "Gardu Induk Yang Terletak Dalam Gedung." },
  { "en": "Apa Itu Gardu Induk Pasangan Luar?", "id": "Gardu Induk Yang Terletak Di Luar Ruangan." },
  { "en": "Apa Itu Frekuensi Sistem Listrik Indonesia?", "id": "50 Hertz." },
  { "en": "Apa Satuan Daya Listrik?", "id": "Watt, Kilowatt, Atau Megawatt." },
  { "en": "Apa Satuan Arus Listrik?", "id": "Ampere." },
  { "en": "Apa Itu Beban Puncak?", "id": "Permintaan Listrik Tertinggi Dalam Suatu Waktu." },
  { "en": "Apa Itu Sistem Distribusi Listrik?", "id": "Penyaluran Listrik Dari Gardu Ke Pelanggan." },
  { "en": "Apa Perbedaan Transmisi Dan Distribusi?", "id": "Transmisi Tegangan Tinggi, Distribusi Tegangan Rendah." },
  { "en": "Apa Itu Kabel Bawah Tanah?", "id": "Kabel Listrik Yang Ditanam Di Tanah." },
  { "en": "Apa Kelebihan Kabel Bawah Tanah?", "id": "Lebih Aman Dan Estetis." },
  { "en": "Apa Kekurangan Kabel Bawah Tanah?", "id": "Biaya Pemasangan Dan Perbaikan Mahal." },
  { "en": "Apa Itu Kabel Bawah Laut?", "id": "Kabel Listrik Yang Dipasang Di Dasar Laut." },
  { "en": "Apa Fungsi Kabel Bawah Laut?", "id": "Menghubungkan Sistem Listrik Antar Pulau." },
  { "en": "Apa Itu Blackout Atau Pemadaman Total?", "id": "Hilangnya Pasokan Listrik Di Area Luas." },
  { "en": "Apa Itu Pembangkit Listrik?", "id": "Tempat Energi Listrik Dibangkitkan." },
  { "en": "Sebutkan Contoh Pembangkit Listrik?", "id": "PLTA, PLTU, PLTG, PLTD." },
  { "en": "Apa Kepanjangan Dari Pembangkit Listrik Tenaga Air (PLTA)?", "id": "Pembangkit Listrik Tenaga Air." },
  { "en": "Apa Kepanjangan Dari Pembangkit Listrik Tenaga Uap (PLTU)?", "id": "Pembangkit Listrik Tenaga Uap." },
  { "en": "Apa Kepanjangan Dari Pembangkit Listrik Tenaga Gas (PLTG)?", "id": "Pembangkit Listrik Tenaga Gas." },
  { "en": "Apa Kepanjangan Dari Pembangkit Listrik Tenaga Diesel (PLTD)?", "id": "Pembangkit Listrik Tenaga Diesel." },
  { "en": "Apa Itu Jaringan Cerdas (Smart Grid)?", "id": "Jaringan Listrik Dengan Teknologi Informasi Modern." },
  { "en": "Apa Itu Transmisi High Voltage Direct Current (HVDC)?", "id": "Transmisi Listrik Menggunakan Arus Searah." },
  { "en": "Apa Kepanjangan Dari High Voltage Direct Current (HVDC)?", "id": "High Voltage Direct Current." },
  { "en": "Apa Keuntungan Transmisi High Voltage Direct Current (HVDC)?", "id": "Mengurangi Rugi-Rugi Daya Jarak Sangat Jauh." },
  { "en": "Apa Itu Relai Proteksi?", "id": "Alat Yang Mendeteksi Gangguan Sistem Listrik." },
  { "en": "Apa Fungsi Relai Proteksi?", "id": "Mengamankan Peralatan Dari Kerusakan Akibat Gangguan." },
  { "en": "Apa Itu Impedansi Jaringan?", "id": "Hambatan Total Aliran Arus Bolak-Balik." },
  { "en": "Apa Itu Reaktansi Jaringan?", "id": "Hambatan Terhadap Perubahan Arus Atau Tegangan." },
  { "en": "Apa Itu Resistansi Jaringan?", "id": "Hambatan Murni Terhadap Aliran Arus Listrik." },
  { "en": "Apa Itu Faktor Daya?", "id": "Ukuran Efisiensi Penggunaan Daya Listrik." },
  { "en": "Berapa Nilai Ideal Faktor Daya?", "id": "Mendekati Satu." },
  { "en": "Apa Itu Kapasitor Bank?", "id": "Peralatan Untuk Memperbaiki Faktor Daya Listrik." },
  { "en": "Apa Itu Reaktor Shunt?", "id": "Peralatan Untuk Mengkompensasi Daya Reaktif." },
  { "en": "Apa Itu Stabilitas Sistem Tenaga?", "id": "Kemampuan Sistem Kembali Normal Setelah Gangguan." },
  { "en": "Apa Itu Transformator Arus (CT)?", "id": "Mengukur Arus Tinggi Dengan Aman." },
  { "en": "Apa Kepanjangan Dari Current Transformer (CT)?", "id": "Current Transformer." },
  { "en": "Apa Itu Transformator Tegangan (PT)?", "id": "Mengukur Tegangan Tinggi Dengan Aman." },
  { "en": "Apa Kepanjangan Dari Potential Transformer (PT)?", "id": "Potential Transformer." },
  { "en": "Apa Itu Transmisi Radial?", "id": "Sistem Transmisi Dengan Satu Arah Aliran." },
  { "en": "Apa Itu Transmisi Loop?", "id": "Sistem Transmisi Dengan Dua Arah Aliran." },
  { "en": "Apa Itu Konduktor Berkas (Bundled Conductor)?", "id": "Dua Atau Lebih Sub-Konduktor Per Fasa." },
  { "en": "Apa Manfaat Konduktor Berkas?", "id": "Mengurangi Efek Korona Dan Reaktansi." },
  { "en": "Apa Itu Transposisi Saluran Transmisi?", "id": "Pertukaran Posisi Konduktor Secara Periodik." },
  { "en": "Apa Tujuan Transposisi Saluran?", "id": "Menyeimbangkan Impedansi Antar Fasa." },
  { "en": "Apa Itu Bay Di Gardu Induk?", "id": "Satu Set Peralatan Untuk Satu Sirkit." },
  { "en": "Apa Itu Sistem Pentanahan?", "id": "Menghubungkan Peralatan Ke Tanah." },
  { "en": "Apa Fungsi Sistem Pentanahan?", "id": "Melindungi Manusia Dan Peralatan Dari Bahaya." },
  { "en": "Apa Itu Konfigurasi Gardu Induk?", "id": "Tata Letak Busbar Dan Peralatan." },
  { "en": "Apa Itu Gangguan Fasa Ke Tanah?", "id": "Hubung Singkat Antara Konduktor Fasa Dan Tanah." },
  { "en": "Apa Itu Gangguan Fasa Ke Fasa?", "id": "Hubung Singkat Antara Dua Konduktor Fasa." },
  { "en": "Apa Itu Dispatcher Atau Pengatur Beban?", "id": "Petugas Pengendali Operasi Sistem Tenaga Listrik." },
  { "en": "Apa Itu Analisis Aliran Daya?", "id": "Studi Kondisi Operasi Jaringan Listrik." },
  { "en": "Apa Itu Energi Terbarukan?", "id": "Sumber Energi Dari Alam Yang Terbarukan." },
  { "en": "Contoh Energi Terbarukan Untuk Pembangkit?", "id": "Surya, Angin, Air, Panas Bumi." },
  { "en": "Apa Nama Lain Untuk Tower Transmisi?", "id": "Menara Saluran Udara Tegangan Tinggi." },
  { "en": "Apa Itu Tegangan Nominal Sistem?", "id": "Nilai Tegangan Acuan Operasi Sistem." },
  { "en": "Apa Fungsi Utama Dari Sebuah Relai?", "id": "Mendeteksi Kondisi Abnormal Dan Memberi Perintah." },
  { "en": "Apa Itu Gangguan Transien?", "id": "Gangguan Yang Bersifat Sementara." },
  { "en": "Apa Itu Gangguan Permanen?", "id": "Gangguan Yang Memerlukan Perbaikan Fisik." },
  { "en": "Apa Itu Kawat Tanah (Ground Wire)?", "id": "Konduktor Paling Atas Pada Menara Transmisi." },
  { "en": "Mengapa Isolator Berbentuk Rangkaian Piringan?", "id": "Untuk Menambah Jarak Rambat Arus Bocor." },
  { "en": "Apa Itu Jarak Rambat (Creepage Distance)?", "id": "Jarak Permukaan Isolator Antara Dua Konduktor." },
  { "en": "Apa Itu Gardu Induk Konvensional?", "id": "Gardu Dengan Peralatan Di Ruang Terbuka." },
  { "en": "Apa Itu Gas Insulated Substation (GIS)?", "id": "Gardu Induk Berisolasi Gas SF6." },
  { "en": "Apa Kepanjangan Dari Gas Insulated Substation (GIS)?", "id": "Gas Insulated Substation." },
  { "en": "Apa Keuntungan Gas Insulated Substation (GIS)?", "id": "Lebih Hemat Tempat Dan Tahan Polusi." },
  { "en": "Apa Itu Gas SF6?", "id": "Gas Sulfur Heksafluorida Untuk Isolasi." },
  { "en": "Apa Fungsi Pondasi Menara Transmisi?", "id": "Menopang Berat Menara Dan Gaya Tarik." },
  { "en": "Apa Itu Andongan (Sag) Konduktor?", "id": "Lengkungan Konduktor Antara Dua Menara." },
  { "en": "Mengapa Andongan (Sag) Penting Diperhitungkan?", "id": "Untuk Menjaga Jarak Aman Ke Tanah." },
  { "en": "Apa Pengaruh Suhu Pada Andongan?", "id": "Suhu Tinggi Membuat Andongan Semakin Besar." },
  { "en": "Apa Itu Rentangan (Span)?", "id": "Jarak Horizontal Antara Dua Menara Transmisi." },
  { "en": "Apa Itu Rugi-Rugi Tembaga?", "id": "Kerugian Daya Akibat Resistansi Konduktor." },
  { "en": "Apa Itu Rugi-Rugi Besi?", "id": "Kerugian Daya Pada Inti Besi Transformator." },
  { "en": "Apa Itu Sistem Tenaga Listrik?", "id": "Sekumpulan Pusat Listrik Dan Gardu Induk." },
  { "en": "Apa Tiga Bagian Utama Sistem Tenaga?", "id": "Pembangkitan, Transmisi, Dan Distribusi." },
  { "en": "Apa Itu Proteksi Cadangan (Backup Protection)?", "id": "Proteksi Pengaman Jika Proteksi Utama Gagal." },
  { "en": "Apa Itu Jatuh Tegangan (Voltage Drop)?", "id": "Penurunan Nilai Tegangan Di Saluran Transmisi." },
  { "en": "Apa Penyebab Jatuh Tegangan?", "id": "Impedansi Saluran Dan Arus Beban Listrik." },
  { "en": "Bagaimana Cara Mengurangi Jatuh Tegangan?", "id": "Dengan Menaikkan Tegangan Atau Memperbesar Konduktor." },
  { "en": "Apa Itu Pusat Pengatur Beban (P2B)?", "id": "Unit Yang Mengatur Operasi Sistem Listrik." },
  { "en": "Apa Tugas Utama Pusat Pengatur Beban (P2B)?", "id": "Menjaga Keseimbangan Antara Pembangkitan Dan Beban." },
  { "en": "Apa Itu Cadangan Berputar (Spinning Reserve)?", "id": "Kapasitas Pembangkit Siap Pakai Yang Sinkron." },
  { "en": "Apa Fungsi Cadangan Berputar (Spinning Reserve)?", "id": "Mengatasi Kenaikan Beban Tiba-Tiba." },
  { "en": "Apa Itu Konduktor All Aluminium Conductor (AAC)?", "id": "Konduktor Yang Seluruhnya Terbuat Dari Aluminium." },
  { "en": "Apa Itu Konduktor All Aluminium Alloy Conductor (AAAC)?", "id": "Konduktor Dari Campuran Logam Aluminium." },
  { "en": "Apa Itu Konduktor Aluminium Conductor Steel Reinforced (ACSR)?", "id": "Konduktor Aluminium Dengan Inti Baja." },
  { "en": "Mengapa Aluminium Conductor Steel Reinforced (ACSR) Banyak Digunakan?", "id": "Kuat Secara Mekanis Dan Ringan." },
  { "en": "Apa Itu Sistem Fasa Tiga?", "id": "Sistem Listrik Yang Menggunakan Tiga Konduktor." },
  { "en": "Apa Keuntungan Sistem Fasa Tiga?", "id": "Menghasilkan Daya Lebih Besar Dan Konstan." },
  { "en": "Apa Itu Urutan Fasa?", "id": "Urutan Gelombang Tegangan Mencapai Puncaknya." },
  { "en": "Apa Itu Tegangan Fasa Ke Netral?", "id": "Tegangan Antara Konduktor Fasa Dan Netral." },
  { "en": "Apa Itu Tegangan Fasa Ke Fasa?", "id": "Tegangan Antara Dua Konduktor Fasa." },
  { "en": "Apa Itu Sambungan Bintang (Star/Wye)?", "id": "Titik Netral Dari Tiga Fasa Dihubungkan." },
  { "en": "Apa Itu Sambungan Segitiga (Delta)?", "id": "Ujung Setiap Fasa Terhubung Ke Awal Fasa." },
  { "en": "Apa Itu Kualitas Daya Listrik?", "id": "Ukuran Kualitas Tegangan, Frekuensi Dan Gelombang." },
  { "en": "Apa Itu Harmonisa Dalam Sistem Listrik?", "id": "Gelombang Distorsi Dengan Frekuensi Kelipatan Fundamental." },
  { "en": "Apa Dampak Negatif Harmonisa?", "id": "Menyebabkan Panas Berlebih Pada Peralatan." },
  { "en": "Apa Itu Kedip Tegangan (Voltage Flicker)?", "id": "Perubahan Tegangan Berulang Yang Cepat." },
  { "en": "Apa Itu Swell (Gembung Tegangan)?", "id": "Kenaikan Tegangan Sesaat Di Atas Normal." },
  { "en": "Apa Itu Sag (Lengkung Tegangan)?", "id": "Penurunan Tegangan Sesaat Di Bawah Normal." },
  { "en": "Apa Itu Sistem Otomasi Gardu Induk (Sagi)?", "id": "Sistem Kendali Gardu Induk Terkomputerisasi." },
  { "en": "Apa Manfaat Sistem Otomasi Gardu Induk (Sagi)?", "id": "Meningkatkan Efisiensi Dan Kecepatan Operasi." },
  { "en": "Apa Itu Pemutus Tenaga (PMT)?", "id": "Nama Lain Dari Circuit Breaker (CB)." },
  { "en": "Apa Itu Pemisah (PMS)?", "id": "Nama Lain Dari Disconnecting Switch (DS)." },
  { "en": "Media Pemadam Busur Api Pada PMT?", "id": "Udara, Minyak, Gas SF6, Vakum." },
  { "en": "Apa Itu Busur Api Listrik?", "id": "Loncatan Listrik Saat Kontak Pemutus Terbuka." },
  { "en": "Apa Itu Kapasitansi Liar (Stray Capacitance)?", "id": "Kapasitansi Yang Tidak Diinginkan Dalam Rangkaian." },
  { "en": "Apa Itu Induktansi Saluran Transmisi?", "id": "Sifat Konduktor Menghasilkan Medan Magnet." },
  { "en": "Apa Itu Kapasitansi Saluran Transmisi?", "id": "Kemampuan Konduktor Menyimpan Muatan Listrik." },
  { "en": "Apa Itu Saluran Transmisi Pendek?", "id": "Saluran Dengan Panjang Kurang Dari 80 Km." },
  { "en": "Apa Itu Saluran Transmisi Menengah?", "id": "Saluran Dengan Panjang 80-250 Km." },
  { "en": "Apa Itu Saluran Transmisi Panjang?", "id": "Saluran Dengan Panjang Lebih Dari 250 Km." },
  { "en": "Parameter Apa Yang Diabaikan Di Saluran Pendek?", "id": "Kapasitansi Diabaikan Karena Nilainya Sangat Kecil." },
  { "en": "Apa Itu Konstanta Terdistribusi?", "id": "Parameter Saluran Dianggap Tersebar Merata." },
  { "en": "Apa Itu Gelombang Berjalan (Traveling Wave)?", "id": "Gelombang Tegangan Dan Arus Akibat Gangguan." },
  { "en": "Siapa Regulator Sektor Ketenagalistrikan?", "id": "Direktorat Jenderal Ketenagalistrikan." },
  { "en": "Apa Itu Tingkat Kandungan Dalam Negeri (TKDN)?", "id": "Persentase Komponen Dalam Negeri Suatu Produk." },
  { "en": "Apa Peran Tingkat Kandungan Dalam Negeri (TKDN) Dalam Proyek Transmisi?", "id": "Mendorong Penggunaan Produk Industri Dalam Negeri." },
  { "en": "Apa Itu Studi Kelayakan (Feasibility Study)?", "id": "Analisis Awal Kelayakan Proyek Transmisi." },
  { "en": "Apa Itu Analisis Mengenai Dampak Lingkungan (AMDAL)?", "id": "Kajian Dampak Lingkungan Dari Proyek Transmisi." },
  { "en": "Apa Itu Kompensasi Untuk Lahan ROW?", "id": "Ganti Rugi Atas Tanah Untuk Jalur Transmisi." },
  { "en": "Apa Itu Vibration Damper?", "id": "Peredam Getaran Pada Konduktor Akibat Angin." },
  { "en": "Apa Itu Spacer Damper?", "id": "Pemisah Dan Peredam Getaran Konduktor Berkas." },
  { "en": "Apa Itu Step-Up Transformer?", "id": "Transformator Untuk Menaikkan Tegangan." },
  { "en": "Di Mana Step-Up Transformer Digunakan?", "id": "Di Sisi Pembangkit Sebelum Masuk Transmisi." },
  { "en": "Apa Itu Step-Down Transformer?", "id": "Transformator Untuk Menurunkan Tegangan." },
  { "en": "Di Mana Step-Down Transformer Digunakan?", "id": "Di Gardu Induk Sebelum Masuk Distribusi." },
  { "en": "Apa Itu On-Load Tap Changer (OLTC)?", "id": "Pengubah Sadapan Trafo Saat Berbeban." },
  { "en": "Apa Fungsi On-Load Tap Changer (OLTC)?", "id": "Mengatur Tegangan Keluaran Trafo Secara Otomatis." },
  { "en": "Apa Itu Minyak Transformator?", "id": "Cairan Untuk Pendingin Dan Isolasi Trafo." },
  { "en": "Apa Itu Pengujian Dissolved Gas Analysis (DGA)?", "id": "Analisis Gas Terlarut Dalam Minyak Trafo." },
  { "en": "Apa Tujuan Pengujian Dissolved Gas Analysis (DGA)?", "id": "Mendeteksi Gejala Kerusakan Dini Pada Trafo." },
  { "en": "Apa Itu Bushing Transformator?", "id": "Isolator Untuk Menghubungkan Kumparan Dengan Jaringan." },
  { "en": "Apa Itu Konservator Pada Transformator?", "id": "Tangki Cadangan Untuk Pemuaian Minyak Trafo." },
  { "en": "Apa Itu Relai Buchholz?", "id": "Relai Untuk Mendeteksi Gangguan Internal Trafo." },
  { "en": "Apa Itu Silica Gel Pada Transformator?", "id": "Penyerap Kelembaban Udara Pernapasan Trafo." },
  { "en": "Apa Warna Silica Gel Yang Baik?", "id": "Biru Atau Jingga (Tergantung Jenis)." },
  { "en": "Apa Warna Silica Gel Yang Sudah Lembab?", "id": "Merah Muda Atau Bening." },
  { "en": "Apa Itu Sistem Proteksi Diferensial?", "id": "Membandingkan Arus Masuk Dan Keluar Peralatan." },
  { "en": "Peralatan Apa Yang Diproteksi Relai Diferensial?", "id": "Transformator, Generator, Dan Busbar." },
  { "en": "Apa Itu Sistem Grid Nasional?", "id": "Seluruh Jaringan Transmisi Yang Terinterkoneksi." },
  { "en": "Apa Itu Standar Operasi Prosedur (SOP)?", "id": "Panduan Kerja Untuk Menjalankan Tugas." },
  { "en": "Apa Itu Keselamatan Dan Kesehatan Kerja (K3)?", "id": "Upaya Perlindungan Keselamatan Dan Kesehatan Pekerja." },
  { "en": "Apa Itu Alat Pelindung Diri (APD)?", "id": "Peralatan Wajib Untuk Keselamatan Pekerja Listrik." },
  { "en": "Contoh Alat Pelindung Diri (APD) Pekerja Transmisi?", "id": "Helm, Sarung Tangan, Sepatu, Sabuk Pengaman." },
  { "en": "Apa Itu Konduktivitas Listrik?", "id": "Ukuran Kemampuan Bahan Menghantarkan Listrik." },
  { "en": "Bahan Apa Yang Memiliki Konduktivitas Terbaik?", "id": "Perak, Namun Tembaga Lebih Ekonomis." },
  { "en": "Apa Itu Pemeliharaan Prediktif?", "id": "Pemeliharaan Berdasarkan Prediksi Kondisi Peralatan." },
  { "en": "Apa Itu Pemeliharaan Preventif?", "id": "Pemeliharaan Terjadwal Untuk Mencegah Kerusakan." },
  { "en": "Apa Itu Pemeliharaan Korektif?", "id": "Perbaikan Peralatan Setelah Terjadi Kerusakan." },
  { "en": "Apa Itu Termovisi Inframerah?", "id": "Teknik Inspeksi Menggunakan Kamera Panas." },
  { "en": "Apa Fungsi Termovisi Dalam Transmisi?", "id": "Mendeteksi Titik Panas (Hotspot) Pada Sambungan." },
  { "en": "Apa Indikasi Titik Panas (Hotspot)?", "id": "Adanya Sambungan Kendor Atau Korosi." },
  { "en": "Apa Itu Efek Kulit (Skin Effect)?", "id": "Arus AC Cenderung Mengalir Di Permukaan Konduktor." },
  { "en": "Apa Dampak Efek Kulit (Skin Effect)?", "id": "Meningkatkan Resistansi Efektif Dari Konduktor." },
  { "en": "Apa Itu Efek Kedekatan (Proximity Effect)?", "id": "Distribusi Arus Terganggu Akibat Konduktor Berdekatan." },
  { "en": "Apa Itu Rencana Usaha Penyediaan Tenaga Listrik (RUPTL)?", "id": "Rencana Pengembangan Ketenagalistrikan Nasional." },
  { "en": "Siapa Yang Menyusun Rencana Usaha Penyediaan Tenaga Listrik (RUPTL)?", "id": "PT Perusahaan Listrik Negara (PLN) Dan Disahkan Pemerintah." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Surya (PLTS)?", "id": "Pembangkit Yang Menggunakan Energi Matahari." },
  { "en": "Apa Tantangan Interkoneksi Pembangkit Listrik Tenaga Surya (PLTS)?", "id": "Sifat Produksi Listriknya Yang Intermiten." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Bayu (PLTB)?", "id": "Pembangkit Yang Menggunakan Energi Angin." },
  { "en": "Apa Itu Batas Stabilitas Transmisi?", "id": "Daya Maksimum Yang Dapat Disalurkan Tanpa Gangguan." },
  { "en": "Apa Itu Stabilitas Sudut Rotor?", "id": "Kemampuan Generator Tetap Sinkron Setelah Gangguan." },
  { "en": "Apa Itu Stabilitas Tegangan?", "id": "Kemampuan Sistem Mempertahankan Tegangan Yang Stabil." },
  { "en": "Apa Itu Ayunan Daya (Power Swing)?", "id": "Osilasi Daya Listrik Antara Dua Area." },
  { "en": "Apa Itu Relai Jarak (Distance Relay)?", "id": "Relai Yang Bekerja Berdasarkan Impedansi Saluran." },
  { "en": "Bagaimana Cara Kerja Relai Jarak?", "id": "Mengukur Tegangan Dan Arus Di Lokasinya." },
  { "en": "Apa Itu Zona Proteksi?", "id": "Area Yang Diamankan Oleh Satu Relai Proteksi." },
  { "en": "Apa Itu Overlapping Zone (Zona Tumpang Tindih)?", "id": "Area Di Mana Dua Zona Proteksi Bertemu." },
  { "en": "Mengapa Perlu Adanya Overlapping Zone?", "id": "Untuk Menjamin Tidak Ada Area Yang Terlewat." },
  { "en": "Apa Itu Sistem Komunikasi Saluran Transmisi?", "id": "Sistem Komunikasi Yang Memanfaatkan Jaringan Listrik." },
  { "en": "Apa Kepanjangan Dari Power Line Carrier Communication (PLCC)?", "id": "Power Line Carrier Communication." },
  { "en": "Apa Fungsi Power Line Carrier Communication (PLCC)?", "id": "Untuk Komunikasi Suara, Data, Dan Proteksi." },
  { "en": "Apa Itu Serat Optik (Fiber Optic)?", "id": "Media Transmisi Data Berkecepatan Tinggi." },
  { "en": "Apa Itu Optical Ground Wire (OPGW)?", "id": "Kawat Tanah Yang Memiliki Inti Serat Optik." },
  { "en": "Apa Keuntungan Optical Ground Wire (OPGW)?", "id": "Fungsi Ganda Sebagai Kawat Tanah Dan Komunikasi." },
  { "en": "Apa Itu Induksi Elektromagnetik?", "id": "Timbulnya Tegangan Akibat Perubahan Medan Magnet." },
  { "en": "Apa Pengaruh Induksi Pada Jalur Telekomunikasi?", "id": "Dapat Menyebabkan Gangguan Atau Noise." },
  { "en": "Apa Itu Transien Cepat (Fast Transient)?", "id": "Lonjakan Tegangan Dengan Waktu Sangat Singkat." },
  { "en": "Apa Penyebab Transien Cepat?", "id": "Operasi Pemutusan Dan Penyambungan Peralatan." },
  { "en": "Apa Itu Pembumian (Grounding)?", "id": "Koneksi Listrik Suatu Rangkaian Ke Tanah." },
  { "en": "Apa Tujuan Utama Pembumian?", "id": "Keselamatan Manusia Dan Stabilitas Sistem." },
  { "en": "Apa Itu Tahanan Pentanahan?", "id": "Nilai Resistansi Antara Elektroda Dan Tanah." },
  { "en": "Berapa Nilai Tahanan Pentanahan Yang Baik?", "id": "Semakin Kecil Nilainya Semakin Baik." },
  { "en": "Apa Itu Elektroda Pentanahan?", "id": "Konduktor Yang Ditanam Dalam Tanah." },
  { "en": "Apa Saja Jenis Elektroda Pentanahan?", "id": "Batang, Pelat, Atau Pita." },
  { "en": "Apa Itu Tegangan Langkah?", "id": "Beda Potensial Antara Dua Kaki Seseorang." },
  { "en": "Apa Itu Tegangan Sentuh?", "id": "Beda Potensial Antara Tangan Dan Kaki." },
  { "en": "Apa Itu Ekuipotensial?", "id": "Area Dengan Potensial Listrik Yang Sama." },
  { "en": "Apa Fungsi Kawat Grid Di Gardu Induk?", "id": "Menciptakan Area Ekuipotensial Di Permukaan Tanah." },
  { "en": "Apa Itu Korosi Pada Menara Transmisi?", "id": "Kerusakan Logam Akibat Reaksi Kimia." },
  { "en": "Bagaimana Cara Mencegah Korosi Menara?", "id": "Dengan Pengecatan Atau Pelapisan Galvanis." },
  { "en": "Apa Itu Pelapisan Galvanis?", "id": "Pelapisan Baja Atau Besi Dengan Seng." },
  { "en": "Apa Itu Beban Seimbang?", "id": "Kondisi Arus Pada Setiap Fasa Sama Besar." },
  { "en": "Apa Itu Beban Tidak Seimbang?", "id": "Kondisi Arus Pada Setiap Fasa Tidak Sama." },
  { "en": "Apa Dampak Beban Tidak Seimbang?", "id": "Menimbulkan Arus Di Kawat Netral." },
  { "en": "Apa Itu Arus Urutan Nol?", "id": "Komponen Arus Yang Timbul Saat Beban Tak Seimbang." },
  { "en": "Apa Itu Arus Urutan Positif?", "id": "Komponen Arus Utama Penghasil Daya." },
  { "en": "Apa Itu Arus Urutan Negatif?", "id": "Komponen Arus Yang Melawan Putaran Generator." },
  { "en": "Apa Dampak Arus Urutan Negatif?", "id": "Menyebabkan Pemanasan Berlebih Pada Generator." },
  { "en": "Apa Itu Trafo Zig-Zag?", "id": "Transformator Untuk Mengatasi Masalah Pentanahan." },
  { "en": "Apa Itu Bank Kapasitor?", "id": "Kumpulan Kapasitor Untuk Memperbaiki Faktor Daya." },
  { "en": "Apa Itu Reaktor Seri?", "id": "Reaktor Untuk Membatasi Arus Hubung Singkat." },
  { "en": "Apa Itu Tingkat Dasar Insulasi (BIL)?", "id": "Kemampuan Isolasi Tahan Terhadap Tegangan Impuls." },
  { "en": "Apa Kepanjangan Dari Basic Insulation Level (BIL)?", "id": "Basic Insulation Level." },
  { "en": "Apa Itu Uji Tegangan Tembus?", "id": "Pengujian Kekuatan Isolasi Minyak Transformator." },
  { "en": "Apa Itu Koordinasi Isolasi?", "id": "Penyesuaian Kekuatan Isolasi Peralatan Listrik." },
  { "en": "Apa Tujuan Koordinasi Isolasi?", "id": "Melindungi Peralatan Mahal Dari Kerusakan." },
  { "en": "Apa Itu Gardu Induk Bergerak (Mobile Substation)?", "id": "Gardu Induk Yang Dapat Dipindahkan." },
  { "en": "Kapan Gardu Induk Bergerak Digunakan?", "id": "Saat Kondisi Darurat Atau Pemeliharaan." },
  { "en": "Apa Itu Sistem Interkoneksi Tol Listrik?", "id": "Program Pembangunan Transmisi Listrik Skala Besar." },
  { "en": "Apa Tujuan Tol Listrik?", "id": "Meningkatkan Keandalan Dan Efisiensi Energi Nasional." },
  { "en": "Sistem Interkoneksi Utama Di Indonesia?", "id": "Jawa-Bali, Sumatera, Kalimantan, Sulawesi." },
  { "en": "Apa Itu Single Line Diagram (SLD)?", "id": "Diagram Satu Garis Sistem Tenaga Listrik." },
  { "en": "Apa Fungsi Single Line Diagram (SLD)?", "id": "Menyederhanakan Penggambaran Sistem Tenaga Listrik." },
  { "en": "Apa Simbol Circuit Breaker Di SLD?", "id": "Kotak Persegi." },
  { "en": "Apa Simbol Transformator Di SLD?", "id": "Dua Lingkaran Yang Saling Bersinggungan." },
  { "en": "Apa Itu Operasi Real-Time?", "id": "Pemantauan Dan Pengendalian Sistem Secara Langsung." },
  { "en": "Apa Itu Simulator Sistem Tenaga?", "id": "Perangkat Lunak Untuk Simulasi Operasi Jaringan." },
  { "en": "Apa Manfaat Simulator Sistem Tenaga?", "id": "Untuk Studi, Perencanaan, Dan Pelatihan Operator." },
  { "en": "Apa Itu Arus Bocor (Leakage Current)?", "id": "Arus Kecil Yang Mengalir Melalui Isolator." },
  { "en": "Apa Yang Mempengaruhi Arus Bocor?", "id": "Polusi, Kelembaban, Dan Kondisi Isolator." },
  { "en": "Bagaimana Cara Membersihkan Isolator?", "id": "Dengan Penyemprotan Air Atau Pembersihan Manual." },
  { "en": "Apa Itu Live Line Maintenance?", "id": "Pemeliharaan Jaringan Dalam Keadaan Bertegangan." },
  { "en": "Apa Keuntungan Live Line Maintenance?", "id": "Tidak Perlu Memadamkan Listrik Ke Pelanggan." },
  { "en": "Apa Risiko Live Line Maintenance?", "id": "Risiko Keselamatan Kerja Yang Sangat Tinggi." },
  { "en": "Apa Itu Flexible AC Transmission Systems (FACTS)?", "id": "Sistem Transmisi AC Fleksibel Berbasis Elektronika." },
  { "en": "Apa Kepanjangan Dari Flexible AC Transmission Systems (FACTS)?", "id": "Flexible AC Transmission Systems." },
  { "en": "Apa Fungsi Perangkat FACTS?", "id": "Meningkatkan Stabilitas Dan Kapasitas Transmisi." },
  { "en": "Contoh Perangkat FACTS?", "id": "Static VAR Compensator (SVC), Thyristor Controlled Series Capacitor (TCSC)." },
  { "en": "Apa Itu Tegangan Impuls Petir?", "id": "Lonjakan Tegangan Sangat Cepat Akibat Petir." },
  { "en": "Apa Itu Tegangan Impuls Surja Hubung?", "id": "Lonjakan Tegangan Akibat Operasi Switching." },
  { "en": "Mana Yang Lebih Berbahaya, Impuls Petir Atau Surja Hubung?", "id": "Tegangan Impuls Petir." },
  { "en": "Apa Itu Pemantauan Cuaca Untuk Transmisi?", "id": "Memantau Potensi Cuaca Buruk Seperti Badai." },
  { "en": "Apa Itu Sistem Informasi Geografis (SIG)?", "id": "Sistem Untuk Memetakan Dan Menganalisis Aset." },
  { "en": "Apa Kepanjangan Dari Sistem Informasi Geografis (SIG)?", "id": "Sistem Informasi Geografis." },
  { "en": "Apa Manfaat Sistem Informasi Geografis (SIG) Untuk Transmisi?", "id": "Manajemen Aset, Perencanaan Jaringan, Penanganan Gangguan." },
  { "en": "Apa Itu Daya Aktif (P)?", "id": "Daya Sebenarnya Yang Digunakan Peralatan Listrik." },
  { "en": "Apa Satuan Daya Aktif?", "id": "Watt (W)." },
  { "en": "Apa Itu Daya Reaktif (Q)?", "id": "Daya Yang Diperlukan Untuk Pembentukan Medan Magnet." },
  { "en": "Apa Satuan Daya Reaktif?", "id": "Volt-Ampere Reactive (VAR)." },
  { "en": "Apa Itu Daya Semu (S)?", "id": "Daya Total Hasil Kombinasi Daya Aktif Dan Reaktif." },
  { "en": "Apa Satuan Daya Semu?", "id": "Volt-Ampere (VA)." },
  { "en": "Apa Itu Segitiga Daya?", "id": "Hubungan Geometris Antara Daya Aktif, Reaktif, Semu." },
  { "en": "Apa Yang Dimaksud Jaringan Tegang?", "id": "Jaringan Dengan Cadangan Daya Reaktif Cukup." },
  { "en": "Apa Yang Dimaksud Jaringan Lemah?", "id": "Jaringan Dengan Cadangan Daya Reaktif Kurang." },
  { "en": "Apa Itu Kolaps Tegangan (Voltage Collapse)?", "id": "Proses Penurunan Tegangan Drastis Hingga Blackout." },
  { "en": "Apa Penyebab Kolaps Tegangan?", "id": "Kekurangan Pasokan Daya Reaktif Dalam Sistem." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Panas Bumi (PLTP)?", "id": "Pembangkit Listrik Yang Menggunakan Energi Panas Bumi." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Sampah (PLTSa)?", "id": "Pembangkit Listrik Yang Menggunakan Sampah Kota." },
  { "en": "Apa Itu Independent Power Producer (IPP)?", "id": "Produsen Listrik Swasta Yang Menjual Ke PLN." },
  { "en": "Apa Kepanjangan Dari Independent Power Producer (IPP)?", "id": "Independent Power Producer." },
  { "en": "Apa Itu Power Purchase Agreement (PPA)?", "id": "Perjanjian Jual Beli Tenaga Listrik." },
  { "en": "Apa Kepanjangan Dari Power Purchase Agreement (PPA)?", "id": "Power Purchase Agreement." },
  { "en": "Apa Itu Biaya Pokok Penyediaan (BPP) Listrik?", "id": "Biaya Rata-Rata Produksi Satu Kilowatt-Jam Listrik." },
  { "en": "Apa Itu Penetrasi Energi Terbarukan?", "id": "Persentase Energi Terbarukan Dalam Bauran Energi." },
  { "en": "Apa Itu Bauran Energi (Energy Mix)?", "id": "Komposisi Berbagai Sumber Energi Primer." },
  { "en": "Apa Itu Menara Tipe Lattice?", "id": "Menara Transmisi Rangka Baja Konvensional." },
  { "en": "Apa Itu Menara Tipe Monopole?", "id": "Menara Transmisi Berbentuk Tiang Tunggal." },
  { "en": "Di Mana Menara Monopole Biasa Digunakan?", "id": "Di Area Perkotaan Karena Hemat Lahan." },
  { "en": "Apa Itu Menara Darurat (Emergency Tower)?", "id": "Menara Sementara Pengganti Menara Yang Roboh." },
  { "en": "Apa Karakteristik Menara Darurat?", "id": "Ringan, Mudah Dibongkar Pasang, Modular." },
  { "en": "Apa Itu Insulator Tipe Pin?", "id": "Isolator Yang Dipasang Di Atas Palang." },
  { "en": "Apa Itu Insulator Tipe Gantung (Suspension)?", "id": "Isolator Yang Digunakan Untuk Menggantung Konduktor." },
  { "en": "Apa Itu Insulator Tipe Batang Panjang (Long Rod)?", "id": "Isolator Berbentuk Batang Porselen Tunggal." },
  { "en": "Apa Itu Polimer Atau Komposit Insulator?", "id": "Isolator Dari Bahan Serat Kaca Polimer." },
  { "en": "Apa Keuntungan Insulator Polimer?", "id": "Ringan, Tahan Vandal, Dan Hidrofobik." },
  { "en": "Apa Sifat Hidrofobik Pada Insulator?", "id": "Sifat Anti Air Yang Mencegah Arus Bocor." },
  { "en": "Apa Itu Klem Konduktor (Conductor Clamp)?", "id": "Alat Untuk Memegang Konduktor Pada Rangkaian Insulator." },
  { "en": "Apa Itu Klem Suspensi (Suspension Clamp)?", "id": "Klem Untuk Menggantung Konduktor Pada Insulator." },
  { "en": "Apa Itu Klem Tarik (Tension Clamp)?", "id": "Klem Untuk Menahan Tarikan Konduktor." },
  { "en": "Apa Itu Menara Sudut (Angle Tower)?", "id": "Menara Tempat Saluran Transmisi Berbelok Arah." },
  { "en": "Apa Itu Menara Tarik (Tension Tower)?", "id": "Menara Penegang Pada Bagian Lurus Panjang." },
  { "en": "Apa Itu Menara Suspensi (Suspension Tower)?", "id": "Menara Penyangga Pada Bagian Lurus." },
  { "en": "Apa Itu Sambungan Tengah Rentang (Mid-Span Joint)?", "id": "Sambungan Konduktor Yang Dilakukan Di Tengah Gawang." },
  { "en": "Apa Itu Peralatan Penegang Konduktor (Tensioner)?", "id": "Mesin Untuk Menarik Konduktor Saat Pemasangan." },
  { "en": "Apa Itu Peralatan Penarik Konduktor (Puller)?", "id": "Mesin Untuk Menarik Tali Pancingan Konduktor." },
  { "en": "Apa Itu Load Shedding Atau Pelepasan Beban?", "id": "Pemadaman Terencana Untuk Menyelamatkan Sistem." },
  { "en": "Kapan Pelepasan Beban Dilakukan?", "id": "Saat Pembangkitan Tidak Cukup Memenuhi Beban." },
  { "en": "Apa Itu Under-Frequency Load Shedding (UFLS)?", "id": "Pelepasan Beban Otomatis Saat Frekuensi Turun." },
  { "en": "Apa Kepanjangan Dari Under-Frequency Load Shedding (UFLS)?", "id": "Under-Frequency Load Shedding." },
  { "en": "Apa Itu Prosedur Black Start?", "id": "Proses Pemulihan Sistem Listrik Dari Padam Total." },
  { "en": "Pembangkit Apa Yang Bisa Melakukan Black Start?", "id": "Pembangkit Yang Bisa Hidup Tanpa Listrik Eksternal." },
  { "en": "Contoh Pembangkit Untuk Black Start?", "id": "PLTA Atau PLTD." },
  { "en": "Apa Itu Pengujian Tegangan Tinggi?", "id": "Pengujian Peralatan Pada Tegangan Di Atas Normal." },
  { "en": "Apa Itu Laboratorium Tegangan Tinggi?", "id": "Fasilitas Khusus Untuk Pengujian Tegangan Tinggi." },
  { "en": "Apa Itu Generator Impuls?", "id": "Peralatan Untuk Membangkitkan Tegangan Impuls Petir." },
  { "en": "Apa Itu Trafo Uji?", "id": "Transformator Khusus Untuk Pengujian Tegangan Tinggi AC." },
  { "en": "Apa Itu Perawatan Dalam Keadaan Padam (Offline)?", "id": "Pemeliharaan Yang Dilakukan Saat Jaringan Dipadamkan." },
  { "en": "Apa Itu Izin Kerja?", "id": "Dokumen Persetujuan Formal Untuk Memulai Pekerjaan." },
  { "en": "Apa Itu Pengawas Manuver?", "id": "Petugas Yang Mengawasi Proses Buka Tutup Peralatan." },
  { "en": "Apa Itu Tagging?", "id": "Pemberian Tanda Bahwa Peralatan Sedang Dikerjakan." },
  { "en": "Apa Itu Lockout?", "id": "Penguncian Fisik Peralatan Agar Tidak Bisa Dioperasikan." },
  { "en": "Apa Itu Studi Hubung Singkat?", "id": "Analisis Untuk Menghitung Arus Gangguan Maksimum." },
  { "en": "Apa Kegunaan Studi Hubung Singkat?", "id": "Menentukan Kapasitas Pemutusan Circuit Breaker." },
  { "en": "Apa Itu Arus Asimetris?", "id": "Arus Hubung Singkat Dengan Komponen DC." },
  { "en": "Apa Itu Titik Bintang (Neutral Point)?", "id": "Titik Pertemuan Ujung Kumparan Sambungan Bintang." },
  { "en": "Apa Itu Pentanahan Langsung?", "id": "Titik Bintang Dihubungkan Langsung Ke Tanah." },
  { "en": "Apa Itu Pentanahan Melalui Tahanan?", "id": "Titik Bintang Dihubungkan Ke Tanah Via Resistor." },
  { "en": "Apa Tujuan Pentanahan Melalui Tahanan?", "id": "Membatasi Arus Gangguan Fasa Ke Tanah." },
  { "en": "Apa Itu Sistem Terapung (Ungrounded)?", "id": "Sistem Yang Titik Bintangnya Tidak Ditanahkan." },
  { "en": "Apa Itu Risiko Sistem Terapung?", "id": "Dapat Menimbulkan Tegangan Lebih Saat Gangguan." },
  { "en": "Apa Itu Peterson Coil?", "id": "Reaktor Untuk Mengkompensasi Arus Gangguan Tanah." },
  { "en": "Apa Itu Autorecloser?", "id": "Peralatan Yang Menutup Kembali PMT Secara Otomatis." },
  { "en": "Apa Fungsi Autorecloser?", "id": "Memulihkan Pasokan Listrik Akibat Gangguan Temporer." },
  { "en": "Kapan Autorecloser Akan Terkunci (Lockout)?", "id": "Setelah Beberapa Kali Gagal Menutup Kembali." },
  { "en": "Apa Itu Sekering (Fuse)?", "id": "Peralatan Proteksi Yang Melebur Saat Arus Berlebih." },
  { "en": "Di Mana Sekering Digunakan?", "id": "Umumnya Pada Jaringan Distribusi Tegangan Menengah." },
  { "en": "Apa Itu Recloser?", "id": "Pemutus Tenaga Dengan Kemampuan Autoreclosing." },
  { "en": "Apa Itu Sectionalizer?", "id": "Peralatan Pemisah Yang Bekerja Sama Dengan Recloser." },
  { "en": "Apa Itu Studi Stabilitas Transien?", "id": "Analisis Perilaku Sistem Segera Setelah Gangguan." },
  { "en": "Apa Itu Waktu Kritis Pemutusan Gangguan?", "id": "Waktu Maksimum Untuk Memutus Gangguan." },
  { "en": "Apa Akibat Jika Gangguan Terlambat Diputus?", "id": "Sistem Akan Kehilangan Sinkronisme Dan Kolaps." },
  { "en": "Apa Itu Inersia Generator?", "id": "Kemampuan Rotor Generator Mempertahankan Putarannya." },
  { "en": "Apa Hubungan Inersia Dengan Stabilitas?", "id": "Inersia Tinggi Cenderung Meningkatkan Stabilitas Sistem." },
  { "en": "Apa Itu Power System Stabilizer (PSS)?", "id": "Sistem Kontrol Untuk Meredam Osilasi Daya." },
  { "en": "Apa Kepanjangan Dari Power System Stabilizer (PSS)?", "id": "Power System Stabilizer." },
  { "en": "Di Mana Power System Stabilizer (PSS) Dipasang?", "id": "Pada Sistem Eksitasi Generator Sinkron." },
  { "en": "Apa Itu Sistem Eksitasi?", "id": "Sistem Yang Memasok Arus DC Ke Rotor Generator." },
  { "en": "Apa Fungsi Sistem Eksitasi?", "id": "Mengatur Tegangan Keluaran Dan Daya Reaktif Generator." },
  { "en": "Apa Itu Automatic Voltage Regulator (AVR)?", "id": "Peralatan Yang Mengatur Tegangan Generator Otomatis." },
  { "en": "Apa Kepanjangan Dari Automatic Voltage Regulator (AVR)?", "id": "Automatic Voltage Regulator." },
  { "en": "Apa Itu Data Historis Gangguan?", "id": "Catatan Gangguan Yang Pernah Terjadi." },
  { "en": "Apa Manfaat Data Historis Gangguan?", "id": "Untuk Analisis Dan Perbaikan Kinerja Sistem." },
  { "en": "Apa Itu Indeks Keandalan Sistem?", "id": "Ukuran Kuantitatif Kinerja Keandalan Sistem Listrik." },
  { "en": "Contoh Indeks Keandalan?", "id": "SAIDI (System Average Interruption Duration Index), SAIFI (System Average Interruption Frequency Index)." },
  { "en": "Apa Itu Asset Management Dalam Transmisi?", "id": "Pengelolaan Aset Fisik Jaringan Transmisi." },
  { "en": "Apa Tujuannya?", "id": "Optimalisasi Kinerja, Biaya, Dan Risiko Aset." },
  { "en": "Apa Itu Umur Teknis Peralatan?", "id": "Perkiraan Masa Pakai Suatu Peralatan." },
  { "en": "Apa Itu Penuaan Peralatan (Aging)?", "id": "Penurunan Kinerja Peralatan Seiring Waktu." },
  { "en": "Apa Itu Penggantian Peralatan (Reinvestment)?", "id": "Investasi Untuk Mengganti Peralatan Yang Tua." },
  { "en": "Apa Itu Right-Of-Way (ROW) Clearing?", "id": "Pembersihan Jalur Transmisi Dari Tanaman Tinggi." },
  { "en": "Mengapa Right-Of-Way (ROW) Clearing Penting?", "id": "Mencegah Pohon Menyentuh Dan Mengganggu Jaringan." },
  { "en": "Apa Itu Jarak Bebas Vertikal?", "id": "Jarak Terendah Konduktor Ke Tanah Atau Objek." },
  { "en": "Apa Itu Jarak Bebas Horizontal?", "id": "Jarak Samping Konduktor Ke Bangunan." },
  { "en": "Apa Itu Medan Listrik Di Bawah SUTET?", "id": "Area Dengan Pengaruh Kelistrikan Di Sekitar Konduktor." },
  { "en": "Apa Itu Medan Magnet Di Bawah SUTET?", "id": "Area Pengaruh Magnetik Akibat Aliran Arus." },
  { "en": "Apa Standar Batas Paparan Medan Elektromagnetik?", "id": "Ditetapkan Oleh Organisasi Kesehatan Dunia (WHO)." },
  { "en": "Apakah Medan Listrik Di Bawah SUTET Berbahaya?", "id": "Dianggap Aman Selama Di Bawah Batas Standar." },
  { "en": "Apa Itu Noise Terdengar (Audible Noise)?", "id": "Suara Berdengung Dari Saluran Transmisi." },
  { "en": "Kapan Audible Noise Lebih Terdengar?", "id": "Saat Kondisi Cuaca Lembab Atau Hujan." },
  { "en": "Apa Itu Interferensi Radio (Radio Interference)?", "id": "Gangguan Pada Siaran Radio AM Akibat Korona." },
  { "en": "Apa Itu Proteksi Overcurrent?", "id": "Proteksi Yang Bekerja Berdasarkan Kenaikan Arus." },
  { "en": "Apa Itu Overload (Beban Lebih)?", "id": "Kondisi Arus Melebihi Batas Normalnya." },
  { "en": "Apa Dampak Overload Yang Berkelanjutan?", "id": "Dapat Memperpendek Umur Atau Merusak Peralatan." },
  { "en": "Apa Itu Relai Arus Lebih (Overcurrent Relay)?", "id": "Relai Yang Mendeteksi Arus Melebihi Batas." },
  { "en": "Apa Itu Karakteristik Waktu Tunda (Time Delay)?", "id": "Waktu Tunda Relai Sebelum Memberi Perintah." },
  { "en": "Apa Itu Instantaneous Overcurrent Relay?", "id": "Relai Arus Lebih Tanpa Waktu Tunda." },
  { "en": "Apa Itu Time Delay Overcurrent Relay?", "id": "Relai Arus Lebih Dengan Waktu Tunda." },
  { "en": "Apa Itu Koordinasi Proteksi?", "id": "Pengaturan Waktu Kerja Relai Secara Berurutan." },
  { "en": "Apa Tujuan Koordinasi Proteksi?", "id": "Mengisolir Gangguan Hanya Pada Area Terkecil." },
  { "en": "Apa Itu Master Station Atau Pusat Kendali?", "id": "Pusat Pengendalian Dan Pemantauan Sistem SCADA." },
  { "en": "Apa Itu Remote Terminal Unit (RTU)?", "id": "Peralatan Di Gardu Induk Pengirim Data." },
  { "en": "Apa Kepanjangan Dari Remote Terminal Unit (RTU)?", "id": "Remote Terminal Unit." },
  { "en": "Apa Fungsi Remote Terminal Unit (RTU)?", "id": "Mengumpulkan Data Dan Menerima Perintah Kendali." },
  { "en": "Apa Itu Protokol Komunikasi?", "id": "Aturan Standar Untuk Pertukaran Data Elektronik." },
  { "en": "Contoh Protokol Komunikasi Di Gardu Induk?", "id": "IEC 61850, DNP3, Modbus." },
  { "en": "Apa Itu Human-Machine Interface (HMI)?", "id": "Tampilan Grafis Untuk Interaksi Operator." },
  { "en": "Apa Kepanjangan Dari Human-Machine Interface (HMI)?", "id": "Human-Machine Interface." },
  { "en": "Apa Itu Keamanan Siber (Cyber Security) Sistem Transmisi?", "id": "Perlindungan Sistem Kendali Dari Serangan Siber." },
  { "en": "Mengapa Keamanan Siber Penting?", "id": "Mencegah Pengambilalihan Ilegal Sistem Tenaga Listrik." },
  { "en": "Apa Itu Jaringan Sinkron?", "id": "Jaringan Listrik Di Mana Semua Generator Berputar Sinkron." },
  { "en": "Apa Syarat Sinkronisasi Generator?", "id": "Tegangan Sama, Frekuensi Sama, Urutan Fasa Sama." },
  { "en": "Apa Itu Sinkronoskop?", "id": "Alat Bantu Untuk Proses Sinkronisasi Generator." },
  { "en": "Apa Itu Penjadwalan Pembangkit (Unit Commitment)?", "id": "Proses Menentukan Pembangkit Mana Yang Beroperasi." },
  { "en": "Apa Itu Economic Dispatch?", "id": "Pembagian Beban Ke Pembangkit Secara Paling Ekonomis." },
  { "en": "Apa Itu Biaya Marginal?", "id": "Biaya Tambahan Untuk Menghasilkan Satu Megawatt-Jam." },
  { "en": "Pembangkit Apa Yang Punya Biaya Marginal Rendah?", "id": "PLTA Dan PLTP." },
  { "en": "Pembangkit Apa Yang Punya Biaya Marginal Tinggi?", "id": "PLTD Dan PLTG." },
  { "en": "Apa Itu Pembangkit Base Load?", "id": "Pembangkit Yang Beroperasi Terus Menerus." },
  { "en": "Contoh Pembangkit Base Load?", "id": "PLTU Batubara Dan PLTN (Jika Ada)." },
  { "en": "Apa Itu Pembangkit Peaker?", "id": "Pembangkit Yang Beroperasi Saat Beban Puncak." },
  { "en": "Contoh Pembangkit Peaker?", "id": "PLTG Atau PLTD." },
  { "en": "Apa Itu Cadangan Dingin (Cold Reserve)?", "id": "Kapasitas Pembangkit Yang Bisa Diaktifkan." },
  { "en": "Apa Itu Cadangan Panas (Hot Reserve)?", "id": "Kapasitas Pembangkit Yang Siap Disinkronkan." },
  { "en": "Apa Itu Peramalan Beban (Load Forecasting)?", "id": "Memprediksi Kebutuhan Listrik Di Masa Depan." },
  { "en": "Apa Jenis Peramalan Beban?", "id": "Jangka Pendek, Menengah, Dan Panjang." },
  { "en": "Apa Kegunaan Peramalan Jangka Pendek?", "id": "Untuk Operasi Harian Dan Penjadwalan Pembangkit." },
  { "en": "Apa Kegunaan Peramalan Jangka Panjang?", "id": "Untuk Perencanaan Pembangunan Pembangkit Dan Transmisi." },
  { "en": "Apa Itu Kurva Beban Harian?", "id": "Grafik Kebutuhan Listrik Selama 24 Jam." },
  { "en": "Kapan Biasanya Beban Puncak Terjadi?", "id": "Pada Malam Hari Sekitar Pukul 18-22." },
  { "en": "Apa Itu Lembah Beban (Off-Peak)?", "id": "Periode Dengan Kebutuhan Listrik Paling Rendah." },
  { "en": "Kapan Biasanya Lembah Beban Terjadi?", "id": "Pada Dini Hari Sekitar Pukul 02-04." },
  { "en": "Apa Itu Faktor Beban (Load Factor)?", "id": "Rasio Beban Rata-Rata Terhadap Beban Puncak." },
  { "en": "Apa Arti Faktor Beban Tinggi?", "id": "Penggunaan Listrik Relatif Konstan Dan Efisien." },
  { "en": "Apa Itu Manajemen Sisi Permintaan (DSM)?", "id": "Program Untuk Mempengaruhi Pola Konsumsi Listrik." },
  { "en": "Apa Kepanjangan Dari Demand Side Management (DSM)?", "id": "Demand Side Management." },
  { "en": "Apa Tujuan Demand Side Management (DSM)?", "id": "Mengurangi Beban Puncak Dan Meningkatkan Efisiensi." },
  { "en": "Apa Itu Tarif Listrik?", "id": "Harga Jual Tenaga Listrik Ke Konsumen." },
  { "en": "Siapa Yang Menetapkan Tarif Listrik?", "id": "Pemerintah Bersama Dengan Dewan Perwakilan Rakyat (DPR)." },
  { "en": "Apa Itu Subsidi Listrik?", "id": "Bantuan Biaya Listrik Dari Pemerintah." },
  { "en": "Siapa Yang Berhak Menerima Subsidi Listrik?", "id": "Pelanggan Golongan Tertentu Yang Tidak Mampu." },
  { "en": "Apa Itu Tarif Dinamis (Dynamic Pricing)?", "id": "Harga Listrik Yang Berubah-Ubah Sesuai Waktu." },
  { "en": "Apa Itu Tarif Waktu Penggunaan (TOU)?", "id": "Tarif Berbeda Untuk Waktu Beban Puncak Dan Lembah." },
  { "en": "Apa Kepanjangan Dari Time-Of-Use (TOU)?", "id": "Time-Of-Use." },
  { "en": "Apa Itu Meteran Listrik Prabayar?", "id": "Pelanggan Membeli Token Listrik Terlebih Dahulu." },
  { "en": "Apa Itu Meteran Listrik Pascabayar?", "id": "Pelanggan Membayar Tagihan Setelah Pemakaian." },
  { "en": "Apa Itu Advanced Metering Infrastructure (AMI)?", "id": "Infrastruktur Pengukuran Canggih Dengan Komunikasi Dua Arah." },
  { "en": "Apa Kepanjangan Dari Advanced Metering Infrastructure (AMI)?", "id": "Advanced Metering Infrastructure." },
  { "en": "Apa Keuntungan Advanced Metering Infrastructure (AMI)?", "id": "Pembacaan Otomatis Dan Deteksi Gangguan Cepat." },
  { "en": "Apa Itu Susut Jaringan (Losses)?", "id": "Energi Listrik Yang Hilang Dalam Penyaluran." },
  { "en": "Apa Saja Jenis Susut Jaringan?", "id": "Susut Teknis Dan Susut Non-Teknis." },
  { "en": "Apa Itu Susut Teknis?", "id": "Energi Yang Hilang Akibat Sifat Fisik Jaringan." },
  { "en": "Contoh Penyebab Susut Teknis?", "id": "Resistansi Konduktor (Efek Joule) Dan Korona." },
  { "en": "Apa Itu Susut Non-Teknis?", "id": "Energi Hilang Akibat Faktor Di Luar Teknis." },
  { "en": "Contoh Penyebab Susut Non-Teknis?", "id": "Pencurian Listrik Dan Kesalahan Pencatatan Meter." },
  { "en": "Bagaimana Cara Menekan Susut Teknis?", "id": "Memperbesar Konduktor Atau Menaikkan Tegangan Operasi." },
  { "en": "Bagaimana Cara Menekan Susut Non-Teknis?", "id": "Penertiban Pemakaian Tenaga Listrik (P2TL)." },
  { "en": "Apa Itu Pengukuran Energi?", "id": "Proses Mengukur Jumlah Energi Listrik Yang Digunakan." },
  { "en": "Apa Itu Kalibrasi Meter?", "id": "Proses Penyesuaian Ulang Akurasi Alat Ukur." },
  { "en": "Apa Itu Tera Ulang?", "id": "Pengujian Berkala Untuk Memastikan Akurasi Meteran." },
  { "en": "Siapa Yang Berwenang Melakukan Tera Ulang?", "id": "Unit Metrologi Legal Di Bawah Pemerintah." },
  { "en": "Apa Itu Kawat Fasa?", "id": "Konduktor Yang Membawa Arus Listrik Bertegangan." },
  { "en": "Apa Itu Kawat Netral?", "id": "Konduktor Balikan Untuk Arus Listrik." },
  { "en": "Apa Tegangan Pada Kawat Netral?", "id": "Idealnya Mendekati Nol Volt Terhadap Tanah." },
  { "en": "Apa Itu Sistem Catu Daya Tak Terinterupsi (UPS)?", "id": "Penyedia Listrik Cadangan Saat Sumber Utama Gagal." },
  { "en": "Apa Kepanjangan Dari Uninterruptible Power Supply (UPS)?", "id": "Uninterruptible Power Supply." },
  { "en": "Apa Komponen Utama Uninterruptible Power Supply (UPS)?", "id": "Baterai, Inverter, Dan Penyearah (Rectifier)." },
  { "en": "Apa Itu Inverter?", "id": "Perangkat Yang Mengubah Arus DC Menjadi AC." },
  { "en": "Apa Itu Penyearah (Rectifier)?", "id": "Perangkat Yang Mengubah Arus AC Menjadi DC." },
  { "en": "Apa Itu Baterai?", "id": "Perangkat Penyimpan Energi Listrik Dalam Bentuk Kimia." },
  { "en": "Apa Itu Gardu Distribusi?", "id": "Pusat Penurunan Tegangan Dari Jaringan Distribusi." },
  { "en": "Apa Itu Trafo Tiang?", "id": "Transformator Distribusi Yang Dipasang Di Tiang." },
  { "en": "Apa Itu Jaringan Tegangan Menengah (JTM)?", "id": "Jaringan Distribusi Dengan Tegangan 20 Kilovolt." },
  { "en": "Apa Itu Jaringan Tegangan Rendah (JTR)?", "id": "Jaringan Yang Menyalurkan Listrik Ke Rumah." },
  { "en": "Apa Itu Pondasi Bore Pile?", "id": "Pondasi Menara Dengan Pengeboran Dalam Tanah." },
  { "en": "Apa Itu Pondasi Pad Foundation?", "id": "Pondasi Tapak Beton Untuk Tanah Stabil." },
  { "en": "Apa Itu Tension Stringing?", "id": "Metode Penarikan Konduktor Tanpa Menyentuh Tanah." },
  { "en": "Apa Keuntungan Metode Tension Stringing?", "id": "Menjaga Konduktor Tetap Bersih Dan Mulus." },
  { "en": "Apa Itu Tali Pancingan (Pilot Wire)?", "id": "Tali Ringan Untuk Menarik Konduktor Berat." },
  { "en": "Apa Itu Anti-Climbing Device (ACD)?", "id": "Penghalang Agar Orang Tidak Memanjat Menara." },
  { "en": "Apa Itu Papan Peringatan Bahaya?", "id": "Tanda Peringatan Tegangan Tinggi Di Menara." },
  { "en": "Apa Itu Nomor Menara (Tower Numbering)?", "id": "Sistem Penomoran Untuk Identifikasi Setiap Menara." },
  { "en": "Apa Itu Koridor Transmisi?", "id": "Jalur Geografis Tempat Saluran Transmisi Dibangun." },
  { "en": "Apa Itu Studi Dampak Sistem (System Impact Study)?", "id": "Analisis Dampak Pembangkit Baru Ke Jaringan." },
  { "en": "Apa Itu Izin Laik Operasi (SLO)?", "id": "Sertifikat Kelayakan Operasi Instalasi Listrik." },
  { "en": "Siapa Yang Menerbitkan Izin Laik Operasi (SLO)?", "id": "Lembaga Inspeksi Teknik Yang Terakreditasi." },
  { "en": "Apa Itu Komisioning (Commissioning)?", "id": "Proses Pengujian Peralatan Baru Sebelum Beroperasi." },
  { "en": "Apa Tujuan Komisioning?", "id": "Memastikan Peralatan Berfungsi Sesuai Spesifikasi." },
  { "en": "Apa Itu Pengujian Tahanan Isolasi?", "id": "Mengukur Kualitas Tahanan Bahan Isolasi Listrik." },
  { "en": "Alat Apa Yang Digunakan Untuk Uji Tahanan Isolasi?", "id": "Insulation Tester Atau Megger." },
  { "en": "Apa Itu Pengujian Kontinuitas?", "id": "Memastikan Adanya Sambungan Yang Sempurna." },
  { "en": "Apa Itu Pengujian Rasio Transformator?", "id": "Memastikan Perbandingan Belitan Trafo Sudah Benar." },
  { "en": "Apa Itu Uji Polaritas Transformator?", "id": "Menentukan Arah Relatif Tegangan Sisi Primer Sekunder." },
  { "en": "Apa Itu Kelompok Vektor Transformator?", "id": "Hubungan Fasa Antara Tegangan Primer Dan Sekunder." },
  { "en": "Apa Itu Arus Magnetisasi (Inrush Current)?", "id": "Lonjakan Arus Saat Trafo Pertama Diberi Energi." },
  { "en": "Apa Dampak Arus Magnetisasi?", "id": "Dapat Menyebabkan Relai Proteksi Salah Bekerja." },
  { "en": "Apa Itu Harmonisa Ke-Tiga?", "id": "Harmonisa Yang Sering Muncul Pada Beban Non-Linier." },
  { "en": "Apa Itu Filter Harmonisa?", "id": "Rangkaian Untuk Meredam Atau Menghilangkan Harmonisa." },
  { "en": "Apa Itu Filter Pasif?", "id": "Filter Harmonisa Yang Terdiri Dari R-L-C." },
  { "en": "Apa Itu Filter Aktif?", "id": "Filter Harmonisa Berbasis Elektronika Daya." },
  { "en": "Apa Itu Kestabilan Frekuensi?", "id": "Kemampuan Sistem Mempertahankan Frekuensi Nominalnya." },
  { "en": "Apa Yang Terjadi Jika Frekuensi Turun?", "id": "Pembangkitan Lebih Kecil Dari Total Beban." },
  { "en": "Apa Yang Terjadi Jika Frekuensi Naik?", "id": "Pembangkitan Lebih Besar Dari Total Beban." },
  { "en": "Apa Itu Governor?", "id": "Peralatan Di Pembangkit Untuk Mengatur Putaran." },
  { "en": "Apa Fungsi Governor?", "id": "Mengatur Masukan Bahan Bakar Sesuai Beban." },
  { "en": "Apa Itu Respon Frekuensi Primer?", "id": "Respon Otomatis Governor Terhadap Perubahan Frekuensi." },
  { "en": "Apa Itu Respon Frekuensi Sekunder?", "id": "Pengaturan Ulang Manual Atau Otomatis." },
  { "en": "Apa Itu Automatic Generation Control (AGC)?", "id": "Sistem Pengendali Pembangkitan Otomatis." },
  { "en": "Apa Kepanjangan Dari Automatic Generation Control (AGC)?", "id": "Automatic Generation Control." },
  { "en": "Apa Fungsi Automatic Generation Control (AGC)?", "id": "Menjaga Frekuensi Sistem Dan Aliran Daya." },
  { "en": "Apa Itu Pulau Sistem (Islanding)?", "id": "Kondisi Sebagian Jaringan Terpisah Dari Grid." },
  { "en": "Apa Risiko Dari Islanding?", "id": "Ketidakstabilan Tegangan Dan Frekuensi." },
  { "en": "Apa Itu Proteksi Anti-Islanding?", "id": "Mendeteksi Dan Memisahkan Pembangkit Dari Grid." },
  { "en": "Apa Itu Studi Lokasi Gangguan (Fault Location)?", "id": "Menentukan Perkiraan Letak Titik Gangguan." },
  { "en": "Apa Manfaat Studi Lokasi Gangguan?", "id": "Mempercepat Waktu Perbaikan Oleh Tim Pemeliharaan." },
  { "en": "Apa Itu Event Data Recorder (EDR)?", "id": "Perekam Data Digital Saat Terjadi Gangguan." },
  { "en": "Data Apa Yang Direkam Event Data Recorder (EDR)?", "id": "Tegangan, Arus, Dan Status Relai." },
  { "en": "Apa Itu Phasor Measurement Unit (PMU)?", "id": "Alat Pengukur Sinkron Tegangan Dan Arus." },
  { "en": "Apa Kepanjangan Dari Phasor Measurement Unit (PMU)?", "id": "Phasor Measurement Unit." },
  { "en": "Apa Keunggulan Phasor Measurement Unit (PMU)?", "id": "Memberikan Gambaran Sistem Secara Real-Time." },
  { "en": "Apa Itu Wide Area Monitoring System (WAMS)?", "id": "Sistem Pemantauan Area Luas Menggunakan PMU." },
  { "en": "Apa Kepanjangan Dari Wide Area Monitoring System (WAMS)?", "id": "Wide Area Monitoring System." },
  { "en": "Apa Itu Batas Termal Konduktor?", "id": "Arus Maksimum Yang Boleh Melewati Konduktor." },
  { "en": "Apa Yang Terjadi Jika Batas Termal Terlampaui?", "id": "Konduktor Akan Memuai Dan Mengalami Andongan Berlebih." },
  { "en": "Apa Itu Dynamic Line Rating (DLR)?", "id": "Penentuan Batas Arus Konduktor Secara Dinamis." },
  { "en": "Apa Kepanjangan Dari Dynamic Line Rating (DLR)?", "id": "Dynamic Line Rating." },
  { "en": "Faktor Apa Yang Mempengaruhi Dynamic Line Rating (DLR)?", "id": "Suhu Udara, Kecepatan Angin, Sinar Matahari." },
  { "en": "Apa Itu Penyimpanan Energi Baterai (BESS)?", "id": "Sistem Penyimpanan Energi Menggunakan Baterai Skala Besar." },
  { "en": "Apa Kepanjangan Dari Battery Energy Storage System (BESS)?", "id": "Battery Energy Storage System." },
  { "en": "Apa Fungsi Battery Energy Storage System (BESS) Dalam Grid?", "id": "Menstabilkan Frekuensi Dan Menyimpan Energi Terbarukan." },
  { "en": "Apa Itu Penyeimbangan Beban (Load Balancing)?", "id": "Upaya Mendistribusikan Beban Secara Merata." },
  { "en": "Apa Itu Sertifikasi Kompetensi?", "id": "Pengakuan Keahlian Seseorang Di Bidang Ketenagalistrikan." },
  { "en": "Siapa Yang Membutuhkan Sertifikasi Kompetensi?", "id": "Semua Tenaga Teknik Dalam Sektor Ketenagalistrikan." },
  { "en": "Apa Itu Investigasi Gangguan?", "id": "Proses Analisis Mendalam Untuk Mencari Akar Masalah." },
  { "en": "Apa Itu Rekomendasi Teknis?", "id": "Saran Perbaikan Untuk Mencegah Gangguan Serupa." },
  { "en": "Apa Itu Kabel High Temperature Low Sag (HTLS)?", "id": "Konduktor Tahan Suhu Tinggi Dengan Andongan Rendah." },
  { "en": "Apa Keuntungan Konduktor High Temperature Low Sag (HTLS)?", "id": "Meningkatkan Kapasitas Penyaluran Daya Saluran Eksisting." },
  { "en": "Apa Itu Up-rating Saluran Transmisi?", "id": "Meningkatkan Kapasitas Saluran Transmisi Yang Ada." },
  { "en": "Apa Itu Re-conductoring?", "id": "Proses Penggantian Konduktor Lama Dengan Yang Baru." },
  { "en": "Apa Itu Tegangan Operasi?", "id": "Tegangan Aktual Pada Sistem Saat Beroperasi." },
  { "en": "Apa Itu Batas Tegangan Atas?", "id": "Nilai Tegangan Maksimum Yang Diizinkan." },
  { "en": "Apa Itu Batas Tegangan Bawah?", "id": "Nilai Tegangan Minimum Yang Diizinkan." },
  { "en": "Apa Akibat Tegangan Terlalu Tinggi?", "id": "Dapat Merusak Isolasi Peralatan Listrik." },
  { "en": "Apa Akibat Tegangan Terlalu Rendah?", "id": "Peralatan Berputar Bekerja Tidak Efisien." },
  { "en": "Apa Itu Tap Changer?", "id": "Mekanisme Untuk Mengubah Rasio Belitan Transformator." },
  { "en": "Apa Itu No-Load Tap Changer?", "id": "Tap Changer Yang Dioperasikan Saat Trafo Padam." },
  { "en": "Apa Itu Paralel Transformator?", "id": "Menghubungkan Dua Atau Lebih Trafo Bersamaan." },
  { "en": "Apa Syarat Paralel Transformator?", "id": "Tegangan Sama, Polaritas Sama, Kelompok Vektor Sama." },
  { "en": "Apa Itu Impedansi Persen Transformator?", "id": "Jatuh Tegangan Internal Trafo Pada Beban Penuh." },
  { "en": "Apa Pentingnya Impedansi Persen Saat Paralel?", "id": "Mempengaruhi Pembagian Beban Antar Transformator." },
  { "en": "Apa Itu Pemadam Kebakaran Di Gardu Induk?", "id": "Sistem Proteksi Kebakaran Untuk Peralatan." },
  { "en": "Jenis Pemadam Api Apa Untuk Trafo Minyak?", "id": "Semprotan Air Bertekanan Tinggi Atau Busa." },
  { "en": "Apa Itu Dinding Api (Firewall)?", "id": "Dinding Tahan Api Pemisah Antar Transformator." },
  { "en": "Apa Fungsi Dinding Api?", "id": "Mencegah Api Merambat Ke Peralatan Lain." },
  { "en": "Apa Itu Bak Penampung Minyak (Oil Pit)?", "id": "Bak Di Bawah Trafo Untuk Menampung Tumpahan Minyak." },
  { "en": "Apa Itu Patroli Jaringan?", "id": "Inspeksi Visual Rutin Di Sepanjang Jalur Transmisi." },
  { "en": "Apa Saja Yang Diperiksa Saat Patroli?", "id": "Kondisi Menara, Konduktor, Isolator, Dan ROW." },
  { "en": "Apa Itu Inspeksi Mendaki (Climbing Inspection)?", "id": "Pemeriksaan Jarak Dekat Dengan Memanjat Menara." },
  { "en": "Apa Itu Inspeksi Menggunakan Drone?", "id": "Pemeriksaan Jaringan Transmisi Menggunakan Pesawat Nirawak." },
  { "en": "Apa Keuntungan Inspeksi Drone?", "id": "Lebih Cepat, Aman, Dan Efisien." },
  { "en": "Apa Itu Pelumas Sendi Konduktor?", "id": "Cairan Khusus Untuk Melindungi Sambungan Konduktor." },
  { "en": "Apa Itu Pelat Tanda Bahaya Petir?", "id": "Tanda Peringatan Untuk Tidak Berlindung Dekat Menara." },
  { "en": "Apa Itu Sistem Informasi Aset (Asset Information System)?", "id": "Database Terpusat Untuk Semua Data Aset Jaringan." },
  { "en": "Apa Itu Risk-Based Maintenance?", "id": "Strategi Pemeliharaan Berdasarkan Tingkat Risiko Aset." },
  { "en": "Apa Itu Analisis Akar Masalah (Root Cause Analysis)?", "id": "Metodologi Untuk Menemukan Penyebab Utama Kegagalan." },
  { "en": "Apa Itu Perintah Kerja (Work Order)?", "id": "Dokumen Resmi Yang Menginstruksikan Pekerjaan Pemeliharaan." },
  { "en": "Apa Itu Laporan Pekerjaan?", "id": "Dokumen Yang Merangkum Pekerjaan Yang Telah Selesai." },
  { "en": "Apa Itu Manajemen Suku Cadang (Spare Part Management)?", "id": "Pengelolaan Ketersediaan Komponen Pengganti." },
  { "en": "Apa Itu Cadangan Strategis?", "id": "Suku Cadang Kritis Yang Wajib Tersedia." },
  { "en": "Contoh Cadangan Strategis?", "id": "Transformator, Bushing, Atau Circuit Breaker." },
  { "en": "Apa Itu Kode Jaringan (Grid Code)?", "id": "Aturan Teknis Pengoperasian Sistem Tenaga Listrik." },
  { "en": "Siapa Yang Wajib Mematuhi Kode Jaringan?", "id": "Semua Pengguna Jaringan Termasuk Pembangkit." },
  { "en": "Apa Isi Dari Kode Jaringan?", "id": "Persyaratan Koneksi, Operasi, Dan Data." },
  { "en": "Apa Itu Uji Tipe (Type Test)?", "id": "Pengujian Sampel Produk Untuk Verifikasi Desain." },
  { "en": "Apa Itu Uji Rutin (Routine Test)?", "id": "Pengujian Pada Setiap Unit Produksi." },
  { "en": "Apa Itu Uji Khusus (Special Test)?", "id": "Pengujian Tambahan Atas Permintaan Pelanggan." },
  { "en": "Apa Itu Standar Nasional Indonesia (SNI)?", "id": "Standar Yang Berlaku Secara Nasional." },
  { "en": "Apa Peran Standar Nasional Indonesia (SNI) Dalam Ketenagalistrikan?", "id": "Menjamin Mutu Dan Keamanan Peralatan Listrik." },
  { "en": "Apa Itu Standar International Electrotechnical Commission (IEC)?", "id": "Standar Internasional Untuk Bidang Elektroteknik." },
  { "en": "Apa Itu Institute Of Electrical And Electronics Engineers (IEEE)?", "id": "Organisasi Profesional Teknik Elektro Internasional." },
  { "en": "Apa Itu CIGRE?", "id": "Dewan Internasional Untuk Sistem Tenaga Listrik Besar." },
  { "en": "Apa Itu Studi Aliran Daya Optimal (OPF)?", "id": "Menemukan Pengaturan Sistem Paling Ekonomis." },
  { "en": "Apa Kepanjangan Dari Optimal Power Flow (OPF)?", "id": "Optimal Power Flow." },
  { "en": "Apa Itu Studi Kontingensi?", "id": "Analisis Keamanan Sistem Jika Satu Komponen Gagal." },
  { "en": "Apa Itu Kontingensi N-1?", "id": "Analisis Kehilangan Satu Komponen Sistem." },
  { "en": "Apa Arti Sistem Andal N-1?", "id": "Sistem Tetap Aman Jika Satu Komponen Gagal." },
  { "en": "Apa Itu Kaskade (Cascading Outage)?", "id": "Kegagalan Beruntun Yang Menyebabkan Blackout Luas." },
  { "en": "Apa Itu Sistem Pertahanan (Defense Scheme)?", "id": "Rencana Otomatis Untuk Mencegah Keruntuhan Sistem." },
  { "en": "Apa Itu Relai Arah (Directional Relay)?", "id": "Relai Yang Bekerja Untuk Arah Arus Tertentu." },
  { "en": "Kapan Relai Arah Digunakan?", "id": "Pada Jaringan Loop Atau Jaringan Paralel." },
  { "en": "Apa Itu Relai Impedansi?", "id": "Nama Lain Untuk Relai Jarak (Distance Relay)." },
  { "en": "Apa Itu Karakteristik Mho?", "id": "Bentuk Lingkaran Pada Diagram Impedansi Relai." },
  { "en": "Apa Itu Karakteristik Quadrilateral?", "id": "Bentuk Segi Empat Pada Diagram Impedansi Relai." },
  { "en": "Apa Itu Relai Tegangan Kurang (Undervoltage Relay)?", "id": "Relai Yang Bekerja Saat Tegangan Turun." },
  { "en": "Apa Itu Relai Tegangan Lebih (Overvoltage Relay)?", "id": "Relai Yang Bekerja Saat Tegangan Naik." },
  { "en": "Apa Itu Pengujian Titik Ke Titik (End-To-End Test)?", "id": "Pengujian Skema Proteksi Melibatkan Dua Lokasi." },
  { "en": "Apa Itu Intelligent Electronic Device (IED)?", "id": "Relai Proteksi Digital Berbasis Mikroprosesor." },
  { "en": "Apa Kepanjangan Dari Intelligent Electronic Device (IED)?", "id": "Intelligent Electronic Device." },
  { "en": "Apa Keuntungan Intelligent Electronic Device (IED)?", "id": "Lebih Fleksibel, Akurat, Dan Multifungsi." },
  { "en": "Apa Itu GOOSE Message Dalam IEC 61850?", "id": "Pesan Cepat Antar IED Untuk Proteksi." },
  { "en": "Apa Itu Sampah Konstruksi Menara?", "id": "Sisa Material Setelah Pembangunan Menara Selesai." },
  { "en": "Bagaimana Pengelolaan Limbah Minyak Trafo?", "id": "Dianggap Limbah B3 Dan Harus Dikelola Khusus." },
  { "en": "Apa Itu Polychlorinated Biphenyls (PCB) Dalam Minyak Trafo?", "id": "Senyawa Kimia Berbahaya Yang Dilarang." },
  { "en": "Apa Dampak Lingkungan Dari Pembangunan Transmisi?", "id": "Fragmentasi Habitat, Erosi, Dan Estetika." },
  { "en": "Apa Itu Penanda Jalur Udara (Aerial Marker)?", "id": "Bola Warna-Warni Di Konduktor Dekat Bandara." },
  { "en": "Apa Fungsi Penanda Jalur Udara?", "id": "Agar Saluran Terlihat Jelas Oleh Pesawat." },
  { "en": "Apa Itu Konduktor Tahan Korosi?", "id": "Konduktor Dengan Lapisan Pelindung Untuk Area Pantai." },
  { "en": "Apa Itu Bahan Insulator Hidrofobik?", "id": "Insulator Yang Permukaannya Menolak Air." },
  { "en": "Apa Itu Pelapisan Anti-Grafiti?", "id": "Cat Khusus Agar Menara Mudah Dibersihkan." },
  { "en": "Apa Itu Sistem Peringatan Dini Petir?", "id": "Memprediksi Datangnya Badai Petir Di Suatu Area." },
  { "en": "Apa Itu Kerapatan Sambaran Petir (Lightning Density)?", "id": "Jumlah Sambaran Petir Per Kilometer Persegi." },
  { "en": "Daerah Mana Di Indonesia Yang Rawan Petir?", "id": "Umumnya Di Wilayah Pegunungan Dan Dataran Tinggi." },
  { "en": "Apa Itu Sambaran Balik (Back Flashover)?", "id": "Loncatan Api Dari Menara Ke Konduktor." },
  { "en": "Apa Penyebab Sambaran Balik?", "id": "Tahanan Pentanahan Kaki Menara Terlalu Tinggi." },
  { "en": "Apa Itu Efek Perisai (Shielding Effect)?", "id": "Perlindungan Konduktor Fasa Oleh Kawat Tanah." },
  { "en": "Apa Itu Sudut Perisai (Shielding Angle)?", "id": "Sudut Antara Vertikal Dan Kawat Tanah." },
  { "en": "Semakin Kecil Sudut Perisai, Semakin?", "id": "Baik Perlindungan Terhadap Sambaran Langsung." },
  { "en": "Apa Itu Sistem Monitoring Online?", "id": "Pemantauan Kondisi Peralatan Secara Terus Menerus." },
  { "en": "Contoh Monitoring Online?", "id": "Monitoring Suhu Trafo, Partial Discharge, DGA." },
  { "en": "Apa Itu Partial Discharge (PD)?", "id": "Pelepasan Sebagian Muatan Listrik Pada Isolasi." },
  { "en": "Apa Indikasi Dari Partial Discharge?", "id": "Tanda Awal Kerusakan Pada Sistem Isolasi." },
  { "en": "Apa Itu Pengujian Faktor Disipasi (Tan Delta)?", "id": "Mengukur Kualitas Isolasi Bushing Atau Trafo." },
  { "en": "Apa Itu Analisis Respon Frekuensi Sapuan (SFRA)?", "id": "Mendeteksi Deformasi Belitan Trafo." },
  { "en": "Apa Kepanjangan Dari Sweep Frequency Response Analysis (SFRA)?", "id": "Sweep Frequency Response Analysis." },
  { "en": "Apa Itu Work From Height (Bekerja di Ketinggian)?", "id": "Setiap Pekerjaan Di Atas Ketinggian Dua Meter." },
  { "en": "Apa Itu Fall Arrest System?", "id": "Sistem Pelindung Jatuh Yang Menangkap Pekerja." },
  { "en": "Apa Itu Fall Restraint System?", "id": "Sistem Pelindung Jatuh Yang Mencegah Jatuh." },
  { "en": "Apa Itu Job Safety Analysis (JSA)?", "id": "Analisis Keselamatan Kerja Sebelum Pekerjaan Dimulai." },
  { "en": "Apa Kepanjangan Dari Job Safety Analysis (JSA)?", "id": "Job Safety Analysis." },
  { "en": "Apa Itu Toolbox Meeting?", "id": "Rapat Singkat Keselamatan Sebelum Mulai Bekerja." },
  { "en": "Apa Itu Kecelakaan Kerja?", "id": "Insiden Tak Terduga Yang Menyebabkan Cedera." },
  { "en": "Apa Itu Near Miss (Hampir Celaka)?", "id": "Insiden Yang Berpotensi Menyebabkan Cedera." },
  { "en": "Mengapa Near Miss Perlu Dilaporkan?", "id": "Untuk Mencegah Terjadinya Kecelakaan Sebenarnya." },
  { "en": "Apa Itu Audit Keselamatan Dan Kesehatan Kerja (K3)?", "id": "Pemeriksaan Sistematis Terhadap Implementasi K3." },
  { "en": "Apa Itu Rantai Insulator (Insulator String)?", "id": "Beberapa Piringan Insulator Yang Dirangkai Seri." },
  { "en": "Mengapa Tegangan Tidak Terbagi Rata Di Rantai Insulator?", "id": "Karena Adanya Pengaruh Kapasitansi Liar." },
  { "en": "Insulator Mana Yang Menerima Tegangan Tertinggi?", "id": "Insulator Yang Paling Dekat Dengan Konduktor." },
  { "en": "Apa Itu Efisiensi Rantai Insulator?", "id": "Rasio Tegangan Flashover Rantai Terhadap Jumlah Piringan." },
  { "en": "Apa Itu Cincin Grading (Grading Ring)?", "id": "Cincin Logam Untuk Meratakan Distribusi Tegangan." },
  { "en": "Apa Nama Lain Cincin Grading?", "id": "Cincin Korona (Corona Ring)." },
  { "en": "Apa Itu Tanduk Pelindung (Arcing Horn)?", "id": "Batang Logam Pelindung Insulator Dari Busur Api." },
  { "en": "Bagaimana Cara Kerja Tanduk Pelindung?", "id": "Busur Api Akan Meloncat Melalui Tanduk." },
  { "en": "Apa Itu Rating Pemutusan Arus PMT?", "id": "Arus Hubung Singkat Maksimum Yang Mampu Diputus." },
  { "en": "Apa Itu Rating Pembuatan Arus PMT?", "id": "Arus Puncak Maksimum Saat PMT Menutup." },
  { "en": "Apa Itu Siklus Operasi (Duty Cycle) PMT?", "id": "Urutan Operasi Buka-Tutup Yang Mampu Dilakukan." },
  { "en": "Contoh Siklus Operasi PMT?", "id": "Buka - 0.3 Detik - Tutup-Buka." },
  { "en": "Apa Itu Tegangan Pemulihan Transien (TRV)?", "id": "Tegangan Yang Muncul Setelah Arus Diputus." },
  { "en": "Apa Kepanjangan Dari Transient Recovery Voltage (TRV)?", "id": "Transient Recovery Voltage." },
  { "en": "Apa Dampak Transient Recovery Voltage (TRV)?", "id": "Dapat Menyebabkan Kegagalan Pemutusan Busur Api." },
  { "en": "Apa Itu Pemutusan Arus Titik Nol?", "id": "Prinsip Kerja Pemutus Tenaga Arus Bolak-Balik." },
  { "en": "Mengapa Sulit Memutuskan Arus DC?", "id": "Karena Tidak Memiliki Titik Nol Alami." },
  { "en": "Apa Itu Resistor Pra-Penyisipan (Pre-Insertion Resistor)?", "id": "Resistor Untuk Membatasi Arus Saat Penutupan." },
  { "en": "Apa Itu Kapasitor Grading Pada PMT?", "id": "Membantu Meratakan Tegangan Pada Unit Pemutus." },
  { "en": "Apa Itu Mekanisme Penggerak PMT?", "id": "Sistem Yang Menggerakkan Kontak PMT." },
  { "en": "Jenis Mekanisme Penggerak PMT?", "id": "Pegas (Spring), Pneumatik, Hidrolik." },
  { "en": "Apa Itu Latching?", "id": "Mekanisme Pengunci Kontak PMT Pada Posisi Tertentu." },
  { "en": "Apa Itu Kontak Utama PMT?", "id": "Kontak Yang Dialiri Arus Beban Normal." },
  { "en": "Apa Itu Kontak Busur (Arcing Contact)?", "id": "Kontak Tempat Terjadinya Busur Api Saat Pemutusan." },
  { "en": "Apa Itu Pelapisan Perak Pada Kontak?", "id": "Untuk Mengurangi Tahanan Kontak Dan Oksidasi." },
  { "en": "Apa Itu Waktu Buka PMT (Opening Time)?", "id": "Waktu Sejak Perintah Trip Hingga Kontak Terpisah." },
  { "en": "Apa Itu Waktu Tutup PMT (Closing Time)?", "id": "Waktu Sejak Perintah Tutup Hingga Kontak Bersentuhan." },
  { "en": "Apa Itu Waktu Pemadaman Busur Api?", "id": "Durasi Busur Api Sejak Kontak Terpisah." },
  { "en": "Apa Itu Total Waktu Putus (Total Break Time)?", "id": "Waktu Buka Ditambah Waktu Pemadaman Busur." },
  { "en": "Apa Itu Pemeliharaan Berbasis Kondisi (CBM)?", "id": "Pemeliharaan Berdasarkan Kondisi Aktual Peralatan." },
  { "en": "Apa Kepanjangan Dari Condition-Based Maintenance (CBM)?", "id": "Condition-Based Maintenance." },
  { "en": "Apa Perbedaan CBM Dan Pemeliharaan Prediktif?", "id": "CBM Reaktif, Prediktif Lebih Proaktif." },
  { "en": "Apa Itu Struktur Menara Jenis Delta?", "id": "Konfigurasi Konduktor Membentuk Segitiga." },
  { "en": "Apa Itu Struktur Menara Jenis Horizontal?", "id": "Konfigurasi Konduktor Dalam Satu Garis Horizontal." },
  { "en": "Apa Itu Struktur Menara Jenis Vertikal?", "id": "Konfigurasi Konduktor Dalam Satu Garis Vertikal." },
  { "en": "Keuntungan Konfigurasi Delta?", "id": "Lebih Seimbang Secara Elektromagnetik." },
  { "en": "Kekurangan Konfigurasi Vertikal?", "id": "Memerlukan Menara Yang Lebih Tinggi." },
  { "en": "Apa Itu Palang (Cross-Arm)?", "id": "Struktur Horizontal Pada Menara Untuk Menopang Insulator." },
  { "en": "Apa Itu Badan Menara (Tower Body)?", "id": "Bagian Utama Menara Antara Pondasi Dan Palang." },
  { "en": "Apa Itu Kaki Menara (Tower Leg)?", "id": "Bagian Paling Bawah Menara Yang Terhubung Pondasi." },
  { "en": "Apa Itu Stub?", "id": "Bagian Kaki Menara Yang Ditanam Dalam Pondasi." },
  { "en": "Apa Itu Baut Geser (Shear Bolt)?", "id": "Baut Yang Akan Putus Pada Beban Tertentu." },
  { "en": "Apa Itu Turnbuckle Atau Spanskrup?", "id": "Alat Untuk Menyetel Ketegangan Kawat Penopang." },
  { "en": "Apa Itu Kawat Guy (Guy Wire)?", "id": "Kawat Penopang Untuk Menstabilkan Menara." },
  { "en": "Apa Itu Menara Guyed?", "id": "Menara Yang Ditopang Oleh Guy Wire." },
  { "en": "Apa Itu Menara Self-Supporting?", "id": "Menara Yang Berdiri Tanpa Bantuan Guy Wire." },
  { "en": "Apa Itu Analisis Beban Angin?", "id": "Perhitungan Gaya Angin Terhadap Struktur Menara." },
  { "en": "Apa Itu Beban Es (Ice Loading)?", "id": "Beban Tambahan Akibat Akumulasi Es." },
  { "en": "Apakah Beban Es Relevan Di Indonesia?", "id": "Umumnya Tidak, Kecuali Di Puncak Gunung Tertentu." },
  { "en": "Apa Itu Galloping Konduktor?", "id": "Gerakan Vertikal Amplitudo Besar Pada Konduktor." },
  { "en": "Apa Penyebab Galloping?", "id": "Kombinasi Angin Dan Lapisan Es Tidak Simetris." },
  { "en": "Apa Itu Perangkat Anti-Galloping?", "id": "Peralatan Untuk Meredam Gerakan Galloping." },
  { "en": "Apa Itu Substation Information System (SIS)?", "id": "Sistem Informasi Terintegrasi Untuk Data Gardu Induk." },
  { "en": "Apa Itu Data Warehouse?", "id": "Pusat Penyimpanan Data Historis Untuk Analisis." },
  { "en": "Apa Itu Kecerdasan Buatan (AI) Dalam Transmisi?", "id": "Penggunaan AI Untuk Prediksi Dan Optimisasi." },
  { "en": "Apa Itu Pembelajaran Mesin (Machine Learning)?", "id": "Algoritma Komputer Yang Belajar Dari Data." },
  { "en": "Contoh Penerapan Machine Learning?", "id": "Prediksi Kegagalan Trafo, Peramalan Beban." },
  { "en": "Apa Itu Digital Twin?", "id": "Model Virtual Dari Aset Fisik Jaringan." },
  { "en": "Apa Manfaat Digital Twin?", "id": "Simulasi, Analisis, Dan Optimisasi Tanpa Risiko." },
  { "en": "Apa Itu Blok Rantai (Blockchain) Dalam Energi?", "id": "Untuk Transaksi Energi Peer-To-Peer Yang Aman." },
  { "en": "Apa Itu Pembangkit Listrik Virtual (VPP)?", "id": "Agregasi Sumber Daya Energi Terdistribusi." },
  { "en": "Apa Kepanjangan Dari Virtual Power Plant (VPP)?", "id": "Virtual Power Plant." },
  { "en": "Apa Itu Kendaraan Listrik Ke Jaringan (V2G)?", "id": "Mobil Listrik Sebagai Penyimpan Energi Grid." },
  { "en": "Apa Kepanjangan Dari Vehicle-To-Grid (V2G)?", "id": "Vehicle-To-Grid." },
  { "en": "Apa Itu Prosumer?", "id": "Konsumen Yang Sekaligus Memproduksi Listrik Sendiri." },
  { "en": "Contoh Prosumer?", "id": "Rumah Dengan Pembangkit Listrik Tenaga Surya Atap." },
  { "en": "Apa Itu Net-Metering?", "id": "Skema Ekspor-Impor Listrik Antara Prosumer Dan PLN." },
  { "en": "Apa Itu Pasar Listrik (Electricity Market)?", "id": "Mekanisme Jual Beli Tenaga Listrik." },
  { "en": "Apa Itu Deregulasi Sektor Ketenagalistrikan?", "id": "Pembukaan Sektor Listrik Terhadap Kompetisi." },
  { "en": "Apa Itu Unbundling?", "id": "Pemisahan Fungsi Pembangkitan, Transmisi, Distribusi." },
  { "en": "Apa Itu Operator Sistem Transmisi (TSO)?", "id": "Entitas Independen Yang Mengoperasikan Jaringan Transmisi." },
  { "en": "Apa Kepanjangan Dari Transmission System Operator (TSO)?", "id": "Transmission System Operator." },
  { "en": "Apa Itu Wheeling Charge?", "id": "Biaya Sewa Jaringan Transmisi Untuk Penyaluran." },
  { "en": "Apa Itu Pasar Kapasitas?", "id": "Pasar Untuk Menjamin Ketersediaan Kapasitas Pembangkitan." },
  { "en": "Apa Itu Layanan Tambahan (Ancillary Services)?", "id": "Layanan Penunjang Untuk Keandalan Sistem." },
  { "en": "Contoh Layanan Tambahan?", "id": "Pengaturan Frekuensi Dan Dukungan Daya Reaktif." },
  { "en": "Apa Itu Pasar Harian (Day-Ahead Market)?", "id": "Transaksi Listrik Untuk Pengiriman Hari Berikutnya." },
  { "en": "Apa Itu Pasar Real-Time?", "id": "Transaksi Listrik Untuk Penyeimbangan Sesaat." },
  { "en": "Apa Itu Harga Listrik Grosir?", "id": "Harga Listrik Antar Produsen Dan Pemasok." },
  { "en": "Apa Itu Harga Listrik Eceran?", "id": "Harga Listrik Yang Dibayar Oleh Konsumen Akhir." },
  { "en": "Apa Itu Circuit Switcher?", "id": "Saklar Hibrida Antara Pemisah Dan Pemutus." },
  { "en": "Apa Itu Interrupter?", "id": "Bagian Pemutus Tenaga Tempat Pemadaman Busur Api." },
  { "en": "Apa Itu Gas Circuit Breaker (GCB)?", "id": "Pemutus Tenaga Yang Menggunakan Gas SF6." },
  { "en": "Apa Itu Oil Circuit Breaker (OCB)?", "id": "Pemutus Tenaga Yang Menggunakan Minyak." },
  { "en": "Apa Itu Vacuum Circuit Breaker (VCB)?", "id": "Pemutus Tenaga Dengan Ruang Hampa Udara." },
  { "en": "Apa Itu Air Blast Circuit Breaker (ABCB)?", "id": "Pemutus Tenaga Dengan Hembusan Udara Bertekanan." },
  { "en": "Kelebihan Vacuum Circuit Breaker (VCB)?", "id": "Bebas Perawatan Dan Ramah Lingkungan." },
  { "en": "Kekurangan Oil Circuit Breaker (OCB)?", "id": "Mudah Terbakar Dan Memerlukan Banyak Perawatan." },
  { "en": "Apa Itu Potensi Gas Rumah Kaca SF6?", "id": "Sangat Tinggi, Ribuan Kali Dari Karbon Dioksida." },
  { "en": "Apa Alternatif Gas SF6?", "id": "Campuran Gas Baru Yang Lebih Ramah Lingkungan." },
  { "en": "Apa Itu Kawat Penghalang Burung?", "id": "Kawat Untuk Mencegah Burung Bertengger." },
  { "en": "Mengapa Burung Bisa Menyebabkan Gangguan?", "id": "Kotorannya Dapat Mengurangi Kinerja Isolator." },
  { "en": "Apa Itu Jalur Inspeksi (Access Road)?", "id": "Jalan Akses Menuju Lokasi Menara Transmisi." },
  { "en": "Apa Itu Helipad?", "id": "Landasan Helikopter Untuk Konstruksi Di Area Sulit." },
  { "en": "Apa Itu Konstruksi Metode Stringing Helikopter?", "id": "Penarikan Konduktor Menggunakan Bantuan Helikopter." },
  { "en": "Apa Itu Konduktor Fasa?", "id": "Konduktor Yang Membawa Daya Listrik." },
  { "en": "Apa Itu Relai Frekuensi?", "id": "Relai Yang Bekerja Berdasarkan Perubahan Frekuensi." },
  { "en": "Apa Itu Pengaman Lebur (Fuse Cutout)?", "id": "Kombinasi Sekering Dan Saklar Pada Jaringan Distribusi." },
  { "en": "Apa Itu Cadangan Tembus (Margin Of Safety)?", "id": "Faktor Keamanan Ekstra Dalam Desain Menara." },
  { "en": "Apa Itu Kaskade Desain Menara?", "id": "Desain Untuk Mencegah Keruntuhan Beruntun." },
  { "en": "Apa Itu Menara Anti-Kaskade (Stop Tower)?", "id": "Menara Dengan Kekuatan Ekstra Untuk Menahan Runtuhan." },
  { "en": "Apa Itu Analisis Elemen Hingga (FEA)?", "id": "Metode Komputasi Untuk Analisis Struktur Menara." },
  { "en": "Apa Kepanjangan Dari Finite Element Analysis (FEA)?", "id": "Finite Element Analysis." },
  { "en": "Apa Itu Uji Beban Menara (Tower Load Test)?", "id": "Pengujian Fisik Menara Dengan Beban Aktual." },
  { "en": "Apa Itu Lengan Insulator (Insulator Arm)?", "id": "Struktur Yang Langsung Memegang Rangkaian Insulator." },
  { "en": "Apa Itu Titik Sambungan (Connection Point)?", "id": "Lokasi Di Mana Jaringan PLN Bertemu Jaringan Lain." },
  { "en": "Apa Itu Point Of Common Coupling (PCC)?", "id": "Titik Sambungan Bersama Antara PLN Dan Pelanggan." },
  { "en": "Apa Itu Batasan Emisi Harmonisa?", "id": "Batas Maksimum Distorsi Harmonisa Yang Diizinkan." },
  { "en": "Apa Itu Studi Kestabilan Sistem Skala Kecil?", "id": "Analisis Osilasi Lokal Di Sekitar Generator." },
  { "en": "Apa Itu Redaman Osilasi (Damping)?", "id": "Kemampuan Sistem Untuk Meredam Ayunan Daya." },
  { "en": "Apa Itu Osilasi Antar Area (Inter-Area Oscillation)?", "id": "Ayunan Daya Antara Dua Kelompok Generator." },
  { "en": "Apa Itu Faktor Partisipasi?", "id": "Ukuran Keterlibatan Generator Dalam Suatu Osilasi." },
  { "en": "Apa Itu Modal Analysis?", "id": "Analisis Untuk Mengidentifikasi Mode Osilasi Sistem." },
  { "en": "Apa Itu Resonansi Sub-Sinkron (SSR)?", "id": "Interaksi Resonansi Antara Jaringan Dan Generator." },
  { "en": "Apa Kepanjangan Dari Subsynchronous Resonance (SSR)?", "id": "Subsynchronous Resonance." },
  { "en": "Apa Bahaya Subsynchronous Resonance (SSR)?", "id": "Dapat Merusak Poros Turbin Generator." },
  { "en": "Apa Itu Kompensasi Seri?", "id": "Pemasangan Kapasitor Seri Pada Saluran Transmisi." },
  { "en": "Apa Tujuan Kompensasi Seri?", "id": "Mengurangi Reaktansi Dan Meningkatkan Kapasitas." },
  { "en": "Apa Itu Kompensasi Shunt?", "id": "Pemasangan Reaktor Atau Kapasitor Paralel." },
  { "en": "Apa Tujuan Kompensasi Shunt?", "id": "Mengatur Tegangan Dan Mengkompensasi Daya Reaktif." },
  { "en": "Apa Itu Static VAR Compensator (SVC)?", "id": "Perangkat Kompensasi Shunt Yang Dapat Diatur Cepat." },
  { "en": "Apa Itu Static Synchronous Compensator (STATCOM)?", "id": "SVC Berbasis Inverter Yang Lebih Canggih." },
  { "en": "Apa Keuntungan STATCOM Dibanding SVC?", "id": "Respon Lebih Cepat Dan Kinerja Lebih Baik." },
  { "en": "Apa Itu Unified Power Flow Controller (UPFC)?", "id": "Perangkat FACTS Paling Lengkap Dan Fleksibel." },
  { "en": "Apa Itu Simulasi Real-Time Digital Simulator (RTDS)?", "id": "Simulasi Sistem Tenaga Secara Real-Time." },
  { "en": "Apa Kegunaan Real-Time Digital Simulator (RTDS)?", "id": "Pengujian Perangkat Keras Proteksi Dan Kendali." },
  { "en": "Apa Itu Hardware-In-The-Loop (HIL) Testing?", "id": "Pengujian Perangkat Keras Dengan Lingkungan Simulasi." },
  { "en": "Apa Itu Peta Jalan (Roadmap) Teknologi?", "id": "Rencana Pengembangan Dan Adopsi Teknologi Baru." },
  { "en": "Apa Itu Biaya Sambungan (Connection Fee)?", "id": "Biaya Untuk Menyambung Pelanggan Baru Ke Jaringan." },
  { "en": "Apa Itu Manajemen Proyek Konstruksi Transmisi?", "id": "Proses Perencanaan, Pelaksanaan, Dan Pengendalian Proyek." },
  { "en": "Apa Itu Jadwal Proyek (Project Schedule)?", "id": "Garis Waktu Yang Merinci Semua Aktivitas Proyek." },
  { "en": "Apa Itu Jalur Kritis (Critical Path)?", "id": "Rangkaian Tugas Yang Menentukan Durasi Total Proyek." },
  { "en": "Apa Itu Manajemen Risiko Proyek?", "id": "Identifikasi, Analisis, Dan Mitigasi Risiko Proyek." },
  { "en": "Apa Itu Anggaran Proyek (Project Budget)?", "id": "Estimasi Total Biaya Yang Diperlukan Proyek." },
  { "en": "Apa Itu Pengendalian Mutu (Quality Control)?", "id": "Memastikan Hasil Proyek Memenuhi Standar Kualitas." },
  { "en": "Apa Itu Kontraktor Engineering, Procurement, and Construction (EPC)?", "id": "Kontraktor Yang Menangani Seluruh Aspek Proyek." },
  { "en": "Apa Itu Proses Tender Atau Lelang?", "id": "Proses Pemilihan Kontraktor Untuk Mengerjakan Proyek." },
  { "en": "Apa Itu Dokumen Tender?", "id": "Kumpulan Dokumen Yang Menjelaskan Ruang Lingkup Proyek." },
  { "en": "Apa Itu Penawaran (Bid)?", "id": "Proposal Harga Yang Diajukan Oleh Kontraktor." },
  { "en": "Apa Itu Pemenang Tender?", "id": "Kontraktor Yang Memberikan Penawaran Terbaik." },
  { "en": "Apa Itu Kontrak Proyek?", "id": "Perjanjian Hukum Antara Pemilik Proyek Dan Kontraktor." },
  { "en": "Apa Itu Serah Terima Proyek (Handover)?", "id": "Penyerahan Proyek Yang Selesai Kepada Pemilik." },
  { "en": "Apa Itu Masa Pemeliharaan (Warranty Period)?", "id": "Periode Jaminan Perbaikan Kerusakan Oleh Kontraktor." },
  { "en": "Apa Itu Sosialisasi Proyek?", "id": "Komunikasi Dengan Masyarakat Terdampak Proyek." },
  { "en": "Apa Tujuan Sosialisasi Proyek?", "id": "Mendapatkan Dukungan Dan Meminimalkan Konflik Sosial." },
  { "en": "Apa Itu Penanganan Keluhan Masyarakat?", "id": "Mekanisme Untuk Menerima Dan Merespon Keluhan." },
  { "en": "Apa Itu Tanggung Jawab Sosial Perusahaan (CSR)?", "id": "Kontribusi Perusahaan Terhadap Pembangunan Masyarakat Sekitar." },
  { "en": "Apa Kepanjangan Dari Corporate Social Responsibility (CSR)?", "id": "Corporate Social Responsibility." },
  { "en": "Contoh Program Corporate Social Responsibility (CSR) Proyek Transmisi?", "id": "Bantuan Pendidikan, Perbaikan Jalan, Pemberdayaan Ekonomi." },
  { "en": "Apa Itu Survei Topografi?", "id": "Pemetaan Kontur Dan Kondisi Permukaan Tanah." },
  { "en": "Apa Itu Penyelidikan Tanah (Soil Investigation)?", "id": "Analisis Untuk Mengetahui Karakteristik Tanah." },
  { "en": "Apa Tujuan Penyelidikan Tanah?", "id": "Menentukan Jenis Pondasi Menara Yang Sesuai." },
  { "en": "Apa Itu Uji Sondir?", "id": "Pengujian Daya Dukung Tanah Di Lapangan." },
  { "en": "Apa Itu Pengeboran Inti (Core Drilling)?", "id": "Pengambilan Sampel Tanah Dan Batuan." },
  { "en": "Apa Itu Laboratorium Mekanika Tanah?", "id": "Tempat Menganalisis Sifat Fisik Sampel Tanah." },
  { "en": "Apa Itu Daya Dukung Tanah?", "id": "Kemampuan Tanah Menahan Beban Di Atasnya." },
  { "en": "Apa Itu Penurunan (Settlement) Pondasi?", "id": "Pergerakan Turun Pondasi Akibat Beban." },
  { "en": "Apa Itu Perbaikan Tanah (Soil Improvement)?", "id": "Teknik Untuk Meningkatkan Daya Dukung Tanah." },
  { "en": "Apa Itu Tegangan Tali (Stringing Tension)?", "id": "Tegangan Mekanis Pada Konduktor Saat Ditarik." },
  { "en": "Apa Itu Papan Sag (Sagging Board)?", "id": "Alat Bantu Visual Untuk Menentukan Andongan." },
  { "en": "Apa Itu Dinamometer?", "id": "Alat Untuk Mengukur Tegangan Tarik Konduktor." },
  { "en": "Apa Itu Come-Along Clamp?", "id": "Klem Sementara Untuk Memegang Konduktor." },
  { "en": "Apa Itu Stocking Atau Kaus Konduktor?", "id": "Alat Bantu Untuk Menarik Konduktor." },
  { "en": "Apa Itu Blok Katrol (Pulley Block)?", "id": "Roda Untuk Membantu Menggerakkan Konduktor." },
  { "en": "Apa Itu Sambungan Kompresi (Compression Joint)?", "id": "Metode Penyambungan Konduktor Dengan Ditekan." },
  { "en": "Apa Itu Alat Press Hidrolik?", "id": "Alat Untuk Melakukan Sambungan Kompresi." },
  { "en": "Apa Itu Repair Sleeve?", "id": "Selongsong Untuk Memperbaiki Konduktor Yang Rusak." },
  { "en": "Apa Itu Laporan Harian Proyek?", "id": "Catatan Kemajuan, Cuaca, Dan Sumber Daya Harian." },
  { "en": "Apa Itu Rapat Kemajuan Proyek?", "id": "Pertemuan Berkala Untuk Membahas Status Proyek." },
  { "en": "Apa Itu Perubahan Lingkup (Scope Creep)?", "id": "Penambahan Fitur Atau Pekerjaan Di Luar Rencana." },
  { "en": "Apa Itu Perintah Perubahan (Change Order)?", "id": "Dokumen Resmi Untuk Mengubah Lingkup Proyek." },
  { "en": "Apa Itu Desain Teknik Rinci (DED)?", "id": "Gambar Dan Spesifikasi Teknis Rinci." },
  { "en": "Apa Kepanjangan Dari Detailed Engineering Design (DED)?", "id": "Detailed Engineering Design." },
  { "en": "Apa Itu As-Built Drawing?", "id": "Gambar Akhir Yang Sesuai Dengan Kondisi Terpasang." },
  { "en": "Apa Itu Daftar Material (Bill Of Materials)?", "id": "Daftar Semua Material Yang Dibutuhkan Proyek." },
  { "en": "Apa Itu Logistik Proyek?", "id": "Manajemen Pengadaan, Penyimpanan, Dan Pengiriman Material." },
  { "en": "Apa Itu Gudang Lapangan (Site Warehouse)?", "id": "Tempat Penyimpanan Material Di Lokasi Proyek." },
  { "en": "Apa Itu Inspeksi Material Datang?", "id": "Pemeriksaan Kualitas Material Saat Tiba Di Lokasi." },
  { "en": "Apa Itu Material Sisa Proyek?", "id": "Sisa Material Yang Tidak Terpakai." },
  { "en": "Apa Itu Demobilisasi?", "id": "Proses Pembongkaran Fasilitas Proyek Setelah Selesai." },
  { "en": "Apa Itu Pemulihan Lokasi (Site Restoration)?", "id": "Mengembalikan Kondisi Lokasi Proyek Seperti Semula." },
  { "en": "Apa Itu Jaminan Pelaksanaan (Performance Bond)?", "id": "Jaminan Finansial Bahwa Kontraktor Akan Bekerja." },
  { "en": "Apa Itu Jaminan Uang Muka (Advance Payment Bond)?", "id": "Jaminan Atas Uang Muka Yang Diterima Kontraktor." },
  { "en": "Apa Itu Asuransi Proyek (Construction All Risk)?", "id": "Asuransi Yang Melindungi Proyek Dari Berbagai Risiko." },
  { "en": "Apa Itu Personil Inti Proyek?", "id": "Tim Utama Yang Bertanggung Jawab Atas Proyek." },
  { "en": "Siapa Itu Manajer Proyek?", "id": "Pemimpin Keseluruhan Yang Bertanggung Jawab Proyek." },
  { "en": "Siapa Itu Site Manager?", "id": "Manajer Yang Bertanggung Jawab Atas Aktivitas Lapangan." },
  { "en": "Siapa Itu Pengawas K3 (Safety Supervisor)?", "id": "Orang Yang Mengawasi Aspek Keselamatan Proyek." },
  { "en": "Apa Itu Pelatihan K3?", "id": "Pelatihan Keselamatan Untuk Semua Pekerja Proyek." },
  { "en": "Apa Itu Rambu-Rambu K3?", "id": "Tanda Visual Untuk Peringatan Dan Informasi Keselamatan." },
  { "en": "Apa Itu Izin Masuk Ruang Terbatas?", "id": "Prosedur Keselamatan Untuk Bekerja Di Ruang Sempit." },
  { "en": "Apa Itu Isolasi Energi (Energy Isolation)?", "id": "Memastikan Semua Sumber Energi Berbahaya Dimatikan." },
  { "en": "Apa Itu Uji Kandungan Oksigen?", "id": "Pengujian Sebelum Memasuki Ruang Terbatas." },
  { "en": "Apa Itu Tim Tanggap Darurat?", "id": "Tim Yang Disiapkan Untuk Menangani Keadaan Darurat." },
  { "en": "Apa Itu Latihan Evakuasi?", "id": "Simulasi Proses Mengosongkan Area Saat Darurat." },
  { "en": "Apa Itu Kotak P3K (Pertolongan Pertama Pada Kecelakaan)?", "id": "Peralatan Medis Dasar Untuk Penanganan Awal." },
  { "en": "Apa Itu Jalur Evakuasi?", "id": "Rute Aman Yang Ditandai Untuk Keluar." },
  { "en": "Apa Itu Titik Kumpul (Assembly Point)?", "id": "Lokasi Aman Untuk Berkumpul Setelah Evakuasi." },
  { "en": "Apa Itu Sistem Komunikasi Darurat?", "id": "Radio Atau Alat Komunikasi Khusus Darurat." },
  { "en": "Apa Itu Indeks Kinerja Utama (KPI)?", "id": "Ukuran Kuantitatif Untuk Menilai Kinerja Proyek." },
  { "en": "Apa Kepanjangan Dari Key Performance Indicator (KPI)?", "id": "Key Performance Indicator." },
  { "en": "Contoh Key Performance Indicator (KPI) Proyek?", "id": "Tepat Waktu, Sesuai Anggaran, Zero Accident." },
  { "en": "Apa Itu Pelajaran Yang Diambil (Lessons Learned)?", "id": "Dokumentasi Pengalaman Proyek Untuk Perbaikan." },
  { "en": "Apa Itu Perangkat Lunak Manajemen Proyek?", "id": "Aplikasi Untuk Membantu Merencanakan Dan Melacak Proyek." },
  { "en": "Contoh Perangkat Lunak Manajemen Proyek?", "id": "Microsoft Project, Primavera." },
  { "en": "Apa Itu Diagram Gantt?", "id": "Bagan Batang Yang Menggambarkan Jadwal Proyek." },
  { "en": "Apa Itu Struktur Rincian Kerja (WBS)?", "id": "Pemecahan Proyek Menjadi Bagian-Bagian Kecil." },
  { "en": "Apa Kepanjangan Dari Work Breakdown Structure (WBS)?", "id": "Work Breakdown Structure." },
  { "en": "Apa Itu Nilai Hasil (Earned Value Management)?", "id": "Metode Untuk Mengukur Kinerja Proyek." },
  { "en": "Apa Itu Varian Biaya (Cost Variance)?", "id": "Perbedaan Antara Anggaran Dan Biaya Aktual." },
  { "en": "Apa Itu Varian Jadwal (Schedule Variance)?", "id": "Perbedaan Antara Rencana Dan Kemajuan Aktual." },
  { "en": "Apa Itu Survei Udara (Aerial Survey)?", "id": "Pemetaan Menggunakan Pesawat Atau Drone." },
  { "en": "Apa Itu Teknologi LiDAR?", "id": "Pemetaan Laser Untuk Membuat Model 3D." },
  { "en": "Apa Kepanjangan Dari Light Detection And Ranging (LiDAR)?", "id": "Light Detection And Ranging." },
  { "en": "Apa Manfaat LiDAR Untuk Desain Transmisi?", "id": "Pemodelan Jalur Yang Sangat Akurat." },
  { "en": "Apa Itu Perangkat Lunak Desain Saluran (Line Design Software)?", "id": "Software Khusus Untuk Merancang Saluran Transmisi." },
  { "en": "Contoh Perangkat Lunak Desain Saluran?", "id": "PLS-CADD." },
  { "en": "Apa Itu Optimisasi Penempatan Menara?", "id": "Menemukan Lokasi Menara Paling Efisien." },
  { "en": "Apa Itu Profil Tanah (Ground Profile)?", "id": "Penampang Vertikal Permukaan Tanah Sepanjang Jalur." },
  { "en": "Apa Itu Kurva Sag-Tension?", "id": "Grafik Hubungan Antara Andongan Dan Tegangan." },
  { "en": "Apa Itu Kondisi Beban Ekstrem?", "id": "Kombinasi Angin, Suhu, Es Paling Berat." },
  { "en": "Apa Itu Desain Berbasis Keandalan?", "id": "Desain Yang Mempertimbangkan Probabilitas Kegagalan." },
  { "en": "Apa Itu Umur Desain (Design Life)?", "id": "Periode Waktu Suatu Struktur Dirancang." },
  { "en": "Berapa Umumnya Umur Desain Menara Transmisi?", "id": "Sekitar 50 Tahun." },
  { "en": "Apa Itu Analisis Minyak Pelumas (Oil Analysis)?", "id": "Menguji Sampel Minyak Untuk Mengetahui Kondisi Mesin." },
  { "en": "Kapan Analisis Minyak Pelumas Diterapkan?", "id": "Pada Peralatan Mekanis Seperti Mekanisme PMT." },
  { "en": "Apa Itu Analisis Getaran (Vibration Analysis)?", "id": "Mendeteksi Masalah Mekanis Melalui Pola Getaran." },
  { "en": "Apa Itu Keselarasan Poros (Shaft Alignment)?", "id": "Memastikan Dua Poros Yang Terhubung Berada Lurus." },
  { "en": "Apa Itu Pelumasan (Lubrication)?", "id": "Mengurangi Gesekan Antara Bagian Yang Bergerak." },
  { "en": "Apa Itu Gemuk (Grease)?", "id": "Pelumas Setengah Padat Untuk Aplikasi Tertentu." },
  { "en": "Apa Itu Oksidasi Minyak?", "id": "Proses Penuaan Minyak Akibat Reaksi Dengan Oksigen." },
  { "en": "Apa Itu Aditif Dalam Minyak?", "id": "Bahan Kimia Untuk Meningkatkan Kinerja Minyak." },
  { "en": "Apa Itu Viskositas?", "id": "Ukuran Ketahanan Cairan Untuk Mengalir." },
  { "en": "Apa Pengaruh Suhu Terhadap Viskositas Minyak?", "id": "Suhu Naik, Viskositas Minyak Akan Turun." },
  { "en": "Apa Itu Titik Nyala (Flash Point)?", "id": "Suhu Terendah Minyak Menguap Dan Bisa Terbakar." },
  { "en": "Apa Itu Titik Tuang (Pour Point)?", "id": "Suhu Terendah Minyak Masih Bisa Mengalir." },
  { "en": "Apa Itu Penyaringan Minyak Trafo (Oil Filtration)?", "id": "Proses Membersihkan Minyak Dari Partikel Dan Air." },
  { "en": "Apa Itu Regenerasi Minyak Trafo?", "id": "Memulihkan Sifat-Sifat Minyak Trafo Bekas." },
  { "en": "Apa Itu Dokumen Lingkungan Hidup?", "id": "Dokumen Analisis Dampak Lingkungan Seperti AMDAL." },
  { "en": "Apa Itu Upaya Pengelolaan Lingkungan (UKL)?", "id": "Dokumen Lingkungan Untuk Proyek Skala Kecil." },
  { "en": "Apa Itu Upaya Pemantauan Lingkungan (UPL)?", "id": "Dokumen Lingkungan Untuk Proyek Skala Kecil." },
  { "en": "Apa Itu Izin Lingkungan?", "id": "Izin Yang Diberikan Setelah Dokumen Lingkungan Disetujui." },
  { "en": "Apa Itu Keanekaragaman Hayati (Biodiversity)?", "id": "Keragaman Spesies Tumbuhan Dan Hewan." },
  { "en": "Bagaimana Proyek Transmisi Mempengaruhi Keanekaragaman Hayati?", "id": "Melalui Pembukaan Lahan Dan Fragmentasi Habitat." },
  { "en": "Apa Itu Koridor Satwa Liar?", "id": "Jalur Yang Memungkinkan Hewan Bergerak Antar Habitat." },
  { "en": "Apa Itu Reklamasi Lahan?", "id": "Upaya Memperbaiki Lahan Yang Rusak Akibat Proyek." },
  { "en": "Apa Itu Erosi Tanah?", "id": "Pengikisan Lapisan Atas Tanah Oleh Air." },
  { "en": "Bagaimana Mencegah Erosi Di Kaki Menara?", "id": "Dengan Membuat Terasering Atau Menanam Vegetasi." },
  { "en": "Apa Itu Analisis Siklus Hidup (LCA)?", "id": "Analisis Dampak Lingkungan Produk Dari Awal Hingga Akhir." },
  { "en": "Apa Kepanjangan Dari Life Cycle Assessment (LCA)?", "id": "Life Cycle Assessment." },
  { "en": "Apa Itu Jejak Karbon (Carbon Footprint)?", "id": "Total Emisi Gas Rumah Kaca Suatu Kegiatan." },
  { "en": "Bagaimana Emisi SF6 Berkontribusi Pada Pemanasan Global?", "id": "SF6 Adalah Gas Rumah Kaca Sangat Poten." },
  { "en": "Apa Itu Penanganan SF6 Bekas?", "id": "Gas SF6 Bekas Tidak Boleh Dilepas Ke Atmosfer." },
  { "en": "Apa Itu Peralatan Daur Ulang SF6?", "id": "Mesin Untuk Memurnikan Dan Menggunakan Kembali Gas SF6." },
  { "en": "Apa Itu Tingkat Kesiapan Teknologi (TRL)?", "id": "Ukuran Kematangan Suatu Teknologi Baru." },
  { "en": "Apa Kepanjangan Dari Technology Readiness Level (TRL)?", "id": "Technology Readiness Level." },
  { "en": "Apa Itu Proyek Percontohan (Pilot Project)?", "id": "Implementasi Teknologi Baru Dalam Skala Kecil." },
  { "en": "Apa Itu Transfer Teknologi?", "id": "Proses Alih Pengetahuan Dan Keterampilan Teknologi." },
  { "en": "Apa Itu Hak Atas Kekayaan Intelektual (HAKI)?", "id": "Perlindungan Hukum Untuk Inovasi Dan Karya Cipta." },
  { "en": "Apa Itu Paten?", "id": "Hak Eksklusif Untuk Suatu Penemuan Teknologi." },
  { "en": "Apa Itu Penelitian Dan Pengembangan (R&D)?", "id": "Aktivitas Untuk Menciptakan Inovasi Dan Teknologi." },
  { "en": "Apa Itu Model Bisnis Ketenagalistrikan?", "id": "Cara Perusahaan Listrik Menciptakan Dan Memberikan Nilai." },
  { "en": "Apa Itu Investasi Modal (CAPEX)?", "id": "Biaya Untuk Membeli Atau Memperbarui Aset Fisik." },
  { "en": "Apa Kepanjangan Dari Capital Expenditure (CAPEX)?", "id": "Capital Expenditure." },
  { "en": "Apa Itu Biaya Operasional (OPEX)?", "id": "Biaya Rutin Untuk Menjalankan Operasi Bisnis." },
  { "en": "Apa Kepanjangan Dari Operational Expenditure (OPEX)?", "id": "Operational Expenditure." },
  { "en": "Apa Itu Depresiasi Aset?", "id": "Penurunan Nilai Aset Seiring Waktu." },
  { "en": "Apa Itu Analisis Biaya-Manfaat (Cost-Benefit Analysis)?", "id": "Membandingkan Biaya Proyek Dengan Manfaat Yang Diperoleh." },
  { "en": "Apa Itu Tingkat Pengembalian Internal (IRR)?", "id": "Ukuran Profitabilitas Suatu Investasi Proyek." },
  { "en": "Apa Kepanjangan Dari Internal Rate of Return (IRR)?", "id": "Internal Rate of Return." },
  { "en": "Apa Itu Nilai Sekarang Bersih (NPV)?", "id": "Selisih Antara Arus Kas Masuk Dan Keluar." },
  { "en": "Apa Kepanjangan Dari Net Present Value (NPV)?", "id": "Net Present Value." },
  { "en": "Apa Itu Periode Pengembalian (Payback Period)?", "id": "Waktu Yang Dibutuhkan Investasi Untuk Kembali Modal." },
  { "en": "Apa Itu Studi Kelayakan Finansial?", "id": "Menganalisis Apakah Proyek Menguntungkan Secara Finansial." },
  { "en": "Apa Itu Sumber Pendanaan Proyek?", "id": "Dari Mana Dana Untuk Membiayai Proyek Berasal." },
  { "en": "Contoh Sumber Pendanaan Proyek?", "id": "Anggaran Internal, Pinjaman Bank, Obligasi." },
  { "en": "Apa Itu Pinjaman Bilateral?", "id": "Pinjaman Dari Satu Lembaga Ke Satu Peminjam." },
  { "en": "Apa Itu Pinjaman Sindikasi?", "id": "Pinjaman Yang Diberikan Oleh Beberapa Lembaga." },
  { "en": "Apa Itu Bank Pembangunan Multilateral?", "id": "Bank Seperti Bank Dunia Atau Bank Pembangunan Asia." },
  { "en": "Apa Itu Obligasi (Bonds)?", "id": "Surat Utang Jangka Panjang Yang Diterbitkan Perusahaan." },
  { "en": "Apa Itu Peringkat Kredit (Credit Rating)?", "id": "Penilaian Kemampuan Perusahaan Membayar Utang." },
  { "en": "Apa Itu Obligasi Hijau (Green Bonds)?", "id": "Obligasi Khusus Untuk Membiayai Proyek Ramah Lingkungan." },
  { "en": "Apa Itu Kerjasama Pemerintah Dengan Badan Usaha (KPBU)?", "id": "Skema Kemitraan Pemerintah Dan Swasta Dalam Proyek." },
  { "en": "Apa Kepanjangan Dari Kerjasama Pemerintah Dengan Badan Usaha (KPBU)?", "id": "Kerjasama Pemerintah Dengan Badan Usaha." },
  { "en": "Apa Itu Risiko Mata Uang?", "id": "Risiko Kerugian Akibat Perubahan Nilai Tukar." },
  { "en": "Apa Itu Risiko Suku Bunga?", "id": "Risiko Kerugian Akibat Perubahan Suku Bunga." },
  { "en": "Apa Itu Lindung Nilai (Hedging)?", "id": "Strategi Untuk Mengurangi Risiko Finansial." },
  { "en": "Apa Itu Kebijakan Energi Nasional?", "id": "Arah Dan Strategi Pemerintah Dalam Sektor Energi." },
  { "en": "Apa Itu Dewan Energi Nasional (DEN)?", "id": "Lembaga Yang Merumuskan Kebijakan Energi Nasional." },
  { "en": "Apa Itu Rencana Umum Ketenagalistrikan Nasional (RUKN)?", "id": "Rencana Induk Pengembangan Ketenagalistrikan Jangka Panjang." },
  { "en": "Apa Itu Hubungan Antara RUKN Dan RUPTL?", "id": "RUPTL Mengacu Pada Arah Kebijakan RUKN." },
  { "en": "Apa Itu Disinsentif?", "id": "Faktor Yang Menghambat Atau Mendorong Perilaku Tertentu." },
  { "en": "Apa Itu Pajak Karbon?", "id": "Pajak Yang Dikenakan Atas Emisi Karbon." },
  { "en": "Apa Tujuan Pajak Karbon?", "id": "Mengurangi Emisi Gas Rumah Kaca." },
  { "en": "Apa Itu Perdagangan Karbon?", "id": "Mekanisme Pasar Untuk Jual Beli Izin Emisi." },
  { "en": "Apa Itu Insentif Energi Terbarukan?", "id": "Dukungan Kebijakan Untuk Pengembangan Energi Terbarukan." },
  { "en": "Contoh Insentif Energi Terbarukan?", "id": "Tarif Jual Khusus (Feed-in Tariff), Keringanan Pajak." },
  { "en": "Apa Itu Feed-in Tariff?", "id": "Harga Premium Untuk Listrik Dari Energi Terbarukan." },
  { "en": "Apa Itu Local Content Requirement?", "id": "Persyaratan Penggunaan Komponen Dalam Negeri." },
  { "en": "Apa Itu Moratorium?", "id": "Penundaan Atau Penghentian Sementara Suatu Kegiatan." },
  { "en": "Apa Itu Hubungan Masyarakat (Public Relations)?", "id": "Mengelola Komunikasi Antara Organisasi Dan Publik." },
  { "en": "Apa Itu Siaran Pers (Press Release)?", "id": "Informasi Resmi Yang Dibagikan Kepada Media." },
  { "en": "Apa Itu Konferensi Pers?", "id": "Acara Untuk Memberikan Pengumuman Kepada Wartawan." },
  { "en": "Apa Itu Manajemen Krisis Komunikasi?", "id": "Strategi Komunikasi Saat Terjadi Krisis." },
  { "en": "Apa Itu Juru Bicara Perusahaan?", "id": "Orang Yang Berwenang Memberikan Keterangan Resmi." },
  { "en": "Apa Itu Media Monitoring?", "id": "Memantau Pemberitaan Tentang Perusahaan Di Media." },
  { "en": "Apa Itu Hak Jawab?", "id": "Hak Untuk Memberikan Tanggapan Atas Pemberitaan." },
  { "en": "Apa Itu Literasi Ketenagalistrikan?", "id": "Tingkat Pemahaman Masyarakat Tentang Listrik." },
  { "en": "Apa Itu Program Edukasi Publik?", "id": "Program Untuk Meningkatkan Pemahaman Masyarakat." },
  { "en": "Contoh Edukasi Publik?", "id": "Sosialisasi Bahaya Listrik, Kampanye Hemat Energi." },
  { "en": "Apa Itu Center Of Excellence?", "id": "Pusat Unggulan Untuk Riset Dan Pengembangan." },
  { "en": "Apa Itu Benchmarking?", "id": "Membandingkan Kinerja Dengan Organisasi Terbaik." },
  { "en": "Apa Itu Continuous Improvement (Kaizen)?", "id": "Filosofi Perbaikan Berkelanjutan Secara Terus Menerus." },
  { "en": "Apa Itu Standarisasi Proses?", "id": "Menciptakan Prosedur Baku Untuk Setiap Pekerjaan." },
  { "en": "Apa Itu Manajemen Pengetahuan (Knowledge Management)?", "id": "Proses Mengelola Aset Intelektual Perusahaan." },
  { "en": "Apa Itu Komunitas Praktik (Community Of Practice)?", "id": "Kelompok Orang Yang Berbagi Keahlian." },
  { "en": "Apa Itu Mentor?", "id": "Karyawan Senior Yang Membimbing Karyawan Junior." },
  { "en": "Apa Itu Suksesi Kepemimpinan?", "id": "Proses Mempersiapkan Pemimpin Masa Depan Organisasi." },
  { "en": "Apa Itu Penilaian Kinerja?", "id": "Evaluasi Kinerja Karyawan Secara Berkala." },
  { "en": "Apa Itu Rekrutmen Dan Seleksi?", "id": "Proses Menemukan Dan Memilih Calon Karyawan." },
  { "en": "Apa Itu Onboarding Atau Orientasi?", "id": "Proses Pengenalan Karyawan Baru Terhadap Perusahaan." },
  { "en": "Apa Itu Rencana Pengembangan Individu (IDP)?", "id": "Rencana Karir Dan Pelatihan Untuk Setiap Karyawan." },
  { "en": "Apa Itu Pelatihan Berbasis Kompetensi?", "id": "Pelatihan Yang Fokus Pada Peningkatan Keahlian Tertentu." },
  { "en": "Apa Itu Rotasi Pekerjaan?", "id": "Memindahkan Karyawan Antar Posisi Berbeda Secara Periodik." },
  { "en": "Apa Manfaat Rotasi Pekerjaan?", "id": "Menambah Wawasan Dan Pengalaman Karyawan." },
  { "en": "Apa Itu Promosi Jabatan?", "id": "Kenaikan Posisi Karyawan Ke Level Yang Lebih Tinggi." },
  { "en": "Apa Itu Demosi?", "id": "Penurunan Posisi Jabatan Akibat Kinerja Buruk." },
  { "en": "Apa Itu Penilaian 360 Derajat?", "id": "Umpan Balik Kinerja Dari Atasan, Rekan, Bawahan." },
  { "en": "Apa Itu Keseimbangan Kehidupan Kerja (Work-Life Balance)?", "id": "Keseimbangan Antara Pekerjaan Dan Kehidupan Pribadi." },
  { "en": "Apa Itu Keterlibatan Karyawan (Employee Engagement)?", "id": "Tingkat Antusiasme Dan Dedikasi Karyawan." },
  { "en": "Apa Itu Survei Kepuasan Karyawan?", "id": "Mengukur Tingkat Kepuasan Karyawan Terhadap Pekerjaan." },
  { "en": "Apa Itu Program Penghargaan Dan Pengakuan?", "id": "Memberikan Apresiasi Atas Kinerja Karyawan." },
  { "en": "Apa Itu Tunjangan Karyawan?", "id": "Manfaat Tambahan Di Luar Gaji Pokok." },
  { "en": "Contoh Tunjangan Karyawan?", "id": "Asuransi Kesehatan, Dana Pensiun, Tunjangan Hari Raya." },
  { "en": "Apa Itu Hubungan Industrial?", "id": "Hubungan Antara Manajemen, Karyawan, Dan Serikat Pekerja." },
  { "en": "Apa Itu Serikat Pekerja?", "id": "Organisasi Yang Mewakili Kepentingan Para Pekerja." },
  { "en": "Apa Itu Perjanjian Kerja Bersama (PKB)?", "id": "Kesepakatan Antara Perusahaan Dan Serikat Pekerja." },
  { "en": "Apa Itu Pemutusan Hubungan Kerja (PHK)?", "id": "Pengakhiran Hubungan Kerja Oleh Perusahaan." },
  { "en": "Apa Itu Uang Pesangon?", "id": "Kompensasi Yang Diberikan Saat Terjadi PHK." },
  { "en": "Apa Itu Budaya Perusahaan?", "id": "Nilai-Nilai Dan Perilaku Yang Berlaku Di Perusahaan." },
  { "en": "Apa Itu Nilai Inti (Core Values)?", "id": "Prinsip Utama Yang Menjadi Panduan Perusahaan." },
  { "en": "Apa Itu Visi Perusahaan?", "id": "Cita-Cita Jangka Panjang Yang Ingin Dicapai." },
  { "en": "Apa Itu Misi Perusahaan?", "id": "Tujuan Dan Alasan Keberadaan Suatu Perusahaan." },
  { "en": "Apa Itu Struktur Organisasi?", "id": "Bagan Yang Menggambarkan Hubungan Laporan." },
  { "en": "Apa Itu Struktur Fungsional?", "id": "Organisasi Dikelompokkan Berdasarkan Fungsi (Teknik, Keuangan)." },
  { "en": "Apa Itu Struktur Matriks?", "id": "Karyawan Melapor Kepada Manajer Fungsional Dan Proyek." },
  { "en": "Apa Itu Rentang Kendali (Span Of Control)?", "id": "Jumlah Bawahan Yang Diawasi Satu Manajer." },
  { "en": "Apa Itu Sentralisasi?", "id": "Pengambilan Keputusan Terpusat Di Manajemen Puncak." },
  { "en": "Apa Itu Desentralisasi?", "id": "Pengambilan Keputusan Didelegasikan Ke Level Bawah." },
  { "en": "Apa Itu Laporan Tahunan (Annual Report)?", "id": "Laporan Komprehensif Kinerja Perusahaan Selama Setahun." },
  { "en": "Apa Itu Laporan Keberlanjutan (Sustainability Report)?", "id": "Laporan Kinerja Lingkungan, Sosial, Dan Tata Kelola." },
  { "en": "Apa Itu Tata Kelola Perusahaan Yang Baik (GCG)?", "id": "Prinsip Pengelolaan Perusahaan Secara Profesional Dan Transparan." },
  { "en": "Apa Kepanjangan Dari Good Corporate Governance (GCG)?", "id": "Good Corporate Governance." },
  { "en": "Apa Itu Komite Audit?", "id": "Komite Independen Yang Mengawasi Proses Audit." },
  { "en": "Apa Itu Whistleblowing System?", "id": "Sistem Pelaporan Pelanggaran Secara Rahasia." },
  { "en": "Apa Itu Konflik Kepentingan?", "id": "Situasi Di Mana Kepentingan Pribadi Bertentangan." },
  { "en": "Apa Itu Kode Etik Perusahaan?", "id": "Panduan Perilaku Etis Untuk Semua Karyawan." },
  { "en": "Apa Itu Audit Internal?", "id": "Pemeriksaan Independen Yang Dilakukan Di Dalam Perusahaan." },
  { "en": "Apa Itu Audit Eksternal?", "id": "Pemeriksaan Yang Dilakukan Oleh Pihak Luar." },
  { "en": "Apa Itu Opini Wajar Tanpa Pengecualian?", "id": "Peringkat Audit Terbaik Untuk Laporan Keuangan." },
  { "en": "Apa Itu Cadangan Devisa?", "id": "Aset Luar Negeri Yang Dikuasai Bank Sentral." },
  { "en": "Apa Hubungan Proyek Transmisi Dengan Cadangan Devisa?", "id": "Proyek Besar Sering Membutuhkan Komponen Impor." },
  { "en": "Apa Itu Neraca Perdagangan?", "id": "Selisih Antara Nilai Ekspor Dan Impor." },
  { "en": "Apa Itu Inflasi?", "id": "Kenaikan Harga Barang Dan Jasa Umum." },
  { "en": "Apa Itu Pertumbuhan Ekonomi?", "id": "Peningkatan Produksi Barang Dan Jasa Nasional." },
  { "en": "Apa Itu Produk Domestik Bruto (PDB)?", "id": "Total Nilai Pasar Semua Barang Dan Jasa." },
  { "en": "Apa Itu Elektrifikasi?", "id": "Proses Penyediaan Akses Listrik Bagi Masyarakat." },
  { "en": "Apa Itu Rasio Elektrifikasi?", "id": "Persentase Rumah Tangga Yang Sudah Berlistrik." },
  { "en": "Apa Tantangan Elektrifikasi Di Indonesia?", "id": "Kondisi Geografis Kepulauan Dan Daerah Terpencil." },
  { "en": "Apa Itu Listrik Perdesaan?", "id": "Program Untuk Melistriki Daerah Pedesaan." },
  { "en": "Apa Itu Super Grid?", "id": "Jaringan Transmisi Skala Sangat Besar Lintas Negara." },
  { "en": "Apa Itu ASEAN Power Grid?", "id": "Rencana Jaringan Listrik Terintegrasi Di Asia Tenggara." },
  { "en": "Apa Manfaat ASEAN Power Grid?", "id": "Meningkatkan Keamanan Energi Dan Perdagangan Listrik." },
  { "en": "Apa Itu Transmisi Bawah Tanah Tegangan Tinggi?", "id": "Penggunaan Kabel Bawah Tanah Untuk Transmisi." },
  { "en": "Apa Tantangan Kabel Bawah Tanah?", "id": "Disipasi Panas Dan Biaya Sangat Mahal." },
  { "en": "Apa Itu Gas Insulated Line (GIL)?", "id": "Saluran Transmisi Berisolasi Gas Dalam Pipa." },
  { "en": "Apa Kepanjangan Dari Gas Insulated Line (GIL)?", "id": "Gas Insulated Line." },
  { "en": "Apa Keuntungan Gas Insulated Line (GIL)?", "id": "Dapat Menyalurkan Daya Sangat Besar." },
  { "en": "Apa Itu Superkonduktor?", "id": "Bahan Dengan Resistansi Listrik Nol." },
  { "en": "Apa Itu Kabel Superkonduktor?", "id": "Kabel Yang Mampu Menyalurkan Listrik Tanpa Rugi." },
  { "en": "Apa Tantangan Kabel Superkonduktor?", "id": "Membutuhkan Pendinginan Suhu Sangat Rendah." },
  { "en": "Apa Itu Transmisi Nirkabel (Wireless Transmission)?", "id": "Pengiriman Energi Listrik Tanpa Menggunakan Kabel." },
  { "en": "Apakah Transmisi Nirkabel Skala Besar Sudah Mungkin?", "id": "Saat Ini Belum Efisien Untuk Jarak Jauh." },
  { "en": "Apa Itu Pensiun Dini?", "id": "Pensiun Sebelum Mencapai Usia Pensiun Normal." },
  { "en": "Apa Itu Dana Pensiun?", "id": "Program Yang Memberikan Pendapatan Saat Pensiun." },
  { "en": "Apa Itu Program Kesehatan Dan Kebugaran Karyawan?", "id": "Inisiatif Untuk Mendorong Gaya Hidup Sehat." },
  { "en": "Apa Itu Bantuan Hukum Karyawan?", "id": "Layanan Konsultasi Hukum Untuk Masalah Pribadi." },
  { "en": "Apa Itu Penasihat Keuangan?", "id": "Profesional Yang Membantu Merencanakan Keuangan." },
  { "en": "Apa Itu Diversitas Dan Inklusi?", "id": "Menciptakan Lingkungan Kerja Yang Beragam Dan Terbuka." },
  { "en": "Apa Itu Kesetaraan Gender Di Tempat Kerja?", "id": "Memberikan Kesempatan Yang Sama Tanpa Memandang Gender." },
  { "en": "Apa Itu Pencegahan Pelecehan?", "id": "Kebijakan Dan Pelatihan Untuk Mencegah Pelecehan." },
  { "en": "Apa Itu Investigasi Insiden K3?", "id": "Proses Mencari Tahu Penyebab Suatu Kecelakaan." },
  { "en": "Apa Itu Analisis Pohon Kesalahan (Fault Tree Analysis)?", "id": "Metode Top-Down Untuk Menganalisis Kegagalan." },
  { "en": "Apa Itu Analisis Modus Dan Dampak Kegagalan (FMEA)?", "id": "Metode Bottom-Up Untuk Menganalisis Kegagalan." },
  { "en": "Apa Kepanjangan Dari Failure Mode and Effects Analysis (FMEA)?", "id": "Failure Mode and Effects Analysis." },
  { "en": "Apa Itu Indikator Kinerja K3?", "id": "Ukuran Untuk Memantau Kinerja Keselamatan." },
  { "en": "Contoh Indikator Kinerja K3?", "id": "Angka Kecelakaan, Jumlah Near Miss." },
  { "en": "Apa Itu Sistem Manajemen K3 (SMK3)?", "id": "Kerangka Kerja Untuk Mengelola Aspek K3." },
  { "en": "Apa Itu Sertifikasi ISO 45001?", "id": "Standar Internasional Untuk Sistem Manajemen K3." },
  { "en": "Apa Itu Sertifikasi ISO 9001?", "id": "Standar Internasional Untuk Sistem Manajemen Mutu." },
  { "en": "Apa Itu Sertifikasi ISO 14001?", "id": "Standar Internasional Untuk Sistem Manajemen Lingkungan." },
  { "en": "Apa Itu Six Sigma?", "id": "Metodologi Untuk Mengurangi Cacat Dan Meningkatkan Mutu." },
  { "en": "Apa Itu Lean Management?", "id": "Filosofi Untuk Menghilangkan Pemborosan (Waste)." },
  { "en": "Apa Itu Total Productive Maintenance (TPM)?", "id": "Pendekatan Holistik Untuk Pemeliharaan Peralatan." },
  { "en": "Apa Itu Pemetaan Aliran Nilai (Value Stream Mapping)?", "id": "Alat Untuk Menganalisis Dan Memperbaiki Alur Kerja." },
  { "en": "Apa Itu Diagram Tulang Ikan (Ishikawa)?", "id": "Alat Untuk Mengidentifikasi Penyebab Suatu Masalah." },
  { "en": "Apa Itu Siklus PDCA (Plan-Do-Check-Act)?", "id": "Metode Perbaikan Berkelanjutan Empat Langkah." },
  { "en": "Apa Itu Analisis 5 Whys?", "id": "Teknik Bertanya 'Mengapa' Untuk Menemukan Akar Masalah." },
  { "en": "Apa Itu Rapat Tinjauan Manajemen?", "id": "Rapat Pimpinan Untuk Mengevaluasi Kinerja Sistem." },
  { "en": "Apa Itu Tindakan Perbaikan?", "id": "Tindakan Untuk Menghilangkan Penyebab Masalah." },
  { "en": "Apa Itu Tindakan Pencegahan?", "id": "Tindakan Untuk Mencegah Terjadinya Masalah Potensial." },
  { "en": "Apa Itu Catatan Mutu?", "id": "Dokumen Yang Menjadi Bukti Pelaksanaan Sistem Mutu." },
  { "en": "Apa Itu Pengendalian Dokumen?", "id": "Memastikan Dokumen Yang Digunakan Adalah Versi Terbaru." },
  { "en": "Apa Itu Kalibrasi Alat Ukur?", "id": "Memastikan Akurasi Alat Ukur Sesuai Standar." },
  { "en": "Apa Itu Ketertelusuran Pengukuran (Traceability)?", "id": "Kemampuan Melacak Hasil Ukur Ke Standar Nasional." },
  { "en": "Apa Itu Ketidakpastian Pengukuran?", "id": "Rentang Nilai Di Mana Nilai Sebenarnya Berada." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
