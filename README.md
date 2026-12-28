<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Vận Tải Xuân Thắng Đà Nẵng - Thuê Xe Tải Chở Đồ & Chuyển Trọ Trọn Gói</title>
  <meta name="description" content="Vận tải Xuân Thắng Đà Nẵng - Dịch vụ thuê xe tải chở đồ 500kg, 1 tấn, 1.5 tấn, 2 tấn, chuyển trọ trọn gói A-Z, chuyển phòng trọ sinh viên giá rẻ, chuyển nhà chung cư, bốc xếp tháo lắp. Hotline: 0705.437.437." />

  <!-- Meta Thumbnail chia sẻ link bằng Logo Vận Tải Xuân Thắng -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="vantaixuanthang.com" />
  <meta property="og:title" content="Vận Tải Xuân Thắng Đà Nẵng | Thuê Xe Tải & Chuyển Trọ Trọn Gói" />
  <meta property="og:description" content="Chuyên cho thuê xe tải chở đồ, chuyển trọ trọn gói A-Z, chuyển nhà, chuyển văn phòng, bốc xếp tại Đà Nẵng. Hotline/Zalo: 0705.437.437" />
  <meta property="og:url" content="https://vantaixuanthang.com" />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1Ftc-_7N6zrTDzSqcFvUpY-lcgW5Wy-T3" />
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1Ftc-_7N6zrTDzSqcFvUpY-lcgW5Wy-T3" />
  <meta property="og:image:width" content="600" />
  <meta property="og:image:height" content="600" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Vận Tải Xuân Thắng Đà Nẵng - 0705.437.437" />
  <meta name="twitter:description" content="Thuê xe tải chở đồ & chuyển trọ trọn gói giá rẻ tại Đà Nẵng." />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1Ftc-_7N6zrTDzSqcFvUpY-lcgW5Wy-T3" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1Ftc-_7N6zrTDzSqcFvUpY-lcgW5Wy-T3" />

  <!-- Font Inter & Tailwind CSS & Font Awesome -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />
  <script src="https://cdn.tailwindcss.com"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              DEFAULT: '#0B3D91',
              dark: '#072A66',
              light: '#1754B8',
              soft: '#EEF4FF',
            },
            accent: {
              DEFAULT: '#E65100',
              hover: '#CC4600',
              light: '#FFF3E0',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Biến màu đồng bộ theo tông màu thương hiệu logo - dễ chỉnh lại trên Flatsome Theme Options */
    :root {
      --fs-primary: #0B3D91;
      --fs-primary-dark: #072A66;
      --fs-accent: #E65100;
      --fs-text: #333333;
      --fs-product-title: #334862;
      --fs-border: #e5e7eb;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      max-width: 100%;
      overflow-x: hidden;
    }

    body {
      font-family: 'Inter', sans-serif;
      color: var(--fs-text);
      background-color: #f8fafc;
      margin: 0;
      padding: 0;
      max-width: 100%;
      overflow-x: hidden;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang chuẩn 98% màn hình trên máy tính, không tràn viền không lệch phải */
    .fs-container {
      width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 1024px) {
      .fs-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Tiêu đề Section chuẩn Flatsome (Section Title) */
    .fs-section-title {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #e2e8f0;
      margin-bottom: 18px;
      padding-bottom: 8px;
    }

    .fs-section-title h2 {
      position: relative;
      font-size: 15px;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--fs-primary);
      letter-spacing: 0.02em;
      margin: 0;
      padding-right: 12px;
    }

    .fs-section-title h2::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -10px;
      width: 100%;
      height: 2px;
      background-color: var(--fs-accent);
    }

    @media (min-width: 768px) {
      .fs-section-title h2 {
        font-size: 17px;
      }
    }

    /* Menu danh mục 1 hàng gọn trên máy tính - không xuống dòng trong tên danh mục */
    .desktop-nav-list {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 4px 18px;
      list-style: none;
      margin: 0;
      padding: 0;
    }

    .desktop-nav-item {
      position: relative;
      flex-shrink: 0;
    }

    .desktop-nav-link {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      white-space: nowrap;
      font-size: 12.5px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.02em;
      color: #ffffff;
      padding: 11px 6px;
      text-decoration: none;
      transition: color 0.2s ease;
    }

    .desktop-nav-link:hover {
      color: #ffd180;
    }

    /* Dropdown menu chuẩn Flatsome */
    .desktop-dropdown {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 260px;
      background: #ffffff;
      border: 1px solid #e2e8f0;
      border-top: 3px solid var(--fs-accent);
      border-radius: 0 0 8px 8px;
      box-shadow: 0 10px 25px rgba(11, 61, 145, 0.14);
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
      z-index: 60;
      padding: 6px 0;
    }

    .desktop-nav-item:hover .desktop-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .desktop-dropdown a {
      display: block;
      padding: 8px 16px;
      font-size: 13px;
      font-weight: 500;
      color: #334155;
      white-space: nowrap;
      text-decoration: none;
      transition: background 0.15s ease, color 0.15s ease;
    }

    .desktop-dropdown a:hover {
      background: #EEF4FF;
      color: var(--fs-primary);
    }

    /* Thanh danh mục cuộn ngang gọn trên điện thoại */
    .mobile-cat-scroll {
      display: flex;
      overflow-x: auto;
      -webkit-overflow-scrolling: touch;
      scrollbar-width: none;
      gap: 6px;
    }
    .mobile-cat-scroll::-webkit-scrollbar {
      display: none;
    }

    /* Banner Slider chuẩn kích thước: Mobile 300x250 | Desktop tỷ lệ 1920x1000 */
    .banner-outer {
      width: 100%;
      display: flex;
      justify-content: center;
    }

    .banner-viewport {
      position: relative;
      width: 300px;
      max-width: 100%;
      height: 250px;
      overflow: hidden;
      border-radius: 10px;
      background-color: #061b40;
      box-shadow: 0 8px 24px rgba(7, 42, 102, 0.18);
    }

    @media (min-width: 360px) and (max-width: 767px) {
      /* Giữ đúng tỷ lệ 300x250 và đủ rộng đẹp mắt trên điện thoại */
      .banner-viewport {
        width: 100%;
        height: auto;
        aspect-ratio: 300 / 250;
        min-height: 250px;
      }
    }

    @media (min-width: 768px) {
      /* Đúng tỷ lệ 1920 x 1000 px trên máy tính */
      .banner-viewport {
        width: 100%;
        height: auto;
        aspect-ratio: 1920 / 1000;
        max-height: 1000px;
        border-radius: 12px;
      }
    }

    .banner-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
      will-change: transform;
    }

    .banner-slide {
      position: relative;
      min-width: 100%;
      width: 100%;
      height: 100%;
      overflow: hidden;
      display: flex;
      align-items: center;
      background-color: #061b40;
    }

    /* Nền banner đậm giúp chữ luôn rõ nét tuyệt đối */
    .banner-bg-overlay-1 {
      background: linear-gradient(100deg, rgba(5, 22, 56, 0.96) 0%, rgba(11, 52, 122, 0.90) 58%, rgba(7, 30, 74, 0.84) 100%);
    }

    .banner-bg-overlay-2 {
      background: linear-gradient(100deg, rgba(16, 26, 52, 0.96) 0%, rgba(11, 61, 145, 0.90) 56%, rgba(130, 44, 0, 0.82) 100%);
    }

    /* Vùng an toàn bên trong banner: chữ & hình cách xa viền banner */
    .banner-safe-zone {
      position: relative;
      z-index: 10;
      width: 100%;
      height: 100%;
      padding: 20px 24px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    @media (min-width: 768px) {
      .banner-safe-zone {
        padding: 5% 7%;
        gap: 4%;
      }
    }

    /* Thẻ sản phẩm / dịch vụ chuẩn Flatsome */
    .fs-product-card {
      background: #ffffff;
      border: 1px solid #e6eaf0;
      border-radius: 8px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      height: 100%;
      transition: box-shadow 0.22s ease, transform 0.22s ease;
    }

    .fs-product-card:hover {
      box-shadow: 0 8px 20px rgba(11, 61, 145, 0.12);
      transform: translateY(-2px);
    }

    .fs-product-thumb {
      position: relative;
      width: 100%;
      aspect-ratio: 4 / 3;
      background: #f1f5f9;
      overflow: hidden;
    }

    .fs-product-thumb img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.35s ease;
    }

    .fs-product-card:hover .fs-product-thumb img {
      transform: scale(1.04);
    }

    /* Vòng tròn % giảm giá góc trái bên trên chuẩn Flatsome */
    .fs-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 5;
      width: 40px;
      height: 40px;
      border-radius: 9999px;
      background-color: var(--fs-accent);
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
      line-height: 1;
    }

    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn, không thiếu chữ */
    .fs-product-name {
      font-size: 13px;
      line-height: 1.4;
      font-weight: 600;
      color: var(--fs-product-title);
      margin: 0 0 6px 0;
      word-break: break-word;
      overflow-wrap: anywhere;
    }

    @media (min-width: 768px) {
      .fs-product-name {
        font-size: 13.5px;
      }
    }

    .fs-price-old {
      font-size: 11.5px;
      color: #8c96a4;
      text-decoration: line-through;
      margin-right: 5px;
      white-space: nowrap;
    }

    .fs-price-new {
      font-size: 13.5px;
      font-weight: 700;
      color: #d63031;
      white-space: nowrap;
    }

    /* Hiệu ứng sóng cho nút liên hệ nổi */
    @keyframes pulseRing {
      0% { box-shadow: 0 0 0 0 rgba(230, 81, 0, 0.55); }
      70% { box-shadow: 0 0 0 12px rgba(230, 81, 0, 0); }
      100% { box-shadow: 0 0 0 0 rgba(230, 81, 0, 0); }
    }
    .hotline-pulse {
      animation: pulseRing 2s infinite;
    }

    /* Chừa khoảng trống đáy trên điện thoại cho thanh liên hệ nhanh */
    @media (max-width: 767px) {
      body {
        padding-bottom: 62px;
      }
    }
  </style>
