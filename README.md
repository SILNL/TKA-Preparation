# TKA-Preparation
Grade 9 Preparing to TKA 
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mastering TKA Matematika SMP: 50 Prediksi Soal</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;600&family=Inter:wght@400;700;800&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc;
            scroll-behavior: smooth;
        }

        .formula-box {
            font-family: 'Fira Code', monospace;
            background-color: #f1f5f9;
            border-left: 4px solid #3b82f6;
        }

        .fraction {
            display: inline-flex;
            flex-direction: column;
            vertical-align: middle;
            text-align: center;
            font-size: 0.85em;
            margin: 0 4px;
        }
        .num { border-bottom: 1px solid #1e293b; padding: 0 4px; }
        .den { padding: 0 4px; }
        
        .section-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
            gap: 1.5rem;
        }

        .svg-container {
            background: #ffffff;
            border-radius: 12px;
            margin-bottom: 12px;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 15px;
            border: 1px solid #e2e8f0;
        }

        .soal-card {
            background: #ffffff;
            border: 1px solid #e2e8f0;
            border-radius: 1.5rem;
            padding: 1.5rem;
            transition: all 0.2s;
        }
        
        .soal-card:hover {
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
            border-color: #cbd5e1;
        }

        details summary::-webkit-details-marker {
            display:none;
        }
        
        details summary {
            list-style: none;
        }

        @media (max-width: 640px) {
            .section-grid { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body class="p-4 md:p-10">

    <div class="max-w-7xl mx-auto">
        <!-- NAVIGATION -->
        <nav class="flex gap-4 mb-8 sticky top-4 z-50 overflow-x-auto pb-2 bg-white/80 backdrop-blur-md p-2 rounded-full border border-slate-200 shadow-sm">
            <a href="#rumus" class="whitespace-nowrap bg-slate-900 text-white px-6 py-2 rounded-full font-bold text-sm">📚 Rumus</a>
            <a href="#prediksi" class="whitespace-nowrap bg-blue-600 text-white px-6 py-2 rounded-full font-bold text-sm">🔥 50 Soal Prediksi</a>
        </nav>

        <header class="mb-12 border-b border-slate-200 pb-8">
            <h1 class="text-4xl md:text-5xl font-extrabold text-slate-900 tracking-tight">TKA Matematika SMP</h1>
            <p class="text-slate-500 mt-3 text-lg">50 Prediksi Soal Akurat + Katalog Rumus Lengkap.</p>
        </header>

        <!-- KATALOG RUMUS (DIPERSINGKAT UNTUK AKSES CEPAT) -->
        <div id="rumus" class="mb-20">
            <h2 class="text-2xl font-bold text-slate-800 mb-8 flex items-center gap-3">
                <span class="p-2 bg-slate-100 rounded-lg">📖</span> Referensi Rumus Utama
            </h2>
            <div class="section-grid">
                <div class="formula-card bg-white p-5 border rounded-2xl">
                    <h3 class="font-bold text-blue-600 text-sm mb-3">PANGKAT & AKAR</h3>
                    <div class="formula-box p-3 rounded text-xs">
                        aⁿ × aᵐ = aⁿ⁺ᵐ <br>
                        (aⁿ)ᵐ = aⁿᵐ <br>
                        a⁻ⁿ = 1/aⁿ
                    </div>
                </div>
                <div class="formula-card bg-white p-5 border rounded-2xl">
                    <h3 class="font-bold text-amber-600 text-sm mb-3">BANGUN RUANG</h3>
                    <div class="formula-box p-3 rounded text-xs">
                        V.Tabung = πr²t <br>
                        V.Kerucut = 1/3πr²t <br>
                        V.Bola = 4/3πr³
                    </div>
                </div>
                <div class="formula-card bg-white p-5 border rounded-2xl">
                    <h3 class="font-bold text-emerald-600 text-sm mb-3">STATISTIKA</h3>
                    <div class="formula-box p-3 rounded text-xs">
                        Mean = Σx / n <br>
                        Peluang = n(A) / n(S)
                    </div>
                </div>
            </div>
        </div>

        <!-- SECTION: 50 PREDIKSI SOAL -->
        <section id="prediksi" class="pt-10">
            <div class="mb-10">
                <h2 class="text-3xl font-black text-slate-900 mb-2">🔥 50 Bank Soal Prediksi TKA</h2>
                <p class="text-slate-500">Klik "Lihat Pembahasan" untuk memverifikasi jawabanmu.</p>
            </div>

            <div id="soal-container" class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <!-- Soal akan di-generate oleh JS -->
            </div>
        </section>
        
        <footer class="text-center text-slate-400 text-sm mt-24 pb-10 border-t pt-10">
            Fokus TKA SMP &bull; Simulasi 50 Soal Intensif &bull; 2026
        </footer>
    </div>

    <script>
        const daftarSoal = [
            // Kategori Bilangan & Aljabar
            { q: "Hasil dari 25 + (-13) - 17 adalah...", a: "-5", p: "25 - 13 = 12; 12 - 17 = -5" },
            { q: "Suhu udara di puncak gunung -5°C, sedangkan di kaki gunung 25°C. Selisih suhunya adalah...", a: "30°C", p: "25 - (-5) = 25 + 5 = 30" },
            { q: "Bentuk sederhana dari 3(2x - 4) - 2(x + 5) adalah...", a: "4x - 22", p: "6x - 12 - 2x - 10 = 4x - 22" },
            { q: "Jika 3x + 7 = 22, maka nilai x + 5 adalah...", a: "10", p: "3x = 15 -> x = 5. Maka 5 + 5 = 10" },
            { q: "Himpunan penyelesaian dari 2x - 3 < 7 untuk x bilangan asli adalah...", a: "{1, 2, 3, 4}", p: "2x < 10 -> x < 5. Bilangan asli: 1,2,3,4" },
            { q: "Hasil dari (2³)² × 2⁻² adalah...", a: "16", p: "2⁶ × 2⁻² = 2⁴ = 16" },
            { q: "Nilai dari √48 + 2√3 adalah...", a: "6√3", p: "√16·3 + 2√3 = 4√3 + 2√3 = 6√3" },
            { q: "Banyak himpunan bagian dari A = {a, b, c} adalah...", a: "8", p: "2ⁿ = 2³ = 8" },
            { q: "Dari 40 siswa, 25 suka basket, 20 suka voli, dan 5 tidak suka keduanya. Banyak yang suka keduanya...", a: "10", p: "40 - 5 = 35. (25 + 20) - 35 = 10" },
            { q: "Fungsi f(x) = 3x - 5. Nilai f(4) adalah...", a: "7", p: "3(4) - 5 = 12 - 5 = 7" },
            
            // Perbandingan & Aritmatika Sosial
            { q: "Perbandingan uang Andi dan Budi 3:5. Jika uang Budi Rp 50.000, uang Andi adalah...", a: "Rp 30.000", p: "3/5 × 50.000 = 30.000" },
            { q: "Sebuah peta skala 1:500.000. Jarak 4 cm pada peta mewakili jarak sebenarnya...", a: "20 km", p: "4 × 500.000 = 2.000.000 cm = 20 km" },
            { q: "Harga beli Rp 200.000, dijual rugi 10%. Harga jualnya...", a: "Rp 180.000", p: "200.000 - (10% × 200.000) = 180.000" },
            { q: "Bunga bank 12% per tahun. Tabungan awal Rp 1.000.000. Bunga setelah 6 bulan...", a: "Rp 60.000", p: "6/12 × 12% × 1.000.000 = 60.000" },
            { q: "Pembangunan jembatan selesai 20 hari oleh 12 orang. Jika ingin selesai 15 hari, butuh pekerja sebanyak...", a: "16 orang", p: "20 × 12 = 15 × x -> x = 240 / 15 = 16" },
            
            // Geometri & Bangun Ruang
            { q: "Besar sudut penyiku dari 35° adalah...", a: "55°", p: "90 - 35 = 55" },
            { q: "Sebuah segitiga siku-siku memiliki sisi 6 cm dan 8 cm. Panjang sisi miringnya...", a: "10 cm", p: "√(6² + 8²) = √100 = 10" },
            { q: "Luas lingkaran berdiameter 14 cm adalah...", a: "154 cm²", p: "22/7 × 7 × 7 = 154" },
            { q: "Banyak diagonal ruang pada kubus adalah...", a: "4", p: "Kubus memiliki 4 diagonal ruang (titik pojok ke pojok seberang)" },
            { q: "Volume tabung dengan r=10 cm dan t=7 cm adalah...", a: "2200 cm³", p: "22/7 × 10 × 10 × 7 = 2200" },
            { q: "Volume kerucut dengan r=7 cm dan t=9 cm adalah...", a: "462 cm³", p: "1/3 × 22/7 × 7 × 7 × 9 = 462" },
            { q: "Luas permukaan kubus dengan rusuk 5 cm adalah...", a: "150 cm²", p: "6 × 5² = 6 × 25 = 150" },
            { q: "Sebuah balok ukurannya 10x8x5 cm. Luas permukaannya...", a: "340 cm²", p: "2(10x8 + 10x5 + 8x5) = 2(80+50+40) = 340" },
            { q: "Bayangan titik (2,3) oleh translasi T(4, -1) adalah...", a: "(6, 2)", p: "(2+4, 3-1) = (6, 2)" },
            { q: "Refleksi titik (5, -2) terhadap sumbu X menghasilkan...", a: "(5, 2)", p: "(x, y) -> (x, -y). Maka (5, -(-2)) = (5, 2)" },
            
            // Barisan & Deret
            { q: "Suku ke-10 dari barisan 2, 5, 8, 11, ... adalah...", a: "29", p: "a=2, b=3. U10 = 2 + 9(3) = 29" },
            { q: "Jumlah 20 suku pertama dari 1 + 3 + 5 + ... adalah...", a: "400", p: "Sn = n² untuk bilangan ganjil. 20² = 400" },
            { q: "Suku ke-5 barisan geometri 3, 6, 12, ... adalah...", a: "48", p: "3 × 2⁴ = 3 × 16 = 48" },
            
            // Statistika & Peluang
            { q: "Mean dari data 6, 7, 8, 9, 10 adalah...", a: "8", p: "(6+7+8+9+10)/5 = 40/5 = 8" },
            { q: "Median dari data 5, 8, 7, 9, 6, 10, 5 adalah...", a: "7", p: "Urutkan: 5,5,6,7,8,9,10. Tengahnya 7" },
            { q: "Modus dari data 4, 5, 5, 6, 7, 5, 8 adalah...", a: "5", p: "Angka 5 muncul paling banyak (3 kali)" },
            { q: "Peluang muncul angka genap pada pelemparan sebuah dadu adalah...", a: "1/2", p: "Genap: {2,4,6} (3). Total: 6. 3/6 = 1/2" },
            { q: "Dua keping uang logam dilempar bersama. Peluang muncul keduanya Gambar adalah...", a: "1/4", p: "S={AA, AG, GA, GG}. GG cuma 1 dari 4" },
            { q: "Rata-rata 4 siswa 70. Jika ditambah 1 siswa nilainya 80, rata-rata menjadi...", a: "72", p: "(4x70 + 80)/5 = 360/5 = 72" },
            
            // Aljabar Lanjutan & Fungsi
            { q: "Gradien garis 2y = 4x + 6 adalah...", a: "2", p: "y = 2x + 3. Maka m = 2" },
            { q: "Persamaan garis melalui (0,0) dengan gradien 3 adalah...", a: "y = 3x", p: "y = mx + c. y = 3x + 0" },
            { q: "Hasil dari (x + 3)(x - 2) adalah...", a: "x² + x - 6", p: "x² - 2x + 3x - 6" },
            { q: "Pemfaktoran dari x² - 9 adalah...", a: "(x-3)(x+3)", p: "Selisih dua kuadrat" },
            { q: "Diketahui f(x) = ax + b. f(1)=3 dan f(2)=5. Rumus f(x) adalah...", a: "2x + 1", p: "b=1, a=2" },
            { q: "Penyelesaian dari 2x + y = 5 dan x - y = 1 adalah...", a: "x=2, y=1", p: "Jumlahkan: 3x=6 -> x=2. Maka y=1" },
            
            // Campuran & HOTS SMP
            { q: "Sebuah tangga 5m bersandar di tembok. Jarak kaki tangga ke tembok 3m. Tinggi tembok...", a: "4m", p: "√(5² - 3²) = 4" },
            { q: "Luas selimut tabung r=7, t=10...", a: "440", p: "2 × 22/7 × 7 × 10 = 440" },
            { q: "Banyak titik sudut pada limas segi-5 adalah...", a: "6", p: "n + 1 = 5 + 1 = 6" },
            { q: "Himpunan P = {bilangan prima < 10}. n(P) adalah...", a: "4", p: "{2,3,5,7}" },
            { q: "Jika sudut A dan B saling berpelurus, dan A=2x, B=x, maka x...", a: "60°", p: "3x = 180 -> x = 60" },
            { q: "Skala peta 1:200. Jarak 5cm mewakili...", a: "10m", p: "5 × 200 = 1000cm = 10m" },
            { q: "Jika f(x)=x², maka f(3)+f(2)=...", a: "13", p: "9 + 4 = 13" },
            { q: "Dua garis sejajar memiliki...", a: "Gradien sama", p: "Syarat sejajar m1 = m2" },
            { q: "Akar dari x² - 5x + 6 = 0 adalah...", a: "2 dan 3", p: "(x-2)(x-3) = 0" },
            { q: "Volume bola r=3 cm (dalam π) adalah...", a: "36π", p: "4/3 × π × 3³ = 4/3 × 27π = 36π" }
        ];

        function renderSoal() {
            const container = document.getElementById('soal-container');
            container.innerHTML = daftarSoal.map((s, i) => `
                <div class="soal-card">
                    <div class="flex items-start gap-3">
                        <span class="bg-slate-100 text-slate-600 font-bold px-2 py-1 rounded text-xs mt-1">#${i + 1}</span>
                        <div class="flex-1">
                            <p class="text-slate-800 font-medium mb-4 leading-relaxed">${s.q}</p>
                            
                            <details class="group border-t border-slate-100 pt-3">
                                <summary class="flex items-center justify-between cursor-pointer text-blue-600 font-bold text-xs uppercase tracking-wider">
                                    <span>Lihat Pembahasan</span>
                                    <span class="transition-transform group-open:rotate-180">▼</span>
                                </summary>
                                <div class="mt-4 p-4 bg-slate-50 rounded-xl border border-slate-100">
                                    <p class="text-xs font-bold text-slate-400 mb-1 uppercase">Jawaban:</p>
                                    <p class="text-slate-900 font-bold mb-3">${s.a}</p>
                                    <p class="text-xs font-bold text-slate-400 mb-1 uppercase">Logika:</p>
                                    <p class="text-slate-600 text-sm italic">${s.p}</p>
                                </div>
                            </details>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function filterFormulas() {
            const input = document.getElementById('searchInput');
            const filter = input.value.toLowerCase();
            const cards = document.getElementsByClassName('soal-card');

            for (let i = 0; i < cards.length; i++) {
                const text = cards[i].innerText.toLowerCase();
                cards[i].style.display = text.includes(filter) ? "" : "none";
            }
        }

        window.onload = renderSoal;
    </script>
</body>
</html>
