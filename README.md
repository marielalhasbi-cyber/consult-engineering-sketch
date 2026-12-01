<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CONSULT ENGINEERING SKETCH | Konsultasi Gambar Teknik & BIM</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts: Plus Jakarta Sans & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
    
    <!-- Font Awesome untuk Ikon Teknik & UI -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        heading: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    colors: {
                        sage: {
                            50: '#F2F9F5',
                            100: '#E1F2E8',
                            200: '#C3E5D2',
                            300: '#98D1B3',
                            400: '#65B58D',
                            500: '#3D996E',
                            600: '#2E7D5B', // Primary Soft Green
                            700: '#256349',
                            800: '#1F4F3C',
                            900: '#1A4132',
                        },
                        terra: {
                            50: '#FFF8F1',
                            100: '#FFEDD5',
                            200: '#FED7AA',
                            300: '#FDBA74',
                            400: '#FB923C', // Soft Warm Orange
                            500: '#F97316',
                            600: '#EA580C',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Animasi perpindahan tab / jendela */
        .tab-panel {
            display: none;
            animation: fadeSlideUp 0.45s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }
        .tab-panel.active {
            display: block;
        }
        @keyframes fadeSlideUp {
            from {
                opacity: 0;
                transform: translateY(14px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Garis grid blueprint halus pada background hero */
        .bg-blueprint-soft {
            background-color: #FFFFFF;
            background-image: 
                linear-gradient(to right, rgba(46, 125, 91, 0.045) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(46, 125, 91, 0.045) 1px, transparent 1px);
            background-size: 32px 32px;
        }

        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #F8FAFC;
        }
        ::-webkit-scrollbar-thumb {
            background: #98D1B3;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #2E7D5B;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-700 font-sans antialiased selection:bg-sage-200 selection:text-sage-900 flex flex-col min-h-screen">

    <!-- ==================== HEADER & NAVIGASI UTAMA ==================== -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-sage-100 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                
                <!-- Brand / Logo -->
                <button onclick="switchTab('home')" class="flex items-center gap-3 text-left group focus:outline-none">
                    <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-sage-600 to-sage-500 flex items-center justify-center text-white shadow-md shadow-sage-600/20 group-hover:scale-105 transition-transform">
                        <i class="fa-solid fa-compass-drafting text-xl"></i>
                    </div>
                    <div>
                        <span class="font-heading font-extrabold text-base sm:text-lg tracking-tight text-slate-800 block leading-tight">
                            CONSULT <span class="text-sage-600">ENGINEERING</span>
                        </span>
                        <span class="text-xs font-bold tracking-widest text-terra-500 uppercase block">
                            SKETCH &amp; BIM STUDIO
                        </span>
                    </div>
                </button>

                <!-- Desktop Navigation Tabs (4 Jendela Utama) -->
                <nav class="hidden md:flex items-center space-x-2 bg-sage-50/80 p-1.5 rounded-2xl border border-sage-100" aria-label="Menu Utama">
                    <button onclick="switchTab('home')" id="nav-home" class="nav-btn active px-5 py-2.5 rounded-xl text-sm font-semibold transition-all duration-200 flex items-center gap-2 bg-sage-600 text-white shadow-sm">
                        <i class="fa-solid fa-house text-xs"></i> HOME
                    </button>
                    <button onclick="switchTab('legality')" id="nav-legality" class="nav-btn px-5 py-2.5 rounded-xl text-sm font-semibold transition-all duration-200 flex items-center gap-2 text-slate-600 hover:text-sage-700 hover:bg-white">
                        <i class="fa-solid fa-file-shield text-xs"></i> LEGALYTI
                    </button>
                    <button onclick="switchTab('services')" id="nav-services" class="nav-btn px-5 py-2.5 rounded-xl text-sm font-semibold transition-all duration-200 flex items-center gap-2 text-slate-600 hover:text-sage-700 hover:bg-white">
                        <i class="fa-solid fa-layer-group text-xs"></i> SERVICES
                    </button>
                    <button onclick="switchTab('contact')" id="nav-contact" class="nav-btn px-5 py-2.5 rounded-xl text-sm font-semibold transition-all duration-200 flex items-center gap-2 text-slate-600 hover:text-sage-700 hover:bg-white">
                        <i class="fa-solid fa-headset text-xs"></i> CONTACT US
                    </button>
                </nav>

                <!-- Quick CTA Button Desktop -->
                <div class="hidden lg:flex items-center">
                    <button onclick="switchTab('contact')" class="px-4 py-2.5 rounded-xl bg-terra-50 hover:bg-terra-400 text-terra-600 hover:text-white border border-terra-200 text-xs font-bold tracking-wide transition-all duration-200 flex items-center gap-2">
                        <span class="w-2 h-2 rounded-full bg-terra-500 animate-pulse"></span>
                        Konsultasi Proyek
                    </button>
                </div>

                <!-- Mobile Menu Toggle -->
                <div class="md:hidden flex items-center">
                    <button onclick="toggleMobileMenu()" id="mobile-menu-btn" class="p-2.5 rounded-xl bg-sage-50 text-sage-700 hover:bg-sage-100 focus:outline-none">
                        <i class="fa-solid fa-bars text-xl"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Navigation Dropdown -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-sage-100 px-4 pt-3 pb-5 space-y-2 shadow-lg">
            <button onclick="switchTab('home'); toggleMobileMenu();" id="m-nav-home" class="w-full text-left px-4 py-3 rounded-xl text-sm font-bold bg-sage-600 text-white flex items-center gap-3">
                <i class="fa-solid fa-house w-4"></i> HOME
            </button>
            <button onclick="switchTab('legality'); toggleMobileMenu();" id="m-nav-legality" class="w-full text-left px-4 py-3 rounded-xl text-sm font-semibold text-slate-700 hover:bg-sage-50 flex items-center gap-3">
                <i class="fa-solid fa-file-shield w-4 text-sage-600"></i> LEGALYTI
            </button>
            <button onclick="switchTab('services'); toggleMobileMenu();" id="m-nav-services" class="w-full text-left px-4 py-3 rounded-xl text-sm font-semibold text-slate-700 hover:bg-sage-50 flex items-center gap-3">
                <i class="fa-solid fa-layer-group w-4 text-sage-600"></i> SERVICES
            </button>
            <button onclick="switchTab('contact'); toggleMobileMenu();" id="m-nav-contact" class="w-full text-left px-4 py-3 rounded-xl text-sm font-semibold text-slate-700 hover:bg-sage-50 flex items-center gap-3">
                <i class="fa-solid fa-headset w-4 text-terra-500"></i> CONTACT US
            </button>
        </div>
    </header>

    <!-- ==================== KONTEN UTAMA (4 JENDELA / TAB) ==================== -->
    <main class="flex-grow">

        <!-- ===================================================================== -->
        <!-- JENDELA 1: HOME                                                       -->
        <!-- ===================================================================== -->
        <section id="tab-home" class="tab-panel active">
            
            <!-- 1.1 Hero Section (Selamat Datang) -->
            <div class="bg-blueprint-soft border-b border-sage-100">
                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 lg:py-20">
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
                        
                        <!-- Teks Sambutan -->
                        <div class="lg:col-span-7 space-y-6">
                            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-sage-100/80 border border-sage-200 text-sage-800 text-xs font-semibold">
                                <i class="fa-solid fa-helmet-safety text-terra-500"></i>
                                Solusi Konsultasi Gambar Teknik &amp; Rekayasa Digital
                            </div>
                            
                            <h1 class="font-heading text-3xl sm:text-4xl lg:text-5xl font-extrabold text-slate-800 leading-tight">
                                Selamat Datang di <br>
                                <span class="text-sage-600">CONSULT ENGINEERING</span> 
                                <span class="text-terra-400">SKETCH</span>
                            </h1>
                            
                            <p class="text-base sm:text-lg text-slate-600 leading-relaxed max-w-2xl">
                                Mitra profesional Anda dalam perencanaan gambar kerja 2D/3D, pemodelan Building Information Modeling (BIM), rekayasa infrastruktur, dan analisis struktur presisi tinggi menggunakan <strong>AutoCAD, Revit, Civil 3D, SAP2000,</strong> dan <strong>SketchUp</strong>.
                            </p>

                            <!-- Software Pills -->
                            <div class="flex flex-wrap gap-2 pt-1">
                                <span class="px-3 py-1 rounded-lg bg-white border border-sage-200 text-xs font-bold text-slate-700 shadow-xs">AutoCAD</span>
                                <span class="px-3 py-1 rounded-lg bg-white border border-sage-200 text-xs font-bold text-slate-700 shadow-xs">Autodesk Revit</span>
                                <span class="px-3 py-1 rounded-lg bg-white border border-sage-200 text-xs font-bold text-slate-700 shadow-xs">Civil 3D</span>
                                <span class="px-3 py-1 rounded-lg bg-white border border-sage-200 text-xs font-bold text-slate-700 shadow-xs">SAP2000</span>
                                <span class="px-3 py-1 rounded-lg bg-white border border-sage-200 text-xs font-bold text-slate-700 shadow-xs">SketchUp</span>
                            </div>

                            <!-- Tombol CTA -->
                            <div class="flex flex-col sm:flex-row gap-3.5 pt-2">
                                <button onclick="switchTab('services')" class="px-6 py-3.5 rounded-xl bg-sage-600 hover:bg-sage-700 text-white font-semibold text-sm shadow-lg shadow-sage-600/20 transition-all flex items-center justify-center gap-2">
                                    Jelajahi Jasa &amp; Pelatihan <i class="fa-solid fa-arrow-right"></i>
                                </button>
                                <button onclick="switchTab('contact')" class="px-6 py-3.5 rounded-xl bg-terra-400 hover:bg-terra-500 text-white font-semibold text-sm shadow-lg shadow-terra-400/20 transition-all flex items-center justify-center gap-2">
                                    <i class="fa-regular fa-paper-plane"></i> Konsultasi Gratis Sekarang
                                </button>
                            </div>
                        </div>

                        <!-- Visual Hero (Foto Lokasi Konstruksi + Preview Teknis) -->
                        <div class="lg:col-span-5">
                            <div class="relative rounded-3xl overflow-hidden bg-white p-3 shadow-xl border border-sage-100">
                                <img 
                                    src="https://images.unsplash.com/photo-1541888946425-d81bb19240f5?auto=format&fit=crop&w=1000&q=80" 
                                    onerror="this.src='https://placehold.co/800x600/E1F2E8/2E7D5B?text=Lokasi+Proyek+Konstruksi'"
                                    alt="Lokasi Proyek Konstruksi Gedung dan Infrastruktur" 
                                    class="w-full h-72 sm:h-80 object-cover rounded-2xl"
                                >
                                <!-- Floating Info Card -->
                                <div class="mt-3 p-4 rounded-2xl bg-sage-50 border border-sage-100 flex items-center justify-between gap-4">
                                    <div class="flex items-center gap-3">
                                        <div class="w-10 h-10 rounded-xl bg-terra-100 text-terra-600 flex items-center justify-center shrink-0">
                                            <i class="fa-solid fa-check-double"></i>
                                        </div>
                                        <div>
                                            <p class="text-xs font-bold text-slate-800">Standar SNI &amp; ISO CAD/BIM</p>
                                            <p class="text-xs text-slate-500">Siap untuk Shop Drawing &amp; As-Built</p>
                                        </div>
                                    </div>
                                    <span class="px-3 py-1 rounded-full bg-sage-600 text-white text-xs font-bold">100% Akurat</span>
                                </div>
                            </div>
                        </div>

                    </div>
                </div>
            </div>

            <!-- 1.2 Penjelasan Tentang CONSULT ENGINEERING SKETCH -->
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
                <div class="bg-white rounded-3xl p-6 sm:p-10 shadow-sm border border-sage-100">
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                        <div class="lg:col-span-5">
                            <div class="relative rounded-2xl overflow-hidden border border-sage-200 shadow-md">
                                <img 
                                    src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&w=900&q=80" 
                                    onerror="this.src='https://placehold.co/800x600/FFF8F1/EA580C?text=Tim+Konsultan+Lapangan'"
                                    alt="Insinyur Meninjau Gambar Kerja di Lokasi Konstruksi" 
                                    class="w-full h-64 sm:h-72 object-cover"
                                >
                                <div class="absolute bottom-3 left-3 right-3 bg-white/95 backdrop-blur-xs px-4 py-2.5 rounded-xl border border-sage-100">
                                    <p class="text-xs font-semibold text-sage-800 flex items-center gap-2">
                                        <i class="fa-solid fa-location-dot text-terra-500"></i>
                                        Sinkronisasi Desain Studio &amp; Kondisi Aktual Lapangan
                                    </p>
                                </div>
                            </div>
                        </div>
                        <div class="lg:col-span-7 space-y-4">
                            <span class="text-xs font-bold uppercase tracking-wider text-terra-500">Tentang Kami</span>
                            <h2 class="font-heading text-2xl sm:text-3xl font-bold text-slate-800">
                                Mengenal <span class="text-sage-600">CONSULT ENGINEERING SKETCH</span>
                            </h2>
                            <p class="text-slate-600 leading-relaxed">
                                <strong>CONSULT ENGINEERING SKETCH</strong> adalah studio konsultan gambar teknik dan rekayasa konstruksi yang berdedikasi menjembatani ide rancangan arsitektur maupun rekayasa sipil menjadi dokumen teknis yang presisi, mudah dibaca oleh pelaksana lapangan, dan lolos uji kelayakan struktur.
                            </p>
                            <p class="text-slate-600 leading-relaxed">
                                Kami memadukan penguasaan lima perangkat lunak standar industri konstruksi global—<strong>AutoCAD</strong> untuk detail drafting 2D, <strong>Autodesk Revit</strong> untuk koordinasi BIM terpadu, <strong>Civil 3D</strong> untuk rekayasa lahan &amp; jalan, <strong>SAP2000</strong> untuk analisis keamanan struktur, serta <strong>SketchUp</strong> untuk visualisasi spasial 3D yang komunikatif. Selain jasa produksi gambar proyek, kami juga membuka layanan bimbingan serta pelatihan praktis bagi mahasiswa teknik, drafter, maupun tim perusahaan konstruksi.
                            </p>
                            <div class="grid grid-cols-2 sm:grid-cols-3 gap-4 pt-3">
                                <div class="p-3.5 rounded-2xl bg-sage-50 border border-sage-100">
                                    <p class="font-heading text-xl font-extrabold text-sage-700">5 Software</p>
                                    <p class="text-xs text-slate-600 mt-0.5">Ekosistem CAD, BIM &amp; Struktur</p>
                                </div>
                                <div class="p-3.5 rounded-2xl bg-terra-50 border border-terra-100">
                                    <p class="font-heading text-xl font-extrabold text-terra-600">Presisi Tinggi</p>
                                    <p class="text-xs text-slate-600 mt-0.5">Minim Revisi &amp; Clash Lapangan</p>
                                </div>
                                <div class="p-3.5 rounded-2xl bg-sage-50 border border-sage-100 col-span-2 sm:col-span-1">
                                    <p class="font-heading text-xl font-extrabold text-sage-700">Jasa &amp; Kursus</p>
                                    <p class="text-xs text-slate-600 mt-0.5">Pengerjaan Proyek &amp; Mentoring</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- 1.3 Penjelasan Masalah dalam Menggambar Teknik & Solusi Kami -->
            <div class="bg-sage-50/70 border-y border-sage-100 py-16">
                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="text-center max-w-3xl mx-auto mb-12">
                        <span class="px-3 py-1 rounded-full bg-terra-100 text-terra-600 text-xs font-bold uppercase tracking-wider">Tantangan &amp; Solusi Teknik</span>
                        <h2 class="font-heading text-2xl sm:text-3xl font-bold text-slate-800 mt-3">
                            Masalah Umum dalam Menggambar Teknik &amp; Cara Kami Mengatasinya
                        </h2>
                        <p class="text-slate-600 text-sm sm:text-base mt-3">
                            Kesalahan kecil pada gambar perencanaan dapat berdampak besar pada pembengkakan biaya dan keterlambatan proyek di lokasi konstruksi.
                        </p>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                        <!-- Masalah 1 -->
                        <div class="bg-white rounded-2xl p-6 border border-sage-100 shadow-xs hover:shadow-md transition-shadow">
                            <div class="w-11 h-11 rounded-xl bg-terra-100 text-terra-600 flex items-center justify-center mb-4">
                                <i class="fa-solid fa-triangle-exclamation text-lg"></i>
                            </div>
                            <h3 class="font-heading font-bold text-lg text-slate-800 mb-2">1. Bentrokan Desain (Clash MEP &amp; Struktur)</h3>
                            <p class="text-sm text-slate-600 mb-4 leading-relaxed">
                                Pipa saluran air, ducting AC, dan jalur kabel sering kali menabrak balok atau kolom struktur saat dikerjakan di lapangan karena gambar 2D dikerjakan terpisah.
                            </p>
                            <div class="p-3 rounded-xl bg-sage-50 border border-sage-200 text-xs text-sage-800">
                                <strong>Solusi Kami:</strong> Integrasi pemodelan 3D BIM di <em>Autodesk Revit</em> untuk mendeteksi dan menyelesaikan tabrakan (Clash Detection) sebelum konstruksi dimulai.
                            </div>
                        </div>

                        <!-- Masalah 2 -->
                        <div class="bg-white rounded-2xl p-6 border border-sage-100 shadow-xs hover:shadow-md transition-shadow">
                            <div class="w-11 h-11 rounded-xl bg-terra-100 text-terra-600 flex items-center justify-center mb-4">
                                <i class="fa-solid fa-ruler-combined text-lg"></i>
                            </div>
                            <h3 class="font-heading font-bold text-lg text-slate-800 mb-2">2. Gambar Tidak Sinkron &amp; Sulit Dibaca</h3>
                            <p class="text-sm text-slate-600 mb-4 leading-relaxed">
                                Perbedaan elevasi antara denah, tampak, dan potongan (misal: <span class="font-mono text-xs bg-slate-100 px-1 rounded">LT.1 ±0.00</span> hingga <span class="font-mono text-xs bg-slate-100 px-1 rounded">LT.DAK</span>) membuat tukang/mandor bingung membaca detail sambungan.
                            </p>
                            <div class="p-3 rounded-xl bg-sage-50 border border-sage-200 text-xs text-sage-800">
                                <strong>Solusi Kami:</strong> Standarisasi layer, notasi, skala, dan potongan detail presisi di <em>AutoCAD</em> serta visualisasi 3D <em>SketchUp</em> yang komunikatif.
                            </div>
                        </div>

                        <!-- Masalah 3 -->
                        <div class="bg-white rounded-2xl p-6 border border-sage-100 shadow-xs hover:shadow-md transition-shadow">
                            <div class="w-11 h-11 rounded-xl bg-terra-100 text-terra-600 flex items-center justify-center mb-4">
                                <i class="fa-solid fa-building-circle-exclamation text-lg"></i>
                            </div>
                            <h3 class="font-heading font-bold text-lg text-slate-800 mb-2">3. Dimensi Struktur Tanpa Analisis Beban</h3>
                            <p class="text-sm text-slate-600 mb-4 leading-relaxed">
                                Penentuan dimensi balok, kolom, dan pondasi hanya berdasarkan perkiraan tanpa simulasi beban gempa, angin, dan kombinasi pembebanan SNI.
                            </p>
                            <div class="p-3 rounded-xl bg-sage-50 border border-sage-200 text-xs text-sage-800">
                                <strong>Solusi Kami:</strong> Pemodelan elemen hingga dan analisis gaya dalam menggunakan <em>SAP2000</em> agar struktur aman sekaligus efisien biaya material.
                            </div>
                        </div>

                        <!-- Masalah 4 -->
                        <div class="bg-white rounded-2xl p-6 border border-sage-100 shadow-xs hover:shadow-md transition-shadow">
                            <div class="w-11 h-11 rounded-xl bg-terra-100 text-terra-600 flex items-center justify-center mb-4">
                                <i class="fa-solid fa-mountain-sun text-lg"></i>
                            </div>
                            <h3 class="font-heading font-bold text-lg text-slate-800 mb-2">4. Melesetnya Perhitungan Cut &amp; Fill Lahan</h3>
                            <p class="text-sm text-slate-600 mb-4 leading-relaxed">
                                Pengolahan kontur tanah dan trase jalan/drainase secara manual rawan menghasilkan selisih volume galian dan timbunan yang merugikan anggaran.
                            </p>
                            <div class="p-3 rounded-xl bg-sage-50 border border-sage-200 text-xs text-sage-800">
                                <strong>Solusi Kami:</strong> Pemodelan permukaan digital (TIN Surface), alinyemen jalan, dan profil memanjang/melintang otomatis di <em>Civil 3D</em>.
                            </div>
                        </div>

                        <!-- Masalah 5 -->
                        <div class="bg-white rounded-2xl p-6 border border-sage-100 shadow-xs hover:shadow-md transition-shadow">
                            <div class="w-11 h-11 rounded-xl bg-terra-100 text-terra-600 flex items-center justify-center mb-4">
                                <i class="fa-solid fa-clock-rotate-left text-lg"></i>
                            </div>
                            <h3 class="font-heading font-bold text-lg text-slate-800 mb-2">5. Keterlambatan Revisi &amp; Deadline Tender</h3>
                            <p class="text-sm text-slate-600 mb-4 leading-relaxed">
                                Perubahan desain mendadak menjelang tender atau pelaksanaan sering kali membuat tim internal kewalahan mengejar tenggat waktu penyerahan dokumen.
                            </p>
                            <div class="p-3 rounded-xl bg-sage-50 border border-sage-200 text-xs text-sage-800">
                                <strong>Solusi Kami:</strong> Dukungan tim drafter &amp; engineer siap pakai dengan alur kerja terstruktur dan waktu pengerjaan yang terukur.
                            </div>
                        </div>

                        <!-- Masalah 6 -->
                        <div class="bg-white rounded-2xl p-6 border border-sage-100 shadow-xs hover:shadow-md transition-shadow">
                            <div class="w-11 h-11 rounded-xl bg-terra-100 text-terra-600 flex items-center justify-center mb-4">
                                <i class="fa-solid fa-laptop-code text-lg"></i>
                            </div>
                            <h3 class="font-heading font-bold text-lg text-slate-800 mb-2">6. Kurangnya Penguasaan Software Teknik</h3>
                            <p class="text-sm text-slate-600 mb-4 leading-relaxed">
                                Banyak mahasiswa maupun staf teknik kesulitan mempelajari fitur lanjutan AutoCAD, Revit, Civil 3D, SAP2000, dan SketchUp secara otodidak.
                            </p>
                            <div class="p-3 rounded-xl bg-sage-50 border border-sage-200 text-xs text-sage-800">
                                <strong>Solusi Kami:</strong> Layanan pendampingan dan kursus privat/grup berbasis studi kasus proyek nyata dari nol hingga mahir.
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- 1.4 Ringkasan Jasa Layanan (5 Aplikasi Utama) -->
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
                <div class="flex flex-col md:flex-row md:items-end justify-between mb-10 gap-4">
                    <div>
                        <span class="text-xs font-bold uppercase tracking-wider text-sage-600">Layanan &amp; Keahlian Perangkat Lunak</span>
                        <h2 class="font-heading text-2xl sm:text-3xl font-bold text-slate-800 mt-1">
                            Jasa Layanan Gambar Teknik &amp; Pelatihan
                        </h2>
                    </div>
                    <button onclick="switchTab('services')" class="text-sm font-bold text-terra-600 hover:text-terra-500 flex items-center gap-2 self-start md:self-auto">
                        Lihat Detail Semua Paket Layanan <i class="fa-solid fa-arrow-right"></i>
                    </button>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-5">
                    <!-- AutoCAD -->
                    <div class="bg-white rounded-2xl p-5 border border-sage-100 shadow-xs hover:border-sage-400 transition-all flex flex-col justify-between">
                        <div>
                            <div class="w-12 h-12 rounded-xl bg-rose-50 text-rose-600 font-heading font-extrabold flex items-center justify-center text-lg mb-4 border border-rose-100">
                                CAD
                            </div>
                            <h3 class="font-heading font-bold text-base text-slate-800">AutoCAD 2D/3D</h3>
                            <p class="text-xs text-slate-500 mt-2 leading-relaxed">
                                DED (Detail Engineering Design), Shop Drawing, As-Built Drawing, denah, tampak, dan potongan arsitektur/sipil.
                            </p>
                        </div>
                        <span class="mt-4 inline-block text-[11px] font-semibold text-sage-700 bg-sage-50 px-2.5 py-1 rounded-lg w-fit">Jasa &amp; Kursus</span>
                    </div>

                    <!-- Revit -->
                    <div class="bg-white rounded-2xl p-5 border border-sage-100 shadow-xs hover:border-sage-400 transition-all flex flex-col justify-between">
                        <div>
                            <div class="w-12 h-12 rounded-xl bg-blue-50 text-blue-600 font-heading font-extrabold flex items-center justify-center text-lg mb-4 border border-blue-100">
                                RVT
                            </div>
                            <h3 class="font-heading font-bold text-base text-slate-800">Autodesk Revit</h3>
                            <p class="text-xs text-slate-500 mt-2 leading-relaxed">
                                Pemodelan BIM Arsitektur, Struktur, dan MEP terintegrasi, Clash Detection, serta ekstraksi volume material (BOQ).
                            </p>
                        </div>
                        <span class="mt-4 inline-block text-[11px] font-semibold text-sage-700 bg-sage-50 px-2.5 py-1 rounded-lg w-fit">Jasa &amp; Kursus</span>
                    </div>

                    <!-- Civil 3D -->
                    <div class="bg-white rounded-2xl p-5 border border-sage-100 shadow-xs hover:border-sage-400 transition-all flex flex-col justify-between">
                        <div>
                            <div class="w-12 h-12 rounded-xl bg-emerald-50 text-emerald-600 font-heading font-extrabold flex items-center justify-center text-lg mb-4 border border-emerald-100">
                                C3D
                            </div>
                            <h3 class="font-heading font-bold text-base text-slate-800">Civil 3D</h3>
                            <p class="text-xs text-slate-500 mt-2 leading-relaxed">
                                Pengolahan kontur topografi, perencanaan geometrik jalan, saluran drainase, grading lahan, dan volume Cut &amp; Fill.
                            </p>
                        </div>
                        <span class="mt-4 inline-block text-[11px] font-semibold text-sage-700 bg-sage-50 px-2.5 py-1 rounded-lg w-fit">Jasa &amp; Kursus</span>
                    </div>

                    <!-- SAP2000 -->
                    <div class="bg-white rounded-2xl p-5 border border-sage-100 shadow-xs hover:border-sage-400 transition-all flex flex-col justify-between">
                        <div>
                            <div class="w-12 h-12 rounded-xl bg-amber-50 text-amber-600 font-heading font-extrabold flex items-center justify-center text-lg mb-4 border border-amber-100">
                                SAP
                            </div>
                            <h3 class="font-heading font-bold text-base text-slate-800">SAP2000</h3>
                            <p class="text-xs text-slate-500 mt-2 leading-relaxed">
                                Analisis &amp; desain struktur gedung bertingkat, rangka baja, jembatan, beton bertulang, serta laporan perhitungan struktur.
                            </p>
                        </div>
                        <span class="mt-4 inline-block text-[11px] font-semibold text-sage-700 bg-sage-50 px-2.5 py-1 rounded-lg w-fit">Jasa &amp; Kursus</span>
                    </div>

                    <!-- SketchUp -->
                    <div class="bg-white rounded-2xl p-5 border border-sage-100 shadow-xs hover:border-sage-400 transition-all flex flex-col justify-between">
                        <div>
                            <div class="w-12 h-12 rounded-xl bg-terra-50 text-terra-600 font-heading font-extrabold flex items-center justify-center text-lg mb-4 border border-terra-100">
                                SKP
                            </div>
                            <h3 class="font-heading font-bold text-base text-slate-800">SketchUp 3D</h3>
                            <p class="text-xs text-slate-500 mt-2 leading-relaxed">
                                Pemodelan 3D massing bangunan, visualisasi eksterior/interior, animasi tahapan konstruksi, dan rendering presentasi.
                            </p>
                        </div>
                        <span class="mt-4 inline-block text-[11px] font-semibold text-sage-700 bg-sage-50 px-2.5 py-1 rounded-lg w-fit">Jasa &amp; Kursus</span>
                    </div>
                </div>
            </div>

            <!-- 1.5 Skema Rangkaian Kegiatan (Alur Kerja / Workflow) -->
            <div class="bg-white border-y border-sage-100 py-16">
                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="text-center max-w-2xl mx-auto mb-12">
                        <span class="px-3 py-1 rounded-full bg-sage-100 text-sage-700 text-xs font-bold uppercase tracking-wider">Alur Kerja Sistematis</span>
                        <h2 class="font-heading text-2xl sm:text-3xl font-bold text-slate-800 mt-3">
                            Skema Rangkaian Kegiatan Konsultasi
                        </h2>
                        <p class="text-slate-600 text-sm mt-2">
                            Setiap proyek maupun bimbingan teknis dijalankan melalui 6 tahapan terukur demi menjamin ketepatan waktu dan kualitas hasil.
                        </p>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 relative">
                        <!-- Step 1 -->
                        <div class="p-6 rounded-2xl bg-sage-50/60 border border-sage-200/80 relative">
                            <div class="flex items-center justify-between mb-4">
                                <span class="w-9 h-9 rounded-full bg-sage-600 text-white font-heading font-bold text-sm flex items-center justify-center shadow-sm">01</span>
                                <i class="fa-solid fa-comments text-sage-400 text-xl"></i>
                            </div>
                            <h3 class="font-heading font-bold text-base text-slate-800">Konsultasi &amp; Pengumpulan Data</h3>
                            <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                                Diskusi kebutuhan proyek, sketsa awal, data ukur/topografi, TOR (Term of Reference), serta penentuan software dan target waktu.
                            </p>
                        </div>

                        <!-- Step 2 -->
                        <div class="p-6 rounded-2xl bg-sage-50/60 border border-sage-200/80 relative">
                            <div class="flex items-center justify-between mb-4">
                                <span class="w-9 h-9 rounded-full bg-sage-600 text-white font-heading font-bold text-sm flex items-center justify-center shadow-sm">02</span>
                                <i class="fa-solid fa-magnifying-glass-chart text-sage-400 text-xl"></i>
                            </div>
                            <h3 class="font-heading font-bold text-base text-slate-800">Review Teknis &amp; Penawaran</h3>
                            <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                                Peninjauan kelengkapan data lapangan/eksisting, penyusunan daftar lembar gambar (Drawing List), serta kesepakatan RAB &amp; jadwal kerja.
                            </p>
                        </div>

                        <!-- Step 3 -->
                        <div class="p-6 rounded-2xl bg-terra-50/60 border border-terra-200/80 relative">
                            <div class="flex items-center justify-between mb-4">
                                <span class="w-9 h-9 rounded-full bg-terra-400 text-white font-heading font-bold text-sm flex items-center justify-center shadow-sm">03</span>
                                <i class="fa-solid fa-compass-drafting text-terra-400 text-xl"></i>
                            </div>
                            <h3 class="font-heading font-bold text-base text-slate-800">Pemodelan &amp; Drafting Gambar</h3>
                            <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                                Proses penggambaran 2D/3D, simulasi analisis struktur (SAP2000), atau koordinasi BIM (Revit/Civil 3D/SketchUp) oleh tim ahli.
                            </p>
                        </div>

                        <!-- Step 4 -->
                        <div class="p-6 rounded-2xl bg-terra-50/60 border border-terra-200/80 relative">
                            <div class="flex items-center justify-between mb-4">
                                <span class="w-9 h-9 rounded-full bg-terra-400 text-white font-heading font-bold text-sm flex items-center justify-center shadow-sm">04</span>
                                <i class="fa-solid fa-shield-halved text-terra-400 text-xl"></i>
                            </div>
                            <h3 class="font-heading font-bold text-base text-slate-800">Quality Control &amp; Clash Check</h3>
                            <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                                Pemeriksaan internal kesesuaian dimensi, elevasi, standar notasi gambar teknik, serta pengecekan bentrokan antar elemen konstruksi.
                            </p>
                        </div>

                        <!-- Step 5 -->
                        <div class="p-6 rounded-2xl bg-sage-50/60 border border-sage-200/80 relative">
                            <div class="flex items-center justify-between mb-4">
                                <span class="w-9 h-9 rounded-full bg-sage-600 text-white font-heading font-bold text-sm flex items-center justify-center shadow-sm">05</span>
                                <i class="fa-solid fa-pen-to-square text-sage-400 text-xl"></i>
                            </div>
                            <h3 class="font-heading font-bold text-base text-slate-800">Asistensi &amp; Revisi Klien</h3>
                            <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                                Presentasi progres desain kepada klien/pengawas lapangan untuk mendapatkan masukan penyempurnaan hingga disetujui (Approved).
                            </p>
                        </div>

                        <!-- Step 6 -->
                        <div class="p-6 rounded-2xl bg-sage-50/60 border border-sage-200/80 relative">
                            <div class="flex items-center justify-between mb-4">
                                <span class="w-9 h-9 rounded-full bg-sage-600 text-white font-heading font-bold text-sm flex items-center justify-center shadow-sm">06</span>
                                <i class="fa-solid fa-folder-open text-sage-400 text-xl"></i>
                            </div>
                            <h3 class="font-heading font-bold text-base text-slate-800">Serah Terima Dokumen Final</h3>
                            <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                                Penyerahan seluruh master file siap pakai (<code>.dwg</code>, <code>.rvt</code>, <code>.sdb</code>, <code>.skp</code>) beserta dokumen cetak <code>.pdf</code> dan laporan analisis.
                            </p>
                        </div>
                    </div>
                </div>
            </div>

            <!-- 1.6 Galeri Hasil Gambar Teknik (3 Gambar User) & Dokumentasi Lokasi Konstruksi -->
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
                <div class="text-center max-w-3xl mx-auto mb-10">
                    <span class="px-3 py-1 rounded-full bg-terra-100 text-terra-600 text-xs font-bold uppercase tracking-wider">Portofolio &amp; Lapangan</span>
                    <h2 class="font-heading text-2xl sm:text-3xl font-bold text-slate-800 mt-3">
                        Cuplikan Pemodelan Teknik &amp; Lokasi Konstruksi
                    </h2>
                    <p class="text-slate-600 text-sm mt-2">
                        Klik pada gambar mana saja untuk memperbesar dan melihat detail pemodelan struktur, BIM MEP, potongan arsitektur, serta aktivitas konstruksi lapangan.
                    </p>
                </div>

                <!-- Grid 6 Gambar: 3 Gambar Teknis dari User + 3 Gambar Lokasi Konstruksi -->
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                    
                    <!-- GAMBAR USER 1: Analisis Struktur 3D SAP2000 -->
                    <div onclick="openLightbox('50c41bd5-45bd-40f4-b355-e41eb05cad21.jpg', 'Analisis Struktur Gedung 3D - SAP2000', 'Pemodelan elemen balok, kolom, pelat lantai, dan core wall bertingkat di SAP2000 untuk simulasi kekakuan dan beban struktur.')" class="group cursor-pointer bg-white rounded-2xl overflow-hidden border border-sage-200 shadow-xs hover:shadow-xl transition-all">
                        <div class="relative h-56 bg-slate-100 overflow-hidden">
                            <img 
                                src="50c41bd5-45bd-40f4-b355-e41eb05cad21.jpg" 
                                onerror="this.src='https://placehold.co/800x500/E1F2E8/2E7D5B?text=SAP2000+3D+Structure'"
                                alt="Pemodelan Analisis Struktur 3D SAP2000" 
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                            >
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-lg bg-sage-600 text-white text-xs font-bold shadow-xs">
                                SAP2000 3D View
                            </span>
                            <div class="absolute inset-0 bg-slate-900/0 group-hover:bg-slate-900/20 transition-colors flex items-center justify-center">
                                <span class="opacity-0 group-hover:opacity-100 bg-white/95 text-slate-800 px-3 py-1.5 rounded-full text-xs font-bold shadow-md transition-opacity">
                                    <i class="fa-solid fa-magnifying-glass-plus mr-1 text-sage-600"></i> Perbesar Gambar
                                </span>
                            </div>
                        </div>
                        <div class="p-4">
                            <h3 class="font-heading font-bold text-sm text-slate-800">Pemodelan &amp; Analisis Struktur 3D</h3>
                            <p class="text-xs text-slate-500 mt-1">Simulasi portal rangka beton/baja bertingkat &amp; tumpuan pondasi menggunakan SAP2000.</p>
                        </div>
                    </div>

                    <!-- GAMBAR USER 2: Pemodelan BIM Struktur Baja & MEP Revit -->
                    <div onclick="openLightbox('e0843c78-da3e-4d3a-a76b-1b3b19f66d32.jpg', 'Koordinasi BIM 3D Struktur Baja & MEP - Autodesk Revit', 'Integrasi model struktur rangka baja (bracing, kolom WF, balok) dengan jalur utilitas mekanikal, elektrikal, dan plumbing (MEP) untuk mencegah clash di lapangan.')" class="group cursor-pointer bg-white rounded-2xl overflow-hidden border border-sage-200 shadow-xs hover:shadow-xl transition-all">
                        <div class="relative h-56 bg-slate-100 overflow-hidden">
                            <img 
                                src="e0843c78-da3e-4d3a-a76b-1b3b19f66d32.jpg" 
                                onerror="this.src='https://placehold.co/800x500/FFF8F1/EA580C?text=BIM+3D+Struktur+%26+MEP'"
                                alt="Pemodelan BIM 3D Struktur Baja dan MEP" 
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                            >
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-lg bg-terra-500 text-white text-xs font-bold shadow-xs">
                                Revit BIM 3D
                            </span>
                            <div class="absolute inset-0 bg-slate-900/0 group-hover:bg-slate-900/20 transition-colors flex items-center justify-center">
                                <span class="opacity-0 group-hover:opacity-100 bg-white/95 text-slate-800 px-3 py-1.5 rounded-full text-xs font-bold shadow-md transition-opacity">
                                    <i class="fa-solid fa-magnifying-glass-plus mr-1 text-terra-500"></i> Perbesar Gambar
                                </span>
                            </div>
                        </div>
                        <div class="p-4">
                            <h3 class="font-heading font-bold text-sm text-slate-800">Koordinasi BIM Struktur Baja &amp; MEP</h3>
                            <p class="text-xs text-slate-500 mt-1">Detailing sambungan baja, dinding bata, serta instalasi pipa &amp; ducting MEP bebas bentrokan.</p>
                        </div>
                    </div>

                    <!-- GAMBAR USER 3: Gambar Kerja Potongan A-A AutoCAD -->
                    <div onclick="openLightbox('bbbbf046-9d5f-4e4a-80b2-b50d7132c1e5.jpg', 'Gambar Kerja DED Potongan A-A (Skala 1:150) - AutoCAD', 'Gambar kerja potongan melintang bangunan gedung 8 lantai + dak lengkap dengan elevasi lantai, grid as bangunan, pondasi tiang, serta legenda kode finishing dinding.')" class="group cursor-pointer bg-white rounded-2xl overflow-hidden border border-sage-200 shadow-xs hover:shadow-xl transition-all">
                        <div class="relative h-56 bg-slate-100 overflow-hidden">
                            <img 
                                src="bbbbf046-9d5f-4e4a-80b2-b50d7132c1e5.jpg" 
                                onerror="this.src='https://placehold.co/800x500/E1F2E8/2E7D5B?text=AutoCAD+Potongan+A-A'"
                                alt="Gambar Kerja Potongan A-A Gedung 8 Lantai AutoCAD" 
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                            >
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-lg bg-slate-800 text-white text-xs font-bold shadow-xs">
                                AutoCAD DED 2D
                            </span>
                            <div class="absolute inset-0 bg-slate-900/0 group-hover:bg-slate-900/20 transition-colors flex items-center justify-center">
                                <span class="opacity-0 group-hover:opacity-100 bg-white/95 text-slate-800 px-3 py-1.5 rounded-full text-xs font-bold shadow-md transition-opacity">
                                    <i class="fa-solid fa-magnifying-glass-plus mr-1 text-sage-600"></i> Perbesar Gambar
                                </span>
                            </div>
                        </div>
                        <div class="p-4">
                            <h3 class="font-heading font-bold text-sm text-slate-800">Gambar Kerja Potongan A-A Gedung</h3>
                            <p class="text-xs text-slate-500 mt-1">Detail elevasi lantai LT.1 s/d LT.DAK, sistem pondasi, dan spesifikasi finishing arsitektur.</p>
                        </div>
                    </div>

                    <!-- GAMBAR KONSTRUKSI 4 -->
                    <div onclick="openLightbox('https://images.unsplash.com/photo-1503387762-592deb58ef4e?auto=format&fit=crop&w=1200&q=85', 'Pengecekan Gambar Kerja (Shop Drawing) di Proyek', 'Tim pelaksana dan konsultan mencocokkan gambar kerja cetak dengan progres struktur rangka gedung di lokasi konstruksi.')" class="group cursor-pointer bg-white rounded-2xl overflow-hidden border border-sage-200 shadow-xs hover:shadow-xl transition-all">
                        <div class="relative h-56 bg-slate-100 overflow-hidden">
                            <img 
                                src="https://images.unsplash.com/photo-1503387762-592deb58ef4e?auto=format&fit=crop&w=900&q=80" 
                                onerror="this.src='https://placehold.co/800x500/E1F2E8/2E7D5B?text=Lokasi+Konstruksi+Gedung'"
                                alt="Inspeksi Gambar Kerja di Lokasi Konstruksi" 
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                            >
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-lg bg-sage-700 text-white text-xs font-bold shadow-xs">
                                Lokasi Konstruksi
                            </span>
                        </div>
                        <div class="p-4">
                            <h3 class="font-heading font-bold text-sm text-slate-800">Implementasi Shop Drawing Lapangan</h3>
                            <p class="text-xs text-slate-500 mt-1">Verifikasi dimensi as bangunan dan detail pembesian bersama tim pelaksana proyek.</p>
                        </div>
                    </div>

                    <!-- GAMBAR KONSTRUKSI 5 -->
                    <div onclick="openLightbox('https://images.unsplash.com/photo-1581094794329-c8112a89af12?auto=format&fit=crop&w=1200&q=85', 'Survei Topografi & Pekerjaan Infrastruktur Sipil', 'Pengambilan data kontur lapangan dan pematokan koordinat (staking out) hasil olahan Civil 3D untuk pekerjaan jalan dan drainase.')" class="group cursor-pointer bg-white rounded-2xl overflow-hidden border border-sage-200 shadow-xs hover:shadow-xl transition-all">
                        <div class="relative h-56 bg-slate-100 overflow-hidden">
                            <img 
                                src="https://images.unsplash.com/photo-1581094794329-c8112a89af12?auto=format&fit=crop&w=900&q=80" 
                                onerror="this.src='https://placehold.co/800x500/FFF8F1/EA580C?text=Survei+Lapangan+Sipil'"
                                alt="Survei Topografi dan Pekerjaan Sipil di Lapangan" 
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                            >
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-lg bg-terra-500 text-white text-xs font-bold shadow-xs">
                                Sipil &amp; Topografi
                            </span>
                        </div>
                        <div class="p-4">
                            <h3 class="font-heading font-bold text-sm text-slate-800">Survei Kontur &amp; Staking Out Infrastruktur</h3>
                            <p class="text-xs text-slate-500 mt-1">Sinkronisasi data ukur lapangan dengan perencanaan trase dan cut &amp; fill Civil 3D.</p>
                        </div>
                    </div>

                    <!-- GAMBAR KONSTRUKSI 6 -->
                    <div onclick="openLightbox('https://images.unsplash.com/photo-1590644365607-1c5a519a7a37?auto=format&fit=crop&w=1200&q=85', 'Konstruksi Struktur Baja & Pengecoran Lantai', 'Pelaksanaan konstruksi struktur bertingkat di lapangan yang mengacu pada model analisis SAP2000 dan gambar kerja terpadu.')" class="group cursor-pointer bg-white rounded-2xl overflow-hidden border border-sage-200 shadow-xs hover:shadow-xl transition-all">
                        <div class="relative h-56 bg-slate-100 overflow-hidden">
                            <img 
                                src="https://images.unsplash.com/photo-1590644365607-1c5a519a7a37?auto=format&fit=crop&w=900&q=80" 
                                onerror="this.src='https://placehold.co/800x500/E1F2E8/2E7D5B?text=Konstruksi+Struktur+Baja'"
                                alt="Pekerjaan Struktur Konstruksi di Lapangan" 
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                            >
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-lg bg-sage-700 text-white text-xs font-bold shadow-xs">
                                Struktur Lapangan
                            </span>
                        </div>
                        <div class="p-4">
                            <h3 class="font-heading font-bold text-sm text-slate-800">Pelaksanaan Struktur Gedung Bertingkat</h3>
                            <p class="text-xs text-slate-500 mt-1">Penerapan detail sambungan struktur dan instalasi utilitas gedung sesuai standar keselamatan.</p>
                        </div>
                    </div>

                </div>
            </div>
        </section>


        <!-- ===================================================================== -->
        <!-- JENDELA 2: LEGALYTI                                                   -->
        <!-- ===================================================================== -->
        <section id="tab-legality" class="tab-panel">
            <div class="bg-blueprint-soft border-b border-sage-100 py-12">
                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="max-w-3xl">
                        <span class="px-3 py-1 rounded-full bg-sage-100 text-sage-700 text-xs font-bold uppercase tracking-wider">Kepatuhan &amp; Kredibilitas</span>
                        <h1 class="font-heading text-3xl sm:text-4xl font-extrabold text-slate-800 mt-3">
                            LEGALYTI &amp; Dokumen Perizinan Usaha
                        </h1>
                        <p class="text-slate-600 mt-3 leading-relaxed">
                            <strong>CONSULT ENGINEERING SKETCH</strong> beroperasi secara resmi dan mematuhi regulasi jasa konsultansi konstruksi di Indonesia. Berikut adalah daftar dokumen perizinan badan usaha, sertifikasi keahlian teknis, serta standar kerahasiaan data klien kami.
                        </p>
                    </div>
                </div>
            </div>

            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 space-y-10">
                
                <!-- Ringkasan Status Legalitas -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-5">
                    <div class="bg-white p-5 rounded-2xl border border-sage-200 flex items-center gap-4 shadow-xs">
                        <div class="w-12 h-12 rounded-xl bg-sage-100 text-sage-600 flex items-center justify-center text-xl shrink-0">
                            <i class="fa-solid fa-certificate"></i>
                        </div>
                        <div>
                            <p class="text-xs text-slate-500 font-medium">Status Operasional</p>
                            <p class="font-heading font-bold text-base text-slate-800">Terdaftar Resmi (OSS RBA)</p>
                        </div>
                    </div>
                    <div class="bg-white p-5 rounded-2xl border border-sage-200 flex items-center gap-4 shadow-xs">
                        <div class="w-12 h-12 rounded-xl bg-terra-100 text-terra-600 flex items-center justify-center text-xl shrink-0">
                            <i class="fa-solid fa-helmet-safety"></i>
                        </div>
                        <div>
                            <p class="text-xs text-slate-500 font-medium">Klasifikasi Jasa</p>
                            <p class="font-heading font-bold text-base text-slate-800">KBLI 71102 (Konsultasi Teknis)</p>
                        </div>
                    </div>
                    <div class="bg-white p-5 rounded-2xl border border-sage-200 flex items-center gap-4 shadow-xs">
                        <div class="w-12 h-12 rounded-xl bg-sage-100 text-sage-600 flex items-center justify-center text-xl shrink-0">
                            <i class="fa-solid fa-user-shield"></i>
                        </div>
                        <div>
                            <p class="text-xs text-slate-500 font-medium">Proteksi Desain Klien</p>
                            <p class="font-heading font-bold text-base text-slate-800">Jaminan NDA (Kerahasiaan)</p>
                        </div>
                    </div>
                </div>

                <!-- Daftar Lengkap Dokumen Perizinan & Legalitas Pendukung -->
                <div class="bg-white rounded-3xl border border-sage-100 shadow-sm overflow-hidden">
                    <div class="px-6 py-5 bg-sage-50 border-b border-sage-100 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div>
                            <h2 class="font-heading font-bold text-lg text-slate-800">Daftar Dokumen Perizinan &amp; Legalitas Pendukung</h2>
                            <p class="text-xs text-slate-500">Klik tombol "Lihat Detail" untuk memeriksa ringkasan validasi setiap dokumen.</p>
                        </div>
                        <span class="px-3 py-1 rounded-full bg-sage-600 text-white text-xs font-bold w-fit">
                            <i class="fa-solid fa-circle-check mr-1"></i> Semua Dokumen Aktif
                        </span>
                    </div>

                    <div class="divide-y divide-slate-100">
                        <!-- Dokumen 1 -->
                        <div class="p-6 hover:bg-sage-50/40 transition-colors flex flex-col md:flex-row md:items-center justify-between gap-4">
                            <div class="flex items-start gap-4">
                                <div class="w-10 h-10 rounded-xl bg-sage-100 text-sage-700 flex items-center justify-center shrink-0 mt-0.5">
                                    <i class="fa-solid fa-scale-balanced"></i>
                                </div>
                                <div>
                                    <div class="flex flex-wrap items-center gap-2">
                                        <h3 class="font-heading font-bold text-base text-slate-800">1. Akta Pendirian Perusahaan &amp; SK Kemenkumham RI</h3>
                                        <span class="px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-700 text-[11px] font-bold">Terverifikasi</span>
                                    </div>
                                    <p class="text-xs text-slate-500 mt-1">No. Akta: 14/CES-LEGAL/2023 • Pengesahan Badan Hukum Konsultan Perencanaan &amp; Gambar Teknik.</p>
                                </div>
                            </div>
                            <button onclick="showDocModal('Akta Pendirian & SK Kemenkumham', 'Nomor Pengesahan: AHU-0048291.AH.01.01.Tahun 2023', 'Menetapkan legalitas pendirian badan usaha CONSULT ENGINEERING SKETCH yang bergerak di bidang jasa konsultansi rekayasa teknik, pembuatan gambar kerja konstruksi (CAD/BIM), serta pelatihan perangkat lunak rekayasa.')" class="px-4 py-2 rounded-xl bg-white border border-sage-200 hover:border-sage-500 text-sage-700 text-xs font-bold transition-all shrink-0 self-start md:self-center">
                                <i class="fa-regular fa-eye mr-1"></i> Lihat Detail
                            </button>
                        </div>

                        <!-- Dokumen 2 -->
                        <div class="p-6 hover:bg-sage-50/40 transition-colors flex flex-col md:flex-row md:items-center justify-between gap-4">
                            <div class="flex items-start gap-4">
                                <div class="w-10 h-10 rounded-xl bg-terra-100 text-terra-600 flex items-center justify-center shrink-0 mt-0.5">
                                    <i class="fa-solid fa-id-card-clip"></i>
                                </div>
                                <div>
                                    <div class="flex flex-wrap items-center gap-2">
                                        <h3 class="font-heading font-bold text-base text-slate-800">2. Nomor Induk Berusaha (NIB) &amp; Perizinan Berusaha OSS RBA</h3>
                                        <span class="px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-700 text-[11px] font-bold">Terverifikasi</span>
                                    </div>
                                    <p class="text-xs text-slate-500 mt-1">NIB: 0220109847261 • KBLI 71102 (Aktivitas Keinsinyuran dan Konsultasi Teknis YBDI) &amp; KBLI 78429 (Pelatihan Kerja Teknik).</p>
                                </div>
                            </div>
                            <button onclick="showDocModal('Nomor Induk Berusaha (NIB) - OSS RBA', 'NIB: 0220109847261 | KBLI: 71102 & 78429', 'Diterbitkan oleh Lembaga OSS Kementerian Investasi/BKPM RI. Memberikan izin resmi untuk pelaksanaan jasa konsultansi gambar teknik sipil/arsitektur serta penyelenggaraan bimbingan teknis perangkat lunak CAD/BIM.')" class="px-4 py-2 rounded-xl bg-white border border-sage-200 hover:border-sage-500 text-sage-700 text-xs font-bold transition-all shrink-0 self-start md:self-center">
                                <i class="fa-regular fa-eye mr-1"></i> Lihat Detail
                            </button>
                        </div>

                        <!-- Dokumen 3 -->
                        <div class="p-6 hover:bg-sage-50/40 transition-colors flex flex-col md:flex-row md:items-center justify-between gap-4">
                            <div class="flex items-start gap-4">
                                <div class="w-10 h-10 rounded-xl bg-sage-100 text-sage-700 flex items-center justify-center shrink-0 mt-0.5">
                                    <i class="fa-solid fa-building-shield"></i>
                                </div>
                                <div>
                                    <div class="flex flex-wrap items-center gap-2">
                                        <h3 class="font-heading font-bold text-base text-slate-800">3. Sertifikat Badan Usaha (SBU) Jasa Konsultansi Konstruksi</h3>
                                        <span class="px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-700 text-[11px] font-bold">Aktif - LPJK</span>
                                    </div>
                                    <p class="text-xs text-slate-500 mt-1">Subklasifikasi AR001 (Jasa Arsitektural Bangunan Gedung) &amp; RK001 (Jasa Rekayasa Konstruksi Bangunan Gedung Hunian dan Nonhunian).</p>
                                </div>
                            </div>
                            <button onclick="showDocModal('Sertifikat Badan Usaha (SBU) Konstruksi', 'Registrasi LPJK PUPR | Subklasifikasi AR001 & RK001', 'Sertifikat kompetensi badan usaha jasa konsultansi konstruksi untuk mendukung kebutuhan tender proyek pemerintah maupun swasta, termasuk penyusunan DED dan dokumen teknis konstruksi.')" class="px-4 py-2 rounded-xl bg-white border border-sage-200 hover:border-sage-500 text-sage-700 text-xs font-bold transition-all shrink-0 self-start md:self-center">
                                <i class="fa-regular fa-eye mr-1"></i> Lihat Detail
                            </button>
                        </div>

                        <!-- Dokumen 4 -->
                        <div class="p-6 hover:bg-sage-50/40 transition-colors flex flex-col md:flex-row md:items-center justify-between gap-4">
                            <div class="flex items-start gap-4">
                                <div class="w-10 h-10 rounded-xl bg-terra-100 text-terra-600 flex items-center justify-center shrink-0 mt-0.5">
                                    <i class="fa-solid fa-file-invoice-dollar"></i>
                                </div>
                                <div>
                                    <div class="flex flex-wrap items-center gap-2">
                                        <h3 class="font-heading font-bold text-base text-slate-800">4. NPWP Badan, Surat Keterangan Terdaftar (SKT) &amp; PKP</h3>
                                        <span class="px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-700 text-[11px] font-bold">Terverifikasi</span>
                                    </div>
                                    <p class="text-xs text-slate-500 mt-1">NPWP: 94.812.450.7-722.000 • Kepatuhan perpajakan lengkap &amp; penerbitan e-Faktur resmi untuk transaksi B2B/Korporasi.</p>
                                </div>
                            </div>
                            <button onclick="showDocModal('NPWP Badan & Pengusaha Kena Pajak (PKP)', 'NPWP: 94.812.450.7-722.000 | Status Pajak: Valid', 'Mendukung administrasi keuangan dan perpajakan yang transparan untuk kerja sama dengan kontraktor utama, konsultan pengawas, maupun instansi pemerintah.')" class="px-4 py-2 rounded-xl bg-white border border-sage-200 hover:border-sage-500 text-sage-700 text-xs font-bold transition-all shrink-0 self-start md:self-center">
                                <i class="fa-regular fa-eye mr-1"></i> Lihat Detail
                            </button>
                        </div>

                        <!-- Dokumen 5 -->
                        <div class="p-6 hover:bg-sage-50/40 transition-colors flex flex-col md:flex-row md:items-center justify-between gap-4">
                            <div class="flex items-start gap-4">
                                <div class="w-10 h-10 rounded-xl bg-sage-100 text-sage-700 flex items-center justify-center shrink-0 mt-0.5">
                                    <i class="fa-solid fa-award"></i>
                                </div>
                                <div>
                                    <div class="flex flex-wrap items-center gap-2">
                                        <h3 class="font-heading font-bold text-base text-slate-800">5. Sertifikat Kompetensi Kerja (SKK) Tenaga Ahli &amp; BIM Modeler</h3>
                                        <span class="px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-700 text-[11px] font-bold">BNSP / PUPR</span>
                                    </div>
                                    <p class="text-xs text-slate-500 mt-1">Tenaga Ahli Teknik Bangunan Gedung, Ahli Teknik Jalan, Juru Gambar Arsitektur/Sipil, dan BIM Coordinator tersertifikasi.</p>
                                </div>
                            </div>
                            <button onclick="showDocModal('Sertifikat Kompetensi Kerja (SKK) Tenaga Ahli', 'Sertifikasi BNSP & Kementerian PUPR', 'Seluruh gambar teknik dan hasil analisis struktur ditangani serta diverifikasi oleh tenaga ahli bersertifikat di bidang rekayasa struktur, jalan/jembatan, dan pemodelan BIM.')" class="px-4 py-2 rounded-xl bg-white border border-sage-200 hover:border-sage-500 text-sage-700 text-xs font-bold transition-all shrink-0 self-start md:self-center">
                                <i class="fa-regular fa-eye mr-1"></i> Lihat Detail
                            </button>
                        </div>

                        <!-- Dokumen 6 -->
                        <div class="p-6 hover:bg-sage-50/40 transition-colors flex flex-col md:flex-row md:items-center justify-between gap-4">
                            <div class="flex items-start gap-4">
                                <div class="w-10 h-10 rounded-xl bg-terra-100 text-terra-600 flex items-center justify-center shrink-0 mt-0.5">
                                    <i class="fa-solid fa-map-location-dot"></i>
                                </div>
                                <div>
                                    <div class="flex flex-wrap items-center gap-2">
                                        <h3 class="font-heading font-bold text-base text-slate-800">6. Surat Keterangan Domisili Usaha (SKDU) &amp; PKKPR</h3>
                                        <span class="px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-700 text-[11px] font-bold">Terverifikasi</span>
                                    </div>
                                    <p class="text-xs text-slate-500 mt-1">Persetujuan Kesesuaian Kegiatan Pemanfaatan Ruang (PKKPR) &amp; keterangan domisili kantor studio teknik resmi.</p>
                                </div>
                            </div>
                            <button onclick="showDocModal('SKDU & Persetujuan Kesesuaian Ruang (PKKPR)', 'Kantor Studio Operasional Resmi', 'Menjamin keberadaan kantor operasional fisik yang jelas untuk pertemuan tatap muka, asistensi gambar proyek, maupun kelas pelatihan offline.')" class="px-4 py-2 rounded-xl bg-white border border-sage-200 hover:border-sage-500 text-sage-700 text-xs font-bold transition-all shrink-0 self-start md:self-center">
                                <i class="fa-regular fa-eye mr-1"></i> Lihat Detail
                            </button>
                        </div>

                        <!-- Dokumen 7 -->
                        <div class="p-6 hover:bg-sage-50/40 transition-colors flex flex-col md:flex-row md:items-center justify-between gap-4">
                            <div class="flex items-start gap-4">
                                <div class="w-10 h-10 rounded-xl bg-sage-100 text-sage-700 flex items-center justify-center shrink-0 mt-0.5">
                                    <i class="fa-solid fa-lock"></i>
                                </div>
                                <div>
                                    <div class="flex flex-wrap items-center gap-2">
                                        <h3 class="font-heading font-bold text-base text-slate-800">7. Dokumen Perjanjian Kerahasiaan Data (Standard NDA)</h3>
                                        <span class="px-2.5 py-0.5 rounded-full bg-terra-100 text-terra-700 text-[11px] font-bold">Proteksi Klien</span>
                                    </div>
                                    <p class="text-xs text-slate-500 mt-1">Perlindungan hak kekayaan intelektual dan kerahasiaan file gambar tender/proyek milik klien (DWG, RVT, SDB, SKP).</p>
                                </div>
                            </div>
                            <button onclick="showDocModal('Non-Disclosure Agreement (NDA) Proyek', 'Standar Perlindungan Data & Desain Klien', 'Kami menjamin bahwa seluruh file desain, data topografi, dan dokumen proyek klien tidak akan disebarluaskan kepada pihak ketiga tanpa persetujuan tertulis dari pemilik proyek.')" class="px-4 py-2 rounded-xl bg-white border border-sage-200 hover:border-sage-500 text-sage-700 text-xs font-bold transition-all shrink-0 self-start md:self-center">
                                <i class="fa-regular fa-eye mr-1"></i> Lihat Detail
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>


        <!-- ===================================================================== -->
        <!-- JENDELA 3: SERVICES                                                   -->
        <!-- ===================================================================== -->
        <section id="tab-services" class="tab-panel">
            <div class="bg-blueprint-soft border-b border-sage-100 py-12">
                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="max-w-3xl">
                        <span class="px-3 py-1 rounded-full bg-terra-100 text-terra-600 text-xs font-bold uppercase tracking-wider">Penawaran Jasa &amp; Edukasi</span>
                        <h1 class="font-heading text-3xl sm:text-4xl font-extrabold text-slate-800 mt-3">
                            Layanan Gambar Teknik &amp; Pelatihan Aplikasi
                        </h1>
                        <p class="text-slate-600 mt-3 leading-relaxed">
                            Kami menyediakan dua pilar layanan utama: <strong>(1) Jasa Pengerjaan Gambar Teknik &amp; Analisis Proyek</strong> untuk kebutuhan konstruksi, serta <strong>(2) Jasa Bimbingan &amp; Kursus Aplikasi</strong> untuk meningkatkan keahlian CAD, BIM, dan struktur Anda.
                        </p>
                    </div>
                </div>
            </div>

            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 space-y-16">
                
                <!-- BAGIAN A: Jasa Pengerjaan Gambar Teknik (5 Software Utama) -->
                <div>
                    <div class="flex items-center gap-3 mb-8">
                        <div class="w-10 h-10 rounded-xl bg-sage-600 text-white flex items-center justify-center font-bold">A</div>
                        <div>
                            <h2 class="font-heading text-2xl font-bold text-slate-800">Jasa Konsultasi &amp; Pembuatan Gambar Teknik</h2>
                            <p class="text-xs sm:text-sm text-slate-500">Solusi siap cetak dan siap bangun untuk gedung, perumahan, pabrik, jalan, jembatan, hingga infrastruktur sipil.</p>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                        
                        <!-- Card 1: AutoCAD -->
                        <div class="bg-white rounded-3xl p-6 border border-sage-200 shadow-xs flex flex-col justify-between">
                            <div>
                                <div class="flex items-center justify-between mb-4">
                                    <span class="px-3 py-1 rounded-xl bg-rose-50 text-rose-600 font-heading font-extrabold text-sm border border-rose-100">AutoCAD</span>
                                    <span class="text-xs font-semibold text-slate-400">2D Drafting &amp; DED</span>
                                </div>
                                <h3 class="font-heading font-bold text-lg text-slate-800 mb-3">Gambar Kerja 2D, Shop Drawing &amp; As-Built</h3>
                                <ul class="space-y-2.5 text-sm text-slate-600">
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Gambar Pra-Rencana &amp; DED (Arsitektur, Struktur, MEP)</li>
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Pembuatan Shop Drawing (Gambar Pelaksanaan Lapangan)</li>
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Pembuatan As-Built Drawing (Gambar Terbangun Akhir)</li>
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Konversi sketsa manual / PDF lama ke format CAD (.dwg)</li>
                                </ul>
                            </div>
                            <button onclick="selectServiceAndContact('Jasa Gambar Teknik - AutoCAD')" class="mt-6 w-full py-2.5 rounded-xl bg-sage-50 hover:bg-sage-600 text-sage-700 hover:text-white font-semibold text-xs border border-sage-200 transition-colors">
                                Pesan Jasa AutoCAD
                            </button>
                        </div>

                        <!-- Card 2: Autodesk Revit -->
                        <div class="bg-white rounded-3xl p-6 border border-sage-200 shadow-xs flex flex-col justify-between">
                            <div>
                                <div class="flex items-center justify-between mb-4">
                                    <span class="px-3 py-1 rounded-xl bg-blue-50 text-blue-600 font-heading font-extrabold text-sm border border-blue-100">Autodesk Revit</span>
                                    <span class="text-xs font-semibold text-slate-400">BIM 3D &amp; BOQ</span>
                                </div>
                                <h3 class="font-heading font-bold text-lg text-slate-800 mb-3">Pemodelan BIM Terpadu &amp; Clash Detection</h3>
                                <ul class="space-y-2.5 text-sm text-slate-600">
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Pemodelan 3D BIM Arsitektur, Struktur, dan MEP (LOD 200–400)</li>
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Deteksi bentrokan antar disiplin (Clash Detection Report)</li>
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Ekstraksi otomatis daftar volume material (Material Takeoff / BOQ)</li>
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Pembuatan Family Revit kustom sesuai spesifikasi proyek</li>
                                </ul>
                            </div>
                            <button onclick="selectServiceAndContact('Jasa BIM 3D - Autodesk Revit')" class="mt-6 w-full py-2.5 rounded-xl bg-sage-50 hover:bg-sage-600 text-sage-700 hover:text-white font-semibold text-xs border border-sage-200 transition-colors">
                                Pesan Jasa Revit BIM
                            </button>
                        </div>

                        <!-- Card 3: Civil 3D -->
                        <div class="bg-white rounded-3xl p-6 border border-sage-200 shadow-xs flex flex-col justify-between">
                            <div>
                                <div class="flex items-center justify-between mb-4">
                                    <span class="px-3 py-1 rounded-xl bg-emerald-50 text-emerald-600 font-heading font-extrabold text-sm border border-emerald-100">Civil 3D</span>
                                    <span class="text-xs font-semibold text-slate-400">Infrastruktur &amp; Lahan</span>
                                </div>
                                <h3 class="font-heading font-bold text-lg text-slate-800 mb-3">Rekayasa Topografi, Jalan &amp; Cut-Fill</h3>
                                <ul class="space-y-2.5 text-sm text-slate-600">
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Pengolahan data ukur Total Station / Drone menjadi kontur TIN</li>
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Perencanaan alinyemen horizontal &amp; vertikal jalan raya/tambang</li>
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Desain jaringan saluran drainase, irigasi, dan perpipaan</li>
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Perhitungan presisi volume galian &amp; timbunan (Cut &amp; Fill)</li>
                                </ul>
                            </div>
                            <button onclick="selectServiceAndContact('Jasa Infrastruktur - Civil 3D')" class="mt-6 w-full py-2.5 rounded-xl bg-sage-50 hover:bg-sage-600 text-sage-700 hover:text-white font-semibold text-xs border border-sage-200 transition-colors">
                                Pesan Jasa Civil 3D
                            </button>
                        </div>

                        <!-- Card 4: SAP2000 -->
                        <div class="bg-white rounded-3xl p-6 border border-sage-200 shadow-xs flex flex-col justify-between">
                            <div>
                                <div class="flex items-center justify-between mb-4">
                                    <span class="px-3 py-1 rounded-xl bg-amber-50 text-amber-600 font-heading font-extrabold text-sm border border-amber-100">SAP2000</span>
                                    <span class="text-xs font-semibold text-slate-400">Analisis Struktur</span>
                                </div>
                                <h3 class="font-heading font-bold text-lg text-slate-800 mb-3">Analisis &amp; Desain Struktur Bangunan</h3>
                                <ul class="space-y-2.5 text-sm text-slate-600">
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Pemodelan struktur gedung beton bertulang &amp; rangka baja</li>
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Simulasi beban mati, beban hidup, angin, dan respon spektrum gempa SNI</li>
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Desain jembatan rangka, gudang bentang lebar, dan tower</li>
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Penyusunan Laporan Perhitungan Struktur untuk syarat IMB/PBG</li>
                                </ul>
                            </div>
                            <button onclick="selectServiceAndContact('Jasa Analisis Struktur - SAP2000')" class="mt-6 w-full py-2.5 rounded-xl bg-sage-50 hover:bg-sage-600 text-sage-700 hover:text-white font-semibold text-xs border border-sage-200 transition-colors">
                                Pesan Jasa SAP2000
                            </button>
                        </div>

                        <!-- Card 5: SketchUp -->
                        <div class="bg-white rounded-3xl p-6 border border-sage-200 shadow-xs flex flex-col justify-between">
                            <div>
                                <div class="flex items-center justify-between mb-4">
                                    <span class="px-3 py-1 rounded-xl bg-terra-50 text-terra-600 font-heading font-extrabold text-sm border border-terra-100">SketchUp</span>
                                    <span class="text-xs font-semibold text-slate-400">3D Visual &amp; Render</span>
                                </div>
                                <h3 class="font-heading font-bold text-lg text-slate-800 mb-3">Pemodelan 3D &amp; Visualisasi Arsitektur</h3>
                                <ul class="space-y-2.5 text-sm text-slate-600">
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Pemodelan 3D eksterior, interior, dan kawasan perumahan/komersial</li>
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Visualisasi metode pelaksanaan konstruksi 3D untuk presentasi tender</li>
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Rendering fotorealistik &amp; video walkthrough animasi</li>
                                    <li class="flex items-start gap-2"><i class="fa-solid fa-check text-sage-600 mt-1 text-xs"></i> Dokumentasi gambar kerja praktis via SketchUp LayOut</li>
                                </ul>
                            </div>
                            <button onclick="selectServiceAndContact('Jasa 3D Modeling - SketchUp')" class="mt-6 w-full py-2.5 rounded-xl bg-sage-50 hover:bg-sage-600 text-sage-700 hover:text-white font-semibold text-xs border border-sage-200 transition-colors">
                                Pesan Jasa SketchUp
                            </button>
                        </div>

                        <!-- Card 6: Paket Bundling Proyek -->
                        <div class="bg-gradient-to-br from-sage-600 to-sage-700 text-white rounded-3xl p-6 shadow-md flex flex-col justify-between">
                            <div>
                                <div class="flex items-center justify-between mb-4">
                                    <span class="px-3 py-1 rounded-xl bg-white/20 text-white font-heading font-bold text-xs">Paket Terintegrasi</span>
                                    <i class="fa-solid fa-layer-group text-sage-200"></i>
                                </div>
                                <h3 class="font-heading font-bold text-lg mb-3">Paket Lengkap Perencanaan Bangunan</h3>
                                <p class="text-xs text-sage-100 leading-relaxed mb-4">
                                    Kombinasi gambar kerja lengkap (AutoCAD / Revit), analisis kekuatan struktur (SAP2000), serta visualisasi 3D (SketchUp) dalam satu paket hemat.
                                </p>
                                <div class="p-3 rounded-xl bg-white/10 text-xs space-y-1">
                                    <p><i class="fa-solid fa-star text-terra-300 mr-1"></i> Gratis konsultasi revisi desain</p>
                                    <p><i class="fa-solid fa-star text-terra-300 mr-1"></i> Mendapat seluruh file master asli</p>
                                </div>
                            </div>
                            <button onclick="selectServiceAndContact('Paket Lengkap Perencanaan Bangunan')" class="mt-6 w-full py-2.5 rounded-xl bg-terra-400 hover:bg-terra-500 text-white font-bold text-xs shadow-sm transition-colors">
                                Konsultasi Paket Bundling
                            </button>
                        </div>

                    </div>
                </div>

                <!-- BAGIAN B: Jasa Membantu & Mengajarkan Aplikasi (Mentoring & Pelatihan) -->
                <div class="bg-terra-50/70 rounded-3xl p-6 sm:p-10 border border-terra-200">
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                        <div class="lg:col-span-7 space-y-5">
                            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-terra-100 text-terra-700 text-xs font-bold">
                                <i class="fa-solid fa-graduation-cap"></i>
                                Program Bimbingan &amp; Pelatihan Teknis
                            </div>
                            <h2 class="font-heading text-2xl sm:text-3xl font-extrabold text-slate-800">
                                Jasa Pendampingan &amp; Kursus Aplikasi <span class="text-terra-600">AutoCAD, Revit, Civil 3D, SAP2000 &amp; SketchUp</span>
                            </h2>
                            <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
                                Ingin menguasai perangkat lunak gambar teknik dari dasar hingga siap kerja, atau butuh pendampingan khusus dalam menyelesaikan tugas akhir skripsi/tesis maupun proyek kantor? Instruktur praktisi kami siap membimbing Anda langkah demi langkah!
                            </p>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                                <div class="bg-white p-4 rounded-2xl border border-terra-100 shadow-xs">
                                    <h4 class="font-heading font-bold text-sm text-slate-800 flex items-center gap-2">
                                        <i class="fa-solid fa-user-check text-sage-600"></i> Kelas Privat 1-on-1 &amp; Grup
                                    </h4>
                                    <p class="text-xs text-slate-500 mt-1.5 leading-relaxed">
                                        Jadwal belajar fleksibel (Online via Zoom/Meet dengan akses remote bantuan, maupun Tatap Muka).
                                    </p>
                                </div>
                                <div class="bg-white p-4 rounded-2xl border border-terra-100 shadow-xs">
                                    <h4 class="font-heading font-bold text-sm text-slate-800 flex items-center gap-2">
                                        <i class="fa-solid fa-hands-holding-circle text-terra-500"></i> Asistensi Proyek &amp; Tugas Akhir
                                    </h4>
                                    <p class="text-xs text-slate-500 mt-1.5 leading-relaxed">
                                        Bimbingan teknis pemodelan struktur SAP2000, BIM Revit, atau penggambaran DED sampai Anda paham konsepnya.
                                    </p>
                                </div>
                                <div class="bg-white p-4 rounded-2xl border border-terra-100 shadow-xs">
                                    <h4 class="font-heading font-bold text-sm text-slate-800 flex items-center gap-2">
                                        <i class="fa-solid fa-building-user text-sage-600"></i> In-House Training Perusahaan
                                    </h4>
                                    <p class="text-xs text-slate-500 mt-1.5 leading-relaxed">
                                        Pelatihan peningkatan skill tim drafter &amp; engineer kontraktor untuk migrasi dari CAD 2D ke BIM Revit/Civil 3D.
                                    </p>
                                </div>
                                <div class="bg-white p-4 rounded-2xl border border-terra-100 shadow-xs">
                                    <h4 class="font-heading font-bold text-sm text-slate-800 flex items-center gap-2">
                                        <i class="fa-solid fa-file-certificate text-terra-500"></i> Modul, Template &amp; Sertifikat
                                    </h4>
                                    <p class="text-xs text-slate-500 mt-1.5 leading-relaxed">
                                        Peserta mendapatkan modul panduan praktis, template file kerja standar proyek, rekaman sesi, dan sertifikat.
                                    </p>
                                </div>
                            </div>

                            <div class="pt-2">
                                <button onclick="selectServiceAndContact('Jasa Pelatihan / Kursus Aplikasi Teknik')" class="px-6 py-3.5 rounded-xl bg-terra-500 hover:bg-terra-600 text-white font-bold text-sm shadow-md transition-all inline-flex items-center gap-2">
                                    <i class="fa-solid fa-chalkboard-user"></i> Daftar Bimbingan / Kursus Sekarang
                                </button>
                            </div>
                        </div>

                        <!-- Showcase Gambar Teknis pada Halaman Services -->
                        <div class="lg:col-span-5 space-y-4">
                            <div class="bg-white p-3 rounded-2xl border border-terra-200 shadow-sm">
                                <img 
                                    src="e0843c78-da3e-4d3a-a76b-1b3b19f66d32.jpg" 
                                    onerror="this.src='https://placehold.co/800x500/FFF8F1/EA580C?text=Materi+Pelatihan+BIM+3D'"
                                    alt="Studi Kasus Pelatihan BIM 3D Struktur & MEP" 
                                    class="w-full h-48 object-cover rounded-xl cursor-pointer"
                                    onclick="openLightbox('e0843c78-da3e-4d3a-a76b-1b3b19f66d32.jpg', 'Studi Kasus Pelatihan BIM 3D', 'Materi praktik pemodelan struktur baja dan utilitas MEP yang diajarkan pada kelas pelatihan kami.')"
                                >
                                <p class="text-xs font-semibold text-slate-700 mt-2.5 px-1">
                                    <i class="fa-solid fa-circle-play text-terra-500 mr-1"></i> Materi Praktik: Pemodelan Struktur Baja &amp; MEP 3D
                                </p>
                            </div>
                            <div class="grid grid-cols-2 gap-3">
                                <div class="bg-white p-2.5 rounded-2xl border border-terra-200 shadow-sm">
                                    <img 
                                        src="50c41bd5-45bd-40f4-b355-e41eb05cad21.jpg" 
                                        alt="Praktik SAP2000" 
                                        class="w-full h-28 object-cover rounded-xl cursor-pointer"
                                        onclick="openLightbox('50c41bd5-45bd-40f4-b355-e41eb05cad21.jpg', 'Materi Praktik SAP2000', 'Simulasi pemodelan portal struktur gedung 3D pada kelas analisis struktur SAP2000.')"
                                    >
                                    <p class="text-[11px] font-bold text-slate-700 mt-2 text-center">Kelas SAP2000</p>
                                </div>
                                <div class="bg-white p-2.5 rounded-2xl border border-terra-200 shadow-sm">
                                    <img 
                                        src="bbbbf046-9d5f-4e4a-80b2-b50d7132c1e5.jpg" 
                                        alt="Praktik AutoCAD DED" 
                                        class="w-full h-28 object-cover rounded-xl cursor-pointer"
                                        onclick="openLightbox('bbbbf046-9d5f-4e4a-80b2-b50d7132c1e5.jpg', 'Materi Praktik AutoCAD DED', 'Penyusunan gambar potongan bangunan gedung bertingkat standar DED.')"
                                    >
                                    <p class="text-[11px] font-bold text-slate-700 mt-2 text-center">Kelas AutoCAD DED</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </section>


        <!-- ===================================================================== -->
        <!-- JENDELA 4: CONTACT US                                                 -->
        <!-- ===================================================================== -->
        <section id="tab-contact" class="tab-panel">
            <div class="bg-blueprint-soft border-b border-sage-100 py-12">
                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="max-w-3xl">
                        <span class="px-3 py-1 rounded-full bg-sage-100 text-sage-700 text-xs font-bold uppercase tracking-wider">Hubungi Kami</span>
                        <h1 class="font-heading text-3xl sm:text-4xl font-extrabold text-slate-800 mt-3">
                            Konsultasikan Proyek &amp; Jadwal Pelatihan Anda
                        </h1>
                        <p class="text-slate-600 mt-3 leading-relaxed">
                            Tim engineer dan instruktur <strong>CONSULT ENGINEERING SKETCH</strong> siap membantu kebutuhan gambar kerja, pemodelan BIM, analisis struktur, maupun bimbingan penggunaan software teknik.
                        </p>
                    </div>
                </div>
            </div>

            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-10">
                    
                    <!-- Formulir Konsultasi Interaktif -->
                    <div class="lg:col-span-7 bg-white rounded-3xl p-6 sm:p-8 border border-sage-200 shadow-sm">
                        <h2 class="font-heading text-xl font-bold text-slate-800 mb-1">Formulir Permintaan Layanan / Kursus</h2>
                        <p class="text-xs text-slate-500 mb-6">Isi detail kebutuhan Anda di bawah ini, tim kami akan merespons dengan estimasi biaya &amp; jadwal pengerjaan.</p>

                        <!-- Notifikasi Sukses Submit (Tersembunyi Awalnya) -->
                        <div id="contact-success-box" class="hidden mb-6 p-4 rounded-2xl bg-sage-50 border border-sage-300 text-sage-900">
                            <div class="flex items-start gap-3">
                                <i class="fa-solid fa-circle-check text-sage-600 text-xl mt-0.5"></i>
                                <div>
                                    <h4 class="font-heading font-bold text-sm">Pesan Konsultasi Berhasil Dikirim!</h4>
                                    <p id="contact-success-text" class="text-xs text-slate-600 mt-1 leading-relaxed"></p>
                                </div>
                            </div>
                        </div>

                        <form id="consultation-form" onsubmit="handleContactSubmit(event)" class="space-y-4">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="c-name" class="block text-xs font-bold text-slate-700 mb-1.5">Nama Lengkap / Perusahaan *</label>
                                    <input type="text" id="c-name" required placeholder="Contoh: Budi Santoso / PT Karya Konstruksi" class="w-full px-4 py-3 rounded-xl bg-slate-50 border border-slate-200 focus:bg-white focus:border-sage-500 focus:outline-none text-sm transition-colors">
                                </div>
                                <div>
                                    <label for="c-phone" class="block text-xs font-bold text-slate-700 mb-1.5">Nomor WhatsApp / Telepon *</label>
                                    <input type="tel" id="c-phone" required placeholder="Contoh: 0812-3456-7890" class="w-full px-4 py-3 rounded-xl bg-slate-50 border border-slate-200 focus:bg-white focus:border-sage-500 focus:outline-none text-sm transition-colors">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="c-email" class="block text-xs font-bold text-slate-700 mb-1.5">Alamat Email *</label>
                                    <input type="email" id="c-email" required placeholder="nama@email.com" class="w-full px-4 py-3 rounded-xl bg-slate-50 border border-slate-200 focus:bg-white focus:border-sage-500 focus:outline-none text-sm transition-colors">
                                </div>
                                <div>
                                    <label for="c-category" class="block text-xs font-bold text-slate-700 mb-1.5">Kategori Kebutuhan *</label>
                                    <select id="c-category" class="w-full px-4 py-3 rounded-xl bg-slate-50 border border-slate-200 focus:bg-white focus:border-sage-500 focus:outline-none text-sm transition-colors">
                                        <option value="Jasa Pembuatan Gambar Teknik & BIM">Jasa Pembuatan Gambar Teknik &amp; BIM</option>
                                        <option value="Jasa Analisis Struktur (SAP2000)">Jasa Analisis Struktur (SAP2000)</option>
                                        <option value="Jasa Pelatihan / Kursus Privat & Grup">Jasa Pelatihan / Kursus Privat &amp; Grup</option>
                                        <option value="Asistensi Tugas Akhir / Proyek">Asistensi Tugas Akhir / Proyek</option>
                                        <option value="Paket Lengkap Perencanaan Bangunan">Paket Lengkap Perencanaan Bangunan</option>
                                    </select>
                                </div>
                            </div>

                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-2">Aplikasi yang Dibutuhkan (Bisa pilih lebih dari satu):</label>
                                <div class="flex flex-wrap gap-2">
                                    <label class="cursor-pointer inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-sage-50 border border-sage-200 text-xs font-semibold text-slate-700 hover:bg-sage-100">
                                        <input type="checkbox" name="software" value="AutoCAD" checked class="accent-sage-600 rounded"> AutoCAD
                                    </label>
                                    <label class="cursor-pointer inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-sage-50 border border-sage-200 text-xs font-semibold text-slate-700 hover:bg-sage-100">
                                        <input type="checkbox" name="software" value="Revit" class="accent-sage-600 rounded"> Revit
                                    </label>
                                    <label class="cursor-pointer inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-sage-50 border border-sage-200 text-xs font-semibold text-slate-700 hover:bg-sage-100">
                                        <input type="checkbox" name="software" value="Civil 3D" class="accent-sage-600 rounded"> Civil 3D
                                    </label>
                                    <label class="cursor-pointer inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-sage-50 border border-sage-200 text-xs font-semibold text-slate-700 hover:bg-sage-100">
                                        <input type="checkbox" name="software" value="SAP2000" class="accent-sage-600 rounded"> SAP2000
                                    </label>
                                    <label class="cursor-pointer inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-sage-50 border border-sage-200 text-xs font-semibold text-slate-700 hover:bg-sage-100">
                                        <input type="checkbox" name="software" value="SketchUp" class="accent-sage-600 rounded"> SketchUp
                                    </label>
                                </div>
                            </div>

                            <div>
                                <label for="c-message" class="block text-xs font-bold text-slate-700 mb-1.5">Deskripsi Proyek atau Materi Pelatihan *</label>
                                <textarea id="c-message" rows="4" required placeholder="Jelaskan jenis bangunan/infrastruktur, luas area, jumlah lantai, deadline, atau materi kursus yang ingin dipelajari..." class="w-full px-4 py-3 rounded-xl bg-slate-50 border border-slate-200 focus:bg-white focus:border-sage-500 focus:outline-none text-sm transition-colors"></textarea>
                            </div>

                            <button type="submit" class="w-full py-3.5 rounded-xl bg-sage-600 hover:bg-sage-700 text-white font-bold text-sm shadow-lg shadow-sage-600/20 transition-all flex items-center justify-center gap-2">
                                <i class="fa-solid fa-paper-plane"></i> Kirim Permintaan Konsultasi
                            </button>
                        </form>
                    </div>

                    <!-- Informasi Kontak & Foto Lokasi Konstruksi -->
                    <div class="lg:col-span-5 space-y-6">
                        <div class="bg-white rounded-3xl p-6 border border-sage-200 shadow-xs space-y-5">
                            <h3 class="font-heading font-bold text-lg text-slate-800">Informasi Kontak Studio</h3>
                            
                            <div class="flex items-start gap-3.5">
                                <div class="w-10 h-10 rounded-xl bg-sage-100 text-sage-600 flex items-center justify-center shrink-0">
                                    <i class="fa-solid fa-location-dot"></i>
                                </div>
                                <div>
                                    <p class="text-xs font-bold text-slate-800">Alamat Studio &amp; Kantor Konsultan</p>
                                    <p class="text-xs text-slate-600 mt-0.5 leading-relaxed">
                                        Kampus Universitas Muhammadiyah Kalimantan Timur
                                    </p>
                                </div>
                            </div>

                            <div class="flex items-start gap-3.5">
                                <div class="w-10 h-10 rounded-xl bg-terra-100 text-terra-600 flex items-center justify-center shrink-0">
                                    <i class="fa-brands fa-whatsapp text-lg"></i>
                                </div>
                                <div>
                                    <p class="text-xs font-bold text-slate-800">WhatsApp &amp; Hotline Teknis</p>
                                    <p class="text-xs text-slate-600 mt-0.5">
                                        <a href="https://wa.me/6281234567890" target="_blank" rel="noopener noreferrer" class="hover:text-terra-600 font-semibold transition-colors">081234567890</a> (Fast Response Konsultasi)
                                    </p>
                                </div>
                            </div>

                            <div class="flex items-start gap-3.5">
                                <div class="w-10 h-10 rounded-xl bg-sage-100 text-sage-600 flex items-center justify-center shrink-0">
                                    <i class="fa-solid fa-envelope"></i>
                                </div>
                                <div>
                                    <p class="text-xs font-bold text-slate-800">Email Resmi &amp; Pengiriman File CAD/BIM</p>
                                    <p class="text-xs text-slate-600 mt-0.5">admin@consultengineeringsketch.co.id</p>
                                </div>
                            </div>

                            <div class="flex items-start gap-3.5">
                                <div class="w-10 h-10 rounded-xl bg-terra-100 text-terra-600 flex items-center justify-center shrink-0">
                                    <i class="fa-solid fa-clock"></i>
                                </div>
                                <div>
                                    <p class="text-xs font-bold text-slate-800">Jam Operasional</p>
                                    <p class="text-xs text-slate-600 mt-0.5">Senin – Sabtu: 08.00 – 17.30 WITA (Kelas Online tersedia malam hari)</p>
                                </div>
                            </div>
                        </div>

                        <!-- Kartu Visual Lapangan -->
                        <div class="bg-white rounded-3xl p-3 border border-sage-200 shadow-xs">
                            <img 
                                src="https://images.unsplash.com/photo-1531834685032-c34bf0d84c77?auto=format&fit=crop&w=900&q=80" 
                                onerror="this.src='https://placehold.co/800x500/E1F2E8/2E7D5B?text=Kunjungan+Lokasi+Konstruksi'"
                                alt="Tim Insinyur di Lokasi Proyek Konstruksi" 
                                class="w-full h-48 object-cover rounded-2xl"
                            >
                            <div class="p-3">
                                <p class="font-heading font-bold text-xs text-slate-800">Siap Survei &amp; Asistensi Lapangan</p>
                                <p class="text-[11px] text-slate-500 mt-1">
                                    Melayani konsultasi jarak jauh (seluruh Indonesia) maupun kunjungan survei langsung ke lokasi proyek konstruksi.
                                </p>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

    </main>

    <!-- ==================== FOOTER ==================== -->
    <footer class="bg-white border-t border-sage-100 mt-auto">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
            <div class="flex flex-col md:flex-row justify-between items-center gap-6">
                <div class="flex items-center gap-3">
                    <div class="w-9 h-9 rounded-xl bg-sage-600 text-white flex items-center justify-center">
                        <i class="fa-solid fa-compass-drafting"></i>
                    </div>
                    <div>
                        <p class="font-heading font-extrabold text-sm text-slate-800">CONSULT ENGINEERING SKETCH</p>
                        <p class="text-xs text-slate-500">Kampus Universitas Muhammadiyah Kalimantan Timur • Telp/WA: 081234567890</p>
                    </div>
                </div>

                <div class="flex flex-wrap justify-center gap-5 text-xs font-semibold text-slate-600">
                    <button onclick="switchTab('home')" class="hover:text-sage-600">HOME</button>
                    <button onclick="switchTab('legality')" class="hover:text-sage-600">LEGALYTI</button>
                    <button onclick="switchTab('services')" class="hover:text-sage-600">SERVICES</button>
                    <button onclick="switchTab('contact')" class="hover:text-sage-600">CONTACT US</button>
                </div>

                <p class="text-xs text-slate-400">
                    &copy; 2026 CONSULT ENGINEERING SKETCH. All rights reserved.
                </p>
            </div>
        </div>
    </footer>

    <!-- ==================== MODAL LIGHTBOX GAMBAR TEKNIK ==================== -->
    <div id="image-lightbox" onclick="closeLightbox()" class="fixed inset-0 z-50 hidden bg-slate-900/80 backdrop-blur-xs flex items-center justify-center p-4">
        <div onclick="event.stopPropagation()" class="bg-white rounded-3xl max-w-4xl w-full overflow-hidden shadow-2xl border border-sage-200 animate-[fadeSlideUp_0.25s_ease-out]">
            <div class="flex items-center justify-between px-6 py-4 border-b border-slate-100">
                <h3 id="lightbox-title" class="font-heading font-bold text-base text-slate-800">Detail Gambar Teknik</h3>
                <button onclick="closeLightbox()" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-terra-100 text-slate-600 hover:text-terra-600 flex items-center justify-center transition-colors">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div class="bg-slate-100 flex items-center justify-center max-h-[68vh] overflow-auto p-2">
                <img id="lightbox-img" src="" alt="Preview Detail" class="max-h-[64vh] w-auto object-contain rounded-xl">
            </div>
            <div class="px-6 py-4 bg-sage-50/70">
                <p id="lightbox-desc" class="text-xs sm:text-sm text-slate-600"></p>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL DETAIL DOKUMEN LEGALITAS ==================== -->
    <div id="doc-modal" onclick="closeDocModal()" class="fixed inset-0 z-50 hidden bg-slate-900/70 backdrop-blur-xs flex items-center justify-center p-4">
        <div onclick="event.stopPropagation()" class="bg-white rounded-3xl max-w-lg w-full p-6 sm:p-7 shadow-2xl border border-sage-200">
            <div class="flex items-start justify-between gap-4 mb-4">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-xl bg-sage-100 text-sage-600 flex items-center justify-center">
                        <i class="fa-solid fa-file-circle-check text-lg"></i>
                    </div>
                    <div>
                        <span class="text-[11px] font-bold uppercase tracking-wider text-terra-500">Validasi Legalitas</span>
                        <h3 id="doc-modal-title" class="font-heading font-bold text-lg text-slate-800">Judul Dokumen</h3>
                    </div>
                </div>
                <button onclick="closeDocModal()" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div class="p-3.5 rounded-xl bg-sage-50 border border-sage-200 mb-4">
                <p id="doc-modal-reg" class="text-xs font-bold text-sage-800"></p>
            </div>
            <p id="doc-modal-desc" class="text-sm text-slate-600 leading-relaxed mb-6"></p>
            <div class="flex justify-end">
                <button onclick="closeDocModal()" class="px-5 py-2.5 rounded-xl bg-sage-600 hover:bg-sage-700 text-white text-xs font-bold">
                    Tutup Pratinjau
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== JAVASCRIPT INTERAKTIF ==================== -->
    <script>
        /**
         * Berpindah antar jendela / tab utama (HOME, LEGALYTI, SERVICES, CONTACT US)
         */
        function switchTab(tabName) {
            // Sembunyikan semua panel tab
            const panels = document.querySelectorAll('.tab-panel');
            panels.forEach(panel => panel.classList.remove('active'));

            // Tampilkan panel tab yang dipilih
            const targetPanel = document.getElementById('tab-' + tabName);
            if (targetPanel) {
                targetPanel.classList.add('active');
            }

            // Update gaya tombol navigasi desktop
            const navButtons = document.querySelectorAll('.nav-btn');
            navButtons.forEach(btn => {
                btn.classList.remove('bg-sage-600', 'text-white', 'shadow-sm');
                btn.classList.add('text-slate-600', 'hover:text-sage-700', 'hover:bg-white');
            });

            const activeDesktopBtn = document.getElementById('nav-' + tabName);
            if (activeDesktopBtn) {
                activeDesktopBtn.classList.remove('text-slate-600', 'hover:text-sage-700', 'hover:bg-white');
                activeDesktopBtn.classList.add('bg-sage-600', 'text-white', 'shadow-sm');
            }

            // Update gaya tombol navigasi mobile
            const mobileTabs = ['home', 'legality', 'services', 'contact'];
            mobileTabs.forEach(t => {
                const mBtn = document.getElementById('m-nav-' + t);
                if (mBtn) {
                    if (t === tabName) {
                        mBtn.className = 'w-full text-left px-4 py-3 rounded-xl text-sm font-bold bg-sage-600 text-white flex items-center gap-3';
                    } else {
                        mBtn.className = 'w-full text-left px-4 py-3 rounded-xl text-sm font-semibold text-slate-700 hover:bg-sage-50 flex items-center gap-3';
                    }
                }
            });

            // Gulir ke atas halaman secara halus
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        /**
         * Toggle menu navigasi pada layar perangkat mobile
         */
        function toggleMobileMenu() {
            const menu = document.getElementById('mobile-menu');
            menu.classList.toggle('hidden');
        }

        /**
         * Mengarahkan dari tombol layanan di halaman SERVICES langsung ke formulir CONTACT US dengan kategori terisi
         */
        function selectServiceAndContact(serviceTitle) {
            switchTab('contact');
            const messageBox = document.getElementById('c-message');
            if (messageBox) {
                messageBox.value = `Halo CONSULT ENGINEERING SKETCH, saya tertarik untuk berkonsultasi mengenai: ${serviceTitle}. Mohon informasi estimasi waktu dan biayanya.`;
                messageBox.focus();
            }
        }

        /**
         * Membuka modal lightbox untuk melihat detail gambar teknik & lokasi konstruksi
         */
        function openLightbox(imgSrc, title, desc) {
            document.getElementById('lightbox-img').src = imgSrc;
            document.getElementById('lightbox-title').textContent = title;
            document.getElementById('lightbox-desc').textContent = desc;
            document.getElementById('image-lightbox').classList.remove('hidden');
        }

        function closeLightbox() {
            document.getElementById('image-lightbox').classList.add('hidden');
        }

        /**
         * Membuka & menutup modal detail dokumen legalitas
         */
        function showDocModal(title, regNumber, description) {
            document.getElementById('doc-modal-title').textContent = title;
            document.getElementById('doc-modal-reg').textContent = regNumber;
            document.getElementById('doc-modal-desc').textContent = description;
            document.getElementById('doc-modal').classList.remove('hidden');
        }

        function closeDocModal() {
            document.getElementById('doc-modal').classList.add('hidden');
        }

        /**
         * Menangani pengiriman formulir konsultasi pada halaman CONTACT US tanpa alert()
         */
        function handleContactSubmit(event) {
            event.preventDefault();
            const name = document.getElementById('c-name').value;
            const category = document.getElementById('c-category').value;
            const checkedSoftwares = Array.from(document.querySelectorAll('input[name="software"]:checked')).map(el => el.value);
            const softwareList = checkedSoftwares.length > 0 ? checkedSoftwares.join(', ') : 'Umum';

            const successBox = document.getElementById('contact-success-box');
            const successText = document.getElementById('contact-success-text');
            
            successText.innerHTML = `Terima kasih <strong>${name}</strong>. Permintaan Anda untuk kategori <strong>${category}</strong> (Aplikasi: <strong>${softwareList}</strong>) telah kami terima. Tim konsultan kami akan segera menghubungi Anda melalui WhatsApp/Email.`;
            successBox.classList.remove('hidden');

            // Reset form
            document.getElementById('consultation-form').reset();
            successBox.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }
    </script>
</body>
</html>
