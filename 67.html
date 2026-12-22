<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>微光小動物樹洞 - 暖心誇誇陪伴</title>
    <!-- 引入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 引入 Google Fonts: Noto Sans TC 與 Quicksand -->
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700&family=Quicksand:wght@600;700&display=swap" rel="stylesheet">
    <!-- 引入 FontAwesome 圖示庫 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        body {
            font-family: 'Quicksand', 'Noto Sans TC', sans-serif;
            background: linear-gradient(160deg, #FFFDF9 0%, #FFF4EA 48%, #F4F9F4 100%);
            color: #5C4D42;
            min-height: 100vh;
            overflow-x: hidden;
            user-select: none;
        }

        /* 漂浮微光背景 */
        .ambient-blob {
            position: fixed;
            border-radius: 50%;
            filter: blur(70px);
            z-index: -1;
            opacity: 0.55;
            pointer-events: none;
            animation: floatBg 12s ease-in-out infinite alternate;
        }
        @keyframes floatBg {
            0% { transform: translate(0, 0) scale(1); }
            100% { transform: translate(25px, -20px) scale(1.06); }
        }

        /* 小動物呼吸與基礎動畫 */
        @keyframes petBreathe {
            0%, 100% { transform: scaleY(1) scaleX(1) translateY(0); }
            50% { transform: scaleY(1.035) scaleX(0.975) translateY(-3px); }
        }
        .anim-breathe {
            transform-origin: center bottom;
            animation: petBreathe 3s ease-in-out infinite;
        }

        /* 跑步時的可愛顛簸 */
        @keyframes petRunBounce {
            0%, 100% { transform: scaleY(0.95) scaleX(1.05) rotate(-3deg); }
            50% { transform: scaleY(1.06) scaleX(0.95) rotate(3deg); }
        }
        .is-running .anim-breathe {
            animation: petRunBounce 0.28s ease-in-out infinite;
        }

        /* 向下鍵趴下軟萌壓扁 */
        .is-crouching .anim-breathe {
            transform: scaleY(0.68) scaleX(1.26) translateY(14px) !important;
            animation: none !important;
            transition: transform 0.18s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        /* 傾聽時歪頭點頭 */
        @keyframes petListen {
            0%, 100% { transform: rotate(0deg) translateY(0); }
            25% { transform: rotate(-6deg) translateY(-2px); }
            75% { transform: rotate(6deg) translateY(-2px); }
        }
        .anim-listen {
            transform-origin: center bottom;
            animation: petListen 1.2s ease-in-out infinite;
        }

        /* 開心大笑跳躍 */
        @keyframes petHappy {
            0%, 100% { transform: translateY(0) scale(1, 1); }
            30% { transform: translateY(-16px) scale(0.94, 1.07); }
            55% { transform: translateY(0) scale(1.08, 0.92); }
            75% { transform: translateY(-7px) scale(0.98, 1.03); }
        }
        .anim-happy {
            transform-origin: center bottom;
            animation: petHappy 0.85s ease-in-out infinite;
        }

        /* 點擊摸摸時舒服地左右搖晃撒嬌（不後空翻） */
        @keyframes happyCuddle {
            0%, 100% { transform: rotate(0deg) scale(1, 1); }
            25% { transform: rotate(-6deg) scale(1.05, 0.95); }
            55% { transform: rotate(6deg) scale(1.04, 0.96); }
            80% { transform: rotate(-3deg) scale(1.02, 0.98); }
        }
        .is-cuddling .anim-breathe {
            transform-origin: center bottom;
            animation: happyCuddle 0.6s ease-in-out;
        }

        /* 眨眼動畫 */
        @keyframes blink {
            0%, 92%, 100% { transform: scaleY(1); }
            96% { transform: scaleY(0.08); }
        }
        .pet-eye {
            transform-origin: center;
            animation: blink 4.2s infinite;
        }

        /* 耳朵微動 */
        @keyframes earTwitch {
            0%, 85%, 100% { transform: rotate(0deg); }
            90% { transform: rotate(-8deg); }
            95% { transform: rotate(4deg); }
        }
        .ear-left { transform-origin: 35% 40%; animation: earTwitch 5s infinite; }
        .ear-right { transform-origin: 65% 40%; animation: earTwitch 5s 0.4s infinite; }

        /* 尾巴搖擺 */
        @keyframes tailWag {
            0%, 100% { transform: rotate(-6deg); }
            50% { transform: rotate(10deg); }
        }
        .pet-tail { transform-origin: 25% 75%; animation: tailWag 2.2s ease-in-out infinite; }
        .is-running .pet-tail { animation-duration: 0.45s; }

        /* 頭頂小橘子微晃 (水豚專屬) */
        @keyframes orangeWobble {
            0%, 100% { transform: rotate(-3deg); }
            50% { transform: rotate(4deg); }
        }
        .capy-orange { transform-origin: 100px 44px; animation: orangeWobble 2.8s ease-in-out infinite; }

        /* 漂浮愛心與粉塵粒子 */
        @keyframes floatParticle {
            0% { opacity: 1; transform: translate(0, 0) scale(0.6); }
            100% { opacity: 0; transform: translate(var(--tx), var(--ty)) scale(1.25); }
        }
        .particle {
            position: absolute;
            pointer-events: none;
            animation: floatParticle 1.2s ease-out forwards;
            z-index: 30;
        }

        /* 對話泡泡小尾巴 */
        .speech-bubble {
            position: relative;
            background: rgba(255, 255, 255, 0.92);
            backdrop-filter: blur(12px);
            border: 2px solid #FFE8D6;
            box-shadow: 0 12px 32px -8px rgba(217, 130, 86, 0.14);
        }
        .speech-bubble::after {
            content: '';
            position: absolute;
            bottom: -12px;
            left: 50%;
            transform: translateX(-50%);
            border-width: 12px 12px 0;
            border-style: solid;
            border-color: rgba(255, 255, 255, 0.95) transparent transparent transparent;
        }

        /* 隱藏捲軸 */
        textarea::-webkit-scrollbar { width: 4px; }
        textarea::-webkit-scrollbar-thumb { background: #E5D4C8; border-radius: 99px; }
    </style>
</head>
<body class="flex flex-col justify-between min-h-screen relative">

    <!-- 柔和背景光暈 -->
    <div class="ambient-blob w-80 h-80 bg-[#FFE4CE] top-[-5%] left-[-5%]"></div>
    <div class="ambient-blob w-96 h-96 bg-[#E2F0E5] bottom-[5%] right-[-8%]" style="animation-delay: -5s;"></div>

    <!-- 極簡頂部列：切換小動物 & 暖心口袋 -->
    <header class="w-full max-w-2xl mx-auto px-4 pt-4 pb-2 flex items-center justify-between z-20">
        <!-- 角色選擇膠囊 -->
        <div class="flex items-center gap-1.5 bg-white/80 backdrop-blur-md p-1.5 rounded-full border border-[#F2E2D5] shadow-sm">
            <button onclick="switchPet('cat')" id="btn-pet-cat" class="pet-tab active px-3 py-1.5 rounded-full text-xs sm:text-sm font-bold transition-all bg-[#FFEDD8] text-[#B85D28] shadow-xs flex items-center gap-1.5">
                <span>🐱</span><span>橘貓</span>
            </button>
            <button onclick="switchPet('capybara')" id="btn-pet-capybara" class="pet-tab px-3 py-1.5 rounded-full text-xs sm:text-sm font-bold transition-all text-[#8C7A6B] hover:bg-[#FFF6EE] flex items-center gap-1.5">
                <span>🍊</span><span>水豚</span>
            </button>
            <button onclick="switchPet('bunny')" id="btn-pet-bunny" class="pet-tab px-3 py-1.5 rounded-full text-xs sm:text-sm font-bold transition-all text-[#8C7A6B] hover:bg-[#FFF6EE] flex items-center gap-1.5">
                <span>🐰</span><span>垂耳兔</span>
            </button>
        </div>

        <!-- 暖心口袋按鈕 -->
        <button onclick="toggleSavedDrawer()" class="relative w-10 h-10 rounded-full bg-white/85 backdrop-blur-md border border-[#F2E2D5] text-[#D97742] hover:bg-[#FFF3E6] flex items-center justify-center shadow-sm transition active:scale-95" title="暖心收藏">
            <i class="fa-solid fa-heart"></i>
            <span id="saved-badge" class="hidden absolute -top-1 -right-1 w-4 h-4 rounded-full bg-[#E06D53] text-white text-[10px] font-bold flex items-center justify-center">0</span>
        </button>
    </header>

    <!-- 中央主舞台：對話泡泡 + 唯一草地與會跑跳的小動物 -->
    <main class="flex-1 flex flex-col items-center justify-center px-4 py-2 w-full max-w-2xl mx-auto relative">

        <!-- 對話泡泡 -->
        <div id="bubble-wrapper" class="w-full max-w-md mb-4 transition-all duration-300 z-20">
            <div class="speech-bubble rounded-3xl px-5 py-4 text-center relative">
                <!-- 思考跳動點點 -->
                <div id="thinking-dots" class="hidden py-2 flex items-center justify-center gap-2">
                    <span class="w-2.5 h-2.5 rounded-full bg-[#E59866] animate-bounce"></span>
                    <span class="w-2.5 h-2.5 rounded-full bg-[#E59866] animate-bounce" style="animation-delay: 0.15s"></span>
                    <span class="w-2.5 h-2.5 rounded-full bg-[#E59866] animate-bounce" style="animation-delay: 0.3s"></span>
                </div>

                <!-- 泡泡文字內容 -->
                <p id="bubble-text" class="text-[15px] sm:text-base leading-relaxed font-medium text-[#544337] select-text">
                    喵～我在這裡陪你喔！有什麼煩惱或照片，都可以悄悄告訴我 🐾
                </p>

                <!-- 泡泡操作按鈕列 -->
                <div id="bubble-actions" class="hidden mt-3 pt-2.5 border-t border-[#F7EAE0] flex items-center justify-center gap-4 text-xs font-bold text-[#9C8473]">
                    <button onclick="copyBubbleText()" class="hover:text-[#D97742] transition flex items-center gap-1 py-1 px-2 rounded-lg hover:bg-[#FFF6EE]">
                        <i class="fa-regular fa-copy"></i> 複製
                    </button>
                    <button onclick="saveCurrentResponse()" class="hover:text-[#E06D53] transition flex items-center gap-1 py-1 px-2 rounded-lg hover:bg-[#FFF6EE]">
                        <i class="fa-regular fa-heart"></i> 收藏這句話
                    </button>
                </div>
            </div>
        </div>

        <!-- 唯一草地與跑跑跳跳舞台 -->
        <div id="pet-stage" onclick="onStageClick(event)" class="relative w-full h-56 sm:h-64 flex items-end justify-center overflow-hidden rounded-3xl cursor-pointer select-none">
            <!-- 柔和單一草地地面 -->
            <div class="absolute bottom-2 inset-x-4 h-12 rounded-[100%] bg-gradient-to-b from-[#E5F2E4] to-[#D2E7D1] border border-[#C6DEC5]/60 shadow-inner pointer-events-none"></div>
            <div class="absolute bottom-5 left-12 text-[#9DC29B] text-xs opacity-70 pointer-events-none">🌱</div>
            <div class="absolute bottom-7 right-16 text-[#9DC29B] text-xs opacity-70 pointer-events-none">🌼</div>
            <div class="absolute bottom-4 right-32 text-[#9DC29B] text-[10px] opacity-60 pointer-events-none">🍀</div>

            <!-- 腳底動態陰影 -->
            <div id="pet-shadow" class="absolute bottom-5 w-28 h-4 rounded-[100%] bg-[#7A9A78]/35 blur-[2px] pointer-events-none transition-transform duration-75"></div>

            <!-- 角色位置移動器 -->
            <div id="pet-mover" class="absolute bottom-5 left-1/2 -translate-x-1/2 will-change-transform z-10">
                <!-- 左右翻轉器 -->
                <div id="pet-flipper" class="transition-transform duration-200">
                    <!-- 點擊與滑鼠摸摸互動區 -->
                    <div id="pet-svg-container"
                         onclick="pokePet(event)"
                         onmousemove="handlePetStroke(event)"
                         onmouseleave="resetPetStroke()"
                         class="w-40 h-40 sm:w-44 sm:h-44 cursor-pointer active:scale-95 transition-transform"
                         title="點點我或摸摸我，也可以用鍵盤方向鍵喔！">
                    </div>
                </div>
            </div>

            <!-- 粒子特效層 -->
            <div id="particle-layer" class="absolute inset-0 pointer-events-none overflow-hidden z-30"></div>
        </div>
    </main>

    <!-- 底部極簡膠囊輸入列 -->
    <footer class="w-full max-w-xl mx-auto px-4 pb-5 pt-1 z-20">
        <!-- 已選圖片預覽氣泡 -->
        <div id="image-preview-pill" class="hidden mb-2.5 flex items-center gap-2 bg-white/90 backdrop-blur-md border border-[#F2E2D5] rounded-2xl p-2 w-fit shadow-sm mx-auto">
            <img id="preview-thumb" src="" alt="預覽" class="w-11 h-11 rounded-xl object-cover">
            <span class="text-xs font-bold text-[#7D6858] pr-1">已附上照片</span>
            <button onclick="clearImage()" class="w-6 h-6 rounded-full bg-[#F5EAE0] hover:bg-[#E8D5C5] text-[#7D6858] flex items-center justify-center text-xs">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <!-- 主輸入框膠囊 -->
        <div class="bg-white/95 backdrop-blur-md border-2 border-[#F2DFD0] focus-within:border-[#E59866] rounded-[28px] p-2 shadow-lg shadow-[#D98256]/10 flex items-end gap-2 transition-all">
            <!-- 隱藏檔案輸入 -->
            <input type="file" id="image-input" accept="image/*" class="hidden" onchange="handleImageUpload(event)">

            <!-- 上傳圖片按鈕 -->
            <button onclick="document.getElementById('image-input').click()" class="w-10 h-10 shrink-0 rounded-full bg-[#FFF5EC] hover:bg-[#FFE6D1] text-[#D97742] flex items-center justify-center transition active:scale-90" title="附上照片">
                <i class="fa-regular fa-image text-lg"></i>
            </button>

            <!-- 文字輸入區 -->
            <textarea id="worry-input" rows="1" placeholder="在這裡偷偷說出煩惱，或傳張照片..."
                oninput="autoResizeInput(this); onUserTyping()"
                onkeydown="handleInputKeydown(event)"
                class="flex-1 bg-transparent border-none outline-none resize-none py-2 px-1 text-sm sm:text-base text-[#544337] placeholder-[#B5A192] max-h-28 leading-snug"></textarea>

            <!-- 送出按鈕 -->
            <button id="send-btn" onclick="sendToPet()" class="w-10 h-10 shrink-0 rounded-full bg-gradient-to-tr from-[#E58A54] to-[#F2A672] hover:opacity-95 text-white flex items-center justify-center shadow-md shadow-[#E58A54]/30 transition active:scale-90" title="送出">
                <i class="fa-solid fa-paper-plane text-sm"></i>
            </button>
        </div>
    </footer>

    <!-- 暖心收藏側邊/彈出抽屜 -->
    <div id="saved-drawer" class="fixed inset-0 bg-[#3D3128]/30 backdrop-blur-xs z-50 hidden flex items-center justify-center p-4" onclick="if(event.target===this) toggleSavedDrawer()">
        <div class="bg-[#FFFDFB] border border-[#F2E2D5] rounded-3xl w-full max-w-md max-h-[80vh] flex flex-col shadow-2xl overflow-hidden">
            <div class="px-5 py-4 border-b border-[#F5E8DE] flex items-center justify-between bg-[#FFF8F2]">
                <div class="flex items-center gap-2 font-bold text-[#6E5645]">
                    <i class="fa-solid fa-heart text-[#E06D53]"></i>
                    <span>暖心收藏口袋</span>
                </div>
                <button onclick="toggleSavedDrawer()" class="w-8 h-8 rounded-full hover:bg-[#F2E2D5] text-[#8C7A6B] flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="saved-list" class="p-4 overflow-y-auto space-y-3 flex-1">
                <!-- 收藏內容動態生成 -->
            </div>
        </div>
    </div>

    <!-- 輕量提示吐司 -->
    <div id="toast" class="fixed top-16 left-1/2 -translate-x-1/2 bg-[#544337]/90 text-white text-xs font-bold px-4 py-2 rounded-full shadow-lg opacity-0 pointer-events-none transition-opacity duration-300 z-50">
        已複製到剪貼簿
    </div>

    <script>
        // ==========================================
        // 1. 狀態與角色資料設定
        // ==========================================
        const apiKey = ""; // Canvas 執行環境會自動注入金鑰
        let currentPet = 'cat';
        let uploadedImageBase64 = null;
        let uploadedImageMime = 'image/jpeg';
        let isThinking = false;
        let lastResponseText = "";
        let savedItems = JSON.parse(localStorage.getItem('glimmer_pet_saved') || '[]');

        const PET_PROFILES = {
            cat: {
                name: '小橘貓',
                greeting: '喵～我在這裡陪你喔！有什麼煩惱或照片，都可以悄悄告訴我 🐾',
                pokeLines: [
                    '呼嚕嚕～摸摸頭充個電，你已經做得很棒了喵！',
                    '喵嗚！再忙也要記得深呼吸一口氣喔 ✨',
                    '蹭蹭你～今天的你也是獨一無二的寶藏！',
                    '呼嚕呼嚕…把不開心都交給我踩踩踩走吧 🐾'
                ],
                persona: '你是一隻圓滾滾、極度溫柔療癒的「小橘貓」，語尾偶爾會自然帶一點「喵～」或「呼嚕」。'
            },
            capybara: {
                name: '水豚君',
                greeting: '噗嚕～頂著小橘子慢慢來也沒關係，我在這陪你發呆跟聽你說 🍊',
                pokeLines: [
                    '噗嚕～天塌下來有我頂著小橘子陪你，別焦慮喔 🍊',
                    '慢慢來比較快，累了就跟我一起趴著休息吧～',
                    '你現在的樣子就已經很值得被好好喜歡了 🌿',
                    '噗嚕嚕…把煩惱泡進溫水裡通通融化掉吧 ✨'
                ],
                persona: '你是一隻情緒極度穩定、呆萌又佛系的「水豚君」，頭頂著一顆小橘子，語氣從容溫暖，偶爾帶點「噗嚕～」。'
            },
            bunny: {
                name: '垂耳兔',
                greeting: '噗尼！我的長耳朵準備好傾聽你的一切了，什麼都可以跟我說喔 🐰',
                pokeLines: [
                    '噗尼～耳朵借你摸摸，你的努力我全部都看在眼裡！',
                    '抱抱你！就算偶爾想哭也沒關係，我一直都在 🥕',
                    '你比自己想像中還要勇敢、還要閃閃發亮喔 ✨',
                    '蹦蹦跳！今天也要給你一百個大大的誇獎 🐰'
                ],
                persona: '你是一隻軟綿綿、充滿同理心與熱情鼓勵的「垂耳兔」，語氣軟萌真誠，偶爾帶點「噗尼～」。'
            }
        };

        // ==========================================
        // 2. 純 SVG 可愛角色繪製
        // ==========================================
        function getPetSVG(type) {
            if (type === 'cat') {
                return `
                <svg viewBox="0 0 200 200" class="w-full h-full overflow-visible">
                    <g class="anim-breathe">
                        <!-- 尾巴 -->
                        <path class="pet-tail" d="M 142 145 Q 178 135 172 105 Q 168 92 158 100 Q 162 122 138 132 Z" fill="#F4A261" stroke="#6E4730" stroke-width="4" stroke-linecap="round"/>
                        <!-- 耳朵 -->
                        <g class="ear-left">
                            <path d="M 52 72 L 42 32 L 82 54 Z" fill="#F4A261" stroke="#6E4730" stroke-width="4.5" stroke-linejoin="round"/>
                            <path d="M 54 64 L 48 42 L 73 55 Z" fill="#FBC4AB"/>
                        </g>
                        <g class="ear-right">
                            <path d="M 148 72 L 158 32 L 118 54 Z" fill="#F4A261" stroke="#6E4730" stroke-width="4.5" stroke-linejoin="round"/>
                            <path d="M 146 64 L 152 42 L 127 55 Z" fill="#FBC4AB"/>
                        </g>
                        <!-- 圓滾滾身體與頭 -->
                        <path d="M 42 125 C 38 75, 65 48, 100 48 C 135 48, 162 75, 158 125 C 162 162, 138 175, 100 175 C 62 175, 38 162, 42 125 Z" fill="#F7B267" stroke="#6E4730" stroke-width="4.5"/>
                        <!-- 白色肚肚 -->
                        <ellipse cx="100" cy="142" rx="34" ry="26" fill="#FFF8F0"/>
                        <!-- 額頭虎斑 -->
                        <path d="M 92 50 L 92 64 M 100 49 L 100 67 M 108 50 L 108 64" stroke="#D97736" stroke-width="4" stroke-linecap="round"/>
                        <!-- 臉頰紅暈 -->
                        <ellipse cx="64" cy="104" rx="10" ry="6" fill="#FF9B85" opacity="0.75"/>
                        <ellipse cx="136" cy="104" rx="10" ry="6" fill="#FF9B85" opacity="0.75"/>
                        <!-- 眼睛（預設睜眼 / 開心笑眼切換） -->
                        <g class="eyes-normal">
                            <circle class="pet-eye" cx="75" cy="92" r="6.5" fill="#4A3222"/>
                            <circle cx="73" cy="90" r="2.2" fill="#FFFFFF"/>
                            <circle class="pet-eye" cx="125" cy="92" r="6.5" fill="#4A3222"/>
                            <circle cx="123" cy="90" r="2.2" fill="#FFFFFF"/>
                        </g>
                        <g class="eyes-happy hidden">
                            <path d="M 67 94 Q 75 84 83 94" fill="none" stroke="#4A3222" stroke-width="4" stroke-linecap="round"/>
                            <path d="M 117 94 Q 125 84 133 94" fill="none" stroke="#4A3222" stroke-width="4" stroke-linecap="round"/>
                        </g>
                        <!-- 鼻子與貓咪嘴巴 -->
                        <polygon points="96,99 104,99 100,104" fill="#FF8585"/>
                        <path d="M 91 106 Q 95.5 112 100 105 Q 104.5 112 109 106" fill="none" stroke="#6E4730" stroke-width="3.5" stroke-linecap="round"/>
                        <!-- 鬍鬚 -->
                        <path d="M 48 96 L 32 93 M 48 104 L 31 106 M 152 96 L 168 93 M 152 104 L 169 106" stroke="#6E4730" stroke-width="3" stroke-linecap="round"/>
                        <!-- 小短手 -->
                        <path class="paw-l" d="M 66 132 Q 56 144 68 150 Q 78 150 78 136" fill="#FFF8F0" stroke="#6E4730" stroke-width="4" stroke-linecap="round"/>
                        <path class="paw-r" d="M 134 132 Q 144 144 132 150 Q 122 150 122 136" fill="#FFF8F0" stroke="#6E4730" stroke-width="4" stroke-linecap="round"/>
                    </g>
                </svg>`;
            }

            if (type === 'capybara') {
                return `
                <svg viewBox="0 0 200 200" class="w-full h-full overflow-visible">
                    <g class="anim-breathe">
                        <!-- 小耳朵 -->
                        <g class="ear-left">
                            <ellipse cx="58" cy="64" rx="11" ry="13" transform="rotate(-25 58 64)" fill="#8D6346" stroke="#593A27" stroke-width="4.5"/>
                        </g>
                        <g class="ear-right">
                            <ellipse cx="142" cy="64" rx="11" ry="13" transform="rotate(25 142 64)" fill="#8D6346" stroke="#593A27" stroke-width="4.5"/>
                        </g>
                        <!-- 敦厚圓潤身體 -->
                        <path d="M 40 125 C 36 74, 62 52, 100 52 C 138 52, 164 74, 160 125 C 164 164, 140 176, 100 176 C 60 176, 36 164, 40 125 Z" fill="#B0825B" stroke="#593A27" stroke-width="4.5"/>
                        <!-- 大鼻吻部 -->
                        <ellipse cx="100" cy="104" rx="28" ry="21" fill="#8D6346" stroke="#593A27" stroke-width="3.5"/>
                        <!-- 頭頂招牌小橘子 -->
                        <g class="capy-orange">
                            <circle cx="100" cy="39" r="14" fill="#FF9F1C" stroke="#593A27" stroke-width="3.5"/>
                            <path d="M 100 25 Q 110 17 116 24 Q 108 30 100 25 Z" fill="#6A994E" stroke="#593A27" stroke-width="2.5"/>
                        </g>
                        <!-- 臉頰紅暈 -->
                        <ellipse cx="58" cy="102" rx="10" ry="6" fill="#FF9B85" opacity="0.7"/>
                        <ellipse cx="142" cy="102" rx="10" ry="6" fill="#FF9B85" opacity="0.7"/>
                        <!-- 佛系瞇瞇眼 / 開心笑眼 -->
                        <g class="eyes-normal">
                            <path class="pet-eye" d="M 65 86 L 81 86" stroke="#3D2719" stroke-width="4.5" stroke-linecap="round"/>
                            <path class="pet-eye" d="M 119 86 L 135 86" stroke="#3D2719" stroke-width="4.5" stroke-linecap="round"/>
                        </g>
                        <g class="eyes-happy hidden">
                            <path d="M 65 89 Q 73 80 81 89" fill="none" stroke="#3D2719" stroke-width="4.5" stroke-linecap="round"/>
                            <path d="M 119 89 Q 127 80 135 89" fill="none" stroke="#3D2719" stroke-width="4.5" stroke-linecap="round"/>
                        </g>
                        <!-- 鼻孔與人中嘴巴 -->
                        <circle cx="91" cy="98" r="2.8" fill="#3D2719"/>
                        <circle cx="109" cy="98" r="2.8" fill="#3D2719"/>
                        <path d="M 100 102 L 100 112 M 91 114 Q 100 110 109 114" fill="none" stroke="#3D2719" stroke-width="3.5" stroke-linecap="round"/>
                        <!-- 小短手 -->
                        <path class="paw-l" d="M 66 138 Q 58 150 70 154 Q 80 154 78 140" fill="#8D6346" stroke="#593A27" stroke-width="4" stroke-linecap="round"/>
                        <path class="paw-r" d="M 134 138 Q 142 150 130 154 Q 120 154 122 140" fill="#8D6346" stroke="#593A27" stroke-width="4" stroke-linecap="round"/>
                    </g>
                </svg>`;
            }

            // 垂耳兔 (bunny)
            return `
            <svg viewBox="0 0 200 200" class="w-full h-full overflow-visible">
                <g class="anim-breathe">
                    <!-- 軟綿綿長垂耳 -->
                    <g class="ear-left">
                        <path d="M 60 66 C 32 72, 24 116, 38 134 C 48 144, 62 126, 64 94 Z" fill="#FFFDFB" stroke="#7A5C58" stroke-width="4.5" stroke-linejoin="round"/>
                        <path d="M 54 78 C 38 84, 34 112, 42 124 C 48 128, 55 114, 56 94 Z" fill="#FFD6DF"/>
                    </g>
                    <g class="ear-right">
                        <path d="M 140 66 C 168 72, 176 116, 162 134 C 152 144, 138 126, 136 94 Z" fill="#FFFDFB" stroke="#7A5C58" stroke-width="4.5" stroke-linejoin="round"/>
                        <path d="M 146 78 C 162 84, 166 112, 158 124 C 152 128, 145 114, 144 94 Z" fill="#FFD6DF"/>
                    </g>
                    <!-- 圓滾滾白兔身體 -->
                    <path d="M 46 125 C 42 75, 66 50, 100 50 C 134 50, 158 75, 154 125 C 158 162, 136 175, 100 175 C 64 175, 42 162, 46 125 Z" fill="#FFFDFB" stroke="#7A5C58" stroke-width="4.5"/>
                    <!-- 粉嫩肚肚 -->
                    <ellipse cx="100" cy="144" rx="30" ry="23" fill="#FFF0F3"/>
                    <!-- 臉頰紅暈 -->
                    <ellipse cx="64" cy="104" rx="10" ry="6" fill="#FFB3C1" opacity="0.85"/>
                    <ellipse cx="136" cy="104" rx="10" ry="6" fill="#FFB3C1" opacity="0.85"/>
                    <!-- 眼睛 -->
                    <g class="eyes-normal">
                        <circle class="pet-eye" cx="76" cy="92" r="6.5" fill="#593E3B"/>
                        <circle cx="74" cy="90" r="2.2" fill="#FFFFFF"/>
                        <circle class="pet-eye" cx="124" cy="92" r="6.5" fill="#593E3B"/>
                        <circle cx="122" cy="90" r="2.2" fill="#FFFFFF"/>
                    </g>
                    <g class="eyes-happy hidden">
                        <path d="M 68 94 Q 76 84 84 94" fill="none" stroke="#593E3B" stroke-width="4" stroke-linecap="round"/>
                        <path d="M 116 94 Q 124 84 132 94" fill="none" stroke="#593E3B" stroke-width="4" stroke-linecap="round"/>
                    </g>
                    <!-- 小粉鼻與三瓣嘴 -->
                    <ellipse cx="100" cy="100" rx="4.5" ry="3.2" fill="#FF8FA3"/>
                    <path d="M 92 106 Q 96 111 100 105 Q 104 111 108 106" fill="none" stroke="#7A5C58" stroke-width="3.5" stroke-linecap="round"/>
                    <!-- 小短手 -->
                    <path class="paw-l" d="M 68 134 Q 58 146 70 151 Q 80 151 80 137" fill="#FFFDFB" stroke="#7A5C58" stroke-width="4" stroke-linecap="round"/>
                    <path class="paw-r" d="M 132 134 Q 142 146 130 151 Q 120 151 120 137" fill="#FFFDFB" stroke="#7A5C58" stroke-width="4" stroke-linecap="round"/>
                </g>
            </svg>`;
        }

        // ==========================================
        // 3. 物理跑跳引擎與鍵盤/觸控互動
        // ==========================================
        const petState = {
            x: 0,           // 相對舞台中心水平位移 (px)
            y: 0,           // 離地高度 (px)
            vx: 0,          // 水平速度
            vy: 0,          // 垂直速度
            facing: 1,      // 1 = 朝右, -1 = 朝左
            isMoving: false,
            isCrouching: false,
            stateTimer: 2.0,
            targetX: null
        };

        const keysPressed = {
            ArrowLeft: false,
            ArrowRight: false,
            ArrowUp: false,
            ArrowDown: false
        };

        let lastFrameTime = performance.now();
        let lastDustTime = 0;
        let lastStrokeTime = 0;
        let strokeResetTimer = null;

        function updatePetPhysics(now) {
            const dt = Math.min((now - lastFrameTime) / 1000, 0.05);
            lastFrameTime = now;

            const stage = document.getElementById('pet-stage');
            const mover = document.getElementById('pet-mover');
            const flipper = document.getElementById('pet-flipper');
            const shadow = document.getElementById('pet-shadow');
            if (!stage || !mover) {
                requestAnimationFrame(updatePetPhysics);
                return;
            }

            const maxBound = Math.max(80, (stage.clientWidth / 2) - 85);
            const manualHorizontal = keysPressed.ArrowLeft || keysPressed.ArrowRight;

            // 1. 處理向下鍵（趴下）
            if (keysPressed.ArrowDown && petState.y === 0) {
                petState.isCrouching = true;
                petState.vx = 0;
                petState.targetX = null;
            } else if (!keysPressed.ArrowDown) {
                petState.isCrouching = false;
            }

            // 2. 處理左右方向鍵控制
            if (manualHorizontal && !petState.isCrouching) {
                petState.targetX = null;
                petState.stateTimer = 2.5;
                const moveDir = (keysPressed.ArrowRight ? 1 : 0) - (keysPressed.ArrowLeft ? 1 : 0);
                petState.vx = moveDir * 210;
                if (moveDir !== 0) petState.facing = moveDir;
            } else if (petState.targetX !== null && !petState.isCrouching) {
                // 點擊草地目標位置移動
                const diff = petState.targetX - petState.x;
                if (Math.abs(diff) > 6) {
                    const dir = Math.sign(diff);
                    petState.vx = dir * 185;
                    petState.facing = dir;
                } else {
                    petState.x = petState.targetX;
                    petState.vx = 0;
                    petState.targetX = null;
                    if (petState.y === 0) petState.vy = 200; // 到達目的地開心小跳
                }
            } else if (!isThinking && !petState.isCrouching) {
                // 自主閒逛行為 AI
                petState.stateTimer -= dt;
                if (petState.stateTimer <= 0) {
                    const roll = Math.random();
                    if (roll < 0.45) {
                        // 隨機小跑步
                        const dir = Math.random() < 0.5 ? -1 : 1;
                        petState.vx = dir * (95 + Math.random() * 55);
                        petState.facing = dir;
                        petState.stateTimer = 1.1 + Math.random() * 1.4;
                    } else if (roll < 0.65 && petState.y === 0) {
                        // 開心原地跳一下
                        petState.vx = 0;
                        petState.vy = 210 + Math.random() * 70;
                        petState.stateTimer = 1.4 + Math.random() * 1.2;
                    } else {
                        // 原地發呆呼吸
                        petState.vx = 0;
                        petState.stateTimer = 1.8 + Math.random() * 2.0;
                    }
                }
            } else if (isThinking) {
                // 傾聽思考時回到中央面向使用者
                const diff = 0 - petState.x;
                if (Math.abs(diff) > 5) {
                    petState.vx = Math.sign(diff) * 160;
                    petState.facing = Math.sign(diff);
                } else {
                    petState.x = 0;
                    petState.vx = 0;
                }
            }

            // 3. 水平位置更新與邊界反彈
            petState.x += petState.vx * dt;
            if (petState.x > maxBound) {
                petState.x = maxBound;
                petState.vx = -Math.abs(petState.vx);
                petState.facing = -1;
            } else if (petState.x < -maxBound) {
                petState.x = -maxBound;
                petState.vx = Math.abs(petState.vx);
                petState.facing = 1;
            }

            // 4. 垂直跳躍與重力
            if (petState.y > 0 || petState.vy > 0) {
                petState.y += petState.vy * dt;
                petState.vy -= 920 * dt; // 重力加速度
                if (petState.y <= 0) {
                    petState.y = 0;
                    petState.vy = 0;
                    spawnDust(petState.x);
                }
            }

            // 5. 套用 CSS 狀態與變形
            petState.isMoving = Math.abs(petState.vx) > 5;
            stage.classList.toggle('is-running', petState.isMoving && petState.y === 0);
            stage.classList.toggle('is-crouching', petState.isCrouching);

            mover.style.transform = `translate(calc(-50% + ${petState.x}px), ${-petState.y}px)`;
            flipper.style.transform = `scaleX(${petState.facing})`;

            // 腳底陰影隨高度縮放與水平跟隨
            const shadowScale = Math.max(0.55, 1 - petState.y / 220) * (petState.isCrouching ? 1.2 : 1);
            shadow.style.transform = `translateX(${petState.x}px) scale(${shadowScale})`;

            // 跑步揚起小草地粉塵
            if (petState.isMoving && petState.y === 0 && now - lastDustTime > 260) {
                lastDustTime = now;
                spawnDust(petState.x - petState.facing * 22);
            }

            requestAnimationFrame(updatePetPhysics);
        }

        // 鍵盤事件監聽（方向鍵 + WASD + 空白鍵）
        window.addEventListener('keydown', (e) => {
            const activeTag = document.activeElement?.tagName;
            if (activeTag === 'TEXTAREA' || activeTag === 'INPUT') return;

            if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') {
                keysPressed.ArrowLeft = true;
            } else if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') {
                keysPressed.ArrowRight = true;
            } else if (e.key === 'ArrowUp' || e.key === 'w' || e.key === 'W' || e.key === ' ') {
                e.preventDefault();
                if (petState.y === 0) {
                    petState.isCrouching = false;
                    petState.vy = 320;
                    spawnDust(petState.x);
                }
            } else if (e.key === 'ArrowDown' || e.key === 's' || e.key === 'S') {
                e.preventDefault();
                keysPressed.ArrowDown = true;
                setPetExpression('happy');
            }
        });

        window.addEventListener('keyup', (e) => {
            if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') {
                keysPressed.ArrowLeft = false;
                petState.vx = 0;
            } else if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') {
                keysPressed.ArrowRight = false;
                petState.vx = 0;
            } else if (e.key === 'ArrowDown' || e.key === 's' || e.key === 'S') {
                keysPressed.ArrowDown = false;
                setPetExpression('normal');
            }
        });

        // 點擊草地讓角色跑過去
        function onStageClick(event) {
            if (isThinking) return;
            const stage = document.getElementById('pet-stage');
            const rect = stage.getBoundingClientRect();
            const clickX = event.clientX - rect.left - (rect.width / 2);
            const maxBound = Math.max(80, (rect.width / 2) - 85);
            petState.targetX = Math.max(-maxBound, Math.min(maxBound, clickX));
            petState.isCrouching = false;
        }

        // 點擊角色摸摸撒嬌（不後空翻，輕輕搖晃）
        function pokePet(event) {
            if (event) event.stopPropagation();
            if (isThinking) return;

            petState.vy = 200;
            petState.isMoving = false;
            petState.isCrouching = false;
            petState.targetX = null;
            petState.stateTimer = 1.6;

            // 觸發輕柔搖晃動畫
            const stage = document.getElementById('pet-stage');
            stage.classList.remove('is-cuddling');
            void stage.offsetWidth;
            stage.classList.add('is-cuddling');
            setTimeout(() => stage.classList.remove('is-cuddling'), 650);

            setPetExpression('happy');
            setTimeout(() => { if (!isThinking) setPetExpression('normal'); }, 1400);

            spawnParticles(['💖', '✨', '🌸', '🎵'], 6);
            const lines = PET_PROFILES[currentPet].pokeLines;
            const randomLine = lines[Math.floor(Math.random() * lines.length)];
            updateBubbleText(randomLine, false);
        }

        // 滑鼠在角色身上滑動撫摸
        function handlePetStroke(event) {
            if (isThinking) return;
            const now = performance.now();
            setPetExpression('happy');

            clearTimeout(strokeResetTimer);
            strokeResetTimer = setTimeout(() => {
                if (!isThinking && !keysPressed.ArrowDown) setPetExpression('normal');
            }, 600);

            if (now - lastStrokeTime > 240) {
                lastStrokeTime = now;
                spawnParticles(['💕', '✨'], 2);
            }
        }

        function resetPetStroke() {
            if (!isThinking && !keysPressed.ArrowDown) {
                setPetExpression('normal');
            }
        }

        // 切換眼睛表情
        function setPetExpression(mode) {
            const container = document.getElementById('pet-svg-container');
            if (!container) return;
            const normalEyes = container.querySelector('.eyes-normal');
            const happyEyes = container.querySelector('.eyes-happy');
            if (!normalEyes || !happyEyes) return;

            if (mode === 'happy') {
                normalEyes.classList.add('hidden');
                happyEyes.classList.remove('hidden');
            } else {
                normalEyes.classList.remove('hidden');
                happyEyes.classList.add('hidden');
            }
        }

        // ==========================================
        // 4. 粒子特效（愛心與草地粉塵）
        // ==========================================
        function spawnParticles(emojis, count = 5) {
            const layer = document.getElementById('particle-layer');
            const stage = document.getElementById('pet-stage');
            if (!layer || !stage) return;

            const centerX = (stage.clientWidth / 2) + petState.x;
            const centerY = stage.clientHeight - 95 - petState.y;

            for (let i = 0; i < count; i++) {
                const el = document.createElement('div');
                el.className = 'particle text-lg sm:text-xl';
                el.textContent = emojis[Math.floor(Math.random() * emojis.length)];
                el.style.left = `${centerX + (Math.random() * 60 - 30)}px`;
                el.style.top = `${centerY + (Math.random() * 30 - 15)}px`;
                el.style.setProperty('--tx', `${Math.random() * 90 - 45}px`);
                el.style.setProperty('--ty', `${-45 - Math.random() * 55}px`);
                layer.appendChild(el);
                setTimeout(() => el.remove(), 1250);
            }
        }

        function spawnDust(offsetX) {
            const layer = document.getElementById('particle-layer');
            const stage = document.getElementById('pet-stage');
            if (!layer || !stage) return;

            const el = document.createElement('div');
            el.className = 'particle w-2.5 h-2.5 rounded-full bg-[#B9D4B8]/80';
            el.style.left = `${(stage.clientWidth / 2) + offsetX}px`;
            el.style.top = `${stage.clientHeight - 26}px`;
            el.style.setProperty('--tx', `${(Math.random() - 0.5) * 26}px`);
            el.style.setProperty('--ty', `${-10 - Math.random() * 14}px`);
            layer.appendChild(el);
            setTimeout(() => el.remove(), 900);
        }

        // ==========================================
        // 5. 角色切換與狀態管理
        // ==========================================
        function switchPet(petKey) {
            currentPet = petKey;
            document.querySelectorAll('.pet-tab').forEach(btn => {
                btn.classList.remove('bg-[#FFEDD8]', 'text-[#B85D28]', 'shadow-xs');
                btn.classList.add('text-[#8C7A6B]');
            });
            const activeBtn = document.getElementById(`btn-pet-${petKey}`);
            if (activeBtn) {
                activeBtn.classList.add('bg-[#FFEDD8]', 'text-[#B85D28]', 'shadow-xs');
                activeBtn.classList.remove('text-[#8C7A6B]');
            }

            document.getElementById('pet-svg-container').innerHTML = getPetSVG(petKey);
            petState.vy = 220;
            spawnParticles(['✨', '💛'], 4);
            updateBubbleText(PET_PROFILES[petKey].greeting, false);
        }

        function updateBubbleText(text, showActions = true) {
            const bubbleText = document.getElementById('bubble-text');
            const dots = document.getElementById('thinking-dots');
            const actions = document.getElementById('bubble-actions');

            dots.classList.add('hidden');
            bubbleText.classList.remove('hidden');
            bubbleText.textContent = text;
            lastResponseText = text;

            if (showActions) {
                actions.classList.remove('hidden');
            } else {
                actions.classList.add('hidden');
            }
        }

        // ==========================================
        // 6. 圖片上傳、輸入框與 Gemini AI 誇誇對話
        // ==========================================
        function autoResizeInput(el) {
            el.style.height = 'auto';
            el.style.height = Math.min(el.scrollHeight, 112) + 'px';
        }

        function onUserTyping() {
            if (!isThinking) {
                petState.targetX = 0; // 打字時小跑到中間專注傾聽
            }
        }

        function handleInputKeydown(e) {
            if (e.key === 'Enter' && !e.shiftKey) {
                e.preventDefault();
                sendToPet();
            }
        }

        function handleImageUpload(event) {
            const file = event.target.files?.[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = (e) => {
                const dataUrl = e.target.result;
                uploadedImageMime = file.type || 'image/jpeg';
                uploadedImageBase64 = dataUrl.split(',')[1];
                document.getElementById('preview-thumb').src = dataUrl;
                document.getElementById('image-preview-pill').classList.remove('hidden');
                petState.vy = 180;
                updateBubbleText('哇，你傳了照片給我！按右邊送出按鈕，讓我好好看看吧 ✨', false);
            };
            reader.readAsDataURL(file);
        }

        function clearImage() {
            uploadedImageBase64 = null;
            document.getElementById('image-input').value = '';
            document.getElementById('image-preview-pill').classList.add('hidden');
        }

        async function fetchWithRetry(url, options, maxRetries = 3) {
            for (let i = 0; i < maxRetries; i++) {
                try {
                    const res = await fetch(url, options);
                    if (res.ok) return await res.json();
                } catch (err) {
                    if (i === maxRetries - 1) throw err;
                }
                await new Promise(r => setTimeout(r, Math.pow(2, i) * 1000));
            }
            throw new Error('連線忙碌中');
        }

        async function sendToPet() {
            if (isThinking) return;
            const inputEl = document.getElementById('worry-input');
            const userText = inputEl.value.trim();

            if (!userText && !uploadedImageBase64) {
                pokePet();
                return;
            }

            isThinking = true;
            const container = document.getElementById('pet-svg-container');
            container.classList.add('anim-listen');
            document.getElementById('bubble-text').classList.add('hidden');
            document.getElementById('bubble-actions').classList.add('hidden');
            document.getElementById('thinking-dots').classList.remove('hidden');

            const currentImgBase64 = uploadedImageBase64;
            const currentImgMime = uploadedImageMime;

            // 清空輸入欄
            inputEl.value = '';
            inputEl.style.height = 'auto';
            clearImage();

            const petInfo = PET_PROFILES[currentPet];
            const systemInstruction = `
                ${petInfo.persona}
                你現在正在一個極簡療癒的樹洞網頁裡陪伴使用者。
                請用繁體中文（台灣習慣用語）回覆，字數嚴格控制在 50 到 85 個中文字以內，像對話泡泡一樣精簡、好讀、充滿溫度。
                任務：
                1. 先溫柔接住對方的焦慮、疲憊或心情。
                2. 從對方的文字或照片細節中，找出一個具體、真誠的亮點給予「精準誇獎」與「自信肯定」（例如：熬夜讀書的筆記很用心、願意說出口就很勇敢、照片裡的環境或表情很有生命力等）。
                3. 不要說教、不要給長篇大論的建議，只要給予滿滿的情緒價值與陪伴感。
            `;

            const parts = [];
            if (userText) {
                parts.push({ text: userText });
            } else {
                parts.push({ text: "這是我現在拍下的畫面，想請你看看並給我一點鼓勵。" });
            }
            if (currentImgBase64) {
                parts.push({
                    inlineData: {
                        mimeType: currentImgMime,
                        data: currentImgBase64
                    }
                });
            }

            try {
                const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
                const payload = {
                    contents: [{ role: 'user', parts }],
                    systemInstruction: { parts: [{ text: systemInstruction }] }
                };

                const data = await fetchWithRetry(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                const reply = data?.candidates?.[0]?.content?.parts?.[0]?.text?.trim()
                    || '抱抱你～願意把心事說出來的你已經非常勇敢了，你比想像中還要棒喔！✨';

                finishPetReply(reply);
            } catch (error) {
                const fallbackLines = [
                    '抱抱你～即使現在覺得有點累也沒關係，你每天努力生活的樣子其實超級閃亮喔！✨',
                    '別對自己太嚴格啦～你已經在能力範圍內做到最好了，我永遠站在你這邊幫你加油！💖'
                ];
                finishPetReply(fallbackLines[Math.floor(Math.random() * fallbackLines.length)]);
            }
        }

        function finishPetReply(replyText) {
            isThinking = false;
            const container = document.getElementById('pet-svg-container');
            container.classList.remove('anim-listen');
            container.classList.add('anim-happy');
            setPetExpression('happy');
            petState.vy = 260;

            updateBubbleText(replyText, true);
            spawnParticles(['💖', '🌟', '✨', '🌷'], 8);

            setTimeout(() => {
                container.classList.remove('anim-happy');
                if (!keysPressed.ArrowDown) setPetExpression('normal');
            }, 2600);
        }

        // ==========================================
        // 7. 複製與暖心收藏口袋
        // ==========================================
        function showToast(msg) {
            const toast = document.getElementById('toast');
            toast.textContent = msg;
            toast.classList.remove('opacity-0');
            setTimeout(() => toast.classList.add('opacity-0'), 2000);
        }

        function copyBubbleText() {
            if (!lastResponseText) return;
            const temp = document.createElement('textarea');
            temp.value = lastResponseText;
            document.body.appendChild(temp);
            temp.select();
            document.execCommand('copy');
            document.body.removeChild(temp);
            showToast('已複製暖心鼓勵 ✨');
        }

        function saveCurrentResponse() {
            if (!lastResponseText) return;
            if (savedItems.some(item => item.text === lastResponseText)) {
                showToast('這句話已經在口袋裡囉 💛');
                return;
            }
            savedItems.unshift({
                id: Date.now(),
                pet: PET_PROFILES[currentPet].name,
                text: lastResponseText,
                date: new Date().toLocaleDateString('zh-TW')
            });
            localStorage.setItem('glimmer_pet_saved', JSON.stringify(savedItems));
            updateSavedBadge();
            spawnParticles(['💖', '⭐'], 5);
            showToast('已收進暖心口袋 💖');
        }

        function deleteSavedItem(id) {
            savedItems = savedItems.filter(item => item.id !== id);
            localStorage.setItem('glimmer_pet_saved', JSON.stringify(savedItems));
            updateSavedBadge();
            renderSavedList();
        }

        function updateSavedBadge() {
            const badge = document.getElementById('saved-badge');
            if (savedItems.length > 0) {
                badge.textContent = savedItems.length;
                badge.classList.remove('hidden');
            } else {
                badge.classList.add('hidden');
            }
        }

        function toggleSavedDrawer() {
            const drawer = document.getElementById('saved-drawer');
            drawer.classList.toggle('hidden');
            if (!drawer.classList.contains('hidden')) {
                renderSavedList();
            }
        }

        function renderSavedList() {
            const list = document.getElementById('saved-list');
            if (savedItems.length === 0) {
                list.innerHTML = `<div class="text-center py-10 text-sm text-[#A69284]">口袋裡還空空的，跟小動物說說話收集鼓勵吧 🐾</div>`;
                return;
            }
            list.innerHTML = savedItems.map(item => `
                <div class="bg-[#FFF9F4] border border-[#F2E2D5] rounded-2xl p-3.5 relative group">
                    <div class="flex items-center justify-between text-xs text-[#9C8473] mb-1.5">
                        <span class="font-bold text-[#D97742]">來自 ${item.pet}</span>
                        <div class="flex items-center gap-2">
                            <span>${item.date}</span>
                            <button onclick="deleteSavedItem(${item.id})" class="text-[#C4B0A2] hover:text-[#E06D53]" title="刪除">
                                <i class="fa-solid fa-trash-can"></i>
                            </button>
                        </div>
                        <p class="text-sm text-[#544337] leading-relaxed select-text">${item.text}</p>
                </div>
            `).join('');
        }

        // ==========================================
        // 8. 頁面初始化
        // ==========================================
        window.onload = function () {
            document.getElementById('pet-svg-container').innerHTML = getPetSVG('cat');
            updateSavedBadge();
            lastFrameTime = performance.now();
            requestAnimationFrame(updatePetPhysics);
        };
    </script>
</body>
</html>
