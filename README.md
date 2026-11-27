[Uploading index.html…]()
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Lò Rèn Huyền Thoại - Chế Tạo Thánh Kiếm</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;900&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-forge: #0f0d0c;
      --panel-bg: #181412;
      --panel-border: #332924;
      --ember-orange: #f97316;
      --ember-red: #ef4444;
    }

    body {
      font-family: 'Inter', sans-serif;
      background-color: var(--bg-forge);
      color: #f3ece7;
      background-image:
        radial-gradient(circle at 50% 0%, rgba(249, 115, 22, 0.14) 0%, transparent 55%),
        radial-gradient(circle at 15% 85%, rgba(220, 38, 38, 0.08) 0%, transparent 45%);
      min-height: 100vh;
      overflow-x: hidden;
    }

    .font-fantasy {
      font-family: 'Cinzel', serif;
    }

    /* Thanh cuộn tinh gọn */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #141110;
    }
    ::-webkit-scrollbar-thumb {
      background: #3f322c;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #f97316;
    }

    /* Hiệu ứng búa đập & rung lò rèn */
    @keyframes hammerStrike {
      0% { transform: rotate(0deg) translateY(0); }
      25% { transform: rotate(-42deg) translateY(-14px); }
      45% { transform: rotate(18deg) translateY(6px); }
      60% { transform: rotate(-28deg) translateY(-10px); }
      80% { transform: rotate(16deg) translateY(6px); }
      100% { transform: rotate(0deg) translateY(0); }
    }

    @keyframes anvilShake {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-5px) rotate(-1deg); }
      40% { transform: translateX(5px) rotate(1deg); }
      60% { transform: translateX(-4px); }
      80% { transform: translateX(4px); }
    }

    @keyframes pulseGlow {
      0%, 100% { box-shadow: 0 0 18px rgba(249, 115, 22, 0.25); }
      50% { box-shadow: 0 0 34px rgba(249, 115, 22, 0.55); }
    }

    @keyframes floatSword {
      0%, 100% { transform: translateY(0px) rotate(-3deg); }
      50% { transform: translateY(-7px) rotate(3deg); }
    }

    @keyframes sparkFly {
      0% {
        opacity: 1;
        transform: translate(0, 0) scale(1);
      }
      100% {
        opacity: 0;
        transform: translate(var(--tx), var(--ty)) scale(0.15);
      }
    }

    .animate-hammer {
      animation: hammerStrike 0.75s ease-in-out infinite;
      transform-origin: bottom right;
    }

    .animate-anvil {
      animation: anvilShake 0.45s ease-in-out infinite;
    }

    .animate-float-sword {
      animation: floatSword 3s ease-in-out infinite;
    }

    .forge-glow {
      animation: pulseGlow 3s infinite;
    }

    .spark-particle {
      position: absolute;
      width: 6px;
      height: 6px;
      border-radius: 9999px;
      pointer-events: none;
      animation: sparkFly 0.65s ease-out forwards;
    }

    /* Rarity glow borders */
    .rarity-common { border-color: #9ca3af; box-shadow: 0 0 12px rgba(156, 163, 175, 0.15); }
    .rarity-uncommon { border-color: #22c55e; box-shadow: 0 0 14px rgba(34, 197, 94, 0.22); }
    .rarity-rare { border-color: #eab308; box-shadow: 0 0 16px rgba(234, 179, 8, 0.28); }
    .rarity-epic { border-color: #10b981; box-shadow: 0 0 20px rgba(16, 185, 129, 0.38); }
    .rarity-legendary { border-color: #c084fc; box-shadow: 0 0 26px rgba(192, 132, 252, 0.55); }

    /* Hiệu ứng rung màn hình khi sao băng va chạm trái đất */
    @keyframes meteorScreenShake {
      0%, 100% { transform: translate(0, 0) rotate(0deg); }
      10% { transform: translate(-12px, -9px) rotate(-1deg); }
      20% { transform: translate(11px, 8px) rotate(1deg); }
      30% { transform: translate(-10px, 7px) rotate(-0.8deg); }
      40% { transform: translate(9px, -7px) rotate(0.8deg); }
      50% { transform: translate(-7px, -5px) rotate(-0.5deg); }
      60% { transform: translate(6px, 5px) rotate(0.5deg); }
      75% { transform: translate(-4px, 3px); }
      90% { transform: translate(3px, -2px); }
    }

    .animate-screen-shake {
      animation: meteorScreenShake 0.75s cubic-bezier(0.36, 0.07, 0.19, 0.97) both;
    }

    @keyframes crystalFloat {
      0%, 100% { transform: translateY(0) scale(1); filter: drop-shadow(0 0 18px rgba(192, 132, 252, 0.85)); }
      50% { transform: translateY(-8px) scale(1.04); filter: drop-shadow(0 0 30px rgba(232, 121, 249, 1)); }
    }

    .animate-crystal-float {
      animation: crystalFloat 2.2s ease-in-out infinite;
    }
  </style>
</head>
<body class="antialiased selection:bg-orange-500 selection:text-white">

  <!-- HEADER -->
  <header class="sticky top-0 z-30 border-b border-stone-800/90 bg-stone-950/90 backdrop-blur-md">
    <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-orange-500 to-red-700 flex items-center justify-center shadow-lg shadow-orange-600/30 border border-orange-400/40">
          <!-- Icon Búa Lò Rèn -->
          <svg class="w-6 h-6 text-amber-100" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/>
          </svg>
        </div>
        <div>
          <h1 class="font-fantasy text-lg sm:text-xl font-bold tracking-wide text-transparent bg-clip-text bg-gradient-to-r from-amber-200 via-orange-400 to-red-400">
            LÒ RÈN HUYỀN THOẠI
          </h1>
          <p class="text-xs text-stone-400 hidden sm:block">Tinh luyện khoáng thạch • Rèn đúc 15 Thánh Kiếm</p>
        </div>
      </div>

      <!-- Thanh Tài Nguyên & Điều Khiển -->
      <div class="flex items-center gap-2 sm:gap-3">
        <div class="flex items-center gap-2 px-3 py-1.5 rounded-xl bg-stone-900 border border-amber-500/30">
          <span class="text-amber-400 text-base">🪙</span>
          <div>
            <div class="text-[10px] uppercase tracking-wider text-stone-400 leading-none">Ngân Lượng</div>
            <div id="gold-display" class="text-sm font-bold text-amber-300 leading-tight">150</div>
          </div>
        </div>

        <div class="flex items-center gap-2 px-3 py-1.5 rounded-xl bg-stone-900 border border-purple-500/30">
          <span class="text-purple-400 text-base">📖</span>
          <div>
            <div class="text-[10px] uppercase tracking-wider text-stone-400 leading-none">Bộ Sưu Tập</div>
            <div id="codex-counter-top" class="text-sm font-bold text-purple-300 leading-tight">0 / 16</div>
          </div>
        </div>

        <button id="btn-sound" onclick="toggleSound()" title="Bật / Tắt âm thanh"
          class="p-2.5 rounded-xl bg-stone-900 hover:bg-stone-800 border border-stone-700 text-stone-300 transition active:scale-95">
          <span id="sound-icon">🔊</span>
        </button>

        <button onclick="openResetModal()" title="Chơi lại từ đầu"
          class="p-2.5 rounded-xl bg-stone-900 hover:bg-red-950/60 border border-stone-700 hover:border-red-700/60 text-stone-400 hover:text-red-300 transition active:scale-95">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/>
            <path d="M3 3v5h5"/>
          </svg>
        </button>
      </div>
    </div>
  </header>

  <!-- THÔNG BÁO TOAST -->
  <div id="toast-container" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 pointer-events-none max-w-xs w-full"></div>

  <!-- NỘI DUNG CHÍNH: BỐ CỤC 3 CỘT -->
  <main class="max-w-7xl mx-auto px-3 sm:px-4 py-5 grid grid-cols-1 lg:grid-cols-12 gap-5">

    <!-- CỘT 1 (TRÁI): KHO NGUYÊN LIỆU & KHAI THÁC (4 cột) -->
    <section class="lg:col-span-4 flex flex-col gap-4">
      <div class="rounded-2xl bg-stone-900/90 border border-stone-800 p-4 shadow-xl">
        <div class="flex items-center justify-between mb-3">
          <h2 class="font-fantasy text-base font-bold text-amber-200 flex items-center gap-2">
            <span>⛏️</span> Kho Khoáng Thạch
          </h2>
          <span class="text-xs text-stone-400">Chạm để đưa vào lò</span>
        </div>

        <!-- Danh sách 5 nguyên liệu -->
        <div id="materials-list" class="space-y-2.5">
          <!-- Render bằng JS -->
        </div>

        <!-- Khu vực Khai Thác Quặng -->
        <div class="mt-4 pt-4 border-t border-stone-800">
          <button id="btn-mine" onclick="mineResources()"
            class="w-full py-3 px-4 rounded-xl font-semibold text-sm bg-gradient-to-r from-amber-600 via-orange-600 to-red-600 hover:from-amber-500 hover:to-red-500 text-white shadow-lg shadow-orange-900/40 border border-orange-400/30 transition transform active:scale-[0.98] flex items-center justify-center gap-2">
            <span class="text-lg">⛏️</span>
            <span id="mine-btn-text">Khai Thác Mỏ Quặng (Miễn phí)</span>
          </button>
          <div class="w-full h-1.5 bg-stone-800 rounded-full mt-2 overflow-hidden">
            <div id="mine-cooldown-bar" class="h-full bg-amber-400 transition-all duration-100" style="width: 100%"></div>
          </div>

          <p class="text-[11px] text-stone-400 text-center mt-1.5">
            Đào ngẫu nhiên 2–3 khoáng thạch (trúng Thiên Thạch sẽ kích hoạt sự kiện Sao Băng!)
          </p>
        </div>
      </div>

      <!-- CỬA HÀNG KHOÁNG THẠCH HIẾM -->
      <div class="rounded-2xl bg-stone-900/90 border border-stone-800 p-4 shadow-xl">
        <div class="flex items-center justify-between mb-3">
          <h2 class="font-fantasy text-base font-bold text-amber-200 flex items-center gap-2">
            <span>🏪</span> Thương Nhân Khoáng Vật
          </h2>
          <span class="text-xs text-amber-400/90">Dùng Vàng để mua</span>
        </div>
        <div id="shop-list" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-1 gap-2">
          <!-- Render bằng JS -->
        </div>
      </div>
    </section>

    <!-- CỘT 2 (GIỮA): LÒ RÈN & BẢNG TỈ LỆ (4 cột) -->
    <section class="lg:col-span-4 flex flex-col gap-4">
      <div class="rounded-2xl bg-gradient-to-b from-stone-900 via-stone-900 to-stone-950 border border-orange-500/30 p-5 shadow-2xl forge-glow relative overflow-hidden">
        <!-- Hiệu ứng ánh lửa nền -->
        <div class="absolute -bottom-16 left-1/2 -translate-x-1/2 w-64 h-36 bg-orange-600/20 blur-3xl rounded-full pointer-events-none"></div>

        <div class="flex items-center justify-between mb-4 relative z-10">
          <h2 class="font-fantasy text-lg font-bold text-orange-300 flex items-center gap-2">
            <span>🔥</span> Bệ Rèn Thần Hỏa
          </h2>
          <button onclick="clearForgeSlots()" class="text-xs px-2.5 py-1 rounded-lg bg-stone-800 hover:bg-stone-700 text-stone-300 transition">
            Gỡ hết
          </button>
        </div>

        <!-- Khu vực Đe & Búa Rèn -->
        <div id="anvil-stage" class="relative h-40 rounded-2xl bg-stone-950/90 border border-stone-800 flex flex-col items-center justify-center mb-4 overflow-hidden">
          <!-- Điểm bắn tia lửa -->
          <div id="sparks-anchor" class="absolute inset-0 pointer-events-none flex items-center justify-center"></div>

          <!-- Búa rèn SVG -->
          <div id="forge-hammer" class="mb-1 transition-transform">
            <svg class="w-14 h-14 text-orange-400 drop-shadow-[0_0_10px_rgba(249,115,22,0.6)]" viewBox="0 0 64 64" fill="none">
              <rect x="28" y="24" width="7" height="32" rx="3" transform="rotate(-35 28 24)" fill="#92400e" stroke="#d97706" stroke-width="2"/>
              <rect x="14" y="10" width="30" height="16" rx="4" transform="rotate(-35 14 10)" fill="#57534e" stroke="#e7e5e4" stroke-width="2.5"/>
              <path d="M18 14L38 4" stroke="#fb923c" stroke-width="2" stroke-linecap="round"/>
            </svg>
          </div>

          <!-- Cái Đe SVG -->
          <div id="forge-anvil" class="flex flex-col items-center">
            <svg class="w-28 h-14 text-stone-400" viewBox="0 0 120 60" fill="none">
              <path d="M10 18H92L112 26L92 34H78L84 48H24L30 34H18L10 18Z" fill="#292524" stroke="#78716c" stroke-width="2.5"/>
              <rect x="28" y="13" width="54" height="5" rx="2" fill="#f97316" opacity="0.75"/>
            </svg>
          </div>

          <p id="forge-status-text" class="text-xs text-stone-400 mt-1">Chọn tối đa 3 nguyên liệu để bắt đầu rèn</p>
        </div>

        <!-- 3 Ô Nguyên Liệu -->
        <div class="grid grid-cols-3 gap-3 mb-4 relative z-10">
          <div id="slot-0" onclick="removeSlot(0)" class="slot-box h-24 rounded-xl bg-stone-950/90 border-2 border-dashed border-stone-700 hover:border-orange-500/60 flex flex-col items-center justify-center cursor-pointer transition p-2 text-center">
            <span class="text-stone-600 text-xl">+</span>
            <span class="text-[11px] text-stone-500 mt-1">Ô 1</span>
          </div>
          <div id="slot-1" onclick="removeSlot(1)" class="slot-box h-24 rounded-xl bg-stone-950/90 border-2 border-dashed border-stone-700 hover:border-orange-500/60 flex flex-col items-center justify-center cursor-pointer transition p-2 text-center">
            <span class="text-stone-600 text-xl">+</span>
            <span class="text-[11px] text-stone-500 mt-1">Ô 2</span>
          </div>
          <div id="slot-2" onclick="removeSlot(2)" class="slot-box h-24 rounded-xl bg-stone-950/90 border-2 border-dashed border-stone-700 hover:border-orange-500/60 flex flex-col items-center justify-center cursor-pointer transition p-2 text-center">
            <span class="text-stone-600 text-xl">+</span>
            <span class="text-[11px] text-stone-500 mt-1">Ô 3</span>
          </div>
        </div>

        <!-- Bảng Dự Đoán Phẩm Chất & Tỉ Lệ Ra Kiếm -->
        <div class="rounded-xl bg-stone-950/90 border border-stone-800 p-3.5 mb-4 relative z-10">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs font-medium text-stone-300">Điểm Tinh Luyện Lò:</span>
            <span id="forge-score" class="text-sm font-bold text-orange-400">0 điểm</span>
          </div>

          <!-- Thanh tiến độ điểm chất lượng -->
          <div class="w-full h-2 bg-stone-800 rounded-full overflow-hidden mb-3">
            <div id="quality-meter-bar" class="h-full bg-gradient-to-r from-stone-400 via-amber-400 to-purple-500 transition-all duration-300" style="width: 0%"></div>
          </div>

          <div class="text-[11px] uppercase tracking-wider text-stone-400 mb-2">Tỉ lệ phẩm chất kiếm dự kiến:</div>
          <div id="odds-breakdown" class="space-y-1.5 text-xs">
            <!-- Render tỉ lệ % động bằng JS -->
          </div>
        </div>

        <!-- Thanh tiến trình khi đang rèn -->
        <div id="forging-progress-wrap" class="hidden mb-3 relative z-10">
          <div class="flex justify-between text-xs text-orange-300 mb-1">
            <span>Đang nung chảy & rèn kiếm...</span>
            <span id="forging-percent">0%</span>
          </div>
          <div class="w-full h-2.5 bg-stone-800 rounded-full overflow-hidden border border-orange-500/30">
            <div id="forging-progress-bar" class="h-full bg-gradient-to-r from-orange-500 via-amber-400 to-yellow-200 transition-all duration-75" style="width: 0%"></div>
          </div>
        </div>

        <!-- Nút Rèn Kiếm -->
        <button id="btn-forge" onclick="startForging()" disabled
          class="w-full py-3.5 px-5 rounded-xl font-fantasy font-bold text-base tracking-wide bg-gradient-to-r from-red-600 via-orange-600 to-amber-500 hover:from-red-500 hover:to-amber-400 disabled:from-stone-800 disabled:to-stone-800 disabled:text-stone-500 disabled:cursor-not-allowed text-white shadow-lg shadow-orange-600/30 transition transform active:scale-[0.98] relative z-10">
          🔥 RÈN KIẾM NGAY
        </button>
      </div>
    </section>

    <!-- CỘT 3 (PHẢI): KHO VŨ KHÍ & BỘ SƯU TẬP 15 THÁNH KIẾM (4 cột) -->
    <section class="lg:col-span-4 flex flex-col gap-4">
      <div class="rounded-2xl bg-stone-900/90 border border-stone-800 p-4 shadow-xl flex flex-col h-full">
        <!-- Tab chuyển đổi -->
        <div class="grid grid-cols-2 gap-2 p-1 rounded-xl bg-stone-950 border border-stone-800 mb-4">
          <button id="tab-btn-inventory" onclick="switchRightTab('inventory')"
            class="py-2 px-3 rounded-lg text-xs sm:text-sm font-semibold bg-orange-600 text-white shadow transition">
            ⚔️ Kho Kiếm (<span id="inv-count">0</span>)
          </button>
          <button id="tab-btn-codex" onclick="switchRightTab('codex')"
            class="py-2 px-3 rounded-lg text-xs sm:text-sm font-semibold text-stone-400 hover:text-stone-200 transition">
            📜 Bộ Sưu Tập (<span id="codex-count">0</span>/16)
          </button>
        </div>

        <!-- NỘI DUNG TAB 1: KHO KIẾM ĐÃ RÈN -->
        <div id="tab-inventory" class="flex-1 flex flex-col">
          <div class="flex items-center justify-between mb-2.5">
            <span class="text-xs text-stone-400">Bấm vào kiếm để xem hoặc bán lấy Vàng</span>
            <button id="btn-sell-duplicates" onclick="sellAllCommonUncommon()"
              class="text-[11px] px-2.5 py-1 rounded-lg bg-amber-950/60 hover:bg-amber-900/70 border border-amber-700/40 text-amber-300 transition">
              Bán nhanh Phổ thông
            </button>
          </div>

          <div id="inventory-list" class="space-y-2.5 max-h-[540px] overflow-y-auto pr-1">
            <!-- Render bằng JS -->
          </div>
        </div>

        <!-- NỘI DUNG TAB 2: BỘ SƯU TẬP 15 THÁNH KIẾM -->
        <div id="tab-codex" class="hidden flex-1 flex-col">
          <div class="mb-3">
            <div class="flex justify-between text-xs text-stone-300 mb-1">
              <span>Tiến độ hoàn thành Bách Khoa Thánh Kiếm</span>
              <span id="codex-progress-text" class="font-bold text-purple-300">0%</span>
            </div>
            <div class="w-full h-2 bg-stone-800 rounded-full overflow-hidden">
              <div id="codex-progress-bar" class="h-full bg-gradient-to-r from-amber-500 to-purple-500 transition-all duration-300" style="width: 0%"></div>
            </div>
          </div>

          <div id="codex-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-2 gap-2.5 max-h-[520px] overflow-y-auto pr-1">
            <!-- Render 15 thanh kiếm bằng JS -->
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- MODAL HIỂN THỊ KẾT QUẢ RÈN KIẾM & CHI TIẾT KIẾM -->
  <div id="sword-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
    <div id="sword-modal-card" class="w-full max-w-md rounded-2xl bg-stone-900 border-2 p-6 shadow-2xl relative transform transition-all">
      <div id="modal-badge-new" class="hidden absolute -top-3 left-1/2 -translate-x-1/2 px-3 py-0.5 rounded-full bg-gradient-to-r from-amber-500 to-orange-600 text-[11px] font-bold uppercase tracking-wider text-white shadow">
        ✨ Mở Khóa Kiếm Mới!
      </div>

      <div class="text-center">
        <span id="modal-rarity-label" class="inline-block px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wider mb-3">
          Huyền Thoại
        </span>

        <!-- Khung hiển thị SVG Kiếm -->
        <div class="w-36 h-36 mx-auto my-2 rounded-2xl bg-stone-950/90 border border-stone-800 flex items-center justify-center p-3 animate-float-sword" id="modal-sword-art">
        </div>

        <h3 id="modal-sword-name" class="font-fantasy text-2xl font-bold text-white mt-3">
          Tên Thanh Kiếm
        </h3>
        <p id="modal-sword-lore" class="text-xs text-stone-400 italic mt-2 leading-relaxed px-2">
          Mô tả truyền thuyết...
        </p>

        <!-- Chỉ số kiếm -->
        <div class="grid grid-cols-3 gap-2 my-4 p-3 rounded-xl bg-stone-950 border border-stone-800">
          <div>
            <div class="text-[11px] text-stone-400">Sức Mạnh</div>
            <div id="modal-stat-atk" class="text-base font-bold text-red-400">100</div>
          </div>
          <div class="border-x border-stone-800">
            <div class="text-[11px] text-stone-400">Tốc Độ</div>
            <div id="modal-stat-spd" class="text-base font-bold text-sky-400">1.2</div>
          </div>
          <div>
            <div class="text-[11px] text-stone-400">Giá Trị</div>
            <div id="modal-stat-val" class="text-base font-bold text-amber-400">50 🪙</div>
          </div>
        </div>

        <div class="flex gap-2.5 mt-4">
          <button id="modal-btn-sell" class="hidden flex-1 py-2.5 px-4 rounded-xl bg-amber-950/80 hover:bg-amber-900 border border-amber-600/50 text-amber-200 font-semibold text-sm transition">
            Bán lấy Vàng
          </button>
          <button onclick="closeSwordModal()" class="flex-1 py-2.5 px-4 rounded-xl bg-stone-800 hover:bg-stone-700 text-white font-semibold text-sm transition">
            Đóng
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL XÁC NHẬN RESET GAME -->
  <div id="reset-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
    <div class="w-full max-w-sm rounded-2xl bg-stone-900 border border-stone-700 p-6 text-center shadow-2xl">
      <div class="text-3xl mb-2">⚠️</div>
      <h3 class="font-fantasy text-lg font-bold text-white">Khởi Tạo Lại Lò Rèn?</h3>
      <p class="text-xs text-stone-400 mt-2">
        Toàn bộ nguyên liệu, ngân lượng, kho kiếm và bộ sưu tập 15 thánh kiếm sẽ quay về trạng thái ban đầu.
      </p>
      <div class="flex gap-3 mt-5">
        <button onclick="closeResetModal()" class="flex-1 py-2.5 rounded-xl bg-stone-800 hover:bg-stone-700 text-stone-200 text-sm font-medium">
          Hủy
        </button>
        <button onclick="confirmResetGame()" class="flex-1 py-2.5 rounded-xl bg-red-600 hover:bg-red-500 text-white text-sm font-semibold">
          Chơi lại
        </button>
      </div>
    </div>
  </div>

  <!-- =========================================================================
       MÀN CHƠI TƯƠNG TÁC TOÀN MÀN HÌNH: SỰ KIỆN SAO BĂNG RƠI & NHẶT QUẶNG
       ========================================================================= -->
  <div id="meteor-cinematic-overlay" class="fixed inset-0 z-50 hidden flex-col justify-between bg-slate-950 select-none overflow-hidden">
    <!-- Canvas Bầu Trời Đêm, Sao Băng, Đồi Núi & Thợ Rèn -->
    <canvas id="meteor-canvas" class="absolute inset-0 w-full h-full block"></canvas>

    <!-- Lớp lóe sáng chói lòa khi thiên thạch chạm đất -->
    <div id="meteor-flash-layer" class="absolute inset-0 bg-white opacity-0 pointer-events-none transition-opacity duration-500"></div>

    <!-- Thanh tiêu đề giai đoạn phía trên -->
    <div class="relative z-20 p-4 sm:p-6 flex items-center justify-between pointer-events-none">
      <div class="px-4 py-2 rounded-2xl bg-slate-950/75 border border-purple-500/40 backdrop-blur-md shadow-xl">
        <div class="flex items-center gap-2">
          <span class="w-2.5 h-2.5 rounded-full bg-purple-400 animate-ping"></span>
          <span id="meteor-phase-badge" class="text-xs font-bold uppercase tracking-widest text-purple-300">
            Giai Đoạn 1 / 3 • Dị Tượng Bầu Trời
          </span>
        </div>
        <h2 id="meteor-phase-title" class="font-fantasy text-base sm:text-xl font-bold text-white mt-0.5">
          Một ngôi sao băng rực lửa đang lao xuống thung lũng!
        </h2>
      </div>

      <!-- Chỉ báo phím tắt di chuyển ở Giai đoạn 2 -->
      <div id="meteor-controls-hint" class="hidden sm:flex items-center gap-2 px-3.5 py-2 rounded-xl bg-slate-950/75 border border-amber-500/30 text-xs text-amber-200 backdrop-blur-md">
        <span>⌨️ Phím <kbd class="px-1.5 py-0.5 bg-stone-800 rounded border border-stone-600">→</kbd> / <kbd class="px-1.5 py-0.5 bg-stone-800 rounded border border-stone-600">D</kbd> hoặc chạm vào hố sáng</span>
      </div>
    </div>

    <!-- GIAI ĐOẠN 3: KHUNG KHAI QUẬT & NHẶT QUẶNG THIÊN THẠCH CẬN CẢNH -->
    <div id="meteor-excavate-panel" class="relative z-20 hidden my-auto mx-auto px-4 w-full max-w-md">
      <div class="rounded-3xl bg-gradient-to-b from-slate-900/95 via-purple-950/90 to-slate-950/95 border-2 border-purple-400/70 p-6 text-center shadow-[0_0_60px_rgba(168,85,247,0.55)] backdrop-blur-xl">
        <div class="inline-block px-3 py-1 rounded-full bg-purple-500/20 border border-purple-400/50 text-[11px] font-bold uppercase tracking-widest text-purple-200 mb-3">
          ✨ Khoáng Thạch Huyền Thoại Phát Hiện ✨
        </div>

        <!-- Khối Thiên Thạch Sao Băng tương tác trực tiếp -->
        <div id="meteor-rock-clickable" onclick="collectMeteorOre()" title="Bấm để nhặt Thiên Thạch Sao Băng!"
          class="relative w-44 h-44 mx-auto my-2 rounded-full bg-radial from-purple-600/30 to-transparent flex items-center justify-center cursor-pointer group">
          <!-- Vòng hào quang xoay -->
          <div class="absolute inset-2 rounded-full border-2 border-dashed border-purple-400/50 animate-spin" style="animation-duration: 10s;"></div>
          <div class="absolute inset-5 rounded-full border border-fuchsia-300/40 animate-spin" style="animation-duration: 6s; animation-direction: reverse;"></div>

          <!-- SVG Khối Thiên Thạch Tinh Vân Cận Cảnh -->
          <div id="meteor-rock-svg-wrap" class="animate-crystal-float transition-transform duration-300 group-hover:scale-110">
            <svg width="132" height="132" viewBox="0 0 120 120" fill="none">
              <defs>
                <radialGradient id="nebulaCore" cx="40%" cy="35%" r="65%">
                  <stop offset="0%" stop-color="#ffffff"/>
                  <stop offset="30%" stop-color="#f0abfc"/>
                  <stop offset="65%" stop-color="#a855f7"/>
                  <stop offset="100%" stop-color="#3b0764"/>
                </radialGradient>
                <linearGradient id="crustGrad" x1="0" y1="0" x2="1" y2="1">
                  <stop offset="0%" stop-color="#44403c"/>
                  <stop offset="100%" stop-color="#1c1917"/>
                </linearGradient>
              </defs>
              <!-- Lớp vỏ thiên thạch cháy xém nứt nẻ -->
              <polygon points="22,86 14,52 38,22 82,24 104,56 90,92 52,102" fill="url(#crustGrad)" stroke="#7e22ce" stroke-width="2.5"/>
              <!-- Khe nứt dung nham tím -->
              <path d="M38 22 L52 46 L32 62 M82 24 L68 48 L92 64 M52 102 L58 74" stroke="#e879f9" stroke-width="2.5" stroke-linecap="round"/>
              <!-- Lõi tinh thể sao băng phát sáng -->
              <polygon points="40,78 34,48 56,30 82,42 86,70 62,86" fill="url(#nebulaCore)" stroke="#f5d0fe" stroke-width="2"/>
              <polygon points="56,33 78,44 68,62 46,52" fill="#ffffff" opacity="0.5"/>
              <!-- Các đốm sao lấp lánh -->
              <circle cx="48" cy="44" r="3" fill="#ffffff"/>
              <circle cx="72" cy="58" r="2.2" fill="#fde047"/>
              <circle cx="58" cy="72" r="2" fill="#ffffff"/>
            </svg>
          </div>
        </div>

        <h3 class="font-fantasy text-2xl font-bold text-transparent bg-clip-text bg-gradient-to-r from-amber-200 via-purple-200 to-fuchsia-300 mt-1">
          Thiên Thạch Sao Băng
        </h3>
        <p class="text-xs text-purple-200/80 mt-1.5 leading-relaxed">
          Mảnh vỡ tinh tú rực cháy vừa rơi xuống thung lũng! Chạm vào khối thiên thạch hoặc bấm nút bên dưới để thu thập vào túi đồ.
        </p>

        <button id="btn-collect-meteor" onclick="collectMeteorOre()"
          class="mt-5 w-full py-3.5 px-6 rounded-2xl font-fantasy font-bold text-base tracking-wide bg-gradient-to-r from-purple-600 via-fuchsia-600 to-amber-500 hover:from-purple-500 hover:to-amber-400 text-white shadow-[0_0_25px_rgba(192,132,252,0.7)] border border-purple-300/50 transition transform active:scale-95">
          ✨ NHẶT QUẶNG SAO BĂNG (+1)
        </button>
      </div>
    </div>

    <!-- Thanh hành động phía dưới -->
    <div class="relative z-20 p-4 sm:p-6 flex flex-col items-center gap-2">
      <p id="meteor-narrative-text" class="text-xs sm:text-sm text-purple-100/90 bg-slate-950/80 px-4 py-2 rounded-full border border-purple-500/30 backdrop-blur-md text-center max-w-xl">
        Một vệt sáng xé toạc màn đêm yên tĩnh...
      </p>

      <!-- Nút chạy tới hố va chạm (xuất hiện ở Giai đoạn 2) -->
      <button id="btn-run-to-crater" onclick="commandBlacksmithRun()"
        class="hidden py-3.5 px-7 rounded-2xl font-fantasy font-bold text-sm sm:text-base bg-gradient-to-r from-amber-500 via-orange-500 to-purple-600 hover:from-amber-400 hover:to-purple-500 text-white shadow-[0_0_25px_rgba(249,115,22,0.6)] border border-amber-300/50 transition transform active:scale-95">
        🏃 Chạy Tới Hố Va Chạm Xem Hiện Trường
      </button>
    </div>
  </div>

  <!-- =========================================================================
       MÀN CHƠI TƯƠNG TÁC: MA VƯƠNG BƯỚC LÊN TỪ ĐỊA NGỤC TRAO MA KIẾM ÁC NHÃN
       ========================================================================= -->
  <div id="demon-cinematic-overlay" class="fixed inset-0 z-50 hidden flex-col justify-between bg-stone-950 select-none overflow-hidden">
    <!-- Canvas Địa Ngục, Khe Nứt Dung Nham & Ma Vương -->
    <canvas id="demon-canvas" class="absolute inset-0 w-full h-full block"></canvas>

    <!-- Lóe sáng đỏ thẫm khi khe nứt địa ngục mở ra -->
    <div id="demon-flash-layer" class="absolute inset-0 bg-red-600 opacity-0 pointer-events-none transition-opacity duration-500"></div>

    <!-- Thanh tiêu đề phía trên -->
    <div class="relative z-20 p-4 sm:p-6 flex items-center justify-between pointer-events-none">
      <div class="px-4 py-2 rounded-2xl bg-red-950/85 border border-red-500/50 backdrop-blur-md shadow-[0_0_30px_rgba(220,38,38,0.45)]">
        <div class="flex items-center gap-2">
          <span class="w-2.5 h-2.5 rounded-full bg-red-500 animate-ping"></span>
          <span id="demon-phase-badge" class="text-xs font-bold uppercase tracking-widest text-red-300">
            Dị Tượng Huyết Hỏa • Địa Ngục Khai Mở
          </span>
        </div>
        <h2 id="demon-phase-title" class="font-fantasy text-base sm:text-xl font-bold text-amber-100 mt-0.5">
          Mặt đất lò rèn nứt toác! Một Chúa Quỷ đang bước lên từ vực thẳm...
        </h2>
      </div>
    </div>

    <!-- Khung hiển thị Cận Cảnh Ma Kiếm Ác Nhãn khi Ma Vương trao kiếm -->
    <div id="demon-sword-showcase" class="relative z-20 hidden my-auto mx-auto px-4 w-full max-w-md">
      <div class="rounded-3xl bg-gradient-to-b from-stone-950/95 via-red-950/90 to-stone-950/95 border-2 border-red-500/80 p-6 text-center shadow-[0_0_70px_rgba(239,68,68,0.65)] backdrop-blur-xl">
        <div class="inline-block px-3 py-1 rounded-full bg-red-500/20 border border-red-400/50 text-[11px] font-bold uppercase tracking-widest text-red-200 mb-2">
          🔥 Lễ Trao Kiếm Của Ma Vương Địa Ngục 🔥
        </div>

        <!-- Vùng hiển thị SVG Ma Kiếm Ác Nhãn cỡ lớn -->
        <div id="demon-showcase-svg" class="w-44 h-44 mx-auto my-2 rounded-2xl bg-black/70 border border-red-500/40 flex items-center justify-center p-2 animate-float-sword shadow-[inset_0_0_30px_rgba(220,38,38,0.45)]">
        </div>

        <h3 class="font-fantasy text-2xl font-bold text-transparent bg-clip-text bg-gradient-to-r from-amber-300 via-red-400 to-rose-300">
          Ma Kiếm Ác Nhãn Địa Ngục
        </h3>
        <p class="text-xs text-red-200/85 italic mt-1.5 leading-relaxed">
          "Phàm nhân! Ngọn lửa rèn của ngươi đã đánh thức vực sâu. Hãy nhận lấy thanh đại kiếm mang con mắt của ta!"
        </p>

        <button id="btn-accept-demon-sword" onclick="acceptDemonSword()"
          class="mt-5 w-full py-3.5 px-6 rounded-2xl font-fantasy font-bold text-base tracking-wide bg-gradient-to-r from-red-700 via-rose-600 to-amber-600 hover:from-red-600 hover:to-amber-500 text-white shadow-[0_0_30px_rgba(239,68,68,0.75)] border border-amber-300/50 transition transform active:scale-95">
          ⚔️ TIẾP NHẬN MA KIẾM ÁC NHÃN
        </button>
      </div>
    </div>

    <!-- Thanh lời thoại phía dưới -->
    <div class="relative z-20 p-4 sm:p-6 flex flex-col items-center gap-2">
      <p id="demon-narrative-text" class="text-xs sm:text-sm text-red-100 bg-stone-950/85 px-5 py-2.5 rounded-full border border-red-500/40 backdrop-blur-md text-center max-w-xl shadow-lg">
        Dung nham sôi sục trào lên từ dưới chân đe rèn...
      </p>
    </div>
  </div>

  <script>
    /* =========================================================================
       1. DỮ LIỆU CỐT LÕI: 5 LOẠI NGUYÊN LIỆU & 15 LOẠI KIẾM
       ========================================================================= */

    const RARITY_CONFIG = {
      common: {
        key: 'common',
        name: 'Phổ thông',
        color: '#9ca3af',
        bgBadge: 'bg-gray-800 text-gray-200 border border-gray-600',
        barColor: 'bg-gray-400',
        borderClass: 'rarity-common'
      },
      uncommon: {
        key: 'uncommon',
        name: 'Ít gặp',
        color: '#22c55e',
        bgBadge: 'bg-green-950 text-green-300 border border-green-600',
        barColor: 'bg-green-500',
        borderClass: 'rarity-uncommon'
      },
      rare: {
        key: 'rare',
        name: 'Hiếm',
        color: '#eab308',
        bgBadge: 'bg-yellow-950 text-yellow-300 border border-yellow-600',
        barColor: 'bg-yellow-400',
        borderClass: 'rarity-rare'
      },
      epic: {
        key: 'epic',
        name: 'Sử thi',
        color: '#10b981',
        bgBadge: 'bg-emerald-950 text-emerald-300 border border-emerald-500',
        barColor: 'bg-emerald-400',
        borderClass: 'rarity-epic'
      },
      legendary: {
        key: 'legendary',
        name: 'Huyền thoại',
        color: '#c084fc',
        bgBadge: 'bg-purple-950 text-purple-200 border border-purple-500',
        barColor: 'bg-purple-400',
        borderClass: 'rarity-legendary'
      }
    };

    // 5 Loại Nguyên Liệu chuẩn theo yêu cầu
    const MATERIALS = [
      {
        id: 'iron',
        name: 'Sắt Thô',
        enName: 'Iron',
        rarity: 'common',
        quality: 10,
        price: 15,
        mineWeight: 42,
        colorHex: '#9ca3af',
        glowHex: 'rgba(156,163,175,0.35)',
        desc: 'Khoáng sắt phổ biến tại mọi mỏ đá, dễ nung chảy.'
      },
      {
        id: 'bronze',
        name: 'Đồng Cổ',
        enName: 'Bronze',
        rarity: 'uncommon',
        quality: 20,
        price: 35,
        mineWeight: 28,
        colorHex: '#fb923c',
        glowHex: 'rgba(251,146,60,0.35)',
        desc: 'Hợp kim đồng cam ánh cổ xưa, tăng độ dẻo cho lưỡi kiếm.'
      },
      {
        id: 'gold',
        name: 'Vàng Ròng',
        enName: 'Gold',
        rarity: 'rare',
        quality: 40,
        price: 75,
        mineWeight: 17,
        colorHex: '#facc15',
        glowHex: 'rgba(250,204,21,0.4)',
        desc: 'Kim loại quý dẫn truyền ma lực cực tốt, tỏa ánh hào quang.'
      },
      {
        id: 'mithril',
        name: 'Bạc Mithril',
        enName: 'Mithril',
        rarity: 'epic',
        quality: 70,
        price: 150,
        mineWeight: 9,
        colorHex: '#34d399',
        glowHex: 'rgba(52,211,153,0.45)',
        desc: 'Bạc tinh khiết nhẹ tựa lông hồng nhưng cứng hơn thép rồng.'
      },
      {
        id: 'starfall',
        name: 'Thiên Thạch Sao Băng',
        enName: 'Starfall Ore',
        rarity: 'legendary',
        quality: 120,
        price: 300,
        mineWeight: 4,
        colorHex: '#c084fc',
        glowHex: 'rgba(192,132,252,0.6)',
        desc: 'Mảnh vỡ từ tinh vân rơi xuống trần gian, mang sức mạnh thần thánh.'
      }
    ];

    // 15 Loại Kiếm (3 kiếm mỗi bậc độ hiếm)
    const SWORDS = [
      // --- 1. PHỔ THÔNG (COMMON) ---
      {
        id: 'c1',
        name: 'Kiếm Sắt Cùn',
        rarity: 'common',
        atk: 18,
        spd: '1.0',
        value: 20,
        bladeColor: '#9ca3af',
        edgeColor: '#d1d5db',
        hiltColor: '#78350f',
        guardStyle: 'simple',
        bladeStyle: 'chipped',
        aura: false,
        lore: 'Thanh kiếm tập luyện thô sơ với vài vết mẻ nhỏ trên lưỡi thép.'
      },
      {
        id: 'c2',
        name: 'Đoản Kiếm Tân Binh',
        rarity: 'common',
        atk: 24,
        spd: '1.3',
        value: 25,
        bladeColor: '#cbd5e1',
        edgeColor: '#f1f5f9',
        hiltColor: '#57534e',
        guardStyle: 'straight',
        bladeStyle: 'short',
        aura: false,
        lore: 'Vũ khí tiêu chuẩn được phát cho lính gác cổng thành mới nhập ngũ.'
      },
      {
        id: 'c3',
        name: 'Kiếm Đồng Gỉ',
        rarity: 'common',
        atk: 21,
        spd: '1.1',
        value: 22,
        bladeColor: '#b45309',
        edgeColor: '#d97706',
        hiltColor: '#451a03',
        guardStyle: 'curved',
        bladeStyle: 'broad',
        aura: false,
        lore: 'Được đúc từ đồng cũ, tuy nhuốm màu thời gian nhưng vẫn đủ sức tự vệ.'
      },

      // --- 2. ÍT GẶP (UNCOMMON) ---
      {
        id: 'u1',
        name: 'Kiếm Chiến Binh',
        rarity: 'uncommon',
        atk: 45,
        spd: '1.2',
        value: 55,
        bladeColor: '#e2e8f0',
        edgeColor: '#38bdf8',
        hiltColor: '#1e3a8a',
        guardStyle: 'winged',
        bladeStyle: 'broad',
        aura: false,
        lore: 'Thanh trường kiếm cân bằng hoàn hảo dành cho những lính đánh thuê dày dạn.'
      },
      {
        id: 'u2',
        name: 'Trường Kiếm Bạc Mờ',
        rarity: 'uncommon',
        atk: 52,
        spd: '1.4',
        value: 65,
        bladeColor: '#cbd5e1',
        edgeColor: '#a7f3d0',
        hiltColor: '#065f46',
        guardStyle: 'straight',
        bladeStyle: 'slender',
        aura: false,
        lore: 'Lưỡi kiếm pha bạc mỏng giúp chém xuyên qua lớp giáp da một cách gọn gàng.'
      },
      {
        id: 'u3',
        name: 'Kiếm Lửa Nhỏ',
        rarity: 'uncommon',
        atk: 58,
        spd: '1.2',
        value: 70,
        bladeColor: '#ea580c',
        edgeColor: '#fde047',
        hiltColor: '#7f1d1d',
        guardStyle: 'curved',
        bladeStyle: 'flame',
        aura: true,
        lore: 'Lưỡi đồng được tôi qua than hồng vĩnh cửu, luôn tỏa hơi ấm rực cháy.'
      },

      // --- 3. HIẾM (RARE) ---
      {
        id: 'r1',
        name: 'Hoàng Kim Kiếm',
        rarity: 'rare',
        atk: 95,
        spd: '1.3',
        value: 140,
        bladeColor: '#facc15',
        edgeColor: '#fef08a',
        hiltColor: '#991b1b',
        guardStyle: 'royal',
        bladeStyle: 'broad',
        aura: true,
        lore: 'Biểu tượng quyền uy của hoàng tộc, sáng lóa dưới ánh mặt trời chiến trường.'
      },
      {
        id: 'r2',
        name: 'Kiếm Bão Tố',
        rarity: 'rare',
        atk: 105,
        spd: '1.6',
        value: 155,
        bladeColor: '#38bdf8',
        edgeColor: '#e0f2fe',
        hiltColor: '#1e293b',
        guardStyle: 'winged',
        bladeStyle: 'slender',
        aura: true,
        lore: 'Mỗi nhát vung kiếm tạo ra luồng gió xoáy xé toạc không khí.'
      },
      {
        id: 'r3',
        name: 'Thanh Kiếm Rừng Xanh',
        rarity: 'rare',
        atk: 98,
        spd: '1.5',
        value: 145,
        bladeColor: '#22c55e',
        edgeColor: '#bbf7d0',
        hiltColor: '#713f12',
        guardStyle: 'leaf',
        bladeStyle: 'flame',
        aura: true,
        lore: 'Được chúc phúc bởi tinh linh cổ thụ, lưỡi kiếm mang sinh khí bất tận.'
      },

      // --- 4. SỬ THI (EPIC) ---
      {
        id: 'e1',
        name: 'Mithril Quang Kiếm',
        rarity: 'epic',
        atk: 185,
        spd: '1.8',
        value: 310,
        bladeColor: '#34d399',
        edgeColor: '#ecfdf5',
        hiltColor: '#0f766e',
        guardStyle: 'royal',
        bladeStyle: 'slender',
        aura: true,
        lore: 'Đúc từ bạc Mithril thuần khiết, phát ra ánh sáng ngọc lục bảo xua tan bóng tối.'
      },
      {
        id: 'e2',
        name: 'Kiếm Băng Giá Vĩnh Cửu',
        rarity: 'epic',
        atk: 195,
        spd: '1.5',
        value: 330,
        bladeColor: '#67e8f9',
        edgeColor: '#ffffff',
        hiltColor: '#1d4ed8',
        guardStyle: 'winged',
        bladeStyle: 'crystal',
        aura: true,
        lore: 'Kết tinh từ băng ngàn năm đỉnh phương Bắc, đóng băng mọi vật chạm phải.'
      },
      {
        id: 'e3',
        name: 'Huyết Long Kiếm',
        rarity: 'epic',
        atk: 215,
        spd: '1.4',
        value: 350,
        bladeColor: '#ef4444',
        edgeColor: '#fca5a5',
        hiltColor: '#18181b',
        guardStyle: 'dragon',
        bladeStyle: 'flame',
        aura: true,
        lore: 'Tương truyền được tôi luyện trong ngọn lửa của Hỏa Long cổ đại.'
      },

      // --- 5. HUYỀN THOẠI (LEGENDARY) ---
      {
        id: 'l1',
        name: 'Excalibur Ánh Dương',
        rarity: 'legendary',
        atk: 380,
        spd: '1.9',
        value: 750,
        bladeColor: '#fde047',
        edgeColor: '#ffffff',
        hiltColor: '#ca8a04',
        guardStyle: 'royal',
        bladeStyle: 'greatsword',
        aura: true,
        lore: 'Thánh kiếm của bậc đế vương huyền thoại, triệu hồi cột sáng mặt trời trừng phạt tà ác.'
      },
      {
        id: 'l2',
        name: 'Thiên Thạch Trảm Thần Kiếm',
        rarity: 'legendary',
        atk: 430,
        spd: '1.7',
        value: 850,
        bladeColor: '#c084fc',
        edgeColor: '#f3e8ff',
        hiltColor: '#4c1d95',
        guardStyle: 'dragon',
        bladeStyle: 'greatsword',
        aura: true,
        lore: 'Rèn từ lõi thiên thạch sao băng, mang trọng lực vũ trụ đủ sức chém đôi ngọn núi.'
      },
      {
        id: 'l3',
        name: 'Kiếm Hư Không Tinh Tú',
        rarity: 'legendary',
        atk: 410,
        spd: '2.1',
        value: 820,
        bladeColor: '#818cf8',
        edgeColor: '#f0abfc',
        hiltColor: '#09090b',
        guardStyle: 'winged',
        bladeStyle: 'crystal',
        aura: true,
        lore: 'Lưỡi kiếm phản chiếu dải ngân hà sâu thẳm, cắt đứt cả không gian và thời gian.'
      },
      {
        id: 'l4',
        name: 'Ma Kiếm Ác Nhãn Địa Ngục',
        rarity: 'legendary',
        atk: 495,
        spd: '1.8',
        value: 999,
        bladeColor: '#7f1d1d',
        edgeColor: '#ef4444',
        hiltColor: '#18181b',
        guardStyle: 'demon_wings',
        bladeStyle: 'colossal_demon',
        aura: true,
        lore: 'Thanh đại kiếm đồ sộ với đôi cánh quỷ nhỏ ở chuôi và con mắt ác quỷ sống động ở giữa, do chính Chúa Quỷ bước lên từ địa ngục trao tặng.'
      }
    ];

    /* =========================================================================
       2. TRẠNG THÁI TRÒ CHƠI & LƯU TRỮ LOCALSTORAGE
       ========================================================================= */

    const STORAGE_KEY = 'legendary_forge_save_v1';

    const DEFAULT_STATE = {
      gold: 150,
      materials: {
        iron: 6,
        bronze: 4,
        gold: 2,
        mithril: 1,
        starfall: 0
      },
      slots: [null, null, null],
      inventory: [], // Mảng các object { uid, swordId, forgedAt }
      unlockedCodex: [], // Mảng các swordId đã từng rèn được
      soundEnabled: true,
      mineCooldownUntil: 0
    };

    let gameState = loadGame();
    let isForging = false;
    let currentRightTab = 'inventory';

    function loadGame() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return JSON.parse(JSON.stringify(DEFAULT_STATE));
        const parsed = JSON.parse(raw);
        return {
          ...JSON.parse(JSON.stringify(DEFAULT_STATE)),
          ...parsed,
          materials: { ...DEFAULT_STATE.materials, ...(parsed.materials || {}) },
          slots: Array.isArray(parsed.slots) && parsed.slots.length === 3 ? parsed.slots : [null, null, null]
        };
      } catch (e) {
        return JSON.parse(JSON.stringify(DEFAULT_STATE));
      }
    }

    function saveGame() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(gameState));
      } catch (e) {
        console.warn('Không thể lưu dữ liệu trình duyệt:', e);
      }
    }

    /* =========================================================================
       3. HỆ THỐNG ÂM THANH TỔNG HỢP (WEB AUDIO API - KHÔNG CẦN FILE NGOÀI)
       ========================================================================= */

    let audioCtx = null;

    function getAudioContext() {
      if (!audioCtx) {
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        if (AudioContext) audioCtx = new AudioContext();
      }
      if (audioCtx && audioCtx.state === 'suspended') {
        audioCtx.resume();
      }
      return audioCtx;
    }

    function playSound(type) {
      if (!gameState.soundEnabled) return;
      const ctx = getAudioContext();
      if (!ctx) return;

      const now = ctx.currentTime;

      if (type === 'click') {
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(520, now);
        osc.frequency.exponentialRampToValueAtTime(220, now + 0.06);
        gain.gain.setValueAtTime(0.12, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.06);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(now);
        osc.stop(now + 0.06);
      } else if (type === 'hammer') {
        // Tiếng búa đập đe kim loại
        const osc1 = ctx.createOscillator();
        const osc2 = ctx.createOscillator();
        const gain = ctx.createGain();
        osc1.type = 'sine';
        osc2.type = 'triangle';
        osc1.frequency.setValueAtTime(980, now);
        osc1.frequency.exponentialRampToValueAtTime(340, now + 0.22);
        osc2.frequency.setValueAtTime(1480, now);
        osc2.frequency.exponentialRampToValueAtTime(520, now + 0.18);

        gain.gain.setValueAtTime(0.22, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.25);

        osc1.connect(gain);
        osc2.connect(gain);
        gain.connect(ctx.destination);
        osc1.start(now);
        osc2.start(now);
        osc1.stop(now + 0.25);
        osc2.stop(now + 0.25);
      } else if (type === 'success') {
        // Tiếng leng keng hoàn thành kiếm
        const notes = [523.25, 659.25, 783.99, 1046.5];
        notes.forEach((freq, idx) => {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'sine';
          osc.frequency.setValueAtTime(freq, now + idx * 0.07);
          gain.gain.setValueAtTime(0.15, now + idx * 0.07);
          gain.gain.exponentialRampToValueAtTime(0.001, now + idx * 0.07 + 0.35);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(now + idx * 0.07);
          osc.stop(now + idx * 0.07 + 0.35);
        });
      } else if (type === 'legendary') {
        // Hợp âm hào quang huyền thoại
        const notes = [440, 554.37, 659.25, 880, 1108.73, 1318.5];
        notes.forEach((freq, idx) => {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(freq, now + idx * 0.06);
          gain.gain.setValueAtTime(0.18, now + idx * 0.06);
          gain.gain.exponentialRampToValueAtTime(0.001, now + idx * 0.06 + 0.65);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(now + idx * 0.06);
          osc.stop(now + idx * 0.06 + 0.65);
        });
      } else if (type === 'coin') {
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(1100, now);
        osc.frequency.setValueAtTime(1480, now + 0.06);
        gain.gain.setValueAtTime(0.14, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.2);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(now);
        osc.stop(now + 0.2);
      } else if (type === 'meteor_whoosh') {
        // Tiếng rít gió tần số cao hạ dần khi sao băng lao xuống
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(1450, now);
        osc.frequency.exponentialRampToValueAtTime(160, now + 1.45);
        gain.gain.setValueAtTime(0.01, now);
        gain.gain.linearRampToValueAtTime(0.22, now + 0.55);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 1.5);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(now);
        osc.stop(now + 1.5);
      } else if (type === 'meteor_impact') {
        // Tiếng nổ trầm vang dội + nhiễu trắng khi thiên thạch chạm đất
        const osc = ctx.createOscillator();
        const subGain = ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(135, now);
        osc.frequency.exponentialRampToValueAtTime(28, now + 1.1);
        subGain.gain.setValueAtTime(0.45, now);
        subGain.gain.exponentialRampToValueAtTime(0.001, now + 1.15);
        osc.connect(subGain);
        subGain.connect(ctx.destination);
        osc.start(now);
        osc.stop(now + 1.15);

        // Tiếng đất đá vỡ rền vang (white noise filtered)
        const bufferSize = ctx.sampleRate * 0.9;
        const noiseBuffer = ctx.createBuffer(1, bufferSize, ctx.sampleRate);
        const output = noiseBuffer.getChannelData(0);
        for (let i = 0; i < bufferSize; i++) {
          output[i] = (Math.random() * 2 - 1) * Math.exp(-i / (ctx.sampleRate * 0.28));
        }
        const whiteNoise = ctx.createBufferSource();
        whiteNoise.buffer = noiseBuffer;
        const filter = ctx.createBiquadFilter();
        filter.type = 'lowpass';
        filter.frequency.setValueAtTime(420, now);
        const noiseGain = ctx.createGain();
        noiseGain.gain.setValueAtTime(0.32, now);
        noiseGain.gain.exponentialRampToValueAtTime(0.001, now + 0.9);
        whiteNoise.connect(filter);
        filter.connect(noiseGain);
        noiseGain.connect(ctx.destination);
        whiteNoise.start(now);
      } else if (type === 'footstep') {
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(140, now);
        osc.frequency.exponentialRampToValueAtTime(55, now + 0.05);
        gain.gain.setValueAtTime(0.08, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.05);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(now);
        osc.stop(now + 0.05);
      } else if (type === 'hell_portal') {
        // Tiếng gầm trầm từ vực sâu địa ngục + hợp âm u ám
        const freqs = [55, 82.41, 116.54];
        freqs.forEach((f, idx) => {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = idx === 0 ? 'sawtooth' : 'triangle';
          osc.frequency.setValueAtTime(f * 1.15, now);
          osc.frequency.exponentialRampToValueAtTime(f * 0.75, now + 1.6);
          gain.gain.setValueAtTime(0.01, now);
          gain.gain.linearRampToValueAtTime(0.18, now + 0.35);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 1.65);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(now);
          osc.stop(now + 1.65);
        });
      }
    }

    function toggleSound() {
      gameState.soundEnabled = !gameState.soundEnabled;
      saveGame();
      updateSoundButton();
      if (gameState.soundEnabled) playSound('click');
    }

    function updateSoundButton() {
      document.getElementById('sound-icon').textContent = gameState.soundEnabled ? '🔊' : '🔇';
    }

    /* =========================================================================
       4. HỆ THỐNG TẠO HÌNH MINH HỌA SVG (KHOÁNG THẠCH & 15 THANH KIẾM)
       ========================================================================= */

    function renderOreSVG(mat, size = 36) {
      return `
        <svg width="${size}" height="${size}" viewBox="0 0 48 48" fill="none">
          <defs>
            <radialGradient id="grad-${mat.id}" cx="35%" cy="30%" r="70%">
              <stop offset="0%" stop-color="#ffffff" stop-opacity="0.85"/>
              <stop offset="40%" stop-color="${mat.colorHex}"/>
              <stop offset="100%" stop-color="#1c1917"/>
            </radialGradient>
          </defs>
          <!-- Khối đá nền -->
          <polygon points="10,36 6,22 18,10 34,11 42,24 36,38 20,41" fill="#292524" stroke="#57534e" stroke-width="2"/>
          <!-- Tinh thể khoáng chất -->
          <polygon points="16,32 13,20 22,12 32,16 35,28 25,35" fill="url(#grad-${mat.id})" stroke="${mat.colorHex}" stroke-width="1.5"/>
          <polygon points="24,14 31,18 27,26 20,22" fill="#ffffff" opacity="0.35"/>
          ${mat.id === 'starfall' || mat.id === 'mithril' ? `<circle cx="29" cy="15" r="2" fill="#fff"/>` : ''}
        </svg>
      `;
    }

    function renderSwordSVG(sword, isSilhouette = false, size = 96) {
      const uid = `${sword.id}-${Math.random().toString(36).substring(2, 7)}`;
      const bladeFill = isSilhouette ? '#1c1917' : `url(#blade-${uid})`;
      const edgeStroke = isSilhouette ? '#292524' : sword.edgeColor;
      const hiltFill = isSilhouette ? '#1c1917' : sword.hiltColor;
      const guardFill = isSilhouette ? '#292524' : sword.edgeColor;

      // Hình dáng lưỡi kiếm
      let bladePath = '';
      if (sword.bladeStyle === 'short') {
        bladePath = 'M45 58 L45 24 L50 14 L55 24 L55 58 Z';
      } else if (sword.bladeStyle === 'chipped') {
        bladePath = 'M44 58 L44 36 L47 34 L44 31 L45 20 L50 10 L55 20 L55 43 L52 45 L55 47 L56 58 Z';
      } else if (sword.bladeStyle === 'slender') {
        bladePath = 'M46.5 58 L47 18 L50 7 L53 18 L53.5 58 Z';
      } else if (sword.bladeStyle === 'flame') {
        bladePath = 'M45 58 Q42 48 46 40 Q49 32 45 24 Q47 16 50 8 Q53 16 55 24 Q51 32 54 40 Q58 48 55 58 Z';
      } else if (sword.bladeStyle === 'crystal') {
        bladePath = 'M45 58 L43 44 L46 22 L50 7 L54 22 L57 44 L55 58 Z';
      } else if (sword.bladeStyle === 'greatsword') {
        bladePath = 'M42 58 L43 18 L50 6 L57 18 L58 58 Z';
      } else if (sword.bladeStyle === 'colossal_demon') {
        // Thân đại kiếm đồ sộ, bản rộng uy lực với ngạnh quỷ hai bên
        bladePath = 'M37 58 L35 42 L39 38 L37 18 L50 4 L63 18 L61 38 L65 42 L63 58 Z';
      } else {
        // broad
        bladePath = 'M44 58 L45 19 L50 9 L55 19 L56 58 Z';
      }

      // Hình dáng chắn tay (Guard)
      let guardPath = '';
      if (sword.guardStyle === 'winged') {
        guardPath = 'M30 55 Q40 62 50 58 Q60 62 70 55 L65 62 L35 62 Z';
      } else if (sword.guardStyle === 'curved') {
        guardPath = 'M33 54 Q50 64 67 54 L65 60 Q50 67 35 60 Z';
      } else if (sword.guardStyle === 'royal') {
        guardPath = 'M31 56 L42 54 L50 52 L58 54 L69 56 L64 62 L36 62 Z';
      } else if (sword.guardStyle === 'dragon') {
        guardPath = 'M28 52 L40 57 L50 54 L60 57 L72 52 L66 63 L34 63 Z';
      } else if (sword.guardStyle === 'leaf') {
        guardPath = 'M32 58 Q41 51 50 57 Q59 51 68 58 Q59 64 50 60 Q41 64 32 58 Z';
      } else if (sword.guardStyle === 'demon_wings') {
        // Đôi cánh quỷ nhỏ xòe hai bên chuôi kiếm
        guardPath = 'M20 49 Q29 45 38 54 L50 52 L62 54 Q71 45 80 49 Q74 56 68 56 Q72 60 66 62 L57 61 L50 63 L43 61 L34 62 Q28 60 32 56 Q26 56 20 49 Z';
      } else {
        guardPath = 'M35 56 H65 V62 H35 Z';
      }

      const isDemonEyeSword = sword.id === 'l4';

      return `
        <svg width="${size}" height="${size}" viewBox="0 0 100 100" fill="none" class="overflow-visible">
          <defs>
            <linearGradient id="blade-${uid}" x1="0%" y1="0%" x2="100%" y2="0%">
              <stop offset="0%" stop-color="${sword.bladeColor}"/>
              <stop offset="50%" stop-color="${sword.edgeColor}"/>
              <stop offset="100%" stop-color="${sword.bladeColor}"/>
            </linearGradient>
            ${!isSilhouette && sword.aura ? `
              <filter id="glow-${uid}" x="-30%" y="-30%" width="160%" height="160%">
                <feGaussianBlur stdDeviation="3.5" result="blur"/>
                <feMerge>
                  <feMergeNode in="blur"/>
                  <feMergeNode in="SourceGraphic"/>
                </feMerge>
              </filter>
            ` : ''}
          </defs>

          <g transform="rotate(35 50 50)" ${!isSilhouette && sword.aura ? `filter="url(#glow-${uid})"` : ''}>
            <!-- Lưỡi kiếm -->
            <path d="${bladePath}" fill="${bladeFill}" stroke="${edgeStroke}" stroke-width="${isDemonEyeSword ? '2.2' : '1.6'}" stroke-linejoin="round"/>
            <!-- Rãnh sống kiếm -->
            ${!isSilhouette ? `<line x1="50" y1="16" x2="50" y2="56" stroke="#ffffff" stroke-opacity="0.55" stroke-width="1.3"/>` : ''}
            <!-- Chắn tay (và đôi cánh quỷ nhỏ ở chuôi kiếm) -->
            <path d="${guardPath}" fill="${isDemonEyeSword && !isSilhouette ? '#991b1b' : guardFill}" stroke="${isSilhouette ? '#292524' : (isDemonEyeSword ? '#fca5a5' : '#1c1917')}" stroke-width="1.3"/>
            ${isDemonEyeSword ? `
              <!-- Con mắt ác quỷ rực lửa ở giữa chuôi & thân kiếm -->
              <ellipse cx="50" cy="54" rx="7.5" ry="5" fill="${isSilhouette ? '#1c1917' : '#fef08a'}" stroke="${isSilhouette ? '#292524' : '#ef4444'}" stroke-width="1.8"/>
              <ellipse cx="50" cy="54" rx="2.3" ry="4.4" fill="${isSilhouette ? '#292524' : '#991b1b'}"/>
              ${!isSilhouette ? `<circle cx="48.5" cy="52.5" r="1.1" fill="#ffffff"/>` : ''}
            ` : ''}
            <!-- Chuôi cầm -->
            <rect x="${isDemonEyeSword ? '46' : '47'}" y="62" width="${isDemonEyeSword ? '8' : '6'}" height="19" rx="2" fill="${hiltFill}" stroke="${isSilhouette ? '#292524' : '#44403c'}" stroke-width="1.2"/>
            <!-- Đốc kiếm (Pommel) -->
            <circle cx="50" cy="84" r="${isDemonEyeSword ? '5.5' : '4.5'}" fill="${guardFill}"/>
          </g>
        </svg>
      `;
    }

    /* =========================================================================
       5. LOGIC TÍNH TOÁN TỈ LỆ RÈN KIẾM THEO ĐIỂM CHẤT LƯỢNG NGUYÊN LIỆU
       ========================================================================= */

    /**
     * Tính toán điểm tinh luyện & tỉ lệ % ra từng bậc kiếm dựa trên 1..3 nguyên liệu
     * Điểm tối thiểu (1 Sắt Thô) = 10
     * Điểm tối đa (3 Thiên Thạch Sao Băng) = 360
     */
    function calculateForgeOdds(selectedSlots) {
      const activeIds = selectedSlots.filter(Boolean);
      if (activeIds.length === 0) {
        return {
          totalScore: 0,
          weights: { common: 0, uncommon: 0, rare: 0, epic: 0, legendary: 0 }
        };
      }

      let totalScore = 0;
      activeIds.forEach(id => {
        const mat = MATERIALS.find(m => m.id === id);
        if (mat) totalScore += mat.quality;
      });

      // Bonus nhẹ khi dùng đủ cả 3 ô nguyên liệu (kích thích rèn đủ 3 nguyên liệu)
      if (activeIds.length === 3) {
        totalScore = Math.round(totalScore * 1.05);
      }

      // Tính trọng số mượt theo điểm tinh luyện (10 -> 378)
      let wCommon = Math.max(2, 115 - totalScore * 0.65);
      let wUncommon = Math.max(5, 85 - Math.abs(totalScore - 65) * 0.42);
      let wRare = totalScore < 25 ? 2 : Math.max(6, 85 - Math.abs(totalScore - 140) * 0.36);
      let wEpic = totalScore < 60 ? 0 : Math.min(95, (totalScore - 55) * 0.48);
      let wLegendary = totalScore < 130 ? 0 : Math.min(115, Math.pow((totalScore - 125) / 22, 1.85) * 5.5);

      // Nếu bỏ toàn bộ 3 Thiên Thạch Sao Băng (378đ), tỉ lệ Huyền thoại cực cao (~75%+)
      const sum = wCommon + wUncommon + wRare + wEpic + wLegendary;
      const weights = {
        common: Number(((wCommon / sum) * 100).toFixed(1)),
        uncommon: Number(((wUncommon / sum) * 100).toFixed(1)),
        rare: Number(((wRare / sum) * 100).toFixed(1)),
        epic: Number(((wEpic / sum) * 100).toFixed(1)),
        legendary: Number(((wLegendary / sum) * 100).toFixed(1))
      };

      // Chuẩn hóa tổng đúng 100.0%
      const diff = Number((100 - (weights.common + weights.uncommon + weights.rare + weights.epic + weights.legendary)).toFixed(1));
      const maxKey = Object.keys(weights).reduce((a, b) => weights[a] > weights[b] ? a : b);
      weights[maxKey] = Number((weights[maxKey] + diff).toFixed(1));

      return { totalScore, weights };
    }

    function rollSwordFromOdds(weights) {
      const rand = Math.random() * 100;
      let cumulative = 0;
      let chosenRarity = 'common';

      for (const key of ['common', 'uncommon', 'rare', 'epic', 'legendary']) {
        cumulative += weights[key];
        if (rand <= cumulative) {
          chosenRarity = key;
          break;
        }
      }

      const pool = SWORDS.filter(s => s.rarity === chosenRarity);
      return pool[Math.floor(Math.random() * pool.length)];
    }

    /* =========================================================================
       6. TƯƠNG TÁC NGƯỜI CHƠI: THÊM/BỚT NGUYÊN LIỆU, KHAI THÁC, MUA SẮM, RÈN
       ========================================================================= */

    function addMaterialToSlot(matId) {
      if (isForging) return;
      const currentCount = gameState.materials[matId] || 0;
      if (currentCount <= 0) {
        showToast('Bạn đã hết nguyên liệu này! Hãy khai thác hoặc mua thêm.', 'error');
        return;
      }

      const emptyIndex = gameState.slots.findIndex(s => s === null);
      if (emptyIndex === -1) {
        showToast('Lò rèn đã đầy 3 ô nguyên liệu!', 'warning');
        return;
      }

      gameState.materials[matId]--;
      gameState.slots[emptyIndex] = matId;
      playSound('click');
      saveGame();
      renderAll();
    }

    function removeSlot(index) {
      if (isForging) return;
      const matId = gameState.slots[index];
      if (!matId) return;

      gameState.materials[matId] = (gameState.materials[matId] || 0) + 1;
      gameState.slots[index] = null;
      playSound('click');
      saveGame();
      renderAll();
    }

    function clearForgeSlots() {
      if (isForging) return;
      let changed = false;
      gameState.slots.forEach((matId, idx) => {
        if (matId) {
          gameState.materials[matId] = (gameState.materials[matId] || 0) + 1;
          gameState.slots[idx] = null;
          changed = true;
        }
      });
      if (changed) {
        playSound('click');
        saveGame();
        renderAll();
      }
    }

    // Khai thác quặng ngẫu nhiên (Cooldown 2.5 giây)
    function mineResources() {
      const now = Date.now();
      if (now < gameState.mineCooldownUntil) return;

      gameState.mineCooldownUntil = now + 2500;
      playSound('hammer');

      // Đào được 2 đến 3 khoáng thạch ngẫu nhiên theo trọng số mineWeight
      const dropCount = Math.random() < 0.45 ? 3 : 2;
      const gained = {};
      let foundStarfall = false;

      const totalWeight = MATERIALS.reduce((acc, m) => acc + m.mineWeight, 0);

      for (let i = 0; i < dropCount; i++) {
        let r = Math.random() * totalWeight;
        for (const mat of MATERIALS) {
          r -= mat.mineWeight;
          if (r <= 0) {
            if (mat.id === 'starfall') {
              // Thiên Thạch Sao Băng sẽ được nhặt trực tiếp trong Sự kiện Điện ảnh!
              foundStarfall = true;
            } else {
              gameState.materials[mat.id] = (gameState.materials[mat.id] || 0) + 1;
              gained[mat.name] = (gained[mat.name] || 0) + 1;
            }
            break;
          }
        }
      }

      const regularItems = Object.entries(gained);
      if (regularItems.length > 0) {
        const summary = regularItems.map(([name, qty]) => `+${qty} ${name}`).join(', ');
        showToast(`⛏️ Khai thác được: ${summary}`, 'success');
      }

      saveGame();
      renderAll();

      // Nếu trúng Thiên Thạch Sao Băng -> Kích hoạt chuỗi sự kiện Sao Băng Rơi!
      if (foundStarfall) {
        setTimeout(() => {
          startMeteorCinematicEvent();
        }, 350);
      }
    }

    // Hiệu ứng bắn tia lửa khi đập búa lên đe
    function spawnSparks() {
      const anchor = document.getElementById('sparks-anchor');
      if (!anchor) return;
      for (let i = 0; i < 12; i++) {
        const spark = document.createElement('div');
        spark.className = 'spark-particle';
        const angle = (Math.random() * Math.PI) + Math.PI;
        const dist = 35 + Math.random() * 65;
        spark.style.setProperty('--tx', `${Math.cos(angle) * dist}px`);
        spark.style.setProperty('--ty', `${Math.sin(angle) * dist - 10}px`);
        spark.style.backgroundColor = Math.random() < 0.5 ? '#fb923c' : '#fef08a';
        anchor.appendChild(spark);
        setTimeout(() => spark.remove(), 650);
      }
    }

    // Mua nguyên liệu tại Thương Nhân
    function buyMaterial(matId) {
      const mat = MATERIALS.find(m => m.id === matId);
      if (!mat) return;

      if (gameState.gold < mat.price) {
        showToast(`Không đủ Vàng! Cần ${mat.price} 🪙 để mua ${mat.name}.`, 'error');
        return;
      }

      gameState.gold -= mat.price;
      gameState.materials[matId] = (gameState.materials[matId] || 0) + 1;
      playSound('coin');
      showToast(`Đã mua +1 ${mat.name} (-${mat.price} 🪙)`, 'info');
      saveGame();
      renderAll();
    }

    // Bắt đầu quá trình rèn kiếm với hoạt ảnh búa đập & tia lửa
    function startForging() {
      if (isForging) return;
      const activeCount = gameState.slots.filter(Boolean).length;
      if (activeCount === 0) return;

      isForging = true;
      const { weights } = calculateForgeOdds(gameState.slots);
      const forgedSword = rollSwordFromOdds(weights);

      // UI trạng thái đang rèn
      const btnForge = document.getElementById('btn-forge');
      const hammer = document.getElementById('forge-hammer');
      const anvil = document.getElementById('forge-anvil');
      const statusText = document.getElementById('forge-status-text');
      const progressWrap = document.getElementById('forging-progress-wrap');
      const progressBar = document.getElementById('forging-progress-bar');
      const progressPercent = document.getElementById('forging-percent');

      btnForge.disabled = true;
      hammer.classList.add('animate-hammer');
      anvil.classList.add('animate-anvil');
      statusText.textContent = '🔥 Lửa thần đang rực cháy! Đang tạo hình lưỡi kiếm...';
      statusText.className = 'text-xs text-orange-300 font-semibold mt-1';
      progressWrap.classList.remove('hidden');

      let elapsed = 0;
      const duration = 1600;
      const step = 50;
      let strikeTick = 0;

      playSound('hammer');
      spawnSparks();

      const timer = setInterval(() => {
        elapsed += step;
        strikeTick += step;

        if (strikeTick >= 400) {
          strikeTick = 0;
          playSound('hammer');
          spawnSparks();
        }

        const pct = Math.min(100, Math.round((elapsed / duration) * 100));
        progressBar.style.width = `${pct}%`;
        progressPercent.textContent = `${pct}%`;

        if (elapsed >= duration) {
          clearInterval(timer);
          finishForging(forgedSword);
        }
      }, step);
    }

    function finishForging(sword) {
      isForging = false;

      // Dọn dẹp hoạt ảnh
      document.getElementById('forge-hammer').classList.remove('animate-hammer');
      document.getElementById('forge-anvil').classList.remove('animate-anvil');
      document.getElementById('forge-status-text').textContent = 'Chọn tối đa 3 nguyên liệu để bắt đầu rèn';
      document.getElementById('forge-status-text').className = 'text-xs text-stone-400 mt-1';
      document.getElementById('forging-progress-wrap').classList.add('hidden');
      document.getElementById('forging-progress-bar').style.width = '0%';

      // Tiêu thụ nguyên liệu trong 3 ô
      gameState.slots = [null, null, null];

      // Thêm kiếm vào kho
      const newItem = {
        uid: Date.now().toString(36) + Math.random().toString(36).substring(2, 6),
        swordId: sword.id,
        forgedAt: Date.now()
      };
      gameState.inventory.unshift(newItem);

      // Kiểm tra mở khóa mới trong Bộ Sưu Tập
      const isNewDiscovery = !gameState.unlockedCodex.includes(sword.id);
      if (isNewDiscovery) {
        gameState.unlockedCodex.push(sword.id);
      }

      if (sword.rarity === 'legendary' || sword.rarity === 'epic') {
        playSound('legendary');
      } else {
        playSound('success');
      }

      saveGame();
      renderAll();

      // Nếu rèn ra Ma Kiếm Ác Nhãn Địa Ngục (l4) -> Kích hoạt hoạt cảnh Ma Vương từ địa ngục bước lên trao kiếm!
      if (sword.id === 'l4') {
        startDemonSwordCinematic(sword, isNewDiscovery, newItem.uid);
      } else {
        openSwordModal(sword, isNewDiscovery, newItem.uid);
      }
    }

    // Bán kiếm lấy Vàng
    function sellSwordByUid(uid, closeModalAfter = false) {
      const idx = gameState.inventory.findIndex(item => item.uid === uid);
      if (idx === -1) return;

      const item = gameState.inventory[idx];
      const sword = SWORDS.find(s => s.id === item.swordId);
      if (!sword) return;

      gameState.inventory.splice(idx, 1);
      gameState.gold += sword.value;
      playSound('coin');
      showToast(`Đã bán ${sword.name} nhận +${sword.value} 🪙`, 'info');

      saveGame();
      renderAll();
      if (closeModalAfter) closeSwordModal();
    }

    function sellAllCommonUncommon() {
      let earned = 0;
      let soldCount = 0;
      gameState.inventory = gameState.inventory.filter(item => {
        const sword = SWORDS.find(s => s.id === item.swordId);
        if (sword && sword.rarity === 'common') {
          earned += sword.value;
          soldCount++;
          return false;
        }
        return true;
      });

      if (soldCount === 0) {
        showToast('Không có kiếm Phổ thông nào trong kho để bán nhanh.', 'warning');
        return;
      }

      gameState.gold += earned;
      playSound('coin');
      showToast(`Đã bán ${soldCount} kiếm Phổ thông (+${earned} 🪙)`, 'success');
      saveGame();
      renderAll();
    }

    /* =========================================================================
       7. HIỂN THỊ GIAO DIỆN (RENDER UI)
       ========================================================================= */

    function renderAll() {
      document.getElementById('gold-display').textContent = gameState.gold.toLocaleString('vi-VN');
      document.getElementById('codex-counter-top').textContent = `${gameState.unlockedCodex.length} / ${SWORDS.length}`;
      document.getElementById('inv-count').textContent = gameState.inventory.length;
      document.getElementById('codex-count').textContent = gameState.unlockedCodex.length;

      renderMaterialsList();
      renderShopList();
      renderForgeSlotsAndOdds();
      renderInventory();
      renderCodex();
      updateSoundButton();
    }

    function renderMaterialsList() {
      const container = document.getElementById('materials-list');
      container.innerHTML = MATERIALS.map(mat => {
        const count = gameState.materials[mat.id] || 0;
        const rarityInfo = RARITY_CONFIG[mat.rarity];
        const disabled = count <= 0;

        return `
          <div onclick="${disabled ? '' : `addMaterialToSlot('${mat.id}')`}"
            class="group flex items-center justify-between p-2.5 rounded-xl border transition select-none ${
              disabled
                ? 'bg-stone-950/50 border-stone-800/70 opacity-50 cursor-not-allowed'
                : 'bg-stone-950/90 border-stone-800 hover:border-orange-500/60 hover:bg-stone-800/70 cursor-pointer active:scale-[0.99]'
            }">
            <div class="flex items-center gap-3 min-w-0">
              <div class="w-11 h-11 rounded-xl bg-stone-900 border border-stone-800 flex items-center justify-center shrink-0">
                ${renderOreSVG(mat, 36)}
              </div>
              <div class="min-w-0">
                <div class="flex items-center gap-1.5 flex-wrap">
                  <span class="font-semibold text-sm text-stone-100 truncate">${mat.name}</span>
                  <span class="text-[10px] px-1.5 py-0.5 rounded font-medium ${rarityInfo.bgBadge}">
                    ${rarityInfo.name}
                  </span>
                </div>
                <div class="text-[11px] text-stone-400 mt-0.5">
                  Chất lượng: <span class="text-amber-300 font-semibold">+${mat.quality}đ</span>
                </div>
              </div>
            </div>

            <div class="flex items-center gap-2 shrink-0 ml-2">
              <span class="px-2.5 py-1 rounded-lg bg-stone-900 border border-stone-700 text-xs font-bold ${count > 0 ? 'text-white' : 'text-stone-500'}">
                x${count}
              </span>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderShopList() {
      const container = document.getElementById('shop-list');
      container.innerHTML = MATERIALS.map(mat => {
        const canAfford = gameState.gold >= mat.price;
        const rarityInfo = RARITY_CONFIG[mat.rarity];
        return `
          <div class="flex items-center justify-between p-2 rounded-xl bg-stone-950/80 border border-stone-800/90">
            <div class="flex items-center gap-2 min-w-0">
              <div class="w-8 h-8 shrink-0 flex items-center justify-center">
                ${renderOreSVG(mat, 28)}
              </div>
              <div class="min-w-0">
                <div class="text-xs font-semibold text-stone-200 truncate">${mat.name}</div>
                <div class="text-[10px]" style="color:${rarityInfo.color}">${rarityInfo.name} (+${mat.quality}đ)</div>
              </div>
            </div>
            <button onclick="buyMaterial('${mat.id}')"
              class="px-2.5 py-1.5 rounded-lg text-xs font-bold transition shrink-0 ${
                canAfford
                  ? 'bg-amber-500/20 hover:bg-amber-500/30 text-amber-300 border border-amber-500/40 active:scale-95'
                  : 'bg-stone-900 text-stone-500 border border-stone-800 cursor-not-allowed'
              }">
              ${mat.price} 🪙
            </button>
          </div>
        `;
      }).join('');
    }

    function renderForgeSlotsAndOdds() {
      // Render 3 ô nguyên liệu
      for (let i = 0; i < 3; i++) {
        const slotEl = document.getElementById(`slot-${i}`);
        const matId = gameState.slots[i];

        if (!matId) {
          slotEl.className = 'slot-box h-24 rounded-xl bg-stone-950/90 border-2 border-dashed border-stone-700 hover:border-orange-500/60 flex flex-col items-center justify-center cursor-pointer transition p-2 text-center';
          slotEl.innerHTML = `
            <span class="text-stone-600 text-xl">+</span>
            <span class="text-[11px] text-stone-500 mt-1">Ô ${i + 1}</span>
          `;
        } else {
          const mat = MATERIALS.find(m => m.id === matId);
          slotEl.className = 'slot-box h-24 rounded-xl bg-stone-900 border-2 flex flex-col items-center justify-center cursor-pointer transition p-1.5 text-center relative group';
          slotEl.style.borderColor = mat.colorHex;
          slotEl.innerHTML = `
            <span class="absolute top-1 right-1.5 text-[10px] text-stone-400 group-hover:text-red-400">✕</span>
            ${renderOreSVG(mat, 38)}
            <span class="text-[11px] font-semibold text-stone-100 leading-tight mt-1 line-clamp-1">${mat.name}</span>
            <span class="text-[10px] text-amber-300">+${mat.quality}đ</span>
          `;
        }
      }

      // Render Điểm & Tỉ lệ
      const { totalScore, weights } = calculateForgeOdds(gameState.slots);
      document.getElementById('forge-score').textContent = `${totalScore} điểm`;
      const meterPct = Math.min(100, Math.round((totalScore / 360) * 100));
      document.getElementById('quality-meter-bar').style.width = `${meterPct}%`;

      const oddsContainer = document.getElementById('odds-breakdown');
      const order = ['common', 'uncommon', 'rare', 'epic', 'legendary'];

      oddsContainer.innerHTML = order.map(key => {
        const info = RARITY_CONFIG[key];
        const pct = weights[key];
        return `
          <div>
            <div class="flex justify-between text-[11px] mb-0.5">
              <span style="color:${info.color}" class="font-medium">${info.name}</span>
              <span class="text-stone-200 font-semibold">${pct}%</span>
            </div>
            <div class="w-full h-1.5 bg-stone-800 rounded-full overflow-hidden">
              <div class="h-full ${info.barColor} transition-all duration-300" style="width: ${pct}%"></div>
            </div>
          </div>
        `;
      }).join('');

      // Kích hoạt nút Rèn Kiếm nếu có ít nhất 1 nguyên liệu
      const hasAny = gameState.slots.some(Boolean);
      document.getElementById('btn-forge').disabled = !hasAny || isForging;
    }

    function renderInventory() {
      const container = document.getElementById('inventory-list');
      if (gameState.inventory.length === 0) {
        container.innerHTML = `
          <div class="text-center py-12 px-4 rounded-xl bg-stone-950/60 border border-dashed border-stone-800">
            <div class="text-3xl mb-2">🗡️</div>
            <p class="text-sm text-stone-300 font-medium">Kho vũ khí đang trống</p>
            <p class="text-xs text-stone-500 mt-1">Hãy chọn nguyên liệu ở cột trái và rèn thanh kiếm đầu tiên của bạn!</p>
          </div>
        `;
        return;
      }

      container.innerHTML = gameState.inventory.map(item => {
        const sword = SWORDS.find(s => s.id === item.swordId);
        if (!sword) return '';
        const rarityInfo = RARITY_CONFIG[sword.rarity];

        return `
          <div class="flex items-center justify-between p-2.5 rounded-xl bg-stone-950/90 border ${rarityInfo.borderClass} hover:bg-stone-800/60 transition">
            <div onclick="inspectInventorySword('${item.uid}')" class="flex items-center gap-3 flex-1 min-w-0 cursor-pointer">
              <div class="w-12 h-12 rounded-xl bg-stone-900 border border-stone-800 flex items-center justify-center shrink-0">
                ${renderSwordSVG(sword, false, 44)}
              </div>
              <div class="min-w-0">
                <div class="flex items-center gap-1.5">
                  <span class="font-semibold text-sm text-white truncate">${sword.name}</span>
                </div>
                <div class="flex items-center gap-2 mt-0.5 text-[11px]">
                  <span class="px-1.5 py-0.2 rounded ${rarityInfo.bgBadge}">${rarityInfo.name}</span>
                  <span class="text-red-400 font-medium">⚔️ ${sword.atk}</span>
                </div>
              </div>
            </div>

            <button onclick="sellSwordByUid('${item.uid}')" title="Bán lấy Vàng"
              class="ml-2 px-2.5 py-1.5 rounded-lg bg-amber-500/15 hover:bg-amber-500/30 border border-amber-500/40 text-amber-300 text-xs font-bold transition shrink-0">
              +${sword.value} 🪙
            </button>
          </div>
        `;
      }).join('');
    }

    function renderCodex() {
      const unlockedCount = gameState.unlockedCodex.length;
      const pct = Math.round((unlockedCount / SWORDS.length) * 100);
      document.getElementById('codex-progress-text').textContent = `${unlockedCount}/${SWORDS.length} (${pct}%)`;
      document.getElementById('codex-progress-bar').style.width = `${pct}%`;

      const grid = document.getElementById('codex-grid');
      grid.innerHTML = SWORDS.map(sword => {
        const unlocked = gameState.unlockedCodex.includes(sword.id);
        const rarityInfo = RARITY_CONFIG[sword.rarity];

        if (!unlocked) {
          return `
            <div class="p-3 rounded-xl bg-stone-950/80 border border-stone-800/90 flex flex-col items-center text-center opacity-75">
              <div class="w-16 h-16 rounded-xl bg-stone-900/90 flex items-center justify-center mb-2">
                ${renderSwordSVG(sword, true, 54)}
              </div>
              <span class="text-[10px] px-2 py-0.5 rounded bg-stone-800 text-stone-400 mb-1">${rarityInfo.name}</span>
              <div class="text-xs font-semibold text-stone-500">??? Bí Ẩn ???</div>
            </div>
          `;
        }

        return `
          <div onclick="openSwordModalById('${sword.id}')"
            class="p-3 rounded-xl bg-stone-950/90 border ${rarityInfo.borderClass} hover:bg-stone-800/70 flex flex-col items-center text-center cursor-pointer transition">
            <div class="w-16 h-16 rounded-xl bg-stone-900 flex items-center justify-center mb-2">
              ${renderSwordSVG(sword, false, 56)}
            </div>
            <span class="text-[10px] px-2 py-0.5 rounded ${rarityInfo.bgBadge} mb-1">${rarityInfo.name}</span>
            <div class="text-xs font-bold text-stone-100 line-clamp-1">${sword.name}</div>
            <div class="text-[10px] text-red-400 mt-0.5">⚔️ ${sword.atk} Sức mạnh</div>
          </div>
        `;
      }).join('');
    }

    function switchRightTab(tab) {
      currentRightTab = tab;
      const btnInv = document.getElementById('tab-btn-inventory');
      const btnCodex = document.getElementById('tab-btn-codex');
      const paneInv = document.getElementById('tab-inventory');
      const paneCodex = document.getElementById('tab-codex');

      if (tab === 'inventory') {
        btnInv.className = 'py-2 px-3 rounded-lg text-xs sm:text-sm font-semibold bg-orange-600 text-white shadow transition';
        btnCodex.className = 'py-2 px-3 rounded-lg text-xs sm:text-sm font-semibold text-stone-400 hover:text-stone-200 transition';
        paneInv.classList.remove('hidden');
        paneInv.classList.add('flex');
        paneCodex.classList.add('hidden');
        paneCodex.classList.remove('flex');
      } else {
        btnCodex.className = 'py-2 px-3 rounded-lg text-xs sm:text-sm font-semibold bg-purple-600 text-white shadow transition';
        btnInv.className = 'py-2 px-3 rounded-lg text-xs sm:text-sm font-semibold text-stone-400 hover:text-stone-200 transition';
        paneCodex.classList.remove('hidden');
        paneCodex.classList.add('flex');
        paneInv.classList.add('hidden');
        paneInv.classList.remove('flex');
      }
    }

    /* =========================================================================
       8. MODALS & THÔNG BÁO TOAST & VÒNG LẶP COOLDOWN KHAI THÁC
       ========================================================================= */

    function openSwordModal(sword, isNew = false, inventoryUid = null) {
      const modal = document.getElementById('sword-modal');
      const card = document.getElementById('sword-modal-card');
      const rarityInfo = RARITY_CONFIG[sword.rarity];

      card.className = `w-full max-w-md rounded-2xl bg-stone-900 border-2 ${rarityInfo.borderClass} p-6 shadow-2xl relative transform transition-all`;

      const badgeNew = document.getElementById('modal-badge-new');
      if (isNew) badgeNew.classList.remove('hidden');
      else badgeNew.classList.add('hidden');

      const label = document.getElementById('modal-rarity-label');
      label.textContent = rarityInfo.name;
      label.className = `inline-block px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wider mb-3 ${rarityInfo.bgBadge}`;

      document.getElementById('modal-sword-art').innerHTML = renderSwordSVG(sword, false, 115);
      document.getElementById('modal-sword-name').textContent = sword.name;
      document.getElementById('modal-sword-lore').textContent = `"${sword.lore}"`;
      document.getElementById('modal-stat-atk').textContent = sword.atk;
      document.getElementById('modal-stat-spd').textContent = `${sword.spd}x`;
      document.getElementById('modal-stat-val').textContent = `${sword.value} 🪙`;

      const btnSell = document.getElementById('modal-btn-sell');
      if (inventoryUid) {
        btnSell.classList.remove('hidden');
        btnSell.textContent = `Bán (+${sword.value} 🪙)`;
        btnSell.onclick = () => sellSwordByUid(inventoryUid, true);
      } else {
        btnSell.classList.add('hidden');
      }

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openSwordModalById(swordId) {
      const sword = SWORDS.find(s => s.id === swordId);
      if (sword) openSwordModal(sword, false, null);
    }

    function inspectInventorySword(uid) {
      const item = gameState.inventory.find(i => i.uid === uid);
      if (!item) return;
      const sword = SWORDS.find(s => s.id === item.swordId);
      if (sword) openSwordModal(sword, false, uid);
    }

    function closeSwordModal() {
      const modal = document.getElementById('sword-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openResetModal() {
      const modal = document.getElementById('reset-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeResetModal() {
      const modal = document.getElementById('reset-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function confirmResetGame() {
      localStorage.removeItem(STORAGE_KEY);
      gameState = JSON.parse(JSON.stringify(DEFAULT_STATE));
      saveGame();
      closeResetModal();
      renderAll();
      showToast('Đã khởi tạo lại lò rèn mới!', 'info');
    }

    function showToast(message, type = 'info') {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');

      const styles = {
        success: 'bg-emerald-950/95 border-emerald-500/60 text-emerald-200',
        error: 'bg-red-950/95 border-red-500/60 text-red-200',
        warning: 'bg-amber-950/95 border-amber-500/60 text-amber-200',
        info: 'bg-stone-900/95 border-orange-500/50 text-stone-100'
      };

      toast.className = `pointer-events-auto px-4 py-2.5 rounded-xl border text-xs font-medium shadow-xl backdrop-blur-md transition-all duration-300 ${styles[type] || styles.info}`;
      toast.textContent = message;
      container.appendChild(toast);

      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transform = 'translateY(8px)';
        setTimeout(() => toast.remove(), 300);
      }, 2800);
    }

    // Cập nhật thanh hồi chiêu Khai thác mỏ quặng
    setInterval(() => {
      const now = Date.now();
      const btn = document.getElementById('btn-mine');
      const text = document.getElementById('mine-btn-text');
      const bar = document.getElementById('mine-cooldown-bar');

      if (now < gameState.mineCooldownUntil) {
        const remain = gameState.mineCooldownUntil - now;
        const pct = Math.max(0, Math.min(100, 100 - (remain / 2500) * 100));
        btn.disabled = true;
        btn.classList.add('opacity-70', 'cursor-not-allowed');
        text.textContent = `Đang hồi sức thợ mỏ (${(remain / 1000).toFixed(1)}s)...`;
        bar.style.width = `${pct}%`;
      } else {
        btn.disabled = false;
        btn.classList.remove('opacity-70', 'cursor-not-allowed');
        text.textContent = 'Khai Thác Mỏ Quặng (Miễn phí)';
        bar.style.width = '100%';
      }
    }, 100);

    /* =========================================================================
       9. SỰ KIỆN ĐIỆN ẢNH TƯƠNG TÁC: SAO BĂNG RƠI & NHẶT QUẶNG THIÊN THẠCH
       ========================================================================= */

    const meteorState = {
      active: false,
      phase: 1, // 1: Sao băng rơi, 2: Chạy ra hố va chạm, 3: Khai quật & Nhặt quặng
      animFrameId: null,
      startTime: 0,
      stars: [],
      meteor: { x: 0, y: 0, startX: 0, startY: 0, targetX: 0, targetY: 0, progress: 0, impacted: false },
      trailParticles: [],
      shockwaves: [],
      smokeParticles: [],
      blacksmith: { x: 0, y: 0, targetX: 0, running: false, stepTimer: 0, bobPhase: 0 },
      collected: false
    };

    function startMeteorCinematicEvent() {
      const overlay = document.getElementById('meteor-cinematic-overlay');
      const canvas = document.getElementById('meteor-canvas');
      const ctx = canvas.getContext('2d');

      overlay.classList.remove('hidden');
      overlay.classList.add('flex');

      // Đặt kích thước canvas theo màn hình thực tế (kèm giá trị dự phòng an toàn tránh 0/NaN)
      const rect = overlay.getBoundingClientRect();
      const w = Math.max(320, Math.floor(rect.width || window.innerWidth || document.documentElement.clientWidth || 800));
      const h = Math.max(240, Math.floor(rect.height || window.innerHeight || document.documentElement.clientHeight || 600));
      canvas.width = w;
      canvas.height = h;

      // Khởi tạo trạng thái sự kiện
      meteorState.active = true;
      meteorState.phase = 1;
      meteorState.collected = false;
      meteorState.trailParticles = [];
      meteorState.shockwaves = [];
      meteorState.smokeParticles = [];

      // Tạo bầu trời đầy sao lấp lánh
      meteorState.stars = Array.from({ length: 95 }, () => ({
        x: Math.random() * w,
        y: Math.random() * (h * 0.68),
        r: Math.random() * 1.8 + 0.5,
        twinkle: Math.random() * Math.PI * 2
      }));

      // Tọa độ đường bay sao băng từ góc trên trái xuống đồi bên phải
      const groundY = h * 0.78;
      meteorState.meteor = {
        startX: w * 0.12,
        startY: -40,
        targetX: w * 0.72,
        targetY: groundY,
        x: w * 0.12,
        y: -40,
        progress: 0,
        impacted: false
      };

      // Vị trí thợ rèn đứng ở cửa lò rèn bên trái
      meteorState.blacksmith = {
        x: w * 0.22,
        y: groundY,
        targetX: w * 0.63,
        running: false,
        stepTimer: 0,
        bobPhase: 0
      };

      // Cập nhật UI ban đầu cho Giai đoạn 1
      document.getElementById('meteor-phase-badge').textContent = 'Giai Đoạn 1 / 3 • Dị Tượng Bầu Trời';
      document.getElementById('meteor-phase-title').textContent = 'Một ngôi sao băng rực lửa đang lao xuống thung lũng!';
      document.getElementById('meteor-narrative-text').textContent = 'Một vệt sáng tím rực xé toạc màn đêm yên tĩnh...';
      document.getElementById('btn-run-to-crater').classList.add('hidden');
      document.getElementById('meteor-controls-hint').classList.add('hidden');
      document.getElementById('meteor-excavate-panel').classList.add('hidden');
      document.getElementById('btn-collect-meteor').disabled = false;

      // Phát tiếng rít sao băng xé gió
      playSound('meteor_whoosh');

      if (meteorState.animFrameId) cancelAnimationFrame(meteorState.animFrameId);
      let lastTime = performance.now();

      function loop(now) {
        if (!meteorState.active) return;
        const rawDt = Number.isFinite(now) ? (now - lastTime) / 1000 : 0.016;
        const dt = Math.max(0.001, Math.min(0.05, Number.isFinite(rawDt) ? rawDt : 0.016));
        lastTime = Number.isFinite(now) ? now : performance.now();

        updateMeteorScene(dt, lastTime, w, h);
        drawMeteorScene(ctx, lastTime, w, h);

        meteorState.animFrameId = requestAnimationFrame(loop);
      }

      meteorState.animFrameId = requestAnimationFrame(loop);
    }

    function updateMeteorScene(dt, now, w, h) {
      const m = meteorState.meteor;
      const bs = meteorState.blacksmith;

      // GIAI ĐOẠN 1: SAO BĂNG RƠI XUỐNG TRÁI ĐẤT
      if (meteorState.phase === 1 && !m.impacted) {
        m.progress += dt * 0.62;
        const t = Math.min(1, m.progress);
        const ease = t * t * (1.2 - 0.2 * t);

        m.x = m.startX + (m.targetX - m.startX) * ease;
        m.y = m.startY + (m.targetY - m.startY) * ease;

        // Sinh hạt lửa & bụi tinh vân phía sau đuôi sao băng
        for (let i = 0; i < 4; i++) {
          meteorState.trailParticles.push({
            x: m.x + (Math.random() - 0.5) * 14,
            y: m.y + (Math.random() - 0.5) * 14,
            vx: -35 - Math.random() * 60,
            vy: -35 - Math.random() * 60,
            size: 3 + Math.random() * 6,
            life: 1,
            color: Math.random() < 0.5 ? '#e879f9' : '#fde047'
          });
        }

        // Khoảnh khắc chạm đất!
        if (t >= 1) {
          m.impacted = true;
          playSound('meteor_impact');

          // Lóe sáng màn hình & rung chuyển mặt đất
          const flash = document.getElementById('meteor-flash-layer');
          const overlay = document.getElementById('meteor-cinematic-overlay');
          flash.style.opacity = '0.92';
          overlay.classList.add('animate-screen-shake');
          setTimeout(() => {
            flash.style.opacity = '0';
          }, 90);
          setTimeout(() => {
            overlay.classList.remove('animate-screen-shake');
          }, 800);

          // Tạo 3 vòng sóng xung kích lan tỏa
          meteorState.shockwaves.push(
            { x: m.targetX, y: m.targetY, r: 10, maxR: 260, alpha: 0.95, speed: 340 },
            { x: m.targetX, y: m.targetY, r: 5, maxR: 180, alpha: 0.8, speed: 220 }
          );

          // Bắn mảnh đá & tia lửa văng tung tóe
          for (let i = 0; i < 36; i++) {
            const angle = -Math.PI * Math.random();
            const spd = 90 + Math.random() * 240;
            meteorState.trailParticles.push({
              x: m.targetX,
              y: m.targetY,
              vx: Math.cos(angle) * spd,
              vy: Math.sin(angle) * spd - 40,
              size: 3 + Math.random() * 5,
              life: 1.2,
              gravity: 260,
              color: i % 2 === 0 ? '#c084fc' : '#fb923c'
            });
          }

          // Chuyển sang Giai đoạn 2 sau 0.85s
          setTimeout(() => {
            if (!meteorState.active) return;
            meteorState.phase = 2;
            document.getElementById('meteor-phase-badge').textContent = 'Giai Đoạn 2 / 3 • Khám Phá Hố Va Chạm';
            document.getElementById('meteor-phase-title').textContent = 'Thiên thạch đã rơi xuống sườn đồi phía Đông!';
            document.getElementById('meteor-narrative-text').textContent = 'Một cột sáng tím huyền bí đang bốc lên từ miệng hố. Hãy chạy tới kiểm tra!';
            document.getElementById('btn-run-to-crater').classList.remove('hidden');
            document.getElementById('meteor-controls-hint').classList.remove('hidden');
          }, 850);
        }
      }

      // GIAI ĐOẠN 2: THỢ RÈN CHẠY RA XEM HỐ VA CHẠM
      if (meteorState.phase === 2 && bs.running) {
        const dist = bs.targetX - bs.x;
        if (dist > 4) {
          bs.x += dt * 210;
          bs.bobPhase += dt * 16;
          bs.stepTimer += dt;
          if (bs.stepTimer >= 0.24) {
            bs.stepTimer = 0;
            playSound('footstep');
          }
        } else {
          // Đã tới nơi -> Mở bảng Khai Quật & Nhặt Quặng (Giai đoạn 3)
          bs.running = false;
          meteorState.phase = 3;
          playSound('success');
          document.getElementById('meteor-phase-badge').textContent = 'Giai Đoạn 3 / 3 • Khai Quật Khoáng Thạch';
          document.getElementById('meteor-phase-title').textContent = 'Tìm thấy Thiên Thạch Sao Băng nguyên khối!';
          document.getElementById('meteor-narrative-text').textContent = 'Viên quặng tỏa nhiệt lượng vũ trụ ấm áp. Hãy nhặt lấy nó trước khi nguội tắt!';
          document.getElementById('btn-run-to-crater').classList.add('hidden');
          document.getElementById('meteor-controls-hint').classList.add('hidden');
          document.getElementById('meteor-excavate-panel').classList.remove('hidden');
        }
      }

      // Sinh khói tím bốc lên từ miệng hố sau khi va chạm
      if (m.impacted && Math.random() < 0.45) {
        meteorState.smokeParticles.push({
          x: m.targetX + (Math.random() - 0.5) * 34,
          y: m.targetY - 4,
          vx: (Math.random() - 0.5) * 18,
          vy: -28 - Math.random() * 35,
          size: 4 + Math.random() * 7,
          alpha: 0.75
        });
      }

      // Cập nhật các hạt lửa & mảnh vỡ
      meteorState.trailParticles.forEach(p => {
        p.x += p.vx * dt;
        p.y += p.vy * dt;
        if (p.gravity) p.vy += p.gravity * dt;
        p.life -= dt * 1.1;
      });
      meteorState.trailParticles = meteorState.trailParticles.filter(p => p.life > 0);

      // Cập nhật sóng xung kích
      meteorState.shockwaves.forEach(sw => {
        sw.r += sw.speed * dt;
        sw.alpha = Math.max(0, 1 - sw.r / sw.maxR);
      });
      meteorState.shockwaves = meteorState.shockwaves.filter(sw => sw.alpha > 0.01);

      // Cập nhật khói tinh vân
      meteorState.smokeParticles.forEach(sp => {
        sp.x += sp.vx * dt;
        sp.y += sp.vy * dt;
        sp.size += dt * 8;
        sp.alpha -= dt * 0.45;
      });
      meteorState.smokeParticles = meteorState.smokeParticles.filter(sp => sp.alpha > 0.01);
    }

    function drawMeteorScene(ctx, now, w, h) {
      if (!Number.isFinite(w) || !Number.isFinite(h) || w <= 0 || h <= 0) return;

      // 1. Nền bầu trời đêm sâu thẳm
      const skyGrad = ctx.createLinearGradient(0, 0, 0, h * 0.8);
      skyGrad.addColorStop(0, '#040510');
      skyGrad.addColorStop(0.55, '#0f1029');
      skyGrad.addColorStop(1, '#1e1b4b');
      ctx.fillStyle = skyGrad;
      ctx.fillRect(0, 0, w, h);

      // 2. Các vì sao lấp lánh & Mặt trăng lưỡi liềm
      meteorState.stars.forEach(s => {
        const alpha = 0.35 + 0.65 * Math.abs(Math.sin(now * 0.002 + s.twinkle));
        ctx.fillStyle = `rgba(255, 255, 255, ${alpha})`;
        ctx.beginPath();
        ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
        ctx.fill();
      });

      // Trăng sáng góc trên phải
      ctx.save();
      ctx.fillStyle = 'rgba(254, 249, 195, 0.9)';
      ctx.shadowColor = 'rgba(254, 240, 138, 0.6)';
      ctx.shadowBlur = 25;
      ctx.beginPath();
      ctx.arc(w * 0.85, h * 0.16, 26, 0, Math.PI * 2);
      ctx.fill();
      ctx.restore();

      // 3. Dãy núi xa & Mặt đất thung lũng lò rèn
      const groundY = h * 0.78;
      ctx.fillStyle = '#090a16';
      ctx.beginPath();
      ctx.moveTo(0, groundY);
      ctx.lineTo(w * 0.18, h * 0.56);
      ctx.lineTo(w * 0.42, h * 0.67);
      ctx.lineTo(w * 0.68, h * 0.52);
      ctx.lineTo(w * 0.92, h * 0.64);
      ctx.lineTo(w, groundY);
      ctx.closePath();
      ctx.fill();

      // Mặt đất thung lũng
      ctx.fillStyle = '#0c0a09';
      ctx.fillRect(0, groundY, w, h - groundY);
      ctx.strokeStyle = '#292524';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(0, groundY);
      ctx.lineTo(w, groundY);
      ctx.stroke();

      // Vẽ Lò Rèn nhỏ ở bên trái
      const forgeX = w * 0.14;
      ctx.fillStyle = '#1c1917';
      ctx.fillRect(forgeX - 36, groundY - 48, 72, 48);
      // Mái lò rèn
      ctx.fillStyle = '#292524';
      ctx.beginPath();
      ctx.moveTo(forgeX - 46, groundY - 48);
      ctx.lineTo(forgeX, groundY - 76);
      ctx.lineTo(forgeX + 46, groundY - 48);
      ctx.closePath();
      ctx.fill();
      // Cửa lò rực ánh lửa cam
      ctx.fillStyle = '#f97316';
      ctx.fillRect(forgeX - 12, groundY - 24, 24, 24);

      const m = meteorState.meteor;

      // 4. Nếu đã va chạm: Vẽ cột sáng tím & hố thiên thạch phát sáng
      if (m.impacted && Number.isFinite(m.targetX) && Number.isFinite(m.targetY)) {
        // Cột hào quang tinh vân bốc thẳng lên trời
        const beamGrad = ctx.createLinearGradient(m.targetX, m.targetY, m.targetX, m.targetY - 260);
        beamGrad.addColorStop(0, 'rgba(192, 132, 252, 0.55)');
        beamGrad.addColorStop(0.5, 'rgba(168, 85, 247, 0.18)');
        beamGrad.addColorStop(1, 'rgba(168, 85, 247, 0)');
        ctx.fillStyle = beamGrad;
        ctx.fillRect(m.targetX - 24, m.targetY - 260, 48, 260);

        // Miệng hố thiên thạch
        ctx.fillStyle = '#1c1917';
        ctx.beginPath();
        ctx.ellipse(m.targetX, m.targetY + 2, 42, 10, 0, 0, Math.PI * 2);
        ctx.fill();

        // Lõi thiên thạch tím phát sáng nằm trong hố
        const pulse = 1 + 0.12 * Math.sin(now * 0.008);
        ctx.save();
        ctx.fillStyle = '#e879f9';
        ctx.shadowColor = '#c084fc';
        ctx.shadowBlur = 22 * pulse;
        ctx.beginPath();
        ctx.arc(m.targetX, m.targetY - 4, 11 * pulse, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      }

      // 5. Vẽ khói & hạt lửa & sóng xung kích
      meteorState.smokeParticles.forEach(sp => {
        ctx.fillStyle = `rgba(192, 132, 252, ${sp.alpha * 0.5})`;
        ctx.beginPath();
        ctx.arc(sp.x, sp.y, sp.size, 0, Math.PI * 2);
        ctx.fill();
      });

      meteorState.trailParticles.forEach(p => {
        ctx.save();
        ctx.globalAlpha = Math.max(0, Math.min(1, p.life));
        ctx.fillStyle = p.color;
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      });

      meteorState.shockwaves.forEach(sw => {
        ctx.save();
        ctx.strokeStyle = `rgba(232, 121, 249, ${sw.alpha})`;
        ctx.lineWidth = 3;
        ctx.beginPath();
        ctx.arc(sw.x, sw.y, sw.r, Math.PI, Math.PI * 2);
        ctx.stroke();
        ctx.restore();
      });

      // 6. Vẽ đầu sao băng đang lao xuống (Giai đoạn 1 trước va chạm)
      if (!m.impacted && Number.isFinite(m.x) && Number.isFinite(m.y)) {
        ctx.save();
        // Vệt đuôi sáng rực
        const tailGrad = ctx.createLinearGradient(m.x, m.y, m.x - 160, m.y - 160);
        tailGrad.addColorStop(0, 'rgba(255, 255, 255, 0.95)');
        tailGrad.addColorStop(0.35, 'rgba(232, 121, 249, 0.75)');
        tailGrad.addColorStop(1, 'rgba(168, 85, 247, 0)');
        ctx.strokeStyle = tailGrad;
        ctx.lineWidth = 18;
        ctx.lineCap = 'round';
        ctx.beginPath();
        ctx.moveTo(m.x, m.y);
        ctx.lineTo(m.x - 150, m.y - 150);
        ctx.stroke();

        // Quả cầu lửa thiên thạch
        ctx.fillStyle = '#ffffff';
        ctx.shadowColor = '#e879f9';
        ctx.shadowBlur = 32;
        ctx.beginPath();
        ctx.arc(m.x, m.y, 15, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      }

      // 7. Vẽ nhân vật Thợ Rèn cầm đèn lồng
      const bs = meteorState.blacksmith;
      const bobY = bs.running ? Math.abs(Math.sin(bs.bobPhase)) * 6 : 0;
      const bx = bs.x;
      const by = bs.y - bobY;

      ctx.save();
      // Thân thợ rèn
      ctx.fillStyle = '#78350f';
      ctx.fillRect(bx - 8, by - 30, 16, 20);
      // Đầu & mũ thợ rèn
      ctx.fillStyle = '#fed7aa';
      ctx.beginPath();
      ctx.arc(bx, by - 36, 7, 0, Math.PI * 2);
      ctx.fill();
      // Chân bước chạy
      const legSwing = bs.running ? Math.sin(bs.bobPhase) * 6 : 0;
      ctx.strokeStyle = '#44403c';
      ctx.lineWidth = 4;
      ctx.beginPath();
      ctx.moveTo(bx - 3, by - 10);
      ctx.lineTo(bx - 3 - legSwing, bs.y);
      ctx.moveTo(bx + 3, by - 10);
      ctx.lineTo(bx + 3 + legSwing, bs.y);
      ctx.stroke();

      // Đèn lồng ánh vàng cầm trên tay
      const lanternX = bx + 13;
      const lanternY = by - 22;
      ctx.fillStyle = '#facc15';
      ctx.shadowColor = '#fde047';
      ctx.shadowBlur = 18;
      ctx.beginPath();
      ctx.arc(lanternX, lanternY, 4.5, 0, Math.PI * 2);
      ctx.fill();
      ctx.restore();
    }

    function commandBlacksmithRun() {
      if (!meteorState.active || meteorState.phase !== 2) return;
      meteorState.blacksmith.running = true;
      document.getElementById('btn-run-to-crater').disabled = true;
      document.getElementById('btn-run-to-crater').textContent = '🏃 Thợ rèn đang chạy tới miệng hố...';
    }

    function collectMeteorOre() {
      if (!meteorState.active || meteorState.collected) return;
      meteorState.collected = true;

      const btn = document.getElementById('btn-collect-meteor');
      if (btn) btn.disabled = true;

      // Cộng +1 Thiên Thạch Sao Băng vào kho người chơi
      gameState.materials.starfall = (gameState.materials.starfall || 0) + 1;
      saveGame();
      renderAll();

      playSound('legendary');
      showToast('🌠 Đã nhặt được +1 Thiên Thạch Sao Băng (Huyền Thoại)!', 'success');

      setTimeout(() => {
        closeMeteorCinematic();
      }, 450);
    }

    function closeMeteorCinematic() {
      meteorState.active = false;
      if (meteorState.animFrameId) {
        cancelAnimationFrame(meteorState.animFrameId);
        meteorState.animFrameId = null;
      }
      const overlay = document.getElementById('meteor-cinematic-overlay');
      overlay.classList.add('hidden');
      overlay.classList.remove('flex');
      const runBtn = document.getElementById('btn-run-to-crater');
      runBtn.disabled = false;
      runBtn.textContent = '🏃 Chạy Tới Hố Va Chạm Xem Hiện Trường';
    }

    // Hỗ trợ bấm phím mũi tên phải / D hoặc chạm vào màn hình ở Giai đoạn 2 để chạy tới hố
    window.addEventListener('keydown', (e) => {
      if (meteorState.active && meteorState.phase === 2 && (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D')) {
        commandBlacksmithRun();
      }
    });

    document.getElementById('meteor-canvas').addEventListener('click', () => {
      if (meteorState.active && meteorState.phase === 2) {
        commandBlacksmithRun();
      }
    });

    /* =========================================================================
       10. SỰ KIỆN ĐIỆN ẢNH: MA VƯƠNG BƯỚC LÊN TỪ ĐỊA NGỤC TRAO MA KIẾM ÁC NHÃN
       ========================================================================= */

    const demonEventState = {
      active: false,
      animFrameId: null,
      elapsed: 0,
      pendingSword: null,
      pendingIsNew: false,
      pendingUid: null,
      showcaseShown: false,
      embers: [],
      lavaCracks: []
    };

    function startDemonSwordCinematic(sword, isNewDiscovery, inventoryUid) {
      const overlay = document.getElementById('demon-cinematic-overlay');
      const canvas = document.getElementById('demon-canvas');
      const ctx = canvas.getContext('2d');

      overlay.classList.remove('hidden');
      overlay.classList.add('flex');

      const rect = overlay.getBoundingClientRect();
      const w = Math.max(320, Math.floor(rect.width || window.innerWidth || 800));
      const h = Math.max(240, Math.floor(rect.height || window.innerHeight || 600));
      canvas.width = w;
      canvas.height = h;

      demonEventState.active = true;
      demonEventState.elapsed = 0;
      demonEventState.pendingSword = sword;
      demonEventState.pendingIsNew = isNewDiscovery;
      demonEventState.pendingUid = inventoryUid;
      demonEventState.showcaseShown = false;

      // Tạo tàn lửa địa ngục bay ngược lên trời
      demonEventState.embers = Array.from({ length: 75 }, () => ({
        x: Math.random() * w,
        y: h * (0.45 + Math.random() * 0.55),
        vx: (Math.random() - 0.5) * 35,
        vy: -45 - Math.random() * 95,
        size: 2 + Math.random() * 4.5,
        alpha: 0.4 + Math.random() * 0.6,
        color: Math.random() < 0.65 ? '#ef4444' : '#f59e0b'
      }));

      // Reset UI
      document.getElementById('demon-phase-badge').textContent = 'Dị Tượng Huyết Hỏa • Địa Ngục Khai Mở';
      document.getElementById('demon-phase-title').textContent = 'Mặt đất lò rèn nứt toác! Một Chúa Quỷ đang bước lên từ vực thẳm...';
      document.getElementById('demon-narrative-text').textContent = 'Dung nham sôi sục trào lên từ dưới chân đe rèn...';
      document.getElementById('demon-sword-showcase').classList.add('hidden');
      document.getElementById('demon-showcase-svg').innerHTML = renderSwordSVG(sword, false, 138);

      // Hiệu ứng rung mặt đất & lóe đỏ
      playSound('hell_portal');
      const flash = document.getElementById('demon-flash-layer');
      flash.style.opacity = '0.7';
      overlay.classList.add('animate-screen-shake');
      setTimeout(() => { flash.style.opacity = '0'; }, 140);
      setTimeout(() => { overlay.classList.remove('animate-screen-shake'); }, 800);

      if (demonEventState.animFrameId) cancelAnimationFrame(demonEventState.animFrameId);
      let lastTime = performance.now();

      function loop(now) {
        if (!demonEventState.active) return;
        const rawDt = Number.isFinite(now) ? (now - lastTime) / 1000 : 0.016;
        const dt = Math.max(0.001, Math.min(0.05, Number.isFinite(rawDt) ? rawDt : 0.016));
        lastTime = Number.isFinite(now) ? now : performance.now();

        demonEventState.elapsed += dt;
        updateDemonScene(dt, w, h);
        drawDemonScene(ctx, lastTime, w, h);

        demonEventState.animFrameId = requestAnimationFrame(loop);
      }

      demonEventState.animFrameId = requestAnimationFrame(loop);
    }

    function updateDemonScene(dt, w, h) {
      const t = demonEventState.elapsed;

      // Cập nhật tàn lửa địa ngục bay lên
      demonEventState.embers.forEach(e => {
        e.x += e.vx * dt + Math.sin(t * 3 + e.y * 0.02) * 0.4;
        e.y += e.vy * dt;
        if (e.y < -10) {
          e.y = h + 10;
          e.x = Math.random() * w;
        }
      });

      // Mốc 1.6s: Ma Vương đã bước hẳn lên khỏi cổng địa ngục và giơ thanh đại kiếm về phía thợ rèn
      if (t >= 1.6 && t < 3.1) {
        document.getElementById('demon-phase-title').textContent = 'Chúa Quỷ Vực Sâu đã hiện thân trước bệ rèn!';
        document.getElementById('demon-narrative-text').textContent = 'Ma Vương nâng thanh Ma Kiếm Ác Nhãn đồ sộ bằng hai tay, trân trọng trao về phía thợ rèn...';
      }

      // Mốc 3.1s: Hiển thị khung Cận Cảnh Ma Kiếm Ác Nhãn để người chơi tiếp nhận
      if (t >= 3.1 && !demonEventState.showcaseShown) {
        demonEventState.showcaseShown = true;
        playSound('legendary');
        document.getElementById('demon-phase-badge').textContent = 'Huyền Thoại Tối Thượng • Ma Kiếm Ác Nhãn';
        document.getElementById('demon-sword-showcase').classList.remove('hidden');
      }
    }

    function drawDemonScene(ctx, now, w, h) {
      if (!Number.isFinite(w) || !Number.isFinite(h) || w <= 0 || h <= 0) return;
      const t = demonEventState.elapsed;
      const groundY = h * 0.78;
      const portalX = w * 0.62;
      const smithX = w * 0.25;

      // 1. Bầu trời đỏ thẫm rực lửa địa ngục
      const bgGrad = ctx.createLinearGradient(0, 0, 0, h);
      bgGrad.addColorStop(0, '#090306');
      bgGrad.addColorStop(0.5, '#2b0912');
      bgGrad.addColorStop(1, '#450a0a');
      ctx.fillStyle = bgGrad;
      ctx.fillRect(0, 0, w, h);

      // 2. Cột lửa địa ngục bốc lên từ khe nứt
      const riseProgress = Math.min(1, t / 1.8);
      const beamAlpha = 0.35 + 0.15 * Math.sin(now * 0.008);
      const hellBeam = ctx.createLinearGradient(portalX, groundY, portalX, groundY - 340 * riseProgress);
      hellBeam.addColorStop(0, `rgba(239, 68, 68, ${beamAlpha + 0.25})`);
      hellBeam.addColorStop(0.55, `rgba(220, 38, 38, ${beamAlpha})`);
      hellBeam.addColorStop(1, 'rgba(127, 29, 29, 0)');
      ctx.fillStyle = hellBeam;
      ctx.fillRect(portalX - 85, groundY - 340 * riseProgress, 170, 340 * riseProgress);

      // 3. Mặt đất đá đen & Khe nứt dung nham địa ngục
      ctx.fillStyle = '#0c0a09';
      ctx.fillRect(0, groundY, w, h - groundY);

      // Khe nứt dung nham phát sáng
      const crackWidth = 78 * Math.min(1, t / 0.8);
      ctx.save();
      ctx.fillStyle = '#f97316';
      ctx.shadowColor = '#ef4444';
      ctx.shadowBlur = 30;
      ctx.beginPath();
      ctx.ellipse(portalX, groundY + 4, crackWidth, 14, 0, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = '#fef08a';
      ctx.beginPath();
      ctx.ellipse(portalX, groundY + 4, crackWidth * 0.55, 6, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.restore();

      // 4. Vẽ Chúa Quỷ bước lên từ khe nứt địa ngục
      const demonRiseOffset = (1 - riseProgress) * 145;
      const dx = portalX;
      const dy = groundY + demonRiseOffset;

      ctx.save();
      // Clipping để thân dưới của quỷ chui từ dưới mặt đất lên tự nhiên
      ctx.beginPath();
      ctx.rect(0, 0, w, groundY + 6);
      ctx.clip();

      // Áo choàng lửa bóng tối của Ma Vương
      ctx.fillStyle = '#18181b';
      ctx.beginPath();
      ctx.moveTo(dx - 38, dy);
      ctx.lineTo(dx - 24, dy - 105);
      ctx.lineTo(dx + 24, dy - 105);
      ctx.lineTo(dx + 42, dy);
      ctx.closePath();
      ctx.fill();

      // Đôi cánh quỷ lớn sau lưng Ma Vương
      const wingFlap = Math.sin(now * 0.006) * 8;
      ctx.fillStyle = '#450a0a';
      ctx.strokeStyle = '#dc2626';
      ctx.lineWidth = 2;
      // Cánh trái
      ctx.beginPath();
      ctx.moveTo(dx - 15, dy - 88);
      ctx.quadraticCurveTo(dx - 75, dy - 145 + wingFlap, dx - 92, dy - 75 + wingFlap);
      ctx.quadraticCurveTo(dx - 55, dy - 85, dx - 18, dy - 65);
      ctx.fill();
      ctx.stroke();
      // Cánh phải
      ctx.beginPath();
      ctx.moveTo(dx + 15, dy - 88);
      ctx.quadraticCurveTo(dx + 75, dy - 145 + wingFlap, dx + 92, dy - 75 + wingFlap);
      ctx.quadraticCurveTo(dx + 55, dy - 85, dx + 18, dy - 65);
      ctx.fill();
      ctx.stroke();

      // Đầu & Cặp sừng cong của Chúa Quỷ
      ctx.fillStyle = '#7f1d1d';
      ctx.beginPath();
      ctx.arc(dx, dy - 118, 17, 0, Math.PI * 2);
      ctx.fill();

      // Sừng quỷ
      ctx.strokeStyle = '#fca5a5';
      ctx.lineWidth = 4;
      ctx.beginPath();
      ctx.moveTo(dx - 11, dy - 129);
      ctx.quadraticCurveTo(dx - 26, dy - 152, dx - 14, dy - 160);
      ctx.moveTo(dx + 11, dy - 129);
      ctx.quadraticCurveTo(dx + 26, dy - 152, dx + 14, dy - 160);
      ctx.stroke();

      // Đôi mắt quỷ phát sáng vàng rực
      ctx.fillStyle = '#fde047';
      ctx.shadowColor = '#facc15';
      ctx.shadowBlur = 12;
      ctx.beginPath();
      ctx.arc(dx - 6, dy - 119, 2.6, 0, Math.PI * 2);
      ctx.arc(dx + 6, dy - 119, 2.6, 0, Math.PI * 2);
      ctx.fill();
      ctx.shadowBlur = 0;

      // Hai cánh tay quỷ đưa thanh Ma Kiếm Ác Nhãn về phía Thợ Rèn (bên trái)
      const offerReach = Math.max(0, Math.min(1, (t - 1.2) / 0.9));
      const swordHoldX = dx - 28 - offerReach * 38;
      const swordHoldY = dy - 78 - Math.sin(now * 0.005) * 4;

      ctx.strokeStyle = '#991b1b';
      ctx.lineWidth = 7;
      ctx.lineCap = 'round';
      ctx.beginPath();
      ctx.moveTo(dx - 18, dy - 92);
      ctx.lineTo(swordHoldX + 10, swordHoldY + 6);
      ctx.stroke();

      // Vẽ thanh đại kiếm đồ sộ với 2 cánh nhỏ & con mắt ác quỷ trên tay Ma Vương
      ctx.save();
      ctx.translate(swordHoldX, swordHoldY);
      ctx.rotate(-0.42);
      // Lưỡi đại kiếm bản rộng
      ctx.fillStyle = '#991b1b';
      ctx.strokeStyle = '#ef4444';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(-8, 0);
      ctx.lineTo(-10, -68);
      ctx.lineTo(0, -86);
      ctx.lineTo(10, -68);
      ctx.lineTo(8, 0);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // 2 cánh quỷ nhỏ ở chuôi kiếm
      ctx.fillStyle = '#dc2626';
      ctx.beginPath();
      ctx.moveTo(-24, -4);
      ctx.quadraticCurveTo(-12, -12, 0, -2);
      ctx.quadraticCurveTo(12, -12, 24, -4);
      ctx.lineTo(16, 4);
      ctx.lineTo(-16, 4);
      ctx.closePath();
      ctx.fill();

      // Con mắt ác quỷ rực sáng ở giữa chuôi kiếm
      ctx.fillStyle = '#fef08a';
      ctx.beginPath();
      ctx.ellipse(0, -3, 7, 4.5, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.fillStyle = '#7f1d1d';
      ctx.beginPath();
      ctx.ellipse(0, -3, 2, 4, 0, 0, Math.PI * 2);
      ctx.fill();

      // Chuôi cầm
      ctx.fillStyle = '#18181b';
      ctx.fillRect(-3.5, 4, 7, 20);
      ctx.restore();

      ctx.restore(); // Kết thúc clipping mặt đất

      // 5. Vẽ Thợ Rèn đứng bên trái ngước nhìn & đưa tay đón nhận kiếm
      ctx.save();
      ctx.fillStyle = '#78350f';
      ctx.fillRect(smithX - 9, groundY - 34, 18, 22);
      ctx.fillStyle = '#fed7aa';
      ctx.beginPath();
      ctx.arc(smithX, groundY - 41, 8, 0, Math.PI * 2);
      ctx.fill();
      // Chân thợ rèn
      ctx.strokeStyle = '#44403c';
      ctx.lineWidth = 4;
      ctx.beginPath();
      ctx.moveTo(smithX - 4, groundY - 12);
      ctx.lineTo(smithX - 5, groundY);
      ctx.moveTo(smithX + 4, groundY - 12);
      ctx.lineTo(smithX + 5, groundY);
      ctx.stroke();
      // Cánh tay thợ rèn đưa ra đón nhận
      ctx.strokeStyle = '#fed7aa';
      ctx.lineWidth = 4;
      ctx.beginPath();
      ctx.moveTo(smithX + 6, groundY - 26);
      ctx.lineTo(smithX + 24, groundY - 32);
      ctx.stroke();
      ctx.restore();

      // 6. Vẽ tàn lửa địa ngục bay rực rỡ
      demonEventState.embers.forEach(e => {
        ctx.save();
        ctx.globalAlpha = e.alpha;
        ctx.fillStyle = e.color;
        ctx.beginPath();
        ctx.arc(e.x, e.y, e.size, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      });
    }

    function acceptDemonSword() {
      if (!demonEventState.active) return;
      const { pendingSword, pendingIsNew, pendingUid } = demonEventState;

      demonEventState.active = false;
      if (demonEventState.animFrameId) {
        cancelAnimationFrame(demonEventState.animFrameId);
        demonEventState.animFrameId = null;
      }

      const overlay = document.getElementById('demon-cinematic-overlay');
      overlay.classList.add('hidden');
      overlay.classList.remove('flex');

      playSound('legendary');
      showToast('👁️ Đã tiếp nhận Ma Kiếm Ác Nhãn Địa Ngục từ Ma Vương!', 'success');

      if (pendingSword) {
        openSwordModal(pendingSword, pendingIsNew, pendingUid);
      }
    }

    // Gắn các hàm gọi từ HTML onclick vào window để đảm bảo luôn truy cập được
    window.acceptDemonSword = acceptDemonSword;
    window.commandBlacksmithRun = commandBlacksmithRun;
    window.collectMeteorOre = collectMeteorOre;
    window.mineResources = mineResources;
    window.addMaterialToSlot = addMaterialToSlot;
    window.removeSlot = removeSlot;
    window.clearForgeSlots = clearForgeSlots;
    window.buyMaterial = buyMaterial;
    window.startForging = startForging;
    window.switchRightTab = switchRightTab;
    window.sellSwordByUid = sellSwordByUid;
    window.sellAllCommonUncommon = sellAllCommonUncommon;
    window.inspectInventorySword = inspectInventorySword;
    window.openSwordModalById = openSwordModalById;
    window.closeSwordModal = closeSwordModal;
    window.openResetModal = openResetModal;
    window.closeResetModal = closeResetModal;
    window.confirmResetGame = confirmResetGame;
    window.toggleSound = toggleSound;

    // Khởi chạy giao diện lần đầu
    renderAll();
  </script>
</body>
</html>
