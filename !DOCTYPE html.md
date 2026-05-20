<!DOCTYPE html>

<html lang="en" class="scroll-smooth">

<head>

&#x20;   <meta charset="UTF-8">

&#x20;   <meta name="viewport" content="width=device-width, initial-scale=1.0">

&#x20;   <title>Vivve Indonesia — Premium AI Social-Wellness Platform</title>

&#x20;   <!-- Tailwind CSS -->

&#x20;   <script src="https://cdn.tailwindcss.com"></script>

&#x20;   <!-- Inter \& Playfair Fonts -->

&#x20;   <link rel="preconnect" href="https://fonts.googleapis.com">

&#x20;   <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

&#x20;   <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800\&family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400\&display=swap" rel="stylesheet">

&#x20;   

&#x20;   <!-- Lucide Icons -->

&#x20;   <script src="https://unpkg.com/lucide@latest"></script>



&#x20;   <script>

&#x20;       tailwind.config = {

&#x20;           theme: {

&#x20;               extend: {

&#x20;                   fontFamily: {

&#x20;                       sans: \['Inter', 'sans-serif'],

&#x20;                       serif: \['Playfair Display', 'serif'],

&#x20;                   },

&#x20;                   colors: {

&#x20;                       brand: {

&#x20;                           50: '#FFF5F6',

&#x20;                           100: '#FFEBEF',

&#x20;                           200: '#FFD1DC',

&#x20;                           300: '#F4A7B9',

&#x20;                           400: '#E87A90',

&#x20;                           500: '#D05A6F',

&#x20;                           600: '#9B3E50',

&#x20;                           700: '#732C3A',

&#x20;                           800: '#4C1B25',

&#x20;                           950: '#230B10',

&#x20;                       },

&#x20;                       wellness: {

&#x20;                           bg: '#FAF6F6',

&#x20;                           card: '#FFFFFF',

&#x20;                           text: '#1C1616',

&#x20;                       }

&#x20;                   },

&#x20;                   animation: {

&#x20;                       'float': 'float 6s ease-in-out infinite',

&#x20;                       'pulse-slow': 'pulse 4s cubic-bezier(0.4, 0, 0.6, 1) infinite',

&#x20;                   },

&#x20;                   keyframes: {

&#x20;                       float: {

&#x20;                           '0%, 100%': { transform: 'translateY(0px)' },

&#x20;                           '50%': { transform: 'translateY(-10px)' },

&#x20;                       }

&#x20;                   }

&#x20;               }

&#x20;           }

&#x20;       }

&#x20;   </script>

&#x20;   <style>

&#x20;       .premium-blur {

&#x20;           backdrop-filter: blur(12px);

&#x20;           -webkit-backdrop-filter: blur(12px);

&#x20;       }

&#x20;       .glow-cursor {

&#x20;           pointer-events: none;

&#x20;           background: radial-gradient(400px circle at var(--x) var(--y), rgba(244, 167, 185, 0.12), transparent 80%);

&#x20;       }

&#x20;       .custom-scrollbar::-webkit-scrollbar {

&#x20;           width: 6px;

&#x20;       }

&#x20;       .custom-scrollbar::-webkit-scrollbar-track {

&#x20;           background: transparent;

&#x20;       }

&#x20;       .custom-scrollbar::-webkit-scrollbar-thumb {

&#x20;           background: rgba(232, 122, 144, 0.2);

&#x20;           border-radius: 99px;

&#x20;       }

&#x20;   </style>

</head>

<body class="bg-\[#FCF9F9] text-wellness-text font-sans selection:bg-brand-200 selection:text-brand-800 overflow-x-hidden relative custom-scrollbar">



&#x20;   <!-- Cursor Glow Effect Background -->

&#x20;   <div id="glow-container" class="fixed inset-0 z-30 glow-cursor pointer-events-none transition-opacity duration-300"></div>



&#x20;   <!-- Background Gradient Blurs -->

&#x20;   <div class="absolute top-\[5%] left-\[-10%] w-\[500px] h-\[500px] rounded-full bg-brand-100/40 blur-\[130px] pointer-events-none z-0"></div>

&#x20;   <div class="absolute top-\[35%] right-\[-10%] w-\[600px] h-\[600px] rounded-full bg-brand-200/20 blur-\[150px] pointer-events-none z-0"></div>

&#x20;   <div class="absolute top-\[70%] left-\[15%] w-\[500px] h-\[500px] rounded-full bg-brand-100/30 blur-\[120px] pointer-events-none z-0"></div>



&#x20;   <!-- Toast Notification Container -->

&#x20;   <div id="toast-box" class="fixed bottom-6 right-6 z-50 transform translate-y-20 opacity-0 transition-all duration-500 ease-out pointer-events-none">

&#x20;       <div class="bg-wellness-text text-white px-5 py-3.5 rounded-2xl shadow-\[0\_12px\_40px\_rgba(0,0,0,0.15)] flex items-center gap-3 border border-white/10">

&#x20;           <div class="w-2 h-2 rounded-full bg-brand-300 animate-ping"></div>

&#x20;           <span id="toast-message" class="text-sm font-medium">Notification message</span>

&#x20;       </div>

&#x20;   </div>



&#x20;   <!-- Premium Sticky Navigation -->

&#x20;   <nav id="navbar" class="fixed top-0 w-full z-40 transition-all duration-300 py-6 border-b border-transparent">

&#x20;       <div class="max-w-7xl mx-auto px-6 md:px-12 flex justify-between items-center">

&#x20;           <!-- Brand Logo -->

&#x20;           <a href="#" class="flex items-center gap-2.5 group">

&#x20;               <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-brand-400 to-brand-300 flex items-center justify-center shadow-md shadow-brand-200/50 group-hover:scale-105 transition-transform duration-300">

&#x20;                   <svg class="w-5 h-5 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">

&#x20;                       <path stroke-linecap="round" stroke-linejoin="round" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" />

&#x20;                   </svg>

&#x20;               </div>

&#x20;               <div class="flex flex-col">

&#x20;                   <span class="font-bold text-xl tracking-tight text-wellness-text">Vivve</span>

&#x20;                   <span class="text-\[9px] font-semibold tracking-widest text-brand-500 uppercase">Indonesia</span>

&#x20;               </div>

&#x20;           </a>



&#x20;           <!-- Desktop Links -->

&#x20;           <div class="hidden lg:flex items-center gap-8 text-sm font-medium text-gray-600">

&#x20;               <a href="#about" class="hover:text-brand-500 transition-colors">Tiga Pilar</a>

&#x20;               <a href="#ai-calibration" class="hover:text-brand-500 transition-colors">AI Kalibrasi</a>

&#x20;               <a href="#community" class="hover:text-brand-500 transition-colors">Vibe-Tribe</a>

&#x20;               <a href="#pricing" class="hover:text-brand-500 transition-colors">Keanggotaan</a>

&#x20;               <a href="#faq" class="hover:text-brand-500 transition-colors">FAQ</a>

&#x20;           </div>



&#x20;           <!-- Desktop Action -->

&#x20;           <div class="hidden lg:flex items-center gap-4">

&#x20;               <button onclick="openConsultation()" class="text-sm font-semibold text-gray-700 hover:text-brand-500 transition-colors">

&#x20;                   Hubungi Konsultan

&#x20;               </button>

&#x20;               <button onclick="scrollToSection('ai-calibration')" class="bg-wellness-text text-white px-6 py-3 rounded-full text-sm font-semibold hover:bg-brand-600 hover:shadow-lg hover:shadow-brand-100 transition-all duration-300">

&#x20;                   Mulai Kalibrasi AI

&#x20;               </button>

&#x20;           </div>



&#x20;           <!-- Mobile Menu button -->

&#x20;           <button id="mobile-toggle" class="lg:hidden p-2 text-gray-700 hover:text-brand-500 focus:outline-none">

&#x20;               <i data-lucide="menu" class="w-6 h-6"></i>

&#x20;           </button>

&#x20;       </div>

&#x20;   </nav>



&#x20;   <!-- Mobile Navigation Drawer -->

&#x20;   <div id="mobile-drawer" class="fixed inset-0 z-50 bg-black/40 backdrop-blur-sm opacity-0 pointer-events-none transition-opacity duration-300">

&#x20;       <div class="absolute right-0 top-0 bottom-0 w-\[280px] bg-\[#FCF9F9] p-6 shadow-2xl flex flex-col justify-between transform translate-x-full transition-transform duration-300">

&#x20;           <div>

&#x20;               <div class="flex justify-between items-center mb-10">

&#x20;                   <span class="font-bold text-lg text-brand-600">Navigasi Vivve</span>

&#x20;                   <button id="mobile-close" class="p-1 hover:text-brand-500">

&#x20;                       <i data-lucide="x" class="w-6 h-6"></i>

&#x20;                   </button>

&#x20;               </div>

&#x20;               <div class="flex flex-col gap-6 font-medium text-gray-700">

&#x20;                   <a href="#about" class="hover:text-brand-500" onclick="closeMobileDrawer()">Tiga Pilar</a>

&#x20;                   <a href="#ai-calibration" class="hover:text-brand-500" onclick="closeMobileDrawer()">AI Kalibrasi</a>

&#x20;                   <a href="#community" class="hover:text-brand-500" onclick="closeMobileDrawer()">Vibe-Tribe</a>

&#x20;                   <a href="#pricing" class="hover:text-brand-500" onclick="closeMobileDrawer()">Keanggotaan</a>

&#x20;                   <a href="#faq" class="hover:text-brand-500" onclick="closeMobileDrawer()">FAQ</a>

&#x20;               </div>

&#x20;           </div>

&#x20;           <div class="flex flex-col gap-3">

&#x20;               <button onclick="openConsultation(); closeMobileDrawer()" class="border border-brand-200 text-brand-600 font-semibold py-3 rounded-xl hover:bg-brand-50">

&#x20;                   Konsultasi Gratis

&#x20;               </button>

&#x20;               <button onclick="scrollToSection('ai-calibration'); closeMobileDrawer()" class="bg-wellness-text text-white font-semibold py-3 rounded-xl">

&#x20;                   Mulai Kalibrasi AI

&#x20;               </button>

&#x20;           </div>

&#x20;       </div>

&#x20;   </div>



&#x20;   <!-- PREMIUM HERO SECTION -->

&#x20;   <header class="relative pt-32 pb-20 md:pt-48 md:pb-32 px-6 overflow-hidden z-10">

&#x20;       <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-16 items-center">

&#x20;           

&#x20;           <!-- Hero Typography -->

&#x20;           <div class="lg:col-span-7 flex flex-col gap-8 text-left">

&#x20;               <div class="inline-flex items-center gap-2 bg-brand-50 border border-brand-200/50 px-4 py-2 rounded-full w-fit animate-pulse-slow">

&#x20;                   <span class="w-2 h-2 rounded-full bg-brand-400"></span>

&#x20;                   <span class="text-xs font-semibold uppercase tracking-wider text-brand-600">Airlangga Young Entrepreneur 2026 Winner nominee</span>

&#x20;               </div>

&#x20;               

&#x20;               <h1 class="text-5xl md:text-7xl font-bold tracking-tight text-wellness-text leading-\[1.08]">

&#x20;                   Wellness <span class="text-brand-500 font-serif italic font-normal">Meets</span> <br class="hidden md:block">

&#x20;                   Community.

&#x20;               </h1>

&#x20;               

&#x20;               <p class="text-lg md:text-xl text-gray-600 leading-relaxed max-w-xl">

&#x20;                   Vivve Indonesia adalah <span class="font-medium text-wellness-text">Social-Wellness Startup</span> yang menyatukan kurasi nutrisi harian berbasis kecerdasan buatan (High-Tech) dengan ekosistem komunitas aktif dan prestisius (High-Touch).

