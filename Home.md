<!DOCTYPE html>
<html lang="id" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>eSIM Roaming & Travel Termurah</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        darkBg: '#0B0F19',
                        cardBg: '#111827',
                        cardBorder: '#1F2937',
                        accentBlue: '#2563EB',
                        glowBlue: '#3B82F6',
                        textMuted: '#9CA3AF'
                    }
                }
            }
        }
    </script>
    <!-- FontAwesome Icons CDN -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Font Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0B0F19;
            color: #F3F4F6;
            -webkit-tap-highlight-color: transparent;
        }
        .glow-card {
            border: 1px solid rgba(59, 130, 246, 0.2);
            box-shadow: 0 0 15px rgba(37, 99, 235, 0.08);
        }
        .glow-card-active {
            border: 1px solid rgba(59, 130, 246, 0.6);
            box-shadow: 0 0 20px rgba(37, 99, 235, 0.2);
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #0B0F19;
        }
        ::-webkit-scrollbar-thumb {
            background: #1F2937;
            border-radius: 3px;
        }
    </style>
</head>
<body class="bg-darkBg text-gray-100 min-h-screen pb-24 select-none">

    <!-- Top Container / Mobile Constraint -->
    <div class="max-w-md mx-auto min-h-screen relative border-x border-gray-800/50 bg-[#0B0F19] shadow-2xl">
        
        <!-- HEADER / NAVIGATION BRANDING -->
        <header class="p-4 flex items-center justify-between sticky top-0 bg-[#0B0F19]/90 backdrop-blur-md z-30 border-b border-gray-800/60">
            <div class="flex items-center gap-2">
                <div class="w-8 h-8 rounded-lg bg-blue-600/20 border border-blue-500/40 flex items-center justify-center text-blue-400">
                    <i class="fa-solid fa-wifi text-sm"></i>
                </div>
                <span class="font-bold text-lg tracking-tight text-white">eSIM<span class="text-blue-500">Store</span></span>
            </div>
            <div class="flex items-center gap-2">
                <button onclick="openModal('compatModal')" class="text-xs bg-gray-800/80 hover:bg-gray-800 text-gray-300 px-3 py-1.5 rounded-full border border-gray-700 flex items-center gap-1.5 transition">
                    <i class="fa-solid fa-mobile-screen text-blue-400"></i> Cek HP
                </button>
            </div>
        </header>

        <!-- MAIN TAB PAGES -->
        
        <!-- 1. BERANDA (HOME) PAGE -->
        <main id="page-beranda" class="p-4 space-y-6">
            
            <!-- HERO BANNER -->
            <section class="text-center space-y-4 pt-2">
                <div class="inline-block">
                    <span class="text-[11px] font-semibold text-blue-400 bg-blue-950/80 border border-blue-600/40 px-3.5 py-1 rounded-full uppercase tracking-wider shadow-sm">
                        #NO 1 ESIM ROAMING TERMURAH
                    </span>
                </div>
                
                <h1 class="text-2xl font-extrabold leading-tight text-white px-2">
                    Solusi kebutuhan <br>
                    <span class="bg-blue-600/30 text-blue-300 px-2 py-0.5 rounded border border-blue-500/30">internet anda</span> <br>
                    <span class="inline-block mt-1">instan aktif</span> 
                    <span class="bg-blue-600/30 text-blue-300 px-2 py-0.5 rounded border border-blue-500/30">anti rumit</span>
                </h1>
                
                <p class="text-xs text-gray-400 max-w-xs mx-auto leading-relaxed">
                    Temukan eSIM termurah untuk kebutuhanmu, aktifkan langsung tanpa ribet pakai kartu fisik.
                </p>

                <!-- STATS GRID -->
                <div class="grid grid-cols-3 gap-2 pt-2">
                    <div class="bg-cardBg/90 border border-gray-800 p-3 rounded-xl text-center flex flex-col items-center justify-center">
                        <div class="w-8 h-8 rounded-full bg-blue-500/10 text-blue-400 flex items-center justify-center mb-1 text-sm">
                            <i class="fa-solid fa-users"></i>
                        </div>
                        <span class="text-xs font-bold text-white">3.451</span>
                        <span class="text-[9px] text-gray-400">Pelanggan Aktif</span>
                    </div>
                    <div class="bg-cardBg/90 border border-gray-800 p-3 rounded-xl text-center flex flex-col items-center justify-center">
                        <div class="w-8 h-8 rounded-full bg-amber-500/10 text-amber-400 flex items-center justify-center mb-1 text-sm">
                            <i class="fa-solid fa-star"></i>
                        </div>
                        <span class="text-xs font-bold text-white">4.9 / 5.0</span>
                        <span class="text-[9px] text-gray-400">Rating Kepuasan</span>
                    </div>
                    <div class="bg-cardBg/90 border border-gray-800 p-3 rounded-xl text-center flex flex-col items-center justify-center">
                        <div class="w-8 h-8 rounded-full bg-emerald-500/10 text-emerald-400 flex items-center justify-center mb-1 text-sm">
                            <i class="fa-solid fa-chart-line"></i>
                        </div>
                        <span class="text-xs font-bold text-white">5.000+</span>
                        <span class="text-[9px] text-gray-400">Terjual / Bulan</span>
                    </div>
                </div>

                <!-- ACTION LINKS -->
                <div class="flex items-center justify-center gap-4 text-xs pt-1 text-gray-300 font-medium">
                    <button onclick="openModal('compatModal')" class="hover:text-blue-400 flex items-center gap-1.5">
                        <i class="fa-solid fa-mobile-screen text-blue-400"></i> Cek HP Kompatibel
                    </button>
                    <span class="text-gray-700">•</span>
                    <button onclick="openModal('guideModal')" class="hover:text-blue-400 flex items-center gap-1.5">
                        <i class="fa-solid fa-book-open text-blue-400"></i> Panduan Aktivasi
                    </button>
                </div>
            </section>

            <!-- QUICK ACCESS CARD ("eSIM Saya") -->
            <section class="bg-gradient-to-r from-cardBg via-[#131C2E] to-cardBg border border-blue-900/40 rounded-2xl p-4 shadow-lg relative overflow-hidden">
                <div class="absolute -right-6 -bottom-6 w-24 h-24 bg-blue-600/10 rounded-full blur-xl pointer-events-none"></div>
                <div class="flex items-start gap-3">
                    <div class="w-10 h-10 rounded-xl bg-blue-600/20 border border-blue-500/30 flex items-center justify-center text-blue-400 shrink-0">
                        <i class="fa-solid fa-qrcode text-lg"></i>
                    </div>
                    <div class="space-y-1">
                        <div class="flex items-center gap-2">
                            <h3 class="font-bold text-sm text-white">eSIM Saya</h3>
                            <span class="text-[10px] text-blue-400 bg-blue-950 px-2 py-0.5 rounded-full border border-blue-800">Akses Profil Cepat</span>
                        </div>
                        <p class="text-xs text-gray-400 leading-relaxed">
                            Akses cepat kode QR eSIM, link aktivasi LPA, dan pemantau kuota yang telah Anda pesan.
                        </p>
                    </div>
                </div>
                <button onclick="switchTab('myesim')" class="w-full mt-3 py-2.5 bg-gray-800/90 hover:bg-gray-800 text-white font-semibold rounded-xl text-xs flex items-center justify-center gap-2 border border-gray-700 transition">
                    Buka eSIM Saya <i class="fa-solid fa-arrow-right text-[10px]"></i>
                </button>
            </section>

            <!-- CATEGORY SECTION ("Pilih Kategori Layanan") -->
            <section class="space-y-3">
                <div>
                    <span class="text-[10px] font-bold tracking-wider text-blue-400 uppercase">Kategori Layanan eSIM</span>
                    <h2 class="text-lg font-bold text-white">Pilih Kategori Layanan</h2>
                    <p class="text-xs text-gray-400">Klik salah satu kategori di bawah untuk langsung membuka pilihan paket eSIM.</p>
                </div>

                <div class="space-y-3">
                    <!-- Category 1: eSIM Roaming -->
                    <div onclick="openPackageView('roaming')" class="bg-cardBg border border-gray-800 hover:border-blue-500/50 rounded-2xl p-4 cursor-pointer transition relative group">
                        <div class="flex justify-between items-start mb-2">
                            <div class="flex items-center gap-2">
                                <div class="w-8 h-8 rounded-lg bg-blue-500/10 text-blue-400 flex items-center justify-center font-bold">
                                    <i class="fa-solid fa-signal text-xs"></i>
                                </div>
                                <span class="w-5 h-5 rounded-full bg-gray-800 text-gray-300 text-[10px] flex items-center justify-center font-bold">1</span>
                            </div>
                            <span class="text-[10px] font-bold bg-blue-950 text-blue-400 border border-blue-800 px-2.5 py-1 rounded-full uppercase">
                                SUPORT IPHONE INTER
                            </span>
                        </div>
                        <h3 class="text-base font-bold text-white group-hover:text-blue-400 transition">eSIM Roaming</h3>
                        <p class="text-xs text-gray-400 mt-1 leading-relaxed">
                            Koneksi roaming lokal di Indonesia via Telkomsel & Indosat. Suport IMEI terblokir tanpa registrasi.
                        </p>
                        <div class="mt-4 pt-3 border-t border-gray-800/80 flex items-center justify-between text-xs">
                            <span class="text-gray-400 text-[11px] flex items-center gap-1">
                                <i class="fa-solid fa-circle-check text-emerald-400 text-[10px]"></i> Garansi aktif • Tanpa registrasi
                            </span>
                            <span class="text-blue-400 font-semibold flex items-center gap-1 group-hover:translate-x-1 transition-transform">
                                Buka Pilihan Paket <i class="fa-solid fa-box-open text-[10px]"></i>
                            </span>
                        </div>
                    </div>

                    <!-- Category 2: eSIM Travel -->
                    <div onclick="openPackageView('travel')" class="bg-cardBg border border-gray-800 hover:border-blue-500/50 rounded-2xl p-4 cursor-pointer transition relative group">
                        <div class="flex justify-between items-start mb-2">
                            <div class="flex items-center gap-2">
                                <div class="w-8 h-8 rounded-lg bg-indigo-500/10 text-indigo-400 flex items-center justify-center font-bold">
                                    <i class="fa-solid fa-globe text-xs"></i>
                                </div>
                                <span class="w-5 h-5 rounded-full bg-gray-800 text-gray-300 text-[10px] flex items-center justify-center font-bold">2</span>
                            </div>
                            <span class="text-[10px] font-bold bg-indigo-950 text-indigo-400 border border-indigo-800 px-2.5 py-1 rounded-full uppercase">
                                MULTI REGION
                            </span>
                        </div>
                        <h3 class="text-base font-bold text-white group-hover:text-blue-400 transition">eSIM Travel</h3>
                        <p class="text-xs text-gray-400 mt-1 leading-relaxed">
                            Satu eSIM praktis untuk beberapa negara. Pilihan utama untuk liburan luar negeri, umrah, dan perjalanan bisnis.
                        </p>
                        <div class="mt-4 pt-3 border-t border-gray-800/80 flex items-center justify-between text-xs">
                            <span class="text-gray-400 text-[11px] flex items-center gap-1">
                                <i class="fa-solid fa-plane-arrival text-blue-400 text-[10px]"></i> Langsung aktif saat mendarat • 4G/5G
                            </span>
                            <span class="text-blue-400 font-semibold flex items-center gap-1 group-hover:translate-x-1 transition-transform">
                                Buka Pilihan Paket <i class="fa-solid fa-box-open text-[10px]"></i>
                            </span>
                        </div>
                    </div>
                </div>
            </section>

            <!-- TESTIMONIAL MINI BADGE -->
            <div class="text-center py-2">
                <span class="text-[11px] text-gray-400 bg-gray-900 border border-gray-800 px-3 py-1.5 rounded-full">
                    ✨ <strong class="text-white">TESTIMONI:</strong> "Aktivasi super instan, iPhone Inter langsung lancar!"
                </span>
            </div>
        </main>

        <!-- 2. PACKAGE LIST VIEW / MODAL (FULL SCREEN OVERLAY) -->
        <div id="package-view" class="hidden fixed inset-0 z-50 bg-[#0B0F19] overflow-y-auto max-w-md mx-auto border-x border-gray-800">
            <!-- Header -->
            <div class="p-4 sticky top-0 bg-[#0B0F19]/95 backdrop-blur-md border-b border-gray-800 z-20 space-y-3">
                <div class="flex items-center justify-between">
                    <div class="flex items-center gap-2">
                        <span class="text-[10px] bg-blue-950 text-blue-400 border border-blue-800 px-2 py-0.5 rounded font-bold uppercase">KATEGORI 1</span>
                        <span class="text-[10px] bg-emerald-950 text-emerald-400 border border-emerald-800 px-2 py-0.5 rounded font-bold uppercase">SUPORT IPHONE INTER</span>
                    </div>
                    <button onclick="closePackageView()" class="w-8 h-8 rounded-full bg-gray-800 flex items-center justify-center text-gray-400 hover:text-white">
                        <i class="fa-solid fa-xmark text-sm"></i>
                    </button>
                </div>
                <h2 class="text-lg font-bold text-white">Pilihan Paket eSIM Roaming</h2>

                <!-- Category Switcher Tabs -->
                <div class="grid grid-cols-2 gap-2 bg-gray-900 p-1 rounded-xl border border-gray-800">
                    <button id="tab-cat-roaming" onclick="switchCategoryTab('roaming')" class="py-2 text-xs font-bold rounded-lg transition bg-blue-600 text-white flex items-center justify-center gap-1.5">
                        <i class="fa-solid fa-wifi"></i> 1. eSIM Roaming
                    </button>
                    <button id="tab-cat-travel" onclick="switchCategoryTab('travel')" class="py-2 text-xs font-bold rounded-lg transition text-gray-400 hover:text-white flex items-center justify-center gap-1.5">
                        <i class="fa-solid fa-globe"></i> 2. eSIM Travel
                    </button>
                </div>

                <!-- Search Input -->
                <div class="relative">
                    <i class="fa-solid fa-magnifying-glass absolute left-3 top-3 text-xs text-gray-500"></i>
                    <input type="text" id="packageSearch" oninput="filterPackages()" placeholder="Cari kuota atau paket..." class="w-full bg-cardBg border border-gray-800 rounded-xl pl-9 pr-4 py-2 text-xs text-white placeholder-gray-500 focus:outline-none focus:border-blue-500">
                </div>
            </div>

            <!-- Product Cards Container -->
            <div id="packageListContainer" class="p-4 space-y-4">
                <!-- Dynamic injected package cards via JavaScript -->
            </div>

            <div class="p-4 text-center border-t border-gray-800/80 my-4 space-y-1">
                <p class="text-xs text-emerald-400 flex items-center justify-center gap-1">
                    <i class="fa-solid fa-shield-halved text-xs"></i> Garansi Terhubung 100% • QRIS Instan 24 Jam Otomatis
                </p>
            </div>
        </div>

        <!-- 3. MY ESIM PAGE -->
        <main id="page-myesim" class="p-4 space-y-4 hidden">
            <h2 class="text-lg font-bold text-white">eSIM Saya</h2>
            
            <div class="bg-cardBg border border-gray-800 rounded-2xl p-4 space-y-4">
                <div class="flex items-center justify-between border-b border-gray-800 pb-3">
                    <div>
                        <span class="text-[10px] bg-emerald-950 text-emerald-400 border border-emerald-800 px-2 py-0.5 rounded font-semibold">AKTIF</span>
                        <h3 class="text-sm font-bold text-white mt-1">Indonesia - 1GB 1 HARI</h3>
                        <p class="text-[11px] text-gray-400">Order ID: #ESIM-99281</p>
                    </div>
                    <div class="w-10 h-10 rounded-lg bg-blue-600/20 border border-blue-500/30 flex items-center justify-center text-blue-400">
                        <i class="fa-solid fa-qrcode text-lg"></i>
                    </div>
                </div>

                <!-- QR CODE MOCK -->
                <div class="bg-white p-3 rounded-xl max-w-[160px] mx-auto text-center">
                    <img src="https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=LPA:1$rsp.esim.com$ACTIVATION_CODE_123456" alt="QR eSIM" class="w-full h-auto mx-auto">
                    <span class="text-[9px] text-gray-600 font-mono block mt-1">Scan untuk Aktivasi</span>
                </div>

                <!-- LPA Link -->
                <div class="space-y-1">
                    <label class="text-[10px] text-gray-400 font-semibold uppercase">Kode Aktivasi LPA Manual</label>
                    <div class="flex gap-2">
                        <input type="text" readonly value="LPA:1$rsp.esim.com$ACTIVATION_CODE_123456" class="w-full bg-gray-900 border border-gray-800 rounded-lg text-[10px] px-2.5 py-1.5 font-mono text-gray-300">
                        <button onclick="copyToClipboard('LPA:1$rsp.esim.com$ACTIVATION_CODE_123456')" class="bg-blue-600 hover:bg-blue-500 px-3 text-[10px] font-bold rounded-lg text-white">Salin</button>
                    </div>
                </div>

                <!-- Quota Usage Progress -->
                <div class="space-y-1 pt-1">
                    <div class="flex justify-between text-[11px]">
                        <span class="text-gray-400">Sisa Kuota:</span>
                        <span class="text-white font-bold">750 MB / 1000 MB</span>
                    </div>
                    <div class="w-full bg-gray-800 h-2 rounded-full overflow-hidden">
                        <div class="bg-blue-500 h-full rounded-full" style="width: 75%"></div>
                    </div>
                </div>
            </div>
        </main>

        <!-- 4. RIWAYAT (HISTORY) PAGE -->
        <main id="page-riwayat" class="p-4 space-y-4 hidden">
            <h2 class="text-lg font-bold text-white">Riwayat Transaksi</h2>

            <div id="historyList" class="space-y-3">
                <div class="bg-cardBg border border-gray-800 rounded-xl p-3 flex justify-between items-center">
                    <div>
                        <span class="text-[10px] text-emerald-400 bg-emerald-950 px-2 py-0.5 rounded border border-emerald-800 font-bold">LUNAS</span>
                        <h4 class="text-xs font-bold text-white mt-1">eSIM Roaming 1GB 1 HARI</h4>
                        <p class="text-[10px] text-gray-400">20 Okt 2026 • QRIS Instan</p>
                    </div>
                    <span class="text-xs font-bold text-white">Rp 9.999</span>
                </div>
            </div>
        </main>

        <!-- 5. PROFIL PAGE -->
        <main id="page-profil" class="p-4 space-y-4 hidden">
            <h2 class="text-lg font-bold text-white">Profil & Pengaturan</h2>
            
            <div class="bg-cardBg border border-gray-800 rounded-2xl p-4 text-center space-y-2">
                <div class="w-16 h-16 bg-blue-600/20 border border-blue-500/40 rounded-full flex items-center justify-center text-blue-400 text-2xl mx-auto">
                    <i class="fa-solid fa-user"></i>
                </div>
                <h3 class="font-bold text-white text-sm">Pelanggan eSIM</h3>
                <p class="text-xs text-gray-400">+62 812-3456-7890</p>
            </div>

            <div class="bg-cardBg border border-gray-800 rounded-2xl divide-y divide-gray-800 text-xs">
                <button onclick="openModal('guideModal')" class="w-full p-3.5 flex justify-between items-center text-left hover:bg-gray-800/50">
                    <span class="flex items-center gap-2"><i class="fa-solid fa-book text-blue-400"></i> Panduan & Bantuan</span>
                    <i class="fa-solid fa-chevron-right text-gray-600 text-[10px]"></i>
                </button>
                <button onclick="openModal('compatModal')" class="w-full p-3.5 flex justify-between items-center text-left hover:bg-gray-800/50">
                    <span class="flex items-center gap-2"><i class="fa-solid fa-mobile-screen text-emerald-400"></i> Daftar HP yang Mendukung</span>
                    <i class="fa-solid fa-chevron-right text-gray-600 text-[10px]"></i>
                </button>
                <a href="https://wa.me/6281234567890" target="_blank" class="w-full p-3.5 flex justify-between items-center text-left hover:bg-gray-800/50 block">
                    <span class="flex items-center gap-2"><i class="fa-brands fa-whatsapp text-emerald-400"></i> Customer Service (WhatsApp)</span>
                    <i class="fa-solid fa-chevron-right text-gray-600 text-[10px]"></i>
                </a>
            </div>
        </main>

        <!-- FLOATING WHATSAPP BUTTON -->
        <a href="https://wa.me/6281234567890?text=Halo%20Admin,%20saya%20ingin%20tanya%20mengenai%20paket%20eSIM" target="_blank" class="fixed bottom-20 right-4 z-40 bg-emerald-500 hover:bg-emerald-600 text-white p-3 rounded-full shadow-lg flex items-center justify-center transition hover:scale-105">
            <i class="fa-brands fa-whatsapp text-xl"></i>
            <span class="text-xs font-semibold ml-1.5 pr-1 hidden sm:inline">WhatsApp</span>
        </a>

        <!-- FIXED BOTTOM NAVIGATION BAR -->
        <nav class="fixed bottom-0 left-0 right-0 max-w-md mx-auto bg-[#0B0F19]/95 backdrop-blur-md border-t border-gray-800 grid grid-cols-4 py-2 z-40">
            <button onclick="switchTab('beranda')" id="nav-beranda" class="flex flex-col items-center gap-1 text-blue-500">
                <i class="fa-solid fa-house text-base"></i>
                <span class="text-[10px] font-medium">Beranda</span>
            </button>
            <button onclick="switchTab('myesim')" id="nav-myesim" class="flex flex-col items-center gap-1 text-gray-400 hover:text-white">
                <i class="fa-solid fa-qrcode text-base"></i>
                <span class="text-[10px] font-medium">My eSIM</span>
            </button>
            <button onclick="switchTab('riwayat')" id="nav-riwayat" class="flex flex-col items-center gap-1 text-gray-400 hover:text-white">
                <i class="fa-solid fa-clock-rotate-left text-base"></i>
                <span class="text-[10px] font-medium">Riwayat</span>
            </button>
            <button onclick="switchTab('profil')" id="nav-profil" class="flex flex-col items-center gap-1 text-gray-400 hover:text-white">
                <i class="fa-solid fa-user text-base"></i>
                <span class="text-[10px] font-medium">Profil</span>
            </button>
        </nav>

        <!-- CHECKOUT MODAL -->
        <div id="checkoutModal" class="hidden fixed inset-0 bg-black/80 backdrop-blur-sm z-50 flex items-center justify-center p-4">
            <div class="bg-cardBg border border-gray-800 rounded-2xl w-full max-w-sm p-4 space-y-4 relative">
                <button onclick="closeModal('checkoutModal')" class="absolute top-3 right-3 text-gray-400 hover:text-white">
                    <i class="fa-solid fa-xmark"></i>
                </button>
                <h3 class="text-base font-bold text-white flex items-center gap-2">
                    <i class="fa-solid fa-cart-shopping text-blue-400"></i> Konfirmasi Pesanan
                </h3>

                <div id="checkoutDetails" class="bg-gray-900/90 p-3 rounded-xl space-y-2 border border-gray-800 text-xs">
                    <!-- Populated via JS -->
                </div>

                <div class="space-y-2">
                    <label class="text-[11px] text-gray-400 font-semibold">Nomor WhatsApp (untuk kirim QR Code)</label>
                    <input type="tel" id="userPhone" placeholder="081234567890" class="w-full bg-gray-900 border border-gray-800 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-blue-500">
                </div>

                <button onclick="submitOrder()" class="w-full py-3 bg-blue-600 hover:bg-blue-500 font-bold rounded-xl text-xs text-white shadow-lg transition">
                    Pesan & Bayar via WhatsApp / QRIS
                </button>
            </div>
        </div>

        <!-- COMPATIBILITY MODAL -->
        <div id="compatModal" class="hidden fixed inset-0 bg-black/80 backdrop-blur-sm z-50 flex items-center justify-center p-4">
            <div class="bg-cardBg border border-gray-800 rounded-2xl w-full max-w-sm p-4 space-y-3 relative max-h-[80vh] overflow-y-auto">
                <button onclick="closeModal('compatModal')" class="absolute top-3 right-3 text-gray-400 hover:text-white">
                    <i class="fa-solid fa-xmark"></i>
                </button>
                <h3 class="text-sm font-bold text-white flex items-center gap-2">
                    <i class="fa-solid fa-mobile-screen text-blue-400"></i> HP Kompatibel eSIM
                </h3>
                <ul class="text-xs text-gray-300 space-y-2 list-disc pl-4">
                    <li><strong>Apple iPhone:</strong> iPhone XS, XS Max, XR, iPhone 11, 12, 13, 14, 15, 16 series & SE (2020/2022). <em>(Suport iPhone Inter / IMEI Terblokir)</em></li>
                    <li><strong>Samsung:</strong> Galaxy S20, S21, S22, S23, S24 series, Z Flip & Z Fold series.</li>
                    <li><strong>Google Pixel:</strong> Pixel 3 ke atas.</li>
                    <li><strong>Xiaomi / Oppo / Vivo:</strong> Model flagship pilihan (Cek pengaturan HP: Fitur eSIM).</li>
                </ul>
            </div>
        </div>

        <!-- GUIDE MODAL -->
        <div id="guideModal" class="hidden fixed inset-0 bg-black/80 backdrop-blur-sm z-50 flex items-center justify-center p-4">
            <div class="bg-cardBg border border-gray-800 rounded-2xl w-full max-w-sm p-4 space-y-3 relative">
                <button onclick="closeModal('guideModal')" class="absolute top-3 right-3 text-gray-400 hover:text-white">
                    <i class="fa-solid fa-xmark"></i>
                </button>
                <h3 class="text-sm font-bold text-white flex items-center gap-2">
                    <i class="fa-solid fa-book-open text-blue-400"></i> Panduan Aktivasi eSIM
                </h3>
                <ol class="text-xs text-gray-300 space-y-2 list-decimal pl-4">
                    <li>Selesaikan pemesanan paket eSIM.</li>
                    <li>Buka menu <strong>Pengaturan (Settings)</strong> > <strong>Seluler (Cellular)</strong> di HP Anda.</li>
                    <li>Pilih <strong>Tambah eSIM / Add eSIM</strong>.</li>
                    <li>Pindai (Scan) Kode QR yang kami berikan.</li>
                    <li>Aktifkan <strong>Data Roaming</strong> saat Anda ingin menggunakannya.</li>
                </ol>
            </div>
        </div>

    </div>

    <!-- JAVASCRIPT APP LOGIC -->
    <script>
        // Data Products Sample (Identical to Screenshots)
        const products = [
            {
                id: 1,
                category: 'roaming',
                title: 'BEST SELLER 500 MB 1 HARI',
                country: 'Indonesia',
                carrier: 'Telkomsel XL Indosat',
                stock: 50,
                rating: '4.9',
                reviews: '3740',
                sold: '5490',
                quota: '500 Mb',
                activeDays: '1 Hari',
                desc: 'Kuota data 500 mb berlaku selama 1 hari suport iphone inter terblokir',
                priceOriginal: 'Rp 10.000',
                discount: '-50%',
                price: 4999
            },
            {
                id: 2,
                category: 'roaming',
                title: '1GB 1 HARI',
                country: 'Indonesia',
                carrier: 'Telkomsel Indosat',
                stock: 14,
                rating: '4.8',
                reviews: '3519',
                sold: '11.283',
                quota: '1GB',
                activeDays: '1 Hari',
                desc: 'paket data 1gb berlaku selama 24 jam',
                priceOriginal: 'Rp 20.000',
                discount: '-50%',
                price: 9999
            },
            {
                id: 3,
                category: 'roaming',
                title: '3GB 3 HARI',
                country: 'Indonesia',
                carrier: 'Telkomsel XL Indosat',
                stock: 28,
                rating: '4.9',
                reviews: '2100',
                sold: '8400',
                quota: '3GB',
                activeDays: '3 Hari',
                desc: 'Kuota 3GB berlaku 3 hari bebas tanpa batas harian.',
                priceOriginal: 'Rp 35.000',
                discount: '-40%',
                price: 21000
            },
            {
                id: 4,
                category: 'travel',
                title: 'ASIA 5 NEGARA 5GB 7 HARI',
                country: 'Asia Pass',
                carrier: 'Multi Operator Tier-1',
                stock: 99,
                rating: '5.0',
                reviews: '1200',
                sold: '3100',
                quota: '5GB',
                activeDays: '7 Hari',
                desc: 'Berlaku di Singapore, Malaysia, Thailand, Vietnam, & Japan.',
                priceOriginal: 'Rp 120.000',
                discount: '-30%',
                price: 84000
            }
        ];

        let selectedCategory = 'roaming';
        let selectedProduct = null;

        // Render Package List
        function renderPackages() {
            const container = document.getElementById('packageListContainer');
            const searchVal = document.getElementById('packageSearch').value.toLowerCase();
            
            const filtered = products.filter(p => p.category === selectedCategory && p.title.toLowerCase().includes(searchVal));

            if (filtered.length === 0) {
                container.innerHTML = `<div class="text-center py-8 text-xs text-gray-500">Tidak ada paket ditemukan.</div>`;
                return;
            }

            container.innerHTML = filtered.map(p => `
                <div class="bg-cardBg border border-gray-800 rounded-2xl p-4 space-y-3 relative glow-card">
                    <!-- Top Tag & Stock -->
                    <div class="flex items-center justify-between text-xs">
                        <div class="flex items-center gap-1.5 bg-gray-900 border border-gray-800 px-2.5 py-1 rounded-lg">
                            <span>🇮🇩</span>
                            <span class="font-bold text-white">${p.country}</span>
                            <span class="text-[10px] text-gray-400 pl-1 border-l border-gray-700">${p.carrier}</span>
                        </div>
                        <span class="text-[11px] text-emerald-400 font-semibold">● Stok ${p.stock}</span>
                    </div>

                    <!-- Title -->
                    <h3 class="text-sm font-black text-blue-400 tracking-wide">${p.title}</h3>

                    <!-- Rating & Sold Badge -->
                    <div class="flex items-center gap-2 text-[11px]">
                        <span class="bg-amber-950/80 text-amber-300 border border-amber-800 px-2 py-0.5 rounded-full font-bold flex items-center gap-1">
                            <i class="fa-solid fa-star text-amber-400 text-[10px]"></i> ${p.rating} <span class="text-gray-400 font-normal">(${p.reviews} ulasan)</span>
                        </span>
                        <span class="text-gray-400">|</span>
                        <span class="bg-gray-900 text-gray-300 px-2 py-0.5 rounded-full flex items-center gap-1 border border-gray-800">
                            <i class="fa-solid fa-cart-shopping text-gray-400 text-[10px]"></i> ${p.sold} produk terjual
                        </span>
                    </div>

                    <!-- Quota & Validity Box -->
                    <div class="grid grid-cols-2 gap-2 bg-gray-900/90 p-2.5 rounded-xl border border-gray-800">
                        <div class="flex items-center gap-2">
                            <i class="fa-solid fa-wifi text-blue-500 text-xs"></i>
                            <div>
                                <span class="text-[9px] text-gray-400 block">Kuota</span>
                                <span class="text-xs font-bold text-white">${p.quota}</span>
                            </div>
                        </div>
                        <div class="flex items-center gap-2">
                            <i class="fa-solid fa-clock text-blue-500 text-xs"></i>
                            <div>
                                <span class="text-[9px] text-gray-400 block">Masa Aktif</span>
                                <span class="text-xs font-bold text-white">${p.activeDays}</span>
                            </div>
                        </div>
                    </div>

                    <!-- Badge -->
                    <div>
                        <span class="text-[10px] font-bold text-cyan-400 bg-cyan-950/80 border border-cyan-800 px-2 py-0.5 rounded">
                            <i class="fa-solid fa-chart-simple text-[9px]"></i> Bisa Cek Kuota
                        </span>
                    </div>

                    <!-- Description -->
                    <p class="text-xs text-gray-400 leading-relaxed">${p.desc}</p>

                    <!-- Price & Action -->
                    <div class="pt-2 border-t border-gray-800/80 flex items-center justify-between">
                        <div>
                            <div class="flex items-center gap-1 text-[11px]">
                                <span class="line-through text-gray-500">${p.priceOriginal}</span>
                                <span class="bg-red-950 text-red-400 px-1 rounded text-[9px] font-bold">${p.discount}</span>
                            </div>
                            <div class="text-lg font-black text-blue-400">Rp ${p.price.toLocaleString('id-ID')}</div>
                        </div>
                        <span class="text-[10px] text-emerald-400 font-bold flex items-center gap-1 bg-emerald-950/50 border border-emerald-900 px-2 py-1 rounded">
                            <i class="fa-solid fa-bolt text-[9px]"></i> Instan
                        </span>
                    </div>

                    <button onclick="checkoutProduct(${p.id})" class="w-full py-2.5 bg-blue-600 hover:bg-blue-500 text-white font-bold rounded-xl text-xs flex items-center justify-center gap-2 transition shadow-lg shadow-blue-600/20">
                        <i class="fa-solid fa-cart-shopping"></i> Pilih & Pesan Sekarang
                    </button>
                </div>
            `).join('');
        }

        // View Functions
        function openPackageView(cat) {
            selectedCategory = cat;
            switchCategoryTab(cat);
            document.getElementById('package-view').classList.remove('hidden');
        }

        function closePackageView() {
            document.getElementById('package-view').classList.add('hidden');
        }

        function switchCategoryTab(cat) {
            selectedCategory = cat;
            const tabRoaming = document.getElementById('tab-cat-roaming');
            const tabTravel = document.getElementById('tab-cat-travel');

            if (cat === 'roaming') {
                tabRoaming.className = "py-2 text-xs font-bold rounded-lg transition bg-blue-600 text-white flex items-center justify-center gap-1.5";
                tabTravel.className = "py-2 text-xs font-bold rounded-lg transition text-gray-400 hover:text-white flex items-center justify-center gap-1.5";
            } else {
                tabTravel.className = "py-2 text-xs font-bold rounded-lg transition bg-blue-600 text-white flex items-center justify-center gap-1.5";
                tabRoaming.className = "py-2 text-xs font-bold rounded-lg transition text-gray-400 hover:text-white flex items-center justify-center gap-1.5";
            }

            renderPackages();
        }

        function filterPackages() {
            renderPackages();
        }

        // Checkout Modal & WhatsApp Order
        function checkoutProduct(id) {
            selectedProduct = products.find(p => p.id === id);
            const details = document.getElementById('checkoutDetails');
            details.innerHTML = `
                <div class="flex justify-between font-bold text-white">
                    <span>${selectedProduct.title}</span>
                </div>
                <div class="text-gray-400">Masa Aktif: ${selectedProduct.activeDays}</div>
                <div class="flex justify-between border-t border-gray-800 pt-2 text-blue-400 font-bold">
                    <span>Total Bayar:</span>
                    <span>Rp ${selectedProduct.price.toLocaleString('id-ID')}</span>
                </div>
            `;
            openModal('checkoutModal');
        }

        function submitOrder() {
            const phone = document.getElementById('userPhone').value.trim();
            if (!phone) {
                alert('Silakan masukkan nomor WhatsApp Anda.');
                return;
            }

            const message = `Halo Admin, saya mau pesan eSIM:%0A%0A` +
                            `📦 Paket: ${selectedProduct.title}%0A` +
                            `💰 Harga: Rp ${selectedProduct.price.toLocaleString('id-ID')}%0A` +
                            `📱 No. WhatsApp: ${phone}%0A%0A` +
                            `Mohon instruksi pembayarannya. Terima kasih!`;

            window.open(`https://wa.me/6281234567890?text=${message}`, '_blank');
            closeModal('checkoutModal');
        }

        // Tab Switching Logic
        function switchTab(tab) {
            ['beranda', 'myesim', 'riwayat', 'profil'].forEach(t => {
                document.getElementById(`page-${t}`).classList.add('hidden');
                document.getElementById(`nav-${t}`).className = "flex flex-col items-center gap-1 text-gray-400 hover:text-white";
            });

            document.getElementById(`page-${tab}`).classList.remove('hidden');
            document.getElementById(`nav-${tab}`).className = "flex flex-col items-center gap-1 text-blue-500 font-bold";
        }

        // Modal Helpers
        function openModal(id) {
            document.getElementById(id).classList.remove('hidden');
        }

        function closeModal(id) {
            document.getElementById(id).classList.add('hidden');
        }

        function copyToClipboard(text) {
            const dummy = document.createElement('textarea');
            document.body.appendChild(dummy);
            dummy.value = text;
            dummy.select();
            document.execCommand('copy');
            document.body.removeChild(dummy);
            alert('Kode LPA berhasil disalin!');
        }

        // Initialize Render
        renderPackages();
    </script>
</body>
</html>
