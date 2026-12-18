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
            <a href="https://wa.me/6287863849169?text=Halo%20Owner%20FAA%20Store%20(Fathan%20Azka%20A.),%20saya%20ingin%20menghubungi%20admin." target="_blank" class="py-2 px-3 rounded-full bg-emerald-600 text-white text-xs font-bold text-center hover:bg-emerald-700 transition">
              WhatsApp
            </a>
            <button onclick="openCSModal()" class="py-2 px-3 rounded-full bg-neutral-100 dark:bg-darkCardInner text-neutral-800 dark:text-neutral-200 text-xs font-semibold text-center hover:opacity-80 transition">
              Kritik / CS
            </button>
          </div>
        </div>
      </aside>

      <!-- Right Product Grid Section -->
      <div class="flex-1 w-full">
        <div class="flex items-center justify-between mb-5">
          <p class="text-sm text-neutral-500 dark:text-neutral-400">
            Menampilkan <strong id="visible-products-count" class="text-neutral-900 dark:text-white">0</strong> produk
          </p>
          <div class="flex items-center gap-2">
            <span class="text-xs text-neutral-500 hidden sm:inline">Urutkan:</span>
            <select id="sort-select" onchange="handleSort(this.value)" class="px-4 py-2 rounded-full bg-white dark:bg-darkCard border border-black/5 dark:border-white/10 text-xs sm:text-sm font-medium focus:outline-none shadow-2xs cursor-pointer">
              <option value="featured">Featured &amp; Best Seller</option>
              <option value="price-asc">Harga: Terendah</option>
              <option value="price-desc">Harga: Tertinggi</option>
              <option value="stock-desc">Stok Terbanyak</option>
            </select>
          </div>
        </div>

        <div id="products-grid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 xl:grid-cols-4 gap-4 sm:gap-5">
          <!-- Injected via JS -->
        </div>

        <div id="empty-products-state" class="hidden bg-white dark:bg-darkCard rounded-[28px] p-12 text-center border border-black/5 dark:border-white/5">
          <div class="w-14 h-14 rounded-full bg-lightCardInner dark:bg-darkCardInner mx-auto flex items-center justify-center mb-4">
            <i data-lucide="package-search" class="w-6 h-6 text-neutral-400"></i>
          </div>
          <h3 class="text-lg font-bold mb-1">Produk tidak ditemukan</h3>
          <p class="text-sm text-neutral-500 mb-4">Coba ubah kata kunci atau reset filter katalog.</p>
          <button onclick="resetFilters()" class="px-5 py-2.5 rounded-full bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 text-xs font-semibold">
            Reset Filter
          </button>
        </div>
      </div>
    </div>
  </main>

  <!-- ==================== VIEW 2: OWNER CONTROL PANEL ==================== -->
  <section id="view-owner" class="hidden flex-1 max-w-[1440px] w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8 animate-fade-in">
    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6 pb-6 border-b border-black/10 dark:border-white/10">
      <div>
        <div class="flex items-center gap-2 mb-1">
          <span class="px-2.5 py-0.5 rounded-full bg-neutral-900 text-white dark:bg-white dark:text-neutral-900 text-[11px] font-bold uppercase tracking-wider">Owner Control Panel</span>
          <span class="text-xs text-emerald-600 dark:text-emerald-400 font-semibold">● Akses Penuh Pemilik</span>
        </div>
        <h1 class="text-2xl sm:text-3xl font-extrabold">
          Fathan Azka A.
          <span class="align-middle px-2 py-0.5 rounded-full bg-neutral-900 text-white dark:bg-white dark:text-neutral-900 text-xs font-bold uppercase">owner</span>
        </h1>
        <p class="text-xs sm:text-sm text-neutral-500">
          Email: <span class="font-mono">fathan.azka411@gmail.com</span> • Tambah/restock barang (termasuk stok 0), tambah/hapus barang, cancel orderan, &amp; pantau karyawan online/offline.
        </p>
      </div>
      <div class="flex items-center gap-2">
        <button onclick="switchView('catalog')" class="px-4 py-2.5 rounded-full bg-white dark:bg-darkCard border border-black/10 dark:border-white/10 text-xs sm:text-sm font-semibold hover:opacity-85 transition">
          ← Etalase Katalog
        </button>
        <button onclick="logoutSession()" class="px-4 py-2.5 rounded-full bg-rose-600 text-white text-xs sm:text-sm font-semibold hover:bg-rose-700 transition">
          Keluar
        </button>
      </div>
    </div>

    <!-- Owner KPI Cards -->
    <div class="grid grid-cols-2 lg:grid-cols-4 gap-4 mb-8">
      <div class="bg-white dark:bg-darkCard rounded-3xl p-5 border border-black/5 dark:border-white/5">
        <p class="text-xs text-neutral-500 mb-1">Total Produk</p>
        <p id="owner-kpi-products" class="text-2xl sm:text-3xl font-extrabold">0</p>
      </div>
      <div class="bg-white dark:bg-darkCard rounded-3xl p-5 border border-black/5 dark:border-white/5">
        <p class="text-xs text-neutral-500 mb-1">Stok Habis (0)</p>
        <p id="owner-kpi-outofstock" class="text-2xl sm:text-3xl font-extrabold text-accentOrange">0</p>
      </div>
      <div class="bg-white dark:bg-darkCard rounded-3xl p-5 border border-black/5 dark:border-white/5">
        <p class="text-xs text-neutral-500 mb-1">Total Orderan</p>
        <p id="owner-kpi-orders" class="text-2xl sm:text-3xl font-extrabold">0</p>
      </div>
      <div class="bg-white dark:bg-darkCard rounded-3xl p-5 border border-black/5 dark:border-white/5">
        <p class="text-xs text-neutral-500 mb-1">Karyawan Online</p>
        <p id="owner-kpi-staff-online" class="text-2xl sm:text-3xl font-extrabold text-emerald-600 dark:text-emerald-400">0</p>
      </div>
    </div>

    <!-- Owner Tabs -->
    <div class="flex items-center gap-2 overflow-x-auto no-scrollbar mb-6">
      <button onclick="switchOwnerTab('products')" id="owner-tab-btn-products" class="px-5 py-2.5 rounded-full bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 text-xs sm:text-sm font-semibold transition">
        📦 Kelola Stok &amp; Barang
      </button>
      <button onclick="switchOwnerTab('orders')" id="owner-tab-btn-orders" class="px-5 py-2.5 rounded-full bg-white dark:bg-darkCard text-neutral-700 dark:text-neutral-300 text-xs sm:text-sm font-semibold transition">
        🧾 Orderan &amp; Cancel Order
      </button>
      <button onclick="switchOwnerTab('staff')" id="owner-tab-btn-staff" class="px-5 py-2.5 rounded-full bg-white dark:bg-darkCard text-neutral-700 dark:text-neutral-300 text-xs sm:text-sm font-semibold transition">
        👥 Pantau Karyawan (Online/Offline)
      </button>
      <button onclick="switchOwnerTab('cs')" id="owner-tab-btn-cs" class="px-5 py-2.5 rounded-full bg-white dark:bg-darkCard text-neutral-700 dark:text-neutral-300 text-xs sm:text-sm font-semibold transition">
        💬 Kritik &amp; Tiket CS
      </button>
    </div>

    <!-- Owner Tab 1: Add/Delete Product & Restock (including stock 0) -->
    <div id="owner-tab-products" class="space-y-6">
      <div class="bg-white dark:bg-darkCard rounded-[28px] p-6 border border-black/5 dark:border-white/5">
        <h3 class="text-base sm:text-lg font-bold mb-4 flex items-center gap-2">
          <i data-lucide="plus-circle" class="w-5 h-5 text-accentOrange"></i>
          Tambah Barang Baru
        </h3>
        <form onsubmit="handleOwnerAddProduct(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-3">
          <input type="text" id="owner-new-name" required placeholder="Nama Barang" class="lg:col-span-2 px-4 py-2.5 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-sm focus:outline-none">
          <input type="text" id="owner-new-sku" required placeholder="Kode/SKU (cth: FAA-NEW-01)" class="px-4 py-2.5 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-sm uppercase focus:outline-none">
          <select id="owner-new-category" class="px-4 py-2.5 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-sm focus:outline-none">
            <option value="MEMBER">MEMBER</option>
            <option value="JASA">JASA</option>
            <option value="OPEN PARTNER">OPEN PARTNER</option>
            <option value="APK NONTON FILM/BIOSKOP">APK NONTON FILM/BIOSKOP</option>
            <option value="BEST SELLER">BEST SELLER</option>
            <option value="DISKON">DISKON</option>
          </select>
          <input type="number" id="owner-new-price" required min="500" step="500" placeholder="Harga (Rp)" class="px-4 py-2.5 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-sm focus:outline-none">
          <input type="number" id="owner-new-stock" required min="0" placeholder="Jumlah Stok" class="px-4 py-2.5 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-sm focus:outline-none">
          <input type="number" id="owner-new-orig-price" min="0" step="500" placeholder="Harga Promo Coret (Opsional)" class="lg:col-span-2 px-4 py-2.5 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-sm focus:outline-none">
          <input type="text" id="owner-new-specs" required placeholder="Spesifikasi, keunggulan & info pengiriman..." class="lg:col-span-3 px-4 py-2.5 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-sm focus:outline-none">
          <button type="submit" class="px-5 py-2.5 rounded-2xl bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 text-sm font-bold hover:opacity-90 transition">
            + Tambah Barang
          </button>
        </form>
      </div>

      <div class="bg-white dark:bg-darkCard rounded-[28px] p-6 border border-black/5 dark:border-white/5 overflow-x-auto">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
          <h3 class="text-base sm:text-lg font-bold">Kontrol Ketersediaan Barang (Restock Saat 0 atau Kapan Saja)</h3>
          <span class="text-xs text-neutral-500">Masukkan jumlah yang diinginkan atau gunakan tombol +/-</span>
        </div>
        <table class="w-full text-left border-collapse min-w-[740px]">
          <thead>
            <tr class="border-b border-black/5 dark:border-white/5 text-xs uppercase text-neutral-400">
              <th class="py-3 px-2">SKU</th>
              <th class="py-3 px-2">Nama Produk</th>
              <th class="py-3 px-2">Kategori</th>
              <th class="py-3 px-2">Harga</th>
              <th class="py-3 px-2">Jumlah Stok</th>
              <th class="py-3 px-2 text-right">Hapus</th>
            </tr>
          </thead>
          <tbody id="owner-products-tbody" class="divide-y divide-black/5 dark:divide-white/5 text-sm">
            <!-- Injected via JS -->
          </tbody>
        </table>
      </div>
    </div>

    <!-- Owner Tab 2: Orders & Cancel -->
    <div id="owner-tab-orders" class="hidden bg-white dark:bg-darkCard rounded-[28px] p-6 border border-black/5 dark:border-white/5 overflow-x-auto">
      <h3 class="text-base sm:text-lg font-bold mb-4">Manajemen Orderan (Owner Dapat Meng-Cancel Orderan)</h3>
      <table class="w-full text-left border-collapse min-w-[760px]">
        <thead>
          <tr class="border-b border-black/5 dark:border-white/5 text-xs uppercase text-neutral-400">
            <th class="py-3 px-2">Order ID</th>
            <th class="py-3 px-2">Pembeli</th>
            <th class="py-3 px-2">Barang</th>
            <th class="py-3 px-2">Payment</th>
            <th class="py-3 px-2">Total</th>
            <th class="py-3 px-2">Status</th>
            <th class="py-3 px-2 text-right">Aksi</th>
          </tr>
        </thead>
        <tbody id="owner-orders-tbody" class="divide-y divide-black/5 dark:divide-white/5 text-sm">
          <!-- Injected via JS -->
        </tbody>
      </table>
    </div>

    <!-- Owner Tab 3: Monitor Karyawan (Online / Offline) -->
    <div id="owner-tab-staff" class="hidden bg-white dark:bg-darkCard rounded-[28px] p-6 border border-black/5 dark:border-white/5">
      <div class="mb-5">
        <h3 class="text-base sm:text-lg font-bold">Pemantauan Kinerja &amp; Status Karyawan</h3>
        <p class="text-xs text-neutral-500">Menampilkan status karyawan sedang <strong>Online</strong> atau <strong>Offline</strong> serta jumlah bantuan CS yang ditanggapi.</p>
      </div>
      <div id="owner-staff-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
        <!-- Injected via JS -->
      </div>
    </div>

    <!-- Owner Tab 4: CS & Critique Tickets -->
    <div id="owner-tab-cs" class="hidden bg-white dark:bg-darkCard rounded-[28px] p-6 border border-black/5 dark:border-white/5">
      <h3 class="text-base sm:text-lg font-bold mb-4">Kritik &amp; Bantuan Pembeli (Email CS: untukujicoba531@gmail.com)</h3>
      <div id="owner-cs-list" class="space-y-3">
        <!-- Injected via JS -->
      </div>
    </div>
  </section>

  <!-- ==================== VIEW 3: KARYAWAN (RESTRICTED) PANEL ==================== -->
  <section id="view-staff" class="hidden flex-1 max-w-[1440px] w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8 animate-fade-in">
    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6 pb-6 border-b border-black/10 dark:border-white/10">
      <div>
        <div class="flex items-center gap-2 mb-1">
          <span class="px-2.5 py-0.5 rounded-full bg-emerald-600 text-white text-[11px] font-bold uppercase tracking-wider">Tampilan Karyawan</span>
          <span class="inline-flex items-center gap-1 text-xs text-emerald-600 dark:text-emerald-400 font-semibold">
            <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span> Status: Online
          </span>
        </div>
        <h1 id="staff-panel-greeting" class="text-2xl sm:text-3xl font-extrabold">Halo, Karyawan</h1>
        <p class="text-xs sm:text-sm text-neutral-500">Akses dibatasi: hanya memantau orderan / ketersediaan barang atau menanggapi customer yang memiliki bantuan.</p>
      </div>
      <div class="flex items-center gap-2">
        <button onclick="switchView('catalog')" class="px-4 py-2.5 rounded-full bg-white dark:bg-darkCard border border-black/10 dark:border-white/10 text-xs sm:text-sm font-semibold">
          ← Etalase
        </button>
        <button onclick="logoutSession()" class="px-4 py-2.5 rounded-full bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 text-xs sm:text-sm font-semibold">
          Keluar (Offline)
        </button>
      </div>
    </div>

    <!-- Restriction Notice -->
    <div class="mb-6 p-4 rounded-2xl bg-amber-500/10 border border-amber-500/20 flex items-center gap-3 text-xs sm:text-sm text-amber-800 dark:text-amber-300">
      <i data-lucide="lock" class="w-5 h-5 shrink-0"></i>
      <span><strong>Batasan Perilaku Karyawan:</strong> Anda hanya dapat memantau orderan, melihat ketersediaan barang, dan menanggapi customer yang membutuhkan bantuan. Menambah/menghapus barang, mengubah stok, dan membatalkan orderan hanya dapat dilakukan oleh Owner.</span>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
      <!-- Left: Monitor Orderan & Ketersediaan Barang -->
      <div class="lg:col-span-7 space-y-6">
        <div class="bg-white dark:bg-darkCard rounded-[28px] p-6 border border-black/5 dark:border-white/5">
          <h3 class="text-base sm:text-lg font-bold mb-4 flex items-center gap-2">
            <i data-lucide="clipboard-check" class="w-5 h-5 text-accentOrange"></i>
            Pantau Orderan (Read-Only)
          </h3>
          <div id="staff-orders-list" class="space-y-3">
            <!-- Injected via JS -->
          </div>
        </div>

        <div class="bg-white dark:bg-darkCard rounded-[28px] p-6 border border-black/5 dark:border-white/5">
          <h3 class="text-base sm:text-lg font-bold mb-4 flex items-center gap-2">
            <i data-lucide="layers" class="w-5 h-5 text-emerald-500"></i>
            Ketersediaan Barang (Read-Only)
          </h3>
          <div id="staff-stock-list" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <!-- Injected via JS -->
          </div>
        </div>
      </div>

      <!-- Right: Tanggapi Customer yang Memiliki Bantuan -->
      <div class="lg:col-span-5">
        <div class="bg-white dark:bg-darkCard rounded-[28px] p-6 border border-black/5 dark:border-white/5 sticky top-24">
          <h3 class="text-base sm:text-lg font-bold mb-1 flex items-center gap-2">
            <i data-lucide="message-square-reply" class="w-5 h-5 text-accentOrange"></i>
            Tanggapi Bantuan Customer
          </h3>
          <p class="text-xs text-neutral-500 mb-4">Balas pertanyaan atau kritik yang masuk dari pembeli.</p>
          <div id="staff-cs-list" class="space-y-3.5 max-h-[540px] overflow-y-auto pr-1">
            <!-- Injected via JS -->
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== FOOTER ==================== -->
  <footer class="mt-auto border-t border-black/5 dark:border-white/5 bg-white/60 dark:bg-darkCard/60 py-8">
    <div class="max-w-[1440px] mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-neutral-500 dark:text-neutral-400">
      <div class="flex flex-wrap items-center gap-2">
        <span class="font-bold text-neutral-900 dark:text-white text-sm">FAA Store.</span>
        <span>•</span>
        <span>Penjual: <strong>Fathan Azka A.</strong></span>
        <span class="px-1.5 py-0.5 rounded-full bg-neutral-900 text-white dark:bg-white dark:text-neutral-900 text-[9px] font-bold uppercase">owner</span>
      </div>
      <div class="flex flex-wrap items-center justify-center gap-4">
        <a href="https://wa.me/6287863849169" target="_blank" class="hover:text-emerald-600 dark:hover:text-emerald-400 font-medium">DANA &amp; GoPay WA: 6287863849169</a>
        <button onclick="openCSModal()" class="underline hover:text-neutral-900 dark:hover:text-white">CS: untukujicoba531@gmail.com</button>
      </div>
    </div>
  </footer>

  <!-- ==================== MODALS & DRAWERS ==================== -->

  <!-- 1. Mobile Filter Drawer -->
  <div id="mobile-filter-drawer" class="fixed inset-0 z-50 hidden">
    <div onclick="toggleMobileFilter(false)" class="absolute inset-0 bg-black/40"></div>
    <div class="absolute bottom-0 inset-x-0 bg-white dark:bg-darkCard rounded-t-[32px] p-6 max-h-[85vh] overflow-y-auto animate-fade-in">
      <div class="flex items-center justify-between mb-5">
        <h3 class="text-lg font-bold">Filter Katalog</h3>
        <button onclick="toggleMobileFilter(false)" class="w-8 h-8 rounded-full bg-lightCardInner dark:bg-darkCardInner flex items-center justify-center">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>
      <div class="space-y-5">
        <div>
          <p class="text-xs font-semibold uppercase text-neutral-400 mb-2">Kelas Harga</p>
          <div class="grid grid-cols-2 gap-2 text-xs">
            <button onclick="setPriceFilter('all'); toggleMobileFilter(false)" class="py-2.5 px-3 rounded-2xl border border-black/10 dark:border-white/10 font-medium">Semua Harga</button>
            <button onclick="setPriceFilter('under10'); toggleMobileFilter(false)" class="py-2.5 px-3 rounded-2xl border border-black/10 dark:border-white/10 font-medium">Di bawah Rp 10K</button>
            <button onclick="setPriceFilter('10to15'); toggleMobileFilter(false)" class="py-2.5 px-3 rounded-2xl border border-black/10 dark:border-white/10 font-medium">Rp 10K – Rp 15K</button>
            <button onclick="setPriceFilter('over15'); toggleMobileFilter(false)" class="py-2.5 px-3 rounded-2xl border border-black/10 dark:border-white/10 font-medium">Di atas Rp 15K</button>
          </div>
        </div>
        <div class="flex items-center justify-between pt-3 border-t border-black/5 dark:border-white/5">
          <span class="text-sm font-medium">Hanya tampilkan stok tersedia</span>
          <input type="checkbox" id="mobile-instock-check" onchange="toggleInStockOnly(this.checked)" class="w-5 h-5 accent-neutral-900">
        </div>
      </div>
    </div>
  </div>

  <!-- 2. Product Detail Modal -->
  <div id="product-detail-modal" class="fixed inset-0 z-50 hidden flex items-center justify-center p-4">
    <div onclick="closeProductDetail()" class="absolute inset-0 bg-black/50"></div>
    <div id="product-detail-content" class="relative bg-white dark:bg-darkCard rounded-[32px] max-w-2xl w-full max-h-[90vh] overflow-y-auto p-6 sm:p-8 shadow-2xl border border-black/5 dark:border-white/10 animate-fade-in">
      <!-- Injected via JS -->
    </div>
  </div>

  <!-- 3. Order Draft & Payment Drawer (QRIS, DANA, GOPAY) -->
  <div id="cart-drawer" class="fixed inset-0 z-50 hidden">
    <div onclick="toggleCartDrawer(false)" class="absolute inset-0 bg-black/45"></div>
    <div class="absolute right-0 top-0 bottom-0 w-full max-w-md bg-white dark:bg-darkCard shadow-2xl flex flex-col justify-between p-6 animate-fade-in">
      <div class="flex items-center justify-between pb-4 border-b border-black/5 dark:border-white/10">
        <div class="flex items-center gap-2">
          <h3 class="text-xl font-extrabold">Daftar Order</h3>
          <span id="drawer-cart-count" class="px-2 py-0.5 rounded-full bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 text-xs font-bold">0</span>
        </div>
        <button onclick="toggleCartDrawer(false)" class="w-9 h-9 rounded-full bg-lightCardInner dark:bg-darkCardInner flex items-center justify-center hover:opacity-80">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>

      <div id="cart-items-container" class="flex-1 overflow-y-auto py-4 space-y-3">
        <!-- Injected via JS -->
      </div>

      <div id="cart-checkout-footer" class="pt-4 border-t border-black/5 dark:border-white/10 space-y-3.5">
        <div class="space-y-2">
          <input type="text" id="checkout-customer-name" placeholder="Nama Pembeli / Pelanggan (Wajib)" class="w-full px-4 py-2.5 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-sm focus:outline-none">
          <input type="text" id="checkout-customer-note" placeholder="Catatan pesanan / detail..." class="w-full px-4 py-2 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-xs focus:outline-none">
        </div>

        <div class="flex items-center justify-between text-base font-bold pt-1">
          <span>Total Pembayaran</span>
          <span id="cart-subtotal-text" class="text-xl font-extrabold">Rp 0</span>
        </div>

        <!-- Payment Method Selector: QRIS, DANA, GOPAY -->
        <div class="space-y-2">
          <p class="text-[11px] font-bold uppercase tracking-wider text-neutral-400">Metode Pembayaran:</p>
          <div class="grid grid-cols-3 gap-2">
            <button type="button" onclick="selectPaymentMethod('QRIS')" id="pay-tab-QRIS" class="py-2.5 px-2 rounded-2xl border-2 border-neutral-900 dark:border-white bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 text-xs font-extrabold transition">
              QRIS
            </button>
            <button type="button" onclick="selectPaymentMethod('DANA')" id="pay-tab-DANA" class="py-2.5 px-2 rounded-2xl border border-black/10 dark:border-white/10 bg-lightBg dark:bg-darkBg text-xs font-bold transition">
              DANA
            </button>
            <button type="button" onclick="selectPaymentMethod('GOPAY')" id="pay-tab-GOPAY" class="py-2.5 px-2 rounded-2xl border border-black/10 dark:border-white/10 bg-lightBg dark:bg-darkBg text-xs font-bold transition">
              GOPAY
            </button>
          </div>

          <div id="payment-method-box" class="p-3.5 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-xs">
            <!-- Injected via JS -->
          </div>
        </div>

        <button onclick="processCheckout()" class="w-full py-3.5 px-5 rounded-full bg-accentOrange text-white font-extrabold text-sm flex items-center justify-center gap-2 hover:opacity-95 transition shadow-2xs">
          <i data-lucide="check-circle-2" class="w-4 h-4"></i>
          <span>Proses &amp; Konfirmasi Pembayaran</span>
        </button>
      </div>
    </div>
  </div>

  <!-- 4. Auth Modal (Owner Auto-Route + Karyawan Register / Login) -->
  <div id="auth-modal" class="fixed inset-0 z-50 hidden flex items-center justify-center p-4">
    <div onclick="closeAuthModal()" class="absolute inset-0 bg-black/55"></div>
    <div class="relative bg-white dark:bg-darkCard rounded-[32px] max-w-md w-full p-6 sm:p-8 shadow-2xl border border-black/5 dark:border-white/10 animate-fade-in">
      <div class="flex items-center justify-between mb-5">
        <div>
          <h3 class="text-xl font-extrabold">Login Owner &amp; Karyawan</h3>
          <p class="text-xs text-neutral-500">FAA Store • Fathan Azka A. (owner)</p>
        </div>
        <button onclick="closeAuthModal()" class="w-8 h-8 rounded-full bg-lightCardInner dark:bg-darkCardInner flex items-center justify-center">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>

      <!-- Tab Switcher: Login vs Karyawan Register -->
      <div class="grid grid-cols-2 gap-1.5 p-1 rounded-full bg-lightBg dark:bg-darkBg mb-5">
        <button type="button" onclick="switchAuthTab('login')" id="auth-tab-login" class="py-2 rounded-full bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 text-xs font-bold transition">
          Masuk (Owner / Karyawan)
        </button>
        <button type="button" onclick="switchAuthTab('register')" id="auth-tab-register" class="py-2 rounded-full text-neutral-600 dark:text-neutral-400 text-xs font-bold transition">
          Karyawan → Daftar
        </button>
      </div>

      <!-- Login Form -->
      <form id="auth-login-form" onsubmit="handleLoginSubmit(event)" class="space-y-4">
        <div>
          <label class="block text-xs font-semibold mb-1.5">Email (Owner atau Karyawan)</label>
          <input type="email" id="login-email" required placeholder="Masukkan email..." class="w-full px-4 py-3 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-sm focus:outline-none focus:ring-2 focus:ring-neutral-900 dark:focus:ring-white">
        </div>
        <div>
          <label class="block text-xs font-semibold mb-1.5">Password</label>
          <input type="password" id="login-password" required placeholder="Masukkan password..." class="w-full px-4 py-3 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-sm focus:outline-none focus:ring-2 focus:ring-neutral-900 dark:focus:ring-white">
        </div>
        <button type="submit" class="w-full py-3 rounded-2xl bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 font-bold text-sm hover:opacity-90 transition">
          Masuk Sekarang →
        </button>
      </form>

      <!-- Karyawan Registration Form -->
      <form id="auth-register-form" onsubmit="handleStaffRegisterSubmit(event)" class="hidden space-y-4">
        <div>
          <label class="block text-xs font-semibold mb-1.5">Nama Karyawan</label>
          <input type="text" id="reg-staff-name" required placeholder="Nama lengkap karyawan..." class="w-full px-4 py-3 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-sm focus:outline-none">
        </div>
        <div>
          <label class="block text-xs font-semibold mb-1.5">Email Karyawan</label>
          <input type="email" id="reg-staff-email" required placeholder="email.karyawan@domain.com" class="w-full px-4 py-3 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-sm focus:outline-none">
        </div>
        <div>
          <label class="block text-xs font-semibold mb-1.5">Password</label>
          <input type="password" id="reg-staff-password" required minlength="4" placeholder="Buat password..." class="w-full px-4 py-3 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-sm focus:outline-none">
        </div>
        <button type="submit" class="w-full py-3 rounded-2xl bg-emerald-600 text-white font-bold text-sm hover:bg-emerald-700 transition">
          Daftar &amp; Masuk Tampilan Karyawan →
        </button>
      </form>
    </div>
  </div>

  <!-- 5. CS & Critique Modal (untukujicoba531@gmail.com) -->
  <div id="cs-modal" class="fixed inset-0 z-50 hidden flex items-center justify-center p-4">
    <div onclick="closeCSModal()" class="absolute inset-0 bg-black/55"></div>
    <div class="relative bg-white dark:bg-darkCard rounded-[32px] max-w-md w-full p-6 sm:p-8 shadow-2xl border border-black/5 dark:border-white/10 animate-fade-in">
      <div class="flex items-center justify-between mb-4">
        <div class="flex items-center gap-2.5">
          <div class="w-10 h-10 rounded-full bg-accentOrange/15 text-accentOrange flex items-center justify-center">
            <i data-lucide="headset" class="w-5 h-5"></i>
          </div>
          <div>
            <h3 class="text-lg font-extrabold">Customer Service (CS)</h3>
            <p class="text-[11px] text-neutral-500">Email CS: <span class="font-mono font-semibold text-neutral-700 dark:text-neutral-300">untukujicoba531@gmail.com</span></p>
          </div>
        </div>
        <button onclick="closeCSModal()" class="w-8 h-8 rounded-full bg-lightCardInner dark:bg-darkCardInner flex items-center justify-center">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>

      <p class="text-xs text-neutral-600 dark:text-neutral-400 mb-4 leading-relaxed">
        Sampaikan kritik, saran, atau bantuan pembeli. Tiket tersimpan ke sistem &amp; dialihkan ke email <strong>untukujicoba531@gmail.com</strong>.
      </p>

      <form onsubmit="handleSubmitCS(event)" class="space-y-3">
        <div>
          <label class="block text-xs font-semibold mb-1">Nama Pembeli / Pengirim</label>
          <input type="text" id="cs-name" required placeholder="Nama Anda..." class="w-full px-4 py-2.5 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-sm focus:outline-none">
        </div>
        <div>
          <label class="block text-xs font-semibold mb-1">Topik</label>
          <select id="cs-topic" class="w-full px-4 py-2.5 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-sm focus:outline-none">
            <option value="Kritik Pembeli">Kritik Pembeli</option>
            <option value="Bantuan Pesanan">Bantuan Pesanan</option>
            <option value="Pertanyaan Produk & Partner">Pertanyaan Produk &amp; Partner</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-semibold mb-1">Kritik / Pesan Bantuan</label>
          <textarea id="cs-message" required rows="3" placeholder="Tulis kritik atau bantuan..." class="w-full px-4 py-2.5 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/10 text-sm focus:outline-none"></textarea>
        </div>
        <button type="submit" class="w-full py-3 rounded-2xl bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 font-bold text-sm hover:opacity-90 transition flex items-center justify-center gap-2">
          <i data-lucide="send" class="w-4 h-4"></i>
          <span>Kirim ke untukujicoba531@gmail.com</span>
        </button>
      </form>
    </div>
  </div>

  <!-- ==================== JAVASCRIPT LOGIC ==================== -->
  <script>
    // Authentication & Contact Constants
    const OWNER_EMAIL = 'fathan.azka411@gmail.com';
    const OWNER_PASSWORD = '270411';
    const CS_EMAIL = 'untukujicoba531@gmail.com';
    const OWNER_WA = '6287863849169';

    const STORAGE_KEYS = {
      PRODUCTS: 'faa_store_products_v1',
      ORDERS: 'faa_store_orders_v1',
      CS: 'faa_store_cs_v1',
      STAFF: 'faa_store_staff_v1',
      SESSION: 'faa_store_session_v1',
      CART: 'faa_store_cart_v1',
      THEME: 'faa_store_theme_v1'
    };

    // Catalog Products matching FAA Store specifications
    const INITIAL_PRODUCTS = [
      // MEMBER
      {
        sku: 'FAA-MEM-01',
        name: 'Member BANNED',
        category: 'MEMBER',
        price: 15000,
        originalPrice: null,
        stock: 12,
        isBestSeller: false,
        subtitle: 'Untuk murlog sudah disediakan mentahan oleh admin; untuk partner semua sudah terfasilitasi',
        specs: '• Kelompok: MEMBER (BANNED — 15K)\n• Untuk murlog sudah disediakan mentahan oleh admin\n• Untuk partner semua sudah terfasilitasi\n• Ketersediaan & kirim: Digital cepat',
        visualType: 'shield-ban'
      },
      {
        sku: 'FAA-MEM-02',
        name: 'Member SUN',
        category: 'MEMBER',
        price: 8000,
        originalPrice: null,
        stock: 18,
        isBestSeller: false,
        subtitle: 'Untuk murlog sudah disediakan mentahan oleh admin; untuk partner semua sudah terfasilitasi',
        specs: '• Kelompok: MEMBER (SUN — 8K)\n• Untuk murlog sudah disediakan mentahan oleh admin\n• Untuk partner semua sudah terfasilitasi\n• Ketersediaan & kirim: Digital cepat',
        visualType: 'sun'
      },
      {
        sku: 'FAA-MEM-03',
        name: 'Member LOG',
        category: 'MEMBER',
        price: 5000,
        originalPrice: null,
        stock: 25,
        isBestSeller: false,
        subtitle: 'Untuk murlog sudah disediakan mentahan oleh admin; untuk partner semua sudah terfasilitasi',
        specs: '• Kelompok: MEMBER (LOG — 5K)\n• Untuk murlog sudah disediakan mentahan oleh admin\n• Untuk partner semua sudah terfasilitasi\n• Ketersediaan & kirim: Digital cepat',
        visualType: 'terminal'
      },

      // JASA
      {
        sku: 'FAA-JSA-01',
        name: 'JASA BANNED',
        category: 'JASA',
        price: 10000,
        originalPrice: null,
        stock: 10,
        isBestSeller: false,
        subtitle: 'JASA BANNED: 10K (tergantung kesulitan & detail)',
        specs: '• Kelompok: JASA (10K)\n• Tergantung kesulitan & detail\n• Minimal order: 1 jasa • Info kirim: Proses antrean',
        visualType: 'zap'
      },
      {
        sku: 'FAA-JSA-02',
        name: 'JASA SS',
        category: 'JASA',
        price: 6000,
        originalPrice: null,
        stock: 15,
        isBestSeller: false,
        subtitle: 'JASA SS: 6K (tergantung kesulitan & detail)',
        specs: '• Kelompok: JASA (6K)\n• Tergantung kesulitan & detail\n• Minimal order: 1 jasa • Info kirim: File digital',
        visualType: 'layers'
      },
      {
        sku: 'FAA-JSA-03',
        name: 'BUAT LOGO (1K-5K)',
        category: 'JASA',
        price: 1000,
        originalPrice: null,
        priceLabel: 'Rp 1.000 – Rp 5.000',
        stock: 20,
        isBestSeller: false,
        variants: [
          { label: 'Detail Ringan (1K)', price: 1000 },
          { label: 'Detail Menengah (3K)', price: 3000 },
          { label: 'Full Detail (5K)', price: 5000 }
        ],
        subtitle: 'BUAT LOGO: 1K-5K (tergantung kesulitan & detail)',
        specs: '• Kelompok: JASA (1K-5K)\n• Tergantung kesulitan & detail\n• Pilih varian detail sebelum tambah ke bag',
        visualType: 'pen-tool'
      },

      // OPEN PARTNER
      {
        sku: 'FAA-PRT-01',
        name: 'Partner BANNED',
        category: 'OPEN PARTNER',
        price: 20000,
        originalPrice: null,
        stock: 6,
        isBestSeller: false,
        subtitle: 'BANNED: 20K • Wajib full ident / 10K per-bulan',
        specs: '• Kelompok: OPEN PARTNER (BANNED — 20K)\n• Untuk partner semua sudah terfasilitasi\n• Wajib full ident / 10K per-bulan',
        visualType: 'crown'
      },
      {
        sku: 'FAA-PRT-02',
        name: 'Partner SS',
        category: 'OPEN PARTNER',
        price: 15000,
        originalPrice: null,
        stock: 8,
        isBestSeller: false,
        subtitle: 'SS: 15K • Wajib full ident / 10K per-bulan',
        specs: '• Kelompok: OPEN PARTNER (SS — 15K)\n• Untuk partner semua sudah terfasilitasi\n• Wajib full ident / 10K per-bulan',
        visualType: 'award'
      },
      {
        sku: 'FAA-PRT-03',
        name: 'Partner LOGO',
        category: 'OPEN PARTNER',
        price: 8000,
        originalPrice: 10000,
        stock: 8,
        isBestSeller: false,
        subtitle: 'LOGO: ~10K~ → 8K • Wajib full ident / 10K per-bulan',
        specs: '• Kelompok: OPEN PARTNER (LOGO: ~10K~ → 8K)\n• Untuk partner semua sudah terfasilitasi\n• Wajib full ident / 10K per-bulan',
        visualType: 'sparkles'
      },

      // APK NONTON FILM/BIOSKOP
      {
        sku: 'FAA-APK-01',
        name: 'APK Film — Member biasa',
        category: 'APK NONTON FILM/BIOSKOP',
        price: 5000,
        originalPrice: null,
        stock: 25,
        isBestSeller: false,
        subtitle: '5K → Member biasa (premium not yet opened)',
        specs: '• Kelompok: APK NONTON FILM/BIOSKOP\n• 5K → Member biasa (premium not yet opened)\n• Minimal order: 1 akun • Pengiriman: Instan',
        visualType: 'film'
      },
      {
        sku: 'FAA-APK-02',
        name: 'APK Film — Member premium (1 Month)',
        category: 'APK NONTON FILM/BIOSKOP',
        price: 8000,
        originalPrice: 10000,
        stock: 30,
        isBestSeller: true,
        subtitle: '💎 BEST SELLER • ~10K~ → 8K → Member premium (1 Month)',
        specs: '• Kelompok: APK NONTON FILM/BIOSKOP (💎 BEST SELLER)\n• ~10K~ → 8K → Member premium (1 Month)\n• Minimal order: 1 paket • Pengiriman: Instan',
        visualType: 'play-vip'
      },
      {
        sku: 'FAA-APK-03',
        name: 'APK Film — Member premium (6 month)',
        category: 'APK NONTON FILM/BIOSKOP',
        price: 13000,
        originalPrice: 15000,
        stock: 15,
        isBestSeller: false,
        subtitle: '~15K~ → 13K → Member premium (6 month)',
        specs: '• Kelompok: APK NONTON FILM/BIOSKOP\n• ~15K~ → 13K → Member premium (6 month)\n• Minimal order: 1 paket • Pengiriman: Instan',
        visualType: 'film'
      },
      {
        sku: 'FAA-APK-04',
        name: 'APK Film — Member premium (1 year)',
        category: 'APK NONTON FILM/BIOSKOP',
        price: 18000,
        originalPrice: null,
        stock: 12,
        isBestSeller: false,
        subtitle: '18K → Member premium (1 year)',
        specs: '• Kelompok: APK NONTON FILM/BIOSKOP\n• 18K → Member premium (1 year)\n• Minimal order: 1 paket • Pengiriman: Instan',
        visualType: 'film'
      },
      {
        sku: 'FAA-APK-05',
        name: 'APK Film — Member premium (Unlimited)',
        category: 'APK NONTON FILM/BIOSKOP',
        price: 20000,
        originalPrice: null,
        stock: 10,
        isBestSeller: false,
        subtitle: '20K → Member premium (Unlimited)',
        specs: '• Kelompok: APK NONTON FILM/BIOSKOP\n• 20K → Member premium (Unlimited)\n• Minimal order: 1 paket • Pengiriman: Instan',
        visualType: 'infinity'
      }
    ];

    const INITIAL_STAFF = [
      {
        id: 'staff-1',
        name: 'Dimas Pratama',
        email: 'dimas.karyawan@faastore.id',
        password: '123',
        isOnline: true,
        csHandled: 9,
        lastSeen: 'Online sekarang'
      },
      {
        id: 'staff-2',
        name: 'Aulia Rahma',
        email: 'aulia.karyawan@faastore.id',
        password: '123',
        isOnline: false,
        csHandled: 5,
        lastSeen: 'Offline • 45 menit lalu'
      }
    ];

    const INITIAL_ORDERS = [
      {
        id: 'ORD-1001',
        customerName: 'Raka Saputra',
        note: 'Aktivasi 1 Month VIP',
        items: [{ sku: 'FAA-APK-02', name: 'APK Film — Member premium (1 Month)', qty: 1, price: 8000 }],
        total: 8000,
        paymentMethod: 'QRIS',
        status: 'Selesai',
        createdAt: '10:20'
      },
      {
        id: 'ORD-1002',
        customerName: 'Nabila Kusuma',
        note: 'Logo detail sedang',
        items: [{ sku: 'FAA-JSA-03', name: 'BUAT LOGO (1K-5K) (Detail Menengah (3K))', qty: 1, price: 3000 }],
        total: 3000,
        paymentMethod: 'DANA',
        status: 'Diproses',
        createdAt: '11:05'
      }
    ];

    const INITIAL_CS = [
      {
        id: 'CS-201',
        senderName: 'bagas_w',
        topic: 'Pertanyaan Produk & Partner',
        message: 'Kak, untuk Member LOG 5K apakah mentahan murlog sudah langsung siap?',
        reply: 'Halo! Sudah disediakan mentahan oleh admin dan siap digunakan setelah konfirmasi.',
        repliedBy: 'Dimas Pratama (Karyawan)',
        createdAt: '09:40'
      },
      {
        id: 'CS-202',
        senderName: 'maya_k',
        topic: 'Kritik Pembeli',
        message: 'Tampilan katalognya sangat bersih dan gampang dipilih di HP.',
        reply: '',
        repliedBy: '',
        createdAt: '12:15'
      }
    ];

    // Application State
    let state = {
      products: [],
      orders: [],
      csTickets: [],
      staff: [],
      session: null,
      cart: [],
      activeCategory: 'All',
      searchQuery: '',
      priceFilter: 'all',
      inStockOnly: false,
      sortBy: 'featured',
      selectedPayment: 'QRIS'
    };

    // Real-time BroadcastChannel bridge
    const syncChannel = ('BroadcastChannel' in window) ? new BroadcastChannel('faa_store_sync_v1') : null;

    function broadcastUpdate(eventType) {
      if (!syncChannel) return;
      try {
        syncChannel.postMessage({
          type: eventType,
          timestamp: Date.now()
        });
      } catch (err) {
        console.warn('BroadcastChannel error:', err);
      }
    }

    function loadData() {
      try {
        const rawProducts = localStorage.getItem(STORAGE_KEYS.PRODUCTS);
        state.products = rawProducts ? JSON.parse(rawProducts) : JSON.parse(JSON.stringify(INITIAL_PRODUCTS));
        if (!rawProducts) localStorage.setItem(STORAGE_KEYS.PRODUCTS, JSON.stringify(state.products));

        const rawOrders = localStorage.getItem(STORAGE_KEYS.ORDERS);
        state.orders = rawOrders ? JSON.parse(rawOrders) : JSON.parse(JSON.stringify(INITIAL_ORDERS));
        if (!rawOrders) localStorage.setItem(STORAGE_KEYS.ORDERS, JSON.stringify(state.orders));

        const rawCS = localStorage.getItem(STORAGE_KEYS.CS);
        state.csTickets = rawCS ? JSON.parse(rawCS) : JSON.parse(JSON.stringify(INITIAL_CS));
        if (!rawCS) localStorage.setItem(STORAGE_KEYS.CS, JSON.stringify(state.csTickets));

        const rawStaff = localStorage.getItem(STORAGE_KEYS.STAFF);
        state.staff = rawStaff ? JSON.parse(rawStaff) : JSON.parse(JSON.stringify(INITIAL_STAFF));
        if (!rawStaff) localStorage.setItem(STORAGE_KEYS.STAFF, JSON.stringify(state.staff));

        const rawSession = localStorage.getItem(STORAGE_KEYS.SESSION);
        state.session = rawSession ? JSON.parse(rawSession) : null;

        const rawCart = localStorage.getItem(STORAGE_KEYS.CART);
        state.cart = rawCart ? JSON.parse(rawCart) : [];

        const savedTheme = localStorage.getItem(STORAGE_KEYS.THEME);
        if (savedTheme === 'dark') {
          document.documentElement.classList.add('dark');
        } else {
          document.documentElement.classList.remove('dark');
        }
      } catch (err) {
        console.error('Failed to initialize storage:', err);
        state.products = JSON.parse(JSON.stringify(INITIAL_PRODUCTS));
        state.orders = JSON.parse(JSON.stringify(INITIAL_ORDERS));
        state.csTickets = JSON.parse(JSON.stringify(INITIAL_CS));
        state.staff = JSON.parse(JSON.stringify(INITIAL_STAFF));
      }
    }

    function saveProducts() {
      localStorage.setItem(STORAGE_KEYS.PRODUCTS, JSON.stringify(state.products));
      broadcastUpdate('PRODUCTS_UPDATED');
    }

    function saveOrders() {
      localStorage.setItem(STORAGE_KEYS.ORDERS, JSON.stringify(state.orders));
      broadcastUpdate('ORDERS_UPDATED');
    }

    function saveCS() {
      localStorage.setItem(STORAGE_KEYS.CS, JSON.stringify(state.csTickets));
      broadcastUpdate('CS_UPDATED');
    }

    function saveStaff() {
      localStorage.setItem(STORAGE_KEYS.STAFF, JSON.stringify(state.staff));
      broadcastUpdate('STAFF_UPDATED');
    }

    function saveSession() {
      if (state.session) {
        localStorage.setItem(STORAGE_KEYS.SESSION, JSON.stringify(state.session));
      } else {
        localStorage.removeItem(STORAGE_KEYS.SESSION);
      }
      broadcastUpdate('SESSION_UPDATED');
    }

    function saveCart() {
      localStorage.setItem(STORAGE_KEYS.CART, JSON.stringify(state.cart));
    }

    if (syncChannel) {
      syncChannel.onmessage = () => {
        loadData();
        updateHeaderRoleUI();
        renderAll();
        if (!document.getElementById('view-owner').classList.contains('hidden')) {
          renderOwnerDashboard();
        }
        if (!document.getElementById('view-staff').classList.contains('hidden')) {
          renderStaffDashboard();
        }
      };
    }

    window.addEventListener('storage', (e) => {
      if (Object.values(STORAGE_KEYS).includes(e.key)) {
        loadData();
        updateHeaderRoleUI();
        renderAll();
        if (!document.getElementById('view-owner').classList.contains('hidden')) {
          renderOwnerDashboard();
        }
        if (!document.getElementById('view-staff').classList.contains('hidden')) {
          renderStaffDashboard();
        }
      }
    });

    // ==================== THEME & HELPERS ====================
    function toggleTheme() {
      const isDark = document.documentElement.classList.toggle('dark');
      localStorage.setItem(STORAGE_KEYS.THEME, isDark ? 'dark' : 'light');
      lucide.createIcons();
    }

    function formatRupiah(amount) {
      return 'Rp ' + Number(amount || 0).toLocaleString('id-ID');
    }

    function getProductStudioSVG(type, angle = 0) {
      const accent = angle === 1 ? '#10B981' : angle === 2 ? '#6366F1' : '#FF5722';
      const transformAttr = angle === 1 ? 'transform="rotate(-6 60 60)"' : angle === 2 ? 'transform="scale(0.92) translate(5 5)"' : '';

      const shapes = {
        'shield-ban': `
          <ellipse cx="60" cy="96" rx="28" ry="6" fill="currentColor" fill-opacity="0.08"/>
          <g ${transformAttr}>
            <path d="M60 22L88 34V58C88 76 76 90 60 96C44 90 32 76 32 58V34L60 22Z" fill="currentColor" fill-opacity="0.1" stroke="currentColor" stroke-width="2.5"/>
            <circle cx="60" cy="57" r="13" stroke="${accent}" stroke-width="3"/>
            <line x1="51" y1="66" x2="69" y2="48" stroke="${accent}" stroke-width="3" stroke-linecap="round"/>
          </g>`,
        'sun': `
          <ellipse cx="60" cy="96" rx="26" ry="6" fill="currentColor" fill-opacity="0.08"/>
          <g ${transformAttr}>
            <circle cx="60" cy="56" r="18" fill="${accent}" fill-opacity="0.18" stroke="currentColor" stroke-width="2.5"/>
            <circle cx="60" cy="56" r="9" fill="${accent}"/>
            <path d="M60 26V32M60 80V86M30 56H36M84 56H90M39 35L43 39M77 73L81 77M81 35L77 39M43 73L39 77" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"/>
          </g>`,
        'terminal': `
          <ellipse cx="60" cy="96" rx="30" ry="6" fill="currentColor" fill-opacity="0.08"/>
          <g ${transformAttr}>
            <rect x="26" y="30" width="68" height="52" rx="12" fill="currentColor" fill-opacity="0.09" stroke="currentColor" stroke-width="2.5"/>
            <path d="M40 48L50 56L40 64" stroke="${accent}" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
            <line x1="56" y1="64" x2="74" y2="64" stroke="currentColor" stroke-width="3" stroke-linecap="round"/>
          </g>`,
        'zap': `
          <ellipse cx="60" cy="96" rx="26" ry="6" fill="currentColor" fill-opacity="0.08"/>
          <g ${transformAttr}>
            <rect x="32" y="26" width="56" height="60" rx="16" fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-width="2.5"/>
            <polygon points="62,36 46,58 58,58 55,76 74,52 61,52" fill="${accent}"/>
          </g>`,
        'layers': `
          <ellipse cx="60" cy="96" rx="30" ry="6" fill="currentColor" fill-opacity="0.08"/>
          <g ${transformAttr}>
            <polygon points="60,28 90,44 60,60 30,44" fill="${accent}" fill-opacity="0.2" stroke="currentColor" stroke-width="2.5" stroke-linejoin="round"/>
            <polyline points="30,58 60,74 90,58" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
            <polyline points="30,71 60,87 90,71" fill="none" stroke="${accent}" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
          </g>`,
        'pen-tool': `
          <ellipse cx="60" cy="96" rx="26" ry="6" fill="currentColor" fill-opacity="0.08"/>
          <g ${transformAttr}>
            <rect x="30" y="28" width="60" height="56" rx="16" fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-width="2.5"/>
            <circle cx="60" cy="56" r="14" stroke="${accent}" stroke-width="3"/>
            <circle cx="60" cy="56" r="4" fill="currentColor"/>
          </g>`,
        'crown': `
          <ellipse cx="60" cy="96" rx="30" ry="6" fill="currentColor" fill-opacity="0.08"/>
          <g ${transformAttr}>
            <path d="M30 72L26 40L46 54L60 32L74 54L94 40L90 72H30Z" fill="${accent}" fill-opacity="0.2" stroke="currentColor" stroke-width="2.5" stroke-linejoin="round"/>
            <rect x="30" y="76" width="60" height="7" rx="3.5" fill="currentColor"/>
          </g>`,
        'award': `
          <ellipse cx="60" cy="96" rx="26" ry="6" fill="currentColor" fill-opacity="0.08"/>
          <g ${transformAttr}>
            <circle cx="60" cy="48" r="20" fill="currentColor" fill-opacity="0.09" stroke="currentColor" stroke-width="2.5"/>
            <circle cx="60" cy="48" r="10" fill="${accent}"/>
            <path d="M48 65L42 86L60 78L78 86L72 65" stroke="currentColor" stroke-width="2.5" stroke-linejoin="round"/>
          </g>`,
        'sparkles': `
          <ellipse cx="60" cy="96" rx="26" ry="6" fill="currentColor" fill-opacity="0.08"/>
          <g ${transformAttr}>
            <path d="M60 26L67 48L89 55L67 62L60 84L53 62L31 55L53 48L60 26Z" fill="${accent}" fill-opacity="0.22" stroke="currentColor" stroke-width="2.5" stroke-linejoin="round"/>
          </g>`,
        'play-vip': `
          <ellipse cx="60" cy="96" rx="32" ry="6" fill="currentColor" fill-opacity="0.08"/>
          <g ${transformAttr}>
            <rect x="24" y="30" width="72" height="50" rx="14" fill="currentColor" fill-opacity="0.1" stroke="currentColor" stroke-width="2.5"/>
            <polygon points="53,44 73,55 53,66" fill="${accent}"/>
            <rect x="34" y="23" width="52" height="12" rx="6" fill="${accent}"/>
          </g>`,
        'film': `
          <ellipse cx="60" cy="96" rx="30" ry="6" fill="currentColor" fill-opacity="0.08"/>
          <g ${transformAttr}>
            <rect x="26" y="32" width="68" height="48" rx="12" fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-width="2.5"/>
            <polygon points="54,46 70,56 54,66" fill="currentColor"/>
            <circle cx="35" cy="42" r="2.5" fill="${accent}"/><circle cx="35" cy="56" r="2.5" fill="${accent}"/><circle cx="35" cy="70" r="2.5" fill="${accent}"/>
          </g>`,
        'infinity': `
          <ellipse cx="60" cy="96" rx="30" ry="6" fill="currentColor" fill-opacity="0.08"/>
          <g ${transformAttr}>
            <rect x="26" y="30" width="68" height="52" rx="14" fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-width="2.5"/>
            <path d="M46 56C46 50 52 48 56 52L64 60C68 64 74 62 74 56C74 50 68 48 64 52L56 60C52 64 46 62 46 56Z" stroke="${accent}" stroke-width="3.2" stroke-linecap="round"/>
          </g>`
      };

      const shape = shapes[type] || shapes['sparkles'];
      return `<svg viewBox="0 0 120 110" class="w-24 h-24 sm:w-28 sm:h-28 text-neutral-800 dark:text-neutral-100 transition-transform duration-300 group-hover:scale-105" fill="none">${shape}</svg>`;
    }

    // ==================== CATALOG & FILTERS ====================
    const CATEGORIES = ['All', 'MEMBER', 'JASA', 'OPEN PARTNER', 'APK NONTON FILM/BIOSKOP', 'BEST SELLER', 'DISKON'];

    function getFilteredProducts() {
      return state.products.filter(p => {
        if (state.activeCategory === 'BEST SELLER') {
          if (!p.isBestSeller && p.category !== 'BEST SELLER') return false;
        } else if (state.activeCategory === 'DISKON') {
          if (!p.originalPrice && p.category !== 'DISKON') return false;
        } else if (state.activeCategory !== 'All') {
          if (p.category !== state.activeCategory) return false;
        }

        if (state.searchQuery.trim() !== '') {
          const q = state.searchQuery.toLowerCase();
          const match = p.name.toLowerCase().includes(q) ||
                        p.sku.toLowerCase().includes(q) ||
                        p.category.toLowerCase().includes(q);
          if (!match) return false;
        }

        if (state.priceFilter === 'under10' && p.price >= 10000) return false;
        if (state.priceFilter === '10to15' && (p.price < 10000 || p.price > 15000)) return false;
        if (state.priceFilter === 'over15' && p.price <= 15000) return false;

        if (state.inStockOnly && p.stock <= 0) return false;

        return true;
      }).sort((a, b) => {
        if (state.sortBy === 'price-asc') return a.price - b.price;
        if (state.sortBy === 'price-desc') return b.price - a.price;
        if (state.sortBy === 'stock-desc') return b.stock - a.stock;
        return (b.isBestSeller ? 1 : 0) - (a.isBestSeller ? 1 : 0);
      });
    }

    function renderCategoryControls() {
      const topEl = document.getElementById('top-category-pills');
      const mobileEl = document.getElementById('mobile-category-pills');
      const sidebarEl = document.getElementById('sidebar-category-filters');

      const getCount = (cat) => {
        if (cat === 'All') return state.products.length;
        if (cat === 'BEST SELLER') return state.products.filter(p => p.isBestSeller || p.category === 'BEST SELLER').length;
        if (cat === 'DISKON') return state.products.filter(p => p.originalPrice || p.category === 'DISKON').length;
        return state.products.filter(p => p.category === cat).length;
      };

      const pillsHTML = CATEGORIES.map(cat => {
        const active = state.activeCategory === cat;
        const cls = active
          ? 'bg-neutral-900 text-white dark:bg-white dark:text-neutral-900 shadow-2xs'
          : 'bg-white/80 dark:bg-darkCard text-neutral-600 dark:text-neutral-300 hover:bg-neutral-100 dark:hover:bg-neutral-800';
        return `<button onclick="setCategory('${cat}')" class="px-3.5 py-2 rounded-full text-xs font-semibold whitespace-nowrap transition ${cls}">${cat === 'All' ? 'Semua' : cat}</button>`;
      }).join('');

      topEl.innerHTML = pillsHTML;
      mobileEl.innerHTML = pillsHTML;

      sidebarEl.innerHTML = CATEGORIES.map(cat => {
        const active = state.activeCategory === cat;
        const cls = active
          ? 'bg-neutral-900 text-white dark:bg-white dark:text-neutral-900 border-transparent'
          : 'bg-lightBg/70 dark:bg-darkBg text-neutral-700 dark:text-neutral-300 border-black/5 dark:border-white/5 hover:border-neutral-400';
        return `
          <button onclick="setCategory('${cat}')" class="px-3 py-1.5 rounded-full text-xs font-medium border transition flex items-center gap-1.5 ${cls}">
            <span>${cat === 'All' ? 'Semua' : cat}</span>
            <span class="opacity-60 text-[11px]">${getCount(cat)}</span>
          </button>
        `;
      }).join('');

      document.getElementById('count-under10').textContent = state.products.filter(p => p.price < 10000).length;
      document.getElementById('count-10to15').textContent = state.products.filter(p => p.price >= 10000 && p.price <= 15000).length;
      document.getElementById('count-over15').textContent = state.products.filter(p => p.price > 15000).length;
      document.getElementById('instock-total-count').textContent = state.products.filter(p => p.stock > 0).length;
    }

    function renderProductsGrid() {
      const grid = document.getElementById('products-grid');
      const emptyEl = document.getElementById('empty-products-state');
      const items = getFilteredProducts();

      document.getElementById('visible-products-count').textContent = items.length;
      document.getElementById('breadcrumb-category').textContent = state.activeCategory === 'All' ? 'Semua Kategori' : state.activeCategory;
      document.getElementById('hero-title').textContent = state.activeCategory === 'All' ? 'FAA Store Catalog' : state.activeCategory;

      if (items.length === 0) {
        grid.innerHTML = '';
        emptyEl.classList.remove('hidden');
        return;
      }

      emptyEl.classList.add('hidden');

      grid.innerHTML = items.map(product => {
        const outOfStock = product.stock <= 0;
        const priceText = product.priceLabel ? product.priceLabel : formatRupiah(product.price);

        return `
          <div class="group bg-white dark:bg-darkCard rounded-[28px] p-4 border border-black/5 dark:border-white/5 shadow-2xs hover:shadow-md transition-all flex flex-col justify-between ${outOfStock ? 'opacity-65' : ''}">
            <div>
              <div onclick="openProductDetail('${product.sku}')" class="cursor-pointer relative h-44 rounded-[22px] bg-lightCardInner/75 dark:bg-darkCardInner flex items-center justify-center mb-4 overflow-hidden">
                <span class="absolute top-3 left-3 px-2.5 py-0.5 rounded-full bg-white/85 dark:bg-black/45 text-[10px] font-mono font-semibold text-neutral-500 dark:text-neutral-400">
                  ${product.sku}
                </span>

                ${product.isBestSeller ? `
                  <span class="absolute top-3 right-3 px-2.5 py-0.5 rounded-full bg-accentOrange text-white text-[10px] font-bold uppercase tracking-wide">
                    BEST SELLER
                  </span>
                ` : product.originalPrice ? `
                  <span class="absolute top-3 right-3 px-2.5 py-0.5 rounded-full bg-emerald-600 text-white text-[10px] font-bold uppercase tracking-wide">
                    Promo
                  </span>
                ` : ''}

                ${getProductStudioSVG(product.visualType, 0)}

                <span class="absolute bottom-2.5 opacity-0 group-hover:opacity-100 transition-opacity px-3 py-1 rounded-full bg-white/95 dark:bg-neutral-900/95 text-[11px] font-semibold shadow-2xs">
                  Detail &amp; Spesifikasi
                </span>
              </div>

              <div onclick="openProductDetail('${product.sku}')" class="cursor-pointer">
                <p class="text-[10px] font-bold text-neutral-400 uppercase tracking-wider mb-0.5">${product.category}</p>
                <h3 class="font-bold text-base leading-snug group-hover:text-accentOrange transition-colors">${product.name}</h3>
                <p class="text-xs text-neutral-500 dark:text-neutral-400 line-clamp-1 mt-0.5">${product.subtitle}</p>
              </div>
            </div>

            <div class="pt-4 mt-3 flex items-center justify-between gap-2">
              <div>
                ${product.originalPrice ? `<span class="block text-[11px] line-through text-neutral-400 leading-none mb-0.5">${formatRupiah(product.originalPrice)}</span>` : ''}
                <div class="flex items-baseline gap-2">
                  <span class="text-sm sm:text-base font-extrabold text-neutral-900 dark:text-white">${priceText}</span>
                  ${outOfStock
                    ? `<span class="text-[11px] font-bold text-rose-500">Habis (0)</span>`
                    : `<span class="text-[11px] text-neutral-400">Stok: ${product.stock}</span>`
                  }
                </div>
              </div>

              ${outOfStock ? `
                <button disabled title="Stok Habis" class="w-10 h-10 rounded-full border border-neutral-300 dark:border-neutral-700 text-neutral-300 dark:text-neutral-600 flex items-center justify-center cursor-not-allowed shrink-0">
                  <i data-lucide="slash" class="w-4 h-4"></i>
                </button>
              ` : `
                <button onclick="quickAddCart('${product.sku}')" title="Tambah ke Bag" class="w-10 h-10 rounded-full bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 flex items-center justify-center hover:scale-110 active:scale-95 transition-transform shadow-2xs shrink-0">
                  <i data-lucide="plus" class="w-4 h-4"></i>
                </button>
              `}
            </div>
          </div>
        `;
      }).join('');

      lucide.createIcons();
    }

    function setCategory(cat) {
      state.activeCategory = cat;
      renderCategoryControls();
      renderProductsGrid();
    }

    function handleSearch(val) {
      state.searchQuery = val;
      const d = document.getElementById('search-input-desktop');
      const m = document.getElementById('search-input-mobile');
      if (d && d.value !== val) d.value = val;
      if (m && m.value !== val) m.value = val;
      renderProductsGrid();
    }

    function setPriceFilter(val) {
      state.priceFilter = val;
      renderProductsGrid();
    }

    function toggleInStockOnly(checked) {
      state.inStockOnly = checked;
      const d = document.getElementById('in-stock-toggle');
      const m = document.getElementById('mobile-instock-check');
      if (d) d.checked = checked;
      if (m) m.checked = checked;
      renderProductsGrid();
    }

    function handleSort(val) {
      state.sortBy = val;
      renderProductsGrid();
    }

    function resetFilters() {
      state.activeCategory = 'All';
      state.searchQuery = '';
      state.priceFilter = 'all';
      state.inStockOnly = false;
      state.sortBy = 'featured';
      handleSearch('');
      toggleInStockOnly(false);
      document.querySelectorAll('input[name="priceFilter"]').forEach(r => r.checked = (r.value === 'all'));
      renderCategoryControls();
      renderProductsGrid();
    }

    function toggleMobileFilter(show) {
      document.getElementById('mobile-filter-drawer').classList.toggle('hidden', !show);
    }

    // ==================== PRODUCT DETAIL MODAL ====================
    let detailAngle = 0;
    let detailVariantIdx = 0;

    function openProductDetail(sku) {
      const product = state.products.find(p => p.sku === sku);
      if (!product) return;
      detailAngle = 0;
      detailVariantIdx = 0;
      renderDetailModal(product);
      document.getElementById('product-detail-modal').classList.remove('hidden');
      lucide.createIcons();
    }

    function closeProductDetail() {
      document.getElementById('product-detail-modal').classList.add('hidden');
    }

    function setDetailAngle(sku, idx) {
      detailAngle = idx;
      const product = state.products.find(p => p.sku === sku);
      if (product) {
        renderDetailModal(product);
        lucide.createIcons();
      }
    }

    function setDetailVariant(sku, idx) {
      detailVariantIdx = idx;
      const product = state.products.find(p => p.sku === sku);
      if (product) {
        renderDetailModal(product);
        lucide.createIcons();
      }
    }

    function renderDetailModal(product) {
      const container = document.getElementById('product-detail-content');
      const outOfStock = product.stock <= 0;
      const activePrice = product.variants ? product.variants[detailVariantIdx].price : product.price;
      const variantSuffix = product.variants ? ` (${product.variants[detailVariantIdx].label})` : '';
      const angles = ['Sudut Depan', 'Sudut Miring', 'Detail Info'];

      container.innerHTML = `
        <button onclick="closeProductDetail()" class="absolute top-5 right-5 w-9 h-9 rounded-full bg-lightCardInner dark:bg-darkCardInner flex items-center justify-center hover:opacity-80">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 items-start">
          <div>
            <div class="h-56 sm:h-64 rounded-[24px] bg-lightCardInner/80 dark:bg-darkCardInner flex flex-col items-center justify-center relative mb-3">
              <span class="absolute top-3 left-3 px-2.5 py-1 rounded-full bg-white/85 dark:bg-black/45 text-[11px] font-mono font-bold">${product.sku}</span>
              ${getProductStudioSVG(product.visualType, detailAngle)}
              <span class="text-[11px] text-neutral-400 mt-2">${angles[detailAngle]}</span>
            </div>
            <div class="grid grid-cols-3 gap-2">
              ${[0, 1, 2].map(i => `
                <button onclick="setDetailAngle('${product.sku}', ${i})" class="py-2 px-2 rounded-2xl border text-[11px] font-semibold transition ${detailAngle === i ? 'border-neutral-900 dark:border-white bg-neutral-900/5 dark:bg-white/10' : 'border-black/5 dark:border-white/5 text-neutral-400'}">
                  ${angles[i]}
                </button>
              `).join('')}
            </div>
          </div>

          <div class="space-y-4">
            <div>
              <div class="flex items-center gap-2 mb-1">
                <span class="px-2.5 py-0.5 rounded-full bg-lightCardInner dark:bg-darkCardInner text-xs font-semibold">${product.category}</span>
                ${product.isBestSeller ? `<span class="px-2.5 py-0.5 rounded-full bg-accentOrange text-white text-[10px] font-bold uppercase">BEST SELLER</span>` : ''}
              </div>
              <h2 class="text-2xl font-extrabold leading-tight">${product.name}</h2>
              <p class="text-xs text-neutral-500 mt-1">${product.subtitle}</p>
            </div>

            <div class="p-3.5 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/5">
              <p class="text-[11px] text-neutral-400 uppercase font-semibold mb-0.5">Harga</p>
              <div class="flex items-baseline gap-2.5">
                ${product.originalPrice ? `<span class="text-sm line-through text-neutral-400">${formatRupiah(product.originalPrice)}</span>` : ''}
                <span class="text-2xl font-extrabold text-neutral-900 dark:text-white">${formatRupiah(activePrice)}</span>
              </div>
            </div>

            ${product.variants ? `
              <div>
                <p class="text-xs font-semibold mb-2">Pilih Kesulitan &amp; Detail:</p>
                <div class="flex flex-wrap gap-2">
                  ${product.variants.map((v, idx) => `
                    <button onclick="setDetailVariant('${product.sku}', ${idx})" class="px-3 py-1.5 rounded-full text-xs font-semibold border transition ${detailVariantIdx === idx ? 'bg-neutral-900 text-white dark:bg-white dark:text-neutral-900 border-transparent' : 'border-black/10 dark:border-white/10'}">
                      ${v.label}
                    </button>
                  `).join('')}
                </div>
              </div>
            ` : ''}

            <div>
              <p class="text-xs font-semibold uppercase tracking-wider text-neutral-400 mb-1.5">Spesifikasi, Keunggulan &amp; Info</p>
              <div class="text-xs text-neutral-600 dark:text-neutral-300 space-y-1.5 whitespace-pre-line leading-relaxed bg-lightBg/60 dark:bg-darkBg/60 p-3.5 rounded-2xl">
                ${product.specs}
              </div>
            </div>

            <div class="flex items-center justify-between text-xs pt-1">
              <span>Stok: ${outOfStock ? '<strong class="text-rose-500">Habis (0)</strong>' : `<strong class="text-emerald-600 dark:text-emerald-400">${product.stock} tersedia</strong>`}</span>
              <span class="text-neutral-400">Penjual: <strong>Fathan Azka A.</strong> (owner)</span>
            </div>

            <button
              ${outOfStock ? 'disabled' : ''}
              onclick="addToCart('${product.sku}', ${activePrice}, '${variantSuffix}'); closeProductDetail();"
              class="w-full py-3.5 px-5 rounded-full font-bold text-sm transition ${outOfStock ? 'bg-neutral-200 dark:bg-neutral-800 text-neutral-400 cursor-not-allowed' : 'bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 hover:opacity-90 shadow-2xs'}">
              ${outOfStock ? 'Stok Habis (0)' : `+ Tambah ke Bag (${formatRupiah(activePrice)})`}
            </button>
          </div>
        </div>
      `;
    }

    // ==================== CART & PAYMENT (QRIS, DANA, GOPAY) ====================
    function quickAddCart(sku) {
      const product = state.products.find(p => p.sku === sku);
      if (!product || product.stock <= 0) return;
      const price = product.variants ? product.variants[0].price : product.price;
      const suffix = product.variants ? ` (${product.variants[0].label})` : '';
      addToCart(sku, price, suffix);
    }

    function addToCart(sku, price, suffix = '') {
      const product = state.products.find(p => p.sku === sku);
      if (!product || product.stock <= 0) {
        showToast('Stok barang habis.');
        return;
      }

      const key = sku + suffix;
      const existing = state.cart.find(i => i.key === key);
      const totalSkuQty = state.cart.filter(i => i.sku === sku).reduce((s, x) => s + x.qty, 0);

      if (totalSkuQty + 1 > product.stock) {
        showToast(`Jumlah melebihi stok tersedia (${product.stock}).`);
        return;
      }

      if (existing) {
        existing.qty += 1;
      } else {
        state.cart.push({
          key,
          sku: product.sku,
          name: product.name + suffix,
          price,
          qty: 1
        });
      }

      saveCart();
      updateCartUI();
      showToast(`"${product.name}${suffix}" ditambahkan ke Bag.`);
    }

    function updateCartQty(key, delta) {
      const idx = state.cart.findIndex(i => i.key === key);
      if (idx === -1) return;
      const item = state.cart[idx];
      const prod = state.products.find(p => p.sku === item.sku);

      if (delta > 0) {
        const totalSkuQty = state.cart.filter(i => i.sku === item.sku).reduce((s, x) => s + x.qty, 0);
        if (prod && totalSkuQty + 1 > prod.stock) {
          showToast(`Stok tersedia hanya ${prod.stock}.`);
          return;
        }
        item.qty += 1;
      } else {
        item.qty -= 1;
        if (item.qty <= 0) state.cart.splice(idx, 1);
      }

      saveCart();
      updateCartUI();
    }

    function toggleCartDrawer(show) {
      document.getElementById('cart-drawer').classList.toggle('hidden', !show);
      if (show) {
        updateCartUI();
        selectPaymentMethod(state.selectedPayment);
      }
    }

    function updateCartUI() {
      const totalQty = state.cart.reduce((s, i) => s + i.qty, 0);
      const subtotal = state.cart.reduce((s, i) => s + (i.price * i.qty), 0);

      document.getElementById('cart-count-badge').textContent = totalQty;
      document.getElementById('drawer-cart-count').textContent = totalQty;
      document.getElementById('cart-subtotal-text').textContent = formatRupiah(subtotal);

      const container = document.getElementById('cart-items-container');
      const footer = document.getElementById('cart-checkout-footer');

      if (state.cart.length === 0) {
        footer.classList.add('hidden');
        container.innerHTML = `
          <div class="h-full flex flex-col items-center justify-center text-center py-12">
            <div class="w-14 h-14 rounded-full bg-lightCardInner dark:bg-darkCardInner flex items-center justify-center mb-3">
              <i data-lucide="shopping-bag" class="w-6 h-6 text-neutral-400"></i>
            </div>
            <p class="font-bold text-sm">Bag masih kosong</p>
            <p class="text-xs text-neutral-400 mt-1">Klik tombol <strong>+</strong> pada produk untuk menambahkan item.</p>
          </div>
        `;
      } else {
        footer.classList.remove('hidden');
        container.innerHTML = state.cart.map(item => `
          <div class="p-3.5 rounded-2xl bg-lightBg dark:bg-darkBg flex items-center justify-between gap-3">
            <div class="min-w-0">
              <span class="text-[10px] font-mono text-neutral-400">${item.sku}</span>
              <h4 class="text-sm font-bold truncate">${item.name}</h4>
              <p class="text-xs font-semibold text-accentOrange">${formatRupiah(item.price)}</p>
            </div>
            <div class="flex items-center gap-2 shrink-0">
              <button onclick="updateCartQty('${item.key}', -1)" class="w-7 h-7 rounded-full bg-white dark:bg-darkCard flex items-center justify-center text-xs font-bold shadow-2xs">-</button>
              <span class="text-xs font-bold w-4 text-center">${item.qty}</span>
              <button onclick="updateCartQty('${item.key}', 1)" class="w-7 h-7 rounded-full bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 flex items-center justify-center text-xs font-bold">+</button>
            </div>
          </div>
        `).join('');
      }
      lucide.createIcons();
    }

    function selectPaymentMethod(method) {
      state.selectedPayment = method;
      ['QRIS', 'DANA', 'GOPAY'].forEach(m => {
        const btn = document.getElementById(`pay-tab-${m}`);
        if (!btn) return;
        if (m === method) {
          btn.className = 'py-2.5 px-2 rounded-2xl border-2 border-neutral-900 dark:border-white bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 text-xs font-extrabold transition';
        } else {
          btn.className = 'py-2.5 px-2 rounded-2xl border border-black/10 dark:border-white/10 bg-lightBg dark:bg-darkBg text-xs font-bold transition';
        }
      });
      renderPaymentMethodBox();
    }

    function renderPaymentMethodBox() {
      const box = document.getElementById('payment-method-box');
      if (!box) return;
      const method = state.selectedPayment;

      if (method === 'QRIS') {
        box.innerHTML = `
          <div class="flex flex-col items-center text-center gap-2">
            <div class="bg-white text-neutral-900 p-3 rounded-2xl border border-black/10">
              <svg viewBox="0 0 110 110" class="w-28 h-28 mx-auto" fill="none">
                <rect x="6" y="6" width="28" height="28" rx="4" stroke="#111" stroke-width="4"/>
                <rect x="14" y="14" width="12" height="12" fill="#111"/>
                <rect x="76" y="6" width="28" height="28" rx="4" stroke="#111" stroke-width="4"/>
                <rect x="84" y="14" width="12" height="12" fill="#111"/>
                <rect x="6" y="76" width="28" height="28" rx="4" stroke="#111" stroke-width="4"/>
                <rect x="14" y="84" width="12" height="12" fill="#111"/>
                <rect x="44" y="10" width="8" height="8" fill="#111"/>
                <rect x="56" y="18" width="8" height="14" fill="#111"/>
                <rect x="44" y="28" width="10" height="8" fill="#111"/>
                <rect x="10" y="44" width="14" height="8" fill="#111"/>
                <rect x="30" y="44" width="8" height="16" fill="#111"/>
                <rect x="46" y="44" width="18" height="18" rx="3" fill="#FF5722"/>
                <rect x="72" y="44" width="12" height="8" fill="#111"/>
                <rect x="92" y="44" width="12" height="14" fill="#111"/>
                <rect x="44" y="70" width="12" height="8" fill="#111"/>
                <rect x="64" y="70" width="8" height="20" fill="#111"/>
                <rect x="78" y="76" width="10" height="10" fill="#111"/>
                <rect x="94" y="72" width="10" height="32" fill="#111"/>
                <rect x="44" y="88" width="14" height="16" fill="#111"/>
              </svg>
              <p class="text-[10px] font-extrabold mt-1">QRIS — FAA STORE</p>
            </div>
            <span class="text-[11px] text-neutral-500">Scan QRIS di atas atau konfirmasi pembayaran.</span>
          </div>
        `;
      } else {
        const waText = encodeURIComponent(`Halo Owner FAA Store (Fathan Azka A.), saya ingin membayar menggunakan ${method} ke nomor ${OWNER_WA}.`);
        box.innerHTML = `
          <div class="space-y-1.5">
            <p class="font-extrabold text-sm">Pembayaran ${method} → WhatsApp</p>
            <p class="text-neutral-600 dark:text-neutral-300">Dialihkan ke nomor WhatsApp: <strong class="font-mono">${OWNER_WA}</strong></p>
            <a href="https://wa.me/${OWNER_WA}?text=${waText}" target="_blank" class="inline-block mt-1 px-3 py-1.5 rounded-full bg-emerald-600 text-white font-bold text-[11px]">
              Buka WhatsApp ${OWNER_WA} →
            </a>
          </div>
        `;
      }
    }

    function processCheckout() {
      if (state.cart.length === 0) return;
      const custName = document.getElementById('checkout-customer-name').value.trim();
      const custNote = document.getElementById('checkout-customer-note').value.trim();

      if (!custName) {
        showToast('Mohon isi Nama Pembeli terlebih dahulu.');
        document.getElementById('checkout-customer-name').focus();
        return;
      }

      const subtotal = state.cart.reduce((s, i) => s + (i.price * i.qty), 0);
      const orderId = 'ORD-' + Math.floor(1000 + Math.random() * 9000);
      const method = state.selectedPayment;

      const newOrder = {
        id: orderId,
        customerName: custName,
        note: custNote || '-',
        items: JSON.parse(JSON.stringify(state.cart)),
        total: subtotal,
        paymentMethod: method,
        status: method === 'QRIS' ? 'Menunggu Konfirmasi QRIS' : 'Dialihkan ke WA',
        createdAt: new Date().toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' })
      };

      // Deduct available stock
      newOrder.items.forEach(item => {
        const prod = state.products.find(p => p.sku === item.sku);
        if (prod) prod.stock = Math.max(0, prod.stock - item.qty);
      });

      state.orders.unshift(newOrder);
      state.cart = [];
      saveCart();
      saveProducts();
      saveOrders();
      updateCartUI();
      renderAll();
      toggleCartDrawer(false);

      if (method === 'DANA' || method === 'GOPAY') {
        const lines = newOrder.items.map(i => `- ${i.name} [${i.sku}] x${i.qty} = ${formatRupiah(i.price * i.qty)}`).join('\n');
        const msg = `Halo Owner *FAA Store* (Fathan Azka A.), pembayaran via *${method}*:\n\nOrder ID: *${orderId}*\nPembeli: *${custName}*\nItem:\n${lines}\nTotal: *${formatRupiah(subtotal)}*\nCatatan: ${newOrder.note}`;
        window.open(`https://wa.me/${OWNER_WA}?text=${encodeURIComponent(msg)}`, '_blank');
        showToast(`Order ${orderId} dibuat & dialihkan ke WhatsApp ${OWNER_WA}!`);
      } else {
        showToast(`Order ${orderId} via QRIS berhasil diproses!`);
      }
    }

    // ==================== AUTHENTICATION (OWNER & KARYAWAN) ====================
    function openAuthModal(defaultTab = 'login') {
      switchAuthTab(defaultTab === 'staff-register' ? 'register' : 'login');
      document.getElementById('auth-modal').classList.remove('hidden');
      lucide.createIcons();
    }

    function closeAuthModal() {
      document.getElementById('auth-modal').classList.add('hidden');
    }

    function switchAuthTab(tab) {
      const loginForm = document.getElementById('auth-login-form');
      const regForm = document.getElementById('auth-register-form');
      const btnLogin = document.getElementById('auth-tab-login');
      const btnReg = document.getElementById('auth-tab-register');

      if (tab === 'login') {
        loginForm.classList.remove('hidden');
        regForm.classList.add('hidden');
        btnLogin.className = 'py-2 rounded-full bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 text-xs font-bold transition';
        btnReg.className = 'py-2 rounded-full text-neutral-600 dark:text-neutral-400 text-xs font-bold transition';
      } else {
        loginForm.classList.add('hidden');
        regForm.classList.remove('hidden');
        btnReg.className = 'py-2 rounded-full bg-emerald-600 text-white text-xs font-bold transition';
        btnLogin.className = 'py-2 rounded-full text-neutral-600 dark:text-neutral-400 text-xs font-bold transition';
      }
    }

    function handleLoginSubmit(e) {
      e.preventDefault();
      const email = document.getElementById('login-email').value.trim().toLowerCase();
      const password = document.getElementById('login-password').value;

      // Owner auto-routing when email fathan.azka411@gmail.com + password 270411
      if (email === OWNER_EMAIL) {
        if (password !== OWNER_PASSWORD) {
          showToast('Password Owner salah!');
          return;
        }
        state.session = {
          role: 'owner',
          name: 'Fathan Azka A.',
          email: OWNER_EMAIL
        };
        saveSession();
        updateHeaderRoleUI();
        closeAuthModal();
        e.target.reset();
        switchView('owner');
        showToast('Login Owner berhasil! Otomatis dialihkan ke panel Owner.');
        return;
      }

      // Karyawan login
      const staffMember = state.staff.find(s => s.email.toLowerCase() === email);
      if (!staffMember) {
        showToast('Email karyawan belum terdaftar. Pilih "Karyawan → Daftar".');
        return;
      }
      if (staffMember.password !== password) {
        showToast('Password karyawan salah.');
        return;
      }

      staffMember.isOnline = true;
      staffMember.lastSeen = 'Online sekarang';
      saveStaff();

      state.session = {
        role: 'staff',
        id: staffMember.id,
        name: staffMember.name,
        email: staffMember.email
      };
      saveSession();
      updateHeaderRoleUI();
      closeAuthModal();
      e.target.reset();
      switchView('staff');
      showToast(`Login Karyawan berhasil (${staffMember.name}). Status: Online.`);
    }

    function handleStaffRegisterSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('reg-staff-name').value.trim();
      const email = document.getElementById('reg-staff-email').value.trim().toLowerCase();
      const password = document.getElementById('reg-staff-password').value;

      if (email === OWNER_EMAIL) {
        showToast('Email tersebut khusus Owner. Silakan gunakan tab Masuk.');
        switchAuthTab('login');
        return;
      }

      if (state.staff.some(s => s.email.toLowerCase() === email)) {
        showToast('Email karyawan sudah terdaftar. Silakan Masuk.');
        switchAuthTab('login');
        return;
      }

      const newStaff = {
        id: 'staff-' + Date.now(),
        name,
        email,
        password,
        isOnline: true,
        csHandled: 0,
        lastSeen: 'Online sekarang'
      };

      state.staff.push(newStaff);
      saveStaff();

      state.session = {
        role: 'staff',
        id: newStaff.id,
        name: newStaff.name,
        email: newStaff.email
      };
      saveSession();
      updateHeaderRoleUI();
      closeAuthModal();
      e.target.reset();
      switchView('staff');
      showToast(`Karyawan "${name}" terdaftar & dialihkan ke tampilan Karyawan.`);
    }

    function logoutSession() {
      if (state.session && state.session.role === 'staff') {
        const staffMember = state.staff.find(s => s.id === state.session.id);
        if (staffMember) {
          staffMember.isOnline = false;
          staffMember.lastSeen = 'Offline • Baru saja keluar';
          saveStaff();
        }
      }
      state.session = null;
      saveSession();
      updateHeaderRoleUI();
      switchView('catalog');
      showToast('Sesi berakhir.');
    }

    function updateHeaderRoleUI() {
      const container = document.getElementById('header-role-actions');
      const badge = document.getElementById('session-status-badge');

      if (!state.session) {
        badge.textContent = 'Etalase Publik';
        container.innerHTML = `
          <button onclick="openAuthModal('owner')" class="h-10 px-3.5 rounded-full bg-white dark:bg-darkCard border border-black/5 dark:border-white/10 flex items-center gap-1.5 text-xs font-bold hover:bg-neutral-100 dark:hover:bg-neutral-800 transition shadow-2xs">
            <i data-lucide="shield-check" class="w-4 h-4"></i>
            <span class="hidden sm:inline">Owner / Karyawan</span>
          </button>
        `;
      } else if (state.session.role === 'owner') {
        badge.textContent = `Owner: ${state.session.email}`;
        container.innerHTML = `
          <button onclick="switchView('owner')" class="h-10 px-3.5 rounded-full bg-accentOrange text-white flex items-center gap-1.5 text-xs font-extrabold hover:opacity-90 transition shadow-2xs">
            <i data-lucide="layout-dashboard" class="w-4 h-4"></i>
            <span>Owner Panel</span>
          </button>
        `;
      } else {
        badge.textContent = `Karyawan Online: ${state.session.name}`;
        container.innerHTML = `
          <button onclick="switchView('staff')" class="h-10 px-3.5 rounded-full bg-emerald-600 text-white flex items-center gap-1.5 text-xs font-extrabold hover:opacity-90 transition shadow-2xs">
            <i data-lucide="briefcase" class="w-4 h-4"></i>
            <span>Tampilan Karyawan</span>
          </button>
        `;
      }
      lucide.createIcons();
    }

    // ==================== VIEW SWITCHING ====================
    function switchView(viewName) {
      document.getElementById('view-catalog').classList.add('hidden');
      document.getElementById('view-owner').classList.add('hidden');
      document.getElementById('view-staff').classList.add('hidden');

      if (viewName === 'owner') {
        if (!state.session || state.session.role !== 'owner') {
          openAuthModal('owner');
          document.getElementById('view-catalog').classList.remove('hidden');
          return;
        }
        document.getElementById('view-owner').classList.remove('hidden');
        renderOwnerDashboard();
      } else if (viewName === 'staff') {
        if (!state.session || state.session.role !== 'staff') {
          openAuthModal('login');
          document.getElementById('view-catalog').classList.remove('hidden');
          return;
        }
        document.getElementById('view-staff').classList.remove('hidden');
        renderStaffDashboard();
      } else {
        document.getElementById('view-catalog').classList.remove('hidden');
        renderAll();
      }

      window.scrollTo({ top: 0, behavior: 'smooth' });
      lucide.createIcons();
    }

    // ==================== OWNER DASHBOARD ====================
    function switchOwnerTab(tab) {
      ['products', 'orders', 'staff', 'cs'].forEach(t => {
        document.getElementById(`owner-tab-${t}`).classList.add('hidden');
        const btn = document.getElementById(`owner-tab-btn-${t}`);
        btn.className = 'px-5 py-2.5 rounded-full bg-white dark:bg-darkCard text-neutral-700 dark:text-neutral-300 text-xs sm:text-sm font-semibold transition';
      });
      document.getElementById(`owner-tab-${tab}`).classList.remove('hidden');
      document.getElementById(`owner-tab-btn-${tab}`).className = 'px-5 py-2.5 rounded-full bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 text-xs sm:text-sm font-semibold transition';
    }

    function renderOwnerDashboard() {
      document.getElementById('owner-kpi-products').textContent = state.products.length;
      document.getElementById('owner-kpi-outofstock').textContent = state.products.filter(p => p.stock === 0).length;
      document.getElementById('owner-kpi-orders').textContent = state.orders.length;
      document.getElementById('owner-kpi-staff-online').textContent = `${state.staff.filter(s => s.isOnline).length}/${state.staff.length}`;

      // Products Stock & Restock Table (supports adding any desired stock when stock reaches 0)
      const prodTbody = document.getElementById('owner-products-tbody');
      prodTbody.innerHTML = state.products.map(p => `
        <tr class="hover:bg-lightBg/50 dark:hover:bg-darkBg/50">
          <td class="py-3.5 px-2 font-mono text-xs text-neutral-500">${p.sku}</td>
          <td class="py-3.5 px-2 font-bold">${p.name}</td>
          <td class="py-3.5 px-2"><span class="px-2.5 py-0.5 rounded-full bg-lightCardInner dark:bg-darkCardInner text-xs font-semibold">${p.category}</span></td>
          <td class="py-3.5 px-2 font-semibold">${formatRupiah(p.price)}</td>
          <td class="py-3.5 px-2">
            <div class="flex flex-wrap items-center gap-1.5">
              <button onclick="ownerChangeStock('${p.sku}', -1)" class="w-7 h-7 rounded-full bg-lightCardInner dark:bg-darkCardInner font-bold hover:opacity-80">-</button>
              <input type="number" min="0" value="${p.stock}" id="owner-stock-input-${p.sku}" onchange="ownerSetStockValue('${p.sku}', this.value)" class="w-16 text-center py-1 rounded-xl bg-lightBg dark:bg-darkBg border border-black/10 dark:border-white/10 font-bold text-sm ${p.stock === 0 ? 'text-rose-500 border-rose-500' : ''}">
              <button onclick="ownerChangeStock('${p.sku}', 1)" class="w-7 h-7 rounded-full bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 font-bold hover:opacity-80">+</button>
              ${p.stock === 0 ? `<button onclick="ownerFocusRestock('${p.sku}')" class="px-2.5 py-1 rounded-full bg-emerald-600 text-white text-[11px] font-bold">Tambah Stok</button>` : ''}
            </div>
          </td>
          <td class="py-3.5 px-2 text-right">
            <button onclick="ownerDeleteProduct('${p.sku}')" class="px-3 py-1.5 rounded-full bg-rose-500/10 text-rose-600 dark:text-rose-400 text-xs font-semibold hover:bg-rose-500/20 transition">
              Hapus
            </button>
          </td>
        </tr>
      `).join('');

      // Orders Table (Owner can cancel orders)
      const ordTbody = document.getElementById('owner-orders-tbody');
      ordTbody.innerHTML = state.orders.length === 0
        ? `<tr><td colspan="7" class="py-8 text-center text-neutral-400">Belum ada orderan.</td></tr>`
        : state.orders.map(o => {
          const canceled = o.status === 'Dibatalkan';
          const done = o.status === 'Selesai';
          return `
            <tr class="hover:bg-lightBg/50 dark:hover:bg-darkBg/50">
              <td class="py-3.5 px-2 font-mono font-bold text-xs">${o.id}<span class="block text-[10px] font-sans font-normal text-neutral-400">${o.createdAt}</span></td>
              <td class="py-3.5 px-2 font-semibold">${o.customerName}<span class="block text-[11px] font-normal text-neutral-400">${o.note}</span></td>
              <td class="py-3.5 px-2 text-xs">${o.items.map(i => `${i.name} (x${i.qty})`).join('<br>')}</td>
              <td class="py-3.5 px-2"><span class="px-2.5 py-0.5 rounded-full bg-lightCardInner dark:bg-darkCardInner text-xs font-semibold">${o.paymentMethod}</span></td>
              <td class="py-3.5 px-2 font-bold">${formatRupiah(o.total)}</td>
              <td class="py-3.5 px-2">
                <span class="px-2.5 py-1 rounded-full text-xs font-bold ${canceled ? 'bg-rose-500/10 text-rose-500' : done ? 'bg-emerald-500/10 text-emerald-600' : 'bg-amber-500/10 text-amber-600'}">
                  ${o.status}
                </span>
              </td>
              <td class="py-3.5 px-2 text-right space-x-1">
                ${!canceled && !done ? `<button onclick="ownerMarkDone('${o.id}')" class="px-3 py-1.5 rounded-full bg-emerald-600 text-white text-xs font-semibold">Selesai</button>` : ''}
                ${!canceled ? `<button onclick="ownerCancelOrder('${o.id}')" class="px-3 py-1.5 rounded-full bg-rose-600 text-white text-xs font-semibold hover:bg-rose-700">Cancel Order</button>` : `<span class="text-xs text-neutral-400">Dibatalkan</span>`}
              </td>
            </tr>
          `;
        }).join('');

      // Staff Online/Offline Monitoring
      const staffGrid = document.getElementById('owner-staff-grid');
      staffGrid.innerHTML = state.staff.map(s => `
        <div class="p-5 rounded-3xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/5 flex items-center justify-between gap-3">
          <div>
            <h4 class="font-bold text-sm">${s.name}</h4>
            <p class="text-xs font-mono text-neutral-400">${s.email}</p>
            <p class="text-[11px] text-neutral-500 mt-1">Bantuan CS Ditanggapi: <strong>${s.csHandled}</strong> • ${s.lastSeen}</p>
          </div>
          ${s.isOnline ? `
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-500/15 text-emerald-600 dark:text-emerald-400 text-xs font-bold shrink-0">
              <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span> Online
            </span>
          ` : `
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-neutral-200 dark:bg-neutral-800 text-neutral-500 text-xs font-bold shrink-0">
              <span class="w-2 h-2 rounded-full bg-neutral-400"></span> Offline
            </span>
          `}
        </div>
      `).join('');

      // CS Tickets in Owner View
      const ownerCS = document.getElementById('owner-cs-list');
      ownerCS.innerHTML = state.csTickets.map(t => `
        <div class="p-4 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/5">
          <div class="flex items-center justify-between text-xs text-neutral-400 mb-1">
            <span><strong class="text-neutral-800 dark:text-neutral-200">${t.senderName}</strong> • ${t.topic}</span>
            <span>${t.createdAt}</span>
          </div>
          <p class="text-sm mb-2">"${t.message}"</p>
          ${t.reply ? `<p class="text-xs text-emerald-600 dark:text-emerald-400"><strong>Balasan (${t.repliedBy}):</strong> ${t.reply}</p>` : `<span class="text-[11px] text-amber-500 font-semibold">Menunggu balasan</span>`}
        </div>
      `).join('');
    }

    function ownerFocusRestock(sku) {
      const input = document.getElementById(`owner-stock-input-${sku}`);
      if (input) {
        input.focus();
        input.select();
      }
    }

    function ownerChangeStock(sku, delta) {
      const prod = state.products.find(p => p.sku === sku);
      if (!prod) return;
      prod.stock = Math.max(0, Number(prod.stock || 0) + delta);
      saveProducts();
      renderOwnerDashboard();
      renderAll();
    }

    function ownerSetStockValue(sku, val) {
      const prod = state.products.find(p => p.sku === sku);
      if (!prod) return;
      const num = parseInt(val, 10);
      prod.stock = isNaN(num) || num < 0 ? 0 : num;
      saveProducts();
      renderOwnerDashboard();
      renderAll();
      showToast(`Stok ${prod.name} diperbarui menjadi ${prod.stock}.`);
    }

    function handleOwnerAddProduct(e) {
      e.preventDefault();
      const name = document.getElementById('owner-new-name').value.trim();
      const sku = document.getElementById('owner-new-sku').value.trim().toUpperCase();
      const category = document.getElementById('owner-new-category').value;
      const price = parseInt(document.getElementById('owner-new-price').value, 10);
      const stock = parseInt(document.getElementById('owner-new-stock').value, 10);
      const origRaw = parseInt(document.getElementById('owner-new-orig-price').value, 10);
      const specs = document.getElementById('owner-new-specs').value.trim();

      if (state.products.some(p => p.sku === sku)) {
        showToast('Kode/SKU sudah digunakan!');
        return;
      }

      const newItem = {
        sku,
        name,
        category,
        price,
        originalPrice: (!isNaN(origRaw) && origRaw > price) ? origRaw : null,
        stock: isNaN(stock) || stock < 0 ? 0 : stock,
        isBestSeller: category === 'BEST SELLER',
        subtitle: `${category} • FAA Store`,
        specs: `• ${specs}\n• Penjual: Fathan Azka A. (owner)`,
        visualType: category === 'MEMBER' ? 'sun' : category === 'JASA' ? 'zap' : category === 'OPEN PARTNER' ? 'crown' : 'film'
      };

      state.products.unshift(newItem);
      saveProducts();
      e.target.reset();
      renderOwnerDashboard();
      renderAll();
      showToast(`Barang baru "${name}" berhasil ditambahkan!`);
    }

    function ownerDeleteProduct(sku) {
      const idx = state.products.findIndex(p => p.sku === sku);
      if (idx === -1) return;
      const removed = state.products.splice(idx, 1)[0];
      saveProducts();
      renderOwnerDashboard();
      renderAll();
      showToast(`Barang "${removed.name}" dihapus dari katalog.`);
    }

    function ownerCancelOrder(orderId) {
      const order = state.orders.find(o => o.id === orderId);
      if (!order || order.status === 'Dibatalkan') return;
      order.status = 'Dibatalkan';
      order.items.forEach(item => {
        const prod = state.products.find(p => p.sku === item.sku);
        if (prod) prod.stock += item.qty;
      });
      saveOrders();
      saveProducts();
      renderOwnerDashboard();
      renderAll();
      showToast(`Orderan ${orderId} di-cancel & stok dikembalikan.`);
    }

    function ownerMarkDone(orderId) {
      const order = state.orders.find(o => o.id === orderId);
      if (!order) return;
      order.status = 'Selesai';
      saveOrders();
      renderOwnerDashboard();
      showToast(`Orderan ${orderId} ditandai Selesai.`);
    }

    // ==================== KARYAWAN (RESTRICTED) DASHBOARD ====================
    function renderStaffDashboard() {
      if (!state.session) return;
      document.getElementById('staff-panel-greeting').textContent = `Halo, ${state.session.name}`;

      // Orders Monitor (Read-Only)
      const ordList = document.getElementById('staff-orders-list');
      ordList.innerHTML = state.orders.length === 0
        ? `<p class="text-xs text-neutral-400">Belum ada orderan.</p>`
        : state.orders.map(o => `
          <div class="p-4 rounded-2xl bg-lightBg dark:bg-darkBg flex flex-col sm:flex-row sm:items-center justify-between gap-2">
            <div>
              <div class="flex items-center gap-2">
                <span class="font-mono font-bold text-xs">${o.id}</span>
                <span class="text-xs font-bold">• ${o.customerName}</span>
                <span class="px-2 py-0.5 rounded-full bg-white dark:bg-darkCard text-[10px] font-semibold">${o.paymentMethod}</span>
              </div>
              <p class="text-xs text-neutral-500 mt-1">${o.items.map(i => `${i.name} (x${i.qty})`).join(', ')}</p>
            </div>
            <div class="flex items-center justify-between sm:justify-end gap-3">
              <span class="font-bold text-sm">${formatRupiah(o.total)}</span>
              <span class="px-2.5 py-1 rounded-full text-[11px] font-bold ${o.status === 'Dibatalkan' ? 'bg-rose-500/10 text-rose-500' : 'bg-emerald-500/10 text-emerald-600'}">${o.status}</span>
            </div>
          </div>
        `).join('');

      // Stock Availability Monitor (Read-Only)
      const stockList = document.getElementById('staff-stock-list');
      stockList.innerHTML = state.products.map(p => `
        <div class="p-3 rounded-2xl bg-lightBg dark:bg-darkBg flex items-center justify-between text-xs">
          <div class="truncate pr-2">
            <span class="font-mono text-[10px] text-neutral-400 block">${p.sku}</span>
            <span class="font-bold">${p.name}</span>
          </div>
          <span class="px-2.5 py-1 rounded-full font-bold shrink-0 ${p.stock === 0 ? 'bg-rose-500/10 text-rose-500' : 'bg-emerald-500/10 text-emerald-600'}">
            ${p.stock === 0 ? 'Habis (0)' : `Stok: ${p.stock}`}
          </span>
        </div>
      `).join('');

      // Customer Help / Critique Replies
      const csList = document.getElementById('staff-cs-list');
      csList.innerHTML = state.csTickets.map(t => `
        <div class="p-4 rounded-2xl bg-lightBg dark:bg-darkBg border border-black/5 dark:border-white/5 space-y-2">
          <div class="flex items-center justify-between text-[11px] text-neutral-400">
            <strong class="text-neutral-800 dark:text-neutral-200">${t.senderName}</strong>
            <span>${t.createdAt}</span>
          </div>
          <span class="inline-block px-2 py-0.5 rounded-full bg-white dark:bg-darkCard text-[10px] font-semibold">${t.topic}</span>
          <p class="text-xs leading-relaxed">"${t.message}"</p>
          ${t.reply ? `
            <div class="p-2.5 rounded-xl bg-emerald-500/10 text-[11px] text-emerald-700 dark:text-emerald-300">
              <strong>Balasan (${t.repliedBy}):</strong> ${t.reply}
            </div>
          ` : `
            <form onsubmit="handleStaffReplyCS(event, '${t.id}')" class="flex gap-1.5 pt-1">
              <input type="text" id="staff-reply-${t.id}" required placeholder="Tulis balasan bantuan customer..." class="flex-1 px-3 py-1.5 rounded-xl bg-white dark:bg-darkCard border border-black/10 dark:border-white/10 text-xs focus:outline-none">
              <button type="submit" class="px-3 py-1.5 rounded-xl bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 text-xs font-bold">Balas</button>
            </form>
          `}
        </div>
      `).join('');
    }

    function handleStaffReplyCS(e, ticketId) {
      e.preventDefault();
      const input = document.getElementById(`staff-reply-${ticketId}`);
      const text = input.value.trim();
      if (!text) return;

      const ticket = state.csTickets.find(t => t.id === ticketId);
      if (ticket) {
        ticket.reply = text;
        ticket.repliedBy = `${state.session.name} (Karyawan)`;
        saveCS();

        const staffRec = state.staff.find(s => s.id === state.session.id);
        if (staffRec) {
          staffRec.csHandled += 1;
          saveStaff();
        }

        renderStaffDashboard();
        showToast('Balasan bantuan customer berhasil dikirim.');
      }
    }

    // ==================== CS & CRITIQUE MODAL ====================
    function openCSModal() {
      document.getElementById('cs-modal').classList.remove('hidden');
      lucide.createIcons();
    }

    function closeCSModal() {
      document.getElementById('cs-modal').classList.add('hidden');
    }

    function handleSubmitCS(e) {
      e.preventDefault();
      const senderName = document.getElementById('cs-name').value.trim();
      const topic = document.getElementById('cs-topic').value;
      const message = document.getElementById('cs-message').value.trim();

      const ticket = {
        id: 'CS-' + Math.floor(100 + Math.random() * 900),
        senderName,
        topic,
        message,
        reply: '',
        repliedBy: '',
        createdAt: new Date().toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' })
      };

      state.csTickets.unshift(ticket);
      saveCS();

      const subject = `[FAA Store CS - ${topic}] dari ${senderName}`;
      const body = `Halo CS FAA Store,\n\nNama: ${senderName}\nTopik: ${topic}\n\nKritik / Pesan:\n${message}`;
      const mailtoUrl = `mailto:${CS_EMAIL}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;

      e.target.reset();
      closeCSModal();
      showToast(`Pesan tersimpan & dialihkan ke ${CS_EMAIL}`);
      window.location.href = mailtoUrl;
    }

    // ==================== TOAST & BOOT ====================
    function showToast(msg) {
      const container = document.getElementById('toast-container');
      const el = document.createElement('div');
      el.className = 'pointer-events-auto bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 px-4 py-3 rounded-2xl shadow-xl text-xs sm:text-sm font-medium flex items-center justify-between gap-3 animate-fade-in';
      el.innerHTML = `
        <span>${msg}</span>
        <button onclick="this.parentElement.remove()" class="opacity-60 hover:opacity-100 text-xs font-bold">✕</button>
      `;
      container.appendChild(el);
      setTimeout(() => {
        if (el.parentElement) el.remove();
      }, 4000);
    }

    function renderAll() {
      renderCategoryControls();
      renderProductsGrid();
      updateCartUI();
      renderPaymentMethodBox();
      lucide.createIcons();
    }

    window.onload = function () {
      loadData();
      updateHeaderRoleUI();
      // Always start on catalog view without auto-opening login modal
      document.getElementById('view-catalog').classList.remove('hidden');
      document.getElementById('view-owner').classList.add('hidden');
      document.getElementById('view-staff').classList.add('hidden');
      renderAll();
    };
  </script>
</body>
</html>