&#x20;               </p>



&#x20;               <div class="flex flex-col sm:flex-row items-center gap-4">

&#x20;                   <button onclick="scrollToSection('ai-calibration')" class="w-full sm:w-auto bg-brand-500 hover:bg-brand-600 text-white font-semibold px-8 py-4 rounded-full shadow-lg shadow-brand-200 transition-all duration-300 flex items-center justify-center gap-2.5 group">

&#x20;                       Mulai Analisis AI

&#x20;                       <i data-lucide="sparkles" class="w-4 h-4 group-hover:rotate-12 transition-transform"></i>

&#x20;                   </button>

&#x20;                   <button onclick="openConsultation()" class="w-full sm:w-auto bg-white border border-brand-200 text-wellness-text font-semibold px-8 py-4 rounded-full hover:bg-brand-50 transition-all duration-300 flex items-center justify-center gap-2.5">

&#x20;                       <i data-lucide="phone-call" class="w-4 h-4 text-brand-400"></i>

&#x20;                       Konsultasi WA Gratis

&#x20;                   </button>

&#x20;               </div>



&#x20;               <!-- Trusted/Fast Stats -->

&#x20;               <div class="grid grid-cols-3 gap-6 pt-6 border-t border-brand-200/40">

&#x20;                   <div>

&#x20;                       <span class="block text-3xl font-bold text-brand-600 font-serif">500+</span>

&#x20;                       <span class="text-xs font-semibold text-gray-500 uppercase tracking-wide">Aktif Member</span>

&#x20;                   </div>

&#x20;                   <div>

&#x20;                       <span class="block text-3xl font-bold text-brand-600 font-serif">15+</span>

&#x20;                       <span class="text-xs font-semibold text-gray-500 uppercase tracking-wide">Mitra Terkurasi</span>

&#x20;                   </div>

&#x20;                   <div>

&#x20;                       <span class="block text-3xl font-bold text-brand-600 font-serif">24/7</span>

&#x20;                       <span class="text-xs font-semibold text-gray-500 uppercase tracking-wide">AI Nutritionist</span>

&#x20;                   </div>

&#x20;               </div>

&#x20;           </div>



&#x20;           <!-- Hero Interactive Mockup -->

&#x20;           <div class="lg:col-span-5 relative">

&#x20;               <!-- Outer floating glow -->

&#x20;               <div class="absolute -inset-4 bg-gradient-to-tr from-brand-300 to-transparent rounded-\[40px] blur-2xl opacity-20 pointer-events-none animate-pulse-slow"></div>

&#x20;               

&#x20;               <!-- Main Dashboard Mockup -->

&#x20;               <div class="relative bg-white/70 border border-white/80 rounded-\[32px] p-6 shadow-2xl premium-blur animate-float">

&#x20;                   

&#x20;                   <!-- Header with app controls -->

&#x20;                   <div class="flex justify-between items-center mb-6">

&#x20;                       <div class="flex gap-2">

&#x20;                           <span class="w-3 h-3 rounded-full bg-brand-200"></span>

&#x20;                           <span class="w-3 h-3 rounded-full bg-brand-100"></span>

&#x20;                       </div>

&#x20;                       <div class="bg-brand-50 text-\[10px] font-bold text-brand-500 px-3 py-1 rounded-full uppercase tracking-widest">

&#x20;                           Vivve Engine v1.0

&#x20;                       </div>

&#x20;                   </div>



&#x20;                   <!-- Personal Wellness Progress -->

&#x20;                   <div class="bg-white rounded-2xl p-4 border border-brand-100 shadow-sm mb-4">

&#x20;                       <div class="flex justify-between items-center mb-2">

&#x20;                           <span class="text-xs font-semibold text-gray-500">Skor Konsistensi Sehat Anda</span>

&#x20;                           <span class="text-xs font-bold text-brand-500 font-mono">92%</span>

&#x20;                       </div>

&#x20;                       <div class="w-full bg-brand-100/50 h-2 rounded-full overflow-hidden">

&#x20;                           <div class="bg-gradient-to-r from-brand-300 to-brand-400 h-full w-\[92%] rounded-full"></div>

&#x20;                       </div>

&#x20;                   </div>



&#x20;                   <!-- Interactive Calorie \& Food Finder Card preview -->

&#x20;                   <div class="bg-gradient-to-b from-\[#FFFBFB] to-\[#FFF5F6] border border-brand-100 rounded-2xl p-5 mb-4">

&#x20;                       <div class="flex items-start gap-4">

&#x20;                           <div class="p-3 bg-brand-100 rounded-xl text-brand-500">

&#x20;                               <i data-lucide="utensils" class="w-5 h-5"></i>

&#x20;                           </div>

&#x20;                           <div class="flex-1">

&#x20;                               <span class="text-\[10px] font-bold text-brand-400 uppercase tracking-wider">The Brain • Menu Hari Ini</span>

&#x20;                               <h4 id="hero-food-name" class="font-bold text-base text-wellness-text mt-0.5">Salmon Mentai Clean Prep</h4>

&#x20;                               <div class="flex items-center gap-3 mt-2 text-xs font-medium text-gray-500">

&#x20;                                   <span class="flex items-center gap-1"><i data-lucide="flame" class="w-3.5 h-3.5 text-brand-400"></i> 420 Kcal</span>

&#x20;                                   <span class="flex items-center gap-1"><i data-lucide="map-pin" class="w-3.5 h-3.5 text-brand-400"></i> Surabaya Pusat</span>

&#x20;                               </div>

&#x20;                           </div>

&#x20;                       </div>

&#x20;                       <div class="mt-4 flex gap-2">

&#x20;                           <button onclick="changeMockupFood()" class="flex-1 bg-white border border-brand-200 text-xs font-semibold py-2 rounded-xl hover:bg-brand-50 transition-all text-wellness-text">

&#x20;                               Rekomendasi Lain

&#x20;                           </button>

&#x20;                           <button onclick="showToast('Arahkan pesanan katering lewat WhatsApp!')" class="flex-1 bg-brand-400 text-white text-xs font-semibold py-2 rounded-xl hover:bg-brand-500 transition-all">

&#x20;                               Pesan Sekarang

&#x20;                           </button>

&#x20;                       </div>

&#x20;                   </div>



&#x20;                   <!-- Event Registration Active Card -->

&#x20;                   <div class="bg-white rounded-2xl p-4 border border-brand-100 shadow-sm flex items-center justify-between">

&#x20;                       <div class="flex items-center gap-3">

&#x20;                           <div class="p-2.5 bg-brand-50 text-brand-500 rounded-xl">

&#x20;                               <i data-lucide="users" class="w-4 h-4"></i>

&#x20;                           </div>

&#x20;                           <div>

&#x20;                               <h5 class="text-xs font-bold text-wellness-text">Vibe-Tribe Fun Run</h5>

&#x20;                               <p class="text-\[10px] text-gray-400">Sabtu, Jl. Tunjungan Surabaya</p>

&#x20;                           </div>

&#x20;                       </div>

&#x20;                       <button onclick="showJoinEventModal()" class="bg-wellness-text text-white text-\[10px] font-bold px-3 py-2 rounded-lg hover:bg-brand-600 transition-colors">

&#x20;                           RSVP Ikut

&#x20;                       </button>

&#x20;                   </div>



&#x20;               </div>



&#x20;               <!-- Small floaters for premium feel -->

&#x20;               <div class="absolute -top-6 -right-6 bg-white border border-brand-100 p-3 rounded-2xl shadow-lg flex items-center gap-2 animate-bounce" style="animation-duration: 4s;">

&#x20;                   <span class="w-2.5 h-2.5 rounded-full bg-emerald-400"></span>

&#x20;                   <span class="text-xs font-semibold text-wellness-text">AI Live Optimizer</span>

&#x20;               </div>

&#x20;           </div>



&#x20;       </div>

&#x20;   </header>



&#x20;   <!-- PILAR UTAMA (ABOUT VIVVE BENTO) -->

&#x20;   <section id="about" class="py-24 bg-\[#FFFBFB] border-y border-brand-100/40 relative z-10">

&#x20;       <div class="max-w-7xl mx-auto px-6 md:px-12">

&#x20;           

&#x20;           <div class="text-center max-w-3xl mx-auto mb-16">

&#x20;               <span class="text-xs font-bold text-brand-500 uppercase tracking-widest bg-brand-100 px-3.5 py-1.5 rounded-full">Sinergi High-Tech \& High-Touch</span>

&#x20;               <h2 class="text-3xl md:text-5xl font-bold tracking-tight text-wellness-text mt-6 mb-4">

&#x20;                   Tiga Pilar Utama Vivve Indonesia

&#x20;               </h2>

&#x20;               <p class="text-gray-500 text-lg">

&#x20;                   Menghilangkan kebingungan memilih nutrisi dengan kekuatan digital, seraya merangkul kebersamaan nyata yang penuh prestise.

&#x20;               </p>

&#x20;           </div>



&#x20;           <!-- Bento Grid Layout -->

&#x20;           <div class="grid grid-cols-1 md:grid-cols-3 gap-8">

&#x20;               

&#x20;               <!-- The Brain (AI Nutrition) Card -->

&#x20;               <div class="md:col-span-2 bg-white rounded-\[32px] border border-brand-100 p-8 md:p-10 flex flex-col justify-between hover:shadow-2xl hover:shadow-brand-100/50 transition-all duration-500 group relative overflow-hidden">

&#x20;                   <div class="absolute top-0 right-0 w-48 h-48 bg-brand-50 rounded-full blur-3xl pointer-events-none group-hover:bg-brand-100/50 transition-all duration-500"></div>

&#x20;                   

&#x20;                   <div class="relative z-10">

&#x20;                       <div class="w-14 h-14 bg-brand-100 rounded-2xl flex items-center justify-center mb-8 text-brand-500 group-hover:scale-110 transition-transform">

&#x20;                           <i data-lucide="cpu" class="w-7 h-7"></i>

&#x20;                       </div>

&#x20;                       <h3 class="text-2xl md:text-3xl font-bold text-wellness-text mb-4">The Brain (Digital Health)</h3>

&#x20;                       <p class="text-gray-500 leading-relaxed max-w-xl">

&#x20;                           Arsitek gaya hidup invisible di balik layar. Dengan kecerdasan buatan, Vivve mengurasi kebutuhan nutrisi harian dan memetakan menu makan siang / katering terbaik dari vendor terdekat Anda. Tidak ada lagi mental lelah memilih makanan setiap hari (<span class="text-brand-500 font-medium">Anti Decision Fatigue</span>).

&#x20;                       </p>

&#x20;                   </div>



&#x20;                   <div class="mt-8 pt-8 border-t border-brand-100 flex items-center justify-between relative z-10">

&#x20;                       <div class="flex gap-4">

&#x20;                           <span class="text-xs font-semibold text-brand-500 bg-brand-50 px-3 py-1 rounded-lg">AI Calibration</span>

&#x20;                           <span class="text-xs font-semibold text-brand-500 bg-brand-50 px-3 py-1 rounded-lg">Meal Tracking</span>

&#x20;                       </div>

&#x20;                       <button onclick="scrollToSection('ai-calibration')" class="text-sm font-bold text-wellness-text group-hover:text-brand-500 transition-colors flex items-center gap-1.5">

&#x20;                           Coba Kalibrasi <i data-lucide="chevron-right" class="w-4 h-4"></i>

&#x20;                       </button>

&#x20;                   </div>

&#x20;               </div>



&#x20;               <!-- The Soul (Community) Card -->

&#x20;               <div class="bg-white rounded-\[32px] border border-brand-100 p-8 flex flex-col justify-between hover:shadow-2xl hover:shadow-brand-100/50 transition-all duration-500 group">

