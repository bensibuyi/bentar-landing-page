<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bentar — Bushbuckridge: Hile Kaya EP</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Manrope:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400..900;1,400..900&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        'sans': ['Manrope', 'sans-serif'],
                        'display': ['Space Grotesk', 'sans-serif'],
                        'serif': ['Playfair Display', 'serif'],
                    },
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #050505;
            font-family: 'Manrope', sans-serif;
        }
        
        .font-display { font-family: 'Space Grotesk', sans-serif; }
        .font-serif { font-family: 'Playfair Display', serif; }
        
        .noise-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1000;
            opacity: 0.04;
        }
        
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(30px); filter: blur(4px); }
            to { opacity: 1; transform: translateY(0); filter: blur(0); }
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(2deg); }
        }
        
        @keyframes pulse-glow {
            0%, 100% { opacity: 0.3; transform: scale(1); }
            50% { opacity: 0.6; transform: scale(1.1); }
        }
        
        @keyframes orbit {
            0% { transform: rotate(0deg) translateX(150px) rotate(0deg); }
            100% { transform: rotate(360deg) translateX(150px) rotate(-360deg); }
        }
        
        .animate-fade-in-up { animation: fadeInUp 0.8s ease-out forwards; }
        .animate-float { animation: float 6s ease-in-out infinite; }
        .animate-pulse-glow { animation: pulse-glow 4s ease-in-out infinite; }
        .animate-orbit { animation: orbit 20s linear infinite; }
        
        .delay-100 { animation-delay: 0.1s; opacity: 0; }
        .delay-200 { animation-delay: 0.2s; opacity: 0; }
        .delay-300 { animation-delay: 0.3s; opacity: 0; }
        .delay-400 { animation-delay: 0.4s; opacity: 0; }
        .delay-500 { animation-delay: 0.5s; opacity: 0; }
        .delay-600 { animation-delay: 0.6s; opacity: 0; }
        
        .stream-btn {
            position: relative;
            overflow: hidden;
            transition: all 0.4s ease;
        }
        
        .stream-btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.1), transparent);
            transition: left 0.5s ease;
        }
        
        .stream-btn:hover::before { left: 100%; }
        .stream-btn:hover { transform: scale(1.05); box-shadow: 0 0 40px -10px rgba(34, 197, 94, 0.4); }
        
        .album-cover { transition: all 0.6s ease; }
        .album-cover:hover { transform: scale(1.02) rotate(1deg); box-shadow: 0 0 80px -20px rgba(234, 179, 8, 0.3); }
        
        .glass-card {
            background: rgba(255,255,255,0.03);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255,255,255,0.08);
            transition: all 0.4s ease;
        }
        
        .glass-card:hover { background: rgba(255,255,255,0.05); border-color: rgba(255,255,255,0.15); }
        
        .gradient-text {
            background: linear-gradient(135deg, #fde047 0%, #facc15 50%, #eab308 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
    </style>
</head>
<body class="text-white min-h-screen overflow-x-hidden">
    <!-- Noise Overlay -->
    <svg class="noise-overlay">
        <filter id="noise">
            <feTurbulence type="fractalNoise" baseFrequency="0.65" numOctaves="3" stitchTiles="stitch"/>
        </filter>
        <rect width="100%" height="100%" filter="url(#noise)"/>
    </svg>

    <!-- Background Gradients -->
    <div class="fixed inset-0 pointer-events-none">
        <div class="absolute top-0 left-1/4 w-[40vw] h-[40vw] bg-yellow-500/20 rounded-full blur-[120px] animate-pulse-glow"></div>
        <div class="absolute bottom-1/4 right-0 w-[30vw] h-[30vw] bg-purple-500/15 rounded-full blur-[100px] animate-pulse-glow" style="animation-delay: 2s;"></div>
        <div class="absolute top-1/2 left-0 w-[25vw] h-[25vw] bg-emerald-500/10 rounded-full blur-[80px] animate-pulse-glow" style="animation-delay: 1s;"></div>
        <div class="absolute top-20 right-20 w-64 h-64 bg-gradient-to-br from-yellow-400/10 to-orange-500/5 rounded-full blur-3xl animate-float"></div>
    </div>

    <!-- Navigation -->
    <nav class="fixed top-0 left-0 right-0 z-50 pt-6 px-6">
        <div class="max-w-7xl mx-auto">
            <div class="glass-card rounded-full px-6 py-3 flex items-center justify-between">
                <a href="#" class="font-display font-bold text-lg tracking-tight animate-fade-in-up">
                    <span class="text-yellow-400">B</span>ENTAR
                </a>
                <div class="flex items-center gap-4">
                    <a href="#listen" class="text-xs font-medium tracking-widest uppercase text-white/60 hover:text-white transition-colors animate-fade-in-up delay-100">Listen</a>
                    <a href="#about" class="text-xs font-medium tracking-widest uppercase text-white/60 hover:text-white transition-colors animate-fade-in-up delay-200">About</a>
                    <a href="#contact" class="text-xs font-medium tracking-widest uppercase text-white/60 hover:text-white transition-colors animate-fade-in-up delay-300">Contact</a>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="min-h-screen flex items-center justify-center px-6 pt-32 pb-20">
        <div class="max-w-7xl mx-auto w-full">
            <div class="grid lg:grid-cols-2 gap-12 lg:gap-20 items-center">
                <!-- Left: Album Art -->
                <div class="relative animate-fade-in-up delay-100">
                    <div class="absolute -inset-8 border border-white/5 rounded-full animate-pulse-glow"></div>
                    <div class="absolute -inset-16 border border-white/3 rounded-full"></div>
                    <div class="absolute inset-0 flex items-center justify-center pointer-events-none">
                        <div class="animate-orbit">
                            <div class="w-3 h-3 bg-yellow-400/60 rounded-full blur-sm"></div>
                        </div>
                    </div>
                    <div class="relative album-cover rounded-3xl overflow-hidden shadow-2xl">
                        <img 
                            src="https://z-cdn-media.chatglm.cn/files/ddf78d97-21ec-4259-b947-87e010f37d20.png?auth_key=1874252039-6d154aa8ba084b40b8b92d0200598a56-0-860078f5bf3f6adb6edaed026f1b8745" 
                            alt="Bushbuckridge Hile Kaya EP Cover"
                            class="w-full h-auto"
                        />
                        <div class="absolute inset-0 bg-gradient-to-t from-black/40 via-transparent to-transparent pointer-events-none"></div>
                    </div>
                    <div class="absolute -top-4 -left-4 w-8 h-8 border-l-2 border-t-2 border-yellow-400/40"></div>
                    <div class="absolute -bottom-4 -right-4 w-8 h-8 border-r-2 border-b-2 border-yellow-400/40"></div>
                </div>

                <!-- Right: Content -->
                <div class="text-center lg:text-left">
                    <div class="animate-fade-in-up delay-200">
                        <span class="inline-block px-4 py-1.5 bg-white/5 border border-white/10 rounded-full text-xs font-semibold tracking-[0.2em] uppercase text-yellow-400 mb-6">
                            New Release
                        </span>
                    </div>
                    <h2 class="font-serif text-2xl md:text-3xl text-white/60 italic mb-4 animate-fade-in-up delay-300">
                        Bentar
                    </h2>
                    <h1 class="font-display text-4xl md:text-6xl lg:text-7xl font-medium tracking-tighter leading-[0.95] mb-6 animate-fade-in-up delay-400">
                        <span class="gradient-text">Bushbuckridge</span>
                        <br>
                        <span class="text-white">Hile Kaya</span>
                        <span class="font-serif italic text-white/40 text-3xl md:text-4xl ml-3">EP</span>
                    </h1>
                    <p class="text-lg text-white/50 font-light leading-relaxed max-w-md mx-auto lg:mx-0 mb-10 animate-fade-in-up delay-500">
                        A sonic journey through the heart of South African rhythms. Experience the fusion of traditional sounds and contemporary production.
                    </p>
                    <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start animate-fade-in-up delay-600">
                        <a 
                            href="https://open.spotify.com/album/6nePCxKmEOBTgSMqByvfbF?si=gOInSFY2Td6wbEja57NVRQ" 
                            target="_blank"
                            class="stream-btn inline-flex items-center justify-center gap-3 px-8 py-4 bg-green-600 hover:bg-green-500 rounded-full font-semibold text-sm tracking-wide transition-all"
                        >
                            <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor">
                                <path d="M12 0C5.4 0 0 5.4 0 12s5.4 12 12 12 12-5.4 12-12S18.66 0 12 0zm5.521 17.34c-.24.359-.66.48-1.021.24-2.82-1.74-6.36-2.101-10.561-1.141-.418.122-.779-.179-.899-.539-.12-.421.18-.78.54-.9 4.56-1.021 8.52-.6 11.64 1.32.42.18.479.659.301 1.02zm1.44-3.3c-.301.42-.841.6-1.262.3-3.239-1.98-8.159-2.58-11.939-1.38-.479.12-1.02-.12-1.14-.6-.12-.48.12-1.021.6-1.141C9.6 9.9 15 10.561 18.72 12.84c.361.181.54.78.241 1.2zm.12-3.36C15.24 8.4 8.82 8.16 5.16 9.301c-.6.179-1.2-.181-1.38-.721-.18-.601.18-1.2.72-1.381 4.26-1.26 11.28-1.02 15.721 1.621.539.3.719 1.02.419 1.56-.299.421-1.02.599-1.559.3z"/>
                            </svg>
                            Listen on Spotify
                        </a>
                        <a 
                            href="https://music.apple.com/us/album/bushbuckridge-hile-kaya-ep/1886831296" 
                            target="_blank"
                            class="stream-btn inline-flex items-center justify-center gap-3 px-8 py-4 bg-white/5 hover:bg-white/10 border border-white/20 rounded-full font-semibold text-sm tracking-wide transition-all"
                        >
                            <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor">
                                <path d="M12.152 6.896c-.948 0-2.415-1.078-3.96-1.04-2.04.027-3.91 1.183-4.961 3.014-2.117 3.675-.546 9.103 1.519 12.09 1.013 1.454 2.208 3.09 3.792 3.039 1.52-.065 2.09-.987 3.935-.987 1.831 0 2.35.987 3.96.948 1.637-.026 2.676-1.48 3.676-2.948 1.156-1.688 1.636-3.325 1.662-3.415-.039-.013-3.182-1.221-3.22-4.857-.026-3.04 2.48-4.494 2.597-4.559-1.429-2.09-3.623-2.324-4.39-2.376-2-.156-3.675 1.09-4.61 1.09zM15.53 3.83c.843-1.012 1.4-2.427 1.245-3.83-1.207.052-2.662.805-3.532 1.818-.78.896-1.454 2.338-1.273 3.714 1.338.104 2.715-.688 3.559-1.701"/>
                            </svg>
                            Apple Music
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Track Preview Section -->
    <section id="listen" class="py-24 px-6 relative">
        <div class="max-w-5xl mx-auto">
            <div class="text-center mb-16">
                <span class="text-xs font-semibold tracking-[0.3em] uppercase text-yellow-400 mb-4 block">Now Streaming</span>
                <h2 class="font-display text-3xl md:text-5xl font-medium tracking-tight">
                    Available on All Platforms
                </h2>
            </div>
            <div class="grid md:grid-cols-2 gap-6">
                <!-- Spotify Card -->
                <a href="https://open.spotify.com/album/6nePCxKmEOBTgSMqByvfbF?si=gOInSFY2Td6wbEja57NVRQ" target="_blank" class="glass-card rounded-2xl p-8 group cursor-pointer">
                    <div class="flex items-start justify-between mb-6">
                        <div class="w-14 h-14 bg-green-500/20 rounded-xl flex items-center justify-center group-hover:scale-110 transition-transform duration-300">
                            <svg class="w-7 h-7 text-green-400" viewBox="0 0 24 24" fill="currentColor">
                                <path d="M12 0C5.4 0 0 5.4 0 12s5.4 12 12 12 12-5.4 12-12S18.66 0 12 0zm5.521 17.34c-.24.359-.66.48-1.021.24-2.82-1.74-6.36-2.101-10.561-1.141-.418.122-.779-.179-.899-.539-.12-.421.18-.78.54-.9 4.56-1.021 8.52-.6 11.64 1.32.42.18.479.659.301 1.02zm1.44-3.3c-.301.42-.841.6-1.262.3-3.239-1.98-8.159-2.58-11.939-1.38-.479.12-1.02-.12-1.14-.6-.12-.48.12-1.021.6-1.141C9.6 9.9 15 10.561 18.72 12.84c.361.181.54.78.241 1.2zm.12-3.36C15.24 8.4 8.82 8.16 5.16 9.301c-.6.179-1.2-.181-1.38-.721-.18-.601.18-1.2.72-1.381 4.26-1.26 11.28-1.02 15.721 1.621.539.3.719 1.02.419 1.56-.299.421-1.02.599-1.559.3z"/>
                            </svg>
                        </div>
                        <svg class="w-5 h-5 text-white/30 group-hover:text-white/60 group-hover:translate-x-1 transition-all" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <path d="M7 17L17 7M17 7H7M17 7V17"/>
                        </svg>
                    </div>
                    <h3 class="font-display text-xl font-medium mb-2 group-hover:text-green-400 transition-colors">Spotify</h3>
                    <p class="text-white/40 text-sm">Stream now on the world's largest music platform</p>
                </a>
                <!-- Apple Music Card -->
                <a href="https://music.apple.com/us/album/bushbuckridge-hile-kaya-ep/1886831296" target="_blank" class="glass-card rounded-2xl p-8 group cursor-pointer">
                    <div class="flex items-start justify-between mb-6">
                        <div class="w-14 h-14 bg-pink-500/20 rounded-xl flex items-center justify-center group-hover:scale-110 transition-transform duration-300">
                            <svg class="w-7 h-7 text-pink-400" viewBox="0 0 24 24" fill="currentColor">
                                <path d="M12.152 6.896c-.948 0-2.415-1.078-3.96-1.04-2.04.027-3.91 1.183-4.961 3.014-2.117 3.675-.546 9.103 1.519 12.09 1.013 1.454 2.208 3.09 3.792 3.039 1.52-.065 2.09-.987 3.935-.987 1.831 0 2.35.987 3.96.948 1.637-.026 2.676-1.48 3.676-2.948 1.156-1.688 1.636-3.325 1.662-3.415-.039-.013-3.182-1.221-3.22-4.857-.026-3.04 2.48-4.494 2.597-4.559-1.429-2.09-3.623-2.324-4.39-2.376-2-.156-3.675 1.09-4.61 1.09zM15.53 3.83c.843-1.012 1.4-2.427 1.245-3.83-1.207.052-2.662.805-3.532 1.818-.78.896-1.454 2.338-1.273 3.714 1.338.104 2.715-.688 3.559-1.701"/>
                            </svg>
                        </div>
                        <svg class="w-5 h-5 text-white/30 group-hover:text-white/60 group-hover:translate-x-1 transition-all" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <path d="M7 17L17 7M17 7H7M17 7V17"/>
                        </svg>
                    </div>
                    <h3 class="font-display text-xl font-medium mb-2 group-hover:text-pink-400 transition-colors">Apple Music</h3>
                    <p class="text-white/40 text-sm">Experience lossless audio quality</p>
                </a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-24 px-6 relative">
        <div class="absolute inset-0 bg-gradient-to-b from-transparent via-yellow-500/5 to-transparent pointer-events-none"></div>
        <div class="max-w-4xl mx-auto relative">
            <div class="glass-card rounded-3xl p-10 md:p-16 text-center">
                <span class="text-xs font-semibold tracking-[0.3em] uppercase text-yellow-400 mb-6 block">About the EP</span>
                <h2 class="font-serif text-3xl md:text-4xl text-white/80 italic leading-relaxed mb-8">
                    "Hile Kaya is more than music—it's a celebration of heritage and a bridge to the future."
                </h2>
                <p class="text-white/40 font-light leading-relaxed max-w-2xl mx-auto mb-8">
                    Bushbuckridge represents the roots, the foundation. Hile Kaya translates to a call home, an invitation to reconnect with where we come from while moving forward. This EP captures that essence through deep rhythms and soulful melodies.
                </p>
                <div class="flex items-center justify-center gap-8 text-center">
                    <div>
                        <div class="font-display text-3xl font-medium text-yellow-400">5</div>
                        <div class="text-xs text-white/40 uppercase tracking-wider mt-1">Tracks</div>
                    </div>
                    <div class="w-px h-10 bg-white/10"></div>
                    <!-- UPDATED TO 2026 -->
                    <div>
                        <div class="font-display text-3xl font-medium text-yellow-400">2026</div>
                        <div class="text-xs text-white/40 uppercase tracking-wider mt-1">Release</div>
                    </div>
                    <div class="w-px h-10 bg-white/10"></div>
                    <div>
                        <div class="font-display text-3xl font-medium text-yellow-400">SA</div>
                        <div class="text-xs text-white/40 uppercase tracking-wider mt-1">Origin</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="py-24 px-6 relative">
        <div class="max-w-3xl mx-auto text-center">
            <h2 class="font-display text-3xl md:text-5xl font-medium tracking-tight mb-6">
                Ready to <span class="gradient-text">Listen</span>?
            </h2>
            <p class="text-white/50 text-lg mb-10">
                Stream Bushbuckridge: Hile Kaya EP now on your favorite platform.
            </p>
            <div class="flex flex-wrap justify-center gap-4">
                <a href="https://open.spotify.com/album/6nePCxKmEOBTgSMqByvfbF?si=gOInSFY2Td6wbEja57NVRQ" target="_blank" class="stream-btn inline-flex items-center gap-2 px-6 py-3 bg-green-600 hover:bg-green-500 rounded-full font-medium text-sm">
                    <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.4 0 0 5.4 0 12s5.4 12 12 12 12-5.4 12-12S18.66 0 12 0zm5.521 17.34c-.24.359-.66.48-1.021.24-2.82-1.74-6.36-2.101-10.561-1.141-.418.122-.779-.179-.899-.539-.12-.421.18-.78.54-.9 4.56-1.021 8.52-.6 11.64 1.32.42.18.479.659.301 1.02zm1.44-3.3c-.301.42-.841.6-1.262.3-3.239-1.98-8.159-2.58-11.939-1.38-.479.12-1.02-.12-1.14-.6-.12-.48.12-1.021.6-1.141C9.6 9.9 15 10.561 18.72 12.84c.361.181.54.78.241 1.2zm.12-3.36C15.24 8.4 8.82 8.16 5.16 9.301c-.6.179-1.2-.181-1.38-.721-.18-.601.18-1.2.72-1.381 4.26-1.26 11.28-1.02 15.721 1.621.539.3.719 1.02.419 1.56-.299.421-1.02.599-1.559.3z"/></svg>
                    Spotify
                </a>
                <a href="https://music.apple.com/us/album/bushbuckridge-hile-kaya-ep/1886831296" target="_blank" class="stream-btn inline-flex items-center gap-2 px-6 py-3 bg-white/5 hover:bg-white/10 border border-white/20 rounded-full font-medium text-sm">
                    <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor"><path d="M12.152 6.896c-.948 0-2.415-1.078-3.96-1.04-2.04.027-3.91 1.183-4.961 3.014-2.117 3.675-.546 9.103 1.519 12.09 1.013 1.454 2.208 3.09 3.792 3.039 1.52-.065 2.09-.987 3.935-.987 1.831 0 2.35.987 3.96.948 1.637-.026 2.676-1.48 3.676-2.948 1.156-1.688 1.636-3.325 1.662-3.415-.039-.013-3.182-1.221-3.22-4.857-.026-3.04 2.48-4.494 2.597-4.559-1.429-2.09-3.623-2.324-4.39-2.376-2-.156-3.675 1.09-4.61 1.09zM15.53 3.83c.843-1.012 1.4-2.427 1.245-3.83-1.207.052-2.662.805-3.532 1.818-.78.896-1.454 2.338-1.273 3.714 1.338.104 2.715-.688 3.559-1.701"/></svg>
                    Apple Music
                </a>
                <a href="https://music.youtube.com" target="_blank" class="stream-btn inline-flex items-center gap-2 px-6 py-3 bg-white/5 hover:bg-white/10 border border-white/20 rounded-full font-medium text-sm">
                    <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor"><path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg>
                    YouTube Music
                </a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact" class="py-12 px-6 border-t border-white/5">
        <div class="max-w-7xl mx-auto">
            <div class="flex flex-col md:flex-row items-center justify-between gap-6">
                <div class="flex items-center gap-2">
                    <span class="font-display font-bold text-xl"><span class="text-yellow-400">B</span>ENTAR</span>
                </div>
                <div class="flex items-center gap-6">
                    <a href="#" class="text-white/40 hover:text-white transition-colors">
                        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg>
                    </a>
                    <a href="#" class="text-white/40 hover:text-white transition-colors">
                        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor"><path d="M24 4.557c-.883.392-1.832.656-2.828.775 1.017-.609 1.798-1.574 2.165-2.724-.951.564-2.005.974-3.127 1.195-.897-.957-2.178-1.555-3.594-1.555-3.179 0-5.515 2.966-4.797 6.045-4.091-.205-7.719-2.165-10.148-5.144-1.29 2.213-.669 5.108 1.523 6.574-.806-.026-1.566-.247-2.229-.616-.054 2.281 1.581 4.415 3.949 4.89-.693.188-1.452.232-2.224.084.626 1.956 2.444 3.379 4.6 3.419-2.07 1.623-4.678 2.348-7.29 2.04 2.179 1.397 4.768 2.212 7.548 2.212 9.142 0 14.307-7.721 13.995-14.646.962-.695 1.797-1.562 2.457-2.549z"/></svg>
                    </a>
                    <a href="#" class="text-white/40 hover:text-white transition-colors">
                        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>
                    </a>
                </div>
                <!-- UPDATED FOOTER YEAR -->
                <p class="text-white/30 text-sm">© 2026 Bentar. All rights reserved.</p>
            </div>
        </div>
    </footer>
</body>
</html>
