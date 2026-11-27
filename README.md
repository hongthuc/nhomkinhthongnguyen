<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Nhôm Kính Thông Nguyễn - Cửa Nhôm Xingfa & Kính Cường Lực Đà Nẵng</title>
    <meta name="description" content="Nhôm Kính Thông Nguyễn (nhomkinhthongnguyen.com) chuyên thiết kế, thi công cửa nhôm Xingfa, cửa kính cường lực, cầu thang kính, kính ốp bếp, phòng tắm kính uy tín tại 293 Tôn Đản, Cẩm Lệ, Đà Nẵng. Hotline: 0782.668.087.">

    <!-- Ảnh thumbnail khi chia sẻ đường link website (sử dụng Logo trang web) -->
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1-nJFpwK2E2pCJ09DaUw_ZE1NyeMMZCkd&sz=w256">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://nhomkinhthongnguyen.com/">
    <meta property="og:site_name" content="Nhôm Kính Thông Nguyễn">
    <meta property="og:title" content="Nhôm Kính Thông Nguyễn - Cửa Nhôm Xingfa Đà Nẵng">
    <meta property="og:description" content="Chuyên thi công Cửa Nhôm Xingfa, Cửa Kính Cường Lực, Cửa Tự Động, Cầu Thang Kính, Kính Ốp Bếp, Phòng Tắm Kính tại Đà Nẵng. Địa chỉ: 293 Tôn Đản, Cẩm Lệ, Đà Nẵng - Hotline: 0782.668.087.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1-nJFpwK2E2pCJ09DaUw_ZE1NyeMMZCkd&sz=w1200">
    <meta property="og:image:secure_url" content="https://drive.google.com/thumbnail?id=1-nJFpwK2E2pCJ09DaUw_ZE1NyeMMZCkd&sz=w1200">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Nhôm Kính Thông Nguyễn - Cửa Nhôm Xingfa Đà Nẵng">
    <meta name="twitter:description" content="Thi công nhôm kính chính hãng giá tốt tại Đà Nẵng. Hotline: 0782.668.087.">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1-nJFpwK2E2pCJ09DaUw_ZE1NyeMMZCkd&sz=w1200">

    <!-- Font Inter & Tailwind CSS -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình Tailwind & Màu sắc thương hiệu Flatsome đồng bộ Logo -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            DEFAULT: '#0B4DA2',
                            dark: '#073575',
                            light: '#EBF3FC',
                            accent: '#D92D20',
                            gold: '#E59500',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Quy tắc chống tràn viền ngang & căn chỉnh chuẩn Flatsome */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            color: #1F2937;
            background-color: #FFFFFF;
            scroll-behavior: smooth;
        }

        /* Khung giao diện: 95% màn hình trên máy tính, full gọn trên điện thoại */
        .flatsome-container {
            width: 100%;
            max-width: 100%;
            padding-left: 12px;
            padding-right: 12px;
            margin-left: auto;
            margin-right: auto;
        }
        @media (min-width: 1024px) {
            .flatsome-container {
                width: 95%;
                max-width: 95%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* Tiêu đề section phong cách Flatsome UX Builder */
        .section-title-bar {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            margin-bottom: 1.5rem;
        }
        .section-title-bar::before,
        .section-title-bar::after {
            content: "";
            flex: 1;
            height: 2px;
            background-color: #E5E7EB;
        }

        /* Dropdown menu trên máy tính */
        .nav-dropdown-parent {
            position: relative;
        }
        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
            pointer-events: none;
        }
        .nav-dropdown-parent:hover .nav-dropdown-menu,
        .nav-dropdown-parent:focus-within .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* Banner đôi kích thước luôn bằng nhau tuyệt đối bằng CSS Grid chồng lớp */
        .banner-grid-stage {
            display: grid;
            grid-template-columns: 1fr;
            grid-template-rows: 1fr;
        }
        .banner-slide-item {
            grid-column: 1 / 2;
            grid-row: 1 / 2;
            transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
        }
        .banner-slide-active {
            opacity: 1;
            visibility: visible;
            z-index: 10;
        }
        .banner-slide-inactive {
            opacity: 0;
            visibility: hidden;
            z-index: 1;
            pointer-events: none;
        }

        /* Hiệu ứng nhịp nhẹ cho nút liên hệ nổi bật */
        @keyframes softPulse {
            0%, 100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(11, 77, 162, 0.45); }
            50% { transform: scale(1.04); box-shadow: 0 0 0 8px rgba(11, 77, 162, 0); }
        }
        @keyframes redPulse {
            0%, 100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(217, 45, 32, 0.45); }
            50% { transform: scale(1.04); box-shadow: 0 0 0 8px rgba(217, 45, 32, 0); }
        }
        .pulse-brand { animation: softPulse 2.4s infinite; }
        .pulse-hotline { animation: redPulse 2.1s infinite; }
    </style>