&#x20;                   <div>

&#x20;                       <div class="w-14 h-14 bg-brand-100 rounded-2xl flex items-center justify-center mb-8 text-brand-500 group-hover:scale-110 transition-transform">

&#x20;                           <i data-lucide="heart" class="w-7 h-7"></i>

&#x20;                       </div>

&#x20;                       <h3 class="text-2xl font-bold text-wellness-text mb-4">The Soul (Vibe-Tribe)</h3>

&#x20;                       <p class="text-gray-500 leading-relaxed">

&#x20;                           Membangun ikatan emosional dan prestise sosial. Kami mengubah rutinitas olahraga yang membosankan menjadi petualangan sosial eksklusif seperti Saturday Fun Run, Yoga in the Park, dan Wellness Networking.

&#x20;                       </p>

&#x20;                   </div>



&#x20;                   <div class="mt-8 pt-8 border-t border-brand-100">

&#x20;                       <span class="text-xs font-bold text-brand-500 uppercase tracking-widest">Active Community Hub</span>

&#x20;                   </div>

&#x20;               </div>



&#x20;               <!-- The Ecosystem Card -->

&#x20;               <div class="bg-white rounded-\[32px] border border-brand-100 p-8 flex flex-col justify-between hover:shadow-2xl hover:shadow-brand-100/50 transition-all duration-500 group">

&#x20;                   <div>

&#x20;                       <div class="w-14 h-14 bg-brand-100 rounded-2xl flex items-center justify-center mb-8 text-brand-500 group-hover:scale-110 transition-transform">

&#x20;                           <i data-lucide="tag" class="w-7 h-7"></i>

&#x20;                       </div>

&#x20;                       <h3 class="text-2xl font-bold text-wellness-text mb-4">The Ecosystem</h3>

&#x20;                       <p class="text-gray-500 leading-relaxed">

&#x20;                           Menciptakan nilai penghematan yang luar biasa. Anggota mendapatkan potongan harga khusus flat (hingga 15%) di berbagai vendor mitra terkurasi seperti katering sehat, studio gym, dan suplemen premium.

&#x20;                       </p>

&#x20;                   </div>



&#x20;                   <div class="mt-8 pt-8 border-t border-brand-100">

&#x20;                       <span class="text-xs font-bold text-brand-500 uppercase tracking-widest">High Switching Cost Benefit</span>

&#x20;                   </div>

&#x20;               </div>



&#x20;               <!-- Value Proposition Banner Card -->

&#x20;               <div class="md:col-span-2 bg-\[#1C1616] rounded-\[32px] p-8 md:p-10 flex flex-col md:flex-row items-center gap-8 justify-between hover:shadow-2xl transition-all duration-500 relative overflow-hidden">

&#x20;                   <div class="absolute inset-0 bg-gradient-to-r from-brand-950 to-transparent pointer-events-none"></div>

&#x20;                   

&#x20;                   <div class="relative z-10 flex-1">

&#x20;                       <span class="text-xs font-bold text-brand-300 uppercase tracking-wider">Asset-Light Innovation</span>

&#x20;                       <h4 class="text-2xl md:text-3xl font-bold text-white mt-2 mb-4">Mendefinisikan Ulang Makna Sehat bagi Profesional Urban</h4>

&#x20;                       <p class="text-gray-400 text-sm leading-relaxed max-w-lg">

&#x20;                           Jika dulu kemewahan identik dengan konsumsi berlebih, kini tubuh bugar, pikiran tenang, dan waktu produktif adalah lambang status sosial yang baru.

&#x20;                       </p>

&#x20;                   </div>



&#x20;                   <button onclick="scrollToSection('pricing')" class="relative z-10 w-full md:w-auto bg-white hover:bg-brand-100 text-wellness-text font-bold px-8 py-4 rounded-2xl transition-all whitespace-nowrap">

&#x20;                       Lihat Hak Eksklusif

&#x20;                   </button>

&#x20;               </div>



&#x20;           </div>



&#x20;       </div>

&#x20;   </section>



&#x20;   <!-- LIVE INTERACTIVE SURVEY / AI NUTRITION ENGINE -->

&#x20;   <section id="ai-calibration" class="py-24 px-6 relative z-10">

&#x20;       <div class="max-w-4xl mx-auto bg-white rounded-\[40px] border border-brand-200/60 p-8 md:p-12 shadow-xl relative overflow-hidden">

&#x20;           <div class="absolute top-0 right-0 w-64 h-64 bg-brand-50 rounded-full blur-3xl pointer-events-none"></div>

&#x20;           

&#x20;           <div class="text-center mb-10">

&#x20;               <div class="w-12 h-12 rounded-xl bg-brand-50 flex items-center justify-center text-brand-500 mx-auto mb-4">

&#x20;                   <i data-lucide="sparkles" class="w-6 h-6"></i>

&#x20;               </div>

&#x20;               <h3 class="text-3xl font-bold text-wellness-text">Kalibrasikan Gaya Hidup Sehat Anda</h3>

&#x20;               <p class="text-gray-500 text-sm mt-2">Dapatkan kurasi menu gizi dan rekomendasi aktivitas dari Vivve AI Engine.</p>

&#x20;           </div>



&#x20;           <!-- Survey Steps Panel -->

&#x20;           <div class="relative min-h-\[340px]">

&#x20;               

&#x20;               <!-- STEP 1 -->

&#x20;               <div id="survey-step-1" class="transition-all duration-500">

&#x20;                   <h4 class="text-lg font-bold text-wellness-text mb-6 text-center">Apa aktivitas utama harian Anda?</h4>

&#x20;                   <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">

&#x20;                       <button onclick="selectActivity('Sangat Padat (Pekerja Kantoran / Pengusaha)')" class="survey-opt-btn p-5 border border-brand-100 rounded-2xl text-left hover:border-brand-300 transition-all hover:bg-brand-50/20">

&#x20;                           <i data-lucide="briefcase" class="w-6 h-6 text-brand-400 mb-3"></i>

&#x20;                           <span class="block font-bold text-sm text-wellness-text">Sangat Padat</span>

&#x20;                           <span class="text-\[11px] text-gray-500">Pekerja kantoran / pengusaha</span>

&#x20;                       </button>

&#x20;                       <button onclick="selectActivity('Menengah (Mahasiswa / Pekerja Kreatif)')" class="survey-opt-btn p-5 border border-brand-100 rounded-2xl text-left hover:border-brand-300 transition-all hover:bg-brand-50/20">

&#x20;                           <i data-lucide="graduation-cap" class="w-6 h-6 text-brand-400 mb-3"></i>

&#x20;                           <span class="block font-bold text-sm text-wellness-text">Menengah</span>

&#x20;                           <span class="text-\[11px] text-gray-500">Mahasiswa / pekerja kreatif</span>

&#x20;                       </button>

&#x20;                       <button onclick="selectActivity('Sangat Aktif (Olahragawan / Instruktur)')" class="survey-opt-btn p-5 border border-brand-100 rounded-2xl text-left hover:border-brand-300 transition-all hover:bg-brand-50/20">

&#x20;                           <i data-lucide="dumbbell" class="w-6 h-6 text-brand-400 mb-3"></i>

&#x20;                           <span class="block font-bold text-sm text-wellness-text">Sangat Aktif</span>

&#x20;                           <span class="text-\[11px] text-gray-500">Pegiat olahraga berat</span>

&#x20;                       </button>

&#x20;                   </div>

&#x20;               </div>



&#x20;               <!-- STEP 2 (Hidden Initially) -->

&#x20;               <div id="survey-step-2" class="hidden transition-all duration-500">

&#x20;                   <h4 class="text-lg font-bold text-wellness-text mb-6 text-center">Apa prioritas kesehatan Anda saat ini?</h4>

&#x20;                   <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">

&#x20;                       <button onclick="selectGoal('Mengatasi Kelelahan Mental \& Stress')" class="survey-opt-btn p-5 border border-brand-100 rounded-2xl text-left hover:border-brand-300 transition-all hover:bg-brand-50/20">

&#x20;                           <i data-lucide="smile" class="w-6 h-6 text-brand-400 mb-3"></i>

&#x20;                           <span class="block font-bold text-sm text-wellness-text">Atasi Stress</span>

&#x20;                           <span class="text-\[11px] text-gray-500">Fokus kesehatan mental \& istirahat</span>

&#x20;                       </button>

&#x20;                       <button onclick="selectGoal('Menurunkan Berat Badan')" class="survey-opt-btn p-5 border border-brand-100 rounded-2xl text-left hover:border-brand-300 transition-all hover:bg-brand-50/20">

&#x20;                           <i data-lucide="scale" class="w-6 h-6 text-brand-400 mb-3"></i>

&#x20;                           <span class="block font-bold text-sm text-wellness-text">Defisit Kalori</span>

&#x20;                           <span class="text-\[11px] text-gray-500">Pola makan bersih \& terarah</span>

&#x20;                       </button>

&#x20;                       <button onclick="selectGoal('Menambah Massa Otot / Stamina')" class="survey-opt-btn p-5 border border-brand-100 rounded-2xl text-left hover:border-brand-300 transition-all hover:bg-brand-50/20">

&#x20;                           <i data-lucide="zap" class="w-6 h-6 text-brand-400 mb-3"></i>

&#x20;                           <span class="block font-bold text-sm text-wellness-text">Stamina Ekstra</span>

&#x20;                           <span class="text-\[11px] text-gray-500">Asupan protein tinggi \& konsisten</span>

&#x20;                       </button>

&#x20;                   </div>

&#x20;               </div>



&#x20;               <!-- STEP 3 (Loading screen placeholder) -->

&#x20;               <div id="survey-loading" class="hidden flex-col items-center justify-center py-12">

&#x20;                   <div class="relative w-16 h-16 mb-6">

&#x20;                       <div class="absolute inset-0 border-4 border-brand-100 rounded-full"></div>

&#x20;                       <div class="absolute inset-0 border-4 border-brand-400 border-t-transparent rounded-full animate-spin"></div>

&#x20;                   </div>

&#x20;                   <p class="font-bold text-wellness-text text-base">Vivve AI sedang menghitung blueprints nutrisi...</p>

&#x20;                   <p class="text-xs text-gray-400 mt-1">Mengintegrasikan dengan data mitra katering terdekat Surabaya</p>

&#x20;               </div>



&#x20;               <!-- STEP 4 (Calibration Results) -->

&#x20;               <div id="survey-results" class="hidden transition-all duration-500">

&#x20;                   <div class="bg-brand-50 border border-brand-200/50 rounded-2xl p-6 mb-6">

&#x20;                       <h5 class="font-bold text-brand-600 text-base mb-4 flex items-center gap-2">

&#x20;                           <i data-lucide="award" class="w-5 h-5"></i> Blueprint Kesehatan Rekomendasi Vivve

&#x20;                       </h5>

&#x20;                       <div class="grid grid-cols-2 md:grid-cols-4 gap-4 text-center mb-6">

&#x20;                           <div class="bg-white p-3 rounded-xl border border-brand-100">

&#x20;                               <span class="text-\[10px] uppercase font-bold text-gray-400 block">Kebutuhan Energi</span>

&#x20;                               <span id="res-calories" class="text-lg font-bold text-wellness-text font-serif">--</span>

&#x20;                           </div>

&#x20;                           <div class="bg-white p-3 rounded-xl border border-brand-100">

&#x20;                               <span class="text-\[10px] uppercase font-bold text-gray-400 block">Target Makro</span>

&#x20;                               <span id="res-macro" class="text-sm font-bold text-wellness-text">--</span>

&#x20;                           </div>

&#x20;                           <div class="bg-white p-3 rounded-xl border border-brand-100">

