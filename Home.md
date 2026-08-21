<!DOCTYPE html>
<html lang="ko" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>세중예다 - 세상의 중심에서 예수를 외치다</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brand: {
                            dark: '#0f172a',
                            navy: '#1e293b',
                            gold: '#f59e0b',
                            lightGold: '#fef3c7',
                            band: '#03cf5d',
                            youtube: '#ff0000'
                        }
                    },
                    fontFamily: {
                        jua: ['Jua', 'sans-serif'],
                        gowun: ['Gowun Dodum', 'sans-serif']
                    }
                }
            }
        }
    </script>
    <!-- FontAwesome 아이콘 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- 구글 폰트: 주아체(Jua) & 고운돋움체(Gowun Dodum) & Noto Sans KR -->
    <link href="https://fonts.googleapis.com/css2?family=Gowun+Dodum&family=Jua&family=Noto+Sans+KR:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Gowun Dodum', 'Noto Sans KR', sans-serif;
            background-color: #f8fafc;
        }
        h1, h2, h3, h4, .font-title, nav, .badge-title {
            font-family: 'Jua', 'Noto Sans KR', sans-serif;
        }
        .hero-bg {
            background: linear-gradient(135deg, rgba(15, 23, 42, 0.95) 0%, rgba(30, 41, 59, 0.9) 100%), 
                        url('https://images.unsplash.com/photo-1511632765486-a01980e01a18?q=80&w=1600&auto=format&fit=crop');
            background-size: cover;
            background-position: center;
        }
        .text-glow {
            text-shadow: 0 0 30px rgba(245, 158, 11, 0.6);
        }
    </style>
