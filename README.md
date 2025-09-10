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


  { "en": "Apa Bedanya 'Eksiton' Dan 'Plasmon'?", "id": "Eksiton Kuasipartikel Elektron-Hole, Plasmon Osilasi Elektron." },
  { "en": "Bedanya 'Polariton' Dan 'Soliton'?", "id": "Polariton Kopling Foton-Eksitasi, Soliton Gelombang Tunggal." },
  { "en": "Bedanya 'Efek Hall Kuantum' Dan 'Efek Hall Spin'?", "id": "Hall Kuantum Dari Medan Magnet, Hall Spin Dari Interaksi." },
  { "en": "Bedanya 'Six Sigma' Dan 'Lean Manufacturing'?", "id": "Six Sigma Kurangi Variasi, Lean Hilangkan Pemborosan." },
  { "en": "Bedanya 'Kanban' Dan 'Scrum'?", "id": "Kanban Berbasis Aliran, Scrum Berbasis Iterasi (Sprint)." },
  { "en": "Bedanya 'Paduan Memori Bentuk' Dan 'Bahan Piezoelektrik'?", "id": "Memori Bentuk Ubah Bentuk Karena Suhu." },
  { "en": "Bedanya 'Pendingin Termoelektrik' Dan 'Pendingin Kompresi Uap'?", "id": "Termoelektrik Tanpa Bagian Bergerak, Kurang Efisien." },
  { "en": "Bedanya 'Aerogel' Dan 'Busa (Foam)'?", "id": "Aerogel Sangat Ringan, Isolator Termal Terbaik." },
  { "en": "Bedanya 'DPI (Deep Packet Inspection)' Dan 'Shallow Packet Inspection'?", "id": "DPI Periksa Isi Paket, Shallow Hanya Header." },
  { "en": "Bedanya 'Arsitektur Zero Trust' Dan 'Keamanan Perimeter'?", "id": "Zero Trust Tidak Percaya Siapapun, Perimeter Percaya Internal." },
  { "en": "Bedanya 'SIEM (Security Information and Event Management)' Dan 'IDS/IPS'?", "id": "SIEM Agregasi Dan Korelasi Log Dari Berbagai Sumber." },
  { "en": "Bedanya 'Kontrol Gaya' Dan 'Kontrol Posisi'?", "id": "Kontrol Gaya Atur Interaksi, Kontrol Posisi Atur Lokasi." },
  { "en": "Bedanya 'Efektor Akhir' Dan 'Gripper (Pencekam)'?", "id": "Gripper Adalah Jenis Spesifik Dari Efektor Akhir." },
  { "en": "Bedanya 'Algoritma Genetika' Dan 'Particle Swarm Optimization'?", "id": "Genetika Terinspirasi Evolusi, Swarm Perilaku Kawanan." },
  { "en": "Bedanya 'Pemangkasan Alfa-Beta' Dan 'Algoritma Minimax'?", "id": "Alfa-Beta Optimisasi Minimax, Pangkas Cabang Tidak Perlu." },
  { "en": "Bedanya 'Sekuensing DNA' Dan 'PCR (Polymerase Chain Reaction)'?", "id": "PCR Amplifikasi DNA, Sekuensing Tentukan Urutan." },
  { "en": "Bedanya 'Flow Cytometry' Dan 'Mikroskopi'?", "id": "Flow Cytometry Analisis Sel Saat Mengalir." },
  { "en": "Bedanya 'Pandu Gelombang Sirkular' Dan 'Persegi Panjang'?", "id": "Keduanya Saluran Gelombang Mikro, Beda Geometri." },
  { "en": "Bedanya 'Konverter Interleaved' Dan 'Fasa Tunggal'?", "id": "Interleaved Gunakan Beberapa Fasa, Kurangi Ripple." },
  { "en": "Bedanya 'Gate Driver' Dan 'Transistor Daya'?", "id": "Driver Sediakan Sinyal Yang Tepat Untuk Transistor." },
  { "en": "Bedanya 'FEA (Finite Element Analysis)' Dan 'CFD (Computational Fluid Dynamics)'?", "id": "FEA Untuk Struktur, CFD Untuk Aliran Fluida." },
  { "en": "Bedanya 'Tekuk (Buckling)' Dan 'Lentur (Bending)'?", "id": "Tekuk Kegagalan Karena Tekanan, Lentur Deformasi." },
  { "en": "Bedanya 'EMI (Electromagnetic Interference)' Dan 'RFI (Radio Frequency Interference)'?", "id": "RFI Adalah Bagian Dari Spektrum EMI." },
  { "en": "Bedanya 'MOSI (Master Out Slave In)' Dan 'MISO (Master In Slave Out)'?", "id": "MOSI Jalur Data Dari Master, MISO Ke Master." },
  { "en": "Bedanya 'SCLK (Serial Clock)' Dan 'SS (Slave Select)'?", "id": "SCLK Sinkronisasi Data, SS Pilih Perangkat Slave." },
  { "en": "Bedanya 'SDA (Serial Data)' Dan 'SCL (Serial Clock)'?", "id": "SDA Jalur Data Dua Arah, SCL Jalur Clock." },
  { "en": "Bedanya 'Termokopel Tipe K' Dan 'Tipe J'?", "id": "Tipe K Rentang Lebih Luas, Tipe J Lebih Presisi." },
  { "en": "Bedanya 'RTD Pt100' Dan 'Pt1000'?", "id": "Pt100 100 Ohm, Pt1000 1000 Ohm Pada 0 Derajat." },
  { "en": "Bedanya 'Jembatan Wheatstone' Dan 'Kelvin'?", "id": "Jembatan Kelvin Untuk Mengukur Resistansi Sangat Rendah." },
  { "en": "Bedanya 'Akselerometer' Dan 'Giroskop'?", "id": "Akselerometer Ukur Akselerasi Linier, Giroskop Kecepatan Sudut." },
  { "en": "Bedanya 'Magnetometer' Dan 'Kompas'?", "id": "Magnetometer Ukur Medan Magnet, Kompas Tunjukkan Arah." },
  { "en": "Bedanya 'Barometer' Dan 'Altimeter'?", "id": "Barometer Ukur Tekanan, Altimeter Ukur Ketinggian." },
  { "en": "Bedanya 'Higrometer' Dan 'Psikrometer'?", "id": "Keduanya Ukur Kelembaban, Psikrometer Gunakan Dua Termometer." },
  { "en": "Bedanya 'Tachometer' Dan 'Encoder'?", "id": "Tachometer Ukur Kecepatan, Encoder Ukur Posisi Dan Kecepatan." },
  { "en": "Bedanya 'Proximity Sensor' Dan 'Range Sensor'?", "id": "Proximity Deteksi Ada/Tidak, Range Ukur Jarak." },
  { "en": "Bedanya 'Vision Sensor' Dan 'Kamera'?", "id": "Vision Sensor Punya Pemrosesan Internal, Kamera Tidak." },
  { "en": "Bedanya 'Sinyal 4-20mA' Dan '0-10V'?", "id": "4-20mA Lebih Tahan Noise, Bisa Deteksi Kabel Putus." },
  { "en": "Bedanya 'HART Protocol' Dan 'Fieldbus'?", "id": "HART Gabungkan Sinyal Analog Dan Digital." },
  { "en": "Bedanya 'OPC (OLE for Process Control)' Dan 'Modbus'?", "id": "OPC Standar Komunikasi Antar Perangkat Lunak." },
  { "en": "Bedanya 'Kalibrasi Titik Tunggal' Dan 'Multi-Titik'?", "id": "Multi-Titik Lebih Akurat Di Seluruh Rentang." },
  { "en": "Bedanya 'Linearitas' Dan 'Monotonisitas'?", "id": "Monotonisitas Output Selalu Naik Atau Turun." },
  { "en": "Bedanya 'Akurasi' Dan 'Ketidakpastian (Uncertainty)'?", "id": "Akurasi Kualitas Pengukuran, Ketidakpastian Kuantifikasi Keraguan." },
  { "en": "Bedanya 'Noise Putih' Dan 'Derau Merah (Brownian)'?", "id": "Derau Merah Daya Turun Lebih Tajam Dari Pink." },
  { "en": "Bedanya 'Filter Bessel' Dan 'Butterworth'?", "id": "Bessel Punya Respon Fasa Linier Terbaik." },
  { "en": "Bedanya 'Filter Chebyshev' Dan 'Butterworth'?", "id": "Chebyshev Punya Roll-off Lebih Tajam, Tapi Ada Ripple." },
  { "en": "Bedanya 'Filter Eliptik (Cauer)' Dan 'Chebyshev'?", "id": "Eliptik Paling Tajam, Tapi Ripple Di Semua Pita." },
  { "en": "Bedanya 'Jendela (Window) Persegi' Dan 'Hann'?", "id": "Hann Mengurangi Kebocoran Spektral, Lebarkan Puncak." },
  { "en": "Bedanya 'Sinyal Baseband' Dan 'Intermediate Frequency (IF)'?", "id": "IF Sinyal Hasil Campuran, Sebelum Ke Baseband." },
  { "en": "Bedanya 'Direct Conversion' Dan 'Superheterodyne'?", "id": "Direct Konversi Langsung, Superheterodyne Lewat IF." },
  { "en": "Bedanya 'Homodyne' Dan 'Heterodyne' Detection?", "id": "Homodyne Gunakan Frekuensi Sama, Heterodyne Frekuensi Berbeda." },
  { "en": "Bedanya 'Fading Datar (Flat)' Dan 'Selektif Frekuensi'?", "id": "Datar Pengaruh Sama, Selektif Pengaruh Berbeda." },
  { "en": "Bedanya 'Fading Cepat' Dan 'Lambat'?", "id": "Cepat Perubahan Kanal Lebih Cepat Dari Sinyal." },
  { "en": "Bedanya 'Rician Fading' Dan 'Rayleigh Fading'?", "id": "Rician Punya Komponen Line-of-Sight (LOS)." },
  { "en": "Bedanya 'Line-of-Sight (LOS)' Dan 'Non-Line-of-Sight (NLOS)'?", "id": "LOS Ada Jalur Langsung, NLOS Terhalang." },
  { "en": "Bedanya 'Model Propagasi Okumura' Dan 'Hata'?", "id": "Hata Adalah Versi Empiris Dari Model Okumura." },
  { "en": "Bedanya 'Fresnel Zone' Dan 'Line-of-Sight'?", "id": "Fresnel Zone Harus Bebas Hambatan Untuk Sinyal Baik." },
  { "en": "Bedanya 'Erlang' Dan 'Kapasitas Kanal'?", "id": "Erlang Ukuran Beban Lalu Lintas Telekomunikasi." },
  { "en": "Bedanya 'Grade of Service (GoS)' Dan 'Quality of Service (QoS)'?", "id": "GoS Probabilitas Pemblokiran Panggilan." },
  { "en": "Bedanya 'Signaling System 7 (SS7)' Dan 'VoIP (Voice over IP)'?", "id": "SS7 Jaringan Sinyal Telepon, VoIP Lewat Internet." },
  { "en": "Bedanya 'SIP (Session Initiation Protocol)' Dan 'H.323'?", "id": "Keduanya Protokol Sinyal VoIP, SIP Lebih Populer." },
  { "en": "Bedanya 'Codec Audio G.711' Dan 'G.729'?", "id": "G.729 Gunakan Kompresi, Bandwidth Lebih Kecil." },
  { "en": "Bedanya 'Mean Opinion Score (MOS)' Dan 'R-factor'?", "id": "Keduanya Ukuran Kualitas Suara Subjektif." },
  { "en": "Bedanya 'Jitter Buffer' Dan 'Packet Loss Concealment (PLC)'?", "id": "Buffer Atasi Jitter, PLC Atasi Paket Hilang." },
  { "en": "Bedanya 'MPLS (Multiprotocol Label Switching)' Dan 'Routing IP'?", "id": "MPLS Buat Jalur Virtual, Lebih Cepat." },
  { "en": "Bedanya 'Traffic Engineering' Dan 'Routing'?", "id": "Engineering Optimalkan Aliran, Routing Temukan Jalur." },
  { "en": "Bedanya 'BGP (Border Gateway Protocol)' Dan 'OSPF (Open Shortest Path First)'?", "id": "BGP Protokol EGP, OSPF Protokol IGP." },
  { "en": "Bedanya 'AS (Autonomous System)' Dan 'Internet'?", "id": "Internet Adalah Kumpulan Dari Banyak AS." },
  { "en": "Bedanya 'Hot Potato' Dan 'Cold Potato' Routing?", "id": "Hot Cepat Lepas Paket, Cold Tahan Paket." },
  { "en": "Bedanya 'Unicast' Dan 'Multicast'?", "id": "Unicast Satu-ke-Satu, Multicast Satu-ke-Banyak." },
  { "en": "Bedanya 'Multicast' Dan 'Broadcast'?", "id": "Multicast Ke Grup, Broadcast Ke Semua." },
  { "en": "Bedanya 'Anycast' Dan 'Unicast'?", "id": "Anycast Satu-ke-Terdekat, Unicast Satu-ke-Spesifik." },
  { "en": "Bedanya 'IGMP (Internet Group Management Protocol)' Dan 'ICMP'?", "id": "IGMP Untuk Manajemen Grup Multicast." },
  { "en": "Bedanya 'SD-WAN (Software-Defined WAN)' Dan 'WAN Tradisional'?", "id": "SD-WAN Lebih Fleksibel Dan Cerdas." },
  { "en": "Bedanya 'Virtual Private LAN Service (VPLS)' Dan 'VPN'?", "id": "VPLS Ciptakan LAN Virtual Antar Lokasi Jauh." },
  { "en": "Bedanya 'Dark Fiber' Dan 'Managed Fiber'?", "id": "Dark Fiber Serat Optik Tanpa Layanan." },
  { "en": "Bedanya 'SONET/SDH' Dan 'Ethernet'?", "id": "SONET/SDH Standar Transmisi Optik, Ethernet Untuk LAN." },
  { "en": "Bedanya 'DWDM (Dense WDM)' Dan 'CWDM (Coarse WDM)'?", "id": "DWDM Jarak Antar Kanal Jauh Lebih Rapat." },
  { "en": "Bedanya 'Dispersion' Dan 'Nonlinearity' Pada Serat Optik?", "id": "Dispersion Pelebaran Pulsa, Nonlinearity Efek Daya Tinggi." },
  { "en": "Bedanya 'Soliton' Dan 'Pulsa Optik Biasa'?", "id": "Soliton Tahan Bentuk Karena Keseimbangan Dispersi." },
  { "en": "Bedanya 'Four-Wave Mixing' Dan 'Cross-Phase Modulation'?", "id": "Keduanya Efek Non-Linier Pada Serat Optik." },
  { "en": "Bedanya 'Raman Amplifier' Dan 'EDFA'?", "id": "Raman Gunakan Serat Transmisi, EDFA Gunakan Serat Khusus." },
  { "en": "Bedanya 'Optical Circulator' Dan 'Isolator'?", "id": "Sirkulator Arahkan Cahaya Antar Port." },
  { "en": "Bedanya 'Fiber Bragg Grating (FBG)' Dan 'Cermin'?", "id": "FBG Pantulkan Panjang Gelombang Tertentu Saja." },
  { "en": "Bedanya 'Fotodetektor' Dan 'Sel Surya'?", "id": "Fotodetektor Deteksi Sinyal, Sel Surya Hasilkan Daya." },
  { "en": "Bedanya 'Quantum Efficiency' Dan 'Gain' Fotodetektor?", "id": "Gain Penguatan Arus Internal (Seperti di APD)." },
  { "en": "Bedanya 'Dark Current' Dan 'Shot Noise'?", "id": "Dark Current Sumber Utama Shot Noise." },
  { "en": "Bedanya 'Coherent Detection' Dan 'Direct Detection'?", "id": "Coherent Gunakan Osilator Lokal, Pertahankan Informasi Fasa." },
  { "en": "Bedanya 'Integrated Optics' Dan 'Bulk Optics'?", "id": "Integrated Dibuat Di Atas Chip, Bulk Komponen Terpisah." },
  { "en": "Bedanya 'Silicon Photonics' Dan 'Indium Phosphide'?", "id": "Silikon Integrasi CMOS, Indium Phosphide Sumber Cahaya." },
  { "en": "Bedanya 'Vertical-Cavity Surface-Emitting Laser (VCSEL)' Dan 'Edge-Emitting Laser'?", "id": "VCSEL Memancar Dari Permukaan, Mudah Diuji." },
  { "en": "Bedanya 'Distributed Feedback (DFB) Laser' Dan 'Fabry-Pérot Laser'?", "id": "DFB Hasilkan Satu Frekuensi, Fabry-Pérot Banyak." },
  { "en": "Bedanya 'Laser Mode-Locking' Dan 'Q-Switching'?", "id": "Mode-Locking Hasilkan Pulsa Sangat Pendek." },
  { "en": "Bedanya 'Holografi' Dan 'Fotografi'?", "id": "Holografi Merekam Informasi Fasa Dan Amplitudo." },
  { "en": "Apa Bedanya 'SVPWM (Space Vector Pulse Width Modulation)' Dan 'Carrier-Based PWM'?", "id": "SVPWM Punya Pemanfaatan Tegangan Bus DC Lebih Baik." },
  { "en": "Bedanya 'Inti C (C-core)' Dan 'Inti E (E-core)'?", "id": "Inti C Lebih Efisien, Inti E Lebih Ekonomis." },
  { "en": "Bedanya 'GGL Balik (Back EMF)' Dan 'Counter EMF'?", "id": "Keduanya Adalah Istilah Yang Sama Persis." },
  { "en": "Bedanya 'Pustaka Sel Standar' Dan 'Pustaka Pad'?", "id": "Sel Standar Untuk Logika, Pad Untuk Input/Output." },
  { "en": "Bedanya 'Efek Antena' Dan 'Crosstalk' Dalam VLSI?", "id": "Antena Kerusakan Saat Fabrikasi, Crosstalk Gangguan Saat Operasi." },
  { "en": "Bedanya 'PDN (Power Distribution Network)' Dan 'CDN (Clock Distribution Network)'?", "id": "PDN Distribusi Daya, CDN Distribusi Sinyal Clock." },
  { "en": "Bedanya 'Bode Plot' Dan 'Nichols Chart'?", "id": "Nichols Chart Plot Gain Terhadap Fasa." },
  { "en": "Bedanya 'Kontrolabilitas' Dan 'Ketercapaian (Reachability)'?", "id": "Ketercapaian Kemampuan Mencapai State, Kontrolabilitas Kembali Ke Nol." },
  { "en": "Bedanya 'Kontrol Deadbeat' Dan 'Kontrol PID'?", "id": "Deadbeat Mencapai Setpoint Dalam Waktu Minimum." },
  { "en": "Bedanya 'OFDM (Orthogonal Frequency-Division Multiplexing)' Dan 'FBMC (Filter Bank Multi-Carrier)'?", "id": "FBMC Tidak Butuh Cyclic Prefix, Lebih Efisien." },
  { "en": "Bedanya 'Cyclic Prefix' Dan 'Zero Padding'?", "id": "Cyclic Prefix Salinan Akhir Simbol, Untuk Lawan Multipath." },
  { "en": "Bedanya 'Pengkodean Trellis' Dan 'Pengkodean Turbo'?", "id": "Turbo Lebih Kuat, Gunakan Dua Pengkode Konkatenasi." },
  { "en": "Bedanya 'FWHT (Fast Walsh-Hadamard Transform)' Dan 'FFT (Fast Fourier Transform)'?", "id": "FWHT Hanya Gunakan Penjumlahan Dan Pengurangan." },
  { "en": "Bedanya 'Stasioneritas' Dan 'Ergodisitas'?", "id": "Ergodisitas Rata-rata Waktu Sama Dengan Rata-rata Ensemble." },
  { "en": "Bedanya 'SIFT (Scale-Invariant Feature Transform)' Dan 'SURF (Speeded Up Robust Features)'?", "id": "SURF Lebih Cepat, Kurang Robust Dibanding SIFT." },
  { "en": "Bedanya 'Aliran Optik' Dan 'Deteksi Gerak'?", "id": "Aliran Optik Ukur Gerak Piksel, Deteksi Hanya Biner." },
  { "en": "Bedanya 'Autonomous System (AS)' Dan 'Routing Domain'?", "id": "AS Adalah Jaringan Di Bawah Satu Administrasi." },
  { "en": "Bedanya 'Dualitas Gelombang-Partikel' Dan 'Prinsip Ketidakpastian'?", "id": "Keduanya Konsep Dasar Fisika Kuantum." },
  { "en": "Bedanya 'Pengujian Properti' Dan 'Pengujian Unit'?", "id": "Pengujian Properti Uji Invarian Dengan Data Acak." },
  { "en": "Bedanya 'Pemrograman Fungsional' Dan 'Berorientasi Objek'?", "id": "Fungsional Hindari State Berubah, Objek Kelola State." },
  { "en": "Bedanya 'Algoritma BLAST' Dan 'Smith-Waterman'?", "id": "Smith-Waterman Optimal, BLAST Heuristik Lebih Cepat." },
  { "en": "Bedanya 'Penjajaran Sekuens' Dan 'Perakitan Sekuens'?", "id": "Penjajaran Bandingkan, Perakitan Gabungkan Fragmen." },
  { "en": "Bedanya 'GUI (Graphical User Interface)' Dan 'CLI (Command-Line Interface)'?", "id": "GUI Gunakan Grafis, CLI Gunakan Teks." },
  { "en": "Bedanya 'CLI (Command-Line Interface)' Dan 'TUI (Text-based User Interface)'?", "id": "TUI Gunakan Grafis Berbasis Teks." },
  { "en": "Bedanya 'IDE (Integrated Development Environment)' Dan 'Text Editor'?", "id": "IDE Punya Debugger, Compiler, Dan Fitur Lain." },
  { "en": "Bedanya 'Compile Time' Dan 'Runtime'?", "id": "Compile Time Saat Kompilasi, Runtime Saat Eksekusi." },
  { "en": "Bedanya 'Static Linking' Dan 'Dynamic Linking'?", "id": "Static Salin Pustaka, Dynamic Gunakan Pustaka Bersama." },
  { "en": "Bedanya 'Heap' Dan 'Stack'?", "id": "Heap Alokasi Dinamis, Stack Alokasi Otomatis." },
  { "en": "Bedanya 'Garbage Collector' Dan 'Reference Counting'?", "id": "Keduanya Teknik Manajemen Memori Otomatis." },
  { "en": "Bedanya 'Mutex' Dan 'Semaphore'?", "id": "Mutex Untuk Kepemilikan, Semaphore Untuk Penghitungan." },
  { "en": "Bedanya 'Process' Dan 'Thread'?", "id": "Process Punya Memori Sendiri, Thread Berbagi." },
  { "en": "Bedanya 'Concurrency' Dan 'Parallelism'?", "id": "Concurrency Menangani Banyak Hal, Parallelism Mengerjakan Banyak Hal." },
  { "en": "Bedanya 'Deadlock' Dan 'Race Condition'?", "id": "Deadlock Menunggu, Race Condition Hasil Tidak Terduga." },
  { "en": "Bedanya 'API (Application Programming Interface)' Dan 'ABI (Application Binary Interface)'?", "id": "API Untuk Source Code, ABI Untuk Biner." },
  { "en": "Bedanya 'SDK (Software Development Kit)' Dan 'API'?", "id": "SDK Kumpulan Alat, API Spesifikasi Antarmuka." },
  { "en": "Bedanya 'Protokol' Dan 'Algoritma'?", "id": "Protokol Aturan Komunikasi, Algoritma Langkah Komputasi." },
  { "en": "Bedanya 'Big Endian' Dan 'Network Byte Order'?", "id": "Network Byte Order Adalah Big Endian." },
  { "en": "Bedanya 'Checksum' Dan 'Hash'?", "id": "Hash Dirancang Tahan Tabrakan, Checksum Tidak." },
  { "en": "Bedanya 'CRC32' Dan 'MD5'?", "id": "MD5 Hash Kriptografi, CRC32 Cek Integritas." },
  { "en": "Bedanya 'SHA-1' Dan 'SHA-256'?", "id": "SHA-256 Lebih Kuat Dan Modern Dari SHA-1." },
  { "en": "Bedanya 'Enkripsi Simetris' Dan 'Kunci Publik'?", "id": "Simetris Satu Kunci, Kunci Publik Dua Kunci." },
  { "en": "Bedanya 'Sertifikat Digital' Dan 'Kunci Publik'?", "id": "Sertifikat Mengikat Kunci Publik Ke Identitas." },
  { "en": "Bedanya 'Root Certificate' Dan 'Intermediate Certificate'?", "id": "Root Dipercaya Secara Inheren, Intermediate Menjembatani." },
  { "en": "Bedanya 'HTTPS' Dan 'HTTP'?", "id": "HTTPS Versi Aman Dari HTTP, Menggunakan TLS/SSL." },
  { "en": "Bedanya 'Firewall' Dan 'Router'?", "id": "Firewall Filter Lalu Lintas, Router Arahkan Lalu Lintas." },
  { "en": "Bedanya 'NAT' Dan 'PAT (Port Address Translation)'?", "id": "PAT Adalah Jenis NAT Yang Gunakan Port." },
  { "en": "Bedanya 'DMZ (Demilitarized Zone)' Dan 'LAN'?", "id": "DMZ Zona Antara Internet Dan Jaringan Internal." },
  { "en": "Bedanya 'Proxy' Dan 'Reverse Proxy'?", "id": "Proxy Untuk Klien, Reverse Proxy Untuk Server." },
  { "en": "Bedanya 'Caching' Dan 'Buffering'?", "id": "Caching Simpan Untuk Digunakan Ulang, Buffering Untuk Transmisi." },
  { "en": "Bedanya 'Polling' Dan 'Interrupts'?", "id": "Polling Aktif Bertanya, Interrupt Pasif Menunggu." },
  { "en": "Bedanya 'DMA' Dan 'Interrupt'?", "id": "DMA Transfer Data, Interrupt Sinyal Kejadian." },
  { "en": "Bedanya 'Memory Mapped I/O' Dan 'Direct Memory Access (DMA)'?", "id": "DMA Tidak Melibatkan CPU, Memory Mapped Melibatkan." },
  { "en": "Bedanya 'Firmware' Dan 'Driver'?", "id": "Firmware Di Perangkat, Driver Di Sistem Operasi." },
  { "en": "Bedanya 'Sistem Tertanam (Embedded)' Dan 'Sistem Tujuan Umum'?", "id": "Tertanam Untuk Tugas Spesifik, Tujuan Umum Fleksibel." },
  { "en": "Bedanya 'ASIC' Dan 'FPGA'?", "id": "ASIC Tetap, FPGA Dapat Diprogram Ulang." },
  { "en": "Bedanya 'Verilog' Dan 'VHDL'?", "id": "Keduanya Bahasa Deskripsi Hardware, Sintaks Berbeda." },
  { "en": "Bedanya 'Sintesis Logika' Dan 'Sintesis Fisik'?", "id": "Logika Jadi Gerbang, Fisik Jadi Layout." },
  { "en": "Bedanya 'Setup Time Slack' Dan 'Hold Time Slack'?", "id": "Slack Positif Aman, Slack Negatif Pelanggaran." },
  { "en": "Bedanya 'Clock Gating' Dan 'Operand Isolation'?", "id": "Keduanya Teknik Hemat Daya Pada Desain Chip." },
  { "en": "Bedanya 'Metode On-Chip Variation (OCV)' Dan 'Statistical Timing Analysis (SSTA)'?", "id": "SSTA Lebih Canggih, Memodelkan Variasi Secara Statistik." },
  { "en": "Bedanya 'Crosstalk Noise' Dan 'Ground Bounce'?", "id": "Crosstalk Antar Sinyal, Ground Bounce Di Jaringan Daya." },
  { "en": "Bedanya 'Wafer Bumping' Dan 'Wire Bonding'?", "id": "Bumping Untuk Koneksi Flip-Chip, Lebih Padat." },
  { "en": "Bedanya 'Through-Silicon Via (TSV)' Dan 'Interposer'?", "id": "TSV Koneksi Vertikal Lewat Chip, Interposer Perantara." },
  { "en": "Bedanya 'System-on-Chip (SoC)' Dan 'Package-on-Package (PoP)'?", "id": "PoP Menumpuk Paket Chip Secara Vertikal." },
  { "en": "Bedanya 'Doping' Dan 'Implantasi Ion'?", "id": "Implantasi Adalah Metode Modern Untuk Doping." },
  { "en": "Bedanya 'Annealing' Dan 'Deposition'?", "id": "Annealing Proses Pemanasan, Deposition Menambahkan Lapisan." },
  { "en": "Bedanya 'Fotolitografi' Dan 'Nanoimprint Lithography'?", "id": "Nanoimprint Adalah Teknik Pencetakan Skala Nano." },
  { "en": "Bedanya 'Plasma Etching' Dan 'Reactive Ion Etching (RIE)'?", "id": "RIE Lebih Anisotropik (Tegak Lurus)." },
  { "en": "Bedanya 'Semikonduktor Senyawa' Dan 'Elemen'?", "id": "Senyawa (GaAs), Elemen (Silikon)." },
  { "en": "Bedanya 'Heterojunction' Dan 'Homojunction'?", "id": "Heterojunction Antara Dua Semikonduktor Berbeda." },
  { "en": "Bedanya 'Quantum Well' Dan 'Superlattice'?", "id": "Superlattice Adalah Susunan Periodik Quantum Well." },
  { "en": "Bedanya 'Direct Bandgap' Dan 'Indirect Bandgap'?", "id": "Direct Efisien Cahaya, Indirect Efisien Panas." },
  { "en": "Bedanya 'Efek Seebeck' Dan 'Efek Peltier'?", "id": "Seebeck Suhu Ke Tegangan, Peltier Tegangan Ke Suhu." },
  { "en": "Bedanya 'Magnetoresistance' Dan 'Giant Magnetoresistance (GMR)'?", "id": "GMR Perubahan Resistansi Yang Jauh Lebih Besar." },
  { "en": "Bedanya 'Ferromagnetism' Dan 'Antiferromagnetism'?", "id": "Antiferromagnetism Momen Magnetik Tetangga Berlawanan." },
  { "en": "Bedanya 'Ferrimagnetism' Dan 'Ferromagnetism'?", "id": "Ferrimagnetism Momen Berlawanan Tidak Sama Besar." },
  { "en": "Bedanya 'Superkonduktor Tipe I' Dan 'Tipe II'?", "id": "Tipe II Punya Dua Medan Kritis." },
  { "en": "Bedanya 'Efek Meissner' Dan 'Diamagnetisme Sempurna'?", "id": "Efek Meissner Mengeluarkan Fluks, Karakteristik Superkonduktor." },
  { "en": "Bedanya 'Cooper Pair' Dan 'Elektron Biasa'?", "id": "Cooper Pair Pasangan Elektron Penyebab Superkonduktivitas." },
  { "en": "Bedanya 'BCS Theory' Dan 'High-Temperature Superconductivity'?", "id": "Teori BCS Tidak Menjelaskan Superkonduktor Suhu Tinggi." },
  { "en": "Bedanya 'SQUID (Superconducting Quantum Interference Device)' Dan 'Magnetometer Biasa'?", "id": "SQUID Sangat Sensitif, Dapat Deteksi Medan Magnet Otak." },
  { "en": "Bedanya 'Liquid Crystal Display (LCD)' Dan 'Plasma Display'?", "id": "Plasma Hasilkan Cahaya Sendiri, LCD Butuh Backlight." },
  { "en": "Bedanya 'OLED' Dan 'QLED (Quantum Dot LED)'?", "id": "QLED Gunakan Quantum Dot Untuk Tingkatkan Warna LCD." },
  { "en": "Bedanya 'MicroLED' Dan 'OLED'?", "id": "MicroLED Anorganik, Lebih Terang Dan Awet Dari OLED." },
  { "en": "Bedanya 'E-Ink (Electronic Ink)' Dan 'LCD'?", "id": "E-Ink Bistabil, Hanya Butuh Daya Saat Berubah." },
  { "en": "Bedanya 'Capacitive Touchscreen' Dan 'Resistive Touchscreen'?", "id": "Capacitive Lebih Sensitif, Resistive Butuh Tekanan." },
  { "en": "Bedanya 'Surface Acoustic Wave (SAW) Touchscreen' Dan 'Infrared Touchscreen'?", "id": "Keduanya Deteksi Gangguan Gelombang Di Permukaan." },
  { "en": "Bedanya 'Haptic Feedback' Dan 'Vibrasi Biasa'?", "id": "Haptic Lebih Canggih, Ciptakan Sensasi Sentuhan." },
  { "en": "Bedanya 'MEMS Accelerometer' Dan 'MEMS Gyroscope'?", "id": "Keduanya Sensor Inersia Berbasis Teknologi MEMS." },
  { "en": "Bedanya 'Piezoelectric' Dan 'Piezoresistive' Effect?", "id": "Piezoelectric Hasilkan Tegangan, Piezoresistive Ubah Resistansi." },
  { "en": "Bedanya 'Digital Micromirror Device (DMD)' Dan 'Liquid Crystal on Silicon (LCoS)'?", "id": "Keduanya Teknologi Proyektor, DMD Gunakan Cermin Mikro." },
  { "en": "Bedanya 'Inkjet Printer' Dan 'Laser Printer'?", "id": "Inkjet Semprotkan Tinta, Laser Gunakan Toner Dan Pemanas." },
  { "en": "Bedanya '3D Printing FDM (Fused Deposition Modeling)' Dan 'SLA (Stereolithography)'?", "id": "FDM Lelehkan Plastik, SLA Gunakan Resin Dan UV." },
  { "en": "Bedanya 'CNC Milling' Dan '3D Printing'?", "id": "Milling Subtraktif (Membuang), 3D Printing Aditif (Menambah)." },
  { "en": "Bedanya 'Hard Drive (HDD)' Dan 'Solid-State Drive (SSD)'?", "id": "HDD Gunakan Piringan Mekanis, SSD Gunakan Flash." },
  { "en": "Apa Bedanya 'Penjumlah Carry-Save' Dan 'Carry-Lookahead'?", "id": "Carry-Save Tunda Propagasi Carry Hingga Akhir." },
  { "en": "Bedanya 'Pohon Wallace' Dan 'Pengali Dadda'?", "id": "Keduanya Pengali Cepat, Dadda Sedikit Lebih Optimal." },
  { "en": "Bedanya 'Sinkronizer' Dan 'FIFO (First-In, First-Out)'?", "id": "Sinkronizer Transfer Bit Tunggal, FIFO Kumpulan Data." },
  { "en": "Bedanya 'Pompa Muatan (Charge Pump)' Dan 'Konverter Boost'?", "id": "Pompa Muatan Gunakan Kapasitor, Boost Gunakan Induktor." },
  { "en": "Bedanya 'Referensi Bandgap' Dan 'Regulator Tegangan'?", "id": "Bandgap Hasilkan Referensi Stabil, Regulator Atur Output." },
  { "en": "Bedanya 'Komponen Simetris' Dan 'Transformasi Clarke'?", "id": "Keduanya Ubah Tiga Fasa, Beda Kerangka Acuan." },
  { "en": "Bedanya 'Transformasi Park' Dan 'Transformasi Clarke'?", "id": "Park Ubah Ke Kerangka Berputar, Clarke Ke Stasioner." },
  { "en": "Bedanya 'Mesin Boltzmann' Dan 'Jaringan Hopfield'?", "id": "Mesin Boltzmann Stokastik, Hopfield Deterministik." },
  { "en": "Bedanya 'Autoencoder' Dan 'PCA (Principal Component Analysis)'?", "id": "Autoencoder Dapat Menangkap Hubungan Non-Linier." },
  { "en": "Bedanya 'Transfer Learning' Dan 'Fine-Tuning'?", "id": "Fine-Tuning Adalah Bagian Dari Proses Transfer Learning." },
  { "en": "Bedanya 'Pertukaran Kunci Diffie-Hellman' Dan 'Enkripsi RSA'?", "id": "Diffie-Hellman Untuk Pertukaran Kunci, RSA Untuk Enkripsi." },
  { "en": "Bedanya 'MAC (Message Authentication Code)' Dan 'Tanda Tangan Digital'?", "id": "MAC Gunakan Kunci Simetris, Tanda Tangan Asimetris." },
  { "en": "Bedanya 'Phong Shading' Dan 'Gouraud Shading'?", "id": "Phong Interpolasi Normal, Gouraud Interpolasi Warna." },
  { "en": "Bedanya 'Z-buffering' Dan 'Algoritma Pelukis'?", "id": "Z-buffering Lebih Efisien, Tidak Perlu Sorting." },
  { "en": "Bedanya 'CDN (Content Distribution Network)' Dan 'Jaringan P2P (Peer-to-Peer)'?", "id": "CDN Tersentralisasi, P2P Terdesentralisasi." },
  { "en": "Bedanya 'BGP (Border Gateway Protocol)' Dan 'OSPF (Open Shortest Path First)'?", "id": "BGP Berbasis Kebijakan, OSPF Berbasis Biaya." },
  { "en": "Bedanya 'SOA (Service-Oriented Architecture)' Dan 'Microservices'?", "id": "Microservices Lebih Terpisah Dan Independen Daripada SOA." },
  { "en": "Bedanya 'Event Sourcing' Dan 'CRUD (Create, Read, Update, Delete)'?", "id": "Event Sourcing Simpan Perubahan, CRUD Simpan Keadaan Akhir." },
  { "en": "Bedanya 'Pembobotan-A' Dan 'Pembobotan-C'?", "id": "A Meniru Pendengaran Manusia, C Untuk Puncak." },
  { "en": "Bedanya 'Supremasi Kuantum' Dan 'Keuntungan Kuantum'?", "id": "Supremasi Tugas Abstrak, Keuntungan Masalah Praktis." },
  { "en": "Bedanya 'Qubit Superkonduktor' Dan 'Ion Terperangkap'?", "id": "Keduanya Platform Fisik Untuk Komputasi Kuantum." },
  { "en": "Bedanya 'EDA (Electronic Design Automation)' Dan 'CAD (Computer-Aided Design)'?", "id": "EDA Adalah CAD Khusus Untuk Desain Elektronik." },
  { "en": "Bedanya 'Format GDSII' Dan 'OASIS'?", "id": "OASIS Format Lebih Modern Dan Efisien Dari GDSII." },
  { "en": "Bedanya 'RTL (Register-Transfer Level)' Dan 'Level Gerbang'?", "id": "RTL Abstraksi Lebih Tinggi, Fokus Pada Transfer Data." },
  { "en": "Bedanya 'Simulasi SPICE' Dan 'Simulasi RTL'?", "id": "SPICE Level Transistor (Analog), RTL Level Digital." },
  { "en": "Bedanya 'Model IBIS' Dan 'Model SPICE'?", "id": "IBIS Untuk Integritas Sinyal, SPICE Untuk Detail Sirkuit." },
  { "en": "Bedanya 'Yield' Dan 'Reliability'?", "id": "Yield Persentase Chip Baik, Reliability Kinerja Seiring Waktu." },
  { "en": "Bedanya 'Infant Mortality' Dan 'Wear-out'?", "id": "Infant Mortality Kegagalan Awal, Wear-out Akhir Umur." },
  { "en": "Bedanya 'Kurva Bak Mandi (Bathtub)' Dan 'MTTF'?", "id": "Kurva Bak Mandi Menunjukkan Tiga Fase Kegagalan." },
  { "en": "Bedanya 'Accelerated Life Testing' Dan 'Burn-in'?", "id": "Accelerated Prediksi Umur, Burn-in Saring Kegagalan Awal." },
  { "en": "Bedanya 'Latch' Dan 'Register'?", "id": "Register Dikontrol Tepi Clock, Latch Level Clock." },
  { "en": "Bedanya 'One-hot' Dan 'Termometer' Code?", "id": "Termometer Urutan Satu, One-hot Satu Aktif." },
  { "en": "Bedanya 'Barrel Shifter' Dan 'Shift Register'?", "id": "Barrel Shifter Geser Banyak Bit Dalam Satu Siklus." },
  { "en": "Bedanya 'ALU (Arithmetic Logic Unit)' Dan 'Multiplier'?", "id": "Multiplier Adalah Bagian Khusus Dalam ALU." },
  { "en": "Bedanya 'Content-Addressable Memory (CAM)' Dan 'RAM'?", "id": "CAM Cari Berdasar Konten, RAM Berdasar Alamat." },
  { "en": "Bedanya 'Ternary CAM (TCAM)' Dan 'Binary CAM'?", "id": "TCAM Punya Keadaan 'Don't Care'." },
  { "en": "Bedanya 'Finite State Machine (FSM)' Dan 'Pushdown Automata'?", "id": "Pushdown Automata Punya Stack (Memori)." },
  { "en": "Bedanya 'Formal Equivalence Checking' Dan 'Simulasi'?", "id": "Formal Buktikan Ekuivalensi, Simulasi Verifikasi Sampel." },
  { "en": "Bedanya 'Induksi Matematis' Dan 'Deduksi'?", "id": "Induksi Dari Khusus Ke Umum, Deduksi Sebaliknya." },
  { "en": "Bedanya 'Teorema Bayes' Dan 'Probabilitas Kondisional'?", "id": "Teorema Bayes Membalikkan Probabilitas Kondisional." },
  { "en": "Bedanya 'Kovarians' Dan 'Kontravarians' Dalam Tensor?", "id": "Transformasi Vektor Berbeda Di Bawah Perubahan Basis." },
  { "en": "Bedanya 'Metrik Riemann' Dan 'Metrik Euklides'?", "id": "Riemann Untuk Ruang Melengkung, Euklides Ruang Datar." },
  { "en": "Bedanya 'Geometri Diferensial' Dan 'Geometri Aljabar'?", "id": "Diferensial Gunakan Kalkulus, Aljabar Gunakan Polinomial." },
  { "en": "Bedanya 'Topologi' Dan 'Geometri'?", "id": "Topologi Studi Sifat Invarian Di Bawah Deformasi." },
  { "en": "Bedanya 'Ruang Hilbert' Dan 'Ruang Banach'?", "id": "Ruang Hilbert Punya Produk Skalar (Inner Product)." },
  { "en": "Bedanya 'Transformasi Integral' Dan 'Diferensial'?", "id": "Integral Ubah Domain, Diferensial Ukur Perubahan." },
  { "en": "Bedanya 'Fungsi Green' Dan 'Solusi Fundamental'?", "id": "Keduanya Alat Untuk Menyelesaikan Persamaan Diferensial." },
  { "en": "Bedanya 'Prinsip Variasi' Dan 'Hukum Newton'?", "id": "Prinsip Variasi Berbasis Energi (Lagrangian, Hamiltonian)." },
  { "en": "Bedanya 'Mekanika Lagrangian' Dan 'Hamiltonian'?", "id": "Hamiltonian Gunakan Momentum, Lagrangian Gunakan Kecepatan." },
  { "en": "Bedanya 'Ruang Fasa' Dan 'Ruang Konfigurasi'?", "id": "Ruang Fasa Meliputi Posisi Dan Momentum." },
  { "en": "Bedanya 'Teorema Noether' Dan 'Hukum Konservasi'?", "id": "Teorema Noether Hubungkan Simetri Dengan Konservasi." },
  { "en": "Bedanya 'Simetri Gauge' Dan 'Simetri Global'?", "id": "Gauge Lokal, Global Berlaku Di Semua Titik." },
  { "en": "Bedanya 'Model Standar' Dan 'Teori Segala Sesuatu (TOE)'?", "id": "Model Standar Tidak Termasuk Gravitasi." },
  { "en": "Bedanya 'Gaya Elektromagnetik' Dan 'Gaya Nuklir Lemah'?", "id": "Elektromagnetik Jangkauan Tak Terbatas, Lemah Sangat Pendek." },
  { "en": "Bedanya 'Gaya Nuklir Kuat' Dan 'Elektromagnetik'?", "id": "Kuat Mengikat Quark, Jauh Lebih Kuat." },
  { "en": "Bedanya 'Gluon' Dan 'Foton'?", "id": "Gluon Bawa Gaya Kuat, Foton Bawa Elektromagnetik." },
  { "en": "Bedanya 'Boson W dan Z' Dan 'Gluon'?", "id": "Boson W/Z Bawa Gaya Lemah." },
  { "en": "Bedanya 'Higgs Boson' Dan 'Boson Gauge'?", "id": "Higgs Memberi Massa, Gauge Membawa Gaya." },
  { "en": "Bedanya 'Materi' Dan 'Antimateri'?", "id": "Antimateri Punya Muatan Dan Sifat Kuantum Berlawanan." },
  { "en": "Bedanya 'Pelanggaran CP' Dan 'Simetri CP'?", "id": "Pelanggaran CP Menjelaskan Dominasi Materi Atas Antimateri." },
  { "en": "Bedanya 'Inflasi Kosmik' Dan 'Ledakan Dahsyat (Big Bang)'?", "id": "Inflasi Periode Ekspansi Sangat Cepat Setelah Big Bang." },
  { "en": "Bedanya 'Radiasi Latar Belakang Kosmik (CMB)' Dan 'Cahaya Bintang'?", "id": "CMB Sisa Cahaya Dari Alam Semesta Awal." },
  { "en": "Bedanya 'Pergeseran Merah Kosmologis' Dan 'Doppler'?", "id": "Kosmologis Karena Ekspansi Ruang, Doppler Karena Gerak." },
  { "en": "Bedanya 'Lensa Gravitasi' Dan 'Lensa Optik'?", "id": "Lensa Gravitasi Pembelokan Cahaya Oleh Massa." },
  { "en": "Bedanya 'Horison Peristiwa' Dan 'Singularitas'?", "id": "Horison Batas Tak Bisa Kembali, Singularitas Titik Kepadatan." },
  { "en": "Bedanya 'Radiasi Hawking' Dan 'Radiasi Termal'?", "id": "Radiasi Hawking Dihasilkan Oleh Lubang Hitam." },
  { "en": "Bedanya 'String Theory' Dan 'Loop Quantum Gravity'?", "id": "Keduanya Kandidat Teori Gravitasi Kuantum." },
  { "en": "Bedanya 'Dimensi Ekstra' Dan 'Tiga Dimensi Spasial'?", "id": "Teori String Memprediksi Adanya Dimensi Ekstra." },
  { "en": "Bedanya 'Termodinamika' Dan 'Mekanika Statistik'?", "id": "Mekanika Statistik Memberikan Dasar Mikroskopis Termodinamika." },
  { "en": "Bedanya 'Ensemble Mikrokanonikal' Dan 'Kanonikal'?", "id": "Mikrokanonikal Energi Tetap, Kanonikal Suhu Tetap." },
  { "en": "Bedanya 'Statistik Maxwell-Boltzmann' Dan 'Bose-Einstein'?", "id": "Bose-Einstein Untuk Boson, Partikel Identik." },
  { "en": "Bedanya 'Statistik Bose-Einstein' Dan 'Fermi-Dirac'?", "id": "Fermi-Dirac Untuk Fermion, Patuhi Prinsip Eksklusi." },
  { "en": "Bedanya 'Kondensat Bose-Einstein' Dan 'Gas Biasa'?", "id": "Kondensat Keadaan Kuantum Makroskopik Pada Suhu Sangat Rendah." },
  { "en": "Bedanya 'Gas Ideal' Dan 'Gas Nyata'?", "id": "Gas Nyata Punya Interaksi Dan Volume Partikel." },
  { "en": "Bedanya 'Persamaan Van der Waals' Dan 'Hukum Gas Ideal'?", "id": "Van der Waals Memperbaiki Hukum Gas Ideal." },
  { "en": "Bedanya 'Entalpi' Dan 'Energi Dalam'?", "id": "Entalpi Termasuk Kerja Tekanan-Volume." },
  { "en": "Bedanya 'Energi Bebas Gibbs' Dan 'Helmholtz'?", "id": "Gibbs Tekanan Konstan, Helmholtz Volume Konstan." },
  { "en": "Bedanya 'Proses Reversibel' Dan 'Ireversibel'?", "id": "Reversibel Dapat Dibalikkan Tanpa Tinggalkan Jejak." },
  { "en": "Bedanya 'Hukum Pertama' Dan 'Kedua Termodinamika'?", "id": "Pertama Konservasi Energi, Kedua Arah Proses (Entropi)." },
  { "en": "Bedanya 'Efisiensi Carnot' Dan 'Efisiensi Aktual'?", "id": "Efisiensi Carnot Batas Maksimal Teoritis." },
  { "en": "Bedanya 'Siklus Otto' Dan 'Siklus Diesel'?", "id": "Otto Pembakaran Volume Konstan, Diesel Tekanan Konstan." },
  { "en": "Bedanya 'Siklus Rankine' Dan 'Siklus Brayton'?", "id": "Rankine Untuk Uap (Fasa Berubah), Brayton Untuk Gas." },
  { "en": "Bedanya 'Turbin Uap' Dan 'Turbin Gas'?", "id": "Turbin Uap Gunakan Uap Bertekanan, Turbin Gas Pembakaran." },
  { "en": "Bedanya 'Mesin Pembakaran Internal' Dan 'Eksternal'?", "id": "Internal Pembakaran Di Dalam, Eksternal Di Luar." },
  { "en": "Bedanya 'Heat Exchanger' Dan 'Boiler'?", "id": "Boiler Adalah Jenis Heat Exchanger Yang Mendidihkan Air." },
  { "en": "Bedanya 'Aliran Paralel' Dan 'Berlawanan Arah'?", "id": "Berlawanan Arah Punya Transfer Panas Lebih Efektif." },
  { "en": "Bedanya 'Konduktivitas Termal' Dan 'Difusivitas Termal'?", "id": "Difusivitas Seberapa Cepat Panas Menyebar." },
  { "en": "Bedanya 'Bilangan Biot' Dan 'Bilangan Fourier'?", "id": "Biot Resistansi Internal/Eksternal, Fourier Waktu." },
  { "en": "Bedanya 'Radiasi' Dan 'Iradiasi'?", "id": "Radiasi Yang Dipancarkan, Iradiasi Yang Diterima." },
  { "en": "Bedanya 'Faktor Pandang (View Factor)' Dan 'Emisivitas'?", "id": "Faktor Pandang Geometri, Emisivitas Sifat Material." },
  { "en": "Bedanya 'Hukum Beer-Lambert' Dan 'Hukum Stefan-Boltzmann'?", "id": "Beer-Lambert Atenuasi Dalam Medium." },
  { "en": "Bedanya 'Fluoresensi' Dan 'Fosforesensi'?", "id": "Fosforesensi Pancaran Tertunda, Berpendar Dalam Gelap." },
  { "en": "Bedanya 'Spektroskopi' Dan 'Spektrometri'?", "id": "Spektroskopi Studi, Spektrometri Pengukuran." },
  { "en": "Bedanya 'Spektroskopi Absorpsi' Dan 'Emisi'?", "id": "Absorpsi Ukur Penyerapan, Emisi Ukur Pancaran." },
  { "en": "Bedanya 'Spektroskopi Raman' Dan 'Inframerah (IR)'?", "id": "Raman Ukur Hamburan, IR Ukur Absorpsi Getaran." },
  { "en": "Bedanya 'NMR (Nuclear Magnetic Resonance)' Dan 'MRI'?", "id": "MRI Adalah Aplikasi Medis Dari Prinsip NMR." },
  { "en": "Apa Bedanya 'Spintronics' Dan 'Valleytronics'?", "id": "Spintronics Gunakan Spin, Valleytronics Gunakan Lembah (Valley)." },
  { "en": "Bedanya 'Memori Perubahan Fasa (PCM)' Dan 'Memori Flash'?", "id": "PCM Ubah Fasa Material, Flash Simpan Muatan." },
  { "en": "Bedanya 'Memristor' Dan 'Transistor'?", "id": "Memristor Ingat Resistansi, Transistor Sebagai Saklar/Penguat." },
  { "en": "Bedanya 'TFET (Tunnel Field-Effect Transistor)' Dan 'MOSFET'?", "id": "TFET Gunakan Penerowongan, Tegangan Lebih Rendah." },
  { "en": "Bedanya 'Kontrol Mode Geser (SMC)' Dan 'MRAC (Model Reference Adaptive Control)'?", "id": "SMC Sangat Robust, MRAC Adaptasi Terhadap Model." },
  { "en": "Bedanya 'Backstepping' Dan 'Umpan Balik Linierisasi'?", "id": "Keduanya Teknik Kontrol Non-Linier, Pendekatan Berbeda." },
  { "en": "Bedanya 'Coplanar Waveguide (CPW)' Dan 'Slotline'?", "id": "CPW Punya Konduktor Pusat, Slotline Hanya Celah." },
  { "en": "Bedanya 'Frequency Synthesizer' Dan 'VCO (Voltage-Controlled Oscillator)'?", "id": "Synthesizer Hasilkan Frekuensi Stabil, Gunakan VCO." },
  { "en": "Bedanya 'DDS (Direct Digital Synthesis)' Dan 'PLL (Phase-Locked Loop)'?", "id": "DDS Hasilkan Sinyal Digital, PLL Analog." },
  { "en": "Bedanya 'Fasor' Dan 'Sinor'?", "id": "Keduanya Istilah Yang Sama Untuk Representasi Kompleks." },
  { "en": "Bedanya 'Fault Ride Through (FRT)' Dan 'Proteksi Islanding'?", "id": "FRT Tetap Terhubung, Islanding Memutuskan." },
  { "en": "Bedanya 'PCC (Point of Common Coupling)' Dan 'Busbar'?", "id": "PCC Adalah Titik Koneksi Ke Jaringan Utilitas." },
  { "en": "Bedanya 'CNN (Convolutional Neural Network)' Dan 'GNN (Graph Neural Network)'?", "id": "CNN Untuk Grid (Gambar), GNN Untuk Graf." },
  { "en": "Bedanya 'Mekanisme Atensi' Dan 'Rekurensi'?", "id": "Atensi Fokus Pada Input, Rekurensi Lewatkan State." },
  { "en": "Bedanya 'RLHF (Reinforcement Learning from Human Feedback)' Dan 'RL Standar'?", "id": "RLHF Gunakan Umpan Balik Manusia Untuk Reward." },
  { "en": "Bedanya 'SISD (Single Instruction, Single Data)' Dan 'SIMD (Single Instruction, Multiple Data)'?", "id": "SISD Prosesor Skalar, SIMD Prosesor Vektor." },
  { "en": "Bedanya 'Prosesor Vektor' Dan 'Prosesor Skalar'?", "id": "Vektor Operasi Pada Array, Skalar Satu Data." },
  { "en": "Bedanya 'Keterkaitan Kuantum' Dan 'Superposisi'?", "id": "Superposisi Satu Qubit, Keterkaitan Banyak Qubit." },
  { "en": "Bedanya 'Dekoherensi Kuantum' Dan 'Pengukuran Kuantum'?", "id": "Pengukuran Menyebabkan Dekoherensi (Keruntuhan)." },
  { "en": "Bedanya 'REST (Representational State Transfer)' Dan 'SOAP (Simple Object Access Protocol)'?", "id": "REST Gunakan JSON/XML, SOAP Hanya XML." },
  { "en": "Bedanya 'IaaS (Infrastructure as a Service)' Dan 'Server Bare Metal'?", "id": "Bare Metal Tanpa Lapisan Virtualisasi, Kinerja Penuh." },
  { "en": "Bedanya 'EOG (Electrooculography)' Dan 'ERG (Electroretinography)'?", "id": "EOG Gerakan Mata, ERG Respon Retina." },
  { "en": "Bedanya 'CT Scan' Dan 'MRI' Dalam Fisika?", "id": "CT Gunakan Atenuasi Sinar-X, MRI Resonansi Nuklir." },
  { "en": "Bedanya 'XML (eXtensible Markup Language)' Dan 'HTML (Hypertext Markup Language)'?", "id": "XML Deskripsi Data, HTML Tampilan Halaman." },
  { "en": "Bedanya 'JSON (JavaScript Object Notation)' Dan 'YAML (YAML Ain't Markup Language)'?", "id": "YAML Dianggap Lebih Mudah Dibaca Manusia." },
  { "en": "Bedanya 'Markdown' Dan 'HTML'?", "id": "Markdown Sintaks Sederhana Yang Dikonversi Ke HTML." },
  { "en": "Bedanya 'SVG (Scalable Vector Graphics)' Dan 'PNG (Portable Network Graphics)'?", "id": "SVG Berbasis Vektor, PNG Berbasis Piksel." },
  { "en": "Bedanya 'JPEG' Dan 'PNG'?", "id": "JPEG Kompresi Lossy, PNG Lossless Dan Dukung Transparansi." },
  { "en": "Bedanya 'GIF (Graphics Interchange Format)' Dan 'PNG'?", "id": "GIF Dukung Animasi, PNG Kualitas Gambar Lebih Baik." },
  { "en": "Bedanya 'Lossy Compression' Dan 'Lossless Compression'?", "id": "Lossy Buang Data, Ukuran Lebih Kecil." },
  { "en": "Bedanya 'Bitrate' Dan 'Resolution'?", "id": "Bitrate Kualitas Data, Resolution Dimensi Gambar/Video." },
  { "en": "Bedanya 'Framerate' Dan 'Shutter Speed'?", "id": "Framerate Jumlah Gambar, Shutter Speed Durasi Paparan." },
  { "en": "Bedanya 'Interlaced Scan' Dan 'Progressive Scan'?", "id": "Progressive Tampilkan Seluruh Frame, Interlaced Setengah." },
  { "en": "Bedanya 'Chroma Subsampling' Dan 'Resolusi Penuh'?", "id": "Subsampling Kurangi Informasi Warna Untuk Kompresi." },
  { "en": "Bedanya 'Codec' Dan 'Container'?", "id": "Codec Kompresi Data, Container Gabungkan Data." },
  { "en": "Bedanya 'MP4' Dan 'MKV'?", "id": "MKV Container Lebih Fleksibel, MP4 Kompatibilitas Luas." },
  { "en": "Bedanya 'Transcoding' Dan 'Transmuxing'?", "id": "Transcoding Ubah Codec, Transmuxing Ubah Container." },
  { "en": "Bedanya 'Streaming' Dan 'Downloading'?", "id": "Streaming Putar Saat Terima, Downloading Tunggu Selesai." },
  { "en": "Bedanya 'HLS (HTTP Live Streaming)' Dan 'DASH (Dynamic Adaptive Streaming over HTTP)'?", "id": "Keduanya Protokol Streaming Adaptif, DASH Standar Industri." },
  { "en": "Bedanya 'Latency' Dan 'Bandwidth'?", "id": "Latency Waktu Tunda, Bandwidth Kapasitas Saluran." },
  { "en": "Bedanya 'Docker Image' Dan 'Docker Container'?", "id": "Image Template, Container Instansi Berjalan Dari Image." },
  { "en": "Bedanya 'Dockerfile' Dan 'Docker Compose'?", "id": "Dockerfile Bangun Satu Image, Compose Atur Banyak Container." },
  { "en": "Bedanya 'Kubernetes' Dan 'Docker Swarm'?", "id": "Kubernetes Lebih Kompleks Dan Kuat, Standar Industri." },
  { "en": "Bedanya 'Pod' Dan 'Container'?", "id": "Pod Unit Terkecil Kubernetes, Bisa Berisi Satu/Lebih Container." },
  { "en": "Bedanya 'Service' Dan 'Deployment' Di Kubernetes?", "id": "Deployment Atur Pod, Service Beri Akses Jaringan." },
  { "en": "Bedanya 'StatefulSet' Dan 'Deployment'?", "id": "StatefulSet Untuk Aplikasi Stateful, Punya Identitas Tetap." },
  { "en": "Bedanya 'ConfigMap' Dan 'Secret'?", "id": "ConfigMap Untuk Konfigurasi, Secret Untuk Data Rahasia." },
  { "en": "Bedanya 'Helm' Dan 'Kustomize'?", "id": "Keduanya Alat Manajemen Paket Untuk Kubernetes." },
  { "en": "Bedanya 'Service Mesh' Dan 'API Gateway'?", "id": "Mesh Komunikasi Internal, Gateway Komunikasi Eksternal." },
  { "en": "Bedanya 'Istio' Dan 'Linkerd'?", "id": "Keduanya Implementasi Service Mesh Populer." },
  { "en": "Bedanya 'Prometheus' Dan 'Grafana'?", "id": "Prometheus Kumpulkan Metrik, Grafana Visualisasikan Metrik." },
  { "en": "Bedanya 'Logging' Dan 'Tracing'?", "id": "Logging Catat Kejadian, Tracing Lacak Alur Permintaan." },
  { "en": "Bedanya 'Fluentd' Dan 'Logstash'?", "id": "Keduanya Alat Agregasi Log Populer." },
  { "en": "Bedanya 'Terraform' Dan 'Ansible'?", "id": "Terraform Provisioning, Ansible Konfigurasi." },
  { "en": "Bedanya 'Declarative' Dan 'Imperative' Infrastructure?", "id": "Declarative Deskripsi Keadaan, Imperative Deskripsi Langkah." },
  { "en": "Bedanya 'Git' Dan 'GitHub'?", "id": "Git Sistem Kontrol Versi, GitHub Platform Hosting." },
  { "en": "Bedanya 'Git Merge' Dan 'Git Rebase'?", "id": "Merge Gabungkan Sejarah, Rebase Tulis Ulang Sejarah." },
  { "en": "Bedanya 'Git Fetch' Dan 'Git Pull'?", "id": "Pull Adalah Fetch Diikuti Dengan Merge." },
  { "en": "Bedanya 'Git Reset' Dan 'Git Revert'?", "id": "Reset Hapus Commit, Revert Buat Commit Baru." },
  { "en": "Bedanya 'Git Tag' Dan 'Git Branch'?", "id": "Tag Penanda Titik, Branch Garis Pengembangan." },
  { "en": "Bedanya 'Continuous Integration (CI)' Dan 'Git Hooks'?", "id": "Hooks Skrip Lokal, CI Server Terpusat." },
  { "en": "Bedanya 'Waterfall Model' Dan 'V-Model'?", "id": "V-Model Menekankan Pengujian Di Setiap Tahap." },
  { "en": "Bedanya 'Scrum' Dan 'Extreme Programming (XP)'?", "id": "XP Punya Praktik Teknis Yang Sangat Spesifik." },
  { "en": "Bedanya 'User Story' Dan 'Use Case'?", "id": "User Story Dari Perspektif Pengguna, Use Case Interaksi." },
  { "en": "Bedanya 'Product Owner' Dan 'Scrum Master'?", "id": "Owner Atur Produk, Master Atur Proses Scrum." },
  { "en": "Bedanya 'Sprint' Dan 'Release'?", "id": "Sprint Iterasi Pengembangan, Release Pengiriman Produk." },
  { "en": "Bedanya 'Velocity' Dan 'Story Points'?", "id": "Velocity Jumlah Story Points Yang Selesai Per Sprint." },
  { "en": "Bedanya 'Burndown Chart' Dan 'Burnup Chart'?", "id": "Burndown Sisa Pekerjaan, Burnup Pekerjaan Selesai." },
  { "en": "Bedanya 'Definition of Done (DoD)' Dan 'Acceptance Criteria'?", "id": "DoD Umum Untuk Semua, Criteria Spesifik Per Story." },
  { "en": "Bedanya 'Gantt Chart' Dan 'PERT Chart'?", "id": "PERT Fokus Ketergantungan, Gantt Fokus Jadwal." },
  { "en": "Bedanya 'Critical Path Method (CPM)' Dan 'PERT'?", "id": "CPM Deterministik, PERT Probabilistik." },
  { "en": "Bedanya 'Scope Creep' Dan 'Gold Plating'?", "id": "Scope Creep Penambahan Tak Terkontrol, Gold Plating Penambahan Internal." },
  { "en": "Bedanya 'Risk' Dan 'Issue'?", "id": "Risk Potensi Masalah, Issue Masalah Yang Terjadi." },
  { "en": "Bedanya 'Kualitatif' Dan 'Kuantitatif' Risk Analysis?", "id": "Kualitatif Subjektif, Kuantitatif Numerik." },
  { "en": "Bedanya 'Stakeholder' Dan 'Shareholder'?", "id": "Stakeholder Pihak Berkepentingan, Shareholder Pemilik Saham." },
  { "en": "Bedanya 'Proyek' Dan 'Operasi'?", "id": "Proyek Sementara Dan Unik, Operasi Berkelanjutan." },
  { "en": "Bedanya 'Capital Expenditure (CapEx)' Dan 'Operational Expenditure (OpEx)'?", "id": "CapEx Aset, OpEx Biaya Operasional." },
  { "en": "Bedanya 'Return on Investment (ROI)' Dan 'Payback Period'?", "id": "ROI Persentase Keuntungan, Payback Waktu Kembali Modal." },
  { "en": "Bedanya 'Net Present Value (NPV)' Dan 'Internal Rate of Return (IRR)'?", "id": "NPV Nilai Uang Sekarang, IRR Tingkat Diskonto." },
  { "en": "Bedanya 'Fixed Cost' Dan 'Variable Cost'?", "id": "Fixed Tetap, Variable Berubah Sesuai Produksi." },
  { "en": "Bedanya 'Direct Cost' Dan 'Indirect Cost'?", "id": "Direct Langsung Terkait Produk, Indirect Tidak." },
  { "en": "Bedanya 'Depresiasi' Dan 'Amortisasi'?", "id": "Depresiasi Aset Berwujud, Amortisasi Aset Tak Berwujud." },
  { "en": "Bedanya 'Laporan Laba Rugi' Dan 'Neraca'?", "id": "Laba Rugi Kinerja, Neraca Posisi Keuangan." },
  { "en": "Bedanya 'Arus Kas' Dan 'Laba'?", "id": "Arus Kas Uang Masuk Keluar, Laba Akuntansi." },
  { "en": "Bedanya 'Aset' Dan 'Liabilitas'?", "id": "Aset Yang Dimiliki, Liabilitas Yang Diutang." },
  { "en": "Bedanya 'Ekuitas' Dan 'Aset'?", "id": "Ekuitas Adalah Aset Dikurangi Liabilitas." },
  { "en": "Bedanya 'Akun Debit' Dan 'Kredit'?", "id": "Debit Sisi Kiri, Kredit Sisi Kanan." },
  { "en": "Bedanya 'FIFO (First-In, First-Out)' Dan 'LIFO (Last-In, First-Out)' Inventory?", "id": "Metode Penilaian Persediaan, Beda Asumsi Aliran." },
  { "en": "Bedanya 'Bulls' Dan 'Bears' Di Pasar Saham?", "id": "Bulls Optimis Harga Naik, Bears Pesimis." },
  { "en": "Bedanya 'Saham' Dan 'Obligasi'?", "id": "Saham Kepemilikan, Obligasi Surat Utang." },
  { "en": "Bedanya 'Pasar Primer' Dan 'Pasar Sekunder'?", "id": "Primer Penjualan Awal (IPO), Sekunder Perdagangan." },
  { "en": "Bedanya 'Dividen' Dan 'Capital Gain'?", "id": "Dividen Bagi Laba, Capital Gain Kenaikan Harga." },
  { "en": "Bedanya 'Reksadana' Dan 'ETF (Exchange-Traded Fund)'?", "id": "ETF Diperdagangkan Seperti Saham, Reksadana Akhir Hari." },
  { "en": "Apa Bedanya 'Fonon' Dan 'Magnon'?", "id": "Fonon Kuantum Getaran Kisi, Magnon Kuantum Gelombang Spin." },
  { "en": "Bedanya 'Polaron' Dan 'Bipolaron'?", "id": "Bipolaron Pasangan Dua Polaron, Terikat Oleh Fonon." },
  { "en": "Bedanya 'Skyrmion' Dan 'Vortex' Dalam Magnetisme?", "id": "Skyrmion Adalah Pusaran Spin Dengan Topologi Khusus." },
  { "en": "Bedanya 'Metamaterial Indeks Negatif' Dan 'Material Konvensional'?", "id": "Indeks Negatif Membelokkan Cahaya Dengan Cara Berlawanan." },
  { "en": "Bedanya 'Teleportasi Kuantum' Dan 'Komunikasi Kuantum'?", "id": "Teleportasi Transfer Keadaan, Komunikasi Transfer Informasi." },
  { "en": "Bedanya 'Koreksi Kesalahan Kuantum' Dan 'Klasik'?", "id": "Kuantum Tidak Bisa Salin Qubit, Jauh Lebih Sulit." },
  { "en": "Bedanya 'State-Space' Dan 'Fungsi Transfer'?", "id": "State-Space Untuk Sistem MIMO, Fungsi Transfer SISO." },
  { "en": "Bedanya 'Stabilitas Lyapunov' Dan 'Stabilitas Popov'?", "id": "Popov Kriteria Stabilitas Untuk Sistem Non-Linier Tertentu." },
  { "en": "Bedanya 'Optogenetika' Dan 'Elektrofisiologi'?", "id": "Optogenetika Gunakan Cahaya, Elektrofisiologi Gunakan Listrik." },
  { "en": "Bedanya 'Biokompatibilitas' Dan 'Bioinertness'?", "id": "Biokompatibel Tidak Berbahaya, Bioinert Tidak Bereaksi." },
  { "en": "Bedanya 'Rekayasa Jaringan' Dan 'Obat Regeneratif'?", "id": "Rekayasa Jaringan Adalah Bagian Dari Obat Regeneratif." },
  { "en": "Bedanya 'SLAM' Dan 'Visual Odometry'?", "id": "SLAM Koreksi Peta, Visual Odometry Estimasi Gerak." },
  { "en": "Bedanya 'Perencanaan Jalur' Dan 'Perencanaan Gerak'?", "id": "Perencanaan Gerak Mempertimbangkan Dinamika Dan Waktu." },
  { "en": "Bedanya 'Compiler' Dan 'Transpiler'?", "id": "Transpiler Menerjemahkan Antar Bahasa Tingkat Tinggi." },
  { "en": "Bedanya 'Static Site Generator' Dan 'CMS (Content Management System)'?", "id": "Generator Buat File Statis, CMS Butuh Database." },
  { "en": "Bedanya 'ORM (Object-Relational Mapping)' Dan 'SQL (Structured Query Language) Mentah'?", "id": "ORM Abstraksi Objek, SQL Kueri Langsung." },
  { "en": "Bedanya 'Wavelet Transform' Dan 'STFT (Short-Time Fourier Transform)'?", "id": "Wavelet Punya Resolusi Waktu-Frekuensi Adaptif." },
  { "en": "Bedanya 'Distribusi Wigner-Ville' Dan 'Spektogram'?", "id": "Wigner-Ville Resolusi Tinggi, Tapi Ada Cross-terms." },
  { "en": "Bedanya 'Inverter Z-Source' Dan 'Inverter Sumber Tegangan'?", "id": "Z-Source Dapat Melakukan Buck Dan Boost Sekaligus." },
  { "en": "Bedanya 'Konverter Resonan Seri' Dan 'Paralel'?", "id": "Beda Dalam Konfigurasi Sirkuit Tangki Resonan LC." },
  { "en": "Bedanya 'Alamat IPv6' Dan 'IPv4'?", "id": "IPv6 128-bit, IPv4 32-bit." },
  { "en": "Bedanya 'OSPF' Dan 'EIGRP'?", "id": "EIGRP Milik Cisco, OSPF Standar Terbuka." },
  { "en": "Bedanya 'NAT64' Dan 'NAT44'?", "id": "NAT64 Mekanisme Transisi Antara Jaringan IPv6 Dan IPv4." },
  { "en": "Bedanya 'Entropi' Dan 'Entalpi' Dalam Teori Informasi?", "id": "Entropi Ukuran Ketidakpastian, Entalpi Jarang Digunakan." },
  { "en": "Bedanya 'Algoritma' Dan 'Heuristik'?", "id": "Algoritma Jaminan Solusi, Heuristik Pendekatan Cepat." },
  { "en": "Bedanya 'API (Application Programming Interface)' Dan 'Web Service'?", "id": "Web Service Adalah Jenis API Yang Diakses Lewat Jaringan." },
  { "en": "Bedanya 'DOM (Document Object Model)' Dan 'HTML'?", "id": "DOM Adalah Representasi Objek Dari HTML Di Memori." },
  { "en": "Bedanya 'CSS (Cascading Style Sheets)' Dan 'HTML'?", "id": "HTML Struktur, CSS Presentasi Dan Tampilan." },
  { "en": "Bedanya 'Selector CSS' Dan 'Properti'?", "id": "Selector Memilih Elemen, Properti Mengatur Gaya." },
  { "en": "Bedanya 'Flexbox' Dan 'Grid' CSS?", "id": "Flexbox Satu Dimensi, Grid Dua Dimensi." },
  { "en": "Bedanya 'REM' Dan 'EM'?", "id": "REM Relatif Terhadap Root, EM Relatif Terhadap Parent." },
  { "en": "Bedanya 'Class' Dan 'ID'?", "id": "Class Bisa Banyak, ID Harus Unik." },
  { "en": "Bedanya 'Pseudo-class' Dan 'Pseudo-element'?", "id": "Pseudo-class State Khusus, Pseudo-element Bagian Elemen." },
  { "en": "Bedanya 'Event Bubbling' Dan 'Event Capturing'?", "id": "Bubbling Dari Dalam Keluar, Capturing Dari Luar Kedalam." },
  { "en": "Bedanya 'Callback' Dan 'Promise'?", "id": "Promise Representasi Nilai Masa Depan, Hindari Callback Hell." },
  { "en": "Bedanya 'Promise' Dan 'Async/Await'?", "id": "Async/Await Sintaks Gula Di Atas Promise." },
  { "en": "Bedanya 'var', 'let', Dan 'const'?", "id": "Let Dan Const Punya Blok Scope, Var Function Scope." },
  { "en": "Bedanya 'Null' Dan 'Undefined'?", "id": "Null Nilai Kosong, Undefined Belum Diberi Nilai." },
  { "en": "Bedanya '== ' Dan '==='?", "id": "Tiga Sama Dengan Cek Tipe Dan Nilai." },
  { "en": "Bedanya 'localStorage' Dan 'sessionStorage'?", "id": "localStorage Bertahan, sessionStorage Hilang Saat Tab Ditutup." },
  { "en": "Bedanya 'Cookie' Dan 'localStorage'?", "id": "Cookie Dikirim Ke Server, localStorage Hanya Di Klien." },
  { "en": "Bedanya 'GET' Dan 'POST'?", "id": "GET Ambil Data, POST Kirim Data." },
  { "en": "Bedanya 'PUT' Dan 'PATCH'?", "id": "PUT Ganti Seluruhnya, PATCH Ganti Sebagian." },
  { "en": "Bedanya 'CORS (Cross-Origin Resource Sharing)' Dan 'Same-Origin Policy'?", "id": "CORS Mekanisme Untuk Melonggarkan Same-Origin Policy." },
  { "en": "Bedanya 'CSRF (Cross-Site Request Forgery)' Dan 'XSS (Cross-Site Scripting)'?", "id": "CSRF Palsukan Permintaan, XSS Suntikkan Skrip." },
  { "en": "Bedanya 'Webpack' Dan 'Babel'?", "id": "Webpack Bundler Modul, Babel Transpiler JavaScript." },
  { "en": "Bedanya 'Linting' Dan 'Formatting'?", "id": "Linting Cek Kesalahan, Formatting Rapikan Kode." },
  { "en": "Bedanya 'Tree Shaking' Dan 'Code Splitting'?", "id": "Tree Shaking Buang Kode Mati, Splitting Pecah Kode." },
  { "en": "Bedanya 'Server-Side Rendering (SSR)' Dan 'Static Site Generation (SSG)'?", "id": "SSR Render Per Permintaan, SSG Render Saat Build." },
  { "en": "Bedanya 'Single Page Application (SPA)' Dan 'Multi Page Application (MPA)'?", "id": "SPA Muat Sekali, MPA Muat Ulang Halaman." },
  { "en": "Bedanya 'Virtual DOM' Dan 'Real DOM'?", "id": "Virtual DOM Representasi Di Memori, Lebih Cepat." },
  { "en": "Bedanya 'State' Dan 'Props' Di React?", "id": "State Internal Komponen, Props Dari Luar." },
  { "en": "Bedanya 'Class Component' Dan 'Functional Component'?", "id": "Functional Component Dengan Hooks Lebih Modern." },
  { "en": "Bedanya 'Redux' Dan 'React Context'?", "id": "Redux Lebih Kuat Untuk Manajemen State Global." },
  { "en": "Bedanya 'Saga' Dan 'Thunk'?", "id": "Keduanya Middleware Redux, Saga Gunakan Generator." },
  { "en": "Bedanya 'SQL' Dan 'NoSQL'?", "id": "SQL Skema Tetap, NoSQL Skema Fleksibel." },
  { "en": "Bedanya 'PostgreSQL' Dan 'MySQL'?", "id": "PostgreSQL Lebih Kuat Untuk Tipe Data Kompleks." },
  { "en": "Bedanya 'MongoDB' Dan 'Redis'?", "id": "MongoDB Database Dokumen, Redis Key-Value Store." },
  { "en": "Bedanya 'Redis' Dan 'Memcached'?", "id": "Redis Punya Lebih Banyak Tipe Data Dan Fitur." },
  { "en": "Bedanya 'Database Index' Dan 'Full-Text Search'?", "id": "Full-Text Search Dioptimalkan Untuk Pencarian Teks." },
  { "en": "Bedanya 'Transaction' Dan 'Query'?", "id": "Transaksi Kumpulan Kueri Yang Atomik." },
  { "en": "Bedanya 'ACID' Dan 'BASE'?", "id": "ACID Konsistensi Kuat, BASE Ketersediaan Tinggi." },
  { "en": "Bedanya 'Normalisasi' Dan 'Denormalisasi'?", "id": "Normalisasi Kurangi Redundansi, Denormalisasi Tingkatkan Kinerja." },
  { "en": "Bedanya 'Sharding' Dan 'Partitioning'?", "id": "Sharding Jenis Partisi Horizontal Antar Server." },
  { "en": "Bedanya 'Hot Standby' Dan 'Cold Standby'?", "id": "Hot Siap Ambil Alih, Cold Butuh Waktu." },
  { "en": "Bedanya 'Active-Passive' Dan 'Active-Active'?", "id": "Active-Active Semua Bekerja, Active-Passive Satu Siaga." },
  { "en": "Bedanya 'Leader Election' Dan 'Quorum'?", "id": "Quorum Jumlah Minimum Node Untuk Operasi." },
  { "en": "Bedanya 'Concurrency Control' Dan 'Locking'?", "id": "Locking Adalah Salah Satu Teknik Concurrency Control." },
  { "en": "Bedanya 'Optimistic Locking' Dan 'Pessimistic Locking'?", "id": "Optimistic Cek Saat Commit, Pessimistic Kunci Sejak Awal." },
  { "en": "Bedanya 'Two-Phase Locking (2PL)' Dan 'Timestamp Ordering'?", "id": "Keduanya Teknik Kontrol Konkurensi." },
  { "en": "Bedanya 'Heap' Dan 'B-Tree'?", "id": "Heap Untuk Antrian Prioritas, B-Tree Untuk Indeks." },
  { "en": "Bedanya 'Hash Table' Dan 'Dictionary'?", "id": "Dictionary Implementasi Umum Dari Hash Table." },
  { "en": "Bedanya 'Set' Dan 'List'?", "id": "Set Unik Dan Tidak Terurut, List Boleh Duplikat." },
  { "en": "Bedanya 'Tuple' Dan 'List'?", "id": "Tuple Tidak Dapat Diubah (Immutable)." },
  { "en": "Bedanya 'Shallow Copy' Dan 'Deep Copy'?", "id": "Deep Salin Objek Bertingkat, Shallow Salin Referensi." },
  { "en": "Bedanya 'Imperative Programming' Dan 'Declarative Programming'?", "id": "Imperative Bagaimana, Declarative Apa." },
  { "en": "Bedanya 'Functional Programming' Dan 'Logic Programming'?", "id": "Fungsional Berbasis Fungsi, Logika Berbasis Fakta." },
  { "en": "Bedanya 'Tail Recursion' Dan 'Normal Recursion'?", "id": "Tail Recursion Dapat Dioptimalkan, Hindari Stack Overflow." },
  { "en": "Bedanya 'Monad' Dan 'Functor'?", "id": "Keduanya Konsep Fungsional, Monad Punya Aturan Tambahan." },
  { "en": "Bedanya 'Currying' Dan 'Partial Application'?", "id": "Currying Ubah Fungsi, Partial Terapkan Sebagian Argumen." },
  { "en": "Bedanya 'Type Class' Dan 'Interface'?", "id": "Type Class Mekanisme Polimorfisme Ad-hoc." },
  { "en": "Bedanya 'Garbage Collection Mark-and-Sweep' Dan 'Reference Counting'?", "id": "Mark-and-Sweep Atasi Siklus, Reference Counting Tidak." },
  { "en": "Bedanya 'Stack Overflow' Dan 'Heap Overflow'?", "id": "Stack Overflow Rekursi Dalam, Heap Alokasi Berlebih." },
  { "en": "Bedanya 'Buffer Overflow' Dan 'Integer Overflow'?", "id": "Buffer Tulis Lewat Batas, Integer Lewati Nilai Maks." },
  { "en": "Bedanya 'Endianness' Dan 'Alignment'?", "id": "Endianness Urutan Byte, Alignment Alamat Memori." },
  { "en": "Bedanya 'Process Virtual Machine' Dan 'System Virtual Machine'?", "id": "Proses Jalankan Satu Program, Sistem Jalankan OS." },
  { "en": "Bedanya 'JIT (Just-In-Time)' Dan 'AOT (Ahead-Of-Time)' Compilation?", "id": "JIT Saat Runtime, AOT Sebelum Eksekusi." },
  { "en": "Bedanya 'RISC' Dan 'CISC'?", "id": "RISC Instruksi Sederhana, CISC Instruksi Kompleks." },
  { "en": "Bedanya 'Pipelining' Dan 'Superscalar'?", "id": "Pipelining Tumpang Tindih Instruksi, Superscalar Eksekusi Paralel." },
  { "en": "Bedanya 'Branch Prediction' Dan 'Speculative Execution'?", "id": "Prediksi Tebak Cabang, Spekulatif Eksekusi Tebakan." },
  { "en": "Bedanya 'VLIW (Very Long Instruction Word)' Dan 'Superscalar'?", "id": "VLIW Paralelisme Statis, Superscalar Dinamis." },
  { "en": "Bedanya 'FPGA' Dan 'CPLD'?", "id": "FPGA Lebih Fleksibel Dan Kompleks, CPLD Deterministik." },
  { "en": "Bedanya 'SRAM' Dan 'Flip-Flop'?", "id": "Sel SRAM Dibuat Dari Beberapa Flip-Flop." },
  { "en": "Bedanya 'DRAM' Dan 'SDRAM'?", "id": "SDRAM Sinkron Dengan Clock Sistem, Lebih Cepat." },
  { "en": "Bedanya 'DDR3' Dan 'DDR4'?", "id": "DDR4 Punya Kecepatan Lebih Tinggi Dan Tegangan Lebih Rendah." },
  { "en": "Apa Bedanya 'Cairan Fermi' Dan 'Cairan Luttinger'?", "id": "Fermi Tiga Dimensi, Luttinger Satu Dimensi." },
  { "en": "Bedanya 'Efek Kondo' Dan 'Blokade Coulomb'?", "id": "Kondo Interaksi Spin, Blokade Interaksi Muatan." },
  { "en": "Bedanya 'Superfluiditas' Dan 'Superkonduktivitas'?", "id": "Superfluiditas Aliran Tanpa Viskositas, Superkonduktivitas Tanpa Resistansi." },
  { "en": "Bedanya 'Fonon' Dan 'Roton'?", "id": "Roton Adalah Eksitasi Spesifik Dalam Helium Superfluid." },
  { "en": "Bedanya 'Quantum Annealing' Dan 'Adiabatic Quantum Computing'?", "id": "Annealing Kasus Khusus Dari Komputasi Adiabatik." },
  { "en": "Bedanya 'VQE (Variational Quantum Eigensolver)' Dan 'QPE (Quantum Phase Estimation)'?", "id": "VQE Heuristik, QPE Jaminan Hasil Tepat." },
  { "en": "Bedanya 'Keadaan Bell' Dan 'Keadaan GHZ (Greenberger-Horne-Zeilinger)'?", "id": "Bell Keterkaitan Dua Qubit, GHZ Tiga Atau Lebih." },
  { "en": "Bedanya 'Kontrol Adaptif' Dan 'Kontrol Optimal'?", "id": "Adaptif Atasi Ketidakpastian, Optimal Cari Kinerja Terbaik." },
  { "en": "Bedanya 'Kontrol Stokastik' Dan 'Deterministik'?", "id": "Stokastik Memodelkan Noise, Deterministik Tidak." },
  { "en": "Bedanya 'Identifikasi Sistem' Dan 'Desain Berbasis Model'?", "id": "Identifikasi Buat Model, Desain Gunakan Model." },
  { "en": "Bedanya 'MEG (Magnetoencephalography)' Dan 'EEG (Electroencephalography)'?", "id": "MEG Ukur Medan Magnet, EEG Medan Listrik Otak." },
  { "en": "Bedanya 'fNIRS (Functional Near-Infrared Spectroscopy)' Dan 'fMRI'?", "id": "fNIRS Gunakan Cahaya, Portabel, Resolusi Spasial Rendah." },
  { "en": "Bedanya 'Parameter Denavit-Hartenberg (DH)' Dan 'Teori Sekrup'?", "id": "Keduanya Representasi Kinematika, Sekrup Lebih Modern." },
  { "en": "Bedanya 'Kalman Filter' Dan 'Extended Kalman Filter (EKF)'?", "id": "EKF Untuk Sistem Non-Linier, Gunakan Linierisasi." },
  { "en": "Bedanya 'DDD (Domain-Driven Design)' Dan 'TDD (Test-Driven Development)'?", "id": "DDD Desain Arsitektur, TDD Praktik Pengembangan." },
  { "en": "Bedanya 'BDD (Behavior-Driven Development)' Dan 'TDD'?", "id": "BDD Fokus Pada Perilaku, Gunakan Bahasa Bisnis." },
  { "en": "Bedanya 'Gibbs Sampling' Dan 'Metropolis-Hastings'?", "id": "Keduanya Algoritma MCMC, Gibbs Kasus Khusus." },
  { "en": "Bedanya 'DWT (Discrete Wavelet Transform)' Dan 'CWT (Continuous Wavelet Transform)'?", "id": "DWT Diskrit Dan Non-Redundan, CWT Kontinu." },
  { "en": "Bedanya 'Thyristor' Dan 'Dioda'?", "id": "Thyristor Dioda Terkendali, Butuh Pemicu Gerbang." },
  { "en": "Bedanya 'Konverter Buck' Dan 'Regulator Linier'?", "id": "Buck Jauh Lebih Efisien, Regulator Linier Sederhana." },
  { "en": "Bedanya 'Header IPv4' Dan 'Header IPv6'?", "id": "Header IPv6 Lebih Sederhana Dan Efisien." },
  { "en": "Bedanya 'Lapisan 2' Dan 'Lapisan 3' Model OSI?", "id": "Lapisan 2 Alamat Fisik (MAC), Lapisan 3 Logis (IP)." },
  { "en": "Bedanya 'Berpikir Prinsip Pertama' Dan 'Analogi'?", "id": "Prinsip Pertama Pecah Masalah, Analogi Bandingkan." },
  { "en": "Bedanya 'Penalaran Induktif' Dan 'Deduktif'?", "id": "Induktif Dari Khusus Ke Umum, Deduktif Sebaliknya." },
  { "en": "Bedanya 'API Gateway' Dan 'Load Balancer'?", "id": "Gateway Atur API, Load Balancer Sebar Beban." },
  { "en": "Bedanya 'Circuit Breaker' Dan 'Timeout'?", "id": "Timeout Untuk Satu Panggilan, Circuit Breaker Pola." },
  { "en": "Bedanya 'Rate Limiting' Dan 'Throttling'?", "id": "Keduanya Kontrol Laju, Implementasi Sedikit Berbeda." },
  { "en": "Bedanya 'Idempotency' Dan 'Atomicity'?", "id": "Idempotency Hasil Sama, Atomicity Semua Atau Tidak Sama Sekali." },
  { "en": "Bedanya 'ACID' Dan 'CAP Theorem'?", "id": "ACID Properti Transaksi, CAP Trade-off Sistem Terdistribusi." },
  { "en": "Bedanya 'Saga Pattern' Dan 'Two-Phase Commit'?", "id": "Saga Atasi Transaksi Terdistribusi Tanpa Mengunci." },
  { "en": "Bedanya 'CQRS (Command Query Responsibility Segregation)' Dan 'CRUD'?", "id": "CQRS Pisahkan Model Tulis Dan Baca." },
  { "en": "Bedanya 'Eventual Consistency' Dan 'Causal Consistency'?", "id": "Causal Lebih Kuat, Menjaga Urutan Sebab-Akibat." },
  { "en": "Bedanya 'Vector Clock' Dan 'Timestamp'?", "id": "Vector Clock Dapat Menangkap Hubungan Sebab-Akibat." },
  { "en": "Bedanya 'Paxos' Dan 'Zab (Zookeeper Atomic Broadcast)'?", "id": "Zab Dioptimalkan Untuk Kasus Penggunaan Zookeeper." },
  { "en": "Bedanya 'CRDT (Conflict-free Replicated Data Type)' Dan 'OT (Operational Transform)'?", "id": "Keduanya Untuk Kolaborasi Real-time, Pendekatan Berbeda." },
  { "en": "Bedanya 'Git' Dan 'Mercurial'?", "id": "Keduanya Sistem Kontrol Versi Terdistribusi (DVCS)." },
  { "en": "Bedanya 'Subversion' Dan 'CVS (Concurrent Versions System)'?", "id": "Subversion Dianggap Penerus CVS Yang Lebih Baik." },
  { "en": "Bedanya 'Monorepo' Dan 'Multirepo'?", "id": "Monorepo Satu Repositori Besar, Multirepo Banyak." },
  { "en": "Bedanya 'Trunk Based Development' Dan 'Git Flow'?", "id": "Trunk Based Lebih Sederhana, Langsung Ke Cabang Utama." },
  { "en": "Bedanya 'Feature Flag' Dan 'Branching'?", "id": "Flag Kontrol Fitur Saat Runtime, Branch Saat Compile." },
  { "en": "Bedanya 'SOLID' Dan 'GRASP' Principles?", "id": "Keduanya Panduan Desain Perangkat Lunak Berorientasi Objek." },
  { "en": "Bedanya 'Law of Demeter' Dan 'Encapsulation'?", "id": "Hukum Demeter Mendorong Loose Coupling." },
  { "en": "Bedanya 'Dependency Injection' Dan 'Service Locator'?", "id": "Keduanya Pola Inversion of Control (IoC)." },
  { "en": "Bedanya 'Design Pattern' Dan 'Architectural Pattern'?", "id": "Arsitektur Level Tinggi, Desain Level Rendah." },
  { "en": "Bedanya 'MVC (Model-View-Controller)' Dan 'MVP (Model-View-Presenter)'?", "id": "MVP Presenter Aktif, Controller MVC Pasif." },
  { "en": "Bedanya 'Hexagonal Architecture' Dan 'Layered Architecture'?", "id": "Hexagonal Fokus Pada Port Dan Adapter." },
  { "en": "Bedanya 'Code Smell' Dan 'Anti-Pattern'?", "id": "Smell Indikasi Masalah, Anti-Pattern Solusi Buruk." },
  { "en": "Bedanya 'Legacy Code' Dan 'Technical Debt'?", "id": "Legacy Code Sulit Diubah, Seringkali Punya Debt." },
  { "en": "Bedanya 'Cyclomatic Complexity' Dan 'Code Coverage'?", "id": "Complexity Ukur Kompleksitas, Coverage Ukur Pengujian." },
  { "en": "Bedanya 'Alpha Particle' Dan 'Helium Nucleus'?", "id": "Keduanya Sama, Inti Atom Helium." },
  { "en": "Bedanya 'Beta Particle' Dan 'Electron'?", "id": "Beta Particle Elektron Dari Peluruhan Nuklir." },
  { "en": "Bedanya 'Gamma Ray' Dan 'High-Energy Photon'?", "id": "Gamma Ray Foton Berenergi Sangat Tinggi." },
  { "en": "Bedanya 'Fission' Dan 'Spallation'?", "id": "Spallation Proses Pecah Inti Dengan Partikel Berenergi." },
  { "en": "Bedanya 'Ionization Chamber' Dan 'Proportional Counter'?", "id": "Proportional Counter Punya Penguatan Gas Internal." },
  { "en": "Bedanya 'Proportional Counter' Dan 'Geiger-Müller Counter'?", "id": "Geiger Beroperasi Pada Tegangan Lebih Tinggi, Avalanche." },
  { "en": "Bedanya 'Scintillator' Dan 'Semiconductor Detector'?", "id": "Scintillator Ubah Radiasi Jadi Cahaya, Semikonduktor Jadi Listrik." },
  { "en": "Bedanya 'Cherenkov Radiation' Dan 'Fluorescence'?", "id": "Cherenkov Dihasilkan Partikel Lebih Cepat Dari Cahaya." },
  { "en": "Bedanya 'Dosimeter' Dan 'Survey Meter'?", "id": "Dosimeter Ukur Dosis Kumulatif, Survey Meter Laju Dosis." },
  { "en": "Bedanya 'Absorbed Dose' Dan 'Effective Dose'?", "id": "Effective Memperhitungkan Sensitivitas Organ." },
  { "en": "Bedanya 'Stochastic Effects' Dan 'Deterministic Effects' of Radiation?", "id": "Stochastic Probabilistik (Kanker), Deterministic Ambang Batas." },
  { "en": "Bedanya 'Half-life' Dan 'Mean Lifetime'?", "id": "Mean Lifetime Sedikit Lebih Panjang Dari Half-life." },
  { "en": "Bedanya 'Secular Equilibrium' Dan 'Transient Equilibrium'?", "id": "Keduanya Kondisi Keseimbangan Radioaktif Induk-Anak." },
  { "en": "Bedanya 'Bragg Peak' Dan 'Stopping Power'?", "id": "Bragg Peak Adalah Puncak Dari Kurva Stopping Power." },
  { "en": "Bedanya 'Linear Energy Transfer (LET)' Dan 'Stopping Power'?", "id": "LET Energi Yang Didepositkan, Stopping Power Energi Yang Hilang." },
  { "en": "Bedanya 'X-ray' Dan 'Neutron Radiography'?", "id": "Neutron Sensitif Terhadap Elemen Ringan." },
  { "en": "Bedanya 'Computed Tomography (CT)' Dan 'Tomosynthesis'?", "id": "Tomosynthesis Hasilkan Gambar 3D Terbatas, CT Penuh." },
  { "en": "Bedanya 'Ultrasound Doppler' Dan 'B-mode'?", "id": "Doppler Ukur Aliran, B-mode Tampilkan Struktur." },
  { "en": "Bedanya 'Photodiode' Dan 'Photomultiplier Tube (PMT)'?", "id": "PMT Sangat Sensitif, Deteksi Foton Tunggal." },
  { "en": "Bedanya 'Charge-Coupled Device (CCD)' Dan 'CMOS Image Sensor'?", "id": "CMOS Integrasi Lebih Tinggi, Konsumsi Daya Rendah." },
  { "en": "Bedanya 'Bayer Filter' Dan 'Foveon Sensor'?", "id": "Bayer Pola Mosaik, Foveon Tumpukan Tiga Lapis." },
  { "en": "Bedanya 'Rolling Shutter' Dan 'Global Shutter'?", "id": "Global Abadikan Semua Piksel, Rolling Baris-per-baris." },
  { "en": "Bedanya 'Aperture' Dan 'F-number'?", "id": "F-number Adalah Rasio Focal Length Terhadap Aperture." },
  { "en": "Bedanya 'Focal Length' Dan 'Field of View'?", "id": "Focal Length Tentukan Field of View." },
  { "en": "Bedanya 'Depth of Field' Dan 'Depth of Focus'?", "id": "Field Di Sisi Objek, Focus Di Sisi Sensor." },
  { "en": "Bedanya 'Bokeh' Dan 'Depth of Field'?", "id": "Bokeh Kualitas Estetis Area Buram." },
  { "en": "Bedanya 'Chromatic Aberration' Dan 'Spherical Aberration'?", "id": "Chromatic Terkait Warna, Spherical Terkait Bentuk Lensa." },
  { "en": "Bedanya 'Diffraction' Dan 'Distortion'?", "id": "Diffraction Batas Fisik, Distortion Cacat Lensa." },
  { "en": "Bedanya 'Vignetting' Dan 'Lens Flare'?", "id": "Vignetting Gelap Di Sudut, Flare Pantulan Cahaya." },
  { "en": "Bedanya 'White Balance' Dan 'Color Temperature'?", "id": "White Balance Menyesuaikan Gambar Untuk Color Temperature." },
  { "en": "Bedanya 'ISO' Dan 'Gain'?", "id": "ISO Standar Sensitivitas, Gain Penguatan Sinyal." },
  { "en": "Bedanya 'Histogram' Dan 'Waveform Monitor'?", "id": "Histogram Distribusi Kecerahan, Waveform Kecerahan Spasial." },
  { "en": "Bedanya 'Vectorscope' Dan 'Histogram'?", "id": "Vectorscope Tampilkan Informasi Rona Dan Saturasi Warna." },
  { "en": "Bedanya 'Look-Up Table (LUT)' Dan 'Color Profile'?", "id": "LUT Transformasi Warna, Profile Deskripsi Ruang Warna." },
  { "en": "Bedanya 'Rec. 709' Dan 'Rec. 2020'?", "id": "Rec. 2020 Ruang Warna Jauh Lebih Luas Untuk UHD." },
  { "en": "Bedanya 'SDR (Standard Dynamic Range)' Dan 'HLG (Hybrid Log-Gamma)'?", "id": "HLG Format HDR Yang Kompatibel Dengan Layar SDR." },
  { "en": "Bedanya 'Dolby Vision' Dan 'HDR10'?", "id": "Dolby Vision Gunakan Metadata Dinamis, HDR10 Statis." },
  { "en": "Bedanya 'NTSC' Dan 'PAL'?", "id": "Standar Televisi Analog, Beda Framerate Dan Resolusi." },
  { "en": "Bedanya 'ATSC' Dan 'DVB-T'?", "id": "Keduanya Standar Televisi Digital Terestrial." },
  { "en": "Bedanya 'Cable Modem' Dan 'DSL Modem'?", "id": "Cable Gunakan Jaringan TV Kabel, DSL Jaringan Telepon." },
  { "en": "Bedanya 'FTTH (Fiber to the Home)' Dan 'FTTC (Fiber to the Curb)'?", "id": "FTTH Serat Optik Sampai Rumah, FTTC Sampai Kabinet." },
  { "en": "Bedanya 'PON (Passive Optical Network)' Dan 'Active Optical Network'?", "id": "PON Gunakan Splitter Pasif, Lebih Murah." },
  { "en": "Bedanya 'DOCSIS' Dan 'Ethernet'?", "id": "DOCSIS Standar Data Lewat Kabel TV." },
  { "en": "Bedanya 'Wi-Fi' Dan 'Li-Fi'?", "id": "Li-Fi Gunakan Cahaya Terlihat Untuk Transmisi Data." },
  { "en": "Bedanya 'Bluetooth' Dan 'Zigbee'?", "id": "Zigbee Untuk Jaringan Mesh Konsumsi Daya Rendah." },
  { "en": "Bedanya 'Zigbee' Dan 'Z-Wave'?", "id": "Keduanya Protokol Jaringan Mesh Untuk Rumah Pintar." },
  { "en": "Bedanya 'IoT (Internet of Things)' Dan 'WoT (Web of Things)'?", "id": "WoT Integrasikan Perangkat IoT Ke Dalam Arsitektur Web." },
  { "en": "Bedanya 'SoC (System-on-Chip)' Dan 'SiP (System-in-Package)'?", "id": "SoC Integrasi Di Chip Tunggal, SiP Di Paket Tunggal." },
  { "en": "Apa Bedanya 'Teori String' Dan 'Teori-M'?", "id": "Teori-M Menyatukan Lima Teori String Yang Berbeda." },
  { "en": "Bedanya 'Materi Gelap' Dan 'Energi Gelap'?", "id": "Materi Gelap Tarik Gravitasi, Energi Gelap Dorong Ekspansi." },
  { "en": "Bedanya 'Lubang Hitam' Dan 'Lubang Putih'?", "id": "Lubang Hitam Tarik Materi, Lubang Putih Hipotesis Lontarkan." },
  { "en": "Bedanya 'Relativitas Umum' Dan 'Khusus'?", "id": "Umum Termasuk Gravitasi, Khusus Tidak." },
  { "en": "Bedanya 'EMD (Empirical Mode Decomposition)' Dan 'VMD (Variational Mode Decomposition)'?", "id": "VMD Punya Dasar Matematis Yang Lebih Kuat." },
  { "en": "Bedanya 'ICA (Independent Component Analysis)' Dan 'PCA (Principal Component Analysis)'?", "id": "ICA Cari Komponen Independen, PCA Ortogonal." },
  { "en": "Bedanya 'Matched Filter' Dan 'Filter Wiener'?", "id": "Matched Maksimalkan SNR, Wiener Minimalkan Error." },
  { "en": "Bedanya 'Stabilitas Lyapunov' Dan 'Stabilitas Eksponensial'?", "id": "Eksponensial Lebih Kuat, Konvergen Dengan Laju Eksponensial." },
  { "en": "Bedanya 'Kontroler PID' Dan 'PID Orde Fraksional'?", "id": "Orde Fraksional Gunakan Turunan Dan Integral Pecahan." },
  { "en": "Bedanya 'Dinamika Maju' Dan 'Dinamika Mundur'?", "id": "Maju Hitung Gerak Dari Torsi, Mundur Sebaliknya." },
  { "en": "Bedanya 'Kalkulus Lambda' Dan 'Kalkulus Pi'?", "id": "Lambda Untuk Komputasi, Pi Untuk Konkurensi." },
  { "en": "Bedanya 'Teori Tipe' Dan 'Teori Himpunan'?", "id": "Keduanya Dasar Matematika, Tipe Punya Aturan Ketat." },
  { "en": "Bedanya 'FinFET' Dan 'Nanowire FET'?", "id": "Nanowire Adalah Evolusi Dari FinFET (Gate-All-Around)." },
  { "en": "Bedanya 'Dielektrik High-K' Dan 'Silikon Dioksida'?", "id": "High-K Kurangi Arus Bocor Gerbang." },
  { "en": "Bedanya 'Interkoneksi Tembaga' Dan 'Aluminium'?", "id": "Tembaga Punya Konduktivitas Lebih Baik Dari Aluminium." },
  { "en": "Bedanya 'Radio Kognitif' Dan 'Radio Dapat Dikonfigurasi Ulang'?", "id": "Radio Kognitif Sadar Lingkungan Dan Belajar." },
  { "en": "Bedanya 'VLC (Visible Light Communication)' Dan 'Komunikasi RF (Radio Frequency)'?", "id": "VLC Gunakan Cahaya, RF Gunakan Gelombang Radio." },
  { "en": "Bedanya 'Pelepasan Beban' Dan 'Pelepasan Pembangkit'?", "id": "Pelepasan Beban Padamkan Pelanggan, Pembangkit Hentikan Generator." },
  { "en": "Bedanya 'Perangkat FACTS' Dan 'Perangkat Custom Power'?", "id": "FACTS Di Transmisi, Custom Power Di Distribusi." },
  { "en": "Bedanya 'QFT (Quantum Fourier Transform)' Dan 'FFT (Fast Fourier Transform)' Klasik?", "id": "QFT Beroperasi Pada Amplitudo Kuantum, Sangat Cepat." },
  { "en": "Bedanya 'Quantum Annealer' Dan 'Komputer Kuantum Universal'?", "id": "Annealer Khusus Optimisasi, Universal Untuk Umum." },
  { "en": "Bedanya 'Bahan Amorf' Dan 'Polikristalin'?", "id": "Amorf Tanpa Aturan, Polikristalin Butiran Kristal Acak." },
  { "en": "Bedanya 'Cacat Titik' Dan 'Cacat Garis (Dislokasi)'?", "id": "Cacat Titik Atom Tunggal, Garis Deretan Atom." },
  { "en": "Bedanya 'Dither' Dan 'Error Kuantisasi'?", "id": "Dither Noise Tambahan Untuk Mengurangi Distorsi Kuantisasi." },
  { "en": "Bedanya 'Loudness War' Dan 'Rentang Dinamis'?", "id": "Loudness War Mengorbankan Rentang Dinamis." },
  { "en": "Bedanya 'ASCII (American Standard Code for Information Interchange)' Dan 'Unicode'?", "id": "Unicode Standar Universal, ASCII Terbatas." },
  { "en": "Bedanya 'UTF-8' Dan 'UTF-16'?", "id": "UTF-8 Gunakan Panjang Bervariasi, Kompatibel ASCII." },
  { "en": "Bedanya 'Floating Point' Dan 'Integer'?", "id": "Floating Point Untuk Bilangan Desimal, Integer Bulat." },
  { "en": "Bedanya 'Sign-Magnitude' Dan 'Two's Complement'?", "id": "Two's Complement Standar Untuk Representasi Bilangan Bertanda." },
  { "en": "Bedanya 'Overflow' Dan 'Underflow'?", "id": "Overflow Lewati Batas Atas, Underflow Batas Bawah." },
  { "en": "Bedanya 'Precision' Dan 'Recall'?", "id": "Precision Akurasi Positif, Recall Kelengkapan Positif." },
  { "en": "Bedanya 'ROC Curve' Dan 'Precision-Recall Curve'?", "id": "ROC Untuk Kelas Seimbang, PR Untuk Tidak Seimbang." },
  { "en": "Bedanya 'Cross-Entropy Loss' Dan 'Mean Squared Error (MSE)'?", "id": "Cross-Entropy Untuk Klasifikasi, MSE Untuk Regresi." },
  { "en": "Bedanya 'Optimizer Adam' Dan 'SGD (Stochastic Gradient Descent)'?", "id": "Adam Gabungkan Momentum Dan Laju Belajar Adaptif." },
  { "en": "Bedanya 'Learning Rate' Dan 'Batch Size'?", "id": "Learning Rate Ukuran Langkah, Batch Size Jumlah Sampel." },
  { "en": "Bedanya 'Epoch' Dan 'Iteration'?", "id": "Epoch Lewati Seluruh Data, Iteration Satu Batch." },
  { "en": "Bedanya 'Vanishing Gradient' Dan 'Exploding Gradient'?", "id": "Vanishing Gradien Mendekati Nol, Exploding Sangat Besar." },
  { "en": "Bedanya 'Regularization' Dan 'Normalization'?", "id": "Regularisasi Cegah Overfitting, Normalisasi Skala Data." },
  { "en": "Bedanya 'L1 Regularization' Dan 'L2 Regularization'?", "id": "L1 Mendorong Sparsity, L2 Mendorong Bobot Kecil." },
  { "en": "Bedanya 'Dropout' Dan 'Batch Normalization'?", "id": "Dropout Regularisasi, Batch Norm Percepat Pelatihan." },
  { "en": "Bedanya 'Convolution' Dan 'Pooling'?", "id": "Convolution Ekstraksi Fitur, Pooling Kurangi Dimensi." },
  { "en": "Bedanya 'Padding 'Same'' Dan ''Valid''?", "id": "Same Ukuran Sama, Valid Ukuran Berkurang." },
  { "en": "Bedanya 'Stride' Dan 'Kernel Size'?", "id": "Stride Ukuran Langkah, Kernel Size Ukuran Filter." },
  { "en": "Bedanya 'Activation Function' Dan 'Softmax'?", "id": "Softmax Fungsi Aktivasi Khusus Untuk Output Klasifikasi." },
  { "en": "Bedanya 'ReLU' Dan 'Sigmoid'?", "id": "ReLU Lebih Cepat, Hindari Vanishing Gradient." },
  { "en": "Bedanya 'Recurrent Neural Network (RNN)' Dan 'Feedforward Neural Network'?", "id": "RNN Punya Koneksi Mundur, Punya Memori." },
  { "en": "Bedanya 'LSTM (Long Short-Term Memory)' Dan 'GRU (Gated Recurrent Unit)'?", "id": "GRU Versi Lebih Sederhana Dari LSTM." },
  { "en": "Bedanya 'Encoder' Dan 'Decoder' Dalam Model Sekuens?", "id": "Encoder Proses Input, Decoder Hasilkan Output." },
  { "en": "Bedanya 'Word Embedding' Dan 'One-Hot Encoding'?", "id": "Embedding Representasi Padat, Tangkap Makna." },
  { "en": "Bedanya 'Word2Vec' Dan 'GloVe'?", "id": "Keduanya Algoritma Populer Untuk Word Embedding." },
  { "en": "Bedanya 'Transformer' Dan 'BERT'?", "id": "BERT Menggunakan Arsitektur Transformer Untuk Pemahaman Bahasa." },
  { "en": "Bedanya 'Reinforcement Learning' Dan 'Imitation Learning'?", "id": "Imitation Belajar Dari Contoh, Reinforcement Dari Coba-coba." },
  { "en": "Bedanya 'On-Policy' Dan 'Off-Policy' RL?", "id": "On-Policy Belajar Dari Aksi, Off-Policy Dari Aksi Lain." },
  { "en": "Bedanya 'Model-Based' Dan 'Model-Free' RL?", "id": "Model-Based Coba Pelajari Model Lingkungan." },
  { "en": "Bedanya 'Q-Learning' Dan 'SARSA'?", "id": "Q-Learning Off-Policy, SARSA On-Policy." },
  { "en": "Bedanya 'Policy' Dan 'Value Function'?", "id": "Policy Strategi Aksi, Value Function Estimasi Kebaikan." },
  { "en": "Bedanya 'Exploration' Dan 'Exploitation'?", "id": "Exploration Coba Hal Baru, Exploitation Gunakan Yang Terbaik." },
  { "en": "Bedanya 'Clustering' Dan 'Klasifikasi'?", "id": "Clustering Unsupervised, Klasifikasi Supervised." },
  { "en": "Bedanya 'Dimensionality Reduction' Dan 'Feature Selection'?", "id": "Reduction Ciptakan Fitur Baru, Selection Pilih Fitur." },
  { "en": "Bedanya 'Anomaly Detection' Dan 'Klasifikasi'?", "id": "Anomaly Fokus Pada Data Yang Jarang Terjadi." },
  { "en": "Bedanya 'Manifold Learning' Dan 'PCA'?", "id": "Manifold Dapat Menangkap Struktur Non-Linier." },
  { "en": "Bedanya 't-SNE' Dan 'PCA'?", "id": "t-SNE Untuk Visualisasi, PCA Untuk Reduksi Dimensi." },
  { "en": "Bedanya 'Linear Discriminant Analysis (LDA)' Dan 'PCA'?", "id": "LDA Supervised, Maksimalkan Pemisahan Kelas." },
  { "en": "Bedanya 'Bayesian Inference' Dan 'Frequentist Inference'?", "id": "Bayesian Beri Distribusi, Frequentist Beri Titik Estimasi." },
  { "en": "Bedanya 'Markov Chain Monte Carlo (MCMC)' Dan 'Gradient Descent'?", "id": "MCMC Untuk Sampling, Gradient Descent Untuk Optimisasi." },
  { "en": "Bedanya 'Bias' Dan 'Variance'?", "id": "Bias Error Asumsi, Variance Error Sensitivitas." },
  { "en": "Bedanya 'Ensemble Learning' Dan 'Single Model'?", "id": "Ensemble Gabungkan Banyak Model, Lebih Akurat." },
  { "en": "Bedanya 'Bagging' Dan 'Boosting'?", "id": "Bagging Paralel, Boosting Sekuensial." },
  { "en": "Bedanya 'Random Forest' Dan 'Gradient Boosting'?", "id": "Random Forest Bagging, Gradient Boosting Adalah Boosting." },
  { "en": "Bedanya 'XGBoost' Dan 'LightGBM'?", "id": "LightGBM Lebih Cepat, XGBoost Seringkali Lebih Akurat." },
  { "en": "Bedanya 'Hyperparameter' Dan 'Parameter'?", "id": "Hyperparameter Diatur Sebelum, Parameter Dipelajari Saat Pelatihan." },
  { "en": "Bedanya 'Grid Search' Dan 'Random Search'?", "id": "Random Search Seringkali Lebih Efisien Dari Grid Search." },
  { "en": "Bedanya 'Cross-Validation' Dan 'Train-Test Split'?", "id": "Cross-Validation Gunakan Data Lebih Efisien Untuk Evaluasi." },
  { "en": "Bedanya 'Feature Engineering' Dan 'Model Training'?", "id": "Feature Engineering Proses Menyiapkan Data Input." },
  { "en": "Bedanya 'Data Cleaning' Dan 'Data Transformation'?", "id": "Cleaning Perbaiki Masalah, Transformation Ubah Format." },
  { "en": "Bedanya 'Imputation' Dan 'Deletion'?", "id": "Imputation Isi Nilai Hilang, Deletion Buang Baris." },
  { "en": "Bedanya 'Standardization' Dan 'Normalization'?", "id": "Standardization (Z-score), Normalization Skala Ke Rentang." },
  { "en": "Bedanya 'Time Series Forecasting' Dan 'Regression'?", "id": "Time Series Memperhitungkan Urutan Waktu." },
  { "en": "Bedanya 'Causal Inference' Dan 'Correlation'?", "id": "Korelasi Bukan Berarti Sebab-Akibat." },
  { "en": "Bedanya 'A/B Testing' Dan 'Multivariate Testing'?", "id": "A/B Bandingkan Dua Versi, Multivariate Banyak Kombinasi." },
  { "en": "Bedanya 'P-Hacking' Dan 'Cherry Picking'?", "id": "Keduanya Praktik Buruk Yang Menghasilkan Kesimpulan Palsu." },
  { "en": "Bedanya 'Statistical Significance' Dan 'Practical Significance'?", "id": "Statistik Mungkin Tidak Berarti Penting Di Dunia Nyata." },
  { "en": "Bedanya 'Python' Dan 'R'?", "id": "Python Tujuan Umum, R Khusus Statistik." },
  { "en": "Bedanya 'CPU' Dan 'ASIC (Application-Specific Integrated Circuit)'?", "id": "ASIC Dirancang Untuk Tugas Sangat Spesifik." },
  { "en": "Bedanya 'Data Parallelism' Dan 'Model Parallelism'?", "id": "Data Paralel Pecah Data, Model Paralel Pecah Model." },
  { "en": "Bedanya 'FP16' Dan 'FP32'?", "id": "FP16 (Half Precision) Hemat Memori, Percepat Pelatihan." },
  { "en": "Bedanya 'Quantization' Dan 'Pruning'?", "id": "Keduanya Teknik Optimisasi Model Deep Learning." },
  { "en": "Bedanya 'Knowledge Distillation' Dan 'Transfer Learning'?", "id": "Distillation Latih Model Kecil Dari Model Besar." },
  { "en": "Bedanya 'Federated Learning' Dan 'Centralized Learning'?", "id": "Federated Latih Model Di Perangkat, Jaga Privasi." },
  { "en": "Bedanya 'Differential Privacy' Dan 'Anonymization'?", "id": "Differential Privacy Beri Jaminan Privasi Matematis." },
  { "en": "Bedanya 'Explainable AI (XAI)' Dan 'Black Box Model'?", "id": "XAI Berusaha Menjelaskan Keputusan Model." },
  { "en": "Bedanya 'SHAP' Dan 'LIME'?", "id": "Keduanya Teknik Populer Dalam Explainable AI." },
  { "en": "Apa Bedanya 'Pasangan Cooper' Dan 'Eksiton'?", "id": "Cooper Pair Dalam Superkonduktor, Eksiton Dalam Semikonduktor." },
  { "en": "Bedanya 'Teori BCS' Dan 'Teori Ginzburg-Landau'?", "id": "BCS Mikroskopis, Ginzburg-Landau Fenomenologis." },
  { "en": "Bedanya 'Fonon' Dan 'Plasmon'?", "id": "Fonon Kuantum Getaran, Plasmon Kuantum Osilasi Elektron." },
  { "en": "Bedanya 'Quantum Dot' Dan 'Pewarna Organik'?", "id": "Quantum Dot Semikonduktor, Pewarna Molekul Organik." },
  { "en": "Bedanya 'Algoritma Shor' Dan 'Grover' Dalam Kompleksitas?", "id": "Shor Eksponensial Cepat, Grover Kuadratik Cepat." },
  { "en": "Bedanya 'Qubit Transmon' Dan 'Qubit Spin'?", "id": "Keduanya Platform Fisik, Transmon Superkonduktor." },
  { "en": "Bedanya 'Penempatan Pole (Pole Placement)' Dan 'LQR'?", "id": "LQR Optimal, Pole Placement Menentukan Lokasi Pole." },
  { "en": "Bedanya 'Observabilitas' Dan 'Detektabilitas'?", "id": "Detektabilitas Lebih Lemah, Cukup State Tak Stabil Teramati." },
  { "en": "Bedanya 'EEG' Dan 'ECoG (Electrocorticography)'?", "id": "ECoG Invasif, Elektroda Langsung Di Otak." },
  { "en": "Bedanya 'MRI' Dan 'MRS (Magnetic Resonance Spectroscopy)'?", "id": "MRS Ukur Konsentrasi Metabolit, MRI Anatomi." },
  { "en": "Bedanya 'Kontroler PID' Dan 'Logika Fuzzy' Untuk Robot?", "id": "Fuzzy Lebih Baik Untuk Sistem Non-Linier." },
  { "en": "Bedanya 'SLAM' Dan 'Structure from Motion (SfM)'?", "id": "SLAM Real-time, SfM Seringkali Offline." },
  { "en": "Bedanya 'Monolith' Dan 'Microservices' Dalam Deployment?", "id": "Microservices Dapat Di-deploy Independen, Monolith Semua." },
  { "en": "Bedanya 'Docker' Dan 'Vagrant'?", "id": "Docker Isolasi Aplikasi, Vagrant Atur Mesin Virtual." },
  { "en": "Bedanya 'Agile' Dan 'DevOps'?", "id": "Agile Metodologi Pengembangan, DevOps Kultur Kolaborasi." },
  { "en": "Bedanya 'FastICA' Dan 'Algoritma JADE'?", "id": "Keduanya Algoritma ICA, JADE Gunakan Statistik Orde Tinggi." },
  { "en": "Bedanya 'IGBT (Insulated-Gate Bipolar Transistor)' Dan 'SiC (Silicon Carbide) MOSFET'?", "id": "SiC MOSFET Frekuensi Switching Jauh Lebih Tinggi." },
  { "en": "Bedanya 'Konverter Flyback' Dan 'Forward'?", "id": "Flyback Simpan Energi, Forward Transfer Langsung." },
  { "en": "Bedanya 'Protokol TCP' Dan 'QUIC'?", "id": "QUIC Dibangun Di Atas UDP, Kurangi Latency." },
  { "en": "Bedanya 'BGP' Dan 'OSPF'?", "id": "BGP Antar Jaringan, OSPF Di Dalam Jaringan." },
  { "en": "Bedanya 'TDD (Test-Driven Development)' Dan 'FDD (Feature-Driven Development)'?", "id": "TDD Dipandu Tes, FDD Dipandu Fitur." },
  { "en": "Bedanya 'CI/CD (Continuous Integration/Continuous Delivery)' Dan 'Agile'?", "id": "CI/CD Praktik Teknis Yang Mendukung Agile." },
  { "en": "Bedanya 'IaC (Infrastructure as Code)' Dan 'Skrip Manual'?", "id": "IaC Versi Terkontrol, Skrip Bisa Kacau." },
  { "en": "Bedanya 'Terraform' Dan 'CloudFormation'?", "id": "Terraform Multi-Cloud, CloudFormation Khusus AWS." },
  { "en": "Bedanya 'Ansible' Dan 'Puppet'?", "id": "Ansible Tanpa Agen, Puppet Berbasis Agen." },
  { "en": "Bedanya 'Chef' Dan 'SaltStack'?", "id": "Keduanya Alat Manajemen Konfigurasi Populer." },
  { "en": "Bedanya 'Containerd' Dan 'CRI-O'?", "id": "Keduanya Container Runtime Antarmuka Kubernetes." },
  { "en": "Bedanya 'gRPC' Dan 'Thrift'?", "id": "Keduanya Kerangka Kerja RPC, gRPC Dari Google." },
  { "en": "Bedanya 'Protobuf' Dan 'JSON'?", "id": "Protobuf Biner Dan Terstruktur, JSON Teks." },
  { "en": "Bedanya 'Avro' Dan 'Parquet'?", "id": "Keduanya Format Data Biner, Parquet Berbasis Kolom." },
  { "en": "Bedanya 'Penyimpanan Berbasis Kolom' Dan 'Baris'?", "id": "Kolom Efisien Untuk Analitik, Baris Untuk Transaksi." },
  { "en": "Bedanya 'OLTP (Online Transaction Processing)' Dan 'OLAP (Online Analytical Processing)'?", "id": "OLTP Transaksi Cepat, OLAP Analisis Kompleks." },
  { "en": "Bedanya 'Skema Bintang' Dan 'Kepingan Salju'?", "id": "Keduanya Desain Data Warehouse, Kepingan Salju Normalisasi." },
  { "en": "Bedanya 'Tabel Fakta' Dan 'Tabel Dimensi'?", "id": "Fakta Simpan Ukuran, Dimensi Simpan Atribut." },
  { "en": "Bedanya 'ETL (Extract, Transform, Load)' Dan 'Replikasi Database'?", "id": "ETL Ubah Data, Replikasi Salin Data." },
  { "en": "Bedanya 'Data Governance' Dan 'Data Management'?", "id": "Governance Aturan Dan Kebijakan, Management Pelaksanaan." },
  { "en": "Bedanya 'Data Lineage' Dan 'Data Provenance'?", "id": "Lineage Aliran Data, Provenance Asal-Usul Data." },
  { "en": "Bedanya 'Data Steward' Dan 'Data Custodian'?", "id": "Steward Bertanggung Jawab, Custodian Implementasi Teknis." },
  { "en": "Bedanya 'Katalog Data' Dan 'Kamus Data'?", "id": "Katalog Inventaris Aset, Kamus Definisi Elemen." },
  { "en": "Bedanya 'Master Data Management (MDM)' Dan 'Data Warehousing'?", "id": "MDM Ciptakan Sumber Kebenaran Tunggal." },
  { "en": "Bedanya 'Business Intelligence (BI)' Dan 'Data Science'?", "id": "BI Deskriptif (Apa), Data Science Prediktif (Mengapa)." },
  { "en": "Bedanya 'Dashboard' Dan 'Laporan (Report)'?", "id": "Dashboard Interaktif Dan Ringkas, Laporan Statis Detail." },
  { "en": "Bedanya 'Leading Indicator' Dan 'Lagging Indicator'?", "id": "Leading Prediktif, Lagging Konfirmatif." },
  { "en": "Bedanya 'Key Performance Indicator (KPI)' Dan 'Metrik'?", "id": "KPI Adalah Metrik Yang Terikat Dengan Tujuan." },
  { "en": "Bedanya 'Balanced Scorecard' Dan 'KPI Dashboard'?", "id": "Scorecard Perspektif Strategis, Dashboard Operasional." },
  { "en": "Bedanya 'Analisis SWOT' Dan 'Analisis PEST'?", "id": "SWOT Internal Dan Eksternal, PEST Hanya Eksternal." },
  { "en": "Bedanya 'Brainstorming' Dan 'Brainwriting'?", "id": "Brainwriting Ide Ditulis Dulu, Kurangi Dominasi." },
  { "en": "Bedanya 'Diagram Afinitas' Dan 'Mind Map'?", "id": "Afinitas Kelompokkan Ide, Mind Map Struktur Hirarkis." },
  { "en": "Bedanya 'Lima Mengapa (5 Whys)' Dan 'Diagram Tulang Ikan'?", "id": "Lima Mengapa Cari Akar Masalah Secara Linier." },
  { "en": "Bedanya 'Diagram Pareto' Dan 'Bagan Batang'?", "id": "Pareto Urutkan Batang, Tunjukkan Prinsip 80/20." },
  { "en": "Bedanya 'Bagan Alir (Flowchart)' Dan 'Diagram Alir Data (DFD)'?", "id": "Flowchart Logika Proses, DFD Aliran Data." },
  { "en": "Bedanya 'UML (Unified Modeling Language)' Dan 'BPMN (Business Process Model and Notation)'?", "id": "UML Untuk Perangkat Lunak, BPMN Untuk Proses Bisnis." },
  { "en": "Bedanya 'Activity Diagram' Dan 'Sequence Diagram'?", "id": "Activity Alur Kerja, Sequence Interaksi Objek." },
  { "en": "Bedanya 'Class Diagram' Dan 'Object Diagram'?", "id": "Class Template, Object Instansi Dari Class." },
  { "en": "Bedanya 'Use Case Diagram' Dan 'Activity Diagram'?", "id": "Use Case Interaksi Pengguna, Activity Alur Internal." },
  { "en": "Bedanya 'Agregasi' Dan 'Komposisi'?", "id": "Komposisi Hubungan Kuat, Agregasi Hubungan Lemah." },
  { "en": "Bedanya 'Antarmuka (Interface)' Dan 'Kelas Abstrak'?", "id": "Interface Kontrak Penuh, Abstrak Bisa Implementasi." },
  { "en": "Bedanya 'Generics' Dan 'Templates'?", "id": "Keduanya Konsep Pemrograman Generik, Sintaks Beda." },
  { "en": "Bedanya 'Reflection' Dan 'Introspection'?", "id": "Introspection Amati, Reflection Juga Bisa Memodifikasi." },
  { "en": "Bedanya 'Metaprogramming' Dan 'Pemrograman Biasa'?", "id": "Metaprogramming Tulis Kode Yang Menulis Kode." },
  { "en": "Bedanya 'Domain-Specific Language (DSL)' Dan 'General-Purpose Language (GPL)'?", "id": "DSL Dibuat Untuk Domain Masalah Tertentu." },
  { "en": "Bedanya 'Interpreter' Dan 'Virtual Machine'?", "id": "VM Eksekusi Kode Bita, Interpreter Langsung Kode Sumber." },
  { "en": "Bedanya 'Kode Bita (Bytecode)' Dan 'Kode Mesin'?", "id": "Kode Bita Portabel, Kode Mesin Spesifik CPU." },
  { "en": "Bedanya 'Stack Machine' Dan 'Register Machine'?", "id": "Stack Gunakan Stack, Register Gunakan Register." },
  { "en": "Bedanya 'Little's Law' Dan 'Hukum Ohm'?", "id": "Hukum Little Untuk Teori Antrian." },
  { "en": "Bedanya 'Teori Antrian' Dan 'Analisis Jaringan'?", "id": "Antrian Fokus Pada Tunggu, Jaringan Fokus Aliran." },
  { "en": "Bedanya 'Proses Markov' Dan 'Proses Poisson'?", "id": "Poisson Hitung Kedatangan, Markov Transisi Antar Keadaan." },
  { "en": "Bedanya 'Rantai Markov' Dan 'Model Markov Tersembunyi (HMM)'?", "id": "HMM Punya Keadaan Yang Tidak Teramati Langsung." },
  { "en": "Bedanya 'Simulasi Monte Carlo' Dan 'Simulasi Diskrit'?", "id": "Monte Carlo Gunakan Angka Acak Untuk Modelkan." },
  { "en": "Bedanya 'Bootstrap' Dan 'Jackknife'?", "id": "Keduanya Teknik Resampling Untuk Estimasi Statistik." },
  { "en": "Bedanya 'Analisis Spektral' Dan 'Analisis Runtun Waktu'?", "id": "Spektral Di Domain Frekuensi, Runtun Waktu Domain Waktu." },
  { "en": "Bedanya 'Korelasi Silang' Dan 'Konvolusi'?", "id": "Korelasi Ukur Kemiripan, Konvolusi Output Sistem." },
  { "en": "Bedanya 'Filter IIR' Dan 'Filter FIR'?", "id": "IIR Punya Umpan Balik, FIR Tidak." },
  { "en": "Bedanya 'Desain Filter Parks-McClellan' Dan 'Windowing'?", "id": "Parks-McClellan Optimal, Windowing Lebih Sederhana." },
  { "en": "Bedanya 'Aliasing' Dan 'Folding'?", "id": "Folding Adalah Efek Visual Dari Aliasing." },
  { "en": "Bedanya 'Zero-Order Hold' Dan 'First-Order Hold'?", "id": "First-Order Interpolasi Linier, Zero-Order Tangga." },
  { "en": "Bedanya 'Kuantisasi' Dan 'Truncation'?", "id": "Kuantisasi Pembulatan, Truncation Pemotongan." },
  { "en": "Bedanya 'Fixed-point' Dan 'Floating-point Arithmetic'?", "id": "Fixed-point Posisi Koma Tetap, Hemat Sumber Daya." },
  { "en": "Bedanya 'DSP (Digital Signal Processor)' Dan 'CPU'?", "id": "DSP Dioptimalkan Untuk Operasi MAC (Multiply-Accumulate)." },
  { "en": "Bedanya 'FPGA' Dan 'DSP'?", "id": "FPGA Paralelisme Tinggi, DSP Arsitektur Tetap." },
  { "en": "Bedanya 'Software-Defined Radio (SDR)' Dan 'Radio Analog'?", "id": "SDR Proses Sinyal Di Perangkat Lunak." },
  { "en": "Bedanya 'Cognitive Radio' Dan 'SDR'?", "id": "Cognitive Cerdas Dan Adaptif, SDR Kerangka Dasarnya." },
  { "en": "Bedanya 'Antena Cerdas' Dan 'Phased Array'?", "id": "Antena Cerdas Gunakan Pemrosesan Sinyal Adaptif." },
  { "en": "Bedanya 'Beamforming' Dan 'Beamsteering'?", "id": "Beamsteering Adalah Proses Mengarahkan Sinar." },
  { "en": "Bedanya 'Null Steering' Dan 'Beamforming'?", "id": "Null Steering Membuat Nol Untuk Menekan Interferensi." },
  { "en": "Bedanya 'Space-Time Coding' Dan 'Spatial Multiplexing'?", "id": "Coding Untuk Keandalan, Multiplexing Untuk Kecepatan." },
  { "en": "Bedanya 'MIMO' Dan 'Massive MIMO'?", "id": "Massive Gunakan Ratusan Antena, Ubah Karakteristik Kanal." },
  { "en": "Bedanya 'Cell-Free Massive MIMO' Dan 'Cellular Massive MIMO'?", "id": "Cell-Free Hilangkan Batas Sel Tradisional." },
  { "en": "Bedanya 'Visible Light Communication (VLC)' Dan 'Infrared (IR) Communication'?", "id": "VLC Gunakan Spektrum Terlihat, IR Tidak Terlihat." },
  { "en": "Bedanya 'Free-Space Optics (FSO)' Dan 'Serat Optik'?", "id": "FSO Transmisi Lewat Udara, Serat Lewat Pandu." },
  { "en": "Bedanya 'Komunikasi Kuantum' Dan 'Komunikasi Klasik'?", "id": "Kuantum Gunakan Prinsip Kuantum, Sangat Aman." },
  { "en": "Bedanya 'Quantum Key Distribution (QKD)' Dan 'Enkripsi Kunci Publik'?", "id": "QKD Aman Secara Fisik, Tidak Secara Komputasi." },
  { "en": "Bedanya 'Laser' Dan 'Maser'?", "id": "Laser Cahaya, Maser Gelombang Mikro (Microwave)." },
  { "en": "Bedanya 'Emisi Spontan' Dan 'Terstimulasi'?", "id": "Terstimulasi Koheren, Dasar Kerja Laser." },
  { "en": "Bedanya 'Inversi Populasi' Dan 'Kesetimbangan Termal'?", "id": "Inversi Populasi Kondisi Untuk Penguatan Cahaya." },
  { "en": "Apa Bedanya 'Isolator Mott' Dan 'Isolator Pita'?", "id": "Mott Karena Interaksi, Pita Karena Struktur Elektronik." },
  { "en": "Bedanya 'Isolator Kondo' Dan 'Isolator Mott'?", "id": "Keduanya Isolator Terkorelasi, Mekanisme Berbeda." },
  { "en": "Bedanya 'Kaca Spin (Spin Glass)' Dan 'Ferromagnet'?", "id": "Kaca Spin Punya Keteraturan Magnetik Acak." },
  { "en": "Bedanya 'Cairan Spin Kuantum' Dan 'Magnet Konvensional'?", "id": "Cairan Spin Tidak Membeku Bahkan Di Nol Mutlak." },
  { "en": "Bedanya 'Quantum Dot' Dan 'Pusat NV (Nitrogen-Vacancy)'?", "id": "NV Adalah Cacat Titik Dalam Berlian." },
  { "en": "Bedanya 'Kelas Kompleksitas BQP' Dan 'NP'?", "id": "BQP Dapat Diselesaikan Komputer Kuantum, NP Klasik." },
  { "en": "Bedanya 'Kontrol H-infinity' Dan 'Kontrol H2'?", "id": "H-infinity Minimalkan Gain Puncak, H2 Energi." },
  { "en": "Bedanya 'Kontrol LQG (Linear-Quadratic-Gaussian)' Dan 'Filter Kalman'?", "id": "LQG Gabungkan Filter Kalman Dengan Regulator LQR." },
  { "en": "Bedanya 'TMS (Transcranial Magnetic Stimulation)' Dan 'tDCS (Transcranial Direct Current Stimulation)'?", "id": "TMS Gunakan Medan Magnet, tDCS Gunakan Arus Listrik." },
  { "en": "Bedanya 'Biomaterial' Dan 'Bahan Biomimetik'?", "id": "Biomimetik Meniru Alam, Biomaterial Berinteraksi Dengan Sistem." },
  { "en": "Bedanya 'Reinforcement Learning' Dan 'Kontrol Klasik' Untuk Robot?", "id": "RL Belajar Dari Data, Klasik Berbasis Model." },
  { "en": "Bedanya 'Pembelajaran End-to-End' Dan 'Pendekatan Modular'?", "id": "End-to-End Satu Model, Modular Beberapa Bagian." },
  { "en": "Bedanya 'Compressive Sensing' Dan 'Sampling Nyquist'?", "id": "Compressive Sensing Manfaatkan Sinyal Jarang (Sparse)." },
  { "en": "Bedanya 'Representasi Jarang (Sparse)' Dan 'Padat (Dense)'?", "id": "Jarang Punya Banyak Nol, Padat Sebaliknya." },
  { "en": "Bedanya 'GaN (Gallium Nitride)' Dan 'GaAs (Gallium Arsenide)'?", "id": "GaN Punya Celah Pita Lebih Lebar, Untuk Daya." },
  { "en": "Bedanya 'Konverter Resonan' Dan 'Konverter Soft-Switching'?", "id": "Resonan Adalah Salah Satu Teknik Soft-Switching." },
  { "en": "Bedanya 'NDN (Named Data Networking)' Dan 'Jaringan IP'?", "id": "NDN Fokus Pada Konten, IP Fokus Pada Lokasi." },
  { "en": "Bedanya 'MPTCP (Multipath TCP)' Dan 'TCP Standar'?", "id": "MPTCP Gunakan Banyak Jalur Secara Bersamaan." },
  { "en": "Bedanya 'Dinamika Sistem' Dan 'Pemodelan Berbasis Agen'?", "id": "Dinamika Agregat, Agen Individu." },
  { "en": "Bedanya 'Teori Chaos' Dan 'Teori Sistem Linier'?", "id": "Chaos Sistem Deterministik Yang Tampak Acak." },
  { "en": "Bedanya 'String Literal' Dan 'String Object'?", "id": "Literal Di-intern, Objek Dibuat Di Heap." },
  { "en": "Bedanya 'Exception' Dan 'Error'?", "id": "Exception Dapat Ditangani, Error Biasanya Fatal." },
  { "en": "Bedanya 'Checked Exception' Dan 'Unchecked Exception'?", "id": "Checked Wajib Ditangani, Unchecked Opsional." },
  { "en": "Bedanya 'Final', 'Finally', Dan 'Finalize'?", "id": "Final Konstanta, Finally Blok Eksekusi, Finalize Sebelum GC." },
  { "en": "Bedanya 'Shallow Copy' Dan 'Cloning'?", "id": "Cloning Bisa Shallow Atau Deep, Tergantung Implementasi." },
  { "en": "Bedanya 'Interface' Dan 'Delegate'?", "id": "Interface Kontrak, Delegate Penunjuk Ke Fungsi." },
  { "en": "Bedanya 'Boxing' Dan 'Unboxing'?", "id": "Boxing Ubah Tipe Nilai Ke Objek, Unboxing Sebaliknya." },
  { "en": "Bedanya 'Value Type' Dan 'Reference Type'?", "id": "Value Simpan Data, Reference Simpan Alamat." },
  { "en": "Bedanya 'Generics' Dan 'Object'?", "id": "Generics Memberikan Keamanan Tipe Saat Kompilasi." },
  { "en": "Bedanya 'LINQ' Dan 'Loop For'?", "id": "LINQ Pendekatan Deklaratif Untuk Kueri Data." },
  { "en": "Bedanya 'Entity Framework' Dan 'ADO.NET'?", "id": "Entity Framework Adalah ORM Di Atas ADO.NET." },
  { "en": "Bedanya 'WPF (Windows Presentation Foundation)' Dan 'Windows Forms'?", "id": "WPF Gunakan XAML, Lebih Modern Dan Fleksibel." },
  { "en": "Bedanya 'XAML' Dan 'XML'?", "id": "XAML Dialek XML Khusus Untuk Definisi UI." },
  { "en": "Bedanya 'Blazor' Dan 'ASP.NET Core'?", "id": "Blazor Jalankan C# Di Klien Via WebAssembly." },
  { "en": "Bedanya 'WebAssembly' Dan 'JavaScript'?", "id": "WebAssembly Format Biner, Kinerja Mendekati Native." },
  { "en": "Bedanya 'Microservices' Dan 'API'?", "id": "Microservice Adalah Arsitektur, API Adalah Antarmuka." },
  { "en": "Bedanya 'Service Discovery' Dan 'DNS'?", "id": "Discovery Untuk Layanan Internal, DNS Untuk Eksternal." },
  { "en": "Bedanya 'Rust' Dan 'C++'?", "id": "Rust Memberi Jaminan Keamanan Memori Saat Kompilasi." },
  { "en": "Bedanya 'Go' Dan 'Python'?", "id": "Go Dikompilasi Dan Cepat, Python Diinterpretasi." },
  { "en": "Bedanya 'Swift' Dan 'Objective-C'?", "id": "Swift Lebih Modern Dan Aman Dari Objective-C." },
  { "en": "Bedanya 'Kotlin' Dan 'Java'?", "id": "Kotlin Lebih Ringkas Dan Modern Dari Java." },
  { "en": "Bedanya 'Android' Dan 'iOS'?", "id": "Android Terbuka, iOS Tertutup Milik Apple." },
  { "en": "Bedanya 'Flutter' Dan 'React Native'?", "id": "Flutter Dikompilasi Ke Kode Native, React Native Gunakan Bridge." },
  { "en": "Bedanya 'Progressive Web App (PWA)' Dan 'Aplikasi Native'?", "id": "PWA Berjalan Di Browser, Bisa Diinstal." },
  { "en": "Bedanya 'HTTP/2' Dan 'HTTP/1.1'?", "id": "HTTP/2 Punya Multiplexing, Lebih Cepat." },
  { "en": "Bedanya 'Headless CMS' Dan 'Traditional CMS'?", "id": "Headless Hanya Sediakan Backend, Frontend Terpisah." },
  { "en": "Bedanya 'Jamstack' Dan 'LAMP stack'?", "id": "Jamstack Arsitektur Modern Untuk Situs Statis." },
  { "en": "Bedanya 'OAuth 2.0' Dan 'SAML'?", "id": "OAuth Untuk Otorisasi, SAML Untuk Otentikasi." },
  { "en": "Bedanya 'OpenID Connect (OIDC)' Dan 'OAuth 2.0'?", "id": "OIDC Lapisan Otentikasi Di Atas Otorisasi OAuth." },
  { "en": "Bedanya 'JSON Web Token (JWT)' Dan 'Session ID'?", "id": "JWT Stateless, Bawa Informasi Di Dalamnya." },
  { "en": "Bedanya 'Password Hashing' Dan 'Encryption'?", "id": "Hashing Satu Arah, Encryption Dua Arah." },
  { "en": "Bedanya 'Bcrypt' Dan 'Argon2'?", "id": "Argon2 Pemenang Kompetisi Hashing, Lebih Kuat." },
  { "en": "Bedanya 'Two-Factor Authentication (2FA)' Dan 'Multi-Factor Authentication (MFA)'?", "id": "2FA Adalah Jenis Spesifik Dari MFA." },
  { "en": "Bedanya 'Time-based One-Time Password (TOTP)' Dan 'SMS OTP'?", "id": "TOTP Lebih Aman, Tidak Rentan Serangan SIM Swap." },
  { "en": "Bedanya 'Zero-Knowledge Proof' Dan 'Bukti Biasa'?", "id": "Zero-Knowledge Buktikan Pernyataan Tanpa Ungkap Info." },
  { "en": "Bedanya 'Homomorphic Encryption' Dan 'Enkripsi Biasa'?", "id": "Homomorphic Izinkan Komputasi Pada Data Terenkripsi." },
  { "en": "Bedanya 'Blockchain' Dan 'Git'?", "id": "Blockchain Terdistribusi Dan Tahan Manipulasi." },
  { "en": "Bedanya 'Proof-of-Work' Dan 'Proof-of-Stake'?", "id": "Stake Hemat Energi, Work Butuh Komputasi." },
  { "en": "Bedanya 'Bitcoin' Dan 'Ethereum'?", "id": "Ethereum Mendukung Smart Contract, Lebih Fleksibel." },
  { "en": "Bedanya 'Smart Contract' Dan 'Stored Procedure'?", "id": "Smart Contract Berjalan Di Blockchain, Terdesentralisasi." },
  { "en": "Bedanya 'Decentralized Application (dApp)' Dan 'Aplikasi Biasa'?", "id": "dApp Berjalan Di Jaringan Peer-to-Peer." },
  { "en": "Bedanya 'Decentralized Autonomous Organization (DAO)' Dan 'Perusahaan'?", "id": "DAO Diatur Oleh Kode Dan Anggota." },
  { "en": "Bedanya 'Non-Fungible Token (NFT)' Dan 'Fungible Token'?", "id": "NFT Unik, Fungible Dapat Dipertukarkan." },
  { "en": "Bedanya 'Web3' Dan 'Web2'?", "id": "Web3 Berbasis Blockchain, Terdesentralisasi." },
  { "en": "Bedanya 'IPFS (InterPlanetary File System)' Dan 'HTTP'?", "id": "IPFS Sistem File Terdistribusi Berbasis Konten." },
  { "en": "Bedanya 'VPN' Dan 'Tor'?", "id": "Tor Memberi Anonimitas, VPN Privasi." },
  { "en": "Bedanya 'Proxy' Dan 'VPN'?", "id": "VPN Enkripsi Seluruh Lalu Lintas, Proxy Per Aplikasi." },
  { "en": "Bedanya 'Deep Web' Dan 'Dark Web'?", "id": "Dark Web Bagian Kecil Dari Deep Web." },
  { "en": "Bedanya 'Augmented Reality (AR)' Dan 'Mixed Reality (MR)'?", "id": "MR Interaksi Digital Dengan Objek Dunia Nyata." },
  { "en": "Bedanya 'Photogrammetry' Dan '3D Scanning'?", "id": "Photogrammetry Buat 3D Dari Foto, Scanning Dari Sensor." },
  { "en": "Bedanya 'SLAM' Dan 'GPS'?", "id": "SLAM Untuk Navigasi Dalam Ruangan, GPS Luar Ruangan." },
  { "en": "Bedanya 'Lidar' Dan 'Radar'?", "id": "Lidar Gunakan Cahaya, Radar Gunakan Gelombang Radio." },
  { "en": "Bedanya 'Time-of-Flight (ToF) Camera' Dan 'Stereo Camera'?", "id": "ToF Ukur Waktu Cahaya, Stereo Gunakan Paralaks." },
  { "en": "Bedanya 'Computer Vision' Dan 'Image Processing'?", "id": "Vision Pemahaman Gambar, Processing Manipulasi Gambar." },
  { "en": "Bedanya 'Object Detection' Dan 'Image Recognition'?", "id": "Detection Temukan Lokasi, Recognition Identifikasi Objek." },
  { "en": "Bedanya 'Semantic Segmentation' Dan 'Instance Segmentation'?", "id": "Instance Bedakan Objek Individual, Semantic Tidak." },
  { "en": "Bedanya 'Optical Character Recognition (OCR)' Dan 'Handwriting Recognition'?", "id": "Handwriting Jauh Lebih Sulit Karena Variasi." },
  { "en": "Bedanya 'Natural Language Processing (NLP)' Dan 'Computational Linguistics'?", "id": "NLP Fokus Aplikasi, Linguistics Fokus Studi Bahasa." },
  { "en": "Bedanya 'Tokenization' Dan 'Parsing'?", "id": "Tokenization Pecah Teks, Parsing Analisis Struktur." },
  { "en": "Bedanya 'Named Entity Recognition (NER)' Dan 'Part-of-Speech (POS) Tagging'?", "id": "NER Temukan Entitas, POS Tandai Kelas Kata." },
  { "en": "Bedanya 'Sentiment Analysis' Dan 'Emotion Detection'?", "id": "Sentiment Positif/Negatif, Emotion Lebih Rinci." },
  { "en": "Bedanya 'Machine Translation' Dan 'Transliteration'?", "id": "Translation Terjemahkan Makna, Transliteration Ubah Huruf." },
  { "en": "Bedanya 'Chatbot' Dan 'Conversational AI'?", "id": "Conversational AI Lebih Canggih, Paham Konteks." },
  { "en": "Bedanya 'Text-to-Speech (TTS)' Dan 'Speech-to-Text (STT)'?", "id": "TTS Hasilkan Suara, STT Kenali Suara." },
  { "en": "Bedanya 'Phoneme' Dan 'Grapheme'?", "id": "Phoneme Unit Suara, Grapheme Unit Tulisan." },
  { "en": "Bedanya 'Formant' Dan 'Pitch'?", "id": "Formant Tentukan Vokal, Pitch Frekuensi Dasar." },
  { "en": "Bedanya 'Mel Spectrogram' Dan 'Spectrogram'?", "id": "Mel Gunakan Skala Mel, Sesuai Persepsi Manusia." },
  { "en": "Bedanya 'General AI' Dan 'Narrow AI'?", "id": "Narrow Untuk Tugas Spesifik, General Seperti Manusia." },
  { "en": "Bedanya 'Symbolic AI' Dan 'Connectionist AI'?", "id": "Symbolic Berbasis Aturan, Connectionist Jaringan Saraf." },
  { "en": "Bedanya 'Turing Test' Dan 'Chinese Room Argument'?", "id": "Chinese Room Argumen Melawan Klaim Turing Test." },
  { "en": "Bedanya 'Singularity' Dan 'AI Alignment'?", "id": "Alignment Memastikan AI Sesuai Nilai Manusia." },
  { "en": "Bedanya 'Human-in-the-loop' Dan 'Automated'?", "id": "Human-in-the-loop Libatkan Manusia Dalam Proses." },
  { "en": "Bedanya 'Robotic Process Automation (RPA)' Dan 'AI'?", "id": "RPA Otomatisasi Tugas Berulang, Tanpa Kecerdasan." },
  { "en": "Bedanya 'Expert System' Dan 'Neural Network'?", "id": "Expert System Gunakan Basis Pengetahuan Dan Aturan." },
  { "en": "Bedanya 'Case-Based Reasoning' Dan 'Rule-Based Reasoning'?", "id": "Case-Based Gunakan Pengalaman Lampau, Rule-Based Aturan." },
  { "en": "Apa Bedanya 'Anyon' Dan 'Boson/Fermion'?", "id": "Anyon Partikel Dua Dimensi Dengan Statistik Fraksional." },
  { "en": "Bedanya 'Quantum Annealing' Dan 'Simulated Annealing'?", "id": "Quantum Gunakan Efek Kuantum, Simulated Klasik." },
  { "en": "Bedanya 'Fermion Majorana' Dan 'Fermion Dirac'?", "id": "Majorana Adalah Partikelnya Sendiri, Dirac Tidak." },
  { "en": "Bedanya 'Volume Kuantum' Dan 'Jumlah Qubit'?", "id": "Volume Kuantum Ukuran Kinerja, Bukan Hanya Jumlah." },
  { "en": "Bedanya 'Sirkuit Kuantum' Dan 'Sirkuit Klasik'?", "id": "Sirkuit Kuantum Reversibel, Sirkuit Klasik Tidak Selalu." },
  { "en": "Bedanya 'Teorema No-Cloning' Dan 'Penyalinan Klasik'?", "id": "No-Cloning Melarang Penyalinan Keadaan Kuantum Tak Dikenal." },
  { "en": "Bedanya 'Kinematika Mundur' Dan 'Dinamika Mundur'?", "id": "Kinematika Posisi, Dinamika Gaya Dan Torsi." },
  { "en": "Bedanya 'Optimisasi Trajektori' Dan 'Perencanaan Jalur'?", "id": "Trajektori Termasuk Waktu Dan Kecepatan." },
  { "en": "Bedanya 'Penggerak Diferensial' Dan 'Kemudi Ackermann'?", "id": "Diferensial Dua Roda, Ackermann Roda Depan." },
  { "en": "Bedanya 'Biomarker' Dan 'Tes Diagnostik'?", "id": "Tes Diagnostik Mengukur Satu Atau Lebih Biomarker." },
  { "en": "Bedanya 'Pencitraan Medis' Dan 'Informatika Medis'?", "id": "Pencitraan Hasilkan Gambar, Informatika Kelola Data." },
  { "en": "Bedanya 'Penghantaran Obat' Dan 'Farmakokinetik'?", "id": "Penghantaran Cara, Farmakokinetik Nasib Obat." },
  { "en": "Bedanya 'Bloom Filter' Dan 'Hash Set'?", "id": "Bloom Filter Hemat Memori, Boleh Ada False Positive." },
  { "en": "Bedanya 'Skip List' Dan 'Pohon Seimbang'?", "id": "Skip List Lebih Sederhana, Kinerja Probabilistik." },
  { "en": "Bedanya 'Paxos' Dan 'Raft'?", "id": "Raft Didesain Lebih Mudah Dipahami Daripada Paxos." },
  { "en": "Bedanya 'Sinyal Chirp' Dan 'Gelombang Sinus'?", "id": "Chirp Frekuensinya Berubah Seiring Waktu." },
  { "en": "Bedanya 'Proses Stasioner' Dan 'Siklostasioner'?", "id": "Siklostasioner Statistiknya Periodik Seiring Waktu." },
  { "en": "Bedanya 'Thyristor' Dan 'IGCT (Integrated Gate-Commutated Thyristor)'?", "id": "IGCT Punya Kemampuan Mematikan Arus Sangat Besar." },
  { "en": "Bedanya 'Sirkuit Snubber' Dan 'Klem Aktif (Active Clamp)'?", "id": "Klem Aktif Lebih Efisien, Daur Ulang Energi." },
  { "en": "Bedanya 'Latensi' Dan 'Jitter'?", "id": "Latensi Waktu Tunda, Jitter Variasi Waktu Tunda." },
  { "en": "Bedanya 'TCP Slow Start' Dan 'Congestion Avoidance'?", "id": "Slow Start Fase Awal, Congestion Avoidance Fase Lanjutan." },
  { "en": "Bedanya 'Clock Skew' Dan 'Clock Latency'?", "id": "Latency Tunda Total, Skew Perbedaan Tunda." },
  { "en": "Bedanya 'Metastabilitas' Dan 'Pelanggaran Setup/Hold'?", "id": "Pelanggaran Setup/Hold Dapat Menyebabkan Metastabilitas." },
  { "en": "Bedanya 'Tegangan (Stress)' Dan 'Tekanan (Pressure)'?", "id": "Tegangan Gaya Internal, Tekanan Gaya Eksternal." },
  { "en": "Bedanya 'Regangan (Strain)' Dan 'Deformasi'?", "id": "Regangan Deformasi Relatif, Deformasi Perubahan Absolut." },
  { "en": "Bedanya 'UML (Unified Modeling Language)' Dan 'SysML (Systems Modeling Language)'?", "id": "SysML Ekstensi UML Untuk Rekayasa Sistem." },
  { "en": "Bedanya 'Finite Automata' Dan 'Turing Machine'?", "id": "Turing Machine Punya Memori Tak Terbatas." },
  { "en": "Bedanya 'Computability' Dan 'Complexity'?", "id": "Computability Apa Yang Bisa, Complexity Seberapa Sulit." },
  { "en": "Bedanya 'Kelas P' Dan 'Kelas NP'?", "id": "P Mudah Diselesaikan, NP Mudah Diverifikasi." },
  { "en": "Bedanya 'NP-Complete' Dan 'NP-Hard'?", "id": "Setiap Masalah NP-Hard Minimal Sesulit NP-Complete." },
  { "en": "Bedanya 'Algoritma Deterministik' Dan 'Non-Deterministik'?", "id": "Deterministik Satu Jalur, Non-Deterministik Banyak Jalur." },
  { "en": "Bedanya 'Randomized Algorithm' Dan 'Heuristic Algorithm'?", "id": "Randomized Gunakan Acak, Heuristic Gunakan Aturan." },
  { "en": "Bedanya 'Approximation Algorithm' Dan 'Heuristic Algorithm'?", "id": "Approximation Punya Jaminan Kualitas Solusi." },
  { "en": "Bedanya 'Online Algorithm' Dan 'Offline Algorithm'?", "id": "Online Proses Input Satu Persatu, Offline Semua." },
  { "en": "Bedanya 'Cache-Oblivious Algorithm' Dan 'Cache-Aware Algorithm'?", "id": "Oblivious Berkinerja Baik Tanpa Tahu Ukuran Cache." },
  { "en": "Bedanya 'Amortized Analysis' Dan 'Worst-Case Analysis'?", "id": "Amortized Rata-rata Kinerja Serangkaian Operasi." },
  { "en": "Bedanya 'Competitive Analysis' Dan 'Amortized Analysis'?", "id": "Competitive Untuk Algoritma Online, Bandingkan Dengan Optimal." },
  { "en": "Bedanya 'Greedy Algorithm' Dan 'Brute Force'?", "id": "Greedy Ambil Pilihan Terbaik Lokal, Brute Force Coba Semua." },
  { "en": "Bedanya 'Divide and Conquer' Dan 'Dynamic Programming'?", "id": "Dynamic Programming Simpan Solusi Sub-masalah." },
  { "en": "Bedanya 'Memoization' Dan 'Tabulation'?", "id": "Keduanya Teknik Dynamic Programming, Memoization Top-Down." },
  { "en": "Bedanya 'Backtracking' Dan 'Brute Force'?", "id": "Backtracking Cerdas, Buang Jalur Yang Tidak Mungkin." },
  { "en": "Bedanya 'Branch and Bound' Dan 'Backtracking'?", "id": "Branch and Bound Untuk Masalah Optimisasi." },
  { "en": "Bedanya 'Las Vegas Algorithm' Dan 'Monte Carlo Algorithm'?", "id": "Las Vegas Selalu Benar, Waktu Bervariasi." },
  { "en": "Bedanya 'Bubble Sort' Dan 'Insertion Sort'?", "id": "Keduanya Algoritma Pengurutan Sederhana Dengan Kompleksitas O(n^2)." },
  { "en": "Bedanya 'Merge Sort' Dan 'Quick Sort'?", "id": "Merge Sort Stabil, Quick Sort Tidak." },
  { "en": "Bedanya 'Heap Sort' Dan 'Merge Sort'?", "id": "Heap Sort In-place, Merge Sort Butuh Memori." },
  { "en": "Bedanya 'Radix Sort' Dan 'Comparison Sort'?", "id": "Radix Sort Tidak Berbasis Perbandingan, Lebih Cepat." },
  { "en": "Bedanya 'Binary Search' Dan 'Linear Search'?", "id": "Binary Search Butuh Data Terurut, Jauh Lebih Cepat." },
  { "en": "Bedanya 'Ternary Search' Dan 'Binary Search'?", "id": "Ternary Untuk Fungsi Unimodal, Binary Monotonik." },
  { "en": "Bedanya 'Interpolation Search' Dan 'Binary Search'?", "id": "Interpolation Lebih Cepat Untuk Data Terdistribusi Seragam." },
  { "en": "Bedanya 'Hash Collision' Dan 'Hash Function'?", "id": "Fungsi Hash Bisa Hasilkan Kolisi (Output Sama)." },
  { "en": "Bedanya 'Open Addressing' Dan 'Chaining'?", "id": "Keduanya Teknik Penanganan Kolisi Dalam Hash Table." },
  { "en": "Bedanya 'Cuckoo Hashing' Dan 'Linear Probing'?", "id": "Cuckoo Pindahkan Elemen, Jamin Waktu Pencarian Konstan." },
  { "en": "Bedanya 'Adjacency Matrix' Dan 'Adjacency List'?", "id": "Matrix Cepat Cek Tepi, List Hemat Memori." },
  { "en": "Bedanya 'Directed Graph' Dan 'Undirected Graph'?", "id": "Directed Punya Arah Tepi, Undirected Tidak." },
  { "en": "Bedanya 'Weighted Graph' Dan 'Unweighted Graph'?", "id": "Weighted Punya Bobot Atau Biaya Pada Tepi." },
  { "en": "Bedanya 'Cyclic Graph' Dan 'Acyclic Graph'?", "id": "Cyclic Mengandung Siklus, Acyclic Tidak (Seperti Pohon)." },
  { "en": "Bedanya 'Eulerian Path' Dan 'Hamiltonian Path'?", "id": "Eulerian Kunjungi Tiap Tepi, Hamiltonian Tiap Simpul." },
  { "en": "Bedanya 'Minimum Spanning Tree' Dan 'Shortest Path Tree'?", "id": "MST Total Bobot Minimum, Shortest Path Jarak Minimum." },
  { "en": "Bedanya 'Algoritma Prim' Dan 'Kruskal'?", "id": "Keduanya Mencari MST, Prim Tumbuhkan Pohon." },
  { "en": "Bedanya 'Algoritma Bellman-Ford' Dan 'Dijkstra'?", "id": "Bellman-Ford Dapat Menangani Bobot Tepi Negatif." },
  { "en": "Bedanya 'Algoritma Floyd-Warshall' Dan 'Dijkstra'?", "id": "Floyd-Warshall Cari Semua Jarak, Dijkstra Satu Sumber." },
  { "en": "Bedanya 'Maximum Flow' Dan 'Minimum Cut'?", "id": "Teorema Max-Flow Min-Cut Menyatakan Keduanya Sama." },
  { "en": "Bedanya 'Bipartite Matching' Dan 'Maximum Flow'?", "id": "Bipartite Matching Dapat Diselesaikan Dengan Maximum Flow." },
  { "en": "Bedanya 'String Matching' Dan 'Pattern Matching'?", "id": "Kedua Istilah Sering Digunakan Secara Bergantian." },
  { "en": "Bedanya 'Algoritma Knuth-Morris-Pratt (KMP)' Dan 'Boyer-Moore'?", "id": "Keduanya Algoritma Pencocokan String Linier." },
  { "en": "Bedanya 'Regular Expression' Dan 'String Biasa'?", "id": "Regular Expression Mendefinisikan Pola Pencarian." },
  { "en": "Bedanya 'Context-Free Grammar' Dan 'Regular Grammar'?", "id": "Context-Free Lebih Kuat, Dapat Mendefinisikan Struktur Bersarang." },
  { "en": "Bedanya 'Parser' Dan 'Lexer (Tokenizer)'?", "id": "Lexer Pecah Jadi Token, Parser Analisis Struktur." },
  { "en": "Bedanya 'Abstract Syntax Tree (AST)' Dan 'Parse Tree'?", "id": "AST Versi Abstrak Dan Ringkas Dari Parse Tree." },
  { "en": "Bedanya 'Top-Down Parsing' Dan 'Bottom-Up Parsing'?", "id": "Top-Down Mulai Dari Atas, Bottom-Up Dari Bawah." },
  { "en": "Bedanya 'Compiler' Dan 'Interpreter'?", "id": "Compiler Terjemahkan Semua, Interpreter Baris Per Baris." },
  { "en": "Bedanya 'Static Analysis' Dan 'Dynamic Analysis'?", "id": "Static Tanpa Jalankan Kode, Dynamic Saat Dijalankan." },
  { "en": "Bedanya 'Type Checking' Dan 'Type Inference'?", "id": "Checking Verifikasi Tipe, Inference Simpulkan Tipe." },
  { "en": "Bedanya 'Strong Typing' Dan 'Weak Typing'?", "id": "Strong Tipe Ketat, Weak Boleh Konversi Implisit." },
  { "en": "Bedanya 'Static Dispatch' Dan 'Dynamic Dispatch'?", "id": "Static Saat Kompilasi, Dynamic Saat Runtime (Polimorfisme)." },
  { "en": "Bedanya 'Call by Value' Dan 'Call by Reference'?", "id": "Value Salin Nilai, Reference Salin Alamat." },
  { "en": "Bedanya 'Closure' Dan 'Lambda Function'?", "id": "Lambda Bisa Jadi Closure Jika Tangkap Variabel." },
  { "en": "Bedanya 'Tail Call Optimization' Dan 'Rekursi Biasa'?", "id": "Optimisasi Ubah Rekursi Jadi Iterasi, Hemat Stack." },
  { "en": "Bedanya 'Garbage Collection' Dan 'Automatic Reference Counting (ARC)'?", "id": "ARC Bentuk Garbage Collection, Populer Di Swift." },
  { "en": "Bedanya 'Thread' Dan 'Coroutine'?", "id": "Coroutine Lebih Ringan, Dijadwalkan Oleh Aplikasi." },
  { "en": "Bedanya 'Async/Await' Dan 'Threads'?", "id": "Async/Await Untuk Konkurensi Tanpa Buat Thread." },
  { "en": "Bedanya 'Mutex' Dan 'Spinlock'?", "id": "Mutex 'Tidur', Spinlock Terus Berputar (Busy-wait)." },
  { "en": "Bedanya 'Semaphore' Dan 'Monitor'?", "id": "Monitor Konstruk Level Lebih Tinggi Dari Semaphore." },
  { "en": "Bedanya 'Deadlock' Dan 'Livelock'?", "id": "Deadlock Menunggu, Livelock Sibuk Tapi Tak Maju." },
  { "en": "Bedanya 'Race Condition' Dan 'Data Race'?", "id": "Data Race Adalah Jenis Spesifik Race Condition." },
  { "en": "Bedanya 'Memory Barrier' Dan 'Atomic Operation'?", "id": "Barrier Atur Urutan, Atomic Operasi Tak Terpisahkan." },
  { "en": "Bedanya 'Lock-Free' Dan 'Wait-Free'?", "id": "Wait-Free Jaminan Selesai, Lock-Free Jaminan Kemajuan." },
  { "en": "Bedanya 'Transactional Memory' Dan 'Locking'?", "id": "Transactional Lebih Optimistik, Alternatif Untuk Locking." },
  { "en": "Bedanya 'Virtual Memory' Dan 'Swapping'?", "id": "Swapping Bagian Dari Implementasi Virtual Memory." },
  { "en": "Bedanya 'Paging' Dan 'Demand Paging'?", "id": "Demand Paging Muat Halaman Saat Dibutuhkan Saja." },
  { "en": "Bedanya 'Page Table' Dan 'TLB (Translation Lookaside Buffer)'?", "id": "TLB Adalah Cache Untuk Page Table." },
  { "en": "Bedanya 'Inode' Dan 'Direktori'?", "id": "Direktori Memetakan Nama File Ke Nomor Inode." },
  { "en": "Bedanya 'Journaling' Dan 'Log-structured' File System?", "id": "Log-structured Tulis Semua Perubahan Secara Sekuensial." },
  { "en": "Apa Bedanya 'Kondensat Bose-Einstein' Dan 'Kondensat Fermionik'?", "id": "Fermionik Libatkan Pasangan Cooper, Seperti Superkonduktor." },
  { "en": "Bedanya 'Penerowongan Kuantum' Dan 'Lompatan Atas Penghalang'?", "id": "Penerowongan Tembus, Lompatan Lewati Atas Penghalang." },
  { "en": "Bedanya 'Fonon' Dan 'Foton' Dalam Momentum?", "id": "Fonon Kuasimomentum, Foton Momentum Sebenarnya." },
  { "en": "Bedanya 'Eksiton-Polariton' Dan 'Eksiton'?", "id": "Polariton Adalah Kuasipartikel Kopling Eksiton-Foton." },
  { "en": "Bedanya 'Quantum Annealing' Dan 'QAOA (Quantum Approximate Optimization Algorithm)'?", "id": "QAOA Dijalankan Di Komputer Kuantum Gate-Based." },
  { "en": "Bedanya 'Kode Permukaan (Surface Code)' Dan 'Kode Torik'?", "id": "Kode Permukaan Variasi Kode Torik Dengan Batas." },
  { "en": "Bedanya 'Teleportasi Kuantum' Dan 'Pengkodean Superdense'?", "id": "Teleportasi Kirim Keadaan, Superdense Kirim Dua Bit Klasik." },
  { "en": "Bedanya 'Analisis Ketercapaian' Dan 'Analisis Stabilitas'?", "id": "Ketercapaian Set Keadaan, Stabilitas Konvergensi." },
  { "en": "Bedanya 'Elektroporasi' Dan 'Sonoporasi'?", "id": "Elektroporasi Gunakan Listrik, Sonoporasi Gunakan Suara." },
  { "en": "Bedanya 'Bioimpedansi' Dan 'Biopotensial'?", "id": "Impedansi Respon Pasif, Potensial Sinyal Aktif." },
  { "en": "Bedanya 'Alat Pacu Jantung' Dan 'ICD (Implantable Cardioverter-Defibrillator)'?", "id": "ICD Dapat Memberikan Kejut Listrik (Defibrilasi)." },
  { "en": "Bedanya 'Peta Grid Okupansi' Dan 'Peta Topologis'?", "id": "Grid Geometris, Topologis Hubungan Antar Tempat." },
  { "en": "Bedanya 'Kontroler PID' Dan 'State-Feedback' Untuk Robot?", "id": "State-Feedback Gunakan Semua Informasi Keadaan." },
  { "en": "Bedanya 'Pohon Merah-Hitam' Dan 'Pohon AVL'?", "id": "AVL Lebih Seimbang, Merah-Hitam Rotasi Lebih Sedikit." },
  { "en": "Bedanya 'Pohon B' Dan 'Pohon B+'?", "id": "B+ Simpan Data Hanya Di Daun, Efisien." },
  { "en": "Bedanya 'Consistent Hashing' Dan 'Rendezvous Hashing'?", "id": "Keduanya Teknik Hashing Terdistribusi, Beda Algoritma." },
  { "en": "Bedanya 'FFT (Fast Fourier Transform)' Dan 'NTT (Number Theoretic Transform)'?", "id": "NTT Aritmatika Modular, Tanpa Error Floating Point." },
  { "en": "Bedanya 'Filter Wiener' Dan 'Filter LMS (Least Mean Squares)'?", "id": "Wiener Optimal Teoritis, LMS Adaptif Praktis." },
  { "en": "Bedanya 'SVM (Space Vector Modulation)' Dan 'SHE (Selective Harmonic Elimination)'?", "id": "SHE Targetkan Harmonisa Spesifik, SVM Optimalkan Switching." },
  { "en": "Bedanya 'Filter Daya Aktif' Dan 'Filter Daya Hibrida'?", "id": "Hibrida Menggabungkan Keuntungan Filter Aktif Dan Pasif." },
  { "en": "Bedanya 'Opsi IPv4' Dan 'Header Ekstensi IPv6'?", "id": "Ekstensi IPv6 Lebih Efisien Dan Fleksibel." },
  { "en": "Bedanya 'Protokol Distance Vector' Dan 'Path Vector'?", "id": "Path Vector (BGP) Termasuk Informasi Jalur AS." },
  { "en": "Bedanya 'STA (Static Timing Analysis)' Dan 'DTA (Dynamic Timing Analysis)'?", "id": "STA Tanpa Vektor, DTA Gunakan Simulasi." },
  { "en": "Bedanya 'DFM (Design for Manufacturability)' Dan 'DFY (Design for Yield)'?", "id": "DFY Adalah Bagian Dari DFM, Fokus Pada Yield." },
  { "en": "Bedanya 'Interrupt' Dan 'Exception'?", "id": "Interrupt Eksternal Asinkron, Exception Internal Sinkron." },
  { "en": "Bedanya 'System Call' Dan 'Interrupt'?", "id": "System Call Adalah Interrupt Perangkat Lunak." },
  { "en": "Bedanya 'Process' Dan 'Job'?", "id": "Job Bisa Terdiri Dari Satu Atau Lebih Proses." },
  { "en": "Bedanya 'Semaphore' Dan 'Condition Variable'?", "id": "Condition Variable Tunggu Kondisi, Semaphore Hitung Akses." },
  { "en": "Bedanya 'Deadlock Avoidance' Dan 'Deadlock Prevention'?", "id": "Prevention Cegah Kondisi, Avoidance Cek Permintaan." },
  { "en": "Bedanya 'Virtual Address' Dan 'Physical Address'?", "id": "Virtual Di Proses, Physical Di Memori Fisik." },
  { "en": "Bedanya 'MMU (Memory Management Unit)' Dan 'CPU'?", "id": "MMU Bagian CPU Yang Terjemahkan Alamat." },
  { "en": "Bedanya 'Paging' Dan 'Swapping'?", "id": "Paging Tukar Halaman, Swapping Tukar Seluruh Proses." },
  { "en": "Bedanya 'File System' Dan 'Database'?", "id": "Database Lebih Terstruktur, Dukung Kueri Kompleks." },
  { "en": "Bedanya 'FAT32' Dan 'NTFS'?", "id": "NTFS Lebih Modern, Dukung File Besar Dan Keamanan." },
  { "en": "Bedanya 'Ext4' Dan 'Btrfs'?", "id": "Btrfs Punya Fitur Modern Seperti Snapshot." },
  { "en": "Bedanya 'RAID 0' Dan 'JBOD'?", "id": "RAID 0 Gabungkan Jadi Volume Tunggal (Striping)." },
  { "en": "Bedanya 'RAID 5' Dan 'RAID 10'?", "id": "RAID 10 (Stripe of Mirrors) Kinerja Tulis Lebih Baik." },
  { "en": "Bedanya 'TCP' Dan 'IP'?", "id": "TCP Di Atas IP, Sediakan Keandalan." },
  { "en": "Bedanya 'UDP' Dan 'IP'?", "id": "UDP Di Atas IP, Sediakan Port." },
  { "en": "Bedanya 'Port' Dan 'Soket'?", "id": "Soket Kombinasi Alamat IP Dan Port." },
  { "en": "Bedanya 'HTTP' Dan 'TCP'?", "id": "HTTP Protokol Aplikasi Yang Berjalan Di Atas TCP." },
  { "en": "Bedanya 'DNS' Dan 'HTTP'?", "id": "DNS Terjemahkan Nama Ke IP, HTTP Transfer Data." },
  { "en": "Bedanya 'URL' Dan 'Domain Name'?", "id": "Domain Name Bagian Dari URL." },
  { "en": "Bedanya 'HTML' Dan 'HTTP'?", "id": "HTTP Protokol Transfer, HTML Format Dokumen." },
  { "en": "Bedanya 'CSS' Dan 'JavaScript'?", "id": "CSS Untuk Gaya, JavaScript Untuk Interaktivitas." },
  { "en": "Bedanya 'Frontend' Dan 'UI (User Interface)'?", "id": "UI Adalah Bagian Visual Dari Frontend." },
  { "en": "Bedanya 'Backend' Dan 'Database'?", "id": "Backend Berisi Logika, Database Simpan Data." },
  { "en": "Bedanya 'API' Dan 'CLI (Command-Line Interface)'?", "id": "API Antarmuka Program, CLI Antarmuka Teks." },
  { "en": "Bedanya 'SDK (Software Development Kit)' Dan 'Library'?", "id": "SDK Kumpulan Alat, Library Kode Siap Pakai." },
  { "en": "Bedanya 'Framework' Dan 'Library'?", "id": "Framework Tentukan Alur, Library Dipanggil Sesuai Kebutuhan." },
  { "en": "Bedanya 'Compiler' Dan 'Linker'?", "id": "Compiler Hasilkan Kode Objek, Linker Gabungkan." },
  { "en": "Bedanya 'Object Code' Dan 'Executable Code'?", "id": "Executable Siap Dijalankan, Object Code Belum." },
  { "en": "Bedanya 'Static Library' Dan 'Shared Object (.so)'?", "id": "Keduanya Pustaka, .so Dimuat Saat Runtime." },
  { "en": "Bedanya 'Debugging' Dan 'Profilng'?", "id": "Debugging Cari Bug, Profiling Cari Bottleneck." },
  { "en": "Bedanya 'Stack Trace' Dan 'Core Dump'?", "id": "Stack Trace Riwayat Panggilan, Core Dump Memori Proses." },
  { "en": "Bedanya 'Breakpoint' Dan 'Watchpoint'?", "id": "Breakpoint Henti Di Kode, Watchpoint Henti Di Data." },
  { "en": "Bedanya 'Git' Dan 'Docker'?", "id": "Git Kontrol Versi Kode, Docker Kontrol Lingkungan." },
  { "en": "Bedanya 'Container' Dan 'Image'?", "id": "Image Template, Container Instansi Berjalan." },
  { "en": "Bedanya 'Virtual Machine' Dan 'Emulator'?", "id": "VM Virtualisasi Hardware, Emulator Tiru Hardware." },
  { "en": "Bedanya 'IaaS', 'PaaS', Dan 'SaaS'?", "id": "Tingkat Abstraksi Berbeda: Infrastruktur, Platform, Software." },
  { "en": "Bedanya 'Public Cloud' Dan 'Private Cloud'?", "id": "Public Milik Penyedia, Private Milik Sendiri." },
  { "en": "Bedanya 'Hybrid Cloud' Dan 'Multi-Cloud'?", "id": "Hybrid Gabungan Public/Private, Multi Banyak Public." },
  { "en": "Bedanya 'Serverless' Dan 'FaaS (Function as a Service)'?", "id": "FaaS Implementasi Populer Dari Arsitektur Serverless." },
  { "en": "Bedanya 'SQL' Dan 'Transact-SQL (T-SQL)'?", "id": "T-SQL Dialek SQL Milik Microsoft." },
  { "en": "Bedanya 'Stored Procedure' Dan 'Function'?", "id": "Function Kembalikan Nilai Tunggal, Procedure Tidak." },
  { "en": "Bedanya 'Trigger' Dan 'Stored Procedure'?", "id": "Trigger Dijalankan Otomatis, Procedure Dipanggil." },
  { "en": "Bedanya 'View' Dan 'Materialized View'?", "id": "Materialized View Simpan Hasil, View Tidak." },
  { "en": "Bedanya 'Primary Key' Dan 'Unique Key'?", "id": "Primary Key Tidak Boleh Null, Unique Boleh." },
  { "en": "Bedanya 'Foreign Key' Dan 'Index'?", "id": "Foreign Key Integritas, Index Kinerja." },
  { "en": "Bedanya 'Clustered Index' Dan 'Non-Clustered Index'?", "id": "Clustered Urutkan Data Fisik, Hanya Boleh Satu." },
  { "en": "Bedanya 'Row-level lock' Dan 'Table-level lock'?", "id": "Row-level Izinkan Konkurensi Lebih Tinggi." },
  { "en": "Bedanya 'Deadlock' Dan 'Livelock' Dalam Database?", "id": "Sama Seperti Di OS, Deadlock Tunggu, Livelock Sibuk." },
  { "en": "Bedanya 'ACID' Dan 'CRUD'?", "id": "ACID Properti Transaksi, CRUD Operasi Data." },
  { "en": "Bedanya 'Otentikasi' Dan 'Otorisasi'?", "id": "Otentikasi Siapa, Otorisasi Boleh Apa." },
  { "en": "Bedanya 'Symmetric Encryption' Dan 'Asymmetric Encryption'?", "id": "Symmetric Satu Kunci, Asymmetric Dua Kunci." },
  { "en": "Bedanya 'Hashing' Dan 'Salting'?", "id": "Salting Tambah Acak Ke Hashing, Lebih Aman." },
  { "en": "Bedanya 'Digital Signature' Dan 'MAC'?", "id": "Signature Gunakan Kunci Asimetris, MAC Simetris." },
  { "en": "Bedanya 'SSL/TLS' Dan 'VPN'?", "id": "SSL/TLS Amankan Koneksi, VPN Amankan Jaringan." },
  { "en": "Bedanya 'Firewall' Dan 'Antivirus'?", "id": "Firewall Jaringan, Antivirus Perangkat." },
  { "en": "Bedanya 'IDS' Dan 'IPS'?", "id": "IDS Deteksi, IPS Cegah." },
  { "en": "Bedanya 'Phishing' Dan 'Spear Phishing'?", "id": "Spear Phishing Sangat Tertarget Dan Personal." },
  { "en": "Bedanya 'Virus' Dan 'Malware'?", "id": "Virus Adalah Salah Satu Jenis Malware." },
  { "en": "Bedanya 'Trojan' Dan 'Rootkit'?", "id": "Rootkit Sembunyikan Keberadaan Malware Lain." },
  { "en": "Bedanya 'DoS' Dan 'DDoS' Attack?", "id": "DDoS Serangan Dari Banyak Sumber Terdistribusi." },
  { "en": "Bedanya 'Zero-Day Exploit' Dan 'Patch'?", "id": "Patch Adalah Perbaikan Untuk Kerentanan." },
  { "en": "Bedanya 'Klasifikasi' Dan 'Regresi'?", "id": "Klasifikasi Kategori, Regresi Nilai Kontinu." },
  { "en": "Bedanya 'Supervised' Dan 'Unsupervised Learning'?", "id": "Supervised Pakai Label, Unsupervised Tidak." },
  { "en": "Bedanya 'Reinforcement Learning' Dan 'Supervised Learning'?", "id": "Reinforcement Belajar Dari Umpan Balik (Reward)." },
  { "en": "Bedanya 'Training Data' Dan 'Validation Data'?", "id": "Training Untuk Latih, Validation Untuk Tuning." },
  { "en": "Bedanya 'Validation Data' Dan 'Test Data'?", "id": "Validation Untuk Tuning, Test Untuk Evaluasi Akhir." },
  { "en": "Bedanya 'Overfitting' Dan 'Generalization'?", "id": "Generalization Kemampuan Model Bekerja Pada Data Baru." },
  { "en": "Bedanya 'Bias-Variance Tradeoff' Dan 'Overfitting'?", "id":"Overfitting Terjadi Saat Variance Tinggi, Bias Rendah." },
  { "en": "Bedanya 'Loss Function' Dan 'Metric'?", "id": "Loss Dioptimalkan, Metric Untuk Evaluasi Manusia." },
  { "en": "Bedanya 'Gradient Descent' Dan 'Normal Equation'?", "id": "Normal Equation Solusi Analitik, Gradient Descent Iteratif." },
  { "en": "Bedanya 'Feature Scaling' Dan 'Feature Engineering'?", "id": "Scaling Bagian Dari Engineering, Ubah Skala." },
  { "en": "Apa Bedanya 'Konstanta Dielektrik' Dan 'Indeks Bias'?", "id": "Indeks Bias Akar Kuadrat Dari Konstanta Dielektrik." },
  { "en": "Bedanya 'Efek Zeeman' Dan 'Efek Stark'?", "id": "Zeeman Pemisahan Karena Medan Magnet, Stark Medan Listrik." },
  { "en": "Bedanya 'Pergeseran Lamb (Lamb Shift)' Dan 'Struktur Halus'?", "id": "Pergeseran Lamb Efek Elektrodinamika Kuantum." },
  { "en": "Bedanya 'Quantum Annealing' Dan 'Simulasi Kuantum'?", "id": "Annealing Optimisasi, Simulasi Modelkan Sistem Kuantum." },
  { "en": "Bedanya 'Qiskit' Dan 'Cirq'?", "id": "Keduanya Kerangka Kerja Pemrograman Kuantum, Beda Pengembang." },
  { "en": "Bedanya 'Koreksi Kesalahan Kuantum' Dan 'Mitigasi Kesalahan'?", "id": "Koreksi Aktif Perbaiki, Mitigasi Kurangi Dampak." },
  { "en": "Bedanya 'Gramian Observabilitas' Dan 'Gramian Kontrolabilitas'?", "id": "Keduanya Matriks Yang Menentukan Sifat Sistem." },
  { "en": "Bedanya 'Kontrol Bang-Bang' Dan 'Kontrol Mode Geser'?", "id": "Mode Geser Lebih Robust Terhadap Ketidakpastian." },
  { "en": "Bedanya 'Bio-MEMS' Dan 'Mikrofluida'?", "id": "Mikrofluida Adalah Sub-bidang Penting Dalam Bio-MEMS." },
  { "en": "Bedanya 'PCR' Dan 'qPCR (Quantitative PCR)'?", "id": "qPCR Mengukur Jumlah DNA Secara Real-time." },
  { "en": "Bedanya 'Kinematika Maju' Dan 'Dinamika Maju'?", "id": "Kinematika Posisi, Dinamika Akselerasi." },
  { "en": "Bedanya 'Ruang Tugas' Dan 'Ruang Sendi (Joint Space)'?", "id": "Tugas Dunia Luar, Sendi Konfigurasi Internal." },
  { "en": "Bedanya 'Pemangkasan Alfa-Beta' Dan 'MCTS (Monte Carlo Tree Search)'?", "id": "MCTS Gunakan Sampling Acak, Untuk Game Kompleks." },
  { "en": "Bedanya 'Trie' Dan 'Hash Table'?", "id": "Trie Efisien Untuk Pencarian Prefix." },
  { "en": "Bedanya 'Analisis Cepstral' Dan 'Analisis Spektral'?", "id": "Cepstral Spektrum Dari Spektrum, Untuk Deteksi Gema." },
  { "en": "Bedanya 'Algoritma Goertzel' Dan 'FFT'?", "id": "Goertzel Efisien Untuk Deteksi Frekuensi Tunggal." },
  { "en": "Bedanya 'IGBT' Dan 'MCT (MOS-Controlled Thyristor)'?", "id": "MCT Punya Karakteristik Thyristor Dengan Kontrol MOS." },
  { "en": "Bedanya 'Transformator Gate Drive' Dan 'Optocoupler'?", "id": "Keduanya Isolasi, Trafo Transfer Daya Lebih Baik." },
  { "en": "Bedanya 'Anycast IPv6' Dan 'Anycast IPv4'?", "id": "IPv6 Punya Dukungan Anycast Bawaan Yang Lebih Baik." },
  { "en": "Bedanya 'MPLS' Dan 'Segment Routing'?", "id": "Segment Routing Lebih Sederhana, Tanpa State Di Tengah." },
  { "en": "Bedanya 'Place and Route' Dan 'Floorplanning'?", "id": "Floorplanning Penempatan Awal Blok, Place and Route Detail." },
  { "en": "Bedanya 'DRC (Design Rule Checking)' Dan 'ERC (Electrical Rule Checking)'?", "id": "DRC Geometri, ERC Aturan Kelistrikan." },
  { "en": "Bedanya 'Hukum Pertama' Dan 'Kedua Termodinamika'?", "id": "Pertama Konservasi Energi, Kedua Arah Proses." },
  { "en": "Bedanya 'Entropi' Dan 'Informasi'?", "id": "Informasi Adalah Pengurangan Entropi (Ketidakpastian)." },
  { "en": "Bedanya 'Bit' Dan 'Nat'?", "id": "Bit Logaritma Basis Dua, Nat Basis e." },
  { "en": "Bedanya 'Kompresi Lossless' Dan 'Kode Huffman'?", "id": "Kode Huffman Adalah Algoritma Kompresi Lossless." },
  { "en": "Bedanya 'Arithmetic Coding' Dan 'Huffman Coding'?", "id": "Arithmetic Coding Bisa Mencapai Kompresi Lebih Optimal." },
  { "en": "Bedanya 'Lempel-Ziv (LZ77/LZ78)' Dan 'Kode Huffman'?", "id": "Lempel-Ziv Berbasis Kamus, Huffman Berbasis Statistik." },
  { "en": "Bedanya 'Kapasitas Kanal' Dan 'Throughput'?", "id": "Kapasitas Batas Teoritis, Throughput Laju Aktual." },
  { "en": "Bedanya 'Hamming Distance' Dan 'Edit Distance'?", "id": "Hamming Panjang Sama, Edit Bisa Berbeda." },
  { "en": "Bedanya 'Kode Hamming' Dan 'Kode Reed-Solomon'?", "id": "Reed-Solomon Bekerja Pada Blok Simbol, Tahan Burst Error." },
  { "en": "Bedanya 'Hard-decision' Dan 'Soft-decision Decoding'?", "id": "Soft-decision Gunakan Informasi Probabilitas, Lebih Baik." },
  { "en": "Bedanya 'Interleaving' Dan 'Forward Error Correction (FEC)'?", "id": "Interleaving Menyebar Error, Bantu Kinerja FEC." },
  { "en": "Bedanya 'Modem' Dan 'Router'?", "id": "Modem Koneksi Ke Internet, Router Buat Jaringan Lokal." },
  { "en": "Bedanya 'Switch' Dan 'Router'?", "id": "Switch Lapisan 2 (MAC), Router Lapisan 3 (IP)." },
  { "en": "Bedanya 'Bridge' Dan 'Switch'?", "id": "Switch Adalah Bridge Multi-port Yang Lebih Canggih." },
  { "en": "Bedanya 'Repeater' Dan 'Hub'?", "id": "Hub Adalah Repeater Multi-port." },
  { "en": "Bedanya 'Access Point' Dan 'Router'?", "id": "Access Point Tambah Wi-Fi, Router Punya Banyak Fungsi." },
  { "en": "Bedanya 'Firewall' Dan 'Proxy Server'?", "id": "Firewall Filter Paket, Proxy Perantara Koneksi." },
  { "en": "Bedanya 'VPN' Dan 'Remote Desktop'?", "id": "VPN Hubungkan Jaringan, Remote Desktop Akses Komputer." },
  { "en": "Bedanya 'Intranet' Dan 'Extranet'?", "id": "Intranet Internal, Extranet Buka Akses Ke Pihak Luar." },
  { "en": "Bedanya 'Bandwidth' Dan 'Latency'?", "id": "Bandwidth Ukuran Pipa, Latency Waktu Tempuh." },
  { "en": "Bedanya 'Ping' Dan 'Traceroute'?", "id": "Ping Cek Konektivitas, Traceroute Lacak Jalur." },
  { "en": "Bedanya 'DNS Record A' Dan 'CNAME'?", "id": "A Memetakan Ke IP, CNAME Ke Nama Lain." },
  { "en": "Bedanya 'DNS Record MX' Dan 'TXT'?", "id": "MX Untuk Mail Server, TXT Untuk Teks." },
  { "en": "Bedanya 'DHCP Server' Dan 'DNS Server'?", "id": "DHCP Beri Alamat IP, DNS Terjemahkan Nama." },
  { "en": "Bedanya 'Subnetting' Dan 'VLAN (Virtual LAN)'?", "id": "Subnetting Logis Lapisan 3, VLAN Logis Lapisan 2." },
  { "en": "Bedanya 'Spanning Tree Protocol (STP)' Dan 'Routing Protocol'?", "id": "STP Cegah Loop Di Lapisan 2." },
  { "en": "Bedanya 'Port Mirroring' Dan 'Network Tap'?", "id": "Tap Perangkat Keras, Mirroring Fitur Switch." },
  { "en": "Bedanya 'SNMP (Simple Network Management Protocol)' Dan 'NetFlow'?", "id": "SNMP Manajemen Perangkat, NetFlow Analisis Lalu Lintas." },
  { "en": "Bedanya 'Quality of Service (QoS)' Dan 'Class of Service (CoS)'?", "id": "CoS Di Lapisan 2, QoS Di Lapisan 3." },
  { "en": "Bedanya 'Packet Loss' Dan 'Jitter'?", "id": "Loss Paket Hilang, Jitter Variasi Tiba." },
  { "en": "Bedanya 'TCP Windowing' Dan 'Congestion Control'?", "id": "Windowing Kontrol Aliran, Congestion Kontrol Kemacetan." },
  { "en": "Bedanya 'Wireless' Dan 'Wired' Network?", "id": "Wireless Gunakan Gelombang Radio, Wired Gunakan Kabel." },
  { "en": "Bedanya 'Wi-Fi' Dan 'Cellular'?", "id": "Wi-Fi Jangkauan Lokal, Cellular Jangkauan Luas." },
  { "en": "Bedanya '4G' Dan '5G'?", "id": "5G Punya Latensi Sangat Rendah Dan Kecepatan Tinggi." },
  { "en": "Bedanya 'Bluetooth' Dan 'NFC'?", "id": "NFC Jarak Sangat Dekat, Tidak Perlu Pairing." },
  { "en": "Bedanya 'RFID' Dan 'Barcode'?", "id": "RFID Gunakan Radio, Tidak Perlu Kontak Visual." },
  { "en": "Bedanya 'Operating System' Dan 'Firmware'?", "id": "Firmware Perangkat Lunak Level Rendah Untuk Hardware." },
  { "en": "Bedanya 'Kernel' Dan 'OS'?", "id": "Kernel Inti Dari OS, Kelola Hardware." },
  { "en": "Bedanya 'BIOS' Dan 'Bootloader'?", "id": "BIOS Inisialisasi Hardware, Bootloader Muat OS." },
  { "en": "Bedanya 'CPU' Dan 'SoC (System-on-Chip)'?", "id": "SoC Integrasikan CPU Dengan Komponen Lain." },
  { "en": "Bedanya 'GPU' Dan 'VPU (Vision Processing Unit)'?", "id": "VPU Dioptimalkan Untuk Tugas Computer Vision." },
  { "en": "Bedanya 'NPU (Neural Processing Unit)' Dan 'GPU'?", "id": "NPU Dioptimalkan Untuk Operasi Jaringan Saraf." },
  { "en": "Bedanya 'RAM' Dan 'Cache'?", "id": "Cache Jauh Lebih Cepat, Berada Di Antara CPU Dan RAM." },
  { "en": "Bedanya 'L1 Cache' Dan 'L2 Cache'?", "id": "L1 Lebih Kecil Dan Cepat Dari L2." },
  { "en": "Bedanya 'Volatile' Dan 'Non-Volatile' Memory?", "id": "Volatile Butuh Daya, Non-Volatile Tidak." },
  { "en": "Bedanya 'SSD' Dan 'eMMC'?", "id": "SSD Jauh Lebih Cepat Dari eMMC." },
  { "en": "Bedanya 'SATA' Dan 'PCIe'?", "id": "PCIe Bus Jauh Lebih Cepat Dari SATA." },
  { "en": "Bedanya 'USB 3.0' Dan 'USB-C'?", "id": "USB 3.0 Standar Kecepatan, USB-C Bentuk Konektor." },
  { "en": "Bedanya 'Thunderbolt' Dan 'DisplayPort'?", "id": "Thunderbolt Gabungkan PCIe Dan DisplayPort." },
  { "en": "Bedanya 'Power Supply Unit (PSU)' Dan 'Baterai'?", "id": "PSU Konversi Daya AC, Baterai Simpan Daya DC." },
  { "en": "Bedanya 'ATX' Dan 'Micro-ATX'?", "id": "Micro-ATX Ukuran Motherboard Yang Lebih Kecil." },
  { "en": "Bedanya 'Heatsink' Dan 'Fan'?", "id": "Heatsink Menyerap Panas, Fan Membuang Panas." },
  { "en": "Bedanya 'Water Cooling' Dan 'Air Cooling'?", "id": "Water Cooling Lebih Efisien Tapi Lebih Kompleks." },
  { "en": "Bedanya 'Overclocking' Dan 'Underclocking'?", "id": "Overclocking Tingkatkan, Underclocking Turunkan Kecepatan." },
  { "en": "Bedanya 'Voltage' Dan 'Amperage'?", "id": "Voltage Potensial, Amperage Aliran." },
  { "en": "Bedanya 'Watt' Dan 'Volt-Ampere (VA)'?", "id": "Watt Daya Nyata, VA Daya Semu." },
  { "en": "Bedanya 'Kilowatt (kW)' Dan 'Kilowatt-hour (kWh)'?", "id": "kW Daya, kWh Energi." },
  { "en": "Bedanya 'Single-Phase' Dan 'Three-Phase' Power?", "id": "Three-Phase Lebih Efisien Untuk Beban Besar." },
  { "en": "Bedanya 'AC' Dan 'DC'?", "id": "AC Bolak-balik, DC Searah." },
  { "en": "Bedanya 'Ground' Dan 'Neutral'?", "id": "Ground Keamanan, Neutral Jalur Kembali." },
  { "en": "Bedanya 'Fuse' Dan 'Circuit Breaker'?", "id": "Fuse Sekali Pakai, Breaker Bisa Direset." },
  { "en": "Bedanya 'GFCI (Ground Fault Circuit Interrupter)' Dan 'AFCI (Arc Fault Circuit Interrupter)'?", "id": "GFCI Lindungi Dari Kejut, AFCI Dari Kebakaran." },
  { "en": "Bedanya 'Surge Protector' Dan 'UPS (Uninterruptible Power Supply)'?", "id": "UPS Juga Sediakan Baterai Cadangan." },
  { "en": "Bedanya 'Inverter' Dan 'Generator'?", "id": "Inverter Ubah DC Ke AC, Generator Buat Listrik." },
  { "en": "Bedanya 'Solar Panel' Dan 'Solar Thermal Collector'?", "id": "Panel Hasilkan Listrik, Kolektor Hasilkan Panas." },
  { "en": "Bedanya 'LED' Dan 'Incandescent Bulb'?", "id": "LED Jauh Lebih Efisien Dan Tahan Lama." },
  { "en": "Bedanya 'Lumen' Dan 'Candela'?", "id": "Lumen Total Cahaya, Candela Intensitas Arah." },
  { "en": "Bedanya 'CRI (Color Rendering Index)' Dan 'Kelvin'?", "id": "CRI Akurasi Warna, Kelvin Suhu Warna." },
  { "en": "Apa Bedanya 'Radiasi Cherenkov' Dan 'Bremsstrahlung'?", "id": "Cherenkov Dari Kecepatan, Bremsstrahlung Dari Perlambatan." },
  { "en": "Bedanya 'Anihilasi' Dan 'Produksi Pasangan'?", "id": "Anihilasi Materi-Antimateri Jadi Energi, Produksi Sebaliknya." },
  { "en": "Bedanya 'Quantum Dot' Dan 'Quantum Well' Dalam Pengurungan?", "id": "Dot Terkurung Tiga Dimensi, Well Satu Dimensi." },
  { "en": "Bedanya 'Quantum Annealing' Dan 'VQE (Variational Quantum Eigensolver)'?", "id": "Annealing Analog, VQE Hibrida Kuantum-Klasik." },
  { "en": "Bedanya 'Kriptografi Kuantum' Dan 'Kriptografi Klasik'?", "id": "Kuantum Aman Berdasarkan Fisika, Klasik Berdasarkan Matematika." },
  { "en": "Bedanya 'Kontrol Umpan Maju' Dan 'Kontrol Bertingkat (Cascade)'?", "id": "Cascade Gunakan Dua Loop, Umpan Maju Satu." },
  { "en": "Bedanya 'Kontrol Logika Fuzzy' Dan 'Jaringan Saraf'?", "id": "Fuzzy Berbasis Aturan, Jaringan Saraf Belajar Dari Data." },
  { "en": "Bedanya 'Gelombang Alfa EEG' Dan 'Gelombang Beta'?", "id": "Alfa Rileks, Beta Aktif Dan Waspada." },
  { "en": "Bedanya 'Relaksasi T1 MRI' Dan 'Relaksasi T2'?", "id": "T1 Pemulihan Longitudinal, T2 Peluruhan Transversal." },
  { "en": "Bedanya 'SLAM' Dan 'Multi-agent SLAM'?", "id": "Multi-agent Melibatkan Banyak Robot Yang Berkolaborasi." },
  { "en": "Bedanya 'Matriks Jacobian' Dan 'Hessian' Dalam Optimisasi?", "id": "Jacobian Turunan Pertama, Hessian Turunan Kedua." },
  { "en": "Bedanya 'Blockchain' Dan 'DAG (Directed Acyclic Graph)'?", "id": "DAG Tidak Punya Blok, Lebih Skalabel." },
  { "en": "Bedanya 'Proof-of-Work' Dan 'Proof-of-Authority'?", "id": "Authority Berdasarkan Reputasi, Work Berdasarkan Komputasi." },
  { "en": "Bedanya 'Transformasi Laplace' Dan 'Fourier'?", "id": "Laplace Lebih Umum, Termasuk Stabilitas Sistem." },
  { "en": "Bedanya 'Z-Transform' Dan 'DTFT (Discrete-Time Fourier Transform)'?", "id": "DTFT Adalah Z-Transform Di Lingkaran Satuan." },
  { "en": "Bedanya 'Perangkat Silikon (Si)' Dan 'Silikon Karbida (SiC)'?", "id": "SiC Tahan Suhu Dan Tegangan Lebih Tinggi." },
  { "en": "Bedanya 'MMC (Modular Multilevel Converter)' Dan 'VSC (Voltage Source Converter)' Dua Level?", "id": "MMC Hasilkan Gelombang Lebih Baik, Distorsi Rendah." },
  { "en": "Bedanya 'CDN (Content Delivery Network)' Dan 'Edge Computing'?", "id": "Edge Lakukan Komputasi, CDN Hanya Caching." },
  { "en": "Bedanya '5G NR (New Radio)' Dan 'LTE (Long-Term Evolution)'?", "id": "NR Lebih Cepat, Latensi Lebih Rendah, Lebih Fleksibel." },
  { "en": "Bedanya 'Yield' Dan 'Binning'?", "id": "Binning Mengelompokkan Chip Berdasarkan Kinerja Setelah Yield." },
  { "en": "Bedanya 'Sel Standar' Dan 'Sel Kustom'?", "id": "Sel Kustom Didesain Manual, Kinerja Maksimal." },
  { "en": "Bedanya 'Logika Deduktif' Dan 'Induktif'?", "id": "Deduktif Umum Ke Khusus, Induktif Sebaliknya." },
  { "en": "Bedanya 'Abduktif' Dan 'Induktif'?", "id": "Abduktif Membuat Penjelasan Terbaik, Induktif Generalisasi." },
  { "en": "Bedanya 'Aksioma' Dan 'Teorema'?", "id": "Aksioma Diterima Benar, Teorema Perlu Dibuktikan." },
  { "en": "Bedanya 'Postulat' Dan 'Hipotesis'?", "id": "Postulat Asumsi Awal, Hipotesis Dugaan Yang Diuji." },
  { "en": "Bedanya 'Korelasi' Dan 'Sebab-Akibat (Causation)'?", "id": "Korelasi Tidak Selalu Berarti Sebab-Akibat." },
  { "en": "Bedanya 'Necessary Condition' Dan 'Sufficient Condition'?", "id": "Necessary Harus Ada, Sufficient Cukup Untuk Terjadi." },
  { "en": "Bedanya 'Paradoks' Dan 'Kontradiksi'?", "id": "Paradoks Tampak Kontradiktif, Tapi Mungkin Benar." },
  { "en": "Bedanya 'Analisis' Dan 'Sintesis'?", "id": "Analisis Memecah, Sintesis Menggabungkan." },
  { "en": "Bedanya 'Abstraksi' Dan 'Generalisasi'?", "id": "Abstraksi Sembunyikan Detail, Generalisasi Buat Konsep Umum." },
  { "en": "Bedanya 'Model' Dan 'Teori'?", "id": "Teori Penjelasan, Model Representasi." },
  { "en": "Bedanya 'Hukum' Dan 'Teori'?", "id": "Hukum Deskripsi Fenomena, Teori Penjelasan." },
  { "en": "Bedanya 'Eksperimen' Dan 'Observasi'?", "id": "Eksperimen Libatkan Manipulasi, Observasi Hanya Mengamati." },
  { "en": "Bedanya 'Variabel Independen' Dan 'Dependen'?", "id": "Independen Dimanipulasi, Dependen Diukur." },
  { "en": "Bedanya 'Variabel Kontrol' Dan 'Variabel Konfonding'?", "id": "Kontrol Dijaga Konstan, Konfonding Mengganggu." },
  { "en": "Bedanya 'Validitas Internal' Dan 'Eksternal'?", "id": "Internal Hubungan Sebab-Akibat, Eksternal Generalisasi." },
  { "en": "Bedanya 'Reliabilitas' Dan 'Validitas'?", "id": "Reliabilitas Konsistensi, Validitas Ketepatan." },
  { "en": "Bedanya 'Mean' Dan 'Expected Value'?", "id": "Expected Value Rata-rata Teoritis Jangka Panjang." },
  { "en": "Bedanya 'Median' Dan 'Mode'?", "id": "Median Nilai Tengah, Mode Nilai Paling Sering." },
  { "en": "Bedanya 'Standard Deviation' Dan 'Standard Error'?", "id": "Error Deviasi Standar Dari Rata-rata Sampel." },
  { "en": "Bedanya 'Populasi' Dan 'Sampel'?", "id": "Sampel Bagian Dari Populasi Yang Diambil." },
  { "en": "Bedanya 'Parameter' Dan 'Statistik'?", "id": "Parameter Ukuran Populasi, Statistik Ukuran Sampel." },
  { "en": "Bedanya 'Sampling Acak' Dan 'Sampling Stratifikasi'?", "id": "Stratifikasi Pastikan Representasi Dari Setiap Subgrup." },
  { "en": "Bedanya 'Sampling Klaster' Dan 'Stratifikasi'?", "id": "Klaster Pilih Grup, Stratifikasi Pilih Dari Grup." },
  { "en": "Bedanya 'Studi Longitudinal' Dan 'Cross-Sectional'?", "id": "Longitudinal Ikuti Subjek, Cross-Sectional Satu Waktu." },
  { "en": "Bedanya 'Studi Kohort' Dan 'Studi Kasus-Kontrol'?", "id": "Kohort Maju, Kasus-Kontrol Mundur." },
  { "en": "Bedanya 'Single-Blind' Dan 'Double-Blind' Study?", "id": "Double-Blind Peneliti Dan Subjek Tidak Tahu." },
  { "en": "Bedanya 'Plasebo' Dan 'Grup Kontrol'?", "id": "Plasebo Perlakuan Palsu Yang Diberikan Ke Grup Kontrol." },
  { "en": "Bedanya 'Signifikansi Statistik' Dan 'Ukuran Efek'?", "id": "Signifikansi Ada Efek, Ukuran Seberapa Besar Efek." },
  { "en": "Bedanya 'Interval Kepercayaan' Dan 'Rentang Prediksi'?", "id": "Kepercayaan Untuk Rata-rata, Prediksi Untuk Nilai Baru." },
  { "en": "Bedanya 'Regresi Linier' Dan 'Regresi Logistik'?", "id": "Linier Output Kontinu, Logistik Output Biner." },
  { "en": "Bedanya 'Klasifikasi Biner' Dan 'Multikelas'?", "id": "Biner Dua Kelas, Multikelas Lebih Dari Dua." },
  { "en": "Bedanya 'Klasifikasi Multikelas' Dan 'Multilabel'?", "id": "Multilabel Satu Sampel Bisa Punya Banyak Label." },
  { "en": "Bedanya 'Algoritma K-Nearest Neighbors (KNN)' Dan 'K-Means'?", "id": "KNN Supervised, K-Means Unsupervised." },
  { "en": "Bedanya 'Support Vector Machine (SVM)' Dan 'Pohon Keputusan'?", "id": "SVM Cari Batas Optimal, Pohon Buat Aturan." },
  { "en": "Bedanya 'Bagging' Dan 'Random Forest'?", "id": "Random Forest Adalah Bagging Dengan Seleksi Fitur." },
  { "en": "Bedanya 'Boosting' Dan 'Adaboost'?", "id": "Adaboost Adalah Algoritma Boosting Populer." },
  { "en": "Bedanya 'Gradient Boosting' Dan 'XGBoost'?", "id": "XGBoost Implementasi Gradient Boosting Yang Dioptimalkan." },
  { "en": "Bedanya 'Jaringan Saraf' Dan 'Deep Learning'?", "id": "Deep Learning Jaringan Saraf Dengan Banyak Lapisan." },
  { "en": "Bedanya 'Lapisan Konvolusi' Dan 'Lapisan Fully-Connected'?", "id": "Konvolusi Jaga Informasi Spasial, Fully-Connected Tidak." },
  { "en": "Bedanya 'Max Pooling' Dan 'Average Pooling'?", "id": "Max Ambil Nilai Maksimal, Average Rata-rata." },
  { "en": "Bedanya 'Batch Normalization' Dan 'Weight Initialization'?", "id": "Keduanya Teknik Untuk Membantu Pelatihan Jaringan." },
  { "en": "Bedanya 'Arsitektur AlexNet' Dan 'VGG'?", "id": "VGG Gunakan Filter Lebih Kecil, Lebih Dalam." },
  { "en": "Bedanya 'ResNet' Dan 'VGG'?", "id": "ResNet Gunakan Koneksi Residual, Atasi Vanishing Gradient." },
  { "en": "Bedanya 'Inception Network' Dan 'ResNet'?", "id": "Inception Gunakan Modul Dengan Filter Berbagai Ukuran." },
  { "en": "Bedanya 'Autoencoder' Dan 'Variational Autoencoder (VAE)'?", "id": "VAE Belajar Distribusi Probabilitas Ruang Laten." },
  { "en": "Bedanya 'Generative Adversarial Network (GAN)' Dan 'Autoencoder'?", "id": "GAN Hasilkan Sampel Baru, Autoencoder Rekonstruksi." },
  { "en": "Bedanya 'Generator' Dan 'Diskriminator' Dalam GAN?", "id": "Generator Membuat, Diskriminator Menilai." },
  { "en": "Bedanya 'Attention' Dan 'Self-Attention'?", "id": "Self-Attention Hubungkan Posisi Berbeda Dalam Satu Urutan." },
  { "en": "Bedanya 'BERT' Dan 'GPT'?", "id": "BERT Encoder, GPT Decoder." },
  { "en": "Bedanya 'Reinforcement Learning' Dan 'Active Learning'?", "id": "Active Learning Bertanya Pada Manusia Untuk Label." },
  { "en": "Bedanya 'Multi-Agent RL' Dan 'Single-Agent RL'?", "id": "Multi-Agent Libatkan Banyak Agen Yang Berinteraksi." },
  { "en": "Bedanya 'Meta-Learning' Dan 'Transfer Learning'?", "id": "Meta-Learning Belajar Cara Belajar." },
  { "en": "Bedanya 'Zero-Shot Learning' Dan 'Few-Shot Learning'?", "id": "Zero-Shot Klasifikasi Tanpa Contoh, Few-Shot Sedikit." },
  { "en": "Bedanya 'Simulasi' Dan 'Digital Twin'?", "id": "Digital Twin Model Digital Yang Sinkron Dengan Fisik." },
  { "en": "Bedanya 'PID Controller' Dan 'Model Predictive Control (MPC)'?", "id": "MPC Gunakan Model Untuk Optimisasi Ke Depan." },
  { "en": "Bedanya 'Sistem Linier' Dan 'Sistem Affine'?", "id": "Affine Adalah Translasi Dari Sistem Linier." },
  { "en": "Bedanya 'Sistem Time-Invariant' Dan 'Sistem Periodik'?", "id": "Periodik Koefisiennya Berubah Secara Periodik." },
  { "en": "Bedanya 'Stabilitas BIBO' Dan 'Stabilitas Asimtotik'?", "id": "Asimtotik Stabilitas Internal, BIBO Eksternal." },
  { "en": "Bedanya 'Observabilitas' Dan 'Konstruksibilitas'?", "id": "Observabilitas Ke Depan, Konstruksibilitas Ke Belakang." },
  { "en": "Bedanya 'Filter Kalman' Dan 'Unscented Kalman Filter (UKF)'?", "id": "UKF Lebih Akurat Dari EKF Untuk Non-Linier." },
  { "en": "Bedanya 'Lyapunov Redesign' Dan 'Backstepping'?", "id": "Keduanya Teknik Kontrol Non-Linier Rekursif." },
  { "en": "Bedanya 'Passivity-Based Control' Dan 'Sliding Mode Control'?", "id": "Passivity Berbasis Sifat Energi Sistem." },
  { "en": "Bedanya 'Frequency-Domain' Dan 'Time-Domain Analysis'?", "id": "Frekuensi Analisis Sinusoidal, Waktu Respon Terhadap Waktu." },
  { "en": "Bedanya 'Gain Margin' Dan 'Phase Crossover Frequency'?", "id": "Gain Margin Diukur Pada Phase Crossover Frequency." },
  { "en": "Bedanya 'Phase Margin' Dan 'Gain Crossover Frequency'?", "id": "Phase Margin Diukur Pada Gain Crossover Frequency." },
  { "en": "Bedanya 'Bandwidth' Dan 'Cutoff Frequency'?", "id": "Cutoff Frequency Menentukan Batas Bandwidth." },
  { "en": "Bedanya 'Resonansi' Dan 'Frekuensi Natural'?", "id": "Resonansi Terjadi Saat Frekuensi Paksa Sama Dengan Natural." },
  { "en": "Bedanya 'Damping Ratio' Dan 'Damping Factor'?", "id": "Keduanya Berkaitan Dengan Redaman Sistem." },
  { "en": "Bedanya 'Overshoot' Dan 'Rise Time'?", "id": "Rise Time Kecepatan, Overshoot Melebihi Target." },
  { "en": "Bedanya 'Settling Time' Dan 'Steady-State Error'?", "id": "Settling Time Waktu Stabil, Error Selisih Akhir." },
  { "en": "Bedanya 'Pole' Dan 'Eigenvalue'?", "id": "Pole Adalah Eigenvalue Dari Matriks Sistem." },
  { "en": "Bedanya 'Zero' Dan 'Akar Karakteristik'?", "id": "Zero Akar Pembilang, Akar Karakteristik Dari Penyebut." },
  { "en": "Bedanya 'Fungsi Transfer' Dan 'Respon Impuls'?", "id": "Fungsi Transfer Adalah Transformasi Laplace Respon Impuls." },
  { "en": "Apa Bedanya 'Transisi Mott' Dan 'Lokalisasi Anderson'?", "id": "Mott Karena Interaksi, Anderson Karena Ketidakteraturan." },
  { "en": "Bedanya 'Efek Hall Spin Kuantum' Dan 'Efek Hall Kuantum'?", "id": "Hall Spin Tidak Butuh Medan Magnet Eksternal." },
  { "en": "Bedanya 'Skyrmion' Dan 'Meron'?", "id": "Meron Dapat Dianggap Sebagai Setengah Skyrmion." },
  { "en": "Bedanya 'VQE (Variational Quantum Eigensolver)' Dan 'QAOA (Quantum Approximate Optimization Algorithm)'?", "id": "Keduanya Algoritma Hibrida, Beda Target Masalah." },
  { "en": "Bedanya 'Koreksi Kesalahan Kuantum' Dan 'Komputasi Kuantum Tahan Gagal'?", "id": "Koreksi Adalah Komponen Kunci Untuk Komputasi Tahan Gagal." },
  { "en": "Bedanya 'Kontrol Adaptif' Dan 'Kontrol Robust'?", "id": "Adaptif Ubah Parameter, Robust Desain Tetap." },
  { "en": "Bedanya 'Norma H2' Dan 'Norma H-infinity'?", "id": "H2 Terkait Energi, H-infinity Terkait Gain Puncak." },
  { "en": "Bedanya 'ECoG (Electrocorticography)' Dan 'SEEG (Stereoelectroencephalography)'?", "id": "ECoG Di Permukaan, SEEG Elektroda Kedalaman." },
  { "en": "Bedanya 'Perangkat Medis' Dan 'Peralatan Medis'?", "id": "Perangkat Bisa Implant, Peralatan Umumnya Eksternal." },
  { "en": "Bedanya 'Robot Cartesian' Dan 'Robot SCARA'?", "id": "SCARA Cepat Di Bidang Horizontal, Sesuai Untuk Rakitan." },
  { "en": "Bedanya 'Blockchain' Dan 'Hashgraph'?", "id": "Hashgraph Tidak Punya Blok, Gunakan Gossip Protocol." },
  { "en": "Bedanya 'Proof-of-Stake (PoS)' Dan 'Delegated Proof-of-Stake (DPoS)'?", "id": "DPoS Pemegang Saham Memilih Delegasi Untuk Validasi." },
  { "en": "Bedanya 'FFT' Dan 'FrFT (Fractional Fourier Transform)'?", "id": "FrFT Generalisasi FFT Ke Domain Fraksional." },
  { "en": "Bedanya 'Cepstrum' Dan 'Bispectrum'?", "id": "Bispectrum Pertahankan Informasi Fasa, Cepstrum Tidak." },
  { "en": "Bedanya 'Konverter Flyback' Dan 'Buck-boost'?", "id": "Flyback Gunakan Trafo Untuk Isolasi Dan Simpan Energi." },
  { "en": "Bedanya 'SDN (Software-Defined Networking)' Dan 'IBN (Intent-Based Networking)'?", "id": "IBN Abstraksi Lebih Tinggi, Fokus Pada 'Apa'." },
  { "en": "Bedanya 'OSPF' Dan 'IS-IS'?", "id": "Keduanya Protokol Link-state, IS-IS Berjalan Di Lapisan 2." },
  { "en": "Bedanya 'Sel SRAM' Dan 'Sel DRAM'?", "id": "SRAM 6T, DRAM 1T1C (Jauh Lebih Padat)." },
  { "en": "Bedanya 'Analog-to-Digital Converter (ADC)' Dan 'Komparator'?", "id": "ADC Hasilkan Nilai Digital, Komparator Biner." },
  { "en": "Bedanya 'Digital-to-Analog Converter (DAC)' Dan 'Potensiometer Digital'?", "id": "DAC Hasilkan Tegangan, Potensiometer Ubah Resistansi." },
  { "en": "Bedanya 'Low-dropout (LDO) Regulator' Dan 'Switching Regulator'?", "id": "LDO Linier, Efisiensi Rendah, Noise Sangat Rendah." },
  { "en": "Bedanya 'Class-A Amplifier' Dan 'Class-AB'?", "id": "Kelas-AB Kompromi Antara Efisiensi Kelas-B Dan Linearitas Kelas-A." },
  { "en": "Bedanya 'Differential Amplifier' Dan 'Instrumentation Amplifier'?", "id": "In-Amp Punya Impedansi Input Sangat Tinggi." },
  { "en": "Bedanya 'Common-Mode Rejection Ratio (CMRR)' Dan 'Power Supply Rejection Ratio (PSRR)'?", "id": "CMRR Tolak Sinyal Sama, PSRR Tolak Noise Suplai." },
  { "en": "Bedanya 'Slew Rate' Dan 'Full-Power Bandwidth'?", "id": "Slew Rate Membatasi Full-Power Bandwidth." },
  { "en": "Bedanya 'Gain' Dan 'Bandwidth'?", "id": "Ada Trade-off, Gain Tinggi Bandwidth Rendah." },
  { "en": "Bedanya 'Phase Margin' Dan 'Stabilitas'?", "id": "Phase Margin Adalah Ukuran Kuantitatif Stabilitas." },
  { "en": "Bedanya 'Osilator' Dan 'Amplifier Dengan Umpan Balik Positif'?", "id": "Keduanya Sama, Amplifier Yang Berosilasi." },
  { "en": "Bedanya 'Kristal' Dan 'Resonator Keramik'?", "id": "Kristal Jauh Lebih Stabil Dan Akurat." },
  { "en": "Bedanya 'Phase-Locked Loop (PLL)' Dan 'Frequency-Locked Loop (FLL)'?", "id": "PLL Mengunci Fasa, FLL Hanya Frekuensi." },
  { "en": "Bedanya 'Mixer' Dan 'Multiplier'?", "id": "Mixer Adalah Multiplier Yang Digunakan Untuk Translasi Frekuensi." },
  { "en": "Bedanya 'Superheterodyne' Dan 'Homodyne' Receiver?", "id": "Superheterodyne Gunakan Frekuensi Antara (IF)." },
  { "en": "Bedanya 'Image Frequency' Dan 'Sinyal Asli'?", "id": "Image Frequency Sinyal Palsu Yang Dihasilkan Mixer." },
  { "en": "Bedanya 'Filter' Dan 'Equalizer'?", "id": "Equalizer Terdiri Dari Banyak Filter Yang Dapat Diatur." },
  { "en": "Bedanya 'Filter Aktif' Dan 'Filter Digital'?", "id": "Aktif Gunakan Op-Amp, Digital Gunakan Prosesor." },
  { "en": "Bedanya 'FIR Filter' Dan 'Moving Average Filter'?", "id": "Moving Average Adalah Jenis Sederhana FIR Filter." },
  { "en": "Bedanya 'IIR Filter' Dan 'Sirkuit RC'?", "id": "Sirkuit RC Adalah Filter IIR Orde Satu." },
  { "en": "Bedanya 'Modulasi Amplitudo (AM)' Dan 'Modulasi Frekuensi (FM)'?", "id": "AM Ubah Amplitudo, FM Ubah Frekuensi." },
  { "en": "Bedanya 'Modulasi Sudut' Dan 'Modulasi Fasa (PM)'?", "id": "PM Adalah Jenis Modulasi Sudut." },
  { "en": "Bedanya 'Bandwidth' Dan 'Bit Rate'?", "id": "Bit Rate Laju Data, Bandwidth Kapasitas Kanal." },
  { "en": "Bedanya 'Teorema Sampling Nyquist' Dan 'Aliasing'?", "id": "Sampling Di Bawah Nyquist Menyebabkan Aliasing." },
  { "en": "Bedanya 'Kuantisasi' Dan 'Sampling'?", "id": "Sampling Di Sumbu Waktu, Kuantisasi Sumbu Amplitudo." },
  { "en": "Bedanya 'Pulse Code Modulation (PCM)' Dan 'Pulse Amplitude Modulation (PAM)'?", "id": "PCM Adalah PAM Yang Telah Dikuantisasi." },
  { "en": "Bedanya 'Time Division Multiplexing (TDM)' Dan 'Statistical TDM'?", "id": "Statistical Alokasikan Slot Secara Dinamis." },
  { "en": "Bedanya 'Kode Manchester' Dan 'NRZ (Non-Return-to-Zero)'?", "id": "Manchester Gabungkan Clock Dan Data." },
  { "en": "Bedanya 'Source Coding' Dan 'Encryption'?", "id": "Coding Kompresi, Encryption Keamanan." },
  { "en": "Bedanya 'Parity Check' Dan 'Checksum'?", "id": "Checksum Lebih Kuat, Deteksi Lebih Banyak Error." },
  { "en": "Bedanya 'CRC (Cyclic Redundancy Check)' Dan 'Error Correction Code (ECC)'?", "id": "CRC Deteksi, ECC Bisa Koreksi Error." },
  { "en": "Bedanya 'Konvolusi' Dan 'Korelasi'?", "id": "Konvolusi Balikkan Sinyal, Korelasi Tidak." },
  { "en": "Bedanya 'Sistem Kausal' Dan 'Sistem Fisik'?", "id": "Sistem Fisik Harus Kausal (Tidak Bisa Prediksi)." },
  { "en": "Bedanya 'Sistem Stabil' Dan 'Sistem Tidak Stabil'?", "id": "Stabil Output Terbatas Untuk Input Terbatas." },
  { "en": "Bedanya 'Transformasi Fourier' Dan 'Power Spectral Density (PSD)'?", "id": "PSD Adalah Kuadrat Magnitudo Transformasi Fourier." },
  { "en": "Bedanya 'White Noise' Dan 'Impulse Noise'?", "id": "White Acak, Impulse Lonjakan Tajam." },
  { "en": "Bedanya 'Signal-to-Noise Ratio (SNR)' Dan 'Dynamic Range'?", "id": "Dynamic Range Rasio Sinyal Terkuat Dan Terlemah." },
  { "en": "Bedanya 'Linearity' Dan 'Time-Invariance'?", "id": "Linearity Terkait Amplitudo, Time-Invariance Terkait Waktu." },
  { "en": "Bedanya 'Respon Impuls' Dan 'Fungsi Green'?", "id": "Keduanya Konsep Yang Sama Untuk Sistem Linier." },
  { "en": "Bedanya 'Stator' Dan 'Armature'?", "id": "Armature Adalah Belitan Yang Hasilkan Daya." },
  { "en": "Bedanya 'Rotor' Dan 'Field Winding'?", "id": "Field Winding Hasilkan Medan Magnet Utama." },
  { "en": "Bedanya 'Slip Ring' Dan 'Split Ring (Commutator)'?", "id": "Slip Ring Untuk AC, Split Ring Untuk DC." },
  { "en": "Bedanya 'Motor Induksi' Dan 'Motor Asinkron'?", "id": "Keduanya Adalah Nama Yang Sama." },
  { "en": "Bedanya 'Motor Sinkron' Dan 'Alternator'?", "id": "Alternator Adalah Generator Sinkron." },
  { "en": "Bedanya 'Torsi' Dan 'Daya Kuda (Horsepower)'?", "id": "Daya Adalah Torsi Dikalikan Kecepatan Putar." },
  { "en": "Bedanya 'Efisiensi' Dan 'Faktor Daya'?", "id": "Efisiensi Daya Keluar/Masuk, Faktor Daya Nyata/Semu." },
  { "en": "Bedanya 'Starting Torque' Dan 'Breakdown Torque'?", "id": "Starting Saat Diam, Breakdown Torsi Maksimal." },
  { "en": "Bedanya 'Trafo Distribusi' Dan 'Trafo Daya'?", "id": "Trafo Daya Tegangan Lebih Tinggi, Rating Lebih Besar." },
  { "en": "Bedanya 'Inti Udara' Dan 'Inti Besi'?", "id": "Inti Besi Konsentrasikan Fluks, Induktansi Tinggi." },
  { "en": "Bedanya 'Rugi Tembaga' Dan 'Rugi Besi'?", "id": "Rugi Tembaga Karena Arus, Rugi Besi Karena Medan." },
  { "en": "Bedanya 'Autotransformer' Dan 'Variable Transformer (Variac)'?", "id": "Variac Adalah Autotransformer Yang Dapat Diatur." },
  { "en": "Bedanya 'Sistem Tenaga' Dan 'Jaringan Listrik (Grid)'?", "id": "Grid Adalah Bagian Jaringan Dari Sistem Tenaga." },
  { "en": "Bedanya 'Pembangkitan' Dan 'Transmisi'?", "id": "Pembangkitan Hasilkan, Transmisi Salurkan Daya Jarak Jauh." },
  { "en": "Bedanya 'Transmisi' Dan 'Distribusi'?", "id": "Transmisi Tegangan Tinggi, Distribusi Tegangan Rendah." },
  { "en": "Bedanya 'Substation' Dan 'Switchyard'?", "id": "Switchyard Bagian Luar Ruangan Dari Substation." },
  { "en": "Bedanya 'Busbar' Dan 'Feeder'?", "id": "Busbar Titik Kumpul, Feeder Saluran Keluar." },
  { "en": "Bedanya 'Isolator' Dan 'Lightning Arrester'?", "id": "Isolator Cegah Arus, Arrester Alihkan Lonjakan." },
  { "en": "Bedanya 'Relay' Dan 'Fuse'?", "id": "Relay Dapat Direset, Fuse Tidak." },
  { "en": "Bedanya 'Overcurrent' Dan 'Overload'?", "id": "Overcurrent Arus Berlebih, Overload Daya Berlebih." },
  { "en": "Bedanya 'Hubung Singkat' Dan 'Gangguan Tanah'?", "id": "Gangguan Tanah Adalah Hubung Singkat Ke Tanah." },
  { "en": "Bedanya 'Sistem Radial' Dan 'Sistem Cincin'?", "id": "Cincin Lebih Andal, Punya Dua Jalur Suplai." },
  { "en": "Bedanya 'Beban Puncak' Dan 'Beban Dasar'?", "id": "Beban Dasar Konstan, Beban Puncak Maksimal." },
  { "en": "Bedanya 'Load Factor' Dan 'Diversity Factor'?", "id": "Load Factor Efisiensi Penggunaan, Diversity Variasi Beban." },
  { "en": "Bedanya 'Smart Grid' Dan 'Grid Konvensional'?", "id": "Smart Grid Punya Komunikasi Dua Arah Dan Otomasi." },
  { "en": "Bedanya 'Fotovoltaik' Dan 'Energi Surya Termal'?", "id": "Fotovoltaik Langsung Jadi Listrik, Termal Jadi Panas." },
  { "en": "Bedanya 'Sel Surya Monokristalin' Dan 'Polikristalin'?", "id": "Monokristalin Lebih Efisien, Tapi Lebih Mahal." },
  { "en": "Bedanya 'Charge Controller' Dan 'Inverter'?", "id": "Controller Atur Pengisian Baterai, Inverter Ubah DC-AC." },
  { "en": "Bedanya 'MPPT (Maximum Power Point Tracking)' Dan 'PWM (Pulse Width Modulation)' Controller?", "id": "MPPT Lebih Canggih Dan Efisien Daripada PWM." },
  { "en": "Bedanya 'Baterai Lead-Acid' Dan 'Lithium-Ion'?", "id": "Lithium Kepadatan Energi Tinggi, Lebih Awet." },
  { "en": "Bedanya 'State of Charge (SoC)' Dan 'Depth of Discharge (DoD)'?", "id": "SoC Kapasitas Tersisa, DoD Kapasitas Terpakai." },
  { "en": "Bedanya 'Grid-Tied' Dan 'Off-Grid' System?", "id": "Grid-Tied Terhubung Ke Jaringan, Off-Grid Mandiri." },
  { "en": "Bedanya 'Energi Angin' Dan 'Energi Surya'?", "id": "Angin Dari Gerak Udara, Surya Dari Radiasi." },
  { "en": "Bedanya 'Energi Hidro' Dan 'Energi Pasang Surut'?", "id": "Hidro Gunakan Aliran Sungai, Pasang Surut Gerak Laut." },
  { "en": "Bedanya 'Geotermal' Dan 'Biomassa'?", "id": "Geotermal Panas Bumi, Biomassa Materi Organik." },
  { "en": "Bedanya 'Bahan Bakar Fosil' Dan 'Energi Terbarukan'?", "id": "Fosil Terbatas Dan Cemari, Terbarukan Berkelanjutan." },
  { "en": "Bedanya 'Karbon Dioksida' Dan 'Karbon Monoksida'?", "id": "Monoksida Jauh Lebih Beracun Bagi Manusia." },
  { "en": "Apa Bedanya 'Kopling Spin-Orbit' Dan 'Efek Zeeman'?", "id": "Spin-Orbit Internal, Zeeman Dari Medan Eksternal." },
  { "en": "Bedanya 'Quantum Well' Dan 'Quantum Wire'?", "id": "Well Terkurung Satu Dimensi, Wire Dua Dimensi." },
  { "en": "Bedanya 'Superkonduktor Topologis' Dan 'Konvensional'?", "id": "Topologis Punya Keadaan Tepi Yang Terproteksi." },
  { "en": "Bedanya 'Qubit' Dan 'Qutrit'?", "id": "Qubit Dua Level, Qutrit Tiga Level." },
  { "en": "Bedanya 'Supremasi Kuantum' Dan 'Komputasi Kuantum Tahan Gagal'?", "id": "Supremasi Tunjukkan Keunggulan, Tahan Gagal Bekerja Andal." },
  { "en": "Bedanya 'Fungsi Lyapunov' Dan 'Fungsi Hamiltonian'?", "id": "Lyapunov Untuk Stabilitas, Hamiltonian Untuk Energi." },
  { "en": "Bedanya 'EEG (Electroencephalography)' Dan 'fNIRS (Functional Near-Infrared Spectroscopy)'?", "id": "EEG Listrik, fNIRS Optik (Aliran Darah)." },
  { "en": "Bedanya 'Biokompatibilitas' Dan 'Bio-resorbabilitas'?", "id": "Resorbable Dapat Diserap Kembali Oleh Tubuh." },
  { "en": "Bedanya 'Prostetik' Dan 'Ortotik'?", "id": "Prostetik Menggantikan, Ortotik Mendukung Bagian Tubuh." },
  { "en": "Bedanya 'SLAM (Simultaneous Localization and Mapping)' Dan 'Sensor Fusion'?", "id": "Sensor Fusion Adalah Bagian Dari Proses SLAM." },
  { "en": "Bedanya 'Kinematika Maju' Dan 'Mundur' Dalam Solvabilitas?", "id": "Maju Unik, Mundur Bisa Punya Banyak Solusi." },
  { "en": "Bedanya 'Blockchain' Dan 'Smart Contract'?", "id": "Smart Contract Program Yang Berjalan Di Atas Blockchain." },
  { "en": "Bedanya 'Proof-of-Work' Dan 'Proof-of-Burn'?", "id": "Burn Hancurkan Koin, Work Gunakan Daya Komputasi." },
  { "en": "Bedanya 'FFT (Fast Fourier Transform)' Dan 'DHT (Discrete Hartley Transform)'?", "id": "DHT Bekerja Dengan Bilangan Riil Saja." },
  { "en": "Bedanya 'Wavelet' Dan 'Chirplet'?", "id": "Chirplet Adalah Wavelet Dengan Frekuensi Berubah." },
  { "en": "Bedanya 'Semikonduktor Silikon Karbida (SiC)' Dan 'Berlian'?", "id": "Berlian Punya Celah Pita Dan Konduktivitas Termal Tertinggi." },
  { "en": "Bedanya 'Inverter Multilevel' Dan 'Konverter Matriks'?", "id": "Matriks Konversi AC-AC Langsung, Multilevel DC-AC." },
  { "en": "Bedanya 'SDN (Software-Defined Networking)' Dan 'Network Slicing'?", "id": "Network Slicing Buat Jaringan Virtual Di Atas SDN." },
  { "en": "Bedanya 'Keamanan IPv6' Dan 'IPv4'?", "id": "IPv6 Punya IPsec Bawaan, IPv4 Opsional." },
  { "en": "Bedanya 'Floorplanning' Dan 'Power Planning'?", "id": "Power Planning Bagian Dari Floorplanning, Fokus Distribusi Daya." },
  { "en": "Bedanya 'Clock Tree Synthesis' Dan 'Reset Tree Synthesis'?", "id": "Sama-sama Distribusi Sinyal Global, Clock Lebih Kritis." },
  { "en": "Bedanya 'Algoritma Dekriptif' Dan 'Preskriptif'?", "id": "Dekriptif Apa Terjadi, Preskriptif Apa Harus Dilakukan." },
  { "en": "Bedanya 'Data Terstruktur' Dan 'Tidak Terstruktur'?", "id": "Terstruktur Punya Model, Tidak Terstruktur Tidak." },
  { "en": "Bedanya 'Data Semi-Terstruktur' Dan 'Tidak Terstruktur'?", "id": "Semi-Terstruktur Punya Tag, Tapi Tidak Kaku (XML, JSON)." },
  { "en": "Bedanya 'Metadata' Dan 'Data'?", "id": "Metadata Adalah Data Tentang Data." },
  { "en": "Bedanya 'Big Data' Dan 'High-Performance Computing (HPC)'?", "id": "Big Data Fokus Volume, HPC Fokus Komputasi." },
  { "en": "Bedanya 'Data Ingestion' Dan 'Data Integration'?", "id": "Ingestion Memasukkan Data, Integration Menggabungkan Data." },
  { "en": "Bedanya 'Data Cleansing' Dan 'Data Wrangling'?", "id": "Wrangling Proses Luas, Cleansing Bagian Darinya." },
  { "en": "Bedanya 'Data Lake' Dan 'Data Mart'?", "id": "Lake Mentah, Mart Terkurasi Untuk Departemen." },
  { "en": "Bedanya 'ETL' Dan 'Reverse ETL'?", "id": "Reverse ETL Kirim Data Dari Gudang Ke Aplikasi." },
  { "en": "Bedanya 'Data Fabric' Dan 'Data Mesh'?", "id": "Keduanya Arsitektur Data, Mesh Terdesentralisasi." },
  { "en": "Bedanya 'Business Intelligence' Dan 'Business Analytics'?", "id": "BI Lihat Masa Lalu, Analytics Prediksi Masa Depan." },
  { "en": "Bedanya 'Descriptive Analytics' Dan 'Diagnostic Analytics'?", "id": "Descriptive 'Apa', Diagnostic 'Mengapa'." },
  { "en": "Bedanya 'Predictive Analytics' Dan 'Prescriptive Analytics'?", "id": "Predictive 'Akan Terjadi', Prescriptive 'Harus Dilakukan'." },
  { "en": "Bedanya 'Data Scientist' Dan 'Data Analyst'?", "id": "Scientist Bangun Model, Analyst Buat Laporan." },
  { "en": "Bedanya 'Data Engineer' Dan 'Data Scientist'?", "id": "Engineer Bangun Pipa Data, Scientist Analisis." },
  { "en": "Bedanya 'Machine Learning Engineer' Dan 'Data Scientist'?", "id": "ML Engineer Fokus Implementasi Dan Produksi Model." },
  { "en": "Bedanya 'AI' Dan 'Machine Learning'?", "id": "Machine Learning Adalah Sub-bidang Dari AI." },
  { "en": "Bedanya 'Machine Learning' Dan 'Statistika'?", "id": "ML Fokus Prediksi, Statistika Fokus Inferensi." },
  { "en": "Bedanya 'Model Parametrik' Dan 'Non-Parametrik'?", "id": "Parametrik Asumsi Bentuk, Non-Parametrik Fleksibel." },
  { "en": "Bedanya 'Generative' Dan 'Discriminative' Model?", "id": "Generative Pelajari Distribusi, Discriminative Pelajari Batas." },
  { "en": "Bedanya 'Linear' Dan 'Non-linear' Model?", "id": "Non-linear Dapat Menangkap Hubungan Yang Lebih Kompleks." },
  { "en": "Bedanya 'Decision Boundary' Dan 'Hyperplane'?", "id": "Hyperplane Adalah Decision Boundary Linier." },
  { "en": "Bedanya 'Loss Function' Dan 'Cost Function'?", "id": "Cost Function Jumlah Atau Rata-rata Dari Loss." },
  { "en": "Bedanya 'Convex' Dan 'Non-Convex' Optimization?", "id": "Convex Punya Satu Minimum Global." },
  { "en": "Bedanya 'Global Minimum' Dan 'Local Minimum'?", "id": "Global Adalah Titik Terendah Secara Keseluruhan." },
  { "en": "Bedanya 'Gradient' Dan 'Jacobian'?", "id": "Jacobian Generalisasi Gradien Untuk Fungsi Vektor." },
  { "en": "Bedanya 'Jacobian' Dan 'Hessian'?", "id": "Hessian Matriks Turunan Kedua, Untuk Kelengkungan." },
  { "en": "Bedanya 'Stochastic' Dan 'Deterministic'?", "id": "Stochastic Libatkan Keacakan, Deterministik Tidak." },
  { "en": "Bedanya 'Backpropagation' Dan 'Automatic Differentiation'?", "id": "Backpropagation Adalah Aplikasi Autodiff Untuk Jaringan Saraf." },
  { "en": "Bedanya 'Forward Mode' Dan 'Reverse Mode' Autodiff?", "id": "Reverse Mode (Backpropagation) Efisien Untuk Banyak Input." },
  { "en": "Bedanya 'Perceptron' Dan 'Logistic Regression'?", "id": "Keduanya Klasifikasi Linier, Beda Fungsi Aktivasi." },
  { "en": "Bedanya 'Activation Function' Dan 'Transfer Function'?", "id": "Istilah Yang Sering Digunakan Secara Bergantian." },
  { "en": "Bedanya 'Softmax' Dan 'Sigmoid'?", "id": "Sigmoid Untuk Biner, Softmax Untuk Multikelas." },
  { "en": "Bedanya 'Weight' Dan 'Bias'?", "id": "Weight Skala Input, Bias Geser Output." },
  { "en": "Bedanya 'Learning Rate Decay' Dan 'Momentum'?", "id": "Decay Kurangi Laju, Momentum Percepat Arah." },
  { "en": "Bedanya 'Adam' Dan 'RMSprop'?", "id": "Adam Gabungkan RMSprop Dengan Momentum." },
  { "en": "Bedanya 'Batch Size' Dan 'Learning Rate'?", "id": "Keduanya Hyperparameter, Pengaruh Kecepatan Dan Stabilitas." },
  { "en": "Bedanya 'Data Augmentation' Dan 'Regularization'?", "id": "Augmentation Teknik Regularisasi, Buat Data Baru." },
  { "en": "Bedanya 'Early Stopping' Dan 'Dropout'?", "id": "Keduanya Teknik Mencegah Overfitting." },
  { "en": "Bedanya 'Convolution' Dan 'Cross-Correlation'?", "id": "Convolution Membalikkan Kernel, Cross-Correlation Tidak." },
  { "en": "Bedanya '1x1 Convolution' Dan 'Fully-Connected Layer'?", "id": "1x1 Convolution Bekerja Secara Spasial." },
  { "en": "Bedanya 'Dilated Convolution' Dan 'Standard Convolution'?", "id": "Dilated Punya Lubang, Perluas Bidang Reseptif." },
  { "en": "Bedanya 'Transposed Convolution' Dan 'Upsampling'?", "id": "Transposed Adalah Lapisan Yang Dapat Dipelajari." },
  { "en": "Bedanya 'RNN' Dan 'Recursive Neural Network'?", "id": "Recursive Bekerja Pada Struktur Pohon." },
  { "en": "Bedanya 'Word Embedding' Dan 'Character Embedding'?", "id": "Character Embedding Atasi Kata Tak Dikenal." },
  { "en": "Bedanya 'Attention' Dan 'Memory'?", "id": "Attention Mekanisme Fokus, Memory Simpan Informasi." },
  { "en": "Bedanya 'Transformer' Dan 'Perceiver'?", "id": "Perceiver Generalisasi Transformer Untuk Input Multimodal." },
  { "en": "Bedanya 'Autoencoder' Dan 'GAN'?", "id": "Autoencoder Belajar Representasi, GAN Belajar Distribusi." },
  { "en": "Bedanya 'VAE' Dan 'GAN'?", "id": "VAE Belajar Distribusi Eksplisit, GAN Implisit." },
  { "en": "Bedanya 'Policy Gradient' Dan 'Q-Learning'?", "id": "Policy Gradient Langsung Pelajari Policy, Q-Learning Value." },
  { "en": "Bedanya 'Actor-Critic' Dan 'Q-Learning'?", "id": "Actor-Critic Gabungkan Policy Gradient Dan Value Learning." },
  { "en": "Bedanya 'Reward' Dan 'Value Function'?", "id": "Value Adalah Ekspektasi Reward Masa Depan." },
  { "en": "Bedanya 'Markov Decision Process (MDP)' Dan 'Partially Observable MDP (POMDP)'?", "id": "POMDP Keadaan Tidak Teramati Secara Langsung." },
  { "en": "Bedanya 'Clustering Aglomeratif' Dan 'Divisif'?", "id": "Aglomeratif Bottom-up, Divisif Top-down." },
  { "en": "Bedanya 'DBSCAN' Dan 'K-Means'?", "id": "DBSCAN Temukan Bentuk Acak, Tak Perlu Jumlah Cluster." },
  { "en": "Bedanya 'Gaussian Mixture Model (GMM)' Dan 'K-Means'?", "id": "GMM Probabilistik, K-Means Deterministik." },
  { "en": "Bedanya 'One-Class SVM' Dan 'Standard SVM'?", "id": "One-Class Untuk Deteksi Anomali." },
  { "en": "Bedanya 'Isolation Forest' Dan 'One-Class SVM'?", "id": "Isolation Forest Bekerja Baik Pada Data Dimensi Tinggi." },
  { "en": "Bedanya 'Recommender System' Dan 'Search Engine'?", "id": "Recommender Proaktif, Search Reaktif." },
  { "en": "Bedanya 'Collaborative Filtering' Dan 'Content-Based Filtering'?", "id": "Collaborative Dari Pengguna, Content Dari Item." },
  { "en": "Bedanya 'Matrix Factorization' Dan 'Collaborative Filtering'?", "id": "Factorization Teknik Populer Untuk Collaborative Filtering." },
  { "en": "Bedanya 'Cold Start Problem' Dan 'Sparsity Problem'?", "id": "Cold Start Untuk Item/User Baru, Sparsity Kurang Data." },
  { "en": "Bedanya 'A/B Testing' Dan 'Interleaving'?", "id": "Interleaving Campurkan Hasil, Lebih Cepat Deteksi Perbedaan." },
  { "en": "Bedanya 'Causal Inference' Dan 'Predictive Modeling'?", "id": "Causal Cari Sebab, Predictive Cari Korelasi." },
  { "en": "Bedanya 'Natural Experiment' Dan 'Randomized Controlled Trial (RCT)'?", "id": "Natural Terjadi Alami, RCT Dikontrol Peneliti." },
  { "en": "Bedanya 'Regression Discontinuity Design' Dan 'Difference-in-Differences'?", "id": "Keduanya Teknik Inferensi Kausal Kuasi-Eksperimental." },
  { "en": "Bedanya 'Instrumental Variable' Dan 'Control Variable'?", "id": "Instrumental Atasi Variabel Konfonding Tak Teramati." },
  { "en": "Bedanya 'Propensity Score Matching' Dan 'Matching Biasa'?", "id": "Propensity Cocokkan Berdasarkan Probabilitas Menerima Perlakuan." },
  { "en": "Bedanya 'Survival Analysis' Dan 'Regression'?", "id": "Survival Memodelkan Waktu Hingga Suatu Kejadian." },
  { "en": "Bedanya 'Kaplan-Meier Curve' Dan 'Cox Proportional Hazards Model'?", "id": "Kaplan-Meier Deskriptif, Cox Model Prediktif." },
  { "en": "Bedanya 'Hazard Ratio' Dan 'Risk Ratio'?", "id": "Hazard Ratio Laju Sesaat, Risk Ratio Probabilitas Kumulatif." },
  { "en": "Bedanya 'Bayesian Network' Dan 'Neural Network'?", "id": "Bayesian Probabilistik Berarah, Neural Jaringan Fungsi." },
  { "en": "Bedanya 'Markov Logic Network' Dan 'Bayesian Network'?", "id": "Markov Logic Gabungkan Logika Dan Probabilitas." },
  { "en": "Bedanya 'Logic Programming' Dan 'Constraint Programming'?", "id": "Constraint Fokus Pada Pemenuhan Batasan." },
  { "en": "Bedanya 'SAT Solver' Dan 'SMT Solver'?", "id": "SMT (Satisfiability Modulo Theories) Generalisasi Dari SAT." },
  { "en": "Apa Bedanya 'Sambungan Josephson' Dan 'Sambungan Terowongan'?", "id": "Josephson Terowongan Pasangan Cooper, Arus Tanpa Tegangan." },
  { "en": "Bedanya 'Kristal Wigner' Dan 'Gas Elektron'?", "id": "Kristal Wigner Fase Elektronik Saat Interaksi Dominasi." },
  { "en": "Bedanya 'Pertukaran Keterkaitan (Entanglement Swapping)' Dan 'Teleportasi'?", "id": "Swapping Buat Keterkaitan Antara Partikel Jauh." },
  { "en": "Bedanya 'Dekoherensi' Dan 'Dephasing'?", "id": "Dephasing Adalah Jenis Dekoherensi, Kehilangan Fasa." },
  { "en": "Bedanya 'Penjadwalan Gain' Dan 'Kontrol Adaptif'?", "id": "Penjadwalan Gain Ubah Kontrol Berdasarkan Jadwal." },
  { "en": "Bedanya 'Filter Kalman' Dan 'Filter H-infinity'?", "id": "Kalman Asumsi Noise Gaussian, H-infinity Lebih Robust." },
  { "en": "Bedanya 'EEG' Dan 'MEG' Dalam Sumber Sinyal?", "id": "EEG Arus Volume, MEG Medan Magnet Langsung." },
  { "en": "Bedanya 'Pelacak (Tracer) PET' Dan 'SPECT'?", "id": "PET Gunakan Pemancar Positron, SPECT Foton Tunggal." },
  { "en": "Bedanya 'Robot SCARA' Dan 'Robot Artikulasi'?", "id": "Artikulasi Punya Lebih Banyak Derajat Kebebasan Rotasi." },
  { "en": "Bedanya 'Otoritas Stempel Waktu' Dan 'Blockchain'?", "id": "Blockchain Adalah Otoritas Stempel Waktu Terdesentralisasi." },
  { "en": "Bedanya 'Proof-of-Work' Dan 'Proof-of-Capacity'?", "id": "Capacity Gunakan Ruang Disk, Work Gunakan CPU/GPU." },
  { "en": "Bedanya 'Transformasi Hilbert' Dan 'Sinyal Analitik'?", "id": "Hilbert Bagian Imajiner Dari Sinyal Analitik." },
  { "en": "Bedanya 'Autokorelasi' Dan 'Kepadatan Spektral Daya'?", "id": "Keduanya Pasangan Transformasi Fourier (Teorema Wiener-Khinchin)." },
  { "en": "Bedanya 'Gate Drive Silikon (Si)' Dan 'Galium Nitrida (GaN)'?", "id": "GaN Butuh Gate Drive Sangat Cepat Dan Presisi." },
  { "en": "Bedanya 'Kapasitor Seri' Dan 'Reaktor Shunt'?", "id": "Seri Kompensasi Jalur, Shunt Kompensasi Beban." },
  { "en": "Bedanya 'Checksum Header IPv4' Dan 'IPv6'?", "id": "IPv6 Tidak Punya Checksum Header, Dianggap Redundan." },
  { "en": "Bedanya 'BGP' Dan 'EGP (Exterior Gateway Protocol)'?", "id": "BGP Adalah Standar De Facto Untuk EGP." },
  { "en": "Bedanya 'Waktu Setup' Dan 'Waktu Hold'?", "id": "Setup Sebelum Tepi Clock, Hold Setelah Tepi Clock." },
  { "en": "Bedanya 'Latch Transparan' Dan 'Flip-Flop'?", "id": "Latch Meneruskan Input Saat Aktif, Flip-flop Tepi." },
  { "en": "Bedanya 'Kekuatan Luluh (Yield)' Dan 'Kekuatan Tarik Ultimate'?", "id": "Luluh Deformasi Plastis, Ultimate Titik Patah." },
  { "en": "Bedanya 'Kekerasan (Hardness)' Dan 'Ketangguhan (Toughness)'?", "id": "Kekerasan Tahan Goresan, Ketangguhan Tahan Retak." },
  { "en": "Bedanya 'Modulus Elastisitas' Dan 'Modulus Bulk'?", "id": "Elastisitas Tarik/Tekan, Bulk Kompresi Volumetrik." },
  { "en": "Bedanya 'Viskoelastisitas' Dan 'Viskoplastisitas'?", "id": "Viskoelastisitas Deformasi Bergantung Waktu Yang Reversibel." },
  { "en": "Bedanya 'Fluida Newtonian' Dan 'Dilatant'?", "id": "Dilatant (Shear Thickening) Mengental Saat Digeser." },
  { "en": "Bedanya 'Fluida Pseudoplastik' Dan 'Dilatant'?", "id": "Pseudoplastik (Shear Thinning) Menipis Saat Digeser." },
  { "en": "Bedanya 'Fluida Thixotropik' Dan 'Rheopectic'?", "id": "Thixotropik Viskositas Turun Seiring Waktu." },
  { "en": "Bedanya 'Aliran Laminer' Dan 'Aliran Stokes'?", "id": "Stokes Adalah Aliran Laminer Dengan Angka Reynolds Rendah." },
  { "en": "Bedanya 'Bilangan Mach' Dan 'Bilangan Knudsen'?", "id": "Knudsen Tentukan Validitas Model Kontinum Fluida." },
  { "en": "Bedanya 'Transfer Kalor Konduksi' Dan 'Transfer Massa Difusi'?", "id": "Keduanya Proses Difusi, Satu Energi Satu Massa." },
  { "en": "Bedanya 'Konveksi Bebas' Dan 'Paksa'?", "id": "Bebas Karena Beda Kerapatan, Paksa Karena Gaya Luar." },
  { "en": "Bedanya 'Hukum Fick' Dan 'Hukum Fourier'?", "id": "Fick Untuk Difusi Massa, Fourier Konduksi Panas." },
  { "en": "Bedanya 'Bilangan Schmidt' Dan 'Bilangan Prandtl'?", "id": "Schmidt Difusivitas Momentum/Massa, Prandtl Momentum/Termal." },
  { "en": "Bedanya 'Ablasi' Dan 'Sublimasi'?", "id": "Ablasi Pengikisan Material, Sublimasi Fasa Padat-Gas." },
  { "en": "Bedanya 'Efek Termoelektrik' Dan 'Piroelektrik'?", "id": "Termoelektrik Beda Suhu, Piroelektrik Perubahan Suhu." },
  { "en": "Bedanya 'Efek Elektrokalorik' Dan 'Efek Magnetokalorik'?", "id": "Perubahan Suhu Karena Perubahan Medan Listrik/Magnet." },
  { "en": "Bedanya 'Bahan Pintar' Dan 'Bahan Konvensional'?", "id": "Bahan Pintar Merespon Stimulus Lingkungan." },
  { "en": "Bedanya 'Ferroelectricity' Dan 'Paraelectricity'?", "id": "Ferroelektrik Punya Polarisasi Spontan, Paraelektrik Tidak." },
  { "en": "Bedanya 'Dielektrik' Dan 'Ferroelektrik'?", "id": "Ferroelektrik Adalah Jenis Dielektrik Non-Linier." },
  { "en": "Bedanya 'Magnetostriksi' Dan 'Elektrostriksi'?", "id": "Perubahan Bentuk Karena Medan Magnet Atau Listrik." },
  { "en": "Bedanya 'Acoustic Emission' Dan 'Getaran (Vibration)'?", "id": "Emisi Akustik Gelombang Frekuensi Tinggi Dari Retakan." },
  { "en": "Bedanya 'Ultrasonik' Dan 'Infrasonik'?", "id": "Ultrasonik Di Atas, Infrasonik Di Bawah Pendengaran." },
  { "en": "Bedanya 'Sonoluminescence' Dan 'Bioluminescence'?", "id": "Sonoluminescence Cahaya Dari Gelombang Suara Di Cairan." },
  { "en": "Bedanya 'Optika Fourier' Dan 'Optika Geometris'?", "id": "Optika Fourier Memperlakukan Cahaya Sebagai Gelombang." },
  { "en": "Bedanya 'Transformasi Fresnel' Dan 'Fraunhofer'?", "id": "Fraunhofer Adalah Aproksimasi Medan Jauh Dari Fresnel." },
  { "en": "Bedanya 'Hologram' Dan 'Interferogram'?", "id": "Hologram Adalah Interferogram Yang Merekam Objek 3D." },
  { "en": "Bedanya 'Optika Adaptif' Dan 'Optika Aktif'?", "id": "Adaptif Lebih Cepat, Koreksi Gangguan Atmosfer." },
  { "en": "Bedanya 'Bintang Pemandu Laser' Dan 'Bintang Pemandu Alami'?", "id": "Laser Dibuat Buatan, Alami Bintang Sebenarnya." },
  { "en": "Bedanya 'Speckle' Dan 'Noise'?", "id": "Speckle Pola Interferensi Koheren, Bukan Noise Acak." },
  { "en": "Bedanya 'Serat Optik' Dan 'Pandu Gelombang Optik'?", "id": "Serat Optik Adalah Jenis Pandu Gelombang Silinder." },
  { "en": "Bedanya 'Optika Terintegrasi' Dan 'Elektronika Terintegrasi'?", "id": "Optika Memanipulasi Foton, Elektronika Elektron." },
  { "en": "Bedanya 'Plasmonik' Dan 'Fotonik'?", "id": "Plasmonik Gunakan Plasmon, Sub-panjang gelombang." },
  { "en": "Bedanya 'Metasurface' Dan 'Metamaterial'?", "id": "Metasurface Adalah Versi Dua Dimensi Metamaterial." },
  { "en": "Bedanya 'Efek Goos-Hänchen' Dan 'Efek Imbert-Fedorov'?", "id": "Goos-Hänchen Pergeseran Longitudinal, Imbert-Fedorov Transversal." },
  { "en": "Bedanya 'Momen Sudut Orbital' Dan 'Spin' Cahaya?", "id": "Orbital Terkait Fasa Spasial, Spin Polarisasi." },
  { "en": "Bedanya 'Sistem Komunikasi Koheren' Dan 'Non-Koheren'?", "id": "Koheren Gunakan Informasi Fasa, Non-Koheren Tidak." },
  { "en": "Bedanya 'Shannon Limit' Dan 'Kapasitas Aktual'?", "id": "Limit Batas Atas Teoritis, Aktual Selalu Di Bawah." },
  { "en": "Bedanya 'Source-Channel Coding Theorem' Dan 'Separation Principle'?", "id": "Teorema Menyatakan Keduanya Dapat Dioptimalkan Terpisah." },
  { "en": "Bedanya 'Rate-Distortion Theory' Dan 'Channel Coding'?", "id": "Rate-Distortion Tentang Kompresi Lossy." },
  { "en": "Bedanya 'Network Coding' Dan 'Routing'?", "id": "Network Coding Izinkan Simpul Gabungkan Paket." },
  { "en": "Bedanya 'Information Bottleneck' Dan 'Dimensionality Reduction'?", "id": "Bottleneck Kompresi Dengan Jaga Informasi Relevan." },
  { "en": "Bedanya 'Fisher Information' Dan 'Shannon Entropy'?", "id": "Fisher Ukur Informasi Tentang Parameter." },
  { "en": "Bedanya 'Kullback-Leibler Divergence' Dan 'Jarak (Distance)'?", "id": "KL Divergence Tidak Simetris, Bukan Jarak Sebenarnya." },
  { "en": "Bedanya 'Algorithmic Complexity' Dan 'Computational Complexity'?", "id": "Algorithmic (Kolmogorov) Kompleksitas Deskripsi." },
  { "en": "Bedanya 'Chaos' Dan 'Keacakan (Randomness)'?", "id": "Chaos Deterministik, Keacakan Tidak." },
  { "en": "Bedanya 'Atraktor Aneh (Strange Attractor)' Dan 'Atraktor Biasa'?", "id": "Atraktor Aneh Punya Struktur Fraktal." },
  { "en": "Bedanya 'Fraktal' Dan 'Geometri Euklides'?", "id": "Fraktal Punya Detail Di Semua Skala." },
  { "en": "Bedanya 'Dimensi Fraktal' Dan 'Dimensi Topologis'?", "id": "Dimensi Fraktal Bisa Berupa Bilangan Pecahan." },
  { "en": "Bedanya 'Automata Seluler' Dan 'Sistem Persamaan Diferensial'?", "id": "Automata Seluler Diskrit Dalam Ruang Dan Waktu." },
  { "en": "Bedanya 'Game of Life' Dan 'Model Ising'?", "id": "Game of Life Automata Seluler, Model Ising Magnetisme." },
  { "en": "Bedanya 'Teori Jaringan' Dan 'Teori Graf'?", "id": "Teori Jaringan Adalah Aplikasi Teori Graf." },
  { "en": "Bedanya 'Jaringan Skala Bebas' Dan 'Jaringan Acak'?", "id": "Skala Bebas Punya Hub Dengan Banyak Koneksi." },
  { "en": "Bedanya 'Jaringan Dunia Kecil' Dan 'Jaringan Reguler'?", "id": "Dunia Kecil Punya Jarak Rata-rata Pendek." },
  { "en": "Bedanya 'Sentralitas Derajat' Dan 'Sentralitas Betweenness'?", "id": "Betweenness Ukur Seberapa Sering Simpul Jadi Jembatan." },
  { "en": "Bedanya 'PageRank' Dan 'Sentralitas Eigenvector'?", "id": "PageRank Adalah Varian Dari Sentralitas Eigenvector." },
  { "en": "Bedanya 'Deteksi Komunitas' Dan 'Clustering'?", "id": "Konsep Serupa, Deteksi Komunitas Khusus Untuk Jaringan." },
  { "en": "Bedanya 'Sistem Adaptif Kompleks' Dan 'Sistem Rumit'?", "id": "Sistem Adaptif Belajar Dan Berevolusi." },
  { "en": "Bedanya 'Emergence' Dan 'Self-Organization'?", "id": "Self-Organization Proses, Emergence Hasilnya." },
  { "en": "Bedanya 'Teori Permainan' Dan 'Teori Keputusan'?", "id": "Teori Permainan Libatkan Banyak Agen Rasional." },
  { "en": "Bedanya 'Keseimbangan Nash' Dan 'Optimum Pareto'?", "id": "Nash Stabil, Pareto Efisien." },
  { "en": "Bedanya 'Dilema Tahanan' Dan 'Game Chicken'?", "id": "Keduanya Contoh Game, Beda Strategi Dan Hasil." },
  { "en": "Bedanya 'Zero-Sum Game' Dan 'Non-Zero-Sum Game'?", "id": "Zero-Sum Kemenangan Satu Pemain Adalah Kekalahan Lain." },
  { "en": "Bedanya 'Strategi Murni' Dan 'Strategi Campuran'?", "id": "Campuran Gunakan Probabilitas Untuk Memilih Aksi." },
  { "en": "Bedanya 'Teori Lelang' Dan 'Mekanisme Desain'?", "id": "Lelang Adalah Jenis Mekanisme Desain." },
  { "en": "Bedanya 'Rekayasa Keandalan' Dan 'Manajemen Kualitas'?", "id": "Keandalan Kinerja Seiring Waktu, Kualitas Saat Produksi." },
  { "en": "Bedanya 'Analisis Pohon Kegagalan (FTA)' Dan 'Analisis Bahaya'?", "id": "FTA Identifikasi Penyebab, Analisis Bahaya Identifikasi Risiko." },
  { "en": "Bedanya 'Keamanan Fungsional' Dan 'Keamanan (Security)'?", "id": "Fungsional Cegah Bahaya, Security Cegah Serangan." },
  { "en": "Bedanya 'SIL (Safety Integrity Level)' Dan 'ASIL (Automotive Safety Integrity Level)'?", "id": "ASIL Adalah Adaptasi SIL Untuk Industri Otomotif." },
  { "en": "Bedanya 'Redundansi' Dan 'Keanekaragaman (Diversity)'?", "id": "Diversity Gunakan Komponen Berbeda, Hindari Kegagalan Umum." },
  { "en": "Bedanya 'Human Factors' Dan 'Ergonomi'?", "id": "Istilah Yang Sangat Berkaitan Dan Sering Tumpang Tindih." },
  { "en": "Bedanya 'Beban Kerja Kognitif' Dan 'Beban Kerja Fisik'?", "id": "Kognitif Mental, Fisik Tubuh." },
  { "en": "Bedanya 'Kesadaran Situasi' Dan 'Pengambilan Keputusan'?", "id": "Kesadaran Adalah Persepsi, Pengambilan Keputusan Aksi." },
  { "en": "Bedanya 'Heuristik' Dan 'Bias Kognitif'?", "id": "Heuristik Jalan Pintas Mental, Bias Kesalahan Sistematis." },
  { "en": "Bedanya 'Affordance' Dan 'Signifier'?", "id": "Affordance Kemungkinan Aksi, Signifier Petunjuk Aksi." },
  { "en": "Bedanya 'Mental Model' Dan 'Conceptual Model'?", "id": "Mental Model Di Kepala Pengguna, Conceptual Desainer." },
  { "en": "Bedanya 'User Experience (UX)' Dan 'User Interface (UI)'?", "id": "UI Bagian Dari UX, Fokus Pada Tampilan." },
  { "en": "Bedanya 'Wireframe' Dan 'Mockup'?", "id": "Wireframe Struktur, Mockup Tampilan Visual Statis." },
  { "en": "Bedanya 'Mockup' Dan 'Prototipe'?", "id": "Prototipe Interaktif, Mockup Statis." },
  { "en": "Bedanya 'Desain Berpusat Pengguna' Dan 'Desain Partisipatif'?", "id": "Partisipatif Libatkan Pengguna Sebagai Mitra Desain." },
  { "en": "Bedanya 'Aksesibilitas' Dan 'Usability'?", "id": "Aksesibilitas Untuk Semua, Usability Kemudahan Penggunaan." }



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