&#x20;                               <span class="text-\[10px] uppercase font-bold text-gray-400 block">Rasio Hidrasi</span>

&#x20;                               <span class="text-sm font-bold text-wellness-text">2.8 Liter/Hari</span>

&#x20;                           </div>

&#x20;                           <div class="bg-white p-3 rounded-xl border border-brand-100">

&#x20;                               <span class="text-\[10px] uppercase font-bold text-gray-400 block">Aktivitas Tribe</span>

&#x20;                               <span id="res-tribe" class="text-xs font-bold text-brand-500">Saturday Fun Run</span>

&#x20;                           </div>

&#x20;                       </div>



&#x20;                       <div class="bg-white rounded-xl p-4 border border-brand-100">

&#x20;                           <div class="flex items-center gap-3">

&#x20;                               <div class="p-2 bg-brand-50 text-brand-500 rounded-lg">

&#x20;                                   <i data-lucide="chef-hat" class="w-4 h-4"></i>

&#x20;                               </div>

&#x20;                               <div class="flex-1">

&#x20;                                   <span class="text-\[10px] font-bold text-gray-400 uppercase">Rekomendasi Menu Katering Mitra</span>

&#x20;                                   <p id="res-recommended-meal" class="font-bold text-sm text-wellness-text">--</p>

&#x20;                               </div>

&#x20;                               <span class="text-xs font-bold text-brand-400 bg-brand-50 px-2 py-1 rounded">Diskon Member 15%</span>

&#x20;                           </div>

&#x20;                       </div>

&#x20;                   </div>



&#x20;                   <div class="flex flex-col sm:flex-row items-center gap-3">

&#x20;                       <button onclick="openConsultation()" class="w-full sm:flex-1 bg-brand-500 hover:bg-brand-600 text-white font-bold py-3.5 rounded-xl transition-all flex items-center justify-center gap-2">

&#x20;                           Klaim Voucher Diskon Di WhatsApp

&#x20;                           <i data-lucide="phone" class="w-4 h-4"></i>

&#x20;                       </button>

&#x20;                       <button onclick="resetSurvey()" class="w-full sm:w-auto border border-brand-200 text-gray-500 hover:text-wellness-text font-bold px-6 py-3.5 rounded-xl transition-all">

&#x20;                           Ulangi Tes

&#x20;                       </button>

&#x20;                   </div>

&#x20;               </div>



&#x20;           </div>



&#x20;       </div>

&#x20;   </section>



&#x20;   <!-- COMMUNITY EXPERIENCE SECTION (VIBE-TRIBE GALLERY) -->

&#x20;   <section id="community" class="py-24 bg-\[#FFFBFB] border-t border-brand-100/40 relative z-10">

&#x20;       <div class="max-w-7xl mx-auto px-6 md:px-12">

&#x20;           

&#x20;           <div class="flex flex-col md:flex-row justify-between items-start md:items-end mb-16 gap-6">

&#x20;               <div>

&#x20;                   <span class="text-xs font-bold text-brand-500 uppercase tracking-widest bg-brand-100 px-3.5 py-1.5 rounded-full">The Soul Movement</span>

&#x20;                   <h2 class="text-3xl md:text-5xl font-bold tracking-tight text-wellness-text mt-6 mb-4">

&#x20;                       Mengubah Tugas Sehat <br>Menjadi Kebanggaan Sosial.

&#x20;                   </h2>

&#x20;                   <p class="text-gray-500 max-w-xl text-lg">

&#x20;                       Di Vivve, hidup sehat bukan jalan yang sepi. Kami mengurasi kegiatan wellness bersama lingkaran profesional terkemuka kota besar.

&#x20;                   </p>

&#x20;               </div>

&#x20;               <button onclick="showJoinEventModal()" class="bg-wellness-text hover:bg-brand-600 text-white font-semibold px-6 py-3.5 rounded-full shadow-lg transition-all flex items-center gap-2">

&#x20;                   <i data-lucide="calendar" class="w-4 h-4"></i>

&#x20;                   Lihat Kalender Event

&#x20;               </button>

&#x20;           </div>



&#x20;           <!-- Interaktif Event Cards -->

&#x20;           <div class="grid grid-cols-1 md:grid-cols-3 gap-8">

&#x20;               

&#x20;               <!-- Event 1 -->

&#x20;               <div class="bg-white rounded-\[28px] border border-brand-100 overflow-hidden hover:shadow-xl hover:-translate-y-1 transition-all duration-300 group">

&#x20;                   <div class="h-52 bg-gradient-to-tr from-brand-200 to-brand-100 relative overflow-hidden flex items-center justify-center">

&#x20;                       <!-- Abstract Elegant SVG background representing run path -->

&#x20;                       <svg class="w-full h-full opacity-30 absolute inset-0" viewBox="0 0 100 100" preserveAspectRatio="none">

&#x20;                           <path d="M0,50 Q25,20 50,50 T100,50" fill="none" stroke="#D05A6F" stroke-width="2"></path>

&#x20;                       </svg>

&#x20;                       <i data-lucide="flag" class="w-16 h-16 text-brand-500 relative z-10 group-hover:scale-110 transition-transform duration-300"></i>

&#x20;                   </div>

&#x20;                   <div class="p-6">

&#x20;                       <div class="flex justify-between items-center mb-3">

&#x20;                           <span class="text-xs font-bold text-brand-500 bg-brand-50 px-2.5 py-1 rounded-full uppercase tracking-wider">Sabtu Rutin</span>

&#x20;                           <span class="text-xs text-gray-400 flex items-center gap-1"><i data-lucide="map-pin" class="w-3.5 h-3.5"></i> Tunjungan</span>

&#x20;                       </div>

&#x20;                       <h4 class="font-bold text-lg text-wellness-text mb-2">Saturday Fun Run</h4>

&#x20;                       <p class="text-gray-500 text-sm mb-6">Lari pagi santai dengan checkpoint di kafe lokal untuk sesi diskusi hangat pasca-lari.</p>

&#x20;                       <button onclick="showJoinEventModal('Saturday Fun Run')" class="w-full border border-brand-200 text-wellness-text font-bold py-3 rounded-xl group-hover:bg-brand-50 transition-colors">

&#x20;                           Ambil Slot RSVP

&#x20;                       </button>

&#x20;                   </div>

&#x20;               </div>



&#x20;               <!-- Event 2 -->

&#x20;               <div class="bg-white rounded-\[28px] border border-brand-100 overflow-hidden hover:shadow-xl hover:-translate-y-1 transition-all duration-300 group">

&#x20;                   <div class="h-52 bg-gradient-to-tr from-brand-200 to-brand-100 relative overflow-hidden flex items-center justify-center">

&#x20;                       <svg class="w-full h-full opacity-30 absolute inset-0" viewBox="0 0 100 100" preserveAspectRatio="none">

&#x20;                           <circle cx="50" cy="50" r="30" fill="none" stroke="#D05A6F" stroke-width="1.5"></circle>

&#x20;                       </svg>

&#x20;                       <i data-lucide="sun" class="w-16 h-16 text-brand-500 relative z-10 group-hover:scale-110 transition-transform duration-300"></i>

&#x20;                   </div>

&#x20;                   <div class="p-6">

&#x20;                       <div class="flex justify-between items-center mb-3">

&#x20;                           <span class="text-xs font-bold text-brand-500 bg-brand-50 px-2.5 py-1 rounded-full uppercase tracking-wider">Minggu Pagi</span>

&#x20;                           <span class="text-xs text-gray-400 flex items-center gap-1"><i data-lucide="map-pin" class="w-3.5 h-3.5"></i> Taman Kota</span>

&#x20;                       </div>

&#x20;                       <h4 class="font-bold text-lg text-wellness-text mb-2">Sunday Yoga in the Park</h4>

&#x20;                       <p class="text-gray-500 text-sm mb-6">Menenangkan diri di tengah rimbunnya pohon kota Surabaya. Fokus pada meditasi dan pernapasan.</p>

&#x20;                       <button onclick="showJoinEventModal('Sunday Yoga')" class="w-full border border-brand-200 text-wellness-text font-bold py-3 rounded-xl group-hover:bg-brand-50 transition-colors">

&#x20;                           Ambil Slot RSVP

&#x20;                       </button>

&#x20;                   </div>

&#x20;               </div>



&#x20;               <!-- Event 3 -->

&#x20;               <div class="bg-white rounded-\[28px] border border-brand-100 overflow-hidden hover:shadow-xl hover:-translate-y-1 transition-all duration-300 group">

&#x20;                   <div class="h-52 bg-gradient-to-tr from-brand-200 to-brand-100 relative overflow-hidden flex items-center justify-center">

&#x20;                       <svg class="w-full h-full opacity-30 absolute inset-0" viewBox="0 0 100 100" preserveAspectRatio="none">

&#x20;                           <rect x="25" y="25" width="50" height="50" fill="none" stroke="#D05A6F" stroke-width="1"></rect>

&#x20;                       </svg>

&#x20;                       <i data-lucide="sparkles" class="w-16 h-16 text-brand-500 relative z-10 group-hover:scale-110 transition-transform duration-300"></i>

&#x20;                   </div>

&#x20;                   <div class="p-6">

&#x20;                       <div class="flex justify-between items-center mb-3">

&#x20;                           <span class="text-xs font-bold text-brand-500 bg-brand-50 px-2.5 py-1 rounded-full uppercase tracking-wider">Malam Kolaboratif</span>

&#x20;                           <span class="text-xs text-gray-400 flex items-center gap-1"><i data-lucide="map-pin" class="w-3.5 h-3.5"></i> Premium Lounge</span>

&#x20;                       </div>

&#x20;                       <h4 class="font-bold text-lg text-wellness-text mb-2">Wellness Networking</h4>

&#x20;                       <p class="text-gray-500 text-sm mb-6">Temui sesama pebisnis, akademisi UNAIR, pekerja kreatif, dan jalin kolaborasi profesional.</p>

&#x20;                       <button onclick="showJoinEventModal('Wellness Networking')" class="w-full border border-brand-200 text-wellness-text font-bold py-3 rounded-xl group-hover:bg-brand-50 transition-colors">

&#x20;                           Ambil Slot RSVP

&#x20;                       </button>

&#x20;                   </div>

&#x20;               </div>



&#x20;           </div>



&#x20;       </div>

&#x20;   </section>



&#x20;   <!-- MEMBESHIP / PRICING SECTION -->

&#x20;   <section id="pricing" class="py-24 max-w-7xl mx-auto px-6 md:px-12 relative z-10">

&#x20;       <div class="text-center max-w-2xl mx-auto mb-16">

&#x20;           <span class="text-xs font-bold text-brand-500 uppercase tracking-widest bg-brand-100 px-3.5 py-1.5 rounded-full">Keanggotaan Premium</span>

&#x20;           <h2 class="text-3xl md:text-5xl font-bold tracking-tight text-wellness-text mt-6 mb-4">Investasikan Pada Diri Anda</h2>

&#x20;           <p class="text-gray-500 text-lg">Akses ekosistem digital personal (High-Tech) sekaligus tiket masuk eksklusif ke setiap agenda sosial (High-Touch).</p>

&#x20;           

&#x20;           <!-- Dynamic Pricing Period Toggle -->

&#x20;           <div class="inline-flex items-center gap-2 bg-brand-50 border border-brand-100 p-1.5 rounded-full mt-8">

&#x20;               <button id="billing-monthly" onclick="toggleBilling('monthly')" class="px-5 py-2 rounded-full text-xs font-bold transition-all bg-white text-wellness-text shadow-sm">

&#x20;                   Bulanan

&#x20;               </button>

&#x20;               <button id="billing-yearly" onclick="toggleBilling('yearly')" class="px-5 py-2 rounded-full text-xs font-bold transition-all text-gray-500">

