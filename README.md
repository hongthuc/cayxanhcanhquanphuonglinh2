<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH MTV CÂY XANH, CẢNH QUAN PHƯƠNG LINH | cayxanhcanhquanphuonglinh.com.vn</title>
    <meta name="description" content="Công ty TNHH MTV Cây Xanh, Cảnh Quan Phương Linh Đà Nẵng - Thiết kế, thi công cảnh quan, cung cấp cây công trình, thảm cỏ và chăm sóc bảo dưỡng định kỳ. Hotline: 0965.808.567">
    <meta name="keywords" content="cây xanh cảnh quan Phương Linh, thi công cây xanh Đà Nẵng, thiết kế sân vườn Đà Nẵng, chăm sóc cây xanh định kỳ, cung cấp cây công trình, thảm cỏ nhung nhật">

    <!-- Ảnh Thumbnail (Logo) tự động hiển thị khi chia sẻ link website qua Zalo, Facebook -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://cayxanhcanhquanphuonglinh.com.vn/">
    <meta property="og:title" content="CÔNG TY TNHH MTV CÂY XANH, CẢNH QUAN PHƯƠNG LINH">
    <meta property="og:description" content="Chuyên thiết kế, thi công cảnh quan, cung cấp cây xanh công trình, thảm cỏ và chăm sóc bảo dưỡng định kỳ tại Đà Nẵng. Hotline: 0965.808.567">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=19Q5a8jIz-AMSxSa-FY9X4ZmxcjgGh2rE&sz=w1200">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="CÔNG TY TNHH MTV CÂY XANH, CẢNH QUAN PHƯƠNG LINH">
    <meta name="twitter:description" content="Thiết kế, thi công & chăm sóc cây xanh, cảnh quan chuyên nghiệp tại Đà Nẵng - Hotline: 0965.808.567">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=19Q5a8jIz-AMSxSa-FY9X4ZmxcjgGh2rE&sz=w1200">

    <!-- Favicon lấy từ Logo công ty -->
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=19Q5a8jIz-AMSxSa-FY9X4ZmxcjgGh2rE&sz=w200">

    <!-- Google Fonts: Inter chuẩn legible Flatsome -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome 6 cho icon gọn gàng -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS CDN -->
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
                            50: '#f0fdf4',
                            100: '#dcfce7',
                            200: '#bbf7d0',
                            500: '#22c55e',
                            600: '#16a34a',
                            700: '#15803d', // Màu xanh lá chủ đạo theo logo Phương Linh
                            800: '#166534', // Xanh rừng đậm chuẩn cảnh quan
                            900: '#14532d',
                        },
                        earth: {
                            500: '#d97706',
                            600: '#b45309',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Chống tràn viền tuyệt đối và không lệch sang phải trên mọi thiết bị */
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
            color: #1f2937;
            background-color: #ffffff;
            scroll-behavior: smooth;
        }

        /* Chiều ngang chuẩn 98% màn hình trên máy tính, tối ưu đệm gọn trên điện thoại */
        .pl-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .pl-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Thanh cuộn ngang mượt cho danh mục trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Dropdown menu chuẩn Flatsome trên máy tính */
        .nav-item:hover > .nav-dropdown,
        .nav-item:focus-within > .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        .nav-dropdown {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
        }

        /* Hiệu ứng gợn sóng nhẹ cho nút Hotline nổi */
        @keyframes hotlinePulse {
            0% { box-shadow: 0 0 0 0 rgba(21, 128, 61, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(21, 128, 61, 0); }
            100% { box-shadow: 0 0 0 0 rgba(21, 128, 61, 0); }
        }
        .hotline-pulse {
            animation: hotlinePulse 2s infinite;
        }

        /* Hiệu ứng rung chuông & phát sáng nổi bật cho nút liên hệ trên điện thoại */
        @keyframes phoneShake {
            0%, 100% { transform: rotate(0deg); }
            10% { transform: rotate(-16deg); }
            20% { transform: rotate(16deg); }
            30% { transform: rotate(-14deg); }
            40% { transform: rotate(14deg); }
            50% { transform: rotate(0deg); }
        }
        .phone-shake {
            animation: phoneShake 1.8s infinite;
        }
        @keyframes mobileCallGlow {
            0% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.55); }
            70% { box-shadow: 0 0 0 10px rgba(220, 38, 38, 0); }
            100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0); }
        }
        .mobile-call-glow {
            animation: mobileCallGlow 1.8s infinite;
        }

        /* Hiệu ứng ánh sáng lướt qua giúp nút Gọi ngay trên điện thoại cực kỳ nổi bật */
        @keyframes ctaSheen {
            0% { transform: translateX(-140%) skewX(-20deg); }
            45%, 100% { transform: translateX(220%) skewX(-20deg); }
        }
        .cta-sheen {
            position: relative;
            overflow: hidden;
        }
        .cta-sheen::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 45%;
            height: 100%;
            background: linear-gradient(90deg, rgba(255,255,255,0), rgba(255,255,255,0.42), rgba(255,255,255,0));
            animation: ctaSheen 2.6s infinite;
            pointer-events: none;
        }

        /* Tiêu đề section gạch chân chuẩn Flatsome */
        .flatsome-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #e5e7eb;
            padding-bottom: 8px;
            margin-bottom: 16px;
        }
        .flatsome-section-title h2 {
            position: relative;
            font-weight: 700;
            text-transform: uppercase;
            color: #166534;
            padding-bottom: 8px;
            margin-bottom: -10px;
            border-bottom: 2px solid #15803d;
        }

        /* Đảm bảo iframe bản đồ và fanpage không bao giờ tràn viền */
        iframe {
            max-width: 100%;
        }

        /* Tối ưu ảnh sản phẩm zoom nhẹ kiểu Flatsome */
        .product-card:hover .product-img {
            transform: scale(1.04);
        }
        .product-img {
            transition: transform 0.35s ease;
        }

        /* Badge % giảm giá chuẩn Flatsome góc trái trên */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            background-color: #15803d;
            color: #ffffff;
            font-size: 11px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.18);
            line-height: 1;
        }
    </style>
