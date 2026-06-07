<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>NELSEROMI</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts (Inter & Noto Serif KR) -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Noto+Serif+KR:wght@300;400;600&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        body {
            font-family: 'Noto Serif KR', serif;
            background-color: #020617;
            overflow: hidden;
            margin: 0;
            padding: 0;
            width: 100vw;
            height: 100vh;
        }
        .inter-font {
            font-family: 'Inter', sans-serif;
        }
        
        /* 0.3초 초스피드 안착 및 영롱한 글로우 효과 */
        @keyframes landGlow {
            0% {
                box-shadow: 0 0 30px rgba(34, 211, 238, 1);
                border-color: rgba(34, 211, 238, 1);
                transform: scale(1.1);
            }
            100% {
                box-shadow: 0 0 15px rgba(34, 211, 238, 0.6);
                border-color: rgba(34, 211, 238, 0.8);
                transform: scale(1);
            }
        }
        .landed-pulse {
            animation: landGlow 0.3s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        /* 배경 미세 파티클 서서히 회전 */
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-15px) rotate(2deg); }
        }
        .float-bg {
            animation: floatSlow 10s ease-in-out infinite;
        }

        /* 롤링 가사 줄 애니메이션 */
        .lyric-line {
            transition: transform 0.5s cubic-bezier(0.16, 1, 0.3, 1), opacity 0.5s cubic-bezier(0.16, 1, 0.3, 1), filter 0.5s ease;
            width: 100%;
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
        }
        
        /* [중요] 현재 조립중인 활성화 줄을 하단으로 더 밀어내어 상단 영역과의 간격 확보 */
        .lyric-line.active-line {
            opacity: 1 !important;
            transform: scale(1) translateY(24px);
            filter: blur(0px);
            z-index: 40;
        }
        
        /* 이전 완성된 줄 (반투명 및 상단으로 정밀 이동) */
        .lyric-line.previous-line {
            opacity: 0.50 !important;
            transform: scale(0.85) translateY(-32px);
            filter: blur(0.5px);
            z-index: 20;
        }
        
        /* 화면에서 완전히 사라질 줄 */
        .lyric-line.hidden-line {
            opacity: 0 !important;
            transform: scale(0.72) translateY(-72px);
            filter: blur(3px);
            pointer-events: none;
            z-index: 10;
        }
    </style>