&#x20;                   Tahunan (Hemat 15%)

&#x20;               </button>

&#x20;           </div>

&#x20;       </div>



&#x20;       <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 max-w-6xl mx-auto items-stretch">

&#x20;           

&#x20;           <!-- Basic Plan -->

&#x20;           <div class="bg-white rounded-\[32px] border border-brand-100 p-8 flex flex-col justify-between hover:border-brand-300 transition-all duration-300">

&#x20;               <div>

&#x20;                   <h4 class="text-lg font-bold text-gray-500 mb-2">Basic App Access</h4>

&#x20;                   <div class="flex items-baseline gap-1 mb-6">

&#x20;                       <span class="text-3xl font-bold text-wellness-text font-serif">Gratis</span>

&#x20;                   </div>

&#x20;                   <p class="text-sm text-gray-400 pb-6 border-b border-brand-50 mb-6">Untuk Anda yang baru memulai petualangan gaya hidup sehat.</p>

&#x20;                   

&#x20;                   <ul class="space-y-4">

&#x20;                       <li class="flex items-center gap-3 text-sm text-gray-600">

&#x20;                           <i data-lucide="check" class="w-4 h-4 text-brand-400 shrink-0"></i>

&#x20;                           Akses Aplikasi Survei Nutrisi Dasar

&#x20;                       </li>

&#x20;                       <li class="flex items-center gap-3 text-sm text-gray-600">

&#x20;                           <i data-lucide="check" class="w-4 h-4 text-brand-400 shrink-0"></i>

&#x20;                           Membaca Artikel Edukasi Tervalidasi

&#x20;                       </li>

&#x20;                       <li class="flex items-center gap-3 text-sm text-gray-600">

&#x20;                           <i data-lucide="check" class="w-4 h-4 text-brand-400 shrink-0"></i>

&#x20;                           Melihat Kalender Acara Komunitas Publik

&#x20;                       </li>

&#x20;                   </ul>

&#x20;               </div>

&#x20;               

&#x20;               <button onclick="showToast('Pendaftaran basic diaktifkan!')" class="w-full bg-brand-50 text-brand-600 font-semibold py-3.5 rounded-xl mt-8 hover:bg-brand-100 transition-colors">

&#x20;                   Daftar Sekarang

&#x20;               </button>

&#x20;           </div>



&#x20;           <!-- Vibe-Tribe Member (Best Seller) -->

&#x20;           <div class="bg-white rounded-\[32px] border-2 border-brand-300 p-8 flex flex-col justify-between relative shadow-xl hover:shadow-2xl transition-all duration-300 transform scale-100 lg:scale-105">

&#x20;               <div class="absolute -top-4 left-1/2 -translate-x-1/2 bg-brand-500 text-white text-\[10px] font-bold tracking-widest uppercase px-4 py-1.5 rounded-full">

&#x20;                   Rekomendasi Utama

&#x20;               </div>

&#x20;               

&#x20;               <div>

&#x20;                   <h4 class="text-lg font-bold text-brand-500 mb-2 mt-2">Vibe-Tribe Member</h4>

&#x20;                   <div class="flex items-baseline gap-1 mb-6">

&#x20;                       <span id="price-tribe" class="text-4xl font-bold text-wellness-text font-serif">Rp 199k</span>

&#x20;                       <span class="text-xs text-gray-400">/bulan</span>

&#x20;                   </div>

&#x20;                   <p class="text-sm text-gray-500 pb-6 border-b border-brand-50 mb-6">Layanan lengkap digital dengan proteksi diskon katering dan gym.</p>

&#x20;                   

&#x20;                   <ul class="space-y-4">

&#x20;                       <li class="flex items-start gap-3 text-sm text-gray-700">

&#x20;                           <i data-lucide="check" class="w-4 h-4 text-emerald-500 shrink-0 mt-0.5"></i>

&#x20;                           <span>Kurasi Jadwal Menu Mingguan Otomatis</span>

&#x20;                       </li>

&#x20;                       <li class="flex items-start gap-3 text-sm text-gray-700">

&#x20;                           <i data-lucide="check" class="w-4 h-4 text-emerald-500 shrink-0 mt-0.5"></i>

&#x20;                           <span>Diskon flat 15% di Vendor Mitra</span>

&#x20;                       </li>

&#x20;                       <li class="flex items-start gap-3 text-sm text-gray-700">

&#x20;                           <i data-lucide="check" class="w-4 h-4 text-emerald-500 shrink-0 mt-0.5"></i>

&#x20;                           <span>Akses VIP: Wellness Networking \& Fun Run</span>

&#x20;                       </li>

&#x20;                       <li class="flex items-start gap-3 text-sm text-gray-700">

&#x20;                           <i data-lucide="check" class="w-4 h-4 text-emerald-500 shrink-0 mt-0.5"></i>

&#x20;                           <span>Sesi Konsultasi Pendampingan Rutin Bulanan</span>

&#x20;                       </li>

&#x20;                       <li class="flex items-start gap-3 text-sm text-gray-700">

&#x20;                           <i data-lucide="check" class="w-4 h-4 text-emerald-500 shrink-0 mt-0.5"></i>

&#x20;                           <span>Kaos Jersey Starter Kit Vivve Eksklusif</span>

&#x20;                       </li>

&#x20;                   </ul>

&#x20;               </div>

&#x20;               

&#x20;               <button onclick="openConsultation('Vibe-Tribe Member')" class="w-full bg-brand-500 hover:bg-brand-600 text-white font-semibold py-3.5 rounded-xl mt-8 transition-colors shadow-lg shadow-brand-200">

&#x20;                   Gabung Komunitas

&#x20;               </button>

&#x20;           </div>



&#x20;           <!-- Elite Corporate Plan -->

&#x20;           <div class="bg-white rounded-\[32px] border border-brand-100 p-8 flex flex-col justify-between hover:border-brand-300 transition-all duration-300">

&#x20;               <div>

&#x20;                   <h4 class="text-lg font-bold text-gray-500 mb-2">Elite Wellness (B2B)</h4>

&#x20;                   <div class="flex items-baseline gap-1 mb-6">

&#x20;                       <span class="text-3xl font-bold text-wellness-text font-serif">Hubungi Kami</span>

&#x20;                   </div>

&#x20;                   <p class="text-sm text-gray-400 pb-6 border-b border-brand-50 mb-6">Paket lengkap korporasi untuk kesehatan dan produktivitas karyawan.</p>

&#x20;                   

&#x20;                   <ul class="space-y-4">

&#x20;                       <li class="flex items-center gap-3 text-sm text-gray-600">

&#x20;                           <i data-lucide="check" class="w-4 h-4 text-brand-400 shrink-0"></i>

&#x20;                           Seluruh Fitur Vibe-Tribe Member

&#x20;                       </li>

&#x20;                       <li class="flex items-center gap-3 text-sm text-gray-600">

&#x20;                           <i data-lucide="check" class="w-4 h-4 text-brand-400 shrink-0"></i>

&#x20;                           Sesi Seminar \& Konsultasi Nutrisi Kantor

&#x20;                       </li>

&#x20;                       <li class="flex items-center gap-3 text-sm text-gray-600">

&#x20;                           <i data-lucide="check" class="w-4 h-4 text-brand-400 shrink-0"></i>

&#x20;                           Private Event Fun Run untuk Perusahaan Anda

&#x20;                       </li>

&#x20;                       <li class="flex items-center gap-3 text-sm text-gray-600">

&#x20;                           <i data-lucide="check" class="w-4 h-4 text-brand-400 shrink-0"></i>

&#x20;                           Dokumentasi Profesional Eksklusif

&#x20;                       </li>

&#x20;                   </ul>

&#x20;               </div>

&#x20;               

&#x20;               <button onclick="openConsultation('Corporate Elite')" class="w-full bg-wellness-text text-white font-semibold py-3.5 rounded-xl mt-8 hover:bg-brand-600 transition-colors">

&#x20;                   Hubungi Kemitraan

&#x20;               </button>

&#x20;           </div>



&#x20;       </div>

&#x20;   </section>



&#x20;   <!-- INTERACTIVE TESTIMONIALS SLIDER -->

&#x20;   <section class="py-24 bg-\[#FFF5F6] border-y border-brand-100/40 relative z-10 overflow-hidden">

&#x20;       <div class="max-w-7xl mx-auto px-6 md:px-12">

&#x20;           

&#x20;           <div class="text-center max-w-2xl mx-auto mb-16">

&#x20;               <span class="text-xs font-bold text-brand-500 uppercase tracking-widest">Kisah Komunitas</span>

&#x20;               <h2 class="text-3xl md:text-5xl font-bold tracking-tight text-wellness-text mt-4">Apa Kata Vibe-Tribe?</h2>

&#x20;           </div>



&#x20;           <!-- Testimonial Slider Wrapper -->

&#x20;           <div class="relative max-w-4xl mx-auto">

&#x20;               <div class="overflow-hidden">

&#x20;                   <div id="testimonial-track" class="flex transition-transform duration-500 ease-out">

&#x20;                       

&#x20;                       <!-- Testimonial 1 -->

&#x20;                       <div class="w-full shrink-0 px-4">

&#x20;                           <div class="bg-white rounded-\[32px] border border-brand-100 p-8 md:p-12 shadow-sm text-center">

&#x20;                               <i data-lucide="quote" class="w-12 h-12 text-brand-200 mx-auto mb-6"></i>

&#x20;                               <p class="text-lg md:text-xl text-wellness-text italic leading-relaxed mb-8">

&#x20;                                   "Sebagai pengusaha muda di pusat kota Surabaya, mental saya sering terkuras habis. Sejak menggunakan Vivve, menu makan sehat harian saya otomatis terkelola tanpa pusing memilih. Acara Fun Run Sabtu pagi juga mempertemukan saya dengan partner bisnis baru!"

&#x20;                               </p>

&#x20;                               <div class="flex flex-col items-center">

&#x20;                                   <div class="w-16 h-16 rounded-full bg-brand-200 border-2 border-white shadow-md flex items-center justify-center font-bold text-brand-600 font-serif text-lg mb-3">AR</div>

&#x20;                                   <h5 class="font-bold text-wellness-text">Agam Rosi Lubis</h5>

&#x20;                                   <p class="text-xs text-brand-500">Entrepreneur \& Alumni UNAIR</p>

&#x20;                               </div>

&#x20;                           </div>

&#x20;                       </div>



&#x20;                       <!-- Testimonial 2 -->

&#x20;                       <div class="w-full shrink-0 px-4">

&#x20;                           <div class="bg-white rounded-\[32px] border border-brand-100 p-8 md:p-12 shadow-sm text-center">

&#x20;                               <i data-lucide="quote" class="w-12 h-12 text-brand-200 mx-auto mb-6"></i>

&#x20;                               <p class="text-lg md:text-xl text-wellness-text italic leading-relaxed mb-8">

&#x20;                                   "Sebelumnya saya selalu kesulitan menjaga konsistensi olahraga. Di Vivve, adanya konsep High-Touch lewat komunitas aktif membuat saya merasa dipertanggungjawabkan secara sosial dengan cara yang sangat asyik dan prestisius."

&#x20;                               </p>

&#x20;                               <div class="flex flex-col items-center">

&#x20;                                   <div class="w-16 h-16 rounded-full bg-brand-200 border-2 border-white shadow-md flex items-center justify-center font-bold text-brand-600 font-serif text-lg mb-3">MS</div>

&#x20;                                   <h5 class="font-bold text-wellness-text">Michael S.</h5>

&#x20;                                   <p class="text-xs text-brand-500">Senior Creative Lead</p>

&#x20;                               </div>

&#x20;                           </div>

&#x20;                       </div>



