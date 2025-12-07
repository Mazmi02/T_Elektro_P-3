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

  { "en": "Apa Itu Geometric Mean Distance?", "id": "Jarak Rata-Rata, Geometris Antar Fasa." },
  { "en": "Apa Itu Geometric Mean Radius?", "id": "Radius Efektif, Konduktor Berkas." },
  { "en": "Apa Itu Aeolian Vibration?", "id": "Getaran Kabel, Akibat Angin Laminer." },
  { "en": "Apa Fungsi Stockbridge Damper?", "id": "Meredam Getaran, Resonansi Kabel." },
  { "en": "Apa Itu Creepage Distance?", "id": "Jarak Rayap, Permukaan Isolator." },
  { "en": "Apa Itu Flashover Distance?", "id": "Jarak Loncatan Api, Lewat Udara." },
  { "en": "Apa Itu Turbin Francis?", "id": "Turbin Air, Aliran Radial Campuran." },
  { "en": "Apa Itu Turbin Pelton?", "id": "Turbin Air, Impuls Aliran Tangensial." },
  { "en": "Apa Itu Turbin Kaplan?", "id": "Turbin Air, Baling-Baling Adjustable." },
  { "en": "Apa Itu Penstock PLTA?", "id": "Pipa Pesat, Penyalur Air Tekanan." },
  { "en": "Apa Itu Draft Tube?", "id": "Pipa Buang, Di Bawah Turbin." },
  { "en": "Apa Itu Surge Tank?", "id": "Tangki Peredam, Tekanan Air Mendadak." },
  { "en": "Apa Itu Boiler Feed Pump?", "id": "Pompa Pengisi, Air Ke Boiler." },
  { "en": "Apa Itu Air Preheater?", "id": "Pemanas Udara, Sisa Gas Buang." },
  { "en": "Apa Itu Economizer Boiler?", "id": "Pemanas Air, Sisa Gas Buang." },
  { "en": "Apa Itu Steam Drum?", "id": "Tangki Pemisah, Uap Dan Air." },
  { "en": "Apa Itu Superheater Coil?", "id": "Pemanas Uap Jenuh, Jadi Kering." },
  { "en": "Apa Itu Reheater Coil?", "id": "Pemanas Ulang Uap, Antar Turbin." },
  { "en": "Apa Itu Condenser Vacuum?", "id": "Tekanan Rendah, Ruang Kondensasi Uap." },
  { "en": "Apa Itu Cooling Tower?", "id": "Menara Pendingin, Air Sirkulasi Kondensor." },
  { "en": "Apa Itu Monocrystalline Panel?", "id": "Panel Surya, Silikon Kristal Tunggal." },
  { "en": "Apa Itu Polycrystalline Panel?", "id": "Panel Surya, Silikon Banyak Kristal." },
  { "en": "Apa Itu Thin Film Panel?", "id": "Panel Surya, Lapisan Tipis Fleksibel." },
  { "en": "Apa Itu Pyranometer Sensor?", "id": "Alat Ukur, Radiasi Matahari Global." },
  { "en": "Apa Itu Pyrheliometer Sensor?", "id": "Alat Ukur, Radiasi Matahari Langsung." },
  { "en": "Apa Itu Solar Irradiance?", "id": "Intensitas Daya, Cahaya Matahari Masuk." },
  { "en": "Apa Itu Air Mass 1.5?", "id": "Spektrum Cahaya, Standar Pengujian Panel." },
  { "en": "Apa Itu Active Low Pass?", "id": "Filter Lolos Bawah, Menggunakan Op-Amp." },
  { "en": "Apa Itu Active High Pass?", "id": "Filter Lolos Atas, Menggunakan Op-Amp." },
  { "en": "Apa Itu Band Pass Filter?", "id": "Meloloskan Frekuensi, Pita Tertentu Saja." },
  { "en": "Apa Itu Band Stop Filter?", "id": "Menahan Frekuensi, Pita Tertentu Saja." },
  { "en": "Apa Itu Notch Filter 60Hz?", "id": "Membuang Gangguan, Frekuensi Jala-Jala." },
  { "en": "Apa Itu Quality Factor Q?", "id": "Ukuran Selektivitas, Puncak Resonansi Filter." },
  { "en": "Apa Itu Roll-Off 6dB?", "id": "Kemiringan Filter, Orde Satu." },
  { "en": "Apa Itu Roll-Off 12dB?", "id": "Kemiringan Filter, Orde Dua." },
  { "en": "Apa Itu Yagi-Uda Antenna?", "id": "Antena Pengarah, Elemen Parasitik Dipole." },
  { "en": "Apa Itu Dipole Antenna?", "id": "Antena Kawat, Setengah Panjang Gelombang." },
  { "en": "Apa Itu Monopole Antenna?", "id": "Antena Tegak, Dengan Ground Plane." },
  { "en": "Apa Itu Parabolic Dish?", "id": "Antena Piringan, Reflektor Fokus Titik." },
  { "en": "Apa Itu Helical Antenna?", "id": "Antena Spiral, Polarisasi Melingkar." },
  { "en": "Apa Itu Loop Antenna?", "id": "Antena Lingkaran, Sensitif Medan Magnet." },
  { "en": "Apa Itu Phased Array?", "id": "Antena Matriks, Kendali Arah Elektronik." },
  { "en": "Apa Itu Karnaugh Map 2 Variabel?", "id": "Tabel Kebenaran, Empat Kotak Grid." },
  { "en": "Apa Itu Karnaugh Map 3 Variabel?", "id": "Tabel Kebenaran, Delapan Kotak Grid." },
  { "en": "Apa Itu Sum Of Products?", "id": "Logika OR, Dari Hasil AND." },
  { "en": "Apa Itu Product Of Sums?", "id": "Logika AND, Dari Hasil OR." },
  { "en": "Apa Itu Minterm Logika?", "id": "Perkalian Logika, Yang Menghasilkan Satu." },
  { "en": "Apa Itu Maxterm Logika?", "id": "Penjumlahan Logika, Yang Menghasilkan Nol." },
  { "en": "Apa Itu Electrolyte Aki?", "id": "Larutan Asam Sulfat, H2SO4 Encer." },
  { "en": "Apa Itu Lead Dioxide PbO2?", "id": "Bahan Aktif, Plat Positif Aki." },
  { "en": "Apa Itu Sponge Lead Pb?", "id": "Bahan Aktif, Plat Negatif Aki." },
  { "en": "Apa Tegangan Nominal NiMH?", "id": "1.2 Volt, Per Sel Baterai." },
  { "en": "Apa Tegangan Nominal Li-Po?", "id": "3.7 Volt, Per Sel Baterai." },
  { "en": "Apa Tegangan Nominal LiFePO4?", "id": "3.2 Volt, Per Sel Baterai." },
  { "en": "Apa Tegangan Cut-Off Li-Ion?", "id": "Sekitar 3.0 Volt, Batas Bawah." },
  { "en": "Apa Tegangan Full Charge Li-Ion?", "id": "4.2 Volt, Batas Atas Aman." },
  { "en": "Apa Itu KCL Kirchhoff?", "id": "Jumlah Arus Percabangan, Adalah Nol." },
  { "en": "Apa Itu KVL Kirchhoff?", "id": "Jumlah Tegangan Loop, Adalah Nol." },
  { "en": "Apa Itu Source Transformation?", "id": "Ubah Sumber Tegangan, Jadi Sumber Arus." },
  { "en": "Apa Itu Voltage Divider?", "id": "Rangkaian Seri, Pembagi Tegangan Input." },
  { "en": "Apa Itu Current Divider?", "id": "Rangkaian Paralel, Pembagi Arus Input." },
  { "en": "Apa Itu Open Circuit Test?", "id": "Tes Trafo, Sisi Sekunder Terbuka." },
  { "en": "Apa Itu Short Circuit Test?", "id": "Tes Trafo, Sisi Sekunder Dihubung Singkat." },
  { "en": "Apa Tujuan Open Circuit Test?", "id": "Mengukur Rugi Inti, Dan Arus Magnetisasi." },
  { "en": "Apa Tujuan Short Circuit Test?", "id": "Mengukur Rugi Tembaga, Dan Impedansi." },
  { "en": "Apa Itu CT Class 0.5?", "id": "Trafo Arus, Akurasi Metering Tinggi." },
  { "en": "Apa Itu CT Class 5P10?", "id": "Trafo Proteksi, Akurasi 5% Pada 10xIn." },
  { "en": "Apa Itu Burden CT?", "id": "Beban Total, Sisi Sekunder Trafo Arus." },
  { "en": "Apa Itu Knee Point Voltage?", "id": "Tegangan Saturasi, Inti Trafo Arus." },
  { "en": "Apa Itu Vector Group Yy0?", "id": "Bintang Bintang, Beda Fasa Nol." },
  { "en": "Apa Itu Vector Group Dd0?", "id": "Delta Delta, Beda Fasa Nol." },
  { "en": "Apa Itu Vector Group Dy1?", "id": "Delta Bintang, Lagging 30 Derajat." },
  { "en": "Apa Itu Vector Group Yd1?", "id": "Bintang Delta, Lagging 30 Derajat." },
  { "en": "Apa Itu Vector Group Dy11?", "id": "Delta Bintang, Leading 30 Derajat." },
  { "en": "Apa Itu SCADA Master Station?", "id": "Pusat Kontrol, Pemantauan Sistem Jarak Jauh." },
  { "en": "Apa Itu Remote Terminal Unit?", "id": "Perangkat Lapangan, Pengumpul Data SCADA." },
  { "en": "Apa Itu Human Machine Interface?", "id": "Layar Antarmuka, Operator Dan Mesin." },
  { "en": "Apa Itu Programmable Logic Controller?", "id": "Komputer Industri, Pengendali Proses Otomatis." },
  { "en": "Apa Itu Ladder Diagram?", "id": "Bahasa Pemrograman PLC, Logika Tangga." },
  { "en": "Apa Itu Function Block Diagram?", "id": "Bahasa PLC, Blok Fungsi Logika." },
  { "en": "Apa Itu Structured Text PLC?", "id": "Bahasa PLC, Mirip Pascal C." },
  { "en": "Apa Itu Instruction List PLC?", "id": "Bahasa PLC, Mirip Assembly Kode." },
  { "en": "Apa Itu Sequential Function Chart?", "id": "Bahasa PLC, Alur Proses Grafis." },
  { "en": "Apa Itu Modbus RTU?", "id": "Protokol Serial, Komunikasi Data Industri." },
  { "en": "Apa Itu Modbus TCP/IP?", "id": "Protokol Ethernet, Komunikasi Data Industri." },
  { "en": "Apa Itu Profibus DP?", "id": "Fieldbus Cepat, Untuk Periferal Desentralisasi." },
  { "en": "Apa Itu Profibus PA?", "id": "Fieldbus Lambat, Untuk Automasi Proses." },
  { "en": "Apa Itu Foundation Fieldbus?", "id": "Protokol Digital, Instrumen Proses Cerdas." },
  { "en": "Apa Itu HART Protocol?", "id": "Sinyal Digital, Tumpangan Analog 4-20mA." },
  { "en": "Apa Itu OPC Server?", "id": "Perangkat Lunak, Jembatan Komunikasi Data." },
  { "en": "Apa Rumus Energi Baterai Wh?", "id": "E = V x Ah." },
  { "en": "Apa Rumus Arus Charging?", "id": "I = C_rate x Kapasitas." },
  { "en": "Apa Rumus Efisiensi Inverter?", "id": "η = P_out / P_in." },
  { "en": "Apa Rumus Slip Motor Induksi?", "id": "s = (Ns - Nr) / Ns." },
  { "en": "Apa Rumus Kecepatan Sinkron?", "id": "Ns = 120 x f / P." },
  { "en": "Apa Rumus Torsi Motor?", "id": "T = (P x 9550) / N." },
  { "en": "Apa Rumus Arus Start Star?", "id": "I_star = 1/3 x I_delta." },
  { "en": "Apa Rumus Torsi Start Star?", "id": "T_star = 1/3 x T_delta." },
  { "en": "Apa Rumus Tegangan Kapasitor?", "id": "Vc = Q / C." },
  { "en": "Apa Rumus Energi Induktor?", "id": "E = 0.5 x L x I^2." },
  { "en": "Apa Itu Moderator Reaktor Nuklir?", "id": "Memperlambat Neutron, Agar Terjadi Fisi." },
  { "en": "Apa Fungsi Control Rod Nuklir?", "id": "Menyerap Neutron, Mengendalikan Reaksi Fisi." },
  { "en": "Apa Itu Pressurized Water Reactor?", "id": "Reaktor Air, Bertekanan Tinggi." },
  { "en": "Apa Itu Boiling Water Reactor?", "id": "Reaktor Air, Mendidih Langsung." },
  { "en": "Apa Itu Fast Breeder Reactor?", "id": "Reaktor Pembiak, Bahan Bakar Nuklir." },
  { "en": "Apa Itu SCRAM Pada Reaktor?", "id": "Pemadaman Darurat, Reaktor Nuklir." },
  { "en": "Apa Itu Geiger-Muller Counter?", "id": "Detektor Radiasi, Ionisasi Gas." },
  { "en": "Apa Itu Scintillation Detector?", "id": "Detektor Radiasi, Pendaran Cahaya." },
  { "en": "Apa Itu Sinyal ECG?", "id": "Elektrokardiogram, Aktivitas Listrik Jantung." },
  { "en": "Apa Rentang Frekuensi ECG?", "id": "0.05 Hertz, Hingga 100 Hertz." },
  { "en": "Apa Itu Sinyal EEG?", "id": "Elektroensefalogram, Aktivitas Listrik Otak." },
  { "en": "Apa Itu Gelombang Alpha Otak?", "id": "8 Hingga 13 Hz, Saat Rileks." },
  { "en": "Apa Itu Gelombang Beta Otak?", "id": "13 Hingga 30 Hz, Saat Fokus." },
  { "en": "Apa Itu Sinyal EMG?", "id": "Elektromiogram, Aktivitas Listrik Otot." },
  { "en": "Apa Itu Sinyal EOG?", "id": "Elektrookulogram, Potensial Gerakan Mata." },
  { "en": "Apa Itu Galvanic Skin Response?", "id": "Perubahan Konduktivitas, Akibat Keringat." },
  { "en": "Apa Itu State Variable?", "id": "Variabel Minimal, Penentu Status Sistem." },
  { "en": "Apa Itu State Space?", "id": "Ruang Vektor, N-Dimensi Variabel State." },
  { "en": "Apa Itu Controllability Matrix?", "id": "Matriks Cek, Keterkendalian Sistem." },
  { "en": "Apa Itu Observability Matrix?", "id": "Matriks Cek, Keteramatan Sistem." },
  { "en": "Apa Itu Lyapunov Stability?", "id": "Analisis Kestabilan, Berbasis Energi." },
  { "en": "Apa Itu Bang-Bang Control?", "id": "Kendali On-Off, Tanpa Nilai Tengah." },
  { "en": "Apa Itu Model Predictive Control?", "id": "Kendali Berbasis, Prediksi Model Masa Depan." },
  { "en": "Apa Itu Adaptive Control?", "id": "Parameter Kendali, Menyesuaikan Perubahan Sistem." },
  { "en": "Apa Itu Fuzzy Logic Set?", "id": "Himpunan Samar, Nilai Antara 0-1." },
  { "en": "Apa Itu Defuzzification?", "id": "Mengubah Nilai Samar, Jadi Tegas." },
  { "en": "Apa Itu Neural Network Layer?", "id": "Lapisan Neuron, Pemroses Data." },
  { "en": "Apa Itu Backpropagation?", "id": "Metode Pelatihan, Jaringan Saraf Tiruan." },
  { "en": "Apa Itu Little Endian?", "id": "Byte Terkecil, Di Alamat Terendah." },
  { "en": "Apa Itu Big Endian?", "id": "Byte Terbesar, Di Alamat Terendah." },
  { "en": "Apa Itu Instruction Fetch?", "id": "Mengambil Instruksi, Dari Memori." },
  { "en": "Apa Itu Instruction Decode?", "id": "Menerjemahkan Kode, Instruksi Mesin." },
  { "en": "Apa Itu Instruction Execute?", "id": "Menjalankan Operasi, Sesuai Instruksi." },
  { "en": "Apa Itu Floating Point Unit?", "id": "Unit Prosesor, Hitungan Bilangan Koma." },
  { "en": "Apa Itu Microcode?", "id": "Kode Level Rendah, Pengendali Hardware." },
  { "en": "Apa Itu System Bus?", "id": "Jalur Data, Alamat Dan Kontrol." },
  { "en": "Apa Itu Memory Mapped IO?", "id": "Perangkat IO, Diakses Seperti Memori." },
  { "en": "Apa Itu Port Mapped IO?", "id": "Perangkat IO, Punya Alamat Khusus." },
  { "en": "Apa Itu Diffusion Current?", "id": "Arus Akibat, Perbedaan Konsentrasi Carrier." },
  { "en": "Apa Itu Drift Current?", "id": "Arus Akibat, Dorongan Medan Listrik." },
  { "en": "Apa Rumus Mass Action Law?", "id": "n x p = ni^2." },
  { "en": "Apa Itu Miller Effect?", "id": "Penguatan Kapasitansi, Input Transistor." },
  { "en": "Apa Itu Early Voltage?", "id": "Tegangan Proyeksi, Kurva Karakteristik BJT." },
  { "en": "Apa Itu Kirk Effect?", "id": "Pelebaran Basis, Pada Arus Tinggi." },
  { "en": "Apa Itu Gunmel-Poon Model?", "id": "Model Matematis, Transistor Bipolar." },
  { "en": "Apa Itu Ebers-Moll Model?", "id": "Model Transistor, Dua Dioda Back-to-Back." },
  { "en": "Apa Itu Pinch-Off Region?", "id": "Daerah Arus Konstan, Pada JFET." },
  { "en": "Apa Itu Threshold Voltage Vth?", "id": "Tegangan Gate, Mulai Mengalirkan Arus." },
  { "en": "Apa Itu Subthreshold Swing?", "id": "Kemiringan Kurva, Di Bawah Threshold." },
  { "en": "Apa Itu Latch-Up Prevention?", "id": "Mencegah Short, Parasitik Thyristor CMOS." },
  { "en": "Apa Itu Eb/N0?", "id": "Energi Per Bit, Terhadap Noise." },
  { "en": "Apa Itu Symbol Error Rate?", "id": "Rata-Rata Kesalahan, Simbol Diterima." },
  { "en": "Apa Itu Intersymbol Interference?", "id": "Gangguan Antar Simbol, Berurutan." },
  { "en": "Apa Itu Eye Pattern Opening?", "id": "Indikasi Kualitas, Sinyal Digital." },
  { "en": "Apa Itu Constellation Point?", "id": "Titik Koordinat, Simbol Modulasi." },
  { "en": "Apa Itu Euclidean Distance?", "id": "Jarak Antar Titik, Diagram Konstelasi." },
  { "en": "Apa Itu Trellis Coded Modulation?", "id": "Modulasi Dengan, Coding Koreksi Error." },
  { "en": "Apa Itu Viterbi Algorithm?", "id": "Algoritma Decoding, Convolutional Code." },
  { "en": "Apa Itu Turbo Code?", "id": "Kode Koreksi Error, Kinerja Tinggi." },
  { "en": "Apa Itu LDPC Code?", "id": "Low Density, Parity Check Code." },
  { "en": "Apa Itu Gyrator Circuit?", "id": "Mengubah Kapasitor, Menjadi Induktor." },
  { "en": "Apa Itu Negative Impedance Converter?", "id": "Mengubah Impedansi, Menjadi Negatif." },
  { "en": "Apa Itu Supercapacitor ESR?", "id": "Equivalent Series Resistance, Sangat Rendah." },
  { "en": "Apa Itu Memristor?", "id": "Resistor Dengan, Ingatan Resistansi." },
  { "en": "Apa Itu Tunneling Magnetoresistance?", "id": "Perubahan Resistansi, Efek Terowongan Kuantum." },
  { "en": "Apa Itu Giant Magnetoresistance?", "id": "Perubahan Besar Resistansi, Medan Magnet." },
  { "en": "Apa Itu V-Curve Generator?", "id": "Kurva Arus Stator, Lawan Eksitasi." },
  { "en": "Apa Itu Inverted V-Curve?", "id": "Kurva Faktor Daya, Lawan Eksitasi." },
  { "en": "Apa Itu Short Pitch Winding?", "id": "Lilitan Kurang Dari, Satu Kutub." },
  { "en": "Apa Itu Full Pitch Winding?", "id": "Lilitan Tepat, Satu Jarak Kutub." },
  { "en": "Apa Itu Distributed Winding?", "id": "Lilitan Disebar, Dalam Slot Stator." },
  { "en": "Apa Itu Concentrated Winding?", "id": "Lilitan Terpusat, Pada Satu Gigi." },
  { "en": "Apa Itu Slot Harmonic?", "id": "Harmonisa Akibat, Celah Gigi Stator." },
  { "en": "Apa Itu Skewing Rotor?", "id": "Memiringkan Slot, Mengurangi Cogging Torque." },
  { "en": "Apa Itu Air Gap Power?", "id": "Daya Menyeberang, Stator Ke Rotor." },
  { "en": "Apa Rumus Daya Mekanik Rotor?", "id": "Pmech = (1 - s) x Pag." },
  { "en": "Apa Rumus Rugi Tembaga Rotor?", "id": "Pcu_rot = s x Pag." },
  { "en": "Apa Itu Blocked Rotor Test?", "id": "Tes Rotor Diam, Ukur Parameter." },
  { "en": "Apa Itu No Load Test?", "id": "Tes Tanpa Beban, Ukur Rugi Inti." },
  { "en": "Apa Itu Synchronous Condenser?", "id": "Motor Sinkron, Tanpa Beban Mekanik." },
  { "en": "Apa Fungsi Synchronous Condenser?", "id": "Menghasilkan Daya Reaktif, Untuk Grid." },
  { "en": "Apa Itu Potier Triangle?", "id": "Metode Menentukan, Reaktansi Bocor Potier." },
  { "en": "Apa Itu Blondel's Theorem?", "id": "Ukur Daya N Kawat, N-1 Wattmeter." },
  { "en": "Apa Rumus Daya 2 Wattmeter?", "id": "P = W1 + W2." },
  { "en": "Apa Rumus Faktor Daya 2 Wattmeter?", "id": "Tan φ = √3(W1-W2) / (W1+W2)." },
  { "en": "Apa Itu Thermionic Emission?", "id": "Emisi Elektron, Dari Logam Panas." },
  { "en": "Apa Itu Cathode Ray Tube?", "id": "Tabung Sinar Katoda, Layar Lama." },
  { "en": "Apa Itu Phosphor Screen?", "id": "Layar Pendar, Saat Kena Elektron." },
  { "en": "Apa Itu Deflection Yoke?", "id": "Kumparan Pembelok, Berkas Elektron CRT." },
  { "en": "Apa Itu Anode Voltage CRT?", "id": "Tegangan Sangat Tinggi, Penarik Elektron." },
  { "en": "Apa Itu Cold Cathode?", "id": "Katoda Tanpa Pemanas, Emisi Medan." },
  { "en": "Apa Itu Nixie Tube?", "id": "Tabung Gas, Tampilan Angka Neon." },
  { "en": "Apa Itu Vacuum Fluorescent Display?", "id": "Layar Fosfor, Tegangan Rendah." },
  { "en": "Apa Itu Plasma Display?", "id": "Layar Gas, Plasma Ultraviolet." },
  { "en": "Apa Itu Electroluminescence?", "id": "Cahaya Akibat, Medan Listrik Fosfor." },
  { "en": "Apa Itu OLED Structure?", "id": "Organic Light, Emitting Diode." },
  { "en": "Apa Itu AMOLED?", "id": "Active Matrix, Organic LED." },
  { "en": "Apa Itu Quantum Dot LED?", "id": "LED Dengan, Nanokristal Semikonduktor." },
  { "en": "Apa Kelebihan Layar E-Ink?", "id": "Hemat Daya, Hanya Saat Ganti Gambar." },
  { "en": "Apa Simbol Besaran Arus Listrik?", "id": "Huruf I Besar." },
  { "en": "Apa Simbol Besaran Tegangan Listrik?", "id": "Huruf V Besar." },
  { "en": "Apa Simbol Besaran Hambatan Listrik?", "id": "Huruf R Besar." },
  { "en": "Apa Simbol Besaran Daya Listrik?", "id": "Huruf P Besar." },
  { "en": "Apa Alat Pengaman Listrik Rumah?", "id": "MCB, Atau Sekering." },
  { "en": "Apa Itu Rangkaian Tertutup?", "id": "Jalur Arus, Yang Terhubung Penuh." },
  { "en": "Apa Itu Rangkaian Terbuka?", "id": "Jalur Arus, Yang Terputus." },
  { "en": "Apa Akibat Rangkaian Terbuka?", "id": "Arus Listrik, Tidak Mengalir." },
  { "en": "Apa Itu Hubung Singkat?", "id": "Pertemuan Fasa Dan Netral, Langsung." },
  { "en": "Apa Akibat Hubung Singkat?", "id": "Arus Melonjak, Dan MCB Trip." },
  { "en": "Apa Fungsi Sakelar SPST?", "id": "Memutus Satu Jalur, Satu Arah." },
  { "en": "Apa Kepanjangan SPST Switch?", "id": "Single Pole, Single Throw." },
  { "en": "Apa Kepanjangan SPDT Switch?", "id": "Single Pole, Double Throw." },
  { "en": "Apa Fungsi Sakelar Push Button?", "id": "Menyambung Saat Ditekan, Saja." },
  { "en": "Apa Itu Tegangan Nominal PLN?", "id": "220 Volt, Tegangan AC." },
  { "en": "Apa Itu Frekuensi Listrik PLN?", "id": "50 Hertz." },
  { "en": "Apa Bentuk Gelombang Arus DC?", "id": "Garis Lurus, Terhadap Waktu." },
  { "en": "Apa Bentuk Gelombang Arus AC?", "id": "Gelombang Sinus, Bolak-Balik." },
  { "en": "Apa Sumber Arus DC Alami?", "id": "Baterai, Aki, Dan Panel Surya." },
  { "en": "Apa Sumber Arus AC Umum?", "id": "Generator, Dan Jala-Jala PLN." },
  { "en": "Apa Itu Kabel Jumper?", "id": "Kabel Pendek, Penghubung Rangkaian." },
  { "en": "Apa Warna Kabel Positif Aki?", "id": "Merah." },
  { "en": "Apa Warna Kabel Negatif Aki?", "id": "Hitam." },
  { "en": "Apa Itu Multimeter Analog?", "id": "Alat Ukur, Menggunakan Jarum Penunjuk." },
  { "en": "Apa Itu Multimeter Digital?", "id": "Alat Ukur, Menggunakan Layar Angka." },
  { "en": "Apa Fungsi Selektor Multimeter?", "id": "Memilih Mode Ukur, Dan Batas." },
  { "en": "Apa Itu Kalibrasi Nol Ohm?", "id": "Mengatur Jarum Ke Nol, Sebelum Ukur." },
  { "en": "Apa Itu Probe Merah Multimeter?", "id": "Kutub Positif, Alat Ukur." },
  { "en": "Apa Itu Probe Hitam Multimeter?", "id": "Kutub Negatif, Atau Common." },
  { "en": "Apa Cara Mengukur Tegangan?", "id": "Probe Paralel, Dengan Beban." },
  { "en": "Apa Cara Mengukur Arus?", "id": "Probe Seri, Dengan Beban." },
  { "en": "Apa Bahaya Mengukur Arus Paralel?", "id": "Alat Ukur, Bisa Rusak Terbakar." },
  { "en": "Apa Itu Resistor Tetap?", "id": "Resistor Dengan, Nilai Hambatan Konstan." },
  { "en": "Apa Itu Resistor Variabel?", "id": "Resistor Dengan, Nilai Bisa Diubah." },
  { "en": "Apa Contoh Resistor Variabel?", "id": "Potensiometer, Trimpot, Dan Rheostat." },
  { "en": "Apa Fungsi Elco Pada Power Supply?", "id": "Meratakan Tegangan, Atau Filter Ripple." },
  { "en": "Apa Kepanjangan Elco?", "id": "Electrolytic Capacitor." },
  { "en": "Apa Kaki Panjang Pada LED?", "id": "Anoda, Atau Kutub Positif." },
  { "en": "Apa Kaki Pendek Pada LED?", "id": "Katoda, Atau Kutub Negatif." },
  { "en": "Apa Tegangan Kerja LED Merah?", "id": "Sekitar 1.8, Hingga 2.2 Volt." },
  { "en": "Apa Tegangan Kerja LED Putih?", "id": "Sekitar 3.0, Hingga 3.4 Volt." },
  { "en": "Apa Fungsi Resistor Seri LED?", "id": "Membatasi Arus, Agar LED Awet." },
  { "en": "Apa Itu Breadboard Atau Project Board?", "id": "Papan Merakit, Tanpa Menyolder." },
  { "en": "Apa Jalur Tengah Breadboard?", "id": "Terhubung Vertikal, 5 Titik." },
  { "en": "Apa Jalur Pinggir Breadboard?", "id": "Terhubung Horizontal, Untuk Power." },
  { "en": "Apa Itu Timah Solder?", "id": "Logam Lunak, Penyambung Komponen." },
  { "en": "Apa Komposisi Timah Solder Umum?", "id": "60 Persen Timah, 40 Persen Timbal." },
  { "en": "Apa Itu Solder Sucker?", "id": "Alat Penyedot, Timah Cair." },
  { "en": "Apa Fungsi Flux Solder?", "id": "Membersihkan Oksidasi, Saat Menyolder." },
  { "en": "Apa Itu Cold Joint Solder?", "id": "Solderan Matang, Tapi Tidak Nempel." },
  { "en": "Apa Ciri Solderan Bagus?", "id": "Mengkilap, Dan Berbentuk Gunung." },
  { "en": "Apa Itu PCB Polos?", "id": "Papan Tembaga, Belum Ada Jalur." },
  { "en": "Apa Larutan Pelarut PCB?", "id": "Ferri Chloride, Atau H2O2 + HCL." },
  { "en": "Apa Itu Layout PCB?", "id": "Desain Tata Letak, Jalur Komponen." },
  { "en": "Apa Itu Skematik Rangkaian?", "id": "Gambar Simbol, Hubungan Komponen." },
  { "en": "Apa Satuan Muatan Listrik?", "id": "Coulomb." },
  { "en": "Apa Simbol Muatan Listrik?", "id": "Huruf Q, Atau q." },
  { "en": "Apa Rumus Arus Dari Muatan?", "id": "I = Q / t." },
  { "en": "Apa Rumus Energi Dari Daya?", "id": "W = P x t." },
  { "en": "Apa Konversi 1 Kwh Ke Joule?", "id": "3.6 Juta Joule." },
  { "en": "Apa Itu Kawat Email?", "id": "Kawat Tembaga, Berlapis Isolator Tipis." },
  { "en": "Apa Kegunaan Kawat Email?", "id": "Menggulung Trafo, Dan Dinamo." },
  { "en": "Apa Itu Inti Besi Lunak?", "id": "Penguat Medan Magnet, Pada Kumparan." },
  { "en": "Apa Itu Elektromagnet?", "id": "Magnet Dari, Aliran Listrik Kumparan." },
  { "en": "Apa Cara Memperkuat Elektromagnet?", "id": "Tambah Lilitan, Atau Tambah Arus." },
  { "en": "Apa Itu Bel Listrik?", "id": "Aplikasi Sederhana, Elektromagnet." },
  { "en": "Apa Itu Relay 5 Kaki?", "id": "Relay Dengan, Satu Kontak Tukar." },
  { "en": "Apa Fungsi Kaki NO Relay?", "id": "Normally Open, Nyambung Saat Aktif." },
  { "en": "Apa Fungsi Kaki NC Relay?", "id": "Normally Closed, Putus Saat Aktif." },
  { "en": "Apa Fungsi Kaki COM Relay?", "id": "Common, Terminal Pusat Kontak." },
  { "en": "Apa Itu Baterai 9 Volt?", "id": "Baterai Kotak, Untuk Multimeter/Mainan." },
  { "en": "Apa Itu Baterai 18650?", "id": "Baterai Lithium, Silinder Umum." },
  { "en": "Apa Itu Adaptor Trafo?", "id": "Penurun Tegangan, Konvensional Berat." },
  { "en": "Apa Itu Adaptor Switching?", "id": "Penurun Tegangan, Modern Ringan." },
  { "en": "Apa Kelebihan Adaptor Switching?", "id": "Efisien, Kecil, Dan Stabil." },
  { "en": "Apa Itu Kabel Serabut?", "id": "Kabel Fleksibel, Banyak Kawat Halus." },
  { "en": "Apa Itu Kabel Tunggal?", "id": "Kabel Kaku, Satu Kawat Pejal." },
  { "en": "Apa Kelebihan Kabel Tunggal?", "id": "Kuat, Dan Mudah Dipasang Tetap." },
  { "en": "Apa Kelebihan Kabel Serabut?", "id": "Lentur, Dan Tahan Getaran." },
  { "en": "Apa Itu Stop Kontak?", "id": "Terminal Sumber Listrik, Di Dinding." },
  { "en": "Apa Itu Steker Listrik?", "id": "Colokan Jantan, Ke Stop Kontak." },
  { "en": "Apa Itu Fitting Lampu?", "id": "Dudukan, Untuk Memasang Bola Lampu." },
  { "en": "Apa Itu Sakelar Ganda?", "id": "Dua Sakelar, Dalam Satu Kotak." },
  { "en": "Apa Itu T-Dus (Junction Box)?", "id": "Kotak Percabangan, Kabel Instalasi." },
  { "en": "Apa Fungsi Isolasi Listrik?", "id": "Membungkus Sambungan, Kabel Terbuka." },
  { "en": "Apa Itu Lampu Pijar?", "id": "Lampu Filamen, Panas Dan Boros." },
  { "en": "Apa Itu Lampu Neon (TL)?", "id": "Lampu Tabung, Gas Fluoresen." },
  { "en": "Apa Itu Lampu LED?", "id": "Lampu Dioda, Hemat Energi." },
  { "en": "Apa Satuan Daya Lampu?", "id": "Watt." },
  { "en": "Apa Hubungan Watt Dan Terang?", "id": "Makin Besar Watt, Makin Terang." },
  { "en": "Apa Itu Lumen Lampu?", "id": "Total Cahaya, Yang Dihasilkan." },
  { "en": "Apa Itu Watt Hour (Wh)?", "id": "Satuan Energi, Baterai Atau Listrik." },
  { "en": "Apa Rumus Menghitung Biaya Listrik?", "id": "Biaya = Kwh x Tarif Dasar." },
  { "en": "Apa Itu Inverter DC ke AC?", "id": "Pengubah Baterai, Jadi Listrik PLN." },
  { "en": "Apa Itu Charger Aki?", "id": "Alat Pengisi, Daya Akumulator." },
  { "en": "Apa Itu Stabilizer Tegangan?", "id": "Menjaga Tegangan, Tetap 220 Volt." },
  { "en": "Apa Itu UPS Komputer?", "id": "Cadangan Listrik, Saat PLN Mati." },
  { "en": "Apa Fungsi Utama Kapasitor Kipas?", "id": "Membantu Putaran Awal, Motor AC." },
  { "en": "Apa Tanda Kapasitor Kipas Rusak?", "id": "Kipas Berputar Lambat, Atau Dengung." },
  { "en": "Apa Rumus Hambatan Total Seri?", "id": "Rt = R1 + R2 + R3." },
  { "en": "Apa Rumus Hambatan Total Paralel Identik?", "id": "Rt = R / Jumlah Resistor." },
  { "en": "Apa Itu Simpul Atau Node Rangkaian?", "id": "Titik Percabangan Tiga Kabel Lebih." },
  { "en": "Apa Itu Loop Dalam Rangkaian?", "id": "Lintasan Arus Tertutup Kembali Awal." },
  { "en": "Apa Itu Kabel Fasa?", "id": "Kabel Yang Membawa Tegangan Listrik." },
  { "en": "Apa Itu Kabel Netral?", "id": "Kabel Arus Balik Ke Sumber." },
  { "en": "Apa Itu Kabel Grounding?", "id": "Kabel Pengaman Ke Dalam Tanah." },
  { "en": "Apa Warna Kabel Fasa Standar Lama?", "id": "Merah, Kuning, Atau Hitam." },
  { "en": "Apa Warna Kabel Netral Standar?", "id": "Biru." },
  { "en": "Apa Warna Kabel Ground Standar?", "id": "Kuning Strip Hijau." },
  { "en": "Apa Itu Tegangan Puncak Vp?", "id": "Nilai Tertinggi Gelombang Sinus." },
  { "en": "Apa Itu Tegangan Puncak Ke Puncak?", "id": "Vpp = 2 x Vp." },
  { "en": "Apa Alat Ukur Tahanan Grounding?", "id": "Earth Tester." },
  { "en": "Apa Alat Ukur Arus Bocor?", "id": "Clamp Meter Ampere." },
  { "en": "Apa Fungsi Kapasitor Mylar?", "id": "Kapasitor Non Polar Tegangan Tinggi." },
  { "en": "Apa Fungsi Kapasitor Keramik?", "id": "Filter Frekuensi Tinggi." },
  { "en": "Apa Satuan Kapasitansi Mikro Farad?", "id": "10 Pangkat Min 6 Farad." },
  { "en": "Apa Satuan Kapasitansi Nano Farad?", "id": "10 Pangkat Min 9 Farad." },
  { "en": "Apa Satuan Kapasitansi Piko Farad?", "id": "10 Pangkat Min 12 Farad." },
  { "en": "Apa Simbol Tegangan AC?", "id": "Garis Gelombang Sinus." },
  { "en": "Apa Simbol Tegangan DC?", "id": "Garis Lurus Dan Putus-Putus." },
  { "en": "Apa Itu Dioda Penyearah?", "id": "Mengubah Arus AC Jadi DC." },
  { "en": "Apa Tipe Dioda Paling Umum?", "id": "1N4007." },
  { "en": "Apa Tegangan Jatuh Dioda Silikon?", "id": "Sekitar 0.7 Volt." },
  { "en": "Apa Tegangan Jatuh Dioda Germanium?", "id": "Sekitar 0.3 Volt." },
  { "en": "Apa Kaki Transistor Bipolar?", "id": "Basis, Kolektor, Dan Emitor." },
  { "en": "Apa Kaki Transistor FET?", "id": "Gate, Drain, Dan Source." },
  { "en": "Apa Itu Transistor NPN?", "id": "Arus Mengalir Masuk Ke Kolektor." },
  { "en": "Apa Itu Transistor PNP?", "id": "Arus Mengalir Keluar Dari Kolektor." },
  { "en": "Apa Fungsi Heatsink Aluminium?", "id": "Membuang Panas Komponen Elektronika." },
  { "en": "Apa Itu Thermal Paste?", "id": "Penghantar Panas Ke Heatsink." },
  { "en": "Apa Itu Solder Lead Free?", "id": "Timah Solder Tanpa Timbal." },
  { "en": "Apa Bahaya Uap Timbal Solder?", "id": "Beracun Bagi Kesehatan Paru-Paru." },
  { "en": "Apa Fungsi Tang Potong?", "id": "Memotong Kaki Komponen Atau Kabel." },
  { "en": "Apa Fungsi Tang Pengupas Kabel?", "id": "Mengupas Isolasi Kabel Dengan Rapi." },
  { "en": "Apa Itu Multimeter True RMS?", "id": "Akurat Mengukur Gelombang Non Sinus." },
  { "en": "Apa Itu Buzzer Mode Multimeter?", "id": "Berbunyi Jika Kabel Terhubung." },
  { "en": "Apa Fungsi Sekering Tabung Kaca?", "id": "Pelindung Alat Elektronik Kecil." },
  { "en": "Apa Itu Thermal Fuse?", "id": "Sekering Putus Jika Suhu Panas." },
  { "en": "Di Mana Thermal Fuse Dipasang?", "id": "Di Dalam Gulungan Kipas Angin." },
  { "en": "Apa Itu Resistor Kapur?", "id": "Resistor Daya Besar Semen Putih." },
  { "en": "Apa Nilai Resistor 1K Ohm?", "id": "1000 Ohm." },
  { "en": "Apa Nilai Resistor 10K Ohm?", "id": "10000 Ohm." },
  { "en": "Apa Nilai Resistor 1M Ohm?", "id": "Sejuta Ohm." },
  { "en": "Apa Itu Potensiometer Mono?", "id": "Satu Tuas Satu Jalur Putar." },
  { "en": "Apa Itu Potensiometer Stereo?", "id": "Satu Tuas Dua Jalur Putar." },
  { "en": "Apa Itu Sakelar Toggle?", "id": "Sakelar Tuas Batang Logam." },
  { "en": "Apa Itu Sakelar Rocker?", "id": "Sakelar Tekan Jungkat-Jungkit." },
  { "en": "Apa Itu Lampu Indikator Panel?", "id": "Pilot Lamp." },
  { "en": "Apa Tegangan LED Biru?", "id": "Sekitar 3 Volt." },
  { "en": "Apa Tegangan LED Kuning?", "id": "Sekitar 2 Volt." },
  { "en": "Apa Itu Seven Segment Display?", "id": "Tampilan Angka 8 Digit." },
  { "en": "Apa Itu Dot Matrix Display?", "id": "Tampilan Titik Lampu LED." },
  { "en": "Apa Itu PCB Single Layer?", "id": "Jalur Tembaga Satu Sisi." },
  { "en": "Apa Itu PCB Double Layer?", "id": "Jalur Tembaga Bolak-Balik." },
  { "en": "Apa Itu Jumper Wire?", "id": "Kabel Penghubung Sementara." },
  { "en": "Apa Itu Socket IC?", "id": "Dudukan Agar IC Bisa Dilepas." },
  { "en": "Apa Itu Terminal Screw?", "id": "Konektor Kabel Dengan Sekrup." },
  { "en": "Apa Itu Baterai AA?", "id": "Baterai Jam Dinding Biasa." },
  { "en": "Apa Itu Baterai AAA?", "id": "Baterai Remote Kecil." },
  { "en": "Apa Tegangan Baterai AA/AAA?", "id": "1.5 Volt." },
  { "en": "Apa Itu Aki Basah?", "id": "Aki Dengan Cairan Asam Sulfat." },
  { "en": "Apa Itu Aki Kering?", "id": "Aki Bebas Perawatan Atau MF." },
  { "en": "Apa Itu Charger Trafo?", "id": "Pengisi Daya Berat Konvensional." },
  { "en": "Apa Itu Charger Switching?", "id": "Pengisi Daya Ringan Modern." },
  { "en": "Apa Itu Efisiensi Trafo?", "id": "Perbandingan Daya Keluar Dan Masuk." },
  { "en": "Apa Penyebab Trafo Panas?", "id": "Beban Berlebih Atau Hubung Singkat." },
  { "en": "Apa Itu Lilitan Primer?", "id": "Lilitan Input Dari Sumber." },
  { "en": "Apa Itu Lilitan Sekunder?", "id": "Lilitan Output Ke Beban." },
  { "en": "Apa Itu Inti Ferit?", "id": "Inti Magnetik Frekuensi Tinggi." },
  { "en": "Apa Fungsi Induktor Filter?", "id": "Menahan Arus Bolak-Balik." },
  { "en": "Apa Satuan Frekuensi Radio?", "id": "Megahertz Atau Gigahertz." },
  { "en": "Apa Itu Speaker 4 Ohm?", "id": "Speaker Dengan Impedansi 4 Ohm." },
  { "en": "Apa Itu Speaker 8 Ohm?", "id": "Speaker Dengan Impedansi 8 Ohm." },
  { "en": "Apa Itu Mikrofon Dinamik?", "id": "Mikrofon Tanpa Perlu Baterai." },
  { "en": "Apa Itu Mikrofon Kondensor?", "id": "Mikrofon Perlu Tegangan Bias." },
  { "en": "Apa Itu Kabel RCA?", "id": "Kabel Audio Video Merah Putih Kuning." },
  { "en": "Apa Itu Jack Audio 3.5mm?", "id": "Colokan Headset Standar HP." },
  { "en": "Apa Itu Relay 12V?", "id": "Relay Bekerja Pada 12 Volt." },
  { "en": "Apa Itu Tegangan AC 1 Phase?", "id": "Dua Kabel, Fasa Dan Netral." },
  { "en": "Apa Itu Tegangan AC 3 Phase?", "id": "Empat Kabel, R S T Netral." },
  { "en": "Apa Tegangan Antar Fasa 380V?", "id": "Tegangan 380 Volt." },
  { "en": "Apa Tegangan Fasa Ke Netral?", "id": "Tegangan 220 Volt." },
  { "en": "Apa Itu MCB 10 Ampere?", "id": "Pembatas Arus Maksimal 10A." },
  { "en": "Apa Itu Kwh Meter?", "id": "Alat Hitung Pemakaian Listrik." },
  { "en": "Apa Itu Token Listrik?", "id": "Kode Pulsa Listrik Prabayar." },
  { "en": "Apa Itu Lampu Hemat Energi?", "id": "Lampu CFL Atau LED." },
  { "en": "Apa Itu Ballast Lampu?", "id": "Komponen Penstabil Arus Lampu Gas." },
  { "en": "Apa Itu Starter Lampu TL?", "id": "Pemicu Nyala Awal Lampu Tabung." },
  { "en": "Apa Itu Fitting E27?", "id": "Dudukan Lampu Ulir Standar." },
  { "en": "Apa Itu Fitting E14?", "id": "Dudukan Lampu Ulir Kecil." },
  { "en": "Apa Itu Sakelar Seri?", "id": "Sakelar Ganda Dua Tombol." },
  { "en": "Apa Itu Stop Kontak Arde?", "id": "Stop Kontak Dengan Besi Ground." },
  { "en": "Apa Itu Steker Kaki Dua?", "id": "Colokan Listrik Standar Indonesia." },
  { "en": "Apa Itu Steker Kaki Tiga?", "id": "Colokan Standar UK Atau AC." },
  { "en": "Apa Itu Extension Cord?", "id": "Kabel Perpanjangan Stop Kontak." },
  { "en": "Apa Bahaya Kabel Terkelupas?", "id": "Risiko Kesetrum Dan Kebakaran." },
  { "en": "Apa Itu Isolasi PVC Tape?", "id": "Selotip Listrik Warna Hitam." },
  { "en": "Apa Itu Obeng Minus?", "id": "Obeng Ujung Pipih Datar." },
  { "en": "Apa Itu Obeng Plus?", "id": "Obeng Ujung Kembang Silang." },
  { "en": "Apa Itu Arus Konvensional?", "id": "Aliran Dari Positif Ke Negatif." },
  { "en": "Apa Itu Aliran Elektron?", "id": "Aliran Dari Negatif Ke Positif." },
  { "en": "Apa Itu Beda Potensial?", "id": "Selisih Tegangan Antara Dua Titik." },
  { "en": "Apa Itu Gaya Gerak Listrik?", "id": "Tegangan Sumber Saat Tanpa Beban." },
  { "en": "Apa Itu Konduktivitas?", "id": "Kemampuan Bahan Menghantarkan Listrik." },
  { "en": "Apa Itu Resistivitas?", "id": "Hambatan Jenis Suatu Bahan." },
  { "en": "Apa Itu Koefisien Suhu Positif?", "id": "Hambatan Naik Jika Suhu Naik." },
  { "en": "Apa Itu Koefisien Suhu Negatif?", "id": "Hambatan Turun Jika Suhu Naik." },
  { "en": "Apa Contoh Komponen PTC?", "id": "Sekering Otomatis Polyfuse." },
  { "en": "Apa Contoh Komponen NTC?", "id": "Sensor Suhu Thermistor." },
  { "en": "Apa Itu Resistor Variabel Trimpot?", "id": "Resistor Setelan Obeng Kecil." },
  { "en": "Apa Itu Resistor LDR?", "id": "Resistor Peka Terhadap Cahaya." },
  { "en": "Apa Itu Resistor VDR?", "id": "Resistor Peka Terhadap Tegangan." },
  { "en": "Apa Fungsi Kapasitor Kopling?", "id": "Meneruskan Sinyal AC Antar Tahap." },
  { "en": "Apa Fungsi Kapasitor Bypass?", "id": "Membuang Noise Ke Ground." },
  { "en": "Apa Itu Kapasitor Tantalum?", "id": "Kapasitor Polaritas Stabil Tinggi." },
  { "en": "Apa Itu Kapasitor Super?", "id": "Kapasitor Penyimpan Energi Besar." },
  { "en": "Apa Satuan Energi Joule?", "id": "Watt Detik." },
  { "en": "Apa Satuan Daya Kuda?", "id": "Horsepower." },
  { "en": "Apa Konversi 1 HP Ke Watt?", "id": "746 Watt." },
  { "en": "Apa Itu Efisiensi Daya?", "id": "Rasio Daya Keluar Dan Masuk." },
  { "en": "Apa Itu Rugi Daya I2R?", "id": "Energi Hilang Menjadi Panas." },
  { "en": "Apa Itu Isolator Keramik?", "id": "Penyekat Listrik Tahan Panas." },
  { "en": "Apa Itu Isolator PVC?", "id": "Penyekat Kabel Paling Umum." },
  { "en": "Apa Itu Kabel Coaxial?", "id": "Kabel Sinyal Dengan Pelindung Ground." },
  { "en": "Apa Itu Kabel UTP?", "id": "Kabel Data Pilin Tanpa Pelindung." },
  { "en": "Apa Itu Kabel STP?", "id": "Kabel Data Pilin Dengan Pelindung." },
  { "en": "Apa Itu Fiber Optik?", "id": "Kabel Serat Kaca Cahaya." },
  { "en": "Apa Kelebihan Fiber Optik?", "id": "Kecepatan Tinggi, Tahan Interferensi." },
  { "en": "Apa Itu Solder Sucker?", "id": "Alat Penyedot Timah Cair." },
  { "en": "Apa Itu Solder Wick?", "id": "Pita Tembaga Penyerap Timah." },
  { "en": "Apa Itu Flux Rosin?", "id": "Cairan Pembersih Saat Menyolder." },
  { "en": "Apa Itu Third Hand Tool?", "id": "Penjepit PCB Saat Menyolder." },
  { "en": "Apa Itu Multimeter Auto Range?", "id": "Memilih Batas Ukur Otomatis." },
  { "en": "Apa Itu Multimeter Manual Range?", "id": "Memilih Batas Ukur Sendiri." },
  { "en": "Apa Itu Clamp Meter?", "id": "Tang Ampere Ukur Arus." },
  { "en": "Apa Itu Osciloscope Probe?", "id": "Kabel Pengukur Gelombang Sinyal." },
  { "en": "Apa Itu Function Generator?", "id": "Pembangkit Gelombang Sinus Kotak." },
  { "en": "Apa Itu Logic Probe?", "id": "Pendeteksi Logika High Low." },
  { "en": "Apa Itu Breadboard Power Supply?", "id": "Modul Daya Untuk Papan Roti." },
  { "en": "Apa Itu Jumper Male-Male?", "id": "Kabel Tusuk Ke Tusuk." },
  { "en": "Apa Itu Jumper Male-Female?", "id": "Kabel Tusuk Ke Lubang." },
  { "en": "Apa Itu Header Pin?", "id": "Kaki Terminal Pada PCB." },
  { "en": "Apa Itu Terminal Block?", "id": "Konektor Kabel Sistem Baut." },
  { "en": "Apa Itu Skun Kabel?", "id": "Sepatu Kabel Ujung Konektor." },
  { "en": "Apa Itu Heat Shrink?", "id": "Selongsong Bakar Isolasi Kabel." },
  { "en": "Apa Itu Cable Tie?", "id": "Tali Pengikat Kabel Nilon." },
  { "en": "Apa Itu Electrical Tape?", "id": "Selotip Isolasi Listrik PVC." },
  { "en": "Apa Itu Obeng Tespen?", "id": "Alat Cek Tegangan Fasa." },
  { "en": "Apa Itu Tang Crimping?", "id": "Alat Jepit Skun Kabel." },
  { "en": "Apa Itu Tang Kupas Kabel?", "id": "Alat Pengupas Isolasi Kabel." },
  { "en": "Apa Itu Wire Cutter?", "id": "Tang Potong Kawat." },
  { "en": "Apa Itu Needle Nose Pliers?", "id": "Tang Cucut Lancip." },
  { "en": "Apa Itu Relay Solid State?", "id": "Relay Tanpa Kontak Mekanik." },
  { "en": "Apa Itu Relay Elektromekanik?", "id": "Relay Dengan Kontak Gerak." },
  { "en": "Apa Bunyi Klik Relay?", "id": "Suara Kontak Logam Menutup." },
  { "en": "Apa Itu Solenoid Valve?", "id": "Katup Kran Kendali Listrik." },
  { "en": "Apa Itu Limit Switch?", "id": "Sakelar Pembatas Gerakan Mekanik." },
  { "en": "Apa Itu Proximity Sensor?", "id": "Sensor Deteksi Jarak Dekat." },
  { "en": "Apa Itu Photoelectric Sensor?", "id": "Sensor Deteksi Objek Cahaya." },
  { "en": "Apa Itu Motor DC Brushed?", "id": "Motor DC Dengan Sikat Arang." },
  { "en": "Apa Itu Motor DC Brushless?", "id": "Motor DC Tanpa Sikat Arang." },
  { "en": "Apa Kelebihan Motor Brushless?", "id": "Awet, Efisien, Dan Tidak Berisik." },
  { "en": "Apa Itu Motor Stepper?", "id": "Motor Bergerak Per Langkah Sudut." },
  { "en": "Apa Itu Motor Servo?", "id": "Motor Dengan Kendali Posisi." },
  { "en": "Apa Itu Gearbox Motor?", "id": "Penurun Kecepatan, Penambah Torsi." },
  { "en": "Apa Itu RPM Motor?", "id": "Revolusi Per Menit." },
  { "en": "Apa Itu Torsi Motor?", "id": "Kekuatan Putar Poros Motor." },
  { "en": "Apa Itu Stall Current?", "id": "Arus Saat Poros Ditahan." },
  { "en": "Apa Itu No Load Current?", "id": "Arus Saat Tanpa Beban." },
  { "en": "Apa Itu Baterai Primer?", "id": "Baterai Sekali Pakai Buang." },
  { "en": "Apa Itu Baterai Sekunder?", "id": "Baterai Bisa Diisi Ulang." },
  { "en": "Apa Tegangan Baterai 18650?", "id": "3.7 Volt Nominal." },
  { "en": "Apa Tegangan Baterai Aki Mobil?", "id": "12 Volt Nominal." },
  { "en": "Apa Itu BMS Baterai?", "id": "Sistem Manajemen Pengaman Baterai." },
  { "en": "Apa Fungsi BMS?", "id": "Mencegah Overcharge Dan Overdischarge." },
  { "en": "Apa Itu Power Bank?", "id": "Penyimpan Daya Portabel USB." },
  { "en": "Apa Itu Solar Charge Controller?", "id": "Pengatur Pengisian Panel Surya." },
  { "en": "Apa Itu Inverter Pure Sine?", "id": "Inverter Gelombang Sinus Murni." },
  { "en": "Apa Itu Inverter Modified Sine?", "id": "Inverter Gelombang Kotak Modifikasi." },
  { "en": "Apa Itu MCB 1 Phasa?", "id": "Pengaman Listrik Satu Jalur." },
  { "en": "Apa Itu MCB 3 Phasa?", "id": "Pengaman Listrik Tiga Jalur." },
  { "en": "Apa Itu ELCB Atau RCCB?", "id": "Pengaman Anti Setrum Bocor." },
  { "en": "Apa Itu Surge Arrester?", "id": "Pengaman Lonjakan Petir." },
  { "en": "Apa Itu Stop Kontak Arde?", "id": "Stop Kontak Dengan Ground." },
  { "en": "Apa Itu Steker Arde?", "id": "Colokan Dengan Koneksi Ground." },
  { "en": "Apa Itu Fitting Lampu?", "id": "Dudukan Bola Lampu." },
  { "en": "Apa Itu Ballast Lampu TL?", "id": "Penyala Dan Penstabil Arus." },
  { "en": "Apa Itu Starter Lampu TL?", "id": "Pemicu Awal Lampu Gas." },
  { "en": "Apa Itu Lampu LED Driver?", "id": "Adaptor Arus Konstan LED." },
  { "en": "Apa Itu Heatsink LED?", "id": "Pendingin Aluminium Lampu LED." },
  { "en": "Apa Rumus Arus Seri?", "id": "I total = I1 = I2." },
  { "en": "Apa Rumus Tegangan Paralel?", "id": "V total = V1 = V2." },
  { "en": "Apa Rumus Daya DC?", "id": "P = V x I." },
  { "en": "Apa Rumus Hukum Ohm?", "id": "V = I x R." },
  { "en": "Apa Rumus Energi Listrik?", "id": "E = P x t." },
  { "en": "Apa Rumus Frekuensi AC?", "id": "f = 1 / T." },
  { "en": "Apa Rumus Periode AC?", "id": "T = 1 / f." },
  { "en": "Apa Rumus Kapasitor Seri?", "id": "1/Ct = 1/C1 + 1/C2." },
  { "en": "Apa Rumus Kapasitor Paralel?", "id": "Ct = C1 + C2." },
  { "en": "Apa Fungsi Obeng Test Pen?", "id": "Mendeteksi Adanya Tegangan Listrik." },
  { "en": "Apa Itu Timah Solder 60/40?", "id": "Campuran 60 Timah 40 Timbal." },
  { "en": "Apa Bahaya Menyentuh Kabel Terbuka?", "id": "Resiko Tersengat Arus Listrik." },
  { "en": "Apa Itu Short Circuit?", "id": "Hubungan Singkat Arus Listrik." },
  { "en": "Apa Fungsi Isolasi Bakar?", "id": "Melindungi Sambungan Kabel Listrik." },
  { "en": "Apa Itu Multimeter Analog?", "id": "Alat Ukur Dengan Jarum Penunjuk." },
  { "en": "Apa Itu Multimeter Digital?", "id": "Alat Ukur Dengan Layar Angka." },
  { "en": "Apa Satuan Daya Semu?", "id": "Volt Ampere." },
  { "en": "Apa Satuan Daya Nyata?", "id": "Watt." },
  { "en": "Apa Satuan Daya Reaktif?", "id": "Volt Ampere Reactive." },
  { "en": "Apa Itu MCB 1 Fasa?", "id": "Pengaman Listrik Satu Kutub." },
  { "en": "Apa Itu ELCB (Earth Leakage Circuit Breaker)?", "id": "Pemutus Arus Bocor Tanah." },
  { "en": "Apa Fungsi Grounding Rumah?", "id": "Mengalirkan Arus Bocor Ke Tanah." },
  { "en": "Apa Warna Kabel Arde?", "id": "Kuning Strip Hijau." },
  { "en": "Apa Warna Kabel Netral?", "id": "Biru." },
  { "en": "Apa Warna Kabel Fasa?", "id": "Hitam, Cokelat, Atau Abu-Abu." },
  { "en": "Apa Itu Stop Kontak?", "id": "Terminal Sumber Arus Listrik." },
  { "en": "Apa Itu Steker Listrik?", "id": "Colokan Penghubung Ke Stop Kontak." },
  { "en": "Apa Itu Sakelar Tunggal?", "id": "Pemutus Satu Jalur Lampu." },
  { "en": "Apa Itu Sakelar Ganda?", "id": "Pemutus Dua Jalur Lampu." },
  { "en": "Apa Itu Fitting Lampu?", "id": "Dudukan Untuk Bola Lampu." },
  { "en": "Apa Itu Lampu LED (Light Emitting Diode)?", "id": "Lampu Hemat Energi Tahan Lama." },
  { "en": "Apa Itu Lampu Pijar?", "id": "Lampu Filamen Boros Energi." },
  { "en": "Apa Itu Lampu TL (Tube Luminescent)?", "id": "Lampu Tabung Gas Neon." },
  { "en": "Apa Fungsi Ballast Lampu?", "id": "Membatasi Arus Lampu Gas." },
  { "en": "Apa Fungsi Starter Lampu?", "id": "Pemicu Nyala Awal Lampu." },
  { "en": "Apa Itu Trafo Step Up?", "id": "Menaikkan Tegangan Listrik AC." },
  { "en": "Apa Itu Trafo Step Down?", "id": "Menurunkan Tegangan Listrik AC." },
  { "en": "Apa Itu Trafo Isolasi?", "id": "Rasio Lilitan Satu Banding Satu." },
  { "en": "Apa Itu Inti Besi Trafo?", "id": "Media Fluks Magnetik Trafo." },
  { "en": "Apa Itu Lilitan Primer?", "id": "Gulungan Input Tegangan Trafo." },
  { "en": "Apa Itu Lilitan Sekunder?", "id": "Gulungan Output Tegangan Trafo." },
  { "en": "Apa Itu Dioda Bridge?", "id": "Empat Dioda Penyearah Penuh." },
  { "en": "Apa Itu Kapasitor Elco?", "id": "Kapasitor Elektrolit Berpolaritas." },
  { "en": "Apa Itu Kapasitor Keramik?", "id": "Kapasitor Non Polar Kecil." },
  { "en": "Apa Itu Resistor Karbon?", "id": "Resistor Bahan Film Karbon." },
  { "en": "Apa Itu Resistor Kapur?", "id": "Resistor Daya Besar Semen." },
  { "en": "Apa Itu Potensiometer?", "id": "Resistor Putar Variabel." },
  { "en": "Apa Itu Trimpot (Trimmer Potentiometer)?", "id": "Potensiometer Setelan Obeng." },
  { "en": "Apa Itu Transistor NPN?", "id": "Arus Masuk Ke Kolektor." },
  { "en": "Apa Itu Transistor PNP?", "id": "Arus Keluar Dari Kolektor." },
  { "en": "Apa Kaki Transistor BJT?", "id": "Basis, Kolektor, Dan Emitor." },
  { "en": "Apa Kaki Transistor MOSFET?", "id": "Gate, Drain, Dan Source." },
  { "en": "Apa Itu Heatsink?", "id": "Pendingin Logam Alumunium." },
  { "en": "Apa Fungsi Thermal Paste?", "id": "Memperbaiki Kontak Panas Heatsink." },
  { "en": "Apa Itu Kipas DC?", "id": "Pendingin Aktif Arus Searah." },
  { "en": "Apa Itu Relay 12 Volt?", "id": "Sakelar Magnetik Koil 12V." },
  { "en": "Apa Kaki NO Relay?", "id": "Normally Open, Kontak Terbuka." },
  { "en": "Apa Kaki NC Relay?", "id": "Normally Closed, Kontak Tertutup." },
  { "en": "Apa Kaki COM Relay?", "id": "Common, Kaki Pusat Kontak." },
  { "en": "Apa Itu Solder Uap?", "id": "Pemanas Udara Untuk SMD." },
  { "en": "Apa Itu Flux Solder?", "id": "Membantu Timah Menempel Sempurna." },
  { "en": "Apa Itu Penyedot Timah?", "id": "Alat Pembersih Sisa Solder." },
  { "en": "Apa Itu Pinset Bengkok?", "id": "Alat Bantu Pegang Komponen." },
  { "en": "Apa Itu Tang Potong?", "id": "Pemotong Kaki Komponen Lebih." },
  { "en": "Apa Itu Tang Kupas?", "id": "Pengupas Isolasi Kabel Listrik." },
  { "en": "Apa Itu Kabel Jumper?", "id": "Kabel Penghubung Rangkaian Sementara." },
  { "en": "Apa Itu Breadboard?", "id": "Papan Rangkaian Tanpa Solder." },
  { "en": "Apa Itu PCB Polos?", "id": "Papan Tembaga Belum Dilarutkan." },
  { "en": "Apa Itu Ferri Chloride?", "id": "Cairan Pelarut Tembaga PCB." },
  { "en": "Apa Itu Bor PCB?", "id": "Alat Lubang Kaki Komponen." },
  { "en": "Apa Itu Spacer PCB?", "id": "Kaki Penyangga Papan Rangkaian." },
  { "en": "Apa Itu Baut M3?", "id": "Ukuran Baut Standar Elektronik." },
  { "en": "Apa Itu Kabel Ties?", "id": "Pengikat Kabel Agar Rapi." },
  { "en": "Apa Itu Selotip Listrik?", "id": "Isolasi Kabel Bahan PVC." },
  { "en": "Apa Itu Baterai AA?", "id": "Baterai Jam Dinding Standar." },
  { "en": "Apa Itu Baterai AAA?", "id": "Baterai Remote Ukuran Kecil." },
  { "en": "Apa Itu Baterai 9V?", "id": "Baterai Kotak Multimeter." },
  { "en": "Apa Itu Baterai 18650?", "id": "Baterai Lithium Isi Ulang." },
  { "en": "Apa Itu Aki Basah?", "id": "Aki Isi Air Zuur." },
  { "en": "Apa Itu Aki Kering?", "id": "Aki Bebas Perawatan Maintenance Free." },
  { "en": "Apa Itu Charger Aki?", "id": "Alat Pengisi Daya Akumulator." },
  { "en": "Apa Itu Inverter DC-AC?", "id": "Pengubah Baterai Jadi Listrik." },
  { "en": "Apa Itu Adaptor DC?", "id": "Sumber Daya Arus Searah." },
  { "en": "Apa Itu Power Supply Switching?", "id": "Catu Daya Ringan Efisien." },
  { "en": "Apa Itu Stabilizer Listrik?", "id": "Penstabil Tegangan Jala-Jala." },
  { "en": "Apa Itu UPS (Uninterruptible Power Supply)?", "id": "Cadangan Listrik Sementara Komputer." },
  { "en": "Apa Itu Genset (Generator Set)?", "id": "Mesin Pembangkit Listrik BBM." },
  { "en": "Apa Itu Panel Surya?", "id": "Pengubah Cahaya Jadi Listrik." },
  { "en": "Apa Itu Solar Controller?", "id": "Pengatur Pengisian Baterai Surya." },
  { "en": "Apa Rumus Daya Listrik?", "id": "P = V x I." },
  { "en": "Apa Rumus Energi Listrik?", "id": "W = P x t." },
  { "en": "Apa Rumus Hambatan Seri?", "id": "Rtotal = R1 + R2." },
  { "en": "Apa Rumus Hambatan Paralel Dua Resistor?", "id": "Rp = (R1 x R2) / (R1 + R2)." },
  { "en": "Apa Rumus Tegangan Puncak?", "id": "Vp = Vrms x 1.414." },
  { "en": "Apa Rumus Periode Gelombang?", "id": "T = 1 / f." },
  { "en": "Apa Rumus Frekuensi Gelombang?", "id": "f = 1 / T." },
  { "en": "Apa Rumus Kapasitor Paralel?", "id": "Ctotal = C1 + C2." },
  { "en": "Apa Rumus Kapasitor Seri Dua Buah?", "id": "Cs = (C1 x C2) / (C1 + C2)." },
  { "en": "Apa Itu Anoda LED?", "id": "Kaki Positif Lampu LED." },
  { "en": "Apa Itu Katoda LED?", "id": "Kaki Negatif Lampu LED." },
  { "en": "Apa Itu IC Regulator 7805?", "id": "Penstabil Tegangan Positif 5V." },
  { "en": "Apa Itu IC Regulator 7812?", "id": "Penstabil Tegangan Positif 12V." },
  { "en": "Apa Itu IC Timer 555?", "id": "Chip Pewaktu Serbaguna." },
  { "en": "Apa Itu Op-Amp 741?", "id": "Penguat Operasional Umum." },
  { "en": "Apa Itu Optocoupler?", "id": "Pemisah Rangkaian Dengan Cahaya." },
  { "en": "Apa Itu Seven Segment?", "id": "Layar Angka Delapan Digit." },
  { "en": "Apa Itu Dot Matrix?", "id": "Layar Titik Lampu LED." },
  { "en": "Apa Itu LCD 16x2?", "id": "Layar Karakter Dua Baris." },
  { "en": "Apa Satuan Tegangan Listrik?", "id": "Volt." },
  { "en": "Apa Satuan Arus Listrik?", "id": "Ampere." },
  { "en": "Apa Satuan Hambatan Listrik?", "id": "Ohm." },
  { "en": "Apa Satuan Daya Listrik?", "id": "Watt." },
  { "en": "Apa Satuan Frekuensi?", "id": "Hertz." },
  { "en": "Apa Satuan Kapasitansi?", "id": "Farad." },
  { "en": "Apa Satuan Induktansi?", "id": "Henry." },
  { "en": "Apa Alat Ukur Tegangan?", "id": "Voltmeter." },
  { "en": "Apa Alat Ukur Arus?", "id": "Amperemeter." },
  { "en": "Apa Alat Ukur Hambatan?", "id": "Ohmmeter." },
  { "en": "Apa Alat Ukur Daya?", "id": "Wattmeter." },
  { "en": "Apa Alat Ukur Energi?", "id": "Kwh Meter." },
  { "en": "Apa Fungsi Multimeter?", "id": "Mengukur Tegangan, Arus, Dan Hambatan." },
  { "en": "Apa Itu Listrik Statis?", "id": "Muatan Listrik Yang Diam." },
  { "en": "Apa Itu Listrik Dinamis?", "id": "Muatan Listrik Yang Mengalir." },
  { "en": "Apa Itu Arus Searah?", "id": "Arus DC, Aliran Satu Arah." },
  { "en": "Apa Itu Arus Bolak-Balik?", "id": "Arus AC, Aliran Berubah Arah." },
  { "en": "Apa Sumber Arus DC?", "id": "Baterai, Aki, Dan Panel Surya." },
  { "en": "Apa Sumber Arus AC?", "id": "Generator PLN, Dan Genset." },
  { "en": "Apa Fungsi Resistor?", "id": "Menghambat Arus Listrik." },
  { "en": "Apa Fungsi Kapasitor?", "id": "Menyimpan Muatan Listrik Sementara." },
  { "en": "Apa Fungsi Induktor?", "id": "Menyimpan Energi Medan Magnet." },
  { "en": "Apa Fungsi Dioda?", "id": "Menyearahkan Arus Listrik." },
  { "en": "Apa Fungsi Transistor?", "id": "Penguat Arus, Dan Sakelar Elektronik." },
  { "en": "Apa Fungsi Relay?", "id": "Sakelar Yang Dioperasikan Secara Listrik." },
  { "en": "Apa Fungsi Trafo?", "id": "Menaikkan Atau Menurunkan Tegangan AC." },
  { "en": "Apa Fungsi Sekering?", "id": "Memutus Arus Saat Berlebih." },
  { "en": "Apa Fungsi Sakelar?", "id": "Memutus Dan Menyambung Arus." },
  { "en": "Apa Itu Konduktor?", "id": "Bahan Yang Mudah Mengalirkan Listrik." },
  { "en": "Apa Contoh Konduktor Baik?", "id": "Tembaga, Perak, Dan Emas." },
  { "en": "Apa Itu Isolator?", "id": "Bahan Yang Sulit Mengalirkan Listrik." },
  { "en": "Apa Contoh Isolator Baik?", "id": "Karet, Plastik, Dan Keramik." },
  { "en": "Apa Itu Semikonduktor?", "id": "Bahan Antara Konduktor Dan Isolator." },
  { "en": "Apa Contoh Semikonduktor?", "id": "Silikon Dan Germanium." },
  { "en": "Apa Itu Anoda?", "id": "Kutub Positif." },
  { "en": "Apa Itu Katoda?", "id": "Kutub Negatif." },
  { "en": "Apa Itu Rangkaian Seri?", "id": "Komponen Disusun Berurutan." },
  { "en": "Apa Itu Rangkaian Paralel?", "id": "Komponen Disusun Berjajar." },
  { "en": "Apa Sifat Arus Seri?", "id": "Sama Di Setiap Komponen." },
  { "en": "Apa Sifat Tegangan Paralel?", "id": "Sama Di Setiap Cabang." },
  { "en": "Apa Itu Hukum Ohm?", "id": "V Sama Dengan I Kali R." },
  { "en": "Apa Itu Hukum Kirchhoff I?", "id": "Arus Masuk Sama Dengan Keluar." },
  { "en": "Apa Itu Baterai Primer?", "id": "Baterai Sekali Pakai." },
  { "en": "Apa Itu Aki Mobil?", "id": "Accumulator Timbal Asam." },
  { "en": "Apa Cairan Isi Aki?", "id": "Air Zuur Atau Asam Sulfat." },
  { "en": "Apa Itu Stop Kontak?", "id": "Lubang Sumber Listrik Dinding." },
  { "en": "Apa Itu Steker?", "id": "Colokan Listrik." },
  { "en": "Apa Itu MCB?", "id": "Miniature Circuit Breaker." },
  { "en": "Apa Fungsi MCB Di Rumah?", "id": "Pembatas Daya Dan Pengaman Korsleting." },
  { "en": "Apa Itu Korsleting?", "id": "Hubungan Pendek Arus Listrik." },
  { "en": "Apa Bahaya Korsleting?", "id": "Percikan Api Dan Kebakaran." },
  { "en": "Apa Itu Grounding?", "id": "Pentanahan Untuk Keamanan." },
  { "en": "Apa Warna Kabel Ground?", "id": "Kuning Strip Hijau." },
  { "en": "Apa Itu Kabel Fasa?", "id": "Kabel Yang Membawa Setrum." },
  { "en": "Apa Itu Kabel Netral?", "id": "Kabel Nol Atau Kembali." },
  { "en": "Apa Itu Lampu Pijar?", "id": "Lampu Bohlam Filamen." },
  { "en": "Apa Itu Lampu TL?", "id": "Lampu Tabung Neon." },
  { "en": "Apa Itu Lampu LED?", "id": "Lampu Dioda Hemat Energi." },
  { "en": "Apa Itu Solder?", "id": "Alat Pemanas Timah." },
  { "en": "Apa Itu Timah Solder?", "id": "Logam Penyambung Komponen." },
  { "en": "Apa Itu PCB?", "id": "Papan Rangkaian Cetak." },
  { "en": "Apa Itu Multimeter?", "id": "Alat Ukur Listrik Serbaguna." },
  { "en": "Apa Itu Obeng Tespen?", "id": "Mendeteksi Tegangan Fasa." },
  { "en": "Apa Itu Tang Kupas?", "id": "Mengupas Kulit Kabel." },
  { "en": "Apa Itu Tang Potong?", "id": "Memotong Kawat Atau Kaki Komponen." },
  { "en": "Apa Itu Breadboard?", "id": "Papan Percobaan Tanpa Solder." },
  { "en": "Apa Itu Jumper?", "id": "Kabel Penghubung Sementara." },
  { "en": "Apa Itu Adaptor?", "id": "Pengubah AC Menjadi DC." },
  { "en": "Apa Itu Power Bank?", "id": "Penyimpan Daya Portabel." },
  { "en": "Apa Itu Genset?", "id": "Mesin Pembangkit Listrik." },
  { "en": "Apa Itu Panel Surya?", "id": "Pembangkit Listrik Tenaga Matahari." },
  { "en": "Apa Itu Inverter?", "id": "Pengubah DC Menjadi AC." },
  { "en": "Apa Itu Stabilizer?", "id": "Penstabil Tegangan Listrik." },
  { "en": "Apa Itu UPS?", "id": "Cadangan Listrik Komputer." },
  { "en": "Apa Itu Motor Listrik?", "id": "Pengubah Listrik Jadi Gerak." },
  { "en": "Apa Itu Dinamo Sepeda?", "id": "Pengubah Gerak Jadi Listrik." },
  { "en": "Apa Itu Elemen Volta?", "id": "Baterai Cair Sederhana." },
  { "en": "Apa Itu Elemen Kering?", "id": "Baterai Karbon Seng Biasa." },
  { "en": "Apa Itu Tegangan 220V?", "id": "Tegangan Standar Rumah Indonesia." },
  { "en": "Apa Itu Frekuensi 50Hz?", "id": "Frekuensi Standar PLN." },
  { "en": "Apa Itu Watt Hour?", "id": "Satuan Energi Listrik." },
  { "en": "Apa Itu Biaya Beban?", "id": "Biaya Tetap Langganan Listrik." },
  { "en": "Apa Itu Pulsa Listrik?", "id": "Sistem Listrik Prabayar." },
  { "en": "Apa Itu Fitting Lampu?", "id": "Tempat Memasang Bohlam." },
  { "en": "Apa Itu Sakelar Ganda?", "id": "Sakelar Dengan Dua Tombol." },
  { "en": "Apa Itu T-Dus?", "id": "Kotak Sambungan Kabel." },
  { "en": "Apa Itu Isolasi Kabel?", "id": "Selotip Plastik Pelindung Sambungan." },
  { "en": "Apa Itu Kabel Serabut?", "id": "Kabel Isi Banyak Kawat Halus." },
  { "en": "Apa Itu Kabel Tunggal?", "id": "Kabel Isi Satu Kawat Keras." },
  { "en": "Apa Itu Kabel NYA?", "id": "Kabel Tunggal Isolasi Lapis Satu." },
  { "en": "Apa Itu Kabel NYM?", "id": "Kabel Putih Isi Beberapa Inti." },
  { "en": "Apa Itu Elektron Bebas?", "id": "Pembawa Muatan Pada Logam." },
  { "en": "Apa Itu Proton?", "id": "Partikel Bermuatan Positif." },
  { "en": "Apa Itu Elektron?", "id": "Partikel Bermuatan Negatif." },
  { "en": "Apa Itu Neutron?", "id": "Partikel Tidak Bermuatan." },
  { "en": "Apa Itu Inti Atom?", "id": "Pusat Atom Berisi Proton Neutron." },
  { "en": "Apa Itu Gaya Tolak?", "id": "Muatan Sejenis Saling Menjauh." },
  { "en": "Apa Itu Gaya Tarik?", "id": "Muatan Beda Jenis Saling Mendekat." },
  { "en": "Apa Warna Gelang Resistor Angka 0?", "id": "Hitam." },
  { "en": "Apa Warna Gelang Resistor Angka 1?", "id": "Cokelat." },
  { "en": "Apa Warna Gelang Resistor Angka 2?", "id": "Merah." },
  { "en": "Apa Warna Gelang Resistor Angka 3?", "id": "Oranye." },
  { "en": "Apa Warna Gelang Resistor Angka 4?", "id": "Kuning." },
  { "en": "Apa Warna Gelang Resistor Angka 5?", "id": "Hijau." },
  { "en": "Apa Warna Gelang Resistor Angka 6?", "id": "Biru." },
  { "en": "Apa Warna Gelang Resistor Angka 7?", "id": "Ungu." },
  { "en": "Apa Warna Gelang Resistor Angka 8?", "id": "Abu-Abu." },
  { "en": "Apa Warna Gelang Resistor Angka 9?", "id": "Putih." },
  { "en": "Apa Warna Gelang Toleransi Emas?", "id": "Toleransi Lima Persen." },
  { "en": "Apa Warna Gelang Toleransi Perak?", "id": "Toleransi Sepuluh Persen." },
  { "en": "Apa Itu Kode Kapasitor 104?", "id": "Seratus Nano Farad." },
  { "en": "Apa Itu Kode Kapasitor 103?", "id": "Sepuluh Nano Farad." },
  { "en": "Apa Itu Kode Kapasitor 102?", "id": "Satu Nano Farad." },
  { "en": "Apa Fungsi Trafo Step Up?", "id": "Menaikkan Tegangan Listrik AC." },
  { "en": "Apa Fungsi Trafo Step Down?", "id": "Menurunkan Tegangan Listrik AC." },
  { "en": "Apa Itu Arus AC?", "id": "Arus Bolak-Balik." },
  { "en": "Apa Itu Arus DC?", "id": "Arus Searah." },
  { "en": "Apa Sumber Arus DC?", "id": "Baterai, Aki, Dan Adaptor." },
  { "en": "Apa Sumber Arus AC?", "id": "Stop Kontak PLN." },
  { "en": "Apa Itu Kutub Positif Baterai?", "id": "Terminal Dengan Potensial Lebih Tinggi." },
  { "en": "Apa Itu Kutub Negatif Baterai?", "id": "Terminal Dengan Potensial Lebih Rendah." },
  { "en": "Apa Itu Rangkaian Seri Baterai?", "id": "Menambah Total Tegangan." },
  { "en": "Apa Itu Rangkaian Paralel Baterai?", "id": "Menambah Kapasitas Arus." },
  { "en": "Apa Itu Sakelar On Off?", "id": "Pemutus Dan Penyambung Arus Manual." },
  { "en": "Apa Itu Sekering Putus?", "id": "Kawat Filamen Meleleh Karena Panas." },
  { "en": "Apa Penyebab Sekering Putus?", "id": "Arus Berlebih Atau Korsleting." },
  { "en": "Apa Itu Korsleting Listrik?", "id": "Kabel Fasa Menyentuh Netral." },
  { "en": "Apa Bahaya Kabel Terkelupas?", "id": "Sengatan Listrik Dan Kebakaran." },
  { "en": "Apa Fungsi Isolasi Listrik?", "id": "Mencegah Kebocoran Arus Listrik." },
  { "en": "Apa Bahan Isolator Kabel?", "id": "Plastik PVC Atau Karet." },
  { "en": "Apa Bahan Konduktor Kabel?", "id": "Tembaga Atau Aluminium." },
  { "en": "Apa Itu Tembaga Serabut?", "id": "Isi Kabel Fleksibel Banyak Urat." },
  { "en": "Apa Itu Tembaga Pejal?", "id": "Isi Kabel Kaku Satu Kawat." },
  { "en": "Apa Itu Solder Listrik?", "id": "Alat Pemanas Peleleh Timah." },
  { "en": "Apa Itu Dudukan Solder?", "id": "Tempat Meletakkan Solder Panas." },
  { "en": "Apa Itu Spons Solder?", "id": "Pembersih Ujung Mata Solder." },
  { "en": "Apa Itu Pasta Solder?", "id": "Memudahkan Timah Menempel Rata." },
  { "en": "Apa Itu Mata Solder?", "id": "Bagian Ujung Logam Pemanas." },
  { "en": "Apa Itu Multimeter Analog?", "id": "Alat Ukur Dengan Jarum." },
  { "en": "Apa Itu Multimeter Digital?", "id": "Alat Ukur Dengan Layar LCD." },
  { "en": "Apa Fungsi Selektor Multimeter?", "id": "Memilih Jenis Pengukuran." },
  { "en": "Apa Itu Probe Merah?", "id": "Kabel Ukur Kutub Positif." },
  { "en": "Apa Itu Probe Hitam?", "id": "Kabel Ukur Kutub Negatif." },
  { "en": "Apa Itu PCB Lubang?", "id": "Papan Rangkaian Siap Pakai." },
  { "en": "Apa Itu Timah Gulung?", "id": "Kawat Paduan Timah Dan Timbal." },
  { "en": "Apa Itu Tang Potong?", "id": "Alat Pemotong Kaki Komponen." },
  { "en": "Apa Itu Tang Lancip?", "id": "Alat Penjepit Komponen Kecil." },
  { "en": "Apa Itu Obeng Minus?", "id": "Obeng Bermata Pipih." },
  { "en": "Apa Itu Obeng Plus?", "id": "Obeng Bermata Kembang." },
  { "en": "Apa Itu Tespen Listrik?", "id": "Obeng Pendeteksi Tegangan Fasa." },
  { "en": "Apa Indikasi Tespen Menyala?", "id": "Ada Tegangan Listrik Pada Kabel." },
  { "en": "Apa Indikasi Tespen Mati?", "id": "Tidak Ada Tegangan Atau Netral." },
  { "en": "Apa Itu Stop Kontak 2 Lubang?", "id": "Terminal Listrik Standar Rumah." },
  { "en": "Apa Itu Steker Listrik?", "id": "Colokan Untuk Masuk Stop Kontak." },
  { "en": "Apa Itu Fitting Lampu Gantung?", "id": "Dudukan Lampu Dengan Kabel Gantung." },
  { "en": "Apa Itu Fitting Lampu Tempel?", "id": "Dudukan Lampu Menempel Plafon." },
  { "en": "Apa Itu Lampu Hemat Energi?", "id": "Lampu Yang Memakai Sedikit Watt." },
  { "en": "Apa Itu Daya Listrik 450 VA?", "id": "Listrik Rumah Batas 2 Ampere." },
  { "en": "Apa Itu Daya Listrik 900 VA?", "id": "Listrik Rumah Batas 4 Ampere." },
  { "en": "Apa Itu Daya Listrik 1300 VA?", "id": "Listrik Rumah Batas 6 Ampere." },
  { "en": "Apa Itu MCB Dalam Rumah?", "id": "Pengaman Sirkuit Instalasi Dalam." },
  { "en": "Apa Itu Kwh Meter PLN?", "id": "Alat Pencatat Tagihan Listrik." },
  { "en": "Apa Itu MCB Kwh Meter?", "id": "Pengaman Utama Milik PLN." },
  { "en": "Apa Itu Segel PLN?", "id": "Tanda Pengaman Anti Maling." },
  { "en": "Apa Itu Grounding Rod?", "id": "Batang Tembaga Tanam Tanah." },
  { "en": "Apa Fungsi Grounding?", "id": "Membuang Arus Bocor Ke Tanah." },
  { "en": "Apa Itu Kabel NYM?", "id": "Kabel Putih Isolasi Lapis Dua." },
  { "en": "Apa Itu Kabel NYY?", "id": "Kabel Hitam Isolasi Lapis Tiga." },
  { "en": "Apa Kabel Yang Cocok Ditanam?", "id": "Kabel Tipe NYY." },
  { "en": "Apa Kabel Yang Wajib Pipa?", "id": "Kabel Tipe NYA." },
  { "en": "Apa Itu Pipa Conduit?", "id": "Pipa Pelindung Kabel Listrik." },
  { "en": "Apa Itu T-Dus Cabang Tiga?", "id": "Kotak Sambungan Kabel Tiga Arah." },
  { "en": "Apa Itu T-Dus Cabang Empat?", "id": "Kotak Sambungan Kabel Empat Arah." },
  { "en": "Apa Itu Lasdop Kabel?", "id": "Penutup Sambungan Kabel Putar." },
  { "en": "Apa Itu Isolasi PVC?", "id": "Selotip Listrik Warna Hitam." },
  { "en": "Apa Itu Sakelar Engkel?", "id": "Sakelar Dengan Satu Tombol." },
  { "en": "Apa Itu Sakelar Seri?", "id": "Sakelar Dengan Dua Tombol." },
  { "en": "Apa Itu Lampu Pijar?", "id": "Lampu Bohlam Kaca Panas." },
  { "en": "Apa Itu Lampu Neon?", "id": "Lampu Tabung Gas Putih." },
  { "en": "Apa Itu Lampu LED?", "id": "Lampu Dioda Cahaya Dingin." },
  { "en": "Apa Itu Watt Lampu?", "id": "Ukuran Konsumsi Daya Lampu." },
  { "en": "Apa Itu Voltase Rumah?", "id": "Tegangan 220 Volt." },
  { "en": "Apa Itu Frekuensi 50Hz?", "id": "Gelombang Listrik 50 Kali Detik." },
  { "en": "Apa Itu Aki Basah?", "id": "Aki Isi Cairan Asam Sulfat." },
  { "en": "Apa Itu Aki Kering?", "id": "Aki Gel Bebas Perawatan." },
  { "en": "Apa Itu Charger HP?", "id": "Pengubah AC Jadi DC 5V." },
  { "en": "Apa Itu Power Bank?", "id": "Baterai Cadangan Untuk HP." },
  { "en": "Apa Itu Baterai AA?", "id": "Baterai Jam Dinding." },
  { "en": "Apa Itu Baterai AAA?", "id": "Baterai Remote TV." },
  { "en": "Apa Itu Baterai 9 Volt?", "id": "Baterai Kotak Multimeter." },
  { "en": "Apa Itu Baterai Kancing?", "id": "Baterai Pipih Untuk Jam Tangan." },
  { "en": "Apa Itu Dinamo Mainan?", "id": "Motor DC Kecil." },
  { "en": "Apa Itu Kipas Angin AC?", "id": "Kipas Dengan Motor Listrik PLN." },
  { "en": "Apa Itu Kipas Angin DC?", "id": "Kipas Dengan Motor Baterai." },
  { "en": "Apa Itu Resistor 1K?", "id": "Hambatan Seribu Ohm." },
  { "en": "Apa Itu Resistor 10K?", "id": "Hambatan Sepuluh Ribu Ohm." },
  { "en": "Apa Itu Elco 1000uF?", "id": "Kapasitor Seribu Mikro Farad." },
  { "en": "Apa Itu Dioda Zener 5 Volt?", "id": "Penstabil Tegangan Lima Volt." },
  { "en": "Apa Itu Dioda Zener 12 Volt?", "id": "Penstabil Tegangan Dua Belas Volt." },
  { "en": "Apa Itu Transistor BC547?", "id": "Transistor NPN Daya Rendah." },
  { "en": "Apa Itu Transistor BC557?", "id": "Transistor PNP Daya Rendah." },
  { "en": "Apa Itu Transistor TIP31?", "id": "Transistor NPN Daya Menengah." },
  { "en": "Apa Itu Transistor TIP32?", "id": "Transistor PNP Daya Menengah." },
  { "en": "Apa Itu IC 7809?", "id": "Regulator Tegangan Sembilan Volt." },
  { "en": "Apa Itu IC 7815?", "id": "Regulator Tegangan Lima Belas Volt." },
  { "en": "Apa Itu Sakelar Push On?", "id": "Nyambung Hanya Saat Ditekan." },
  { "en": "Apa Itu Sakelar Push Off?", "id": "Putus Hanya Saat Ditekan." },
  { "en": "Apa Itu Lampu LED 3 Watt?", "id": "Lampu Hemat Energi Tiga Watt." },
  { "en": "Apa Itu Lampu LED 5 Watt?", "id": "Lampu Hemat Energi Lima Watt." },
  { "en": "Apa Itu Lampu LED 9 Watt?", "id": "Lampu Hemat Energi Sembilan Watt." },
  { "en": "Apa Itu Lampu LED 12 Watt?", "id": "Lampu Hemat Energi Dua Belas Watt." },
  { "en": "Apa Itu MCB 2 Ampere?", "id": "Pembatas Daya 450 Volt Ampere." },
  { "en": "Apa Itu MCB 4 Ampere?", "id": "Pembatas Daya 900 Volt Ampere." },
  { "en": "Apa Itu MCB 6 Ampere?", "id": "Pembatas Daya 1300 Volt Ampere." },
  { "en": "Apa Itu MCB 10 Ampere?", "id": "Pembatas Daya 2200 Volt Ampere." },
  { "en": "Apa Itu MCB 16 Ampere?", "id": "Pembatas Daya 3500 Volt Ampere." },
  { "en": "Apa Itu MCB 20 Ampere?", "id": "Pembatas Daya 4400 Volt Ampere." },
  { "en": "Apa Itu Kabel NYA 1.5mm?", "id": "Kabel Tunggal Ukuran Satu Setengah." },
  { "en": "Apa Itu Kabel NYA 2.5mm?", "id": "Kabel Tunggal Ukuran Dua Setengah." },
  { "en": "Apa Itu Kabel NYM 2x1.5?", "id": "Kabel Putih Isi Dua Kawat." },
  { "en": "Apa Itu Kabel NYM 3x1.5?", "id": "Kabel Putih Isi Tiga Kawat." },
  { "en": "Apa Itu Kabel NYM 3x2.5?", "id": "Kabel Putih Isi Tiga Besar." },
  { "en": "Apa Itu Tang Kombinasi?", "id": "Tang Penjepit, Dan Pemotong Serbaguna." },
  { "en": "Apa Itu Tang Buaya?", "id": "Klem Penjepit Kabel Sementara." },
  { "en": "Apa Itu Pinset Lurus?", "id": "Alat Capit Komponen Kecil Lurus." },
  { "en": "Apa Itu Kaca Pembesar?", "id": "Alat Bantu Lihat Komponen Kecil." },
  { "en": "Apa Itu Lampu Servis?", "id": "Penerangan Meja Kerja Elektronik." },
  { "en": "Apa Itu Power Supply 12V?", "id": "Sumber Tegangan Dua Belas Volt." },
  { "en": "Apa Itu Power Supply 24V?", "id": "Sumber Tegangan Dua Puluh Empat Volt." },
  { "en": "Apa Itu Trafo 1 Ampere?", "id": "Trafo Kapasitas Arus Satu Ampere." },
  { "en": "Apa Itu Trafo 5 Ampere?", "id": "Trafo Kapasitas Arus Lima Ampere." },
  { "en": "Apa Itu Trafo 10 Ampere?", "id": "Trafo Kapasitas Arus Sepuluh Ampere." },
  { "en": "Apa Itu Sekering 1 Ampere?", "id": "Pengaman Arus Satu Ampere." },
  { "en": "Apa Itu Sekering 5 Ampere?", "id": "Pengaman Arus Lima Ampere." },
  { "en": "Apa Itu Relay 5 Volt?", "id": "Relay Dengan Koil Lima Volt." },
  { "en": "Apa Itu Relay 24 Volt?", "id": "Relay Dengan Koil Dua Puluh Empat." },
  { "en": "Apa Itu Baterai Laptop?", "id": "Baterai Isi Ulang Komputer Jinjing." },
  { "en": "Apa Itu Baterai CMOS?", "id": "Baterai Kancing Pada Motherboard." },
  { "en": "Apa Tipe Baterai CMOS?", "id": "CR2032 Tiga Volt." },
  { "en": "Apa Itu Kabel HDMI?", "id": "Kabel Video Audio Digital." },
  { "en": "Apa Itu Kabel VGA?", "id": "Kabel Video Analog Komputer." },
  { "en": "Apa Itu Kabel USB?", "id": "Kabel Data Universal Serial Bus." },
  { "en": "Apa Itu Port USB?", "id": "Lubang Colokan Kabel Data." },
  { "en": "Apa Itu Charger Laptop?", "id": "Adaptor Daya Komputer Jinjing." },
  { "en": "Apa Tegangan Charger Laptop?", "id": "Sekitar Sembilan Belas Volt." },
  { "en": "Apa Itu Speaker Aktif?", "id": "Speaker Dengan Penguat Suara Dalam." },
  { "en": "Apa Itu Speaker Pasif?", "id": "Speaker Tanpa Penguat Suara Dalam." },
  { "en": "Apa Itu Amplifier Audio?", "id": "Penguat Sinyal Suara Musik." },
  { "en": "Apa Itu Kabel Speaker?", "id": "Kabel Penghubung Amp Ke Speaker." },
  { "en": "Apa Warna Kabel Speaker Positif?", "id": "Biasanya Merah Atau Ada Garis." },
  { "en": "Apa Warna Kabel Speaker Negatif?", "id": "Biasanya Hitam Atau Polos." },
  { "en": "Apa Itu Jack RCA Merah?", "id": "Konektor Audio Kanal Kanan." },
  { "en": "Apa Itu Jack RCA Putih?", "id": "Konektor Audio Kanal Kiri." },
  { "en": "Apa Itu Jack RCA Kuning?", "id": "Konektor Sinyal Video Gambar." },
  { "en": "Apa Itu Antena TV?", "id": "Penangkap Gelombang Siaran Televisi." },
  { "en": "Apa Itu Booster TV?", "id": "Penguat Sinyal Antena Televisi." },
  { "en": "Apa Itu Remote TV?", "id": "Pengendali Jarak Jauh Televisi." },
  { "en": "Apa Baterai Remote TV?", "id": "Biasanya Dua Baterai AAA." },
  { "en": "Apa Itu Stop Kontak 3 Lubang?", "id": "Terminal Listrik Tiga Colokan." },
  { "en": "Apa Itu Stop Kontak 4 Lubang?", "id": "Terminal Listrik Empat Colokan." },
  { "en": "Apa Itu Stop Kontak 5 Lubang?", "id": "Terminal Listrik Lima Colokan." },
  { "en": "Apa Itu Steker T?", "id": "Cabang Tiga Untuk Stop Kontak." },
  { "en": "Apa Itu Steker Gepeng?", "id": "Colokan Pipih Tanpa Ground." },
  { "en": "Apa Itu Steker Bulat?", "id": "Colokan Bulat Dengan Ground." },
  { "en": "Apa Itu Sakelar Gantung?", "id": "Sakelar Pada Kabel Lampu Meja." },
  { "en": "Apa Itu Sakelar Tarik?", "id": "Sakelar Lampu Dengan Tali." },
  { "en": "Apa Itu Lampu Tidur?", "id": "Lampu Kecil Cahaya Redup." },
  { "en": "Apa Itu Lampu Belajar?", "id": "Lampu Meja Fokus Baca." },
  { "en": "Apa Itu Lampu Taman?", "id": "Lampu Penerangan Halaman Luar." },
  { "en": "Apa Itu Sensor Cahaya Lampu?", "id": "Menyalakan Lampu Saat Gelap." },
  { "en": "Apa Itu Fitting Colok?", "id": "Dudukan Lampu Langsung Stop Kontak." },
  { "en": "Apa Itu Fitting Kombinasi?", "id": "Dudukan Lampu Ada Stop Kontak." },
  { "en": "Apa Itu Obeng Arloji?", "id": "Obeng Sangat Kecil Presisi." },
  { "en": "Apa Itu Kikir Besi?", "id": "Alat Penghalus Permukaan Logam." },
  { "en": "Apa Itu Gergaji Besi?", "id": "Alat Pemotong Logam Atau PCB." },
  { "en": "Apa Itu Bor Tangan?", "id": "Alat Pembuat Lubang Manual." },
  { "en": "Apa Itu Bor Listrik?", "id": "Alat Pembuat Lubang Mesin." },
  { "en": "Apa Itu Multimeter Digital Murah?", "id": "Alat Ukur Pemula Sederhana." },
  { "en": "Apa Itu Tangga Lipat?", "id": "Alat Bantu Pasang Lampu Tinggi." },
  { "en": "Apa Itu Palu Kambing?", "id": "Alat Pukul Paku Klem Kabel." },
  { "en": "Apa Itu Paku Klem Kabel?", "id": "Paku Kecil Pengikat Kabel Dinding." },
  { "en": "Apa Itu Klem Kabel No 6?", "id": "Pengikat Kabel Ukuran Kecil." },
  { "en": "Apa Itu Klem Kabel No 10?", "id": "Pengikat Kabel Ukuran Sedang." },
  { "en": "Apa Itu Klem Kabel No 12?", "id": "Pengikat Kabel Ukuran Besar." },
  { "en": "Apa Itu Selotip Kertas?", "id": "Penanda Kabel Sementara." },
  { "en": "Apa Itu Spidol Permanen?", "id": "Penulis Tanda Di PCB." },
  { "en": "Apa Itu Penghapus Karet?", "id": "Pembersih Kaki Komponen Kotor." },
  { "en": "Apa Itu Kabel Audio Mono?", "id": "Kabel Suara Satu Saluran." },
  { "en": "Apa Itu Kabel Audio Stereo?", "id": "Kabel Suara Dua Saluran." },
  { "en": "Apa Itu Jack Akai?", "id": "Konektor Audio Besar Enam Milimeter." },
  { "en": "Apa Itu Jack XLR?", "id": "Konektor Mikrofon Tiga Pin." },
  { "en": "Apa Itu Kabel Coaxial RG6?", "id": "Kabel Antena Televisi Standar." },
  { "en": "Apa Itu Kabel Coaxial RG59?", "id": "Kabel Kamera CCTV Analog." },
  { "en": "Apa Itu Konektor BNC?", "id": "Konektor Putar Kabel CCTV." },
  { "en": "Apa Fungsi Tang Crimping RJ45?", "id": "Alat Pasang Kepala Kabel LAN." },
  { "en": "Apa Itu Konektor RJ45?", "id": "Kepala Kabel Jaringan Komputer." },
  { "en": "Apa Itu Kabel LAN Cat5?", "id": "Kabel Jaringan Standar Lama." },
  { "en": "Apa Itu Kabel LAN Cat6?", "id": "Kabel Jaringan Kecepatan Tinggi." },
  { "en": "Apa Fungsi Switch Hub?", "id": "Pembagi Jaringan Kabel LAN." },
  { "en": "Apa Fungsi Router Wi-Fi?", "id": "Pemancar Sinyal Internet Nirkabel." },
  { "en": "Apa Fungsi Modem Internet?", "id": "Penghubung Jaringan Telepon Internet." },
  { "en": "Apa Itu Fiber Optik Patch Cord?", "id": "Kabel Optik Pendek Penghubung." },
  { "en": "Apa Itu Konektor SC?", "id": "Konektor Optik Kotak Biru." },
  { "en": "Apa Itu Konektor FC?", "id": "Konektor Optik Bulat Logam." },
  { "en": "Apa Itu Senter LED?", "id": "Lampu Penerangan Darurat Tangan." },
  { "en": "Apa Itu Lampu Emergency?", "id": "Lampu Otomatis Saat Listrik Mati." },
  { "en": "Apa Fungsi Sakelar Dimmer?", "id": "Pengatur Terang Redup Lampu." },
  { "en": "Apa Itu Fitting Sensor Cahaya?", "id": "Dudukan Lampu Otomatis Malam." },
  { "en": "Apa Itu Fitting Remote?", "id": "Dudukan Lampu Kendali Jarak Jauh." },
  { "en": "Apa Itu Kabel Rol 5 Meter?", "id": "Perpanjangan Listrik Lima Meter." },
  { "en": "Apa Itu Kabel Rol 10 Meter?", "id": "Perpanjangan Listrik Sepuluh Meter." },
  { "en": "Apa Itu Terminal Kuningan?", "id": "Konektor Listrik Bahan Kuningan." },
  { "en": "Apa Itu Stop Kontak Timer?", "id": "Stop Kontak Dengan Pengatur Waktu." },
  { "en": "Apa Itu Stop Kontak USB?", "id": "Stop Kontak Ada Port Cas." },
  { "en": "Apa Itu Tespen Digital?", "id": "Tespen Dengan Layar Voltase." },
  { "en": "Apa Itu Multimeter Jarum?", "id": "Alat Ukur Analog Manual." },
  { "en": "Apa Itu Solder 40 Watt?", "id": "Pemanas Timah Daya Rendah." },
  { "en": "Apa Itu Solder 60 Watt?", "id": "Pemanas Timah Daya Sedang." },
  { "en": "Apa Itu Mata Solder Runcing?", "id": "Ujung Solder Untuk Komponen Kecil." },
  { "en": "Apa Itu Mata Solder Pisau?", "id": "Ujung Solder Untuk Membersihkan IC." },
  { "en": "Apa Fungsi Flux Pasta?", "id": "Pelapis Anti Oksidasi Solder." },
  { "en": "Apa Itu Timah Pancing?", "id": "Timah Solder Batangan Tebal." },
  { "en": "Apa Itu Box Hitam X1?", "id": "Kotak Plastik Wadah Rangkaian Kecil." },
  { "en": "Apa Itu Box Adaptor?", "id": "Kotak Wadah Trafo Power Supply." },
  { "en": "Apa Itu Spacer Kuningan?", "id": "Baut Penyangga Papan PCB." },
  { "en": "Apa Itu Baut JP?", "id": "Baut Kepala Bulat Obeng Plus." },
  { "en": "Apa Itu Baut JF?", "id": "Baut Kepala Rata Obeng Plus." },
  { "en": "Apa Itu Mur M3?", "id": "Pasangan Baut Ukuran Tiga Milimeter." },
  { "en": "Apa Fungsi Ring Plat?", "id": "Cincin Penguat Baut Mur." },
  { "en": "Apa Itu Kipas Angin Kotak?", "id": "Kipas Pendingin Panel Listrik." },
  { "en": "Apa Itu Grill Kipas?", "id": "Jaring Pelindung Baling-Baling Kipas." },
  { "en": "Apa Itu Kabel Power CPU?", "id": "Kabel Listrik Komputer Desktop." },
  { "en": "Apa Itu Kabel Power Laptop?", "id": "Kabel Listrik Adaptor Tiga Lubang." },
  { "en": "Apa Itu Kabel Power Angka 8?", "id": "Kabel Listrik Radio Dua Lubang." },
  { "en": "Apa Itu Adaptor 5 Volt?", "id": "Sumber Daya Lima Volt." },
  { "en": "Apa Itu Adaptor 9 Volt?", "id": "Sumber Daya Sembilan Volt." },
  { "en": "Apa Itu Adaptor 12 Volt?", "id": "Sumber Daya Dua Belas Volt." },
  { "en": "Apa Itu Jack DC Male?", "id": "Colokan Adaptor Jantan." },
  { "en": "Apa Itu Jack DC Female?", "id": "Lubang Colokan Adaptor Betina." },
  { "en": "Apa Itu Terminal Jepit Speaker?", "id": "Konektor Kabel Speaker Merah Hitam." },
  { "en": "Apa Itu Binding Post?", "id": "Terminal Putar Power Supply." },
  { "en": "Apa Itu Banana Plug?", "id": "Colokan Kabel Alat Ukur." },
  { "en": "Apa Itu Capit Buaya Besar?", "id": "Penjepit Kabel Aki Mobil." },
  { "en": "Apa Itu Capit Buaya Kecil?", "id": "Penjepit Kabel Rangkaian Elektronik." },
  { "en": "Apa Itu Fuse Holder?", "id": "Rumah Sekering Tabung Kaca." },
  { "en": "Apa Itu Sekering Batu?", "id": "Sekering Keramik Putih Tahan Panas." },
  { "en": "Apa Itu Sekering Tancap?", "id": "Sekering Pipih Untuk Mobil Motor." },
  { "en": "Apa Itu Sakelar Tarik?", "id": "Sakelar Lampu Plafon Tali." },
  { "en": "Apa Itu Sakelar Kaki?", "id": "Sakelar Injak Lampu Lantai." },
  { "en": "Apa Itu Lampu Sorot LED?", "id": "Lampu Tembak Halaman Luar." },
  { "en": "Apa Itu Lampu Jalan LED?", "id": "Lampu Penerangan Jalan Umum." },
  { "en": "Apa Itu Kapasitor Kipas 1.5uF?", "id": "Kapasitor Kotak Hitam Kipas Kecil." },
  { "en": "Apa Itu Kapasitor Kipas 2uF?", "id": "Kapasitor Kotak Hitam Kipas Sedang." },
  { "en": "Apa Itu Kapasitor Mesin Cuci?", "id": "Kapasitor Tabung Besar Dua Nilai." },
  { "en": "Apa Itu Motor Dinamo Tamiya?", "id": "Motor DC Mainan Kecepatan Tinggi." },
  { "en": "Apa Itu Gearbox Dinamo?", "id": "Rangkaian Roda Gigi Penurun Putaran." },
  { "en": "Apa Itu Pulley Motor?", "id": "Roda Alur Sabuk Penggerak." },
  { "en": "Apa Itu V-Belt Karet?", "id": "Sabuk Pemutar Pulley Motor." },
  { "en": "Apa Itu Bearing Motor?", "id": "Bantalan Bola As Poros Motor." },
  { "en": "Apa Itu Boshing Kipas?", "id": "Bantalan As Kipas Angin Biasa." },
  { "en": "Apa Itu As Kipas Angin?", "id": "Batang Besi Pemutar Baling-Baling." },
  { "en": "Apa Itu Spul Kipas Angin?", "id": "Gulungan Tembaga Motor Kipas." },
  { "en": "Apa Itu Thermofuse Kipas?", "id": "Pengaman Panas Gulungan Kipas." },
  { "en": "Apa Itu Sakelar Rotary Kipas?", "id": "Sakelar Putar Pengatur Kecepatan Kipas." },
  { "en": "Apa Itu Elemen Solder?", "id": "Kawat Pemanas Dalam Solder." },
  { "en": "Apa Itu Kabel Seterika?", "id": "Kabel Tahan Panas Lapis Kain." },
  { "en": "Apa Itu Steker Arde Bengkok?", "id": "Colokan Listrik Bentuk L." },
  { "en": "Apa Itu Stop Kontak Lantai?", "id": "Terminal Listrik Tanam Di Lantai." },
  { "en": "Apa Itu MCB Box?", "id": "Kotak Pelindung MCB Dinding." },
  { "en": "Apa Itu Rel MCB?", "id": "Besi Dudukan Pemasangan MCB." },
  { "en": "Apa Itu Lampu Indikator R?", "id": "Lampu Panel Fasa R Merah." },
  { "en": "Apa Itu Lampu Indikator S?", "id": "Lampu Panel Fasa S Kuning." },
  { "en": "Apa Itu Lampu Indikator T?", "id": "Lampu Panel Fasa T Hijau." },
  { "en": "Apa Itu Voltmeter Panel?", "id": "Alat Ukur Tegangan Di Box." },
  { "en": "Apa Itu Amperemeter Panel?", "id": "Alat Ukur Arus Di Box." },
  { "en": "Apa Itu Selector Switch Volt?", "id": "Sakelar Pemilih Tegangan Panel." },
  { "en": "Apa Itu Current Transformer Panel?", "id": "Sensor Arus Untuk Amperemeter Panel." },
  { "en": "Apa Itu Kabel Skun Ring?", "id": "Sepatu Kabel Bentuk Cincin." },
  { "en": "Apa Itu Kabel Skun Garpu?", "id": "Sepatu Kabel Bentuk Huruf U." },
  { "en": "Apa Itu Kabel Skun Pin?", "id": "Sepatu Kabel Bentuk Jarum." },
  { "en": "Apa Itu Tang Press Skun?", "id": "Alat Jepit Sepatu Kabel Hidrolik." },
  { "en": "Apa Itu Isolator Busbar?", "id": "Penyangga Batang Tembaga Panel." },
  { "en": "Apa Fungsi Gelang Toleransi Resistor?", "id": "Menunjukkan Batas Penyimpangan, Nilai Hambatan." },
  { "en": "Apa Fungsi Potensiometer Volume?", "id": "Mengatur Level Tegangan, Sinyal Audio." },
  { "en": "Apa Itu Resistor NTC?", "id": "Hambatan Turun, Jika Suhu Naik." },
  { "en": "Apa Itu Resistor PTC?", "id": "Hambatan Naik, Jika Suhu Naik." },
  { "en": "Apa Fungsi LDR Pada Lampu?", "id": "Sensor Cahaya, Otomatisasi Lampu Taman." },
  { "en": "Apa Efek Kapasitor Kembung?", "id": "Kapasitas Menurun, Dan Rangkaian Tidak Stabil." },
  { "en": "Apa Fungsi Dielektrik Kapasitor?", "id": "Penyekat Listrik, Antara Dua Plat." },
  { "en": "Apa Hubungan Jarak Plat Kapasitor?", "id": "Makin Dekat, Kapasitas Makin Besar." },
  { "en": "Apa Fungsi Kaki Basis Transistor?", "id": "Pengendali Aliran Arus, Kolektor Emitor." },
  { "en": "Apa Syarat Transistor Aktif?", "id": "Ada Arus Basis, Yang Cukup." },
  { "en": "Apa Itu Daerah Cut-Off Transistor?", "id": "Kondisi Transistor Mati, Atau Sakelar Terbuka." },
  { "en": "Apa Itu Daerah Saturasi Transistor?", "id": "Kondisi Transistor On Penuh, Sakelar Tertutup." },
  { "en": "Apa Fungsi Dioda Zener?", "id": "Penstabil Tegangan, Pada Nilai Tertentu." },
  { "en": "Apa Fungsi Dioda Schottky?", "id": "Penyearah Cepat, Dengan Drop Rendah." },
  { "en": "Apa Itu Anoda Pada Dioda?", "id": "Terminal Masukan, Arus Positif." },
  { "en": "Apa Itu Katoda Pada Dioda?", "id": "Terminal Keluaran, Menuju Negatif." },
  { "en": "Apa Fungsi Heatsink Transistor?", "id": "Membuang Panas, Agar Tidak Rusak." },
  { "en": "Apa Itu Thermal Paste?", "id": "Senyawa Penghantar Panas, Ke Heatsink." },
  { "en": "Apa Itu Relay Normally Open?", "id": "Kontak Terbuka, Saat Relay Mati." },
  { "en": "Apa Itu Relay Normally Closed?", "id": "Kontak Tertutup, Saat Relay Mati." },
  { "en": "Apa Fungsi Koil Pada Relay?", "id": "Pembangkit Magnet, Penarik Kontak Sakelar." },
  { "en": "Apa Itu Tegangan Induksi?", "id": "Tegangan Akibat, Perubahan Medan Magnet." },
  { "en": "Apa Fungsi Inti Trafo?", "id": "Jalur Fluks Magnet, Antar Kumparan." },
  { "en": "Apa Itu Trafo Center Tap?", "id": "Trafo Dengan, Titik Tengah Sekunder." },
  { "en": "Apa Fungsi Sekering Thermal?", "id": "Memutus Arus, Saat Suhu Berlebih." },
  { "en": "Apa Itu Sakelar Push-On?", "id": "Sakelar Bel, Nyambung Saat Ditekan." },
  { "en": "Apa Itu Sakelar Toggle?", "id": "Sakelar Tuas, Yang Mempertahankan Posisi." },
  { "en": "Apa Fungsi Selektor Multimeter?", "id": "Memilih Mode, Dan Batas Ukur." },
  { "en": "Apa Cara Mengukur Tegangan DC?", "id": "Probe Paralel, Merah Positif Hitam Negatif." },
  { "en": "Apa Cara Mengukur Arus DC?", "id": "Probe Seri, Memotong Jalur Rangkaian." },
  { "en": "Apa Itu Kalibrasi Ohm Meter?", "id": "Mengatur Nol, Sebelum Mengukur Hambatan." },
  { "en": "Apa Bahaya Mengukur Hambatan Bertegangan?", "id": "Multimeter Bisa Rusak, Atau Terbakar." },
  { "en": "Apa Itu Solder Yang Baik?", "id": "Hasil Mengkilap, Dan Menempel Kuat." },
  { "en": "Apa Itu Cold Solder Joint?", "id": "Solderan Retak, Atau Tidak Matang." },
  { "en": "Apa Fungsi Flux Solder?", "id": "Membersihkan Oksidasi, Memudahkan Timah Nempel." },
  { "en": "Apa Itu Penyedot Timah?", "id": "Alat Membersihkan, Sisa Timah Cair." },
  { "en": "Apa Itu PCB Single Layer?", "id": "Papan Rangkaian, Tembaga Satu Sisi." },
  { "en": "Apa Itu PCB Double Layer?", "id": "Papan Rangkaian, Tembaga Dua Sisi." },
  { "en": "Apa Itu Jalur VCC?", "id": "Jalur Sumber Tegangan, Positif Utama." },
  { "en": "Apa Itu Jalur Ground?", "id": "Jalur Referensi Nol, Atau Negatif." },
  { "en": "Apa Itu Breadboard?", "id": "Papan Rangkaian, Percobaan Tanpa Solder." },
  { "en": "Apa Itu Kabel Jumper?", "id": "Kabel Penghubung, Sementara Pada Breadboard." },
  { "en": "Apa Itu Tegangan AC?", "id": "Tegangan Bolak-Balik, Seperti PLN." },
  { "en": "Apa Itu Tegangan DC?", "id": "Tegangan Searah, Seperti Baterai." },
  { "en": "Apa Itu Frekuensi Listrik?", "id": "Jumlah Gelombang, Per Satu Detik." },
  { "en": "Apa Itu Periode Gelombang?", "id": "Waktu Untuk, Satu Gelombang Penuh." },
  { "en": "Apa Itu Amplitudo Tegangan?", "id": "Nilai Puncak, Simpangan Gelombang." },
  { "en": "Apa Itu Tegangan RMS?", "id": "Tegangan Efektif, Setara Panas DC." },
  { "en": "Apa Sumber Listrik Dinamis?", "id": "Generator, Dinamo, Atau Baterai." },
  { "en": "Apa Sumber Listrik Statis?", "id": "Gesekan Benda, Atau Petir." },
  { "en": "Apa Itu Muatan Positif?", "id": "Kekurangan Elektron, Pada Atom." },
  { "en": "Apa Itu Muatan Negatif?", "id": "Kelebihan Elektron, Pada Atom." },
  { "en": "Apa Itu Gaya Tolak Menolak?", "id": "Interaksi Antara, Dua Muatan Sejenis." },
  { "en": "Apa Itu Gaya Tarik Menarik?", "id": "Interaksi Antara, Dua Muatan Berbeda." },
  { "en": "Apa Itu Konduktor Listrik?", "id": "Bahan Yang, Mudah Mengalirkan Arus." },
  { "en": "Apa Itu Isolator Listrik?", "id": "Bahan Yang, Menahan Aliran Arus." },
  { "en": "Apa Itu Semikonduktor?", "id": "Bahan Antara, Konduktor Dan Isolator." },
  { "en": "Apa Contoh Bahan Semikonduktor?", "id": "Silikon, Germanium, Dan Gallium Arsenide." },
  { "en": "Apa Itu Arus Bocor?", "id": "Arus Kecil, Melalui Isolator Rusak." },
  { "en": "Apa Itu Short Circuit?", "id": "Hubungan Langsung, Fasa Dan Netral." },
  { "en": "Apa Itu Overload?", "id": "Beban Melebihi, Kapasitas Sumber Daya." },
  { "en": "Apa Fungsi MCB?", "id": "Memutus Arus, Saat Hubung Singkat." },
  { "en": "Apa Fungsi ELCB?", "id": "Memutus Arus, Saat Ada Kebocoran." },
  { "en": "Apa Itu Grounding Rumah?", "id": "Kabel Pengaman, Ditanam Ke Bumi." },
  { "en": "Apa Fungsi Kabel Arde?", "id": "Membuang Arus Liar, Ke Tanah." },
  { "en": "Apa Warna Kabel Arde?", "id": "Kuning, Dengan Garis Hijau." },
  { "en": "Apa Warna Kabel Netral?", "id": "Biru, Sesuai Standar PUIL." },
  { "en": "Apa Itu Stop Kontak Arde?", "id": "Stop Kontak, Dengan Terminal Ground." },
  { "en": "Apa Itu Steker Kaki Tiga?", "id": "Colokan Dengan, Pin Ground Pengaman." },
  { "en": "Apa Itu Baterai Primer?", "id": "Baterai Sekali Pakai, Tidak Dicas." },
  { "en": "Apa Itu Baterai Sekunder?", "id": "Baterai Isi Ulang, Rechargable." },
  { "en": "Apa Itu Kapasitas Baterai mAh?", "id": "Milli Ampere Hour, Daya Tampung." },
  { "en": "Apa Itu Rangkaian Seri Baterai?", "id": "Menambah Tegangan, Arus Tetap." },
  { "en": "Apa Itu Rangkaian Paralel Baterai?", "id": "Menambah Arus, Tegangan Tetap." },
  { "en": "Apa Itu Adaptor Trafo?", "id": "Catu Daya, Menggunakan Transformator Besi." },
  { "en": "Apa Itu Adaptor Switching?", "id": "Catu Daya, Ringan Efisiensi Tinggi." },
  { "en": "Apa Itu Inverter DC-AC?", "id": "Pengubah Aki, Menjadi Listrik PLN." },
  { "en": "Apa Itu Aki Kering?", "id": "Aki Bebas Perawatan, Valve Regulated." },
  { "en": "Apa Itu Aki Basah?", "id": "Aki Konvensional, Isi Air Zuur." },
  { "en": "Apa Itu Lampu Pijar?", "id": "Lampu Filamen, Menghasilkan Panas." },
  { "en": "Apa Itu Lampu Neon?", "id": "Lampu Tabung Gas, Cahaya Putih." },
  { "en": "Apa Satuan Intensitas Cahaya?", "id": "Candela." },
  { "en": "Apa Satuan Fluks Cahaya?", "id": "Lumen." },
  { "en": "Apa Itu Watt Hour?", "id": "Satuan Energi, Tagihan Listrik." },
  { "en": "Apa Itu Kwh Meter?", "id": "Alat Hitung, Pemakaian Listrik Rumah." },
  { "en": "Apa Itu Listrik Prabayar?", "id": "Sistem Token, Bayar Di Depan." },
  { "en": "Apa Itu Listrik Pascabayar?", "id": "Sistem Meteran, Bayar Bulanan." },
  { "en": "Apa Itu MCB Meteran?", "id": "Pembatas Daya Utama, Milik PLN." },
  { "en": "Apa Itu Segel Meteran?", "id": "Tanda Pengaman, Anti Modifikasi." },
  { "en": "Apa Itu Obeng Tespen?", "id": "Alat Deteksi, Fasa Tegangan AC." },
  { "en": "Apa Indikasi Tespen Nyala?", "id": "Ada Tegangan, Pada Kabel Tersebut." },
  { "en": "Apa Itu Tang Kombinasi?", "id": "Alat Jepit, Dan Potong Kabel." },
  { "en": "Apa Itu Tang Kupas?", "id": "Alat Mengupas, Kulit Isolasi Kabel." },
  { "en": "Apa Itu Isolasi PVC?", "id": "Selotip Listrik, Pembungkus Sambungan." },
  { "en": "Apa Itu Lasdop Sambungan?", "id": "Penutup Sambungan, Kabel Instalasi." },
  { "en": "Apa Itu Medan Magnet?", "id": "Area Di Sekitar Magnet." },
  { "en": "Apa Arah Garis Gaya Magnet?", "id": "Keluar Utara, Masuk Selatan." },
  { "en": "Apa Itu Elektromagnet?", "id": "Magnet Dari Aliran Listrik." },
  { "en": "Apa Itu Inti Besi Lunak?", "id": "Bahan Penguat Medan Magnet." },
  { "en": "Apa Itu Relai Elektromagnetik?", "id": "Sakelar Yang Digerakkan Magnet." },
  { "en": "Apa Itu Bel Listrik?", "id": "Alat Penghasil Suara Magnetik." },
  { "en": "Apa Itu Gaya Lorentz?", "id": "Gaya Pada Kawat Berarus." },
  { "en": "Apa Aturan Tangan Kanan?", "id": "Menentukan Arah Medan Magnet." },
  { "en": "Apa Aturan Tangan Kiri Fleming?", "id": "Menentukan Arah Gaya Motor." },
  { "en": "Apa Itu Induksi Elektromagnetik?", "id": "Listrik Dari Perubahan Magnet." },
  { "en": "Apa Itu GGL Induksi?", "id": "Beda Potensial Akibat Induksi." },
  { "en": "Apa Itu Hukum Faraday?", "id": "GGL Sebanding Perubahan Fluks." },
  { "en": "Apa Itu Hukum Lenz?", "id": "Arah Induksi Melawan Penyebab." },
  { "en": "Apa Itu Generator AC?", "id": "Pembangkit Listrik Bolak-Balik." },
  { "en": "Apa Itu Generator DC?", "id": "Pembangkit Listrik Searah." },
  { "en": "Apa Itu Dinamo Sepeda?", "id": "Generator Kecil Tenaga Putar." },
  { "en": "Apa Itu Transformator Ideal?", "id": "Trafo Tanpa Rugi Daya." },
  { "en": "Apa Rumus Tegangan Trafo?", "id": "Vp / Vs = Np / Ns." },
  { "en": "Apa Rumus Arus Trafo?", "id": "Ip / Is = Ns / Np." },
  { "en": "Apa Itu Efisiensi Trafo?", "id": "Perbandingan Daya Keluar Masuk." },
  { "en": "Apa Itu Rugi Inti Trafo?", "id": "Panas Akibat Arus Eddy." },
  { "en": "Apa Itu Arus Eddy?", "id": "Arus Putar Dalam Besi." },
  { "en": "Apa Cara Mengurangi Arus Eddy?", "id": "Menggunakan Inti Besi Berlapis." },
  { "en": "Apa Itu Tegangan Puncak?", "id": "Nilai Tertinggi Gelombang AC." },
  { "en": "Apa Itu Tegangan Efektif?", "id": "Nilai Setara Panas DC." },
  { "en": "Apa Rumus Tegangan Maksimum?", "id": "Vm = Veff x Akar Dua." },
  { "en": "Apa Itu Frekuensi Gelombang?", "id": "Banyaknya Gelombang Per Detik." },
  { "en": "Apa Itu Periode Gelombang?", "id": "Waktu Satu Gelombang Penuh." },
  { "en": "Apa Hubungan Frekuensi Dan Periode?", "id": "Berbanding Terbalik." },
  { "en": "Apa Itu Fase Gelombang?", "id": "Posisi Sudut Suatu Gelombang." },
  { "en": "Apa Itu Beda Fase?", "id": "Selisih Sudut Dua Gelombang." },
  { "en": "Apa Itu Rangkaian Resistif Murni?", "id": "Hanya Mengandung Hambatan Ohm." },
  { "en": "Apa Sifat Arus Rangkaian Resistif?", "id": "Sephasa Dengan Tegangan." },
  { "en": "Apa Itu Rangkaian Induktif Murni?", "id": "Hanya Mengandung Induktor." },
  { "en": "Apa Sifat Arus Rangkaian Induktif?", "id": "Tertinggal 90 Derajat." },
  { "en": "Apa Itu Rangkaian Kapasitif Murni?", "id": "Hanya Mengandung Kapasitor." },
  { "en": "Apa Sifat Arus Rangkaian Kapasitif?", "id": "Mendahului 90 Derajat." },
  { "en": "Apa Itu Reaktansi Induktif?", "id": "Hambatan Induktor Arus AC." },
  { "en": "Apa Itu Reaktansi Kapasitif?", "id": "Hambatan Kapasitor Arus AC." },
  { "en": "Apa Itu Impedansi?", "id": "Hambatan Total Rangkaian AC." },
  { "en": "Apa Rumus Impedansi RL Seri?", "id": "Z = Akar (R Kuadrat + XL Kuadrat)." },
  { "en": "Apa Itu Resonansi Listrik?", "id": "Reaktansi Induktif Sama Kapasitif." },
  { "en": "Apa Sifat Rangkaian Resonansi Seri?", "id": "Impedansi Minimum Arus Maksimum." },
  { "en": "Apa Itu Faktor Daya?", "id": "Cosinus Sudut Fase." },
  { "en": "Apa Itu Daya Nyata?", "id": "Daya Yang Menjadi Kerja." },
  { "en": "Apa Itu Daya Semu?", "id": "Daya Total Volt Ampere." },
  { "en": "Apa Itu Daya Reaktif?", "id": "Daya Bolak-Balik Komponen." },
  { "en": "Apa Itu Segitiga Daya?", "id": "Grafik Hubungan Tiga Daya." },
  { "en": "Apa Itu Perbaikan Faktor Daya?", "id": "Menambah Kapasitor Paralel." },
  { "en": "Apa Fungsi Kapasitor Bank?", "id": "Memperbaiki Faktor Daya Industri." },
  { "en": "Apa Itu Semikonduktor Tipe N?", "id": "Kelebihan Elektron Negatif." },
  { "en": "Apa Itu Semikonduktor Tipe P?", "id": "Kelebihan Hole Positif." },
  { "en": "Apa Itu Sambungan PN?", "id": "Pertemuan Tipe P Dan N." },
  { "en": "Apa Itu Bias Maju?", "id": "Anoda Positif, Katoda Negatif." },
  { "en": "Apa Itu Bias Mundur?", "id": "Anoda Negatif, Katoda Positif." },
  { "en": "Apa Itu Tegangan Breakdown?", "id": "Tegangan Tembus Bias Mundur." },
  { "en": "Apa Itu Dioda Zener?", "id": "Penstabil Tegangan Saat Mundur." },
  { "en": "Apa Itu Transistor Bipolar?", "id": "Penguat Arus Tiga Kaki." },
  { "en": "Apa Fungsi Kaki Basis?", "id": "Mengendalikan Arus Kolektor." },
  { "en": "Apa Itu Penguatan Arus Beta?", "id": "Perbandingan Arus Kolektor Basis." },
  { "en": "Apa Itu Transistor Sebagai Sakelar?", "id": "Operasi Di Daerah Saturasi." },
  { "en": "Apa Itu Transistor Sebagai Penguat?", "id": "Operasi Di Daerah Aktif." },
  { "en": "Apa Itu IC Op-Amp?", "id": "Penguat Operasional Terpadu." },
  { "en": "Apa Itu Input Inverting?", "id": "Masukan Pembalik Fasa." },
  { "en": "Apa Itu Input Non-Inverting?", "id": "Masukan Tanpa Pembalik Fasa." },
  { "en": "Apa Itu Feedback Negatif?", "id": "Umpan Balik Penstabil Penguatan." },
  { "en": "Apa Itu Gerbang Logika?", "id": "Penyusun Rangkaian Digital." },
  { "en": "Apa Itu Gerbang AND?", "id": "Output 1 Jika Semua 1." },
  { "en": "Apa Itu Gerbang OR?", "id": "Output 1 Jika Ada 1." },
  { "en": "Apa Itu Gerbang NOT?", "id": "Pembalik Kondisi Input." },
  { "en": "Apa Itu Tabel Kebenaran?", "id": "Daftar Kondisi Input Output." },
  { "en": "Apa Itu Sistem Biner?", "id": "Bilangan Berbasis Dua." },
  { "en": "Apa Itu Bit Dalam Digital?", "id": "Satu Digit Biner." },
  { "en": "Apa Itu Byte Dalam Digital?", "id": "Kumpulan Delapan Bit." },
  { "en": "Apa Itu Alat Ukur LCR?", "id": "Pengukur Induktansi, Kapasitansi, Resistansi." },
  { "en": "Apa Itu Oskiloskop?", "id": "Alat Melihat Bentuk Sinyal." },
  { "en": "Apa Itu Frekuensi Meter?", "id": "Alat Penghitung Frekuensi." },
  { "en": "Apa Itu Audio Generator?", "id": "Pembangkit Sinyal Suara." },
  { "en": "Apa Itu Power Supply?", "id": "Penyedia Tegangan DC." },
  { "en": "Apa Itu Sekering Otomatis?", "id": "MCB Yang Bisa Direset." },
  { "en": "Apa Tahanan Grounding Yang Baik?", "id": "Di Bawah Lima Ohm." },
  { "en": "Apa Itu Kabel NYA?", "id": "Kabel Tunggal Isolasi PVC." },
  { "en": "Apa Itu Kabel NYM?", "id": "Kabel Putih Isi Tembaga." },
  { "en": "Apa Itu Kabel NYY?", "id": "Kabel Hitam Tanam Tanah." },
  { "en": "Apa Itu Isolator Pin?", "id": "Penyangga Kabel Di Tiang." },
  { "en": "Apa Itu Tiang Listrik?", "id": "Penopang Kabel Distribusi." },
  { "en": "Apa Itu Gardu Distribusi?", "id": "Tempat Trafo Penurun Tegangan." },
  { "en": "Apa Itu Tegangan Menengah?", "id": "Tegangan 20 Kilo Volt." },
  { "en": "Apa Itu Tegangan Rendah?", "id": "Tegangan 220 Atau 380 Volt." },
  { "en": "Apa Itu Kwh Meter Analog?", "id": "Meteran Piringan Berputar." },
  { "en": "Apa Itu Kwh Meter Digital?", "id": "Meteran Layar LCD." },
  { "en": "Apa Itu MCB 2A?", "id": "Pembatas Daya 450 VA." },
  { "en": "Apa Itu MCB 4A?", "id": "Pembatas Daya 900 VA." },
  { "en": "Apa Itu MCB 6A?", "id": "Pembatas Daya 1300 VA." },
  { "en": "Apa Itu MCB 10A?", "id": "Pembatas Daya 2200 VA." },
  { "en": "Apa Itu MCB 16A?", "id": "Pembatas Daya 3500 VA." },
  { "en": "Apa Itu MCB 20A?", "id": "Pembatas Daya 4400 VA." },
  { "en": "Apa Fungsi Kapasitor Keramik?", "id": "Menyaring Gangguan Frekuensi Tinggi." },
  { "en": "Apa Fungsi Kapasitor Mylar?", "id": "Kapasitor Stabil Tegangan Menengah." },
  { "en": "Apa Itu Kapasitor Non-Polar?", "id": "Kapasitor Tanpa Kutub Positif Negatif." },
  { "en": "Apa Itu Kapasitor Polar?", "id": "Kapasitor Dengan Kutub Positif Negatif." },
  { "en": "Apa Bahaya Membalik Polaritas Elco?", "id": "Kapasitor Bisa Meledak Atau Bocor." },
  { "en": "Apa Fungsi Resistor Pull-Up?", "id": "Menjaga Sinyal Tetap High." },
  { "en": "Apa Fungsi Resistor Pull-Down?", "id": "Menjaga Sinyal Tetap Low." },
  { "en": "Apa Fungsi Dioda Bridge?", "id": "Mengubah AC Menjadi DC Penuh." },
  { "en": "Apa Fungsi Filter Induktor?", "id": "Meredam Perubahan Arus Mendadak." },
  { "en": "Apa Fungsi Ferit Bead?", "id": "Meredam Noise Frekuensi Tinggi Kabel." },
  { "en": "Apa Itu Transistor Darlington?", "id": "Dua Transistor, Penguatan Ganda." },
  { "en": "Apa Itu Transistor Mosfet?", "id": "Sakelar Elektronik Efisiensi Tinggi." },
  { "en": "Apa Kaki Mosfet?", "id": "Gate, Drain, Dan Source." },
  { "en": "Apa Fungsi Gate Mosfet?", "id": "Pemicu Sakelar Membuka Menutup." },
  { "en": "Apa Itu IC Logika?", "id": "Chip Berisi Gerbang Logika Digital." },
  { "en": "Apa Itu IC Mikrokontroler?", "id": "Komputer Kecil Dalam Satu Chip." },
  { "en": "Apa Itu IC Memory?", "id": "Chip Penyimpan Data Digital." },
  { "en": "Apa Fungsi Kristal Osilator?", "id": "Pembangkit Detak Frekuensi Stabil." },
  { "en": "Apa Satuan Nilai Kristal?", "id": "Megahertz." },
  { "en": "Apa Itu Relay 5 Pin?", "id": "Relay Dengan Satu Kontak Tukar." },
  { "en": "Apa Itu Relay 8 Pin?", "id": "Relay Dengan Dua Kontak Tukar." },
  { "en": "Apa Fungsi Soket Relay?", "id": "Memudahkan Penggantian Relay Rusak." },
  { "en": "Apa Itu Kabel Coaxial?", "id": "Kabel Antena Dengan Pelindung Ground." },
  { "en": "Apa Itu Kabel UTP?", "id": "Kabel Jaringan Komputer Pilin." },
  { "en": "Apa Kelebihan Kabel Serabut?", "id": "Fleksibel, Mudah Ditekuk." },
  { "en": "Apa Itu Kabel Tunggal Pejal?", "id": "Kabel Isi Satu Kawat Keras." },
  { "en": "Apa Kelebihan Kabel Tunggal?", "id": "Kuat, Cocok Instalasi Tetap." },
  { "en": "Apa Itu Konektor BNC?", "id": "Konektor Kabel Kamera CCTV." },
  { "en": "Apa Itu Konektor RCA?", "id": "Konektor Kabel Audio Video." },
  { "en": "Apa Itu Jack Audio 3.5mm?", "id": "Colokan Headset Standar." },
  { "en": "Apa Itu Jack DC?", "id": "Colokan Power Adaptor." },
  { "en": "Apa Itu Terminal Blok?", "id": "Penyambung Kabel Sistem Baut." },
  { "en": "Apa Itu Lasdop?", "id": "Tutup Sambungan Kabel Putar." },
  { "en": "Apa Itu Isolasi Bakar?", "id": "Pelindung Sambungan Yang Mengkerut." },
  { "en": "Apa Cara Memanaskan Isolasi Bakar?", "id": "Menggunakan Korek Atau Heat Gun." },
  { "en": "Apa Itu Solder Pasta?", "id": "Timah Cair Untuk Komponen SMD." },
  { "en": "Apa Itu Flux Cair?", "id": "Cairan Pembersih Papan PCB." },
  { "en": "Apa Itu Thinner?", "id": "Cairan Pembersih Sisa Flux." },
  { "en": "Apa Itu Multimeter True RMS?", "id": "Alat Ukur Akurat Gelombang Cacat." },
  { "en": "Apa Itu Clamp Meter?", "id": "Tang Ukur Arus Tanpa Potong." },
  { "en": "Apa Itu Tespen Non-Kontak?", "id": "Deteksi Listrik Tanpa Sentuh Kabel." },
  { "en": "Apa Itu Osiloskop?", "id": "Alat Melihat Bentuk Gelombang Listrik." },
  { "en": "Apa Itu Function Generator?", "id": "Pembangkit Sinyal Gelombang Uji." },
  { "en": "Apa Itu Power Supply Variabel?", "id": "Catu Daya Tegangan Bisa Diubah." },
  { "en": "Apa Itu Dummy Load?", "id": "Beban Tiruan Untuk Pengujian." },
  { "en": "Apa Itu Beban Resistif?", "id": "Beban Pemanas Atau Lampu Pijar." },
  { "en": "Apa Itu Beban Induktif?", "id": "Beban Motor, Trafo, Atau Kumparan." },
  { "en": "Apa Itu Beban Kapasitif?", "id": "Beban Kapasitor Bank." },
  { "en": "Apa Sifat Arus Beban Induktif?", "id": "Arus Tertinggal Dari Tegangan." },
  { "en": "Apa Sifat Arus Beban Kapasitif?", "id": "Arus Mendahului Tegangan." },
  { "en": "Apa Itu Faktor Daya Buruk?", "id": "Nilai Cos Phi Jauh Dari Satu." },
  { "en": "Apa Akibat Faktor Daya Buruk?", "id": "Arus Naik, Kabel Menjadi Panas." },
  { "en": "Apa Itu Tegangan Kejut?", "id": "Lonjakan Tegangan Sesaat Tinggi." },
  { "en": "Apa Penyebab Tegangan Kejut?", "id": "Petir Atau Switching Beban Besar." },
  { "en": "Apa Itu Arrester?", "id": "Pengaman Anti Petir." },
  { "en": "Apa Itu Grounding?", "id": "Pentanahan Titik Netral Atau Body." },
  { "en": "Apa Fungsi Kabel Arde?", "id": "Membuang Arus Bocor Ke Tanah." },
  { "en": "Apa Tahanan Grounding Yang Baik?", "id": "Maksimal Lima Ohm." },
  { "en": "Apa Itu Megger Test?", "id": "Ukur Tahanan Isolasi Kabel." },
  { "en": "Apa Itu Earth Tester?", "id": "Ukur Tahanan Tanah." },
  { "en": "Apa Itu Phase Sequence?", "id": "Urutan Fasa R S T." },
  { "en": "Apa Akibat Salah Urutan Fasa?", "id": "Putaran Motor Terbalik." },
  { "en": "Apa Itu Panel Listrik?", "id": "Kotak Pembagi Dan Pengaman Listrik." },
  { "en": "Apa Itu Busbar Panel?", "id": "Plat Tembaga Penghantar Arus Besar." },
  { "en": "Apa Itu Pilot Lamp?", "id": "Lampu Indikator Status Panel." },
  { "en": "Apa Itu Push Button Start?", "id": "Tombol Hijau Menyalakan Mesin." },
  { "en": "Apa Itu Push Button Stop?", "id": "Tombol Merah Mematikan Mesin." },
  { "en": "Apa Itu Emergency Stop?", "id": "Tombol Darurat Penghenti Total." },
  { "en": "Apa Itu Kontaktor?", "id": "Sakelar Magnetik Daya Besar." },
  { "en": "Apa Itu Thermal Overload?", "id": "Pengaman Motor Saat Panas Lebih." },
  { "en": "Apa Itu Timer Delay Relay?", "id": "Sakelar Penunda Waktu." },
  { "en": "Apa Itu MCB 3 Fasa?", "id": "Pengaman Listrik Tiga Jalur." },
  { "en": "Apa Itu Kabel NYFGBY?", "id": "Kabel Tanah Lapis Baja." },
  { "en": "Apa Itu Kabel Twisted?", "id": "Kabel Pilin Tiang Listrik." },
  { "en": "Apa Itu Trafo Distribusi?", "id": "Penurun Tegangan Di Tiang." },
  { "en": "Apa Tegangan Menengah PLN?", "id": "20 Kilo Volt." },
  { "en": "Apa Tegangan Rendah PLN?", "id": "220 Volt Dan 380 Volt." },
  { "en": "Apa Itu Gardu Beton?", "id": "Rumah Trafo Tembok." },
  { "en": "Apa Itu Gardu Tiang?", "id": "Trafo Yang Digantung Di Tiang." },
  { "en": "Apa Itu Fuse Cut Out?", "id": "Sekering Tabung Di Tiang." },
  { "en": "Apa Fungsi Fuse Cut Out?", "id": "Melindungi Trafo Dari Arus Lebih." },
  { "en": "Apa Itu Isolator Tumpu?", "id": "Penyangga Kabel Di Atas Tiang." },
  { "en": "Apa Itu Isolator Tarik?", "id": "Penahan Tarikan Kabel Di Ujung." },
  { "en": "Apa Itu Kwh Meter Prabayar?", "id": "Meteran Listrik Pakai Token." },
  { "en": "Apa Itu Kwh Meter Pascabayar?", "id": "Meteran Listrik Bayar Bulanan." },
  { "en": "Apa Itu Token Listrik?", "id": "20 Digit Kode Isi Ulang." },
  { "en": "Apa Itu MCB Meteran?", "id": "Pembatas Daya Utama Rumah." },
  { "en": "Apa Itu Segel Timah?", "id": "Pengaman Meteran Agar Tidak Dibuka." },
  { "en": "Apa Itu Pencurian Listrik?", "id": "Mengambil Arus Tanpa Melalui Meter." },
  { "en": "Apa Sanksi Mencuri Listrik?", "id": "Denda Besar Dan Pemutusan." },
  { "en": "Apa Itu Korsleting?", "id": "Hubungan Pendek Fasa Netral." },
  { "en": "Apa Tanda Kabel Panas?", "id": "Isolasi Meleleh Dan Bau Hangus." },
  { "en": "Apa Penyebab Kabel Panas?", "id": "Ukuran Kabel Terlalu Kecil." },
  { "en": "Apa Itu Steker Kaki Tiga?", "id": "Colokan Listrik Dengan Ground." },
  { "en": "Apa Itu Stop Kontak Arde?", "id": "Lubang Listrik Dengan Ground." },
  { "en": "Apa Itu Fitting Lampu?", "id": "Dudukan Untuk Memasang Bohlam." },
  { "en": "Apa Itu Sakelar Ganda?", "id": "Dua Tombol Dalam Satu Kotak." },
  { "en": "Apa Itu Probe Multimeter?", "id": "Kabel Ukur Merah Dan Hitam." },
  { "en": "Apa Itu Capit Buaya?", "id": "Penjepit Kabel Sementara Gigi Buaya." },
  { "en": "Apa Itu Banana Plug?", "id": "Colokan Kabel Alat Ukur Standar." },
  { "en": "Apa Itu Binding Post?", "id": "Terminal Kabel Power Supply." },
  { "en": "Apa Itu Dip Switch?", "id": "Barisan Sakelar Kecil Pada PCB." },
  { "en": "Apa Itu Tact Switch?", "id": "Tombol Tekan Kecil Pada PCB." },
  { "en": "Apa Itu Sakelar Geser?", "id": "Sakelar Geser Kiri Kanan." },
  { "en": "Apa Itu Reed Switch?", "id": "Sakelar Aktif Oleh Medan Magnet." },
  { "en": "Apa Itu Mercury Switch?", "id": "Sakelar Miring Berisi Air Raksa." },
  { "en": "Apa Itu Vibration Switch?", "id": "Sakelar Deteksi Getaran." },
  { "en": "Apa Itu Tilt Switch?", "id": "Sakelar Deteksi Kemiringan Benda." },
  { "en": "Apa Itu Float Switch?", "id": "Sakelar Pelampung Level Air." },
  { "en": "Apa Itu Pressure Switch?", "id": "Sakelar Deteksi Tekanan Udara Air." },
  { "en": "Apa Itu Thermostat Switch?", "id": "Sakelar Otomatis Suhu Panas." },
  { "en": "Apa Itu Sekering Tabung Kaca?", "id": "Sekering Transparan Alat Elektronik." },
  { "en": "Apa Itu Sekering Keramik?", "id": "Sekering Tabung Putih Tahan Panas." },
  { "en": "Apa Itu Sekering Tancap?", "id": "Sekering Pipih Mobil Motor." },
  { "en": "Apa Itu Fuse Holder?", "id": "Rumah Dudukan Sekering." },
  { "en": "Apa Itu Circuit Breaker?", "id": "Pemutus Sirkuit Otomatis." },
  { "en": "Apa Itu Residual Current Device?", "id": "Pemutus Arus Sisa Bocor." },
  { "en": "Apa Itu Surge Protector?", "id": "Pelindung Lonjakan Tegangan Tinggi." },
  { "en": "Apa Itu Penangkal Petir?", "id": "Batang Logam Pelindung Atap." },
  { "en": "Apa Itu Klem Grounding?", "id": "Penjepit Kabel Ke Batang Arde." },
  { "en": "Apa Itu Cable Tray?", "id": "Rak Penyangga Kabel Gedung." },
  { "en": "Apa Itu Cable Duct?", "id": "Saluran Kabel Tertutup Plastik." },
  { "en": "Apa Itu Pipa Conduit?", "id": "Pipa Pelindung Kabel Instalasi." },
  { "en": "Apa Itu Junction Box?", "id": "Kotak Percabangan Kabel Listrik." },
  { "en": "Apa Itu Terminal Strip?", "id": "Barisan Terminal Sambungan Kabel." },
  { "en": "Apa Itu Lasdop Putar?", "id": "Tutup Sambungan Kabel Instalasi." },
  { "en": "Apa Itu Electrical Tape?", "id": "Selotip Isolasi Kabel Listrik." },
  { "en": "Apa Itu Rubber Tape?", "id": "Selotip Karet Menyatu Sendiri." },
  { "en": "Apa Itu Heat Shrink?", "id": "Selongsong Bakar Pelindung Sambungan." },
  { "en": "Apa Itu Cable Tie?", "id": "Tali Pengikat Kabel Plastik." },
  { "en": "Apa Itu Cable Gland?", "id": "Pengunci Kabel Masuk Panel." },
  { "en": "Apa Itu Strain Relief?", "id": "Penahan Tarikan Kabel Alat." },
  { "en": "Apa Itu Grommet Karet?", "id": "Cincin Pelindung Lubang Kabel." },
  { "en": "Apa Itu Solder Sucker?", "id": "Pompa Penyedot Timah Cair." },
  { "en": "Apa Itu Flux Paste?", "id": "Pasta Pembersih Solder Oksidasi." },
  { "en": "Apa Itu Timah Rosin Core?", "id": "Timah Berisi Flux Rosin." },
  { "en": "Apa Itu Timah Lead Free?", "id": "Timah Solder Tanpa Timbal." },
  { "en": "Apa Itu Soldering Station?", "id": "Alat Solder Suhu Terkontrol." },
  { "en": "Apa Itu Hot Air Gun?", "id": "Pemanas Udara Untuk Komponen SMD." },
  { "en": "Apa Itu Desoldering Station?", "id": "Alat Sedot Timah Vakum Listrik." },
  { "en": "Apa Itu Penjepit PCB?", "id": "Alat Pemegang Papan Rangkaian." },
  { "en": "Apa Itu Lampu Pembesar?", "id": "Lampu Meja Kaca Pembesar." },
  { "en": "Apa Itu Matras ESD?", "id": "Alas Meja Anti Listrik Statis." },
  { "en": "Apa Itu Gelang ESD?", "id": "Gelang Anti Listrik Statis." },
  { "en": "Apa Itu Penyedot Asap Solder?", "id": "Kipas Filter Asap Beracun." },
  { "en": "Apa Itu Component Tester?", "id": "Alat Uji Jenis Komponen." },
  { "en": "Apa Itu LCR Meter?", "id": "Pengukur Induktansi Kapasitansi Resistansi." },
  { "en": "Apa Itu ESR Meter?", "id": "Pengukur Hambatan Seri Kapasitor." },
  { "en": "Apa Itu Frequency Counter?", "id": "Alat Penghitung Frekuensi Sinyal." },
  { "en": "Apa Itu Logic Probe?", "id": "Alat Cek Logika High Low." },
  { "en": "Apa Itu Signal Injector?", "id": "Alat Suntik Sinyal Audio." },
  { "en": "Apa Itu Signal Tracer?", "id": "Alat Lacak Jalur Audio." },
  { "en": "Apa Itu Trafo Isolasi?", "id": "Trafo Pemisah Ground Listrik." },
  { "en": "Apa Itu Variac?", "id": "Trafo Tegangan Variabel AC." },
  { "en": "Apa Itu Power Analyzer?", "id": "Analisis Kualitas Daya Listrik." },
  { "en": "Apa Itu Thermal Camera?", "id": "Kamera Deteksi Panas Komponen." },
  { "en": "Apa Itu Clamp Meter?", "id": "Tang Ukur Arus AC DC." },
  { "en": "Apa Itu Megger Test?", "id": "Alat Ukur Tahanan Isolasi." },
  { "en": "Apa Itu Earth Tester?", "id": "Alat Ukur Tahanan Tanah." },
  { "en": "Apa Itu Phase Rotation Meter?", "id": "Alat Cek Urutan Fasa." },
  { "en": "Apa Itu Lux Meter?", "id": "Alat Ukur Intensitas Cahaya." },
  { "en": "Apa Itu Sound Level Meter?", "id": "Alat Ukur Kebisingan Suara." },
  { "en": "Apa Itu Anemometer?", "id": "Alat Ukur Kecepatan Angin." },
  { "en": "Apa Itu Tachometer?", "id": "Alat Ukur Kecepatan Putaran." },
  { "en": "Apa Itu Termometer Inframerah?", "id": "Alat Ukur Suhu Tanpa Sentuh." },
  { "en": "Apa Itu Hygrometer?", "id": "Alat Ukur Kelembapan Udara." },
  { "en": "Apa Itu Kabel DVI?", "id": "Kabel Video Digital Komputer." },
  { "en": "Apa Itu Kabel Ethernet?", "id": "Kabel Jaringan Komputer LAN." },
  { "en": "Apa Itu Konektor RJ45?", "id": "Kepala Konektor Kabel LAN." },
  { "en": "Apa Itu Tang Crimping RJ45?", "id": "Tang Pasang Konektor LAN." },
  { "en": "Apa Itu LAN Tester?", "id": "Alat Cek Sambungan Kabel LAN." },
  { "en": "Apa Itu Modul Step Up?", "id": "Modul Penaik Tegangan DC." },
  { "en": "Apa Itu Modul Step Down?", "id": "Modul Penurun Tegangan DC." },
  { "en": "Apa Itu Modul Charger Baterai?", "id": "Modul Pengisi Baterai Lithium." },
  { "en": "Apa Itu Sensor PIR?", "id": "Sensor Gerak Inframerah Pasif." },
  { "en": "Apa Itu Sensor Ultrasonik?", "id": "Sensor Jarak Gelombang Suara." },
  { "en": "Apa Itu Sensor Suhu LM35?", "id": "Sensor Suhu Analog Presisi." },
  { "en": "Apa Itu Sensor Cahaya LDR?", "id": "Resistor Peka Terhadap Cahaya." },
  { "en": "Apa Itu Sensor Gas MQ?", "id": "Sensor Deteksi Kebocoran Gas." },
  { "en": "Apa Itu Sensor Hujan?", "id": "Sensor Deteksi Tetesan Air." },
  { "en": "Apa Itu Sensor Soil Moisture?", "id": "Sensor Kelembapan Tanah Tanaman." },
  { "en": "Apa Itu Motor Servo?", "id": "Motor Dengan Kendali Sudut." },
  { "en": "Apa Itu Motor Stepper?", "id": "Motor Berputar Per Langkah." },
  { "en": "Apa Itu Driver Motor?", "id": "Modul Pengendali Putaran Motor." },
  { "en": "Apa Itu PWM Controller?", "id": "Pengatur Kecepatan Motor DC." },
  { "en": "Apa Itu Resistor 100K?", "id": "Hambatan Seratus Ribu Ohm." },
  { "en": "Apa Itu Resistor 220K?", "id": "Hambatan Dua Ratus Dua Puluh Ribu." },
  { "en": "Apa Itu Resistor 470K?", "id": "Hambatan Empat Ratus Tujuh Puluh Ribu." },
  { "en": "Apa Itu Resistor 1M?", "id": "Hambatan Satu Juta Ohm." },
  { "en": "Apa Itu Resistor 10M?", "id": "Hambatan Sepuluh Juta Ohm." },
  { "en": "Apa Itu Kapasitor 1uF?", "id": "Kapasitor Satu Mikro Farad." },
  { "en": "Apa Itu Kapasitor 2.2uF?", "id": "Kapasitor Dua Koma Dua Mikro." },
  { "en": "Apa Itu Kapasitor 4.7uF?", "id": "Kapasitor Empat Koma Tujuh Mikro." },
  { "en": "Apa Itu Kapasitor 10uF?", "id": "Kapasitor Sepuluh Mikro Farad." },
  { "en": "Apa Itu Kapasitor 22uF?", "id": "Kapasitor Dua Puluh Dua Mikro." },
  { "en": "Apa Itu Kapasitor 33uF?", "id": "Kapasitor Tiga Puluh Tiga Mikro." },
  { "en": "Apa Itu Kapasitor 47uF?", "id": "Kapasitor Empat Puluh Tujuh Mikro." },
  { "en": "Apa Itu Kapasitor 100uF?", "id": "Kapasitor Seratus Mikro Farad." },
  { "en": "Apa Itu Kapasitor 220uF?", "id": "Kapasitor Dua Ratus Dua Puluh Mikro." },
  { "en": "Apa Itu Kapasitor 330uF?", "id": "Kapasitor Tiga Ratus Tiga Puluh Mikro." },
  { "en": "Apa Itu Kapasitor 470uF?", "id": "Kapasitor Empat Ratus Tujuh Puluh Mikro." },
  { "en": "Apa Itu Kapasitor 1000uF?", "id": "Kapasitor Seribu Mikro Farad." },
  { "en": "Apa Itu Kapasitor 2200uF?", "id": "Kapasitor Dua Ribu Dua Ratus Mikro." },
  { "en": "Apa Itu Kapasitor 3300uF?", "id": "Kapasitor Tiga Ribu Tiga Ratus Mikro." },
  { "en": "Apa Itu Kapasitor 4700uF?", "id": "Kapasitor Empat Ribu Tujuh Ratus Mikro." },
  { "en": "Apa Output Gerbang AND 0 0?", "id": "Output Nol." },
  { "en": "Apa Output Gerbang AND 0 1?", "id": "Output Nol." },
  { "en": "Apa Output Gerbang AND 1 0?", "id": "Output Nol." },
  { "en": "Apa Output Gerbang AND 1 1?", "id": "Output Satu." },
  { "en": "Apa Output Gerbang OR 0 0?", "id": "Output Nol." },
  { "en": "Apa Output Gerbang OR 0 1?", "id": "Output Satu." },
  { "en": "Apa Output Gerbang OR 1 0?", "id": "Output Satu." },
  { "en": "Apa Output Gerbang OR 1 1?", "id": "Output Satu." },
  { "en": "Apa Output Gerbang NOT 0?", "id": "Output Satu." },
  { "en": "Apa Output Gerbang NOT 1?", "id": "Output Nol." },
  { "en": "Apa Output Gerbang NAND 1 1?", "id": "Output Nol." },
  { "en": "Apa Output Gerbang NOR 0 0?", "id": "Output Satu." },
  { "en": "Apa Output Gerbang XOR 0 0?", "id": "Output Nol." },
  { "en": "Apa Output Gerbang XOR 0 1?", "id": "Output Satu." },
  { "en": "Apa Output Gerbang XOR 1 0?", "id": "Output Satu." },
  { "en": "Apa Output Gerbang XOR 1 1?", "id": "Output Nol." },
  { "en": "Apa Itu Baterai CR2016?", "id": "Baterai Kancing Tipis 3 Volt." },
  { "en": "Apa Itu Baterai CR2025?", "id": "Baterai Kancing Sedang 3 Volt." },
  { "en": "Apa Itu Baterai CR2032?", "id": "Baterai Kancing Tebal 3 Volt." },
  { "en": "Apa Itu Baterai LR44?", "id": "Baterai Kancing Kecil 1.5 Volt." },
  { "en": "Apa Itu Baterai 18650?", "id": "Baterai Lithium Silinder 3.7 Volt." },
  { "en": "Apa Itu Baterai 21700?", "id": "Baterai Lithium Besar 3.7 Volt." },
  { "en": "Apa Itu Baterai 26650?", "id": "Baterai Lithium Gemuk 3.7 Volt." },
  { "en": "Apa Itu Baterai 14500?", "id": "Baterai Lithium Ukuran AA." },
  { "en": "Apa Itu Baterai AAA?", "id": "Baterai Kecil 1.5 Volt." },
  { "en": "Apa Itu Baterai AA?", "id": "Baterai Sedang 1.5 Volt." },
  { "en": "Apa Itu Baterai C?", "id": "Baterai Tanggung 1.5 Volt." },
  { "en": "Apa Itu Baterai D?", "id": "Baterai Besar 1.5 Volt." },
  { "en": "Apa Itu Baterai 9V?", "id": "Baterai Kotak 9 Volt." },
  { "en": "Apa Itu Baterai A23?", "id": "Baterai Remote 12 Volt." },
  { "en": "Apa Fungsi Wire Stripper?", "id": "Alat Pengupas Isolasi Kabel." },
  { "en": "Apa Fungsi Wire Cutter?", "id": "Alat Pemotong Kawat Kabel." },
  { "en": "Apa Fungsi Tang Cucut?", "id": "Penjepit Benda Kecil Di Ruang Sempit." },
  { "en": "Apa Fungsi Soldering Iron?", "id": "Alat Pemanas Untuk Patri Timah." },
  { "en": "Apa Fungsi Desoldering Pump?", "id": "Alat Penyedot Sisa Timah Cair." },
  { "en": "Apa Fungsi Solder Wick?", "id": "Pita Tembaga Pengisap Timah." },
  { "en": "Apa Fungsi PCB Holder?", "id": "Penjepit Papan Rangkaian Saat Kerja." },
  { "en": "Apa Fungsi Kaca Pembesar?", "id": "Melihat Komponen Elektronik Kecil." },
  { "en": "Apa Fungsi Helping Hand?", "id": "Alat Bantu Jepit Saat Menyolder." },
  { "en": "Apa Fungsi Multimeter?", "id": "Alat Ukur Listrik Serbaguna." },
  { "en": "Apa Fungsi Oskiloskop?", "id": "Alat Ukur Bentuk Gelombang Sinyal." },
  { "en": "Apa Fungsi Logic Probe?", "id": "Alat Cek Status Logika Digital." },
  { "en": "Apa Fungsi Frequency Counter?", "id": "Alat Penghitung Frekuensi Sinyal." },
  { "en": "Apa Fungsi LCR Meter?", "id": "Alat Ukur Komponen Pasif Presisi." },
  { "en": "Apa Itu 7-Segment Common Anode?", "id": "Kutub Positif Semua Segmen Gabung." },
  { "en": "Apa Itu 7-Segment Common Cathode?", "id": "Kutub Negatif Semua Segmen Gabung." },
  { "en": "Apa Itu LED RGB?", "id": "LED Tiga Warna Merah Hijau Biru." },
  { "en": "Apa Itu LED Infrared?", "id": "LED Pemancar Cahaya Tak Terlihat." },
  { "en": "Apa Itu LED Ultraviolet?", "id": "LED Cahaya Ungu Deteksi Uang." },
  { "en": "Apa Itu Photodiode?", "id": "Sensor Cahaya Kecepatan Tinggi." },
  { "en": "Apa Itu Phototransistor?", "id": "Sensor Cahaya Penguatan Arus." },
  { "en": "Apa Itu LDR 5mm?", "id": "Resistor Peka Cahaya Ukuran Kecil." },
  { "en": "Apa Itu Thermistor NTC 10K?", "id": "Sensor Suhu Hambatan 10 Kilo Ohm." },
  { "en": "Apa Itu Thermistor PTC?", "id": "Sensor Suhu Koefisien Positif." },
  { "en": "Apa Itu Varistor 275V?", "id": "Pelindung Lonjakan Tegangan Tinggi." },
  { "en": "Apa Itu Sekering 500mA?", "id": "Pengaman Arus Setengah Ampere." },
  { "en": "Apa Itu Sekering 1A?", "id": "Pengaman Arus Satu Ampere." },
  { "en": "Apa Itu Sekering 2A?", "id": "Pengaman Arus Dua Ampere." },
  { "en": "Apa Itu Sekering 5A?", "id": "Pengaman Arus Lima Ampere." },
  { "en": "Apa Itu Sekering 10A?", "id": "Pengaman Arus Sepuluh Ampere." },
  { "en": "Apa Simbol Ground?", "id": "Garis Datar Bertingkat Tiga." },
  { "en": "Apa Simbol Resistor?", "id": "Garis Zig-Zag Atau Kotak." },
  { "en": "Apa Simbol Kapasitor Non-Polar?", "id": "Dua Garis Sejajar Terpisah." },
  { "en": "Apa Simbol Induktor?", "id": "Garis Lengkung Spiral." },
  { "en": "Apa Simbol Dioda?", "id": "Segitiga Dengan Garis Palang." },
  { "en": "Apa Simbol LED?", "id": "Dioda Dengan Dua Panah Keluar." },
  { "en": "Apa Simbol Transistor NPN?", "id": "Lingkaran Dengan Panah Emitor Keluar." },
  { "en": "Apa Simbol Transistor PNP?", "id": "Lingkaran Dengan Panah Emitor Masuk." },
  { "en": "Apa Simbol Baterai?", "id": "Garis Panjang Positif, Pendek Negatif." },
  { "en": "Apa Simbol Sumber AC?", "id": "Lingkaran Isi Gelombang Sinus." },
  { "en": "Apa Simbol Sumber DC?", "id": "Lingkaran Isi Tanda Plus Minus." },
  { "en": "Apa Simbol Sakelar SPST?", "id": "Dua Titik Dengan Tuas Putus." },
  { "en": "Apa Simbol Sekering?", "id": "Garis Gelombang Dalam Kotak." },
  { "en": "Apa Simbol Transformator?", "id": "Dua Kumparan Dengan Garis Inti." },
  { "en": "Apa Simbol Speaker?", "id": "Gambar Corong Suara." },
  { "en": "Apa Simbol Mikrofon?", "id": "Gambar Bulatan Dengan Garis." },
  { "en": "Apa Simbol Antena?", "id": "Garis Tegak Dengan Cabang Atas." },
  { "en": "Apa Simbol Earth Ground?", "id": "Garis Datar Tiga Tingkat." },
  { "en": "Apa Simbol Chassis Ground?", "id": "Garis Miring Seperti Sisir." },
  { "en": "Apa Simbol Gerbang AND?", "id": "Bentuk Huruf D." },
  { "en": "Apa Itu Resistor 1/8 Watt?", "id": "Resistor Daya Seperdelapan Watt." },
  { "en": "Apa Itu Resistor 1/4 Watt?", "id": "Resistor Daya Seperempat Watt." },
  { "en": "Apa Itu Resistor 1/2 Watt?", "id": "Resistor Daya Setengah Watt." },
  { "en": "Apa Itu Resistor 1 Watt?", "id": "Resistor Daya Satu Watt." },
  { "en": "Apa Itu Resistor 2 Watt?", "id": "Resistor Daya Dua Watt." },
  { "en": "Apa Itu Resistor 3 Watt?", "id": "Resistor Daya Tiga Watt." },
  { "en": "Apa Itu Resistor 5 Watt?", "id": "Resistor Daya Lima Watt." },
  { "en": "Apa Itu Resistor 10 Watt?", "id": "Resistor Daya Sepuluh Watt." },
  { "en": "Apa Itu Resistor 20 Watt?", "id": "Resistor Daya Dua Puluh Watt." },
  { "en": "Apa Itu Elco 6.3 Volt?", "id": "Kapasitor Tegangan Enam Koma Tiga." },
  { "en": "Apa Itu Elco 10 Volt?", "id": "Kapasitor Tegangan Sepuluh Volt." },
  { "en": "Apa Itu Elco 35 Volt?", "id": "Kapasitor Tegangan Tiga Puluh Lima." },
  { "en": "Apa Itu Elco 63 Volt?", "id": "Kapasitor Tegangan Enam Puluh Tiga." },
  { "en": "Apa Itu Elco 80 Volt?", "id": "Kapasitor Tegangan Delapan Puluh Volt." },
  { "en": "Apa Itu Elco 100 Volt?", "id": "Kapasitor Tegangan Seratus Volt." },
  { "en": "Apa Itu Elco 160 Volt?", "id": "Kapasitor Tegangan Seratus Enam Puluh." },
  { "en": "Apa Itu Elco 200 Volt?", "id": "Kapasitor Tegangan Dua Ratus Volt." },
  { "en": "Apa Itu Elco 250 Volt?", "id": "Kapasitor Tegangan Dua Ratus Lima Puluh." },
  { "en": "Apa Itu Elco 400 Volt?", "id": "Kapasitor Tegangan Empat Ratus Volt." },
  { "en": "Apa Itu Elco 450 Volt?", "id": "Kapasitor Tegangan Empat Ratus Lima Puluh." },
  { "en": "Apa Itu Kapasitor Kode 101?", "id": "Seratus Piko Farad." },
  { "en": "Apa Itu Kapasitor Kode 102?", "id": "Seribu Piko Farad, Atau Satu Nano." },
  { "en": "Apa Itu Kapasitor Kode 103?", "id": "Sepuluh Ribu Piko, Atau Sepuluh Nano." },
  { "en": "Apa Itu Kapasitor Kode 104?", "id": "Seratus Ribu Piko, Atau Seratus Nano." },
  { "en": "Apa Itu Kapasitor Kode 151?", "id": "Seratus Lima Puluh Piko Farad." },
  { "en": "Apa Itu Kapasitor Kode 221?", "id": "Dua Ratus Dua Puluh Piko Farad." },
  { "en": "Apa Itu Kapasitor Kode 222?", "id": "Dua Ribu Dua Ratus Piko Farad." },
  { "en": "Apa Itu Kapasitor Kode 223?", "id": "Dua Puluh Dua Nano Farad." },
  { "en": "Apa Itu Kapasitor Kode 331?", "id": "Tiga Ratus Tiga Puluh Piko Farad." },
  { "en": "Apa Itu Kapasitor Kode 332?", "id": "Tiga Ribu Tiga Ratus Piko Farad." },
  { "en": "Apa Itu Kapasitor Kode 333?", "id": "Tiga Puluh Tiga Nano Farad." },
  { "en": "Apa Itu Kapasitor Kode 471?", "id": "Empat Ratus Tujuh Puluh Piko Farad." },
  { "en": "Apa Itu Kapasitor Kode 472?", "id": "Empat Ribu Tujuh Ratus Piko Farad." },
  { "en": "Apa Itu Kapasitor Kode 473?", "id": "Empat Puluh Tujuh Nano Farad." },
  { "en": "Apa Itu Kapasitor Kode 681?", "id": "Enam Ratus Delapan Puluh Piko Farad." },
  { "en": "Apa Itu Kapasitor Kode 682?", "id": "Enam Ribu Delapan Ratus Piko Farad." },
  { "en": "Apa Itu Kapasitor Kode 821?", "id": "Delapan Ratus Dua Puluh Piko Farad." },
  { "en": "Apa Itu Dioda 1N4001?", "id": "Dioda Penyearah Satu Ampere 50V." },
  { "en": "Apa Itu Dioda 1N4002?", "id": "Dioda Penyearah Satu Ampere 100V." },
  { "en": "Apa Itu Dioda 1N4004?", "id": "Dioda Penyearah Satu Ampere 400V." },
  { "en": "Apa Itu Dioda 1N4005?", "id": "Dioda Penyearah Satu Ampere 600V." },
  { "en": "Apa Itu Dioda 1N4007?", "id": "Dioda Penyearah Satu Ampere 1000V." },
  { "en": "Apa Itu Dioda 1N5401?", "id": "Dioda Penyearah Tiga Ampere 100V." },
  { "en": "Apa Itu Dioda 1N5402?", "id": "Dioda Penyearah Tiga Ampere 200V." },
  { "en": "Apa Itu Dioda 1N5404?", "id": "Dioda Penyearah Tiga Ampere 400V." },
  { "en": "Apa Itu Dioda 1N5408?", "id": "Dioda Penyearah Tiga Ampere 1000V." },
  { "en": "Apa Itu Dioda 6A10?", "id": "Dioda Penyearah Enam Ampere 1000V." },
  { "en": "Apa Itu Dioda 10A10?", "id": "Dioda Penyearah Sepuluh Ampere 1000V." },
  { "en": "Apa Itu Kabel AWG 30?", "id": "Kabel Sangat Kecil, Untuk Wire Wrap." },
  { "en": "Apa Itu Kabel AWG 28?", "id": "Kabel Kecil, Untuk Sinyal Data." },
  { "en": "Apa Itu Kabel AWG 26?", "id": "Kabel Kecil, Jumper Elektronik Halus." },
  { "en": "Apa Itu Kabel AWG 24?", "id": "Kabel Standar, Rangkaian Elektronik Low Power." },
  { "en": "Apa Itu Kabel AWG 22?", "id": "Kabel Hook-Up, Paling Umum Dipakai." },
  { "en": "Apa Itu Kabel AWG 20?", "id": "Kabel Cukup Besar, Arus Sedang." },
  { "en": "Apa Itu Kabel AWG 18?", "id": "Kabel Power, Untuk Arus Menengah." },
  { "en": "Apa Itu Kabel AWG 16?", "id": "Kabel Power, Arus Lebih Besar." },
  { "en": "Apa Itu Kabel AWG 14?", "id": "Kabel Instalasi Listrik, Arus 15A." },
  { "en": "Apa Itu Kabel AWG 12?", "id": "Kabel Instalasi Listrik, Arus 20A." },
  { "en": "Apa Itu Kabel AWG 10?", "id": "Kabel Instalasi Listrik, Arus 30A." },
  { "en": "Apa Itu Kabel AWG 8?", "id": "Kabel Induk Listrik, Arus 40A." },
  { "en": "Apa Fungsi IC 7400?", "id": "Gerbang NAND, Empat Kanal Dua Input." },
  { "en": "Apa Fungsi IC 7402?", "id": "Gerbang NOR, Empat Kanal Dua Input." },
  { "en": "Apa Fungsi IC 7404?", "id": "Gerbang NOT, Enam Kanal Inverter." },
  { "en": "Apa Fungsi IC 7408?", "id": "Gerbang AND, Empat Kanal Dua Input." },
  { "en": "Apa Fungsi IC 7432?", "id": "Gerbang OR, Empat Kanal Dua Input." },
  { "en": "Apa Fungsi IC 7486?", "id": "Gerbang XOR, Empat Kanal Dua Input." },
  { "en": "Apa Fungsi IC 7473?", "id": "Dual JK Flip-Flop, Dengan Clear." },
  { "en": "Apa Fungsi IC 7474?", "id": "Dual D Flip-Flop, Dengan Preset Clear." },
  { "en": "Apa Fungsi IC 7490?", "id": "Decade Counter, Penghitung Desimal." },
  { "en": "Apa Fungsi IC 7447?", "id": "Decoder BCD, Ke 7-Segment Anoda." },
  { "en": "Apa Itu Sakelar SPST?", "id": "Single Pole Single Throw, Sakelar Tunggal." },
  { "en": "Apa Itu Sakelar SPDT?", "id": "Single Pole Double Throw, Sakelar Tukar." },
  { "en": "Apa Itu Sakelar DPST?", "id": "Double Pole Single Throw, Dua Jalur." },
  { "en": "Apa Itu Sakelar DPDT?", "id": "Double Pole Double Throw, Enam Kaki." },
  { "en": "Apa Itu Sakelar 3PDT?", "id": "Triple Pole Double Throw, Sembilan Kaki." },
  { "en": "Apa Itu Sakelar Push Lock?", "id": "Sakelar Tekan, Yang Mengunci Posisi." },
  { "en": "Apa Itu Sakelar Push Release?", "id": "Sakelar Tekan, Hanya Kontak Sesaat." },
  { "en": "Apa Itu Sakelar Rotary 3 Posisi?", "id": "Sakelar Putar, Tiga Pilihan Jalur." },
  { "en": "Apa Itu Sakelar Rotary 6 Posisi?", "id": "Sakelar Putar, Enam Pilihan Jalur." },
  { "en": "Apa Itu Multimeter Skala DCV 2.5?", "id": "Batas Ukur Tegangan DC, 2.5 Volt." },
  { "en": "Apa Itu Multimeter Skala DCV 10?", "id": "Batas Ukur Tegangan DC, 10 Volt." },
  { "en": "Apa Itu Multimeter Skala DCV 50?", "id": "Batas Ukur Tegangan DC, 50 Volt." },
  { "en": "Apa Itu Multimeter Skala DCV 250?", "id": "Batas Ukur Tegangan DC, 250 Volt." },
  { "en": "Apa Itu Multimeter Skala DCV 1000?", "id": "Batas Ukur Tegangan DC, 1000 Volt." },
  { "en": "Apa Itu Multimeter Skala Ohm X1?", "id": "Pengali Satu, Untuk Hambatan Kecil." },
  { "en": "Apa Itu Multimeter Skala Ohm X10?", "id": "Pengali Sepuluh, Untuk Hambatan Sedang." },
  { "en": "Apa Itu Multimeter Skala Ohm X100?", "id": "Pengali Seratus, Untuk Hambatan Menengah." },
  { "en": "Apa Itu Multimeter Skala Ohm X1K?", "id": "Pengali Seribu, Untuk Hambatan Besar." },
  { "en": "Apa Itu Multimeter Skala Ohm X10K?", "id": "Pengali Sepuluh Ribu, Hambatan Sangat Besar." },
  { "en": "Apa Itu LED 3mm Merah?", "id": "Lampu Indikator Kecil, Warna Merah." },
  { "en": "Apa Itu LED 3mm Hijau?", "id": "Lampu Indikator Kecil, Warna Hijau." },
  { "en": "Apa Itu LED 5mm Kuning?", "id": "Lampu Indikator Standar, Warna Kuning." },
  { "en": "Apa Itu LED 5mm Biru?", "id": "Lampu Indikator Standar, Warna Biru." },
  { "en": "Apa Itu LED 5mm Putih?", "id": "Lampu Indikator Standar, Warna Putih." },
  { "en": "Apa Itu LED 8mm?", "id": "Lampu Indikator Besar, Jarang Dipakai." },
  { "en": "Apa Itu LED 10mm?", "id": "Lampu Indikator Jumbo, Sangat Terang." },
  { "en": "Apa Itu LED Kotak?", "id": "Lampu Indikator, Bentuk Persegi Panjang." },
  { "en": "Apa Itu LED Bicolor?", "id": "Satu LED, Bisa Dua Warna." },
  { "en": "Apa Itu LED RGB 4 Kaki?", "id": "Satu LED, Tiga Warna Dasar." },
  { "en": "Apa Itu LED Strawhat?", "id": "Lampu LED, Bentuk Topi Jerami Lebar." },
  { "en": "Apa Itu Baterai NiCd?", "id": "Baterai Isi Ulang, Nikel Kadmium." },
  { "en": "Apa Itu Efek Memori Baterai?", "id": "Kapasitas Turun, Jika Cas Tanggung." },
  { "en": "Apa Itu Baterai NiMH?", "id": "Baterai Nikel, Metal Hidrida." },
  { "en": "Apa Kelebihan Baterai NiMH?", "id": "Kapasitas Lebih Besar, Dari NiCd." },
  { "en": "Apa Tegangan Sel Li-Ion?", "id": "Tegangan Nominal, 3.7 Volt." },
  { "en": "Apa Tegangan Sel Lead Acid?", "id": "Tegangan Nominal, 2 Volt." },
  { "en": "Apa Itu PCB Single Sided?", "id": "Papan Rangkaian, Tembaga Satu Sisi." },
  { "en": "Apa Itu PCB Double Sided?", "id": "Papan Rangkaian, Tembaga Dua Sisi." },
  { "en": "Apa Fungsi Via Pada PCB?", "id": "Menghubungkan Jalur, Antar Lapisan." },
  { "en": "Apa Fungsi Solder Mask?", "id": "Melindungi Tembaga, Dari Oksidasi." },
  { "en": "Apa Warna Solder Mask Umum?", "id": "Hijau, Merah, Biru, Atau Hitam." },
  { "en": "Apa Fungsi Lapisan Silkscreen?", "id": "Menulis Tanda, Atau Simbol Komponen." },
  { "en": "Apa Itu Lebar Jalur PCB?", "id": "Menentukan Kemampuan, Arus Listrik." },
  { "en": "Apa Itu Clearance PCB?", "id": "Jarak Aman, Antar Jalur Tembaga." },
  { "en": "Apa Itu Multimeter Continuity Test?", "id": "Berbunyi Beep, Jika Kabel Terhubung." },
  { "en": "Apa Cara Aman Ukur Arus?", "id": "Gunakan Tang Ampere, Tanpa Kontak." },
  { "en": "Apa Itu Probe Tegangan Tinggi?", "id": "Probe Khusus, Ukur Ribuan Volt." },
  { "en": "Apa Itu Potensiometer Linear?", "id": "Perubahan Hambatan, Sebanding Putaran." },
  { "en": "Apa Itu Potensiometer Logaritmik?", "id": "Perubahan Hambatan, Secara Kurva." },
  { "en": "Apa Fungsi Potensio Logaritmik?", "id": "Pengatur Volume, Audio Amplifier." },
  { "en": "Apa Itu Trimpot Multiturn?", "id": "Trimpot Presisi, Banyak Putaran." },
  { "en": "Apa Itu Rheostat?", "id": "Resistor Variabel, Kawat Daya Besar." },
  { "en": "Apa Itu Relay Latching?", "id": "Relay Mengunci, Tanpa Listrik." },
  { "en": "Apa Itu Solid State Relay?", "id": "Relay Elektronik, Tanpa Kontak Gerak." },
  { "en": "Apa Kelebihan Solid State Relay?", "id": "Tidak Berisik, Dan Tahan Lama." },
  { "en": "Apa Kekurangan Solid State Relay?", "id": "Menghasilkan Panas, Saat Bekerja." },
  { "en": "Apa Itu Dioda Penyearah Setengah?", "id": "Satu Dioda, Memotong Satu Gelombang." },
  { "en": "Apa Itu Dioda Penyearah Penuh?", "id": "Empat Dioda, Atau Sistem Bridge." },
  { "en": "Apa Itu Ripple Tegangan?", "id": "Sisa Gelombang AC, Pada DC." },
  { "en": "Apa Cara Mengurangi Ripple?", "id": "Perbesar Nilai, Kapasitor Filter." },
  { "en": "Apa Itu Regulator Linear?", "id": "Penstabil Tegangan, Membuang Panas." },
  { "en": "Apa Efisiensi Regulator Linear?", "id": "Rendah Jika, Beda Tegangan Besar." },
  { "en": "Apa Itu Regulator Switching?", "id": "Penstabil Tegangan, Sistem Pulsa." },
  { "en": "Apa Efisiensi Regulator Switching?", "id": "Tinggi, Dan Tidak Terlalu Panas." },
  { "en": "Apa Itu Trafo Toroid?", "id": "Trafo Cincin, Medan Bocor Kecil." },
  { "en": "Apa Itu Trafo Kotak EI?", "id": "Trafo Biasa, Medan Bocor Besar." },
  { "en": "Apa Itu Inti Ferit?", "id": "Inti Trafo, Frekuensi Tinggi." },
  { "en": "Apa Itu Optocoupler 4 Kaki?", "id": "Isolator Sinyal, Satu Kanal." },
  { "en": "Apa Fungsi LED Di Optocoupler?", "id": "Mengirim Sinyal, Lewat Cahaya." },
  { "en": "Apa Fungsi Phototransistor Opto?", "id": "Menerima Sinyal, Dari LED Dalam." },
  { "en": "Apa Itu Triac Dimmer?", "id": "Pengatur Terang, Lampu AC." },
  { "en": "Apa Prinsip Kerja Dimmer?", "id": "Memotong Gelombang, Sinus AC." },
  { "en": "Apa Itu Zero Crossing Detector?", "id": "Deteksi Saat, Tegangan AC Nol." },
  { "en": "Apa Guna Zero Crossing?", "id": "Switching Aman, Minim Noise." },
  { "en": "Apa Itu Motor Pompa Air?", "id": "Motor Induksi, Satu Fasa AC." },
  { "en": "Apa Fungsi Kapasitor Pompa?", "id": "Membuat Beda Fasa, Untuk Start." },
  { "en": "Apa Itu Motor Induksi 3 Fasa?", "id": "Motor Industri, Tanpa Kapasitor." },
  { "en": "Apa Kelebihan Motor 3 Fasa?", "id": "Putaran Halus, Torsi Lebih Kuat." },
  { "en": "Apa Itu Inverter VFD?", "id": "Pengatur Kecepatan, Motor AC." },
  { "en": "Apa Cara Kerja VFD?", "id": "Mengubah Frekuensi, Dan Tegangan." },
  { "en": "Apa Itu Soft Starter?", "id": "Mengurangi Lonjakan, Arus Awal Motor." },
  { "en": "Apa Itu Kontaktor Magnetik?", "id": "Sakelar Utama, Kendali Motor Besar." },
  { "en": "Apa Itu Terminal A1 A2?", "id": "Terminal Suplai, Koil Kontaktor." },
  { "en": "Apa Itu Kontak Utama L1 L2 L3?", "id": "Terminal Daya, Masuk Ke Motor." },
  { "en": "Apa Itu Kontak Bantu NO?", "id": "Kontak Pengunci, Atau Indikator." },
  { "en": "Apa Itu Kontak Bantu NC?", "id": "Kontak Interlock, Atau Indikator." },
  { "en": "Apa Itu Thermal Overload Relay?", "id": "Trip Saat, Motor Kepanasan." },
  { "en": "Apa Cara Reset Overload?", "id": "Tekan Tombol, Reset Warna Biru." },
  { "en": "Apa Itu MCB Karakteristik C?", "id": "Trip Saat, 5 Sampai 10 In." },
  { "en": "Apa Penggunaan MCB Tipe C?", "id": "Lampu Rumah, Dan Motor Kecil." },
  { "en": "Apa Itu MCB Karakteristik D?", "id": "Trip Saat, 10 Sampai 20 In." },
  { "en": "Apa Penggunaan MCB Tipe D?", "id": "Mesin Las, Atau Trafo Besar." },
  { "en": "Apa Itu Kabel NYAF?", "id": "Kabel Tunggal, Inti Serabut Fleksibel." },
  { "en": "Apa Kegunaan Kabel NYAF?", "id": "Wiring Panel, Yang Banyak Tekukan." },
  { "en": "Apa Itu Kabel NYMHY?", "id": "Kabel Putih, Serabut Fleksibel." },
  { "en": "Apa Kegunaan Kabel NYMHY?", "id": "Kabel Sambungan, Alat Elektronik." },
  { "en": "Apa Itu Kabel Coaxial 50 Ohm?", "id": "Kabel Transmisi, Radio Komunikasi." },
  { "en": "Apa Itu Kabel Coaxial 75 Ohm?", "id": "Kabel Antena, TV Dan CCTV." },
  { "en": "Apa Itu Konektor PL-259?", "id": "Konektor Radio, Frekuensi Rendah." },
  { "en": "Apa Itu Konektor N-Type?", "id": "Konektor Radio, Frekuensi Tinggi." },
  { "en": "Apa Itu SWR Meter?", "id": "Alat Ukur, Kesesuaian Antena." },
  { "en": "Apa Itu Dummy Load RF?", "id": "Beban Tiruan, Pengganti Antena." },
  { "en": "Apa Itu Wattmeter RF?", "id": "Pengukur Daya, Pancar Radio." },
  { "en": "Apa Itu Modulasi AM?", "id": "Amplitudo Berubah, Frekuensi Tetap." },
  { "en": "Apa Itu Modulasi FM?", "id": "Frekuensi Berubah, Amplitudo Tetap." },
  { "en": "Apa Kelebihan FM?", "id": "Suara Jernih, Tahan Noise." },
  { "en": "Apa Kelebihan AM?", "id": "Jangkauan Jauh, Pantulan Langit." },
  { "en": "Apa Itu Transistor Final RF?", "id": "Penguat Akhir, Sinyal Radio." },
  { "en": "Apa Fungsi Pendingin Transistor RF?", "id": "Membuang Panas, Agar Tidak Jebol." },
  { "en": "Apa Itu Power Supply Jaring?", "id": "Catu Daya Switching, Berventilasi." },
  { "en": "Apa Tegangan Power Supply Jaring?", "id": "Umumnya 12V, 24V, Atau 48V." },
  { "en": "Apa Fungsi Trimpot Pada PSU?", "id": "Mengatur Tegangan, Output Sedikit." },
  { "en": "Apa Ukuran Kipas DC Umum?", "id": "4cm, 8cm, Dan 12cm." },
  { "en": "Apa Warna Kabel Merah Kipas?", "id": "Positif 12 Volt." },
  { "en": "Apa Warna Kabel Hitam Kipas?", "id": "Negatif Atau Ground." },
  { "en": "Apa Warna Kabel Kuning Kipas?", "id": "Sensor Kecepatan, Tachometer." },
  { "en": "Apa Itu Thermostat Digital?", "id": "Sakelar Suhu, Dengan Layar Angka." },
  { "en": "Apa Itu Sensor NTC Probe?", "id": "Sensor Suhu Logam, Tahan Air." },
  { "en": "Apa Itu Timer Digital?", "id": "Sakelar Waktu, Bisa Diprogram." },
  { "en": "Apa Fungsi Stop Kontak Timer?", "id": "Mematikan Alat, Sesuai Jadwal." },
  { "en": "Apa Itu Obeng Test Pen DC?", "id": "Cek Kelistrikan, Mobil Motor 12V." },
  { "en": "Apa Itu Kabel Jumper Aki?", "id": "Kabel Besar, Untuk Jamper Mobil." },
  { "en": "Apa Itu Sekering Audio Mobil?", "id": "Sekering Tabung Kaca, Ukuran Besar." },
  { "en": "Apa Fungsi Kapasitor Audio Mobil?", "id": "Penstabil Tegangan, Saat Bass." },
  { "en": "Apa Itu Speaker Subwoofer?", "id": "Pengeras Suara, Nada Rendah." },
  { "en": "Apa Itu Speaker Tweeter?", "id": "Pengeras Suara, Nada Tinggi." },
  { "en": "Apa Itu Sengatan Listrik?", "id": "Aliran Arus, Melalui Tubuh Manusia." },
  { "en": "Apa Efek Arus 30mA?", "id": "Bisa Menyebabkan, Kejang Otot Pernapasan." },
  { "en": "Apa Alat Pelindung Diri Listrik?", "id": "Helm, Sarung Tangan, Dan Sepatu Safety." },
  { "en": "Apa Fungsi Sepatu Safety?", "id": "Isolator Kaki, Dari Tanah." },
  { "en": "Apa Itu Tespen Digital?", "id": "Tespen Dengan Layar, Angka Voltase." },
  { "en": "Apa Itu Kabel NYA?", "id": "Kabel Tunggal, Isolasi PVC Satu Lapis." },
  { "en": "Apa Warna Kabel NYA Ground?", "id": "Kuning Strip Hijau." },
  { "en": "Apa Warna Kabel NYA Netral?", "id": "Biru." },
  { "en": "Apa Warna Kabel NYA Fasa?", "id": "Hitam, Cokelat, Atau Abu-Abu." },
  { "en": "Apa Itu Kabel NYM?", "id": "Kabel Putih, Isi Beberapa Inti." },
  { "en": "Apa Kelebihan Kabel NYM?", "id": "Isolasi Ganda, Lebih Aman." },
  { "en": "Apa Itu Kabel NYY?", "id": "Kabel Hitam, Isolasi Tiga Lapis." },
  { "en": "Apa Kelebihan Kabel NYY?", "id": "Tahan Cuaca, Dan Tanam Tanah." },
  { "en": "Apa Itu Kabel NYAF?", "id": "Kabel Serabut, Isolasi Tunggal Fleksibel." },
  { "en": "Apa Itu Pipa Conduit?", "id": "Pipa Pelindung Kabel, Instalasi Listrik." },
  { "en": "Apa Itu Klem Pipa?", "id": "Pengikat Pipa, Ke Dinding." },
  { "en": "Apa Itu T-Dus?", "id": "Kotak Percabangan, Kabel Instalasi." },
  { "en": "Apa Itu Inbow Dus?", "id": "Kotak Sakelar, Tanam Dalam Tembok." },
  { "en": "Apa Itu Outbow Dus?", "id": "Kotak Sakelar, Tempel Luar Tembok." },
  { "en": "Apa Itu Sakelar Tunggal?", "id": "Sakelar Satu Tombol, Satu Lampu." },
  { "en": "Apa Itu Sakelar Seri?", "id": "Sakelar Dua Tombol, Dua Jalur." },
  { "en": "Apa Itu Sakelar Tukar?", "id": "Sakelar Hotel, Dua Arah." },
  { "en": "Apa Fungsi Sakelar Hotel?", "id": "Menyalakan Lampu, Dari Dua Tempat." },
  { "en": "Apa Itu Stop Kontak Child Protection?", "id": "Stop Kontak, Dengan Penutup Lubang." },
  { "en": "Apa Itu Steker Arde?", "id": "Colokan Listrik, Dengan Plat Ground." },
  { "en": "Apa Itu Steker Gepeng?", "id": "Colokan Pipih, Tanpa Ground." },
  { "en": "Apa Itu Steker T?", "id": "Cabang Tiga, Colokan Listrik." },
  { "en": "Apa Itu Fitting Plafon?", "id": "Dudukan Lampu, Tempel Langit-Langit." },
  { "en": "Apa Itu Fitting Gantung?", "id": "Dudukan Lampu, Dengan Kabel Gantung." },
  { "en": "Apa Itu Fitting Colok?", "id": "Dudukan Lampu, Langsung Stop Kontak." },
  { "en": "Apa Itu MCB 1 Fasa?", "id": "Pengaman Listrik, Satu Kutub." },
  { "en": "Apa Itu MCB 3 Fasa?", "id": "Pengaman Listrik, Tiga Kutub." },
  { "en": "Apa Fungsi Tuas MCB?", "id": "Menghidupkan Dan Mematikan, Sirkuit Manual." },
  { "en": "Apa Arti MCB Trip?", "id": "MCB Memutus Arus, Secara Otomatis." },
  { "en": "Apa Itu Kwh Meter Analog?", "id": "Meteran Listrik, Piringan Berputar." },
  { "en": "Apa Itu Kwh Meter Digital?", "id": "Meteran Listrik, Layar LCD." },
  { "en": "Apa Itu MCB Box?", "id": "Kotak Pelindung, Deretan MCB." },
  { "en": "Apa Itu Busbar Sisir?", "id": "Plat Tembaga, Penghubung Kaki MCB." },
  { "en": "Apa Itu Lampu Pijar?", "id": "Lampu Bohlam, Kawat Filamen." },
  { "en": "Apa Itu Lampu CFL?", "id": "Lampu Hemat Energi, Tabung Spiral." },
  { "en": "Apa Itu Lampu LED Bulb?", "id": "Lampu LED, Bentuk Bola." },
  { "en": "Apa Itu Lampu TL LED?", "id": "Lampu Tabung Panjang, Teknologi LED." },
  { "en": "Apa Itu Lampu Downlight?", "id": "Lampu Masuk, Ke Dalam Plafon." },
  { "en": "Apa Itu Lampu Sorot?", "id": "Lampu Tembak, Cahaya Fokus Kuat." },
  { "en": "Apa Itu Sensor Cahaya?", "id": "Sakelar Otomatis, Berdasarkan Terang Gelap." },
  { "en": "Apa Itu Sensor Gerak?", "id": "Sakelar Otomatis, Deteksi Gerakan Orang." },
  { "en": "Apa Itu Timer Switch?", "id": "Sakelar Waktu, Jadwal Otomatis." },
  { "en": "Apa Itu Multimeter Analog?", "id": "Alat Ukur, Jarum Penunjuk." },
  { "en": "Apa Itu Multimeter Digital?", "id": "Alat Ukur, Angka Digital." },
  { "en": "Apa Itu Tang Kombinasi?", "id": "Tang Serbaguna, Jepit Dan Potong." },
  { "en": "Apa Itu Tang Potong?", "id": "Tang Khusus, Memotong Kawat Kabel." },
  { "en": "Apa Itu Tang Lancip?", "id": "Tang Moncong Panjang, Ruang Sempit." },
  { "en": "Apa Itu Tang Kupas Kabel?", "id": "Alat Pengupas, Isolasi Kabel Cepat." },
  { "en": "Apa Itu Obeng Plus?", "id": "Obeng Mata Kembang." },
  { "en": "Apa Itu Obeng Minus?", "id": "Obeng Mata Pipih." },
  { "en": "Apa Itu Obeng Tespen?", "id": "Obeng Deteksi, Tegangan Listrik." },
  { "en": "Apa Itu Palu Kambing?", "id": "Palu Pemasang, Klem Kabel." },
  { "en": "Apa Itu Gergaji Besi?", "id": "Alat Potong, Pipa Conduit." },
  { "en": "Apa Itu Bor Listrik?", "id": "Alat Pembuat Lubang, Tembok." },
  { "en": "Apa Itu Mata Bor Beton?", "id": "Mata Bor, Ujung Keras Tembok." },
  { "en": "Apa Itu Fisher?", "id": "Pasak Plastik, Untuk Sekrup Tembok." },
  { "en": "Apa Itu Sekrup Kayu?", "id": "Pengikat Komponen, Ke Papan Kayu." },
  { "en": "Apa Itu Isolasi Listrik?", "id": "Selotip PVC, Pembungkus Sambungan." },
  { "en": "Apa Itu Lasdop?", "id": "Tutup Sambungan, Kabel Putar." },
  { "en": "Apa Itu Terminal Blok?", "id": "Penyambung Kabel, Sistem Baut." },
  { "en": "Apa Itu Solder Listrik?", "id": "Alat Pemanas, Peleleh Timah." },
  { "en": "Apa Itu Penyedot Timah?", "id": "Alat Hisap, Sisa Timah Cair." },
  { "en": "Apa Itu Flux Solder?", "id": "Pasta Pembersih, Ujung Solder." },
  { "en": "Apa Itu Dudukan Solder?", "id": "Tempat Meletakkan, Solder Panas." },
  { "en": "Apa Itu PCB Lubang?", "id": "Papan Rangkaian, Siap Pakai." },
  { "en": "Apa Itu Breadboard?", "id": "Papan Rangkaian, Tanpa Solder." },
  { "en": "Apa Itu Kabel Jumper?", "id": "Kabel Penghubung, Pada Breadboard." },
  { "en": "Apa Itu Baterai Kering?", "id": "Baterai Karbon Seng, Atau Alkaline." },
  { "en": "Apa Itu Baterai Rechargeable?", "id": "Baterai Yang, Bisa Diisi Ulang." },
  { "en": "Apa Itu Aki Mobil?", "id": "Baterai Asam Timbal, Besar." },
  { "en": "Apa Itu Inverter DC-AC?", "id": "Pengubah Arus Aki, Jadi PLN." },
  { "en": "Apa Itu Adaptor?", "id": "Pengubah Arus PLN, Jadi DC." },
  { "en": "Apa Itu Stabilizer?", "id": "Penstabil Tegangan, Jala-Jala." },
  { "en": "Apa Itu UPS?", "id": "Cadangan Listrik, Komputer." },
  { "en": "Apa Itu Genset?", "id": "Generator Listrik, Bahan Bakar BBM." },
  { "en": "Apa Itu Panel Surya?", "id": "Pembangkit Listrik, Tenaga Matahari." },
  { "en": "Apa Itu Resistor?", "id": "Komponen Penahan, Arus Listrik." },
  { "en": "Apa Itu Kapasitor?", "id": "Komponen Penyimpan, Muatan Listrik." },
  { "en": "Apa Itu Dioda?", "id": "Komponen Penyearah, Arus Listrik." },
  { "en": "Apa Itu Transistor?", "id": "Komponen Penguat, Atau Sakelar." },
  { "en": "Apa Itu Induktor?", "id": "Komponen Penyimpan, Medan Magnet." },
  { "en": "Apa Itu Trafo?", "id": "Pengubah Tegangan, Arus AC." },
  { "en": "Apa Itu Relay?", "id": "Sakelar Magnetik, Kendali Listrik." },
  { "en": "Apa Itu Sekering?", "id": "Pengaman Lebur, Arus Lebih." },
  { "en": "Apa Itu Motor DC?", "id": "Dinamo Putar, Arus Searah." },
  { "en": "Apa Itu Motor AC?", "id": "Dinamo Putar, Arus Bolak-Balik." },
  { "en": "Apa Itu Speaker?", "id": "Pengubah Listrik, Jadi Suara." },
  { "en": "Apa Itu Mikrofon?", "id": "Pengubah Suara, Jadi Listrik." },
  { "en": "Apa Itu Antena?", "id": "Penangkap Gelombang, Radio." },
  { "en": "Apa Fungsi Tang Crimping?", "id": "Memasang Konektor Pada Ujung Kabel." },
  { "en": "Apa Fungsi Tang Skun?", "id": "Menjepit Sepatu Kabel Listrik." },
  { "en": "Apa Fungsi Tang Buaya?", "id": "Menjepit Kabel Untuk Pengujian Sementara." },
  { "en": "Apa Fungsi Pinset Lurus?", "id": "Memegang Komponen Kecil Saat Menyolder." },
  { "en": "Apa Fungsi Pinset Bengkok?", "id": "Mengambil Komponen Di Ruang Sempit." },
  { "en": "Apa Fungsi Gelang Antistatis?", "id": "Mencegah Kerusakan Komponen Akibat Listrik." },
  { "en": "Apa Fungsi Matras Servis?", "id": "Alas Kerja Tahan Panas Solder." },
  { "en": "Apa Fungsi Kaca Pembesar?", "id": "Melihat Jalur PCB Yang Kecil." },
  { "en": "Apa Fungsi Lampu Servis?", "id": "Penerangan Fokus Pada Meja Kerja." },
  { "en": "Apa Fungsi Bor PCB?", "id": "Membuat Lubang Kaki Komponen." },
  { "en": "Apa Fungsi Cutter Kabel?", "id": "Memotong Isolasi Kabel Besar." },
  { "en": "Apa Fungsi Gergaji Besi?", "id": "Memotong Papan PCB Atau Box." },
  { "en": "Apa Fungsi Kikir Logam?", "id": "Merapikan Sisi Potongan PCB." },
  { "en": "Apa Fungsi Lem Tembak?", "id": "Merekatkan Komponen Atau Kabel." },
  { "en": "Apa Fungsi Multimeter Analog?", "id": "Mengukur Besaran Listrik Dengan Jarum." },
  { "en": "Apa Fungsi Multimeter Digital?", "id": "Mengukur Besaran Listrik Dengan Angka." },
  { "en": "Apa Fungsi Tespen Digital?", "id": "Mendeteksi Tegangan Dan Nilainya." },
  { "en": "Apa Fungsi Clamp Meter?", "id": "Mengukur Arus Besar Tanpa Kontak." },
  { "en": "Apa Fungsi LCR Meter?", "id": "Mengukur Induktansi, Kapasitansi, Dan Resistansi." },
  { "en": "Apa Fungsi ESR Meter?", "id": "Mengukur Kualitas Kapasitor Elco." },
  { "en": "Apa Fungsi Konektor RCA?", "id": "Menghubungkan Sinyal Audio Video Analog." },
  { "en": "Apa Fungsi Konektor BNC?", "id": "Menghubungkan Kabel Kamera CCTV." },
  { "en": "Apa Fungsi Konektor XLR?", "id": "Menghubungkan Mikrofon Profesional." },
  { "en": "Apa Fungsi Konektor Akai?", "id": "Menghubungkan Instrumen Musik Listrik." },
  { "en": "Apa Fungsi Konektor HDMI?", "id": "Mengirim Video Audio Digital HD." },
  { "en": "Apa Fungsi Konektor VGA?", "id": "Mengirim Sinyal Gambar Komputer Analog." },
  { "en": "Apa Fungsi Konektor USB?", "id": "Transfer Data Dan Daya Listrik." },
  { "en": "Apa Fungsi Konektor DC?", "id": "Menghubungkan Adaptor Ke Alat Elektronik." },
  { "en": "Apa Fungsi Terminal Blok?", "id": "Menyambung Kabel Dengan Sistem Baut." },
  { "en": "Apa Fungsi Soket IC?", "id": "Dudukan Agar IC Mudah Diganti." },
  { "en": "Apa Fungsi Soket Transistor?", "id": "Dudukan Untuk Kaki Transistor." },
  { "en": "Apa Fungsi Header Pin?", "id": "Kaki Penghubung Modul Elektronik." },
  { "en": "Apa Fungsi Jumper Cap?", "id": "Menghubungkan Dua Pin Header." },
  { "en": "Apa Fungsi Sakelar Toggle?", "id": "Pemutus Arus Dengan Tuas Batang." },
  { "en": "Apa Fungsi Sakelar Rocker?", "id": "Pemutus Arus Model Jungkat-Jungkit." },
  { "en": "Apa Fungsi Sakelar Geser?", "id": "Pemutus Arus Model Geser Samping." },
  { "en": "Apa Fungsi Sakelar Tekan?", "id": "Pemutus Arus Model Tombol." },
  { "en": "Apa Fungsi Sakelar Putar?", "id": "Memilih Jalur Dengan Putaran." },
  { "en": "Apa Fungsi Sakelar Mikro?", "id": "Sakelar Kecil Peka Tekanan Mekanik." },
  { "en": "Apa Fungsi Limit Switch?", "id": "Membatasi Gerakan Mekanik Mesin." },
  { "en": "Apa Fungsi Reed Switch?", "id": "Sakelar Aktif Oleh Dekatan Magnet." },
  { "en": "Apa Fungsi Kabel Coaxial?", "id": "Menyalurkan Sinyal Frekuensi Tinggi." },
  { "en": "Apa Fungsi Kabel Serabut?", "id": "Kabel Listrik Yang Fleksibel." },
  { "en": "Apa Fungsi Kabel Tunggal?", "id": "Kabel Listrik Instalasi Permanen." },
  { "en": "Apa Fungsi Kabel Pita?", "id": "Menghubungkan Banyak Jalur Data." },
  { "en": "Apa Fungsi Kabel Shielded?", "id": "Melindungi Sinyal Dari Gangguan Luar." },
  { "en": "Apa Fungsi Selongsong Bakar?", "id": "Melindungi Sambungan Kabel Rapi." },
  { "en": "Apa Fungsi Spiral Kabel?", "id": "Merapikan Kumpulan Kabel." },
  { "en": "Apa Fungsi Kabel Ties?", "id": "Mengikat Kabel Agar Tidak Berantakan." },
  { "en": "Apa Fungsi Klem Kabel?", "id": "Memaku Kabel Ke Dinding." },
  { "en": "Apa Fungsi Dakting Kabel?", "id": "Saluran Kabel Kotak Di Dinding." },
  { "en": "Apa Fungsi Pipa Conduit?", "id": "Saluran Kabel Pipa Pelindung." },
  { "en": "Apa Fungsi T-Dus?", "id": "Kotak Percabangan Kabel Instalasi." },
  { "en": "Apa Fungsi Inbow Dus?", "id": "Kotak Sakelar Tanam Tembok." },
  { "en": "Apa Fungsi Outbow Dus?", "id": "Kotak Sakelar Tempel Tembok." },
  { "en": "Apa Fungsi MCB Box?", "id": "Rumah Pelindung Breaker Listrik." },
  { "en": "Apa Fungsi Busbar Sisir?", "id": "Menjemper MCB Dengan Rapi." },
  { "en": "Apa Fungsi Lampu Indikator?", "id": "Menandakan Adanya Arus Listrik." },
  { "en": "Apa Fungsi Volt Meter Panel?", "id": "Menampilkan Tegangan Listrik Panel." },
  { "en": "Apa Fungsi Ampere Meter Panel?", "id": "Menampilkan Beban Arus Panel." },
  { "en": "Apa Fungsi Frequency Meter?", "id": "Menampilkan Frekuensi Listrik AC." },
  { "en": "Apa Fungsi Trafo Arus (CT)?", "id": "Menurunkan Arus Untuk Pengukuran." },
  { "en": "Apa Fungsi Selector Switch?", "id": "Memilih Fasa Tegangan Yang Diukur." },
  { "en": "Apa Fungsi Kontaktor Magnet?", "id": "Sakelar Daya Besar Sistem Magnetik." },
  { "en": "Apa Fungsi Thermal Overload?", "id": "Melindungi Motor Dari Beban Lebih." },
  { "en": "Apa Fungsi Timer Delay?", "id": "Menunda Waktu Hidup Atau Mati." },
  { "en": "Apa Fungsi Relay Omron?", "id": "Sakelar Elektromagnetik Serbaguna." },
  { "en": "Apa Fungsi Soket Relay?", "id": "Dudukan Relay Agar Mudah Diganti." },
  { "en": "Apa Fungsi Power Supply Jaring?", "id": "Mengubah AC Ke DC Stabil." },
  { "en": "Apa Fungsi Dinamo DC?", "id": "Mengubah Listrik DC Jadi Gerak." },
  { "en": "Apa Fungsi Motor Stepper?", "id": "Gerakan Presisi Berdasarkan Langkah." },
  { "en": "Apa Fungsi Motor Servo?", "id": "Gerakan Presisi Berdasarkan Sudut." },
  { "en": "Apa Fungsi Kipas Pendingin?", "id": "Membuang Panas Dari Dalam Box." },
  { "en": "Apa Fungsi Grill Kipas?", "id": "Melindungi Jari Dari Baling-Baling." },
  { "en": "Apa Fungsi Filter Kipas?", "id": "Menyaring Debu Masuk Panel." },
  { "en": "Apa Fungsi Thermostat Panel?", "id": "Mengatur Kipas Berdasarkan Suhu." },
  { "en": "Apa Fungsi Heater Panel?", "id": "Mencegah Kelembapan Dalam Panel." },
  { "en": "Apa Fungsi Kunci Panel?", "id": "Mengamankan Pintu Box Panel." },
  { "en": "Apa Fungsi Engsel Panel?", "id": "Poros Putar Pintu Panel." },
  { "en": "Apa Fungsi Karet Pintu Panel?", "id": "Mencegah Air Dan Debu Masuk." },
  { "en": "Apa Fungsi Plat Mounting?", "id": "Dudukan Komponen Dalam Box." },
  { "en": "Apa Fungsi Kabel Skun?", "id": "Ujung Kabel Untuk Terminal Baut." },
  { "en": "Apa Fungsi Vinyl Penanda?", "id": "Label Nomor Pada Kabel." },
  { "en": "Apa Fungsi Spiral Wrapping?", "id": "Pelindung Kabel Fleksibel Putar." },
  { "en": "Apa Fungsi Din Rail?", "id": "Rel Dudukan MCB Dan Relay." },
  { "en": "Apa Fungsi End Stopper?", "id": "Pengunci Komponen Di Rel." },
  { "en": "Apa Fungsi Baterai Kering?", "id": "Sumber Listrik DC Portable." },
  { "en": "Apa Fungsi Baterai Lithium?", "id": "Sumber Listrik Isi Ulang Ringan." },
  { "en": "Apa Fungsi Holder Baterai?", "id": "Tempat Memasang Baterai." },
  { "en": "Apa Fungsi Modul Charger?", "id": "Alat Pengisi Baterai Otomatis." },
  { "en": "Apa Fungsi Modul Step Up?", "id": "Menaikkan Tegangan DC." },
  { "en": "Apa Fungsi Modul Step Down?", "id": "Menurunkan Tegangan DC." },
  { "en": "Apa Fungsi Inverter Mini?", "id": "Mengubah DC 12V Ke AC 220V." },
  { "en": "Apa Fungsi Lampu LED Strip?", "id": "Penerangan Dekorasi Fleksibel." },
  { "en": "Apa Fungsi Driver LED?", "id": "Catu Daya Khusus Lampu LED." },
  { "en": "Apa Fungsi Resistor Kapur?", "id": "Hambatan Daya Besar Tahan Panas." },
  { "en": "Apa Fungsi Resistor Film?", "id": "Hambatan Presisi Daya Kecil." },
  { "en": "Apa Fungsi Kapasitor Keramik?", "id": "Filter Frekuensi Tinggi Non Polar." },
  { "en": "Apa Fungsi Kapasitor Elco?", "id": "Penyimpan Muatan Tegangan DC." }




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
