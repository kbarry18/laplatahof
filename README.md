<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>La Plata High School Athletic Hall of Fame | Honoring a Legacy of Warrior Pride</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Cinzel (for dignified plaques/headers) and Inter (for crisp readability) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        lphsNavy: '#11234B',
                        lphsNavyDark: '#0A1633',
                        lphsNavyLight: '#1A346B',
                        lphsCarolina: '#99BADD',
                        lphsCarolinaLight: '#D4E4F4',
                        lphsIce: '#EBF3FA',
                    },
                    fontFamily: {
                        serif: ['Cinzel', 'Georgia', 'serif'],
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-slate-50 text-slate-900 font-sans antialiased selection:bg-lphsCarolina selection:text-lphsNavy">

    <!-- Top Navigation Bar -->
    <header class="sticky top-0 z-40 bg-lphsNavy/95 backdrop-blur-md border-b border-lphsCarolina/20 shadow-lg">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <!-- Brand Logo & Title -->
                <a href="#" class="flex items-center space-x-3.5 group focus:outline-none">
                    <!-- Official Crest Thumbnail Frame (Inline SVG for instant, crisp rendering) -->
                    <div class="w-12 h-12 rounded-xl bg-white p-1 shadow-md border-2 border-lphsCarolina flex items-center justify-center shrink-0 overflow-hidden transition-transform duration-300 group-hover:scale-105">
                        <svg viewBox="0 0 400 330" class="w-full h-full" aria-label="La Plata High School Athletic Hall of Fame Crest">
                            <defs>
                                <path id="nav-top-arc" d="M 75,68 Q 200,25 325,68" />
                                <path id="nav-bot-arc" d="M 55,272 Q 200,305 345,272" />
                            </defs>
                            <!-- Shield Base -->
                            <path d="M 92,62 L 200,38 L 308,62 L 308,162 C 308,235 200,282 200,282 C 200,282 92,235 92,162 Z" fill="#11234B" stroke="#99BADD" stroke-width="5"/>
                            <path d="M 103,70 L 200,48 L 297,70 L 297,160 C 297,225 200,268 200,268 C 200,268 103,225 103,160 Z" fill="#FFFFFF" stroke="#99BADD" stroke-width="3"/>
                            <!-- Crossed Swords -->
                            <g stroke="#11234B" stroke-width="2.5" stroke-linecap="round">
                                <line x1="158" y1="62" x2="242" y2="112" stroke="#99BADD" stroke-width="6"/>
                                <line x1="158" y1="62" x2="242" y2="112"/>
                                <line x1="242" y1="62" x2="158" y2="112" stroke="#99BADD" stroke-width="6"/>
                                <line x1="242" y1="62" x2="158" y2="112"/>
                            </g>
                            <!-- Laurel Branches -->
                            <g fill="#99BADD">
                                <ellipse cx="132" cy="135" rx="6" ry="13" transform="rotate(-35 132 135)"/>
                                <ellipse cx="126" cy="158" rx="6" ry="13" transform="rotate(-20 126 158)"/>
                                <ellipse cx="129" cy="182" rx="6" ry="13" transform="rotate(5 129 182)"/>
                                <ellipse cx="142" cy="204" rx="6" ry="13" transform="rotate(28 142 204)"/>
                                <ellipse cx="268" cy="135" rx="6" ry="13" transform="rotate(35 268 135)"/>
                                <ellipse cx="274" cy="158" rx="6" ry="13" transform="rotate(20 274 158)"/>
                                <ellipse cx="271" cy="182" rx="6" ry="13" transform="rotate(-5 271 182)"/>
                                <ellipse cx="258" cy="204" rx="6" ry="13" transform="rotate(-28 258 204)"/>
                            </g>
                            <!-- Interlocking LP Monogram -->
                            <text x="184" y="182" text-anchor="middle" font-family="Georgia, serif" font-weight="900" font-size="78" fill="#11234B" stroke="#99BADD" stroke-width="3">L</text>
                            <text x="218" y="196" text-anchor="middle" font-family="Georgia, serif" font-weight="900" font-size="78" fill="#11234B" stroke="#99BADD" stroke-width="3">P</text>
                            <!-- Top Ribbon -->
                            <path d="M 62,56 Q 200,8 338,56 L 328,84 Q 200,38 72,84 Z" fill="#11234B" stroke="#99BADD" stroke-width="3.5"/>
                            <!-- Middle Banner -->
                            <path d="M 74,205 Q 200,224 326,205 L 320,238 Q 200,256 80,238 Z" fill="#11234B" stroke="#99BADD" stroke-width="3.5"/>
                            <!-- Bottom Ribbon -->
                            <path d="M 48,255 Q 200,290 352,255 L 344,284 Q 200,318 56,284 Z" fill="#11234B" stroke="#99BADD" stroke-width="3"/>
                        </svg>
                    </div>
                    <div>
                        <span class="block font-serif text-white font-bold text-base sm:text-lg tracking-wider leading-tight">LA PLATA HIGH SCHOOL</span>
                        <span class="block text-lphsCarolina text-xs font-semibold tracking-widest uppercase">Athletic Hall of Fame</span>
                    </div>
                </a>

                <!-- Desktop Navigation -->
                <nav class="hidden md:flex items-center space-x-8">
                    <a href="#trophy-case" class="text-sm font-medium text-white hover:text-lphsCarolina transition-colors">Trophy Case</a>
                    <a href="#nominations" class="text-sm font-medium text-white hover:text-lphsCarolina transition-colors">Eligibility & Timeline</a>
                    <a href="#committee" class="text-sm font-medium text-white hover:text-lphsCarolina transition-colors">Committee</a>
                    <button onclick="openNominationModal()" class="bg-lphsCarolina hover:bg-white text-lphsNavy font-bold text-xs uppercase tracking-wider px-4 py-2.5 rounded-lg shadow transition-all transform hover:-translate-y-0.5">
                        Nominate a Warrior
                    </button>
                </nav>

                <!-- Mobile Menu Button -->
                <div class="md:hidden">
                    <button id="mobile-menu-btn" onclick="toggleMobileMenu()" class="p-2.5 rounded-lg text-lphsCarolina hover:text-white hover:bg-lphsNavyLight focus:outline-none" aria-label="Toggle Menu">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                        </svg>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Dropdown Navigation -->
        <div id="mobile-menu" class="hidden md:hidden bg-lphsNavyDark border-t border-lphsCarolina/20 px-4 pt-3 pb-5 space-y-2">
            <a href="#trophy-case" onclick="toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-base font-medium text-white hover:bg-lphsNavyLight">Trophy Case</a>
            <a href="#nominations" onclick="toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-base font-medium text-white hover:bg-lphsNavyLight">Eligibility & Timeline</a>
            <a href="#committee" onclick="toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-base font-medium text-white hover:bg-lphsNavyLight">Committee & Contact</a>
            <button onclick="toggleMobileMenu(); openNominationModal();" class="w-full mt-2 bg-lphsCarolina text-lphsNavy font-bold text-sm uppercase tracking-wider px-4 py-3 rounded-lg shadow">
                Nominate a Warrior
            </button>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="relative bg-gradient-to-b from-lphsNavyDark via-lphsNavy to-lphsNavyLight text-white overflow-hidden">
        <!-- Subtle Decorative Grid Pattern -->
        <div class="absolute inset-0 opacity-10" style="background-image: radial-gradient(#99BADD 1px, transparent 1px); background-size: 28px 28px;"></div>
        
        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 sm:py-20 lg:py-24">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
                
                <!-- Official Hall of Fame Crest Showcase -->
                <div class="lg:col-span-5 flex justify-center">
                    <div class="relative group w-full max-w-md">
                        <!-- Subtle Carolina Blue Ambient Glow Behind Emblem -->
                        <div class="absolute -inset-1 bg-gradient-to-tr from-lphsCarolina/50 via-white/30 to-lphsCarolina/50 rounded-3xl blur-xl opacity-75 group-hover:opacity-100 transition duration-500"></div>
                        
                        <!-- Framed Official Crest Card (To swap with a PNG file later, replace the SVG below with <img src="logo.png" ...>) -->
                        <div class="relative bg-white rounded-3xl p-5 sm:p-7 border-4 border-lphsCarolina shadow-2xl flex flex-col items-center justify-center overflow-hidden">
                            <div class="w-full rounded-2xl border-2 border-lphsCarolinaLight bg-gradient-to-b from-white via-slate-50/70 to-lphsIce p-2 sm:p-3 flex items-center justify-center">
                                <svg viewBox="0 0 460 360" class="w-full h-auto max-h-72 sm:max-h-80 drop-shadow-md transition-transform duration-500 group-hover:scale-[1.02]" role="img" aria-label="La Plata High School Athletic Hall of Fame Official Crest — Honoring a Legacy of Warrior Pride, Est. 2026">
                                    <defs>
                                        <path id="hero-top-text-arc" d="M 92,66 Q 230,18 368,66" />
                                        <path id="hero-mid-text-arc" d="M 102,244 Q 230,262 358,244" />
                                        <path id="hero-bot-text-arc" d="M 76,296 Q 230,334 384,296" />
                                    </defs>

                                    <!-- Outer Navy Shield & Carolina Blue Trim -->
                                    <path d="M 112,68 L 230,40 L 348,68 L 348,180 C 348,258 230,312 230,312 C 230,312 112,258 112,180 Z" fill="#11234B" stroke="#99BADD" stroke-width="5"/>
                                    <!-- Inner Crisp White Shield Field -->
                                    <path d="M 124,76 L 230,51 L 336,76 L 336,178 C 336,247 230,296 230,296 C 230,296 124,247 124,178 Z" fill="#FFFFFF" stroke="#99BADD" stroke-width="3"/>

                                    <!-- Crossed Warrior Swords -->
                                    <g>
                                        <!-- Left-to-Right Blade -->
                                        <polygon points="182,64 276,118 269,122 178,70" fill="#99BADD" stroke="#11234B" stroke-width="2"/>
                                        <line x1="176" y1="77" x2="192" y2="57" stroke="#11234B" stroke-width="4" stroke-linecap="round"/>
                                        <line x1="184" y1="67" x2="171" y2="58" stroke="#11234B" stroke-width="4.5" stroke-linecap="round"/>
                                        <circle cx="169" cy="57" r="4.5" fill="#99BADD" stroke="#11234B" stroke-width="2"/>

                                        <!-- Right-to-Left Blade -->
                                        <polygon points="278,64 184,118 191,122 282,70" fill="#99BADD" stroke="#11234B" stroke-width="2"/>
                                        <line x1="284" y1="77" x2="268" y2="57" stroke="#11234B" stroke-width="4" stroke-linecap="round"/>
                                        <line x1="276" y1="67" x2="289" y2="58" stroke="#11234B" stroke-width="4.5" stroke-linecap="round"/>
                                        <circle cx="291" cy="57" r="4.5" fill="#99BADD" stroke="#11234B" stroke-width="2"/>
                                    </g>

                                    <!-- Carolina Blue Laurel Wreath Branches inside Shield -->
                                    <g fill="#99BADD">
                                        <!-- Left Branch -->
                                        <path d="M 168,104 C 142,135 142,190 175,222" fill="none" stroke="#99BADD" stroke-width="2.5"/>
                                        <ellipse cx="162" cy="112" rx="5" ry="12" transform="rotate(-48 162 112)"/>
                                        <ellipse cx="152" cy="130" rx="5.5" ry="13" transform="rotate(-35 152 130)"/>
                                        <ellipse cx="146" cy="150" rx="5.5" ry="13" transform="rotate(-18 146 150)"/>
                                        <ellipse cx="146" cy="171" rx="5.5" ry="13" transform="rotate(0 146 171)"/>
                                        <ellipse cx="152" cy="191" rx="5.5" ry="13" transform="rotate(20 152 191)"/>
                                        <ellipse cx="163" cy="209" rx="5.5" ry="13" transform="rotate(38 163 209)"/>
                                        <ellipse cx="167" cy="126" rx="4.5" ry="10" transform="rotate(15 167 126)"/>
                                        <ellipse cx="160" cy="146" rx="4.5" ry="10" transform="rotate(25 160 146)"/>
                                        <ellipse cx="159" cy="167" rx="4.5" ry="10" transform="rotate(40 159 167)"/>
                                        <ellipse cx="164" cy="186" rx="4.5" ry="10" transform="rotate(55 164 186)"/>

                                        <!-- Right Branch -->
                                        <path d="M 292,104 C 318,135 318,190 285,222" fill="none" stroke="#99BADD" stroke-width="2.5"/>
                                        <ellipse cx="298" cy="112" rx="5" ry="12" transform="rotate(48 298 112)"/>
                                        <ellipse cx="308" cy="130" rx="5.5" ry="13" transform="rotate(35 308 130)"/>
                                        <ellipse cx="314" cy="150" rx="5.5" ry="13" transform="rotate(18 314 150)"/>
                                        <ellipse cx="314" cy="171" rx="5.5" ry="13" transform="rotate(0 314 171)"/>
                                        <ellipse cx="308" cy="191" rx="5.5" ry="13" transform="rotate(-20 308 191)"/>
                                        <ellipse cx="297" cy="209" rx="5.5" ry="13" transform="rotate(-38 297 209)"/>
                                        <ellipse cx="293" cy="126" rx="4.5" ry="10" transform="rotate(-15 293 126)"/>
                                        <ellipse cx="300" cy="146" rx="4.5" ry="10" transform="rotate(-25 300 146)"/>
                                        <ellipse cx="301" cy="167" rx="4.5" ry="10" transform="rotate(-40 301 167)"/>
                                        <ellipse cx="296" cy="186" rx="4.5" ry="10" transform="rotate(-55 296 186)"/>
                                    </g>

                                    <!-- Interlocking LP Varsity Monogram -->
                                    <g font-family="Georgia, 'Times New Roman', serif" font-weight="900">
                                        <text x="212" y="196" text-anchor="middle" font-size="88" fill="#11234B" stroke="#99BADD" stroke-width="4" paint-order="stroke">L</text>
                                        <text x="250" y="210" text-anchor="middle" font-size="88" fill="#11234B" stroke="#99BADD" stroke-width="4" paint-order="stroke">P</text>
                                    </g>

                                    <!-- Top Curved Scroll Ribbon: LA PLATA HIGH SCHOOL -->
                                    <g>
                                        <path d="M 82,56 Q 230,4 378,56 L 368,86 Q 230,36 92,86 Z" fill="#11234B" stroke="#99BADD" stroke-width="3.5" stroke-linejoin="round"/>
                                        <text fill="#FFFFFF" font-family="Georgia, serif" font-weight="700" font-size="19.5" letter-spacing="1.8">
                                            <textPath href="#hero-top-text-arc" startOffset="50%" text-anchor="middle">LA PLATA HIGH SCHOOL</textPath>
                                        </text>
                                    </g>

                                    <!-- Middle Curved Ribbon: ATHLETIC HALL OF FAME -->
                                    <g>
                                        <path d="M 88,216 Q 230,238 372,216 L 364,254 Q 230,275 96,254 Z" fill="#11234B" stroke="#99BADD" stroke-width="3.5" stroke-linejoin="round"/>
                                        <text fill="#FFFFFF" font-family="Georgia, serif" font-weight="700" font-size="18.5" letter-spacing="1.4">
                                            <textPath href="#hero-mid-text-arc" startOffset="50%" text-anchor="middle">ATHLETIC HALL OF FAME</textPath>
                                        </text>
                                    </g>

                                    <!-- Bottom Ribbon Tails & EST. 2026 Tag -->
                                    <g>
                                        <!-- Left Ribbon Tail -->
                                        <polygon points="32,272 78,266 74,296 36,302 48,286" fill="#11234B" stroke="#99BADD" stroke-width="2.5"/>
                                        <!-- Right EST. 2026 Ribbon Tail -->
                                        <polygon points="376,262 428,278 416,304 370,290" fill="#11234B" stroke="#99BADD" stroke-width="2.5"/>
                                        <text x="399" y="286" text-anchor="middle" transform="rotate(16 399 286)" fill="#FFFFFF" font-family="Inter, sans-serif" font-weight="700" font-size="9.5" letter-spacing="0.6">EST. 2026</text>

                                        <!-- Main Bottom Scroll Banner -->
                                        <path d="M 66,272 Q 230,312 394,272 L 386,304 Q 230,342 74,304 Z" fill="#11234B" stroke="#99BADD" stroke-width="3.5" stroke-linejoin="round"/>
                                        <text fill="#FFFFFF" font-family="Georgia, serif" font-weight="700" font-size="13.5" letter-spacing="1.1">
                                            <textPath href="#hero-bot-text-arc" startOffset="50%" text-anchor="middle">• HONORING A LEGACY OF WARRIOR PRIDE •</textPath>
                                        </text>
                                    </g>

                                    <!-- Bottom Decorative Stars & Crossed Laurel Sprigs -->
                                    <g>
                                        <!-- Left Star -->
                                        <polygon points="148,325 151,333 159,333 153,338 155,346 148,341 141,346 143,338 137,333 145,333" fill="#11234B"/>
                                        <!-- Right Star -->
                                        <polygon points="312,325 315,333 323,333 317,338 319,346 312,341 305,346 307,338 301,333 309,333" fill="#11234B"/>
                                        <!-- Bottom Laurel Accent -->
                                        <path d="M 185,330 Q 212,344 242,350" fill="none" stroke="#99BADD" stroke-width="2.5" stroke-linecap="round"/>
                                        <path d="M 275,330 Q 248,344 218,350" fill="none" stroke="#99BADD" stroke-width="2.5" stroke-linecap="round"/>
                                        <ellipse cx="195" cy="332" rx="4" ry="8" fill="#99BADD" transform="rotate(-35 195 332)"/>
                                        <ellipse cx="209" cy="339" rx="4" ry="8" fill="#99BADD" transform="rotate(-25 209 339)"/>
                                        <ellipse cx="265" cy="332" rx="4" ry="8" fill="#99BADD" transform="rotate(35 265 332)"/>
                                        <ellipse cx="251" cy="339" rx="4" ry="8" fill="#99BADD" transform="rotate(25 251 339)"/>
                                    </g>
                                </svg>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Hero Copy & Quick Stats -->
                <div class="lg:col-span-7 text-center lg:text-left space-y-6">
                    <div class="inline-flex items-center space-x-2 bg-lphsCarolina/15 border border-lphsCarolina/40 rounded-full px-4 py-1.5">
                        <span class="w-2 h-2 rounded-full bg-lphsCarolina animate-pulse"></span>
                        <span class="text-lphsCarolina text-xs font-bold uppercase tracking-widest">The Heart of the County</span>
                    </div>

                    <h1 class="font-serif text-3xl sm:text-5xl lg:text-5xl font-extrabold tracking-tight leading-tight text-white">
                        Honoring a Legacy of <span class="text-lphsCarolina">Warrior Pride</span>
                    </h1>

                    <p class="text-slate-200 text-base sm:text-lg leading-relaxed max-w-2xl mx-auto lg:mx-0">
                        La Plata High School has always been the <strong class="text-white font-semibold">"Heart of the County,"</strong> with an athletic legacy decades in the making. From the trailblazers of our Historic Era (Pre-1979) to the record-breakers of the Modern Era, we celebrate the student-athletes, coaches, and championship teams who defined Warrior excellence.
                    </p>

                    <!-- Action Buttons -->
                    <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                        <a href="#trophy-case" class="w-full sm:w-auto text-center bg-lphsCarolina hover:bg-white text-lphsNavy font-bold px-7 py-3.5 rounded-xl shadow-lg transition-all transform hover:-translate-y-0.5">
                            Explore Class of 2026
                        </a>
                        <button onclick="openNominationModal()" class="w-full sm:w-auto text-center bg-white/10 hover:bg-white/20 text-white border border-lphsCarolina/40 font-semibold px-7 py-3.5 rounded-xl transition-all">
                            Submit a Nomination
                        </button>
                    </div>

                    <!-- Quick Stats Banner -->
                    <div class="grid grid-cols-3 gap-3 sm:gap-6 pt-6 border-t border-lphsCarolina/20">
                        <div class="bg-lphsNavyDark/60 rounded-xl p-3 sm:p-4 border border-lphsCarolina/20">
                            <span class="block font-serif text-2xl sm:text-3xl font-extrabold text-lphsCarolina">10</span>
                            <span class="block text-xs sm:text-sm text-slate-300 font-medium mt-0.5">Inaugural Inductees</span>
                        </div>
                        <div class="bg-lphsNavyDark/60 rounded-xl p-3 sm:p-4 border border-lphsCarolina/20">
                            <span class="block font-serif text-2xl sm:text-3xl font-extrabold text-white">27+</span>
                            <span class="block text-xs sm:text-sm text-slate-300 font-medium mt-0.5">State Titles Represented</span>
                        </div>
                        <div class="bg-lphsNavyDark/60 rounded-xl p-3 sm:p-4 border border-lphsCarolina/20">
                            <span class="block font-serif text-2xl sm:text-3xl font-extrabold text-lphsCarolina">~100</span>
                            <span class="block text-xs sm:text-sm text-slate-300 font-medium mt-0.5">Years of Tradition</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Interactive Digital Trophy Case Section -->
    <main id="trophy-case" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 sm:py-20">
        
        <!-- Section Header -->
        <div class="text-center max-w-3xl mx-auto mb-12">
            <span class="text-lphsNavy font-bold text-xs uppercase tracking-widest bg-lphsCarolina/30 px-3.5 py-1.5 rounded-full">Official Digital Archive</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-extrabold text-lphsNavy mt-4">Warrior Trophy Case</h2>
            <p class="text-slate-600 mt-3 text-base sm:text-lg">
                Browse the inaugural Class of 2026 inductees. Search by name, sport, or graduation year, and select any plaque to view full career statistics and induction highlights.
            </p>
        </div>

        <!-- Search & Filter Controls -->
        <div class="bg-white rounded-2xl shadow-md border border-slate-200 p-4 sm:p-6 mb-10 space-y-5">
            
            <!-- Top Row: Search Input & Class Dropdown -->
            <div class="grid grid-cols-1 md:grid-cols-12 gap-4">
                <div class="md:col-span-8 relative">
                    <div class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none">
                        <svg class="h-5 w-5 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/>
                        </svg>
                    </div>
                    <input 
                        type="text" 
                        id="search-input" 
                        oninput="filterInductees()"
                        placeholder="Search by name, sport (e.g. Wrestling, Track), year, or record..." 
                        class="w-full pl-11 pr-4 py-3 bg-slate-50 border border-slate-300 rounded-xl text-sm text-slate-900 placeholder-slate-400 focus:outline-none focus:ring-2 focus:ring-lphsNavy focus:border-transparent transition-all"
                    >
                </div>

                <!-- Class Year Selector (Scalable for Class of 2027+) -->
                <div class="md:col-span-4">
                    <label for="class-filter" class="sr-only">Filter by Induction Class</label>
                    <select 
                        id="class-filter" 
                        onchange="filterInductees()"
                        class="w-full py-3 px-4 bg-slate-50 border border-slate-300 rounded-xl text-sm font-semibold text-lphsNavy focus:outline-none focus:ring-2 focus:ring-lphsNavy transition-all"
                    >
                        <option value="All">All Induction Classes</option>
                        <option value="Class of 2026" selected>Class of 2026 (Inaugural)</option>
                    </select>
                </div>
            </div>

            <!-- Filter Pills Row: Category & Era -->
            <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4 pt-2 border-t border-slate-100">
                
                <!-- Category Pills -->
                <div class="flex flex-wrap items-center gap-2" role="group" aria-label="Filter by Category">
                    <span class="text-xs font-bold uppercase tracking-wider text-slate-400 mr-1">Category:</span>
                    <button onclick="setCategoryFilter('All')" data-cat="All" class="cat-pill active-pill px-3.5 py-2 rounded-lg text-xs font-bold transition-all bg-lphsNavy text-white shadow-sm">
                        All (10)
                    </button>
                    <button onclick="setCategoryFilter('Athletes')" data-cat="Athletes" class="cat-pill px-3.5 py-2 rounded-lg text-xs font-semibold transition-all bg-slate-100 text-slate-700 hover:bg-lphsCarolina/30 hover:text-lphsNavy">
                        Athletes (6)
                    </button>
                    <button onclick="setCategoryFilter('Coaches')" data-cat="Coaches" class="cat-pill px-3.5 py-2 rounded-lg text-xs font-semibold transition-all bg-slate-100 text-slate-700 hover:bg-lphsCarolina/30 hover:text-lphsNavy">
                        Coaches (3)
                    </button>
                    <button onclick="setCategoryFilter('Championship Teams')" data-cat="Championship Teams" class="cat-pill px-3.5 py-2 rounded-lg text-xs font-semibold transition-all bg-slate-100 text-slate-700 hover:bg-lphsCarolina/30 hover:text-lphsNavy">
                        Championship Teams (1)
                    </button>
                </div>

                <!-- Era Pills -->
                <div class="flex flex-wrap items-center gap-2" role="group" aria-label="Filter by Era">
                    <span class="text-xs font-bold uppercase tracking-wider text-slate-400 mr-1">Era:</span>
                    <button onclick="setEraFilter('All')" data-era="All" class="era-pill px-3.5 py-2 rounded-lg text-xs font-bold transition-all bg-lphsCarolina text-lphsNavy shadow-sm">
                        All Eras
                    </button>
                    <button onclick="setEraFilter('Historic Era (Pre-1979)')" data-era="Historic Era (Pre-1979)" class="era-pill px-3.5 py-2 rounded-lg text-xs font-semibold transition-all bg-slate-100 text-slate-700 hover:bg-lphsCarolina/30 hover:text-lphsNavy">
                        Historic (Pre-1979)
                    </button>
                    <button onclick="setEraFilter('Modern Era (Post-1979)')" data-era="Modern Era (Post-1979)" class="era-pill px-3.5 py-2 rounded-lg text-xs font-semibold transition-all bg-slate-100 text-slate-700 hover:bg-lphsCarolina/30 hover:text-lphsNavy">
                        Modern (Post-1979)
                    </button>
                </div>
            </div>
        </div>

        <!-- Results Counter & Reset -->
        <div class="flex justify-between items-center mb-6 px-1">
            <p id="results-count" class="text-sm font-semibold text-slate-600">Showing 10 Inductees</p>
            <button id="reset-filters-btn" onclick="resetFilters()" class="hidden text-xs font-bold text-lphsNavy hover:text-blue-700 underline">
                Reset All Filters
            </button>
        </div>

        <!-- Inductee Grid Container -->
        <div id="inductees-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 sm:gap-8">
            <!-- Populated dynamically via JavaScript -->
        </div>

        <!-- Empty State -->
        <div id="empty-state" class="hidden text-center py-16 bg-white rounded-2xl border border-dashed border-slate-300">
            <svg class="w-12 h-12 text-slate-400 mx-auto mb-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.172 16.172a4 4 0 015.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
            </svg>
            <h3 class="font-serif text-lg font-bold text-lphsNavy">No Inductees Found</h3>
            <p class="text-slate-500 text-sm mt-1">Try clearing your search term or switching category filters.</p>
            <button onclick="resetFilters()" class="mt-4 bg-lphsNavy text-white text-xs font-bold uppercase tracking-wider px-5 py-2.5 rounded-lg hover:bg-lphsNavyLight transition-colors">
                Show All Inductees
            </button>
        </div>
    </main>

    <!-- Nomination & Eligibility Hub -->
    <section id="nominations" class="bg-lphsNavy text-white py-16 sm:py-24 border-t-4 border-lphsCarolina">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            
            <div class="text-center max-w-3xl mx-auto mb-14">
                <span class="text-lphsNavy font-bold text-xs uppercase tracking-widest bg-lphsCarolina px-3.5 py-1.5 rounded-full">Perpetuating the Legacy</span>
                <h2 class="font-serif text-3xl sm:text-4xl font-extrabold text-white mt-4">Nominations & Eligibility</h2>
                <p class="text-slate-300 mt-3 text-base sm:text-lg">
                    Help us preserve Warrior history. Community members, alumni, and coaches are invited annually to nominate deserving candidates for future Hall of Fame classes.
                </p>
            </div>

            <!-- Eligibility & Eras Grid -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 mb-14">
                
                <!-- Card 1: Two Distinct Eras -->
                <div class="bg-lphsNavyDark/80 border border-lphsCarolina/25 rounded-2xl p-6 sm:p-8 shadow-xl">
                    <div class="w-12 h-12 rounded-xl bg-lphsCarolina/20 flex items-center justify-center text-lphsCarolina mb-5">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
                        </svg>
                    </div>
                    <h3 class="font-serif text-xl font-bold text-white mb-3">Two Distinct Eras</h3>
                    <p class="text-slate-300 text-sm leading-relaxed mb-4">
                        To ensure every generation of Warriors is represented fairly, nominees are evaluated within two historical eras:
                    </p>
                    <ul class="space-y-2.5 text-sm">
                        <li class="flex items-start space-x-2.5">
                            <span class="text-lphsCarolina font-bold">•</span>
                            <span><strong class="text-lphsCarolina">Historic Era (Pre-1979):</strong> Honoring our foundational pioneers and early trailblazers.</span>
                        </li>
                        <li class="flex items-start space-x-2.5">
                            <span class="text-lphsCarolina font-bold">•</span>
                            <span><strong class="text-lphsCarolina">Modern Era (Post-1979):</strong> Celebrating championship dynasties and record-breakers.</span>
                        </li>
                    </ul>
                </div>

                <!-- Card 2: Path to Induction -->
                <div class="bg-lphsNavyDark/80 border border-lphsCarolina/25 rounded-2xl p-6 sm:p-8 shadow-xl">
                    <div class="w-12 h-12 rounded-xl bg-lphsCarolina/20 flex items-center justify-center text-lphsCarolina mb-5">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
                        </svg>
                    </div>
                    <h3 class="font-serif text-xl font-bold text-white mb-3">Path to Induction</h3>
                    <ul class="space-y-3 text-sm text-slate-300">
                        <li class="flex items-start space-x-2.5">
                            <span class="text-lphsCarolina font-bold">✓</span>
                            <span><strong class="text-white">Athletes & Teams:</strong> Eligible a minimum of <span class="text-lphsCarolina font-semibold">5 years</span> post-graduation.</span>
                        </li>
                        <li class="flex items-start space-x-2.5">
                            <span class="text-lphsCarolina font-bold">✓</span>
                            <span><strong class="text-white">Coaches:</strong> Eligible <span class="text-lphsCarolina font-semibold">2+ years</span> after retiring from coaching that sport at LPHS.</span>
                        </li>
                        <li class="flex items-start space-x-2.5">
                            <span class="text-lphsCarolina font-bold">✓</span>
                            <span><strong class="text-white">Alumni & Supporters:</strong> Significant impact on LPHS athletics or distinguished collegiate, professional, or international achievement.</span>
                        </li>
                    </ul>
                </div>

                <!-- Card 3: Standard of Excellence -->
                <div class="bg-lphsNavyDark/80 border border-lphsCarolina/25 rounded-2xl p-6 sm:p-8 shadow-xl">
                    <div class="w-12 h-12 rounded-xl bg-lphsCarolina/20 flex items-center justify-center text-lphsCarolina mb-5">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z"/>
                        </svg>
                    </div>
                    <h3 class="font-serif text-xl font-bold text-white mb-3">Standard of Excellence</h3>
                    <p class="text-slate-300 text-sm leading-relaxed mb-4">
                        The Executive Committee evaluates verified athletic accomplishments, character, and lasting contributions to La Plata High School:
                    </p>
                    <div class="flex flex-wrap gap-2">
                        <span class="text-xs bg-white/10 text-lphsCarolina px-2.5 py-1 rounded-md font-medium">State & Regional Titles</span>
                        <span class="text-xs bg-white/10 text-lphsCarolina px-2.5 py-1 rounded-md font-medium">All-State / All-Met</span>
                        <span class="text-xs bg-white/10 text-lphsCarolina px-2.5 py-1 rounded-md font-medium">All-SMAC Honors</span>
                        <span class="text-xs bg-white/10 text-lphsCarolina px-2.5 py-1 rounded-md font-medium">School Record Holders</span>
                        <span class="text-xs bg-white/10 text-lphsCarolina px-2.5 py-1 rounded-md font-medium">Collegiate / Pro Distinction</span>
                    </div>
                </div>
            </div>

            <!-- Annual Hall of Fame Timeline -->
            <div class="bg-white/5 border border-lphsCarolina/20 rounded-2xl p-6 sm:p-10">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-8">
                    <div>
                        <h3 class="font-serif text-2xl font-bold text-white">Annual Selection Timeline</h3>
                        <p class="text-slate-300 text-sm mt-1">Four key milestones leading to our annual Fall Induction Ceremony.</p>
                    </div>
                    <div class="flex flex-wrap gap-3">
                        <button onclick="openBylawsModal()" class="bg-white/10 hover:bg-white/20 text-white border border-white/20 text-xs font-bold uppercase tracking-wider px-4 py-3 rounded-xl transition-all">
                            Read By-Laws
                        </button>
                        <button onclick="openNominationModal()" class="bg-lphsCarolina hover:bg-white text-lphsNavy text-xs font-bold uppercase tracking-wider px-5 py-3 rounded-xl shadow-lg transition-all">
                            Submit a Nomination
                        </button>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                    <div class="bg-lphsNavyDark p-5 rounded-xl border-l-4 border-lphsCarolina">
                        <span class="text-xs font-extrabold uppercase tracking-wider text-lphsCarolina">March – April</span>
                        <h4 class="font-serif font-bold text-white text-base mt-1">Public Nomination Window</h4>
                        <p class="text-xs text-slate-300 mt-2 leading-relaxed">Community submits nominations for Athletes, Coaches, Teams, Alumni, and Contributors.</p>
                    </div>
                    <div class="bg-lphsNavyDark p-5 rounded-xl border-l-4 border-lphsCarolina">
                        <span class="text-xs font-extrabold uppercase tracking-wider text-lphsCarolina">May</span>
                        <h4 class="font-serif font-bold text-white text-base mt-1">Committee Evaluation</h4>
                        <p class="text-xs text-slate-300 mt-2 leading-relaxed">Executive Committee reviews all submissions, verifies records, and selects the incoming class.</p>
                    </div>
                    <div class="bg-lphsNavyDark p-5 rounded-xl border-l-4 border-white">
                        <span class="text-xs font-extrabold uppercase tracking-wider text-lphsCarolinaLight">June</span>
                        <h4 class="font-serif font-bold text-white text-base mt-1">Inductee Announcement</h4>
                        <p class="text-xs text-slate-300 mt-2 leading-relaxed">The newest Hall of Fame class is formally announced to the La Plata community.</p>
                    </div>
                    <div class="bg-lphsNavyDark p-5 rounded-xl border-l-4 border-white">
                        <span class="text-xs font-extrabold uppercase tracking-wider text-lphsCarolinaLight">Fall</span>
                        <h4 class="font-serif font-bold text-white text-base mt-1">Induction Ceremony</h4>
                        <p class="text-xs text-slate-300 mt-2 leading-relaxed">Formal ceremony and halftime stadium recognition celebrating their enduring impact.</p>
                    </div>
                </div>
            </div>

        </div>
    </section>

    <!-- Hall of Fame Committee & Contact Footer -->
    <footer id="committee" class="bg-lphsNavyDark text-slate-300 pt-16 pb-12 border-t border-lphsCarolina/20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            
            <div class="mb-12">
                <div class="flex flex-col sm:flex-row sm:items-end justify-between border-b border-lphsCarolina/20 pb-6 mb-8">
                    <div>
                        <span class="text-lphsCarolina text-xs font-bold uppercase tracking-widest">Governance & Stewardship</span>
                        <h2 class="font-serif text-2xl sm:text-3xl font-bold text-white mt-1">Hall of Fame Committee</h2>
                    </div>
                    <div class="mt-4 sm:mt-0 text-sm">
                        <span class="text-slate-400">Questions or Historical Records?</span>
                        <a href="mailto:kdbarry@ccboe.com" class="ml-1.5 text-lphsCarolina hover:text-white font-semibold underline">kdbarry@ccboe.com</a>
                    </div>
                </div>

                <!-- Committee Members Grid -->
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
                    
                    <!-- Kevin Barry -->
                    <div class="bg-lphsNavy/60 border border-lphsCarolina/15 rounded-xl p-5">
                        <div class="flex items-center justify-between mb-1">
                            <h3 class="font-serif font-bold text-white text-base">Kevin Barry</h3>
                            <span class="text-[11px] font-bold uppercase tracking-wider bg-lphsCarolina text-lphsNavyDark px-2.5 py-0.5 rounded-full">Committee Chair</span>
                        </div>
                        <p class="text-xs text-slate-300 leading-relaxed mt-2">
                            Social Studies Department Chair and Teacher at La Plata High School; Girls Varsity Soccer Coach (2006–Present).
                        </p>
                    </div>

                    <!-- Chris Butler -->
                    <div class="bg-lphsNavy/60 border border-lphsCarolina/15 rounded-xl p-5">
                        <h3 class="font-serif font-bold text-white text-base mb-1">Chris Butler</h3>
                        <p class="text-xs text-slate-300 leading-relaxed mt-2">
                            Current Athletic Director and educator since 1993; Former Head Coach for Boys and Girls Soccer; Former Swimming and Baseball Coach.
                        </p>
                    </div>

                    <!-- Matt Chisholm -->
                    <div class="bg-lphsNavy/60 border border-lphsCarolina/15 rounded-xl p-5">
                        <h3 class="font-serif font-bold text-white text-base mb-1">Matt Chisholm</h3>
                        <p class="text-xs text-slate-300 leading-relaxed mt-2">
                            LPHS Class of '04 and current Resource Teacher; Head Varsity Tennis Coach; former four-sport athlete in Soccer, Cross Country, Indoor Track, and Tennis.
                        </p>
                    </div>

                    <!-- Patty Willett -->
                    <div class="bg-lphsNavy/60 border border-lphsCarolina/15 rounded-xl p-5">
                        <h3 class="font-serif font-bold text-white text-base mb-1">Patty Willett</h3>
                        <p class="text-xs text-slate-300 leading-relaxed mt-2">
                            LPHS Class of '94; four-year soccer player and member of the inaugural Varsity Girls Soccer team, as well as a multi-sport athlete in Basketball and Tennis.
                        </p>
                    </div>

                    <!-- Lisa Barrett -->
                    <div class="bg-lphsNavy/60 border border-lphsCarolina/15 rounded-xl p-5">
                        <h3 class="font-serif font-bold text-white text-base mb-1">Lisa Barrett</h3>
                        <p class="text-xs text-slate-300 leading-relaxed mt-2">
                            LPHS Class of '97 and current LPHS Athletic Booster Club President; former athlete for the Warrior Field Hockey program.
                        </p>
                    </div>

                    <!-- Booster Club Support Card -->
                    <div class="bg-gradient-to-br from-lphsNavyLight to-lphsNavy border border-lphsCarolina/30 rounded-xl p-5 flex flex-col justify-between">
                        <div>
                            <span class="text-[11px] font-bold uppercase tracking-wider text-lphsCarolina">Support Current Warriors</span>
                            <h3 class="font-serif font-bold text-white text-base mt-1">LPHS Athletic Boosters</h3>
                            <p class="text-xs text-slate-200 leading-relaxed mt-1.5">
                                Supporting student-athletes and facility upgrades, including the LPHS Weight Room Renovation Project.
                            </p>
                        </div>
                        <button onclick="openBylawsModal()" class="mt-3 text-left text-xs font-bold text-lphsCarolina hover:text-white inline-flex items-center">
                            View Hall of Fame By-Laws &rarr;
                        </button>
                    </div>

                </div>
            </div>

            <!-- Bottom Copyright Bar -->
            <div class="pt-8 border-t border-lphsCarolina/15 flex flex-col sm:flex-row justify-between items-center gap-4 text-xs text-slate-400">
                <p>&copy; 2026 La Plata High School Athletic Hall of Fame • 6035 Radio Station Rd, La Plata, MD 20646</p>
                <p class="font-serif text-lphsCarolina font-semibold tracking-wider">ONCE A WARRIOR, ALWAYS A WARRIOR</p>
            </div>
        </div>
    </footer>

    <!-- ===================================================================== -->
    <!-- MODAL 1: OFFICIAL INDUCTEE PLAQUE MODAL                               -->
    <!-- ===================================================================== -->
    <div id="plaque-modal" class="fixed inset-0 z-50 hidden overflow-y-auto bg-lphsNavyDark/85 backdrop-blur-sm p-3 sm:p-6 flex items-center justify-center" role="dialog" aria-modal="true" aria-labelledby="modal-title">
        <div class="relative w-full max-w-3xl bg-white rounded-2xl shadow-2xl border-4 border-lphsCarolina overflow-hidden my-auto transform transition-all">
            
            <!-- Plaque Top Banner -->
            <div class="bg-gradient-to-r from-lphsNavyDark via-lphsNavy to-lphsNavyLight px-6 py-6 sm:px-8 sm:py-7 text-white relative border-b-2 border-lphsCarolina">
                <button onclick="closePlaqueModal()" class="absolute top-4 right-4 p-2 rounded-full bg-white/10 hover:bg-white/25 text-white transition-colors" aria-label="Close Plaque">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
                    </svg>
                </button>

                <div class="flex flex-wrap items-center gap-2 mb-2">
                    <span id="modal-class-badge" class="text-[11px] font-extrabold uppercase tracking-widest bg-lphsCarolina text-lphsNavyDark px-3 py-0.5 rounded-full">Class of 2026</span>
                    <span id="modal-category-badge" class="text-[11px] font-bold uppercase tracking-wider bg-white/15 text-white border border-lphsCarolina/50 px-3 py-0.5 rounded-full">Athlete</span>
                    <span id="modal-era-badge" class="text-[11px] font-medium text-lphsCarolinaLight px-2 py-0.5">Modern Era</span>
                </div>

                <h2 id="modal-title" class="font-serif text-2xl sm:text-3xl font-extrabold text-white tracking-wide">Inductee Name</h2>
                <p id="modal-subtitle" class="text-lphsCarolina font-semibold text-sm sm:text-base mt-1">Class of 1990 • Track & Field</p>
            </div>

            <!-- Plaque Body -->
            <div class="p-6 sm:p-8 space-y-6 max-h-[75vh] overflow-y-auto">
                
                <!-- Headline Banner -->
                <div class="bg-slate-100 border-l-4 border-lphsNavy p-4 rounded-r-xl">
                    <p id="modal-headline" class="font-serif font-bold text-lphsNavy text-sm sm:text-base"></p>
                </div>

                <!-- Career Achievements Bullets -->
                <div>
                    <h3 class="text-xs font-extrabold uppercase tracking-widest text-slate-400 mb-3">Career Highlights & Records</h3>
                    <ul id="modal-bullets" class="space-y-2.5 text-sm sm:text-base text-slate-800">
                        <!-- Populated via JS -->
                    </ul>
                </div>

                <!-- Ceremony Narrative Biography -->
                <div class="pt-4 border-t border-slate-200">
                    <h3 class="text-xs font-extrabold uppercase tracking-widest text-slate-400 mb-2">Official Hall of Fame Citation</h3>
                    <p id="modal-bio" class="text-sm sm:text-base text-slate-600 leading-relaxed"></p>
                </div>

                <!-- Ceremony Video / Media Box -->
                <div class="bg-lphsNavy/5 border border-lphsNavy/15 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div class="flex items-center space-x-3">
                        <div class="w-10 h-10 rounded-full bg-lphsNavy text-lphsCarolina flex items-center justify-center shrink-0">
                            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
                                <path d="M6.3 2.841A1.5 1.5 0 004 4.11V15.89a1.5 1.5 0 002.3 1.269l9.344-5.89a1.5 1.5 0 000-2.538L6.3 2.84z"/>
                            </svg>
                        </div>
                        <div>
                            <p class="text-sm font-bold text-lphsNavy">2026 Induction Ceremony Archive</p>
                            <p id="modal-presenter" class="text-xs text-slate-500">Presented September 25, 2026 at La Plata High School</p>
                        </div>
                    </div>
                    <button onclick="copyPlaqueLink()" id="copy-link-btn" class="bg-lphsNavy hover:bg-lphsNavyLight text-white text-xs font-bold px-4 py-2.5 rounded-lg transition-colors shrink-0">
                        Copy Share Link
                    </button>
                </div>

            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 2: SUBMIT A NOMINATION MODAL                                    -->
    <!-- ===================================================================== -->
    <div id="nomination-modal" class="fixed inset-0 z-50 hidden overflow-y-auto bg-lphsNavyDark/85 backdrop-blur-sm p-4 flex items-center justify-center" role="dialog" aria-modal="true">
        <div class="relative w-full max-w-xl bg-white rounded-2xl shadow-2xl border-2 border-lphsCarolina overflow-hidden my-auto">
            <div class="bg-lphsNavy px-6 py-5 text-white flex justify-between items-center">
                <div>
                    <h3 class="font-serif text-xl font-bold">Nominate a Warrior</h3>
                    <p class="text-xs text-lphsCarolina mt-0.5">La Plata High School Athletic Hall of Fame</p>
                </div>
                <button onclick="closeNominationModal()" class="p-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-white" aria-label="Close Nomination Form">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>

            <form id="nomination-form" onsubmit="handleNominationSubmit(event)" class="p-6 space-y-4">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Nominee Full Name *</label>
                        <input type="text" id="nom-name" required placeholder="e.g., Jane Doe" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-lphsNavy focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Grad Year / Coaching Tenure *</label>
                        <input type="text" id="nom-year" required placeholder="e.g., Class of 2012" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-lphsNavy focus:outline-none">
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Category *</label>
                        <select id="nom-cat" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-lphsNavy focus:outline-none">
                            <option value="Athlete">Individual Athlete (5+ yrs post-grad)</option>
                            <option value="Coach">Coach (2+ yrs retired from sport)</option>
                            <option value="Championship Team">Championship Team (5+ yrs post-grad)</option>
                            <option value="Alumni / Supporter">Alumni / Contributor</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Sport(s) *</label>
                        <input type="text" id="nom-sport" required placeholder="e.g., Field Hockey, Basketball" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-lphsNavy focus:outline-none">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Key Achievements & Honors *</label>
                    <textarea id="nom-achievements" rows="3" required placeholder="List State/Regional/SMAC titles, All-Met/All-State honors, school records, or collegiate/pro accomplishments..." class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-lphsNavy focus:outline-none"></textarea>
                </div>

                <div>
                    <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Your Name & Email *</label>
                    <input type="text" id="nom-submitter" required placeholder="Your Name (email@example.com)" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:ring-2 focus:ring-lphsNavy focus:outline-none">
                </div>

                <div id="nom-feedback" class="hidden bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs p-3 rounded-xl"></div>

                <div class="flex flex-col sm:flex-row justify-end gap-3 pt-2">
                    <button type="button" onclick="closeNominationModal()" class="px-4 py-2.5 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100">Cancel</button>
                    <button type="submit" class="bg-lphsNavy hover:bg-lphsNavyLight text-white text-xs font-bold uppercase tracking-wider px-6 py-3 rounded-xl shadow">
                        Prepare Official Email Submission
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 3: HALL OF FAME BY-LAWS MODAL                                   -->
    <!-- ===================================================================== -->
    <div id="bylaws-modal" class="fixed inset-0 z-50 hidden overflow-y-auto bg-lphsNavyDark/85 backdrop-blur-sm p-4 flex items-center justify-center" role="dialog" aria-modal="true">
        <div class="relative w-full max-w-2xl bg-white rounded-2xl shadow-2xl border-2 border-lphsNavy overflow-hidden my-auto">
            <div class="bg-lphsNavy px-6 py-5 text-white flex justify-between items-center">
                <div>
                    <h3 class="font-serif text-xl font-bold">LPHS Athletic Hall of Fame By-Laws</h3>
                    <p class="text-xs text-lphsCarolina mt-0.5">Summary of Governance & Selection Criteria</p>
                </div>
                <button onclick="closeBylawsModal()" class="p-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-white" aria-label="Close By-Laws">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>
            <div class="p-6 space-y-4 text-sm text-slate-700 max-h-[70vh] overflow-y-auto leading-relaxed">
                <p><strong class="text-lphsNavy">Article I — Mission:</strong> The La Plata High School Athletic Hall of Fame exists to recognize and honor student-athletes, coaches, teams, and contributors who have brought distinction, pride, and lasting excellence to La Plata High School athletics.</p>
                <p><strong class="text-lphsNavy">Article II — Categories & Waiting Periods:</strong><br>
                • <em>Student-Athletes & Teams:</em> Must have graduated from LPHS at least five (5) years prior to nomination.<br>
                • <em>Coaches:</em> Must have retired from coaching the nominated sport at LPHS for at least two (2) years.<br>
                • <em>Alumni & Contributors:</em> Recognized for extraordinary service to Warrior athletics or distinguished post-secondary athletic leadership.</p>
                <p><strong class="text-lphsNavy">Article III — Historical Balance:</strong> The Executive Committee maintains balanced representation between the Historic Era (Pre-1979) and the Modern Era (Post-1979).</p>
                <p><strong class="text-lphsNavy">Article IV — Character & Integrity:</strong> All nominees must exemplify high standards of sportsmanship, citizenship, and integrity both during their time at LPHS and in their subsequent careers.</p>
                <div class="bg-slate-100 p-4 rounded-xl text-xs text-slate-600">
                    For a complete copy of the governing charter or to submit supporting archival documents, contact Committee Chair Kevin Barry at <a href="mailto:kdbarry@ccboe.com" class="text-lphsNavy font-bold underline">kdbarry@ccboe.com</a>.
                </div>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- DATA & INTERACTIVE APPLICATION LOGIC                                  -->
    <!-- ===================================================================== -->
    <script>
        /**
         * SCALABLE DATABASE: INDUCTEES
         * To add Class of 2027+ inductees, simply append a new object to this array
         * and add the new class year option to the #class-filter <select> dropdown.
         */
        const INDUCTEES = [
            {
                id: "1977-girls-basketball",
                name: "1977 Girls Basketball Team",
                subtitle: "1977 MPSSAA State Champions • 21–1 Record",
                classYear: "Class of 2026",
                category: "Championship Teams",
                era: "Historic Era (Pre-1979)",
                sports: ["Girls Basketball"],
                headline: "First MPSSAA State Championship Team in La Plata High School History",
                presenter: "Presented by Sheila Makle & 1977 Team Members",
                bullets: [
                    "1st MPSSAA State Championship Team in La Plata High School history",
                    "Capped a historic, dominant campaign with an extraordinary 21–1 record",
                    "SMAC & District Champions, sweeping through regional play to claim the state crown",
                    "Pioneered women's athletics at LPHS and set the gold standard for Warrior team sports"
                ],
                bio: "The 1977 Girls Basketball Team stands forever as the very first MPSSAA State Champions in La Plata High School history. Finishing their historic season with an extraordinary 21–1 record, this trailblazing squad dominated the Southern Maryland Athletic Conference, swept through regional competition, and brought home the state trophy—proving what was possible for women's athletics in Charles County and inspiring generations of Warriors."
            },
            {
                id: "don-money",
                name: "Don Money",
                subtitle: "Class of 1965 • Baseball",
                classYear: "Class of 2026",
                category: "Athletes",
                era: "Historic Era (Pre-1979)",
                sports: ["Baseball"],
                headline: "4-Time MLB All-Star & 16-Year Major League Veteran",
                presenter: "Presented by Committee Chair Kevin Barry",
                bullets: [
                    "Known locally as 'General' and 'the La Plata Babe Ruth'—a cool-headed, bashful standout",
                    "Senior season at LPHS: .512 batting average, led team in hits, triples, and home runs, plus 4 wins and 62 strikeouts on the mound",
                    "Forged a stellar 16-year Major League Baseball career with the Philadelphia Phillies and Milwaukee Brewers",
                    "4-Time MLB All-Star; set MLB record with 86 consecutive errorless games at third base",
                    "Hit the first home run in Veterans Stadium history; inducted into the Milwaukee Brewers Wall of Honor"
                ],
                bio: "Long before he became a household name across Major League Baseball, Don Money was known in La Plata as 'General' and 'the La Plata Babe Ruth.' Following a dominant senior season in 1965 where he hit .512 and starred both at the plate and on the mound, Don embarked on a 16-year Big League career. A four-time MLB All-Star and defensive record-holder at third base, his enduring legacy is enshrined on the Milwaukee Brewers Wall of Honor and back home at La Plata High School."
            },
            {
                id: "matt-dyson",
                name: "Matt Dyson",
                subtitle: "Class of 1990 • Football, Basketball, Soccer, Track & Field",
                classYear: "Class of 2026",
                category: "Athletes",
                era: "Modern Era (Post-1979)",
                sports: ["Football", "Track & Field", "Basketball", "Soccer"],
                headline: "1990 State Discus Champion, All-Big Ten Linebacker & NFL Draft Pick",
                presenter: "Presented by Committee Chair Kevin Barry",
                bullets: [
                    "4-Sport LPHS Varsity Athlete (Football, Basketball, Soccer, Track & Field)",
                    "1990 MPSSAA State Champion in the Discus",
                    "First-Team All-Big Ten Linebacker at the University of Michigan",
                    "Named Defensive MVP of the 1994 Holiday Bowl for the Wolverines",
                    "Selected in the 1995 NFL Draft by the Oakland Raiders"
                ],
                bio: "A premier four-sport athlete at La Plata High School, Matt Dyson combined rare size, agility, and competitive drive across Football, Basketball, Soccer, and Track & Field—capturing the 1990 MPSSAA State Championship in the discus. He carried that dominance to the University of Michigan, earning First-Team All-Big Ten honors and 1994 Holiday Bowl Defensive MVP accolades before being drafted into the NFL by the Oakland Raiders in 1995."
            },
            {
                id: "tom-ross",
                name: "Tom Ross",
                subtitle: "Class of 1990 • Cross Country & Track & Field",
                classYear: "Class of 2026",
                category: "Athletes",
                era: "Modern Era (Post-1979)",
                sports: ["Cross Country", "Track & Field"],
                headline: "3-Time Individual Class 4A State Champion",
                presenter: "Presented by Committee Chair Kevin Barry",
                bullets: [
                    "3-Time Individual Class 4A State Champion (1989 Cross Country, 1990 Indoor 1600m, 1990 Outdoor 1600m)",
                    "3-Time Regional and SMAC Individual Champion under Coach Richard E. Williams",
                    "Multi-time Washington Post All-Met distance runner",
                    "Competed at the NCAA Division I level for Penn State University",
                    "Currently serves as Chief Financial Officer for Brooks Running"
                ],
                bio: "Under the mentorship of Coach Richard E. Williams, Tom Ross established himself as one of Maryland's premier distance runners, sweeping three consecutive Class 4A Individual State Championships across the 1989 Cross Country, 1990 Indoor 1600m, and 1990 Outdoor 1600m meets. He went on to run NCAA Division I track and cross country at Penn State University and continues his lifelong connection to the sport as CFO of Brooks Running."
            },
            {
                id: "titus-green",
                name: "Titus Green",
                subtitle: "Class of 2001 • Football & Track & Field",
                classYear: "Class of 2026",
                category: "Athletes",
                era: "Modern Era (Post-1979)",
                sports: ["Football", "Track & Field"],
                headline: "2x MPSSAA Track State Champion & All-State Two-Way Football Star",
                presenter: "Presented by Father Joseph Green, Sirius Green & Luna Green",
                bullets: [
                    "2-Time MPSSAA State Champion in Track & Field (2001 200m Dash & Long Jump)",
                    "Set the LPHS Long Jump school record at 23 ft 0.75 in—a mark that stood for over two decades",
                    "All-State, All-SMAC, and All-County Football standout with over 4,000 all-purpose yards and 400 career tackles (including a 32-tackle game)",
                    "Played NCAA Division I football at Virginia Military Institute (VMI)",
                    "Returned home to coach and mentor youth and LPHS football athletes"
                ],
                bio: "Titus Green delivered explosive athleticism across both the gridiron and the track. As a senior in 2001, he captured MPSSAA State Championships in both the 200-meter dash and the long jump—setting a school record of 23 feet, 0.75 inches—while amassing over 4,000 all-purpose yards and 400 tackles in football. After playing Division I football at VMI, Titus returned to serve his community as a dedicated coach and mentor."
            },
            {
                id: "eric-jobe",
                name: "Eric Jobe",
                subtitle: "Class of 2006 • Wrestling & Football",
                classYear: "Class of 2026",
                category: "Athletes",
                era: "Modern Era (Post-1979)",
                sports: ["Wrestling", "Football"],
                headline: "First Individual Wrestling State Champion in LPHS History & WVU Starter",
                presenter: "Presented by Jon Pankhurst",
                bullets: [
                    "2006 MPSSAA Heavyweight Wrestling State Champion—the first individual wrestling state champion in La Plata High School history",
                    "Regional Champion and 2-Time MPSSAA State Medalist on the mat",
                    "Multiple-time All-SMAC & All-County Football selection as a dominant two-way lineman",
                    "Went on to become a 3-year starting offensive lineman at West Virginia University"
                ],
                bio: "Eric Jobe exemplified pure multi-sport toughness and grit. A dominant two-way force on the football field earning All-SMAC and All-County honors, Eric etched his name into school history in 2006 by becoming La Plata's very first individual MPSSAA Wrestling State Champion (Heavyweight). He carried that relentless work ethic to the Big East, becoming a three-year starting offensive lineman for West Virginia University."
            },
            {
                id: "lillian-reese",
                name: "Lillian Reese",
                subtitle: "Class of 2016 • Track & Field",
                classYear: "Class of 2026",
                category: "Athletes",
                era: "Modern Era (Post-1979)",
                sports: ["Track & Field"],
                headline: "4-Time MPSSAA Individual State Champion & 18-Time Championship Titlist",
                presenter: "Presented by Committee Chair Kevin Barry",
                bullets: [
                    "4-Time MPSSAA Individual State Champion across Triple Jump, High Jump, and Long Jump",
                    "Amassed 18 individual championship titles and 16 championship runner-up finishes during her Warrior career",
                    "Placed 9th nationally in the Pentathlon at New Balance Indoor Nationals",
                    "Named La Plata High School Female Student-Athlete of the Year"
                ],
                bio: "One of the most decorated field athletes in Southern Maryland history, Lillian Reese dominated jumping events throughout her career at La Plata High School. Capturing four MPSSAA Individual State Championships across the triple jump, high jump, and long jump alongside 18 career championship titles, she earned national recognition with a 9th-place finish in the Pentathlon at New Balance Indoor Nationals."
            },
            {
                id: "don-cooke",
                name: "Don Cooke",
                subtitle: "1974–2000 • Baseball Coach, Athletic Director & Principal",
                classYear: "Class of 2026",
                category: "Coaches",
                era: "Historic Era (Pre-1979)",
                sports: ["Baseball", "Athletic Administration"],
                headline: "26 Years at LPHS, 4x SMAC Coach of the Year & MPSSAA President",
                presenter: "Presented by Committee Chair Kevin Barry",
                bullets: [
                    "Head Baseball Coach (1974–1980) and 4-Time SMAC Coach of the Year",
                    "Served 26 years at La Plata High School as Head Coach, Athletic Director, and Principal",
                    "Served as Charles County Supervisor of Athletics and President of the MPSSAA",
                    "Championed the creation of Maryland's statewide 'Minds in Motion' scholar-athlete award",
                    "Inducted into the Maryland State Athletic Directors Association Hall of Fame (1996)"
                ],
                bio: "For 26 years, Don Cooke shaped the culture and competitive standard of La Plata High School—serving sequentially as a 4-time SMAC Coach of the Year in baseball, Athletic Director, and Principal. His leadership extended across the entire state as Charles County Supervisor of Athletics and MPSSAA President, where he helped establish the 'Minds in Motion' program honoring academic and athletic excellence."
            },
            {
                id: "todd-sharp",
                name: "Todd Sharp",
                subtitle: "2000–2011 • Head Wrestling Coach",
                classYear: "Class of 2026",
                category: "Coaches",
                era: "Modern Era (Post-1979)",
                sports: ["Wrestling"],
                headline: "185–20 Career Dual Record, 6 State Team Titles & 7 Individual State Champs",
                presenter: "Presented by Cameron Butler",
                bullets: [
                    "Compiled a staggering 185–20 career dual-meet record (with roughly a quarter of losses coming against elite Pennsylvania opponents)",
                    "Led La Plata to 6 Maryland State Team Championships (3 Dual Meet Tournament Titles & 3 State Tournament Titles)",
                    "Captured 9 SMAC Championships and 8 South Regional Tournament Titles",
                    "Coached La Plata's first 7 individual State Champion wrestlers (zero existed prior to his tenure)"
                ],
                bio: "Coach Todd Sharp transformed La Plata Wrestling into a statewide powerhouse. Over his tenure, the Warriors compiled an extraordinary 185–20 dual-meet record, capturing 9 SMAC titles, 8 South Regional crowns, and 6 Maryland State Team Championships. Prior to his arrival, LPHS had never produced an individual wrestling state champion; by the end of his reign, he had coached 7 individual state champions."
            },
            {
                id: "richard-williams",
                name: "Richard E. Williams",
                subtitle: "1978–2016 • Cross Country & Track & Field Coach",
                classYear: "Class of 2026",
                category: "Coaches",
                era: "Modern Era (Post-1979)",
                sports: ["Cross Country", "Indoor Track", "Outdoor Track"],
                headline: "38 Years of Leadership, 31 SMAC Titles, 16 Regional Titles & 4 State Team Titles",
                presenter: "Presented by Zakiya Schott",
                bullets: [
                    "Dedicated 38 years (1978–2016) leading Warrior Cross Country, Indoor Track, and Outdoor Track & Field",
                    "Won 4 State Team Championships and 1 State Team Runner-Up finish",
                    "Captured 16 Regional Team Titles (15 Runner-Up) and 31 SMAC Team Championships (17 Runner-Up)",
                    "Coached 20 Individual State Champions, 17 Washington Post All-Met selections, and hundreds of State Qualifiers",
                    "Named SMAC Coach of the Year 17 times"
                ],
                bio: "For nearly four decades from 1978 to 2016, Coach Richard E. Williams was the heartbeat of La Plata distance running and track & field. Leading the Warriors to 31 SMAC Team Championships, 16 Regional Titles, and 4 State Team Championships, he mentored 20 individual state champions and 17 All-Met athletes while building lifelong relationships rooted in character, discipline, and Warrior pride."
            }
        ];

        // Application Filter State
        let currentCategory = "All";
        let currentEra = "All";
        let activeInducteeId = null;

        // Initialize Page
        document.addEventListener("DOMContentLoaded", () => {
            filterInductees();
            
            // Check URL hash to auto-open a shared plaque if present
            if (window.location.hash && window.location.hash.startsWith("#plaque-")) {
                const targetId = window.location.hash.replace("#plaque-", "");
                const exists = INDUCTEES.find(i => i.id === targetId);
                if (exists) {
                    openPlaqueModal(targetId);
                }
            }
        });

        // Toggle Mobile Navigation
        function toggleMobileMenu() {
            const menu = document.getElementById("mobile-menu");
            menu.classList.toggle("hidden");
        }

        // Category Filter Handler
        function setCategoryFilter(category) {
            currentCategory = category;
            document.querySelectorAll(".cat-pill").forEach(btn => {
                if (btn.dataset.cat === category) {
                    btn.className = "cat-pill px-3.5 py-2 rounded-lg text-xs font-bold transition-all bg-lphsNavy text-white shadow-sm";
                } else {
                    btn.className = "cat-pill px-3.5 py-2 rounded-lg text-xs font-semibold transition-all bg-slate-100 text-slate-700 hover:bg-lphsCarolina/30 hover:text-lphsNavy";
                }
            });
            filterInductees();
        }

        // Era Filter Handler
        function setEraFilter(era) {
            currentEra = era;
            document.querySelectorAll(".era-pill").forEach(btn => {
                if (btn.dataset.era === era) {
                    btn.className = "era-pill px-3.5 py-2 rounded-lg text-xs font-bold transition-all bg-lphsCarolina text-lphsNavy shadow-sm";
                } else {
                    btn.className = "era-pill px-3.5 py-2 rounded-lg text-xs font-semibold transition-all bg-slate-100 text-slate-700 hover:bg-lphsCarolina/30 hover:text-lphsNavy";
                }
            });
            filterInductees();
        }

        // Reset All Filters
        function resetFilters() {
            document.getElementById("search-input").value = "";
            document.getElementById("class-filter").value = "All";
            setCategoryFilter("All");
            setEraFilter("All");
        }

        // Main Filter & Render Function
        function filterInductees() {
            const query = document.getElementById("search-input").value.toLowerCase().trim();
            const selectedClass = document.getElementById("class-filter").value;

            const filtered = INDUCTEES.filter(person => {
                const matchesCategory = currentCategory === "All" || person.category === currentCategory;
                const matchesEra = currentEra === "All" || person.era === currentEra;
                const matchesClass = selectedClass === "All" || person.classYear === selectedClass;

                const searchableText = [
                    person.name,
                    person.subtitle,
                    person.category,
                    person.era,
                    person.headline,
                    ...person.sports,
                    ...person.bullets
                ].join(" ").toLowerCase();

                const matchesQuery = query === "" || searchableText.includes(query);

                return matchesCategory && matchesEra && matchesClass && matchesQuery;
            });

            renderGrid(filtered);
            updateFilterStatus(filtered.length, query, selectedClass);
        }

        // Update Results Count & Reset Button Visibility
        function updateFilterStatus(count, query, selectedClass) {
            const countEl = document.getElementById("results-count");
            const resetBtn = document.getElementById("reset-filters-btn");
            
            countEl.textContent = `Showing ${count} ${count === 1 ? "Inductee" : "Inductees"}`;
            
            const isFiltered = query !== "" || currentCategory !== "All" || currentEra !== "All" || selectedClass !== "Class of 2026";
            if (isFiltered) {
                resetBtn.classList.remove("hidden");
            } else {
                resetBtn.classList.add("hidden");
            }
        }

        // Render Inductee Plaque Cards
        function renderGrid(list) {
            const grid = document.getElementById("inductees-grid");
            const emptyState = document.getElementById("empty-state");

            if (list.length === 0) {
                grid.innerHTML = "";
                emptyState.classList.remove("hidden");
                return;
            }

            emptyState.classList.add("hidden");
            grid.innerHTML = list.map(person => {
                const sportTags = person.sports.map(s => 
                    `<span class="text-[11px] font-semibold bg-slate-100 text-lphsNavy px-2.5 py-1 rounded-md">${s}</span>`
                ).join("");

                return `
                    <article onclick="openPlaqueModal('${person.id}')" class="group cursor-pointer bg-white rounded-2xl border-2 border-slate-200 hover:border-lphsCarolina shadow-sm hover:shadow-xl transition-all duration-300 flex flex-col justify-between overflow-hidden transform hover:-translate-y-1">
                        <div>
                            <!-- Plaque Header Band -->
                            <div class="bg-gradient-to-r from-lphsNavyDark to-lphsNavy px-5 py-4 border-b-2 border-lphsCarolina flex justify-between items-center">
                                <span class="text-[11px] font-extrabold uppercase tracking-wider text-lphsCarolina">${person.category}</span>
                                <span class="text-[11px] font-bold bg-white/15 text-white border border-lphsCarolina/40 px-2.5 py-0.5 rounded-full">${person.classYear}</span>
                            </div>

                            <!-- Card Content -->
                            <div class="p-6">
                                <div class="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-1">${person.era}</div>
                                <h3 class="font-serif text-xl font-extrabold text-lphsNavy group-hover:text-blue-900 transition-colors">${person.name}</h3>
                                <p class="text-xs font-semibold text-slate-500 mt-0.5">${person.subtitle}</p>

                                <p class="mt-4 text-sm font-medium text-slate-700 leading-relaxed border-l-2 border-lphsCarolina pl-3">
                                    ${person.headline}
                                </p>

                                <div class="flex flex-wrap gap-1.5 mt-4">
                                    ${sportTags}
                                </div>
                            </div>
                        </div>

                        <!-- Card Footer Action -->
                        <div class="px-6 py-3.5 bg-slate-50 border-t border-slate-100 flex items-center justify-between group-hover:bg-lphsCarolina/15 transition-colors">
                            <span class="text-xs font-bold uppercase tracking-wider text-lphsNavy">View Official Plaque</span>
                            <svg class="w-4 h-4 text-lphsNavy transform group-hover:translate-x-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M9 5l7 7-7 7"/>
                            </svg>
                        </div>
                    </article>
                `;
            }).join("");
        }

        // Open Full-Screen Inductee Plaque Modal
        function openPlaqueModal(id) {
            const person = INDUCTEES.find(item => item.id === id);
            if (!person) return;

            activeInducteeId = id;
            document.getElementById("modal-class-badge").textContent = person.classYear;
            document.getElementById("modal-category-badge").textContent = person.category;
            document.getElementById("modal-era-badge").textContent = person.era;
            document.getElementById("modal-title").textContent = person.name;
            document.getElementById("modal-subtitle").textContent = person.subtitle;
            document.getElementById("modal-headline").textContent = person.headline;
            document.getElementById("modal-bio").textContent = person.bio;
            document.getElementById("modal-presenter").textContent = `${person.presenter} • September 25, 2026`;

            const bulletsContainer = document.getElementById("modal-bullets");
            bulletsContainer.innerHTML = person.bullets.map(b => `
                <li class="flex items-start space-x-3">
                    <span class="w-5 h-5 rounded-full bg-lphsNavy text-lphsCarolina text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">★</span>
                    <span>${b}</span>
                </li>
            `).join("");

            const modal = document.getElementById("plaque-modal");
            modal.classList.remove("hidden");
            document.body.style.overflow = "hidden";
            history.replaceState(null, null, `#plaque-${id}`);
        }

        // Close Plaque Modal
        function closePlaqueModal() {
            document.getElementById("plaque-modal").classList.add("hidden");
            document.body.style.overflow = "";
            activeInducteeId = null;
            history.replaceState(null, null, window.location.pathname);
        }

        // Copy Direct Share Link to Clipboard (iFrame & GitHub Pages safe)
        function copyPlaqueLink() {
            if (!activeInducteeId) return;
            const shareUrl = `${window.location.origin}${window.location.pathname}#plaque-${activeInducteeId}`;
            const tempInput = document.createElement("input");
            tempInput.value = shareUrl;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand("copy");
            document.body.removeChild(tempInput);

            const btn = document.getElementById("copy-link-btn");
            const originalText = btn.textContent;
            btn.textContent = "Link Copied!";
            btn.classList.add("bg-emerald-700");
            setTimeout(() => {
                btn.textContent = originalText;
                btn.classList.remove("bg-emerald-700");
            }, 2000);
        }

        // Nomination Modal Controls
        function openNominationModal() {
            document.getElementById("nomination-modal").classList.remove("hidden");
            document.body.style.overflow = "hidden";
        }

        function closeNominationModal() {
            document.getElementById("nomination-modal").classList.add("hidden");
            document.body.style.overflow = "";
            document.getElementById("nom-feedback").classList.add("hidden");
        }

        function handleNominationSubmit(event) {
            event.preventDefault();
            const name = document.getElementById("nom-name").value.trim();
            const year = document.getElementById("nom-year").value.trim();
            const cat = document.getElementById("nom-cat").value;
            const sport = document.getElementById("nom-sport").value.trim();
            const achievements = document.getElementById("nom-achievements").value.trim();
            const submitter = document.getElementById("nom-submitter").value.trim();

            const subject = encodeURIComponent(`LPHS Hall of Fame Nomination: ${name} (${year})`);
            const body = encodeURIComponent(
                `LA PLATA HIGH SCHOOL ATHLETIC HALL OF FAME NOMINATION\n` +
                `----------------------------------------------------\n` +
                `Nominee Name: ${name}\n` +
                `Graduation Year / Tenure: ${year}\n` +
                `Category: ${cat}\n` +
                `Sport(s): ${sport}\n` +
                `Submitted By: ${submitter}\n\n` +
                `Key Achievements & Honors:\n${achievements}\n`
            );

            const feedback = document.getElementById("nom-feedback");
            feedback.innerHTML = `Opening your email client to send this nomination directly to Committee Chair Kevin Barry (<strong>kdbarry@ccboe.com</strong>).`;
            feedback.classList.remove("hidden");

            window.location.href = `mailto:kdbarry@ccboe.com?subject=${subject}&body=${body}`;
        }

        // By-Laws Modal Controls
        function openBylawsModal() {
            document.getElementById("bylaws-modal").classList.remove("hidden");
            document.body.style.overflow = "hidden";
        }

        function closeBylawsModal() {
            document.getElementById("bylaws-modal").classList.add("hidden");
            document.body.style.overflow = "";
        }

        // Close any active modal on Escape key or backdrop click
        document.addEventListener("keydown", (e) => {
            if (e.key === "Escape") {
                closePlaqueModal();
                closeNominationModal();
                closeBylawsModal();
            }
        });

        ["plaque-modal", "nomination-modal", "bylaws-modal"].forEach(modalId => {
            document.getElementById(modalId).addEventListener("click", (e) => {
                if (e.target.id === modalId) {
                    closePlaqueModal();
                    closeNominationModal();
                    closeBylawsModal();
                }
            });
        });
    </script>
</body>
</html>