&#x20;                       <!-- Testimonial 3 -->

&#x20;                       <div class="w-full shrink-0 px-4">

&#x20;                           <div class="bg-white rounded-\[32px] border border-brand-100 p-8 md:p-12 shadow-sm text-center">

&#x20;                               <i data-lucide="quote" class="w-12 h-12 text-brand-200 mx-auto mb-6"></i>

&#x20;                               <p class="text-lg md:text-xl text-wellness-text italic leading-relaxed mb-8">

&#x20;                                   "Keuntungan yang sangat terasa adalah potongan harga mitra flat di platform katering andalan dan gym langganan saya. Uang membership terasa kembali berlipat ganda dari penghematan harian ini."

&#x20;                               </p>

&#x20;                               <div class="flex flex-col items-center">

&#x20;                                   <div class="w-16 h-16 rounded-full bg-brand-200 border-2 border-white shadow-md flex items-center justify-center font-bold text-brand-600 font-serif text-lg mb-3">KD</div>

&#x20;                                   <h5 class="font-bold text-wellness-text">Karina Devi</h5>

&#x20;                                   <p class="text-xs text-brand-500">Investment Associate</p>

&#x20;                               </div>

&#x20;                           </div>

&#x20;                       </div>



&#x20;                   </div>

&#x20;               </div>



&#x20;               <!-- Navigation dots -->

&#x20;               <div class="flex justify-center gap-2.5 mt-8">

&#x20;                   <button onclick="setTestimonial(0)" class="testimonial-dot w-2.5 h-2.5 rounded-full bg-brand-400 transition-all"></button>

&#x20;                   <button onclick="setTestimonial(1)" class="testimonial-dot w-2.5 h-2.5 rounded-full bg-brand-200 transition-all"></button>

&#x20;                   <button onclick="setTestimonial(2)" class="testimonial-dot w-2.5 h-2.5 rounded-full bg-brand-200 transition-all"></button>

&#x20;               </div>

&#x20;           </div>



&#x20;       </div>

&#x20;   </section>



&#x20;   <!-- ACCORDION FAQ SECTION -->

&#x20;   <section id="faq" class="py-24 max-w-3xl mx-auto px-6 relative z-10">

&#x20;       <div class="text-center mb-16">

&#x20;           <span class="text-xs font-bold text-brand-500 uppercase tracking-widest bg-brand-100 px-3.5 py-1.5 rounded-full">FAQ</span>

&#x20;           <h2 class="text-2xl md:text-3xl font-bold tracking-tight text-wellness-text mt-6">Pertanyaan Populer</h2>

&#x20;       </div>



&#x20;       <div class="bg-white rounded-\[32px] border border-brand-200/50 p-6 md:p-8 shadow-sm divide-y divide-brand-100/60">

&#x20;           

&#x20;           <!-- FAQ 1 -->

&#x20;           <div class="faq-item py-6 first:pt-0 last:pb-0">

&#x20;               <button onclick="toggleFAQ(this)" class="w-full flex justify-between items-center text-left focus:outline-none group">

&#x20;                   <span class="font-bold text-base md:text-lg text-wellness-text group-hover:text-brand-500 transition-colors">Bagaimana model bisnis Asset-Light Vivve berjalan?</span>

&#x20;                   <i data-lucide="chevron-down" class="w-5 h-5 text-gray-400 shrink-0 transition-transform duration-300"></i>

&#x20;               </button>

&#x20;               <div class="faq-answer max-h-0 overflow-hidden opacity-0 transition-all duration-300 ease-out">

&#x20;                   <p class="text-gray-500 text-sm leading-relaxed pt-4">

&#x20;                       Sebagai platform Asset-Light, Vivve Indonesia tidak memproduksi makanan secara fisik ataupun memiliki gedung gym sendiri. Kami fokus membagikan nilai kurasi cerdas, menyatukan seluruh infrastruktur wellness pihak ketiga yang telah teruji kualitas rasanya, dan menyalurkan langsung diskon eksklusif bagi anggota kami.

&#x20;                   </p>

&#x20;               </div>

&#x20;           </div>



&#x20;           <!-- FAQ 2 -->

&#x20;           <div class="faq-item py-6 last:pb-0">

&#x20;               <button onclick="toggleFAQ(this)" class="w-full flex justify-between items-center text-left focus:outline-none group">

&#x20;                   <span class="font-bold text-base md:text-lg text-wellness-text group-hover:text-brand-500 transition-colors">Bagaimana AI menyusun menu kalibrasi nutrisi personal saya?</span>

&#x20;                   <i data-lucide="chevron-down" class="w-5 h-5 text-gray-400 shrink-0 transition-transform duration-300"></i>

&#x20;               </button>

&#x20;               <div class="faq-answer max-h-0 overflow-hidden opacity-0 transition-all duration-300 ease-out">

&#x20;                   <p class="text-gray-500 text-sm leading-relaxed pt-4">

&#x20;                       Mesin AI kami menganalisis tingkat aktivitas harian, tujuan kesehatan Anda (seperti manajemen stress atau defisit kalori), serta preferensi makanan. Selanjutnya, sistem mencocokkannya dengan menu harian terdekat yang ditawarkan katering lokal mitra tepercaya, sehingga Anda mendapatkan menu spesifik yang siap dipesan langsung.

&#x20;                   </p>

&#x20;               </div>

&#x20;           </div>



&#x20;           <!-- FAQ 3 -->

&#x20;           <div class="faq-item py-6 last:pb-0">

&#x20;               <button onclick="toggleFAQ(this)" class="w-full flex justify-between items-center text-left focus:outline-none group">

&#x20;                   <span class="font-bold text-base md:text-lg text-wellness-text group-hover:text-brand-500 transition-colors">Di mana saja event komunitas offline Vivve diadakan?</span>

&#x20;                   <i data-lucide="chevron-down" class="w-5 h-5 text-gray-400 shrink-0 transition-transform duration-300"></i>

&#x20;               </button>

&#x20;               <div class="faq-answer max-h-0 overflow-hidden opacity-0 transition-all duration-300 ease-out">

&#x20;                   <p class="text-gray-500 text-sm leading-relaxed pt-4">

&#x20;                       Saat ini kami memusatkan kegiatan rutin fisik di ruang publik ikonik Surabaya, seperti Car Free Day (CFD) Jalan Darmo, Jalan Tunjungan, Lapangan KONI Surabaya, dan beberapa premium lounge eksklusif mitra kami untuk agenda networking.

&#x20;                   </p>

&#x20;               </div>

&#x20;           </div>



&#x20;           <!-- FAQ 4 -->

&#x20;           <div class="faq-item py-6 last:pb-0">

&#x20;               <button onclick="toggleFAQ(this)" class="w-full flex justify-between items-center text-left focus:outline-none group">

&#x20;                   <span class="font-bold text-base md:text-lg text-wellness-text group-hover:text-brand-500 transition-colors">Mengapa ada penekanan pada referensi Scopus di proposal Vivve?</span>

&#x20;                   <i data-lucide="chevron-down" class="w-5 h-5 text-gray-400 shrink-0 transition-transform duration-300"></i>

&#x20;               </button>

&#x20;               <div class="faq-answer max-h-0 overflow-hidden opacity-0 transition-all duration-300 ease-out">

&#x20;                   <p class="text-gray-500 text-sm leading-relaxed pt-4">

&#x20;                       Karena kami berkomitmen memberikan konten edukasi kesehatan yang tepercaya dan saintifik. Seluruh asupan nutrisi, resep kalori, dan rekomendasi aktivitas dari platform digital kami telah divalidasi melalui riset kajian jurnal ilmiah internasional terindeks Scopus beserta referensi aslinya.

&#x20;                   </p>

&#x20;               </div>

&#x20;           </div>



&#x20;       </div>

&#x20;   </section>



&#x20;   <!-- PREMIUM CONTACT \& INTEGRATIONS SECTION -->

&#x20;   <section class="py-24 bg-\[#FFFBFB] border-t border-brand-100/40 relative z-10">

&#x20;       <div class="max-w-7xl mx-auto px-6 md:px-12 grid grid-cols-1 lg:grid-cols-12 gap-16">

&#x20;           

&#x20;           <!-- Contact Info -->

&#x20;           <div class="lg:col-span-5 flex flex-col gap-6">

&#x20;               <span class="text-xs font-bold text-brand-500 uppercase tracking-widest">Hubungi Kami</span>

&#x20;               <h3 class="text-3xl md:text-4xl font-bold tracking-tight text-wellness-text leading-snug">

&#x20;                   Hubungkan Gaya Hidup Anda Hari Ini

&#x20;               </h3>

&#x20;               <p class="text-gray-500 leading-relaxed text-sm">

&#x20;                   Tim arsitek kami siap membantu mengalibrasi target kebugaran Anda. Jalin kolaborasi langsung melalui kanal WhatsApp atau media sosial kami.

&#x20;               </p>



&#x20;               <div class="flex flex-col gap-4 mt-4">

&#x20;                   <a href="https://wa.me/628123456789" target="\_blank" class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-brand-100 hover:border-brand-300 transition-colors">

&#x20;                       <div class="p-3 bg-brand-50 text-brand-500 rounded-xl">

&#x20;                           <i data-lucide="phone" class="w-5 h-5"></i>

&#x20;                       </div>

&#x20;                       <div>

&#x20;                           <span class="text-\[10px] text-gray-400 font-bold uppercase block">WhatsApp Consultation</span>

&#x20;                           <span class="text-sm font-bold text-wellness-text">+62 812-3456-789</span>

&#x20;                       </div>

&#x20;                   </a>



&#x20;                   <a href="https://instagram.com" target="\_blank" class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-brand-100 hover:border-brand-300 transition-colors">

&#x20;                       <div class="p-3 bg-brand-50 text-brand-500 rounded-xl">

&#x20;                           <i data-lucide="instagram" class="w-5 h-5"></i>

&#x20;                       </div>

&#x20;                       <div>

&#x20;                           <span class="text-\[10px] text-gray-400 font-bold uppercase block">Official Instagram</span>

&#x20;                           <span class="text-sm font-bold text-wellness-text">@vivve\_indonesia.base44</span>

&#x20;                       </div>

&#x20;                   </a>

&#x20;               </div>

&#x20;           </div>



&#x20;           <!-- Email \& Newsletter Registration Form -->

&#x20;           <div class="lg:col-span-7">

&#x20;               <div class="bg-white rounded-\[32px] border border-brand-200/50 p-8 shadow-sm">

&#x20;                   <h4 class="text-xl font-bold text-wellness-text mb-2">Berlangganan Newsletter \& Edukasi Jurnal</h4>

&#x20;                   <p class="text-gray-500 text-sm mb-6">Dapatkan intisari rekomendasi nutrisi berbasis Scopus dan info promo katering langsung ke email Anda.</p>

&#x20;                   

&#x20;                   <form id="contact-form" onsubmit="handleFormSubmit(event)" class="space-y-4">

&#x20;                       <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">

&#x20;                           <div>

&#x20;                               <label class="block text-xs font-bold text-gray-500 uppercase mb-2">Nama Lengkap</label>

&#x20;                               <input type="text" required placeholder="Agam Lubis" class="w-full px-4 py-3 rounded-xl bg-brand-50/40 border border-brand-100 focus:outline-none focus:border-brand-300 text-sm text-wellness-text">

&#x20;                           </div>

&#x20;                           <div>

&#x20;                               <label class="block text-xs font-bold text-gray-500 uppercase mb-2">Alamat Email</label>

&#x20;                               <input type="email" required placeholder="name@domain.com" class="w-full px-4 py-3 rounded-xl bg-brand-50/40 border border-brand-100 focus:outline-none focus:border-brand-300 text-sm text-wellness-text">