</head>
<body class="w-screen h-screen relative select-none text-zinc-100 flex flex-col justify-between">

    <!-- 뒷배경 캔버스 공간 -->
    <canvas id="particle-canvas" class="absolute inset-0 w-full h-full pointer-events-none z-0"></canvas>

    <!-- 영롱한 비주얼 그라데이션 광원 효과 -->
    <div class="absolute inset-0 bg-radial-gradient pointer-events-none z-0 opacity-40 bg-[radial-gradient(circle_at_center,rgba(6,182,212,0.12),transparent_70%)]"></div>
    <div class="absolute top-0 left-0 w-full h-1/3 pointer-events-none z-0 bg-gradient-to-b from-cyan-950/20 to-transparent"></div>

    <!-- ============================================== -->
    <!-- SCREEN 1: Setup Room (대기실 및 가사 입력 창) -->
    <!-- ============================================== -->
    <div id="setup-screen" class="absolute inset-0 z-50 flex items-center justify-center p-4 bg-slate-950/95 backdrop-blur-md transition-all duration-700">
        <div class="w-full max-w-2xl bg-slate-900/80 border border-slate-800 rounded-3xl p-6 md:p-8 shadow-2xl relative overflow-hidden">
            <div class="absolute top-0 right-0 w-40 h-40 bg-cyan-500/10 rounded-full blur-3xl pointer-events-none"></div>
            <div class="absolute bottom-0 left-0 w-40 h-40 bg-emerald-500/10 rounded-full blur-3xl pointer-events-none"></div>

            <div class="text-center mb-8">
                <span class="text-cyan-400 font-semibold text-xs tracking-[0.4em] uppercase inter-font">NEULSEROMI</span>
                <h1 class="text-3xl md:text-5xl font-extrabold mt-2 tracking-[0.2em] bg-gradient-to-r from-cyan-300 via-teal-100 to-emerald-300 bg-clip-text text-transparent uppercase inter-font">
                    NELSEROMI
                </h1>
                <div class="w-12 h-0.5 bg-gradient-to-r from-cyan-500 to-emerald-500 mx-auto mt-4 rounded-full opacity-60"></div>
            </div>

            <!-- 프리셋 버튼 모음 -->
            <div class="mb-6">
                <label class="block text-slate-400 text-xs font-semibold uppercase tracking-wider mb-2.5 inter-font">Presets</label>
                <div class="grid grid-cols-3 gap-3">
                    <button onclick="loadPreset(0)" class="preset-btn py-3 px-3 text-xs md:text-sm bg-slate-800/60 hover:bg-slate-800 border border-slate-700/50 rounded-xl transition duration-300 text-slate-300 hover:text-white flex flex-col items-center justify-center">
                        <span class="font-semibold text-cyan-300">아이유</span>
                        <span class="text-[11px] opacity-75 mt-0.5">밤편지</span>
                    </button>
                    <button onclick="loadPreset(1)" class="preset-btn py-3 px-3 text-xs md:text-sm bg-slate-800/60 hover:bg-slate-800 border border-slate-700/50 rounded-xl transition duration-300 text-slate-300 hover:text-white flex flex-col items-center justify-center">
                        <span class="font-semibold text-cyan-300">이적</span>
                        <span class="text-[11px] opacity-75 mt-0.5">걱정말아요 그대</span>
                    </button>
                    <button onclick="loadPreset(2)" class="preset-btn py-3 px-3 text-xs md:text-sm bg-slate-800/60 hover:bg-slate-800 border border-slate-700/50 rounded-xl transition duration-300 text-slate-300 hover:text-white flex flex-col items-center justify-center">
                        <span class="font-semibold text-cyan-300">김광석</span>
                        <span class="text-[11px] opacity-75 mt-0.5">서른 즈음에</span>
                    </button>
                </div>
            </div>

            <!-- 가사 입력 인풋 -->
            <div class="mb-8">
                <label class="block text-slate-400 text-xs font-semibold uppercase tracking-wider mb-2.5 inter-font">Input Lyrics</label>
                <textarea id="lyrics-input" rows="6" 
                    class="w-full bg-slate-950/80 border border-slate-800 focus:border-cyan-500/50 focus:ring-1 focus:ring-cyan-500/20 rounded-2xl p-4 text-slate-200 text-sm md:text-base outline-none resize-none transition duration-300 font-sans leading-relaxed"
                    placeholder="여기에 한 행씩 노래 가사를 채워 넣어 보세요."></textarea>
            </div>

            <!-- 실행하기 버튼 -->
            <button onclick="startLyricCanvas()" 
                class="w-full py-4 bg-gradient-to-r from-cyan-500 to-emerald-500 hover:from-cyan-400 hover:to-emerald-400 text-slate-950 font-bold tracking-widest uppercase inter-font rounded-xl shadow-lg shadow-cyan-950/30 transition-all duration-300 transform active:scale-95 flex items-center justify-center gap-2">
                <i class="fa-solid fa-play"></i>
                Start Sandbox
            </button>
        </div>
    </div>


    <!-- ============================================== -->
    <!-- SCREEN 2: Play Ground (리버스 가사 조립 인터랙티브 스페이스) -->
    <!-- ============================================== -->
    <div id="game-screen" class="hidden flex-1 flex flex-col justify-between w-full h-full relative z-10 p-4 md:p-6" onclick="handleCanvasClick(event)">
        
        <!-- 상단 헤더 HUD -->
        <header class="w-full flex justify-between items-center bg-slate-950/40 backdrop-blur-md border border-white/5 rounded-2xl px-4 py-3 md:px-6 z-40">
            <div class="flex items-center gap-2">
                <button onclick="exitToSetup(event)" class="px-3.5 py-1.5 bg-slate-900/80 hover:bg-slate-800 border border-slate-700/80 text-xs text-slate-300 hover:text-white rounded-lg transition flex items-center gap-2">
                    <i class="fa-solid fa-pen-to-square text-[10px]"></i> Edit
                </button>
                <button onclick="restartExperience(event)" class="px-3.5 py-1.5 bg-slate-900/80 hover:bg-slate-800 border border-slate-700/80 text-xs text-slate-300 hover:text-white rounded-lg transition flex items-center gap-1.5">
                    <i class="fa-solid fa-rotate-right text-[10px]"></i> Reset
                </button>
            </div>

            <!-- 진행 상황 바 -->
            <div class="hidden sm:flex items-center gap-3">
                <div class="w-32 bg-slate-900 h-2 rounded-full overflow-hidden border border-slate-800">
                    <div id="progress-bar" class="bg-gradient-to-r from-cyan-400 to-emerald-400 h-full w-0 transition-all duration-300"></div>
                </div>
                <span id="progress-text" class="text-xs text-slate-400 inter-font font-semibold">0 / 0</span>
            </div>

            <!-- 오토플레이 버튼 -->
            <div class="flex items-center gap-2">
                <button id="autoplay-btn" onclick="toggleAutoplay(event)" class="px-3.5 py-1.5 bg-slate-900/80 hover:bg-cyan-500/20 border border-slate-700 hover:border-cyan-500/40 text-xs text-slate-300 hover:text-cyan-300 rounded-lg transition flex items-center gap-1.5">
                    <i id="autoplay-icon" class="fa-solid fa-play text-[10px]"></i> <span id="autoplay-txt">Auto</span>
                </button>
            </div>
        </header>

        <!-- [상단] 흩뿌려진 조각 구역 (NELSEROMI) - 높이를 35vh로 슬림화 및 하위 레이어 z-10 지정 -->
        <section id="floor-container" class="w-full h-[35vh] relative bg-slate-950/20 border border-white/5 rounded-3xl overflow-visible backdrop-blur-sm mt-3 z-10">
            <!-- 가이드 격자 레이아웃 뒷배경 -->
            <div class="absolute inset-0 bg-[linear-gradient(rgba(255,255,255,0.01)_1px,transparent_1px),linear-gradient(90deg,rgba(255,255,255,0.01)_1px,transparent_1px)] bg-[size:40px_40px] pointer-events-none rounded-3xl"></div>
            
            <!-- NELSEROMI 네임태그 로고 -->
            <div class="absolute top-3 left-4 text-xs font-semibold text-cyan-400/80 uppercase tracking-[0.25em] flex items-center gap-2 pointer-events-none inter-font">
                <i class="fa-solid fa-star text-[10px] animate-pulse"></i>
                <span>NELSEROMI</span>
            </div>

            <!-- 글자 조각 배치 판 -->
            <div id="word-sandbox" class="w-full h-full relative overflow-visible">
                <!-- 동적으로 생성된 가사 조각이 들어옵니다 -->
            </div>
        </section>

        <!-- [하단] 조립되어 내려와 꽂히는 타겟 구역 - 화면 맨 아래로 정렬(justify-end pb-16)하고 z-index를 올려 완벽 차단 방지 -->
        <main class="flex-1 flex flex-col justify-end pb-16 items-center relative overflow-visible mt-4 h-[40vh] z-30">
            <!-- 롤링 가사 뷰포트 -->
            <div class="w-full max-w-4xl h-[180px] relative overflow-visible flex items-center justify-center">
                <!-- 롤링 컨테이너 -->
                <div id="scroll-container" class="absolute w-full transition-all duration-500 cubic-bezier(0.16, 1, 0.3, 1) flex flex-col gap-0 justify-center items-center overflow-visible">
                    <!-- 가사 라인이 동적으로 생성됩니다 -->
                </div>
            </div>
        </main>

    </div>

    <script>
        // 기본 제공 3종 고감도 발라드 가사 프리셋
        const PRESETS = [
            `이 밤 그날의 반딧불을\n당신의 창 가까이 보낼게요\n음 사랑한다는 말이에요\n\n나 우리의 첫 입맞춤을 떠올려\n그럼 언제든 눈을 감고\n음 가장 먼 곳으로 가요`,
            
            `그대여 아무 걱정 하지 말아요\n우리 함께 노래 합시다\n그대의 아픈 기억들 모두 다\n그대 가슴에 깊이 묻어 버리고\n\n지나간 것은 지나간 대로\n그런 의미가 있죠`,
            
            `또 하루 멀어져 간다\n내뿜은 담배 연기처럼\n작기만 한 내 기억 속엔\n무엇이 채워져 있나\n\n계절은 다시 돌아오지만\n떠나간 내 사랑은 어디에`
        ];

        let linesData = [];       // 가사 라인 구조 정보
        let globalWords = [];     // 조립할 모든 단어 배열
        let nextWordIndex = 0;    // 다음에 날아갈 타겟 단어 인덱스
        let currentLineIndex = 0; // 활성화되어 조립 중인 줄의 번호
        
        let autoplayTimer = null; // 오토플레이 제어용 타이머
        let isAutoplayActive = false;

        // 한 줄이 조립 완료되어 다음 클릭 대기 상태인지를 나타내는 플래그
        let isLineCompletePending = false; 

        // 프리셋 로딩 기능
        function loadPreset(index) {
            document.getElementById('lyrics-input').value = PRESETS[index];
            const btns = document.querySelectorAll('.preset-btn');
            btns.forEach((btn, i) => {
                if (i === index) {
                    btn.classList.add('border-cyan-500/50', 'bg-slate-800/80', 'ring-2', 'ring-cyan-500/10');
                } else {
                    btn.classList.remove('border-cyan-500/50', 'bg-slate-800/80', 'ring-2', 'ring-cyan-500/10');
                }
            });
        }

        // 초기 시작 및 단축키 바인딩
        window.addEventListener('load', () => {
            loadPreset(0);
            initBackgroundCanvas();

            // 스페이스바 조작 통합 바인딩 (가사 텍스트 에어리어에서 입력중이 아닐 때만 발동)
            window.addEventListener('keydown', (e) => {
                if (e.code === 'Space') {
                    const isSetupVisible = !document.getElementById('setup-screen').classList.contains('hidden');
                    if (!isSetupVisible && document.activeElement.tagName !== 'TEXTAREA') {
                        e.preventDefault();
                        handleInteractionTrigger();
                    }
                }
            });
        });
    </script>

    <script>
        // 가사를 파싱하여 자료구조화
        function parseLyrics(rawText) {
            const rawLines = rawText.split('\n')
                .map(line => line.trim())
                .filter(line => line.length > 0);
            
            linesData = [];
            globalWords = [];
            let globalCounter = 0;

            rawLines.forEach((lineText, lIdx) => {
                const words = lineText.split(/\s+/).filter(w => w.length > 0);
                const lineWordsObj = [];

                words.forEach((wText, wIdx) => {
                    const wordObj = {
                        text: wText,
                        lineIndex: lIdx,
                        wordIndex: wIdx,
                        globalIndex: globalCounter,
                        isLanded: false,
                        element: null,      // 상단 흩뿌려진 엘리먼트
                        slotElement: null,  // 하단 고정 수령 슬롯 엘리먼트
                        scatterX: 0,
                        scatterY: 0,
                        scatterRot: 0
                    };
                    lineWordsObj.push(wordObj);
                    globalWords.push(wordObj);
                    globalCounter++;
                });

                linesData.push({
                    text: lineText,
                    words: lineWordsObj
                });
            });
        }

        // 하단 슬롯 생성기
        function buildLyricDisplay() {
            const scrollContainer = document.getElementById('scroll-container');
            scrollContainer.innerHTML = ''; 

            linesData.forEach((line, lIdx) => {
                const lineEl = document.createElement('div');
                lineEl.id = `line-${lIdx}`;
                lineEl.className = `lyric-line flex flex-wrap justify-center py-4 px-2 w-full`;
                
                line.words.forEach((word) => {
                    const slot = document.createElement('div');
                    slot.className = `inline-block relative mx-1.5 my-1 px-3 py-1.5 rounded-xl border border-dashed border-cyan-500/10 bg-cyan-950/5 min-w-[4rem] h-[2.7rem] flex items-center justify-center transition-all duration-300 overflow-visible`;
                    slot.innerHTML = `
                        <span class="opacity-0 pointer-events-none whitespace-nowrap text-sm md:text-base px-1">${word.text}</span>
                    `;
                    
                    word.slotElement = slot;
                    lineEl.appendChild(slot);
                });

                scrollContainer.appendChild(lineEl);
            });
        }

        // 상단에 무작위로 가사 조각 분산 흩뿌리기
        function scatterWordsOnFloor() {
            const sandbox = document.getElementById('word-sandbox');
            sandbox.innerHTML = ''; 

            const sandboxWidth = sandbox.clientWidth;
            const sandboxHeight = sandbox.clientHeight;
            const count = globalWords.length;

            if (count === 0) return;

            let xPositions = [];
            for (let i = 0; i < count; i++) {
                xPositions.push(0.08 + (i / (count - 1 || 1)) * 0.84);
            }
            xPositions = xPositions.sort(() => Math.random() - 0.5);

            globalWords.forEach((word, idx) => {
                const tile = document.createElement('div');
                tile.id = `tile-${word.globalIndex}`;
                tile.className = `absolute z-10 px-4 py-2 bg-slate-900 border border-slate-700 hover:border-cyan-400 text-slate-100 hover:text-white rounded-xl shadow-lg shadow-black/50 cursor-pointer select-none whitespace-nowrap text-xs md:text-sm font-light transition-all duration-200 pointer-events-auto`;
                tile.innerText = word.text;

                // 조각 직접 클릭 핸들러
                tile.addEventListener('click', (e) => {
                    e.stopPropagation(); 
                    if (isLineCompletePending) {
                        scrollAndAdvanceLine();
                    } else if (word.globalIndex === nextWordIndex) {
                        triggerWordDescent();
                    } else {
                        // 잘못 누르면 살짝 흔들림 경고 효과
                        tile.classList.add('translate-x-1', 'border-red-500/40');
                        setTimeout(() => tile.classList.remove('translate-x-1', 'border-red-500/40'), 150);
                    }
                });

                sandbox.appendChild(tile);
                word.element = tile;

                const targetPercentX = xPositions[idx];
                const xVal = targetPercentX * sandboxWidth - (tile.clientWidth / 2);
                const relativeYOffset = Math.random() * (sandboxHeight - 75) + 35;
                const rotVal = (Math.random() - 0.5) * 24;

                word.scatterX = xVal;
                word.scatterY = relativeYOffset;
                word.scatterRot = rotVal;

                tile.style.left = `${xVal}px`;
                tile.style.top = `${relativeYOffset}px`;
                tile.style.transform = `rotate(${rotVal}deg)`;
            });
        }
    </script>

    <script>
        // 전역 클릭/스페이스바 대응 트리거
        function handleInteractionTrigger() {
            if (isLineCompletePending) {
                scrollAndAdvanceLine();
            } else {
                triggerWordDescent();
            }
        }

        // 단어를 하늘에서 수직 비행 형태로 0.3초만에 떨어뜨려 장착시키기
        function triggerWordDescent() {
            if (isLineCompletePending) {
                scrollAndAdvanceLine();
                return;
            }

            if (nextWordIndex >= globalWords.length) {
                return; 
            }

            const word = globalWords[nextWordIndex];
            const tile = word.element;
            const slot = word.slotElement;

            if (!tile || !slot) return;

            word.isLanded = true;
            nextWordIndex++;

            // 렌더링 영역 좌표 구하여 변위차 계산
            const tileRect = tile.getBoundingClientRect();
            const slotRect = slot.getBoundingClientRect();

            const deltaX = slotRect.left - tileRect.left;
            const deltaY = slotRect.top - tileRect.top;

            tile.style.zIndex = '100';
            // 비행 시 맑은 민트색으로 활성 발광 유도
            tile.className = `absolute px-4 py-2 bg-gradient-to-r from-cyan-400 to-teal-400 border border-cyan-300 text-slate-950 rounded-xl shadow-2xl shadow-cyan-400/40 font-medium text-sm md:text-base select-none whitespace-nowrap pointer-events-none transition-all duration-[300ms] cubic-bezier(0.16, 1, 0.3, 1)`;

            // 연속 애니메이션 프레임 예약 처리 (끊김 현상 제거 및 트랜지션 강제 갱신)
            requestAnimationFrame(() => {
                requestAnimationFrame(() => {
                    tile.style.transform = `translate(${deltaX}px, ${deltaY}px) rotate(0deg)`;
                });
            });

            updateProgressBar();

            // 정확히 0.3초 비행 후 깔끔한 물리적 안착화
            setTimeout(() => {
                slot.innerHTML = '';
                
                // 불완전한 잔여 픽셀 수치들을 초기화하여 레이아웃 어긋남을 완벽히 방지
                tile.style.position = 'relative';
                tile.style.left = '0';
                tile.style.top = '0';
                tile.style.transform = 'none';
                tile.style.zIndex = '40'; // 수렴 영역 내에서 확실한 최상단 유지
                tile.className = `inline-block px-4 py-2 bg-slate-900 border-2 border-cyan-400/60 text-white rounded-xl shadow-[0_0_15px_rgba(34,211,238,0.5)] text-sm md:text-base select-none whitespace-nowrap landed-pulse`;
                
                slot.appendChild(tile);
                slot.classList.remove('border-dashed', 'border-cyan-500/10', 'bg-cyan-950/5');
                slot.classList.add('border-solid', 'border-cyan-400/20', 'bg-slate-900/40');

                checkLineStatus(word.lineIndex);
            }, 300);
        }

        // 줄 조립 성사 여부 측정
        function checkLineStatus(lineIndex) {
            const line = linesData[lineIndex];
            const allWordsLanded = line.words.every(w => w.isLanded);

            if (allWordsLanded && lineIndex < linesData.length - 1) {
                // 줄 전체 조립 성공! 즉시 스크롤 하지 않고 다음 스페이스/클릭 대기
                isLineCompletePending = true;
            } else {
                checkAndScrollFocus();
            }
        }

        // 대기 중인 줄바꿈 스크롤 작동
        function scrollAndAdvanceLine() {
            isLineCompletePending = false;
            checkAndScrollFocus();
        }

        // 포커스 포지셔닝 갱신 및 페이드아웃 효과 적용
        function checkAndScrollFocus() {
            if (nextWordIndex === 0) return;
            
            let targetLineIndex = 0;
            if (nextWordIndex < globalWords.length) {
                targetLineIndex = globalWords[nextWordIndex].lineIndex;
            } else {
                targetLineIndex = linesData.length - 1; 
            }

            if (targetLineIndex !== currentLineIndex || nextWordIndex === 1) {
                currentLineIndex = targetLineIndex;
                adjustScrollContainer();
            }
        }

        // 텔레프롬프터 위치 동적 정렬
        function adjustScrollContainer() {
            const container = document.getElementById('scroll-container');
            const lines = document.querySelectorAll('.lyric-line');
            const activeLine = document.getElementById(`line-${currentLineIndex}`);

            if (!activeLine || lines.length === 0) return;

            const containerHeight = container.parentElement.clientHeight;
            const activeLineOffsetTop = activeLine.offsetTop;
            const activeLineHeight = activeLine.clientHeight;

            // 중앙보다 약간 더 아래쪽에 위치하도록 조정 (뷰포트 높이의 55% 지점 활용)
            const targetY = (containerHeight * 0.55) - activeLineOffsetTop - (activeLineHeight / 2);
            container.style.transform = `translateY(${targetY}px)`;

            lines.forEach((line, idx) => {
                line.classList.remove('active-line', 'previous-line', 'hidden-line');
                
                if (idx === currentLineIndex) {
                    line.classList.add('active-line');
                } else if (idx === currentLineIndex - 1) {
                    line.classList.add('previous-line');
                } else {
                    line.classList.add('hidden-line');
                }
            });
        }
    </script>

    <script>
        // 빈 배경 마우스 클릭 감지
        function handleCanvasClick(event) {
            if (event.target.closest('header') || event.target.closest('#setup-screen') || event.target.closest('#floor-container')) return;
            handleInteractionTrigger();
        }

        // 전체 경험 시작
        function startLyricCanvas() {
            const rawText = document.getElementById('lyrics-input').value;
            if (!rawText.trim()) {
                return;
            }

            parseLyrics(rawText);
            
            if (globalWords.length === 0) {
                return;
            }

            document.getElementById('setup-screen').classList.add('opacity-0', 'pointer-events-none');
            setTimeout(() => {
                document.getElementById('setup-screen').classList.add('hidden');
                document.getElementById('game-screen').classList.remove('hidden');
                
                nextWordIndex = 0;
                currentLineIndex = 0;
                isLineCompletePending = false;
                
                buildLyricDisplay();
                scatterWordsOnFloor();
                stopAutoplay();
                
                setTimeout(() => {
                    adjustScrollContainer();
                    updateProgressBar();
                }, 50);
            }, 500);
        }

        // 다시 세팅 화면으로 이동
        function exitToSetup(event) {
            if (event) event.stopPropagation();
            stopAutoplay();
            document.getElementById('game-screen').classList.add('hidden');
            document.getElementById('setup-screen').classList.remove('hidden');
            setTimeout(() => {
                document.getElementById('setup-screen').classList.remove('opacity-0', 'pointer-events-none');
            }, 50);
        }

        // 처음부터 재조립
        function restartExperience(event) {
            if (event) event.stopPropagation();
            stopAutoplay();
            
            nextWordIndex = 0;
            currentLineIndex = 0;
            isLineCompletePending = false;
            
            buildLyricDisplay();
            scatterWordsOnFloor();

            setTimeout(() => {
                adjustScrollContainer();
                updateProgressBar();
            }, 50);
        }

        // HUD 프로그레스 갱신
        function updateProgressBar() {
            const total = globalWords.length;
            const progress = nextWordIndex;
            const percentage = (progress / total) * 100;

            document.getElementById('progress-bar').style.width = `${percentage}%`;
            document.getElementById('progress-text').innerText = `${progress} / ${total}`;
            
            if (progress === total && total > 0) {
                setTimeout(() => {
                    triggerCompletionEffect();
                }, 800);
            }
        }

        // 모든 조각이 맞춰졌을 때 미세 축하 스파클링 분수 발사
        function triggerCompletionEffect() {
            stopAutoplay();
            for (let i = 0; i < 40; i++) {
                createCelebrationParticle();
            }
        }
    </script>

    <script>
        // 오토플레이 루프
        function toggleAutoplay(event) {
            if (event) event.stopPropagation();
            if (isAutoplayActive) {
                stopAutoplay();
            } else {
                startAutoplay();
            }
        }

        function startAutoplay() {
            if (nextWordIndex >= globalWords.length) {
                restartExperience();
            }
            
            isAutoplayActive = true;
            document.getElementById('autoplay-icon').className = 'fa-solid fa-pause text-[10px] text-cyan-400';
            document.getElementById('autoplay-btn').classList.add('bg-cyan-500/10', 'border-cyan-500/30', 'text-cyan-300');
            
            autoplayTimer = setInterval(() => {
                handleInteractionTrigger();
            }, 1000);
        }

        function stopAutoplay() {
            isAutoplayActive = false;
            if (autoplayTimer) {
                clearInterval(autoplayTimer);
                autoplayTimer = null;
            }
            document.getElementById('autoplay-icon').className = 'fa-solid fa-play text-[10px]';
            document.getElementById('autoplay-btn').classList.remove('bg-cyan-500/10', 'border-cyan-500/30', 'text-cyan-300');
        }
    </script>

    <script>
        // 은은한 하늘빛 우주 배경 파티클 캔버스 효과
        let canvas, ctx;
        let particles = [];
        
        function initBackgroundCanvas() {
            canvas = document.getElementById('particle-canvas');
            ctx = canvas.getContext('2d');
            
            resizeCanvas();
            window.addEventListener('resize', resizeCanvas);
            
            for (let i = 0; i < 60; i++) {
                particles.push(new BackgroundStar());
            }
            
            animateParticles();
        }
        
        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        
        class BackgroundStar {
            constructor() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height;
                this.size = Math.random() * 1.5 + 0.5;
                this.alpha = Math.random() * 0.7 + 0.3;
                this.speed = Math.random() * 0.015 + 0.005;
                this.upwardY = Math.random() * 0.12 + 0.04;
            }
            
            update() {
                this.y -= this.upwardY;
                if (this.y < 0) {
                    this.y = canvas.height;
                    this.x = Math.random() * canvas.width;
                }
                
                this.alpha += this.speed;
                if (this.alpha > 1 || this.alpha < 0.2) {
                    this.speed = -this.speed;
                }
            }
            
            draw() {
                ctx.save();
                ctx.globalAlpha = this.alpha;
                ctx.fillStyle = '#22d3ee'; 
                ctx.shadowBlur = 6;
                ctx.shadowColor = '#06b6d4';
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fill();
                ctx.restore();
            }
        }
        
        class SparkleParticle {
            constructor(x, y) {
                this.x = x;
                this.y = y;
                this.size = Math.random() * 3 + 2;
                this.vx = (Math.random() - 0.5) * 6;
                this.vy = (Math.random() - 0.5) * 6 - 2;
                this.color = `hsl(${Math.random() * 30 + 170}, 90%, 65%)`; 
                this.alpha = 1;
                this.decay = Math.random() * 0.02 + 0.015;
            }
            
            update() {
                this.x += this.vx;
                this.y += this.vy;
                this.vy += 0.08;
                this.alpha -= this.decay;
            }
            
            draw() {
                ctx.save();
                ctx.globalAlpha = this.alpha;
                ctx.fillStyle = this.color;
                ctx.shadowBlur = 8;
                ctx.shadowColor = this.color;
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fill();
                ctx.restore();
            }
        }
        
        function createCelebrationParticle() {
            const sourceX = canvas.width / 2 + (Math.random() - 0.5) * 350;
            const sourceY = canvas.height / 2 + 100 + (Math.random() - 0.5) * 100;
            particles.push(new SparkleParticle(sourceX, sourceY));
        }
        
        function animateParticles() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            for (let i = particles.length - 1; i >= 0; i--) {
                const p = particles[i];
                p.update();
                p.draw();
                
                if (p instanceof SparkleParticle && p.alpha <= 0) {
                    particles.splice(i, 1);
                }
            }
            
            requestAnimationFrame(animateParticles);
        }
    </script>
</body>
</html>