</head>
<body>

  <!-- ================= HEADER 2 HÀNG CHUẨN FLATSOME ================= -->
  <header class="sticky top-0 z-50 bg-white shadow-sm w-full">
    <!-- HÀNG TRÊN: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (KHÔNG có nút gọi ngay tránh tràn viền) -->
    <div class="border-b border-slate-200 bg-white">
      <div class="fs-container py-2.5 flex items-center justify-between gap-2 md:gap-6">
        <!-- Trái: Nút Menu Mobile + Logo gọn nhỏ -->
        <div class="flex items-center gap-2 shrink-0">
          <button
            id="mobileMenuBtn"
            type="button"
            aria-label="Mở danh mục"
            class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand hover:bg-brand-soft transition"
          >
            <i class="fa-solid fa-bars text-base"></i>
          </button>

          <a href="#trang-chu" class="flex items-center gap-2 no-underline shrink-0">
            <img
              src="https://lh3.googleusercontent.com/d/1Ftc-_7N6zrTDzSqcFvUpY-lcgW5Wy-T3"
              data-gdrive="1Ftc-_7N6zrTDzSqcFvUpY-lcgW5Wy-T3"
              data-label="Xuan Thang"
              onerror="handleDriveImgError(this)"
              alt="Logo Vận tải Xuân Thắng"
              class="h-9 sm:h-10 md:h-11 w-auto max-w-[115px] md:max-w-[140px] object-contain rounded"
            />
            <div class="hidden sm:flex flex-col leading-tight">
              <span class="text-xs md:text-sm font-extrabold text-brand tracking-tight uppercase">Vận Tải Xuân Thắng</span>
              <span class="text-[11px] text-slate-500 font-medium">vantaixuanthang.com</span>
            </div>
          </a>
        </div>

        <!-- Giữa: Thanh tìm kiếm chuẩn Flatsome (Desktop) -->
        <div class="hidden md:flex flex-1 max-w-xl mx-2">
          <form onsubmit="handleSearch(event, 'desktopSearchInput')" class="w-full relative flex items-center">
            <input
              id="desktopSearchInput"
              type="text"
              placeholder="Tìm dịch vụ: thuê xe 500kg, 1 tấn, chuyển trọ sinh viên..."
              class="w-full h-10 pl-4 pr-12 text-xs md:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand focus:bg-white transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 w-8 h-8 rounded-full bg-brand text-white hover:bg-brand-dark flex items-center justify-center transition"
            >
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </form>
        </div>

        <!-- Phải: Nút tìm kiếm nhỏ trên Mobile + Giỏ dịch vụ (Giỏ hàng chuẩn Flatsome) -->
        <div class="flex items-center gap-2 shrink-0">
          <button
            type="button"
            onclick="toggleMobileSearch()"
            aria-label="Tìm kiếm dịch vụ"
            class="md:hidden inline-flex items-center justify-center w-9 h-9 rounded-full bg-slate-100 text-slate-700 hover:bg-brand-soft hover:text-brand transition"
          >
            <i class="fa-solid fa-magnifying-glass text-sm"></i>
          </button>

          <button
            type="button"
            onclick="openCartModal()"
            class="inline-flex items-center gap-2 px-3 py-2 rounded-full border border-slate-200 hover:border-brand bg-slate-50 hover:bg-brand-soft text-slate-800 transition"
          >
            <span class="hidden sm:inline text-xs font-semibold text-slate-700">Giỏ dịch vụ</span>
            <span class="relative inline-flex items-center justify-center text-brand">
              <i class="fa-solid fa-cart-shopping text-base"></i>
              <span
                id="cartCountBadge"
                class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full bg-accent text-white text-[10px] font-bold flex items-center justify-center"
              >0</span>
            </span>
          </button>
        </div>
      </div>

      <!-- Ô tìm kiếm mở rộng trên Mobile -->
      <div id="mobileSearchBar" class="hidden md:hidden border-t border-slate-100 px-3 py-2 bg-slate-50">
        <form onsubmit="handleSearch(event, 'mobileSearchInput')" class="relative flex items-center">
          <input
            id="mobileSearchInput"
            type="text"
            placeholder="Tìm xe tải, chuyển trọ, bốc xếp..."
            class="w-full h-9 pl-3.5 pr-10 text-xs bg-white border border-slate-300 rounded-full focus:outline-none focus:border-brand"
          />
          <button
            type="submit"
            aria-label="Tìm"
            class="absolute right-1 w-7 h-7 rounded-full bg-brand text-white flex items-center justify-center"
          >
            <i class="fa-solid fa-magnifying-glass text-[11px]"></i>
          </button>
        </form>
      </div>
    </div>

    <!-- HÀNG DƯỚI: Danh mục điều hướng chuẩn Flatsome (Desktop 1 hàng gọn, Mobile thanh cuộn mượt) -->
    <nav class="bg-brand w-full" aria-label="Danh mục chính">
      <!-- Desktop Menu -->
      <div class="fs-container hidden lg:block">
        <ul class="desktop-nav-list">
          <li class="desktop-nav-item">
            <a href="#trang-chu" class="desktop-nav-link">TRANG CHỦ</a>
          </li>

          <li class="desktop-nav-item">
            <a href="#dich-vu" class="desktop-nav-link">
              DỊCH VỤ <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="desktop-dropdown">
              <a href="#dich-vu" onclick="filterServices('all')">Tất cả dịch vụ vận tải</a>
              <a href="#dich-vu" onclick="filterServices('xe-tai')">Thuê xe tải chở đồ</a>
              <a href="#dich-vu" onclick="filterServices('chuyen-tro')">Chuyển trọ trọn gói (A-Z)</a>
              <a href="#dich-vu" onclick="filterServices('chuyen-tro')">Chuyển phòng trọ sinh viên (Giá rẻ)</a>
              <a href="#dich-vu" onclick="filterServices('chuyen-nha')">Chuyển nhà / Căn hộ chung cư</a>
              <a href="#dich-vu" onclick="filterServices('van-phong')">Chuyển văn phòng nhỏ</a>
              <a href="#dich-vu" onclick="filterServices('boc-xep')">Dịch vụ bốc xếp / Tháo lắp nội thất</a>
            </div>
          </li>

          <li class="desktop-nav-item">
            <a href="#bang-gia" class="desktop-nav-link">
              BẢNG GIÁ <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="desktop-dropdown">
              <a href="#bang-gia" onclick="switchPriceTab('tab-xe')">Bảng giá thuê xe theo tải trọng</a>
              <a href="#bang-gia" onclick="switchPriceTab('tab-tron-goi')">Bảng giá gói chuyển trọ trọn gói</a>
              <a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi')">Phụ phí (chờ, đi tỉnh, lên lầu)</a>
            </div>
          </li>

          <li class="desktop-nav-item">
            <a href="#quy-trinh" class="desktop-nav-link">QUY TRÌNH</a>
          </li>

          <li class="desktop-nav-item">
            <a href="#tin-tuc" class="desktop-nav-link">TIN TỨC</a>
          </li>

          <li class="desktop-nav-item">
            <a href="#bao-gia-nhanh" class="desktop-nav-link">YÊU CẦU BÁO GIÁ</a>
          </li>

          <li class="desktop-nav-item">
            <a href="#lien-he" class="desktop-nav-link">LIÊN HỆ</a>
          </li>
        </ul>
      </div>

      <!-- Mobile Quick Category Strip (Nhỏ gọn, 1 hàng không xuống dòng tên danh mục) -->
      <div class="lg:hidden px-2.5 py-2">
        <div class="mobile-cat-scroll">
          <a href="#trang-chu" class="shrink-0 whitespace-nowrap px-3 py-1.5 rounded-full bg-white/15 text-white text-[11px] font-bold uppercase">Trang chủ</a>
          <a href="#dich-vu" class="shrink-0 whitespace-nowrap px-3 py-1.5 rounded-full bg-white/10 text-white text-[11px] font-bold uppercase">Dịch vụ</a>
          <a href="#bang-gia" class="shrink-0 whitespace-nowrap px-3 py-1.5 rounded-full bg-white/10 text-white text-[11px] font-bold uppercase">Bảng giá</a>
          <a href="#quy-trinh" class="shrink-0 whitespace-nowrap px-3 py-1.5 rounded-full bg-white/10 text-white text-[11px] font-bold uppercase">Quy trình</a>
          <a href="#tin-tuc" class="shrink-0 whitespace-nowrap px-3 py-1.5 rounded-full bg-white/10 text-white text-[11px] font-bold uppercase">Tin tức</a>
          <a href="#lien-he" class="shrink-0 whitespace-nowrap px-3 py-1.5 rounded-full bg-white/10 text-white text-[11px] font-bold uppercase">Liên hệ</a>
        </div>
      </div>
    </nav>
  </header>

  <!-- ================= MOBILE SIDEBAR DRAWER ================= -->
  <div id="mobileDrawerOverlay" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="closeMobileMenu()"></div>
  <aside id="mobileDrawer" class="fixed top-0 left-0 h-full w-72 max-w-[85vw] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 overflow-y-auto">
    <div class="flex items-center justify-between px-4 py-3.5 bg-brand text-white">
      <span class="font-bold text-sm uppercase tracking-wide">Danh mục Xuân Thắng</span>
      <button type="button" onclick="closeMobileMenu()" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>
    <div class="p-3 space-y-1 text-sm">
      <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-soft">TRANG CHỦ</a>

      <div class="border-t border-slate-100 pt-1">
        <a href="#dich-vu" onclick="closeMobileMenu()" class="block px-3 py-2 rounded-lg font-bold text-brand">DỊCH VỤ</a>
        <div class="pl-4 space-y-1 text-xs text-slate-600">
          <a href="#dich-vu" onclick="filterServices('xe-tai'); closeMobileMenu();" class="block py-1.5 hover:text-brand">• Thuê xe tải chở đồ</a>
          <a href="#dich-vu" onclick="filterServices('chuyen-tro'); closeMobileMenu();" class="block py-1.5 hover:text-brand">• Chuyển trọ trọn gói (A-Z)</a>
          <a href="#dich-vu" onclick="filterServices('chuyen-tro'); closeMobileMenu();" class="block py-1.5 hover:text-brand">• Chuyển phòng trọ sinh viên (Giá rẻ)</a>
          <a href="#dich-vu" onclick="filterServices('chuyen-nha'); closeMobileMenu();" class="block py-1.5 hover:text-brand">• Chuyển nhà / Căn hộ chung cư</a>
          <a href="#dich-vu" onclick="filterServices('van-phong'); closeMobileMenu();" class="block py-1.5 hover:text-brand">• Chuyển văn phòng nhỏ</a>
          <a href="#dich-vu" onclick="filterServices('boc-xep'); closeMobileMenu();" class="block py-1.5 hover:text-brand">• Dịch vụ bốc xếp / Tháo lắp nội thất</a>
        </div>
      </div>

      <div class="border-t border-slate-100 pt-1">
        <a href="#bang-gia" onclick="closeMobileMenu()" class="block px-3 py-2 rounded-lg font-bold text-brand">BẢNG GIÁ</a>
        <div class="pl-4 space-y-1 text-xs text-slate-600">
          <a href="#bang-gia" onclick="switchPriceTab('tab-xe'); closeMobileMenu();" class="block py-1.5 hover:text-brand">• Giá thuê xe theo tải trọng</a>
          <a href="#bang-gia" onclick="switchPriceTab('tab-tron-goi'); closeMobileMenu();" class="block py-1.5 hover:text-brand">• Giá gói chuyển trọ trọn gói</a>
          <a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi'); closeMobileMenu();" class="block py-1.5 hover:text-brand">• Phụ phí (chờ, đi tỉnh, lên lầu)</a>
        </div>
      </div>

      <a href="#quy-trinh" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-soft border-t border-slate-100">QUY TRÌNH ĐẶT XE</a>
      <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-soft">TIN TỨC</a>
      <a href="#bao-gia-nhanh" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-soft">YÊU CẦU BÁO GIÁ</a>
      <a href="#lien-he" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-soft">LIÊN HỆ</a>
    </div>
  </aside>

  <!-- ================= MAIN CONTENT ================= -->
  <main id="trang-chu" class="w-full">

    <!-- SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY) -->
    <!-- Desktop: 1920x1000 ratio | Mobile: 300x250 | Nền đậm rõ chữ, chữ & ảnh cách xa viền -->
    <section class="fs-container pt-3 pb-5 md:pt-4 md:pb-7">
      <div class="banner-outer">
        <div id="heroSlider" class="banner-viewport">
          <div id="bannerTrack" class="banner-track">

            <!-- BANNER 1 -->
            <div class="banner-slide">
              <img
                src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                data-gdrive="1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                data-label="Thue Xe Tai Da Nang"
                onerror="handleDriveImgError(this)"
                alt="Thuê xe tải chở đồ Đà Nẵng Xuân Thắng"
                class="absolute inset-0 w-full h-full object-cover opacity-35"
              />
              <div class="absolute inset-0 banner-bg-overlay-1"></div>

              <div class="banner-safe-zone">
                <!-- Nội dung chữ nổi bật, cách xa viền, không bị cắt trên cả điện thoại và máy tính -->
                <div class="w-full md:w-[58%] text-white flex flex-col justify-center">
                  <p class="text-[10px] sm:text-xs md:text-base font-bold uppercase tracking-wider text-amber-300 mb-1.5 md:mb-3">
                    Vận Tải Xuân Thắng • Đà Nẵng
                  </p>
                  <h1 class="text-[15px] sm:text-lg md:text-3xl lg:text-5xl font-extrabold leading-snug md:leading-tight text-white mb-2 md:mb-4">
                    THUÊ XE TẢI CHỞ ĐỒ &amp; CHUYỂN TRỌ TRỌN GÓI A-Z
                  </h1>
                  <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-slate-100 leading-relaxed mb-3 md:mb-6">
                    Xe 500kg – 2 tấn đời mới, có mặt sau 15 phút. Ưu đãi giảm giá cho sinh viên &amp; đặt lịch sớm.
                  </p>
                  <div class="flex flex-wrap items-center gap-2 md:gap-3">
                    <a
                      href="#bao-gia-nhanh"
                      class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-accent hover:bg-accent-hover text-white text-[11px] md:text-sm lg:text-base font-bold shadow-md transition"
                    >
                      Nhận báo giá ngay <i class="fa-solid fa-arrow-right text-[10px] md:text-xs"></i>
                    </a>
                    <a
                      href="#bang-gia"
                      class="inline-flex items-center px-3 py-1.5 md:px-5 md:py-3 rounded-lg border border-white/60 bg-white/10 hover:bg-white/20 text-white text-[11px] md:text-sm lg:text-base font-semibold transition"
                    >
                      Xem bảng giá
                    </a>
                  </div>
                </div>

                <!-- Hình ảnh thực tế nằm gọn hoàn toàn bên trong banner (hiển thị đẹp trên máy tính & tablet) -->
                <div class="hidden md:flex w-[38%] h-[74%] items-center justify-center">
                  <div class="w-full h-full rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-slate-900/40">
                    <img
                      src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                      data-gdrive="1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                      data-label="Xe Tai Xuan Thang"
                      onerror="handleDriveImgError(this)"
                      alt="Đội xe tải chở đồ Xuân Thắng"
                      class="w-full h-full object-cover"
                    />
                  </div>
                </div>
              </div>
            </div>

            <!-- BANNER 2 -->
            <div class="banner-slide">
              <img
                src="https://lh3.googleusercontent.com/d/1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n"
                data-gdrive="1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n"
                data-label="Chuyen Nha Chung Cu"
                onerror="handleDriveImgError(this)"
                alt="Chuyển nhà chung cư Đà Nẵng Xuân Thắng"
                class="absolute inset-0 w-full h-full object-cover opacity-35"
              />
              <div class="absolute inset-0 banner-bg-overlay-2"></div>

              <div class="banner-safe-zone">
                <div class="w-full md:w-[58%] text-white flex flex-col justify-center">
                  <p class="text-[10px] sm:text-xs md:text-base font-bold uppercase tracking-wider text-amber-300 mb-1.5 md:mb-3">
                    Bến Xe Trung Tâm Đà Nẵng • 0705.437.437
                  </p>
                  <h2 class="text-[15px] sm:text-lg md:text-3xl lg:text-5xl font-extrabold leading-snug md:leading-tight text-white mb-2 md:mb-4">
                    CHUYỂN NHÀ, CHUNG CƯ &amp; BỐC XẾP AN TOÀN 24/7
                  </h2>
                  <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-slate-100 leading-relaxed mb-3 md:mb-6">
                    Đóng gói cẩn thận, tháo lắp giường tủ điều hòa chuyên nghiệp. Cam kết giá minh bạch, không phát sinh.
                  </p>
                  <div class="flex flex-wrap items-center gap-2 md:gap-3">
                    <a
                      href="#dich-vu"
                      class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-accent hover:bg-accent-hover text-white text-[11px] md:text-sm lg:text-base font-bold shadow-md transition"
                    >
                      Khám phá dịch vụ <i class="fa-solid fa-truck-fast text-[10px] md:text-xs"></i>
                    </a>
                    <a
                      href="tel:0705437437"
                      class="inline-flex items-center gap-1.5 px-3 py-1.5 md:px-5 md:py-3 rounded-lg border border-white/60 bg-white/10 hover:bg-white/20 text-white text-[11px] md:text-sm lg:text-base font-semibold transition"
                    >
                      0705.437.437
                    </a>
                  </div>
                </div>

                <div class="hidden md:flex w-[38%] h-[74%] items-center justify-center">
                  <div class="w-full h-full rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-slate-900/40">
                    <img
                      src="https://lh3.googleusercontent.com/d/1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n"
                      data-gdrive="1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n"
                      data-label="Chuyen Nha Tron Goi"
                      onerror="handleDriveImgError(this)"
                      alt="Dịch vụ chuyển nhà căn hộ Xuân Thắng"
                      class="w-full h-full object-cover"
                    />
                  </div>
                </div>
              </div>
            </div>

          </div>

          <!-- Nút chuyển slide trái/phải gọn gàng -->
          <button
            type="button"
            onclick="prevSlide()"
            aria-label="Banner trước"
            class="hidden md:flex absolute left-3 top-1/2 -translate-y-1/2 z-20 w-9 h-9 rounded-full bg-black/35 hover:bg-black/60 text-white items-center justify-center transition"
          >
            <i class="fa-solid fa-chevron-left text-sm"></i>
          </button>
          <button
            type="button"
            onclick="nextSlide()"
            aria-label="Banner tiếp theo"
            class="hidden md:flex absolute right-3 top-1/2 -translate-y-1/2 z-20 w-9 h-9 rounded-full bg-black/35 hover:bg-black/60 text-white items-center justify-center transition"
          >
            <i class="fa-solid fa-chevron-right text-sm"></i>
          </button>

          <!-- Chấm chỉ báo 2 banner -->
          <div class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" onclick="goToSlide(0)" id="dot-0" aria-label="Banner 1" class="w-6 h-1.5 rounded-full bg-amber-400 transition-all"></button>
            <button type="button" onclick="goToSlide(1)" id="dot-1" aria-label="Banner 2" class="w-2 h-1.5 rounded-full bg-white/55 transition-all"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- SECTION 2: DANH MỤC DỊCH VỤ CHÍNH (2 CỘT TRÊN MOBILE, 3-6 CỘT TRÊN DESKTOP - CHUẨN FLATSOME) -->
    <section id="dich-vu" class="fs-container py-5 md:py-7">
      <div class="fs-section-title">
        <h2>Dịch vụ vận tải Xuân Thắng</h2>
        <div class="hidden sm:flex items-center gap-1.5 flex-wrap">
          <button type="button" onclick="filterServices('all')" class="filter-btn active-filter px-3 py-1 rounded text-xs font-semibold bg-brand text-white transition">Tất cả</button>
          <button type="button" onclick="filterServices('xe-tai')" class="filter-btn px-3 py-1 rounded text-xs font-semibold bg-slate-200 text-slate-700 hover:bg-brand-soft transition">Thuê xe tải</button>
          <button type="button" onclick="filterServices('chuyen-tro')" class="filter-btn px-3 py-1 rounded text-xs font-semibold bg-slate-200 text-slate-700 hover:bg-brand-soft transition">Chuyển trọ</button>
          <button type="button" onclick="filterServices('chuyen-nha')" class="filter-btn px-3 py-1 rounded text-xs font-semibold bg-slate-200 text-slate-700 hover:bg-brand-soft transition">Nhà &amp; Văn phòng</button>
          <button type="button" onclick="filterServices('boc-xep')" class="filter-btn px-3 py-1 rounded text-xs font-semibold bg-slate-200 text-slate-700 hover:bg-brand-soft transition">Bốc xếp</button>
        </div>
      </div>

      <!-- Kết quả lọc tìm kiếm nếu có -->
      <div id="searchResultNotice" class="hidden mb-4 px-3.5 py-2.5 rounded-lg bg-brand-soft border border-blue-200 flex items-center justify-between text-xs text-brand">
        <span id="searchResultText"></span>
        <button type="button" onclick="clearSearch()" class="font-bold underline ml-2">Xem tất cả</button>
      </div>

      <!-- Lưới sản phẩm dịch vụ: 2 cột trên điện thoại, 3 cột trên máy tính -->
      <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-3 gap-2.5 md:gap-5">
        <!-- Render động bằng JavaScript từ dữ liệu thực tế & ảnh Google Drive -->
      </div>
    </section>

    <!-- SECTION 3: GÓI THUÊ XE TẢI THEO TẢI TRỌNG (CHUẨN FLATSOME PRODUCT GRID) -->
    <section class="fs-container py-5 md:py-7">
      <div class="fs-section-title">
        <h2>Thuê xe tải chở đồ theo tải trọng</h2>
        <a href="#bang-gia" class="text-xs font-semibold text-brand hover:text-accent whitespace-nowrap">Xem chi tiết <i class="fa-solid fa-angle-right"></i></a>
      </div>

      <div id="trucksGrid" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 md:gap-4">
        <!-- Render động 4 loại xe phổ biến: 500kg, 1 tấn, 1.5 tấn, 2 tấn -->
      </div>
    </section>

    <!-- SECTION 4: BẢNG GIÁ DỊCH VỤ CHI TIẾT (3 TAB CHUẨN FLATSOME) -->
    <section id="bang-gia" class="fs-container py-5 md:py-7">
      <div class="bg-white rounded-xl border border-slate-200 p-4 md:p-6 shadow-sm">
        <div class="fs-section-title">
          <h2>Bảng giá dịch vụ vận chuyển Đà Nẵng</h2>
        </div>

        <!-- Tabs chọn bảng giá -->
        <div class="flex flex-wrap gap-2 mb-5">
          <button
            type="button"
            onclick="switchPriceTab('tab-xe')"
            id="btn-tab-xe"
            class="price-tab-btn px-3.5 py-2 rounded-lg text-xs md:text-sm font-bold bg-brand text-white transition"
          >
            1. Thuê xe theo tải trọng
          </button>
          <button
            type="button"
            onclick="switchPriceTab('tab-tron-goi')"
            id="btn-tab-tron-goi"
            class="price-tab-btn px-3.5 py-2 rounded-lg text-xs md:text-sm font-bold bg-slate-100 text-slate-700 hover:bg-brand-soft transition"
          >
            2. Gói chuyển trọ trọn gói
          </button>
          <button
            type="button"
            onclick="switchPriceTab('tab-phu-phi')"
            id="btn-tab-phu-phi"
            class="price-tab-btn px-3.5 py-2 rounded-lg text-xs md:text-sm font-bold bg-slate-100 text-slate-700 hover:bg-brand-soft transition"
          >
            3. Bảng phụ phí
          </button>
        </div>

        <!-- TAB 1: Bảng giá thuê xe theo tải trọng -->
        <div id="tab-xe" class="price-tab-panel overflow-x-auto">
          <table class="w-full min-w-[540px] border-collapse text-left text-xs md:text-sm">
            <thead>
              <tr class="bg-brand text-white">
                <th class="py-3 px-3 rounded-tl-lg font-semibold">Loại xe tải</th>
                <th class="py-3 px-3 font-semibold">Kích thước thùng (D×R×C)</th>
                <th class="py-3 px-3 font-semibold">Giá mở cửa (4km đầu)</th>
                <th class="py-3 px-3 font-semibold">Từ km thứ 5</th>
                <th class="py-3 px-3 rounded-tr-lg font-semibold">Phù hợp</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200">
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-3 font-bold text-brand">Xe tải 500kg</td>
                <td class="py-3 px-3 text-slate-600">2.0m × 1.3m × 1.3m</td>
                <td class="py-3 px-3 font-bold text-red-600">180.000đ</td>
                <td class="py-3 px-3">12.000đ / km</td>
                <td class="py-3 px-3 text-slate-600">Đồ phòng trọ sinh viên, chở hàng gọn nhẹ</td>
              </tr>
              <tr class="hover:bg-slate-50 bg-slate-50/50">
                <td class="py-3 px-3 font-bold text-brand">Xe tải 1 tấn</td>
                <td class="py-3 px-3 text-slate-600">3.0m × 1.6m × 1.6m</td>
                <td class="py-3 px-3 font-bold text-red-600">230.000đ</td>
                <td class="py-3 px-3">14.000đ / km</td>
                <td class="py-3 px-3 text-slate-600">Phòng trọ đầy đủ đồ, tủ lạnh, máy giặt</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-3 font-bold text-brand">Xe tải 1.5 tấn</td>
                <td class="py-3 px-3 text-slate-600">3.5m × 1.7m × 1.7m</td>
                <td class="py-3 px-3 font-bold text-red-600">280.000đ</td>
                <td class="py-3 px-3">16.000đ / km</td>
                <td class="py-3 px-3 text-slate-600">Chuyển nhà 1-2 phòng ngủ, căn hộ chung cư</td>
              </tr>
              <tr class="hover:bg-slate-50 bg-slate-50/50">
                <td class="py-3 px-3 font-bold text-brand">Xe tải 2 tấn</td>
                <td class="py-3 px-3 text-slate-600">4.3m × 1.8m × 1.8m</td>
                <td class="py-3 px-3 font-bold text-red-600">350.000đ</td>
                <td class="py-3 px-3">18.000đ / km</td>
                <td class="py-3 px-3 text-slate-600">Chuyển nhà nguyên căn, văn phòng, hàng sỉ</td>
              </tr>
            </tbody>
          </table>
          <p class="text-[11.5px] text-slate-500 mt-3">* Giá cước trên áp dụng tại nội thành Đà Nẵng. Khách đặt xe 2 chiều hoặc đi tỉnh đường dài được giảm giá trực tiếp khi liên hệ <strong>0705.437.437</strong>.</p>
        </div>

        <!-- TAB 2: Bảng giá gói chuyển trọ trọn gói -->
        <div id="tab-tron-goi" class="price-tab-panel hidden overflow-x-auto">
          <table class="w-full min-w-[540px] border-collapse text-left text-xs md:text-sm">
            <thead>
              <tr class="bg-brand text-white">
                <th class="py-3 px-3 rounded-tl-lg font-semibold">Tên gói dịch vụ</th>
                <th class="py-3 px-3 font-semibold">Bao gồm trong gói</th>
                <th class="py-3 px-3 font-semibold">Giá gốc</th>
                <th class="py-3 px-3 rounded-tr-lg font-semibold">Giá trọn gói ưu đãi</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200">
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-3 font-bold text-brand">Gói chuyển trọ sinh viên</td>
                <td class="py-3 px-3 text-slate-600">Xe 500kg + 1 nhân viên hỗ trợ bưng bê trong 5km nội thành</td>
                <td class="py-3 px-3 line-through text-slate-400">350.000đ</td>
                <td class="py-3 px-3 font-bold text-red-600">280.000đ</td>
              </tr>
              <tr class="hover:bg-slate-50 bg-slate-50/50">
                <td class="py-3 px-3 font-bold text-brand">Gói chuyển trọ tiêu chuẩn (A-Z)</td>
                <td class="py-3 px-3 text-slate-600">Xe 1 tấn + 2 nhân viên đóng gói, bọc màng PE, bốc xếp 2 đầu</td>
                <td class="py-3 px-3 line-through text-slate-400">750.000đ</td>
                <td class="py-3 px-3 font-bold text-red-600">620.000đ</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-3 font-bold text-brand">Gói chuyển căn hộ / chung cư</td>
                <td class="py-3 px-3 text-slate-600">Xe 1.5 tấn + 2-3 nhân viên tháo lắp giường tủ, bọc chống sốc</td>
                <td class="py-3 px-3 line-through text-slate-400">1.500.000đ</td>
                <td class="py-3 px-3 font-bold text-red-600">1.250.000đ</td>
              </tr>
              <tr class="hover:bg-slate-50 bg-slate-50/50">
                <td class="py-3 px-3 font-bold text-brand">Gói chuyển văn phòng nhỏ</td>
                <td class="py-3 px-3 text-slate-600">Xe 2 tấn + tháo lắp bàn ghế, thùng carton đựng hồ sơ &amp; máy tính</td>
                <td class="py-3 px-3 line-through text-slate-400">1.950.000đ</td>
                <td class="py-3 px-3 font-bold text-red-600">1.650.000đ</td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- TAB 3: Bảng phụ phí -->
        <div id="tab-phu-phi" class="price-tab-panel hidden overflow-x-auto">
          <table class="w-full min-w-[500px] border-collapse text-left text-xs md:text-sm">
            <thead>
              <tr class="bg-brand text-white">
                <th class="py-3 px-3 rounded-tl-lg font-semibold">Loại phụ phí</th>
                <th class="py-3 px-3 font-semibold">Mức phí tham khảo</th>
                <th class="py-3 px-3 rounded-tr-lg font-semibold">Ghi chú áp dụng</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200">
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-3 font-bold text-brand">Phí chờ xe</td>
                <td class="py-3 px-3 font-bold text-red-600">60.000đ / giờ</td>
                <td class="py-3 px-3 text-slate-600">Miễn phí 30 phút chờ đầu tiên khi bốc hàng</td>
              </tr>
              <tr class="hover:bg-slate-50 bg-slate-50/50">
                <td class="py-3 px-3 font-bold text-brand">Phí đi tỉnh (Quảng Nam, Huế, Quảng Ngãi...)</td>
                <td class="py-3 px-3 font-bold text-red-600">10.000đ – 14.000đ / km</td>
                <td class="py-3 px-3 text-slate-600">Ưu đãi giảm chiều về nếu đi về trong ngày</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-3 font-bold text-brand">Phí bưng bê lên lầu (thang bộ)</td>
                <td class="py-3 px-3 font-bold text-red-600">50.000đ – 100.000đ / tầng</td>
                <td class="py-3 px-3 text-slate-600">Tùy khối lượng đồ nặng (tủ lạnh, máy giặt, giường)</td>
              </tr>
              <tr class="hover:bg-slate-50 bg-slate-50/50">
                <td class="py-3 px-3 font-bold text-brand">Phí tháo lắp nội thất / điều hòa</td>
                <td class="py-3 px-3 font-bold text-red-600">100.000đ – 350.000đ / bộ</td>
                <td class="py-3 px-3 text-slate-600">Tháo lắp giường gỗ, tủ quần áo, điều hòa chuyên dụng</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- SECTION 5: QUY TRÌNH ĐẶT XE & VẬN CHUYỂN (ĐƠN GIẢN, CHUẨN UX BUILDER FLATSOME) -->
    <section id="quy-trinh" class="fs-container py-5 md:py-7">
      <div class="fs-section-title">
        <h2>Quy trình đặt xe &amp; vận chuyển</h2>
      </div>

      <div class="grid grid-cols-2 md:grid-cols-5 gap-3 md:gap-4">
        <div class="bg-white border border-slate-200 rounded-xl p-4 text-center shadow-sm">
          <div class="w-10 h-10 mx-auto mb-2.5 rounded-full bg-brand text-white font-bold text-sm flex items-center justify-center">01</div>
          <h3 class="text-xs md:text-sm font-bold text-slate-800 mb-1">Tiếp nhận yêu cầu</h3>
          <p class="text-[11.5px] text-slate-600 leading-relaxed">Liên hệ Hotline/Zalo 0705.437.437 hoặc điền form báo giá.</p>
        </div>

        <div class="bg-white border border-slate-200 rounded-xl p-4 text-center shadow-sm">
          <div class="w-10 h-10 mx-auto mb-2.5 rounded-full bg-brand text-white font-bold text-sm flex items-center justify-center">02</div>
          <h3 class="text-xs md:text-sm font-bold text-slate-800 mb-1">Tư vấn &amp; Báo giá</h3>
          <p class="text-[11.5px] text-slate-600 leading-relaxed">Chọn tải trọng xe phù hợp, chốt giá trọn gói không phát sinh.</p>
        </div>

        <div class="bg-white border border-slate-200 rounded-xl p-4 text-center shadow-sm">
          <div class="w-10 h-10 mx-auto mb-2.5 rounded-full bg-brand text-white font-bold text-sm flex items-center justify-center">03</div>
          <h3 class="text-xs md:text-sm font-bold text-slate-800 mb-1">Đóng gói &amp; Bốc xếp</h3>
          <p class="text-[11.5px] text-slate-600 leading-relaxed">Xe đến đúng giờ, hỗ trợ bọc lót, tháo lắp đồ đạc cẩn thận.</p>
        </div>

        <div class="bg-white border border-slate-200 rounded-xl p-4 text-center shadow-sm">
          <div class="w-10 h-10 mx-auto mb-2.5 rounded-full bg-brand text-white font-bold text-sm flex items-center justify-center">04</div>
          <h3 class="text-xs md:text-sm font-bold text-slate-800 mb-1">Vận chuyển an toàn</h3>
          <p class="text-[11.5px] text-slate-600 leading-relaxed">Chở hàng tới đúng địa chỉ mới nhanh chóng, nguyên vẹn 100%.</p>
        </div>

        <div class="col-span-2 md:col-span-1 bg-white border border-slate-200 rounded-xl p-4 text-center shadow-sm">
          <div class="w-10 h-10 mx-auto mb-2.5 rounded-full bg-accent text-white font-bold text-sm flex items-center justify-center">05</div>
          <h3 class="text-xs md:text-sm font-bold text-slate-800 mb-1">Nghiệm thu &amp; Thanh toán</h3>
          <p class="text-[11.5px] text-slate-600 leading-relaxed">Kiểm tra đủ đồ, lắp đặt hoàn chỉnh rồi mới thanh toán.</p>
        </div>
      </div>
    </section>

    <!-- SECTION 6: FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ -->
    <section id="bao-gia-nhanh" class="fs-container py-5 md:py-7">
      <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="grid grid-cols-1 lg:grid-cols-12">
          <!-- Cột thông tin hỗ trợ -->
          <div class="lg:col-span-5 bg-brand text-white p-6 md:p-8 flex flex-col justify-between">
            <div>
              <h2 class="text-lg md:text-2xl font-extrabold uppercase mb-3">Yêu cầu báo giá miễn phí</h2>
              <p class="text-xs md:text-sm text-blue-100 leading-relaxed mb-6">
                Để lại thông tin lộ trình và loại đồ cần vận chuyển, đội ngũ <strong>Vận Tải Xuân Thắng</strong> sẽ gọi lại báo giá chính xác chỉ sau 3 phút.
              </p>

              <div class="space-y-3.5 text-xs md:text-sm">
                <div class="flex items-start gap-3">
                  <div class="w-8 h-8 rounded-lg bg-white/15 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-phone text-amber-300"></i>
                  </div>
                  <div>
                    <div class="text-blue-200 text-xs">Hotline / Zalo 24/7</div>
                    <a href="tel:0705437437" class="font-bold text-base text-white hover:text-amber-300">0705.437.437</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-8 h-8 rounded-lg bg-white/15 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-location-dot text-amber-300"></i>
                  </div>
                  <div>
                    <div class="text-blue-200 text-xs">Bãi xe &amp; Văn phòng</div>
                    <div class="font-semibold">Bến xe trung tâm Đà Nẵng (Tôn Đức Thắng, Liên Chiểu)</div>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-8 h-8 rounded-lg bg-white/15 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-globe text-amber-300"></i>
                  </div>
                  <div>
                    <div class="text-blue-200 text-xs">Website chính thức</div>
                    <div class="font-semibold">vantaixuanthang.com</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="mt-6 pt-4 border-t border-white/15 text-xs text-blue-100">
              Phục vụ tất cả các quận Hải Châu, Thanh Khê, Liên Chiểu, Cẩm Lệ, Sơn Trà, Ngũ Hành Sơn, Hòa Vang và đi tỉnh.
            </div>
          </div>

          <!-- Cột Form nhập yêu cầu -->
          <div class="lg:col-span-7 p-5 md:p-8">
            <form id="quoteForm" onsubmit="submitQuoteForm(event)" class="space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                  <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand" />
                </div>
                <div>
                  <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="qPhone" type="tel" required placeholder="VD: 0705.437.437" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Dịch vụ cần thuê</label>
                  <select id="qService" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand">
                    <option value="Thuê xe tải chở đồ (500kg - 2 tấn)">Thuê xe tải chở đồ (500kg - 2 tấn)</option>
                    <option value="Chuyển trọ trọn gói (A-Z)">Chuyển trọ trọn gói (A-Z)</option>
                    <option value="Chuyển phòng trọ sinh viên (Giá rẻ)">Chuyển phòng trọ sinh viên (Giá rẻ)</option>
                    <option value="Chuyển nhà / Căn hộ chung cư">Chuyển nhà / Căn hộ chung cư</option>
                    <option value="Chuyển văn phòng nhỏ">Chuyển văn phòng nhỏ</option>
                    <option value="Dịch vụ bốc xếp / Tháo lắp nội thất">Dịch vụ bốc xếp / Tháo lắp nội thất</option>
                  </select>
                </div>
                <div>
                  <label for="qTruck" class="block text-xs font-semibold text-slate-700 mb-1">Loại xe dự kiến</label>
                  <select id="qTruck" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand">
                    <option value="Cần tư vấn chọn xe">Cần tư vấn chọn xe</option>
                    <option value="Xe tải 500kg">Xe tải 500kg</option>
                    <option value="Xe tải 1 tấn">Xe tải 1 tấn</option>
                    <option value="Xe tải 1.5 tấn">Xe tải 1.5 tấn</option>
                    <option value="Xe tải 2 tấn">Xe tải 2 tấn</option>
                  </select>
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="qFrom" class="block text-xs font-semibold text-slate-700 mb-1">Địa chỉ đi *</label>
                  <input id="qFrom" type="text" required placeholder="VD: Hòa Khánh, Liên Chiểu" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand" />
                </div>
                <div>
                  <label for="qTo" class="block text-xs font-semibold text-slate-700 mb-1">Địa chỉ đến *</label>
                  <input id="qTo" type="text" required placeholder="VD: Hải Châu, Đà Nẵng" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand" />
                </div>
              </div>

              <div>
                <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Ghi chú đồ đạc &amp; thời gian chuyển</label>
                <textarea id="qNote" rows="2" placeholder="VD: 1 tủ lạnh, 1 máy giặt, 5 thùng đồ, tầng 2 có thang bộ..." class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand"></textarea>
              </div>

              <div class="flex flex-wrap items-center gap-3 pt-1">
                <button
                  type="submit"
                  class="px-6 py-2.5 rounded-lg bg-accent hover:bg-accent-hover text-white text-sm font-bold shadow transition"
                >
                  <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
                </button>
                <a
                  href="https://zalo.me/0705437437"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="px-5 py-2.5 rounded-lg border border-brand text-brand hover:bg-brand-soft text-sm font-bold transition"
                >
                  Nhắn Zalo nhanh
                </a>
              </div>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- SECTION 7: DANH MỤC CÁC BÀI VIẾT TIN TỨC TRANG CHỦ -->
    <section id="tin-tuc" class="fs-container py-5 md:py-7">
      <div class="fs-section-title">
        <h2>Tin tức &amp; Kinh nghiệm vận chuyển</h2>
      </div>

      <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 md:gap-5">
        <!-- Render động 3 bài viết với 3 ảnh Google Drive của khách hàng -->
      </div>
    </section>

    <!-- SECTION 8: BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK NGAY TRANG CHỦ -->
    <section id="lien-he" class="fs-container py-5 md:py-8">
      <div class="fs-section-title">
        <h2>Bản đồ bãi xe &amp; Fanpage chính thức</h2>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <!-- Google Map Bến xe trung tâm Đà Nẵng -->
        <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 p-4 shadow-sm flex flex-col">
          <div class="flex items-center justify-between mb-3 gap-2">
            <div>
              <h3 class="text-sm md:text-base font-bold text-brand">Bản đồ: Bến xe trung tâm Đà Nẵng</h3>
              <p class="text-xs text-slate-500">Tôn Đức Thắng, Quận Liên Chiểu, TP. Đà Nẵng</p>
            </div>
            <a
              href="https://maps.google.com/?q=Bến+xe+trung+tâm+Đà+Nẵng"
              target="_blank"
              rel="noopener noreferrer"
              class="shrink-0 px-3 py-1.5 rounded-lg bg-brand-soft text-brand text-xs font-bold hover:bg-brand hover:text-white transition"
            >
              Chỉ đường <i class="fa-solid fa-diamond-turn-right ml-1"></i>
            </a>
          </div>
          <div class="w-full h-[300px] md:h-[360px] rounded-lg overflow-hidden border border-slate-200 bg-slate-100">
            <iframe
              title="Bản đồ Bến xe trung tâm Đà Nẵng - Vận tải Xuân Thắng"
              src="https://maps.google.com/maps?q=B%E1%BA%BFn%20xe%20trung%20t%C3%A2m%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=15&ie=UTF8&iwloc=&output=embed"
              width="100%"
              height="100%"
              style="border:0;"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>

        <!-- Fanpage Facebook Vận Tải Xuân Thắng -->
        <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 p-4 shadow-sm flex flex-col">
          <div class="flex items-center justify-between mb-3 gap-2">
            <div>
              <h3 class="text-sm md:text-base font-bold text-brand">Fanpage Vận Tải Xuân Thắng</h3>
              <p class="text-xs text-slate-500">Cập nhật hình ảnh thực tế &amp; ưu đãi hàng ngày</p>
            </div>
            <a
              href="https://www.facebook.com/vantaihanghoa.XuanThang.0705.437.437"
              target="_blank"
              rel="noopener noreferrer"
              class="shrink-0 px-3 py-1.5 rounded-lg bg-[#1877F2] text-white text-xs font-bold hover:opacity-90 transition"
            >
              <i class="fa-brands fa-facebook-f mr-1"></i>Theo dõi
            </a>
          </div>

          <!-- Facebook Page Plugin chính thức -->
          <div class="w-full rounded-lg overflow-hidden border border-slate-200 bg-slate-50 mb-3 flex justify-center">
            <iframe
              title="Fanpage Vận Tải Xuân Thắng"
              src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fvantaihanghoa.XuanThang.0705.437.437&tabs=timeline&width=480&height=240&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
              width="100%"
              height="240"
              style="border:none;overflow:hidden;max-width:100%;"
              scrolling="no"
              frameborder="0"
              allowfullscreen="true"
              allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
            ></iframe>
          </div>

          <!-- Thẻ truy cập nhanh Fanpage luôn hiển thị rõ ngay cả khi trình duyệt chặn iframe Facebook -->
          <a
            href="https://www.facebook.com/vantaihanghoa.XuanThang.0705.437.437"
            target="_blank"
            rel="noopener noreferrer"
            class="mt-auto flex items-center gap-3 p-3 rounded-lg bg-slate-50 hover:bg-brand-soft border border-slate-200 transition"
          >
            <img
              src="https://lh3.googleusercontent.com/d/1Ftc-_7N6zrTDzSqcFvUpY-lcgW5Wy-T3"
              data-gdrive="1Ftc-_7N6zrTDzSqcFvUpY-lcgW5Wy-T3"
              data-label="FB Logo"
              onerror="handleDriveImgError(this)"
              alt="Fanpage Vận tải Xuân Thắng"
              class="w-12 h-12 rounded-full object-contain bg-white border border-slate-200 p-1 shrink-0"
            />
            <div class="min-w-0 flex-1">
              <div class="text-xs md:text-sm font-bold text-slate-800 truncate">Vận Tải Hàng Hóa Xuân Thắng Đà Nẵng</div>
              <div class="text-[11px] text-slate-500 truncate">facebook.com/vantaihanghoa.XuanThang.0705.437.437</div>
              <div class="text-[11px] font-semibold text-[#1877F2] mt-0.5">Nhấn xem bài viết &amp; nhắn tin Messenger →</div>
            </div>
          </a>
        </div>
      </div>
    </section>
  </main>

  <!-- ================= FOOTER CHUẨN FLATSOME ================= -->
  <footer class="bg-brand-dark text-slate-200 mt-4">
    <div class="fs-container py-8 md:py-10 grid grid-cols-1 md:grid-cols-3 gap-7">
      <div>
        <div class="flex items-center gap-2.5 mb-3">
          <img
            src="https://lh3.googleusercontent.com/d/1Ftc-_7N6zrTDzSqcFvUpY-lcgW5Wy-T3"
            data-gdrive="1Ftc-_7N6zrTDzSqcFvUpY-lcgW5Wy-T3"
            data-label="Logo"
            onerror="handleDriveImgError(this)"
            alt="Logo Vận tải Xuân Thắng"
            class="h-10 w-auto bg-white rounded p-1 object-contain"
          />
          <div>
            <div class="font-extrabold text-sm text-white uppercase">Vận Tải Xuân Thắng</div>
            <div class="text-xs text-blue-200">vantaixuanthang.com</div>
          </div>
        </div>
        <p class="text-xs text-slate-300 leading-relaxed mb-3">
          Đơn vị chuyên cho thuê xe tải chở đồ, chuyển trọ sinh viên, chuyển nhà trọn gói và bốc xếp tháo lắp uy tín hàng đầu tại TP. Đà Nẵng.
        </p>
        <div class="space-y-1.5 text-xs">
          <div><i class="fa-solid fa-location-dot text-amber-400 w-4"></i> Bến xe trung tâm Đà Nẵng</div>
          <div><i class="fa-solid fa-phone text-amber-400 w-4"></i> <a href="tel:0705437437" class="font-bold text-white hover:text-amber-300">0705.437.437</a></div>
          <div><i class="fa-brands fa-facebook text-amber-400 w-4"></i> <a href="https://www.facebook.com/vantaihanghoa.XuanThang.0705.437.437" target="_blank" rel="noopener noreferrer" class="hover:underline">Vận tải hàng hóa Xuân Thắng</a></div>
        </div>
      </div>

      <div>
        <h4 class="text-sm font-bold text-white uppercase mb-3 border-b border-white/15 pb-2">Dịch vụ nổi bật</h4>
        <ul class="space-y-2 text-xs text-slate-300">
          <li><a href="#dich-vu" onclick="filterServices('xe-tai')" class="hover:text-amber-300 transition">• Thuê xe tải chở đồ 500kg – 2 tấn</a></li>
          <li><a href="#dich-vu" onclick="filterServices('chuyen-tro')" class="hover:text-amber-300 transition">• Chuyển trọ trọn gói (A-Z)</a></li>
          <li><a href="#dich-vu" onclick="filterServices('chuyen-tro')" class="hover:text-amber-300 transition">• Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
          <li><a href="#dich-vu" onclick="filterServices('chuyen-nha')" class="hover:text-amber-300 transition">• Chuyển nhà / Căn hộ chung cư</a></li>
          <li><a href="#dich-vu" onclick="filterServices('van-phong')" class="hover:text-amber-300 transition">• Chuyển văn phòng nhỏ</a></li>
          <li><a href="#dich-vu" onclick="filterServices('boc-xep')" class="hover:text-amber-300 transition">• Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
        </ul>
      </div>

      <div>
        <h4 class="text-sm font-bold text-white uppercase mb-3 border-b border-white/15 pb-2">Hỗ trợ khách hàng</h4>
        <ul class="space-y-2 text-xs text-slate-300">
          <li><a href="#bang-gia" class="hover:text-amber-300 transition">• Bảng giá thuê xe tải Đà Nẵng</a></li>
          <li><a href="#bang-gia" onclick="switchPriceTab('tab-tron-goi')" class="hover:text-amber-300 transition">• Bảng giá chuyển trọ trọn gói</a></li>
          <li><a href="#quy-trinh" class="hover:text-amber-300 transition">• Quy trình đặt xe nhanh gọn</a></li>
          <li><a href="#bao-gia-nhanh" class="hover:text-amber-300 transition">• Gửi yêu cầu báo giá trực tuyến</a></li>
          <li><a href="#tin-tuc" class="hover:text-amber-300 transition">• Kinh nghiệm chuyển nhà an toàn</a></li>
        </ul>
      </div>
    </div>

    <div class="bg-[#051e4a] py-3.5 text-center text-xs text-slate-300 px-3">
      © 2026 <strong>Vận Tải Xuân Thắng (vantaixuanthang.com)</strong> — Hotline: 0705.437.437. Bảo lưu mọi quyền.
    </div>
  </footer>

  <!-- ================= CỤM NÚT LIÊN HỆ NỔI BẬT (ZALO - FACEBOOK - HOTLINE) ================= -->
  <!-- Phiên bản Máy Tính (cố định gọn góc dưới bên phải) -->
  <div class="hidden md:flex fixed right-4 bottom-5 z-40 flex-col items-end gap-2.5">
    <a
      href="https://www.facebook.com/vantaihanghoa.XuanThang.0705.437.437"
      target="_blank"
      rel="noopener noreferrer"
      class="flex items-center gap-2.5 pl-3.5 pr-4 py-2.5 rounded-full bg-[#1877F2] hover:bg-[#1464cc] text-white text-xs font-bold shadow-lg transition hover:-translate-y-0.5"
    >
      <i class="fa-brands fa-facebook-messenger text-base"></i>
      <span>Facebook</span>
    </a>

    <a
      href="https://zalo.me/0705437437"
      target="_blank"
      rel="noopener noreferrer"
      class="flex items-center gap-2.5 pl-3.5 pr-4 py-2.5 rounded-full bg-[#0068FF] hover:bg-[#0055d4] text-white text-xs font-bold shadow-lg transition hover:-translate-y-0.5"
    >
      <span class="w-5 h-5 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center">Z</span>
      <span>Chat Zalo</span>
    </a>

    <a
      href="tel:0705437437"
      class="hotline-pulse flex items-center gap-2.5 pl-3.5 pr-4 py-2.5 rounded-full bg-accent hover:bg-accent-hover text-white text-xs font-extrabold shadow-xl transition hover:-translate-y-0.5"
    >
      <i class="fa-solid fa-phone-volume text-sm"></i>
      <span>0705.437.437</span>
    </a>
  </div>

  <!-- Phiên bản Điện Thoại (thanh liên hệ đáy màn hình 3 nút đều nhau, không tràn viền) -->
  <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 shadow-[0_-4px_15px_rgba(0,0,0,0.08)] grid grid-cols-3 gap-1.5 p-2">
    <a
      href="tel:0705437437"
      class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-accent text-white text-xs font-bold"
    >
      <i class="fa-solid fa-phone-volume"></i>
      <span>Hotline</span>
    </a>
    <a
      href="https://zalo.me/0705437437"
      target="_blank"
      rel="noopener noreferrer"
      class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#0068FF] text-white text-xs font-bold"
    >
      <span class="w-4 h-4 rounded-full bg-white text-[#0068FF] font-extrabold text-[9px] flex items-center justify-center">Z</span>
      <span>Zalo</span>
    </a>
    <a
      href="https://www.facebook.com/vantaihanghoa.XuanThang.0705.437.437"
      target="_blank"
      rel="noopener noreferrer"
      class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#1877F2] text-white text-xs font-bold"
    >
      <i class="fa-brands fa-facebook-f"></i>
      <span>Facebook</span>
    </a>
  </div>

  <!-- ================= MODAL GIỎ DỊCH VỤ (CHUẨN FLATSOME CART DRAWER) ================= -->
  <div id="cartModal" class="fixed inset-0 z-50 hidden items-center justify-end bg-black/50">
    <div class="w-full max-w-md h-full bg-white shadow-2xl flex flex-col">
      <div class="flex items-center justify-between px-4 py-3.5 bg-brand text-white">
        <h3 class="font-bold text-sm uppercase"><i class="fa-solid fa-cart-shopping mr-2"></i>Giỏ dịch vụ dự kiến</h3>
        <button type="button" onclick="closeCartModal()" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3">
        <!-- Render động -->
      </div>
      <div class="border-t border-slate-200 p-4 bg-slate-50">
        <div class="flex items-center justify-between text-sm mb-3">
          <span class="font-semibold text-slate-600">Ước tính tạm tính:</span>
          <span id="cartTotalText" class="text-base font-extrabold text-red-600">0đ</span>
        </div>
        <div class="grid grid-cols-2 gap-2">
          <button type="button" onclick="proceedToQuoteFromCart()" class="py-2.5 rounded-lg bg-accent hover:bg-accent-hover text-white text-xs font-bold transition">
            Chốt lịch &amp; Báo giá
          </button>
          <a href="tel:0705437437" class="py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs font-bold text-center transition">
            Gọi 0705.437.437
          </a>
        </div>
      </div>
    </div>
  </div>

  <!-- ================= MODAL ĐỌC CHI TIẾT BÀI VIẾT TIN TỨC ================= -->
  <div id="newsModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl">
      <div class="sticky top-0 bg-white border-b border-slate-200 px-4 py-3 flex items-center justify-between">
        <span class="text-xs font-bold uppercase text-brand">Tin tức Vận Tải Xuân Thắng</span>
        <button type="button" onclick="closeNewsModal()" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="newsModalBody" class="p-4 md:p-6"></div>
    </div>
  </div>

  <!-- ================= TOAST THÔNG BÁO (THAY THẾ ALERT) ================= -->
  <div id="toastBox" class="fixed top-20 right-4 z-50 hidden max-w-xs bg-slate-900 text-white text-xs font-medium px-4 py-3 rounded-lg shadow-xl border-l-4 border-accent"></div>

  <script>
    /* =========================================================================
       1. HỆ THỐNG FALLBACK ẢNH GOOGLE DRIVE ĐẢM BẢO HIỂN THỊ ỔN ĐỊNH
    ========================================================================= */
    function handleDriveImgError(img) {
      const step = parseInt(img.dataset.errStep || '0', 10);
      const id = img.dataset.gdrive || '';
      const label = img.dataset.label || 'Van Tai Xuan Thang';

      if (step === 0 && id) {
        img.dataset.errStep = '1';
        img.src = 'https://drive.google.com/thumbnail?id=' + id + '&sz=w1000';
      } else if (step === 1) {
        img.dataset.errStep = '2';
        img.src = 'https://placehold.co/600x450/0B3D91/FFFFFF?text=' + encodeURIComponent(label);
      }
    }

    /* =========================================================================
       2. DỮ LIỆU DỊCH VỤ, XE TẢI & TIN TỨC VỚI ẢNH THỰC TẾ TỪ GOOGLE DRIVE
    ========================================================================= */
    const SERVICES_DATA = [
      {
        id: 'dv-thue-xe',
        category: 'xe-tai',
        name: 'Thuê xe tải chở đồ nội thành & đi tỉnh Đà Nẵng',
        oldPrice: 220000,
        price: 180000,
        discount: '-18%',
        unit: '/ chuyến',
        driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
        desc: 'Đội xe 500kg – 2 tấn thùng kín, có mặt sau 15 phút.'
      },
      {
        id: 'dv-chuyen-tro-az',
        category: 'chuyen-tro',
        name: 'Chuyển trọ trọn gói (A-Z) bao đóng gói bốc xếp',
        oldPrice: 750000,
        price: 620000,
        discount: '-17%',
        unit: '/ gói',
        driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0',
        desc: 'Trọn gói xe tải + nhân viên đóng gói, bốc xếp 2 đầu.'
      },
      {
        id: 'dv-tro-sinh-vien',
        category: 'chuyen-tro',
        name: 'Chuyển phòng trọ sinh viên (Giá rẻ ưu đãi)',
        oldPrice: 350000,
        price: 280000,
        discount: '-20%',
        unit: '/ gói',
        driveId: '1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt',
        desc: 'Hỗ trợ sinh viên các trường Đại học tại Đà Nẵng.'
      },
      {
        id: 'dv-chuyen-nha',
        category: 'chuyen-nha',
        name: 'Chuyển nhà / Căn hộ chung cư chuyên nghiệp',
        oldPrice: 1500000,
        price: 1250000,
        discount: '-17%',
        unit: '/ gói',
        driveId: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n',
        desc: 'Bọc màng PE chống trầy, bảo đảm an toàn đồ điện tử.'
      },
      {
        id: 'dv-van-phong',
        category: 'van-phong',
        name: 'Chuyển văn phòng nhỏ nhanh gọn trong ngày',
        oldPrice: 1950000,
        price: 1650000,
        discount: '-15%',
        unit: '/ gói',
        driveId: '14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN',
        desc: 'Phân loại hồ sơ, tháo lắp bàn ghế & máy tính an toàn.'
      },
      {
        id: 'dv-boc-xep',
        category: 'boc-xep',
        name: 'Dịch vụ bốc xếp / Tháo lắp nội thất giường tủ',
        oldPrice: 300000,
        price: 250000,
        discount: '-17%',
        unit: '/ người',
        driveId: '1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D',
        desc: 'Thợ lành nghề tháo lắp tủ, giường, máy lạnh, máy giặt.'
      }
    ];

    const TRUCKS_DATA = [
      {
        id: 'xe-500kg',
        category: 'xe-tai',
        name: 'Thuê xe tải 500kg chở đồ ngõ hẻm Đà Nẵng',
        oldPrice: 220000,
        price: 180000,
        discount: '-18%',
        unit: '/ 4km đầu',
        driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I'
      },
      {
        id: 'xe-1tan',
        category: 'xe-tai',
        name: 'Thuê xe tải 1 tấn chuyển trọ & hàng hóa',
        oldPrice: 270000,
        price: 230000,
        discount: '-15%',
        unit: '/ 4km đầu',
        driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0'
      },
      {
        id: 'xe-15tan',
        category: 'xe-tai',
        name: 'Thuê xe tải 1.5 tấn chuyển nhà & chung cư',
        oldPrice: 330000,
        price: 280000,
        discount: '-15%',
        unit: '/ 4km đầu',
        driveId: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n'
      },
      {
        id: 'xe-2tan',
        category: 'xe-tai',
        name: 'Thuê xe tải 2 tấn chở hàng nặng & văn phòng',
        oldPrice: 410000,
        price: 350000,
        discount: '-15%',
        unit: '/ 4km đầu',
        driveId: '14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN'
      }
    ];

    const NEWS_DATA = [
      {
        id: 'news-1',
        title: 'Kinh nghiệm chuyển phòng trọ sinh viên tại Đà Nẵng tiết kiệm tối đa',
        date: '20/12/2026',
        driveId: '1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76',
        excerpt: 'Bí quyết phân loại đồ đạc, chọn xe tải 500kg phù hợp và đặt lịch chuyển trọ giúp sinh viên tiết kiệm đến 30% chi phí.',
        content: `
          <p class="mb-3">Mỗi dịp cuối học kỳ hoặc chuyển chỗ ở mới gần trường, việc chuyển phòng trọ luôn khiến nhiều bạn sinh viên tại Đà Nẵng đau đầu. Để chuyển trọ nhanh gọn và tiết kiệm nhất, bạn có thể áp dụng 4 bước sau:</p>
          <p class="mb-2"><strong>1. Thanh lý và phân loại đồ trước 2 ngày:</strong> Giữ lại những vật dụng cần thiết, đóng quần áo vào túi lớn và sách vở vào thùng carton gọn gàng.</p>
          <p class="mb-2"><strong>2. Chọn đúng loại xe tải nhỏ:</strong> Với lượng đồ 1 phòng trọ sinh viên gồm tủ lạnh mini, bàn học, quạt và 4–6 thùng đồ, xe tải 500kg là lựa chọn vừa vặn, giá mở cửa chỉ từ 180.000đ.</p>
          <p class="mb-2"><strong>3. Đặt xe sớm để nhận ưu đãi:</strong> Gọi trước qua Hotline/Zalo <strong>0705.437.437</strong> để Vận Tải Xuân Thắng sắp xếp xe gần khu vực bạn ở, hạn chế thời gian chờ đợi.</p>
        `
      },
      {
        id: 'news-2',
        title: 'Cách đóng gói tủ lạnh, máy giặt và đồ dễ vỡ an toàn khi chuyển nhà',
        date: '14/12/2026',
        driveId: '1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0',
        excerpt: 'Hướng dẫn rút điện xả đá tủ lạnh, cố định lồng máy giặt và bọc màng PE chống trầy xước trước khi bốc lên xe tải.',
        content: `
          <p class="mb-3">Đồ điện tử và thiết bị gia dụng lớn như tủ lạnh, máy giặt, tivi rất dễ hư hỏng nếu không được xử lý đúng kỹ thuật khi vận chuyển.</p>
          <p class="mb-2"><strong>• Đối với tủ lạnh:</strong> Ngắt điện trước ít nhất 4–6 tiếng để xả hết nước đọng, lấy toàn bộ khay kính ra bọc riêng bằng xốp nổ, luôn giữ tủ đứng thẳng trên thùng xe.</p>
          <p class="mb-2"><strong>• Đối với máy giặt:</strong> Xả sạch nước trong ống dẫn, cố định dây điện và quấn nhiều lớp màng PE kết hợp bìa carton xung quanh thân máy.</p>
          <p class="mb-2">Khi sử dụng dịch vụ <strong>Chuyển nhà trọn gói Xuân Thắng</strong>, nhân viên sẽ mang đầy đủ màng PE, thùng carton và thực hiện toàn bộ quy trình bọc lót an toàn cho gia đình bạn.</p>
        `
      },
      {
        id: 'news-3',
        title: 'Cách chọn tải trọng xe tải 500kg, 1 tấn, 1.5 tấn hay 2 tấn cho đúng nhu cầu',
        date: '05/12/2026',
        driveId: '1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt',
        excerpt: 'Nên thuê xe tải bao nhiêu tấn để chở hết đồ chỉ trong 1 chuyến mà không lãng phí cước phí? Xem ngay hướng dẫn chi tiết.',
        content: `
          <p class="mb-3">Chọn đúng tải trọng xe giúp bạn không bị phát sinh chuyến thứ 2 và cũng không tốn tiền thuê xe quá lớn so với đồ đạc thực tế:</p>
          <p class="mb-2"><strong>• Xe 500kg (thùng 2m):</strong> Phù hợp chuyển phòng trọ sinh viên, chở 1 tủ lạnh nhỏ, nệm gấp, vài thùng đồ.</p>
          <p class="mb-2"><strong>• Xe 1 tấn (thùng 3m):</strong> Phù hợp phòng trọ gia đình nhỏ có giường tháo rời, máy giặt, tủ quần áo 2 cánh.</p>
          <p class="mb-2"><strong>• Xe 1.5 tấn – 2 tấn (thùng 3.5m – 4.3m):</strong> Phù hợp chuyển căn hộ chung cư, nhà nguyên căn hoặc văn phòng nhiều bàn ghế.</p>
          <p class="mb-2">Nếu bạn chưa ước lượng được khối lượng đồ, chỉ cần chụp ảnh gửi Zalo <strong>0705.437.437</strong> để Xuân Thắng tư vấn loại xe tiết kiệm nhất.</p>
        `
      }
    ];

    /* =========================================================================
       3. FORMAT TIỀN TỆ & RENDER GIAO DIỆN CHUẨN FLATSOME
    ========================================================================= */
    function formatVND(amount) {
      return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + 'đ';
    }

    function createProductCardHTML(item) {
      return `
        <article class="fs-product-card">
          <div class="fs-product-thumb">
            <span class="fs-sale-badge">${item.discount}</span>
            <img
              src="https://lh3.googleusercontent.com/d/${item.driveId}"
              data-gdrive="${item.driveId}"
              data-label="${item.name.slice(0, 22)}"
              onerror="handleDriveImgError(this)"
              alt="${item.name}"
              loading="lazy"
            />
          </div>
          <div class="p-2.5 md:p-3.5 flex flex-col flex-1 justify-between">
            <div>
              <h3 class="fs-product-name">${item.name}</h3>
            </div>
            <div class="mt-2">
              <div class="flex flex-wrap items-baseline gap-y-0.5 mb-2.5">
                <span class="fs-price-old">${formatVND(item.oldPrice)}</span>
                <span class="fs-price-new">${formatVND(item.price)}</span>
                <span class="text-[10.5px] text-slate-500 ml-1">${item.unit || ''}</span>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-1.5">
                <button
                  type="button"
                  onclick="addToCart('${item.id}')"
                  class="w-full py-1.5 px-2 rounded bg-brand hover:bg-brand-dark text-white text-[11px] font-bold transition"
                >
                  <i class="fa-solid fa-cart-plus mr-1"></i>Chọn gói
                </button>
                <button
                  type="button"
                  onclick="quickSelectQuote('${item.name.replace(/'/g, "\\'")}')"
                  class="w-full py-1.5 px-2 rounded border border-accent text-accent hover:bg-accent hover:text-white text-[11px] font-bold transition"
                >
                  Báo giá
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    function renderServices(list) {
      const grid = document.getElementById('servicesGrid');
      if (!list.length) {
        grid.innerHTML = '<div class="col-span-full text-center py-8 text-sm text-slate-500">Không tìm thấy dịch vụ phù hợp. Vui lòng thử từ khóa khác hoặc gọi 0705.437.437.</div>';
        return;
      }
      grid.innerHTML = list.map(createProductCardHTML).join('');
    }

    function renderTrucks() {
      const grid = document.getElementById('trucksGrid');
      grid.innerHTML = TRUCKS_DATA.map(createProductCardHTML).join('');
    }

    function renderNews() {
      const grid = document.getElementById('newsGrid');
      grid.innerHTML = NEWS_DATA.map((post, idx) => `
        <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
          <div class="aspect-[16/10] w-full bg-slate-100 overflow-hidden cursor-pointer" onclick="openNewsModal(${idx})">
            <img
              src="https://lh3.googleusercontent.com/d/${post.driveId}"
              data-gdrive="${post.driveId}"
              data-label="Tin Tuc Xuan Thang"
              onerror="handleDriveImgError(this)"
              alt="${post.title}"
              loading="lazy"
              class="w-full h-full object-cover hover:scale-105 transition duration-300"
            />
          </div>
          <div class="p-4 flex flex-col flex-1 justify-between">
            <div>
              <div class="text-[11px] text-slate-400 mb-1.5"><i class="fa-regular fa-calendar mr-1"></i>${post.date}</div>
              <h3 onclick="openNewsModal(${idx})" class="text-sm font-bold text-slate-800 hover:text-brand cursor-pointer leading-snug mb-2">
                ${post.title}
              </h3>
              <p class="text-xs text-slate-600 leading-relaxed mb-3">${post.excerpt}</p>
            </div>
            <button type="button" onclick="openNewsModal(${idx})" class="self-start text-xs font-bold text-brand hover:text-accent transition">
              Xem chi tiết <i class="fa-solid fa-arrow-right ml-1 text-[10px]"></i>
            </button>
          </div>
        </article>
      `).join('');
    }

    /* =========================================================================
       4. BANNER SLIDER TỰ TRƯỢT 3 GIÂY (HỖ TRỢ VUỐT TAY TRÊN ĐIỆN THOẠI)
    ========================================================================= */
    let currentSlide = 0;
    const totalSlides = 2;
    let slideInterval = null;

    function updateSlider() {
      const track = document.getElementById('bannerTrack');
      track.style.transform = `translateX(-${currentSlide * 100}%)`;
      for (let i = 0; i < totalSlides; i++) {
        const dot = document.getElementById('dot-' + i);
        if (dot) {
          dot.className = i === currentSlide
            ? 'w-6 h-1.5 rounded-full bg-amber-400 transition-all'
            : 'w-2 h-1.5 rounded-full bg-white/55 transition-all';
        }
      }
    }

    function nextSlide() {
      currentSlide = (currentSlide + 1) % totalSlides;
      updateSlider();
      resetSlideTimer();
    }

    function prevSlide() {
      currentSlide = (currentSlide - 1 + totalSlides) % totalSlides;
      updateSlider();
      resetSlideTimer();
    }

    function goToSlide(index) {
      currentSlide = index;
      updateSlider();
      resetSlideTimer();
    }

    function resetSlideTimer() {
      if (slideInterval) clearInterval(slideInterval);
      slideInterval = setInterval(() => {
        currentSlide = (currentSlide + 1) % totalSlides;
        updateSlider();
      }, 3000); // Tự trượt sau mỗi 3 giây
    }

    // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
    let touchStartX = 0;
    const heroSlider = document.getElementById('heroSlider');
    heroSlider.addEventListener('touchstart', (e) => {
      touchStartX = e.changedTouches[0].screenX;
    }, { passive: true });
    heroSlider.addEventListener('touchend', (e) => {
      const diff = e.changedTouches[0].screenX - touchStartX;
      if (Math.abs(diff) > 40) {
        if (diff < 0) nextSlide();
        else prevSlide();
      }
    }, { passive: true });

    /* =========================================================================
       5. LỌC DỊCH VỤ, TÌM KIẾM, CHUYỂN TAB BẢNG GIÁ
    ========================================================================= */
    function filterServices(category) {
      document.getElementById('searchResultNotice').classList.add('hidden');
      const filtered = category === 'all'
        ? SERVICES_DATA
        : SERVICES_DATA.filter(item => item.category === category);
      renderServices(filtered);

      document.querySelectorAll('.filter-btn').forEach(btn => {
        btn.classList.remove('bg-brand', 'text-white');
        btn.classList.add('bg-slate-200', 'text-slate-700');
      });
      const mapOrder = { 'all': 0, 'xe-tai': 1, 'chuyen-tro': 2, 'chuyen-nha': 3, 'van-phong': 3, 'boc-xep': 4 };
      const btns = document.querySelectorAll('.filter-btn');
      if (btns[mapOrder[category]]) {
        btns[mapOrder[category]].classList.remove('bg-slate-200', 'text-slate-700');
        btns[mapOrder[category]].classList.add('bg-brand', 'text-white');
      }
    }

    function handleSearch(event, inputId) {
      event.preventDefault();
      const q = (document.getElementById(inputId).value || '').trim().toLowerCase();
      if (!q) {
        clearSearch();
        return;
      }
      const allItems = [...SERVICES_DATA, ...TRUCKS_DATA];
      const matches = allItems.filter(item =>
        item.name.toLowerCase().includes(q) || (item.desc && item.desc.toLowerCase().includes(q))
      );
      renderServices(matches);
      const notice = document.getElementById('searchResultNotice');
      document.getElementById('searchResultText').textContent = `Kết quả tìm kiếm cho "${q}": ${matches.length} dịch vụ`;
      notice.classList.remove('hidden');
      document.getElementById('dich-vu').scrollIntoView({ behavior: 'smooth' });
    }

    function clearSearch() {
      document.getElementById('desktopSearchInput').value = '';
      document.getElementById('mobileSearchInput').value = '';
      filterServices('all');
    }

    function switchPriceTab(tabId) {
      document.querySelectorAll('.price-tab-panel').forEach(el => el.classList.add('hidden'));
      document.getElementById(tabId).classList.remove('hidden');

      document.querySelectorAll('.price-tab-btn').forEach(btn => {
        btn.classList.remove('bg-brand', 'text-white');
        btn.classList.add('bg-slate-100', 'text-slate-700');
      });
      const activeBtn = document.getElementById('btn-' + tabId);
      if (activeBtn) {
        activeBtn.classList.remove('bg-slate-100', 'text-slate-700');
        activeBtn.classList.add('bg-brand', 'text-white');
      }
    }

    /* =========================================================================
       6. GIỎ DỊCH VỤ & FORM YÊU CẦU BÁO GIÁ
    ========================================================================= */
    let cart = [];

    function addToCart(itemId) {
      const allItems = [...SERVICES_DATA, ...TRUCKS_DATA];
      const found = allItems.find(i => i.id === itemId);
      if (!found) return;

      const existing = cart.find(c => c.id === itemId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...found, qty: 1 });
      }
      updateCartUI();
      showToast('Đã thêm "' + found.name + '" vào giỏ dịch vụ.');
    }

    function removeFromCart(itemId) {
      cart = cart.filter(c => c.id !== itemId);
      updateCartUI();
    }

    function updateCartQty(itemId, delta) {
      const target = cart.find(c => c.id === itemId);
      if (!target) return;
      target.qty += delta;
      if (target.qty <= 0) removeFromCart(itemId);
      else updateCartUI();
    }

    function updateCartUI() {
      const totalCount = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalMoney = cart.reduce((sum, i) => sum + i.price * i.qty, 0);
      document.getElementById('cartCountBadge').textContent = totalCount;
      document.getElementById('cartTotalText').textContent = formatVND(totalMoney);

      const container = document.getElementById('cartItemsContainer');
      if (!cart.length) {
        container.innerHTML = '<div class="text-center py-10 text-xs text-slate-500">Chưa có dịch vụ nào trong giỏ. Hãy chọn gói vận chuyển bạn cần!</div>';
        return;
      }

      container.innerHTML = cart.map(item => `
        <div class="flex items-center gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
          <img
            src="https://lh3.googleusercontent.com/d/${item.driveId}"
            data-gdrive="${item.driveId}"
            onerror="handleDriveImgError(this)"
            alt="${item.name}"
            class="w-14 h-12 rounded object-cover shrink-0"
          />
          <div class="flex-1 min-w-0">
            <div class="text-xs font-semibold text-slate-800 leading-snug mb-1">${item.name}</div>
            <div class="text-xs font-bold text-red-600">${formatVND(item.price)}</div>
          </div>
          <div class="flex items-center gap-1.5">
            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-slate-100 text-slate-700 text-xs font-bold">-</button>
            <span class="text-xs font-bold w-4 text-center">${item.qty}</span>
            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-slate-100 text-slate-700 text-xs font-bold">+</button>
          </div>
        </div>
      `).join('');
    }

    function openCartModal() {
      const modal = document.getElementById('cartModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeCartModal() {
      const modal = document.getElementById('cartModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function proceedToQuoteFromCart() {
      closeCartModal();
      if (cart.length) {
        const summary = cart.map(c => `${c.name} (x${c.qty})`).join(', ');
        document.getElementById('qNote').value = 'Dịch vụ đã chọn: ' + summary;
      }
      document.getElementById('bao-gia-nhanh').scrollIntoView({ behavior: 'smooth' });
    }

    function quickSelectQuote(serviceName) {
      const noteEl = document.getElementById('qNote');
      noteEl.value = 'Tôi cần báo giá dịch vụ: ' + serviceName;
      document.getElementById('bao-gia-nhanh').scrollIntoView({ behavior: 'smooth' });
      document.getElementById('qName').focus();
    }

    function submitQuoteForm(event) {
      event.preventDefault();
      const name = document.getElementById('qName').value.trim();
      const phone = document.getElementById('qPhone').value.trim();
      const service = document.getElementById('qService').value;
      const from = document.getElementById('qFrom').value.trim();
      const to = document.getElementById('qTo').value.trim();

      showToast(`Cảm ơn ${name}! Vận Tải Xuân Thắng đã nhận yêu cầu (${service}: ${from} → ${to}) và sẽ gọi lại số ${phone} sau 3 phút.`);
      document.getElementById('quoteForm').reset();
    }

    /* =========================================================================
       7. MODAL TIN TỨC, MENU MOBILE & TOAST
    ========================================================================= */
    function openNewsModal(idx) {
      const post = NEWS_DATA[idx];
      if (!post) return;
      document.getElementById('newsModalBody').innerHTML = `
        <img
          src="https://lh3.googleusercontent.com/d/${post.driveId}"
          data-gdrive="${post.driveId}"
          onerror="handleDriveImgError(this)"
          alt="${post.title}"
          class="w-full max-h-72 object-cover rounded-lg mb-4"
        />
        <div class="text-xs text-slate-400 mb-1.5"><i class="fa-regular fa-calendar mr-1"></i>${post.date}</div>
        <h3 class="text-base md:text-lg font-extrabold text-brand mb-3">${post.title}</h3>
        <div class="text-xs md:text-sm text-slate-700 leading-relaxed">${post.content}</div>
        <div class="mt-5 pt-4 border-t border-slate-200 flex flex-wrap gap-2">
          <a href="tel:0705437437" class="px-4 py-2 rounded-lg bg-accent text-white text-xs font-bold">Gọi tư vấn: 0705.437.437</a>
          <button type="button" onclick="closeNewsModal(); document.getElementById('bao-gia-nhanh').scrollIntoView({behavior:'smooth'});" class="px-4 py-2 rounded-lg bg-brand text-white text-xs font-bold">Nhận báo giá ngay</button>
        </div>
      `;
      const modal = document.getElementById('newsModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeNewsModal() {
      const modal = document.getElementById('newsModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function toggleMobileSearch() {
      document.getElementById('mobileSearchBar').classList.toggle('hidden');
    }

    document.getElementById('mobileMenuBtn').addEventListener('click', () => {
      document.getElementById('mobileDrawerOverlay').classList.remove('hidden');
      document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
    });

    function closeMobileMenu() {
      document.getElementById('mobileDrawerOverlay').classList.add('hidden');
      document.getElementById('mobileDrawer').classList.add('-translate-x-full');
    }

    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toastBox');
      box.textContent = msg;
      box.classList.remove('hidden');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => box.classList.add('hidden'), 4500);
    }

    /* =========================================================================
       8. KHỞI CHẠY KHI TẢI XONG TRANG
    ========================================================================= */
    window.addEventListener('load', () => {
      renderServices(SERVICES_DATA);
      renderTrucks();
      renderNews();
      updateCartUI();
      updateSlider();
      resetSlideTimer();
    });
  </script>
</body>
</html>