&#x20;                           </div>

&#x20;                       </div>

&#x20;                       <div>

&#x20;                           <label class="block text-xs font-bold text-gray-500 uppercase mb-2">Tujuan Utama Sehat Anda</label>

&#x20;                           <select class="w-full px-4 py-3 rounded-xl bg-brand-50/40 border border-brand-100 focus:outline-none focus:border-brand-300 text-sm text-gray-600">

&#x20;                               <option>Mengurangi Decision Fatigue Makan Siang</option>

&#x20;                               <option>Mencari Komunitas Lari / Yoga di Surabaya</option>

&#x20;                               <option>Kerjasama Kemitraan (B2B)</option>

&#x20;                           </select>

&#x20;                       </div>

&#x20;                       <button type="submit" class="w-full bg-wellness-text hover:bg-brand-600 text-white font-bold py-3.5 rounded-xl transition-colors text-sm">

&#x20;                           Kirim \& Berlangganan Sekarang

&#x20;                       </button>

&#x20;                   </form>

&#x20;               </div>

&#x20;           </div>



&#x20;       </div>

&#x20;   </section>



&#x20;   <!-- LUXURY FINAL CTA SECTION -->

&#x20;   <section class="py-24 px-6 relative z-10 overflow-hidden">

&#x20;       <div class="max-w-5xl mx-auto bg-gradient-to-br from-wellness-text to-brand-950 rounded-\[40px] p-8 md:p-20 text-center relative shadow-2xl">

&#x20;           <!-- Background lights decoration inside box -->

&#x20;           <div class="absolute inset-0 bg-gradient-to-tr from-brand-600/20 to-transparent pointer-events-none"></div>

&#x20;           <div class="absolute bottom-0 right-1/4 w-80 h-80 bg-brand-400/10 rounded-full blur-\[80px] pointer-events-none"></div>



&#x20;           <div class="relative z-10 max-w-2xl mx-auto">

&#x20;               <span class="text-xs font-bold text-brand-300 uppercase tracking-widest">Awali Perubahan Sekarang</span>

&#x20;               <h2 class="text-4xl md:text-6xl font-bold tracking-tight text-white font-serif mt-6 mb-8 leading-tight">

&#x20;                   Gaya hidup tersehat Anda menanti.

&#x20;               </h2>

&#x20;               <p class="text-gray-300 text-base md:text-lg mb-10 leading-relaxed">

&#x20;                   Bergabunglah bersama keluarga besar Vibe-Tribe. Mari kita nikmati setiap kemudahan teknologi cerdas, seraya menguatkan jalinan ikatan emosional sejati.

&#x20;               </p>

&#x20;               <button onclick="scrollToSection('ai-calibration')" class="bg-brand-400 hover:bg-brand-500 hover:scale-105 text-white font-bold px-10 py-4.5 rounded-full shadow-xl shadow-brand-950/40 transition-all text-sm uppercase tracking-wider">

&#x20;                   Dapatkan AI Blueprint Gratis Anda

&#x20;               </button>

&#x20;           </div>

&#x20;       </div>

&#x20;   </section>



&#x20;   <!-- FLOATING FIXED WHATSAPP CTA -->

&#x20;   <div class="fixed bottom-6 left-6 z-40">

&#x20;       <a href="https://wa.me/628123456789?text=Halo%20Vivve%20Indonesia,%20saya%20tertarik%20konsultasi%20wellness%20gratis" target="\_blank" class="flex items-center gap-3 bg-white border border-brand-200 px-4 py-3.5 rounded-full shadow-xl hover:shadow-2xl hover:scale-105 transition-all text-sm font-bold text-wellness-text group">

&#x20;           <span class="flex h-3 w-3 relative">

&#x20;               <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>

&#x20;               <span class="relative inline-flex rounded-full h-3 w-3 bg-emerald-500"></span>

&#x20;           </span>

&#x20;           <span>Konsultasi WA</span>

&#x20;           <div class="bg-emerald-500 text-white p-2 rounded-full">

&#x20;               <i data-lucide="phone-call" class="w-4 h-4"></i>

&#x20;           </div>

&#x20;       </a>

&#x20;   </div>



&#x20;   <!-- RSVP EVENT MODAL (INTEGRATED INTERACTIVE COMPONENT) -->

&#x20;   <div id="event-modal" class="fixed inset-0 bg-black/50 backdrop-blur-sm z-50 flex items-center justify-center p-6 opacity-0 pointer-events-none transition-opacity duration-300">

&#x20;       <div class="bg-white rounded-\[32px] max-w-md w-full p-8 border border-brand-100 shadow-2xl relative transform scale-95 transition-transform duration-300">

&#x20;           <button onclick="hideEventModal()" class="absolute top-6 right-6 text-gray-400 hover:text-wellness-text">

&#x20;               <i data-lucide="x" class="w-6 h-6"></i>

&#x20;           </button>

&#x20;           

&#x20;           <h4 class="text-xl font-bold text-wellness-text mb-2">RSVP Acara Komunitas</h4>

&#x20;           <p id="modal-event-subtitle" class="text-sm text-gray-500 mb-6">Lengkapi data Anda untuk mendapatkan barcode akses masuk ke ruang publik event.</p>

&#x20;           

&#x20;           <form onsubmit="handleModalSubmit(event)" class="space-y-4">

&#x20;               <div>

&#x20;                   <label class="block text-xs font-bold text-gray-500 uppercase mb-2">Nama Acara</label>

&#x20;                   <input id="modal-event-name" type="text" readonly class="w-full px-4 py-3 rounded-xl bg-brand-50 border border-brand-100 text-sm font-bold text-brand-600 focus:outline-none">

&#x20;               </div>

&#x20;               <div>

&#x20;                   <label class="block text-xs font-bold text-gray-500 uppercase mb-2">Nama Anda</label>

&#x20;                   <input type="text" required placeholder="Agam Lubis" class="w-full px-4 py-3 rounded-xl bg-brand-50/40 border border-brand-100 focus:outline-none focus:border-brand-300 text-sm text-wellness-text">

&#x20;               </div>

&#x20;               <div>

&#x20;                   <label class="block text-xs font-bold text-gray-500 uppercase mb-2">Nomor HP / WhatsApp</label>

&#x20;                   <input type="text" required placeholder="08123456789" class="w-full px-4 py-3 rounded-xl bg-brand-50/40 border border-brand-100 focus:outline-none focus:border-brand-300 text-sm text-wellness-text">

&#x20;               </div>

&#x20;               <button type="submit" class="w-full bg-brand-500 hover:bg-brand-600 text-white font-bold py-3.5 rounded-xl transition-colors text-sm mt-2">

&#x20;                   Klaim Tiket Masuk Eksklusif

&#x20;               </button>

&#x20;           </form>

&#x20;       </div>

&#x20;   </div>



&#x20;   <!-- PREMIUM FOOTER -->

&#x20;   <footer class="bg-wellness-bg border-t border-brand-100/40 pt-20 pb-12 px-6">

&#x20;       <div class="max-w-7xl mx-auto">

&#x20;           <div class="grid grid-cols-1 md:grid-cols-5 gap-12 mb-16">

&#x20;               

&#x20;               <!-- Brand Meta -->

&#x20;               <div class="md:col-span-2 flex flex-col gap-6">

&#x20;                   <a href="#" class="flex items-center gap-2.5">

&#x20;                       <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-brand-400 to-brand-300 flex items-center justify-center shadow-md">

&#x20;                           <svg class="w-5 h-5 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">

&#x20;                               <path stroke-linecap="round" stroke-linejoin="round" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" />

&#x20;                           </svg>

&#x20;                       </div>

&#x20;                       <div class="flex flex-col">

&#x20;                           <span class="font-bold text-xl tracking-tight text-wellness-text">Vivve</span>

&#x20;                           <span class="text-\[9px] font-semibold tracking-widest text-brand-500 uppercase">Indonesia</span>

&#x20;                       </div>

&#x20;                   </a>

&#x20;                   <p class="text-gray-500 text-sm leading-relaxed max-w-sm">

&#x20;                       Social-Wellness Startup inovatif yang menyelaraskan kurasi nutrisi sehat (High-Tech) dengan ekosistem kebersamaan sosial (High-Touch). Dirancang untuk efisiensi gaya hidup profesional urban di pusat kota besar.

&#x20;                   </p>

&#x20;               </div>



&#x20;               <!-- Column 1 -->

&#x20;               <div>

&#x20;                   <h5 class="text-xs font-bold text-wellness-text uppercase tracking-widest mb-6">Tiga Pilar</h5>

&#x20;                   <ul class="space-y-4 text-sm text-gray-500">

&#x20;                       <li><a href="#about" class="hover:text-brand-500 transition-colors">The Brain (Digital)</a></li>

&#x20;                       <li><a href="#about" class="hover:text-brand-500 transition-colors">The Soul (Komunitas)</a></li>

&#x20;                       <li><a href="#about" class="hover:text-brand-500 transition-colors">The Ecosystem</a></li>

&#x20;                   </ul>

&#x20;               </div>



&#x20;               <!-- Column 2 -->

&#x20;               <div>

&#x20;                   <h5 class="text-xs font-bold text-wellness-text uppercase tracking-widest mb-6">Aktivitas</h5>

&#x20;                   <ul class="space-y-4 text-sm text-gray-500">

&#x20;                       <li><a href="#community" class="hover:text-brand-500 transition-colors">Saturday Fun Run</a></li>

&#x20;                       <li><a href="#community" class="hover:text-brand-500 transition-colors">Sunday Yoga in Park</a></li>

&#x20;                       <li><a href="#community" class="hover:text-brand-500 transition-colors">Wellness Networking</a></li>

&#x20;                   </ul>

&#x20;               </div>



&#x20;               <!-- Column 3 -->

&#x20;               <div>

&#x20;                   <h5 class="text-xs font-bold text-wellness-text uppercase tracking-widest mb-6">Inisiatif</h5>

&#x20;                   <ul class="space-y-4 text-sm text-gray-500">

&#x20;                       <li><a href="#" class="hover:text-brand-500 transition-colors">Airlangga Entrepreneur</a></li>

&#x20;                       <li><a href="#" class="hover:text-brand-500 transition-colors">Kemitraan Vendor</a></li>

&#x20;                       <li><a href="#" class="hover:text-brand-500 transition-colors">Jurnal Scopus Referensi</a></li>

&#x20;                   </ul>

&#x20;               </div>



&#x20;           </div>



&#x20;           <!-- Bottom Footnote -->

&#x20;           <div class="pt-8 border-t border-brand-100/40 flex flex-col sm:flex-row justify-between items-center gap-4 text-xs text-gray-400">

&#x20;               <p>© 2026 Vivve Indonesia (Airlangga Young Entrepreneur Program). Seluruh Hak Cipta Dilindungi.</p>

&#x20;               <div class="flex gap-6">

&#x20;                   <a href="https://instagram.com" target="\_blank" class="hover:text-brand-500">Instagram</a>

&#x20;                   <a href="https://whatsapp.com" target="\_blank" class="hover:text-brand-500">WhatsApp</a>

&#x20;                   <a href="#" class="hover:text-brand-500">Kebijakan Privasi</a>

&#x20;               </div>

&#x20;           </div>

&#x20;       </div>

&#x20;   </footer>



&#x20;   <!-- INTERACTIVE JAVASCRIPT \& STATE MANAGEMENT -->

&#x20;   <script>

&#x20;       // Init Lucide Icons

&#x20;       lucide.createIcons();



&#x20;       // Cursor glow tracking logic

&#x20;       const glowContainer = document.getElementById('glow-container');

&#x20;       document.addEventListener('mousemove', (e) => {

&#x20;           glowContainer.style.setProperty('--x', e.clientX + 'px');