</head>
<body class="bg-white text-gray-800 antialiased pb-16 lg:pb-0">

    <!-- ==================== HEADER FLATSOME 2 HÀNG ==================== -->
    <header id="site-header" class="sticky top-0 z-40 w-full bg-white shadow-sm border-b border-gray-200">
        <!-- HÀNG TRÊN: Logo (gọn nhỏ) + Ô tìm kiếm + Giỏ hàng (KHÔNG có nút gọi ngay để tránh tràn viền) -->
        <div class="w-full bg-white border-b border-gray-100">
            <div class="flatsome-container py-2 sm:py-2.5 flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút mở menu trên điện thoại -->
                <button id="mobile-menu-open" type="button" aria-label="Mở danh mục" class="lg:hidden inline-flex items-center justify-center p-2.5 rounded-lg text-brand hover:bg-brand-light transition shrink-0">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                </button>

                <!-- Logo thu gọn tinh tế -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
                    <img
                        src="https://drive.google.com/thumbnail?id=1-nJFpwK2E2pCJ09DaUw_ZE1NyeMMZCkd&sz=w400"
                        data-gdrive-id="1-nJFpwK2E2pCJ09DaUw_ZE1NyeMMZCkd"
                        data-fallback-text="THONG NGUYEN"
                        alt="Logo Nhôm Kính Thông Nguyễn"
                        referrerpolicy="no-referrer"
                        onerror="handleDriveImgError(this)"
                        class="h-9 sm:h-11 lg:h-12 w-auto max-w-[140px] sm:max-w-[180px] object-contain rounded"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-sm lg:text-base font-extrabold text-brand tracking-tight whitespace-nowrap">NHÔM KÍNH THÔNG NGUYỄN</span>
                        <span class="text-[11px] text-gray-500 font-medium whitespace-nowrap">nhomkinhthongnguyen.com</span>
                    </div>
                </a>

                <!-- Thanh tìm kiếm sản phẩm (Desktop hiển thị đầy đủ, Mobile hiển thị gọn gàng) -->
                <form id="header-search-form" class="hidden md:flex flex-1 max-w-xl mx-2 items-center">
                    <div class="relative w-full flex items-center">
                        <input
                            id="header-search-input"
                            type="text"
                            placeholder="Tìm cửa nhôm Xingfa, cửa kính cường lực, cầu thang kính..."
                            class="w-full pl-4 pr-12 py-2 text-sm bg-gray-50 border border-gray-300 rounded-full focus:outline-none focus:border-brand focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 top-1/2 -translate-y-1/2 bg-brand hover:bg-brand-dark text-white p-2 rounded-full transition">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M10.5 18a7.5 7.5 0 100-15 7.5 7.5 0 000 15z"/>
                            </svg>
                        </button>
                    </div>
                </form>

                <!-- Khu vực bên phải hàng trên: Nút tìm kiếm Mobile + Giỏ hàng -->
                <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
                    <!-- Nút bật ô tìm kiếm trên điện thoại -->
                    <button id="mobile-search-toggle" type="button" aria-label="Tìm kiếm sản phẩm" class="md:hidden inline-flex items-center justify-center p-2.5 rounded-lg text-gray-700 hover:bg-gray-100 transition">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M10.5 18a7.5 7.5 0 100-15 7.5 7.5 0 000 15z"/>
                        </svg>
                    </button>

                    <!-- Nút Giỏ hàng -->
                    <button id="cart-open-btn" type="button" class="inline-flex items-center gap-2 px-3 py-2 rounded-full bg-brand-light hover:bg-brand text-brand hover:text-white font-semibold text-xs sm:text-sm transition">
                        <div class="relative">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
                            </svg>
                            <span id="cart-badge-count" class="absolute -top-2 -right-2 bg-brand-accent text-white text-[10px] font-bold min-w-[18px] h-[18px] px-1 rounded-full flex items-center justify-center">0</span>
                        </div>
                        <span class="hidden sm:inline whitespace-nowrap">Giỏ hàng</span>
                    </button>
                </div>
            </div>

            <!-- Thanh tìm kiếm thả xuống cho điện thoại -->
            <div id="mobile-search-bar" class="hidden md:hidden px-3 pb-2.5 bg-white border-t border-gray-100">
                <form id="mobile-search-form" class="flex items-center gap-2 pt-2">
                    <input
                        id="mobile-search-input"
                        type="text"
                        placeholder="Nhập tên cửa nhôm, kính cường lực..."
                        class="flex-1 min-w-0 px-3.5 py-2 text-sm bg-gray-50 border border-gray-300 rounded-lg focus:outline-none focus:border-brand"
                    >
                    <button type="submit" class="px-4 py-2 bg-brand text-white text-sm font-semibold rounded-lg shrink-0">Tìm</button>
                </form>
            </div>
        </div>

        <!-- HÀNG DƯỚI: Thanh Danh Mục (Desktop viết liền trên 1 hàng, chữ nhỏ gọn, tuyệt đối không xuống dòng trong tên danh mục) -->
        <nav aria-label="Danh mục chính" class="hidden lg:block w-full bg-brand text-white">
            <div class="flatsome-container">
                <ul class="flex flex-wrap items-center justify-center gap-x-0.5 xl:gap-x-1.5 py-0.5">
                    <li>
                        <a href="#trang-chu" onclick="resetProductFilter()" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark rounded transition">
                            Trang chủ
                        </a>
                    </li>
                    <li>
                        <a href="#gioi-thieu" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark rounded transition">
                            Giới thiệu
                        </a>
                    </li>

                    <!-- Dropdown: Cửa nhôm xingfa -->
                    <li class="nav-dropdown-parent">
                        <a href="#san-pham" onclick="filterProductsByTag('xingfa')" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark rounded transition">
                            <span>Cửa nhôm xingfa</span>
                            <svg class="w-3.5 h-3.5 opacity-80 shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </a>
                        <ul class="nav-dropdown-menu absolute left-0 top-full w-56 bg-white text-gray-800 rounded-b-lg shadow-xl border border-gray-100 py-1.5 z-50">
                            <li><a href="#san-pham" onclick="filterProductsByKeyword('1 cánh')" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Cửa nhôm xingfa 1 cánh</a></li>
                            <li><a href="#san-pham" onclick="filterProductsByKeyword('2 cánh')" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Cửa nhôm xingfa 2 cánh</a></li>
                            <li><a href="#san-pham" onclick="filterProductsByKeyword('3 cánh')" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Cửa nhôm xingfa 3 cánh</a></li>
                            <li><a href="#san-pham" onclick="filterProductsByKeyword('4 cánh')" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Cửa nhôm xingfa 4 cánh</a></li>
                            <li><a href="#san-pham" onclick="filterProductsByKeyword('Xếp Trượt')" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Cửa nhôm xingfa 5 cánh</a></li>
                        </ul>
                    </li>

                    <li>
                        <a href="#danh-muc-san-pham" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark rounded transition">
                            Cửa kính cường lực
                        </a>
                    </li>

                    <!-- Dropdown: Sản phẩm -->
                    <li class="nav-dropdown-parent">
                        <a href="#danh-muc-san-pham" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark rounded transition">
                            <span>Sản phẩm</span>
                            <svg class="w-3.5 h-3.5 opacity-80 shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </a>
                        <ul class="nav-dropdown-menu absolute left-0 top-full w-56 bg-white text-gray-800 rounded-b-lg shadow-xl border border-gray-100 py-1.5 z-50">
                            <li><a href="#san-pham" onclick="filterProductsByTag('xingfa')" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Cửa nhôm xingfa</a></li>
                            <li><a href="#danh-muc-san-pham" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Cửa nhựa lõi thép</a></li>
                            <li><a href="#danh-muc-san-pham" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Cửa kính tự động</a></li>
                            <li><a href="#danh-muc-san-pham" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Cầu thang kính</a></li>
                            <li><a href="#danh-muc-san-pham" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Kính ốp bếp</a></li>
                            <li><a href="#danh-muc-san-pham" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Phòng tắm kính</a></li>
                        </ul>
                    </li>

                    <li>
                        <a href="#cong-trinh" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark rounded transition">
                            Công trình
                        </a>
                    </li>
                    <li>
                        <a href="#bao-gia" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark rounded transition">
                            Báo giá
                        </a>
                    </li>
                    <li>
                        <a href="#tin-tuc" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark rounded transition">
                            Tin tức
                        </a>
                    </li>
                    <li>
                        <a href="#lien-he" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark rounded transition">
                            Liên hệ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn ngang tiện lợi trên điện thoại (hiển thị nhanh, chữ gọn) -->
        <div class="lg:hidden w-full bg-brand text-white overflow-x-auto no-scrollbar">
            <div class="flex items-center gap-1 px-2.5 py-1.5 min-w-max">
                <a href="#trang-chu" onclick="resetProductFilter()" class="px-2.5 py-1.5 text-[11.5px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-dark">Trang chủ</a>
                <a href="#san-pham" class="px-2.5 py-1.5 text-[11.5px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-dark">Cửa nhôm Xingfa</a>
                <a href="#danh-muc-san-pham" class="px-2.5 py-1.5 text-[11.5px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-dark">Sản phẩm</a>
                <a href="#cong-trinh" class="px-2.5 py-1.5 text-[11.5px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-dark">Công trình</a>
                <a href="#bao-gia" class="px-2.5 py-1.5 text-[11.5px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-dark">Báo giá</a>
                <a href="#tin-tuc" class="px-2.5 py-1.5 text-[11.5px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-dark">Tin tức</a>
                <a href="#lien-he" class="px-2.5 py-1.5 text-[11.5px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-dark">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ==================== MOBILE MENU DRAWER ==================== -->
    <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-300"></div>
    <aside id="mobile-drawer" class="fixed top-0 left-0 h-full w-[82%] max-w-[320px] bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 border-b border-gray-200 bg-brand text-white">
            <span class="font-bold text-sm uppercase tracking-wide">Danh Mục Trang Web</span>
            <button id="mobile-menu-close" type="button" aria-label="Đóng danh mục" class="p-2 rounded-lg hover:bg-brand-dark transition">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto py-2">
            <ul class="divide-y divide-gray-100 text-sm font-medium text-gray-800">
                <li><a href="#trang-chu" onclick="closeMobileMenu(); resetProductFilter();" class="block px-4 py-3 hover:bg-brand-light hover:text-brand">Trang chủ</a></li>
                <li><a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-brand-light hover:text-brand">Giới thiệu</a></li>
                <!-- Submenu: Cửa nhôm xingfa -->
                <li>
                    <button type="button" onclick="toggleMobileSubmenu('sub-xingfa', this)" class="w-full flex items-center justify-between px-4 py-3 hover:bg-brand-light hover:text-brand text-left">
                        <span>Cửa nhôm xingfa</span>
                        <svg class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                        </svg>
                    </button>
                    <ul id="sub-xingfa" class="hidden bg-gray-50 pl-6 pr-4 py-1 space-y-1 text-[13px] text-gray-700">
                        <li><a href="#san-pham" onclick="closeMobileMenu(); filterProductsByKeyword('1 cánh');" class="block py-2 hover:text-brand">Cửa nhôm xingfa 1 cánh</a></li>
                        <li><a href="#san-pham" onclick="closeMobileMenu(); filterProductsByKeyword('2 cánh');" class="block py-2 hover:text-brand">Cửa nhôm xingfa 2 cánh</a></li>
                        <li><a href="#san-pham" onclick="closeMobileMenu(); filterProductsByKeyword('3 cánh');" class="block py-2 hover:text-brand">Cửa nhôm xingfa 3 cánh</a></li>
                        <li><a href="#san-pham" onclick="closeMobileMenu(); filterProductsByKeyword('4 cánh');" class="block py-2 hover:text-brand">Cửa nhôm xingfa 4 cánh</a></li>
                        <li><a href="#san-pham" onclick="closeMobileMenu(); filterProductsByKeyword('Xếp Trượt');" class="block py-2 hover:text-brand">Cửa nhôm xingfa 5 cánh</a></li>
                    </ul>
                </li>
                <li><a href="#danh-muc-san-pham" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-brand-light hover:text-brand">Cửa kính cường lực</a></li>
                <!-- Submenu: Sản phẩm -->
                <li>
                    <button type="button" onclick="toggleMobileSubmenu('sub-sanpham', this)" class="w-full flex items-center justify-between px-4 py-3 hover:bg-brand-light hover:text-brand text-left">
                        <span>Sản phẩm</span>
                        <svg class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                        </svg>
                    </button>
                    <ul id="sub-sanpham" class="hidden bg-gray-50 pl-6 pr-4 py-1 space-y-1 text-[13px] text-gray-700">
                        <li><a href="#san-pham" onclick="closeMobileMenu(); filterProductsByTag('xingfa');" class="block py-2 hover:text-brand">Cửa nhôm xingfa</a></li>
                        <li><a href="#danh-muc-san-pham" onclick="closeMobileMenu()" class="block py-2 hover:text-brand">Cửa nhựa lõi thép</a></li>
                        <li><a href="#danh-muc-san-pham" onclick="closeMobileMenu()" class="block py-2 hover:text-brand">Cửa kính tự động</a></li>
                        <li><a href="#danh-muc-san-pham" onclick="closeMobileMenu()" class="block py-2 hover:text-brand">Cầu thang kính</a></li>
                        <li><a href="#danh-muc-san-pham" onclick="closeMobileMenu()" class="block py-2 hover:text-brand">Kính ốp bếp</a></li>
                        <li><a href="#danh-muc-san-pham" onclick="closeMobileMenu()" class="block py-2 hover:text-brand">Phòng tắm kính</a></li>
                    </ul>
                </li>
                <li><a href="#cong-trinh" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-brand-light hover:text-brand">Công trình</a></li>
                <li><a href="#bao-gia" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-brand-light hover:text-brand">Báo giá</a></li>
                <li><a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-brand-light hover:text-brand">Tin tức</a></li>
                <li><a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-brand-light hover:text-brand">Liên hệ</a></li>
            </ul>
        </div>
        <div class="p-4 border-t border-gray-200 bg-gray-50 text-xs text-gray-600 space-y-1">
            <p class="font-bold text-brand">NHÔM KÍNH THÔNG NGUYỄN</p>
            <p>293 Tôn Đản, Cẩm Lệ, Đà Nẵng</p>
            <p>Hotline: <a href="tel:0782668087" class="font-bold text-brand-accent">0782.668.087</a></p>
        </div>
    </aside>

    <!-- ==================== NỘI DUNG CHÍNH ==================== -->
    <main id="trang-chu" class="w-full overflow-x-hidden">

        <!-- SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP KÍCH THƯỚC BẰNG NHAU -->
        <section class="w-full bg-gray-50 py-3 sm:py-5">
            <div class="flatsome-container">
                <div id="hero-carousel" class="relative w-full rounded-2xl overflow-hidden shadow-lg bg-brand-dark select-none">
                    <!-- Grid chồng lớp đảm bảo 2 slide luôn có kích thước cao & rộng bằng nhau tuyệt đối trên mọi màn hình -->
                    <div class="banner-grid-stage w-full">

                        <!-- BANNER SLIDE 1 -->
                        <div class="banner-slide-item banner-slide-active relative w-full bg-gradient-to-br from-[#062B5E] via-[#0B4DA2] to-[#115EBA] text-white">
                            <!-- Ảnh nền kiến trúc mờ dịu -->
                            <img
                                src="https://drive.google.com/thumbnail?id=1MmAfsyp3s3YCaEMymrkk8TZbD38jCsAQ&sz=w1400"
                                data-gdrive-id="1MmAfsyp3s3YCaEMymrkk8TZbD38jCsAQ"
                                data-fallback-text="NHOM KINH THONG NGUYEN"
                                alt="Thi công cửa nhôm Xingfa Đà Nẵng"
                                referrerpolicy="no-referrer"
                                onerror="handleDriveImgError(this)"
                                class="absolute inset-0 w-full h-full object-cover opacity-20"
                            >
                            <!-- Khung nội dung cách xa viền banner (px-8 sm:px-14 lg:px-20 py-8 sm:py-12 lg:py-14) để không bao giờ bị mất chữ -->
                            <div class="relative z-10 w-full h-full px-8 sm:px-14 md:px-16 lg:px-20 py-8 sm:py-11 lg:py-14 flex flex-col md:flex-row items-center justify-between gap-6 lg:gap-10">
                                <div class="w-full md:w-7/12 text-left space-y-3 sm:space-y-4">
                                    <p class="text-[11px] sm:text-xs font-semibold uppercase tracking-widest text-blue-200">
                                        NHÔM KÍNH THÔNG NGUYỄN • ĐÀ NẴNG
                                    </p>
                                    <h1 class="text-xl sm:text-3xl lg:text-4xl font-extrabold leading-snug text-white">
                                        THI CÔNG CỬA NHÔM XINGFA CHÍNH HÃNG TẠI ĐÀ NẴNG
                                    </h1>
                                    <p class="text-xs sm:text-sm lg:text-base text-blue-100 leading-relaxed max-w-xl">
                                        Nhôm Xingfa nhập khẩu tem đỏ kết hợp phụ kiện đồng bộ, kính cường lực an toàn. Khảo sát đo đạc tận nơi tại Cẩm Lệ & toàn TP. Đà Nẵng.
                                    </p>
                                    <div class="pt-1 flex flex-wrap items-center gap-2.5 sm:gap-3">
                                        <a href="#bao-gia" class="inline-flex items-center justify-center px-4 sm:px-6 py-2.5 bg-brand-accent hover:bg-red-700 text-white text-xs sm:text-sm font-bold rounded-lg shadow transition">
                                            Nhận Báo Giá Ngay
                                        </a>
                                        <a href="#san-pham" class="inline-flex items-center justify-center px-4 sm:px-6 py-2.5 bg-white/15 hover:bg-white/25 border border-white/40 text-white text-xs sm:text-sm font-semibold rounded-lg transition">
                                            Xem Mẫu Cửa
                                        </a>
                                    </div>
                                </div>

                                <!-- Khung ảnh sản phẩm nằm gọn hoàn toàn trong banner -->
                                <div class="w-full md:w-5/12 flex justify-center">
                                    <div class="w-full max-w-[340px] sm:max-w-[380px] aspect-[16/10] bg-white/10 p-2 rounded-xl border border-white/25 shadow-xl">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1lxzMKWX3e_HJn7UELFZDOURuxh-NYZg-&sz=w800"
                                            data-gdrive-id="1lxzMKWX3e_HJn7UELFZDOURuxh-NYZg-"
                                            data-fallback-text="Cua Nhom Xingfa 4 Canh"
                                            alt="Cửa đi mở quay 4 cánh nhôm Xingfa"
                                            referrerpolicy="no-referrer"
                                            onerror="handleDriveImgError(this)"
                                            class="w-full h-full object-cover rounded-lg bg-white"
                                        >
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- BANNER SLIDE 2 -->
                        <div class="banner-slide-item banner-slide-inactive relative w-full bg-gradient-to-br from-[#0A2540] via-[#0F4385] to-[#135DB5] text-white">
                            <!-- Ảnh nền dự án mờ dịu -->
                            <img
                                src="https://drive.google.com/thumbnail?id=1za_IJpAm850uulT6IuhBsk1THb3LuPuc&sz=w1400"
                                data-gdrive-id="1za_IJpAm850uulT6IuhBsk1THb3LuPuc"
                                data-fallback-text="DU AN DA NANG"
                                alt="Thi công kính cường lực và nội thất kính Đà Nẵng"
                                referrerpolicy="no-referrer"
                                onerror="handleDriveImgError(this)"
                                class="absolute inset-0 w-full h-full object-cover opacity-20"
                            >
                            <!-- Khung nội dung padding đồng nhất với Slide 1 -->
                            <div class="relative z-10 w-full h-full px-8 sm:px-14 md:px-16 lg:px-20 py-8 sm:py-11 lg:py-14 flex flex-col md:flex-row items-center justify-between gap-6 lg:gap-10">
                                <div class="w-full md:w-7/12 text-left space-y-3 sm:space-y-4">
                                    <p class="text-[11px] sm:text-xs font-semibold uppercase tracking-widest text-amber-300">
                                        ƯU ĐÃI LẮP ĐẶT TRỌN GÓI • BẢO HÀNH DÀI HẠN
                                    </p>
                                    <h2 class="text-xl sm:text-3xl lg:text-4xl font-extrabold leading-snug text-white">
                                        CỬA KÍNH CƯỜNG LỰC, CẦU THANG & PHÒNG TẮM KÍNH
                                    </h2>
                                    <p class="text-xs sm:text-sm lg:text-base text-blue-100 leading-relaxed max-w-xl">
                                        Giải pháp kiến trúc hiện đại cho nhà phố, biệt thự, khách sạn và resort tại Đà Nẵng. Miễn phí tư vấn kỹ thuật tại 293 Tôn Đản, Cẩm Lệ.
                                    </p>
                                    <div class="pt-1 flex flex-wrap items-center gap-2.5 sm:gap-3">
                                        <a href="#cong-trinh" class="inline-flex items-center justify-center px-4 sm:px-6 py-2.5 bg-brand-gold hover:bg-amber-600 text-white text-xs sm:text-sm font-bold rounded-lg shadow transition">
                                            Xem Công Trình Thực Tế
                                        </a>
                                        <a href="tel:0782668087" class="inline-flex items-center justify-center px-4 sm:px-6 py-2.5 bg-white/15 hover:bg-white/25 border border-white/40 text-white text-xs sm:text-sm font-semibold rounded-lg transition">
                                            Tư Vấn: 0782.668.087
                                        </a>
                                    </div>
                                </div>

                                <!-- Khung ảnh nằm trọn trong banner -->
                                <div class="w-full md:w-5/12 flex justify-center">
                                    <div class="w-full max-w-[340px] sm:max-w-[380px] aspect-[16/10] bg-white/10 p-2 rounded-xl border border-white/25 shadow-xl">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1MhCILHQ5goD1cAPTt1hZsY_ajeOMs-qH&sz=w800"
                                            data-gdrive-id="1MhCILHQ5goD1cAPTt1hZsY_ajeOMs-qH"
                                            data-fallback-text="Phong Tam Kinh Cuong Luc"
                                            alt="Phòng tắm kính và cầu thang kính cường lực"
                                            referrerpolicy="no-referrer"
                                            onerror="handleDriveImgError(this)"
                                            class="w-full h-full object-cover rounded-lg bg-white"
                                        >
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>

                    <!-- Nút điều hướng Trái / Phải đặt gọn sát mép không che chữ -->
                    <button id="banner-prev" type="button" aria-label="Banner trước" class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition">
                        <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/>
                        </svg>
                    </button>
                    <button id="banner-next" type="button" aria-label="Banner tiếp theo" class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition">
                        <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
                        </svg>
                    </button>

                    <!-- Chấm chỉ báo 2 slide -->
                    <div class="absolute bottom-2.5 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                        <button type="button" onclick="goToBanner(0)" class="banner-dot w-7 h-2 rounded-full bg-white transition-all" aria-label="Slide 1"></button>
                        <button type="button" onclick="goToBanner(1)" class="banner-dot w-2.5 h-2 rounded-full bg-white/45 transition-all" aria-label="Slide 2"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 2: GIỚI THIỆU NHÔM KÍNH THÔNG NGUYỄN (Cấu trúc đơn giản chuẩn Flatsome) -->
        <section id="gioi-thieu" class="py-8 sm:py-10 bg-white">
            <div class="flatsome-container">
                <div class="section-title-bar">
                    <h2 class="text-base sm:text-xl lg:text-2xl font-extrabold text-brand uppercase text-center tracking-tight">
                        Nhôm Kính Thông Nguyễn – Cửa Đẹp Cho Mọi Nhà
                    </h2>
                </div>
                <div class="max-w-4xl mx-auto text-center text-sm sm:text-base text-gray-600 leading-relaxed mb-7">
                    <p>
                        <strong class="text-gray-900">Nhôm Kính Thông Nguyễn</strong> (<strong>293 Tôn Đản, Cẩm Lệ, Đà Nẵng</strong>) là đơn vị chuyên tư vấn thiết kế, sản xuất và thi công trọn gói các hạng mục: <strong>Cửa nhôm Xingfa nhập khẩu, Cửa kính cường lực, Cửa nhựa lõi thép, Cửa kính tự động, Cầu thang kính, Kính ốp bếp và Phòng tắm kính</strong>. Với phương châm <em>“Uy tín – Chất lượng – Thẩm mỹ – Giá tốt tại xưởng”</em>, chúng tôi mang đến không gian sống hiện đại, bền vững và an toàn cho mọi công trình tại Đà Nẵng và Miền Trung.
                    </p>
                </div>

                <!-- 4 con số năng lực -->
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
                    <div class="bg-brand-light/70 border border-blue-100 rounded-xl p-4 sm:p-5 text-center">
                        <div class="text-2xl sm:text-3xl font-extrabold text-brand">150+</div>
                        <div class="text-xs sm:text-sm font-medium text-gray-700 mt-1">Công trình đã hoàn thành</div>
                    </div>
                    <div class="bg-brand-light/70 border border-blue-100 rounded-xl p-4 sm:p-5 text-center">
                        <div class="text-2xl sm:text-3xl font-extrabold text-brand">50+</div>
                        <div class="text-xs sm:text-sm font-medium text-gray-700 mt-1">Kỹ thuật viên kinh nghiệm</div>
                    </div>
                    <div class="bg-brand-light/70 border border-blue-100 rounded-xl p-4 sm:p-5 text-center">
                        <div class="text-2xl sm:text-3xl font-extrabold text-brand">100+</div>
                        <div class="text-xs sm:text-sm font-medium text-gray-700 mt-1">Mẫu cửa nhôm kính cao cấp</div>
                    </div>
                    <div class="bg-brand-light/70 border border-blue-100 rounded-xl p-4 sm:p-5 text-center">
                        <div class="text-2xl sm:text-3xl font-extrabold text-brand">100%</div>
                        <div class="text-xs sm:text-sm font-medium text-gray-700 mt-1">Khách hàng hài lòng</div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 3: SẢN PHẨM CỬA NHÔM XINGFA (2 cột trên Mobile, 3 cột trên Desktop, có giá & giảm giá % góc trên bên trái) -->
        <section id="san-pham" class="py-8 sm:py-12 bg-gray-50 border-y border-gray-100">
            <div class="flatsome-container">
                <div class="section-title-bar">
                    <h2 class="text-base sm:text-xl lg:text-2xl font-extrabold text-brand uppercase text-center tracking-tight">
                        Báo Giá Cửa Nhôm Xingfa Đà Nẵng
                    </h2>
                </div>

                <!-- Thanh trạng thái lọc tìm kiếm (chỉ hiện khi đang lọc) -->
                <div id="product-filter-status" class="hidden mb-4 flex flex-wrap items-center justify-between gap-2 bg-white px-4 py-2.5 rounded-lg border border-blue-200 text-sm">
                    <span id="product-filter-text" class="text-gray-700 font-medium"></span>
                    <button type="button" onclick="resetProductFilter()" class="text-brand font-semibold hover:underline">Xem tất cả sản phẩm</button>
                </div>

                <!-- Lưới sản phẩm: 2 cột trên điện thoại, 3 cột trên máy tính -->
                <div id="products-grid" class="grid grid-cols-2 md:grid-cols-3 gap-3 sm:gap-5">
                    <!-- Sản phẩm sẽ được render từ JS để hỗ trợ tìm kiếm, lọc, xem nhanh và thêm vào giỏ -->
                </div>
            </div>
        </section>

        <!-- SECTION 4: DANH MỤC SẢN PHẨM NỔI BẬT (6 danh mục chuẩn web mẫu) -->
        <section id="danh-muc-san-pham" class="py-8 sm:py-12 bg-white">
            <div class="flatsome-container">
                <div class="section-title-bar">
                    <h2 class="text-base sm:text-xl lg:text-2xl font-extrabold text-brand uppercase text-center tracking-tight">
                        Danh Mục Sản Phẩm Nổi Bật
                    </h2>
                </div>

                <div class="grid grid-cols-2 md:grid-cols-3 gap-3 sm:gap-5">
                    <!-- Danh mục 1: Cửa nhôm Xingfa -->
                    <a href="#san-pham" onclick="filterProductsByTag('xingfa')" class="group block bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md hover:border-brand transition">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1zRlHJBAneXS7EQ1jdT__hVRCTf2mzOiX&sz=w800"
                                data-gdrive-id="1zRlHJBAneXS7EQ1jdT__hVRCTf2mzOiX"
                                data-fallback-text="Cua Nhom Xingfa"
                                alt="Cửa nhôm Xingfa"
                                referrerpolicy="no-referrer"
                                onerror="handleDriveImgError(this)"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-3 sm:p-4 text-center">
                            <h3 class="text-xs sm:text-sm md:text-base font-bold text-gray-900 group-hover:text-brand uppercase leading-snug break-words">
                                Cửa Nhôm Xingfa
                            </h3>
                            <p class="text-[11px] sm:text-xs text-gray-500 mt-1">Hệ 55, 93, 63 nhập khẩu tem đỏ</p>
                        </div>
                    </a>

                    <!-- Danh mục 2: Cửa nhựa lõi thép -->
                    <a href="#bao-gia" onclick="prefillQuoteCategory('Cửa nhựa lõi thép')" class="group block bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md hover:border-brand transition">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1jiHBW-2MoWUHjQUicSe-rO6NlmfNuZNA&sz=w800"
                                data-gdrive-id="1jiHBW-2MoWUHjQUicSe-rO6NlmfNuZNA"
                                data-fallback-text="Cua Nhua Loi Thep"
                                alt="Cửa nhựa lõi thép"
                                referrerpolicy="no-referrer"
                                onerror="handleDriveImgError(this)"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-3 sm:p-4 text-center">
                            <h3 class="text-xs sm:text-sm md:text-base font-bold text-gray-900 group-hover:text-brand uppercase leading-snug break-words">
                                Cửa Nhựa Lõi Thép
                            </h3>
                            <p class="text-[11px] sm:text-xs text-gray-500 mt-1">Cách âm, cách nhiệt vượt trội</p>
                        </div>
                    </a>

                    <!-- Danh mục 3: Cửa tự động -->
                    <a href="#bao-gia" onclick="prefillQuoteCategory('Cửa kính tự động')" class="group block bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md hover:border-brand transition">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1PIFP1UCQs_FIaKCgGwcJWt-5wTnST9iJ&sz=w800"
                                data-gdrive-id="1PIFP1UCQs_FIaKCgGwcJWt-5wTnST9iJ"
                                data-fallback-text="Cua Kinh Tu Dong"
                                alt="Cửa kính tự động"
                                referrerpolicy="no-referrer"
                                onerror="handleDriveImgError(this)"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-3 sm:p-4 text-center">
                            <h3 class="text-xs sm:text-sm md:text-base font-bold text-gray-900 group-hover:text-brand uppercase leading-snug break-words">
                                Cửa Kính Tự Động
                            </h3>
                            <p class="text-[11px] sm:text-xs text-gray-500 mt-1">Cảm biến mắt thần hiện đại</p>
                        </div>
                    </a>

                    <!-- Danh mục 4: Cầu thang kính -->
                    <a href="#bao-gia" onclick="prefillQuoteCategory('Cầu thang kính')" class="group block bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md hover:border-brand transition">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1FnuITlKMjk-xTxkIV96ABv43S1PG--Ul&sz=w800"
                                data-gdrive-id="1FnuITlKMjk-xTxkIV96ABv43S1PG--Ul"
                                data-fallback-text="Cau Thang Kinh"
                                alt="Cầu thang kính"
                                referrerpolicy="no-referrer"
                                onerror="handleDriveImgError(this)"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-3 sm:p-4 text-center">
                            <h3 class="text-xs sm:text-sm md:text-base font-bold text-gray-900 group-hover:text-brand uppercase leading-snug break-words">
                                Cầu Thang Kính
                            </h3>
                            <p class="text-[11px] sm:text-xs text-gray-500 mt-1">Kính cường lực 10mm - 12mm sang trọng</p>
                        </div>
                    </a>

                    <!-- Danh mục 5: Kính ốp bếp -->
                    <a href="#bao-gia" onclick="prefillQuoteCategory('Kính ốp bếp')" class="group block bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md hover:border-brand transition">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1ilanOshTrs9llnMXWl5iZ8DtgptJ0hCb&sz=w800"
                                data-gdrive-id="1ilanOshTrs9llnMXWl5iZ8DtgptJ0hCb"
                                data-fallback-text="Kinh Op Bep"
                                alt="Kính ốp bếp"
                                referrerpolicy="no-referrer"
                                onerror="handleDriveImgError(this)"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-3 sm:p-4 text-center">
                            <h3 class="text-xs sm:text-sm md:text-base font-bold text-gray-900 group-hover:text-brand uppercase leading-snug break-words">
                                Kính Ốp Bếp
                            </h3>
                            <p class="text-[11px] sm:text-xs text-gray-500 mt-1">Kính màu cường lực dễ vệ sinh</p>
                        </div>
                    </a>

                    <!-- Danh mục 6: Phòng tắm kính -->
                    <a href="#bao-gia" onclick="prefillQuoteCategory('Phòng tắm kính')" class="group block bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md hover:border-brand transition">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1MhCILHQ5goD1cAPTt1hZsY_ajeOMs-qH&sz=w800"
                                data-gdrive-id="1MhCILHQ5goD1cAPTt1hZsY_ajeOMs-qH"
                                data-fallback-text="Phong Tam Kinh"
                                alt="Phòng tắm kính"
                                referrerpolicy="no-referrer"
                                onerror="handleDriveImgError(this)"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-3 sm:p-4 text-center">
                            <h3 class="text-xs sm:text-sm md:text-base font-bold text-gray-900 group-hover:text-brand uppercase leading-snug break-words">
                                Phòng Tắm Kính
                            </h3>
                            <p class="text-[11px] sm:text-xs text-gray-500 mt-1">Cabin kính mở quay, cửa lùa inox 304</p>
                        </div>
                    </a>
                </div>
            </div>
        </section>

        <!-- SECTION 5: CÁC DỰ ÁN NỔI BẬT TẠI ĐÀ NẴNG -->
        <section id="cong-trinh" class="py-8 sm:py-12 bg-gray-50 border-y border-gray-100">
            <div class="flatsome-container">
                <div class="section-title-bar">
                    <h2 class="text-base sm:text-xl lg:text-2xl font-extrabold text-brand uppercase text-center tracking-tight">
                        Các Dự Án Tiêu Biểu Tại Đà Nẵng
                    </h2>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-5">
                    <!-- Dự án 1 -->
                    <article onclick="openProjectModal(0)" class="cursor-pointer group bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1MmAfsyp3s3YCaEMymrkk8TZbD38jCsAQ&sz=w900"
                                data-gdrive-id="1MmAfsyp3s3YCaEMymrkk8TZbD38jCsAQ"
                                data-fallback-text="MY SON HERITAGE RESORT"
                                alt="Dự án Resort Mỹ Sơn 4 Sao My Son Heritage Resort & Spa"
                                referrerpolicy="no-referrer"
                                onerror="handleDriveImgError(this)"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col justify-between">
                            <h3 class="text-sm sm:text-[15px] font-bold text-gray-900 group-hover:text-brand leading-snug">
                                DỰ ÁN RESORT MỸ SƠN 4 SAO “MY SON HERITAGE RESORT &amp; SPA”
                            </h3>
                            <p class="text-xs text-gray-500 mt-2">Hạng mục: Hệ cửa nhôm Xingfa cao cấp &amp; vách kính mặt dựng.</p>
                        </div>
                    </article>

                    <!-- Dự án 2 -->
                    <article onclick="openProjectModal(1)" class="cursor-pointer group bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1YeuDLiSXUK_Epupq9QiGzM90_EGW3Kfy&sz=w900"
                                data-gdrive-id="1YeuDLiSXUK_Epupq9QiGzM90_EGW3Kfy"
                                data-fallback-text="KHACH SAN GODEN LINE"
                                alt="Thi công dự án khách sạn Goden Line"
                                referrerpolicy="no-referrer"
                                onerror="handleDriveImgError(this)"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col justify-between">
                            <h3 class="text-sm sm:text-[15px] font-bold text-gray-900 group-hover:text-brand leading-snug">
                                THI CÔNG DỰ ÁN KHÁCH SẠN GODEN LINE
                            </h3>
                            <p class="text-xs text-gray-500 mt-2">Hạng mục: Toàn bộ cửa đi ban công, cửa sổ Xingfa &amp; cabin tắm kính.</p>
                        </div>
                    </article>

                    <!-- Dự án 3 -->
                    <article onclick="openProjectModal(2)" class="cursor-pointer group bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1wH-JJ2rOYRmDGsNapl3bIBjfiG3Qm6zZ&sz=w900"
                                data-gdrive-id="1wH-JJ2rOYRmDGsNapl3bIBjfiG3Qm6zZ"
                                data-fallback-text="KHACH SAN RUBY LIGHT"
                                alt="Dự án khách sạn Ruby Light"
                                referrerpolicy="no-referrer"
                                onerror="handleDriveImgError(this)"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col justify-between">
                            <h3 class="text-sm sm:text-[15px] font-bold text-gray-900 group-hover:text-brand leading-snug">
                                DỰ ÁN KHÁCH SẠN RUBY LIGHT
                            </h3>
                            <p class="text-xs text-gray-500 mt-2">Hạng mục: Cửa kính cường lực sảnh chính, vách kính &amp; lan can kính.</p>
                        </div>
                    </article>

                    <!-- Dự án 4 -->
                    <article onclick="openProjectModal(3)" class="cursor-pointer group bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1za_IJpAm850uulT6IuhBsk1THb3LuPuc&sz=w900"
                                data-gdrive-id="1za_IJpAm850uulT6IuhBsk1THb3LuPuc"
                                data-fallback-text="RAON DA NANG BEACH HOTEL"
                                alt="Thi công dự án Raon Đà Nẵng Beach Hotel"
                                referrerpolicy="no-referrer"
                                onerror="handleDriveImgError(this)"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col justify-between">
                            <h3 class="text-sm sm:text-[15px] font-bold text-gray-900 group-hover:text-brand leading-snug">
                                THI CÔNG DỰ ÁN RAON ĐÀ NẴNG BEACH HOTEL
                            </h3>
                            <p class="text-xs text-gray-500 mt-2">Hạng mục: Hệ cửa nhôm kính chống bão biển &amp; phòng tắm kính cường lực.</p>
                        </div>
                    </article>

                    <!-- Dự án 5 -->
                    <article onclick="openProjectModal(4)" class="cursor-pointer group bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1WRgx-EUIrn8IKFZdpmdv6Z2Xyb7L8_64&sz=w900"
                                data-gdrive-id="1WRgx-EUIrn8IKFZdpmdv6Z2Xyb7L8_64"
                                data-fallback-text="KHACH SAN JOLIA"
                                alt="Thi công dự án khách sạn Jolia"
                                referrerpolicy="no-referrer"
                                onerror="handleDriveImgError(this)"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col justify-between">
                            <h3 class="text-sm sm:text-[15px] font-bold text-gray-900 group-hover:text-brand leading-snug">
                                THI CÔNG DỰ ÁN KHÁCH SẠN JOLIA
                            </h3>
                            <p class="text-xs text-gray-500 mt-2">Hạng mục: Cửa kính tự động mặt tiền &amp; cửa nhôm Xingfa cách âm.</p>
                        </div>
                    </article>

                    <!-- Dự án 6 -->
                    <article onclick="openProjectModal(5)" class="cursor-pointer group bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1-C5bdt4K-PpLX_KqSN6QAR5ULo1WnNzt&sz=w900"
                                data-gdrive-id="1-C5bdt4K-PpLX_KqSN6QAR5ULo1WnNzt"
                                data-fallback-text="KHACH SAN SOHO"
                                alt="Thi công dự án khách sạn Soho"
                                referrerpolicy="no-referrer"
                                onerror="handleDriveImgError(this)"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col justify-between">
                            <h3 class="text-sm sm:text-[15px] font-bold text-gray-900 group-hover:text-brand leading-snug">
                                THI CÔNG DỰ ÁN KHÁCH SẠN SOHO
                            </h3>
                            <p class="text-xs text-gray-500 mt-2">Hạng mục: Thi công trọn gói nhôm kính nội ngoại thất khách sạn.</p>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- SECTION 6: BẢNG BÁO GIÁ & FORM YÊU CẦU BÁO GIÁ TẠI TRANG CHỦ -->
        <section id="bao-gia" class="py-8 sm:py-12 bg-white">
            <div class="flatsome-container">
                <div class="section-title-bar">
                    <h2 class="text-base sm:text-xl lg:text-2xl font-extrabold text-brand uppercase text-center tracking-tight">
                        Bảng Giá Tham Khảo &amp; Đăng Ký Nhận Báo Giá
                    </h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
                    <!-- Cột trái: Bảng giá tham khảo -->
                    <div class="lg:col-span-7 bg-white border border-gray-200 rounded-xl overflow-hidden shadow-sm">
                        <div class="bg-brand text-white px-4 py-3 font-bold text-sm sm:text-base">
                            Bảng Báo Giá Thi Công Nhôm Kính Tại Đà Nẵng (VNĐ/m²)
                        </div>
                        <div class="overflow-x-auto">
                            <table class="w-full text-left border-collapse text-xs sm:text-sm">
                                <thead>
                                    <tr class="bg-gray-50 border-b border-gray-200 text-gray-700">
                                        <th class="py-3 px-4 font-bold">Hạng mục sản phẩm</th>
                                        <th class="py-3 px-3 font-bold">Quy cách tiêu chuẩn</th>
                                        <th class="py-3 px-4 font-bold text-right">Đơn giá ưu đãi</th>
                                    </tr>
                                </thead>
                                <tbody class="divide-y divide-gray-100">
                                    <tr class="hover:bg-blue-50/40">
                                        <td class="py-3 px-4 font-semibold text-gray-900">Cửa sổ mở hất / mở quay Xingfa</td>
                                        <td class="py-3 px-3 text-gray-600">Hệ 55 dày 1.4mm, kính 8mm</td>
                                        <td class="py-3 px-4 text-right font-bold text-brand-accent whitespace-nowrap">1.690.000 ₫/m²</td>
                                    </tr>
                                    <tr class="hover:bg-blue-50/40">
                                        <td class="py-3 px-4 font-semibold text-gray-900">Cửa đi mở quay 1 - 2 cánh Xingfa</td>
                                        <td class="py-3 px-3 text-gray-600">Hệ 55 dày 2.0mm, tem đỏ</td>
                                        <td class="py-3 px-4 text-right font-bold text-brand-accent whitespace-nowrap">1.890.000 ₫/m²</td>
                                    </tr>
                                    <tr class="hover:bg-blue-50/40">
                                        <td class="py-3 px-4 font-semibold text-gray-900">Cửa đi mở quay 3 - 4 cánh Xingfa</td>
                                        <td class="py-3 px-3 text-gray-600">Hệ 55 dày 2.0mm, phụ kiện Kinlong</td>
                                        <td class="py-3 px-4 text-right font-bold text-brand-accent whitespace-nowrap">1.990.000 ₫/m²</td>
                                    </tr>
                                    <tr class="hover:bg-blue-50/40">
                                        <td class="py-3 px-4 font-semibold text-gray-900">Cửa đi xếp trượt nhôm Xingfa</td>
                                        <td class="py-3 px-3 text-gray-600">Hệ 63 dày 2.0mm, mở rộng tối đa</td>
                                        <td class="py-3 px-4 text-right font-bold text-brand-accent whitespace-nowrap">2.190.000 ₫/m²</td>
                                    </tr>
                                    <tr class="hover:bg-blue-50/40">
                                        <td class="py-3 px-4 font-semibold text-gray-900">Cửa kính cường lực / Phòng tắm kính</td>
                                        <td class="py-3 px-3 text-gray-600">Kính tôi 10mm - 12mm, phụ kiện VVP</td>
                                        <td class="py-3 px-4 text-right font-bold text-brand-accent whitespace-nowrap">750.000 ₫/m²</td>
                                    </tr>
                                    <tr class="hover:bg-blue-50/40">
                                        <td class="py-3 px-4 font-semibold text-gray-900">Cầu thang kính &amp; Kính ốp bếp màu</td>
                                        <td class="py-3 px-3 text-gray-600">Kính cường lực 8mm - 12mm</td>
                                        <td class="py-3 px-4 text-right font-bold text-brand-accent whitespace-nowrap">850.000 ₫/md</td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                        <div class="px-4 py-3 bg-brand-light/50 text-xs text-gray-600 border-t border-gray-100">
                            Miễn phí khảo sát, đo đạc, thiết kế bản vẽ và vận chuyển lắp đặt tại khu vực nội thành Đà Nẵng.
                        </div>
                    </div>

                    <!-- Cột phải: Form Yêu Cầu & Nhận Báo Giá Trang Chủ -->
                    <div class="lg:col-span-5 bg-brand-light/40 border border-blue-200 rounded-xl p-5 sm:p-6 shadow-sm">
                        <h3 class="text-base sm:text-lg font-extrabold text-brand uppercase mb-1">
                            Đăng Ký Nhận Báo Giá Chi Tiết
                        </h3>
                        <p class="text-xs sm:text-sm text-gray-600 mb-4">
                            Để lại thông tin bên dưới, kỹ thuật viên Thông Nguyễn sẽ liên hệ tư vấn &amp; gửi bảng dự toán trong 15 phút.
                        </p>

                        <form id="quote-form" class="space-y-3.5">
                            <div>
                                <label for="q-name" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand">
                            </div>
                            <div>
                                <label for="q-phone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                <input id="q-phone" type="tel" required placeholder="Ví dụ: 0782 668 087" class="w-full px-3.5 py-2.5 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand">
                            </div>
                            <div>
                                <label for="q-category" class="block text-xs font-semibold text-gray-700 mb-1">Hạng mục cần báo giá</label>
                                <select id="q-category" class="w-full px-3.5 py-2.5 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand">
                                    <option value="Cửa nhôm Xingfa">Cửa nhôm Xingfa (1 - 5 cánh, xếp trượt)</option>
                                    <option value="Cửa kính cường lực">Cửa kính cường lực</option>
                                    <option value="Cửa nhựa lõi thép">Cửa nhựa lõi thép</option>
                                    <option value="Cửa kính tự động">Cửa kính tự động</option>
                                    <option value="Cầu thang kính">Cầu thang kính</option>
                                    <option value="Kính ốp bếp">Kính ốp bếp</option>
                                    <option value="Phòng tắm kính">Phòng tắm kính</option>
                                    <option value="Thi công trọn gói công trình">Thi công trọn gói công trình</option>
                                </select>
                            </div>
                            <div>
                                <label for="q-note" class="block text-xs font-semibold text-gray-700 mb-1">Kích thước sơ bộ / Địa chỉ công trình</label>
                                <textarea id="q-note" rows="3" placeholder="Nhập diện tích ước tính hoặc yêu cầu cụ thể..." class="w-full px-3.5 py-2 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand"></textarea>
                            </div>
                            <button type="submit" class="w-full py-3 bg-brand hover:bg-brand-dark text-white font-bold text-sm rounded-lg shadow transition">
                                Gửi Yêu Cầu Báo Giá Ngay
                            </button>
                            <!-- Thông báo gửi form thành công (không dùng alert) -->
                            <div id="quote-success-msg" class="hidden p-3 rounded-lg bg-green-50 border border-green-200 text-green-800 text-xs sm:text-sm font-medium">
                                Đã tiếp nhận yêu cầu báo giá thành công! Nhôm Kính Thông Nguyễn sẽ liên hệ với bạn sớm nhất qua số <strong>0782.668.087</strong>.
                            </div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 7: DANH MỤC CÁC BÀI VIẾT / TIN TỨC NỔI BẬT TRANG CHỦ -->
        <section id="tin-tuc" class="py-8 sm:py-12 bg-gray-50 border-y border-gray-100">
            <div class="flatsome-container">
                <div class="section-title-bar">
                    <h2 class="text-base sm:text-xl lg:text-2xl font-extrabold text-brand uppercase text-center tracking-tight">
                        Tin Tức &amp; Kinh Nghiệm Nhôm Kính
                    </h2>
                </div>

                <!-- Danh mục lọc bài viết -->
                <div class="flex flex-wrap items-center justify-center gap-2 mb-6">
                    <button type="button" onclick="filterArticles('all', this)" class="article-tab-btn px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-semibold bg-brand text-white transition">
                        Tất cả bài viết
                    </button>
                    <button type="button" onclick="filterArticles('xingfa', this)" class="article-tab-btn px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-semibold bg-white text-gray-700 border border-gray-200 hover:border-brand hover:text-brand transition">
                        Kiến thức Nhôm Xingfa
                    </button>
                    <button type="button" onclick="filterArticles('kinh', this)" class="article-tab-btn px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-semibold bg-white text-gray-700 border border-gray-200 hover:border-brand hover:text-brand transition">
                        Tư vấn Kính Cường Lực
                    </button>
                    <button type="button" onclick="filterArticles('baogia', this)" class="article-tab-btn px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-semibold bg-white text-gray-700 border border-gray-200 hover:border-brand hover:text-brand transition">
                        Kinh nghiệm thi công
                    </button>
                </div>

                <!-- Lưới bài viết -->
                <div id="articles-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-5">
                    <!-- Render từ JS để bấm đọc chi tiết trực tiếp trong modal -->
                </div>
            </div>
        </section>

        <!-- SECTION 8: ĐỐI TÁC CỦA CHÚNG TÔI (6 logo đối tác từ Google Drive) -->
        <section class="py-8 sm:py-10 bg-white">
            <div class="flatsome-container">
                <div class="section-title-bar">
                    <h2 class="text-base sm:text-xl lg:text-2xl font-extrabold text-brand uppercase text-center tracking-tight">
                        Đối Tác Của Chúng Tôi
                    </h2>
                </div>
                <div class="grid grid-cols-3 md:grid-cols-6 gap-3 sm:gap-4 items-center">
                    <div class="bg-white border border-gray-200 rounded-xl p-3 h-20 sm:h-24 flex items-center justify-center hover:border-brand transition">
                        <img src="https://drive.google.com/thumbnail?id=13il4TeS8ZnrK0CD4VDPMdNX3EKxY8AFk&sz=w400" data-gdrive-id="13il4TeS8ZnrK0CD4VDPMdNX3EKxY8AFk" data-fallback-text="DOI TAC 1" alt="Đối tác nhôm kính 1" referrerpolicy="no-referrer" onerror="handleDriveImgError(this)" class="max-h-full max-w-full object-contain">
                    </div>
                    <div class="bg-white border border-gray-200 rounded-xl p-3 h-20 sm:h-24 flex items-center justify-center hover:border-brand transition">
                        <img src="https://drive.google.com/thumbnail?id=1QRcPtjWfg5PEQXw6UMg6ZylQhg8BpzUq&sz=w400" data-gdrive-id="1QRcPtjWfg5PEQXw6UMg6ZylQhg8BpzUq" data-fallback-text="DOI TAC 2" alt="Đối tác nhôm kính 2" referrerpolicy="no-referrer" onerror="handleDriveImgError(this)" class="max-h-full max-w-full object-contain">
                    </div>
                    <div class="bg-white border border-gray-200 rounded-xl p-3 h-20 sm:h-24 flex items-center justify-center hover:border-brand transition">
                        <img src="https://drive.google.com/thumbnail?id=1-Ka-zScPzx653Tg2oWE9-qmFtTdn3Svn&sz=w400" data-gdrive-id="1-Ka-zScPzx653Tg2oWE9-qmFtTdn3Svn" data-fallback-text="DOI TAC 3" alt="Đối tác nhôm kính 3" referrerpolicy="no-referrer" onerror="handleDriveImgError(this)" class="max-h-full max-w-full object-contain">
                    </div>
                    <div class="bg-white border border-gray-200 rounded-xl p-3 h-20 sm:h-24 flex items-center justify-center hover:border-brand transition">
                        <img src="https://drive.google.com/thumbnail?id=1Oy52Wdfy5x6DKF1lyfYxpZTD5fvGH5vT&sz=w400" data-gdrive-id="1Oy52Wdfy5x6DKF1lyfYxpZTD5fvGH5vT" data-fallback-text="DOI TAC 4" alt="Đối tác nhôm kính 4" referrerpolicy="no-referrer" onerror="handleDriveImgError(this)" class="max-h-full max-w-full object-contain">
                    </div>
                    <div class="bg-white border border-gray-200 rounded-xl p-3 h-20 sm:h-24 flex items-center justify-center hover:border-brand transition">
                        <img src="https://drive.google.com/thumbnail?id=1SDcarhnX0yypmqdbawICjYBRtFnKngn-&sz=w400" data-gdrive-id="1SDcarhnX0yypmqdbawICjYBRtFnKngn-" data-fallback-text="DOI TAC 5" alt="Đối tác nhôm kính 5" referrerpolicy="no-referrer" onerror="handleDriveImgError(this)" class="max-h-full max-w-full object-contain">
                    </div>
                    <div class="bg-white border border-gray-200 rounded-xl p-3 h-20 sm:h-24 flex items-center justify-center hover:border-brand transition">
                        <img src="https://drive.google.com/thumbnail?id=1Ua4C1iiZqrjkWx-3h2quvqM0w_Xj33fg&sz=w400" data-gdrive-id="1Ua4C1iiZqrjkWx-3h2quvqM0w_Xj33fg" data-fallback-text="DOI TAC 6" alt="Đối tác nhôm kính 6" referrerpolicy="no-referrer" onerror="handleDriveImgError(this)" class="max-h-full max-w-full object-contain">
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 9: GOOGLE MAP (293 Tôn Đản, Cẩm Lệ, Đà Nẵng) & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ -->
        <section id="lien-he" class="py-8 sm:py-12 bg-gray-50 border-t border-gray-200">
            <div class="flatsome-container">
                <div class="section-title-bar">
                    <h2 class="text-base sm:text-xl lg:text-2xl font-extrabold text-brand uppercase text-center tracking-tight">
                        Bản Đồ Chỉ Đường &amp; Kết Nối Fanpage
                    </h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
                    <!-- Bản đồ Google Map -->
                    <div class="lg:col-span-7 bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm flex flex-col">
                        <div class="px-4 py-3 border-b border-gray-100 flex flex-wrap items-center justify-between gap-2">
                            <div>
                                <h3 class="text-sm sm:text-base font-bold text-gray-900">Xưởng &amp; Showroom Nhôm Kính Thông Nguyễn</h3>
                                <p class="text-xs text-gray-600">293 Tôn Đản, P. Hòa An, Q. Cẩm Lệ, TP. Đà Nẵng</p>
                            </div>
                            <a href="https://www.google.com/maps/search/?api=1&query=293+T%C3%B4n+%C4%90%E1%BA%A3n,+C%E1%BA%A9m+L%E1%BB%87,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap">
                                Mở trên Google Maps &rarr;
                            </a>
                        </div>
                        <div class="w-full h-[280px] sm:h-[330px] flex-1 bg-gray-100">
                            <iframe
                                title="Bản đồ Nhôm Kính Thông Nguyễn - 293 Tôn Đản, Cẩm Lệ, Đà Nẵng"
                                src="https://maps.google.com/maps?q=293%20T%C3%B4n%20%C4%90%E1%BA%A3n,%20C%E1%BA%A9m%20L%E1%BB%87,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                                allowfullscreen
                            ></iframe>
                        </div>
                    </div>

                    <!-- Fanpage Facebook ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm flex flex-col">
                        <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between">
                            <div class="flex items-center gap-2">
                                <span class="w-6 h-6 rounded-full bg-[#1877F2] text-white flex items-center justify-center">
                                    <svg class="w-3.5 h-3.5" fill="currentColor" viewBox="0 0 24 24">
                                        <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.879V14.89h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.989C18.343 21.129 22 16.99 22 12z"/>
                                    </svg>
                                </span>
                                <h3 class="text-sm sm:text-base font-bold text-gray-900">Fanpage Facebook Chính Thức</h3>
                            </div>
                        </div>

                        <!-- Card giao diện Fanpage trực quan, hiển thị đẹp mọi thiết bị -->
                        <div class="p-4 flex-1 flex flex-col justify-between gap-4">
                            <div class="relative rounded-xl overflow-hidden border border-gray-200">
                                <!-- Ảnh bìa Fanpage -->
                                <div class="h-32 sm:h-36 w-full relative bg-brand-dark">
                                    <img
                                        src="https://drive.google.com/thumbnail?id=1wH-JJ2rOYRmDGsNapl3bIBjfiG3Qm6zZ&sz=w800"
                                        data-gdrive-id="1wH-JJ2rOYRmDGsNapl3bIBjfiG3Qm6zZ"
                                        data-fallback-text="FANPAGE NHOM KINH THONG NGUYEN"
                                        alt="Ảnh bìa Fanpage Nhôm Kính Thông Nguyễn"
                                        referrerpolicy="no-referrer"
                                        onerror="handleDriveImgError(this)"
                                        class="w-full h-full object-cover opacity-80"
                                    >
                                    <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent"></div>
                                    <div class="absolute bottom-3 left-3 right-3 flex items-center gap-3">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1-nJFpwK2E2pCJ09DaUw_ZE1NyeMMZCkd&sz=w200"
                                            data-gdrive-id="1-nJFpwK2E2pCJ09DaUw_ZE1NyeMMZCkd"
                                            data-fallback-text="TN"
                                            alt="Avatar Fanpage"
                                            referrerpolicy="no-referrer"
                                            onerror="handleDriveImgError(this)"
                                            class="w-12 h-12 rounded-lg bg-white p-1 object-contain shadow border border-white shrink-0"
                                        >
                                        <div class="text-white min-w-0">
                                            <div class="font-bold text-sm sm:text-base truncate">Nhôm Kính Thông Nguyễn - Đà Nẵng</div>
                                            <div class="text-xs text-gray-200">Cửa Nhôm Xingfa • Kính Cường Lực • 0782.668.087</div>
                                        </div>
                                    </div>
                                </div>

                                <!-- Nội dung cập nhật mới trên Fanpage -->
                                <div class="p-3.5 bg-gray-50 text-xs sm:text-sm text-gray-700 space-y-2">
                                    <p class="leading-relaxed">
                                        Cập nhật hình ảnh thi công thực tế hàng ngày, bảng giá nhôm Xingfa nhập khẩu và các chương trình ưu đãi lắp đặt trọn gói tại Đà Nẵng.
                                    </p>
                                    <div class="flex flex-wrap items-center gap-2 pt-1">
                                        <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3.5 py-2 bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold rounded-lg transition">
                                            <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M14 9V5a3 3 0 00-3-3l-4 9v11h11.28a2 2 0 002-1.7l1.38-9a2 2 0 00-2-2.3zM7 22H4a2 2 0 01-2-2v-7a2 2 0 012-2h3"/></svg>
                                            Thích &amp; Theo dõi Trang
                                        </a>
                                        <a href="https://zalo.me/0782668087" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3.5 py-2 bg-white hover:bg-blue-50 text-brand border border-brand text-xs font-bold rounded-lg transition">
                                            Nhắn tin Zalo tư vấn
                                        </a>
                                    </div>
                                </div>
                            </div>

                            <!-- Thông tin liên hệ nhanh -->
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-xs">
                                <div class="p-3 rounded-lg bg-brand-light/60 border border-blue-100">
                                    <div class="text-gray-500">Hotline hỗ trợ 24/7</div>
                                    <a href="tel:0782668087" class="font-extrabold text-sm text-brand-accent">0782.668.087</a>
                                </div>
                                <div class="p-3 rounded-lg bg-brand-light/60 border border-blue-100">
                                    <div class="text-gray-500">Website chính thức</div>
                                    <div class="font-bold text-sm text-brand truncate">nhomkinhthongnguyen.com</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- ==================== FOOTER FLATSOME ==================== -->
    <footer class="w-full bg-[#092852] text-gray-200 pt-10 pb-6">
        <div class="flatsome-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/15">
                <!-- Cột 1: Thông tin công ty -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://drive.google.com/thumbnail?id=1-nJFpwK2E2pCJ09DaUw_ZE1NyeMMZCkd&sz=w300"
                            data-gdrive-id="1-nJFpwK2E2pCJ09DaUw_ZE1NyeMMZCkd"
                            data-fallback-text="THONG NGUYEN"
                            alt="Logo Nhôm Kính Thông Nguyễn"
                            referrerpolicy="no-referrer"
                            onerror="handleDriveImgError(this)"
                            class="h-10 w-auto bg-white p-1 rounded object-contain"
                        >
                        <div class="font-extrabold text-sm text-white uppercase leading-tight">
                            Nhôm Kính<br>Thông Nguyễn
                        </div>
                    </div>
                    <ul class="text-xs sm:text-sm space-y-2 text-blue-100/90">
                        <li><strong class="text-white">Địa chỉ:</strong> 293 Tôn Đản, Cẩm Lệ, Đà Nẵng</li>
                        <li><strong class="text-white">Hotline / Zalo:</strong> <a href="tel:0782668087" class="text-amber-300 font-bold hover:underline">0782.668.087</a></li>
                        <li><strong class="text-white">Website:</strong> nhomkinhthongnguyen.com</li>
                        <li><strong class="text-white">Giờ làm việc:</strong> 07:30 – 20:00 (Thứ 2 – Chủ Nhật)</li>
                    </ul>
                </div>

                <!-- Cột 2: Cửa nhôm Xingfa -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3 pb-1.5 border-b border-white/20">
                        Cửa Nhôm Xingfa
                    </h4>
                    <ul class="space-y-2 text-xs sm:text-sm text-blue-100/90">
                        <li><a href="#san-pham" onclick="filterProductsByKeyword('1 cánh')" class="hover:text-white transition">Cửa nhôm xingfa 1 cánh</a></li>
                        <li><a href="#san-pham" onclick="filterProductsByKeyword('2 cánh')" class="hover:text-white transition">Cửa nhôm xingfa 2 cánh</a></li>
                        <li><a href="#san-pham" onclick="filterProductsByKeyword('3 cánh')" class="hover:text-white transition">Cửa nhôm xingfa 3 cánh</a></li>
                        <li><a href="#san-pham" onclick="filterProductsByKeyword('4 cánh')" class="hover:text-white transition">Cửa nhôm xingfa 4 cánh</a></li>
                        <li><a href="#san-pham" onclick="filterProductsByKeyword('Xếp Trượt')" class="hover:text-white transition">Cửa nhôm xingfa 5 cánh &amp; xếp trượt</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Danh mục sản phẩm -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3 pb-1.5 border-b border-white/20">
                        Danh Mục Sản Phẩm
                    </h4>
                    <ul class="space-y-2 text-xs sm:text-sm text-blue-100/90">
                        <li><a href="#san-pham" class="hover:text-white transition">Cửa nhôm Xingfa Đà Nẵng</a></li>
                        <li><a href="#danh-muc-san-pham" class="hover:text-white transition">Cửa nhựa lõi thép</a></li>
                        <li><a href="#danh-muc-san-pham" class="hover:text-white transition">Cửa kính tự động</a></li>
                        <li><a href="#danh-muc-san-pham" class="hover:text-white transition">Cầu thang kính cường lực</a></li>
                        <li><a href="#danh-muc-san-pham" class="hover:text-white transition">Kính ốp bếp &amp; Phòng tắm kính</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Cam kết dịch vụ -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3 pb-1.5 border-b border-white/20">
                        Chính Sách &amp; Cam Kết
                    </h4>
                    <ul class="space-y-2 text-xs sm:text-sm text-blue-100/90">
                        <li>Nhôm Xingfa nhập khẩu chính hãng 100%</li>
                        <li>Phụ kiện đồng bộ bảo hành dài hạn</li>
                        <li>Khảo sát, đo đạc, báo giá miễn phí tại Đà Nẵng</li>
                        <li>Thi công đúng tiến độ, thẩm mỹ sắc nét</li>
                        <li>Hỗ trợ bảo trì nhanh chóng 24/7</li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-blue-200/80">
                <p>Copyright 2026 &copy; Bản quyền thuộc về <strong class="text-white">Nhôm Kính Thông Nguyễn</strong> (nhomkinhthongnguyen.com)</p>
                <p>293 Tôn Đản, Cẩm Lệ, Đà Nẵng • Hotline: 0782.668.087</p>
            </div>
        </div>
    </footer>

    <!-- ==================== NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
    <!-- Phiên bản Máy tính (Floating dock góc dưới bên phải) -->
    <div class="hidden lg:flex fixed right-4 bottom-5 z-40 flex-col items-end gap-2.5">
        <a href="https://zalo.me/0782668087" target="_blank" rel="noopener noreferrer" class="pulse-brand flex items-center gap-2.5 bg-[#0068FF] hover:bg-blue-700 text-white px-4 py-2.5 rounded-full shadow-lg transition">
            <span class="font-extrabold text-xs bg-white text-[#0068FF] px-1.5 py-0.5 rounded">Zalo</span>
            <span class="text-xs font-bold whitespace-nowrap">Chat Zalo</span>
        </a>
        <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="flex items-center gap-2.5 bg-[#1877F2] hover:bg-blue-800 text-white px-4 py-2.5 rounded-full shadow-lg transition">
            <svg class="w-4 h-4 shrink-0" fill="currentColor" viewBox="0 0 24 24">
                <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.879V14.89h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.989C18.343 21.129 22 16.99 22 12z"/>
            </svg>
            <span class="text-xs font-bold whitespace-nowrap">Facebook</span>
        </a>
        <a href="tel:0782668087" class="pulse-hotline flex items-center gap-2.5 bg-brand-accent hover:bg-red-700 text-white px-4 py-2.5 rounded-full shadow-lg transition">
            <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
            </svg>
            <span class="text-xs font-extrabold whitespace-nowrap">0782.668.087</span>
        </a>
    </div>

    <!-- Phiên bản Điện thoại (Thanh liên hệ cố định dưới đáy màn hình, 3 nút đều nhau, không tràn viền) -->
    <div class="lg:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-gray-200 shadow-[0_-4px_12px_rgba(0,0,0,0.08)] grid grid-cols-3 gap-1.5 p-1.5">
        <a href="https://zalo.me/0782668087" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#0068FF] text-white text-xs font-bold">
            <span class="bg-white text-[#0068FF] px-1 py-0.5 rounded text-[10px] font-extrabold leading-none">Zalo</span>
            <span>Chat Zalo</span>
        </a>
        <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#1877F2] text-white text-xs font-bold">
            <svg class="w-4 h-4 shrink-0" fill="currentColor" viewBox="0 0 24 24">
                <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.879V14.89h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.989C18.343 21.129 22 16.99 22 12z"/>
            </svg>
            <span>Facebook</span>
        </a>
        <a href="tel:0782668087" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-brand-accent text-white text-xs font-bold">
            <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
            </svg>
            <span>Hotline</span>
        </a>
    </div>

    <!-- ==================== NGĂN KÉO GIỎ HÀNG (CART DRAWER) ==================== -->
    <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="cart-drawer" class="fixed top-0 right-0 h-full w-[90%] max-w-[380px] bg-white z-50 transform translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 border-b border-gray-200 bg-brand text-white">
            <h3 class="font-bold text-sm uppercase">Giỏ Hàng Của Bạn</h3>
            <button id="cart-close-btn" type="button" aria-label="Đóng giỏ hàng" class="p-1.5 rounded hover:bg-brand-dark">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
        </div>
        <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3">
            <!-- Danh sách sản phẩm trong giỏ -->
        </div>
        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="text-gray-600 font-medium">Tạm tính (theo m²):</span>
                <span id="cart-total-price" class="text-base font-extrabold text-brand-accent">0 ₫</span>
            </div>
            <button type="button" onclick="checkoutToQuoteForm()" class="w-full py-2.5 bg-brand hover:bg-brand-dark text-white text-sm font-bold rounded-lg transition">
                Gửi Yêu Cầu Báo Giá Giỏ Hàng
            </button>
        </div>
    </aside>

    <!-- ==================== MODAL CHI TIẾT (SẢN PHẨM / DỰ ÁN / BÀI VIẾT) ==================== -->
    <div id="detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3 sm:p-5">
        <div class="bg-white rounded-2xl w-full max-w-2xl max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button id="detail-modal-close" type="button" aria-label="Đóng cửa sổ" class="sticky top-3 float-right mr-3 mt-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
            <div id="detail-modal-body" class="p-5 sm:p-6"></div>
        </div>
    </div>

    <!-- Hộp thông báo Toast nhỏ gọn (thay thế hoàn toàn alert) -->
    <div id="toast-box" class="fixed top-20 right-4 z-50 hidden bg-gray-900 text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-lg shadow-lg"></div>

    <!-- ==================== JAVASCRIPT XỬ LÝ TƯƠNG TÁC ==================== -->
    <script>
        /* ---------------- 1. XỬ LÝ FALLBACK ẢNH GOOGLE DRIVE ---------------- */
        function handleDriveImgError(img) {
            const driveId = img.getAttribute('data-gdrive-id');
            const step = parseInt(img.getAttribute('data-err-step') || '0', 10);
            const fallbackText = encodeURIComponent(img.getAttribute('data-fallback-text') || 'Nhom Kinh Thong Nguyen');

            if (step === 0 && driveId) {
                img.setAttribute('data-err-step', '1');
                img.src = `https://lh3.googleusercontent.com/d/${driveId}=w1000`;
            } else if (step === 1) {
                img.setAttribute('data-err-step', '2');
                img.src = `https://placehold.co/800x600/0B4DA2/FFFFFF?text=${fallbackText}`;
            }
        }

        /* ---------------- 2. DỮ LIỆU SẢN PHẨM THỰC TẾ ---------------- */
        const PRODUCTS = [
            {
                id: 1,
                name: 'Cửa đi quay mở 1 cánh nhôm xingfa',
                driveId: '1-0eBWGjPwzQ-C9c1Wjws9wt0gbsulkPm',
                price: 1890000,
                originalPrice: 2100000,
                discount: 10,
                tag: 'xingfa',
                specs: 'Nhôm Xingfa Quảng Đông hệ 55 dày 2.0mm, kính cường lực 8mm, phụ kiện Kinlong đồng bộ, gioăng kép EPDM kín khít.'
            },
            {
                id: 2,
                name: 'Cửa đi quay mở 2 cánh nhôm xingfa',
                driveId: '1h2r2rbPrEL7dgLE-MiE5lBBuE8gFNehb',
                price: 1950000,
                originalPrice: 2250000,
                discount: 13,
                tag: 'xingfa',
                specs: 'Nhôm Xingfa nhập khẩu tem đỏ hệ 55 dày 2.0mm, bản lề 3D chịu lực, khóa đa điểm an toàn cao, chống thấm nước tuyệt đối.'
            },
            {
                id: 3,
                name: 'Cửa đi quay mở 3 cánh nhôm xingfa',
                driveId: '17Qi2D8ntACnVrTeRPZ2V7rC0FmI8ecaR',
                price: 1990000,
                originalPrice: 2350000,
                discount: 15,
                tag: 'xingfa',
                specs: 'Thiết kế mở rộng linh hoạt cho mặt tiền vừa và lớn, thanh profile nhôm định hình nhiều khoang rỗng tăng cứng.'
            },
            {
                id: 4,
                name: 'Cửa đi quay mở 4 cánh nhôm xingfa',
                driveId: '1lxzMKWX3e_HJn7UELFZDOURuxh-NYZg-',
                price: 2050000,
                originalPrice: 2450000,
                discount: 16,
                tag: 'xingfa',
                specs: 'Mẫu cửa mặt tiền sang trọng cho nhà phố và biệt thự tại Đà Nẵng, chịu áp lực gió bão lớn, sơn tĩnh điện bền màu.'
            },
            {
                id: 5,
                name: 'Cửa Nhôm Xingfa Cửa Đi Xếp Trượt',
                driveId: '1lJpUJBpR_cJp8mIaZ4FnRTynQ_-paNwZ',
                price: 2190000,
                originalPrice: 2600000,
                discount: 16,
                tag: 'xingfa',
                specs: 'Hệ nhôm Xingfa 63 chuyên dụng cho cửa xếp gấp 3-4-5-6 cánh, giúp mở thông thoáng tối đa 95% diện tích ô chờ.'
            },
            {
                id: 6,
                name: 'Cửa sổ mở hất 2 cánh nhôm Xingfa',
                driveId: '11fS_oEeJtnDICQZ77fJlYl6GhHf-GOhA',
                price: 1690000,
                originalPrice: 1950000,
                discount: 13,
                tag: 'xingfa',
                specs: 'Nhôm Xingfa hệ 55 dày 1.4mm, bản lề chữ A chống gió đập, có thể mở lấy thoáng ngay cả khi trời mưa.'
            }
        ];

        /* ---------------- 3. DỮ LIỆU DỰ ÁN ĐÀ NẴNG ---------------- */
        const PROJECTS = [
            {
                title: 'DỰ ÁN RESORT MỸ SƠN 4 SAO “MY SON HERITAGE RESORT & SPA”',
                driveId: '1MmAfsyp3s3YCaEMymrkk8TZbD38jCsAQ',
                location: 'Quảng Nam – Đà Nẵng',
                desc: 'Thi công hoàn thiện hệ thống cửa nhôm Xingfa nhập khẩu cao cấp, cửa đi xếp trượt hướng vườn và vách kính cường lực cách âm tiêu chuẩn resort 4 sao.'
            },
            {
                title: 'THI CÔNG DỰ ÁN KHÁCH SẠN GODEN LINE',
                driveId: '1YeuDLiSXUK_Epupq9QiGzM90_EGW3Kfy',
                location: 'TP. Đà Nẵng',
                desc: 'Lắp đặt đồng bộ cửa sổ nhôm Xingfa chống ồn, cửa đi ban công kính cường lực an toàn và hệ thống vách tắm kính cho các tầng phòng nghỉ.'
            },
            {
                title: 'DỰ ÁN KHÁCH SẠN RUBY LIGHT',
                driveId: '1wH-JJ2rOYRmDGsNapl3bIBjfiG3Qm6zZ',
                location: 'TP. Đà Nẵng',
                desc: 'Cung cấp và lắp đặt cửa kính cường lực khu vực sảnh lễ tân, mặt dựng nhôm kính và hệ thống cửa nhôm Xingfa toàn bộ mặt tiền khách sạn.'
            },
            {
                title: 'THI CÔNG DỰ ÁN RAON ĐÀ NẴNG BEACH HOTEL',
                driveId: '1za_IJpAm850uulT6IuhBsk1THb3LuPuc',
                location: 'Khu vực biển Đà Nẵng',
                desc: 'Sử dụng nhôm Xingfa sơn tĩnh điện chống ăn mòn muối biển cùng phụ kiện inox cao cấp, đảm bảo vận hành êm ái và bền đẹp trước khí hậu ven biển.'
            },
            {
                title: 'THI CÔNG DỰ ÁN KHÁCH SẠN JOLIA',
                driveId: '1WRgx-EUIrn8IKFZdpmdv6Z2Xyb7L8_64',
                location: 'TP. Đà Nẵng',
                desc: 'Hoàn thiện cửa kính tự động sảnh chính, vách ngăn kính cường lực và toàn bộ cửa đi nhôm Xingfa màu xám ghi sang trọng.'
            },
            {
                title: 'THI CÔNG DỰ ÁN KHÁCH SẠN SOHO',
                driveId: '1-C5bdt4K-PpLX_KqSN6QAR5ULo1WnNzt',
                location: 'TP. Đà Nẵng',
                desc: 'Thi công trọn gói cửa nhôm kính cao cấp, lan can cầu thang kính và cabin phòng tắm kính đạt chuẩn kỹ thuật, bàn giao đúng tiến độ.'
            }
        ];

        /* ---------------- 4. DỮ LIỆU BÀI VIẾT TRANG CHỦ ---------------- */
        const ARTICLES = [
            {
                id: 1,
                category: 'xingfa',
                categoryLabel: 'Kiến thức Nhôm Xingfa',
                title: 'Cửa nhôm Xingfa có phù hợp với khí hậu mưa bão tại Đà Nẵng không?',
                date: '20/11/2026',
                driveId: '1zRlHJBAneXS7EQ1jdT__hVRCTf2mzOiX',
                excerpt: 'Thanh nhôm Xingfa dày 1.4mm – 2.0mm có gân gia cường và lớp sơn tĩnh điện ngoài trời chống ăn mòn muối biển hiệu quả.',
                content: 'Đà Nẵng là thành phố ven biển với đặc trưng nắng nóng mùa hè và gió bão lớn vào mùa mưa. Cửa nhôm Xingfa nhập khẩu chính hãng tem đỏ với cấu trúc khoang rỗng kèm 2 đường gân gia cường, kết hợp công nghệ ép góc thủy lực và hệ gioăng kép EPDM giúp ngăn nước mưa hắt tuyệt đối, chịu áp lực gió lên đến 1600 Pascal. Bề mặt sơn tĩnh điện đạt chuẩn quốc tế giúp cửa không bị oxy hóa hay bạc màu trong môi trường hơi muối biển.'
            },
            {
                id: 2,
                category: 'xingfa',
                categoryLabel: 'Kiến thức Nhôm Xingfa',
                title: 'Cách phân biệt nhôm Xingfa hệ 55, hệ 93 và hệ 63 khi làm nhà',
                date: '15/11/2026',
                driveId: '1lJpUJBpR_cJp8mIaZ4FnRTynQ_-paNwZ',
                excerpt: 'Hiểu đúng từng hệ nhôm giúp chủ nhà lựa chọn phương án đóng mở tối ưu diện tích và tiết kiệm chi phí nhất.',
                content: 'Trong thi công cửa nhôm Xingfa tại Đà Nẵng có 3 hệ phổ biến nhất: Hệ 55 dùng cho cửa đi mở quay (dày 2.0mm) và cửa sổ mở quay/mở hất (dày 1.4mm); Hệ 93 chuyên dùng cho cửa đi và cửa sổ mở trượt lùa giúp tiết kiệm không gian đóng mở; Hệ 63 dùng cho cửa đi xếp trượt nhiều cánh (3, 4, 5, 6 cánh) giúp mở rộng không gian tối đa cho nhà phố, quán cà phê và biệt thự.'
            },
            {
                id: 3,
                category: 'kinh',
                categoryLabel: 'Tư vấn Kính Cường Lực',
                title: 'Nên chọn kính cường lực 8mm, 10mm hay 12mm cho cầu thang và phòng tắm?',
                date: '10/11/2026',
                driveId: '1FnuITlKMjk-xTxkIV96ABv43S1PG--Ul',
                excerpt: 'Tư vấn độ dày kính chuẩn kỹ thuật đảm bảo độ chắc chắn, an toàn tuyệt đối và tối ưu ngân sách công trình.',
                content: 'Mỗi vị trí lắp đặt đòi hỏi độ dày kính cường lực khác nhau: Kính ốp bếp thường dùng kính 8mm sơn màu chịu nhiệt; Phòng tắm kính (cabin tắm) ưu tiên kính cường lực 10mm kết hợp phụ kiện inox 304 chống gỉ; Cửa kính cường lực bản lề sàn mặt tiền và cầu thang kính không trụ nên dùng kính 10mm đến 12mm để đảm bảo độ cứng vững và an toàn tối đa trong quá trình sử dụng lâu dài.'
            },
            {
                id: 4,
                category: 'baogia',
                categoryLabel: 'Kinh nghiệm thi công',
                title: 'Quy trình khảo sát, sản xuất và lắp đặt cửa nhôm kính chuẩn tại Thông Nguyễn',
                date: '05/11/2026',
                driveId: '1PIFP1UCQs_FIaKCgGwcJWt-5wTnST9iJ',
                excerpt: 'Minh bạch từ khâu đo đạc kích thước thực tế, báo giá chi tiết từng hạng mục đến bảo hành hậu mãi dài hạn.',
                content: 'Tại Nhôm Kính Thông Nguyễn (293 Tôn Đản, Cẩm Lệ, Đà Nẵng), mọi công trình đều thực hiện qua 5 bước rõ ràng: (1) Tiếp nhận yêu cầu và tư vấn mẫu phù hợp; (2) Kỹ thuật viên khảo sát đo đạc laser miễn phí tại công trình; (3) Lập báo giá chi tiết minh bạch không phát sinh; (4) Gia công chính xác tại xưởng và lắp đặt hoàn thiện sạch sẽ; (5) Nghiệm thu bàn giao và kích hoạt bảo hành dài hạn.'
            }
        ];

        /* ---------------- 5. TIỆN ÍCH ĐỊNH DẠNG TIỀN & TOAST ---------------- */
        function formatVND(amount) {
            return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + ' ₫';
        }

        let toastTimer = null;
        function showToast(message) {
            const toast = document.getElementById('toast-box');
            toast.textContent = message;
            toast.classList.remove('hidden');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.add('hidden');
            }, 2600);
        }

        /* ---------------- 6. RENDER SẢN PHẨM ---------------- */
        function renderProducts(list) {
            const grid = document.getElementById('products-grid');
            if (!list.length) {
                grid.innerHTML = `
                    <div class="col-span-2 md:col-span-3 bg-white rounded-xl border border-gray-200 p-8 text-center">
                        <p class="text-sm text-gray-600 mb-3">Không tìm thấy mẫu sản phẩm phù hợp với từ khóa của bạn.</p>
                        <button type="button" onclick="resetProductFilter()" class="px-4 py-2 bg-brand text-white text-xs sm:text-sm font-semibold rounded-lg">Xem lại tất cả sản phẩm</button>
                    </div>
                `;
                return;
            }

            grid.innerHTML = list.map(p => `
                <div class="bg-white rounded-xl border border-gray-200 shadow-sm hover:shadow-md hover:border-brand/40 transition flex flex-col overflow-hidden">
                    <!-- Khung ảnh có nhãn giảm giá % góc trên bên trái -->
                    <div class="relative aspect-[4/3] w-full bg-gray-100 overflow-hidden group cursor-pointer" onclick="openProductModal(${p.id})">
                        <span class="absolute top-2 left-2 z-10 bg-brand-accent text-white text-[11px] sm:text-xs font-extrabold px-2 py-0.5 rounded-md shadow">
                            -${p.discount}%
                        </span>
                        <img
                            src="https://drive.google.com/thumbnail?id=${p.driveId}&sz=w800"
                            data-gdrive-id="${p.driveId}"
                            data-fallback-text="${encodeURIComponent(p.name)}"
                            alt="${p.name}"
                            referrerpolicy="no-referrer"
                            onerror="handleDriveImgError(this)"
                            class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                        >
                        <div class="hidden sm:flex absolute inset-x-0 bottom-0 bg-brand/90 text-white text-xs font-semibold py-2 justify-center opacity-0 group-hover:opacity-100 transition">
                            Xem nhanh thông số
                        </div>
                    </div>

                    <!-- Thông tin sản phẩm: tên đầy đủ không cắt chữ, không tràn viền -->
                    <div class="p-2.5 sm:p-4 flex-1 flex flex-col justify-between gap-2.5">
                        <div>
                            <h3 onclick="openProductModal(${p.id})" class="cursor-pointer text-[13px] sm:text-[15px] font-bold text-gray-900 hover:text-brand leading-snug break-words whitespace-normal">
                                ${p.name}
                            </h3>
                            <div class="mt-2 flex flex-wrap items-baseline gap-x-2 gap-y-0.5">
                                <span class="text-sm sm:text-base font-extrabold text-brand-accent whitespace-nowrap">
                                    ${formatVND(p.price)}
                                </span>
                                <span class="text-[11px] sm:text-xs text-gray-400 line-through whitespace-nowrap">
                                    ${formatVND(p.originalPrice)}
                                </span>
                            </div>
                        </div>

                        <div class="flex items-center gap-1.5 pt-1">
                            <button type="button" onclick="addToCart(${p.id})" class="flex-1 py-2 px-2 bg-brand hover:bg-brand-dark text-white text-[11px] sm:text-xs font-bold rounded-lg transition text-center">
                                Mua hàng
                            </button>
                            <button type="button" onclick="openProductModal(${p.id})" class="py-2 px-2.5 bg-brand-light hover:bg-blue-100 text-brand text-[11px] sm:text-xs font-semibold rounded-lg transition shrink-0">
                                Chi tiết
                            </button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function filterProductsByKeyword(keyword) {
            const q = keyword.trim().toLowerCase();
            const filtered = PRODUCTS.filter(p => p.name.toLowerCase().includes(q) || p.specs.toLowerCase().includes(q));
            renderProducts(filtered);
            const bar = document.getElementById('product-filter-status');
            document.getElementById('product-filter-text').textContent = `Đang hiển thị kết quả cho: "${keyword}" (${filtered.length} sản phẩm)`;
            bar.classList.remove('hidden');
        }

        function filterProductsByTag(tag) {
            const filtered = PRODUCTS.filter(p => p.tag === tag);
            renderProducts(filtered);
            document.getElementById('product-filter-status').classList.add('hidden');
        }

        function resetProductFilter() {
            renderProducts(PRODUCTS);
            document.getElementById('product-filter-status').classList.add('hidden');
            const s1 = document.getElementById('header-search-input');
            const s2 = document.getElementById('mobile-search-input');
            if (s1) s1.value = '';
            if (s2) s2.value = '';
        }

        /* ---------------- 7. RENDER & LỌC BÀI VIẾT TRANG CHỦ ---------------- */
        function renderArticles(category = 'all') {
            const container = document.getElementById('articles-grid');
            const list = category === 'all' ? ARTICLES : ARTICLES.filter(a => a.category === category);

            container.innerHTML = list.map(a => `
                <article onclick="openArticleModal(${a.id})" class="cursor-pointer group bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
                        <img
                            src="https://drive.google.com/thumbnail?id=${a.driveId}&sz=w700"
                            data-gdrive-id="${a.driveId}"
                            data-fallback-text="TIN TUC NHOM KINH"
                            alt="${a.title}"
                            referrerpolicy="no-referrer"
                            onerror="handleDriveImgError(this)"
                            class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                        >
                    </div>
                    <div class="p-4 flex-1 flex flex-col justify-between gap-2">
                        <div>
                            <div class="text-[11px] font-semibold text-brand mb-1">${a.categoryLabel} • ${a.date}</div>
                            <h3 class="text-sm font-bold text-gray-900 group-hover:text-brand leading-snug">
                                ${a.title}
                            </h3>
                            <p class="text-xs text-gray-600 mt-1.5 leading-relaxed">${a.excerpt}</p>
                        </div>
                        <span class="text-xs font-bold text-brand group-hover:underline pt-1">Đọc tiếp &rarr;</span>
                    </div>
                </article>
            `).join('');
        }

        function filterArticles(category, btnEl) {
            document.querySelectorAll('.article-tab-btn').forEach(btn => {
                btn.classList.remove('bg-brand', 'text-white');
                btn.classList.add('bg-white', 'text-gray-700', 'border', 'border-gray-200');
            });
            btnEl.classList.remove('bg-white', 'text-gray-700', 'border', 'border-gray-200');
            btnEl.classList.add('bg-brand', 'text-white');
            renderArticles(category);
        }

        /* ---------------- 8. BANNER ĐÔI TỰ TRƯỢT + VUỐT CẢM ỨNG ---------------- */
        let currentBanner = 0;
        let bannerInterval = null;
        const bannerSlides = () => document.querySelectorAll('.banner-slide-item');
        const bannerDots = () => document.querySelectorAll('.banner-dot');

        function goToBanner(index) {
            const slides = bannerSlides();
            const dots = bannerDots();
            if (!slides.length) return;
            currentBanner = (index + slides.length) % slides.length;

            slides.forEach((slide, i) => {
                if (i === currentBanner) {
                    slide.classList.add('banner-slide-active');
                    slide.classList.remove('banner-slide-inactive');
                } else {
                    slide.classList.remove('banner-slide-active');
                    slide.classList.add('banner-slide-inactive');
                }
            });

            dots.forEach((dot, i) => {
                if (i === currentBanner) {
                    dot.classList.add('w-7', 'bg-white');
                    dot.classList.remove('w-2.5', 'bg-white/45');
                } else {
                    dot.classList.remove('w-7', 'bg-white');
                    dot.classList.add('w-2.5', 'bg-white/45');
                }
            });
        }

        function startBannerAutoPlay() {
            clearInterval(bannerInterval);
            bannerInterval = setInterval(() => goToBanner(currentBanner + 1), 5000);
        }

        /* ---------------- 9. GIỎ HÀNG TƯƠNG TÁC ---------------- */
        let cart = [];

        function addToCart(productId) {
            const product = PRODUCTS.find(p => p.id === productId);
            if (!product) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${product.name}" vào giỏ hàng`);
        }

        function changeCartQty(productId, delta) {
            const item = cart.find(i => i.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(i => i.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
            const totalPrice = cart.reduce((sum, i) => sum + i.price * i.qty, 0);
            document.getElementById('cart-badge-count').textContent = totalQty;
            document.getElementById('cart-total-price').textContent = formatVND(totalPrice);

            const container = document.getElementById('cart-items-container');
            if (!cart.length) {
                container.innerHTML = `<div class="text-center text-sm text-gray-500 py-10">Chưa có sản phẩm nào trong giỏ hàng.</div>`;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 bg-white border border-gray-200 rounded-xl">
                    <img
                        src="https://drive.google.com/thumbnail?id=${item.driveId}&sz=w200"
                        data-gdrive-id="${item.driveId}"
                        data-fallback-text="SP"
                        alt="${item.name}"
                        referrerpolicy="no-referrer"
                        onerror="handleDriveImgError(this)"
                        class="w-16 h-16 rounded-lg object-cover bg-gray-100 shrink-0"
                    >
                    <div class="flex-1 min-w-0">
                        <div class="text-xs font-bold text-gray-900 leading-snug break-words">${item.name}</div>
                        <div class="text-xs font-extrabold text-brand-accent mt-1">${formatVND(item.price)}</div>
                        <div class="flex items-center gap-2 mt-2">
                            <button type="button" onclick="changeCartQty(${item.id}, -1)" class="w-6 h-6 rounded bg-gray-100 hover:bg-gray-200 font-bold text-xs">-</button>
                            <span class="text-xs font-bold">${item.qty}</span>
                            <button type="button" onclick="changeCartQty(${item.id}, 1)" class="w-6 h-6 rounded bg-gray-100 hover:bg-gray-200 font-bold text-xs">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCart() {
            document.getElementById('cart-overlay').classList.remove('hidden');
            document.getElementById('cart-drawer').classList.remove('translate-x-full');
        }

        function closeCart() {
            document.getElementById('cart-overlay').classList.add('hidden');
            document.getElementById('cart-drawer').classList.add('translate-x-full');
        }

        function checkoutToQuoteForm() {
            if (cart.length) {
                const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join(', ');
                document.getElementById('q-note').value = `Yêu cầu báo giá các sản phẩm đã chọn: ${summary}`;
            }
            closeCart();
            document.getElementById('bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã chuyển danh sách sản phẩm sang form báo giá');
        }

        /* ---------------- 10. MODAL CHI TIẾT ---------------- */
        function openDetailModal(htmlContent) {
            const modal = document.getElementById('detail-modal');
            document.getElementById('detail-modal-body').innerHTML = htmlContent;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDetailModal() {
            const modal = document.getElementById('detail-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openProductModal(id) {
            const p = PRODUCTS.find(item => item.id === id);
            if (!p) return;
            openDetailModal(`
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
                    <div class="relative rounded-xl overflow-hidden bg-gray-100 border border-gray-200">
                        <span class="absolute top-2 left-2 bg-brand-accent text-white text-xs font-extrabold px-2.5 py-1 rounded-md">-${p.discount}%</span>
                        <img src="https://drive.google.com/thumbnail?id=${p.driveId}&sz=w800" data-gdrive-id="${p.driveId}" data-fallback-text="SAN PHAM" alt="${p.name}" referrerpolicy="no-referrer" onerror="handleDriveImgError(this)" class="w-full h-56 sm:h-64 object-cover">
                    </div>
                    <div class="space-y-3">
                        <h3 class="text-lg font-extrabold text-gray-900 leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2.5">
                            <span class="text-xl font-extrabold text-brand-accent">${formatVND(p.price)} / m²</span>
                            <span class="text-sm text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                        </div>
                        <p class="text-sm text-gray-600 leading-relaxed">${p.specs}</p>
                        <ul class="text-xs text-gray-600 space-y-1 bg-gray-50 p-3 rounded-lg">
                            <li>• Xuất xứ: Nhôm Xingfa chính hãng tem đỏ</li>
                            <li>• Lắp đặt: Miễn phí vận chuyển &amp; đo đạc tại Đà Nẵng</li>
                            <li>• Hotline tư vấn: <strong class="text-brand">0782.668.087</strong></li>
                        </ul>
                        <div class="flex gap-2 pt-2">
                            <button type="button" onclick="addToCart(${p.id}); closeDetailModal();" class="flex-1 py-2.5 bg-brand hover:bg-brand-dark text-white text-sm font-bold rounded-lg">Thêm vào giỏ</button>
                            <a href="tel:0782668087" class="px-4 py-2.5 bg-brand-accent hover:bg-red-700 text-white text-sm font-bold rounded-lg">Gọi ngay</a>
                        </div>
                    </div>
                </div>
            `);
        }

        function openProjectModal(index) {
            const pr = PROJECTS[index];
            if (!pr) return;
            openDetailModal(`
                <div class="space-y-4">
                    <img src="https://drive.google.com/thumbnail?id=${pr.driveId}&sz=w1000" data-gdrive-id="${pr.driveId}" data-fallback-text="DU AN" alt="${pr.title}" referrerpolicy="no-referrer" onerror="handleDriveImgError(this)" class="w-full max-h-[340px] object-cover rounded-xl">
                    <div>
                        <div class="text-xs font-bold text-brand uppercase">Công trình tiêu biểu • ${pr.location}</div>
                        <h3 class="text-lg font-extrabold text-gray-900 mt-1">${pr.title}</h3>
                        <p class="text-sm text-gray-600 leading-relaxed mt-2">${pr.desc}</p>
                    </div>
                    <div class="pt-2 flex flex-wrap gap-2">
                        <a href="#bao-gia" onclick="closeDetailModal()" class="px-5 py-2.5 bg-brand hover:bg-brand-dark text-white text-sm font-bold rounded-lg">Nhận báo giá công trình tương tự</a>
                        <a href="tel:0782668087" class="px-5 py-2.5 bg-brand-light text-brand text-sm font-bold rounded-lg">Hotline: 0782.668.087</a>
                    </div>
                </div>
            `);
        }

        function openArticleModal(id) {
            const a = ARTICLES.find(item => item.id === id);
            if (!a) return;
            openDetailModal(`
                <div class="space-y-4">
                    <div class="text-xs font-bold text-brand uppercase">${a.categoryLabel} • ${a.date}</div>
                    <h3 class="text-lg sm:text-xl font-extrabold text-gray-900 leading-snug">${a.title}</h3>
                    <img src="https://drive.google.com/thumbnail?id=${a.driveId}&sz=w900" data-gdrive-id="${a.driveId}" data-fallback-text="TIN TUC" alt="${a.title}" referrerpolicy="no-referrer" onerror="handleDriveImgError(this)" class="w-full max-h-[300px] object-cover rounded-xl">
                    <p class="text-sm text-gray-700 leading-relaxed">${a.content}</p>
                    <div class="p-3.5 bg-brand-light/70 rounded-xl text-xs sm:text-sm text-gray-700">
                        Cần tư vấn kỹ thuật trực tiếp? Liên hệ <strong>Nhôm Kính Thông Nguyễn</strong> – 293 Tôn Đản, Cẩm Lệ, Đà Nẵng • Hotline: <a href="tel:0782668087" class="font-bold text-brand-accent">0782.668.087</a>.
                    </div>
                </div>
            `);
        }

        /* ---------------- 11. MOBILE MENU & FORM BÁO GIÁ ---------------- */
        function openMobileMenu() {
            const overlay = document.getElementById('mobile-drawer-overlay');
            const drawer = document.getElementById('mobile-drawer');
            overlay.classList.remove('hidden');
            setTimeout(() => overlay.classList.remove('opacity-0'), 10);
            drawer.classList.remove('-translate-x-full');
        }

        function closeMobileMenu() {
            const overlay = document.getElementById('mobile-drawer-overlay');
            const drawer = document.getElementById('mobile-drawer');
            overlay.classList.add('opacity-0');
            drawer.classList.add('-translate-x-full');
            setTimeout(() => overlay.classList.add('hidden'), 300);
        }

        function toggleMobileSubmenu(id, btn) {
            const sub = document.getElementById(id);
            const icon = btn.querySelector('svg');
            sub.classList.toggle('hidden');
            icon.classList.toggle('rotate-180');
        }

        function prefillQuoteCategory(categoryName) {
            const select = document.getElementById('q-category');
            if (select) {
                select.value = categoryName;
            }
        }

        /* ---------------- 12. KHỞI TẠO KHI TẢI TRANG ---------------- */
        document.addEventListener('DOMContentLoaded', function () {
            renderProducts(PRODUCTS);
            renderArticles('all');
            updateCartUI();
            startBannerAutoPlay();

            // Nút chuyển banner
            document.getElementById('banner-prev').addEventListener('click', () => {
                goToBanner(currentBanner - 1);
                startBannerAutoPlay();
            });
            document.getElementById('banner-next').addEventListener('click', () => {
                goToBanner(currentBanner + 1);
                startBannerAutoPlay();
            });

            // Vuốt cảm ứng cho banner trên điện thoại
            const carousel = document.getElementById('hero-carousel');
            let touchStartX = 0;
            carousel.addEventListener('touchstart', e => {
                touchStartX = e.changedTouches[0].screenX;
            }, { passive: true });
            carousel.addEventListener('touchend', e => {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (Math.abs(diff) > 40) {
                    goToBanner(diff < 0 ? currentBanner + 1 : currentBanner - 1);
                    startBannerAutoPlay();
                }
            }, { passive: true });

            // Mobile menu events
            document.getElementById('mobile-menu-open').addEventListener('click', openMobileMenu);
            document.getElementById('mobile-menu-close').addEventListener('click', closeMobileMenu);
            document.getElementById('mobile-drawer-overlay').addEventListener('click', closeMobileMenu);

            // Toggle thanh tìm kiếm mobile
            document.getElementById('mobile-search-toggle').addEventListener('click', () => {
                document.getElementById('mobile-search-bar').classList.toggle('hidden');
            });

            // Tìm kiếm desktop & mobile
            document.getElementById('header-search-form').addEventListener('submit', e => {
                e.preventDefault();
                const val = document.getElementById('header-search-input').value.trim();
                if (val) {
                    filterProductsByKeyword(val);
                    document.getElementById('san-pham').scrollIntoView({ behavior: 'smooth' });
                } else {
                    resetProductFilter();
                }
            });

            document.getElementById('mobile-search-form').addEventListener('submit', e => {
                e.preventDefault();
                const val = document.getElementById('mobile-search-input').value.trim();
                if (val) {
                    filterProductsByKeyword(val);
                    document.getElementById('mobile-search-bar').classList.add('hidden');
                    document.getElementById('san-pham').scrollIntoView({ behavior: 'smooth' });
                } else {
                    resetProductFilter();
                }
            });

            // Giỏ hàng events
            document.getElementById('cart-open-btn').addEventListener('click', openCart);
            document.getElementById('cart-close-btn').addEventListener('click', closeCart);
            document.getElementById('cart-overlay').addEventListener('click', closeCart);

            // Đóng modal chi tiết
            document.getElementById('detail-modal-close').addEventListener('click', closeDetailModal);
            document.getElementById('detail-modal').addEventListener('click', e => {
                if (e.target.id === 'detail-modal') closeDetailModal();
            });

            // Xử lý Form yêu cầu báo giá trang chủ
            document.getElementById('quote-form').addEventListener('submit', e => {
                e.preventDefault();
                const msg = document.getElementById('quote-success-msg');
                msg.classList.remove('hidden');
                showToast('Gửi yêu cầu báo giá thành công!');
                e.target.reset();
            });
        });
    </script>
</body>
</html>