</head>
<body class="text-slate-800 antialiased selection:bg-amber-500 selection:text-white">

    <!-- 상단 네비게이션 바 (모든 메뉴 테두리 캡슐 디자인 균일화) -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-slate-900/90 backdrop-blur-md border-b border-slate-800 text-white transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <!-- 로고 -->
                <a href="#" class="flex items-center gap-3 group">
                    <div class="w-11 h-11 rounded-2xl bg-gradient-to-tr from-amber-500 via-amber-400 to-yellow-300 flex items-center justify-center text-slate-950 font-black text-2xl shadow-lg shadow-amber-500/20 group-hover:scale-110 transition-transform">
                        <i class="fa-solid fa-cross"></i>
                    </div>
                    <div>
                        <span class="text-2xl font-jua tracking-wide text-white group-hover:text-amber-400 transition-colors">세중예다</span>
                        <span class="block text-xs text-amber-400/90 font-gowun font-medium tracking-wider">세상의 중심에서 예수를 외치다</span>
                    </div>
                </a>

                <!-- 데스크톱 메뉴 (모든 메뉴에 테두리 및 반투명 캡슐 적용) -->
                <nav class="hidden lg:flex items-center space-x-2 text-sm font-jua">
                    <a href="#vision" class="px-3.5 py-2 rounded-xl text-slate-200 bg-slate-800/60 border border-slate-700/80 hover:border-amber-400 hover:text-amber-300 hover:bg-slate-800 hover:scale-105 transition-all flex items-center gap-1.5 shadow-sm">
                        <span class="text-amber-400">🌟</span> 모토 & 비전
                    </a>
                    <a href="#leader" class="px-3.5 py-2 rounded-xl text-slate-200 bg-slate-800/60 border border-slate-700/80 hover:border-amber-400 hover:text-amber-300 hover:bg-slate-800 hover:scale-105 transition-all flex items-center gap-1.5 shadow-sm">
                        <span class="text-amber-400">👥</span> 섬기는 이들
                    </a>
                    <a href="#worship" class="px-3.5 py-2 rounded-xl text-amber-300 bg-amber-500/15 border border-amber-500/40 hover:bg-amber-500/25 hover:border-amber-300 hover:scale-105 transition-all flex items-center gap-1.5 shadow-sm">
                        <span>🎸</span> 찬양팀 사역
                    </a>
                    <a href="#retreat" class="px-3.5 py-2 rounded-xl text-slate-200 bg-slate-800/60 border border-slate-700/80 hover:border-amber-400 hover:text-amber-300 hover:bg-slate-800 hover:scale-105 transition-all flex items-center gap-1.5 shadow-sm">
                        <span class="text-amber-400">⛺</span> 수련회 안내
                    </a>
                    <a href="#gallery" class="px-3.5 py-2 rounded-xl text-emerald-300 bg-emerald-500/10 border border-emerald-500/30 hover:bg-emerald-500/20 hover:border-emerald-400 hover:scale-105 transition-all flex items-center gap-1.5 shadow-sm">
                        <span class="text-emerald-400">📸</span> 현장 앨범
                    </a>
                    <a href="#video" class="px-3.5 py-2 rounded-xl text-red-300 bg-red-500/10 border border-red-500/30 hover:bg-red-500/20 hover:border-red-400 hover:scale-105 transition-all flex items-center gap-1.5 shadow-sm">
                        <span class="text-red-400">🎥</span> 수련회 영상
                    </a>
                </nav>

                <!-- 우측 빠른 이동 외부버튼 -->
                <div class="hidden xl:flex items-center gap-2.5 font-jua">
                    <a href="https://www.band.us/band/10850434/album" target="_blank" rel="noopener noreferrer" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-medium flex items-center gap-1.5 shadow-md transition-all hover:-translate-y-0.5 border border-emerald-400/30">
                        <i class="fa-solid fa-camera"></i> 밴드 앨범
                    </a>
                    <a href="https://www.youtube.com/@%EC%84%B8%EC%A4%91%EC%98%88%EB%8B%A4/streams" target="_blank" rel="noopener noreferrer" class="px-3.5 py-2 rounded-xl bg-red-600 hover:bg-red-500 text-white text-xs font-medium flex items-center gap-1.5 shadow-md transition-all hover:-translate-y-0.5 border border-red-400/30">
                        <i class="fa-brands fa-youtube"></i> 유튜브 채널
                    </a>
                </div>

                <!-- 모바일 메뉴 버튼 -->
                <div class="lg:hidden">
                    <button id="mobile-menu-btn" class="p-2.5 rounded-xl text-slate-300 hover:text-white hover:bg-slate-800 focus:outline-none border border-slate-700">
                        <i class="fa-solid fa-bars text-2xl"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- 모바일 네비게이션 드롭다운 -->
        <div id="mobile-menu" class="hidden lg:hidden bg-slate-900 border-b border-slate-800 px-4 pt-3 pb-6 space-y-2 font-jua">
            <a href="#vision" class="block px-3.5 py-2.5 rounded-xl bg-slate-800/60 border border-slate-700/80 hover:bg-slate-800 text-slate-200">🌟 모토 & 비전</a>
            <a href="#leader" class="block px-3.5 py-2.5 rounded-xl bg-slate-800/60 border border-slate-700/80 hover:bg-slate-800 text-slate-200">👥 섬기는 이들</a>
            <a href="#worship" class="block px-3.5 py-2.5 rounded-xl bg-amber-500/15 text-amber-300 border border-amber-500/40">🎸 찬양팀 사역</a>
            <a href="#retreat" class="block px-3.5 py-2.5 rounded-xl bg-slate-800/60 border border-slate-700/80 hover:bg-slate-800 text-slate-200">⛺ 수련회 안내</a>
            <a href="#gallery" class="block px-3.5 py-2.5 rounded-xl bg-emerald-500/10 text-emerald-300 border border-emerald-500/30">📸 현장 앨범 (네이버 밴드)</a>
            <a href="#video" class="block px-3.5 py-2.5 rounded-xl bg-red-500/10 text-red-300 border border-red-500/30">🎥 수련회 영상 (유튜브)</a>
            <div class="pt-3 flex flex-col gap-2">
                <a href="https://www.band.us/band/10850434/album" target="_blank" class="w-full py-2.5 rounded-xl bg-emerald-600 text-white font-medium text-center text-sm flex items-center justify-center gap-2 border border-emerald-400/30">
                    <i class="fa-solid fa-camera"></i> 네이버 밴드 앨범 바로가기
                </a>
                <a href="https://www.youtube.com/@%EC%84%B8%EC%A4%91%EC%98%88%EB%8B%A4/streams" target="_blank" class="w-full py-2.5 rounded-xl bg-red-600 text-white font-medium text-center text-sm flex items-center justify-center gap-2 border border-red-400/30">
                    <i class="fa-brands fa-youtube"></i> 유튜브 라이브 영상 바로가기
                </a>
            </div>
        </div>
    </header>

    <!-- Hero 메인 섹션 -->
    <section class="hero-bg min-h-screen pt-32 pb-20 flex items-center justify-center relative overflow-hidden text-white">
        <div class="max-w-5xl mx-auto px-4 text-center z-10">
            <!-- 배지 -->
            <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-amber-500/20 border border-amber-500/40 text-amber-300 text-sm font-jua mb-6 backdrop-blur-sm animate-pulse">
                <i class="fa-solid fa-fire text-amber-400"></i> 청소년 전문 수련회 사역 (중·고등부)
            </div>

            <!-- 세중예다 메인 배너 슬로건 -->
            <div class="mb-8 space-y-4">
                <div class="inline-block bg-slate-900/70 border border-amber-500/35 backdrop-blur-md px-6 py-5 sm:px-10 sm:py-7 rounded-3xl shadow-2xl shadow-amber-500/10 max-w-full">
                    <div class="flex flex-col items-center justify-center gap-2.5 sm:gap-4 text-xl sm:text-3xl md:text-4xl font-jua tracking-wide">
                        <!-- 첫째 줄: [세]상의 [중]심에서 -->
                        <div class="whitespace-nowrap flex items-center justify-center gap-1.5 sm:gap-2.5">
                            <span class="w-9 h-9 sm:w-12 sm:h-12 rounded-xl bg-gradient-to-br from-amber-400 via-amber-500 to-amber-600 text-slate-950 flex items-center justify-center font-jua text-xl sm:text-2xl shadow-md ring-2 ring-amber-300/50">세</span>
                            <span class="text-slate-100 drop-shadow">상의</span>
                            <span class="w-9 h-9 sm:w-12 sm:h-12 rounded-xl bg-gradient-to-br from-amber-400 via-amber-500 to-amber-600 text-slate-950 flex items-center justify-center font-jua text-xl sm:text-2xl shadow-md ring-2 ring-amber-300/50 ml-2 sm:ml-3">중</span>
                            <span class="text-slate-100 drop-shadow">심에서</span>
                        </div>
                        <!-- 둘째 줄: [예]수를 외치[다]! -->
                        <div class="whitespace-nowrap flex items-center justify-center gap-1.5 sm:gap-2.5">
                            <span class="w-9 h-9 sm:w-12 sm:h-12 rounded-xl bg-gradient-to-br from-amber-400 via-amber-500 to-amber-600 text-slate-950 flex items-center justify-center font-jua text-xl sm:text-2xl shadow-md ring-2 ring-amber-300/50">예</span>
                            <span class="text-slate-100 drop-shadow">수를</span>
                            <span class="text-slate-100 drop-shadow ml-1 sm:ml-2">외치</span>
                            <span class="w-9 h-9 sm:w-12 sm:h-12 rounded-xl bg-gradient-to-br from-amber-400 via-amber-500 to-amber-600 text-slate-950 flex items-center justify-center font-jua text-xl sm:text-2xl shadow-md ring-2 ring-amber-300/50">다</span>
                            <span class="text-amber-400 font-jua text-2xl sm:text-4xl">!</span>
                        </div>
                    </div>
                </div>

                <!-- '세중예다' 타이틀 -->
                <h1 class="text-6xl sm:text-8xl lg:text-9xl font-jua tracking-tight leading-none text-glow pt-4">
                    <span class="text-transparent bg-clip-text bg-gradient-to-r from-amber-300 via-amber-400 to-amber-500">세중예다</span>
                </h1>
            </div>

            <p class="text-base sm:text-xl text-slate-300 font-gowun max-w-3xl mx-auto mb-10 leading-relaxed">
                ‘세중예다’는 다음 세대 청소년들에게 복음의 뜨거운 불씨를 전합니다.<br class="hidden sm:block">
                연 2회 개최되는 청소년 수련회를 통해 자신을 발견하고 하나님의 계절을 맞이하도록 함께합니다.
            </p>

            <!-- 주요 CTA 버튼 -->
            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 font-jua">
                <a href="#vision" class="w-full sm:w-auto px-8 py-4 rounded-2xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-jua text-xl shadow-xl shadow-amber-500/20 transition-all hover:scale-105 flex items-center justify-center gap-2">
                    <i class="fa-solid fa-heart"></i> 세중예다 모토 보기
                </a>
                <a href="https://www.youtube.com/@%EC%84%B8%EC%A4%91%EC%98%88%EB%8B%A4/streams" target="_blank" class="w-full sm:w-auto px-8 py-4 rounded-2xl bg-slate-800/80 hover:bg-slate-700/90 text-white font-jua text-xl border border-slate-700 backdrop-blur-sm transition-all hover:scale-105 flex items-center justify-center gap-2">
                    <i class="fa-brands fa-youtube text-red-500"></i> 수련회 영상 보기
                </a>
            </div>

            <!-- 하단 수련회 요약 정보 카드 -->
            <div class="mt-16 grid grid-cols-1 sm:grid-cols-3 gap-4 max-w-4xl mx-auto text-left font-gowun">
                <div class="p-5 rounded-2xl bg-slate-900/60 border border-slate-800/80 backdrop-blur-md">
                    <div class="text-amber-400 font-jua text-xl mb-1"><i class="fa-solid fa-users mr-2"></i>수련회 대상</div>
                    <div class="text-slate-300 text-sm">전국 중학생 · 고등학생</div>
                </div>
                <div class="p-5 rounded-2xl bg-slate-900/60 border border-slate-800/80 backdrop-blur-md">
                    <div class="text-amber-400 font-jua text-xl mb-1"><i class="fa-solid fa-calendar-check mr-2"></i>일정</div>
                    <div class="text-slate-300 text-sm">연 2회 (동계 & 여름 수련회)</div>
                </div>
                <div class="p-5 rounded-2xl bg-slate-900/60 border border-slate-800/80 backdrop-blur-md">
                    <div class="text-amber-400 font-jua text-xl mb-1"><i class="fa-solid fa-music mr-2"></i>특별 사역</div>
                    <div class="text-slate-300 text-sm">뜨거운 은혜와 열정의 찬양팀 집회</div>
                </div>
            </div>
        </div>
    </section>

    <!-- 모토 & 비전 섹션 -->
    <section id="vision" class="py-24 bg-white relative">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <span class="text-amber-600 font-jua tracking-wider text-sm uppercase">MOTTO & MISSION</span>
                <h2 class="text-3xl sm:text-4xl font-jua text-slate-900 mt-2">세중예다가 꿈꾸는 소망</h2>
                <div class="w-16 h-1 bg-amber-500 mx-auto mt-4 rounded-full"></div>
            </div>

            <!-- 모토 전문 박스 -->
            <div class="bg-gradient-to-br from-slate-900 to-slate-800 rounded-3xl p-8 sm:p-12 text-white shadow-2xl relative overflow-hidden">
                <i class="fa-solid fa-quote-left text-amber-500/10 text-9xl absolute -top-4 -left-4 pointer-events-none"></i>
                
                <div class="relative z-10 space-y-6 text-slate-200 leading-relaxed text-base sm:text-lg font-gowun">
                    <p class="text-2xl sm:text-3xl font-jua text-amber-400 tracking-wide border-b border-slate-700/80 pb-6">
                        “세상의 중심에서 예수를 외치다”
                    </p>

                    <p>
                        ‘세중예다’는 청소년들에게 <strong class="text-amber-300 font-semibold">복음의 빛</strong>이 되기를 소망합니다.<br>
                        ‘세중예다’를 통하여 청소년들에게 복음의 불길을 지필 수 있는 <strong class="text-amber-300 font-semibold">작은 불씨</strong>가 되기를 소망합니다.<br>
                        복음으로부터 소외받는 청소년이 없기를 간절히 소망합니다.
                    </p>

                    <p>
                        ‘세중예다’를 통해서 키워진 많은 주님의 일꾼들이 세상의 중심에서 예수를 그리스도라 외칠 수 있는 그날이 오기를 소망합니다.
                    </p>

                    <p class="bg-slate-800/80 p-5 rounded-2xl border-l-4 border-amber-500 my-6 italic text-slate-300">
                        “‘세중예다’가 세상을 바꿀 수 있다고 생각하지는 않습니다. 단지 우리가 할 일과 할 수 있는 일은 ‘세중예다’가 가는 곳마다 작은 복음의 불씨를 전하는 일이라고 생각합니다. 우리가 전해준 작은 복음의 불씨가 뜨거운 열정으로 거듭 피어나기를 소망합니다.”
                    </p>

                    <p class="text-lg font-medium text-amber-200">
                        이번 수련회를 통하여 <span class="bg-amber-500/20 text-amber-300 px-2 py-1 rounded-lg font-jua">‘나’를 알고</span> <span class="bg-amber-500/20 text-amber-300 px-2 py-1 rounded-lg font-jua">‘나’를 통한 ‘하나님의 계획’</span>을 발견하길 원합니다. 그래서 하나님이 ‘나’를 통한 계획들을 실천하는 기회가 되기를 소망합니다.
                    </p>
                </div>
            </div>

            <!-- 핵심 키워드 4가지 -->
            <div class="grid grid-cols-1 md:grid-cols-4 gap-6 mt-12 font-gowun">
                <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200 text-center hover:shadow-md transition-shadow">
                    <div class="w-12 h-12 bg-amber-100 text-amber-600 rounded-xl flex items-center justify-center mx-auto mb-4 text-xl font-jua">01</div>
                    <h3 class="font-jua text-lg text-slate-900 mb-2">복음의 빛</h3>
                    <p class="text-xs text-slate-600">청소년들의 삶에 밝고 거룩한 빛을 비춥니다.</p>
                </div>
                <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200 text-center hover:shadow-md transition-shadow">
                    <div class="w-12 h-12 bg-amber-100 text-amber-600 rounded-xl flex items-center justify-center mx-auto mb-4 text-xl font-jua">02</div>
                    <h3 class="font-jua text-lg text-slate-900 mb-2">작은 불씨</h3>
                    <p class="text-xs text-slate-600">작지만 뜨겁게 피어오를 복음의 불씨를 심습니다.</p>
                </div>
                <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200 text-center hover:shadow-md transition-shadow">
                    <div class="w-12 h-12 bg-amber-100 text-amber-600 rounded-xl flex items-center justify-center mx-auto mb-4 text-xl font-jua">03</div>
                    <h3 class="font-jua text-lg text-slate-900 mb-2">주님의 일꾼</h3>
                    <p class="text-xs text-slate-600">세상의 중심에서 예수를 외칠 일꾼을 양육합니다.</p>
                </div>
                <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200 text-center hover:shadow-md transition-shadow">
                    <div class="w-12 h-12 bg-amber-100 text-amber-600 rounded-xl flex items-center justify-center mx-auto mb-4 text-xl font-jua">04</div>
                    <h3 class="font-jua text-lg text-slate-900 mb-2">하나님의 계획</h3>
                    <p class="text-xs text-slate-600">나를 향하신 소명과 하나님의 뜻을 발견합니다.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 리더십 및 섬기는 이들 섹션 -->
    <section id="leader" class="py-24 bg-slate-100">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <span class="text-amber-600 font-jua tracking-wider text-sm uppercase">LEADERSHIP & TEAM</span>
                <h2 class="text-3xl sm:text-4xl font-jua text-slate-900 mt-2">섬기는 이들</h2>
                <p class="text-slate-600 mt-3 font-gowun">다음 세대 청소년을 사랑과 기도로 섬기는 세중예다 동역자들입니다.</p>
                <div class="w-16 h-1 bg-amber-500 mx-auto mt-4 rounded-full"></div>
            </div>

            <!-- 회장 송병직 목사 프로필 카드 -->
            <div class="bg-white rounded-3xl p-8 sm:p-10 shadow-xl border border-slate-200/80 mb-12">
                <div class="flex flex-col lg:flex-row items-center gap-8 lg:gap-12">
                    <div class="flex-shrink-0 text-center">
                        <div class="w-44 h-44 sm:w-52 sm:h-52 rounded-2xl bg-gradient-to-tr from-slate-900 to-slate-700 flex flex-col items-center justify-center text-white shadow-xl relative overflow-hidden border-4 border-amber-500/30">
                            <i class="fa-solid fa-user-tie text-7xl text-slate-400 mt-4"></i>
                            <span class="mt-3 text-sm font-jua bg-amber-500 text-slate-950 px-3.5 py-1 rounded-full">회장 목사</span>
                        </div>
                    </div>

                    <div class="space-y-4 text-center lg:text-left flex-1 font-gowun">
                        <div>
                            <span class="inline-block bg-amber-100 text-amber-800 text-xs font-jua px-3 py-1 rounded-full mb-2">세중예다 대표</span>
                            <h3 class="text-3xl font-jua text-slate-900">송병직 목사</h3>
                            <p class="text-amber-600 font-jua text-base mt-1">“다음 세대의 영혼을 품고 주님의 소망을 외칩니다”</p>
                        </div>

                        <p class="text-slate-600 leading-relaxed text-sm sm:text-base">
                            세중예다는 복음으로부터 소외받는 단 한 명의 청소년도 없기를 간절히 바라는 마음으로 시작되었습니다. 
                            참석하는 모든 청소년들이 하나님의 깊은 계획을 깨닫고, 담대하게 세상을 향해 예수를 외칠 수 있도록 온 마음을 다해 기도로 준비하고 있습니다.
                        </p>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2">
                            <div class="flex items-center gap-2 text-xs sm:text-sm text-slate-700 bg-slate-50 p-2.5 rounded-xl border border-slate-200">
                                <i class="fa-solid fa-circle-check text-amber-500"></i>
                                <span>현) 세중예다 회장</span>
                            </div>
                            <div class="flex items-center gap-2 text-xs sm:text-sm text-slate-700 bg-slate-50 p-2.5 rounded-xl border border-slate-200">
                                <i class="fa-solid fa-circle-check text-amber-500"></i>
                                <span>청소년 사역 및 수련회 총괄 인도</span>
                            </div>
                            <div class="flex items-center gap-2 text-xs sm:text-sm text-slate-700 bg-slate-50 p-2.5 rounded-lg border border-slate-200">
                                <i class="fa-solid fa-circle-check text-amber-500"></i>
                                <span>다음 세대 전문 영성 사역</span>
                            </div>
                            <div class="flex items-center gap-2 text-xs sm:text-sm text-slate-700 bg-slate-50 p-2.5 rounded-lg border border-slate-200">
                                <i class="fa-solid fa-circle-check text-amber-500"></i>
                                <span>연 2회 중·고등부 수련회 총괄</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- 임원진 리스트 카드 -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-4 font-gowun">
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 text-center hover:border-amber-400 transition-colors">
                    <div class="w-16 h-16 bg-slate-100 rounded-full flex items-center justify-center mx-auto mb-3 text-slate-700 text-xl">
                        <i class="fa-solid fa-user-shield"></i>
                    </div>
                    <span class="text-xs font-jua bg-slate-100 text-slate-600 px-3 py-1 rounded-full">부회장</span>
                    <h4 class="text-xl font-jua text-slate-900 mt-2">박진우 전도사</h4>
                    <p class="text-xs text-slate-500 mt-1">사역 지원 및 진행 총괄</p>
                </div>

                <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 text-center hover:border-amber-400 transition-colors">
                    <div class="w-16 h-16 bg-slate-100 rounded-full flex items-center justify-center mx-auto mb-3 text-slate-700 text-xl">
                        <i class="fa-solid fa-clipboard-list"></i>
                    </div>
                    <span class="text-xs font-jua bg-slate-100 text-slate-600 px-3 py-1 rounded-full">총무</span>
                    <h4 class="text-xl font-jua text-slate-900 mt-2">장병호 목사</h4>
                    <p class="text-xs text-slate-500 mt-1">수련회 기획 및 행정 총괄</p>
                </div>

                <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 text-center hover:border-amber-400 transition-colors">
                    <div class="w-16 h-16 bg-slate-100 rounded-full flex items-center justify-center mx-auto mb-3 text-slate-700 text-xl">
                        <i class="fa-solid fa-comments"></i>
                    </div>
                    <span class="text-xs font-jua bg-slate-100 text-slate-600 px-3 py-1 rounded-full">총무</span>
                    <h4 class="text-xl font-jua text-slate-900 mt-2">권다혜 전도사</h4>
                    <p class="text-xs text-slate-500 mt-1">현장 진행 및 청소년 소통</p>
                </div>

                <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 text-center hover:border-amber-400 transition-colors">
                    <div class="w-16 h-16 bg-slate-100 rounded-full flex items-center justify-center mx-auto mb-3 text-slate-700 text-xl">
                        <i class="fa-solid fa-pen-to-square"></i>
                    </div>
                    <span class="text-xs font-jua bg-slate-100 text-slate-600 px-3 py-1 rounded-full">서기</span>
                    <h4 class="text-xl font-jua text-slate-900 mt-2">이하늘 전도사</h4>
                    <p class="text-xs text-slate-500 mt-1">문서 및 사역 기록 관리</p>
                </div>

                <div class="bg-gradient-to-b from-amber-50 to-white p-6 rounded-2xl shadow-sm border border-amber-300 text-center hover:shadow-md transition-shadow">
                    <div class="w-16 h-16 bg-amber-500 text-slate-950 rounded-full flex items-center justify-center mx-auto mb-3 text-xl shadow">
                        <i class="fa-solid fa-bowl-rice"></i>
                    </div>
                    <span class="text-xs font-jua bg-amber-500 text-slate-950 px-3 py-1 rounded-full">밥사</span>
                    <h4 class="text-xl font-jua text-slate-900 mt-2">김상혜 전도사</h4>
                    <p class="text-xs text-amber-700 font-medium mt-1">사랑의 영양 식사 섬김</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 찬양팀 사역 & 찬양팀장 소개 섹션 -->
    <section id="worship" class="py-24 bg-slate-900 text-white relative overflow-hidden">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="text-center mb-16">
                <span class="text-amber-400 font-jua tracking-wider text-sm uppercase">WORSHIP MINISTRY</span>
                <h2 class="text-3xl sm:text-4xl font-jua text-white mt-2">세중예다 찬양팀</h2>
                <p class="text-slate-400 mt-3 font-gowun">뜨거운 찬양과 진정한 예배로 다음 세대의 영혼을 하나님께 인도합니다.</p>
                <div class="w-16 h-1 bg-amber-500 mx-auto mt-4 rounded-full"></div>
            </div>

            <!-- 찬양팀장 소개 카드 -->
            <div class="bg-slate-800/90 rounded-3xl p-8 sm:p-10 border border-slate-700 shadow-2xl mb-12">
                <div class="flex flex-col lg:flex-row items-center gap-8 lg:gap-12">
                    <div class="flex-shrink-0 text-center">
                        <div class="w-44 h-44 sm:w-48 sm:h-48 rounded-2xl bg-gradient-to-tr from-amber-600 to-amber-400 flex flex-col items-center justify-center text-slate-950 shadow-xl relative overflow-hidden border-4 border-amber-300/30">
                            <i class="fa-solid fa-guitar text-6xl text-slate-950 mt-2"></i>
                            <span class="mt-3 text-xs font-jua bg-slate-950 text-amber-400 px-3 py-1 rounded-full">찬양팀 리더</span>
                        </div>
                    </div>

                    <div class="space-y-4 text-center lg:text-left flex-1 font-gowun">
                        <div>
                            <span class="inline-block bg-amber-500/20 text-amber-300 text-xs font-jua px-3 py-1 rounded-full mb-2 border border-amber-500/30">WORSHIP LEADER</span>
                            <h3 class="text-3xl font-jua text-white">세중예다 찬양팀장</h3>
                            <p class="text-amber-400 font-jua text-base mt-1">“목소리와 악기를 넘어, 삶 전체로 주님을 예배합니다”</p>
                        </div>

                        <p class="text-slate-300 leading-relaxed text-sm sm:text-base">
                            세중예다 찬양팀은 수련회에 참석하는 중·고등부 학생들이 단순한 음악적 감동을 넘어 하나님과의 깊은 인격적 만남을 경험하도록 기도하며 준비합니다. 
                            다음 세대의 언어와 감성에 맞는 뜨거운 집회 찬양을 통해 아이들의 마음 문을 열고 영적 회복을 이끌어냅니다.
                        </p>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2">
                            <div class="flex items-center gap-2 text-xs sm:text-sm text-slate-300 bg-slate-900/60 p-2.5 rounded-xl border border-slate-700/80">
                                <i class="fa-solid fa-music text-amber-400"></i>
                                <span>수련회 메인 찬양 집회 인도</span>
                            </div>
                            <div class="flex items-center gap-2 text-xs sm:text-sm text-slate-300 bg-slate-900/60 p-2.5 rounded-xl border border-slate-700/80">
                                <i class="fa-solid fa-hands-praying text-amber-400"></i>
                                <span>기도로 준비하는 영성 사역</span>
                            </div>
                            <div class="flex items-center gap-2 text-xs sm:text-sm text-slate-300 bg-slate-900/60 p-2.5 rounded-xl border border-slate-700/80">
                                <i class="fa-solid fa-compact-disc text-amber-400"></i>
                                <span>청소년 맞춤형 현대 워십 선곡</span>
                            </div>
                            <div class="flex items-center gap-2 text-xs sm:text-sm text-slate-300 bg-slate-900/60 p-2.5 rounded-xl border border-slate-700/80">
                                <i class="fa-brands fa-youtube text-red-500"></i>
                                <span>유튜브 라이브 스트리밍 연계</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- 찬양팀 사역의 4가지 특징 -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 font-gowun">
                <div class="bg-slate-800/60 p-6 rounded-2xl border border-slate-700 hover:border-amber-500 transition-colors">
                    <div class="w-12 h-12 bg-amber-500/20 text-amber-400 rounded-xl flex items-center justify-center mb-4 text-xl">
                        <i class="fa-solid fa-fire"></i>
                    </div>
                    <h4 class="font-jua text-xl text-white mb-2">뜨거운 집회 찬양</h4>
                    <p class="text-xs text-slate-400 leading-relaxed">수련회 전 기간 동안 청소년들의 마음을 열고 하나님의 임재를 구하는 열정적인 집회 찬양을 이끕니다.</p>
                </div>

                <div class="bg-slate-800/60 p-6 rounded-2xl border border-slate-700 hover:border-amber-500 transition-colors">
                    <div class="w-12 h-12 bg-amber-500/20 text-amber-400 rounded-xl flex items-center justify-center mb-4 text-xl">
                        <i class="fa-solid fa-sliders"></i>
                    </div>
                    <h4 class="font-jua text-xl text-white mb-2">전문 보컬 & 세션</h4>
                    <p class="text-xs text-slate-400 leading-relaxed">보컬과 악기 세션, 엔지니어 팀이 하나 되어 풍성하고 영성 깊은 찬양 사운드로 예배를 지원합니다.</p>
                </div>

                <div class="bg-slate-800/60 p-6 rounded-2xl border border-slate-700 hover:border-amber-500 transition-colors">
                    <div class="w-12 h-12 bg-amber-500/20 text-amber-400 rounded-xl flex items-center justify-center mb-4 text-xl">
                        <i class="fa-solid fa-heart-pulse"></i>
                    </div>
                    <h4 class="font-jua text-xl text-white mb-2">기도 중심 섬김</h4>
                    <p class="text-xs text-slate-400 leading-relaxed">단순한 음악 연주가 아닌 수련회 전부터 참석할 학생 한 명 한 명을 마음에 품고 기도로 준비합니다.</p>
                </div>

                <div class="bg-slate-800/60 p-6 rounded-2xl border border-slate-700 hover:border-amber-500 transition-colors">
                    <div class="w-12 h-12 bg-amber-500/20 text-amber-400 rounded-xl flex items-center justify-center mb-4 text-xl">
                        <i class="fa-solid fa-video"></i>
                    </div>
                    <h4 class="font-jua text-xl text-white mb-2">라이브 찬양 공유</h4>
                    <p class="text-xs text-slate-400 leading-relaxed">수련회 현장의 감동을 유튜브 채널 스트리밍을 통해 수련회 후에도 언제든 다시 고백할 수 있도록 제공합니다.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 수련회 안내 섹션 -->
    <section id="retreat" class="py-24 bg-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <span class="text-amber-600 font-jua tracking-wider text-sm uppercase">RETREAT INFO</span>
                <h2 class="text-3xl sm:text-4xl font-jua text-slate-900 mt-2">청소년 수련회 안내</h2>
                <div class="w-16 h-1 bg-amber-500 mx-auto mt-4 rounded-full"></div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-center font-gowun">
                <div class="space-y-6">
                    <div class="flex items-start gap-4">
                        <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center text-xl font-bold flex-shrink-0">
                            <i class="fa-solid fa-graduation-cap"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-jua text-slate-900">대상</h3>
                            <p class="text-slate-600 mt-1">중학교 1학년 ~ 고등학교 3학년 (청소년 및 교사/지도자)</p>
                        </div>
                    </div>

                    <div class="flex items-start gap-4">
                        <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center text-xl font-bold flex-shrink-0">
                            <i class="fa-solid fa-calendar-days"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-jua text-slate-900">운영 주기</h3>
                            <p class="text-slate-600 mt-1">연 2회 (겨울 동계 수련회 & 여름 계절 수련회)</p>
                        </div>
                    </div>

                    <div class="flex items-start gap-4">
                        <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center text-xl font-bold flex-shrink-0">
                            <i class="fa-solid fa-fire-flame-curved"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-jua text-slate-900">핵심 프로그램</h3>
                            <p class="text-slate-600 mt-1">뜨거운 찬양 집회, 은혜의 말씀, 공동체 활동, 소그룹 나눔 및 기도의 시간</p>
                        </div>
                    </div>
                </div>

                <!-- 수련회 문의 안내 가이드 -->
                <div class="bg-slate-900 text-white rounded-3xl p-8 border border-slate-800 shadow-xl">
                    <h3 class="text-2xl font-jua mb-4 text-amber-400">수련회참가 & 문의하기</h3>
                    <p class="text-slate-300 text-sm mb-6 leading-relaxed">
                        교회 단위 참가 및 개인 참가는 담당 총무 목사님/전도사님께 문의주시면 친절하게 안내해 드립니다.
                    </p>

                    <div class="space-y-3 text-sm">
                        <div class="p-3 rounded-xl bg-slate-800 flex items-center justify-between">
                            <span class="text-slate-400">행정/기획 문의</span>
                            <span class="font-jua text-amber-300 text-base">총무 장병호 목사</span>
                        </div>
                        <div class="p-3 rounded-xl bg-slate-800 flex items-center justify-between">
                            <span class="text-slate-400">현장/신청 문의</span>
                            <span class="font-jua text-amber-300 text-base">총무 권다혜 전도사</span>
                        </div>
                    </div>

                    <button onclick="openModal()" class="w-full mt-6 py-3.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-jua text-lg transition-all flex items-center justify-center gap-2">
                        <i class="fa-solid fa-paper-plane"></i> 수련회 문의 메시지 보내기
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- 미디어 링크 섹션 (네이버 밴드 & 유튜브) -->
    <section id="gallery" class="py-24 bg-slate-900 text-white">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <span class="text-amber-400 font-jua tracking-wider text-sm uppercase">MEDIA & GALLERY</span>
                <h2 class="text-3xl sm:text-4xl font-jua mt-2">수련회 생생 현장 연결</h2>
                <p class="text-slate-400 mt-3 font-gowun">네이버 밴드 앨범과 유튜브 영상을 통해 은혜의 현장을 확인해 보세요.</p>
                <div class="w-16 h-1 bg-amber-500 mx-auto mt-4 rounded-full"></div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 font-gowun">
                <!-- 1. 네이버 밴드 카드 -->
                <div class="bg-slate-800/80 rounded-3xl p-8 border border-slate-700/80 flex flex-col justify-between hover:border-emerald-500 transition-colors">
                    <div>
                        <div class="flex items-center justify-between mb-6">
                            <div class="flex items-center gap-3">
                                <div class="w-12 h-12 rounded-2xl bg-emerald-500/20 text-emerald-400 flex items-center justify-center text-2xl">
                                    <i class="fa-solid fa-images"></i>
                                </div>
                                <div>
                                    <h3 class="text-2xl font-jua text-white">네이버 밴드 앨범</h3>
                                    <p class="text-xs text-emerald-400 font-medium">수련회 현장 사진 및 소식</p>
                                </div>
                            </div>
                            <span class="px-3 py-1 bg-emerald-500/20 text-emerald-300 text-xs font-jua rounded-full border border-emerald-500/30">사진첩</span>
                        </div>

                        <p class="text-slate-300 text-sm leading-relaxed mb-6">
                            학생들의 밝은 웃음과 기도 현장, 조별 모임 등 은혜 가득했던 수련회 사진들을 네이버 밴드 공식 앨범에서 실시간으로 확인하실 수 있습니다.
                        </p>

                        <div class="grid grid-cols-3 gap-2 mb-8">
                            <div class="h-24 rounded-xl bg-slate-700 flex items-center justify-center text-slate-500 text-xs border border-slate-600">
                                <i class="fa-solid fa-camera text-2xl"></i>
                            </div>
                            <div class="h-24 rounded-xl bg-slate-700 flex items-center justify-center text-slate-500 text-xs border border-slate-600">
                                <i class="fa-solid fa-hands-praying text-2xl"></i>
                            </div>
                            <div class="h-24 rounded-xl bg-slate-700 flex items-center justify-center text-slate-500 text-xs border border-slate-600">
                                <i class="fa-solid fa-users text-2xl"></i>
                            </div>
                        </div>
                    </div>

                    <a href="https://www.band.us/band/10850434/album" target="_blank" rel="noopener noreferrer" class="w-full py-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-jua text-lg text-center flex items-center justify-center gap-2 transition-all shadow-lg border border-emerald-400/30">
                        <i class="fa-solid fa-arrow-up-right-from-square"></i> 세중예다 밴드 앨범 보러가기
                    </a>
                </div>

                <!-- 2. 유튜브 채널 카드 -->
                <div id="video" class="bg-slate-800/80 rounded-3xl p-8 border border-slate-700/80 flex flex-col justify-between hover:border-red-500 transition-colors">
                    <div>
                        <div class="flex items-center justify-between mb-6">
                            <div class="flex items-center gap-3">
                                <div class="w-12 h-12 rounded-2xl bg-red-500/20 text-red-400 flex items-center justify-center text-2xl">
                                    <i class="fa-brands fa-youtube"></i>
                                </div>
                                <div>
                                    <h3 class="text-2xl font-jua text-white">유튜브 라이브 & 영상</h3>
                                    <p class="text-xs text-red-400 font-medium">수련회 집회 및 스트리밍</p>
                                </div>
                            </div>
                            <span class="px-3 py-1 bg-red-500/20 text-red-300 text-xs font-jua rounded-full border border-red-500/30">영상 채널</span>
                        </div>

                        <p class="text-slate-300 text-sm leading-relaxed mb-6">
                            뜨거운 찬양 열기와 말씀 선포, 라이브 스트리밍 방송 영상을 유튜브 공식 채널에서 언제든지 다시 보실 수 있습니다.
                        </p>

                        <div class="relative h-24 rounded-xl bg-slate-700/80 border border-slate-600 mb-8 flex items-center justify-center group cursor-pointer overflow-hidden">
                            <div class="w-12 h-12 rounded-full bg-red-600 text-white flex items-center justify-center text-lg pl-1 shadow-lg group-hover:scale-110 transition-transform">
                                <i class="fa-solid fa-play"></i>
                            </div>
                            <span class="absolute bottom-2 right-3 text-xs text-slate-400 bg-slate-900/80 px-2 py-0.5 rounded">세중예다 스트리밍</span>
                        </div>
                    </div>

                    <a href="https://www.youtube.com/@%EC%84%B8%EC%A4%91%EC%98%88%EB%8B%A4/streams" target="_blank" rel="noopener noreferrer" class="w-full py-4 rounded-xl bg-red-600 hover:bg-red-500 text-white font-jua text-lg text-center flex items-center justify-center gap-2 transition-all shadow-lg border border-red-400/30">
                        <i class="fa-solid fa-play"></i> 유튜브 라이브 영상 보러가기
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- 푸터 Footer -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800 font-gowun">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 text-center sm:text-left">
            <div class="flex flex-col sm:flex-row justify-between items-center gap-6 pb-8 border-b border-slate-800">
                <div>
                    <span class="text-2xl font-jua text-white tracking-wide">세중예다</span>
                    <p class="text-xs text-amber-400 mt-1">세상의 중심에서 예수를 외치다</p>
                </div>
                
                <div class="flex items-center gap-4 text-sm font-jua">
                    <a href="https://www.band.us/band/10850434/album" target="_blank" class="hover:text-amber-400 transition-colors"><i class="fa-solid fa-camera mr-1"></i> 네이버 밴드</a>
                    <span class="text-slate-700">|</span>
                    <a href="https://www.youtube.com/@%EC%84%B8%EC%A4%91%EC%98%88%EB%8B%A4/streams" target="_blank" class="hover:text-amber-400 transition-colors"><i class="fa-brands fa-youtube mr-1"></i> 유튜브</a>
                </div>
            </div>

            <div class="mt-8 flex flex-col sm:flex-row justify-between items-center gap-4 text-xs text-slate-500">
                <p>회장: 송병직 목사 | 문의: 총무 장병호 목사 / 권다혜 전도사</p>
                <p>&copy; 세중예다 (세상의 중심에서 예수를 외치다). All rights reserved.</p>
            </div>
        </div>
    </footer>

    <!-- 모바일 플로팅 고정 퀵 버튼 -->
    <div class="fixed bottom-5 right-5 z-40 flex flex-col gap-3 lg:hidden">
        <a href="https://www.band.us/band/10850434/album" target="_blank" class="w-12 h-12 rounded-full bg-emerald-600 text-white flex items-center justify-center text-xl shadow-2xl border border-emerald-400/30">
            <i class="fa-solid fa-camera"></i>
        </a>
        <a href="https://www.youtube.com/@%EC%84%B8%EC%A4%91%EC%98%88%EB%8B%A4/streams" target="_blank" class="w-12 h-12 rounded-full bg-red-600 text-white flex items-center justify-center text-xl shadow-2xl border border-red-400/30">
            <i class="fa-brands fa-youtube"></i>
        </a>
    </div>

    <!-- 문의하기 모달 Modal -->
    <div id="contact-modal" class="fixed inset-0 z-50 hidden bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-lg w-full p-6 sm:p-8 relative shadow-2xl">
            <button onclick="closeModal()" class="absolute top-5 right-5 text-slate-400 hover:text-slate-600 text-xl">
                <i class="fa-solid fa-xmark"></i>
            </button>

            <h3 class="text-2xl font-jua text-slate-900 mb-2">수련회 문의하기</h3>
            <p class="text-xs text-slate-500 font-gowun mb-6">성함과 연락처를 남겨주시면 담당 전도사님/목사님께서 연락을 드립니다.</p>

            <form id="contact-form" onsubmit="handleFormSubmit(event)" class="space-y-4 font-gowun">
                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">성함 / 성함(직분)</label>
                    <input type="text" required placeholder="예: 홍길동 교사" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:border-amber-500">
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">소속 교회 / 학교</label>
                    <input type="text" required placeholder="예: OO교회 청소년부" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:border-amber-500">
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">연락처</label>
                    <input type="tel" required placeholder="010-0000-0000" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:border-amber-500">
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">문의 내용</label>
                    <textarea rows="3" placeholder="예상 참가 학생 인원 수 또는 궁금하신 사항을 적어주세요." class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:border-amber-500"></textarea>
                </div>

                <button type="submit" class="w-full py-3.5 bg-amber-500 hover:bg-amber-400 text-slate-950 font-jua text-lg rounded-xl transition-colors mt-2">
                    문의 메시지 보내기
                </button>
            </form>
        </div>
    </div>

    <!-- 스크립트 -->
    <script>
        const menuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');

        menuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        function openModal() {
            document.getElementById('contact-modal').classList.remove('hidden');
        }

        function closeModal() {
            document.getElementById('contact-modal').classList.add('hidden');
        }

        function handleFormSubmit(e) {
            e.preventDefault();
            alert('문의 내용이 전달되었습니다. 담당자(총무)를 통해 안내해 드리겠습니다. 감사합니다!');
            closeModal();
        }
    </script>
</body>
</html>