&#x20;           glowContainer.style.setProperty('--y', e.clientY + 'px');

&#x20;       });



&#x20;       // Navigation scroll background modification

&#x20;       const navbar = document.getElementById('navbar');

&#x20;       window.addEventListener('scroll', () => {

&#x20;           if (window.scrollY > 40) {

&#x20;               navbar.classList.add('bg-white/85', 'premium-blur', 'shadow-sm', 'border-brand-100/30', 'py-4');

&#x20;               navbar.classList.remove('py-6', 'border-transparent');

&#x20;           } else {

&#x20;               navbar.classList.remove('bg-white/85', 'premium-blur', 'shadow-sm', 'border-brand-100/30', 'py-4');

&#x20;               navbar.classList.add('py-6', 'border-transparent');

&#x20;           }

&#x20;       });



&#x20;       // Scroll helper function

&#x20;       function scrollToSection(id) {

&#x20;           const section = document.getElementById(id);

&#x20;           if (section) {

&#x20;               section.scrollIntoView({ behavior: 'smooth' });

&#x20;           }

&#x20;       }



&#x20;       // Mobile drawer toggles

&#x20;       const mobileToggle = document.getElementById('mobile-toggle');

&#x20;       const mobileClose = document.getElementById('mobile-close');

&#x20;       const mobileDrawer = document.getElementById('mobile-drawer');



&#x20;       mobileToggle.addEventListener('click', () => {

&#x20;           mobileDrawer.classList.remove('opacity-0', 'pointer-events-none');

&#x20;           mobileDrawer.querySelector('div').classList.remove('translate-x-full');

&#x20;       });



&#x20;       function closeMobileDrawer() {

&#x20;           mobileDrawer.classList.add('opacity-0', 'pointer-events-none');

&#x20;           mobileDrawer.querySelector('div').classList.add('translate-x-full');

&#x20;       }



&#x20;       mobileClose.addEventListener('click', closeMobileDrawer);

&#x20;       mobileDrawer.addEventListener('click', (e) => {

&#x20;           if (e.target === mobileDrawer) closeMobileDrawer();

&#x20;       });



&#x20;       // Live Hero Mockup interaction

&#x20;       const mockFoods = \[

&#x20;           { name: "Salmon Mentai Clean Prep", kcal: 420 },

&#x20;           { name: "Smashed Avocado Chicken Rice", kcal: 450 },

&#x20;           { name: "Tenderloin Beetroot Salad", kcal: 380 },

&#x20;           { name: "Tempeh Almond Nut Blend Bowl", kcal: 340 }

&#x20;       ];

&#x20;       let currentFoodIndex = 0;

&#x20;       function changeMockupFood() {

&#x20;           currentFoodIndex = (currentFoodIndex + 1) % mockFoods.length;

&#x20;           const food = mockFoods\[currentFoodIndex];

&#x20;           const nameEl = document.getElementById('hero-food-name');

&#x20;           nameEl.classList.add('opacity-0');

&#x20;           setTimeout(() => {

&#x20;               nameEl.innerHTML = food.name;

&#x20;               nameEl.nextElementSibling.innerHTML = `<span class="flex items-center gap-1"><i data-lucide="flame" class="w-3.5 h-3.5 text-brand-400"></i> ${food.kcal} Kcal</span><span class="flex items-center gap-1"><i data-lucide="map-pin" class="w-3.5 h-3.5 text-brand-400"></i> Surabaya Pusat</span>`;

&#x20;               lucide.createIcons();

&#x20;               nameEl.classList.remove('opacity-0');

&#x20;           }, 200);

&#x20;           showToast('Memetakan katering sehat terdekat baru!');

&#x20;       }



&#x20;       // Dynamic pricing model logic

&#x20;       let currentBilling = 'monthly';

&#x20;       const priceTribe = document.getElementById('price-tribe');

&#x20;       function toggleBilling(period) {

&#x20;           currentBilling = period;

&#x20;           const btnMonthly = document.getElementById('billing-monthly');

&#x20;           const btnYearly = document.getElementById('billing-yearly');

&#x20;           

&#x20;           if (period === 'monthly') {

&#x20;               btnMonthly.classList.add('bg-white', 'text-wellness-text', 'shadow-sm');

&#x20;               btnMonthly.classList.remove('text-gray-500');

&#x20;               btnYearly.classList.remove('bg-white', 'text-wellness-text', 'shadow-sm');

&#x20;               btnYearly.classList.add('text-gray-500');

&#x20;               priceTribe.innerHTML = "Rp 199k";

&#x20;           } else {

&#x20;               btnYearly.classList.add('bg-white', 'text-wellness-text', 'shadow-sm');

&#x20;               btnYearly.classList.remove('text-gray-500');

&#x20;               btnMonthly.classList.remove('bg-white', 'text-wellness-text', 'shadow-sm');

&#x20;               btnMonthly.classList.add('text-gray-500');

&#x20;               priceTribe.innerHTML = "Rp 169k";

&#x20;           }

&#x20;           showToast(`Billing period diubah ke ${period}!`);

&#x20;       }



&#x20;       // Testimonial slider logic

&#x20;       const track = document.getElementById('testimonial-track');

&#x20;       const dots = document.querySelectorAll('.testimonial-dot');

&#x20;       function setTestimonial(index) {

&#x20;           track.style.transform = `translateX(-${index \* 100}%)`;

&#x20;           dots.forEach((dot, idx) => {

&#x20;               if (idx === index) {

&#x20;                   dot.classList.add('bg-brand-400');

&#x20;                   dot.classList.remove('bg-brand-200');

&#x20;               } else {

&#x20;                   dot.classList.remove('bg-brand-400');

&#x20;                   dot.classList.add('bg-brand-200');

&#x20;               }

&#x20;           });

&#x20;       }



&#x20;       // Accordion FAQ toggle

&#x20;       function toggleFAQ(element) {

&#x20;           const container = element.nextElementSibling;

&#x20;           const icon = element.querySelector('i');

&#x20;           

&#x20;           if (container.style.maxHeight === '0px' || !container.style.maxHeight) {

&#x20;               container.style.maxHeight = container.scrollHeight + 'px';

&#x20;               container.style.opacity = '1';

&#x20;               icon.style.transform = 'rotate(180deg)';

&#x20;           } else {

&#x20;               container.style.maxHeight = '0px';

&#x20;               container.style.opacity = '0';

&#x20;               icon.style.transform = 'rotate(0deg)';

&#x20;           }

&#x20;       }



&#x20;       // WhatsApp direct link generator

&#x20;       function openConsultation(tier = "") {

&#x20;           let message = "Halo Vivve Indonesia! Saya berminat konsultasi wellness gratis.";

&#x20;           if (tier) {

&#x20;               message = `Halo Vivve Indonesia! Saya ingin mendaftar keanggotaan paket \*${tier}\*.`;

&#x20;           }

&#x20;           window.open(`https://wa.me/628123456789?text=${encodeURIComponent(message)}`, '\_blank');

&#x20;       }



&#x20;       // Custom Toast Notification trigger

&#x20;       function showToast(message) {

&#x20;           const toast = document.getElementById('toast-box');

&#x20;           document.getElementById('toast-message').innerText = message;

&#x20;           toast.classList.remove('translate-y-20', 'opacity-0');

&#x20;           toast.classList.add('translate-y-0', 'opacity-100');

&#x20;           

&#x20;           setTimeout(() => {

&#x20;               toast.classList.add('translate-y-20', 'opacity-0');

&#x20;               toast.classList.remove('translate-y-0', 'opacity-100');

&#x20;           }, 3000);

&#x20;       }



&#x20;       // RSVP Modal controllers

&#x20;       const eventModal = document.getElementById('event-modal');

&#x20;       function showJoinEventModal(eventName = "Wellness Event") {

&#x20;           document.getElementById('modal-event-name').value = eventName;

&#x20;           eventModal.classList.remove('opacity-0', 'pointer-events-none');

&#x20;           eventModal.querySelector('div').classList.remove('scale-95');

&#x20;       }

&#x20;       function hideEventModal() {

&#x20;           eventModal.classList.add('opacity-0', 'pointer-events-none');

&#x20;           eventModal.querySelector('div').classList.add('scale-95');

&#x20;       }

&#x20;       function handleModalSubmit(e) {

&#x20;           e.preventDefault();

&#x20;           hideEventModal();

&#x20;           showToast('Pendaftaran RSVP Berhasil! Kami kirim barcode akses via WA.');

&#x20;       }



&#x20;       // AI Survey Interactive Engine Logic

&#x20;       let surveyState = {

&#x20;           activity: "",

&#x20;           goal: ""

&#x20;       };



&#x20;       function selectActivity(activityVal) {

&#x20;           surveyState.activity = activityVal;

&#x20;           document.getElementById('survey-step-1').classList.add('hidden');

&#x20;           document.getElementById('survey-step-2').classList.remove('hidden');

&#x20;           showToast('Aktivitas harian disimpan!');

&#x20;       }



&#x20;       function selectGoal(goalVal) {

&#x20;           surveyState.goal = goalVal;

&#x20;           document.getElementById('survey-step-2').classList.add('hidden');

&#x20;           document.getElementById('survey-loading').classList.remove('hidden');



&#x20;           // Simulating AI computation

&#x20;           setTimeout(() => {

&#x20;               document.getElementById('survey-loading').classList.add('hidden');

&#x20;               document.getElementById('survey-results').classList.remove('hidden');

&#x20;               calculateResults();

&#x20;           }, 1800);

&#x20;       }



&#x20;       function calculateResults() {

&#x20;           let calories = "2,100 Kcal";

&#x20;           let macro = "50% C / 30% P / 20% F";

&#x20;           let meal = "Organic Salad Bowl \& Grilled Salmon";

&#x20;           let tribe = "Saturday Fun Run (Tunjungan)";



&#x20;           if (surveyState.activity.includes('Sangat Padat')) {

&#x20;               calories = "1,900 Kcal (Anti Fatigue Mode)";

&#x20;               meal = "Prepped Wagyu Bowl \& Beetroot Salad";

&#x20;           } else if (surveyState.activity.includes('Sangat Aktif')) {

&#x20;               calories = "2,600 Kcal (High Protein)";

&#x20;               meal = "Chicken breast breast double mix brown rice";

&#x20;               tribe = "Wellness Networking \& HIIT Training";

&#x20;           }



&#x20;           if (surveyState.goal.includes('Berat Badan')) {

&#x20;               calories = "1,650 Kcal (Defisit)";

&#x20;               meal = "Tenderloin Clean Salad \& Almond Seeds";

&#x20;           } else if (surveyState.goal.includes('Stress')) {

&#x20;               meal = "Salmon Herbs \& Avocado Superfood";

&#x20;               tribe = "Sunday Yoga in the Park (Meditation)";

&#x20;           }



&#x20;           document.getElementById('res-calories').innerText = calories;

&#x20;           document.getElementById('res-macro').innerText = macro;

&#x20;           document.getElementById('res-recommended-meal').innerText = meal;

&#x20;           document.getElementById('res-tribe').innerText = tribe;

&#x20;           

&#x20;           showToast('AI Blueprint sukses dihitung!');

&#x20;       }



&#x20;       function resetSurvey() {

&#x20;           surveyState = { activity: "", goal: "" };

&#x20;           document.getElementById('survey-results').classList.add('hidden');

&#x20;           document.getElementById('survey-step-1').classList.remove('hidden');

&#x20;       }



&#x20;       function handleFormSubmit(e) {

&#x20;           e.preventDefault();

&#x20;           showToast('Berhasil terdaftar ke newsletter ilmiah Vivve!');

&#x20;           e.target.reset();

&#x20;       }

&#x20;   </script>

</body>

</html>

