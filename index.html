<!DOCTYPE html>
<html lang="ko" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="theme-color" content="#0f172a">
    <title>심플 운동 기록장</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+KR:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Noto Sans KR', 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: #0f172a;
            color: #f8fafc;
            -webkit-tap-highlight-color: transparent;
            overscroll-behavior-y: contain;
        }
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        input[type="number"]::-webkit-inner-spin-button,
        input[type="number"]::-webkit-outer-spin-button {
            -webkit-appearance: none;
            margin: 0;
        }
        input[type="number"] {
            -moz-appearance: textfield;
        }
        .set-checkbox {
            appearance: none;
            -webkit-appearance: none;
            width: 1.5rem;
            height: 1.5rem;
            border-radius: 0.5rem;
            border: 2px solid #475569;
            background-color: #0f172a;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.15s ease;
        }
        .set-checkbox:checked {
            background-color: #10b981;
            border-color: #10b981;
        }
        .set-checkbox:checked::after {
            content: "✓";
            color: #ffffff;
            font-size: 0.8rem;
            font-weight: 700;
            line-height: 1;
        }
        .safe-bottom {
            padding-bottom: max(env(safe-area-inset-bottom, 0px), 0.25rem);
        }
    </style>
</head>
<body class="min-h-[100dvh] flex flex-col max-w-md mx-auto bg-slate-950 shadow-2xl border-x border-slate-800/60 relative">

    <!-- 상단 헤더 -->
    <header class="sticky top-0 z-30 bg-slate-950/90 backdrop-blur-md border-b border-slate-800/80 px-4 py-3.5 flex items-center justify-between">
        <div class="flex items-center gap-2.5 min-w-0">
            <div class="w-8 h-8 rounded-xl bg-emerald-500/20 border border-emerald-500/40 flex items-center justify-center text-emerald-400 shrink-0">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M6.5 6.5h11"/><path d="M6.5 17.5h11"/><path d="M3 10v4"/><path d="M21 10v4"/><path d="M6 5v14"/><path d="M18 5v14"/>
                </svg>
            </div>
            <div class="min-w-0">
                <h1 class="text-base font-bold tracking-tight text-white leading-tight truncate">오늘의 득근 기록</h1>
                <p id="header-date-display" class="text-xs text-slate-400 font-medium truncate">오늘 날짜</p>
            </div>
        </div>
        <div class="flex items-center gap-2 shrink-0">
            <button id="unit-toggle-btn" type="button" onclick="toggleWeightUnit()" class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs font-semibold text-emerald-400 transition active:scale-95">
                단위: <span id="current-unit-label">kg</span>
            </button>
            <button type="button" onclick="openSettingsModal()" aria-label="설정 및 백업" class="p-2 rounded-lg bg-slate-800/80 hover:bg-slate-700 text-slate-300 transition active:scale-95">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"/>
                </svg>
            </button>
        </div>
    </header>

    <!-- 알림 토스트 메시지 -->
    <div id="toast-container" class="fixed top-16 left-1/2 -translate-x-1/2 z-50 pointer-events-none transition-all duration-300 opacity-0 -translate-y-2">
        <div id="toast-message" class="bg-slate-800 text-white text-xs font-medium px-4 py-2.5 rounded-full shadow-lg border border-slate-700 flex items-center gap-2 whitespace-nowrap">
            <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
            <span id="toast-text">저장되었습니다</span>
        </div>
    </div>

    <!-- 메인 콘텐츠 -->
    <main class="flex-1 overflow-y-auto pb-28 px-4 pt-4 space-y-5">

        <!-- 탭 1: 오늘의 운동 기록 -->
        <section id="tab-today" class="space-y-5">
            <!-- 직전 운동 요약 카드 -->
            <div class="bg-gradient-to-br from-slate-900 to-slate-800/90 border border-slate-700/80 rounded-2xl p-4 shadow-md">
                <div class="flex items-center justify-between mb-2.5">
                    <div class="flex items-center gap-2 min-w-0">
                        <span class="px-2 py-0.5 text-[11px] font-bold bg-indigo-500/20 text-indigo-300 border border-indigo-500/30 rounded-md shrink-0">직전 운동 참고</span>
                        <span id="yesterday-date-label" class="text-xs font-medium text-slate-400 truncate">어제 기록 불러오는 중...</span>
                    </div>
                    <button id="toggle-yesterday-btn" type="button" onclick="toggleYesterdayDetails()" class="text-xs text-slate-400 hover:text-white flex items-center gap-1 py-1 px-2 rounded-lg hover:bg-slate-700/50 transition shrink-0">
                        <span id="yesterday-toggle-text">접기</span>
                        <svg id="yesterday-chevron" xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5 transition-transform duration-200" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="18 15 12 9 6 15"/></svg>
                    </button>
                </div>

                <div id="yesterday-summary-content" class="space-y-2 text-sm"></div>
            </div>

            <!-- 오늘 운동 종목 추가 영역 -->
            <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-4 space-y-3">
                <div class="flex items-center justify-between gap-2">
                    <h2 class="text-sm font-bold text-slate-200 flex items-center gap-1.5">
                        <span class="w-1.5 h-4 bg-emerald-500 rounded-full"></span>
                        오늘 운동 추가하기
                    </h2>
                    <span id="today-summary-badge" class="text-xs text-slate-400">0종목 · 0/0세트 완료</span>
                </div>

                <form onsubmit="handleAddExercise(event)" class="flex gap-2">
                    <input type="text" id="new-exercise-input" placeholder="운동 이름 입력 (예: 벤치프레스, 스쿼트)"
                           class="flex-1 min-w-0 bg-slate-950 border border-slate-700/90 focus:border-emerald-500 focus:ring-1 focus:ring-emerald-500 rounded-xl px-3.5 py-3 text-sm text-white placeholder-slate-500 outline-none transition">
                    <button type="submit" class="bg-emerald-600 hover:bg-emerald-500 active:bg-emerald-700 text-white font-semibold px-4 py-3 rounded-xl text-sm whitespace-nowrap shadow-sm transition active:scale-95 flex items-center gap-1 shrink-0">
                        <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
                        추가
                    </button>
                </form>
            </div>

            <!-- 오늘의 운동 목록 -->
            <div id="today-exercises-list" class="space-y-4"></div>

            <!-- 빈 상태 안내 -->
            <div id="today-empty-state" class="hidden text-center py-10 px-4 bg-slate-900/40 border border-dashed border-slate-800 rounded-2xl">
                <div class="w-12 h-12 rounded-full bg-slate-800/80 mx-auto flex items-center justify-center text-slate-400 mb-3">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14.5 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7.5L14.5 2z"/><polyline points="14 2 14 8 20 8"/><line x1="12" y1="18" x2="12" y2="12"/><line x1="9" y1="15" x2="15" y2="15"/></svg>
                </div>
                <p class="text-sm font-medium text-slate-300">아직 오늘 기록된 운동이 없어요</p>
                <p class="text-xs text-slate-500 mt-1">위 입력창에 운동 이름을 입력해 오늘의 기록을 시작해보세요!</p>
            </div>
        </section>

        <!-- 탭 2: 운동 달력 -->
        <section id="tab-calendar" class="hidden space-y-5">
            <div class="grid grid-cols-2 gap-3">
                <div class="bg-slate-900 border border-slate-800 rounded-2xl p-3.5 flex items-center gap-3">
                    <div class="w-10 h-10 rounded-xl bg-emerald-500/15 text-emerald-400 flex items-center justify-center shrink-0">
                        <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/><path d="M8 14h.01"/><path d="M12 14h.01"/><path d="M16 14h.01"/><path d="M8 18h.01"/><path d="M12 18h.01"/></svg>
                    </div>
                    <div>
                        <p class="text-xs text-slate-400">이번 달 운동일</p>
                        <p class="text-lg font-bold text-white"><span id="stat-month-days">0</span><span class="text-xs font-normal text-slate-400 ml-0.5">일</span></p>
                    </div>
                </div>
                <div class="bg-slate-900 border border-slate-800 rounded-2xl p-3.5 flex items-center gap-3">
                    <div class="w-10 h-10 rounded-xl bg-amber-500/15 text-amber-400 flex items-center justify-center shrink-0">
                        <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M8.5 14.5A2.5 2.5 0 0 0 11 12c0-1.38-.5-2-1-3-1.072-2.143-.224-4.054 2-6 .5 2.5 2 4.9 4 6.5 2 1.6 3 3.5 3 5.5a7 7 0 1 1-14 0c0-1.153.433-2.294 1-3a2.5 2.5 0 0 0 2.5 2.5z"/></svg>
                    </div>
                    <div>
                        <p class="text-xs text-slate-400">현재 연속 기록</p>
                        <p class="text-lg font-bold text-white"><span id="stat-streak-days">0</span><span class="text-xs font-normal text-slate-400 ml-0.5">일째</span></p>
                    </div>
                </div>
            </div>

            <div class="bg-slate-900 border border-slate-800 rounded-2xl p-4">
                <div class="flex items-center justify-between mb-4">
                    <button type="button" onclick="changeCalendarMonth(-1)" class="p-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 active:scale-95 transition">
                        <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="15 18 9 12 15 6"/></svg>
                    </button>
                    <h3 id="calendar-month-title" class="text-base font-bold text-white">2026년 12월</h3>
                    <button type="button" onclick="changeCalendarMonth(1)" class="p-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 active:scale-95 transition">
                        <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="9 18 15 12 9 6"/></svg>
                    </button>
                </div>

                <div class="grid grid-cols-7 text-center text-xs font-medium text-slate-400 mb-2">
                    <div class="text-rose-400">일</div>
                    <div>월</div>
                    <div>화</div>
                    <div>수</div>
                    <div>목</div>
                    <div>금</div>
                    <div class="text-sky-400">토</div>
                </div>

                <div id="calendar-days-grid" class="grid grid-cols-7 gap-1.5 text-center"></div>
            </div>

            <div class="bg-slate-900 border border-slate-800 rounded-2xl p-4 space-y-3">
                <div class="flex items-center justify-between border-b border-slate-800 pb-2.5 gap-2">
                    <div class="min-w-0">
                        <h4 id="selected-date-title" class="text-sm font-bold text-white truncate">선택한 날짜 기록</h4>
                        <p id="selected-date-subtitle" class="text-xs text-slate-400 mt-0.5 truncate">날짜를 선택하면 운동 내역이 표시됩니다</p>
                    </div>
                    <button id="edit-selected-date-btn" type="button" onclick="switchToSelectedDateForEdit()" class="hidden text-xs bg-emerald-600/20 text-emerald-400 border border-emerald-500/30 hover:bg-emerald-600/30 px-3 py-1.5 rounded-lg font-medium transition shrink-0">
                        이 날짜 편집
                    </button>
                </div>
                <div id="selected-date-workouts" class="space-y-3"></div>
            </div>
        </section>

    </main>

    <!-- 하단 고정 내비게이션 -->
    <nav class="fixed bottom-0 left-0 right-0 max-w-md mx-auto bg-slate-950/95 backdrop-blur-lg border-t border-slate-800/90 z-40 safe-bottom">
        <div class="grid grid-cols-2 h-16">
            <button id="nav-btn-today" type="button" onclick="switchTab('today')" class="flex flex-col items-center justify-center gap-1 text-emerald-400 transition relative">
                <span id="nav-indicator-today" class="absolute top-0 w-12 h-0.5 bg-emerald-400 rounded-full"></span>
                <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/><path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"/>
                </svg>
                <span class="text-xs font-bold">오늘 기록</span>
            </button>
            <button id="nav-btn-calendar" type="button" onclick="switchTab('calendar')" class="flex flex-col items-center justify-center gap-1 text-slate-400 hover:text-slate-200 transition relative">
                <span id="nav-indicator-calendar" class="hidden absolute top-0 w-12 h-0.5 bg-emerald-400 rounded-full"></span>
                <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                    <rect x="3" y="4" width="18" height="18" rx="2" ry="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/>
                </svg>
                <span class="text-xs font-medium">운동 달력</span>
            </button>
        </div>
    </nav>

    <!-- 설정 및 데이터 백업 모달 -->
    <div id="settings-modal" class="hidden fixed inset-0 z-50 bg-black/70 backdrop-blur-sm flex items-end sm:items-center justify-center p-4">
        <div class="bg-slate-900 border border-slate-700 w-full max-w-sm rounded-2xl p-5 space-y-4 shadow-2xl">
            <div class="flex items-center justify-between border-b border-slate-800 pb-3">
                <h3 class="text-base font-bold text-white">데이터 관리 및 설정</h3>
                <button type="button" onclick="closeSettingsModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
                </button>
            </div>

            <div class="space-y-2.5 text-sm">
                <p class="text-xs text-slate-400 leading-relaxed">
                    모든 운동 기록은 현재 브라우저 저장소에 자동 저장됩니다. 기기 변경이나 백업을 위해 JSON 파일로 내보내거나 불러올 수 있습니다.
                </p>

                <div class="pt-1">
                    <label for="active-date-picker" class="block text-xs font-semibold text-slate-300 mb-1.5">기록할 날짜 변경</label>
                    <div class="flex gap-2">
                        <input type="date" id="active-date-picker" class="flex-1 bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white outline-none focus:border-emerald-500">
                        <button type="button" onclick="applyActiveDateChange()" class="bg-slate-800 hover:bg-slate-700 text-white text-xs font-semibold px-3 py-2 rounded-xl border border-slate-600">적용</button>
                    </div>
                </div>

                <div class="pt-2 space-y-2">
                    <button type="button" onclick="exportWorkoutData()" class="w-full py-2.5 px-4 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 font-medium text-xs flex items-center justify-center gap-2 transition">
                        <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-emerald-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
                        운동 기록 백업 파일 내보내기 (JSON)
                    </button>

                    <label class="w-full py-2.5 px-4 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 font-medium text-xs flex items-center justify-center gap-2 cursor-pointer transition">
                        <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-indigo-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" y1="3" x2="12" y2="15"/></svg>
                        백업 파일 불러오기 (복원)
                        <input type="file" accept=".json" onchange="importWorkoutData(event)" class="hidden">
                    </label>
                </div>

                <div class="pt-2 border-t border-slate-800">
                    <button id="reset-sample-btn" type="button" onclick="handleResetSampleData()" class="w-full py-2 px-3 rounded-xl text-xs text-rose-400 hover:bg-rose-500/10 border border-transparent hover:border-rose-500/30 transition">
                        초기 샘플 데이터로 되돌리기
                    </button>
                </div>
            </div>
        </div>
    </div>

    <script>
        const STORAGE_KEY = 'simple_workout_tracker_v1';
        const UNIT_KEY = 'simple_workout_unit_v1';

        function formatDateKey(dateObj) {
            const year = dateObj.getFullYear();
            const month = String(dateObj.getMonth() + 1).padStart(2, '0');
            const day = String(dateObj.getDate()).padStart(2, '0');
            return `${year}-${month}-${day}`;
        }

        function parseDateKey(dateStr) {
            const [y, m, d] = dateStr.split('-').map(Number);
            return new Date(y, (m || 1) - 1, d || 1);
        }

        function formatKoreanDate(dateStr, includeYear = true) {
            const date = parseDateKey(dateStr);
            const days = ['일', '월', '화', '수', '목', '금', '토'];
            const y = date.getFullYear();
            const m = date.getMonth() + 1;
            const d = date.getDate();
            const dayName = days[date.getDay()];
            return includeYear ? `${y}년 ${m}월 ${d}일 (${dayName})` : `${m}월 ${d}일 (${dayName})`;
        }

        let appState = {
            activeDate: formatDateKey(new Date()),
            calendarYear: new Date().getFullYear(),
            calendarMonth: new Date().getMonth(),
            selectedCalendarDate: formatDateKey(new Date()),
            unit: 'kg',
            yesterdayExpanded: true,
            workouts: {}
        };

        let resetConfirmPending = false;
        let toastTimeout = null;

        function generateSampleData() {
            const today = new Date();
            const yesterday = new Date(today);
            yesterday.setDate(today.getDate() - 1);
            const threeDaysAgo = new Date(today);
            threeDaysAgo.setDate(today.getDate() - 3);
            const fiveDaysAgo = new Date(today);
            fiveDaysAgo.setDate(today.getDate() - 5);

            return {
                [formatDateKey(yesterday)]: [
                    {
                        id: 'ex_sample_1',
                        name: '벤치프레스',
                        sets: [
                            { id: 's_1', weight: 60, reps: 12, done: true },
                            { id: 's_2', weight: 70, reps: 10, done: true },
                            { id: 's_3', weight: 75, reps: 8, done: true },
                            { id: 's_4', weight: 75, reps: 7, done: true }
                        ]
                    },
                    {
                        id: 'ex_sample_2',
                        name: '인클라인 덤벨프레스',
                        sets: [
                            { id: 's_5', weight: 22, reps: 12, done: true },
                            { id: 's_6', weight: 24, reps: 10, done: true },
                            { id: 's_7', weight: 24, reps: 9, done: true }
                        ]
                    }
                ],
                [formatDateKey(threeDaysAgo)]: [
                    {
                        id: 'ex_sample_4',
                        name: '스쿼트',
                        sets: [
                            { id: 's_10', weight: 80, reps: 10, done: true },
                            { id: 's_11', weight: 100, reps: 8, done: true }
                        ]
                    }
                ],
                [formatDateKey(fiveDaysAgo)]: [
                    {
                        id: 'ex_sample_6',
                        name: '랫풀다운',
                        sets: [
                            { id: 's_15', weight: 50, reps: 12, done: true },
                            { id: 's_16', weight: 55, reps: 10, done: true }
                        ]
                    }
                ]
            };
        }

        function loadFromStorage() {
            try {
                const savedUnit = localStorage.getItem(UNIT_KEY);
                if (savedUnit === 'kg' || savedUnit === 'lbs') {
                    appState.unit = savedUnit;
                }
                const rawData = localStorage.getItem(STORAGE_KEY);
                if (rawData) {
                    const parsed = JSON.parse(rawData);
                    appState.workouts = (typeof parsed === 'object' && parsed !== null) ? parsed : {};
                } else {
                    appState.workouts = generateSampleData();
                    saveToStorage();
                }
            } catch (e) {
                appState.workouts = {};
            }
        }

        function saveToStorage() {
            try {
                Object.keys(appState.workouts).forEach(dateKey => {
                    if (!Array.isArray(appState.workouts[dateKey]) || appState.workouts[dateKey].length === 0) {
                        delete appState.workouts[dateKey];
                    }
                });
                localStorage.setItem(STORAGE_KEY, JSON.stringify(appState.workouts));
                localStorage.setItem(UNIT_KEY, appState.unit);
            } catch (e) {
                showToast('저장 공간이 부족해 저장에 실패했습니다.');
            }
        }

        function showToast(message) {
            const container = document.getElementById('toast-container');
            const textEl = document.getElementById('toast-text');
            textEl.textContent = message;

            container.classList.remove('opacity-0', '-translate-y-2');
            container.classList.add('opacity-100', 'translate-y-0');

            if (toastTimeout) clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                container.classList.remove('opacity-100', 'translate-y-0');
                container.classList.add('opacity-0', '-translate-y-2');
            }, 2200);
        }

        function generateId(prefix = 'id') {
            return `${prefix}_${Date.now()}_${Math.random().toString(36).substring(2, 7)}`;
        }

        function getMostRecentPreviousWorkout(currentDateStr) {
            const pastDates = Object.keys(appState.workouts)
                .filter(d => d < currentDateStr && Array.isArray(appState.workouts[d]) && appState.workouts[d].length > 0)
                .sort((a, b) => b.localeCompare(a));

            if (pastDates.length === 0) return null;
            return {
                date: pastDates[0],
                exercises: appState.workouts[pastDates[0]]
            };
        }

        function renderYesterdayCard() {
            const prevData = getMostRecentPreviousWorkout(appState.activeDate);
            const dateLabelEl = document.getElementById('yesterday-date-label');
            const contentEl = document.getElementById('yesterday-summary-content');

            contentEl.classList.toggle('hidden', !appState.yesterdayExpanded);

            if (!prevData) {
                dateLabelEl.textContent = '이전 기록 없음';
                contentEl.innerHTML = `<p class="text-xs text-slate-400 py-1">아직 이전 날짜의 운동 기록이 없습니다. 오늘 첫 운동을 기록해 보세요!</p>`;
                return;
            }

            const currentD = parseDateKey(appState.activeDate);
            const prevD = parseDateKey(prevData.date);
            const diffDays = Math.round((currentD - prevD) / (1000 * 60 * 60 * 24));
            const relativeText = diffDays === 1 ? '어제' : `${diffDays}일 전`;

            dateLabelEl.textContent = `${relativeText} · ${formatKoreanDate(prevData.date, false)}`;

            contentEl.innerHTML = prevData.exercises.map(ex => {
                const setsSummary = (ex.sets || []).map(s => `${s.weight}${appState.unit}×${s.reps}`).join(', ');
                return `
                    <div class="flex items-start justify-between gap-2 bg-slate-950/60 border border-slate-800/80 rounded-xl px-3 py-2">
                        <div class="min-w-0 flex-1">
                            <div class="flex items-center gap-2">
                                <span class="font-semibold text-slate-100 text-xs truncate">${escapeHtml(ex.name)}</span>
                                <span class="text-[11px] text-indigo-400 font-medium shrink-0">${(ex.sets || []).length}세트</span>
                            </div>
                            <p class="text-[11px] text-slate-400 truncate mt-0.5">${escapeHtml(setsSummary || '세트 기록 없음')}</p>
                        </div>
                        <button type="button"
                                data-copy-date="${escapeHtml(prevData.date)}"
                                data-copy-name="${escapeHtml(ex.name)}"
                                onclick="handleCopyExerciseClick(this)"
                                class="shrink-0 text-[11px] bg-slate-800 hover:bg-indigo-600/30 hover:text-indigo-300 text-slate-300 border border-slate-700 px-2 py-1 rounded-lg transition active:scale-95">
                            + 불러오기
                        </button>
                    </div>
                `;
            }).join('');
        }

        function handleCopyExerciseClick(btn) {
            const prevDateStr = btn.getAttribute('data-copy-date');
            const exerciseName = btn.getAttribute('data-copy-name');
            copyExerciseFromYesterday(exerciseName, prevDateStr);
        }

        function toggleYesterdayDetails() {
            appState.yesterdayExpanded = !appState.yesterdayExpanded;
            const contentEl = document.getElementById('yesterday-summary-content');
            const textEl = document.getElementById('yesterday-toggle-text');
            const chevronEl = document.getElementById('yesterday-chevron');

            contentEl.classList.toggle('hidden', !appState.yesterdayExpanded);
            textEl.textContent = appState.yesterdayExpanded ? '접기' : '펼치기';
            chevronEl.style.transform = appState.yesterdayExpanded ? 'rotate(0deg)' : 'rotate(180deg)';
        }

        function copyExerciseFromYesterday(exerciseName, prevDateStr) {
            const prevList = appState.workouts[prevDateStr] || [];
            const targetEx = prevList.find(e => e.name === exerciseName);
            if (!targetEx) return;

            if (!appState.workouts[appState.activeDate]) {
                appState.workouts[appState.activeDate] = [];
            }

            const newSets = (targetEx.sets || []).map(s => ({
                id: generateId('set'),
                weight: Number(s.weight) || 0,
                reps: Number(s.reps) || 0,
                done: false
            }));

            appState.workouts[appState.activeDate].push({
                id: generateId('ex'),
                name: targetEx.name,
                sets: newSets.length > 0 ? newSets : [{ id: generateId('set'), weight: 20, reps: 10, done: false }]
            });

            saveToStorage();
            renderAll();
            showToast(`'${exerciseName}' 루틴을 불러왔습니다`);
        }

        function handleAddExercise(event) {
            event.preventDefault();
            const inputEl = document.getElementById('new-exercise-input');
            const name = inputEl.value.trim();
            if (!name) {
                showToast('운동 이름을 입력해 주세요');
                inputEl.focus();
                return;
            }
            addExerciseToToday(name);
            inputEl.value = '';
        }

        function addExerciseToToday(exerciseName) {
            const dateKey = appState.activeDate;
            if (!appState.workouts[dateKey]) {
                appState.workouts[dateKey] = [];
            }

            let defaultWeight = 20;
            let defaultReps = 10;
            const allDatesDesc = Object.keys(appState.workouts).sort((a, b) => b.localeCompare(a));
            for (const d of allDatesDesc) {
                const found = (appState.workouts[d] || []).find(ex => ex.name === exerciseName);
                if (found && Array.isArray(found.sets) && found.sets.length > 0) {
                    const lastSet = found.sets[found.sets.length - 1];
                    defaultWeight = Number(lastSet.weight) || 20;
                    defaultReps = Number(lastSet.reps) || 10;
                    break;
                }
            }

            appState.workouts[dateKey].push({
                id: generateId('ex'),
                name: exerciseName,
                sets: [
                    { id: generateId('set'), weight: defaultWeight, reps: defaultReps, done: false }
                ]
            });

            saveToStorage();
            renderAll();
            showToast(`'${exerciseName}' 추가됨`);
        }

        function deleteExercise(exerciseId) {
            const dateKey = appState.activeDate;
            if (!appState.workouts[dateKey]) return;

            appState.workouts[dateKey] = appState.workouts[dateKey].filter(ex => ex.id !== exerciseId);
            saveToStorage();
            renderAll();
            showToast('운동 종목이 삭제되었습니다');
        }

        function addSetToExercise(exerciseId) {
            const dateKey = appState.activeDate;
            const list = appState.workouts[dateKey];
            if (!list) return;

            const exercise = list.find(ex => ex.id === exerciseId);
            if (!exercise) return;

            const lastSet = exercise.sets[exercise.sets.length - 1];
            const nextWeight = lastSet ? Number(lastSet.weight) || 0 : 20;
            const nextReps = lastSet ? Number(lastSet.reps) || 0 : 10;

            exercise.sets.push({
                id: generateId('set'),
                weight: nextWeight,
                reps: nextReps,
                done: false
            });

            saveToStorage();
            renderAll();
        }

        function deleteSet(exerciseId, setId) {
            const dateKey = appState.activeDate;
            const list = appState.workouts[dateKey];
            if (!list) return;

            const exercise = list.find(ex => ex.id === exerciseId);
            if (!exercise) return;

            exercise.sets = exercise.sets.filter(s => s.id !== setId);
            saveToStorage();
            renderAll();
        }

        function updateSetField(exerciseId, setId, field, value) {
            const dateKey = appState.activeDate;
            const list = appState.workouts[dateKey];
            if (!list) return;

            const exercise = list.find(ex => ex.id === exerciseId);
            if (!exercise) return;

            const targetSet = exercise.sets.find(s => s.id === setId);
            if (!targetSet) return;

            if (field === 'weight' || field === 'reps') {
                const num = parseFloat(value);
                targetSet[field] = Number.isNaN(num) || num < 0 ? 0 : num;
                saveToStorage();
                updateTodaySummaryBadge();
                renderCalendar();
            } else if (field === 'done') {
                targetSet.done = Boolean(value);
                saveToStorage();
                renderTodayExercises();
                renderCalendar();
                if (targetSet.done) {
                    showToast('세트 완료! 잘하셨어요 💪');
                }
            }
        }

        function updateTodaySummaryBadge() {
            const list = appState.workouts[appState.activeDate] || [];
            const exerciseCount = list.length;
            let completedSets = 0;
            let totalSets = 0;

            list.forEach(ex => {
                (ex.sets || []).forEach(s => {
                    totalSets++;
                    if (s.done) completedSets++;
                });
            });

            document.getElementById('today-summary-badge').textContent =
                `${exerciseCount}종목 · ${completedSets}/${totalSets}세트 완료`;
        }

        function renderTodayExercises() {
            const listContainer = document.getElementById('today-exercises-list');
            const emptyState = document.getElementById('today-empty-state');
            const todayList = appState.workouts[appState.activeDate] || [];

            updateTodaySummaryBadge();

            if (todayList.length === 0) {
                listContainer.innerHTML = '';
                emptyState.classList.remove('hidden');
                return;
            }

            emptyState.classList.add('hidden');

            listContainer.innerHTML = todayList.map(ex => {
                const sets = ex.sets || [];
                const doneCount = sets.filter(s => s.done).length;
                const allDone = sets.length > 0 && doneCount === sets.length;

                const setsHtml = sets.map((s, idx) => {
                    const rowBg = s.done
                        ? 'bg-emerald-950/35 border-emerald-500/30'
                        : 'bg-slate-950/80 border-slate-800/80';

                    return `
                        <div class="grid grid-cols-12 items-center gap-2 px-3 py-2 rounded-xl border ${rowBg} transition">
                            <div class="col-span-2 text-center">
                                <span class="inline-flex items-center justify-center w-6 h-6 rounded-lg text-xs font-bold ${s.done ? 'bg-emerald-500/20 text-emerald-400' : 'bg-slate-800 text-slate-300'}">
                                    ${idx + 1}
                                </span>
                            </div>

                            <div class="col-span-4">
                                <input type="number" inputmode="decimal" step="any" min="0" value="${escapeHtml(s.weight)}"
                                       onchange="updateSetField('${escapeHtml(ex.id)}', '${escapeHtml(s.id)}', 'weight', this.value)"
                                       onfocus="this.select()"
                                       class="w-full bg-slate-900 border border-slate-700 focus:border-emerald-500 rounded-lg py-1.5 px-2 text-center text-sm font-bold text-white outline-none">
                            </div>

                            <div class="col-span-3">
                                <input type="number" inputmode="numeric" min="0" value="${escapeHtml(s.reps)}"
                                       onchange="updateSetField('${escapeHtml(ex.id)}', '${escapeHtml(s.id)}', 'reps', this.value)"
                                       onfocus="this.select()"
                                       class="w-full bg-slate-900 border border-slate-700 focus:border-emerald-500 rounded-lg py-1.5 px-2 text-center text-sm font-bold text-white outline-none">
                            </div>

                            <div class="col-span-3 flex items-center justify-end gap-1.5">
                                <label class="cursor-pointer flex items-center justify-center p-1">
                                    <input type="checkbox" ${s.done ? 'checked' : ''}
                                           onchange="updateSetField('${escapeHtml(ex.id)}', '${escapeHtml(s.id)}', 'done', this.checked)"
                                           class="set-checkbox">
                                </label>
                                <button type="button" onclick="deleteSet('${escapeHtml(ex.id)}', '${escapeHtml(s.id)}')" aria-label="세트 삭제" class="p-1.5 text-slate-500 hover:text-rose-400 rounded-lg transition">
                                    <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
                                </button>
                            </div>
                        </div>
                    `;
                }).join('');

                return `
                    <div class="bg-slate-900 border ${allDone ? 'border-emerald-500/40' : 'border-slate-800'} rounded-2xl p-4 shadow-sm space-y-3 transition">
                        <div class="flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2 min-w-0">
                                <h3 class="text-base font-bold text-white truncate">${escapeHtml(ex.name)}</h3>
                                <span class="text-xs px-2 py-0.5 rounded-full font-medium shrink-0 ${allDone ? 'bg-emerald-500/20 text-emerald-400' : 'bg-slate-800 text-slate-400'}">
                                    ${doneCount}/${sets.length} 세트
                                </span>
                            </div>
                            <button type="button" onclick="deleteExercise('${escapeHtml(ex.id)}')" class="text-xs text-slate-500 hover:text-rose-400 px-2 py-1 rounded-lg hover:bg-slate-800 transition shrink-0">
                                종목 삭제
                            </button>
                        </div>

                        <div class="grid grid-cols-12 text-[11px] font-semibold text-slate-400 px-3">
                            <div class="col-span-2 text-center">세트</div>
                            <div class="col-span-4 text-center">무게 (${escapeHtml(appState.unit)})</div>
                            <div class="col-span-3 text-center">횟수 (회)</div>
                            <div class="col-span-3 text-right pr-2">완료</div>
                        </div>

                        <div class="space-y-2">
                            ${setsHtml}
                        </div>

                        <button type="button" onclick="addSetToExercise('${escapeHtml(ex.id)}')"
                                class="w-full py-2.5 rounded-xl bg-slate-800/90 hover:bg-slate-800 active:bg-slate-700 border border-slate-700/80 text-emerald-400 font-semibold text-xs flex items-center justify-center gap-1.5 transition active:scale-[0.99]">
                            <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
                            세트 추가 (+)
                        </button>
                    </div>
                `;
            }).join('');
        }

        function changeCalendarMonth(delta) {
            appState.calendarMonth += delta;
            if (appState.calendarMonth > 11) {
                appState.calendarMonth = 0;
                appState.calendarYear++;
            } else if (appState.calendarMonth < 0) {
                appState.calendarMonth = 11;
                appState.calendarYear--;
            }
            renderCalendar();
        }

        function calculateWorkoutStats() {
            const year = appState.calendarYear;
            const month = appState.calendarMonth;
            const monthPrefix = `${year}-${String(month + 1).padStart(2, '0')}`;

            const monthWorkoutDays = Object.keys(appState.workouts).filter(dateKey => {
                return dateKey.startsWith(monthPrefix) && Array.isArray(appState.workouts[dateKey]) && appState.workouts[dateKey].length > 0;
            }).length;

            let streak = 0;
            const checkDate = new Date();
            const todayKey = formatDateKey(checkDate);

            if (!appState.workouts[todayKey] || appState.workouts[todayKey].length === 0) {
                checkDate.setDate(checkDate.getDate() - 1);
            }

            while (true) {
                const key = formatDateKey(checkDate);
                if (appState.workouts[key] && appState.workouts[key].length > 0) {
                    streak++;
                    checkDate.setDate(checkDate.getDate() - 1);
                } else {
                    break;
                }
            }

            document.getElementById('stat-month-days').textContent = monthWorkoutDays;
            document.getElementById('stat-streak-days').textContent = streak;
        }

        function renderCalendar() {
            const year = appState.calendarYear;
            const month = appState.calendarMonth;

            document.getElementById('calendar-month-title').textContent = `${year}년 ${month + 1}월`;
            calculateWorkoutStats();

            const firstDayOfWeek = new Date(year, month, 1).getDay();
            const daysInMonth = new Date(year, month + 1, 0).getDate();
            const todayKey = formatDateKey(new Date());

            const gridEl = document.getElementById('calendar-days-grid');
            let cellsHtml = '';

            for (let i = 0; i < firstDayOfWeek; i++) {
                cellsHtml += `<div class="h-11"></div>`;
            }

            for (let day = 1; day <= daysInMonth; day++) {
                const dateKey = `${year}-${String(month + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
                const dayWorkouts = appState.workouts[dateKey] || [];
                const hasWorkout = dayWorkouts.length > 0;
                const isSelected = appState.selectedCalendarDate === dateKey;
                const isToday = dateKey === todayKey;

                let cellClasses = 'h-11 rounded-xl flex flex-col items-center justify-center relative transition active:scale-95 cursor-pointer ';
                if (isSelected) {
                    cellClasses += 'bg-emerald-600 text-white font-bold shadow-md shadow-emerald-950/50 ';
                } else if (hasWorkout) {
                    cellClasses += 'bg-slate-800/90 text-white font-semibold border border-emerald-500/40 hover:bg-slate-800 ';
                } else {
                    cellClasses += 'text-slate-400 hover:bg-slate-800/50 ';
                }

                if (isToday && !isSelected) {
                    cellClasses += 'ring-1 ring-amber-400/70 ';
                }

                let dotsHtml = `<div class="h-1.5"></div>`;
                if (hasWorkout) {
                    const dotCount = Math.min(dayWorkouts.length, 3);
                    const dotColor = isSelected ? 'bg-white' : 'bg-emerald-400';
                    dotsHtml = `<div class="flex gap-0.5 mt-0.5">` +
                        Array(dotCount).fill(`<span class="w-1 h-1 rounded-full ${dotColor}"></span>`).join('') +
                        `</div>`;
                }

                cellsHtml += `
                    <button type="button" onclick="selectCalendarDate('${dateKey}')" class="${cellClasses}">
                        <span class="text-xs leading-none">${day}</span>
                        ${dotsHtml}
                    </button>
                `;
            }

            gridEl.innerHTML = cellsHtml;
            renderSelectedDateDetails();
        }

        function selectCalendarDate(dateKey) {
            appState.selectedCalendarDate = dateKey;
            renderCalendar();
        }

        function renderSelectedDateDetails() {
            const dateKey = appState.selectedCalendarDate;
            const titleEl = document.getElementById('selected-date-title');
            const subtitleEl = document.getElementById('selected-date-subtitle');
            const containerEl = document.getElementById('selected-date-workouts');
            const editBtn = document.getElementById('edit-selected-date-btn');

            titleEl.textContent = formatKoreanDate(dateKey, true);
            editBtn.classList.remove('hidden');

            const workouts = appState.workouts[dateKey] || [];
            if (workouts.length === 0) {
                subtitleEl.textContent = '기록된 운동이 없는 휴식일입니다';
                containerEl.innerHTML = `<div class="text-center py-6 text-xs text-slate-500">이 날에는 운동 기록이 없습니다.</div>`;
                return;
            }

            const totalSets = workouts.reduce((sum, ex) => sum + (ex.sets || []).length, 0);
            subtitleEl.textContent = `총 ${workouts.length}종목 · ${totalSets}세트 수행`;

            containerEl.innerHTML = workouts.map(ex => {
                const setsBadges = (ex.sets || []).map((s, idx) => `
                    <span class="inline-flex items-center gap-1 px-2 py-1 rounded-lg text-xs ${s.done ? 'bg-emerald-500/15 text-emerald-300 border border-emerald-500/30' : 'bg-slate-800 text-slate-300'}">
                        <span class="text-[10px] opacity-70">${idx + 1}세트</span>
                        <span class="font-semibold">${escapeHtml(s.weight)}${escapeHtml(appState.unit)} × ${escapeHtml(s.reps)}회</span>
                    </span>
                `).join('');

                return `
                    <div class="bg-slate-950/70 border border-slate-800/90 rounded-xl p-3 space-y-2">
                        <div class="flex items-center justify-between">
                            <span class="font-bold text-sm text-slate-100">${escapeHtml(ex.name)}</span>
                            <span class="text-xs text-slate-400">${(ex.sets || []).length}세트</span>
                        </div>
                        <div class="flex flex-wrap gap-1.5">
                            ${setsBadges}
                        </div>
                    </div>
                `;
            }).join('');
        }

        function switchToSelectedDateForEdit() {
            appState.activeDate = appState.selectedCalendarDate;
            switchTab('today');
            renderAll();
            showToast(`${formatKoreanDate(appState.activeDate, false)} 기록 화면으로 전환됨`);
        }

        function switchTab(tabName) {
            const tabToday = document.getElementById('tab-today');
            const tabCalendar = document.getElementById('tab-calendar');
            const btnToday = document.getElementById('nav-btn-today');
            const btnCalendar = document.getElementById('nav-btn-calendar');
            const indToday = document.getElementById('nav-indicator-today');
            const indCalendar = document.getElementById('nav-indicator-calendar');

            if (tabName === 'today') {
                tabToday.classList.remove('hidden');
                tabCalendar.classList.add('hidden');
                btnToday.classList.add('text-emerald-400');
                btnToday.classList.remove('text-slate-400');
                btnCalendar.classList.remove('text-emerald-400');
                btnCalendar.classList.add('text-slate-400');
                indToday.classList.remove('hidden');
                indCalendar.classList.add('hidden');
            } else {
                tabToday.classList.add('hidden');
                tabCalendar.classList.remove('hidden');
                btnCalendar.classList.add('text-emerald-400');
                btnCalendar.classList.remove('text-slate-400');
                btnToday.classList.remove('text-emerald-400');
                btnToday.classList.add('text-slate-400');
                indCalendar.classList.remove('hidden');
                indToday.classList.add('hidden');
                renderCalendar();
            }
        }

        function toggleWeightUnit() {
            appState.unit = appState.unit === 'kg' ? 'lbs' : 'kg';
            saveToStorage();
            renderAll();
            showToast(`무게 단위가 ${appState.unit}로 변경되었습니다`);
        }

        function updateHeaderAndUnitUI() {
            const todayKey = formatDateKey(new Date());
            const dateText = formatKoreanDate(appState.activeDate, true);
            const suffix = appState.activeDate === todayKey ? ' · 오늘' : ' · 날짜 선택됨';
            document.getElementById('header-date-display').textContent = dateText + suffix;
            document.getElementById('current-unit-label').textContent = appState.unit;
        }

        function openSettingsModal() {
            resetConfirmPending = false;
            const resetBtn = document.getElementById('reset-sample-btn');
            resetBtn.textContent = '초기 샘플 데이터로 되돌리기';
            resetBtn.classList.remove('bg-rose-600', 'text-white');

            document.getElementById('active-date-picker').value = appState.activeDate;
            document.getElementById('settings-modal').classList.remove('hidden');
        }

        function closeSettingsModal() {
            document.getElementById('settings-modal').classList.add('hidden');
        }

        function applyActiveDateChange() {
            const picker = document.getElementById('active-date-picker');
            if (!picker.value) return;
            appState.activeDate = picker.value;
            const parsed = parseDateKey(picker.value);
            appState.calendarYear = parsed.getFullYear();
            appState.calendarMonth = parsed.getMonth();
            appState.selectedCalendarDate = picker.value;

            closeSettingsModal();
            renderAll();
            showToast(`${formatKoreanDate(appState.activeDate, false)} 날짜로 이동했습니다`);
        }

        function exportWorkoutData() {
            const dataStr = JSON.stringify(appState.workouts, null, 2);
            const blob = new Blob([dataStr], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `workout_backup_${formatDateKey(new Date())}.json`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            showToast('백업 파일이 다운로드되었습니다');
        }

        function importWorkoutData(event) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const imported = JSON.parse(e.target.result);
                    if (typeof imported === 'object' && imported !== null && !Array.isArray(imported)) {
                        appState.workouts = imported;
                        saveToStorage();
                        renderAll();
                        closeSettingsModal();
                        showToast('운동 기록을 성공적으로 복원했습니다');
                    } else {
                        showToast('올바르지 않은 백업 파일 형식입니다');
                    }
                } catch (err) {
                    showToast('파일을 읽는 중 오류가 발생했습니다');
                }
            };
            reader.readAsText(file);
            event.target.value = '';
        }

        function handleResetSampleData() {
            const btn = document.getElementById('reset-sample-btn');
            if (!resetConfirmPending) {
                resetConfirmPending = true;
                btn.textContent = '정말 초기화할까요? 한 번 더 누르면 실행됩니다';
                btn.classList.add('bg-rose-600', 'text-white');
                return;
            }

            appState.workouts = generateSampleData();
            appState.activeDate = formatDateKey(new Date());
            saveToStorage();
            renderAll();
            closeSettingsModal();
            showToast('샘플 데이터로 초기화되었습니다');
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }

        function renderAll() {
            updateHeaderAndUnitUI();
            renderYesterdayCard();
            renderTodayExercises();
            renderCalendar();
        }

        window.addEventListener('DOMContentLoaded', () => {
            loadFromStorage();
            renderAll();
        });
    </script>
</body>
</html>
