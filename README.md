```html
<!DOCTYPE html>
<html lang="id" class="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FAA Store — Katalog Produk & Manajemen Toko</title>
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            lightBg: '#F3F2EE',
            lightCard: '#FFFFFF',
            lightCardInner: '#EAE8E3',
            darkBg: '#0F1115',
            darkCard: '#181B20',
            darkCardInner: '#22262E',
            accentOrange: '#FF5722',
          }
        }
      }
    };
  </script>
  <style>
    /* Custom scrollbar for clean minimalist UI */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(156, 163, 175, 0.45);
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: rgba(156, 163, 175, 0.75);
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-in {
      animation: fadeIn 0.22s ease-out forwards;
    }
  </style>
</head>
<body class="bg-lightBg text-neutral-900 dark:bg-darkBg dark:text-neutral-100 font-sans antialiased transition-colors duration-300 min-h-screen flex flex-col">

  <!-- Toast Notification Container -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-[110] flex flex-col gap-2 max-w-sm w-full px-4 sm:px-0 pointer-events-none"></div>

  <!-- Top Sync & Role Status Strip -->
  <div class="bg-neutral-900 dark:bg-black text-white text-[11px] px-4 py-1.5 border-b border-white/10">
    <div class="max-w-[1440px] mx-auto flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2 min-w-0">
        <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse shrink-0"></span>
        <span class="truncate">
          <strong>FAA Store</strong> • Sinkronisasi Real-Time (<code class="text-amber-300">faa_store_sync_v1</code>) • QRIS • DANA &amp; GoPay → WA <code class="text-emerald-300">6287863849169</code>
        </span>
      </div>
      <div class="flex items-center gap-2.5 text-neutral-300 shrink-0">
        <span id="session-status-badge" class="px-2.5 py-0.5 rounded-full bg-white/10 text-white font-semibold">Etalase Publik</span>
        <button onclick="openAuthModal('owner')" class="underline hover:text-white font-semibold">Login Owner / Karyawan</button>
      </div>
    </div>
  </div>

  <!-- Main Sticky Navigation Header -->
  <header class="sticky top-0 z-40 bg-lightBg/95 dark:bg-darkBg/95 backdrop-blur-md border-b border-black/5 dark:border-white/5 transition-colors">
    <div class="max-w-[1440px] mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between gap-3">

      <!-- Left: Brand + Seller Identity ("Fathan Azka A." + "owner") -->
      <div class="flex items-center gap-3 shrink-0">
        <button onclick="switchView('catalog')" class="flex items-center gap-2.5 group text-left focus:outline-none">
          <div class="w-10 h-10 rounded-full bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 flex items-center justify-center shadow-2xs group-hover:scale-105 transition-transform">
            <i data-lucide="shopping-bag" class="w-5 h-5"></i>
          </div>
          <div>
            <div class="flex items-center gap-1.5">
              <span class="text-xl sm:text-2xl font-extrabold tracking-tight">FAA Store<span class="text-accentOrange">.</span></span>
            </div>
            <div class="flex items-center gap-1.5 text-[11px] text-neutral-600 dark:text-neutral-400">
              <span class="font-semibold text-neutral-900 dark:text-neutral-200">Fathan Azka A.</span>
              <span class="px-1.5 py-0.2 rounded-full bg-neutral-900 text-white dark:bg-white dark:text-neutral-900 font-bold text-[9px] tracking-wider uppercase">owner</span>
            </div>
          </div>
        </button>
      </div>

      <!-- Center: Category Pills (Desktop) -->
      <nav id="top-category-pills" class="hidden xl:flex items-center gap-1.5 bg-white/80 dark:bg-darkCard/80 p-1.5 rounded-full border border-black/5 dark:border-white/5 shadow-2xs">
        <!-- Injected via JS -->
      </nav>

      <!-- Right: Search, Theme Toggle, CS, Role Panel / Login, Bag -->
      <div class="flex items-center gap-1.5 sm:gap-2">
        <!-- Search Input (Desktop) -->
        <div class="relative hidden lg:block w-44 xl:w-52">
          <i data-lucide="search" class="w-4 h-4 absolute left-3.5 top-1/2 -translate-y-1/2 text-neutral-400"></i>
          <input
            type="text"
            id="search-input-desktop"
            oninput="handleSearch(this.value)"
            placeholder="Cari produk / SKU..."
            class="w-full pl-9 pr-3.5 py-2 text-xs sm:text-sm rounded-full bg-white dark:bg-darkCard border border-black/5 dark:border-white/10 focus:outline-none focus:ring-2 focus:ring-neutral-900 dark:focus:ring-white transition"
          />
        </div>

        <!-- Dark / Light Mode Toggle -->
        <button onclick="toggleTheme()" title="Ganti Mode Gelap / Terang" class="w-10 h-10 rounded-full bg-white dark:bg-darkCard border border-black/5 dark:border-white/10 flex items-center justify-center hover:scale-105 transition shadow-2xs">
          <i data-lucide="moon" class="w-4 h-4 block dark:hidden text-neutral-800"></i>
          <i data-lucide="sun" class="w-4 h-4 hidden dark:block text-amber-400"></i>
        </button>

        <!-- CS Button -->
        <button onclick="openCSModal()" title="Customer Service & Kritik (untukujicoba531@gmail.com)" class="h-10 px-3 rounded-full bg-white dark:bg-darkCard border border-black/5 dark:border-white/10 flex items-center gap-1.5 text-xs font-semibold hover:bg-neutral-100 dark:hover:bg-neutral-800 transition shadow-2xs">
          <i data-lucide="headset" class="w-4 h-4 text-accentOrange"></i>
          <span class="hidden sm:inline">CS</span>
        </button>

        <!-- Role Actions / Login Button -->
        <div id="header-role-actions">
          <!-- Injected via JS -->
        </div>

        <!-- Bag / Order Drawer Button -->
        <button onclick="toggleCartDrawer(true)" class="h-10 px-3.5 sm:px-4 rounded-full bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 flex items-center gap-2 text-xs sm:text-sm font-bold hover:opacity-90 transition shadow-2xs">
          <i data-lucide="shopping-bag" class="w-4 h-4"></i>
          <span class="hidden sm:inline">Bag</span>
          <span id="cart-count-badge" class="w-5 h-5 rounded-full bg-white/20 dark:bg-black/15 flex items-center justify-center text-[11px] font-extrabold">0</span>
        </button>
      </div>
    </div>

    <!-- Mobile / Tablet Search & Horizontal Category Strip -->
    <div class="xl:hidden px-4 pb-3 flex flex-col gap-2.5 border-t border-black/5 dark:border-white/5 pt-2.5">
      <div class="flex items-center gap-2">
        <div class="relative flex-1 lg:hidden">
          <i data-lucide="search" class="w-4 h-4 absolute left-3.5 top-1/2 -translate-y-1/2 text-neutral-400"></i>
          <input
            type="text"
            id="search-input-mobile"
            oninput="handleSearch(this.value)"
            placeholder="Cari member, jasa, partner, APK..."
            class="w-full pl-9 pr-4 py-2 text-xs rounded-full bg-white dark:bg-darkCard border border-black/5 dark:border-white/10 focus:outline-none"
          />
        </div>
        <button onclick="toggleMobileFilter(true)" class="lg:hidden h-9 px-3.5 rounded-full bg-white dark:bg-darkCard border border-black/5 dark:border-white/10 flex items-center gap-1.5 text-xs font-semibold shrink-0">
          <i data-lucide="sliders-horizontal" class="w-3.5 h-3.5"></i>
          <span>Filter</span>
        </button>
      </div>
      <div id="mobile-category-pills" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-0.5">
        <!-- Injected via JS -->
      </div>
    </div>
  </header>

  <!-- ==================== VIEW 1: PRODUCT CATALOG (ETALASE) ==================== -->
  <main id="view-catalog" class="flex-1 max-w-[1440px] w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">

    <!-- Hero Section -->
    <section class="mb-8 sm:mb-10">
      <div class="flex flex-wrap items-center justify-between gap-2 text-xs text-neutral-500 dark:text-neutral-400 mb-2">
        <div class="flex items-center gap-2">
          <span>Etalase FAA Store</span>
          <span>/</span>
          <span id="breadcrumb-category" class="font-semibold text-neutral-800 dark:text-neutral-200">Semua Kategori</span>
        </div>
        <div class="flex items-center gap-2">
          <button onclick="openAuthModal('owner')" class="px-3 py-1 rounded-full bg-white dark:bg-darkCard border border-black/10 dark:border-white/10 text-neutral-800 dark:text-neutral-200 font-semibold hover:border-neutral-400 transition">
            Login Owner
          </button>
          <button onclick="openAuthModal('staff-register')" class="px-3 py-1 rounded-full bg-emerald-600 text-white font-semibold hover:bg-emerald-700 transition">
            Daftar / Masuk Karyawan
          </button>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
        <!-- Left Hero Copy -->
        <div class="lg:col-span-7">
          <div class="inline-flex flex-wrap items-center gap-2 px-3 py-1 rounded-full bg-white dark:bg-darkCard border border-black/5 dark:border-white/10 text-xs font-medium mb-3 shadow-2xs">
            <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
            <span>Penjual: <strong>Fathan Azka A.</strong></span>
            <span class="px-1.5 py-0.5 rounded-full bg-neutral-900 text-white dark:bg-white dark:text-neutral-900 text-[10px] font-bold uppercase">owner</span>
            <span class="text-neutral-400">•</span>
            <span>Payment: <strong>QRIS • DANA • GoPay</strong></span>
          </div>
          <h1 id="hero-title" class="text-4xl sm:text-5xl lg:text-[54px] font-extrabold tracking-tight leading-[1.08] mb-3">
            FAA Store Catalog
          </h1>
          <p class="text-sm sm:text-base text-neutral-600 dark:text-neutral-400 max-w-2xl leading-relaxed">
            Etalase produk <strong>MEMBER</strong>, <strong>JASA</strong>, <strong>OPEN PARTNER</strong>, dan <strong>APK NONTON FILM/BIOSKOP</strong> oleh <strong>Fathan Azka A.</strong> (<span class="font-semibold">owner</span>). Tampilan responsif untuk HP &amp; desktop dengan dukungan Mode Terang &amp; Mode Gelap.
          </p>

          <!-- Important Program Notes -->
          <div class="flex flex-wrap gap-2 mt-4">
            <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-2xl bg-amber-500/10 text-amber-800 dark:text-amber-300 border border-amber-500/20 text-xs font-medium">
              <i data-lucide="package-check" class="w-3.5 h-3.5 shrink-0"></i>
              Untuk Murlog sudah disediakan mentahan oleh admin; untuk Partner semua sudah terfasilitasi
            </span>
            <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-2xl bg-accentOrange/10 text-accentOrange border border-accentOrange/20 text-xs font-medium">
              <i data-lucide="zap" class="w-3.5 h-3.5 shrink-0"></i>
              Untuk Partner, wajib Full Ident / 10K per-bulan
            </span>
          </div>
        </div>

        <!-- Right Featured Best Seller Spotlight -->
        <div class="lg:col-span-5 flex lg:justify-end">
          <div onclick="openProductDetail('FAA-APK-02')" class="cursor-pointer w-full sm:w-auto sm:min-w-[355px] bg-white dark:bg-darkCard rounded-[28px] p-4 border border-black/5 dark:border-white/10 shadow-2xs hover:shadow-md transition-all flex items-center justify-between gap-4 group">
            <div class="flex items-center gap-3.5">
              <div class="w-16 h-16 rounded-2xl bg-lightCardInner dark:bg-darkCardInner flex items-center justify-center shrink-0">
                <svg class="w-9 h-9 text-neutral-800 dark:text-neutral-100" viewBox="0 0 36 36" fill="none">
                  <rect x="4" y="7" width="28" height="22" rx="5" fill="currentColor" fill-opacity="0.12" stroke="currentColor" stroke-width="2"/>
                  <polygon points="15,13 24,18 15,23" fill="#FF5722"/>
                </svg>
              </div>
              <div>
                <div class="inline-flex items-center gap-1 text-[10px] font-bold uppercase tracking-wider text-accentOrange mb-0.5">
                  <span>💎 BEST SELLER</span>
                </div>
                <h3 class="font-bold text-sm sm:text-base leading-snug">APK Film — Member premium (1 Month)</h3>
                <div class="flex items-center gap-2 mt-0.5">
                  <span class="text-xs line-through text-neutral-400">Rp 10.000</span>
                  <span class="text-sm font-extrabold text-neutral-900 dark:text-white">Rp 8.000</span>
                </div>
              </div>
            </div>
            <div class="w-10 h-10 rounded-full bg-accentOrange text-white flex items-center justify-center shrink-0 group-hover:scale-110 transition-transform shadow-2xs">
              <i data-lucide="arrow-up-right" class="w-5 h-5"></i>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Main Catalog Layout: Left Filter Sidebar + Right Product Grid -->
    <div class="flex flex-col lg:flex-row gap-7 items-start">

      <!-- Left Sidebar (Desktop) -->
      <aside class="hidden lg:block w-72 shrink-0 sticky top-24 space-y-5">
        <div class="bg-white dark:bg-darkCard rounded-[28px] p-6 border border-black/5 dark:border-white/5 shadow-2xs">
          <div class="flex items-center justify-between mb-5">
            <h2 class="text-lg font-bold tracking-tight">Filters</h2>
            <button onclick="resetFilters()" class="text-xs text-neutral-400 hover:text-neutral-900 dark:hover:text-white transition">Reset</button>
          </div>

          <!-- Category Filter Pills -->
          <div class="mb-6">
            <p class="text-xs font-semibold uppercase tracking-wider text-neutral-400 mb-3">Kelompok Produk</p>
            <div id="sidebar-category-filters" class="flex flex-wrap gap-2">
              <!-- Injected via JS -->
            </div>
          </div>

          <!-- Price Filter -->
          <div class="mb-6">
            <p class="text-xs font-semibold uppercase tracking-wider text-neutral-400 mb-3">Kelas Harga</p>
            <div class="space-y-2.5 text-sm">
              <label class="flex items-center justify-between cursor-pointer">
                <span class="flex items-center gap-2.5">
                  <input type="radio" name="priceFilter" value="all" checked onchange="setPriceFilter('all')" class="accent-neutral-900 dark:accent-white w-4 h-4">
                  <span class="text-neutral-700 dark:text-neutral-300">Semua Harga</span>
                </span>
              </label>
              <label class="flex items-center justify-between cursor-pointer">
                <span class="flex items-center gap-2.5">
                  <input type="radio" name="priceFilter" value="under10" onchange="setPriceFilter('under10')" class="accent-neutral-900 dark:accent-white w-4 h-4">
                  <span class="text-neutral-700 dark:text-neutral-300">Di bawah Rp 10K</span>
                </span>
                <span id="count-under10" class="text-xs text-neutral-400">0</span>
              </label>
              <label class="flex items-center justify-between cursor-pointer">
                <span class="flex items-center gap-2.5">
                  <input type="radio" name="priceFilter" value="10to15" onchange="setPriceFilter('10to15')" class="accent-neutral-900 dark:accent-white w-4 h-4">
                  <span class="text-neutral-700 dark:text-neutral-300">Rp 10K – Rp 15K</span>
                </span>
                <span id="count-10to15" class="text-xs text-neutral-400">0</span>
              </label>
              <label class="flex items-center justify-between cursor-pointer">
                <span class="flex items-center gap-2.5">
                  <input type="radio" name="priceFilter" value="over15" onchange="setPriceFilter('over15')" class="accent-neutral-900 dark:accent-white w-4 h-4">
                  <span class="text-neutral-700 dark:text-neutral-300">Di atas Rp 15K</span>
                </span>
                <span id="count-over15" class="text-xs text-neutral-400">0</span>
              </label>
            </div>
          </div>

          <!-- Availability Toggle -->
          <div class="pt-4 border-t border-black/5 dark:border-white/5">
            <p class="text-xs font-semibold uppercase tracking-wider text-neutral-400 mb-3">Ketersediaan Stok</p>
            <label class="flex items-center justify-between cursor-pointer">
              <span class="text-sm font-medium text-neutral-700 dark:text-neutral-300">Tersedia <span id="instock-total-count" class="text-xs text-neutral-400 ml-1">0</span></span>
              <div class="relative inline-flex items-center">
                <input type="checkbox" id="in-stock-toggle" onchange="toggleInStockOnly(this.checked)" class="sr-only peer">
                <div class="w-11 h-6 bg-neutral-200 dark:bg-neutral-700 rounded-full peer peer-checked:bg-neutral-900 dark:peer-checked:bg-white transition-colors after:content-[''] after:absolute after:top-0.5 after:left-0.5 after:bg-white dark:after:bg-neutral-900 after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:after:translate-x-5"></div>
              </div>
            </label>
          </div>
        </div>

        <!-- Store Info, Payment & Contact Card -->
        <div class="bg-white dark:bg-darkCard rounded-[28px] p-5 border border-black/5 dark:border-white/5 shadow-2xs space-y-3">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-full bg-lightCardInner dark:bg-darkCardInner flex items-center justify-center font-extrabold text-sm">FA</div>
            <div>
              <div class="flex items-center gap-1.5">
                <span class="text-sm font-bold">Fathan Azka A.</span>
                <span class="px-1.5 py-0.5 rounded-full bg-neutral-900 text-white dark:bg-white dark:text-neutral-900 text-[9px] font-bold uppercase">owner</span>
              </div>
              <p class="text-xs text-emerald-600 dark:text-emerald-400 font-medium">WA: 6287863849169</p>
            </div>
          </div>
          <p class="text-xs text-neutral-500 dark:text-neutral-400 leading-relaxed">
            Pembayaran: <strong>QRIS</strong>, <strong>DANA</strong>, &amp; <strong>GOPAY</strong> (DANA &amp; GoPay ke WA <strong>6287863849169</strong>). Kritik/CS ke <strong>untukujicoba531@gmail.com</strong>.
          </p>
          <div class="grid grid-cols-2 gap-2 pt-1">
            <a href="https://wa.me/6287863849169?text=Halo%20Owner%20FAA%20Store%20(Fathan%20Azka%20A.),%20saya%20ingin%20menghubungi%20admin." target="_blank" class="py-2 px-3 rounded-full bg-emerald-600 text-wh