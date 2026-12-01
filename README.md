<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SDN 33 Solie — Website Resmi Sekolah Dasar Negeri 33 Solie</title>
    <!-- Google Fonts: Plus Jakarta Sans & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Lucide Icons CDN -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        heading: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    colors: {
                        primary: {
                            50: '#eff6ff',
                            100: '#dbeafe',
                            600: '#2563eb',
                            700: '#1d4ed8',
                            800: '#1e3a8a',
                            900: '#172554',
                        },
                        accent: {
                            400: '#fbbf24',
                            500: '#f59e0b',
                            600: '#d97706',
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased selection:bg-primary-600 selection:text-white flex flex-col min-h-screen">

    <!-- ==================== TOP INFO BAR ==================== -->
    <div class="bg-primary-900 text-slate-200 text-xs py-2 border-b border-primary-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-4 flex-wrap">
                <span class="inline-flex items-center gap-1.5">
                    <i data-lucide="map-pin" class="w-3.5 h-3.5 text-accent-400"></i>
                    <span id="topAddressText">Dusun Solie, Desa Pising, Kec. Donri-Donri, Kab. Soppeng</span>
                </span>
                <span class="hidden sm:inline-flex items-center gap-1.5">
                    <i data-lucide="mail" class="w-3.5 h-3.5 text-accent-400"></i>
                    <span id="topEmailText">info@sdn33solie.sch.id</span>
                </span>
            </div>
            <div class="flex items-center gap-3">
                <span id="cloudSyncBadge" class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full bg-primary-800/90 text-[11px] font-medium text-emerald-300 border border-primary-700">
                    <span id="cloudSyncDot" class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                    <span id="cloudSyncText">Menghubungkan Cloud...</span>
                </span>
                <button onclick="openAdminGate()" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-accent-500 hover:bg-accent-400 text-slate-900 font-bold transition shadow-sm cursor-pointer">
                    <i data-lucide="shield-check" class="w-3.5 h-3.5"></i>
                    <span>Panel Admin</span>
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== HEADER & NAVBAR ==================== -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-18 py-3">
                <!-- Logo & Identitas Sekolah -->
                <button onclick="navigatePublicTab('beranda')" class="flex items-center gap-3 text-left group cursor-pointer">
                    <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-primary-800 to-primary-600 flex items-center justify-center text-white shadow-md group-hover:scale-105 transition">
                        <i data-lucide="graduation-cap" class="w-6 h-6 text-accent-400"></i>
                    </div>
                    <div>
                        <span class="block font-heading font-extrabold text-base sm:text-lg text-primary-900 leading-tight" id="headerSchoolName">SDN 33 SOLIE</span>
                        <span class="block text-[11px] font-medium text-slate-500" id="headerSchoolTagline">Cerdas, Berkarakter & Berakhlak Mulia</span>
                    </div>
                </button>

                <!-- Navigasi Desktop (Tab Header Aktif) -->
                <nav class="hidden lg:flex items-center gap-1.5" aria-label="Navigasi Utama">
                    <button onclick="navigatePublicTab('beranda')" data-nav="beranda" class="public-nav-btn px-3.5 py-2 rounded-xl text-xs font-bold transition cursor-pointer bg-primary-800 text-white shadow-sm">
                        Beranda
                    </button>
                    <button onclick="navigatePublicTab('profil')" data-nav="profil" class="public-nav-btn px-3.5 py-2 rounded-xl text-xs font-semibold text-slate-600 hover:text-primary-800 hover:bg-primary-50 transition cursor-pointer">
                        Profil & Visi Misi
                    </button>
                    <button onclick="navigatePublicTab('berita')" data-nav="berita" class="public-nav-btn px-3.5 py-2 rounded-xl text-xs font-semibold text-slate-600 hover:text-primary-800 hover:bg-primary-50 transition cursor-pointer">
                        Berita
                    </button>
                    <button onclick="navigatePublicTab('guru')" data-nav="guru" class="public-nav-btn px-3.5 py-2 rounded-xl text-xs font-semibold text-slate-600 hover:text-primary-800 hover:bg-primary-50 transition cursor-pointer">
                        Guru & Staf
                    </button>
                    <button onclick="navigatePublicTab('galeri')" data-nav="galeri" class="public-nav-btn px-3.5 py-2 rounded-xl text-xs font-semibold text-slate-600 hover:text-primary-800 hover:bg-primary-50 transition cursor-pointer">
                        Galeri
                    </button>
                    <button onclick="navigatePublicTab('ppdb')" data-nav="ppdb" class="public-nav-btn px-3.5 py-2 rounded-xl text-xs font-semibold text-slate-600 hover:text-primary-800 hover:bg-primary-50 transition cursor-pointer inline-flex items-center gap-1.5">
                        <span>PPDB & Layanan</span>
                        <span class="w-2 h-2 rounded-full bg-accent-500"></span>
                    </button>
                </nav>

                <!-- Tombol Menu Mobile -->
                <button onclick="toggleMobileMenu()" class="lg:hidden p-2.5 rounded-xl border border-slate-200 text-slate-700 hover:bg-slate-100 transition cursor-pointer" aria-label="Buka Menu">
                    <i data-lucide="menu" class="w-5 h-5"></i>
                </button>
            </div>
        </div>

        <!-- Menu Navigasi Mobile -->
        <div id="mobileMenuDrawer" class="hidden lg:hidden bg-white border-t border-slate-100 px-4 py-3 space-y-1.5 shadow-lg">
            <button onclick="navigatePublicTab('beranda'); toggleMobileMenu()" data-nav="beranda" class="public-nav-btn w-full text-left px-4 py-2.5 rounded-xl text-xs font-bold bg-primary-800 text-white">
                Beranda
            </button>
            <button onclick="navigatePublicTab('profil'); toggleMobileMenu()" data-nav="profil" class="public-nav-btn w-full text-left px-4 py-2.5 rounded-xl text-xs font-semibold text-slate-700 hover:bg-primary-50">
                Profil & Visi Misi
            </button>
            <button onclick="navigatePublicTab('berita'); toggleMobileMenu()" data-nav="berita" class="public-nav-btn w-full text-left px-4 py-2.5 rounded-xl text-xs font-semibold text-slate-700 hover:bg-primary-50">
                Berita & Pengumuman
            </button>
            <button onclick="navigatePublicTab('guru'); toggleMobileMenu()" data-nav="guru" class="public-nav-btn w-full text-left px-4 py-2.5 rounded-xl text-xs font-semibold text-slate-700 hover:bg-primary-50">
                Guru & Tenaga Kependidikan
            </button>
            <button onclick="navigatePublicTab('galeri'); toggleMobileMenu()" data-nav="galeri" class="public-nav-btn w-full text-left px-4 py-2.5 rounded-xl text-xs font-semibold text-slate-700 hover:bg-primary-50">
                Galeri Kegiatan
            </button>
            <button onclick="navigatePublicTab('ppdb'); toggleMobileMenu()" data-nav="ppdb" class="public-nav-btn w-full text-left px-4 py-2.5 rounded-xl text-xs font-semibold text-slate-700 hover:bg-primary-50">
                PPDB & Alamat Layanan
            </button>
        </div>
    </header>

    <!-- ==================== TICKER PENGUMUMAN SINGKAT ==================== -->
    <div class="bg-amber-50 border-b border-amber-200/80 py-2">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center gap-3 text-xs">
            <span class="shrink-0 inline-flex items-center gap-1 px-2.5 py-0.5 rounded-lg bg-accent-500 text-slate-900 font-bold uppercase tracking-wide text-[10px]">
                <i data-lucide="megaphone" class="w-3 h-3"></i> Info Terkini
            </span>
            <p id="runningTickerText" class="text-slate-700 font-medium truncate">
                Selamat datang di Portal Resmi SDN 33 Solie — Penerimaan Peserta Didik Baru (PPDB) Tahun Ajaran 2026/2027 telah dibuka!
            </p>
        </div>
    </div>

    <!-- ==================== KONTEN UTAMA (TAMPILAN TAB AKTIF) ==================== -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">

        <!-- 1. TAB BERANDA -->
        <section id="publicSection-beranda" class="public-section space-y-6">
            <!-- Hero Banner Horizontal -->
            <div class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-primary-900 via-primary-800 to-primary-700 text-white shadow-xl border border-primary-700/50">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center p-6 sm:p-10">
                    <div class="lg:col-span-7 space-y-4">
                        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 border border-white/20 text-accent-400 text-xs font-bold">
                            <i data-lucide="award" class="w-3.5 h-3.5"></i>
                            <span id="heroAccreditationBadge">Terakreditasi B • NPSN: 40303674</span>
                        </div>
                        <h1 id="heroTitleText" class="font-heading font-extrabold text-2xl sm:text-4xl lg:text-[2.6rem] leading-tight tracking-tight">
                            Mewujudkan Generasi Unggul, Cerdas, dan Berakhlak Mulia
                        </h1>
                        <p id="heroSubtitleText" class="text-slate-200 text-sm sm:text-base leading-relaxed max-w-2xl">
                            Selamat datang di website resmi SD Negeri 33 Solie. Wadah informasi pendidikan, kegiatan siswa, prestasi akademik, serta layanan PPDB bagi orang tua dan masyarakat.
                        </p>
                        <div class="pt-2 flex flex-wrap items-center gap-3">
                            <button onclick="navigatePublicTab('ppdb')" class="inline-flex items-center gap-2 bg-accent-500 hover:bg-accent-400 text-slate-900 font-bold text-xs sm:text-sm px-5 py-3 rounded-2xl shadow-lg transition cursor-pointer">
                                <i data-lucide="user-plus" class="w-4 h-4"></i>
                                <span>Info Pendaftaran PPDB</span>
                            </button>
                            <button onclick="navigatePublicTab('profil')" class="inline-flex items-center gap-2 bg-white/15 hover:bg-white/25 text-white font-semibold text-xs sm:text-sm px-5 py-3 rounded-2xl border border-white/25 transition cursor-pointer">
                                <i data-lucide="building-2" class="w-4 h-4"></i>
                                <span>Profil Sekolah</span>
                            </button>
                        </div>
                    </div>
                    <div class="lg:col-span-5">
                        <div class="relative rounded-2xl overflow-hidden border-4 border-white/15 shadow-2xl aspect-[16/10] bg-primary-950">
                            <img id="heroBannerImage" src="https://placehold.co/800x500/1e3a8a/ffffff?text=Gedung+SDN+33+Solie" onerror="this.onerror=null;this.src='https://placehold.co/800x500/1e3a8a/ffffff?text=Gedung+SDN+33+Solie';" alt="Foto SDN 33 Solie" class="w-full h-full object-cover">
                        </div>
                    </div>
                </div>
            </div>

            <!-- Baris Statistik Horizontal 4 Kolom -->
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
                <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm flex items-center gap-4">
                    <div class="w-12 h-12 rounded-2xl bg-primary-50 text-primary-700 flex items-center justify-center shrink-0">
                        <i data-lucide="users" class="w-6 h-6"></i>
                    </div>
                    <div>
                        <p id="statStudents" class="font-heading font-extrabold text-2xl text-slate-900">148</p>
                        <p class="text-xs font-medium text-slate-500">Peserta Didik Aktif</p>
                    </div>
                </div>
                <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm flex items-center gap-4">
                    <div class="w-12 h-12 rounded-2xl bg-amber-50 text-accent-600 flex items-center justify-center shrink-0">
                        <i data-lucide="user-check" class="w-6 h-6"></i>
                    </div>
                    <div>
                        <p id="statTeachers" class="font-heading font-extrabold text-2xl text-slate-900">14</p>
                        <p class="text-xs font-medium text-slate-500">Guru & Tenaga Staf</p>
                    </div>
                </div>
                <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm flex items-center gap-4">
                    <div class="w-12 h-12 rounded-2xl bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
                        <i data-lucide="door-open" class="w-6 h-6"></i>
                    </div>
                    <div>
                        <p id="statClasses" class="font-heading font-extrabold text-2xl text-slate-900">6</p>
                        <p class="text-xs font-medium text-slate-500">Rombongan Belajar</p>
                    </div>
                </div>
                <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm flex items-center gap-4">
                    <div class="w-12 h-12 rounded-2xl bg-purple-50 text-purple-600 flex items-center justify-center shrink-0">
                        <i data-lucide="trophy" class="w-6 h-6"></i>
                    </div>
                    <div>
                        <p id="statAchievements" class="font-heading font-extrabold text-2xl text-slate-900">24+</p>
                        <p class="text-xs font-medium text-slate-500">Prestasi Siswa</p>
                    </div>
                </div>
            </div>

            <!-- Kartu Akses Cepat Horizontal -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                <button onclick="navigatePublicTab('berita')" class="bg-white hover:border-primary-400 p-5 rounded-2xl border border-slate-200/80 shadow-sm text-left transition group cursor-pointer flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-primary-50 text-primary-700 flex items-center justify-center shrink-0 group-hover:bg-primary-700 group-hover:text-white transition">
                        <i data-lucide="newspaper" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h3 class="font-heading font-bold text-sm text-slate-900 group-hover:text-primary-800">Berita & Agenda Sekolah</h3>
                        <p class="text-xs text-slate-500 mt-1">Lihat informasi kegiatan terbaru dan pengumuman resmi SDN 33 Solie.</p>
                    </div>
                </button>
                <button onclick="navigatePublicTab('guru')" class="bg-white hover:border-primary-400 p-5 rounded-2xl border border-slate-200/80 shadow-sm text-left transition group cursor-pointer flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-amber-50 text-accent-600 flex items-center justify-center shrink-0 group-hover:bg-accent-500 group-hover:text-slate-900 transition">
                        <i data-lucide="users-round" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h3 class="font-heading font-bold text-sm text-slate-900 group-hover:text-primary-800">Direktori Guru & Staf</h3>
                        <p class="text-xs text-slate-500 mt-1">Kenali tenaga pendidik profesional dan staf kependidikan sekolah.</p>
                    </div>
                </button>
                <button onclick="navigatePublicTab('galeri')" class="bg-white hover:border-primary-400 p-5 rounded-2xl border border-slate-200/80 shadow-sm text-left transition group cursor-pointer flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 group-hover:bg-emerald-600 group-hover:text-white transition">
                        <i data-lucide="images" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h3 class="font-heading font-bold text-sm text-slate-900 group-hover:text-primary-800">Galeri Dokumentasi</h3>
                        <p class="text-xs text-slate-500 mt-1">Dokumentasi foto pembelajaran, ekstrakurikuler, dan prestasi siswa.</p>
                    </div>
                </button>
            </div>
        </section>

        <!-- 2. TAB PROFIL & VISI MISI (TATA LETAK HORIZONTAL BERDAMPINGAN) -->
        <section id="publicSection-profil" class="public-section hidden space-y-6">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
                <!-- Kolom Kiri (5 Kolom): Sambutan Kepala Sekolah -->
                <div class="lg:col-span-5 bg-white rounded-3xl border border-slate-200/80 shadow-sm p-6 flex flex-col justify-between">
                    <div class="space-y-4">
                        <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-primary-50 text-primary-800 text-xs font-bold">
                            <i data-lucide="quote" class="w-3.5 h-3.5"></i> Sambutan Kepala Sekolah
                        </span>
                        <div class="flex items-center gap-4">
                            <img id="kepsekAvatarImg" src="https://placehold.co/150x150/1e40af/ffffff?text=Kepala+Sekolah" onerror="this.onerror=null;this.src='https://placehold.co/150x150/1e40af/ffffff?text=Kepala+Sekolah';" alt="Kepala Sekolah SDN 33 Solie" class="w-20 h-20 rounded-2xl object-cover border-2 border-primary-100 shadow-sm shrink-0">
                            <div>
                                <h2 id="kepsekNameText" class="font-heading font-bold text-base text-slate-900">Hj. Rosmiati, S.Pd., M.Pd.</h2>
                                <p class="text-xs font-semibold text-primary-700">Kepala UPTD SDN 33 Solie</p>
                                <p id="kepsekNipText" class="text-[11px] text-slate-500 mt-0.5">NIP. 19720814 199603 2 004</p>
                            </div>
                        </div>
                        <p id="kepsekMessageText" class="text-xs sm:text-sm text-slate-600 leading-relaxed bg-slate-50 p-4 rounded-2xl border border-slate-100">
                            "Assalamu'alaikum Warahmatullahi Wabarakatuh. Puji syukur kita panjatkan ke hadirat Allah SWT. Website resmi SDN 33 Solie hadir sebagai sarana informasi dan komunikasi transparan antara sekolah, orang tua peserta didik, dan masyarakat luas."
                        </p>
                    </div>
                    <div class="pt-4 mt-4 border-t border-slate-100 flex items-center justify-between text-xs text-slate-500">
                        <span>Kurikulum Merdeka</span>
                        <span class="font-bold text-primary-800">SDN 33 Solie</span>
                    </div>
                </div>

                <!-- Kolom Kanan (7 Kolom): Identitas Sekolah & Visi Misi -->
                <div class="lg:col-span-7 bg-white rounded-3xl border border-slate-200/80 shadow-sm p-6 space-y-5">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-4">
                        <div>
                            <h2 class="font-heading font-extrabold text-xl text-slate-900">Profil & Visi Misi Sekolah</h2>
                            <p class="text-xs text-slate-500">Identitas satuan pendidikan dan arah pengembangan mutu SDN 33 Solie</p>
                        </div>
                        <span id="profileNpsnBadge" class="px-3 py-1.5 rounded-xl bg-amber-50 text-accent-600 border border-amber-200 text-xs font-bold">
                            NPSN: 40303674
                        </span>
                    </div>

                    <!-- Grid Identitas Singkat -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
                        <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-100">
                            <span class="text-slate-400 block">Status & Akreditasi</span>
                            <span id="profileStatusText" class="font-bold text-slate-800 mt-0.5 block">Negeri — Terakreditasi B</span>
                        </div>
                        <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-100">
                            <span class="text-slate-400 block">Kurikulum</span>
                            <span id="profileCurriculumText" class="font-bold text-slate-800 mt-0.5 block">Kurikulum Merdeka & P5</span>
                        </div>
                    </div>

                    <!-- Visi & Misi Berdampingan -->
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <div class="p-4 rounded-2xl bg-primary-50/70 border border-primary-100 space-y-2">
                            <h3 class="font-heading font-bold text-sm text-primary-900 flex items-center gap-1.5">
                                <i data-lucide="compass" class="w-4 h-4 text-primary-700"></i> Visi Sekolah
                            </h3>
                            <p id="schoolVisionText" class="text-xs text-slate-700 leading-relaxed font-medium">
                                "Terwujudnya Peserta Didik yang Beriman, Bertakwa, Cerdas, Terampil, Mandiri, dan Berwawasan Lingkungan."
                            </p>
                        </div>
                        <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/70 space-y-2">
                            <h3 class="font-heading font-bold text-sm text-slate-900 flex items-center gap-1.5">
                                <i data-lucide="list-checks" class="w-4 h-4 text-accent-600"></i> Misi Utama
                            </h3>
                            <ul id="schoolMissionList" class="text-xs text-slate-600 space-y-1.5 list-disc pl-4">
                                <li>Menanamkan nilai keimanan dan akhlak mulia dalam keseharian siswa.</li>
                                <li>Melaksanakan pembelajaran aktif, inovatif, dan menyenangkan.</li>
                                <li>Mengembangkan bakat, minat, serta literasi numerasi peserta didik.</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. TAB BERITA & PENGUMUMAN -->
        <section id="publicSection-berita" class="public-section hidden space-y-6">
            <div class="flex flex-wrap items-center justify-between gap-3 bg-white p-5 rounded-3xl border border-slate-200/80 shadow-sm">
                <div>
                    <h2 class="font-heading font-extrabold text-xl text-slate-900">Berita & Pengumuman Sekolah</h2>
                    <p class="text-xs text-slate-500">Informasi kegiatan belajar mengajar, prestasi siswa, dan agenda resmi SDN 33 Solie</p>
                </div>
                <span class="px-3 py-1.5 rounded-xl bg-primary-50 text-primary-800 text-xs font-bold" id="newsCountBadge">3 Artikel</span>
            </div>
            <div id="publicNewsGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Kartu berita dirender oleh JavaScript -->
            </div>
        </section>

        <!-- 4. TAB GURU & TENAGA KEPENDIDIKAN -->
        <section id="publicSection-guru" class="public-section hidden space-y-6">
            <div class="flex flex-wrap items-center justify-between gap-3 bg-white p-5 rounded-3xl border border-slate-200/80 shadow-sm">
                <div>
                    <h2 class="font-heading font-extrabold text-xl text-slate-900">Direktori Guru & Tenaga Kependidikan</h2>
                    <p class="text-xs text-slate-500">Pendidik dan staf profesional yang membimbing peserta didik SDN 33 Solie</p>
                </div>
                <span class="px-3 py-1.5 rounded-xl bg-amber-50 text-accent-600 text-xs font-bold" id="teacherCountBadge">4 Pendidik</span>
            </div>
            <div id="publicTeachersGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                <!-- Kartu guru dirender oleh JavaScript -->
            </div>
        </section>

        <!-- 5. TAB GALERI KEGIATAN -->
        <section id="publicSection-galeri" class="public-section hidden space-y-6">
            <div class="flex flex-wrap items-center justify-between gap-3 bg-white p-5 rounded-3xl border border-slate-200/80 shadow-sm">
                <div>
                    <h2 class="font-heading font-extrabold text-xl text-slate-900">Galeri Dokumentasi Kegiatan</h2>
                    <p class="text-xs text-slate-500">Momen kegiatan akademik, upacara, pramuka, dan prestasi siswa SDN 33 Solie</p>
                </div>
                <span class="px-3 py-1.5 rounded-xl bg-emerald-50 text-emerald-700 text-xs font-bold" id="galleryCountBadge">3 Dokumentasi</span>
            </div>
            <div id="publicGalleryGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Kartu galeri dirender oleh JavaScript -->
            </div>
        </section>

        <!-- 6. TAB PPDB & ALAMAT LAYANAN INFORMASI (TATA LETAK HORIZONTAL 2 KOLOM) -->
        <section id="publicSection-ppdb" class="public-section hidden space-y-6">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 items-stretch">
                <!-- Kolom Kiri: Informasi PPDB -->
                <div class="bg-white rounded-3xl border border-slate-200/80 shadow-sm p-6 sm:p-7 flex flex-col justify-between space-y-5">
                    <div class="space-y-4">
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-100 text-emerald-800 text-xs font-bold" id="ppdbStatusBadge">
                                <span class="w-2 h-2 rounded-full bg-emerald-500"></span> Pendaftaran Dibuka
                            </span>
                            <span class="text-xs font-bold text-primary-800 bg-primary-50 px-3 py-1 rounded-xl" id="ppdbYearText">TA 2026/2027</span>
                        </div>
                        <h2 id="ppdbTitleText" class="font-heading font-extrabold text-xl sm:text-2xl text-slate-900">
                            Penerimaan Peserta Didik Baru (PPDB)
                        </h2>
                        <p id="ppdbDescriptionText" class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                            SDN 33 Solie membuka pendaftaran calon peserta didik baru kelas 1 dengan lingkungan belajar ramah anak, bebas pungutan liar, dan pendampingan penuh oleh wali kelas.
                        </p>

                        <!-- Info Jadwal & Kuota Horizontal -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
                            <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200/70">
                                <span class="text-slate-400 block">Jadwal Pendaftaran</span>
                                <span id="ppdbScheduleText" class="font-bold text-slate-800 mt-0.5 block">1 Juni – 10 Juli 2026</span>
                            </div>
                            <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200/70">
                                <span class="text-slate-400 block">Kuota & Jalur</span>
                                <span id="ppdbQuotaText" class="font-bold text-slate-800 mt-0.5 block">28 Siswa (Zonasi & Afirmasi)</span>
                            </div>
                        </div>

                        <!-- Syarat Pendaftaran -->
                        <div class="p-4 rounded-2xl bg-amber-50/70 border border-amber-200/80 space-y-2">
                            <h3 class="font-heading font-bold text-xs uppercase tracking-wider text-amber-900">Persyaratan Dokumen PPDB:</h3>
                            <ul id="ppdbRequirementsList" class="text-xs text-slate-700 space-y-1.5 list-disc pl-4">
                                <li>Fotokopi Akta Kelahiran (Usia minimal 6 tahun pada 1 Juli).</li>
                                <li>Fotokopi Kartu Keluarga (KK) & KTP Orang Tua/Wali.</li>
                                <li>Pas foto berwarna ukuran 3x4 sebanyak 2 lembar.</li>
                            </ul>
                        </div>
                    </div>

                    <div class="pt-2">
                        <a id="ppdbWhatsappLink" href="https://wa.me/6285200003333" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs sm:text-sm px-5 py-3.5 rounded-2xl shadow-md transition">
                            <i data-lucide="message-circle" class="w-4 h-4"></i>
                            <span id="ppdbWhatsappBtnLabel">Hubungi Panitia PPDB via WhatsApp</span>
                        </a>
                    </div>
                </div>

                <!-- Kolom Kanan: Alamat & Layanan Informasi Sekolah -->
                <div class="bg-white rounded-3xl border border-slate-200/80 shadow-sm p-6 sm:p-7 flex flex-col justify-between space-y-5">
                    <div class="space-y-4">
                        <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-primary-50 text-primary-800 text-xs font-bold">
                            <i data-lucide="headset" class="w-3.5 h-3.5"></i> Pusat Layanan Informasi & TU
                        </span>
                        <h2 class="font-heading font-extrabold text-xl sm:text-2xl text-slate-900">
                            Alamat & Layanan Informasi Sekolah
                        </h2>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                            Orang tua siswa dan masyarakat dapat berkunjung langsung ke ruang Tata Usaha / Layanan Informasi SDN 33 Solie atau menghubungi kontak resmi berikut:
                        </p>

                        <div class="space-y-3 text-xs">
                            <div class="flex items-start gap-3 p-3.5 rounded-2xl bg-slate-50 border border-slate-200/70">
                                <div class="w-9 h-9 rounded-xl bg-primary-100 text-primary-800 flex items-center justify-center shrink-0">
                                    <i data-lucide="map-pin" class="w-4 h-4"></i>
                                </div>
                                <div>
                                    <span class="font-bold text-slate-900 block">Alamat Lengkap Sekolah</span>
                                    <span id="serviceAddressText" class="text-slate-600 mt-0.5 block">Dusun Solie, Desa Pising, Kec. Donri-Donri, Kab. Soppeng, Sulawesi Selatan 90853</span>
                                </div>
                            </div>

                            <div class="flex items-start gap-3 p-3.5 rounded-2xl bg-slate-50 border border-slate-200/70">
                                <div class="w-9 h-9 rounded-xl bg-amber-100 text-accent-600 flex items-center justify-center shrink-0">
                                    <i data-lucide="clock" class="w-4 h-4"></i>
                                </div>
                                <div>
                                    <span class="font-bold text-slate-900 block">Jam Pelayanan Informasi & Tata Usaha</span>
                                    <span id="serviceHoursText" class="text-slate-600 mt-0.5 block">Senin – Sabtu, Pukul 07.30 – 13.30 WITA</span>
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div class="flex items-start gap-3 p-3.5 rounded-2xl bg-slate-50 border border-slate-200/70">
                                    <div class="w-9 h-9 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
                                        <i data-lucide="phone" class="w-4 h-4"></i>
                                    </div>
                                    <div>
                                        <span class="font-bold text-slate-900 block">Telepon / WA</span>
                                        <span id="servicePhoneText" class="text-slate-600 mt-0.5 block">0852-0000-3333</span>
                                    </div>
                                </div>
                                <div class="flex items-start gap-3 p-3.5 rounded-2xl bg-slate-50 border border-slate-200/70">
                                    <div class="w-9 h-9 rounded-xl bg-purple-100 text-purple-700 flex items-center justify-center shrink-0">
                                        <i data-lucide="mail" class="w-4 h-4"></i>
                                    </div>
                                    <div>
                                        <span class="font-bold text-slate-900 block">Email Resmi</span>
                                        <span id="serviceEmailText" class="text-slate-600 mt-0.5 block break-all">info@sdn33solie.sch.id</span>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="pt-2">
                        <a id="serviceMapsLink" href="https://maps.google.com/?q=SDN+33+Solie+Soppeng" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 bg-primary-800 hover:bg-primary-900 text-white font-bold text-xs sm:text-sm px-5 py-3.5 rounded-2xl shadow-md transition">
                            <i data-lucide="navigation" class="w-4 h-4 text-accent-400"></i>
                            <span>Buka Lokasi di Google Maps</span>
                        </a>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- ==================== FOOTER ==================== -->
    <footer class="bg-primary-950 text-slate-300 border-t border-primary-900 mt-auto">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
            <div class="flex items-center gap-2.5">
                <div class="w-8 h-8 rounded-xl bg-primary-800 flex items-center justify-center text-accent-400">
                    <i data-lucide="graduation-cap" class="w-4 h-4"></i>
                </div>
                <div>
                    <span class="font-heading font-bold text-white block" id="footerSchoolName">SD Negeri 33 Solie</span>
                    <span class="text-[11px] text-slate-400">Portal Informasi Pendidikan Resmi</span>
                </div>
            </div>
            <p class="text-slate-400 text-center sm:text-right">
                &copy; <span id="currentYearSpan">2026</span> SDN 33 Solie. Hak Cipta Dilindungi.
            </p>
        </div>
    </footer>

    <!-- ==================== MODAL DETAIL BERITA ==================== -->
    <div id="newsDetailModal" class="fixed inset-0 z-50 hidden bg-slate-900/70 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl border border-slate-200">
            <div class="relative h-56 sm:h-64 bg-slate-900">
                <img id="modalNewsImage" src="" onerror="this.onerror=null;this.src='https://placehold.co/800x450/1e3a8a/ffffff?text=Berita+SDN+33+Solie';" alt="Gambar Berita" class="w-full h-full object-cover">
                <button onclick="closeNewsModal()" class="absolute top-4 right-4 w-9 h-9 rounded-full bg-slate-900/75 text-white hover:bg-slate-900 flex items-center justify-center transition cursor-pointer">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div class="p-6 space-y-3">
                <div class="flex items-center gap-2 text-xs text-slate-500">
                    <span id="modalNewsCategory" class="px-2.5 py-0.5 rounded-lg bg-primary-50 text-primary-800 font-bold">Kegiatan</span>
                    <span>&bull;</span>
                    <span id="modalNewsDate">12 Mei 2026</span>
                </div>
                <h3 id="modalNewsTitle" class="font-heading font-extrabold text-xl text-slate-900">Judul Berita</h3>
                <p id="modalNewsContent" class="text-sm text-slate-600 leading-relaxed whitespace-pre-line">Isi lengkap berita...</p>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL LOGIN ADMIN ==================== -->
    <div id="adminLoginModal" class="fixed inset-0 z-50 hidden bg-slate-900/75 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-8 shadow-2xl border border-slate-200 space-y-5">
            <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-2xl bg-primary-800 text-accent-400 flex items-center justify-center">
                        <i data-lucide="lock" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h3 class="font-heading font-extrabold text-lg text-slate-900">Login Panel Admin</h3>
                        <p class="text-xs text-slate-500">Khusus Operator & Kepala SDN 33 Solie</p>
                    </div>
                </div>
                <button onclick="closeAdminLoginModal()" class="p-2 rounded-xl text-slate-400 hover:bg-slate-100 hover:text-slate-700 cursor-pointer">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <form onsubmit="handleAdminLogin(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Username Admin</label>
                    <input type="text" id="adminUsernameInput" required placeholder="Masukkan username" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-primary-600 focus:border-primary-600 outline-none">
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Kata Sandi</label>
                    <input type="password" id="adminPasswordInput" required placeholder="Masukkan kata sandi" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-primary-600 focus:border-primary-600 outline-none">
                </div>
                <p id="loginErrorMsg" class="hidden text-xs font-semibold text-red-600 bg-red-50 p-2.5 rounded-xl border border-red-200">
                    Username atau kata sandi salah!
                </p>
                <button type="submit" class="w-full bg-primary-800 hover:bg-primary-900 text-white font-bold text-sm py-3 rounded-xl shadow-md transition cursor-pointer">
                    Masuk ke Dashboard Admin
                </button>
            </form>
        </div>
    </div>

    <!-- ==================== DASHBOARD ADMIN FULLSCREEN ==================== -->
    <div id="adminDashboardPanel" class="fixed inset-0 z-50 hidden bg-slate-100 overflow-y-auto">
        <!-- Topbar Admin -->
        <div class="sticky top-0 z-30 bg-primary-900 text-white border-b border-primary-800 shadow-md">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3.5 flex flex-wrap items-center justify-between gap-3">
                <div class="flex items-center gap-3">
                    <div class="w-9 h-9 rounded-xl bg-accent-500 text-slate-900 flex items-center justify-center font-bold">
                        <i data-lucide="layout-dashboard" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h2 class="font-heading font-extrabold text-sm sm:text-base">Dashboard Admin SDN 33 Solie</h2>
                        <p class="text-[11px] text-slate-300">Kelola Profil, PPDB, Berita, Guru, Galeri & Cloud Storage</p>
                    </div>
                </div>
                <div class="flex items-center gap-2">
                    <button onclick="resetToDefaultData()" class="px-3 py-2 rounded-xl bg-white/10 hover:bg-white/20 text-xs font-semibold transition cursor-pointer">
                        Reset Awal
                    </button>
                    <button onclick="closeAdminDashboard()" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-accent-500 hover:bg-accent-400 text-slate-900 text-xs font-bold shadow transition cursor-pointer">
                        <i data-lucide="eye" class="w-4 h-4"></i>
                        <span>Lihat Website</span>
                    </button>
                    <button onclick="logoutAdmin()" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-red-600 hover:bg-red-700 text-white text-xs font-bold transition cursor-pointer">
                        <i data-lucide="log-out" class="w-4 h-4"></i>
                        <span>Keluar</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- Navigasi Tab Admin -->
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-4">
            <div class="flex items-center gap-1 overflow-x-auto bg-white px-3 rounded-2xl border border-slate-200 shadow-sm">
                <button onclick="switchAdminTab('profil')" id="tabBtn-profil" class="admin-tab-btn px-4 py-3.5 text-xs sm:text-sm font-bold border-b-2 border-primary-800 text-primary-800 whitespace-nowrap cursor-pointer">
                    1. Profil & Statistik
                </button>
                <button onclick="switchAdminTab('ppdb')" id="tabBtn-ppdb" class="admin-tab-btn px-4 py-3.5 text-xs sm:text-sm font-semibold border-b-2 border-transparent text-slate-500 hover:text-slate-800 whitespace-nowrap cursor-pointer">
                    2. PPDB & Layanan Info
                </button>
                <button onclick="switchAdminTab('berita')" id="tabBtn-berita" class="admin-tab-btn px-4 py-3.5 text-xs sm:text-sm font-semibold border-b-2 border-transparent text-slate-500 hover:text-slate-800 whitespace-nowrap cursor-pointer">
                    3. Berita & Pengumuman
                </button>
                <button onclick="switchAdminTab('guru')" id="tabBtn-guru" class="admin-tab-btn px-4 py-3.5 text-xs sm:text-sm font-semibold border-b-2 border-transparent text-slate-500 hover:text-slate-800 whitespace-nowrap cursor-pointer">
                    4. Guru & Staf
                </button>
                <button onclick="switchAdminTab('galeri')" id="tabBtn-galeri" class="admin-tab-btn px-4 py-3.5 text-xs sm:text-sm font-semibold border-b-2 border-transparent text-slate-500 hover:text-slate-800 whitespace-nowrap cursor-pointer">
                    5. Galeri Kegiatan
                </button>
                <button onclick="switchAdminTab('cloud')" id="tabBtn-cloud" class="admin-tab-btn px-4 py-3.5 text-xs sm:text-sm font-semibold border-b-2 border-transparent text-slate-500 hover:text-slate-800 whitespace-nowrap cursor-pointer">
                    6. Cloud & Cadangan Data
                </button>
            </div>

            <!-- Konten Tab Admin -->
            <div class="py-6">

                <!-- TAB 1: PROFIL, SAMBUTAN & STATISTIK -->
                <div id="adminTab-profil" class="admin-tab-content space-y-6">
                    <form onsubmit="saveProfileSettings(event)" class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                        <!-- Kolom Kiri: Identitas & Hero -->
                        <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm space-y-4">
                            <h3 class="font-heading font-bold text-base text-primary-900 border-b border-slate-100 pb-3">Identitas Utama & Hero Banner</h3>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 mb-1">Nama Sekolah</label>
                                    <input type="text" id="inputSchoolName" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                                </div>
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 mb-1">Slogan / Tagline</label>
                                    <input type="text" id="inputSchoolTagline" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                                </div>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Teks Ticker Info Berjalan</label>
                                <input type="text" id="inputTickerText" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Judul Utama Hero Banner</label>
                                <input type="text" id="inputHeroTitle" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Deskripsi Hero Banner</label>
                                <textarea id="inputHeroSubtitle" rows="2" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs"></textarea>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Unggah Foto Gedung / Hero Sekolah (.JPG/.JPEG)</label>
                                <input type="file" accept=".jpg,.jpeg,image/jpeg" onchange="handleJpgUpload(event, 'heroBanner', 'heroBannerPreview')" class="w-full px-3 py-1.5 rounded-xl border border-slate-300 text-xs bg-slate-50 file:mr-3 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-bold file:bg-primary-50 file:text-primary-800 cursor-pointer">
                                <div class="mt-2 flex items-center gap-3 bg-slate-50 p-2.5 rounded-xl border border-slate-200/80">
                                    <img id="heroBannerPreview" src="https://placehold.co/320x180/1e3a8a/ffffff?text=Hero+Sekolah" alt="Preview Hero" class="w-24 h-14 rounded-lg object-cover border border-slate-300 shrink-0 bg-white">
                                    <span class="text-[11px] text-slate-500">Pratinjau foto gedung/halaman sekolah yang tampil di Beranda.</span>
                                </div>
                            </div>
                            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-1">
                                <div>
                                    <label class="block text-[11px] font-bold text-slate-700 mb-1">Jml Siswa</label>
                                    <input type="text" id="inputStatStudents" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs">
                                </div>
                                <div>
                                    <label class="block text-[11px] font-bold text-slate-700 mb-1">Jml Guru</label>
                                    <input type="text" id="inputStatTeachers" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs">
                                </div>
                                <div>
                                    <label class="block text-[11px] font-bold text-slate-700 mb-1">Rombel</label>
                                    <input type="text" id="inputStatClasses" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs">
                                </div>
                                <div>
                                    <label class="block text-[11px] font-bold text-slate-700 mb-1">Prestasi</label>
                                    <input type="text" id="inputStatAchievements" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs">
                                </div>
                            </div>
                        </div>

                        <!-- Kolom Kanan: Kepala Sekolah & Visi Misi -->
                        <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm space-y-4">
                            <h3 class="font-heading font-bold text-base text-primary-900 border-b border-slate-100 pb-3">Sambutan Kepala Sekolah & Visi Misi</h3>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 mb-1">Nama Kepala Sekolah</label>
                                    <input type="text" id="inputKepsekName" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                                </div>
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 mb-1">NIP Kepala Sekolah</label>
                                    <input type="text" id="inputKepsekNip" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                                </div>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Unggah Foto Kepala Sekolah (.JPG/.JPEG)</label>
                                <input type="file" accept=".jpg,.jpeg,image/jpeg" onchange="handleJpgUpload(event, 'kepsekPhoto', 'kepsekPhotoPreview')" class="w-full px-3 py-1.5 rounded-xl border border-slate-300 text-xs bg-slate-50 file:mr-3 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-bold file:bg-primary-50 file:text-primary-800 cursor-pointer">
                            </div>
                            <div class="flex items-center gap-4 bg-slate-50 p-3.5 rounded-2xl border border-slate-200/80">
                                <img id="kepsekPhotoPreview" src="https://placehold.co/150x150/1e40af/ffffff?text=Kepsek" onerror="this.onerror=null;this.src='https://placehold.co/150x150/1e40af/ffffff?text=Kepsek';" alt="Preview Foto Kepala Sekolah" class="w-16 h-16 rounded-xl object-cover border border-slate-300 shrink-0 bg-white">
                                <div class="text-xs text-slate-600">
                                    <p class="font-bold text-slate-800">Pratinjau Foto Kepala Sekolah</p>
                                    <p>Unggah file foto formal berformat <strong>.jpg</strong> atau <strong>.jpeg</strong> dari perangkat Anda.</p>
                                </div>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Teks Sambutan Kepala Sekolah</label>
                                <textarea id="inputKepsekMessage" rows="3" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs"></textarea>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Visi Sekolah</label>
                                <textarea id="inputSchoolVision" rows="2" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs"></textarea>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Misi Sekolah (Pisahkan tiap poin dengan baris baru / Enter)</label>
                                <textarea id="inputSchoolMission" rows="3" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs"></textarea>
                            </div>
                            <div class="flex justify-end pt-2">
                                <button type="submit" class="inline-flex items-center gap-2 bg-primary-800 hover:bg-primary-900 text-white font-bold text-xs px-5 py-2.5 rounded-xl shadow transition cursor-pointer">
                                    <i data-lucide="save" class="w-4 h-4 text-accent-400"></i>
                                    <span>Simpan Profil & Statistik</span>
                                </button>
                            </div>
                        </div>
                    </form>
                </div>

                <!-- TAB 2: EDIT INFORMASI PPDB & ALAMAT LAYANAN INFORMASI -->
                <div id="adminTab-ppdb" class="admin-tab-content hidden">
                    <form onsubmit="savePpdbAndServiceSettings(event)" class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                        <!-- Kolom Kiri: Pengaturan Informasi PPDB -->
                        <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm space-y-4">
                            <div class="flex items-center gap-2 text-primary-900 font-heading font-bold text-base border-b border-slate-100 pb-3">
                                <i data-lucide="user-plus" class="w-5 h-5 text-emerald-600"></i>
                                <span>Edit Informasi PPDB Sekolah</span>
                            </div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 mb-1">Tahun Ajaran PPDB</label>
                                    <input type="text" id="inputPpdbYear" placeholder="TA 2026/2027" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                                </div>
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 mb-1">Status Pendaftaran</label>
                                    <select id="inputPpdbStatus" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs bg-white">
                                        <option value="Pendaftaran Dibuka">Pendaftaran Dibuka</option>
                                        <option value="Segera Dibuka">Segera Dibuka</option>
                                        <option value="Pendaftaran Ditutup">Pendaftaran Ditutup</option>
                                    </select>
                                </div>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Judul Utama PPDB</label>
                                <input type="text" id="inputPpdbTitle" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Deskripsi Informasi PPDB</label>
                                <textarea id="inputPpdbDescription" rows="3" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs"></textarea>
                            </div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 mb-1">Jadwal Pendaftaran</label>
                                    <input type="text" id="inputPpdbSchedule" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                                </div>
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 mb-1">Kuota & Jalur Penerimaan</label>
                                    <input type="text" id="inputPpdbQuota" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                                </div>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Nomor WhatsApp Panitia PPDB (Format 628...)</label>
                                <input type="text" id="inputPpdbWhatsapp" placeholder="6285200003333" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Daftar Persyaratan PPDB (1 syarat per baris)</label>
                                <textarea id="inputPpdbRequirements" rows="4" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs"></textarea>
                            </div>
                        </div>

                        <!-- Kolom Kanan: Pengaturan Alamat & Layanan Informasi -->
                        <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm flex flex-col justify-between space-y-4">
                            <div class="space-y-4">
                                <div class="flex items-center gap-2 text-primary-900 font-heading font-bold text-base border-b border-slate-100 pb-3">
                                    <i data-lucide="map-pin" class="w-5 h-5 text-accent-600"></i>
                                    <span>Edit Alamat & Layanan Informasi Sekolah</span>
                                </div>
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 mb-1">Alamat Lengkap Sekolah</label>
                                    <textarea id="inputServiceAddress" rows="3" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs"></textarea>
                                </div>
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 mb-1">Jam Operasional Layanan Informasi & TU</label>
                                    <input type="text" id="inputServiceHours" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                                </div>
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                    <div>
                                        <label class="block text-xs font-bold text-slate-700 mb-1">Nomor Telepon / WA Layanan</label>
                                        <input type="text" id="inputServicePhone" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                                    </div>
                                    <div>
                                        <label class="block text-xs font-bold text-slate-700 mb-1">Email Resmi Sekolah</label>
                                        <input type="email" id="inputServiceEmail" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                                    </div>
                                </div>
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 mb-1">Tautan Google Maps Lokasi Sekolah</label>
                                    <input type="url" id="inputServiceMaps" placeholder="https://maps.google.com/..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                                </div>
                            </div>

                            <div class="flex justify-end pt-4 border-t border-slate-100">
                                <button type="submit" class="inline-flex items-center gap-2 bg-primary-800 hover:bg-primary-900 text-white font-bold text-xs px-5 py-3 rounded-xl shadow transition cursor-pointer">
                                    <i data-lucide="save" class="w-4 h-4 text-accent-400"></i>
                                    <span>Simpan PPDB & Alamat Layanan</span>
                                </button>
                            </div>
                        </div>
                    </form>
                </div>

                <!-- TAB 3: BERITA & PENGUMUMAN -->
                <div id="adminTab-berita" class="admin-tab-content hidden space-y-6">
                    <form onsubmit="addNewsItem(event)" class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm space-y-4">
                        <h3 class="font-heading font-bold text-base text-primary-900 border-b border-slate-100 pb-3">Tambah Berita / Pengumuman Baru</h3>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                            <div class="sm:col-span-2">
                                <label class="block text-xs font-bold text-slate-700 mb-1">Judul Berita</label>
                                <input type="text" id="newNewsTitle" required placeholder="Contoh: Kegiatan Pesantren Kilat Ramadhan SDN 33 Solie" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Kategori</label>
                                <select id="newNewsCategory" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs bg-white">
                                    <option value="Kegiatan">Kegiatan</option>
                                    <option value="Prestasi">Prestasi</option>
                                    <option value="Pengumuman">Pengumuman</option>
                                </select>
                            </div>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Tanggal Publikasi</label>
                                <input type="text" id="newNewsDate" required placeholder="Contoh: 15 Mei 2026" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Unggah Foto Berita (.JPG/.JPEG)</label>
                                <input type="file" id="newNewsFileInput" accept=".jpg,.jpeg,image/jpeg" onchange="handleJpgUpload(event, 'newsDraft', 'newsImagePreview')" class="w-full px-3 py-1.5 rounded-xl border border-slate-300 text-xs bg-slate-50 file:mr-3 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-bold file:bg-primary-50 file:text-primary-800 cursor-pointer">
                            </div>
                        </div>
                        <div class="flex items-center gap-3 bg-slate-50 p-3 rounded-xl border border-slate-200/70">
                            <img id="newsImagePreview" src="https://placehold.co/320x180/1e3a8a/ffffff?text=Preview+Berita" onerror="this.onerror=null;this.src='https://placehold.co/320x180/1e3a8a/ffffff?text=Preview+Berita';" alt="Preview Berita" class="w-24 h-14 rounded-lg object-cover border border-slate-300 shrink-0 bg-white">
                            <span class="text-xs text-slate-500">Pratinjau foto berita (.JPG/.JPEG) yang dipilih (otomatis menampilkan gambar default jika tidak mengunggah foto).</span>
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Isi Lengkap Berita</label>
                            <textarea id="newNewsContent" rows="3" required placeholder="Tuliskan detail berita atau pengumuman di sini..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs"></textarea>
                        </div>
                        <div class="flex justify-end">
                            <button type="submit" class="inline-flex items-center gap-2 bg-primary-800 hover:bg-primary-900 text-white font-bold text-xs px-5 py-2.5 rounded-xl shadow transition cursor-pointer">
                                <i data-lucide="plus-circle" class="w-4 h-4 text-accent-400"></i>
                                <span>Terbitkan Berita</span>
                            </button>
                        </div>
                    </form>

                    <!-- Daftar Berita Admin -->
                    <div id="adminNewsList" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
                        <!-- Dirender via JS -->
                    </div>
                </div>

                <!-- TAB 4: GURU & STAF -->
                <div id="adminTab-guru" class="admin-tab-content hidden space-y-6">
                    <form onsubmit="addTeacherItem(event)" class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm space-y-4">
                        <h3 class="font-heading font-bold text-base text-primary-900 border-b border-slate-100 pb-3">Tambah Data Guru / Tenaga Kependidikan</h3>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Nama Lengkap & Gelar</label>
                                <input type="text" id="newTeacherName" required placeholder="Contoh: Ahmad Fauzi, S.Pd." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Jabatan / Wali Kelas</label>
                                <input type="text" id="newTeacherRole" required placeholder="Contoh: Wali Kelas IV" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">NIP / NUPTK</label>
                                <input type="text" id="newTeacherNip" placeholder="NIP / NUPTK" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                            </div>
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Unggah Foto Guru / Staf (.JPG/.JPEG)</label>
                            <input type="file" id="newTeacherFileInput" accept=".jpg,.jpeg,image/jpeg" onchange="handleJpgUpload(event, 'teacherDraft', 'teacherPhotoPreview')" class="w-full px-3 py-1.5 rounded-xl border border-slate-300 text-xs bg-slate-50 file:mr-3 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-bold file:bg-primary-50 file:text-primary-800 cursor-pointer">
                        </div>
                        <div class="flex items-center gap-4 bg-slate-50 p-3.5 rounded-2xl border border-slate-200/80">
                            <img id="teacherPhotoPreview" src="https://placehold.co/150x150/1e40af/ffffff?text=Foto+Guru" onerror="this.onerror=null;this.src='https://placehold.co/150x150/1e40af/ffffff?text=Foto+Guru';" alt="Preview Foto Guru" class="w-16 h-16 rounded-xl object-cover border border-slate-300 shrink-0 bg-white">
                            <div class="text-xs text-slate-600">
                                <p class="font-bold text-slate-800">Pratinjau Foto Guru / Staf</p>
                                <p>Pilih file foto formal berformat <strong>.jpg</strong> atau <strong>.jpeg</strong>. Jika dikosongkan akan menggunakan foto standar sekolah.</p>
                            </div>
                        </div>
                        <div class="flex justify-end">
                            <button type="submit" class="inline-flex items-center gap-2 bg-primary-800 hover:bg-primary-900 text-white font-bold text-xs px-5 py-2.5 rounded-xl shadow transition cursor-pointer">
                                <i data-lucide="user-plus" class="w-4 h-4 text-accent-400"></i>
                                <span>Simpan Data Guru</span>
                            </button>
                        </div>
                    </form>

                    <div id="adminTeachersGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                        <!-- Dirender via JS -->
                    </div>
                </div>

                <!-- TAB 5: GALERI KEGIATAN -->
                <div id="adminTab-galeri" class="admin-tab-content hidden space-y-6">
                    <form onsubmit="addGalleryItem(event)" class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm space-y-4">
                        <h3 class="font-heading font-bold text-base text-primary-900 border-b border-slate-100 pb-3">Unggah Foto Dokumentasi Kegiatan Baru</h3>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Judul Dokumentasi</label>
                                <input type="text" id="newGalleryTitle" required placeholder="Contoh: Upacara Bendera Hari Senin" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Pilih File Foto (.JPG/.JPEG)</label>
                                <input type="file" id="newGalleryFileInput" accept=".jpg,.jpeg,image/jpeg" required onchange="handleJpgUpload(event, 'galleryDraft', 'galleryPhotoPreview')" class="w-full px-3 py-1.5 rounded-xl border border-slate-300 text-xs bg-slate-50 file:mr-3 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-bold file:bg-primary-50 file:text-primary-800 cursor-pointer">
                            </div>
                        </div>
                        <div class="flex items-center gap-4 bg-slate-50 p-3.5 rounded-2xl border border-slate-200/80">
                            <img id="galleryPhotoPreview" src="https://placehold.co/320x200/1e3a8a/ffffff?text=Preview+Galeri" onerror="this.onerror=null;this.src='https://placehold.co/320x200/1e3a8a/ffffff?text=Preview+Galeri';" alt="Preview Foto Galeri" class="w-28 h-16 rounded-xl object-cover border border-slate-300 shrink-0 bg-white">
                            <div class="text-xs text-slate-600">
                                <p class="font-bold text-slate-800">Pratinjau Foto Galeri</p>
                                <p>Pilih file gambar dokumentasi berformat <strong>.jpg</strong> atau <strong>.jpeg</strong> dari perangkat Anda.</p>
                            </div>
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Keterangan Singkat</label>
                            <input type="text" id="newGalleryCaption" required placeholder="Keterangan singkat kegiatan..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                        </div>
                        <div class="flex justify-end">
                            <button type="submit" class="inline-flex items-center gap-2 bg-primary-800 hover:bg-primary-900 text-white font-bold text-xs px-5 py-2.5 rounded-xl shadow transition cursor-pointer">
                                <i data-lucide="image-plus" class="w-4 h-4 text-accent-400"></i>
                                <span>Tambahkan ke Galeri</span>
                            </button>
                        </div>
                    </form>

                    <div id="adminGalleryGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
                        <!-- Daftar galeri admin dirender via JavaScript -->
                    </div>
                </div>

                <!-- TAB 6: PENGATURAN CLOUD EKSTERNAL & CADANGAN DATA -->
                <div id="adminTab-cloud" class="admin-tab-content hidden space-y-6">
                    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                        <!-- Kolom Kiri: Koneksi Cloud Mandiri -->
                        <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm space-y-4">
                            <div class="flex items-center gap-2 text-primary-800 font-heading font-bold text-base border-b border-slate-100 pb-3">
                                <i data-lucide="cloud" class="w-5 h-5 text-primary-700"></i>
                                <span>Koneksi Cloud Server (Saat Online di Hosting Luar)</span>
                            </div>
                            <p class="text-xs text-slate-600 leading-relaxed">
                                Jika file <strong>index.html</strong> ini ditayangkan di <strong>Tiiny.host, GitHub Pages, Netlify, atau Google Sites</strong>, tempelkan konfigurasi JSON proyek database cloud gratis sekolah di bawah ini agar setiap perubahan Admin tersimpan permanen secara online untuk semua pengunjung.
                            </p>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Konfigurasi JSON Cloud Sekolah</label>
                                <textarea id="customCloudConfigInput" rows="6" placeholder='{"apiKey": "AIzaSy...", "authDomain": "sdn33solie.firebaseapp.com", "projectId": "sdn33solie", "storageBucket": "sdn33solie.appspot.com", "messagingSenderId": "123456", "appId": "1:123456:web:abc"}' class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs font-mono bg-slate-50"></textarea>
                            </div>
                            <div class="flex flex-wrap items-center gap-2.5">
                                <button type="button" onclick="applyCustomCloudConfig()" class="inline-flex items-center gap-2 bg-primary-800 hover:bg-primary-900 text-white font-bold text-xs px-4 py-2.5 rounded-xl shadow transition cursor-pointer">
                                    <i data-lucide="plug-zap" class="w-4 h-4 text-accent-400"></i>
                                    <span>Hubungkan & Sinkronkan Cloud</span>
                                </button>
                                <button type="button" onclick="downloadConfiguredHtml()" class="inline-flex items-center gap-2 bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs px-4 py-2.5 rounded-xl shadow transition cursor-pointer">
                                    <i data-lucide="download" class="w-4 h-4"></i>
                                    <span>Unduh index.html Siap Online</span>
                                </button>
                            </div>
                        </div>

                        <!-- Kolom Kanan: Cadangan & Pemulihan Data Sekolah (.JSON) -->
                        <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm space-y-4">
                            <div class="flex items-center gap-2 text-primary-800 font-heading font-bold text-base border-b border-slate-100 pb-3">
                                <i data-lucide="database-backup" class="w-5 h-5 text-accent-600"></i>
                                <span>Cadangan & Pemulihan Data Sekolah (.JSON)</span>
                            </div>
                            <p class="text-xs text-slate-600 leading-relaxed">
                                Anda dapat mengunduh seluruh isi data sekolah (Profil, PPDB, Berita, Guru, dan Galeri) menjadi satu file cadangan <strong>.json</strong> untuk disimpan di Google Drive sekolah atau dipulihkan kapan saja.
                            </p>
                            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3">
                                <p class="text-xs font-bold text-slate-800">1. Unduh Cadangan Data Terbaru</p>
                                <button type="button" onclick="exportSchoolDataJson()" class="inline-flex items-center gap-2 bg-slate-800 hover:bg-slate-900 text-white font-bold text-xs px-4 py-2.5 rounded-xl transition cursor-pointer">
                                    <i data-lucide="file-down" class="w-4 h-4 text-accent-400"></i>
                                    <span>Unduh File Data (data-sdn33solie.json)</span>
                                </button>
                            </div>
                            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3">
                                <p class="text-xs font-bold text-slate-800">2. Pulihkan Data dari File Cadangan (.JSON)</p>
                                <input type="file" accept=".json,application/json" onchange="importSchoolDataJson(event)" class="w-full px-3 py-1.5 rounded-xl border border-slate-300 text-xs bg-white file:mr-3 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-bold file:bg-primary-50 file:text-primary-800 cursor-pointer">
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </div>

    <!-- ==================== TOAST NOTIFICATION ==================== -->
    <div id="toastNotification" class="fixed bottom-5 right-5 z-[60] hidden max-w-sm bg-slate-900 text-white px-4 py-3 rounded-2xl shadow-xl border border-slate-700 flex items-center gap-3 text-xs font-medium">
        <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-400 shrink-0"></i>
        <span id="toastMessageText">Perubahan berhasil disimpan.</span>
    </div>

    <!-- ==================== SCRIPT UTAMA & CLOUD STORAGE ==================== -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Konfigurasi Cloud Storage (Mendukung konfigurasi bawaan lingkungan maupun konfigurasi mandiri sekolah)
        const EMBEDDED_SCHOOL_CLOUD_CONFIG = null;
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'sdn33solie-portal';
        let activeFirebaseConfig = typeof __firebase_config !== 'undefined'
            ? JSON.parse(__firebase_config)
            : EMBEDDED_SCHOOL_CLOUD_CONFIG;

        let firebaseAppInstance = null;
        let db = null;
        let auth = null;
        let currentUser = null;
        let portalDocRef = null;
        let unsubscribeSnapshot = null;

        // Kredensial Admin Resmi
        const ADMIN_USER = 'sdn33solie';
        const ADMIN_PASS = 'admin33';
        let isAdminLoggedIn = false;

        // Penampung sementara hasil kompresi file JPG yang baru diunggah
        const uploadedDraftImages = {
            heroBanner: '',
            kepsekPhoto: '',
            newsDraft: '',
            teacherDraft: '',
            galleryDraft: ''
        };

        // Data Bawaan Awal Sekolah
        const DEFAULT_DATA = {
            settings: {
                schoolName: 'SDN 33 SOLIE',
                schoolTagline: 'Cerdas, Berkarakter & Berakhlak Mulia',
                tickerText: 'Selamat datang di Portal Resmi SDN 33 Solie — Penerimaan Peserta Didik Baru (PPDB) Tahun Ajaran 2026/2027 telah dibuka!',
                heroTitle: 'Mewujudkan Generasi Unggul, Cerdas, dan Berakhlak Mulia',
                heroSubtitle: 'Selamat datang di website resmi SD Negeri 33 Solie. Wadah informasi pendidikan, kegiatan siswa, prestasi akademik, serta layanan PPDB bagi orang tua dan masyarakat.',
                heroBannerImage: 'https://placehold.co/800x500/1e3a8a/ffffff?text=Gedung+SDN+33+Solie',
                statStudents: '148',
                statTeachers: '14',
                statClasses: '6',
                statAchievements: '24+',
                kepsekName: 'Hj. Rosmiati, S.Pd., M.Pd.',
                kepsekNip: 'NIP. 19720814 199603 2 004',
                kepsekPhoto: 'https://placehold.co/150x150/1e40af/ffffff?text=Kepala+Sekolah',
                kepsekMessage: '"Assalamu\'alaikum Warahmatullahi Wabarakatuh. Puji syukur kita panjatkan ke hadirat Allah SWT. Website resmi SDN 33 Solie hadir sebagai sarana informasi dan komunikasi transparan antara sekolah, orang tua peserta didik, dan masyarakat luas."',
                schoolVision: '"Terwujudnya Peserta Didik yang Beriman, Bertakwa, Cerdas, Terampil, Mandiri, dan Berwawasan Lingkungan."',
                schoolMission: [
                    'Menanamkan nilai keimanan dan akhlak mulia dalam keseharian siswa.',
                    'Melaksanakan pembelajaran aktif, inovatif, dan menyenangkan.',
                    'Mengembangkan bakat, minat, serta literasi numerasi peserta didik.'
                ],
                ppdbYear: 'TA 2026/2027',
                ppdbStatus: 'Pendaftaran Dibuka',
                ppdbTitle: 'Penerimaan Peserta Didik Baru (PPDB)',
                ppdbDescription: 'SDN 33 Solie membuka pendaftaran calon peserta didik baru kelas 1 dengan lingkungan belajar ramah anak, bebas pungutan liar, dan pendampingan penuh oleh wali kelas.',
                ppdbSchedule: '1 Juni – 10 Juli 2026',
                ppdbQuota: '28 Siswa (Zonasi & Afirmasi)',
                ppdbWhatsapp: '6285200003333',
                ppdbRequirements: [
                    'Fotokopi Akta Kelahiran (Usia minimal 6 tahun pada 1 Juli).',
                    'Fotokopi Kartu Keluarga (KK) & KTP Orang Tua/Wali.',
                    'Pas foto berwarna ukuran 3x4 sebanyak 2 lembar.'
                ],
                serviceAddress: 'Dusun Solie, Desa Pising, Kec. Donri-Donri, Kab. Soppeng, Sulawesi Selatan 90853',
                serviceHours: 'Senin – Sabtu, Pukul 07.30 – 13.30 WITA',
                servicePhone: '0852-0000-3333',
                serviceEmail: 'info@sdn33solie.sch.id',
                serviceMaps: 'https://maps.google.com/?q=SDN+33+Solie+Soppeng'
            },
            news: [
                {
                    id: 'news-1',
                    title: 'Pelaksanaan Asesmen Sumatif Akhir Semester Genap Berjalan Lancar',
                    category: 'Kegiatan',
                    date: '18 Mei 2026',
                    image: 'https://placehold.co/640x360/1e3a8a/ffffff?text=Asesmen+Siswa',
                    content: 'Seluruh peserta didik kelas I hingga kelas VI SDN 33 Solie mengikuti kegiatan Asesmen Sumatif Akhir Semester Genap dengan tertib, jujur, dan penuh semangat di bawah pengawasan bapak dan ibu guru.'
                },
                {
                    id: 'news-2',
                    title: 'Siswa SDN 33 Solie Raih Juara Lomba Cerdas Cermat Tingkat Kecamatan',
                    category: 'Prestasi',
                    date: '04 Mei 2026',
                    image: 'https://placehold.co/640x360/d97706/ffffff?text=Prestasi+Siswa',
                    content: 'Tim Cerdas Cermat SDN 33 Solie berhasil meraih Juara 1 pada ajang lomba akademik tingkat Kecamatan Donri-Donri. Prestasi ini menjadi motivasi bagi seluruh siswa untuk terus giat belajar.'
                },
                {
                    id: 'news-3',
                    title: 'Jadwal Pengambilan Formulir PPDB Tahun Ajaran 2026/2027',
                    category: 'Pengumuman',
                    date: '01 Mei 2026',
                    image: 'https://placehold.co/640x360/047857/ffffff?text=Info+PPDB',
                    content: 'Panitia PPDB SDN 33 Solie menginformasikan kepada seluruh orang tua calon peserta didik baru bahwa formulir pendaftaran dapat diambil langsung di ruang layanan informasi sekolah setiap hari kerja.'
                }
            ],
            teachers: [
                {
                    id: 't-1',
                    name: 'Hj. Rosmiati, S.Pd., M.Pd.',
                    role: 'Kepala Sekolah',
                    nip: 'NIP. 19720814 199603 2 004',
                    photo: 'https://placehold.co/200x200/1e3a8a/ffffff?text=Kepsek'
                },
                {
                    id: 't-2',
                    name: 'Sudirman, S.Pd.',
                    role: 'Wali Kelas VI',
                    nip: 'NIP. 19810512 200902 1 003',
                    photo: 'https://placehold.co/200x200/1d4ed8/ffffff?text=Guru+Kelas+6'
                },
                {
                    id: 't-3',
                    name: 'Nurhayati, S.Pd.I.',
                    role: 'Guru Pendidikan Agama Islam',
                    nip: 'NIP. 19860921 201407 2 001',
                    photo: 'https://placehold.co/200x200/047857/ffffff?text=Guru+PAI'
                },
                {
                    id: 't-4',
                    name: 'Rahmat Hidayat, S.Pd.',
                    role: 'Guru PJOK & Pembina Pramuka',
                    nip: 'NUPTK. 4538764665130012',
                    photo: 'https://placehold.co/200x200/d97706/ffffff?text=Guru+PJOK'
                }
            ],
            gallery: [
                {
                    id: 'g-1',
                    title: 'Upacara Bendera Hari Senin',
                    caption: 'Pembinaan kedisiplinan dan nasionalisme peserta didik setiap hari Senin.',
                    image: 'https://placehold.co/640x400/1e3a8a/ffffff?text=Upacara+Bendera'
                },
                {
                    id: 'g-2',
                    title: 'Kegiatan Literasi Pagi',
                    caption: 'Membaca buku cerita bersama sebelum memulai pembelajaran di kelas.',
                    image: 'https://placehold.co/640x400/047857/ffffff?text=Literasi+Pagi'
                },
                {
                    id: 'g-3',
                    title: 'Latihan Pramuka Siaga & Penggalang',
                    caption: 'Ekstrakurikuler kepramukaan melatih kemandirian dan kerja sama tim.',
                    image: 'https://placehold.co/640x400/d97706/ffffff?text=Pramuka+SDN+33'
                }
            ]
        };

        let appData = JSON.parse(JSON.stringify(DEFAULT_DATA));

        // ==================== STATUS SINKRONISASI CLOUD ====================
        function updateSyncStatus(label, isOnline) {
            const textEl = document.getElementById('cloudSyncText');
            const dotEl = document.getElementById('cloudSyncDot');
            if (textEl) textEl.textContent = label;
            if (dotEl) {
                dotEl.className = isOnline
                    ? 'w-2 h-2 rounded-full bg-emerald-400'
                    : 'w-2 h-2 rounded-full bg-amber-400 animate-pulse';
            }
        }

        // ==================== INISIALISASI CLOUD STORAGE ====================
        async function initCloudStorage(customConfig = null) {
            try {
                const configToUse = customConfig || activeFirebaseConfig;
                if (!configToUse || !configToUse.apiKey || !configToUse.projectId) {
                    updateSyncStatus('Mode Lokal Sesi', false);
                    renderPublicPage();
                    return;
                }

                activeFirebaseConfig = configToUse;
                updateSyncStatus('Menghubungkan Cloud...', false);

                if (unsubscribeSnapshot) {
                    unsubscribeSnapshot();
                    unsubscribeSnapshot = null;
                }

                const appName = 'sdn33solie-' + configToUse.projectId;
                firebaseAppInstance = initializeApp(configToUse, appName);
                auth = getAuth(firebaseAppInstance);
                db = getFirestore(firebaseAppInstance);

                if (!customConfig && typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    const cred = await signInWithCustomToken(auth, __initial_auth_token);
                    currentUser = cred.user;
                } else {
                    const cred = await signInAnonymously(auth);
                    currentUser = cred.user;
                }

                if (!currentUser) return;

                portalDocRef = doc(db, 'artifacts', appId, 'public', 'data', 'school_portal', 'main_content');

                unsubscribeSnapshot = onSnapshot(
                    portalDocRef,
                    async (snapshot) => {
                        if (snapshot.exists()) {
                            const remoteData = snapshot.data();
                            appData = {
                                settings: { ...DEFAULT_DATA.settings, ...(remoteData.settings || {}) },
                                news: Array.isArray(remoteData.news) ? remoteData.news : DEFAULT_DATA.news,
                                teachers: Array.isArray(remoteData.teachers) ? remoteData.teachers : DEFAULT_DATA.teachers,
                                gallery: Array.isArray(remoteData.gallery) ? remoteData.gallery : DEFAULT_DATA.gallery
                            };
                        } else {
                            await setDoc(portalDocRef, appData);
                        }
                        updateSyncStatus('Tersinkron Online', true);
                        renderPublicPage();
                        if (isAdminLoggedIn) {
                            renderAdminTables();
                        }
                    },
                    (error) => {
                        console.error('Kesalahan sinkronisasi cloud:', error);
                        updateSyncStatus('Gagal Sinkron', false);
                    }
                );
            } catch (err) {
                console.error('Gagal menghubungkan penyimpanan cloud:', err);
                updateSyncStatus('Mode Sesi Aktif', false);
                renderPublicPage();
            }
        }

        // ==================== SIMPAN KE CLOUD & RENDER ====================
        async function persistAndRender() {
            renderPublicPage();
            if (isAdminLoggedIn) {
                renderAdminTables();
            }
            if (portalDocRef && currentUser) {
                try {
                    updateSyncStatus('Menyimpan ke Cloud...', false);
                    await setDoc(portalDocRef, appData);
                    updateSyncStatus('Tersinkron Online', true);
                } catch (err) {
                    console.error('Gagal menyimpan ke cloud:', err);
                    updateSyncStatus('Gagal Simpan Cloud', false);
                    showToast('Peringatan: Data gagal dikirim ke cloud (ukuran foto mungkin terlalu besar).');
                }
            }
        }

        // ==================== KOMPRESI & UNGGAH FILE JPG ====================
        function handleJpgUpload(event, draftKey, previewImgId) {
            const file = event.target.files && event.target.files[0];
            if (!file) return;

            if (!file.type.includes('jpeg') && !file.name.toLowerCase().endsWith('.jpg') && !file.name.toLowerCase().endsWith('.jpeg')) {
                showToast('Harap pilih file gambar berformat .JPG atau .JPEG!');
                event.target.value = '';
                return;
            }

            const reader = new FileReader();
            reader.onload = function(e) {
                const img = new Image();
                img.onload = function() {
                    const canvas = document.createElement('canvas');
                    const maxDim = (draftKey === 'kepsekPhoto' || draftKey === 'teacherDraft') ? 400 : 800;
                    let width = img.width;
                    let height = img.height;

                    if (width > maxDim || height > maxDim) {
                        if (width > height) {
                            height = Math.round((height * maxDim) / width);
                            width = maxDim;
                        } else {
                            width = Math.round((width * maxDim) / height);
                            height = maxDim;
                        }
                    }

                    canvas.width = width;
                    canvas.height = height;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, width, height);

                    // Kompresi JPEG agar ringan untuk penyimpanan cloud
                    const compressedDataUrl = canvas.toDataURL('image/jpeg', 0.72);
                    uploadedDraftImages[draftKey] = compressedDataUrl;

                    const previewEl = document.getElementById(previewImgId);
                    if (previewEl) {
                        previewEl.src = compressedDataUrl;
                    }
                    showToast('Foto JPG berhasil diproses & siap disimpan.');
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        // ==================== NAVIGASI TAB HEADER PUBLIK ====================
        function navigatePublicTab(tabName) {
            document.querySelectorAll('.public-section').forEach(sec => {
                sec.classList.add('hidden');
            });
            const activeSec = document.getElementById(`publicSection-${tabName}`);
            if (activeSec) {
                activeSec.classList.remove('hidden');
            }

            document.querySelectorAll('.public-nav-btn').forEach(btn => {
                const isTarget = btn.getAttribute('data-nav') === tabName;
                if (isTarget) {
                    btn.className = btn.className
                        .replace('text-slate-600 hover:text-primary-800 hover:bg-primary-50', '')
                        .replace('text-slate-700 hover:bg-primary-50', '');
                    btn.classList.add('bg-primary-800', 'text-white', 'font-bold', 'shadow-sm');
                } else {
                    btn.classList.remove('bg-primary-800', 'text-white', 'font-bold', 'shadow-sm');
                    btn.classList.add('text-slate-600', 'hover:text-primary-800', 'hover:bg-primary-50', 'font-semibold');
                }
            });

            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function toggleMobileMenu() {
            const drawer = document.getElementById('mobileMenuDrawer');
            drawer.classList.toggle('hidden');
        }

        // ==================== RENDER HALAMAN PUBLIK ====================
        function renderPublicPage() {
            const s = appData.settings;

            // Header, Topbar, Ticker & Footer
            document.getElementById('topAddressText').textContent = s.serviceAddress;
            document.getElementById('topEmailText').textContent = s.serviceEmail;
            document.getElementById('headerSchoolName').textContent = s.schoolName;
            document.getElementById('headerSchoolTagline').textContent = s.schoolTagline;
            document.getElementById('footerSchoolName').textContent = s.schoolName;
            document.getElementById('runningTickerText').textContent = s.tickerText;

            // Hero & Statistik
            document.getElementById('heroTitleText').textContent = s.heroTitle;
            document.getElementById('heroSubtitleText').textContent = s.heroSubtitle;
            document.getElementById('heroBannerImage').src = s.heroBannerImage || DEFAULT_DATA.settings.heroBannerImage;
            document.getElementById('statStudents').textContent = s.statStudents;
            document.getElementById('statTeachers').textContent = s.statTeachers;
            document.getElementById('statClasses').textContent = s.statClasses;
            document.getElementById('statAchievements').textContent = s.statAchievements;

            // Profil & Sambutan Kepala Sekolah
            document.getElementById('kepsekNameText').textContent = s.kepsekName;
            document.getElementById('kepsekNipText').textContent = s.kepsekNip;
            document.getElementById('kepsekAvatarImg').src = s.kepsekPhoto || DEFAULT_DATA.settings.kepsekPhoto;
            document.getElementById('kepsekMessageText').textContent = s.kepsekMessage;
            document.getElementById('schoolVisionText').textContent = s.schoolVision;

            const missionList = document.getElementById('schoolMissionList');
            missionList.innerHTML = (s.schoolMission || []).map(m => `<li>${escapeHtml(m)}</li>`).join('');

            // PPDB & Alamat Layanan Informasi
            document.getElementById('ppdbYearText').textContent = s.ppdbYear;
            document.getElementById('ppdbStatusBadge').innerHTML = `<span class="w-2 h-2 rounded-full bg-emerald-500"></span> ${escapeHtml(s.ppdbStatus)}`;
            document.getElementById('ppdbTitleText').textContent = s.ppdbTitle;
            document.getElementById('ppdbDescriptionText').textContent = s.ppdbDescription;
            document.getElementById('ppdbScheduleText').textContent = s.ppdbSchedule;
            document.getElementById('ppdbQuotaText').textContent = s.ppdbQuota;

            const reqList = document.getElementById('ppdbRequirementsList');
            reqList.innerHTML = (s.ppdbRequirements || []).map(r => `<li>${escapeHtml(r)}</li>`).join('');

            const cleanWa = (s.ppdbWhatsapp || '6285200003333').replace(/[^0-9]/g, '');
            document.getElementById('ppdbWhatsappLink').href = `https://wa.me/${cleanWa}?text=${encodeURIComponent('Halo Panitia PPDB SDN 33 Solie, saya ingin bertanya informasi pendaftaran siswa baru.')}`;

            document.getElementById('serviceAddressText').textContent = s.serviceAddress;
            document.getElementById('serviceHoursText').textContent = s.serviceHours;
            document.getElementById('servicePhoneText').textContent = s.servicePhone;
            document.getElementById('serviceEmailText').textContent = s.serviceEmail;
            document.getElementById('serviceMapsLink').href = s.serviceMaps || 'https://maps.google.com/?q=SDN+33+Solie';

            // Render Berita Publik
            document.getElementById('newsCountBadge').textContent = `${appData.news.length} Artikel`;
            const newsGrid = document.getElementById('publicNewsGrid');
            newsGrid.innerHTML = appData.news.map(item => `
                <article class="bg-white rounded-3xl border border-slate-200/80 shadow-sm overflow-hidden flex flex-col justify-between hover:shadow-md transition">
                    <div>
                        <div class="h-44 bg-slate-100 relative overflow-hidden">
                            <img src="${item.image}" onerror="this.onerror=null;this.src='https://placehold.co/640x360/1e3a8a/ffffff?text=Berita+SDN+33+Solie';" alt="${escapeHtml(item.title)}" class="w-full h-full object-cover">
                            <span class="absolute top-3 left-3 px-2.5 py-1 rounded-lg bg-primary-900/85 text-white text-[10px] font-bold uppercase tracking-wider">
                                ${escapeHtml(item.category)}
                            </span>
                        </div>
                        <div class="p-5 space-y-2">
                            <p class="text-[11px] font-medium text-slate-400">${escapeHtml(item.date)}</p>
                            <h3 class="font-heading font-bold text-base text-slate-900 line-clamp-2">${escapeHtml(item.title)}</h3>
                            <p class="text-xs text-slate-600 line-clamp-3 leading-relaxed">${escapeHtml(item.content)}</p>
                        </div>
                    </div>
                    <div class="px-5 pb-5 pt-2">
                        <button onclick="openNewsModal('${item.id}')" class="inline-flex items-center gap-1.5 text-xs font-bold text-primary-700 hover:text-primary-900 cursor-pointer">
                            <span>Baca Selengkapnya</span>
                            <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
                        </button>
                    </div>
                </article>
            `).join('');

            // Render Guru Publik
            document.getElementById('teacherCountBadge').textContent = `${appData.teachers.length} Pendidik`;
            const teacherGrid = document.getElementById('publicTeachersGrid');
            teacherGrid.innerHTML = appData.teachers.map(t => `
                <div class="bg-white rounded-3xl border border-slate-200/80 shadow-sm p-5 text-center space-y-3 hover:border-primary-300 transition">
                    <img src="${t.photo}" onerror="this.onerror=null;this.src='https://placehold.co/200x200/1e3a8a/ffffff?text=Guru';" alt="${escapeHtml(t.name)}" class="w-24 h-24 rounded-2xl object-cover mx-auto border-2 border-primary-100 shadow-sm">
                    <div>
                        <h3 class="font-heading font-bold text-sm text-slate-900">${escapeHtml(t.name)}</h3>
                        <p class="text-xs font-semibold text-primary-700 mt-0.5">${escapeHtml(t.role)}</p>
                        <p class="text-[11px] text-slate-400 mt-1">${escapeHtml(t.nip || '-')}</p>
                    </div>
                </div>
            `).join('');

            // Render Galeri Publik
            document.getElementById('galleryCountBadge').textContent = `${appData.gallery.length} Dokumentasi`;
            const galleryGrid = document.getElementById('publicGalleryGrid');
            galleryGrid.innerHTML = appData.gallery.map(g => `
                <div class="bg-white rounded-3xl border border-slate-200/80 shadow-sm overflow-hidden group">
                    <div class="h-52 overflow-hidden bg-slate-100">
                        <img src="${g.image}" onerror="this.onerror=null;this.src='https://placehold.co/640x400/1e3a8a/ffffff?text=Galeri+SDN+33+Solie';" alt="${escapeHtml(g.title)}" class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-4 space-y-1">
                        <h3 class="font-heading font-bold text-sm text-slate-900">${escapeHtml(g.title)}</h3>
                        <p class="text-xs text-slate-500 leading-relaxed">${escapeHtml(g.caption)}</p>
                    </div>
                </div>
            `).join('');

            if (window.lucide) {
                window.lucide.createIcons();
            }
        }

        // ==================== MODAL BERITA ====================
        function openNewsModal(newsId) {
            const item = appData.news.find(n => n.id === newsId);
            if (!item) return;
            document.getElementById('modalNewsImage').src = item.image;
            document.getElementById('modalNewsCategory').textContent = item.category;
            document.getElementById('modalNewsDate').textContent = item.date;
            document.getElementById('modalNewsTitle').textContent = item.title;
            document.getElementById('modalNewsContent').textContent = item.content;
            document.getElementById('newsDetailModal').classList.remove('hidden');
        }

        function closeNewsModal() {
            document.getElementById('newsDetailModal').classList.add('hidden');
        }

        // ==================== AUTENTIKASI & PANEL ADMIN ====================
        function openAdminGate() {
            if (isAdminLoggedIn) {
                openAdminDashboard();
            } else {
                document.getElementById('loginErrorMsg').classList.add('hidden');
                document.getElementById('adminLoginModal').classList.remove('hidden');
            }
        }

        function closeAdminLoginModal() {
            document.getElementById('adminLoginModal').classList.add('hidden');
        }

        function handleAdminLogin(event) {
            event.preventDefault();
            const user = document.getElementById('adminUsernameInput').value.trim();
            const pass = document.getElementById('adminPasswordInput').value.trim();

            if (user === ADMIN_USER && pass === ADMIN_PASS) {
                isAdminLoggedIn = true;
                closeAdminLoginModal();
                openAdminDashboard();
                showToast('Selamat datang di Dashboard Admin SDN 33 Solie!');
            } else {
                document.getElementById('loginErrorMsg').classList.remove('hidden');
            }
        }

        function openAdminDashboard() {
            populateAdminSettingsForms();
            renderAdminTables();
            document.getElementById('adminDashboardPanel').classList.remove('hidden');
            if (window.lucide) window.lucide.createIcons();
        }

        function closeAdminDashboard() {
            document.getElementById('adminDashboardPanel').classList.add('hidden');
        }

        function logoutAdmin() {
            isAdminLoggedIn = false;
            document.getElementById('adminUsernameInput').value = '';
            document.getElementById('adminPasswordInput').value = '';
            closeAdminDashboard();
            showToast('Anda telah keluar dari sesi Admin.');
        }

        function switchAdminTab(tabName) {
            document.querySelectorAll('.admin-tab-content').forEach(el => el.classList.add('hidden'));
            const target = document.getElementById(`adminTab-${tabName}`);
            if (target) target.classList.remove('hidden');

            document.querySelectorAll('.admin-tab-btn').forEach(btn => {
                btn.classList.remove('border-primary-800', 'text-primary-800', 'font-bold');
                btn.classList.add('border-transparent', 'text-slate-500', 'font-semibold');
            });
            const activeBtn = document.getElementById(`tabBtn-${tabName}`);
            if (activeBtn) {
                activeBtn.classList.add('border-primary-800', 'text-primary-800', 'font-bold');
                activeBtn.classList.remove('border-transparent', 'text-slate-500', 'font-semibold');
            }
            if (window.lucide) window.lucide.createIcons();
        }

        // ==================== ISI FORM PENGATURAN ADMIN ====================
        function populateAdminSettingsForms() {
            const s = appData.settings;
            document.getElementById('inputSchoolName').value = s.schoolName;
            document.getElementById('inputSchoolTagline').value = s.schoolTagline;
            document.getElementById('inputTickerText').value = s.tickerText;
            document.getElementById('inputHeroTitle').value = s.heroTitle;
            document.getElementById('inputHeroSubtitle').value = s.heroSubtitle;
            document.getElementById('heroBannerPreview').src = s.heroBannerImage || DEFAULT_DATA.settings.heroBannerImage;

            document.getElementById('inputStatStudents').value = s.statStudents;
            document.getElementById('inputStatTeachers').value = s.statTeachers;
            document.getElementById('inputStatClasses').value = s.statClasses;
            document.getElementById('inputStatAchievements').value = s.statAchievements;

            document.getElementById('inputKepsekName').value = s.kepsekName;
            document.getElementById('inputKepsekNip').value = s.kepsekNip;
            document.getElementById('kepsekPhotoPreview').src = s.kepsekPhoto || DEFAULT_DATA.settings.kepsekPhoto;
            document.getElementById('inputKepsekMessage').value = s.kepsekMessage;
            document.getElementById('inputSchoolVision').value = s.schoolVision;
            document.getElementById('inputSchoolMission').value = (s.schoolMission || []).join('\n');

            document.getElementById('inputPpdbYear').value = s.ppdbYear;
            document.getElementById('inputPpdbStatus').value = s.ppdbStatus;
            document.getElementById('inputPpdbTitle').value = s.ppdbTitle;
            document.getElementById('inputPpdbDescription').value = s.ppdbDescription;
            document.getElementById('inputPpdbSchedule').value = s.ppdbSchedule;
            document.getElementById('inputPpdbQuota').value = s.ppdbQuota;
            document.getElementById('inputPpdbWhatsapp').value = s.ppdbWhatsapp;
            document.getElementById('inputPpdbRequirements').value = (s.ppdbRequirements || []).join('\n');

            document.getElementById('inputServiceAddress').value = s.serviceAddress;
            document.getElementById('inputServiceHours').value = s.serviceHours;
            document.getElementById('inputServicePhone').value = s.servicePhone;
            document.getElementById('inputServiceEmail').value = s.serviceEmail;
            document.getElementById('inputServiceMaps').value = s.serviceMaps;
        }

        async function saveProfileSettings(event) {
            event.preventDefault();
            const s = appData.settings;
            s.schoolName = document.getElementById('inputSchoolName').value.trim() || s.schoolName;
            s.schoolTagline = document.getElementById('inputSchoolTagline').value.trim();
            s.tickerText = document.getElementById('inputTickerText').value.trim();
            s.heroTitle = document.getElementById('inputHeroTitle').value.trim();
            s.heroSubtitle = document.getElementById('inputHeroSubtitle').value.trim();

            if (uploadedDraftImages.heroBanner) {
                s.heroBannerImage = uploadedDraftImages.heroBanner;
                uploadedDraftImages.heroBanner = '';
            }

            s.statStudents = document.getElementById('inputStatStudents').value.trim();
            s.statTeachers = document.getElementById('inputStatTeachers').value.trim();
            s.statClasses = document.getElementById('inputStatClasses').value.trim();
            s.statAchievements = document.getElementById('inputStatAchievements').value.trim();

            s.kepsekName = document.getElementById('inputKepsekName').value.trim();
            s.kepsekNip = document.getElementById('inputKepsekNip').value.trim();
            if (uploadedDraftImages.kepsekPhoto) {
                s.kepsekPhoto = uploadedDraftImages.kepsekPhoto;
                uploadedDraftImages.kepsekPhoto = '';
            }
            s.kepsekMessage = document.getElementById('inputKepsekMessage').value.trim();
            s.schoolVision = document.getElementById('inputSchoolVision').value.trim();
            s.schoolMission = document.getElementById('inputSchoolMission').value
                .split('\n')
                .map(line => line.trim())
                .filter(Boolean);

            await persistAndRender();
            showToast('Profil sekolah, foto & statistik berhasil disimpan!');
        }

        async function savePpdbAndServiceSettings(event) {
            event.preventDefault();
            const s = appData.settings;
            s.ppdbYear = document.getElementById('inputPpdbYear').value.trim();
            s.ppdbStatus = document.getElementById('inputPpdbStatus').value;
            s.ppdbTitle = document.getElementById('inputPpdbTitle').value.trim();
            s.ppdbDescription = document.getElementById('inputPpdbDescription').value.trim();
            s.ppdbSchedule = document.getElementById('inputPpdbSchedule').value.trim();
            s.ppdbQuota = document.getElementById('inputPpdbQuota').value.trim();
            s.ppdbWhatsapp = document.getElementById('inputPpdbWhatsapp').value.trim();
            s.ppdbRequirements = document.getElementById('inputPpdbRequirements').value
                .split('\n')
                .map(line => line.trim())
                .filter(Boolean);

            s.serviceAddress = document.getElementById('inputServiceAddress').value.trim();
            s.serviceHours = document.getElementById('inputServiceHours').value.trim();
            s.servicePhone = document.getElementById('inputServicePhone').value.trim();
            s.serviceEmail = document.getElementById('inputServiceEmail').value.trim();
            s.serviceMaps = document.getElementById('inputServiceMaps').value.trim();

            await persistAndRender();
            showToast('Informasi PPDB & Alamat Layanan berhasil diperbarui!');
        }

        // ==================== CRUD BERITA, GURU & GALERI ====================
        function renderAdminTables() {
            // List Berita Admin
            document.getElementById('adminNewsList').innerHTML = appData.news.map(n => `
                <div class="bg-white rounded-2xl border border-slate-200 p-4 flex flex-col justify-between gap-3 shadow-sm">
                    <div class="flex items-start gap-3">
                        <img src="${n.image}" alt="" class="w-16 h-16 rounded-xl object-cover shrink-0 bg-slate-100">
                        <div>
                            <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-primary-50 text-primary-800">${escapeHtml(n.category)}</span>
                            <h4 class="font-bold text-xs text-slate-900 mt-1 line-clamp-2">${escapeHtml(n.title)}</h4>
                            <p class="text-[11px] text-slate-400 mt-0.5">${escapeHtml(n.date)}</p>
                        </div>
                    </div>
                    <button onclick="deleteNewsItem('${n.id}')" class="w-full py-2 rounded-xl bg-red-50 hover:bg-red-100 text-red-600 font-bold text-xs transition cursor-pointer">
                        Hapus Berita
                    </button>
                </div>
            `).join('');

            // List Guru Admin
            document.getElementById('adminTeachersGrid').innerHTML = appData.teachers.map(t => `
                <div class="bg-white rounded-2xl border border-slate-200 p-4 text-center space-y-2 shadow-sm">
                    <img src="${t.photo}" alt="" class="w-16 h-16 rounded-xl object-cover mx-auto bg-slate-100">
                    <div>
                        <h4 class="font-bold text-xs text-slate-900">${escapeHtml(t.name)}</h4>
                        <p class="text-[11px] text-primary-700 font-semibold">${escapeHtml(t.role)}</p>
                    </div>
                    <button onclick="deleteTeacherItem('${t.id}')" class="w-full py-1.5 rounded-xl bg-red-50 hover:bg-red-100 text-red-600 font-bold text-[11px] transition cursor-pointer">
                        Hapus
                    </button>
                </div>
            `).join('');

            // List Galeri Admin
            document.getElementById('adminGalleryGrid').innerHTML = appData.gallery.map(g => `
                <div class="bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm flex flex-col justify-between">
                    <div>
                        <img src="${g.image}" alt="" class="w-full h-36 object-cover bg-slate-100">
                        <div class="p-3">
                            <h4 class="font-bold text-xs text-slate-900">${escapeHtml(g.title)}</h4>
                            <p class="text-[11px] text-slate-500 mt-0.5 line-clamp-2">${escapeHtml(g.caption)}</p>
                        </div>
                    </div>
                    <div class="px-3 pb-3">
                        <button onclick="deleteGalleryItem('${g.id}')" class="w-full py-1.5 rounded-xl bg-red-50 hover:bg-red-100 text-red-600 font-bold text-[11px] transition cursor-pointer">
                            Hapus Foto
                        </button>
                    </div>
                </div>
            `).join('');
        }

        async function addNewsItem(event) {
            event.preventDefault();
            const title = document.getElementById('newNewsTitle').value.trim();
            const category = document.getElementById('newNewsCategory').value;
            const date = document.getElementById('newNewsDate').value.trim();
            const content = document.getElementById('newNewsContent').value.trim();
            const image = uploadedDraftImages.newsDraft || 'https://placehold.co/640x360/1e3a8a/ffffff?text=Berita+SDN+33+Solie';

            appData.news.unshift({
                id: 'news-' + Date.now(),
                title,
                category,
                date,
                image,
                content
            });

            uploadedDraftImages.newsDraft = '';
            event.target.reset();
            document.getElementById('newsImagePreview').src = 'https://placehold.co/320x180/1e3a8a/ffffff?text=Preview+Berita';
            await persistAndRender();
            showToast('Berita baru berhasil diterbitkan!');
        }

        async function deleteNewsItem(id) {
            appData.news = appData.news.filter(n => n.id !== id);
            await persistAndRender();
            showToast('Berita berhasil dihapus.');
        }

        async function addTeacherItem(event) {
            event.preventDefault();
            const name = document.getElementById('newTeacherName').value.trim();
            const role = document.getElementById('newTeacherRole').value.trim();
            const nip = document.getElementById('newTeacherNip').value.trim();
            const photo = uploadedDraftImages.teacherDraft || 'https://placehold.co/200x200/1e3a8a/ffffff?text=Guru+SDN+33';

            appData.teachers.push({
                id: 't-' + Date.now(),
                name,
                role,
                nip,
                photo
            });

            uploadedDraftImages.teacherDraft = '';
            event.target.reset();
            document.getElementById('teacherPhotoPreview').src = 'https://placehold.co/150x150/1e40af/ffffff?text=Foto+Guru';
            await persistAndRender();
            showToast('Data guru berhasil ditambahkan!');
        }

        async function deleteTeacherItem(id) {
            appData.teachers = appData.teachers.filter(t => t.id !== id);
            await persistAndRender();
            showToast('Data guru berhasil dihapus.');
        }

        async function addGalleryItem(event) {
            event.preventDefault();
            if (!uploadedDraftImages.galleryDraft) {
                showToast('Silakan pilih file foto .JPG atau .JPEG terlebih dahulu.');
                return;
            }
            const title = document.getElementById('newGalleryTitle').value.trim();
            const caption = document.getElementById('newGalleryCaption').value.trim();

            appData.gallery.unshift({
                id: 'g-' + Date.now(),
                title,
                caption,
                image: uploadedDraftImages.galleryDraft
            });

            uploadedDraftImages.galleryDraft = '';
            event.target.reset();
            document.getElementById('galleryPhotoPreview').src = 'https://placehold.co/320x200/1e3a8a/ffffff?text=Preview+Galeri';
            await persistAndRender();
            showToast('Foto dokumentasi berhasil ditambahkan ke galeri!');
        }

        async function deleteGalleryItem(id) {
            appData.gallery = appData.gallery.filter(g => g.id !== id);
            await persistAndRender();
            showToast('Foto galeri berhasil dihapus.');
        }

        async function resetToDefaultData() {
            appData = JSON.parse(JSON.stringify(DEFAULT_DATA));
            await persistAndRender();
            populateAdminSettingsForms();
            showToast('Seluruh data berhasil dikembalikan ke pengaturan awal.');
        }

        // ==================== PENGATURAN CLOUD MANDIRI & CADANGAN DATA ====================
        async function applyCustomCloudConfig() {
            const raw = document.getElementById('customCloudConfigInput').value.trim();
            if (!raw) {
                showToast('Tempelkan konfigurasi JSON cloud sekolah terlebih dahulu.');
                return;
            }
            try {
                const parsed = JSON.parse(raw);
                if (!parsed.apiKey || !parsed.projectId) {
                    showToast('Format JSON tidak lengkap (wajib memiliki apiKey dan projectId).');
                    return;
                }
                await initCloudStorage(parsed);
                await persistAndRender();
                showToast('Berhasil terhubung ke Cloud Server Sekolah!');
            } catch (e) {
                showToast('Format JSON tidak valid. Periksa kembali tanda kurung dan tanda kutip.');
            }
        }

        function exportSchoolDataJson() {
            const blob = new Blob([JSON.stringify(appData, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `data-sdn33solie-${new Date().toISOString().slice(0, 10)}.json`;
            a.click();
            URL.revokeObjectURL(url);
            showToast('File cadangan data sekolah (.json) berhasil diunduh.');
        }

        function importSchoolDataJson(event) {
            const file = event.target.files && event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = async function(e) {
                try {
                    const imported = JSON.parse(e.target.result);
                    if (!imported.settings) {
                        showToast('Format file cadangan tidak sesuai.');
                        return;
                    }
                    appData = {
                        settings: { ...DEFAULT_DATA.settings, ...imported.settings },
                        news: Array.isArray(imported.news) ? imported.news : appData.news,
                        teachers: Array.isArray(imported.teachers) ? imported.teachers : appData.teachers,
                        gallery: Array.isArray(imported.gallery) ? imported.gallery : appData.gallery
                    };
                    populateAdminSettingsForms();
                    await persistAndRender();
                    showToast('Data sekolah berhasil dipulihkan dari file cadangan!');
                } catch (err) {
                    showToast('Gagal membaca file JSON cadangan.');
                }
            };
            reader.readAsText(file);
        }

        function downloadConfiguredHtml() {
            let htmlSource = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
            if (activeFirebaseConfig && activeFirebaseConfig.apiKey) {
                htmlSource = htmlSource.replace(
                    'const EMBEDDED_SCHOOL_CLOUD_CONFIG = null;',
                    `const EMBEDDED_SCHOOL_CLOUD_CONFIG = ${JSON.stringify(activeFirebaseConfig)};`
                );
            }
            const blob = new Blob([htmlSource], { type: 'text/html;charset=utf-8' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'index.html';
            a.click();
            URL.revokeObjectURL(url);
            showToast('File index.html siap online berhasil diunduh!');
        }

        // ==================== UTILITAS ====================
        function escapeHtml(text) {
            if (text === null || text === undefined) return '';
            return String(text)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }

        let toastTimeout = null;
        function showToast(message) {
            const toast = document.getElementById('toastNotification');
            const textEl = document.getElementById('toastMessageText');
            textEl.textContent = message;
            toast.classList.remove('hidden');
            if (toastTimeout) clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('hidden');
            }, 3500);
        }

        // Daftarkan fungsi ke global window agar dapat dipanggil dari atribut HTML
        window.navigatePublicTab = navigatePublicTab;
        window.toggleMobileMenu = toggleMobileMenu;
        window.openNewsModal = openNewsModal;
        window.closeNewsModal = closeNewsModal;
        window.openAdminGate = openAdminGate;
        window.closeAdminLoginModal = closeAdminLoginModal;
        window.handleAdminLogin = handleAdminLogin;
        window.closeAdminDashboard = closeAdminDashboard;
        window.logoutAdmin = logoutAdmin;
        window.switchAdminTab = switchAdminTab;
        window.handleJpgUpload = handleJpgUpload;
        window.saveProfileSettings = saveProfileSettings;
        window.savePpdbAndServiceSettings = savePpdbAndServiceSettings;
        window.addNewsItem = addNewsItem;
        window.deleteNewsItem = deleteNewsItem;
        window.addTeacherItem = addTeacherItem;
        window.deleteTeacherItem = deleteTeacherItem;
        window.addGalleryItem = addGalleryItem;
        window.deleteGalleryItem = deleteGalleryItem;
        window.resetToDefaultData = resetToDefaultData;
        window.applyCustomCloudConfig = applyCustomCloudConfig;
        window.exportSchoolDataJson = exportSchoolDataJson;
        window.importSchoolDataJson = importSchoolDataJson;
        window.downloadConfiguredHtml = downloadConfiguredHtml;

        // Inisialisasi saat halaman siap
        window.addEventListener('DOMContentLoaded', () => {
            document.getElementById('currentYearSpan').textContent = new Date().getFullYear();
            navigatePublicTab('beranda');
            renderPublicPage();
            initCloudStorage();
        });
    </script>
</body>
</html>
