```html
<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>আমার বাজার | Amar Bazar - প্রিমিয়াম ই-কমার্স</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Hind Siliguri & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@300;400;500;600;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        :root {
            --primary-color: #ea580c;
            --primary-light: #fff7ed;
            --hero-bg-start: #0f172a;
            --hero-bg-end: #7c2d12;
            --offer-bg: #1e1b4b;
        }
        body {
            font-family: 'Hind Siliguri', 'Inter', sans-serif;
        }
        .bg-theme-primary { background-color: var(--primary-color); }
        .text-theme-primary { color: var(--primary-color); }
        .border-theme-primary { border-color: var(--primary-color); }
        .bg-theme-light { background-color: var(--primary-light); }
        .hero-dynamic-bg {
            background: linear-gradient(135deg, var(--hero-bg-start) 0%, var(--hero-bg-end) 100%);
        }
        .offer-dynamic-bg {
            background-color: var(--offer-bg);
        }
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #f1f5f9; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 10px; }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased flex flex-col min-h-screen">

    <!-- ==================== ম্যানেজার কন্ট্রোল টপ বার (শুধুমাত্র অ্যাডমিন লগইন করলে দেখা যাবে) ==================== -->
    <div id="adminControlBar" class="hidden bg-slate-950 text-white border-b border-amber-500/40 px-4 py-2.5 sticky top-0 z-50 shadow-lg">
        <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2.5">
                <span class="flex h-2.5 w-2.5 relative">
                    <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                    <span class="relative inline-flex rounded-full h-2.5 w-2.5 bg-emerald-500"></span>
                </span>
                <span class="text-xs sm:text-sm font-bold text-amber-400">
                    <i class="fa-solid fa-shield-halved mr-1"></i> <span data-i18n="managerActive">ম্যানেজার মোড সক্রিয়</span>
                </span>
                <span class="hidden md:inline text-xs text-slate-400" data-i18n="managerHiddenNote">| সাধারণ গ্রাহকরা এই বারটি দেখতে পাবেন না</span>
            </div>
            <div class="flex items-center gap-2">
                <button onclick="openAdminDashboard('orders')" class="bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold text-xs px-3.5 py-1.5 rounded-lg transition flex items-center gap-1.5 shadow-sm">
                    <i class="fa-solid fa-sliders"></i> <span data-i18n="openDashboardBtn">ম্যানেজমেন্ট ড্যাশবোর্ড</span>
                </button>
                <button onclick="adminLogout()" class="bg-red-600/20 hover:bg-red-600 text-red-300 hover:text-white border border-red-500/30 text-xs font-semibold px-3 py-1.5 rounded-lg transition flex items-center gap-1">
                    <i class="fa-solid fa-right-from-bracket"></i> <span data-i18n="logoutBtn">লগআউট</span>
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== টপ অ্যানাউন্সমেন্ট ও ভাষা পরিবর্তন বার ==================== -->
    <div class="bg-slate-900 text-slate-100 text-xs sm:text-sm py-2 px-4 border-b border-slate-800">
        <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
            <p id="topAnnouncementDisplay" class="font-medium text-center sm:text-left flex-1">
                <i class="fa-solid fa-truck-fast text-amber-400 mr-1.5"></i> সারা বাংলাদেশে দ্রুত হোম ডেলিভারি! ১,৫০০ টাকার উপরে অর্ডারে ফ্রি ডেলিভারি।
            </p>
            
            <!-- বাংলা / English ভাষা টগল সুইচ -->
            <div class="flex items-center gap-1 bg-slate-800 p-1 rounded-xl border border-slate-700 shrink-0 mx-auto sm:mx-0">
                <button onclick="setLanguage('bn')" id="langBtn-bn" class="px-2.5 py-1 rounded-lg text-xs font-bold transition bg-theme-primary text-white">
                    বাংলা
                </button>
                <button onclick="setLanguage('en')" id="langBtn-en" class="px-2.5 py-1 rounded-lg text-xs font-bold transition text-slate-300 hover:text-white">
                    English
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== মেইন হেডার ==================== -->
    <header class="bg-white/95 backdrop-blur-md shadow-xs sticky top-0 z-40 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 sm:h-20 gap-3">
                
                <!-- ব্র্যান্ড লোগো ও নাম -->
                <a href="#" onclick="filterCategory('all'); return false;" class="flex items-center gap-2.5 shrink-0 group">
                    <div class="w-10 h-10 sm:w-11 sm:h-11 bg-theme-primary rounded-2xl flex items-center justify-center text-white text-xl shadow-md group-hover:scale-105 transition">
                        <i class="fa-solid fa-bag-shopping"></i>
                    </div>
                    <div>
                        <span id="brandNameDisplay" class="text-xl sm:text-2xl font-bold text-slate-900 tracking-tight block leading-none">আমার বাজার</span>
                        <span id="brandTaglineDisplay" class="block text-[11px] text-slate-500 mt-0.5">আপনার বিশ্বস্ত অনলাইন শপিং</span>
                    </div>
                </a>

                <!-- ডেস্কটপ সার্চ বার -->
                <div class="hidden md:flex flex-1 max-w-xl mx-4">
                    <div class="relative w-full">
                        <input type="text" id="desktopSearch" onkeyup="handleSearch(this.value)" 
                            placeholder="পণ্য খুঁজুন (যেমন: স্মার্ট ওয়াচ, জামদানি শাড়ি, পাঞ্জাবি, খেলনা)..." 
                            class="w-full bg-slate-100/80 border border-slate-200 rounded-full py-2.5 pl-5 pr-12 text-sm focus:outline-none focus:bg-white focus:border-theme-primary transition">
                        <button class="absolute right-1.5 top-1/2 -translate-y-1/2 bg-theme-primary text-white w-8 h-8 rounded-full flex items-center justify-center hover:opacity-90 transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </div>
                </div>

                <!-- ডানপাশের অ্যাকশন বাটনসমূহ -->
                <div class="flex items-center gap-2 sm:gap-3">
                    <!-- উইশলিস্ট -->
                    <button onclick="toggleWishlistFilter()" id="wishlistHeaderBtn" class="relative flex items-center justify-center w-10 h-10 rounded-xl bg-slate-100 hover:bg-pink-50 text-slate-600 hover:text-pink-600 transition">
                        <i class="fa-regular fa-heart text-lg" id="wishlistHeaderIcon"></i>
                        <span id="wishlistBadge" class="hidden absolute -top-1 -right-1 bg-pink-600 text-white text-[10px] font-bold w-4 h-4 rounded-full flex items-center justify-center">০</span>
                    </button>

                    <!-- শপিং কার্ট -->
                    <button onclick="toggleCart()" class="relative flex items-center gap-2 bg-theme-light hover:opacity-90 text-theme-primary border border-theme-primary/20 px-3.5 py-2.5 rounded-xl font-semibold transition">
                        <i class="fa-solid fa-cart-shopping text-lg"></i>
                        <span class="hidden sm:inline text-sm" data-i18n="cartText">কার্ট</span>
                        <span id="cartBadge" class="bg-theme-primary text-white text-xs font-bold px-2 py-0.5 rounded-full">০</span>
                    </button>

                    <!-- অ্যাডমিন লগইন বাটন -->
                    <button onclick="handleAdminButtonClick()" id="headerAdminBtn" title="Manager Login" class="w-10 h-10 rounded-xl bg-slate-100 hover:bg-slate-900 text-slate-500 hover:text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-user-shield text-sm"></i>
                    </button>
                </div>
            </div>

            <!-- মোবাইল সার্চ বার -->
            <div class="md:hidden pb-3">
                <div class="relative w-full">
                    <input type="text" id="mobileSearch" onkeyup="handleSearch(this.value)" 
                        placeholder="আপনার পছন্দের পণ্য খুঁজুন..." 
                        class="w-full bg-slate-100 border border-slate-200 rounded-xl py-2 pl-4 pr-10 text-sm focus:outline-none focus:bg-white focus:border-theme-primary">
                    <i class="fa-solid fa-magnifying-glass text-slate-400 absolute right-3.5 top-1/2 -translate-y-1/2 text-sm"></i>
                </div>
            </div>
        </div>

        <!-- ৫টি ক্যাটাগরি নেভিগেশন -->
        <nav class="border-t border-slate-100 bg-white overflow-x-auto">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <ul class="flex items-center space-x-2 sm:space-x-3 py-2.5 text-sm font-medium whitespace-nowrap" id="categoryTabs">
                    <li>
                        <button onclick="filterCategory('all')" data-cat="all" class="cat-btn bg-theme-primary text-white px-4 py-2 rounded-xl transition flex items-center gap-2 shadow-xs">
                            <i class="fa-solid fa-border-all"></i> <span data-i18n="catAll">সকল পণ্য</span>
                        </button>
                    </li>
                    <li>
                        <button onclick="filterCategory('electronics')" data-cat="electronics" class="cat-btn text-slate-600 hover:bg-slate-100 px-4 py-2 rounded-xl transition flex items-center gap-2">
                            <i class="fa-solid fa-laptop-code text-blue-500"></i> <span data-i18n="catElectronics">ইলেকট্রনিক্স</span>
                        </button>
                    </li>
                    <li>
                        <button onclick="filterCategory('mens')" data-cat="mens" class="cat-btn text-slate-600 hover:bg-slate-100 px-4 py-2 rounded-xl transition flex items-center gap-2">
                            <i class="fa-solid fa-shirt text-indigo-500"></i> <span data-i18n="catMens">পুরুষদের ফ্যাশন</span>
                        </button>
                    </li>
                    <li>
                        <button onclick="filterCategory('womens')" data-cat="womens" class="cat-btn text-slate-600 hover:bg-slate-100 px-4 py-2 rounded-xl transition flex items-center gap-2">
                            <i class="fa-solid fa-gem text-pink-500"></i> <span data-i18n="catWomens">নারীদের ফ্যাশন</span>
                        </button>
                    </li>
                    <li>
                        <button onclick="filterCategory('home')" data-cat="home" class="cat-btn text-slate-600 hover:bg-slate-100 px-4 py-2 rounded-xl transition flex items-center gap-2">
                            <i class="fa-solid fa-couch text-emerald-500"></i> <span data-i18n="catHome">হোম ও লাইফস্টাইল</span>
                        </button>
                    </li>
                    <li>
                        <button onclick="filterCategory('kids')" data-cat="kids" class="cat-btn text-slate-600 hover:bg-slate-100 px-4 py-2 rounded-xl transition flex items-center gap-2">
                            <i class="fa-solid fa-shapes text-amber-500"></i> <span data-i18n="catKids">কিডস জোন</span>
                        </button>
                    </li>
                </ul>
            </div>
        </nav>
    </header>

    <!-- ==================== মেইন কন্টেন্ট ==================== -->
    <main class="flex-grow">
        
        <!-- হিরো ব্যানার -->
        <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-6 pb-4">
            <div class="hero-dynamic-bg rounded-3xl p-6 sm:p-10 lg:p-12 text-white relative overflow-hidden shadow-xl">
                <div class="absolute -right-20 -top-20 w-80 h-80 bg-white/10 rounded-full blur-3xl pointer-events-none"></div>
                <div class="relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    <div class="lg:col-span-7 space-y-4 sm:space-y-5">
                        <span id="heroBadgeDisplay" class="inline-flex items-center gap-1.5 bg-white/15 border border-white/20 text-amber-300 text-xs sm:text-sm font-semibold px-4 py-1.5 rounded-full">
                            ✨ মেগা উৎসব কালেকশন — সেরা দামে সেরা পণ্য!
                        </span>
                        <h1 id="heroTitleDisplay" class="text-3xl sm:text-4xl lg:text-5xl font-bold leading-tight">
                            সেরা মানের আধুনিক পণ্য এখন আপনার হাতের মুঠোয়
                        </h1>
                        <p id="heroSubtitleDisplay" class="text-slate-200 text-sm sm:text-base max-w-xl leading-relaxed">
                            ইলেকট্রনিক্স গ্যাজেট, ট্রেন্ডি ফ্যাশন, ঘরের নান্দনিক সাজসজ্জা থেকে শুরু করে বাচ্চাদের খেলনা—সবকিছু কিনুন সাশ্রয়ী মূল্যে ও ক্যাশ অন ডেলিভারিতে।
                        </p>
                        <div class="flex flex-wrap gap-3 pt-2">
                            <a href="#productsSection" class="bg-theme-primary hover:opacity-95 text-white font-semibold px-6 py-3.5 rounded-xl shadow-lg transition flex items-center gap-2">
                                <span data-i18n="shopNowBtn">এখনই শপিং করুন</span> <i class="fa-solid fa-arrow-right"></i>
                            </a>
                            <button onclick="filterCategory('electronics')" class="bg-white/10 hover:bg-white/20 border border-white/20 text-white font-medium px-6 py-3.5 rounded-xl transition" data-i18n="gadgetBtn">
                                গ্যাজেট কালেকশন
                            </button>
                        </div>
                    </div>

                    <!-- হিরো শোকেস ছবি -->
                    <div class="lg:col-span-5 grid grid-cols-2 gap-3 sm:gap-4">
                        <div onclick="filterCategory('electronics')" class="cursor-pointer group relative rounded-2xl overflow-hidden h-36 sm:h-40 border border-white/15 shadow-md">
                            <img src="https://images.unsplash.com/photo-1546868871-7041f2a55e12?auto=format&fit=crop&w=500&q=80" alt="Electronics" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                            <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent flex flex-col justify-end p-3.5">
                                <h3 class="font-bold text-white text-sm sm:text-base" data-i18n="catElectronics">ইলেকট্রনিক্স</h3>
                            </div>
                        </div>
                        <div onclick="filterCategory('womens')" class="cursor-pointer group relative rounded-2xl overflow-hidden h-36 sm:h-40 border border-white/15 shadow-md">
                            <img src="https://images.unsplash.com/photo-1583391733956-6c78276477e2?auto=format&fit=crop&w=500&q=80" alt="Women's Fashion" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                            <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent flex flex-col justify-end p-3.5">
                                <h3 class="font-bold text-white text-sm sm:text-base" data-i18n="catWomens">নারীদের ফ্যাশন</h3>
                            </div>
                        </div>
                        <div onclick="filterCategory('mens')" class="cursor-pointer group relative rounded-2xl overflow-hidden h-36 sm:h-40 border border-white/15 shadow-md">
                            <img src="https://images.unsplash.com/photo-1617137968427-85924c800a22?auto=format&fit=crop&w=500&q=80" alt="Men's Fashion" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                            <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent flex flex-col justify-end p-3.5">
                                <h3 class="font-bold text-white text-sm sm:text-base" data-i18n="catMens">পুরুষদের ফ্যাশন</h3>
                            </div>
                        </div>
                        <div onclick="filterCategory('kids')" class="cursor-pointer group relative rounded-2xl overflow-hidden h-36 sm:h-40 border border-white/15 shadow-md">
                            <img src="https://images.unsplash.com/photo-1566576912321-d58ddd7a6088?auto=format&fit=crop&w=500&q=80" alt="Kids Zone" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                            <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent flex flex-col justify-end p-3.5">
                                <h3 class="font-bold text-white text-sm sm:text-base" data-i18n="catKids">কিডস জোন</h3>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- কাস্টম অফার ব্যানার (কোনো গোপন কুপন কোড এখানে প্রকাশ করা হবে না) -->
        <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-2">
            <div class="offer-dynamic-bg rounded-2xl p-4 sm:p-5 text-white shadow-md flex flex-col sm:flex-row items-center justify-between gap-3 border border-white/10">
                <div class="flex items-center gap-3 text-center sm:text-left">
                    <div class="hidden sm:flex w-11 h-11 rounded-2xl bg-amber-400/20 text-amber-300 items-center justify-center text-xl shrink-0">
                        <i class="fa-solid fa-crown"></i>
                    </div>
                    <div>
                        <h3 id="offerTitleDisplay" class="font-bold text-base text-amber-300">বিশেষ ভিআইপি মেম্বার সুবিধা!</h3>
                        <p id="offerDescDisplay" class="text-xs sm:text-sm text-slate-200">আপনার কাছে বিশেষ প্রোমো ভাউচার থাকলে চেকআউটের সময় কার্টে ব্যবহার করে আকর্ষণীয় ছাড় উপভোগ করুন।</p>
                    </div>
                </div>
                <span class="bg-white/10 border border-white/15 text-xs font-semibold px-3.5 py-2 rounded-xl text-amber-300 shrink-0">
                    <i class="fa-solid fa-shield-check mr-1"></i> <span data-i18n="codBadge">১০০% ক্যাশ অন ডেলিভারি</span>
                </span>
            </div>
        </section>

        <!-- প্রোডাক্ট গ্রিড সেকশন -->
        <section id="productsSection" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 pb-16">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
                <div>
                    <h2 id="sectionTitle" class="text-2xl sm:text-3xl font-bold text-slate-900">সকল জনপ্রিয় পণ্য</h2>
                    <p id="productCountText" class="text-sm text-slate-500 mt-0.5">মোট ১৫টি পণ্য দেখানো হচ্ছে</p>
                </div>
                
                <div class="flex items-center gap-2">
                    <label for="sortSelect" class="text-sm text-slate-600 whitespace-nowrap" data-i18n="sortLabel">সাজান:</label>
                    <select id="sortSelect" onchange="handleSort(this.value)" class="bg-white border border-slate-200 rounded-xl px-3.5 py-2 text-sm text-slate-700 focus:outline-none focus:border-theme-primary">
             