</head>
<body class="bg-white text-gray-800 antialiased">

    <!-- ===================================================================== -->
    <!-- HEADER CHUẨN FLATSOME (2 HÀNG: LOGO + TÌM KIẾM + GIỎ HÀNG / DANH MỤC) -->
    <!-- Không đặt nút gọi ngay trên Header để tránh tràn viền                  -->
    <!-- ===================================================================== -->
    <header class="sticky top-0 z-40 w-full bg-white shadow-sm border-b border-gray-200">
        <!-- HÀNG 1: Logo gọn nhỏ + Tìm kiếm + Giỏ hàng -->
        <div class="pl-container py-2">
            <div class="flex items-center justify-between gap-2 md:gap-4">
                <!-- Nút mở danh mục Mobile -->
                <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
                    class="lg:hidden w-9 h-9 rounded-lg border border-brand-200 bg-brand-50 text-brand-800 hover:bg-brand-700 hover:text-white flex items-center justify-center shrink-0 transition">
                    <i class="fa-solid fa-bars text-base"></i>
                </button>

                <!-- Logo thương hiệu (chỉnh gọn nhỏ đẹp) -->
                <a href="#trang-chu" class="flex items-center gap-2 min-w-0 shrink-0">
                    <img src="https://drive.google.com/thumbnail?id=19Q5a8jIz-AMSxSa-FY9X4ZmxcjgGh2rE&sz=w300"
                        alt="Logo Công ty Cây Xanh Cảnh Quan Phương Linh"
                        data-gdrive-id="19Q5a8jIz-AMSxSa-FY9X4ZmxcjgGh2rE"
                        onerror="handleGDriveError(this, 'PHƯƠNG LINH')"
                        class="h-9 sm:h-10 md:h-11 w-auto object-contain shrink-0">
                    <div class="hidden sm:flex flex-col leading-tight min-w-0">
                        <span class="text-[12px] md:text-[13px] font-extrabold text-brand-800 uppercase tracking-tight whitespace-nowrap">CÂY XANH, CẢNH QUAN PHƯƠNG LINH</span>
                        <span class="text-[10px] text-gray-500 font-medium whitespace-nowrap">cayxanhcanhquanphuonglinh.com.vn</span>
                    </div>
                </a>

                <!-- Thanh tìm kiếm trên Máy tính -->
                <form id="desktopSearchForm" class="hidden lg:flex flex-1 max-w-xl mx-auto">
                    <div class="relative w-full flex">
                        <input id="desktopSearchInput" type="text"
                            placeholder="Tìm kiếm cây bóng mát, cây nội thất, thảm cỏ, dịch vụ..."
                            class="w-full h-9 pl-3.5 pr-10 text-xs bg-gray-50 border border-gray-300 rounded-l-lg focus:outline-none focus:bg-white focus:border-brand-700 transition">
                        <button type="submit" aria-label="Tìm kiếm"
                            class="px-4 h-9 bg-brand-700 hover:bg-brand-800 text-white rounded-r-lg text-xs font-semibold flex items-center justify-center gap-1.5 shrink-0 transition">
                            <i class="fa-solid fa-magnifying-glass"></i>
                            <span>Tìm</span>
                        </button>
                    </div>
                </form>

                <!-- Cụm nút Tìm kiếm (Mobile) + Giỏ hàng -->
                <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
                    <button id="mobileSearchToggle" type="button" aria-label="Tìm kiếm"
                        class="lg:hidden w-9 h-9 rounded-lg border border-gray-200 bg-gray-50 text-gray-700 hover:bg-brand-50 hover:text-brand-800 flex items-center justify-center transition">
                        <i class="fa-solid fa-magnifying-glass text-sm"></i>
                    </button>

                    <button id="openCartBtn" type="button" aria-label="Mở giỏ hàng"
                        class="relative inline-flex items-center gap-1.5 h-9 px-2.5 sm:px-3.5 rounded-lg border border-brand-200 bg-brand-50 hover:bg-brand-700 text-brand-800 hover:text-white text-xs font-bold transition">
                        <i class="fa-solid fa-cart-shopping text-sm"></i>
                        <span class="hidden sm:inline whitespace-nowrap">Giỏ hàng</span>
                        <span id="cartCountBadge"
                            class="min-w-[18px] h-[18px] px-1 rounded-full bg-brand-700 text-white text-[10px] font-extrabold flex items-center justify-center leading-none">0</span>
                    </button>
                </div>
            </div>

            <!-- Thanh tìm kiếm mở rộng trên Điện thoại -->
            <div id="mobileSearchBar" class="hidden lg:hidden mt-2 pt-2 border-t border-gray-100">
                <form id="mobileSearchForm" class="flex w-full">
                    <input id="mobileSearchInput" type="text"
                        placeholder="Tìm cây công trình, thảm cỏ, dịch vụ..."
                        class="flex-1 h-9 px-3 text-xs bg-gray-50 border border-gray-300 rounded-l-lg focus:outline-none focus:bg-white focus:border-brand-700">
                    <button type="submit" aria-label="Tìm kiếm"
                        class="px-3.5 h-9 bg-brand-700 text-white rounded-r-lg text-xs font-semibold shrink-0">
                        <i class="fa-solid fa-magnifying-glass"></i>
                    </button>
                </form>
            </div>
        </div>

        <!-- HÀNG 2 (MÁY TÍNH): Thanh danh mục 1 hàng gọn nhỏ, không xuống dòng, không số thứ tự -->
        <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-800 text-white border-t border-brand-700">
            <div class="pl-container">
                <ul class="flex items-center justify-center gap-1 xl:gap-2 text-[12px] font-semibold tracking-wide">
                    <li class="shrink-0">
                        <a href="#trang-chu" class="block px-3 py-2.5 hover:bg-brand-700 transition whitespace-nowrap uppercase">Trang chủ</a>
                    </li>

                    <!-- Giới thiệu -->
                    <li class="nav-item relative shrink-0">
                        <a href="#gioi-thieu" class="flex items-center gap-1 px-3 py-2.5 hover:bg-brand-700 transition whitespace-nowrap uppercase">
                            <span>Giới thiệu</span>
                            <i class="fa-solid fa-angle-down text-[10px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full w-60 bg-white text-gray-800 rounded-b-lg shadow-xl border border-gray-200 py-1.5 z-50 text-[12px] font-medium">
                            <a href="#gioi-thieu" onclick="switchAboutTab('ve-phuong-linh')" class="block px-3.5 py-2 hover:bg-brand-50 hover:text-brand-800">Về Phương Linh</a>
                            <a href="#gioi-thieu" onclick="switchAboutTab('ho-so-nang-luc')" class="block px-3.5 py-2 hover:bg-brand-50 hover:text-brand-800">Hồ sơ năng lực (PDF)</a>
                            <a href="#gioi-thieu" onclick="switchAboutTab('doi-ngu')" class="block px-3.5 py-2 hover:bg-brand-50 hover:text-brand-800">Đội ngũ & Trang thiết bị</a>
                            <a href="#gioi-thieu" onclick="switchAboutTab('chung-chi')" class="block px-3.5 py-2 hover:bg-brand-50 hover:text-brand-800">Chứng chỉ & Pháp lý</a>
                        </div>
                    </li>

                    <!-- Dịch vụ -->
                    <li class="nav-item relative shrink-0">
                        <a href="#dich-vu" class="flex items-center gap-1 px-3 py-2.5 hover:bg-brand-700 transition whitespace-nowrap uppercase">
                            <span>Dịch vụ</span>
                            <i class="fa-solid fa-angle-down text-[10px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full w-64 bg-white text-gray-800 rounded-b-lg shadow-xl border border-gray-200 py-1.5 z-50 text-[12px] font-medium">
                            <a href="#dich-vu" onclick="filterServices('thiet-ke')" class="block px-3.5 py-2 hover:bg-brand-50 hover:text-brand-800">Thiết kế cảnh quan</a>
                            <a href="#dich-vu" onclick="filterServices('thi-cong')" class="block px-3.5 py-2 hover:bg-brand-50 hover:text-brand-800">Thi công cây xanh & Cảnh quan</a>
                            <a href="#dich-vu" onclick="filterServices('cung-cap')" class="block px-3.5 py-2 hover:bg-brand-50 hover:text-brand-800">Cung cấp cây xanh & Vật tư</a>
                            <a href="#dich-vu" onclick="filterServices('cham-soc')" class="block px-3.5 py-2 hover:bg-brand-50 hover:text-brand-800">Chăm sóc & Bảo dưỡng định kỳ</a>
                        </div>
                    </li>

                    <!-- Dự án đã thi công -->
                    <li class="nav-item relative shrink-0">
                        <a href="#du-an" class="flex items-center gap-1 px-3 py-2.5 hover:bg-brand-700 transition whitespace-nowrap uppercase">
                            <span>Dự án đã thi công</span>
                            <i class="fa-solid fa-angle-down text-[10px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full w-64 bg-white text-gray-800 rounded-b-lg shadow-xl border border-gray-200 py-1.5 z-50 text-[12px] font-medium">
                            <a href="#du-an" onclick="filterProjects('kcn')" class="block px-3.5 py-2 hover:bg-brand-50 hover:text-brand-800">Khu công nghiệp & Nhà máy</a>
                            <a href="#du-an" onclick="filterProjects('resort')" class="block px-3.5 py-2 hover:bg-brand-50 hover:text-brand-800">Resort, Khách sạn & Nhà hàng</a>
                            <a href="#du-an" onclick="filterProjects('do-thi')" class="block px-3.5 py-2 hover:bg-brand-50 hover:text-brand-800">Đô thị, Công viên & Đường phố</a>
                            <a href="#du-an" onclick="filterProjects('biet-thu')" class="block px-3.5 py-2 hover:bg-brand-50 hover:text-brand-800">Biệt thự & Sân vườn tư nhân</a>
                        </div>
                    </li>

                    <!-- Sản phẩm -->
                    <li class="nav-item relative shrink-0">
                        <a href="#san-pham" class="flex items-center gap-1 px-3 py-2.5 hover:bg-brand-700 transition whitespace-nowrap uppercase">
                            <span>Sản phẩm</span>
                            <i class="fa-solid fa-angle-down text-[10px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full w-64 bg-white text-gray-800 rounded-b-lg shadow-xl border border-gray-200 py-1.5 z-50 text-[12px] font-medium">
                            <a href="#san-pham" onclick="filterProducts('cay-bong-mat')" class="block px-3.5 py-2 hover:bg-brand-50 hover:text-brand-800">Cây bóng mát / Cây công trình</a>
                            <a href="#san-pham" onclick="filterProducts('cay-bui')" class="block px-3.5 py-2 hover:bg-brand-50 hover:text-brand-800">Cây bụi / Cây trồng viền</a>
                            <a href="#san-pham" onclick="filterProducts('cay-noi-that')" class="block px-3.5 py-2 hover:bg-brand-50 hover:text-brand-800">Cây nội thất / Cây văn phòng</a>
                            <a href="#san-pham" onclick="filterProducts('co-cong-trinh')" class="block px-3.5 py-2 hover:bg-brand-50 hover:text-brand-800">Các loại cỏ công trình</a>
                        </div>
                    </li>

                    <li class="shrink-0">
                        <a href="#tin-tuc" class="block px-3 py-2.5 hover:bg-brand-700 transition whitespace-nowrap uppercase">Tin tức</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he" class="block px-3 py-2.5 hover:bg-brand-700 transition whitespace-nowrap uppercase">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- HÀNG 2 (ĐIỆN THOẠI): Thanh danh mục trượt ngang gọn đẹp, không số thứ tự -->
        <nav aria-label="Danh mục nhanh điện thoại" class="lg:hidden bg-brand-800 text-white border-t border-brand-700">
            <div class="flex items-center gap-1 overflow-x-auto no-scrollbar px-2 py-1.5 text-[11.5px] font-semibold">
                <a href="#trang-chu" class="px-2.5 py-1 rounded-full bg-white/15 hover:bg-brand-700 whitespace-nowrap shrink-0 transition">Trang chủ</a>
                <a href="#gioi-thieu" class="px-2.5 py-1 rounded-full hover:bg-brand-700 whitespace-nowrap shrink-0 transition">Giới thiệu</a>
                <a href="#dich-vu" class="px-2.5 py-1 rounded-full hover:bg-brand-700 whitespace-nowrap shrink-0 transition">Dịch vụ</a>
                <a href="#du-an" class="px-2.5 py-1 rounded-full hover:bg-brand-700 whitespace-nowrap shrink-0 transition">Dự án</a>
                <a href="#san-pham" class="px-2.5 py-1 rounded-full hover:bg-brand-700 whitespace-nowrap shrink-0 transition">Sản phẩm</a>
                <a href="#tin-tuc" class="px-2.5 py-1 rounded-full hover:bg-brand-700 whitespace-nowrap shrink-0 transition">Tin tức</a>
                <a href="#lien-he" class="px-2.5 py-1 rounded-full hover:bg-brand-700 whitespace-nowrap shrink-0 transition">Liên hệ</a>
            </div>
        </nav>
    </header>

    <!-- ===================================================================== -->
    <!-- MOBILE MENU DRAWER (Bỏ hoàn toàn số thứ tự, gọn gàng & hiện đại)      -->
    <!-- ===================================================================== -->
    <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-black/50 backdrop-blur-[1px] z-50 hidden transition-opacity"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 h-full w-[78%] max-w-[295px] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <!-- Đầu ngăn kéo gọn đẹp -->
        <div class="flex items-center justify-between px-3.5 py-3 bg-gradient-to-r from-brand-800 to-brand-700 text-white">
            <div class="flex items-center gap-2 min-w-0">
                <img src="https://drive.google.com/thumbnail?id=19Q5a8jIz-AMSxSa-FY9X4ZmxcjgGh2rE&sz=w200"
                    alt="Logo Phương Linh"
                    data-gdrive-id="19Q5a8jIz-AMSxSa-FY9X4ZmxcjgGh2rE"
                    onerror="handleGDriveError(this, 'PL')"
                    class="h-7 w-auto bg-white p-0.5 rounded-md object-contain shrink-0 shadow-sm">
                <div class="min-w-0 leading-tight">
                    <p class="text-[11.5px] font-extrabold uppercase tracking-wide truncate">Phương Linh</p>
                    <p class="text-[10px] text-brand-100 truncate">Danh mục sản phẩm & dịch vụ</p>
                </div>
            </div>
            <button id="closeMobileMenuBtn" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white/15 hover:bg-white/25 flex items-center justify-center shrink-0 transition">
                <i class="fa-solid fa-xmark text-sm"></i>
            </button>
        </div>

        <!-- Danh sách danh mục dạng Accordion gọn gàng, không đánh số -->
        <div class="flex-1 overflow-y-auto py-2 px-2.5 divide-y divide-gray-100 text-[13px]">
            <!-- Trang chủ -->
            <div class="py-1">
                <a href="#trang-chu" onclick="closeMobileMenu()"
                    class="flex items-center gap-2.5 px-2 py-2 rounded-lg font-semibold text-gray-800 hover:bg-brand-50 hover:text-brand-800 transition">
                    <span class="w-7 h-7 rounded-lg bg-brand-50 text-brand-700 flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-house text-xs"></i>
                    </span>
                    <span>Trang chủ</span>
                </a>
            </div>

            <!-- Giới thiệu -->
            <div class="mobile-menu-group py-1">
                <div class="flex items-center justify-between px-2 py-1.5 rounded-lg hover:bg-brand-50 transition">
                    <a href="#gioi-thieu" onclick="closeMobileMenu()" class="flex items-center gap-2.5 flex-1 font-semibold text-gray-800 hover:text-brand-800">
                        <span class="w-7 h-7 rounded-lg bg-brand-50 text-brand-700 flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-building text-xs"></i>
                        </span>
                        <span>Giới thiệu</span>
                    </a>
                    <button type="button" onclick="toggleMobileSubmenu(this)" aria-label="Mở rộng Giới thiệu"
                        class="w-7 h-7 rounded-md bg-gray-50 text-gray-500 hover:bg-brand-100 hover:text-brand-800 flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-down text-[10px] transition-transform duration-200"></i>
                    </button>
                </div>
                <div class="mobile-submenu hidden pl-11 pr-2 pb-1 pt-0.5 space-y-0.5 text-[12px] text-gray-600">
                    <a href="#gioi-thieu" onclick="switchAboutTab('ve-phuong-linh'); closeMobileMenu()" class="block py-1.5 px-2.5 rounded-md hover:bg-brand-50 hover:text-brand-800">Về Phương Linh</a>
                    <a href="#gioi-thieu" onclick="switchAboutTab('ho-so-nang-luc'); closeMobileMenu()" class="block py-1.5 px-2.5 rounded-md hover:bg-brand-50 hover:text-brand-800">Hồ sơ năng lực (PDF)</a>
                    <a href="#gioi-thieu" onclick="switchAboutTab('doi-ngu'); closeMobileMenu()" class="block py-1.5 px-2.5 rounded-md hover:bg-brand-50 hover:text-brand-800">Đội ngũ & Trang thiết bị</a>
                    <a href="#gioi-thieu" onclick="switchAboutTab('chung-chi'); closeMobileMenu()" class="block py-1.5 px-2.5 rounded-md hover:bg-brand-50 hover:text-brand-800">Chứng chỉ & Pháp lý</a>
                </div>
            </div>

            <!-- Dịch vụ -->
            <div class="mobile-menu-group py-1">
                <div class="flex items-center justify-between px-2 py-1.5 rounded-lg hover:bg-brand-50 transition">
                    <a href="#dich-vu" onclick="closeMobileMenu()" class="flex items-center gap-2.5 flex-1 font-semibold text-gray-800 hover:text-brand-800">
                        <span class="w-7 h-7 rounded-lg bg-brand-50 text-brand-700 flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-leaf text-xs"></i>
                        </span>
                        <span>Dịch vụ</span>
                    </a>
                    <button type="button" onclick="toggleMobileSubmenu(this)" aria-label="Mở rộng Dịch vụ"
                        class="w-7 h-7 rounded-md bg-gray-50 text-gray-500 hover:bg-brand-100 hover:text-brand-800 flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-down text-[10px] transition-transform duration-200"></i>
                    </button>
                </div>
                <div class="mobile-submenu hidden pl-11 pr-2 pb-1 pt-0.5 space-y-0.5 text-[12px] text-gray-600">
                    <a href="#dich-vu" onclick="filterServices('thiet-ke'); closeMobileMenu()" class="block py-1.5 px-2.5 rounded-md hover:bg-brand-50 hover:text-brand-800">Thiết kế cảnh quan</a>
                    <a href="#dich-vu" onclick="filterServices('thi-cong'); closeMobileMenu()" class="block py-1.5 px-2.5 rounded-md hover:bg-brand-50 hover:text-brand-800">Thi công cây xanh & Cảnh quan</a>
                    <a href="#dich-vu" onclick="filterServices('cung-cap'); closeMobileMenu()" class="block py-1.5 px-2.5 rounded-md hover:bg-brand-50 hover:text-brand-800">Cung cấp cây xanh & Vật tư</a>
                    <a href="#dich-vu" onclick="filterServices('cham-soc'); closeMobileMenu()" class="block py-1.5 px-2.5 rounded-md hover:bg-brand-50 hover:text-brand-800">Chăm sóc & Bảo dưỡng định kỳ</a>
                </div>
            </div>

            <!-- Dự án đã thi công -->
            <div class="mobile-menu-group py-1">
                <div class="flex items-center justify-between px-2 py-1.5 rounded-lg hover:bg-brand-50 transition">
                    <a href="#du-an" onclick="closeMobileMenu()" class="flex items-center gap-2.5 flex-1 font-semibold text-gray-800 hover:text-brand-800">
                        <span class="w-7 h-7 rounded-lg bg-brand-50 text-brand-700 flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-images text-xs"></i>
                        </span>
                        <span>Dự án đã thi công</span>
                    </a>
                    <button type="button" onclick="toggleMobileSubmenu(this)" aria-label="Mở rộng Dự án"
                        class="w-7 h-7 rounded-md bg-gray-50 text-gray-500 hover:bg-brand-100 hover:text-brand-800 flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-down text-[10px] transition-transform duration-200"></i>
                    </button>
                </div>
                <div class="mobile-submenu hidden pl-11 pr-2 pb-1 pt-0.5 space-y-0.5 text-[12px] text-gray-600">
                    <a href="#du-an" onclick="filterProjects('kcn'); closeMobileMenu()" class="block py-1.5 px-2.5 rounded-md hover:bg-brand-50 hover:text-brand-800">Khu công nghiệp & Nhà máy</a>
                    <a href="#du-an" onclick="filterProjects('resort'); closeMobileMenu()" class="block py-1.5 px-2.5 rounded-md hover:bg-brand-50 hover:text-brand-800">Resort, Khách sạn & Nhà hàng</a>
                    <a href="#du-an" onclick="filterProjects('do-thi'); closeMobileMenu()" class="block py-1.5 px-2.5 rounded-md hover:bg-brand-50 hover:text-brand-800">Đô thị, Công viên & Đường phố</a>
                    <a href="#du-an" onclick="filterProjects('biet-thu'); closeMobileMenu()" class="block py-1.5 px-2.5 rounded-md hover:bg-brand-50 hover:text-brand-800">Biệt thự & Sân vườn tư nhân</a>
                </div>
            </div>

            <!-- Sản phẩm -->
            <div class="mobile-menu-group py-1">
                <div class="flex items-center justify-between px-2 py-1.5 rounded-lg hover:bg-brand-50 transition">
                    <a href="#san-pham" onclick="closeMobileMenu()" class="flex items-center gap-2.5 flex-1 font-semibold text-gray-800 hover:text-brand-800">
                        <span class="w-7 h-7 rounded-lg bg-brand-50 text-brand-700 flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-seedling text-xs"></i>
                        </span>
                        <span>Sản phẩm</span>
                    </a>
                    <button type="button" onclick="toggleMobileSubmenu(this)" aria-label="Mở rộng Sản phẩm"
                        class="w-7 h-7 rounded-md bg-gray-50 text-gray-500 hover:bg-brand-100 hover:text-brand-800 flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-down text-[10px] transition-transform duration-200"></i>
                    </button>
                </div>
                <div class="mobile-submenu hidden pl-11 pr-2 pb-1 pt-0.5 space-y-0.5 text-[12px] text-gray-600">
                    <a href="#san-pham" onclick="filterProducts('cay-bong-mat'); closeMobileMenu()" class="block py-1.5 px-2.5 rounded-md hover:bg-brand-50 hover:text-brand-800">Cây bóng mát / Cây công trình</a>
                    <a href="#san-pham" onclick="filterProducts('cay-bui'); closeMobileMenu()" class="block py-1.5 px-2.5 rounded-md hover:bg-brand-50 hover:text-brand-800">Cây bụi / Cây trồng viền</a>
                    <a href="#san-pham" onclick="filterProducts('cay-noi-that'); closeMobileMenu()" class="block py-1.5 px-2.5 rounded-md hover:bg-brand-50 hover:text-brand-800">Cây nội thất / Cây văn phòng</a>
                    <a href="#san-pham" onclick="filterProducts('co-cong-trinh'); closeMobileMenu()" class="block py-1.5 px-2.5 rounded-md hover:bg-brand-50 hover:text-brand-800">Các loại cỏ công trình</a>
                </div>
            </div>

            <!-- Tin tức -->
            <div class="py-1">
                <a href="#tin-tuc" onclick="closeMobileMenu()"
                    class="flex items-center gap-2.5 px-2 py-2 rounded-lg font-semibold text-gray-800 hover:bg-brand-50 hover:text-brand-800 transition">
                    <span class="w-7 h-7 rounded-lg bg-brand-50 text-brand-700 flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-newspaper text-xs"></i>
                    </span>
                    <span>Tin tức</span>
                </a>
            </div>

            <!-- Liên hệ & Báo giá -->
            <div class="py-1">
                <a href="#lien-he" onclick="closeMobileMenu()"
                    class="flex items-center gap-2.5 px-2 py-2 rounded-lg font-semibold text-gray-800 hover:bg-brand-50 hover:text-brand-800 transition">
                    <span class="w-7 h-7 rounded-lg bg-brand-50 text-brand-700 flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-phone-volume text-xs"></i>
                    </span>
                    <span>Liên hệ & Báo giá</span>
                </a>
            </div>
        </div>

        <!-- Chân ngăn kéo: địa chỉ + nút liên hệ nhanh -->
        <div class="p-3 border-t border-brand-100 bg-brand-50/90 space-y-2">
            <p class="text-[11px] text-gray-600 leading-snug">
                <i class="fa-solid fa-location-dot text-brand-700 mr-1"></i>
                38 Cổ Mân Cúc 3, P. Hòa Xuân, TP Đà Nẵng
            </p>
            <div class="grid grid-cols-2 gap-1.5">
                <a href="tel:0965808567"
                    class="inline-flex items-center justify-center gap-1.5 py-2 px-2 rounded-lg bg-gradient-to-r from-red-600 to-orange-500 text-white text-[11.5px] font-bold shadow-sm transition">
                    <i class="fa-solid fa-phone-volume phone-shake"></i> 0965.808.567
                </a>
                <a href="https://zalo.me/0965808567" target="_blank" rel="noopener"
                    class="inline-flex items-center justify-center gap-1.5 py-2 px-2 rounded-lg bg-[#0068FF] text-white text-[11.5px] font-bold shadow-sm transition">
                    <i class="fa-solid fa-comment-dots"></i> Chat Zalo
                </a>
            </div>
        </div>
    </aside>

    <!-- ===================================================================== -->
    <!-- MAIN CONTENT (Bố cục UX Builder Flatsome: Section -> Row -> Col)      -->
    <!-- ===================================================================== -->
    <main id="trang-chu" class="w-full overflow-x-hidden">

        <!-- ================================================================= -->
        <!-- SECTION 1 (UX BUILDER SLIDER): BANNER TỰ TRƯỢT 3 GIÂY             -->
        <!-- Hiển thị ảnh nguyên tỷ lệ (w-full h-auto) đảm bảo không mất chữ   -->
        <!-- ================================================================= -->
        <section class="w-full bg-brand-50/40 pt-2 md:pt-3 pb-3">
            <div class="pl-container">
                <div id="heroSlider" class="relative w-full overflow-hidden rounded-lg shadow-sm border border-gray-200 bg-white">
                    <div id="heroSlidesTrack" class="flex transition-transform duration-700 ease-in-out w-full">
                        <!-- Banner 1 -->
                        <div class="w-full shrink-0">
                            <img
                                src="https://drive.google.com/thumbnail?id=1AKlwqghJlRTG_4I_r2nhB6uQkaQ35xJc&sz=w1920"
                                alt="Banner Cây Xanh Cảnh Quan Phương Linh 1"
                                data-gdrive-id="1AKlwqghJlRTG_4I_r2nhB6uQkaQ35xJc"
                                onerror="handleGDriveError(this, 'BANNER PHƯƠNG LINH 1')"
                                class="w-full h-auto block object-contain"
                            >
                        </div>
                        <!-- Banner 2 -->
                        <div class="w-full shrink-0">
                            <img
                                src="https://drive.google.com/thumbnail?id=1Cmms_VwvLzRdPQ_gCV3NnT9goGKsbURf&sz=w1920"
                                alt="Banner Cây Xanh Cảnh Quan Phương Linh 2"
                                data-gdrive-id="1Cmms_VwvLzRdPQ_gCV3NnT9goGKsbURf"
                                onerror="handleGDriveError(this, 'BANNER PHƯƠNG LINH 2')"
                                class="w-full h-auto block object-contain"
                            >
                        </div>
                    </div>

                    <!-- Nút điều hướng Banner -->
                    <button id="prevBannerBtn" type="button" aria-label="Banner trước"
                        class="absolute left-2 md:left-3 top-1/2 -translate-y-1/2 w-8 h-8 md:w-10 md:h-10 rounded-full bg-white/85 hover:bg-brand-700 text-brand-800 hover:text-white shadow flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-left text-xs md:text-sm"></i>
                    </button>
                    <button id="nextBannerBtn" type="button" aria-label="Banner tiếp theo"
                        class="absolute right-2 md:right-3 top-1/2 -translate-y-1/2 w-8 h-8 md:w-10 md:h-10 rounded-full bg-white/85 hover:bg-brand-700 text-brand-800 hover:text-white shadow flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-right text-xs md:text-sm"></i>
                    </button>

                    <!-- Chấm chỉ báo Slide -->
                    <div class="absolute bottom-2 md:bottom-3 left-1/2 -translate-x-1/2 flex items-center gap-2 bg-black/25 px-2.5 py-1 rounded-full">
                        <button type="button" onclick="goToSlide(0)" aria-label="Slide 1" class="banner-dot w-2.5 h-2.5 rounded-full bg-white transition"></button>
                        <button type="button" onclick="goToSlide(1)" aria-label="Slide 2" class="banner-dot w-2.5 h-2.5 rounded-full bg-white/50 transition"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- SECTION 2 (UX BUILDER ROW): DANH MỤC SẢN PHẨM CHÍNH TRANG CHỦ      -->
        <!-- Chữ danh mục nhỏ gọn, 2 cột trên điện thoại, 4 cột trên máy tính   -->
        <!-- ================================================================= -->
        <section class="py-5 md:py-7 bg-white">
            <div class="pl-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm md:text-base">Danh mục sản phẩm</h2>
                    <a href="#san-pham" class="text-[12px] font-medium text-brand-700 hover:underline whitespace-nowrap">Xem tất cả <i class="fa-solid fa-angle-right ml-0.5"></i></a>
                </div>

                <div class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 md:gap-4">
                    <a href="#san-pham" onclick="filterProducts('cay-bong-mat')"
                        class="group block bg-white border border-gray-200 rounded-lg overflow-hidden hover:border-brand-600 hover:shadow-md transition">
                        <div class="aspect-[4/3] overflow-hidden bg-gray-100">
                            <img src="https://drive.google.com/thumbnail?id=1mFudmHg2bx2LqNCi5vQrAPAE5KTbHk2w&sz=w800"
                                alt="Cây bóng mát / Cây công trình"
                                data-gdrive-id="1mFudmHg2bx2LqNCi5vQrAPAE5KTbHk2w"
                                onerror="handleGDriveError(this, 'Cây bóng mát')"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                        </div>
                        <div class="p-2.5 text-center">
                            <h3 class="text-[12px] md:text-[13px] font-bold text-gray-800 group-hover:text-brand-700 leading-snug">Cây bóng mát / Cây công trình</h3>
                            <p class="text-[11px] text-gray-500 mt-0.5">Bàng Đài Loan, Giáng hương, Lát hoa...</p>
                        </div>
                    </a>

                    <a href="#san-pham" onclick="filterProducts('cay-bui')"
                        class="group block bg-white border border-gray-200 rounded-lg overflow-hidden hover:border-brand-600 hover:shadow-md transition">
                        <div class="aspect-[4/3] overflow-hidden bg-gray-100">
                            <img src="https://drive.google.com/thumbnail?id=1OBqowMngvEkut1eHkn0ZNe0z3dkJGZAV&sz=w800"
                                alt="Cây bụi / Cây trồng viền"
                                data-gdrive-id="1OBqowMngvEkut1eHkn0ZNe0z3dkJGZAV"
                                onerror="handleGDriveError(this, 'Cây bụi trồng viền')"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                        </div>
                        <div class="p-2.5 text-center">
                            <h3 class="text-[12px] md:text-[13px] font-bold text-gray-800 group-hover:text-brand-700 leading-snug">Cây bụi / Cây trồng viền</h3>
                            <p class="text-[11px] text-gray-500 mt-0.5">Chuỗi ngọc, Mắt nai, Cẩm tú mai...</p>
                        </div>
                    </a>

                    <a href="#san-pham" onclick="filterProducts('cay-noi-that')"
                        class="group block bg-white border border-gray-200 rounded-lg overflow-hidden hover:border-brand-600 hover:shadow-md transition">
                        <div class="aspect-[4/3] overflow-hidden bg-gray-100">
                            <img src="https://drive.google.com/thumbnail?id=1h6rJ4EcqV8Kean-8CHC6TR5rWj0EE8nQ&sz=w800"
                                alt="Cây nội thất / Cây văn phòng"
                                data-gdrive-id="1h6rJ4EcqV8Kean-8CHC6TR5rWj0EE8nQ"
                                onerror="handleGDriveError(this, 'Cây nội thất')"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                        </div>
                        <div class="p-2.5 text-center">
                            <h3 class="text-[12px] md:text-[13px] font-bold text-gray-800 group-hover:text-brand-700 leading-snug">Cây nội thất / Cây văn phòng</h3>
                            <p class="text-[11px] text-gray-500 mt-0.5">Kim tiền, Lưỡi hổ, Trầu bà cột...</p>
                        </div>
                    </a>

                    <a href="#san-pham" onclick="filterProducts('co-cong-trinh')"
                        class="group block bg-white border border-gray-200 rounded-lg overflow-hidden hover:border-brand-600 hover:shadow-md transition">
                        <div class="aspect-[4/3] overflow-hidden bg-gray-100">
                            <img src="https://drive.google.com/thumbnail?id=1GlUAZ479OUZsqGN45jpJGUcFPiXCDZB4&sz=w800"
                                alt="Các loại cỏ công trình"
                                data-gdrive-id="1GlUAZ479OUZsqGN45jpJGUcFPiXCDZB4"
                                onerror="handleGDriveError(this, 'Cỏ công trình')"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                        </div>
                        <div class="p-2.5 text-center">
                            <h3 class="text-[12px] md:text-[13px] font-bold text-gray-800 group-hover:text-brand-700 leading-snug">Các loại cỏ công trình</h3>
                            <p class="text-[11px] text-gray-500 mt-0.5">Cỏ nhung nhật, cỏ lá gừng, cỏ đậu...</p>
                        </div>
                    </a>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- SECTION 3 (UX BUILDER WOOCOMMERCE GRID): SẢN PHẨM CHUẨN FLATSOME  -->
        <!-- 2 cột trên điện thoại, chữ tên nhỏ gọn không thiếu chữ, % góc trái -->
        <!-- ================================================================= -->
        <section id="san-pham" class="py-6 md:py-8 bg-gray-50 border-y border-gray-100">
            <div class="pl-container">
                <div class="flatsome-section-title flex-wrap gap-2">
                    <h2 class="text-sm md:text-base">Sản phẩm cây xanh & vật tư</h2>
                    <!-- Bộ lọc danh mục sản phẩm gọn gàng -->
                    <div id="productFilterBtns" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar max-w-full py-1">
                        <button type="button" data-cat="all" onclick="filterProducts('all')" class="prod-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-brand-700 text-white transition">Tất cả</button>
                        <button type="button" data-cat="cay-bong-mat" onclick="filterProducts('cay-bong-mat')" class="prod-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand-600 transition">Cây bóng mát</button>
                        <button type="button" data-cat="cay-bui" onclick="filterProducts('cay-bui')" class="prod-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand-600 transition">Cây bụi & viền</button>
                        <button type="button" data-cat="cay-noi-that" onclick="filterProducts('cay-noi-that')" class="prod-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand-600 transition">Cây nội thất</button>
                        <button type="button" data-cat="co-cong-trinh" onclick="filterProducts('co-cong-trinh')" class="prod-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand-600 transition">Cỏ công trình</button>
                    </div>
                </div>

                <!-- Kết quả tìm kiếm nếu có -->
                <div id="searchStatusBanner" class="hidden mb-3 px-3 py-2 rounded-lg bg-brand-50 border border-brand-200 flex items-center justify-between text-xs text-brand-800">
                    <span id="searchStatusText"></span>
                    <button type="button" onclick="clearSearch()" class="font-semibold underline hover:text-brand-900 ml-2">Xem tất cả</button>
                </div>

                <!-- Lưới sản phẩm Flatsome: 2 cột mobile, 3 cột sm, 4 cột md, 5 cột lg -->
                <div id="productsGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-2.5 md:gap-4">
                    <!-- Render tự động bằng JS -->
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- SECTION 4 (UX BUILDER TABS): II. GIỚI THIỆU PHƯƠNG LINH           -->
        <!-- Về Phương Linh | Hồ sơ năng lực PDF | Đội ngũ | Chứng chỉ pháp lý -->
        <!-- ================================================================= -->
        <section id="gioi-thieu" class="py-7 md:py-10 bg-white">
            <div class="pl-container">
                <div class="flatsome-section-title flex-wrap gap-2">
                    <h2 class="text-sm md:text-base">Giới thiệu Phương Linh</h2>
                    <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar max-w-full py-1">
                        <button type="button" data-about="ve-phuong-linh" onclick="switchAboutTab('ve-phuong-linh')" class="about-tab-btn whitespace-nowrap px-3 py-1.5 rounded text-[12px] font-semibold bg-brand-700 text-white transition">Về Phương Linh</button>
                        <button type="button" data-about="ho-so-nang-luc" onclick="switchAboutTab('ho-so-nang-luc')" class="about-tab-btn whitespace-nowrap px-3 py-1.5 rounded text-[12px] font-semibold bg-gray-100 text-gray-700 hover:bg-brand-50 transition">Hồ sơ năng lực (PDF)</button>
                        <button type="button" data-about="doi-ngu" onclick="switchAboutTab('doi-ngu')" class="about-tab-btn whitespace-nowrap px-3 py-1.5 rounded text-[12px] font-semibold bg-gray-100 text-gray-700 hover:bg-brand-50 transition">Đội ngũ & Thiết bị</button>
                        <button type="button" data-about="chung-chi" onclick="switchAboutTab('chung-chi')" class="about-tab-btn whitespace-nowrap px-3 py-1.5 rounded text-[12px] font-semibold bg-gray-100 text-gray-700 hover:bg-brand-50 transition">Chứng chỉ & Pháp lý</button>
                    </div>
                </div>

                <!-- Tab 1: Về Phương Linh -->
                <div id="about-ve-phuong-linh" class="about-panel grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
                    <div class="lg:col-span-5">
                        <div class="rounded-lg overflow-hidden border border-gray-200 shadow-sm">
                            <img src="https://drive.google.com/thumbnail?id=1u9D-q5EcvzoH-1Dbga73dqsRhYLiJtCm&sz=w1000"
                                alt="Công ty TNHH MTV Cây Xanh Cảnh Quan Phương Linh"
                                data-gdrive-id="1u9D-q5EcvzoH-1Dbga73dqsRhYLiJtCm"
                                onerror="handleGDriveError(this, 'Phương Linh Đà Nẵng')"
                                class="w-full h-64 md:h-80 object-cover">
                        </div>
                    </div>
                    <div class="lg:col-span-7 space-y-3.5 text-[13.5px] leading-relaxed text-gray-700">
                        <h3 class="text-base md:text-lg font-bold text-brand-800">CÔNG TY TNHH MTV CÂY XANH, CẢNH QUAN PHƯƠNG LINH</h3>
                        <p>
                            Tọa lạc tại <strong>38 Cổ Mân Cúc 3, Phường Hòa Xuân, TP Đà Nẵng</strong>, Phương Linh là đơn vị uy tín chuyên tư vấn thiết kế, thi công cảnh quan, cung ứng cây xanh công trình và chăm sóc bảo dưỡng mảng xanh định kỳ cho khu công nghiệp, nhà máy, resort, khách sạn, đô thị và biệt thự sân vườn tại Đà Nẵng và khu vực miền Trung.
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 pt-1">
                            <div class="p-3 rounded-lg bg-brand-50 border border-brand-100">
                                <h4 class="font-bold text-brand-800 text-xs uppercase mb-1"><i class="fa-solid fa-eye mr-1"></i> Tầm nhìn</h4>
                                <p class="text-xs text-gray-600">Trở thành doanh nghiệp cảnh quan xanh hàng đầu tại Đà Nẵng và miền Trung, kiến tạo không gian sống bền vững.</p>
                            </div>
                            <div class="p-3 rounded-lg bg-brand-50 border border-brand-100">
                                <h4 class="font-bold text-brand-800 text-xs uppercase mb-1"><i class="fa-solid fa-bullseye mr-1"></i> Sứ mệnh</h4>
                                <p class="text-xs text-gray-600">Mang đến giải pháp mảng xanh tối ưu chi phí, chuẩn kỹ thuật nông lâm nghiệp và thẩm mỹ dài lâu cho mọi công trình.</p>
                            </div>
                            <div class="p-3 rounded-lg bg-brand-50 border border-brand-100">
                                <h4 class="font-bold text-brand-800 text-xs uppercase mb-1"><i class="fa-solid fa-gem mr-1"></i> Giá trị cốt lõi</h4>
                                <p class="text-xs text-gray-600">Tận tâm – Chuyên nghiệp – Đúng tiến độ – Bảo hành cây xanh minh bạch cùng khách hàng.</p>
                            </div>
                        </div>
                        <div class="pt-1 flex flex-wrap gap-2">
                            <a href="#bao-gia" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-lg bg-brand-700 hover:bg-brand-800 text-white text-xs font-semibold transition">
                                <i class="fa-solid fa-paper-plane"></i> Yêu cầu khảo sát & báo giá
                            </a>
                            <button type="button" onclick="downloadProfilePDF()" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-lg border border-brand-700 text-brand-800 hover:bg-brand-50 text-xs font-semibold transition">
                                <i class="fa-solid fa-file-pdf"></i> Tải Hồ sơ năng lực (PDF)
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Tab 2: Hồ sơ năng lực (Profile PDF) -->
                <div id="about-ho-so-nang-luc" class="about-panel hidden">
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center bg-brand-50/70 border border-brand-200 rounded-xl p-4 md:p-6">
                        <div class="lg:col-span-7 space-y-3">
                            <h3 class="text-base md:text-lg font-bold text-brand-800">HỒ SƠ NĂNG LỰC (COMPANY PROFILE) – PHƯƠNG LINH</h3>
                            <p class="text-[13px] text-gray-700 leading-relaxed">
                                Tài liệu tổng hợp đầy đủ năng lực pháp lý, cơ cấu nhân sự, hệ thống vườn ươm, máy móc thiết bị thi công chuyên dụng và danh mục dự án tiêu biểu của <strong>Công ty TNHH MTV Cây Xanh, Cảnh Quan Phương Linh</strong> dành cho Chủ đầu tư, Ban quản lý Khu công nghiệp, Nhà thầu xây dựng và Khách hàng doanh nghiệp.
                            </p>
                            <ul class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs text-gray-700">
                                <li><i class="fa-solid fa-check text-brand-700 mr-1.5"></i> Thông tin pháp lý & Mã số thuế: 0402330576</li>
                                <li><i class="fa-solid fa-check text-brand-700 mr-1.5"></i> Năng lực thi công & bảo dưỡng cảnh quan</li>
                                <li><i class="fa-solid fa-check text-brand-700 mr-1.5"></i> Danh mục trang thiết bị & vườn ươm cung ứng</li>
                                <li><i class="fa-solid fa-check text-brand-700 mr-1.5"></i> Hình ảnh công trình thực tế đã bàn giao</li>
                            </ul>
                            <div class="flex flex-wrap gap-2.5 pt-2">
                                <button type="button" onclick="downloadProfilePDF()"
                                    class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-brand-700 hover:bg-brand-800 text-white text-xs font-bold shadow-sm transition">
                                    <i class="fa-solid fa-download"></i> Tải trực tiếp Hồ sơ năng lực (PDF)
                                </button>
                                <button type="button" onclick="openProfilePreview()"
                                    class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-white border border-brand-700 text-brand-800 hover:bg-brand-50 text-xs font-bold transition">
                                    <i class="fa-solid fa-file-lines"></i> Xem trước & In PDF
                                </button>
                            </div>
                        </div>
                        <div class="lg:col-span-5">
                            <div class="bg-white rounded-lg border border-gray-200 p-4 shadow-sm text-center space-y-2.5">
                                <img src="https://drive.google.com/thumbnail?id=19Q5a8jIz-AMSxSa-FY9X4ZmxcjgGh2rE&sz=w300"
                                    alt="Bìa Hồ sơ năng lực Phương Linh"
                                    data-gdrive-id="19Q5a8jIz-AMSxSa-FY9X4ZmxcjgGh2rE"
                                    onerror="handleGDriveError(this, 'PROFILE PDF')"
                                    class="h-14 w-auto mx-auto object-contain">
                                <p class="text-xs font-bold text-brand-800 uppercase">HỒ SƠ NĂNG LỰC 2026</p>
                                <p class="text-[11px] text-gray-500">Định dạng: PDF chuẩn in ấn • Cập nhật mới nhất</p>
                                <div class="text-[11px] text-gray-600 bg-gray-50 rounded p-2 border border-gray-100">
                                    CÔNG TY TNHH MTV CÂY XANH, CẢNH QUAN PHƯƠNG LINH<br>
                                    MST: 0402330576 • TP Đà Nẵng
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Tab 3: Đội ngũ & Trang thiết bị -->
                <div id="about-doi-ngu" class="about-panel hidden space-y-4">
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                        <div class="bg-white border border-gray-200 rounded-lg overflow-hidden">
                            <img src="https://drive.google.com/thumbnail?id=1Lw_Pc_nkKOkFU1cME2e9zCJyDw6aEl34&sz=w800"
                                alt="Kiến trúc sư và Kỹ sư nông lâm nghiệp"
                                data-gdrive-id="1Lw_Pc_nkKOkFU1cME2e9zCJyDw6aEl34"
                                onerror="handleGDriveError(this, 'Đội ngũ kỹ sư')"
                                class="w-full h-44 object-cover">
                            <div class="p-3.5">
                                <h4 class="font-bold text-sm text-brand-800 mb-1">Kiến trúc sư & Kỹ sư nông lâm nghiệp</h4>
                                <p class="text-xs text-gray-600 leading-relaxed">Đội ngũ am hiểu thổ nhưỡng khí hậu miền Trung, thiết kế phối cảnh 3D chuẩn công năng, lựa chọn giống cây chịu gió bão và chăm sóc đúng kỹ thuật.</p>
                            </div>
                        </div>
                        <div class="bg-white border border-gray-200 rounded-lg overflow-hidden">
                            <img src="https://drive.google.com/thumbnail?id=1qB4kgzGLXHybTiePHOM5ZB4z-LKAYRCN&sz=w800"
                                alt="Hệ thống vườn ươm cây xanh Phương Linh"
                                data-gdrive-id="1qB4kgzGLXHybTiePHOM5ZB4z-LKAYRCN"
                                onerror="handleGDriveError(this, 'Vườn ươm')"
                                class="w-full h-44 object-cover">
                            <div class="p-3.5">
                                <h4 class="font-bold text-sm text-brand-800 mb-1">Hệ thống vườn ươm chủ động nguồn cây</h4>
                                <p class="text-xs text-gray-600 leading-relaxed">Dưỡng bầu sẵn số lượng lớn cây bóng mát, cây công trình, cây bụi và thảm cỏ giúp nguồn hàng ổn định, tỷ lệ sống cao và giá trực tiếp từ vườn.</p>
                            </div>
                        </div>
                        <div class="bg-white border border-gray-200 rounded-lg overflow-hidden">
                            <img src="https://drive.google.com/thumbnail?id=19Qqm2_lPRyksZzHaXvn6OwcMpyIDNSAI&sz=w800"
                                alt="Máy móc thiết bị thi công cây xanh"
                                data-gdrive-id="19Qqm2_lPRyksZzHaXvn6OwcMpyIDNSAI"
                                onerror="handleGDriveError(this, 'Máy móc thiết bị')"
                                class="w-full h-44 object-cover">
                            <div class="p-3.5">
                                <h4 class="font-bold text-sm text-brand-800 mb-1">Máy móc & Thiết bị thi công chuyên dụng</h4>
                                <p class="text-xs text-gray-600 leading-relaxed">Trang bị xe cẩu nâng người, máy cắt cỏ, máy cưa xích, máy tỉa hàng rào, xe tải vận chuyển và dụng cụ bảo hộ an toàn lao động đầy đủ.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Tab 4: Chứng chỉ & Pháp lý -->
                <div id="about-chung-chi" class="about-panel hidden">
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <div class="p-4 rounded-lg border border-gray-200 bg-gray-50 space-y-2 text-[13px]">
                            <h4 class="font-bold text-brand-800 text-sm uppercase border-b border-gray-200 pb-2">
                                <i class="fa-solid fa-file-shield mr-1.5"></i> Thông tin Giấy phép Đăng ký Kinh doanh
                            </h4>
                            <p><span class="text-gray-500">Tên doanh nghiệp:</span> <strong>CÔNG TY TNHH MTV CÂY XANH, CẢNH QUAN PHƯƠNG LINH</strong></p>
                            <p><span class="text-gray-500">Mã số thuế / Số ĐKKD:</span> <strong class="text-brand-800">0402330576</strong></p>
                            <p><span class="text-gray-500">Người đại diện pháp luật:</span> <strong>Ông Võ Duy Linh (Giám đốc)</strong></p>
                            <p><span class="text-gray-500">Ngày cấp phép hoạt động:</span> <strong>01/04/2026</strong> (Đang hoạt động)</p>
                            <p><span class="text-gray-500">Trụ sở chính:</span> 38 Cổ Mân Cúc 3, Phường Hòa Xuân, TP Đà Nẵng</p>
                            <p><span class="text-gray-500">Email xuất hóa đơn VAT:</span> cayxanhcanhquanphuonglinh@gmail.com</p>
                        </div>

                        <div class="p-4 rounded-lg border border-gray-200 bg-gray-50 space-y-2 text-[13px]">
                            <h4 class="font-bold text-brand-800 text-sm uppercase border-b border-gray-200 pb-2">
                                <i class="fa-solid fa-award mr-1.5"></i> Năng lực thi công & Ngành nghề đăng ký
                            </h4>
                            <ul class="space-y-1.5 text-xs text-gray-700">
                                <li><strong>• Mã ngành 8130 (Chính):</strong> Dịch vụ chăm sóc và duy trì cảnh quan chuyên nghiệp.</li>
                                <li><strong>• Mã ngành 0118, 0129, 0161:</strong> Trồng hoa, cây lâu năm và hoạt động dịch vụ trồng trọt, nhân giống cây xanh.</li>
                                <li><strong>• Mã ngành 4312, 4322, 4390:</strong> Chuẩn bị mặt bằng, lắp đặt hệ thống tưới tiêu cấp thoát nước và xây dựng tiểu cảnh chuyên dụng.</li>
                                <li><strong>• Mã ngành 4620, 4933:</strong> Cung ứng nông lâm sản, cây công trình và vận tải hàng hóa chuyên dụng.</li>
                                <li><strong>• An toàn lao động:</strong> Đầy đủ chứng chỉ an toàn cắt tỉa trên cao, bảo hiểm và hợp đồng xuất hóa đơn VAT hợp lệ.</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- SECTION 5 (UX BUILDER GRID): III. DỊCH VỤ (4 NHÓM - 10 HẠNG MỤC)  -->
        <!-- ================================================================= -->
        <section id="dich-vu" class="py-7 md:py-10 bg-brand-50/50 border-y border-brand-100">
            <div class="pl-container">
                <div class="flatsome-section-title flex-wrap gap-2">
                    <h2 class="text-sm md:text-base">Dịch vụ cảnh quan & cây xanh</h2>
                    <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar max-w-full py-1">
                        <button type="button" data-srv="all" onclick="filterServices('all')" class="srv-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-brand-700 text-white transition">Tất cả (10)</button>
                        <button type="button" data-srv="thiet-ke" onclick="filterServices('thiet-ke')" class="srv-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand-600 transition">Thiết kế</button>
                        <button type="button" data-srv="thi-cong" onclick="filterServices('thi-cong')" class="srv-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand-600 transition">Thi công</button>
                        <button type="button" data-srv="cung-cap" onclick="filterServices('cung-cap')" class="srv-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand-600 transition">Cung cấp</button>
                        <button type="button" data-srv="cham-soc" onclick="filterServices('cham-soc')" class="srv-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand-600 transition">Chăm sóc</button>
                    </div>
                </div>

                <!-- Lưới 10 dịch vụ với đúng từng link ảnh Drive -->
                <div id="servicesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 xl:grid-cols-5 gap-3 md:gap-4">
                    <!-- Render bởi JS -->
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- SECTION 6 (UX BUILDER PORTFOLIO): DỰ ÁN ĐÃ THI CÔNG + ẢNH THỰC TẾ -->
        <!-- ================================================================= -->
        <section id="du-an" class="py-7 md:py-10 bg-white">
            <div class="pl-container">
                <div class="flatsome-section-title flex-wrap gap-2">
                    <h2 class="text-sm md:text-base">Dự án đã thi công</h2>
                    <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar max-w-full py-1">
                        <button type="button" data-prj="all" onclick="filterProjects('all')" class="prj-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-brand-700 text-white transition">Tất cả</button>
                        <button type="button" data-prj="kcn" onclick="filterProjects('kcn')" class="prj-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-gray-100 text-gray-700 hover:bg-brand-50 transition">KCN & Nhà máy</button>
                        <button type="button" data-prj="resort" onclick="filterProjects('resort')" class="prj-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-gray-100 text-gray-700 hover:bg-brand-50 transition">Resort & Khách sạn</button>
                        <button type="button" data-prj="do-thi" onclick="filterProjects('do-thi')" class="prj-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-gray-100 text-gray-700 hover:bg-brand-50 transition">Đô thị & Công viên</button>
                        <button type="button" data-prj="biet-thu" onclick="filterProjects('biet-thu')" class="prj-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-gray-100 text-gray-700 hover:bg-brand-50 transition">Biệt thự & Sân vườn</button>
                    </div>
                </div>

                <!-- 4 Hạng mục Dự án chính -->
                <div id="projectsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5 md:gap-4 mb-8">
                    <!-- Render bởi JS -->
                </div>

                <!-- Thư viện Hình ảnh Thi công & Chăm sóc Thực tế tại Đà Nẵng -->
                <div class="flatsome-section-title">
                    <h2 class="text-sm md:text-base">Hình ảnh thi công thực tế tại Phương Linh</h2>
                    <span class="text-[11.5px] text-gray-500 hidden sm:inline">Nhấn vào ảnh để phóng to</span>
                </div>
                <div id="realGalleryGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-6 gap-2 md:gap-3">
                    <!-- Render 11 ảnh thực tế độc lập -->
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- SECTION 7 (UX BUILDER BLOG POSTS): V. TIN TỨC & BÀI VIẾT TRANG CHỦ-->
        <!-- ================================================================= -->
        <section id="tin-tuc" class="py-7 md:py-10 bg-gray-50 border-t border-gray-100">
            <div class="pl-container">
                <div class="flatsome-section-title flex-wrap gap-2">
                    <h2 class="text-sm md:text-base">Tin tức & Kiến thức cảnh quan</h2>
                    <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar max-w-full py-1">
                        <button type="button" data-news="all" onclick="filterNews('all')" class="news-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-brand-700 text-white transition">Tất cả bài viết</button>
                        <button type="button" data-news="ky-thuat" onclick="filterNews('ky-thuat')" class="news-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-white border border-gray-200 text-gray-700 transition">Kỹ thuật chăm sóc</button>
                        <button type="button" data-news="thiet-ke" onclick="filterNews('thiet-ke')" class="news-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-white border border-gray-200 text-gray-700 transition">Xu hướng cảnh quan</button>
                        <button type="button" data-news="du-an" onclick="filterNews('du-an')" class="news-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-white border border-gray-200 text-gray-700 transition">Nhật ký thi công</button>
                    </div>
                </div>

                <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5 md:gap-4">
                    <!-- Render bởi JS -->
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- SECTION 8 (UX BUILDER CONTACT & FORM): FORM BÁO GIÁ + FANPAGE + MAP-->
        <!-- Đưa Form yêu cầu báo giá, Google Map và Fanpage ra ngoài trang chủ -->
        <!-- ================================================================= -->
        <section id="bao-gia" class="py-8 md:py-10 bg-white border-t border-gray-200">
            <div class="pl-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm md:text-base">Yêu cầu tư vấn & Nhận báo giá nhanh</h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
                    <!-- Cột trái: Form Yêu cầu & Báo giá -->
                    <div class="lg:col-span-7 bg-brand-50/60 border border-brand-200 rounded-xl p-4 md:p-6">
                        <h3 class="text-sm md:text-base font-bold text-brand-800 mb-1">Gửi yêu cầu khảo sát & báo giá miễn phí</h3>
                        <p class="text-xs text-gray-600 mb-4">Kỹ sư cảnh quan Phương Linh sẽ liên hệ tư vấn và gửi báo giá chi tiết trong vòng 15 phút.</p>

                        <form id="quoteForm" class="space-y-3">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên / Đơn vị *</label>
                                    <input id="qName" type="text" required placeholder="Nhập họ tên hoặc tên công ty"
                                        class="w-full h-9 px-3 text-xs bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-700">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="qPhone" type="tel" required placeholder="VD: 0965.808.567"
                                        class="w-full h-9 px-3 text-xs bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-700">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="qService" class="block text-xs font-semibold text-gray-700 mb-1">Hạng mục quan tâm</label>
                                    <select id="qService" class="w-full h-9 px-3 text-xs bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-700">
                                        <option value="Thiết kế cảnh quan">Thiết kế cảnh quan sân vườn / dự án</option>
                                        <option value="Thi công cây xanh & Cảnh quan">Thi công trồng cây xanh, thảm cỏ, tiểu cảnh</option>
                                        <option value="Cung cấp cây xanh & Vật tư">Mua cây công trình, cây bóng mát, thảm cỏ</option>
                                        <option value="Chăm sóc & Bảo dưỡng định kỳ">Chăm sóc, cắt tỉa cây xanh định kỳ</option>
                                        <option value="Cắt tỉa cây cao đô thị">Cắt tỉa cây cao, xử lý cây ngã đổ</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="qArea" class="block text-xs font-semibold text-gray-700 mb-1">Địa điểm / Diện tích dự kiến</label>
                                    <input id="qArea" type="text" placeholder="VD: Hòa Xuân Đà Nẵng, 500m²"
                                        class="w-full h-9 px-3 text-xs bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-700">
                                </div>
                            </div>

                            <div>
                                <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Nội dung yêu cầu chi tiết</label>
                                <textarea id="qNote" rows="3" placeholder="Mô tả số lượng cây, diện tích thảm cỏ hoặc hạng mục cần thi công..."
                                    class="w-full p-3 text-xs bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-700"></textarea>
                            </div>

                            <div class="flex flex-wrap items-center gap-2.5 pt-1">
                                <button type="submit"
                                    class="inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-lg bg-brand-700 hover:bg-brand-800 text-white text-xs font-bold shadow-sm transition">
                                    <i class="fa-solid fa-paper-plane"></i> Gửi yêu cầu báo giá
                                </button>
                                <a href="https://zalo.me/0965808567" target="_blank" rel="noopener"
                                    class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold transition">
                                    <i class="fa-solid fa-comment-dots"></i> Nhắn Zalo: 0965.808.567
                                </a>
                            </div>
                        </form>
                    </div>

                    <!-- Cột phải: Fanpage Facebook chính thức ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-white border border-gray-200 rounded-xl p-4 shadow-sm">
                        <div class="flex items-center justify-between mb-3 pb-2 border-b border-gray-100">
                            <div class="flex items-center gap-2">
                                <i class="fa-brands fa-facebook text-blue-600 text-xl"></i>
                                <div>
                                    <h3 class="text-xs font-bold text-gray-800 uppercase">Fanpage Facebook Chính Thức</h3>
                                    <p class="text-[11px] text-gray-500">fb.com/chamsoccayxanhcanhquan</p>
                                </div>
                            </div>
                            <a href="https://www.facebook.com/chamsoccayxanhcanhquan" target="_blank" rel="noopener"
                                class="px-2.5 py-1 rounded bg-blue-600 hover:bg-blue-700 text-white text-[11px] font-semibold transition whitespace-nowrap">
                                Theo dõi
                            </a>
                        </div>

                        <!-- Facebook Page Plugin Iframe chuẩn Responsive -->
                        <div class="w-full overflow-hidden rounded-lg border border-gray-200 bg-gray-50">
                            <iframe
                                title="Fanpage Cây Xanh Cảnh Quan Phương Linh"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fchamsoccayxanhcanhquan&tabs=timeline&width=500&height=330&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                class="w-full h-[330px] border-0"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                            </iframe>
                        </div>
                        <p class="text-[11px] text-gray-500 mt-2 text-center">
                            Cập nhật hình ảnh công trình & cây xanh mới về vườn mỗi ngày tại
                            <a href="https://www.facebook.com/chamsoccayxanhcanhquan" target="_blank" rel="noopener" class="text-brand-700 font-semibold hover:underline">Fanpage Phương Linh</a>.
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- SECTION 9 (UX BUILDER MAP & CONTACT): VI. LIÊN HỆ & GOOGLE MAP    -->
        <!-- Đưa bản đồ Google Map trực tiếp ra ngoài trang chủ                -->
        <!-- ================================================================= -->
        <section id="lien-he" class="py-7 md:py-10 bg-gray-50 border-t border-gray-200">
            <div class="pl-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm md:text-base">Liên hệ & Bản đồ đường đi</h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
                    <!-- Thông tin liên hệ chi tiết -->
                    <div class="lg:col-span-5 bg-white border border-gray-200 rounded-xl p-4 md:p-5 flex flex-col justify-between space-y-4">
                        <div class="space-y-3">
                            <div class="flex items-center gap-3 pb-3 border-b border-gray-100">
                                <img src="https://drive.google.com/thumbnail?id=19Q5a8jIz-AMSxSa-FY9X4ZmxcjgGh2rE&sz=w300"
                                    alt="Logo Phương Linh"
                                    data-gdrive-id="19Q5a8jIz-AMSxSa-FY9X4ZmxcjgGh2rE"
                                    onerror="handleGDriveError(this, 'LOGO')"
                                    class="h-11 w-auto object-contain">
                                <div>
                                    <h3 class="text-xs md:text-sm font-extrabold text-brand-800 uppercase leading-snug">CÔNG TY TNHH MTV CÂY XANH, CẢNH QUAN PHƯƠNG LINH</h3>
                                    <p class="text-[11px] text-gray-500">MST: 0402330576</p>
                                </div>
                            </div>

                            <ul class="space-y-2.5 text-[13px] text-gray-700">
                                <li class="flex items-start gap-2.5">
                                    <i class="fa-solid fa-location-dot text-brand-700 mt-1 shrink-0"></i>
                                    <span><strong>Địa chỉ:</strong> 38 Cổ Mân Cúc 3, Phường Hòa Xuân, TP Đà Nẵng</span>
                                </li>
                                <li class="flex items-start gap-2.5">
                                    <i class="fa-solid fa-phone text-brand-700 mt-1 shrink-0"></i>
                                    <span><strong>Hotline / Zalo:</strong> <a href="tel:0965808567" class="font-bold text-brand-800 hover:underline">0965.808.567</a></span>
                                </li>
                                <li class="flex items-start gap-2.5">
                                    <i class="fa-solid fa-envelope text-brand-700 mt-1 shrink-0"></i>
                                    <span class="break-all"><strong>Email:</strong> cayxanhcanhquanphuonglinh@gmail.com</span>
                                </li>
                                <li class="flex items-start gap-2.5">
                                    <i class="fa-solid fa-globe text-brand-700 mt-1 shrink-0"></i>
                                    <span class="break-all"><strong>Website:</strong> cayxanhcanhquanphuonglinh.com.vn</span>
                                </li>
                                <li class="flex items-start gap-2.5">
                                    <i class="fa-brands fa-facebook text-brand-700 mt-1 shrink-0"></i>
                                    <span class="break-all"><strong>Fanpage:</strong> <a href="https://www.facebook.com/chamsoccayxanhcanhquan" target="_blank" rel="noopener" class="text-brand-700 hover:underline">facebook.com/chamsoccayxanhcanhquan</a></span>
                                </li>
                                <li class="flex items-start gap-2.5">
                                    <i class="fa-solid fa-clock text-brand-700 mt-1 shrink-0"></i>
                                    <span><strong>Giờ làm việc:</strong> Thứ 2 – Chủ Nhật (07:00 – 18:00)</span>
                                </li>
                            </ul>
                        </div>

                        <a href="https://www.google.com/maps/search/?api=1&query=38+C%E1%BB%95+M%C3%A2n+C%C3%BAc+3,+H%C3%B2a+Xu%C3%A2n,+%C4%90%C3%A0+N%E1%BA%B5ng"
                            target="_blank" rel="noopener"
                            class="w-full inline-flex items-center justify-center gap-2 py-2.5 px-4 rounded-lg bg-brand-700 hover:bg-brand-800 text-white text-xs font-bold transition">
                            <i class="fa-solid fa-map-location-dot"></i> Mở chỉ đường trên Google Maps
                        </a>
                    </div>

                    <!-- Bản đồ Google Map nhúng trực tiếp tại trang chủ -->
                    <div class="lg:col-span-7 rounded-xl overflow-hidden border border-gray-200 shadow-sm bg-white min-h-[300px] md:min-h-[360px]">
                        <iframe
                            title="Bản đồ 38 Cổ Mân Cúc 3, Phường Hòa Xuân, TP Đà Nẵng"
                            src="https://maps.google.com/maps?q=38%20C%E1%BB%95%20M%C3%A2n%20C%C3%BAc%203,%20Ph%C6%B0%E1%BB%9Dng%20H%C3%B2a%20Xu%C3%A2n,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                            class="w-full h-full min-h-[300px] md:min-h-[360px] border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade">
                        </iframe>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ===================================================================== -->
    <!-- FOOTER CHUẨN FLATSOME                                                 -->
    <!-- ===================================================================== -->
    <footer class="bg-brand-900 text-gray-200 pt-8 pb-24 md:pb-8 w-full">
        <div class="pl-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-6 border-b border-brand-800 text-xs">
                <div class="space-y-2.5">
                    <div class="flex items-center gap-2.5">
                        <img src="https://drive.google.com/thumbnail?id=19Q5a8jIz-AMSxSa-FY9X4ZmxcjgGh2rE&sz=w300"
                            alt="Logo Phương Linh"
                            data-gdrive-id="19Q5a8jIz-AMSxSa-FY9X4ZmxcjgGh2rE"
                            onerror="handleGDriveError(this, 'LOGO')"
                            class="h-10 w-auto bg-white p-1 rounded object-contain">
                        <span class="font-bold text-white uppercase leading-snug">CÂY XANH, CẢNH QUAN PHƯƠNG LINH</span>
                    </div>
                    <p class="text-gray-300 leading-relaxed">
                        Đơn vị thiết kế, thi công cảnh quan, cung cấp cây xanh công trình, thảm cỏ và chăm sóc bảo dưỡng cây xanh chuyên nghiệp tại TP Đà Nẵng.
                    </p>
                    <p class="text-gray-300">MST: 0402330576 • ĐDPL: Võ Duy Linh</p>
                </div>

                <div>
                    <h4 class="text-white font-bold uppercase mb-3 text-[12.5px]">Dịch vụ chính</h4>
                    <ul class="space-y-2 text-gray-300">
                        <li><a href="#dich-vu" onclick="filterServices('thiet-ke')" class="hover:text-white transition">• Thiết kế cảnh quan sân vườn, resort, KCN</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('thi-cong')" class="hover:text-white transition">• Thi công cây xanh công trình & tiểu cảnh</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('cung-cap')" class="hover:text-white transition">• Cung cấp cây bóng mát, thảm cỏ, vật tư</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('cham-soc')" class="hover:text-white transition">• Chăm sóc bảo dưỡng & cắt tỉa cây cao</a></li>
                    </ul>
                </div>

                <div>
                    <h4 class="text-white font-bold uppercase mb-3 text-[12.5px]">Danh mục nhanh</h4>
                    <ul class="space-y-2 text-gray-300">
                        <li><a href="#gioi-thieu" class="hover:text-white transition">• Giới thiệu & Hồ sơ năng lực (PDF)</a></li>
                        <li><a href="#du-an" class="hover:text-white transition">• Dự án đã thi công</a></li>
                        <li><a href="#san-pham" class="hover:text-white transition">• Sản phẩm cây xanh & thảm cỏ</a></li>
                        <li><a href="#tin-tuc" class="hover:text-white transition">• Tin tức & Kiến thức chăm sóc</a></li>
                    </ul>
                </div>

                <div>
                    <h4 class="text-white font-bold uppercase mb-3 text-[12.5px]">Thông tin liên hệ</h4>
                    <ul class="space-y-2 text-gray-300">
                        <li><i class="fa-solid fa-location-dot mr-1.5 text-brand-500"></i> 38 Cổ Mân Cúc 3, P. Hòa Xuân, TP Đà Nẵng</li>
                        <li><i class="fa-solid fa-phone mr-1.5 text-brand-500"></i> Hotline / Zalo: <a href="tel:0965808567" class="text-white font-bold">0965.808.567</a></li>
                        <li class="break-all"><i class="fa-solid fa-envelope mr-1.5 text-brand-500"></i> cayxanhcanhquanphuonglinh@gmail.com</li>
                        <li><i class="fa-solid fa-globe mr-1.5 text-brand-500"></i> cayxanhcanhquanphuonglinh.com.vn</li>
                    </ul>
                </div>
            </div>

            <div class="pt-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11.5px] text-gray-400 text-center sm:text-left">
                <p>© 2026 CÔNG TY TNHH MTV CÂY XANH, CẢNH QUAN PHƯƠNG LINH. Bản quyền được bảo lưu.</p>
                <p>Website: cayxanhcanhquanphuonglinh.com.vn</p>
            </div>
        </div>
    </footer>

    <!-- ===================================================================== -->
    <!-- CỤM NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE                      -->
    <!-- Thanh nổi bật dưới cùng trên điện thoại & nút nổi bên phải trên PC    -->
    <!-- ===================================================================== -->
    <!-- Giao diện Máy tính -->
    <div class="hidden md:flex fixed right-3 bottom-4 z-40 flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0965808567" target="_blank" rel="noopener" aria-label="Chat Zalo 0965.808.567"
            class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0054cc] text-white rounded-full shadow-lg px-3.5 py-2 transition">
            <span class="text-xs font-bold whitespace-nowrap">Chat Zalo</span>
            <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/chamsoccayxanhcanhquan" target="_blank" rel="noopener" aria-label="Fanpage Facebook Phương Linh"
            class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#145dbf] text-white rounded-full shadow-lg px-3.5 py-2 transition">
            <span class="text-xs font-bold whitespace-nowrap">Facebook</span>
            <span class="w-6 h-6 rounded-full bg-white/15 flex items-center justify-center shrink-0">
                <i class="fa-brands fa-facebook-f text-sm"></i>
            </span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0965808567" aria-label="Gọi Hotline 0965.808.567"
            class="hotline-pulse flex items-center gap-2 bg-brand-700 hover:bg-brand-800 text-white rounded-full shadow-xl px-4 py-2.5 transition">
            <span class="text-xs font-extrabold whitespace-nowrap">0965.808.567</span>
            <span class="w-6 h-6 rounded-full bg-white text-brand-700 flex items-center justify-center shrink-0">
                <i class="fa-solid fa-phone-volume text-xs phone-shake"></i>
            </span>
        </a>
    </div>

    <!-- Giao diện Điện thoại: Thanh liên hệ nổi bật dưới cùng (Không tràn viền, dễ bấm) -->
    <div class="md:hidden fixed bottom-2 left-2 right-2 z-40 bg-white/95 backdrop-blur-md p-1.5 rounded-2xl shadow-[0_10px_30px_rgba(0,0,0,0.28)] border-2 border-brand-600/30">
        <div class="grid grid-cols-12 gap-1.5 items-stretch">
            <!-- Nút Gọi ngay cực kỳ nổi bật kèm số Hotline -->
            <a href="tel:0965808567" aria-label="Gọi Hotline 0965.808.567"
                class="col-span-5 cta-sheen mobile-call-glow flex items-center justify-center gap-1.5 py-2 px-2 rounded-xl bg-gradient-to-r from-red-600 via-red-500 to-orange-500 text-white shadow-md active:scale-95 transition">
                <span class="w-7 h-7 rounded-full bg-white text-red-600 flex items-center justify-center shrink-0 shadow-sm">
                    <i class="fa-solid fa-phone-volume text-xs phone-shake"></i>
                </span>
                <span class="flex flex-col leading-tight text-left min-w-0">
                    <span class="text-[11px] font-extrabold uppercase tracking-tight whitespace-nowrap">Gọi ngay</span>
                    <span class="text-[10px] font-bold text-yellow-100 whitespace-nowrap">0965.808.567</span>
                </span>
            </a>

            <!-- Nút Chat Zalo nổi bật kèm chấm xanh Online -->
            <a href="https://zalo.me/0965808567" target="_blank" rel="noopener" aria-label="Chat Zalo 0965.808.567"
                class="col-span-4 relative flex items-center justify-center gap-1.5 py-2 px-1.5 rounded-xl bg-gradient-to-r from-[#0068FF] to-[#0091FF] text-white font-extrabold text-[11.5px] shadow-md active:scale-95 transition">
                <span class="relative w-7 h-7 rounded-full bg-white text-[#0068FF] font-black text-[9.5px] flex items-center justify-center shrink-0 shadow-sm">
                    Zalo
                    <span class="absolute -top-0.5 -right-0.5 w-2.5 h-2.5 rounded-full bg-green-400 border-2 border-white"></span>
                </span>
                <span class="whitespace-nowrap">Chat Zalo</span>
            </a>

            <!-- Nút Facebook nổi bật -->
            <a href="https://www.facebook.com/chamsoccayxanhcanhquan" target="_blank" rel="noopener" aria-label="Fanpage Facebook Phương Linh"
                class="col-span-3 flex flex-col items-center justify-center gap-0.5 py-1.5 px-1 rounded-xl bg-gradient-to-r from-[#1877F2] to-[#0D5BD9] text-white font-extrabold text-[10.5px] shadow-md active:scale-95 transition">
                <span class="w-6 h-6 rounded-full bg-white text-[#1877F2] flex items-center justify-center shrink-0 shadow-sm">
                    <i class="fa-brands fa-facebook-f text-xs"></i>
                </span>
                <span class="whitespace-nowrap leading-none">Facebook</span>
            </a>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- GIỎ HÀNG FLATSOME DRAWER                                              -->
    <!-- ===================================================================== -->
    <div id="cartBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-[90%] max-w-[380px] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 border-b border-gray-200 bg-brand-800 text-white">
            <h3 class="text-xs font-bold uppercase tracking-wide"><i class="fa-solid fa-cart-shopping mr-1.5"></i> Giỏ hàng của bạn</h3>
            <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full hover:bg-brand-700 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-3.5 space-y-3">
            <!-- Render JS -->
        </div>
        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm font-bold">
                <span>Tạm tính:</span>
                <span id="cartTotalPrice" class="text-brand-800">0₫</span>
            </div>
            <button type="button" onclick="checkoutFromCart()"
                class="w-full py-2.5 rounded-lg bg-brand-700 hover:bg-brand-800 text-white text-xs font-bold transition">
                Gửi đơn đặt hàng / Báo giá số lượng lớn
            </button>
        </div>
    </aside>

    <!-- ===================================================================== -->
    <!-- MODAL XEM NHANH SẢN PHẨM / BÀI VIẾT / ẢNH PHÓNG TO / PROFILE PDF      -->
    <!-- ===================================================================== -->
    <div id="universalModal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 md:p-6">
        <div class="bg-white rounded-xl max-w-3xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeUniversalModal()" aria-label="Đóng"
                class="sticky top-2 float-right mr-2 mt-2 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand-700 hover:text-white text-gray-700 flex items-center justify-center transition">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="universalModalBody" class="p-4 md:p-6 clear-both"></div>
        </div>
    </div>

    <!-- Thông báo Toast (Thay thế hoàn toàn alert()) -->
    <div id="toastBox" class="fixed top-20 right-3 z-50 max-w-xs hidden bg-brand-800 text-white text-xs font-medium px-4 py-3 rounded-lg shadow-xl border border-brand-600">
    </div>

    <!-- ===================================================================== -->
    <!-- JAVASCRIPT: DỮ LIỆU CHÍNH XÁC, SLIDER 3S, LỌC FLATSOME, GIỎ HÀNG, PDF -->
    <!-- ===================================================================== -->
    <script>
        /* =================================================================
           1. HỖ TRỢ TẢI ẢNH GOOGLE DRIVE ỔN ĐỊNH VỚI CƠ CHẾ DỰ PHÒNG 3 TẦNG
           ================================================================= */
        function getDriveThumb(id, size = 800) {
            return `https://drive.google.com/thumbnail?id=${id}&sz=w${size}`;
        }

        function handleGDriveError(img, label) {
            const id = img.getAttribute('data-gdrive-id');
            const step = parseInt(img.getAttribute('data-retry-step') || '0', 10);
            if (!id) return;

            if (step === 0) {
                img.setAttribute('data-retry-step', '1');
                img.src = `https://lh3.googleusercontent.com/d/${id}`;
            } else if (step === 1) {
                img.setAttribute('data-retry-step', '2');
                img.src = `https://drive.google.com/uc?export=view&id=${id}`;
            } else {
                img.onerror = null;
                const safeLabel = encodeURIComponent(label || 'Phuong Linh');
                img.src = `https://placehold.co/600x450/f0fdf4/166534?text=${safeLabel}`;
            }
        }

        /* =================================================================
           2. DỮ LIỆU SẢN PHẨM (ĐÚNG DANH MỤC & ẢNH THỰC TẾ TỪ GOOGLE DRIVE)
           ================================================================= */
        const PRODUCTS = [
            // Cây bóng mát / Cây công trình
            {
                id: 'sp-01',
                name: 'Cây Bàng Đài Loan Công Trình Cao 3m - 4m',
                category: 'cay-bong-mat',
                categoryLabel: 'Cây bóng mát',
                imgId: '1mFudmHg2bx2LqNCi5vQrAPAE5KTbHk2w',
                originalPrice: 850000,
                salePrice: 680000,
                unit: 'Cây',
                desc: 'Cây Bàng Đài Loan tán tầng đẹp, thân thẳng, đã dưỡng bầu ổn định tại vườn ươm Đà Nẵng, phù hợp trồng đường phố, nhà máy và biệt thự.'
            },
            {
                id: 'sp-02',
                name: 'Cây Giáng Hương Bóng Mát Đường Kính 10-12cm',
                category: 'cay-bong-mat',
                categoryLabel: 'Cây bóng mát',
                imgId: '1rUH8OYjK40frprIf6MNf1ofYR5FUA4N7',
                originalPrice: 1850000,
                salePrice: 1480000,
                unit: 'Cây',
                desc: 'Cây Giáng Hương cho hoa vàng thơm ngát, tán rộng mát quanh năm, chịu hạn và chịu gió biển miền Trung rất tốt.'
            },
            {
                id: 'sp-03',
                name: 'Cây Lát Hoa Công Trình Dưỡng Bầu Khỏe',
                category: 'cay-bong-mat',
                categoryLabel: 'Cây bóng mát',
                imgId: '1yxsgV_uvMRlBhRc3_t5Q7G63AhB9_Ejo',
                originalPrice: 1200000,
                salePrice: 990000,
                unit: 'Cây',
                desc: 'Cây Lát Hoa xanh tốt quanh năm, rễ cọc bám chắc, chuyên trồng tại khu công nghiệp, công viên và tuyến đường đô thị.'
            },
            {
                id: 'sp-04',
                name: 'Cây Chuông Vàng / Kèn Hồng Công Trình',
                category: 'cay-bong-mat',
                categoryLabel: 'Cây bóng mát',
                imgId: '1yVpqP4-9a9F6hczT7BaS6RVWP2CTWd8G',
                originalPrice: 950000,
                salePrice: 760000,
                unit: 'Cây',
                desc: 'Cây hoa công trình nổi bật cho resort, khu đô thị và quán cafe sân vườn. Cây khỏe, rễ ổn định, giao trồng tận nơi.'
            },

            // Cây bụi / Cây trồng viền
            {
                id: 'sp-05',
                name: 'Cây Chuỗi Ngọc Vàng Trồng Viền Bồn Hoa',
                category: 'cay-bui',
                categoryLabel: 'Cây bụi & viền',
                imgId: '1OBqowMngvEkut1eHkn0ZNe0z3dkJGZAV',
                originalPrice: 18000,
                salePrice: 14000,
                unit: 'Bầu',
                desc: 'Cây chuỗi ngọc lá vàng tươi, dễ cắt tỉa tạo hình thảm viền và hàng rào cảnh quan công trình.'
            },
            {
                id: 'sp-06',
                name: 'Cây Cẩm Tú Mai / Chiều Tím Trồng Thảm',
                category: 'cay-bui',
                categoryLabel: 'Cây bụi & viền',
                imgId: '1LDJPOWh8LM8JnH4jv0-cBCquUCMYKRNI',
                originalPrice: 22000,
                salePrice: 18000,
                unit: 'Bầu',
                desc: 'Cây bụi ra hoa quanh năm, chịu nắng tốt, phù hợp trồng viền lối đi sân vườn, công viên và nhà máy.'
            },
            {
                id: 'sp-07',
                name: 'Cây Dền Đỏ / Ắc Ó Cắt Tỉa Hàng Rào',
                category: 'cay-bui',
                categoryLabel: 'Cây bụi & viền',
                imgId: '1arAnFcWBwN1UacmWDUJPeMO3smjvbRrd',
                originalPrice: 16000,
                salePrice: 12000,
                unit: 'Bầu',
                desc: 'Cây trồng nền tạo điểm nhấn màu sắc rực rỡ, sinh trưởng nhanh, ít sâu bệnh.'
            },

            // Cây nội thất / Cây văn phòng
            {
                id: 'sp-08',
                name: 'Cây Kim Tiền / Lưỡi Hổ Chậu Sứ Văn Phòng',
                category: 'cay-noi-that',
                categoryLabel: 'Cây nội thất',
                imgId: '1h6rJ4EcqV8Kean-8CHC6TR5rWj0EE8nQ',
                originalPrice: 380000,
                salePrice: 310000,
                unit: 'Chậu',
                desc: 'Cây nội thất lọc không khí, mang ý nghĩa phong thủy tài lộc, thích nghi tốt môi trường máy lạnh văn phòng.'
            },
            {
                id: 'sp-09',
                name: 'Cây Trầu Bà Cột / Bàng Singapore Nội Thất',
                category: 'cay-noi-that',
                categoryLabel: 'Cây nội thất',
                imgId: '1egv_N3Qd1EFJ7koio79IdAXFyduPH_Xx',
                originalPrice: 520000,
                salePrice: 430000,
                unit: 'Chậu',
                desc: 'Tán lá xanh bóng sang trọng, thích hợp đặt sảnh lễ tân, phòng họp, khách sạn và phòng khách biệt thự.'
            },

            // Các loại cỏ công trình
            {
                id: 'sp-10',
                name: 'Cỏ Nhung Nhật Thảm Đẹp Loại 1 (Theo m²)',
                category: 'co-cong-trinh',
                categoryLabel: 'Cỏ công trình',
                imgId: '1GlUAZ479OUZsqGN45jpJGUcFPiXCDZB4',
                originalPrice: 48000,
                salePrice: 38000,
                unit: 'm²',
                desc: 'Thảm cỏ Nhung Nhật xanh mướt, sợi mịn êm chân, chuyên dùng cho sân vườn biệt thự, resort, sân golf mini.'
            },
            {
                id: 'sp-11',
                name: 'Cỏ Lá Gừng Thường & Thái Lan Trồng Công Trình',
                category: 'co-cong-trinh',
                categoryLabel: 'Cỏ công trình',
                imgId: '177dZa6XftFixx1-vnmAd6L3ORoM_ZhBh',
                originalPrice: 32000,
                salePrice: 25000,
                unit: 'm²',
                desc: 'Cỏ lá gừng chịu giẫm đạp cực tốt, dễ chăm sóc, tối ưu chi phí cho khuôn viên khu công nghiệp, trường học và công viên.'
            },
            {
                id: 'sp-12',
                name: 'Cỏ Đậu Phộng (Cỏ Lạc) Hoa Vàng Phủ Nền',
                category: 'co-cong-trinh',
                categoryLabel: 'Cỏ công trình',
                imgId: '1Z1tbwY2gM3mMwbMxs7BGElkvq3b2N2Bd',
                originalPrice: 45000,
                salePrice: 36000,
                unit: 'm²',
                desc: 'Cỏ đậu phộng nở hoa vàng rực rỡ quanh năm, giữ ẩm đất chống xói mòn taluy và làm đẹp cảnh quan resort.'
            }
        ];

        /* =================================================================
           3. DỮ LIỆU 10 DỊCH VỤ (4 NHÓM CHÍNH - ĐÚNG 10 ẢNH DRIVE)
           ================================================================= */
        const SERVICES = [
            {
                group: 'thiet-ke',
                groupName: '1. Thiết kế cảnh quan',
                title: 'Thiết kế cảnh quan sân vườn biệt thự, nhà phố',
                imgId: '1HaTwgdzklyf0F47_RAvxIWn_BDEByp1h',
                desc: 'Tư vấn bố cục mảng xanh, lối đi dạo, tiểu cảnh nước hài hòa phong thủy và kiến trúc nhà ở.'
            },
            {
                group: 'thiet-ke',
                groupName: '1. Thiết kế cảnh quan',
                title: 'Thiết kế cảnh quan resort, khách sạn, quán cafe',
                imgId: '1eR57PNJ625JjoPCW1MHrUv8EjS_vueSe',
                desc: 'Kiến tạo không gian nghỉ dưỡng sinh thái ấn tượng, tạo điểm check-in xanh thu hút khách hàng.'
            },
            {
                group: 'thiet-ke',
                groupName: '1. Thiết kế cảnh quan',
                title: 'Thiết kế cảnh quan khu công nghiệp, nhà máy, công viên, đô thị',
                imgId: '15wKCupAhZYRd5XDrUzPB3-XlI07cpmgs',
                desc: 'Quy hoạch tỷ lệ cây xanh chuẩn mật độ xây dựng, tạo bóng mát và giảm bụi tiếng ồn cho nhà máy.'
            },
            {
                group: 'thi-cong',
                groupName: '2. Thi công cây xanh & Cảnh quan',
                title: 'Thi công trồng cây xanh công trình, cây bóng mát',
                imgId: '13gMQDguqvdSB9jTrnzMYjrMWUsj7ErEc',
                desc: 'Trồng cây chuẩn kỹ thuật chống cọc, bón phân hữu cơ, cam kết tỷ lệ sống và bảo hành dài hạn.'
            },
            {
                group: 'thi-cong',
                groupName: '2. Thi công cây xanh & Cảnh quan',
                title: 'Thi công thảm cỏ, mảng xanh văn phòng, vườn tường đứng',
                imgId: '1pcLyF7lhiBgqRa4uagt1DkQ8BhzvXcgR',
                desc: 'Trải thảm cỏ phẳng đẹp, lắp đặt hệ thống tưới tự động và vườn tường đứng xanh mát cho văn phòng.'
            },
            {
                group: 'thi-cong',
                groupName: '2. Thi công cây xanh & Cảnh quan',
                title: 'Thi công tiểu cảnh sân vườn, hồ cá Koi, hòn non bộ',
                imgId: '1K6GHu8Vxa7c0qGTca-qNleMMqdGbeNk5',
                desc: 'Thi công trọn gói hồ cá Koi chuẩn hệ lọc, thác nước, hòn non bộ nghệ thuật và đá bước dạo.'
            },
            {
                group: 'cung-cap',
                groupName: '3. Cung cấp cây xanh & Vật tư',
                title: 'Cung cấp cây công trình, cây bóng mát, cây ăn trái',
                imgId: '1BAb1IC-_xa7qjULPq9Zgy-pUwHD0hsNe',
                desc: 'Nguồn cây dồi dào từ vườn ươm, đa dạng kích thước đường kính gốc, vận chuyển tận chân công trình.'
            },
            {
                group: 'cung-cap',
                groupName: '3. Cung cấp cây xanh & Vật tư',
                title: 'Cung cấp thảm cỏ (cỏ nhung nhật, cỏ lá gừng...)',
                imgId: '1Z1tbwY2gM3mMwbMxs7BGElkvq3b2N2Bd',
                desc: 'Cỏ tươi cắt mới mỗi ngày tại vườn, sạch cỏ dại, kèm đất trồng, phân bón và vật tư nông nghiệp.'
            },
            {
                group: 'cham-soc',
                groupName: '4. Chăm sóc & Bảo dưỡng định kỳ',
                title: 'Cắt tỉa cây xanh, thảm cỏ, bón phân, phòng trừ sâu bệnh',
                imgId: '1cHrftO3Yhw2CWtOzwdOpYPSfWM59E8vK',
                desc: 'Duy trì cảnh quan luôn xanh sạch đẹp định kỳ theo tháng/quý cho KCN, resort, tòa nhà và biệt thự.'
            },
            {
                group: 'cham-soc',
                groupName: '4. Chăm sóc & Bảo dưỡng định kỳ',
                title: 'Dịch vụ cắt tỉa cây cao đô thị, xử lý cây ngã đổ',
                imgId: '1M4t61jAOHdR37YZFSmaWcGaSWeP2dFCb',
                desc: 'Mé nhánh phòng chống mùa mưa bão, cưa hạ cây nguy hiểm bằng xe cẩu chuyên dụng an toàn tuyệt đối.'
            }
        ];

        /* =================================================================
           4. DỮ LIỆU 4 NHÓM DỰ ÁN ĐÃ THI CÔNG (ĐÚNG 4 ẢNH DRIVE)
           ================================================================= */
        const PROJECTS = [
            {
                cat: 'kcn',
                title: 'Khu công nghiệp & Nhà máy',
                location: 'KCN Hòa Khánh, Hòa Cầm & Chu Lai',
                imgId: '1G6ybKTsG3XMo1cwCIl5ll8zCpQX68mo0',
                desc: 'Thi công trồng cây bóng mát, trải thảm cỏ lá gừng và hợp đồng chăm sóc duy trì cảnh quan định kỳ quanh năm.'
            },
            {
                cat: 'resort',
                title: 'Resort, Khách sạn & Nhà hàng',
                location: 'Ven biển Sơn Trà – Ngũ Hành Sơn, Đà Nẵng',
                imgId: '1Htt2r1MjYLGwcsj4sXJJcsQSkfPT6GJV',
                desc: 'Thiết kế & thi công mảng xanh nhiệt đới, vườn hoa tạo điểm nhấn và bảo dưỡng thảm cỏ Nhung Nhật cao cấp.'
            },
            {
                cat: 'do-thi',
                title: 'Đô thị, Công viên & Đường phố',
                location: 'KĐT Hòa Xuân & Các tuyến đường TP Đà Nẵng',
                imgId: '1bdNyoGMazJQeGMAsBLpJvLxFbGZxP703',
                desc: 'Cung cấp trồng cây đô thị, cắt tỉa tạo tán an toàn mùa mưa bão và chăm sóc dải phân cách xanh.'
            },
            {
                cat: 'biet-thu',
                title: 'Biệt thự & Sân vườn tư nhân',
                location: 'Hòa Xuân, Euro Village & Hải Châu, Đà Nẵng',
                imgId: '1P6sSXCjN7iSZgtcArNeYxH98Dx5ZS9K1',
                desc: 'Hoàn thiện tiểu cảnh hồ cá Koi, cây ăn trái sân vườn, thảm cỏ và hệ thống tưới phun sương tự động.'
            }
        ];

        /* =================================================================
           5. THƯ VIỆN 11 ẢNH THỰC TẾ ĐỘC LẬP TỪ GOOGLE DRIVE
           ================================================================= */
        const REAL_PHOTOS = [
            { id: '1u9D-q5EcvzoH-1Dbga73dqsRhYLiJtCm', caption: 'Thi công & chăm sóc cây xanh thực tế tại Đà Nẵng' },
            { id: '1Lw_Pc_nkKOkFU1cME2e9zCJyDw6aEl34', caption: 'Đội ngũ nhân sự Phương Linh thi công cảnh quan' },
            { id: '1qB4kgzGLXHybTiePHOM5ZB4z-LKAYRCN', caption: 'Cung cấp cây xanh & dưỡng bầu tại vườn ươm' },
            { id: '19Qqm2_lPRyksZzHaXvn6OwcMpyIDNSAI', caption: 'Cắt tỉa cành và bảo dưỡng mảng xanh định kỳ' },
            { id: '177dZa6XftFixx1-vnmAd6L3ORoM_ZhBh', caption: 'Thi công thảm cỏ xanh mướt cho công trình' },
            { id: '1egv_N3Qd1EFJ7koio79IdAXFyduPH_Xx', caption: 'Chăm sóc mảng xanh nội thất & khuôn viên' },
            { id: '1arAnFcWBwN1UacmWDUJPeMO3smjvbRrd', caption: 'Trồng cây bụi tạo viền & phối cảnh hoa' },
            { id: '1LDJPOWh8LM8JnH4jv0-cBCquUCMYKRNI', caption: 'Tạo hình bồn hoa và cắt tỉa hàng rào cảnh quan' },
            { id: '1yVpqP4-9a9F6hczT7BaS6RVWP2CTWd8G', caption: 'Vận chuyển & trồng cây bóng mát công trình' },
            { id: '1yxsgV_uvMRlBhRc3_t5Q7G63AhB9_Ejo', caption: 'Cây công trình tán đẹp bàn giao chủ đầu tư' },
            { id: '1rUH8OYjK40frprIf6MNf1ofYR5FUA4N7', caption: 'Hoàn thiện công trình cây xanh Phương Linh' }
        ];

        /* =================================================================
           6. DANH MỤC BÀI VIẾT / TIN TỨC TRANG CHỦ
           ================================================================= */
        const NEWS_ARTICLES = [
            {
                id: 'news-1',
                cat: 'ky-thuat',
                catLabel: 'Kỹ thuật chăm sóc',
                date: '15/12/2026',
                imgId: '1cHrftO3Yhw2CWtOzwdOpYPSfWM59E8vK',
                title: 'Quy trình cắt tỉa cây xanh phòng chống gió bão tại Đà Nẵng',
                excerpt: 'Hướng dẫn kỹ thuật mé nhánh, hạ độ cao tán cây đúng thời điểm giúp cây xanh đô thị an toàn qua mùa mưa bão miền Trung.',
                content: 'Tại khu vực Đà Nẵng và miền Trung, trước mùa mưa bão hằng năm, việc khảo sát và cắt tỉa tán cây bóng mát là yêu cầu bắt buộc nhằm giảm sức cản gió, tránh gãy đổ gây nguy hiểm. Đội ngũ Phương Linh áp dụng quy trình 4 bước: (1) Đánh giá độ nghiêng và bộ rễ, (2) Cắt bỏ cành khô, cành sâu bệnh và cành vươn quá dài, (3) Bôi keo liền sẹo chống nấm xâm nhập, (4) Thu gom xử lý cành lá gọn gàng trong ngày.'
            },
            {
                id: 'news-2',
                cat: 'thiet-ke',
                catLabel: 'Xu hướng cảnh quan',
                date: '08/12/2026',
                imgId: '1HaTwgdzklyf0F47_RAvxIWn_BDEByp1h',
                title: 'Top 5 loại cây bóng mát ít rụng lá, bền đẹp cho sân vườn biệt thự',
                excerpt: 'Gợi ý lựa chọn Bàng Đài Loan, Giáng Hương, Lát Hoa, Chuông Vàng và Sang giàu thẩm mỹ, dễ chăm sóc cho nhà phố và biệt thự.',
                content: 'Khi chọn cây bóng mát cho sân vườn biệt thự hoặc nhà phố, gia chủ nên ưu tiên các loài cây có rễ cọc ăn sâu (không phá vỡ nền móng), lá nhỏ ít rụng và dáng tán đẹp. Top 5 lựa chọn được khách hàng Phương Linh ưa chuộng nhất năm 2026 gồm: Bàng Đài Loan (tán tầng sang trọng), Giáng Hương (hoa vàng thơm), Kèn Hồng, Lát Hoa và cây ăn trái thân gỗ như Vú Sữa, Xoài Thái.'
            },
            {
                id: 'news-3',
                cat: 'ky-thuat',
                catLabel: 'Kỹ thuật chăm sóc',
                date: '26/11/2026',
                imgId: '1GlUAZ479OUZsqGN45jpJGUcFPiXCDZB4',
                title: 'Cách phân biệt & chọn Cỏ Nhung Nhật hay Cỏ Lá Gừng cho công trình',
                excerpt: 'So sánh chi phí đầu tư, độ bền giẫm đạp và lịch bảo dưỡng định kỳ giữa hai dòng thảm cỏ phổ biến nhất hiện nay.',
                content: 'Cỏ Nhung Nhật nổi bật với độ mịn cao, màu xanh ngọc sang trọng, rất hợp cho biệt thự, resort và khu vực ít đi lại mạnh. Trong khi đó, Cỏ Lá Gừng (thường và Thái Lan) lại có sức sống bền bỉ, chịu bóng râm một phần, ít tốn công cắt tỉa và giá thành tiết kiệm hơn, là lựa chọn số 1 cho khuôn viên nhà máy, khu công nghiệp và công viên công cộng.'
            },
            {
                id: 'news-4',
                cat: 'du-an',
                catLabel: 'Nhật ký thi công',
                date: '14/11/2026',
                imgId: '1G6ybKTsG3XMo1cwCIl5ll8zCpQX68mo0',
                title: 'Phương Linh bàn giao gói chăm sóc cảnh quan khu công nghiệp định kỳ',
                excerpt: 'Ghi nhận quá trình cắt cỏ, bón phân hữu cơ và trồng dặm bổ sung mảng xanh cho doanh nghiệp sản xuất tại Đà Nẵng.',
                content: 'Với đội ngũ nhân công lành nghề cùng đầy đủ máy cắt cỏ, máy tỉa hàng rào và xe thu gom chuyên dụng, Công ty TNHH MTV Cây Xanh, Cảnh Quan Phương Linh vừa hoàn thành đợt bảo dưỡng định kỳ quý IV cho đối tác nhà máy tại Đà Nẵng. Toàn bộ khuôn viên xanh sạch, thảm cỏ đều màu và hệ thống tưới hoạt động ổn định.'
            }
        ];

        /* =================================================================
           7. FORMAT TIỀN TỆ & TÍNH % GIẢM GIÁ CHUẨN FLATSOME
           ================================================================= */
        function formatVND(amount) {
            return amount.toLocaleString('vi-VN') + '₫';
        }

        function calcDiscountPercent(orig, sale) {
            if (!orig || orig <= sale) return 0;
            return Math.round(((orig - sale) / orig) * 100);
        }

        /* =================================================================
           8. RENDER SẢN PHẨM CHUẨN FLATSOME (2 CỘT MOBILE, CHỮ NHỎ KHÔNG TRÀN)
           ================================================================= */
        let currentProductCategory = 'all';
        let currentSearchKeyword = '';

        function renderProducts() {
            const container = document.getElementById('productsGrid');
            const statusBanner = document.getElementById('searchStatusBanner');
            const statusText = document.getElementById('searchStatusText');

            let list = PRODUCTS.filter(p => {
                const matchCat = currentProductCategory === 'all' || p.category === currentProductCategory;
                const kw = currentSearchKeyword.trim().toLowerCase();
                const matchKw = !kw || p.name.toLowerCase().includes(kw) || p.categoryLabel.toLowerCase().includes(kw) || p.desc.toLowerCase().includes(kw);
                return matchCat && matchKw;
            });

            if (currentSearchKeyword.trim()) {
                statusBanner.classList.remove('hidden');
                statusText.textContent = `Tìm thấy ${list.length} sản phẩm cho từ khóa "${currentSearchKeyword}"`;
            } else {
                statusBanner.classList.add('hidden');
            }

            if (list.length === 0) {
                container.innerHTML = `
                    <div class="col-span-full text-center py-8 bg-white rounded-lg border border-gray-200">
                        <p class="text-sm text-gray-600 mb-2">Không tìm thấy sản phẩm phù hợp.</p>
                        <button type="button" onclick="clearSearch()" class="px-4 py-1.5 rounded bg-brand-700 text-white text-xs font-semibold">Xem toàn bộ sản phẩm</button>
                    </div>
                `;
                return;
            }

            container.innerHTML = list.map(p => {
                const pct = calcDiscountPercent(p.originalPrice, p.salePrice);
                return `
                    <article class="product-card bg-white border border-gray-200 rounded-lg overflow-hidden hover:shadow-md hover:border-brand-500 transition flex flex-col">
                        <!-- Khung ảnh sản phẩm + Badge % giảm giá góc trái bên trên chuẩn Flatsome -->
                        <div class="relative aspect-square overflow-hidden bg-gray-100 cursor-pointer" onclick="openProductDetail('${p.id}')">
                            ${pct > 0 ? `<span class="flatsome-sale-badge">-${pct}%</span>` : ''}
                            <img
                                src="${getDriveThumb(p.imgId, 600)}"
                                alt="${p.name}"
                                data-gdrive-id="${p.imgId}"
                                onerror="handleGDriveError(this, '${p.categoryLabel}')"
                                class="product-img w-full h-full object-cover"
                            >
                        </div>

                        <!-- Thông tin sản phẩm: Tên chữ nhỏ chuẩn Flatsome, không tràn hoặc thiếu chữ -->
                        <div class="p-2.5 flex flex-col flex-1 justify-between gap-2">
                            <div class="min-w-0">
                                <p class="text-[10px] uppercase tracking-wide text-gray-400 font-medium mb-0.5">${p.categoryLabel}</p>
                                <h3 onclick="openProductDetail('${p.id}')"
                                    class="text-[12px] md:text-[12.5px] font-medium text-gray-800 hover:text-brand-700 leading-snug cursor-pointer break-words whitespace-normal">
                                    ${p.name}
                                </h3>
                            </div>

                            <div class="space-y-2">
                                <!-- Giá và giá gốc gạch ngang chuẩn Flatsome -->
                                <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                    <span class="text-[13px] md:text-[13.5px] font-bold text-brand-700">${formatVND(p.salePrice)}</span>
                                    ${p.originalPrice > p.salePrice ? `<span class="text-[11px] text-gray-400 line-through">${formatVND(p.originalPrice)}</span>` : ''}
                                    <span class="text-[10px] text-gray-500">/${p.unit}</span>
                                </div>

                                <button type="button" onclick="addToCart('${p.id}')"
                                    class="w-full py-1.5 px-2 rounded bg-brand-50 hover:bg-brand-700 text-brand-800 hover:text-white border border-brand-200 hover:border-brand-700 text-[11.5px] font-semibold transition flex items-center justify-center gap-1">
                                    <i class="fa-solid fa-cart-plus text-[11px]"></i> Thêm vào giỏ
                                </button>
                            </div>
                        </div>
                    </article>
                `;
            }).join('');
        }

        function filterProducts(cat) {
            currentProductCategory = cat;
            document.querySelectorAll('.prod-filter-btn').forEach(btn => {
                const isActive = btn.getAttribute('data-cat') === cat;
                btn.className = isActive
                    ? 'prod-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-brand-700 text-white transition'
                    : 'prod-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand-600 transition';
            });
            renderProducts();
        }

        /* =================================================================
           9. RENDER DỊCH VỤ, DỰ ÁN, THƯ VIỆN ẢNH THỰC TẾ & TIN TỨC
           ================================================================= */
        function renderServices(group = 'all') {
            const container = document.getElementById('servicesGrid');
            const list = group === 'all' ? SERVICES : SERVICES.filter(s => s.group === group);

            container.innerHTML = list.map(s => `
                <div class="bg-white border border-gray-200 rounded-lg overflow-hidden hover:shadow-md hover:border-brand-500 transition flex flex-col">
                    <div class="aspect-[4/3] overflow-hidden bg-gray-100">
                        <img
                            src="${getDriveThumb(s.imgId, 700)}"
                            alt="${s.title}"
                            data-gdrive-id="${s.imgId}"
                            onerror="handleGDriveError(this, 'Dịch vụ Phương Linh')"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                        >
                    </div>
                    <div class="p-3 flex flex-col flex-1 justify-between gap-2">
                        <div>
                            <p class="text-[10.5px] font-semibold text-brand-700 uppercase mb-1">${s.groupName}</p>
                            <h3 class="text-[12.5px] font-bold text-gray-800 leading-snug mb-1.5">${s.title}</h3>
                            <p class="text-[11.5px] text-gray-600 leading-relaxed">${s.desc}</p>
                        </div>
                        <a href="#bao-gia" onclick="prefillQuoteService('${s.title}')"
                            class="inline-flex items-center justify-center gap-1 w-full py-1.5 rounded bg-brand-50 hover:bg-brand-700 text-brand-800 hover:text-white text-[11.5px] font-semibold transition">
                            Nhận báo giá <i class="fa-solid fa-arrow-right text-[10px]"></i>
                        </a>
                    </div>
                </div>
            `).join('');
        }

        function filterServices(group) {
            document.querySelectorAll('.srv-filter-btn').forEach(btn => {
                const isActive = btn.getAttribute('data-srv') === group;
                btn.className = isActive
                    ? 'srv-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-brand-700 text-white transition'
                    : 'srv-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand-600 transition';
            });
            renderServices(group);
        }

        function renderProjects(cat = 'all') {
            const container = document.getElementById('projectsGrid');
            const list = cat === 'all' ? PROJECTS : PROJECTS.filter(p => p.cat === cat);

            container.innerHTML = list.map(p => `
                <div class="bg-white border border-gray-200 rounded-lg overflow-hidden hover:shadow-md transition flex flex-col">
                    <div class="aspect-[4/3] overflow-hidden bg-gray-100 cursor-pointer" onclick="openLightbox('${p.imgId}', '${p.title} - ${p.location}')">
                        <img
                            src="${getDriveThumb(p.imgId, 800)}"
                            alt="${p.title}"
                            data-gdrive-id="${p.imgId}"
                            onerror="handleGDriveError(this, '${p.title}')"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                        >
                    </div>
                    <div class="p-3.5 space-y-1.5">
                        <h3 class="text-[13px] font-bold text-brand-800 leading-snug">${p.title}</h3>
                        <p class="text-[11px] text-gray-500"><i class="fa-solid fa-location-dot text-brand-600 mr-1"></i>${p.location}</p>
                        <p class="text-[12px] text-gray-600 leading-relaxed">${p.desc}</p>
                    </div>
                </div>
            `).join('');
        }

        function filterProjects(cat) {
            document.querySelectorAll('.prj-filter-btn').forEach(btn => {
                const isActive = btn.getAttribute('data-prj') === cat;
                btn.className = isActive
                    ? 'prj-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-brand-700 text-white transition'
                    : 'prj-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-gray-100 text-gray-700 hover:bg-brand-50 transition';
            });
            renderProjects(cat);
        }

        function renderRealGallery() {
            const container = document.getElementById('realGalleryGrid');
            container.innerHTML = REAL_PHOTOS.map((photo, idx) => `
                <div onclick="openLightbox('${photo.id}', '${photo.caption}')"
                    class="group relative aspect-square rounded-lg overflow-hidden border border-gray-200 bg-gray-100 cursor-pointer">
                    <img
                        src="${getDriveThumb(photo.id, 500)}"
                        alt="${photo.caption}"
                        data-gdrive-id="${photo.id}"
                        onerror="handleGDriveError(this, 'Ảnh thực tế ${idx + 1}')"
                        class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                    >
                    <div class="absolute inset-0 bg-black/0 group-hover:bg-black/25 transition flex items-center justify-center">
                        <i class="fa-solid fa-magnifying-glass-plus text-white opacity-0 group-hover:opacity-100 transition text-lg"></i>
                    </div>
                </div>
            `).join('');
        }

        function renderNews(cat = 'all') {
            const container = document.getElementById('newsGrid');
            const list = cat === 'all' ? NEWS_ARTICLES : NEWS_ARTICLES.filter(n => n.cat === cat);

            container.innerHTML = list.map(n => `
                <article class="bg-white border border-gray-200 rounded-lg overflow-hidden hover:shadow-md transition flex flex-col">
                    <div class="aspect-[16/10] overflow-hidden bg-gray-100 cursor-pointer" onclick="openArticleModal('${n.id}')">
                        <img
                            src="${getDriveThumb(n.imgId, 700)}"
                            alt="${n.title}"
                            data-gdrive-id="${n.imgId}"
                            onerror="handleGDriveError(this, 'Tin tức Phương Linh')"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                        >
                    </div>
                    <div class="p-3.5 flex flex-col flex-1 justify-between gap-2">
                        <div>
                            <div class="flex items-center justify-between text-[10.5px] text-gray-500 mb-1">
                                <span class="font-semibold text-brand-700">${n.catLabel}</span>
                                <span><i class="fa-regular fa-calendar mr-1"></i>${n.date}</span>
                            </div>
                            <h3 onclick="openArticleModal('${n.id}')"
                                class="text-[13px] font-bold text-gray-800 hover:text-brand-700 leading-snug cursor-pointer mb-1.5">
                                ${n.title}
                            </h3>
                            <p class="text-[12px] text-gray-600 leading-relaxed">${n.excerpt}</p>
                        </div>
                        <button type="button" onclick="openArticleModal('${n.id}')"
                            class="text-left text-[11.5px] font-semibold text-brand-700 hover:underline pt-1">
                            Đọc chi tiết <i class="fa-solid fa-angle-right ml-0.5"></i>
                        </button>
                    </div>
                </article>
            `).join('');
        }

        function filterNews(cat) {
            document.querySelectorAll('.news-filter-btn').forEach(btn => {
                const isActive = btn.getAttribute('data-news') === cat;
                btn.className = isActive
                    ? 'news-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-brand-700 text-white transition'
                    : 'news-filter-btn whitespace-nowrap px-2.5 py-1 rounded text-[11.5px] font-semibold bg-white border border-gray-200 text-gray-700 transition';
            });
            renderNews(cat);
        }

        /* =================================================================
           10. CHUYỂN TAB GIỚI THIỆU & TẢI HỒ SƠ NĂNG LỰC (PROFILE PDF)
           ================================================================= */
        function switchAboutTab(tabId) {
            document.querySelectorAll('.about-panel').forEach(p => p.classList.add('hidden'));
            const target = document.getElementById('about-' + tabId);
            if (target) target.classList.remove('hidden');

            document.querySelectorAll('.about-tab-btn').forEach(btn => {
                const isActive = btn.getAttribute('data-about') === tabId;
                btn.className = isActive
                    ? 'about-tab-btn whitespace-nowrap px-3 py-1.5 rounded text-[12px] font-semibold bg-brand-700 text-white transition'
                    : 'about-tab-btn whitespace-nowrap px-3 py-1.5 rounded text-[12px] font-semibold bg-gray-100 text-gray-700 hover:bg-brand-50 transition';
            });
        }

        // Tạo file PDF chuẩn tải về trực tiếp cho khách hàng / chủ đầu tư
        function downloadProfilePDF() {
            const pdfLines = [
                'CONG TY TNHH MTV CAY XANH, CANH QUAN PHUONG LINH',
                'HO SO NANG LUC DOANH NGHIEP (COMPANY PROFILE 2026)',
                '------------------------------------------------------------',
                'Ma so thue: 0402330576',
                'Nguoi dai dien phap luat: Ong Vo Duy Linh (Giam doc)',
                'Dia chi: 38 Co Man Cuc 3, Phuong Hoa Xuan, TP Da Nang',
                'Hotline / Zalo: 0965.808.567',
                'Email: cayxanhcanhquanphuonglinh@gmail.com',
                'Website: cayxanhcanhquanphuonglinh.com.vn',
                'Fanpage: https://www.facebook.com/chamsoccayxanhcanhquan',
                '------------------------------------------------------------',
                'LINH VUC HOAT DONG CHINH (Ma nganh chinh: 8130):',
                '1. Thiet ke canh quan san vuon, biet thu, resort, KCN, do thi.',
                '2. Thi cong trong cay xanh cong trinh, tham co, ho ca Koi.',
                '3. Cung cap cay bong mat, cay bui, cay noi that, tham co.',
                '4. Cham soc, cat tia bao duong dinh ky & xu ly cay cao do thi.',
                '------------------------------------------------------------',
                'CAM KET CHAT LUONG:',
                '- Nguon cay duong bau san tu vuon uom, ty le song cao.',
                '- Doi ngu ky su nong lam nghiep & may moc thi cong chuyen dung.',
                '- Day du hoa don VAT, ho so phap ly & bao hanh minh bach.'
            ];

            // Tạo cấu trúc file PDF 1.4 chuẩn nhị phân hợp lệ không cần thư viện ngoài
            let streamContent = 'BT\n/F1 11 Tf\n50 780 Td\n16 TL\n';
            pdfLines.forEach((line, i) => {
                const escaped = line.replace(/\\/g, '\\\\').replace(/\(/g, '\\(').replace(/\)/g, '\\)');
                streamContent += (i === 0 ? `(${escaped}) Tj\n` : `T* (${escaped}) Tj\n`);
            });
            streamContent += 'ET';

            const objects = [
                '1 0 obj\n<< /Type /Catalog /Pages 2 0 R >>\nendobj\n',
                '2 0 obj\n<< /Type /Pages /Kids [3 0 R] /Count 1 >>\nendobj\n',
                '3 0 obj\n<< /Type /Page /Parent 2 0 R /MediaBox [0 0 595 842] /Contents 4 0 R /Resources << /Font << /F1 5 0 R >> >> >>\nendobj\n',
                `4 0 obj\n<< /Length ${streamContent.length} >>\nstream\n${streamContent}\nendstream\nendobj\n`,
                '5 0 obj\n<< /Type /Font /Subtype /Type1 /BaseFont /Helvetica >>\nendobj\n'
            ];

            let pdf = '%PDF-1.4\n';
            const offsets = [];
            objects.forEach(obj => {
                offsets.push(pdf.length);
                pdf += obj;
            });
            const xrefPos = pdf.length;
            pdf += `xref\n0 ${objects.length + 1}\n0000000000 65535 f \n`;
            offsets.forEach(off => {
                pdf += String(off).padStart(10, '0') + ' 00000 n \n';
            });
            pdf += `trailer\n<< /Size ${objects.length + 1} /Root 1 0 R >>\nstartxref\n${xrefPos}\n%%EOF`;

            const blob = new Blob([pdf], { type: 'application/pdf' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'Ho-So-Nang-Luc-Cay-Xanh-Canh-Quan-Phuong-Linh.pdf';
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            setTimeout(() => URL.revokeObjectURL(url), 1000);

            showToast('Đang tải xuống file PDF Hồ sơ năng lực Phương Linh...');
        }

        function openProfilePreview() {
            const html = `
                <div class="space-y-4">
                    <div class="flex items-center gap-3 border-b border-gray-200 pb-3">
                        <img src="${getDriveThumb('19Q5a8jIz-AMSxSa-FY9X4ZmxcjgGh2rE', 300)}" class="h-12 w-auto object-contain" alt="Logo Phương Linh">
                        <div>
                            <h3 class="text-sm md:text-base font-extrabold text-brand-800 uppercase">HỒ SƠ NĂNG LỰC CÔNG TY TNHH MTV CÂY XANH, CẢNH QUAN PHƯƠNG LINH</h3>
                            <p class="text-xs text-gray-500">MST: 0402330576 • 38 Cổ Mân Cúc 3, Phường Hòa Xuân, TP Đà Nẵng</p>
                        </div>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs text-gray-700 bg-brand-50 p-3.5 rounded-lg border border-brand-100">
                        <div><strong>Đại diện pháp luật:</strong> Ông Võ Duy Linh (Giám đốc)</div>
                        <div><strong>Hotline / Zalo:</strong> 0965.808.567</div>
                        <div><strong>Website:</strong> cayxanhcanhquanphuonglinh.com.vn</div>
                        <div><strong>Email:</strong> cayxanhcanhquanphuonglinh@gmail.com</div>
                    </div>
                    <div class="text-xs text-gray-700 space-y-2 leading-relaxed">
                        <h4 class="font-bold text-brand-800 uppercase">Năng lực cốt lõi:</h4>
                        <p>1. <strong>Thiết kế cảnh quan:</strong> Sân vườn biệt thự, resort, khách sạn, quán cafe, khu công nghiệp, nhà máy, công viên, đô thị.</p>
                        <p>2. <strong>Thi công cây xanh & cảnh quan:</strong> Cây xanh công trình, thảm cỏ, mảng xanh văn phòng, vườn tường đứng, hồ cá Koi, hòn non bộ.</p>
                        <p>3. <strong>Cung cấp cây xanh & vật tư:</strong> Cây bóng mát, cây ăn trái, cây bụi viền, cây nội thất và các loại thảm cỏ công trình.</p>
                        <p>4. <strong>Chăm sóc & bảo dưỡng định kỳ:</strong> Cắt tỉa cỏ cây, bón phân, phòng trừ sâu bệnh, cắt tỉa cây cao đô thị và xử lý cây ngã đổ.</p>
                    </div>
                    <div class="flex flex-wrap gap-2 pt-2">
                        <button type="button" onclick="downloadProfilePDF()" class="px-4 py-2 rounded-lg bg-brand-700 hover:bg-brand-800 text-white text-xs font-bold">
                            <i class="fa-solid fa-download mr-1"></i> Tải file PDF về máy
                        </button>
                        <button type="button" onclick="window.print()" class="px-4 py-2 rounded-lg border border-gray-300 text-gray-700 hover:bg-gray-100 text-xs font-semibold">
                            <i class="fa-solid fa-print mr-1"></i> In Hồ sơ
                        </button>
                    </div>
                </div>
            `;
            openUniversalModal(html);
        }

        /* =================================================================
           11. BANNER TỰ TRƯỢT 3 GIÂY (CÓ VUỐT CẢM ỨNG TRÊN ĐIỆN THOẠI)
           ================================================================= */
        let currentSlide = 0;
        const totalSlides = 2;
        let bannerInterval = null;

        function updateBannerPosition() {
            const track = document.getElementById('heroSlidesTrack');
            track.style.transform = `translateX(-${currentSlide * 100}%)`;

            document.querySelectorAll('.banner-dot').forEach((dot, idx) => {
                dot.className = idx === currentSlide
                    ? 'banner-dot w-5 h-2.5 rounded-full bg-white transition-all'
                    : 'banner-dot w-2.5 h-2.5 rounded-full bg-white/50 transition-all';
            });
        }

        function goToSlide(idx) {
            currentSlide = (idx + totalSlides) % totalSlides;
            updateBannerPosition();
            resetBannerTimer();
        }

        function resetBannerTimer() {
            if (bannerInterval) clearInterval(bannerInterval);
            bannerInterval = setInterval(() => {
                currentSlide = (currentSlide + 1) % totalSlides;
                updateBannerPosition();
            }, 3000); // Tự trượt đúng 3 giây
        }

        /* =================================================================
           12. GIỎ HÀNG TƯƠNG TÁC & MODAL CHI TIẾT
           ================================================================= */
        let cart = [];

        function addToCart(productId) {
            const prod = PRODUCTS.find(p => p.id === productId);
            if (!prod) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...prod, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${prod.name}" vào giỏ hàng`);
        }

        function updateCartQty(productId, delta) {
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
            const totalPrice = cart.reduce((sum, i) => sum + i.salePrice * i.qty, 0);

            document.getElementById('cartCountBadge').textContent = totalQty;
            document.getElementById('cartTotalPrice').textContent = formatVND(totalPrice);

            const container = document.getElementById('cartItemsContainer');
            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 text-gray-500 text-xs space-y-2">
                        <i class="fa-solid fa-basket-shopping text-3xl text-gray-300"></i>
                        <p>Giỏ hàng của bạn đang trống.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-2.5 border-b border-gray-100 pb-3">
                    <img src="${getDriveThumb(item.imgId, 200)}" alt="${item.name}"
                        data-gdrive-id="${item.imgId}" onerror="handleGDriveError(this, 'SP')"
                        class="w-14 h-14 rounded object-cover border border-gray-200 shrink-0">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-semibold text-gray-800 leading-snug break-words">${item.name}</p>
                        <p class="text-xs font-bold text-brand-700 mt-0.5">${formatVND(item.salePrice)} / ${item.unit}</p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
                            <span class="text-xs font-semibold min-w-[20px] text-center">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function checkoutFromCart() {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi đơn.');
                return;
            }
            const summary = cart.map(i => `- ${i.name} (SL: ${i.qty} ${i.unit})`).join('\n');
            document.getElementById('qService').value = 'Cung cấp cây xanh & Vật tư';
            document.getElementById('qNote').value = `Yêu cầu đặt mua / báo giá sản phẩm:\n${summary}`;
            closeCartDrawer();
            document.getElementById('bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã điền danh sách sản phẩm vào biểu mẫu báo giá bên dưới!');
        }

        function openProductDetail(productId) {
            const p = PRODUCTS.find(x => x.id === productId);
            if (!p) return;
            const pct = calcDiscountPercent(p.originalPrice, p.salePrice);
            openUniversalModal(`
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
                    <div class="relative rounded-lg overflow-hidden border border-gray-200 bg-gray-50">
                        ${pct > 0 ? `<span class="flatsome-sale-badge">-${pct}%</span>` : ''}
                        <img src="${getDriveThumb(p.imgId, 900)}" alt="${p.name}"
                            data-gdrive-id="${p.imgId}" onerror="handleGDriveError(this, '${p.categoryLabel}')"
                            class="w-full h-auto object-cover">
                    </div>
                    <div class="space-y-3">
                        <p class="text-[11px] uppercase font-semibold text-brand-700">${p.categoryLabel}</p>
                        <h3 class="text-base font-bold text-gray-800 leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <span class="text-lg font-extrabold text-brand-700">${formatVND(p.salePrice)}</span>
                            ${p.originalPrice > p.salePrice ? `<span class="text-xs text-gray-400 line-through">${formatVND(p.originalPrice)}</span>` : ''}
                            <span class="text-xs text-gray-500">/${p.unit}</span>
                        </div>
                        <p class="text-xs text-gray-600 leading-relaxed">${p.desc}</p>
                        <div class="text-xs bg-brand-50 p-2.5 rounded-lg border border-brand-100 text-gray-700 space-y-1">
                            <p>• Giao hàng & hỗ trợ trồng tận nơi tại Đà Nẵng và khu vực lân cận.</p>
                            <p>• Chiết khấu cao cho công trình, dự án đặt số lượng lớn.</p>
                        </div>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <button type="button" onclick="addToCart('${p.id}'); closeUniversalModal();"
                                class="flex-1 py-2.5 px-4 rounded-lg bg-brand-700 hover:bg-brand-800 text-white text-xs font-bold transition">
                                <i class="fa-solid fa-cart-plus mr-1"></i> Thêm vào giỏ hàng
                            </button>
                            <a href="https://zalo.me/0965808567" target="_blank" rel="noopener"
                                class="py-2.5 px-4 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold transition">
                                Hỏi Zalo
                            </a>
                        </div>
                    </div>
                </div>
            `);
        }

        function openArticleModal(articleId) {
            const n = NEWS_ARTICLES.find(x => x.id === articleId);
            if (!n) return;
            openUniversalModal(`
                <div class="space-y-3">
                    <div class="flex items-center gap-2 text-xs text-gray-500">
                        <span class="font-semibold text-brand-700">${n.catLabel}</span>
                        <span>•</span>
                        <span>${n.date}</span>
                    </div>
                    <h3 class="text-base md:text-lg font-bold text-brand-900 leading-snug">${n.title}</h3>
                    <img src="${getDriveThumb(n.imgId, 1000)}" alt="${n.title}"
                        data-gdrive-id="${n.imgId}" onerror="handleGDriveError(this, 'Tin tức')"
                        class="w-full max-h-80 object-cover rounded-lg border border-gray-200">
                    <p class="text-[13.5px] text-gray-700 leading-relaxed">${n.content}</p>
                    <div class="pt-2 border-t border-gray-100 flex items-center justify-between flex-wrap gap-2">
                        <span class="text-xs text-gray-500">Cần tư vấn trực tiếp? Gọi <strong>0965.808.567</strong></span>
                        <a href="#bao-gia" onclick="closeUniversalModal()" class="px-4 py-2 rounded-lg bg-brand-700 text-white text-xs font-bold">Nhận báo giá ngay</a>
                    </div>
                </div>
            `);
        }

        function openLightbox(imgId, caption) {
            openUniversalModal(`
                <div class="space-y-2.5 text-center">
                    <img src="${getDriveThumb(imgId, 1400)}" alt="${caption}"
                        data-gdrive-id="${imgId}" onerror="handleGDriveError(this, 'Phương Linh')"
                        class="w-full max-h-[72vh] object-contain mx-auto rounded-lg">
                    <p class="text-xs font-semibold text-gray-700">${caption}</p>
                </div>
            `);
        }

        function openUniversalModal(html) {
            const modal = document.getElementById('universalModal');
            document.getElementById('universalModalBody').innerHTML = html;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeUniversalModal() {
            const modal = document.getElementById('universalModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* =================================================================
           13. TÌM KIẾM, FORM BÁO GIÁ, MENU MOBILE & TOAST
           ================================================================= */
        function handleSearchSubmit(e, inputId) {
            e.preventDefault();
            const val = document.getElementById(inputId).value || '';
            currentSearchKeyword = val;
            currentProductCategory = 'all';
            filterProducts('all');
            document.getElementById('san-pham').scrollIntoView({ behavior: 'smooth' });
        }

        function clearSearch() {
            currentSearchKeyword = '';
            document.getElementById('desktopSearchInput').value = '';
            document.getElementById('mobileSearchInput').value = '';
            renderProducts();
        }

        function prefillQuoteService(title) {
            document.getElementById('qNote').value = `Tôi cần tư vấn và báo giá dịch vụ: ${title}`;
        }

        function showToast(message) {
            const box = document.getElementById('toastBox');
            box.textContent = message;
            box.classList.remove('hidden');
            clearTimeout(window.__toastTimer);
            window.__toastTimer = setTimeout(() => {
                box.classList.add('hidden');
            }, 3200);
        }

        function openMobileMenu() {
            document.getElementById('mobileDrawerBackdrop').classList.remove('hidden');
            document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
        }
        function closeMobileMenu() {
            document.getElementById('mobileDrawerBackdrop').classList.add('hidden');
            document.getElementById('mobileDrawer').classList.add('-translate-x-full');
        }
        function toggleMobileSubmenu(btn) {
            const container = btn.closest('.mobile-menu-group');
            const submenu = container ? container.querySelector('.mobile-submenu') : null;
            const icon = btn.querySelector('i');
            if (!submenu) return;
            const isHidden = submenu.classList.contains('hidden');
            submenu.classList.toggle('hidden', !isHidden);
            if (icon) icon.classList.toggle('rotate-180', isHidden);
        }

        function openCartDrawer() {
            document.getElementById('cartBackdrop').classList.remove('hidden');
            document.getElementById('cartDrawer').classList.remove('translate-x-full');
        }
        function closeCartDrawer() {
            document.getElementById('cartBackdrop').classList.add('hidden');
            document.getElementById('cartDrawer').classList.add('translate-x-full');
        }

        /* =================================================================
           14. KHỞI TẠO SỰ KIỆN KHI TẢI TRANG
           ================================================================= */
        document.addEventListener('DOMContentLoaded', () => {
            renderProducts();
            renderServices('all');
            renderProjects('all');
            renderRealGallery();
            renderNews('all');
            updateCartUI();

            // Khởi chạy Banner tự trượt 3 giây
            updateBannerPosition();
            resetBannerTimer();

            document.getElementById('prevBannerBtn').addEventListener('click', () => goToSlide(currentSlide - 1));
            document.getElementById('nextBannerBtn').addEventListener('click', () => goToSlide(currentSlide + 1));

            // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
            const heroSlider = document.getElementById('heroSlider');
            let touchStartX = 0;
            heroSlider.addEventListener('touchstart', e => {
                touchStartX = e.changedTouches[0].screenX;
            }, { passive: true });
            heroSlider.addEventListener('touchend', e => {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (Math.abs(diff) > 40) {
                    goToSlide(diff > 0 ? currentSlide - 1 : currentSlide + 1);
                }
            }, { passive: true });

            // Mobile menu & search & cart events
            document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
            document.getElementById('closeMobileMenuBtn').addEventListener('click', closeMobileMenu);
            document.getElementById('mobileDrawerBackdrop').addEventListener('click', closeMobileMenu);

            document.getElementById('mobileSearchToggle').addEventListener('click', () => {
                document.getElementById('mobileSearchBar').classList.toggle('hidden');
                document.getElementById('mobileSearchInput').focus();
            });

            document.getElementById('openCartBtn').addEventListener('click', openCartDrawer);
            document.getElementById('closeCartBtn').addEventListener('click', closeCartDrawer);
            document.getElementById('cartBackdrop').addEventListener('click', closeCartDrawer);

            document.getElementById('desktopSearchForm').addEventListener('submit', e => handleSearchSubmit(e, 'desktopSearchInput'));
            document.getElementById('mobileSearchForm').addEventListener('submit', e => handleSearchSubmit(e, 'mobileSearchInput'));

            document.getElementById('universalModal').addEventListener('click', e => {
                if (e.target.id === 'universalModal') closeUniversalModal();
            });

            // Xử lý Form yêu cầu & báo giá
            document.getElementById('quoteForm').addEventListener('submit', e => {
                e.preventDefault();
                const name = document.getElementById('qName').value.trim();
                const phone = document.getElementById('qPhone').value.trim();
                if (!name || !phone) return;
                showToast(`Cảm ơn ${name}! Phương Linh đã nhận yêu cầu và sẽ gọi lại số ${phone} sớm nhất.`);
                e.target.reset();
            });
        });
    </script>
</body>
</html>
