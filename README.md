<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>tieng-trung-moi-ngay</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700;800&family=Noto+Sans+SC:wght@400;500;700&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Be Vietnam Pro"', 'system-ui', 'sans-serif'],
            hanzi: ['"Noto Sans SC"', '"PingFang SC"', '"Microsoft YaHei"', 'sans-serif'],
          },
        },
      },
    };
  </script>
  <style>
    :root {
      --bg-page: #F8FAFC;
      --bg-card: #FFFFFF;
      --bg-soft: #F1F5F9;
      --text-main: #1E293B;
      --text-sub: #475569;
      --border-col: #E2E8F0;
    }
    html.dark {
      --bg-page: #0F172A;
      --bg-card: #1E293B;
      --bg-soft: #283548;
      --text-main: #F8FAFC;
      --text-sub: #CBD5E1;
      --border-col: #334155;
    }
    html, body {
      background-color: var(--bg-page) !important;
      color: var(--text-main) !important;
      scroll-behavior: smooth;
      overflow-x: hidden;
      transition: background-color 0.25s ease, color 0.25s ease;
    }
    html.dark .bg-white, html.dark .bg-white\/95 { background-color: var(--bg-card) !important; }
    html.dark .bg-slate-50, html.dark .bg-slate-50\/60, html.dark .bg-slate-50\/50, html.dark .bg-slate-100 { background-color: var(--bg-soft) !important; }
    html.dark .text-slate-900, html.dark .text-slate-800 { color: var(--text-main) !important; }
    html.dark .text-slate-700, html.dark .text-slate-600, html.dark .text-slate-500 { color: var(--text-sub) !important; }
    html.dark .border-slate-200, html.dark .border-slate-100 { border-color: var(--border-col) !important; }
    html.dark input, html.dark select, html.dark textarea {
      background-color: #0F172A !important;
      color: #F8FAFC !important;
      border-color: #475569 !important;
    }
    html.dark .from-white { --tw-gradient-from: #1E293B !important; }
    html.dark .via-rose-50\/40 { --tw-gradient-via: #1E293B !important; }
    html.dark .to-slate-50 { --tw-gradient-to: #0F172A !important; }
    html.dark .from-slate-50 { --tw-gradient-from: #283548 !important; }
    html.dark .to-white { --tw-gradient-to: #1E293B !important; }

    .hanzi { font-family: "Noto Sans SC", "PingFang SC", "Microsoft YaHei", sans-serif; }
    .tone-1 { color: #E11D48; }
    .tone-2 { color: #D97706; }
    .tone-3 { color: #059669; }
    .tone-4 { color: #2563EB; }
    .tone-0 { color: #64748B; }
    html.dark .tone-1 { color: #FB7185; }
    html.dark .tone-2 { color: #FBBF24; }
    html.dark .tone-3 { color: #34D399; }
    html.dark .tone-4 { color: #60A5FA; }

    .tianzige {
      background-image:
        linear-gradient(to right, transparent 49.5%, rgba(225, 29, 72, 0.28) 49.5%, rgba(225, 29, 72, 0.28) 50.5%, transparent 50.5%),
        linear-gradient(to bottom, transparent 49.5%, rgba(225, 29, 72, 0.28) 49.5%, rgba(225, 29, 72, 0.28) 50.5%, transparent 50.5%),
        linear-gradient(45deg, transparent 49.6%, rgba(225, 29, 72, 0.14) 49.6%, rgba(225, 29, 72, 0.14) 50.4%, transparent 50.4%),
        linear-gradient(-45deg, transparent 49.6%, rgba(225, 29, 72, 0.14) 49.6%, rgba(225, 29, 72, 0.14) 50.4%, transparent 50.4%);
      touch-action: none;
    }

    /* Ẩn thanh cuộn phụ ở dãy tab mobile nhưng vẫn vuốt ngang mượt */
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: var(--bg-soft); }
    ::-webkit-scrollbar-thumb { background: #94A3B8; border-radius: 999px; }
  </style>
</head>
<body class="font-sans antialiased pb-20 lg:pb-0 selection:bg-rose-100 selection:text-rose-700">

  <!-- TOAST -->
  <div id="toast-container" class="fixed top-18 right-3 left-3 sm:left-auto z-[100] flex flex-col gap-2 sm:max-w-sm"></div>

  <!-- HEADER -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-slate-200 shadow-sm">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 h-14 sm:h-16 flex items-center justify-between gap-2">
      <a href="#top" class="flex items-center gap-2 shrink-0">
        <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-xl bg-gradient-to-br from-rose-600 to-amber-500 flex items-center justify-center text-white font-hanzi text-lg sm:text-xl font-bold shadow-sm">
          中
        </div>
        <div>
          <span class="font-extrabold text-sm sm:text-lg tracking-tight text-slate-900">Tiếng Trung <span class="text-rose-600">Quang Phú</span></span>
          <span class="hidden sm:block text-[11px] font-medium text-slate-500 -mt-1">HSK 1–6 · Đọc hiểu · AI 1-1 · 2FA</span>
        </div>
      </a>

      <nav class="hidden lg:flex items-center gap-5 text-sm font-semibold text-slate-600">
        <a href="#roadmap" class="hover:text-rose-600 transition">HSK 1–6</a>
        <a href="#workspace" onclick="switchLessonTab('vocab')" class="hover:text-rose-600 transition">Từ vựng & Tập viết</a>
        <a href="#workspace" onclick="switchLessonTab('reading')" class="hover:text-rose-600 transition">📰 Bài đọc & Dịch</a>
        <a href="#ai-tutor-panel" class="hover:text-rose-600 transition flex items-center gap-1">
          <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span> Gia sư AI
        </a>
        <a href="#student-hub" class="hover:text-rose-600 transition">Báo cáo & Đánh giá</a>
        <button onclick="openSecurityModal('security')" class="hover:text-teal-600 transition text-teal-600">🛡️ 2FA</button>
      </nav>

      <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
        <button id="theme-toggle-btn" onclick="toggleTheme()" class="px-2.5 py-1.5 sm:py-2 rounded-xl border border-slate-200 bg-slate-50 text-xs font-bold text-slate-700 flex items-center gap-1">
          🌙 <span class="hidden sm:inline">Tối</span>
        </button>
        <div id="header-auth-area" class="flex items-center gap-1.5"></div>
      </div>
    </div>
  </header>

  <!-- HERO & THANH TÌM KIẾM CÂU DÀI + TỪ VỰNG -->
  <section id="top" class="bg-gradient-to-b from-white via-rose-50/40 to-slate-50 border-b border-slate-200">
    <div class="max-w-7xl mx-auto px-3.5 sm:px-6 py-6 sm:py-10">
      <div class="grid lg:grid-cols-12 gap-6 items-center">
        <div class="lg:col-span-7 space-y-3.5">
          <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-rose-50 border border-rose-200 text-rose-700 text-[11px] sm:text-xs font-bold">
            ✨ Tiếng Trung Quang Phú · Đầy đủ Từ vựng, Câu dài, Bài đọc & Gia sư AI
          </div>
          <h1 class="text-2xl sm:text-4xl lg:text-5xl font-extrabold text-slate-900 leading-tight">
            Học Tiếng Trung toàn diện cùng <span class="text-rose-600">Gia Sư AI 1-1</span>
          </h1>
          <p class="text-slate-600 text-xs sm:text-base leading-relaxed max-w-2xl">
            Tra cứu cả từ đơn lẫn câu giao tiếp dài (hỗ trợ gõ không dấu), đọc văn bản tiếng Trung kèm bản dịch Tiếng Việt bật/tắt linh hoạt, luyện viết nét và làm bài tập cập nhật mỗi ngày.
          </p>

          <!-- Thanh tìm kiếm từ vựng & câu dài -->
          <div class="relative max-w-xl">
            <div class="flex items-center bg-white border-2 border-slate-200 focus-within:border-rose-500 rounded-2xl p-1 shadow-sm transition">
              <span class="pl-2.5 pr-1.5 text-slate-400">🔍</span>
              <input
                id="quick-search-input"
                type="text"
                oninput="handleQuickSearch(this.value)"
                placeholder="Tìm từ vựng hoặc câu dài (VD: nha hang, phong van, wo xiang...)"
                class="w-full py-2 text-xs sm:text-sm text-slate-800 placeholder:text-slate-400 focus:outline-none bg-transparent"
              />
              <button onclick="document.getElementById('quick-search-input').value=''; handleQuickSearch('');" class="px-2.5 py-1.5 text-xs font-bold text-slate-500 hover:text-rose-600 shrink-0">Xóa</button>
            </div>
            <!-- Gợi ý tìm nhanh câu dài -->
            <div class="flex flex-wrap gap-1.5 mt-2">
              <span class="text-[11px] font-bold text-slate-500 py-1">Gợi ý câu dài:</span>
              <button type="button" onclick="quickFillSearch('nhà hàng')" class="px-2.5 py-1 rounded-full bg-white border border-slate-200 hover:border-rose-400 text-[11px] font-semibold text-slate-700">🍜 Gọi món</button>
              <button type="button" onclick="quickFillSearch('phỏng vấn')" class="px-2.5 py-1 rounded-full bg-white border border-slate-200 hover:border-rose-400 text-[11px] font-semibold text-slate-700">💼 Phỏng vấn</button>
              <button type="button" onclick="quickFillSearch('hỏi đường')" class="px-2.5 py-1 rounded-full bg-white border border-slate-200 hover:border-rose-400 text-[11px] font-semibold text-slate-700">🗺️ Hỏi đường</button>
              <button type="button" onclick="quickFillSearch('du lịch')" class="px-2.5 py-1 rounded-full bg-white border border-slate-200 hover:border-rose-400 text-[11px] font-semibold text-slate-700">✈️ Du lịch</button>
            </div>
            <div id="quick-search-results" class="hidden absolute left-0 right-0 mt-1.5 bg-white border border-slate-200 rounded-2xl shadow-2xl z-30 max-h-[60vh] overflow-y-auto divide-y divide-slate-100"></div>
          </div>
        </div>

        <div class="lg:col-span-5 grid grid-cols-2 gap-3">
          <div class="bg-white p-3.5 sm:p-4 rounded-2xl border border-slate-200 shadow-sm">
            <div class="text-[11px] font-bold uppercase text-slate-400">Kho HSK 1–6</div>
            <div class="text-xl sm:text-2xl font-extrabold text-slate-900 mt-1" id="stat-total-vocab">62+ Từ lõi</div>
            <p class="text-[11px] sm:text-xs text-slate-500 mt-0.5">9 Bài đọc · 15 Câu dài</p>
          </div>
          <div class="bg-white p-3.5 sm:p-4 rounded-2xl border border-slate-200 shadow-sm">
            <div class="text-[11px] font-bold uppercase text-slate-400">Chuỗi luyện tập</div>
            <div class="text-xl sm:text-2xl font-extrabold text-amber-500 mt-1" id="stat-streak">🔥 1 ngày</div>
            <p class="text-[11px] sm:text-xs text-slate-500 mt-0.5" id="stat-today-date">Đề mới mỗi ngày</p>
          </div>
          <div class="col-span-2 bg-white p-3.5 sm:p-4 rounded-2xl border border-slate-200 shadow-sm">
            <div class="flex items-center justify-between mb-2">
              <span class="text-[11px] font-bold uppercase tracking-wider text-slate-500">4 Thanh điệu Pinyin</span>
              <span class="text-[10px] px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 font-semibold">Chuẩn Bắc Kinh</span>
            </div>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-1.5 text-center text-[11px] font-bold">
              <div class="p-1.5 rounded-xl bg-rose-500/10 tone-1">1. Ngang (mā)</div>
              <div class="p-1.5 rounded-xl bg-amber-500/10 tone-2">2. Sắc (má)</div>
              <div class="p-1.5 rounded-xl bg-emerald-500/10 tone-3">3. Hỏi (mǎ)</div>
              <div class="p-1.5 rounded-xl bg-blue-500/10 tone-4">4. Nặng (mà)</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- PHÂN CẤP BẬC HỌC HSK 1 - HSK 6 -->
  <section id="roadmap" class="max-w-7xl mx-auto px-3.5 sm:px-6 py-6 sm:py-8">
    <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-3 mb-4">
      <div>
        <span class="text-[11px] font-bold uppercase tracking-wider text-rose-600">Lộ trình chuẩn quốc tế</span>
        <h2 class="text-xl sm:text-3xl font-extrabold text-slate-900 mt-0.5">Phân cấp bậc học (HSK 1 – HSK 6)</h2>
      </div>
      <div class="flex overflow-x-auto no-scrollbar bg-white p-1 rounded-xl border border-slate-200 shadow-sm text-xs font-bold self-start max-w-full">
        <button onclick="filterLevels('all')" id="filter-all" class="px-3 py-1.5 rounded-lg bg-rose-600 text-white shrink-0">Tất cả</button>
        <button onclick="filterLevels('beginner')" id="filter-beginner" class="px-3 py-1.5 rounded-lg text-slate-600 shrink-0">Sơ cấp (1-2)</button>
        <button onclick="filterLevels('intermediate')" id="filter-intermediate" class="px-3 py-1.5 rounded-lg text-slate-600 shrink-0">Trung cấp (3-4)</button>
        <button onclick="filterLevels('advanced')" id="filter-advanced" class="px-3 py-1.5 rounded-lg text-slate-600 shrink-0">Cao cấp (5-6)</button>
      </div>
    </div>
    <div id="hsk-cards-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3.5 sm:gap-4"></div>
  </section>

  <!-- KHU VỰC HỌC TẬP + BÀI ĐỌC DỊCH + GIA SƯ AI -->
  <section id="workspace" class="max-w-7xl mx-auto px-3.5 sm:px-6 pb-10">
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">

      <!-- CỘT TRÁI (7/12): BÀI HỌC -->
      <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="p-4 sm:p-6 bg-gradient-to-r from-slate-50 to-white border-b border-slate-200">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <div class="flex items-center gap-2">
                <span id="active-level-badge" class="px-2.5 py-0.5 rounded-lg bg-rose-100 text-rose-700 text-xs font-extrabold">HSK 1</span>
                <span id="active-tier-badge" class="px-2.5 py-0.5 rounded-lg bg-amber-100 text-amber-800 text-xs font-bold">Sơ cấp</span>
              </div>
              <h3 id="active-lesson-title" class="text-lg sm:text-2xl font-extrabold text-slate-900 mt-1.5"></h3>
              <p id="active-lesson-desc" class="text-xs sm:text-sm text-slate-600 mt-0.5"></p>
            </div>
            <label class="inline-flex items-center gap-2 cursor-pointer bg-white px-3 py-1.5 rounded-xl border border-slate-200 text-xs font-bold text-slate-700">
              <input type="checkbox" id="toggle-pinyin" checked onchange="renderLessonContent()" class="accent-rose-600 w-4 h-4" />
              Hiện Pinyin
            </label>
          </div>

          <!-- 6 Tabs học tập (cuộn ngang mượt trên điện thoại nhỏ) -->
          <div class="flex overflow-x-auto no-scrollbar gap-1.5 sm:gap-2 mt-4 pb-1">
            <button onclick="switchLessonTab('vocab')" id="tab-btn-vocab" class="shrink-0 px-3 py-2 rounded-xl text-xs font-bold bg-rose-600 text-white">📖 Từ vựng</button>
            <button onclick="switchLessonTab('reading')" id="tab-btn-reading" class="shrink-0 px-3 py-2 rounded-xl text-xs font-bold bg-slate-100 text-slate-700">📰 Bài đọc & Dịch</button>
            <button onclick="switchLessonTab('grammar')" id="tab-btn-grammar" class="shrink-0 px-3 py-2 rounded-xl text-xs font-bold bg-slate-100 text-slate-700">📐 Ngữ pháp</button>
            <button onclick="switchLessonTab('writing')" id="tab-btn-writing" class="shrink-0 px-3 py-2 rounded-xl text-xs font-bold bg-slate-100 text-slate-700">✍️ Tập viết</button>
            <button onclick="switchLessonTab('quiz')" id="tab-btn-quiz" class="shrink-0 px-3 py-2 rounded-xl text-xs font-bold bg-slate-100 text-slate-700">✅ Bài tập</button>
            <button onclick="switchLessonTab('daily')" id="tab-btn-daily" class="shrink-0 px-3 py-2 rounded-xl text-xs font-bold bg-amber-100 text-amber-800">🔥 Đề hôm nay</button>
          </div>
        </div>

        <div id="lesson-tab-content" class="p-3.5 sm:p-6 min-h-[380px]"></div>
      </div>

      <!-- CỘT PHẢI (5/12): GIA SƯ AI -->
      <div id="ai-tutor-panel" class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col h-[480px] lg:h-[680px] lg:sticky lg:top-20">
        <div class="p-3.5 sm:p-4 bg-gradient-to-r from-teal-600 to-emerald-600 text-white flex items-center justify-between gap-2">
          <div class="flex items-center gap-2.5">
            <div class="w-9 h-9 rounded-full bg-white text-teal-700 flex items-center justify-center font-extrabold text-base shadow-sm shrink-0">老</div>
            <div>
              <div class="font-bold text-sm flex items-center gap-1.5">
                Cô Tiểu Hoa (Gia sư AI)
                <span class="w-2 h-2 rounded-full bg-lime-300"></span>
              </div>
              <div id="ai-mode-status" class="text-[11px] text-teal-50">Chế độ: Gia sư AI thông minh</div>
            </div>
          </div>
          <button onclick="openGeminiKeyModal()" class="px-2.5 py-1.5 rounded-xl bg-white/20 hover:bg-white/30 text-white text-[11px] font-bold shrink-0">🔑 Gemini Key</button>
        </div>

        <div class="p-2 bg-slate-50 border-b border-slate-200 flex overflow-x-auto no-scrollbar gap-1.5">
          <button onclick="sendQuickAI('Giải thích bộ thủ và cách nhớ chữ 坚持')" class="shrink-0 px-2.5 py-1 rounded-lg bg-white border border-slate-200 text-[11px] font-semibold text-slate-700">🧩 Chiết tự 坚持</button>
          <button onclick="sendQuickAI('Luyện hội thoại giao tiếp tình huống gọi món ăn')" class="shrink-0 px-2.5 py-1 rounded-lg bg-white border border-slate-200 text-[11px] font-semibold text-slate-700">💬 Hội thoại</button>
          <button onclick="sendQuickAI('Phân tích ngữ pháp câu: 我每天把作业做完。')" class="shrink-0 px-2.5 py-1 rounded-lg bg-white border border-slate-200 text-[11px] font-semibold text-slate-700">✏️ Phân tích câu</button>
          <button onclick="sendQuickAI('Dịch câu này sang tiếng Trung: Tôi muốn đi Bắc Kinh du lịch vào tháng sau')" class="shrink-0 px-2.5 py-1 rounded-lg bg-white border border-slate-200 text-[11px] font-semibold text-slate-700">🔄 Dịch Việt-Trung</button>
        </div>

        <div id="ai-chat-messages" class="flex-1 overflow-y-auto p-3.5 space-y-3 bg-slate-50/50"></div>

        <form onsubmit="handleSendAI(event)" class="p-2.5 sm:p-3 bg-white border-t border-slate-200 flex items-center gap-2">
          <input id="ai-chat-input" type="text" placeholder="Hỏi từ vựng, câu dài, ngữ pháp..." class="flex-1 px-3 py-2 rounded-xl bg-slate-50 border border-slate-200 focus:border-teal-500 text-xs sm:text-sm text-slate-800 focus:outline-none" />
          <button type="submit" id="ai-send-btn" class="px-3.5 py-2 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs sm:text-sm font-bold shrink-0">Gửi</button>
        </form>
      </div>

    </div>
  </section>

  <!-- GỬI THÔNG TIN HỌC VIÊN & PHẢN HỒI ĐÁNH GIÁ -->
  <section id="student-hub" class="max-w-7xl mx-auto px-3.5 sm:px-6 pb-12">
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">

      <!-- GỬI BÁO CÁO HỌC VIÊN -->
      <div class="lg:col-span-6 bg-white rounded-2xl border border-slate-200 shadow-sm p-4 sm:p-6 space-y-4">
        <div class="flex items-start justify-between gap-2">
          <div>
            <span class="text-[11px] font-bold uppercase text-teal-600">Đồng bộ & Báo cáo kết quả</span>
            <h3 class="text-lg sm:text-xl font-extrabold text-slate-900 mt-0.5">📩 Gửi thông tin học viên về Trung tâm</h3>
          </div>
          <button onclick="exportReportsCSV()" class="shrink-0 px-3 py-1.5 rounded-xl bg-slate-100 text-xs font-bold text-slate-700">⬇️ Xuất CSV</button>
        </div>

        <form onsubmit="submitStudentReport(event)" class="space-y-3">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="text-xs font-bold text-slate-700">Họ tên học viên *</label>
              <input id="rep-name" type="text" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-200 text-sm" placeholder="Nguyễn Văn A" />
            </div>
            <div>
              <label class="text-xs font-bold text-slate-700">SĐT / Zalo *</label>
              <input id="rep-phone" type="tel" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-200 text-sm" placeholder="0987654321" />
            </div>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="text-xs font-bold text-slate-700">Email học viên</label>
              <input id="rep-email" type="email" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-200 text-sm" placeholder="hocvien@gmail.com" />
            </div>
            <div>
              <label class="text-xs font-bold text-slate-700">Mục tiêu HSK</label>
              <select id="rep-target" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-200 text-sm">
                <option value="HSK 1">HSK 1 (Sơ cấp)</option>
                <option value="HSK 2">HSK 2 (Sơ cấp)</option>
                <option value="HSK 3">HSK 3 (Trung cấp)</option>
                <option value="HSK 4" selected>HSK 4 (Trung cấp)</option>
                <option value="HSK 5">HSK 5 (Cao cấp)</option>
                <option value="HSK 6">HSK 6 (Cao cấp)</option>
              </select>
            </div>
          </div>
          <div>
            <label class="text-xs font-bold text-slate-700">Ghi chú gửi giáo viên</label>
            <textarea id="rep-note" rows="2" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-200 text-sm" placeholder="VD: Em muốn nhờ thầy/cô kiểm tra phần bài đọc HSK 2..."></textarea>
          </div>
          <details class="p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs">
            <summary class="font-bold text-slate-700 cursor-pointer">⚙️ Cấu hình Email nhận / Webhook (tùy chọn)</summary>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 mt-2.5">
              <input id="admin-email-target" type="email" value="quangphu.center@gmail.com" class="px-2.5 py-1.5 rounded-lg border border-slate-200 text-xs" placeholder="Email giáo viên" />
              <input id="admin-webhook-url" type="url" placeholder="https://formspree.io/f/..." class="px-2.5 py-1.5 rounded-lg border border-slate-200 text-xs" />
            </div>
          </details>
          <div class="flex flex-col sm:flex-row gap-2">
            <button type="submit" class="flex-1 py-2.5 px-4 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-bold text-sm">📤 Gửi thông tin & Tiến độ</button>
            <button type="button" onclick="sendViaEmailApp()" class="px-4 py-2.5 rounded-xl bg-rose-50 text-rose-700 border border-rose-200 font-bold text-xs">✉️ Mở app Email gửi</button>
          </div>
        </form>

        <div class="pt-3 border-t border-slate-200">
          <div class="text-xs font-extrabold text-slate-700 mb-2">📋 Hồ sơ đã ghi nhận (<span id="reports-count">0</span>)</div>
          <div id="submitted-reports-list" class="space-y-2 max-h-40 overflow-y-auto"></div>
        </div>
      </div>

      <!-- PHẢN HỒI & ĐÁNH GIÁ -->
      <div class="lg:col-span-6 bg-white rounded-2xl border border-slate-200 shadow-sm p-4 sm:p-6 space-y-4">
        <div class="flex items-center justify-between gap-2">
          <div>
            <span class="text-[11px] font-bold uppercase text-amber-600">Cộng đồng học viên</span>
            <h3 class="text-lg sm:text-xl font-extrabold text-slate-900 mt-0.5">⭐ Phản hồi & Đánh giá</h3>
          </div>
          <div class="text-right bg-amber-50 border border-amber-200 px-3 py-1.5 rounded-2xl shrink-0">
            <div class="text-base sm:text-lg font-extrabold text-amber-600" id="avg-rating-score">5.0 ★</div>
            <div class="text-[10px] font-bold text-slate-600" id="total-reviews-count">3 đánh giá</div>
          </div>
        </div>

        <form onsubmit="submitReview(event)" class="p-3.5 sm:p-4 rounded-2xl bg-slate-50 border border-slate-200 space-y-2.5">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <span class="text-xs font-bold text-slate-700">Đánh giá của bạn:</span>
            <div id="star-rating-picker" class="flex items-center gap-1 text-2xl cursor-pointer select-none">
              <button type="button" onclick="setRating(1)">★</button>
              <button type="button" onclick="setRating(2)">★</button>
              <button type="button" onclick="setRating(3)">★</button>
              <button type="button" onclick="setRating(4)">★</button>
              <button type="button" onclick="setRating(5)">★</button>
            </div>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <input id="rev-name" type="text" required placeholder="Tên của bạn" class="px-3 py-2 rounded-xl border border-slate-200 text-sm" />
            <select id="rev-category" class="px-3 py-2 rounded-xl border border-slate-200 text-sm">
              <option value="Từ vựng & Câu dài">Từ vựng & Câu dài</option>
              <option value="Bài đọc & Dịch tiếng Việt">Bài đọc & Dịch tiếng Việt</option>
              <option value="Gia sư AI 1-1">Gia sư AI 1-1</option>
              <option value="Giao diện điện thoại & 2FA">Giao diện điện thoại & 2FA</option>
            </select>
          </div>
          <textarea id="rev-comment" rows="2" required placeholder="Nhận xét hoặc góp ý của bạn..." class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm"></textarea>
          <button type="submit" class="w-full py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-sm">Gửi đánh giá & Phản hồi</button>
        </form>

        <div id="reviews-list" class="space-y-2.5 max-h-56 overflow-y-auto"></div>
      </div>

    </div>
  </section>

  <!-- FOOTER -->
  <footer class="bg-white border-t border-slate-200 py-6">
    <div class="max-w-7xl mx-auto px-4 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-slate-500 text-center">
      <div><strong class="text-slate-800">Tiếng Trung Quang Phú</strong> — Học HSK 1–6 · Đọc dịch song ngữ · Gia sư AI · Bảo mật 2FA.</div>
      <div class="flex items-center gap-4 font-semibold">
        <button onclick="openSecurityModal('profile')" class="hover:text-rose-600">Hồ sơ</button>
        <button onclick="openSecurityModal('security')" class="hover:text-rose-600">Bảo mật 2FA</button>
        <a href="#student-hub" class="hover:text-rose-600">Báo cáo</a>
      </div>
    </div>
  </footer>

  <!-- THANH ĐIỀU HƯỚNG DƯỚI CÙNG CHO ĐIỆN THOẠI (MOBILE BOTTOM BAR) -->
  <nav class="lg:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur border-t border-slate-200 shadow-lg">
    <div class="grid grid-cols-5 h-16 text-[10px] font-bold text-slate-600">
      <a href="#roadmap" class="flex flex-col items-center justify-center gap-0.5 hover:text-rose-600">
        <span class="text-lg">📚</span><span>HSK 1–6</span>
      </a>
      <a href="#workspace" onclick="switchLessonTab('vocab')" class="flex flex-col items-center justify-center gap-0.5 hover:text-rose-600">
        <span class="text-lg">📖</span><span>Từ & Viết</span>
      </a>
      <a href="#workspace" onclick="switchLessonTab('reading')" class="flex flex-col items-center justify-center gap-0.5 hover:text-rose-600">
        <span class="text-lg">📰</span><span>Đọc & Dịch</span>
      </a>
      <a href="#ai-tutor-panel" class="flex flex-col items-center justify-center gap-0.5 text-teal-600">
        <span class="text-lg">🤖</span><span>Gia sư AI</span>
      </a>
      <a href="#student-hub" class="flex flex-col items-center justify-center gap-0.5 hover:text-rose-600">
        <span class="text-lg">📩</span><span>Báo cáo</span>
      </a>
    </div>
  </nav>

  <!-- MODAL 1: ĐĂNG NHẬP / ĐĂNG KÝ -->
  <div id="auth-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-3 sm:p-4">
    <div class="bg-white w-full max-w-md rounded-2xl border border-slate-200 shadow-2xl overflow-hidden max-h-[90vh] overflow-y-auto">
      <div class="px-5 py-3.5 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
        <div>
          <h3 id="auth-modal-title" class="font-extrabold text-base sm:text-lg text-slate-900">Đăng nhập Tiếng Trung Quang Phú</h3>
          <p class="text-[11px] text-slate-500">Bảo mật phiên đăng nhập & Hỗ trợ 2FA</p>
        </div>
        <button onclick="closeModal('auth-modal')" class="w-8 h-8 rounded-lg hover:bg-slate-200 text-slate-500 font-bold">✕</button>
      </div>
      <div class="p-5 space-y-3.5">
        <div class="grid grid-cols-2 bg-slate-100 p-1 rounded-xl text-xs font-bold">
          <button onclick="switchAuthMode('login')" id="auth-tab-login" class="py-2 rounded-lg bg-white text-slate-900 shadow-xs">Đăng nhập</button>
          <button onclick="switchAuthMode('register')" id="auth-tab-register" class="py-2 rounded-lg text-slate-600">Đăng ký mới</button>
        </div>
        <form onsubmit="handleAuthSubmit(event)" class="space-y-3">
          <div id="register-name-group" class="hidden">
            <label class="block text-xs font-bold text-slate-700 mb-1">Họ và tên</label>
            <input id="auth-name" type="text" placeholder="Nguyễn Minh Anh" class="w-full px-3 py-2.5 rounded-xl border border-slate-200 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Địa chỉ Email</label>
            <input id="auth-email" type="email" required value="hocvien@quangphu.vn" class="w-full px-3 py-2.5 rounded-xl border border-slate-200 text-sm" />
          </div>
          <div id="register-phone-group" class="hidden">
            <label class="block text-xs font-bold text-slate-700 mb-1">Số điện thoại (+84)</label>
            <input id="auth-phone" type="tel" placeholder="0987654321" class="w-full px-3 py-2.5 rounded-xl border border-slate-200 text-sm" />
          </div>
          <div>
            <div class="flex justify-between items-center mb-1">
              <label class="text-xs font-bold text-slate-700">Mật khẩu</label>
              <button type="button" onclick="showToast('Đã gửi mã khôi phục mật khẩu qua Email/OTP!', 'info')" class="text-[11px] font-semibold text-rose-600">Quên mật khẩu?</button>
            </div>
            <div class="relative">
              <input id="auth-password" type="password" required oninput="evaluatePasswordStrength(this.value)" value="QuangPhu@2026" class="w-full px-3 py-2.5 pr-14 rounded-xl border border-slate-200 text-sm" />
              <button type="button" onclick="togglePasswordVisibility('auth-password', this)" class="absolute right-3 top-2.5 text-xs font-bold text-slate-500">Hiện</button>
            </div>
            <div id="password-strength-box" class="hidden mt-1.5">
              <div class="h-1.5 w-full bg-slate-100 rounded-full overflow-hidden"><div id="password-strength-bar" class="h-full w-0 transition-all"></div></div>
              <p id="password-strength-text" class="text-[11px] text-slate-500 mt-1">Gồm chữ hoa, chữ thường, số & ký tự đặc biệt</p>
            </div>
          </div>
          <label id="register-terms-group" class="hidden items-start gap-2 text-xs text-slate-600 cursor-pointer">
            <input id="auth-terms" type="checkbox" class="mt-0.5 accent-rose-600 w-4 h-4 rounded" />
            <span>Tôi đồng ý với <strong>Điều khoản sử dụng</strong> và <strong>Chính sách bảo mật dữ liệu cá nhân</strong>.</span>
          </label>
          <button type="submit" id="auth-submit-btn" class="w-full py-2.5 rounded-xl bg-rose-600 text-white font-bold text-sm">Đăng nhập an toàn</button>
        </form>
        <div class="grid grid-cols-2 gap-2 text-xs font-bold pt-1">
          <button onclick="handleSocialLogin('Google')" class="py-2.5 px-3 rounded-xl border border-slate-200 text-slate-700"><span class="text-rose-600">G</span> Google</button>
          <button onclick="handleSocialLogin('Facebook')" class="py-2.5 px-3 rounded-xl border border-slate-200 text-blue-700">f Facebook</button>
          <button onclick="handleSocialLogin('Zalo')" class="py-2.5 px-3 rounded-xl border border-slate-200 text-sky-600">Z Zalo</button>
          <button onclick="handleSocialLogin('Apple')" class="py-2.5 px-3 rounded-xl border border-slate-200 text-slate-900"> Apple</button>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL 2: 2FA CHALLENGE -->
  <div id="mfa-challenge-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white w-full max-w-sm rounded-2xl border border-slate-200 shadow-2xl p-5 space-y-4">
      <div class="w-12 h-12 rounded-2xl bg-teal-50 text-teal-600 flex items-center justify-center text-2xl mx-auto">🛡️</div>
      <div class="text-center">
        <h3 class="font-extrabold text-lg text-slate-900">Xác thực 2 lớp (2FA)</h3>
        <p class="text-xs text-slate-600 mt-1">Nhập mã 6 số để mở khóa tài khoản.</p>
        <p class="text-[11px] font-bold text-teal-700 bg-teal-50 rounded-lg py-1 px-2 mt-2 inline-block">Mã dùng thử: 123456</p>
      </div>
      <form onsubmit="verifyLogin2FA(event)" class="space-y-3">
        <input id="mfa-login-code" type="text" maxlength="6" required placeholder="123456" class="w-full text-center tracking-[0.4em] font-extrabold text-lg px-4 py-3 rounded-xl border-2 border-slate-200" />
        <button type="submit" class="w-full py-2.5 rounded-xl bg-teal-600 text-white font-bold text-sm">Xác nhận</button>
        <button type="button" onclick="closeModal('mfa-challenge-modal')" class="w-full py-2 text-xs font-semibold text-slate-500">Hủy</button>
      </form>
    </div>
  </div>

  <!-- MODAL 3: TRUNG TÂM TÀI KHOẢN & BẢO MẬT -->
  <div id="security-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-3 sm:p-4">
    <div class="bg-white w-full max-w-3xl rounded-2xl border border-slate-200 shadow-2xl overflow-hidden max-h-[90vh] flex flex-col">
      <div class="px-5 py-3.5 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <div class="w-9 h-9 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold">🛡️</div>
          <div>
            <h3 class="font-extrabold text-base sm:text-lg text-slate-900">Tài khoản & Bảo mật 2FA</h3>
            <p class="text-[11px] text-slate-500">Email, SĐT, Liên kết MXH & Chống đánh cắp 2 lớp</p>
          </div>
        </div>
        <button onclick="closeModal('security-modal')" class="w-8 h-8 rounded-lg hover:bg-slate-200 text-slate-500 font-bold">✕</button>
      </div>
      <div class="px-4 pt-2.5 bg-slate-50 border-b border-slate-200 flex gap-2 overflow-x-auto no-scrollbar text-xs font-bold">
        <button onclick="switchSecurityTab('profile')" id="sec-tab-profile" class="shrink-0 px-3.5 py-2 rounded-t-xl bg-white border border-b-0 border-slate-200 text-rose-600">👤 Hồ sơ & MXH</button>
        <button onclick="switchSecurityTab('security')" id="sec-tab-security" class="shrink-0 px-3.5 py-2 rounded-t-xl text-slate-600">🔐 Bảo mật 2 lớp</button>
        <button onclick="switchSecurityTab('sessions')" id="sec-tab-sessions" class="shrink-0 px-3.5 py-2 rounded-t-xl text-slate-600">📱 Thiết bị</button>
      </div>
      <div id="security-modal-body" class="p-4 sm:p-6 overflow-y-auto space-y-5"></div>
    </div>
  </div>

  <!-- MODAL 4: GEMINI KEY -->
  <div id="gemini-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white w-full max-w-md rounded-2xl border border-slate-200 shadow-2xl p-5 space-y-3.5">
      <div class="flex items-center justify-between">
        <h3 class="font-extrabold text-base sm:text-lg text-slate-900">🔑 Kết nối Google Gemini AI thật</h3>
        <button onclick="closeModal('gemini-modal')" class="text-slate-400 font-bold">✕</button>
      </div>
      <p class="text-xs text-slate-600">Dán API Key miễn phí từ <strong>aistudio.google.com</strong> để AI trả lời không giới hạn mọi chủ đề (khi chưa gắn Key, Gia sư nội bộ vẫn hoạt động bình thường).</p>
      <input id="gemini-key-input" type="password" placeholder="AIzaSy..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm" />
      <div class="flex gap-2">
        <button onclick="saveGeminiKey()" class="flex-1 py-2.5 rounded-xl bg-teal-600 text-white font-bold text-sm">Lưu & Kích hoạt</button>
        <button onclick="clearGeminiKey()" class="px-4 py-2.5 rounded-xl bg-slate-100 text-slate-700 font-bold text-xs">Xóa Key</button>
      </div>
    </div>
  </div>

  <script>
    // ==================== 1. KHO CÂU GIAO TIẾP DÀI TÌM KIẾM NHANH ====================
    const LONG_SENTENCES = [
      { topic: "Chào hỏi", hsk: "HSK 1", hanzi: "你好！很高兴认识你，请问你叫什么名字？", pinyin: "Nǐ hǎo! Hěn gāoxìng rènshi nǐ, qǐngwèn nǐ jiào shénme míngzi?", viet: "Xin chào! Rất vui được làm quen với bạn, xin hỏi bạn tên là gì?" },
      { topic: "Nhà hàng", hsk: "HSK 1", hanzi: "服务员，请给我一碗牛肉面和一杯热茶，谢谢！", pinyin: "Fúwùyuán, qǐng gěi wǒ yì wǎn niúròumiàn hé yì bēi rè chá, xièxie!", viet: "Phục vụ ơi, làm ơn cho tôi một bát mì bò và một ly trà nóng, cảm ơn!" },
      { topic: "Mua sắm", hsk: "HSK 1", hanzi: "这件衣服很好看，请问一共多少钱？可以便宜一点儿吗？", pinyin: "Zhè jiàn yīfu hěn hǎokàn, qǐngwèn yígòng duōshao qián? Kěyǐ piányi yìdiǎnr ma?", viet: "Chiếc áo này rất đẹp, xin hỏi tổng cộng bao nhiêu tiền? Có thể rẻ hơn chút không?" },
      { topic: "Hỏi đường", hsk: "HSK 2", hanzi: "请问，从这里去火车站怎么走？坐地铁几号线可以到？", pinyin: "Qǐngwèn, cóng zhèlǐ qù huǒchēzhàn zěnme zǒu? Zuò dìtiě jǐ hào xiàn kěyǐ dào?", viet: "Xin hỏi, từ đây đi ga tàu hỏa đi thế nào ạ? Đi tàu điện ngầm tuyến số mấy thì tới?" },
      { topic: "Du lịch", hsk: "HSK 2", hanzi: "我打算下个月和朋友一起去北京旅游，顺便看长城。", pinyin: "Wǒ dǎsuàn xià gè yuè hé péngyou yìqǐ qù Běijīng lǚyóu, shùnbiàn kàn Chángchéng.", viet: "Tôi dự định tháng sau cùng bạn bè đi Bắc Kinh du lịch, tiện thể thăm Vạn Lý Trường Thành." },
      { topic: "Sức khỏe", hsk: "HSK 2", hanzi: "今天天气突然变冷了，你出门记得多穿一件衣服，别感冒了。", pinyin: "Jīntiān tiānqì tūrán biàn lěng le, nǐ chūmén jìde duō chuān yí jiàn yīfu, bié gǎnmào le.", viet: "Thời tiết hôm nay đột nhiên trở lạnh, bạn ra ngoài nhớ mặc thêm áo kẻo bị cảm nhé." },
      { topic: "Học tập", hsk: "HSK 3", hanzi: "虽然学习汉字一开始觉得有点儿难，但是只要每天练习就会进步。", pinyin: "Suīrán xuéxí Hànzì yì kāishǐ juéde yǒudiǎnr nán, dànshì zhǐyào měitiān liànxí jiù huì jìnbù.", viet: "Tuy lúc đầu học chữ Hán thấy hơi khó, nhưng chỉ cần luyện tập mỗi ngày thì sẽ tiến bộ." },
      { topic: "Công việc", hsk: "HSK 3", hanzi: "不好意思，我今天加班到很晚，所以不能和你一起吃晚饭了。", pinyin: "Bù hǎoyìsi, wǒ jīntiān jiābān dào hěn wǎn, suǒyǐ bù néng hé nǐ yìqǐ chī wǎnfàn le.", viet: "Ngại quá, hôm nay tôi tăng ca tới rất muộn nên không thể ăn tối cùng bạn được rồi." },
      { topic: "Phỏng vấn", hsk: "HSK 4", hanzi: "我有三年相关工作经验，而且非常喜欢团队合作，希望能加入贵公司。", pinyin: "Wǒ yǒu sān nián xiāngguān gōngzuò jīngyàn, érqiě fēicháng xǐhuan tuánduì hézuò, xīwàng néng jiārù guì gōngsī.", viet: "Tôi có 3 năm kinh nghiệm làm việc liên quan, hơn nữa rất thích làm việc nhóm, hy vọng được gia nhập quý công ty." },
      { topic: "Đời sống", hsk: "HSK 4", hanzi: "无论工作有多忙，我们都应该抽出时间陪陪家人，保持身体健康。", pinyin: "Wúlùn gōngzuò yǒu duō máng, wǒmen dōu yīnggāi chōuchū shíjiān péipei jiārén, bǎochí shēntǐ jiànkāng.", viet: "Bất kể công việc bận rộn thế nào, chúng ta đều nên dành thời gian bên gia đình và giữ gìn sức khỏe." },
      { topic: "Thành công", hsk: "HSK 5", hanzi: "与其遇到困难就轻易放弃，不如静下心来认真分析问题并寻找解决办法。", pinyin: "Yǔqí yùdào kùnnan jiù qīngyì fàngqì, bùrú jìngxià xīn lái rènzhēn fēnxī wèntí bìng xúnzhǎo jiějué bànfǎ.", viet: "Thay vì gặp khó khăn đã dễ dàng bỏ cuộc, chi bằng bình tĩnh phân tích kỹ vấn đề và tìm cách giải quyết." },
      { topic: "Công nghệ", hsk: "HSK 6", hanzi: "随着人工智能与时俱进地发展，我们的学习方式也正在发生潜移默化的改变。", pinyin: "Suízhe réngōng zhìnéng yǔshí-jùjìn de fāzhǎn, wǒmen de xuéxí fāngshì yě zhèngzài fāshēng qiányí-mòhuà de gǎibiàn.", viet: "Cùng với sự phát triển bắt kịp thời đại của trí tuệ nhân tạo, cách học tập của chúng ta cũng đang thay đổi một cách âm thầm." }
    ];

    // ==================== 2. DỮ LIỆU ĐẦY ĐỦ HSK 1 - HSK 6 (TỪ VỰNG MỞ RỘNG + BÀI ĐỌC DỊCH) ====================
    const HSK_DATA = [
      {
        level: 1, code: "HSK 1", tier: "beginner", tierName: "Sơ cấp",
        wordsCount: "150 từ", duration: "4–6 tuần",
        goal: "Chào hỏi, gia đình, ăn uống, thời gian và câu hỏi giao tiếp cơ bản.",
        lessonTitle: "HSK 1: Giao tiếp hàng ngày & Đọc hiểu nhập môn",
        lessonDesc: "11 từ vựng cốt lõi, 2 văn bản đọc hiểu có bản dịch Tiếng Việt, ngữ pháp & tập viết.",
        vocab: [
          { hanzi: "你好", pinyin: "nǐ hǎo", tones: [3,3], radical: "亻+ 女", meaning: "Xin chào", example: "你好！很高兴认识你。", exPinyin: "Nǐ hǎo! Hěn gāoxìng rènshi nǐ.", exViet: "Xin chào! Rất vui được quen bạn." },
          { hanzi: "谢谢", pinyin: "xiè xie", tones: [4,0], radical: "讠+ 身", meaning: "Cảm ơn", example: "谢谢你今天帮我买早饭。", exPinyin: "Xièxie nǐ jīntiān bāng wǒ mǎi zǎofàn.", exViet: "Cảm ơn bạn hôm nay đã mua bữa sáng giúp tôi." },
          { hanzi: "老师", pinyin: "lǎo shī", tones: [3,1], radical: "耂 + 巾", meaning: "Giáo viên", example: "王老师教我们说汉语。", exPinyin: "Wáng lǎoshī jiāo wǒmen shuō Hànyǔ.", exViet: "Thầy Vương dạy chúng tôi nói tiếng Trung." },
          { hanzi: "学习", pinyin: "xué xí", tones: [2,2], radical: "子 + 习", meaning: "Học tập", example: "我每天晚上学习一个小时汉语。", exPinyin: "Wǒ měitiān wǎnshang xuéxí yí gè xiǎoshí Hànyǔ.", exViet: "Mỗi tối tôi đều học tiếng Trung một tiếng đồng hồ." },
          { hanzi: "中国", pinyin: "Zhōng guó", tones: [1,2], radical: "丨 + 囗", meaning: "Trung Quốc", example: "我有很多中国朋友。", exPinyin: "Wǒ yǒu hěn duō Zhōngguó péngyou.", exViet: "Tôi có rất nhiều bạn Trung Quốc." },
          { hanzi: "朋友", pinyin: "péng you", tones: [2,0], radical: "月 + 又", meaning: "Bạn bè", example: "周末我常和朋友去喝茶。", exPinyin: "Zhōumò wǒ cháng hé péngyou qù hē chá.", exViet: "Cuối tuần tôi hay đi uống trà với bạn bè." },
          { hanzi: "喝茶", pinyin: "hē chá", tones: [1,2], radical: "口 + 艹", meaning: "Uống trà", example: "爸爸喜欢早上喝一杯热茶。", exPinyin: "Bàba xǐhuan zǎoshang hē yì bēi rè chá.", exViet: "Bố thích uống một ly trà nóng vào buổi sáng." },
          { hanzi: "高兴", pinyin: "gāo xìng", tones: [1,4], radical: "高 + 八", meaning: "Vui vẻ, phấn khởi", example: "今天见到你我非常高兴。", exPinyin: "Jīntiān jiàndào nǐ wǒ fēicháng gāoxìng.", exViet: "Hôm nay gặp được bạn tôi vô cùng vui." },
          { hanzi: "喜欢", pinyin: "xǐ huan", tones: [3,0], radical: "口 + 又", meaning: "Thích", example: "我很喜欢吃中国菜。", exPinyin: "Wǒ hěn xǐhuan chī Zhōngguó cài.", exViet: "Tôi rất thích ăn món Trung Quốc." },
          { hanzi: "工作", pinyin: "gōng zuò", tones: [1,4], radical: "工 + 亻", meaning: "Làm việc / Công việc", example: "哥哥在一家医院工作。", exPinyin: "Gēge zài yì jiā yīyuàn gōngzuò.", exViet: "Anh trai làm việc tại một bệnh viện." },
          { hanzi: "再见", pinyin: "zài jiàn", tones: [4,4], radical: "冂 + 见", meaning: "Tạm biệt", example: "时间不早了，我们明天再见！", exPinyin: "Shíjiān bù zǎo le, wǒmen míngtiān zàijiàn!", exViet: "Trễ rồi, hẹn ngày mai gặp lại nhé!" }
        ],
        reading: [
          {
            title: "我的一天",
            titleViet: "Một ngày của tôi",
            sentences: [
              { cn: "大家好！我叫明英，今年二十岁，是一名大学生。", py: "Dàjiā hǎo! Wǒ jiào Míngyīng, jīnnián èrshí suì, shì yì míng dàxuéshēng.", vi: "Chào mọi người! Tôi tên là Minh Anh, năm nay 20 tuổi, là sinh viên đại học." },
              { cn: "每天早上七点起床以后，我先喝一杯热茶，然后去学校上课。", py: "Měitiān zǎoshang qī diǎn qǐchuáng yǐhòu, wǒ xiān hē yì bēi rè chá, ránhòu qù xuéxiào shàngkè.", vi: "Mỗi sáng sau khi dậy lúc 7 giờ, tôi uống một ly trà nóng trước, sau đó đến trường học." },
              { cn: "中午我和中国朋友一起在食堂吃午饭，我们一边吃饭一边说汉语。", py: "Zhōngwǔ wǒ hé Zhōngguó péngyou yìqǐ zài shítáng chī wǔfàn, wǒmen yìbiān chīfàn yìbiān shuō Hànyǔ.", vi: "Buổi trưa tôi ăn trưa cùng bạn Trung Quốc ở căng-tin, chúng tôi vừa ăn vừa nói tiếng Trung." },
              { cn: "晚上回家后，我认真复习生词，十一点睡觉。我觉得学习汉语很有意思！", py: "Wǎnshang huíjiā hòu, wǒ rènzhēn fùxí shēngcí, shíyī diǎn shuìjiào. Wǒ juéde xuéxí Hànyǔ hěn yǒuyìsi!", vi: "Tối về nhà tôi ôn kỹ từ mới, 11 giờ đi ngủ. Tôi thấy học tiếng Trung rất thú vị!" }
            ]
          },
          {
            title: "在饭馆吃饭",
            titleViet: "Đi ăn tại quán ăn",
            sentences: [
              { cn: "今天是星期六，我和小王去学校旁边的中国饭馆吃晚饭。", py: "Jīntiān shì Xīngqīliù, wǒ hé Xiǎo Wáng qù xuéxiào pángbiān de Zhōngguó fànguǎn chī wǎnfàn.", vi: "Hôm nay là thứ Bảy, tôi và Tiểu Vương đến quán ăn Trung Quốc cạnh trường ăn tối." },
              { cn: "服务员问我们想吃什么，我要了一碗牛肉面，小王要了十个饺子。", py: "Fúwùyuán wèn wǒmen xiǎng chī shénme, wǒ yào le yì wǎn niúròumiàn, Xiǎo Wáng yào le shí gè jiǎozi.", vi: "Phục vụ hỏi chúng tôi muốn ăn gì, tôi gọi một bát mì bò, Tiểu Vương gọi 10 cái sủi cảo." },
              { cn: "这里的菜不但很好吃，而且价格也不贵，一共才五十块钱。", py: "Zhèlǐ de cài búdàn hěn hǎochī, érqiě jiàgé yě bú guì, yígòng cái wǔshí kuài qián.", vi: "Món ăn ở đây không những ngon mà giá cũng không đắt, tổng cộng chỉ 50 tệ." }
            ]
          }
        ],
        grammar: [
          { formula: "Chủ ngữ + 很 (hěn) + Tính từ", explain: "Tính từ làm vị ngữ thường đi kèm 很 để câu cân bằng tự nhiên.", example: "我今天很高兴。(Wǒ jīntiān hěn gāoxìng.) — Hôm nay tôi rất vui.", note: "Phủ định dùng 不 (bù): 我不忙 (Tôi không bận)." },
          { formula: "Câu hỏi Có/Không với 吗 (ma)", explain: "Thêm 吗 vào cuối câu trần thuật để đặt câu hỏi.", example: "你喜欢喝茶吗？— Bạn có thích uống trà không?", note: "Không dùng 吗 nếu câu đã có 什么, 谁, 哪儿." },
          { formula: "Đại từ hỏi: 什么 / 谁 / 哪儿 / 多少钱", explain: "Đặt từ hỏi đúng vị trí câu trả lời, không đảo lên đầu câu.", example: "这个多少钱？— Cái này bao nhiêu tiền?", note: "Số tiền + 块钱 (kuài qián) dùng rất phổ biến khi nói." }
        ],
        writing: [
          { char: "你", pinyin: "nǐ", strokes: "7 nét", tip: "Bộ Nhân đứng (亻) chỉ người ở bên trái.", order: "Phẩy → Sổ → Phẩy → Ngang móc → Sổ móc → Phẩy → Chấm" },
          { char: "好", pinyin: "hǎo", strokes: "6 nét", tip: "Nữ (女) bên Tử (子) → Mẹ và con bên nhau là điều tốt đẹp.", order: "Phẩy chấm → Phẩy → Ngang → Ngang phẩy → Cong móc → Ngang" },
          { char: "中", pinyin: "zhōng", strokes: "4 nét", tip: "Nét Sổ chia đôi hình chữ nhật ở chính giữa → Trung tâm.", order: "Sổ → Ngang gập → Ngang → Sổ" },
          { char: "学", pinyin: "xué", strokes: "8 nét", tip: "Đứa trẻ (子) học dưới mái nhà có ánh sáng trí tuệ.", order: "Chấm → Chấm → Phẩy → Chấm → Ngang móc → Ngang phẩy → Cong móc → Ngang" }
        ],
        quiz: [
          { q: "Từ '喜欢 (xǐhuan)' có nghĩa là gì?", options: ["Ghét", "Thích", "Làm việc", "Vui vẻ"], answer: 1 },
          { q: "Câu nào hỏi đúng: 'Bạn tên là gì?'", options: ["你叫什么名字？", "你什么名字吗？", "什么你叫名字？", "你好名字吗？"], answer: 0 },
          { q: "Từ '工作 (gōngzuò)' nghĩa là gì?", options: ["Uống trà", "Bạn bè", "Làm việc", "Tạm biệt"], answer: 2 },
          { q: "Chữ Hán nào nghĩa là 'Học tập'?", options: ["高兴", "学习", "老师", "谢谢"], answer: 1 }
        ]
      },
      {
        level: 2, code: "HSK 2", tier: "beginner", tierName: "Sơ cấp",
        wordsCount: "300 từ", duration: "6–8 tuần",
        goal: "Diễn đạt thời tiết, kế hoạch du lịch, nguyên nhân kết quả và hỏi thăm sức khỏe.",
        lessonTitle: "HSK 2: Đời sống, Du lịch & Diễn đạt nguyên nhân",
        lessonDesc: "10 từ vựng thông dụng, 2 bài đọc du lịch & thời tiết kèm dịch tiếng Việt.",
        vocab: [
          { hanzi: "天气", pinyin: "tiān qì", tones: [1,4], radical: "大 + 气", meaning: "Thời tiết", example: "今天的天气非常凉快。", exPinyin: "Jīntiān de tiānqì fēicháng liángkuai.", exViet: "Thời tiết hôm nay vô cùng mát mẻ." },
          { hanzi: "准备", pinyin: "zhǔn bèi", tones: [3,4], radical: "冫 + 亻", meaning: "Chuẩn bị", example: "我已经准备好行李了。", exPinyin: "Wǒ yǐjīng zhǔnbèi hǎo xíngli le.", exViet: "Tôi đã chuẩn bị xong hành lý rồi." },
          { hanzi: "因为", pinyin: "yīn wèi", tones: [1,4], radical: "囗 + 丶", meaning: "Bởi vì", example: "因为下大雨，比赛取消了。", exPinyin: "Yīnwèi xià dàyǔ, bǐsài qǔxiāo le.", exViet: "Vì trời mưa to nên trận đấu bị hủy rồi." },
          { hanzi: "所以", pinyin: "suǒ yǐ", tones: [3,3], radical: "户 + 人", meaning: "Cho nên", example: "道路很堵，所以我们坐地铁去。", exPinyin: "Dàolù hěn dǔ, suǒyǐ wǒmen zuò dìtiě qù.", exViet: "Đường rất tắc nên chúng tôi đi tàu điện ngầm." },
          { hanzi: "运动", pinyin: "yùn dòng", tones: [4,4], radical: "辶 + 力", meaning: "Vận động, thể thao", example: "每天坚持运动对身体很好。", exPinyin: "Měitiān jiānchí yùndòng duì shēntǐ hěn hǎo.", exViet: "Mỗi ngày kiên trì vận động rất tốt cho sức khỏe." },
          { hanzi: "帮助", pinyin: "bāng zhù", tones: [1,4], radical: "巾 + 力", meaning: "Giúp đỡ", example: "谢谢你一直耐心帮助我。", exPinyin: "Xièxie nǐ yìzhí nàixīn bāngzhù wǒ.", exViet: "Cảm ơn bạn luôn kiên nhẫn giúp đỡ tôi." },
          { hanzi: "快乐", pinyin: "kuài lè", tones: [4,4], radical: "忄 + 乐", meaning: "Vui vẻ, hạnh phúc", example: "祝大家新年快乐，身体健康！", exPinyin: "Zhù dàjiā xīnnián kuàilè, shēntǐ jiànkāng!", exViet: "Chúc mọi người năm mới vui vẻ, dồi dào sức khỏe!" },
          { hanzi: "旅游", pinyin: "lǚ yóu", tones: [3,2], radical: "方 + 氵", meaning: "Du lịch", example: "我最喜欢去海边旅游。", exPinyin: "Wǒ zuì xǐhuan qù hǎibiān lǚyóu.", exViet: "Tôi thích nhất đi du lịch biển." },
          { hanzi: "介绍", pinyin: "jiè shào", tones: [4,4], radical: "人 + 纟", meaning: "Giới thiệu", example: "请允许我自我介绍一下。", exPinyin: "Qǐng yǔnxǔ wǒ zìwǒ jièshào yíxià.", exViet: "Xin cho phép tôi tự giới thiệu một chút." },
          { hanzi: "希望", pinyin: "xī wàng", tones: [1,4], radical: "巾 + 月", meaning: "Hy vọng", example: "我希望明年能去北京留学。", exPinyin: "Wǒ xīwàng míngnián néng qù Běijīng liúxué.", exViet: "Tôi hy vọng năm sau có thể đi Bắc Kinh du học." }
        ],
        reading: [
          {
            title: "去北京旅游",
            titleViet: "Chuyến du lịch Bắc Kinh",
            sentences: [
              { cn: "上个月我和家人一起去北京旅游了一个星期。", py: "Shàng gè yuè wǒ hé jiārén yìqǐ qù Běijīng lǚyóu le yí gè xīngqī.", vi: "Tháng trước tôi cùng gia đình đi du lịch Bắc Kinh một tuần." },
              { cn: "北京的秋天天气不冷也不热，非常适合出去玩儿。", py: "Běijīng de qiūtiān tiānqì bù lěng yě bú rè, fēicháng shìhé chūqù wánr.", vi: "Thời tiết mùa thu ở Bắc Kinh không lạnh cũng không nóng, rất thích hợp đi chơi." },
              { cn: "我们坐地铁去参观了长城和故宫，还拍了很多漂亮的照片。", py: "Wǒmen zuò dìtiě qù cānguān le Chángchéng hé Gùgōng, hái pāi le hěn duō piàoliang de zhàopiàn.", vi: "Chúng tôi đi tàu điện ngầm tham quan Vạn Lý Trường Thành và Cố Cung, còn chụp rất nhiều ảnh đẹp." },
              { cn: "虽然每天走路走得很累，但是大家都玩得非常快乐！", py: "Suīrán měitiān zǒulù zǒu de hěn lèi, dànshì dàjiā dōu wán de fēicháng kuàilè!", vi: "Tuy mỗi ngày đi bộ rất mệt, nhưng mọi người đều chơi vô cùng vui vẻ!" }
            ]
          },
          {
            title: "我的业余爱好",
            titleViet: "Sở thích lúc rảnh rỗi của tôi",
            sentences: [
              { cn: "除了学习以外，我非常喜欢运动和看中文电影。", py: "Chúle xuéxí yǐwài, wǒ fēicháng xǐhuan yùndòng hé kàn Zhōngwén diànyǐng.", vi: "Ngoài việc học ra, tôi rất thích vận động và xem phim tiếng Trung." },
              { cn: "每个星期天早上，我都会去公园跑步，有时候还打篮球。", py: "Měi gè Xīngqītiān zǎoshang, wǒ dōu huì qù gōngyuán pǎobù, yǒu shíhou hái dǎ lánqiú.", vi: "Mỗi sáng Chủ nhật, tôi đều đến công viên chạy bộ, thỉnh thoảng còn chơi bóng rổ." },
              { cn: "看电影不仅能让我放松心情，还能帮助我提高汉语听力。", py: "Kàn diànyǐng bùjǐn néng ràng wǒ fàngsōng xīnqíng, hái néng bāngzhù wǒ tígāo Hànyǔ tīnglì.", vi: "Xem phim không chỉ giúp tôi thư giãn tinh thần mà còn giúp tôi nâng cao kỹ năng nghe tiếng Trung." }
            ]
          }
        ],
        grammar: [
          { formula: "因为 ... 所以 ... (Bởi vì ... cho nên ...)", explain: "Diễn tả quan hệ nhân quả.", example: "因为下雨，所以我没去跑步。— Vì trời mưa nên tôi không đi chạy.", note: "Không dùng chung 因为 với 但是." },
          { formula: "虽然 ... 但是 ... (Tuy rằng ... nhưng ...)", explain: "Biểu thị sự tương phản giữa hai vế câu.", example: "虽然天气很冷，但是他还是坚持运动。— Tuy trời lạnh nhưng anh ấy vẫn kiên trì vận động.", note: "Có thể dùng 可是 thay cho 但是 trong văn nói." },
          { formula: "正在 + Động từ + (呢) — Đang làm gì", explain: "Hành động đang diễn ra tại thời điểm nói.", example: "我正在准备晚饭呢。— Tôi đang chuẩn bị bữa tối đây.", note: "Phủ định dùng 没(有)." }
        ],
        writing: [
          { char: "天", pinyin: "tiān", strokes: "4 nét", tip: "Nét Ngang nằm trên chữ Đại (大) chỉ bầu trời cao rộng.", order: "Ngang → Ngang → Phẩy → Mác" },
          { char: "气", pinyin: "qì", strokes: "4 nét", tip: "Luồng không khí bốc lên uốn lượn.", order: "Phẩy → Ngang → Ngang → Ngang cong móc" },
          { char: "乐", pinyin: "lè", strokes: "5 nét", tip: "Hình dáng nhạc cụ cổ mang nghĩa niềm vui.", order: "Phẩy → Sổ gập → Sổ móc → Phẩy → Chấm" }
        ],
        quiz: [
          { q: "Cặp liên từ 'Tuy... nhưng...' trong tiếng Trung là gì?", options: ["因为...所以...", "虽然...但是...", "只要...就...", "如果...就..."], answer: 1 },
          { q: "Từ '旅游 (lǚyóu)' nghĩa là gì?", options: ["Giới thiệu", "Du lịch", "Hy vọng", "Vận động"], answer: 1 },
          { q: "Từ '准备 (zhǔnbèi)' nghĩa là gì?", options: ["Chuẩn bị", "Giúp đỡ", "Thời tiết", "Vui vẻ"], answer: 0 },
          { q: "Chọn từ đúng: 我 ___ 在听中文歌呢。", options: ["很", "正", "最", "被"], answer: 1 }
        ]
      },
      {
        level: 3, code: "HSK 3", tier: "intermediate", tierName: "Trung cấp",
        wordsCount: "600 từ", duration: "8–10 tuần",
        goal: "Giao tiếp tự tin công sở, xử lý tình huống, so sánh và kể chuyện mạch lạc.",
        lessonTitle: "HSK 3: Thói quen, Công việc & Cấu trúc 把 / 被",
        lessonDesc: "10 từ vựng trung cấp thiết yếu, bài đọc về thói quen tốt và câu chữ 把.",
        vocab: [
          { hanzi: "解决", pinyin: "jiě jué", tones: [3,2], radical: "角 + 冫", meaning: "Giải quyết", example: "我们终于把这个难题解决了。", exPinyin: "Wǒmen zhōngyú bǎ zhège nántí jiějué le.", exViet: "Cuối cùng chúng tôi đã giải quyết xong bài toán khó này." },
          { hanzi: "认真", pinyin: "rèn zhēn", tones: [4,1], radical: "讠+ 目", meaning: "Nghiêm túc, chăm chỉ", example: "不管做什么事，都要认真对待。", exPinyin: "Bùguǎn zuò shénme shì, dōu yào rènzhēn duìdài.", exViet: "Bất kể làm việc gì cũng đều phải nghiêm túc đối diện." },
          { hanzi: "习惯", pinyin: "xí guàn", tones: [2,4], radical: "习 + 忄", meaning: "Thói quen / Quen với", example: "我已经习惯每天早起了。", exPinyin: "Wǒ yǐjīng xíguàn měitiān zǎoqǐ le.", exViet: "Tôi đã quen với việc dậy sớm mỗi ngày rồi." },
          { hanzi: "决定", pinyin: "jué dìng", tones: [2,4], radical: "冫+ 宀", meaning: "Quyết định", example: "他决定辞职去自己创业。", exPinyin: "Tā juédìng cízhí qù zìjǐ chuàngyè.", exViet: "Anh ấy quyết định nghỉ việc để tự khởi nghiệp." },
          { hanzi: "环境", pinyin: "huán jìng", tones: [2,4], radical: "王 + 土", meaning: "Môi trường", example: "我们需要共同保护自然环境。", exPinyin: "Wǒmen xūyào gòngtóng bǎohù zìrán huánjìng.", exViet: "Chúng ta cần chung tay bảo vệ môi trường tự nhiên." },
          { hanzi: "关心", pinyin: "guān xīn", tones: [1,1], radical: "丷 + 心", meaning: "Quan tâm", example: "远方的父母时刻关心着我。", exPinyin: "Yuǎnfāng de fùmǔ shíkè guānxīn zhe wǒ.", exViet: "Bố mẹ ở phương xa luôn luôn quan tâm đến tôi." },
          { hanzi: "提高", pinyin: "tí gāo", tones: [2,1], radical: "扌+ 高", meaning: "Nâng cao, cải thiện", example: "多读文章能快速提高阅读能力。", exPinyin: "Duō dú wénzhāng néng kuàisù tígāo yuèdú nénglì.", exViet: "Đọc nhiều bài viết giúp nâng cao nhanh khả năng đọc hiểu." },
          { hanzi: "选择", pinyin: "xuǎn zé", tones: [3,2], radical: "辶 + 扌", meaning: "Lựa chọn", example: "人生中我们常常面临不同的选择。", exPinyin: "Rénshēng zhōng wǒmen chángcháng miànlín bùtóng de xuǎnzé.", exViet: "Trong cuộc sống chúng ta thường đối mặt với nhiều lựa chọn khác nhau." },
          { hanzi: "比较", pinyin: "bǐ jiào", tones: [3,4], radical: "比 + 车", meaning: "Khá, tương đối / So sánh", example: "这篇文章写得比较清楚。", exPinyin: "Zhè piān wénzhāng xiě de bǐjiào qīngchu.", exViet: "Bài viết này viết tương đối rõ ràng." },
          { hanzi: "影响", pinyin: "yǐng xiǎng", tones: [3,3], radical: "彡 + 口", meaning: "Ảnh hưởng", example: "睡眠不足会直接影响工作效率。", exPinyin: "Shuìmián bùzú huì zhíjiē yǐngxiǎng gōngzuò xiàolǜ.", exViet: "Thiếu ngủ sẽ ảnh hưởng trực tiếp tới hiệu suất làm việc." }
        ],
        reading: [
          {
            title: "养成早起的好习惯",
            titleViet: "Hình thành thói quen dậy sớm",
            sentences: [
              { cn: "以前我经常熬夜看手机，所以每天早上总是起得很晚。", py: "Yǐqián wǒ jīngcháng áoyè kàn shǒujī, suǒyǐ měitiān zǎoshang zǒngshì qǐ de hěn wǎn.", vi: "Trước đây tôi hay thức khuya xem điện thoại, nên mỗi sáng luôn dậy rất muộn." },
              { cn: "后来我发现，熬夜不仅影响身体健康，还让我白天没有精神学习。", py: "Hòulái wǒ fāxiàn, áoyè bùjǐn yǐngxiǎng shēntǐ jiànkāng, hái ràng wǒ báitiān méiyǒu jīngshén xuéxí.", vi: "Sau đó tôi nhận ra thức khuya không chỉ hại sức khỏe mà còn khiến ban ngày không có tinh thần học tập." },
              { cn: "于是，我决定把手机放在客厅里，每天晚上十点半准时睡觉。", py: "Yúshì, wǒ juédìng bǎ shǒujī fàng zài kètīng lǐ, měitiān wǎnshang shí diǎn bàn zhǔnshí shuìjiào.", vi: "Thế là tôi quyết định để điện thoại ở phòng khách, mỗi tối 10 rưỡi đi ngủ đúng giờ." },
              { cn: "坚持了一个月以后，我慢慢习惯了早起，生活也变得更有规律了。", py: "Jiānchí le yí gè yuè yǐhòu, wǒ mànmàn xíguàn le zǎoqǐ, shēnghuó yě biàn de gèng yǒu guīlǜ le.", vi: "Sau khi kiên trì một tháng, tôi dần quen dậy sớm và cuộc sống cũng trở nên quy củ hơn." }
            ]
          },
          {
            title: "办公室里的小事",
            titleViet: "Chuyện nhỏ nơi văn phòng",
            sentences: [
              { cn: "今天上午李经理把下周的会议资料准备好了，放在办公桌上。", py: "Jīntiān shàngwǔ Lǐ jīnglǐ bǎ xià zhōu de huìyì zīliào zhǔnbèi hǎo le, fàng zài bàngōngzhuō shàng.", vi: "Sáng nay giám đốc Lý đã chuẩn bị xong tài liệu họp tuần sau và đặt trên bàn làm việc." },
              { cn: "没想到文件被风吹到了地上，同事们立刻帮忙把资料捡了起来。", py: "Méi xiǎngdào wénjiàn bèi fēng chuī dào le dìshang, tóngshìmen lìkè bāngmáng bǎ zīliào jiǎn le qǐlái.", vi: "Không ngờ tài liệu bị gió thổi rơi xuống đất, các đồng nghiệp lập tức giúp nhặt lại gọn gàng." }
            ]
          }
        ],
        grammar: [
          { formula: "Chủ ngữ + 把 + Tân ngữ + Động từ + Bổ ngữ/了", explain: "Nhấn mạnh tác động làm thay đổi vị trí, trạng thái của tân ngữ.", example: "请把作业交给我。— Xin hãy nộp bài tập cho tôi.", note: "Động từ không đứng một mình." },
          { formula: "Chủ ngữ + 被 + (Tác nhân) + Động từ + Thành phần khác", explain: "Câu bị động diễn đạt chủ ngữ chịu tác động.", example: "杯子被猫打碎了。— Cái cốc bị con mèo làm vỡ rồi.", note: "Phủ định 没 đặt trước 被." },
          { formula: "A 比 B + Tính từ + (一点儿 / 得多)", explain: "So sánh hơn kèm mức độ.", example: "他比我认真得多。— Anh ấy chăm chỉ hơn tôi nhiều.", note: "Không dùng 很 trước tính từ sau 比." }
        ],
        writing: [
          { char: "解", pinyin: "jiě", strokes: "13 nét", tip: "Giác + Đao + Ngưu → dùng dao tách sừng = tháo gỡ, giải quyết.", order: "Trái sang phải: 角 → 刀 → 牛" },
          { char: "习", pinyin: "xí", strokes: "3 nét", tip: "Cánh chim non luyện bay nhiều lần → Học tập, thói quen.", order: "Ngang gập móc → Chấm → Hất" },
          { char: "心", pinyin: "xīn", strokes: "4 nét", tip: "Hình trái tim → Tâm tư, tấm lòng.", order: "Chấm trái → Nằm móc → Chấm giữa → Chấm phải" }
        ],
        quiz: [
          { q: "Câu nào dùng ĐÚNG cấu trúc chữ 把?", options: ["我把书看。", "请把门关上。", "我茶把喝了。", "把我看电影。"], answer: 1 },
          { q: "Từ '习惯 (xíguàn)' nghĩa là gì?", options: ["Ảnh hưởng", "Thói quen", "Lựa chọn", "Nghiêm túc"], answer: 1 },
          { q: "Chọn câu so sánh ĐÚNG:", options: ["他比我很高。", "他比我高得多。", "他很比我高。", "他比不高我。"], answer: 1 },
          { q: "Từ '影响 (yǐngxiǎng)' nghĩa là gì?", options: ["Giải quyết", "Quyết định", "Ảnh hưởng", "Quan tâm"], answer: 2 }
        ]
      },
      {
        level: 4, code: "HSK 4", tier: "intermediate", tierName: "Trung cấp",
        wordsCount: "1.200 từ", duration: "10–12 tuần",
        goal: "Phỏng vấn, thảo luận công việc – đời sống, đọc hiểu bài báo ngắn.",
        lessonTitle: "HSK 4: Phát triển bản thân & Cân bằng cuộc sống",
        lessonDesc: "10 từ vựng trọng tâm HSK 4, bài đọc văn phong hiện đại kèm dịch song ngữ.",
        vocab: [
          { hanzi: "效率", pinyin: "xiào lǜ", tones: [4,4], radical: "攵+ 玄", meaning: "Hiệu suất, hiệu quả", example: "合理安排时间能大大提高工作效率。", exPinyin: "Hélǐ ānpái shíjiān néng dàdà tígāo gōngzuò xiàolǜ.", exViet: "Sắp xếp thời gian hợp lý giúp tăng mạnh hiệu suất làm việc." },
          { hanzi: "坚持", pinyin: "jiān chí", tones: [1,2], radical: "土 + 扌", meaning: "Kiên trì", example: "只要坚持到底，成功就在眼前。", exPinyin: "Zhǐyào jiānchí dàodǐ, chénggōng jiù zài yǎnqián.", exViet: "Chỉ cần kiên trì tới cùng, thành công ngay trước mắt." },
          { hanzi: "经验", pinyin: "jīng yàn", tones: [1,4], radical: "纟+ 马", meaning: "Kinh nghiệm", example: "失败往往能带给我们宝贵的经验。", exPinyin: "Shībài wǎngwǎng néng dàigěi wǒmen bǎoguì de jīngyàn.", exViet: "Thất bại thường mang lại cho ta những kinh nghiệm quý báu." },
          { hanzi: "负责", pinyin: "fù zé", tones: [4,2], radical: "贝 + 责", meaning: "Phụ trách, trách nhiệm", example: "每个人都会对自己的决定负责。", exPinyin: "Měi gè rén dōu huì duì zìjǐ de juédìng fùzé.", exViet: "Mỗi người đều phải chịu trách nhiệm với quyết định của mình." },
          { hanzi: "鼓励", pinyin: "gǔ lì", tones: [3,4], radical: "鼓 + 力", meaning: "Khích lệ, cổ vũ", example: "家人的鼓励是我前进的最大动力。", exPinyin: "Jiārén de gǔlì shì wǒ qiánjìn de zuìdà dònglì.", exViet: "Sự khích lệ của gia đình là động lực lớn nhất giúp tôi tiến bước." },
          { hanzi: "改变", pinyin: "gǎi biàn", tones: [3,4], radical: "攵+ 亦", meaning: "Thay đổi", example: "如果我们想改变结果，就要先改变态度。", exPinyin: "Rúguǒ wǒmen xiǎng gǎibiàn jiéguǒ, jiù yào xiān gǎibiàn tàidù.", exViet: "Nếu muốn thay đổi kết quả, trước tiên phải thay đổi thái độ." },
          { hanzi: "尊重", pinyin: "zūn zhòng", tones: [1,4], radical: "酉 + 寸", meaning: "Tôn trọng", example: "互相尊重是建立良好关系的基础。", exPinyin: "Hùxiāng zūnzhòng shì jiànlì liánghǎo guānxi de jīchǔ.", exViet: "Tôn trọng lẫn nhau là nền tảng xây dựng quan hệ tốt đẹp." },
          { hanzi: "交流", pinyin: "jiāo liú", tones: [1,2], radical: "亠 + 氵", meaning: "Giao lưu, trao đổi", example: "语言是人与人之间交流的桥梁。", exPinyin: "Yǔyán shì rén yǔ rén zhījiān jiāoliú de qiáoliáng.", exViet: "Ngôn ngữ là cầu nối giao lưu giữa người với người." },
          { hanzi: "丰富", pinyin: "fēng fù", tones: [1,4], radical: "丨+ 宀", meaning: "Phong phú, dồi dào", example: "多旅行可以丰富我们的人生阅历。", exPinyin: "Duō lǚxíng kěyǐ fēngfù wǒmen de rénshēng yuèlì.", exViet: "Đi du lịch nhiều giúp làm phong phú thêm vốn sống của chúng ta." },
          { hanzi: "态度", pinyin: "tài du", tones: [4,0], radical: "太 + 广", meaning: "Thái độ", example: "积极的态度往往能带来更好的机会。", exPinyin: "Jījí de tàidù wǎngwǎng néng dàilái gèng hǎo de jīhuì.", exViet: "Thái độ tích cực thường mang đến những cơ hội tốt hơn." }
        ],
        reading: [
          {
            title: "工作与生活的平衡",
            titleViet: "Cân bằng giữa công việc và cuộc sống",
            sentences: [
              { cn: "在现代社会，许多年轻人把大部分时间都花在了工作上，常常感到压力很大。", py: "Zài xiàndài shèhuì, xǔduō niánqīngrén bǎ dàbùfen shíjiān dōu huā zài le gōngzuò shàng, chángcháng gǎndào yālì hěn dà.", vi: "Trong xã hội hiện đại, nhiều bạn trẻ dành phần lớn thời gian cho công việc và thường xuyên cảm thấy áp lực lớn." },
              { cn: "其实，加班时间长并不代表工作效率高，反而容易让人感到疲惫。", py: "Qíshí, jiābān shíjiān cháng bìng bù dàibiǎo gōngzuò xiàolǜ gāo, fǎn'ér róngyì ràng rén gǎndào píbèi.", vi: "Thực ra, làm thêm giờ nhiều không đồng nghĩa hiệu suất cao, trái lại rất dễ khiến con người mệt mỏi." },
              { cn: "只有学会合理安排时间，才能在做好工作的同时，好好享受生活。", py: "Zhǐyào xuéhuì hélǐ ānpái shíjiān, cái néng zài zuòhǎo gōngzuò de tóngshí, hǎohāo xiǎngshòu shēnghuó.", vi: "Chỉ có học cách sắp xếp thời gian hợp lý mới vừa làm tốt công việc vừa tận hưởng cuộc sống trọn vẹn." },
              { cn: "周末不妨放下工作，和朋友交流聊天，或者去大自然散散步。", py: "Zhōumò bùfáng fàngxià gōngzuò, hé péngyou jiāoliú liáotiān, huòzhě qù dàzìrán sànsanbù.", vi: "Cuối tuần hãy thử gác công việc lại, trò chuyện giao lưu cùng bạn bè hoặc đi dạo hòa mình vào thiên nhiên." }
            ]
          }
        ],
        grammar: [
          { formula: "只要 A，就 B (Chỉ cần A thì B)", explain: "Điều kiện đủ.", example: "只要坚持练习，口语就会流利。— Chỉ cần kiên trì luyện, nói sẽ trôi chảy.", note: "Vế sau đi với 就." },
          { formula: "只有 A，才 B (Chỉ có A mới B)", explain: "Điều kiện cần duy nhất.", example: "只有付出努力，才能收获成功。— Chỉ có bỏ công sức mới gặt hái thành công.", note: "Vế sau bắt buộc dùng 才." },
          { formula: "不仅 A，而且 B (Không những A mà còn B)", explain: "Ý nghĩa tăng tiến.", example: "他不仅经验丰富，而且态度谦虚。— Anh ấy không những giàu kinh nghiệm mà thái độ còn khiêm tốn.", note: "Cùng chủ ngữ thì 不仅 đặt sau chủ ngữ." }
        ],
        writing: [
          { char: "坚", pinyin: "jiān", strokes: "7 nét", tip: "Bộ Thổ (土) bên dưới → nền đất vững chắc.", order: "Sổ → Sổ → Ngang phẩy → Chấm → Ngang → Sổ → Ngang" },
          { char: "持", pinyin: "chí", strokes: "9 nét", tip: "Bộ Tài gẩy (扌) nắm giữ bền bỉ → Kiên trì.", order: "Ngang → Sổ móc → Hất → Ngang → Sổ → Ngang → Ngang → Sổ móc → Chấm" },
          { char: "改", pinyin: "gǎi", strokes: "7 nét", tip: "Chữ 己 + Phộc (攵) → sửa đổi, cải thiện.", order: "Ngang gập → Ngang → Sổ cong móc → Phẩy → Ngang → Phẩy → Mác" }
        ],
        quiz: [
          { q: "Điền đúng: 只有认真准备，___ 能通过面试。", options: ["就", "才", "却", "也"], answer: 1 },
          { q: "Từ '态度 (tàidu)' nghĩa là gì?", options: ["Thái độ", "Kinh nghiệm", "Giao lưu", "Phong phú"], answer: 0 },
          { q: "Từ '鼓励 (gǔlì)' nghĩa là gì?", options: ["Phụ trách", "Khích lệ", "Thay đổi", "Tôn trọng"], answer: 1 },
          { q: "Điền từ: 他不仅聪明，___ 很负责任。", options: ["但是", "所以", "而且", "虽然"], answer: 2 }
        ]
      },
      {
        level: 5, code: "HSK 5", tier: "advanced", tierName: "Cao cấp",
        wordsCount: "2.500 từ", duration: "14–16 tuần",
        goal: "Đọc báo chí, hiểu thành ngữ 4 chữ, thuyết trình và viết luận chuyên sâu.",
        lessonTitle: "HSK 5: Thành ngữ tinh hoa & Văn hóa đọc thời đại số",
        lessonDesc: "10 từ vựng & thành ngữ HSK 5 kèm bài đọc nghị luận có dịch nghĩa chuẩn.",
        vocab: [
          { hanzi: "体会", pinyin: "tǐ huì", tones: [3,4], radical: "亻+ 人", meaning: "Thấu hiểu, chiêm nghiệm", example: "经历了这件事，我深有体会。", exPinyin: "Jīnglì le zhè jiàn shì, wǒ shēn yǒu tǐhuì.", exViet: "Trải qua chuyện này, tôi thấm thía sâu sắc." },
          { hanzi: "专心致志", pinyin: "zhuān xīn zhì zhì", tones: [1,1,4,4], radical: "Thành ngữ", meaning: "Chuyên tâm nhất trí", example: "无论做什么都要专心致志。", exPinyin: "Wúlùn zuò shénme dōu yào zhuānxīn-zhìzhì.", exViet: "Bất kể làm gì đều phải chuyên tâm nhất trí." },
          { hanzi: "启发", pinyin: "qǐ fā", tones: [3,1], radical: "口 + 癶", meaning: "Gợi mở, truyền cảm hứng", example: "这本书给了我很大的启发。", exPinyin: "Zhè běn shū gěi le wǒ hěn dà de qǐfā.", exViet: "Cuốn sách này mang lại cho tôi rất nhiều gợi mở." },
          { hanzi: "趋势", pinyin: "qū shì", tones: [1,4], radical: "走 + 力", meaning: "Xu hướng, xu thế", example: "移动学习已成为全球趋势。", exPinyin: "Yídòng xuéxí yǐ chéngwéi quánqiú qūshì.", exViet: "Học qua thiết bị di động đã thành xu thế toàn cầu." },
          { hanzi: "克服", pinyin: "kè fú", tones: [4,2], radical: "十 + 月", meaning: "Khắc phục, vượt qua", example: "只要有信心，就能克服一切障碍。", exPinyin: "Zhǐyào yǒu xìnxīn, jiù néng kèfú yíqiè zhàng'ài.", exViet: "Chỉ cần có niềm tin sẽ vượt qua mọi trở ngại." },
          { hanzi: "珍惜", pinyin: "zhēn xī", tones: [1,1], radical: "王 + 忄", meaning: "Trân trọng", example: "请珍惜当下拥有的一切。", exPinyin: "Qǐng zhēnxī dāngxià yōngyǒu de yíqiè.", exViet: "Hãy trân trọng tất cả những gì đang có hiện tại." },
          { hanzi: "思考", pinyin: "sī kǎo", tones: [1,3], radical: "田 + 耂", meaning: "Suy ngẫm, tư duy", example: "阅读能够培养独立思考的能力。", exPinyin: "Yuèdú nénggòu péiyǎng dúlì sīkǎo de nénglì.", exViet: "Đọc sách có thể rèn luyện khả năng tư duy độc lập." },
          { hanzi: "价值", pinyin: "jià zhí", tones: [4,2], radical: "亻+ 直", meaning: "Giá trị", example: "时间比金钱更有价值。", exPinyin: "Shíjiān bǐ jīnqián gèng yǒu jiàzhí.", exViet: "Thời gian còn có giá trị hơn tiền bạc." },
          { hanzi: "保持", pinyin: "bǎo chí", tones: [3,2], radical: "亻+ 扌", meaning: "Duy trì, giữ gìn", example: "面对困难时要保持冷静。", exPinyin: "Miànduì kùnnan shí yào bǎochí lěngjìng.", exViet: "Khi đối diện khó khăn cần giữ sự bình tĩnh." },
          { hanzi: "目标", pinyin: "mù biāo", tones: [4,1], radical: "目 + 木", meaning: "Mục tiêu", example: "有了明确的目标，学习才更有动力。", exPinyin: "Yǒu le míngquè de mùbiāo, xuéxí cái gèng yǒu dònglì.", exViet: "Có mục tiêu rõ ràng thì việc học mới có thêm động lực." }
        ],
        reading: [
          {
            title: "数字时代的阅读方式",
            titleViet: "Cách đọc sách trong thời đại số",
            sentences: [
              { cn: "如今，越来越多的人习惯在手机或平板电脑上阅读文章，这已经成为一种普遍趋势。", py: "Rújīn, yuèláiyuè duō de rén xíguàn zài shǒujī huò píngbǎn diànnǎo shàng yuèdú wénzhāng, zhè yǐjīng chéngwéi yì zhǒng pǔbiàn qūshì.", vi: "Ngày nay, ngày càng nhiều người quen đọc bài viết trên điện thoại hoặc máy tính bảng, điều này đã trở thành xu thế phổ biến." },
              { cn: "电子阅读不仅携带方便，而且可以随时随地查字典，极大地提高了学习效率。", py: "Diànzǐ yuèdú bùjǐn xiédài fāngbiàn, érqiě kěyǐ suíshí-suídì chá zìdiǎn, jídà de tígāo le xuéxí xiàolǜ.", vi: "Đọc điện tử không chỉ tiện mang theo mà còn tra từ điển mọi lúc mọi nơi, nâng cao hiệu suất học vượt bậc." },
              { cn: "不过，与其只看碎片化的短消息，不如每天抽出时间专心致志地读几页好书。", py: "Búguò, yǔqí zhǐ kàn suìpiànhuà de duǎn xiāoxi, bùrú měitiān chōuchū shíjiān zhuānxīn-zhìzhì de dú jǐ yè hǎo shū.", vi: "Tuy nhiên, thay vì chỉ xem các tin ngắn rời rạc, chi bằng mỗi ngày dành thời gian chuyên tâm đọc vài trang sách hay." },
              { cn: "深度阅读能给我们带来新的启发，让我们学会独立思考，从而实现自我价值。", py: "Shēndù yuèdú néng gěi wǒmen dàilái xīn de qǐfā, ràng wǒmen xuéhuì dúlì sīkǎo, cóng'ér shíxiàn zìwǒ jiàzhí.", vi: "Đọc sâu mang lại những gợi mở mới, giúp ta rèn tư duy độc lập để từ đó khẳng định giá trị bản thân." }
            ]
          }
        ],
        grammar: [
          { formula: "与其 A，不如 B (Thà A chi bằng B)", explain: "Khẳng định lựa chọn B sáng suốt hơn A.", example: "与其羡慕别人，不如努力提升自己。— Thay vì ngưỡng mộ người khác, chi bằng tự nâng cao bản thân.", note: "Dùng nhiều trong văn nghị luận." },
          { formula: "无论 ... 都 ... (Bất kể ... đều ...)", explain: "Kết quả bất biến trong mọi hoàn cảnh.", example: "无论目标多高，一步步走总能到达。— Dù mục tiêu cao đến đâu, đi từng bước rồi cũng tới.", note: "Phải có từ phiếm chỉ hoặc lựa chọn." },
          { formula: "连 + A + 也/都 ... (Ngay cả A cũng...)", explain: "Nhấn mạnh mức độ cực điểm.", example: "连最难的汉字他都能写出来。— Đến chữ Hán khó nhất anh ấy cũng viết ra được.", note: "Rất tự nhiên khi kể chuyện." }
        ],
        writing: [
          { char: "体", pinyin: "tǐ", strokes: "7 nét", tip: "Người (亻) tựa gốc (本) → cơ thể, thể nghiệm.", order: "Phẩy → Sổ → Ngang → Sổ → Phẩy → Mác → Ngang" },
          { char: "会", pinyin: "huì", strokes: "6 nét", tip: "Người tụ họp dưới mái nhà → Hội họp, thấu hiểu.", order: "Phẩy → Mác → Ngang → Ngang → Phẩy gập → Chấm" },
          { char: "志", pinyin: "zhì", strokes: "7 nét", tip: "Kẻ sĩ (士) giữ tấm lòng (心) → Ý chí.", order: "Ngang → Sổ → Ngang → Chấm → Nằm móc → Chấm → Chấm" }
        ],
        quiz: [
          { q: "Thành ngữ '专心致志' nghĩa là gì?", options: ["Mất tập trung", "Tập trung hết lòng", "Nản chí", "Vội vàng"], answer: 1 },
          { q: "Điền đúng: 与其等待机会，___ 主动创造机会。", options: ["不如", "但是", "所以", "而且"], answer: 0 },
          { q: "Từ '价值 (jiàzhí)' nghĩa là gì?", options: ["Mục tiêu", "Suy nghĩ", "Giá trị", "Xu hướng"], answer: 2 },
          { q: "Điền từ: 无论发生什么，我们 ___ 要保持冷静。", options: ["就", "都", "才", "而"], answer: 1 }
        ]
      },
      {
        level: 6, code: "HSK 6", tier: "advanced", tierName: "Cao cấp",
        wordsCount: "5.000+ từ", duration: "16–20 tuần",
        goal: "Thương mại, học thuật, thành ngữ tinh hoa và lập luận sắc bén bậc cao.",
        lessonTitle: "HSK 6: Đổi mới, Kiên định & Tư duy chiến lược",
        lessonDesc: "10 từ vựng & thành ngữ cao cấp cùng bài đọc chuyên sâu có bản dịch song ngữ.",
        vocab: [
          { hanzi: "与时俱进", pinyin: "yǔ shí jù jìn", tones: [3,2,4,4], radical: "Thành ngữ", meaning: "Tiến bộ cùng thời đại", example: "教育方法也需要与时俱进。", exPinyin: "Jiàoyù fāngfǎ yě xūyào yǔshí-jùjìn.", exViet: "Phương pháp giáo dục cũng cần đổi mới theo thời đại." },
          { hanzi: "潜移默化", pinyin: "qián yí mò huà", tones: [2,2,4,4], radical: "Thành ngữ", meaning: "Mưa dầm thấm lâu", example: "良好的家风会潜移默化地影响孩子。", exPinyin: "Liánghǎo de jiāfēng huì qiányí-mòhuà de yǐngxiǎng háizi.", exViet: "Nề nếp gia đình tốt sẽ ảnh hưởng âm thầm tới con trẻ." },
          { hanzi: "精益求精", pinyin: "jīng yì qiú jīng", tones: [1,4,2,1], radical: "Thành ngữ", meaning: "Đã tốt lại muốn tinh thông hơn", example: "对待专业工作必须精益求精。", exPinyin: "Duìdài zhuānyè gōngzuò bìxū jīngyì-qiújīng.", exViet: "Đối với công việc chuyên môn nhất định phải không ngừng hoàn thiện." },
          { hanzi: "统筹", pinyin: "tǒng chóu", tones: [3,2], radical: "纟+ 竹", meaning: "Hoạch định, điều phối tổng thể", example: "领导要善于统筹全局。", exPinyin: "Lǐngdǎo yào shànyú tǒngchóu quánjú.", exViet: "Người lãnh đạo cần giỏi điều phối toàn cục." },
          { hanzi: "突破", pinyin: "tū pò", tones: [1,4], radical: "穴 + 石", meaning: "Đột phá", example: "只有敢于尝试，才能实现自我突破。", exPinyin: "Zhǐyào gǎnyú chángshì, cái néng shíxiàn zìwǒ tūpò.", exViet: "Chỉ có dám thử sức mới tạo nên bước đột phá cho bản thân." },
          { hanzi: "韧性", pinyin: "rèn xìng", tones: [4,4], radical: "韦 + 忄", meaning: "Sự bền bỉ, dẻo dai", example: "心理韧性决定了一个人能走多远。", exPinyin: "Xīnlǐ rènxìng juédìng le yí gè rén néng zǒu duō yuǎn.", exViet: "Độ bền bỉ tâm lý quyết định một người có thể đi xa tới đâu." },
          { hanzi: "洞察", pinyin: "dòng chá", tones: [4,2], radical: "氵+ 宀", meaning: "Thấu suốt, nhìn sâu", example: "他具备敏锐的市场洞察力。", exPinyin: "Tā jùbèi mǐnruì de shìchǎng dòngchálì.", exViet: "Anh ấy sở hữu khả năng thấu suốt thị trường nhạy bén." },
          { hanzi: "融合", pinyin: "róng hé", tones: [2,2], radical: "虫 + 人", meaning: "Hòa hợp, dung hợp", example: "传统文化与现代科技完美融合。", exPinyin: "Chuántǒng wénhuà yǔ xiàndài kējì wánměi rónghé.", exViet: "Văn hóa truyền thống và công nghệ hiện đại hòa quyện hoàn hảo." },
          { hanzi: "严谨", pinyin: "yán jǐn", tones: [2,3], radical: "一 + 讠", meaning: "Nghiêm ngặt, chặt chẽ", example: "科学研究需要极其严谨的态度。", exPinyin: "Kēxué yánjiū xūyào jíqí yánjǐn de tàidù.", exViet: "Nghiên cứu khoa học đòi hỏi thái độ cực kỳ chặt chẽ." },
          { hanzi: "凝聚", pinyin: "níng jù", tones: [2,4], radical: "冫+ 耳", meaning: "Ngưng tụ, gắn kết", example: "共同的目标凝聚了团队的力量。", exPinyin: "Gòngtóng de mùbiāo níngjù le tuánduì de lìliàng.", exViet: "Mục tiêu chung đã gắn kết sức mạnh của cả tập thể." }
        ],
        reading: [
          {
            title: "坚持与创新的力量",
            titleViet: "Sức mạnh của sự kiên trì và đổi mới",
            sentences: [
              { cn: "在快速变革的时代，个人与企业要想立于不败之地，必须做到与时俱进。", py: "Zài kuàisù biàngé de shídài, gèrén yǔ qǐyè yào xiǎng lìyú búbài zhīdì, bìxū zuòdào yǔshí-jùjìn.", vi: "Trong thời đại biến đổi nhanh chóng, cá nhân và doanh nghiệp muốn đứng vững bắt buộc phải tiến bộ cùng thời đại." },
              { cn: "然而，创新并非凭空而来，它往往源于日复一日对专业细节的精益求精。", py: "Rán'ér, chuàngxīn bìngfēi píngkōng ér lái, tā wǎngwǎng yuányú rìfùyírì duì zhuānyè xìjié de jīngyì-qiújīng.", vi: "Tuy nhiên, đổi mới không tự nhiên sinh ra; nó bắt nguồn từ việc ngày qua ngày không ngừng trau chuốt từng chi tiết chuyên môn." },
              { cn: "不仅如此，当面对未知的风险与挑战时，内心的韧性更是突破瓶颈的关键。", py: "Bùjǐn rúcǐ, dāng miànduì wèizhī de fēngxiǎn yǔ tiǎozhàn shí, nèixīn de rènxìng gèng shì tūpò píngjǐng de guānjiàn.", vi: "Không chỉ vậy, khi đối mặt rủi ro và thách thức chưa từng biết, sự bền bỉ nội tại chính là chìa khóa đột phá giới hạn." },
              { cn: "归根结底，将传统智慧与现代技术融合，方能行稳致远。", py: "Guīgēn-jiédǐ, jiāng chuántǒng zhìhuì yǔ xiàndài jìshù rónghé, fāng néng xíngwěn-zhìyuǎn.", vi: "Suy cho cùng, dung hợp trí tuệ truyền thống cùng công nghệ hiện đại mới giúp ta đi vững và vươn xa." }
            ]
          }
        ],
        grammar: [
          { formula: "不仅如此，... (Không chỉ dừng ở đó, ...)", explain: "Mở rộng tầng lập luận văn viết trang trọng.", example: "AI能纠正发音，不仅如此，它还能模拟真实语境。", note: "Thường đứng đầu câu thứ hai sau dấu phẩy." },
          { formula: "鉴于 + Bối cảnh/Nguyên nhân，... (Xét thấy...)", explain: "Văn phong hành chính/chiến lược chỉ căn cứ.", example: "鉴于市场变化，公司决定调整方案。— Xét thấy thị trường biến đổi, công ty điều chỉnh phương án.", note: "Trang trọng cao." },
          { formula: "归根结底 (Suy cho cùng / Tựu trung lại)", explain: "Chốt bản chất cốt lõi của vấn đề.", example: "成功归根结底在于坚持。— Thành công suy cho cùng nằm ở sự kiên trì.", note: "Dùng rất đắt khi kết luận bài viết." }
        ],
        writing: [
          { char: "潜", pinyin: "qián", strokes: "15 nét", tip: "Bộ Thủy (氵) + 替 → lặn sâu dưới nước, tiềm ẩn.", order: "Ba chấm thủy → Phần 替 từ trên xuống" },
          { char: "破", pinyin: "pò", strokes: "10 nét", tip: "Thạch (石 - đá) + Bì (皮) → đập vỡ đá, đột phá.", order: "Ngang → Phẩy → Khẩu → Phần 皮" },
          { char: "韧", pinyin: "rèn", strokes: "7 nét", tip: "Vi (韦) + Đao (刀) → da mềm dai cắt không đứt = bền bỉ.", order: "Phần 韦 → Phần 刃" }
        ],
        quiz: [
          { q: "Thành ngữ '精益求精' nghĩa là gì?", options: ["Làm qua loa", "Đã tốt lại càng muốn hoàn thiện hơn", "Bỏ cuộc sớm", "Nóng vội"], answer: 1 },
          { q: "Cụm '归根结底' dùng khi nào?", options: ["Chào hỏi", "Chốt bản chất cốt lõi", "Xin lỗi", "Hỏi giá"], answer: 1 },
          { q: "Từ '严谨 (yánjǐn)' nghĩa là gì?", options: ["Chặt chẽ, nghiêm ngặt", "Lỏng lẻo", "Đột phá", "Ngưng tụ"], answer: 0 },
          { q: "Chọn từ trang trọng: ___ 目前形势复杂，需谨慎决定。", options: ["鉴于", "与其", "哪怕", "尽管"], answer: 0 }
        ]
      }
    ];

    // ==================== 3. TRẠNG THÁI & KHỞI TẠO ====================
    const DEFAULT_USER = {
      isLoggedIn: false,
      name: "Nguyễn Minh Anh",
      email: "hocvien@quangphu.vn",
      emailVerified: true,
      phone: "0987654321",
      phoneVerified: false,
      linkedSocials: { Google: true, Facebook: false, Zalo: false, Apple: false },
      mfaEnabled: false,
      backupCodes: ["QP84-2910", "QP31-7742", "QP90-5518", "QP12-6034"],
      sessions: [
        { id: 1, device: "Chrome trên Điện thoại / PC", location: "Việt Nam", time: "Đang hoạt động", current: true },
        { id: 2, device: "Safari trên iPhone", location: "TP.HCM, Việt Nam", time: "2 giờ trước", current: false }
      ]
    };

    const DEFAULT_REVIEWS = [
      { id: 1, name: "Trần Bảo Ngọc", category: "Bài đọc & Dịch tiếng Việt", rating: 5, comment: "Có mục Bài đọc tiếng Trung kèm nút ẩn hiện Pinyin và bản dịch tiếng Việt từng câu rất tiện tự học trên điện thoại!", date: "Hôm qua" },
      { id: 2, name: "Lê Hoàng Nam", category: "Từ vựng & Câu dài", rating: 5, comment: "Thanh tìm kiếm gõ không dấu cũng tìm được cả mấy câu giao tiếp dài như đi nhà hàng, phỏng vấn. Quá xịn!", date: "2 ngày trước" },
      { id: 3, name: "Phạm Thu Hà", category: "Giao diện điện thoại & 2FA", rating: 5, comment: "Mở trên điện thoại có thanh nút bấm ở dưới dễ dùng như app thật, bật chế độ Tối ban đêm dịu mắt hẳn.", date: "3 ngày trước" }
    ];

    const todayKey = new Date().toISOString().slice(0, 10);

    let state = {
      activeLevel: 1,
      activeTab: "vocab",
      activeWriteIdx: 0,
      showWriteGuide: true,
      showAllReadingViet: {}, // { "1-0": false }
      shownSentences: {},     // { "1-0-2": true }
      filterTier: "all",
      theme: localStorage.getItem("quangphu_theme") || "light",
      user: JSON.parse(localStorage.getItem("quangphu_user")) || DEFAULT_USER,
      progress: JSON.parse(localStorage.getItem("quangphu_progress")) || { 1: 45, 2: 20, 3: 10, 4: 0, 5: 0, 6: 0 },
      streak: Number(localStorage.getItem("quangphu_streak")) || 1,
      lastDailyDate: localStorage.getItem("quangphu_daily_date") || "",
      geminiKey: localStorage.getItem("quangphu_gemini_key") || "",
      reports: JSON.parse(localStorage.getItem("quangphu_reports")) || [],
      reviews: JSON.parse(localStorage.getItem("quangphu_reviews")) || DEFAULT_REVIEWS,
      selectedRating: 5,
      authMode: "login",
      securityTab: "profile",
      chatHistory: [
        { role: "ai", text: "你好 (Nǐ hǎo)! Chào mừng bạn đến với **Tiếng Trung Quang Phú**!\nMình là **Cô Tiểu Hoa (Gia sư AI)**. Bạn có thể hỏi từ vựng, nhờ mình giải thích câu dài trong bài đọc, hoặc gửi câu tiếng Trung để kiểm tra ngữ pháp nhé!" }
      ]
    };

    function saveState() {
      localStorage.setItem("quangphu_user", JSON.stringify(state.user));
      localStorage.setItem("quangphu_progress", JSON.stringify(state.progress));
      localStorage.setItem("quangphu_reports", JSON.stringify(state.reports));
      localStorage.setItem("quangphu_reviews", JSON.stringify(state.reviews));
      localStorage.setItem("quangphu_streak", String(state.streak));
      localStorage.setItem("quangphu_daily_date", state.lastDailyDate);
    }

    function normalizeText(str) {
      return String(str || "")
        .normalize("NFD")
        .replace(/[\u0300-\u036f]/g, "")
        .replace(/đ/g, "d")
        .replace(/Đ/g, "D")
        .toLowerCase();
    }

    // ==================== 4. SÁNG / TỐI & TIỆN ÍCH ====================
    function applyTheme() {
      const htmlEl = document.documentElement;
      const btn = document.getElementById("theme-toggle-btn");
      if (state.theme === "dark") {
        htmlEl.classList.add("dark");
        btn.innerHTML = `☀️ <span class="hidden sm:inline">Sáng</span>`;
      } else {
        htmlEl.classList.remove("dark");
        btn.innerHTML = `🌙 <span class="hidden sm:inline">Tối</span>`;
      }
      const canvas = document.getElementById("writing-canvas");
      if (canvas) canvas.getContext("2d").strokeStyle = state.theme === "dark" ? "#F8FAFC" : "#1E293B";
    }

    function toggleTheme() {
      state.theme = state.theme === "light" ? "dark" : "light";
      localStorage.setItem("quangphu_theme", state.theme);
      applyTheme();
      showToast(state.theme === "dark" ? "Đã bật chế độ Tối dịu mắt" : "Đã bật chế độ Sáng rõ nét", "info");
    }

    function showToast(msg, type = "success") {
      const container = document.getElementById("toast-container");
      const colors = { success: "bg-emerald-600 text-white", error: "bg-rose-600 text-white", info: "bg-slate-800 text-white", warning: "bg-amber-500 text-white" };
      const el = document.createElement("div");
      el.className = `${colors[type] || colors.info} px-4 py-3 rounded-xl shadow-lg text-xs sm:text-sm font-semibold`;
      el.textContent = msg;
      container.appendChild(el);
      setTimeout(() => el.remove(), 3200);
    }

    function speakChinese(text) {
      if (!("speechSynthesis" in window)) return showToast("Thiết bị chưa hỗ trợ đọc giọng nói.", "warning");
      window.speechSynthesis.cancel();
      const utter = new SpeechSynthesisUtterance(text);
      utter.lang = "zh-CN";
      utter.rate = 0.85;
      window.speechSynthesis.speak(utter);
    }

    function renderColoredPinyin(pinyin, tones) {
      if (!pinyin) return "";
      return pinyin.split(" ").map((p, idx) => {
        const t = (tones && tones[idx] !== undefined) ? tones[idx] : 0;
        return `<span class="tone-${t} font-semibold">${p}</span>`;
      }).join(" ");
    }

    function maskEmail(e) { const [u, d] = e.split("@"); return d ? u.slice(0,2) + "***@" + d : e; }
    function maskPhone(p) { return (!p || p.length < 7) ? "Chưa có" : p.slice(0,3) + "****" + p.slice(-3); }

    // ==================== 5. TÌM KIẾM THÔNG MINH (TỪ VỰNG + CÂU DÀI + BÀI ĐỌC) ====================
    function quickFillSearch(txt) {
      const inp = document.getElementById("quick-search-input");
      inp.value = txt;
      handleQuickSearch(txt);
      inp.focus();
    }

    function handleQuickSearch(query) {
      const box = document.getElementById("quick-search-results");
      const raw = query.trim();
      if (!raw) { box.classList.add("hidden"); return; }
      const q = normalizeText(raw);
      const results = [];

      // 1. Tìm trong Kho Câu dài giao tiếp thực tế
      LONG_SENTENCES.forEach((s, idx) => {
        if (
          s.hanzi.includes(raw) ||
          normalizeText(s.pinyin).includes(q) ||
          normalizeText(s.viet).includes(q) ||
          normalizeText(s.topic).includes(q)
        ) {
          results.push({ type: "sentence", badge: `Câu dài · ${s.topic}`, hsk: s.hsk, hanzi: s.hanzi, pinyin: s.pinyin, viet: s.viet, refType: "long", refIdx: idx });
        }
      });

      // 2. Tìm trong Từ vựng & Câu ví dụ dài của HSK 1-6
      HSK_DATA.forEach(lvl => {
        lvl.vocab.forEach((v, vIdx) => {
          if (v.hanzi.includes(raw) || normalizeText(v.pinyin).includes(q) || normalizeText(v.meaning).includes(q)) {
            results.push({ type: "vocab", badge: "Từ vựng", hsk: lvl.code, hanzi: v.hanzi, pinyin: v.pinyin, viet: v.meaning, levelNum: lvl.level, refType: "vocab", refIdx: vIdx });
          }
          if (v.example.includes(raw) || normalizeText(v.exPinyin).includes(q) || normalizeText(v.exViet).includes(q)) {
            results.push({ type: "example", badge: "Câu ví dụ dài", hsk: lvl.code, hanzi: v.example, pinyin: v.exPinyin, viet: v.exViet, levelNum: lvl.level, refType: "example", refIdx: vIdx });
          }
        });
        // 3. Tìm cả câu trong Bài đọc hiểu
        (lvl.reading || []).forEach((p, pIdx) => {
          p.sentences.forEach((st, sIdx) => {
            if (st.cn.includes(raw) || normalizeText(st.py).includes(q) || normalizeText(st.vi).includes(q)) {
              results.push({ type: "reading", badge: `Bài đọc · ${p.titleViet}`, hsk: lvl.code, hanzi: st.cn, pinyin: st.py, viet: st.vi, levelNum: lvl.level, refType: "reading", pIdx, sIdx });
            }
          });
        });
      });

      box.classList.remove("hidden");
      if (!results.length) {
        box.innerHTML = `<div class="p-4 text-xs text-slate-500">Không tìm thấy "${raw}". Bấm <button onclick="sendQuickAI(document.getElementById('quick-search-input').value); document.getElementById('quick-search-results').classList.add('hidden'); document.getElementById('ai-tutor-panel').scrollIntoView({behavior:'smooth'});" class="text-teal-600 font-bold underline">Hỏi Cô Tiểu Hoa AI</button> để được dịch & giải thích ngay!</div>`;
        return;
      }

      window._lastSearchResults = results.slice(0, 20);
      box.innerHTML = window._lastSearchResults.map((m, i) => {
        const badgeCls = m.type === "vocab" ? "bg-rose-100 text-rose-700" : m.type === "reading" ? "bg-indigo-100 text-indigo-700" : "bg-teal-100 text-teal-700";
        return `
          <div class="p-3 hover:bg-slate-50 flex flex-col gap-1.5">
            <div class="flex items-center justify-between gap-2">
              <div class="flex flex-wrap items-center gap-1.5">
                <span class="text-[10px] px-2 py-0.5 rounded-full font-extrabold ${badgeCls}">${m.badge}</span>
                <span class="text-[10px] px-2 py-0.5 rounded bg-slate-100 font-bold text-slate-600">${m.hsk}</span>
              </div>
              <div class="flex items-center gap-1 shrink-0">
                <button type="button" onclick="speakSearchResult(${i})" class="px-2 py-1 rounded-lg bg-slate-100 hover:bg-rose-100 text-[11px] font-bold">🔊 Nghe</button>
                <button type="button" onclick="askAISearchResult(${i})" class="px-2 py-1 rounded-lg bg-teal-50 text-teal-700 text-[11px] font-bold">🤖 AI</button>
              </div>
            </div>
            <div class="hanzi text-base sm:text-lg font-bold text-slate-900 leading-snug">${m.hanzi}</div>
            <div class="text-xs font-medium text-rose-600">${m.pinyin}</div>
            <div class="text-xs text-slate-600">👉 ${m.viet}</div>
          </div>
        `;
      }).join("");
    }

    function speakSearchResult(i) {
      const item = window._lastSearchResults?.[i];
      if (item) speakChinese(item.hanzi);
    }
    function askAISearchResult(i) {
      const item = window._lastSearchResults?.[i];
      if (!item) return;
      document.getElementById("quick-search-results").classList.add("hidden");
      sendQuickAI(`Giải thích cấu trúc và từ vựng trong câu/từ này: ${item.hanzi}`);
      document.getElementById("ai-tutor-panel").scrollIntoView({ behavior: "smooth" });
    }

    // ==================== 6. HEADER & LỘ TRÌNH HSK ====================
    function renderHeaderAuth() {
      const container = document.getElementById("header-auth-area");
      if (state.user.isLoggedIn) {
        container.innerHTML = `
          <button onclick="openSecurityModal('profile')" class="flex items-center gap-1.5 pl-1 pr-2.5 py-1 rounded-xl border border-slate-200 bg-white">
            <div class="w-7 h-7 rounded-lg bg-rose-600 text-white font-bold text-xs flex items-center justify-center">${state.user.name.trim().slice(-1).toUpperCase()}</div>
            <span class="hidden sm:inline text-xs font-bold text-slate-800 max-w-[85px] truncate">${state.user.name}</span>
          </button>
          <button onclick="logoutUser()" class="px-2 py-1.5 rounded-xl text-xs font-bold text-slate-500">Thoát</button>
        `;
      } else {
        container.innerHTML = `
          <button onclick="openAuthModal('login')" class="px-2.5 py-1.5 rounded-xl text-xs font-bold text-slate-700 hover:bg-slate-100">Đăng nhập</button>
          <button onclick="openAuthModal('register')" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-rose-600 text-white">Đăng ký</button>
        `;
      }
    }

    function filterLevels(tier) {
      state.filterTier = tier;
      ["all", "beginner", "intermediate", "advanced"].forEach(t => {
        document.getElementById(`filter-${t}`).className = t === tier
          ? "px-3 py-1.5 rounded-lg bg-rose-600 text-white shrink-0"
          : "px-3 py-1.5 rounded-lg text-slate-600 shrink-0";
      });
      renderHSKCards();
    }

    function renderHSKCards() {
      const grid = document.getElementById("hsk-cards-grid");
      const items = HSK_DATA.filter(x => state.filterTier === "all" || x.tier === state.filterTier);
      grid.innerHTML = items.map(item => {
        const isActive = item.level === state.activeLevel;
        const pct = state.progress[item.level] || 0;
        const badge = item.tier === "beginner" ? "bg-amber-500/10 text-amber-600 border-amber-300" : item.tier === "intermediate" ? "bg-teal-500/10 text-teal-600 border-teal-300" : "bg-indigo-500/10 text-indigo-600 border-indigo-300";
        return `
          <div onclick="selectLevel(${item.level})" class="cursor-pointer bg-white rounded-2xl p-4 sm:p-5 border-2 ${isActive ? 'border-rose-500 ring-4 ring-rose-500/10' : 'border-slate-200'} shadow-sm transition flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between gap-2 mb-2">
                <span class="px-2.5 py-1 rounded-xl bg-slate-900 text-white text-xs font-extrabold">${item.code}</span>
                <span class="px-2.5 py-0.5 rounded-full border text-[11px] font-bold ${badge}">${item.tierName}</span>
              </div>
              <h3 class="font-bold text-slate-900 text-sm sm:text-base">${item.lessonTitle}</h3>
              <p class="text-xs text-slate-600 mt-1">${item.goal}</p>
              <div class="grid grid-cols-3 gap-1.5 mt-3 py-2 px-2 bg-slate-50 rounded-xl text-[11px] font-semibold text-slate-700 text-center">
                <div>📚 ${item.vocab.length} từ</div>
                <div>📰 ${(item.reading||[]).length} bài đọc</div>
                <div>⏱️ ${item.duration}</div>
              </div>
            </div>
            <div class="mt-3">
              <div class="flex justify-between text-[11px] font-bold text-slate-500 mb-1"><span>Tiến độ</span><span class="text-rose-600">${pct}%</span></div>
              <div class="h-2 bg-slate-100 rounded-full overflow-hidden"><div class="h-full bg-gradient-to-r from-rose-500 to-amber-400 rounded-full" style="width:${pct}%"></div></div>
            </div>
          </div>
        `;
      }).join("");
    }

    function selectLevel(level) {
      state.activeLevel = level;
      state.activeWriteIdx = 0;
      renderHSKCards();
      renderLessonContent();
      document.getElementById("workspace").scrollIntoView({ behavior: "smooth", block: "start" });
    }

    // ==================== 7. BÀI HỌC + VĂN BẢN ĐỌC HIỂU & DỊCH TIẾNG VIỆT ====================
    function switchLessonTab(tab) {
      state.activeTab = tab;
      ["vocab", "reading", "grammar", "writing", "quiz", "daily"].forEach(t => {
        const btn = document.getElementById(`tab-btn-${t}`);
        if (t === tab) {
          btn.className = t === "daily"
            ? "shrink-0 px-3 py-2 rounded-xl text-xs font-bold bg-amber-500 text-white"
            : "shrink-0 px-3 py-2 rounded-xl text-xs font-bold bg-rose-600 text-white";
        } else {
          btn.className = t === "daily"
            ? "shrink-0 px-3 py-2 rounded-xl text-xs font-bold bg-amber-500/15 text-amber-700"
            : "shrink-0 px-3 py-2 rounded-xl text-xs font-bold bg-slate-100 text-slate-700";
        }
      });
      renderLessonContent();
    }

    function getDailyQuestions() {
      let seed = 0;
      for (let i = 0; i < todayKey.length; i++) seed += todayKey.charCodeAt(i) * (i + 1);
      const allV = HSK_DATA.flatMap(x => x.vocab);
      const pool = [];
      HSK_DATA.forEach(lvl => lvl.vocab.forEach(v => {
        const wrongOpts = allV.filter(w => w.hanzi !== v.hanzi).map(w => w.meaning);
        const pick3 = [
          wrongOpts[(seed + lvl.level) % wrongOpts.length],
          wrongOpts[(seed + lvl.level * 3 + 5) % wrongOpts.length],
          wrongOpts[(seed + lvl.level * 7 + 11) % wrongOpts.length]
        ];
        const pos = (seed + v.hanzi.charCodeAt(0)) % 4;
        const opts = [...pick3]; opts.splice(pos, 0, v.meaning);
        pool.push({ hsk: lvl.code, q: `Từ "${v.hanzi}" (${v.pinyin}) nghĩa là gì?`, options: opts, answer: pos, hanzi: v.hanzi });
      }));
      const daily = [];
      for (let i = 0; i < 5; i++) daily.push(pool[(seed * (i + 2) + i * 7) % pool.length]);
      return daily;
    }

    function renderLessonContent() {
      const lesson = HSK_DATA.find(x => x.level === state.activeLevel) || HSK_DATA[0];
      const showPinyin = document.getElementById("toggle-pinyin").checked;
      document.getElementById("active-level-badge").textContent = lesson.code;
      document.getElementById("active-tier-badge").textContent = lesson.tierName;
      document.getElementById("active-lesson-title").textContent = lesson.lessonTitle;
      document.getElementById("active-lesson-desc").textContent = lesson.lessonDesc;

      const container = document.getElementById("lesson-tab-content");

      if (state.activeTab === "vocab") {
        container.innerHTML = `<div class="space-y-3">` + lesson.vocab.map((v, idx) => `
          <div class="p-3.5 sm:p-4 rounded-2xl border border-slate-200 bg-slate-50/60">
            <div class="flex flex-wrap items-start justify-between gap-2">
              <div>
                <div class="flex flex-wrap items-baseline gap-2.5">
                  <span class="hanzi text-2xl sm:text-3xl font-bold text-slate-900">${v.hanzi}</span>
                  ${showPinyin ? `<span class="text-sm sm:text-base">${renderColoredPinyin(v.pinyin, v.tones)}</span>` : ""}
                </div>
                <div class="text-sm font-bold text-slate-800 mt-1">${v.meaning}</div>
                <div class="text-[11px] text-slate-500">Bộ thủ: <span class="font-semibold text-slate-700">${v.radical}</span></div>
              </div>
              <div class="flex gap-1.5">
                <button onclick="speakVocab(${lesson.level}, ${idx})" class="px-2.5 py-1.5 rounded-xl bg-white border border-slate-200 text-xs font-bold text-slate-700">🔊 Nghe</button>
                <button onclick="askAIVocab(${lesson.level}, ${idx})" class="px-2.5 py-1.5 rounded-xl bg-teal-500/15 text-xs font-bold text-teal-700">🤖 AI</button>
              </div>
            </div>
            <div class="mt-2.5 pt-2.5 border-t border-slate-200 flex items-center justify-between gap-2">
              <div class="text-xs space-y-0.5 min-w-0">
                <div class="hanzi font-semibold text-slate-900 text-sm break-words">${v.example}</div>
                ${showPinyin ? `<div class="text-rose-600 font-medium break-words">${v.exPinyin}</div>` : ""}
                <div class="text-slate-600 break-words">👉 ${v.exViet}</div>
              </div>
              <button onclick="speakVocabExample(${lesson.level}, ${idx})" class="shrink-0 px-2.5 py-1.5 rounded-lg bg-slate-100 text-xs font-bold text-slate-700">🔊 Câu</button>
            </div>
          </div>
        `).join("") + `</div>`;
      } else if (state.activeTab === "reading") {
        const passages = lesson.reading || [];
        container.innerHTML = `
          <div class="space-y-5">
            <div class="p-3 rounded-xl bg-teal-500/10 border border-teal-200 text-xs text-teal-800">
              💡 <strong>Cách luyện đọc hiệu quả:</strong> Thử tắt <em>Hiện Pinyin</em> ở trên để tự đọc chữ Hán trước, sau đó chạm vào <strong>từng câu</strong> hoặc bấm <strong>👁️ Xem bản dịch Tiếng Việt</strong> để kiểm tra lại nghĩa!
            </div>
            ${passages.map((p, pIdx) => {
              const pKey = `${lesson.level}-${pIdx}`;
              const showFullViet = !!state.showAllReadingViet[pKey];
              return `
                <div class="p-4 sm:p-5 rounded-2xl border border-slate-200 bg-slate-50/50 space-y-3.5">
                  <div class="flex flex-wrap items-start justify-between gap-2 pb-3 border-b border-slate-200">
                    <div>
                      <span class="text-[10px] font-extrabold uppercase px-2 py-0.5 rounded bg-rose-100 text-rose-700">Bài đọc ${pIdx + 1} · ${lesson.code}</span>
                      <h4 class="hanzi text-lg sm:text-xl font-extrabold text-slate-900 mt-1">${p.title}</h4>
                      ${showFullViet ? `<div class="text-xs font-bold text-teal-700">${p.titleViet}</div>` : `<div class="text-[11px] text-slate-400 italic">(Đang ẩn tiêu đề tiếng Việt)</div>`}
                    </div>
                    <div class="flex flex-wrap gap-1.5">
                      <button onclick="speakReadingFull(${lesson.level}, ${pIdx})" class="px-3 py-1.5 rounded-xl bg-white border border-slate-200 text-xs font-bold text-slate-700">🔊 Đọc cả bài</button>
                      <button onclick="toggleReadingViet('${pKey}')" class="px-3 py-1.5 rounded-xl text-xs font-bold ${showFullViet ? 'bg-teal-600 text-white' : 'bg-teal-500/15 text-teal-700'}">
                        ${showFullViet ? '🙈 Ẩn dịch TV' : '👁️ Xem dịch Tiếng Việt'}
                      </button>
                    </div>
                  </div>

                  <!-- Từng câu văn bản để đọc & chạm xem dịch -->
                  <div class="space-y-2.5">
                    ${p.sentences.map((st, sIdx) => {
                      const sKey = `${lesson.level}-${pIdx}-${sIdx}`;
                      const showSent = showFullViet || !!state.shownSentences[sKey];
                      return `
                        <div class="p-3 rounded-xl bg-white border border-slate-200 space-y-1">
                          <div class="flex items-start justify-between gap-2">
                            <p class="hanzi text-base sm:text-lg font-medium text-slate-900 leading-relaxed">${st.cn}</p>
                            <div class="flex gap-1 shrink-0">
                              <button onclick="speakReadingSentence(${lesson.level}, ${pIdx}, ${sIdx})" title="Nghe câu này" class="px-2 py-1 rounded-lg bg-slate-100 text-xs font-bold">🔊</button>
                              <button onclick="toggleSentenceViet('${sKey}')" title="Xem/ẩn dịch câu này" class="px-2 py-1 rounded-lg bg-amber-50 text-amber-700 text-[11px] font-bold">${showSent ? 'Ẩn' : 'Dịch'}</button>
                            </div>
                          </div>
                          ${showPinyin ? `<p class="text-xs text-rose-600 font-medium">${st.py}</p>` : ""}
                          ${showSent ? `<p class="text-xs sm:text-sm text-teal-700 font-semibold pt-1 border-t border-slate-100">🇻🇳 ${st.vi}</p>` : ""}
                        </div>
                      `;
                    }).join("")}
                  </div>

                  <!-- Toàn bộ bản dịch Tiếng Việt gộp gọn để đối chiếu lại -->
                  ${showFullViet ? `
                    <div class="p-3.5 rounded-xl bg-emerald-500/10 border border-emerald-200 text-xs sm:text-sm space-y-1">
                      <div class="font-extrabold text-emerald-700">🇻🇳 Bản dịch Tiếng Việt trọn bài:</div>
                      <p class="text-slate-700 leading-relaxed">${p.sentences.map(s => s.vi).join(" ")}</p>
                    </div>
                  ` : ""}
                </div>
              `;
            }).join("")}
          </div>
        `;
      } else if (state.activeTab === "grammar") {
        container.innerHTML = `<div class="space-y-3.5">` + lesson.grammar.map((g, i) => `
          <div class="p-4 sm:p-5 rounded-2xl border border-slate-200 bg-slate-50/60 space-y-2">
            <span class="inline-block px-2.5 py-1 rounded-lg bg-amber-500/15 text-amber-700 text-xs font-extrabold">Ngữ pháp ${i + 1}</span>
            <div class="text-sm sm:text-lg font-extrabold text-slate-900">${g.formula}</div>
            <p class="text-xs sm:text-sm text-slate-700">${g.explain}</p>
            <div class="p-3 rounded-xl bg-white border border-slate-200 text-xs sm:text-sm font-semibold text-slate-900">💡 Ví dụ: ${g.example}</div>
            <div class="text-xs text-rose-600 bg-rose-500/10 px-3 py-2 rounded-xl">⚠️ <strong>Lưu ý:</strong> ${g.note}</div>
          </div>
        `).join("") + `</div>`;
      } else if (state.activeTab === "writing") {
        const wList = lesson.writing;
        const w = wList[state.activeWriteIdx] || wList[0];
        container.innerHTML = `
          <div class="space-y-4">
            <div class="flex flex-wrap items-center gap-2">
              <span class="text-xs font-bold text-slate-500">Chọn chữ (${lesson.code}):</span>
              ${wList.map((item, idx) => `
                <button onclick="state.activeWriteIdx=${idx}; renderLessonContent();" class="hanzi px-3.5 py-1.5 rounded-xl text-lg font-bold border-2 ${idx === state.activeWriteIdx ? 'border-rose-500 bg-rose-500/10 text-rose-600' : 'border-slate-200 bg-white text-slate-800'}">${item.char}</button>
              `).join("")}
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-12 gap-4 items-center p-4 rounded-2xl border border-slate-200 bg-slate-50/60">
              <div class="sm:col-span-5 flex flex-col items-center gap-2">
                <div class="relative w-[210px] h-[210px] rounded-2xl border-2 border-rose-400 bg-white tianzige overflow-hidden">
                  <div class="${state.showWriteGuide ? '' : 'hidden'} absolute inset-0 flex items-center justify-center hanzi text-[140px] font-bold text-slate-400/25 pointer-events-none select-none">${w.char}</div>
                  <canvas id="writing-canvas" width="210" height="210" class="relative z-10 cursor-crosshair w-full h-full"></canvas>
                </div>
                <div class="flex gap-1.5 text-xs font-bold">
                  <button type="button" onclick="clearWritingCanvas()" class="px-3 py-1.5 rounded-lg bg-rose-600 text-white">Xóa viết lại</button>
                  <button type="button" onclick="state.showWriteGuide=!state.showWriteGuide; renderLessonContent();" class="px-3 py-1.5 rounded-lg bg-slate-200 text-slate-800">${state.showWriteGuide ? 'Ẩn chữ mờ' : 'Hiện chữ mờ'}</button>
                </div>
              </div>
              <div class="sm:col-span-7 space-y-2.5 text-xs sm:text-sm">
                <div class="flex flex-wrap items-center gap-2">
                  <span class="hanzi text-3xl sm:text-4xl font-bold text-slate-900">${w.char}</span>
                  <span class="font-bold text-rose-600">(${w.pinyin})</span>
                  <span class="px-2 py-0.5 rounded-lg bg-slate-200 text-xs font-bold text-slate-800">${w.strokes}</span>
                  <button type="button" onclick="speakWriteChar(${lesson.level}, ${state.activeWriteIdx})" class="px-2.5 py-1 rounded-lg bg-white border border-slate-200 text-xs font-bold">🔊 Nghe</button>
                </div>
                <div class="p-3 rounded-xl bg-white border border-slate-200"><strong class="text-teal-600">🧩 Chiết tự:</strong> ${w.tip}</div>
                <div class="p-3 rounded-xl bg-white border border-slate-200"><strong>✍️ Thứ tự nét:</strong> ${w.order}</div>
              </div>
            </div>
          </div>
        `;
        initWritingCanvas();
      } else if (state.activeTab === "quiz") {
        container.innerHTML = `
          <form onsubmit="submitLessonQuiz(event)" class="space-y-3">
            ${lesson.quiz.map((q, qi) => `
              <div class="p-3.5 rounded-2xl border border-slate-200 bg-slate-50/50 space-y-2">
                <div class="font-bold text-xs sm:text-sm text-slate-900">Câu ${qi + 1}: ${q.q}</div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                  ${q.options.map((opt, oi) => `
                    <label class="flex items-center gap-2 p-2.5 rounded-xl bg-white border border-slate-200 cursor-pointer text-xs sm:text-sm font-medium">
                      <input type="radio" name="quiz-${qi}" value="${oi}" required class="accent-rose-600" />
                      <span>${opt}</span>
                    </label>
                  `).join("")}
                </div>
              </div>
            `).join("")}
            <button type="submit" class="w-full sm:w-auto px-5 py-2.5 rounded-xl bg-rose-600 text-white font-bold text-sm">Chấm điểm ${lesson.code}</button>
            <div id="quiz-result-box" class="hidden p-3.5 rounded-xl text-xs sm:text-sm font-bold"></div>
          </form>
        `;
      } else if (state.activeTab === "daily") {
        const dailyQs = getDailyQuestions();
        const doneToday = state.lastDailyDate === todayKey;
        container.innerHTML = `
          <div class="space-y-3.5">
            <div class="p-3.5 rounded-2xl bg-amber-500/10 border border-amber-300 flex flex-wrap items-center justify-between gap-2">
              <div>
                <div class="font-extrabold text-xs sm:text-sm text-amber-700">🔥 Thử thách ngày ${todayKey}</div>
                <div class="text-[11px] text-slate-600">Đề tự cập nhật mỗi ngày từ kho HSK 1–6.</div>
              </div>
              <span class="px-2.5 py-1 rounded-full text-[11px] font-extrabold ${doneToday ? 'bg-emerald-600 text-white' : 'bg-amber-500 text-white'}">
                ${doneToday ? '✓ Đã xong hôm nay' : 'Chưa làm'}
              </span>
            </div>
            <form onsubmit="submitDailyQuiz(event)" class="space-y-3">
              ${dailyQs.map((q, qi) => `
                <div class="p-3.5 rounded-2xl border border-slate-200 bg-slate-50/50 space-y-2">
                  <div class="flex items-center justify-between gap-2">
                    <span class="font-bold text-xs sm:text-sm text-slate-900">Câu ${qi + 1} [${q.hsk}]: ${q.q}</span>
                    <button type="button" onclick="speakDailyItem(${qi})" class="px-2 py-1 rounded-lg bg-white border border-slate-200 text-xs font-bold shrink-0">🔊</button>
                  </div>
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                    ${q.options.map((opt, oi) => `
                      <label class="flex items-center gap-2 p-2.5 rounded-xl bg-white border border-slate-200 cursor-pointer text-xs sm:text-sm font-medium">
                        <input type="radio" name="daily-${qi}" value="${oi}" required class="accent-amber-500" />
                        <span>${opt}</span>
                      </label>
                    `).join("")}
                  </div>
                </div>
              `).join("")}
              <button type="submit" class="w-full sm:w-auto px-5 py-2.5 rounded-xl bg-amber-500 text-white font-bold text-sm">Nộp bài tập hôm nay</button>
              <div id="daily-result-box" class="hidden p-3.5 rounded-xl text-xs sm:text-sm font-bold"></div>
            </form>
          </div>
        `;
      }
    }

    function toggleReadingViet(pKey) {
      state.showAllReadingViet[pKey] = !state.showAllReadingViet[pKey];
      renderLessonContent();
    }
    function toggleSentenceViet(sKey) {
      state.shownSentences[sKey] = !state.shownSentences[sKey];
      renderLessonContent();
    }
    function speakReadingFull(lvl, pIdx) {
      const p = HSK_DATA.find(x => x.level === lvl)?.reading?.[pIdx];
      if (p) speakChinese(p.sentences.map(s => s.cn).join(" "));
    }
    function speakReadingSentence(lvl, pIdx, sIdx) {
      const s = HSK_DATA.find(x => x.level === lvl)?.reading?.[pIdx]?.sentences?.[sIdx];
      if (s) speakChinese(s.cn);
    }
    function speakVocab(lvl, idx) { const v = HSK_DATA.find(x => x.level === lvl)?.vocab[idx]; if (v) speakChinese(v.hanzi); }
    function speakVocabExample(lvl, idx) { const v = HSK_DATA.find(x => x.level === lvl)?.vocab[idx]; if (v) speakChinese(v.example); }
    function speakWriteChar(lvl, idx) { const w = HSK_DATA.find(x => x.level === lvl)?.writing[idx]; if (w) speakChinese(w.char); }
    function speakDailyItem(qi) { const q = getDailyQuestions()[qi]; if (q) speakChinese(q.hanzi); }
    function askAIVocab(lvl, idx) {
      const v = HSK_DATA.find(x => x.level === lvl)?.vocab[idx];
      if (v) { sendQuickAI(`Giải thích chi tiết từ ${v.hanzi}`); document.getElementById("ai-tutor-panel").scrollIntoView({ behavior: "smooth" }); }
    }

    function initWritingCanvas() {
      const canvas = document.getElementById("writing-canvas");
      if (!canvas) return;
      const ctx = canvas.getContext("2d");
      ctx.lineWidth = 7; ctx.lineCap = "round"; ctx.lineJoin = "round";
      ctx.strokeStyle = state.theme === "dark" ? "#F8FAFC" : "#1E293B";
      let drawing = false;
      function getPos(e) {
        const r = canvas.getBoundingClientRect();
        return { x: (e.clientX - r.left) * (canvas.width / r.width), y: (e.clientY - r.top) * (canvas.height / r.height) };
      }
      canvas.onpointerdown = e => { drawing = true; canvas.setPointerCapture(e.pointerId); const p = getPos(e); ctx.beginPath(); ctx.moveTo(p.x, p.y); };
      canvas.onpointermove = e => { if (!drawing) return; const p = getPos(e); ctx.lineTo(p.x, p.y); ctx.stroke(); };
      canvas.onpointerup = () => { drawing = false; };
      canvas.onpointercancel = () => { drawing = false; };
    }
    function clearWritingCanvas() { const c = document.getElementById("writing-canvas"); if (c) c.getContext("2d").clearRect(0, 0, c.width, c.height); }

    function submitLessonQuiz(e) {
      e.preventDefault();
      const lesson = HSK_DATA.find(x => x.level === state.activeLevel);
      let correct = 0;
      lesson.quiz.forEach((q, qi) => {
        const c = document.querySelector(`input[name="quiz-${qi}"]:checked`);
        if (c && Number(c.value) === q.answer) correct++;
      });
      const box = document.getElementById("quiz-result-box");
      box.classList.remove("hidden");
      if (correct === lesson.quiz.length) {
        box.className = "p-3.5 rounded-xl text-xs sm:text-sm font-bold bg-emerald-500/15 text-emerald-600 border border-emerald-300";
        box.textContent = `🎉 Tuyệt vời! Đúng ${correct}/${lesson.quiz.length} câu (+25% tiến độ ${lesson.code})`;
        state.progress[lesson.level] = Math.min(100, (state.progress[lesson.level] || 0) + 25);
        saveState(); renderHSKCards();
      } else {
        box.className = "p-3.5 rounded-xl text-xs sm:text-sm font-bold bg-amber-500/15 text-amber-600 border border-amber-300";
        box.textContent = `Bạn đúng ${correct}/${lesson.quiz.length} câu. Xem lại bài rồi thử lại nhé!`;
      }
    }

    function submitDailyQuiz(e) {
      e.preventDefault();
      const qs = getDailyQuestions();
      let correct = 0;
      qs.forEach((q, qi) => {
        const c = document.querySelector(`input[name="daily-${qi}"]:checked`);
        if (c && Number(c.value) === q.answer) correct++;
      });
      const box = document.getElementById("daily-result-box");
      box.classList.remove("hidden");
      if (correct >= 4) {
        if (state.lastDailyDate !== todayKey) { state.streak++; state.lastDailyDate = todayKey; saveState(); updateStatsUI(); }
        box.className = "p-3.5 rounded-xl text-xs sm:text-sm font-bold bg-emerald-500/15 text-emerald-600 border border-emerald-300";
        box.textContent = `🔥 Xuất sắc! Đúng ${correct}/${qs.length} câu ngày ${todayKey}. Chuỗi học: ${state.streak} ngày!`;
      } else {
        box.className = "p-3.5 rounded-xl text-xs sm:text-sm font-bold bg-amber-500/15 text-amber-600 border border-amber-300";
        box.textContent = `Đạt ${correct}/${qs.length} câu. Cần từ 4/5 câu để cộng chuỗi ngày học!`;
      }
    }

    function updateStatsUI() {
      const totalV = HSK_DATA.reduce((sum, l) => sum + l.vocab.length, 0);
      document.getElementById("stat-total-vocab").textContent = `${totalV} Từ lõi`;
      document.getElementById("stat-streak").textContent = `🔥 ${state.streak} ngày`;
      document.getElementById("stat-today-date").textContent = `Đề mới: ${todayKey}`;
    }

    // ==================== 8. GIA SƯ AI (TÌM ĐƯỢC CẢ TỪ VỰNG, CÂU DÀI & BÀI ĐỌC) ====================
    function renderChatMessages() {
      const box = document.getElementById("ai-chat-messages");
      document.getElementById("ai-mode-status").textContent = state.geminiKey
        ? "Chế độ: Kết nối thật Gemini 3.8 Flash"
        : "Chế độ: Gia sư AI thông minh";

      box.innerHTML = state.chatHistory.map(m => {
        const formatted = m.text.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>').replace(/\n/g, '<br/>');
        if (m.role === "user") return `<div class="flex justify-end"><div class="max-w-[85%] px-3.5 py-2 rounded-2xl rounded-tr-xs bg-rose-600 text-white text-xs sm:text-sm leading-relaxed">${formatted}</div></div>`;
        return `<div class="flex justify-start gap-2"><div class="w-7 h-7 rounded-full bg-teal-600 text-white flex items-center justify-center text-xs font-bold shrink-0 mt-1">AI</div><div class="max-w-[88%] px-3.5 py-2.5 rounded-2xl rounded-tl-xs bg-white border border-slate-200 text-slate-800 text-xs sm:text-sm leading-relaxed">${formatted}</div></div>`;
      }).join("");
      box.scrollTop = box.scrollHeight;
    }

    function sendQuickAI(text) {
      document.getElementById("ai-chat-input").value = text;
      handleSendAI(new Event("submit"));
    }

    async function handleSendAI(e) {
      e.preventDefault();
      const inp = document.getElementById("ai-chat-input");
      const text = inp.value.trim();
      if (!text) return;
      inp.value = "";
      state.chatHistory.push({ role: "user", text });
      renderChatMessages();

      const btn = document.getElementById("ai-send-btn");
      btn.disabled = true; btn.textContent = "...";
      try {
        let reply = state.geminiKey ? await callRealGeminiAPI(text) : (await new Promise(r => setTimeout(r, 280)), generateSmartLocalReply(text));
        state.chatHistory.push({ role: "ai", text: reply });
      } catch (err) {
        state.chatHistory.push({ role: "ai", text: `⚠️ *(Lỗi Gemini Key: ${err.message} — Đã chuyển sang Gia sư nội bộ)*\n\n${generateSmartLocalReply(text)}` });
      } finally {
        btn.disabled = false; btn.textContent = "Gửi";
        renderChatMessages();
      }
    }

    async function callRealGeminiAPI(userPrompt) {
      const lesson = HSK_DATA.find(x => x.level === state.activeLevel);
      const sys = `Bạn là Cô Tiểu Hoa, gia sư tiếng Trung 1-1 tại Tiếng Trung Quang Phú (đang xem ${lesson.code}). Luôn trả lời bằng tiếng Việt rõ ràng, mọi chữ/câu tiếng Trung phải kèm Pinyin có dấu thanh và dịch nghĩa tiếng Việt.`;
      for (const model of ["gemini-3.8-flash", "gemini-flash-latest"]) {
        const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent?key=${encodeURIComponent(state.geminiKey)}`, {
          method: "POST", headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ systemInstruction: { parts: [{ text: sys }] }, contents: [{ role: "user", parts: [{ text: userPrompt }] }] })
        });
        const data = await res.json();
        if (res.ok) return data.candidates?.[0]?.content?.parts?.[0]?.text || "Chưa có phản hồi.";
        if (res.status === 400 || res.status === 403) throw new Error(data.error?.message || `HTTP ${res.status}`);
      }
      throw new Error("Không kết nối được Gemini API.");
    }

    function generateSmartLocalReply(q) {
      const nq = normalizeText(q);
      const allVocab = HSK_DATA.flatMap(l => l.vocab.map(v => ({ ...v, hsk: l.code })));
      const foundWords = allVocab.filter(v => q.includes(v.hanzi) || nq.includes(normalizeText(v.meaning)) || nq.includes(normalizeText(v.pinyin)));

      if (foundWords.length > 0 && !nq.includes("hoi thoai") && !nq.includes("phan tich")) {
        return foundWords.slice(0, 2).map(v =>
          `📖 **${v.hanzi} (${v.pinyin}) — [${v.hsk}]:**\n• **Nghĩa:** ${v.meaning} | **Bộ thủ:** ${v.radical}\n• **Câu ví dụ:** ${v.example}\n  *(${v.exPinyin})*\n  👉 ${v.exViet}`
        ).join("\n\n");
      }
      if (/[\u4e00-\u9fff]/.test(q)) {
        const notes = [];
        if (q.includes("把")) notes.push("• **Câu chữ 把**: Đưa tân ngữ lên trước động từ để nhấn mạnh sự tác động.");
        if (q.includes("被")) notes.push("• **Câu bị động 被**: Diễn tả chủ ngữ chịu tác động.");
        if (q.includes("只要") || q.includes("只有")) notes.push("• **Câu điều kiện**: Phân biệt `只要...就...` (chỉ cần) và `只有...才...` (chỉ có... mới...).");
        if (q.includes("虽然") || q.includes("但是")) notes.push("• **Cặp tương phản 虽然...但是...**: Tuy... nhưng...");
        if (q.includes("每天") || q.includes("都")) notes.push("• **每天 / 都**: Diễn tả thói quen lặp lại đều đặn.");
        if (q.includes("了")) notes.push("• **Trợ từ 了**: Chỉ hành động đã hoàn thành hoặc thay đổi trạng thái.");
        if (!notes.length) notes.push("• Câu mang cấu trúc **Chủ ngữ + Động từ + Tân ngữ** rõ ràng, mạch lạc.");
        return `✏️ **Phân tích câu tiếng Trung:**\n${notes.join("\n")}${foundWords.length ? `\n\n**Từ vựng nhận diện:** ${foundWords.map(v => `${v.hanzi} (${v.meaning})`).join(", ")}` : ""}`;
      }
      if (nq.includes("hoi thoai") || nq.includes("goi mon")) {
        return `💬 **Hội thoại Nhà hàng (HSK 1–3):**\n👩 Cô AI: **你好！请问你今天想吃点儿什么？**\n*(Nǐ hǎo! Qǐngwèn nǐ jīntiān xiǎng chī diǎnr shénme?)* — Xin chào! Hôm nay bạn muốn ăn gì?\n\n👉 Bạn trả lời: **我要一碗牛肉面和一杯热茶，多少钱？** *(Cho tôi một tô mì bò và trà nóng, bao nhiêu tiền?)*`;
      }
      if (nq.includes("dich") || nq.includes("bac kinh")) {
        return `🔄 **Mẫu câu dịch gợi ý:**\n**我想下个月去北京旅游。**\n*(Wǒ xiǎng xià gè yuè qù Běijīng lǚyóu.)*\n👉 Tôi muốn tháng sau đi Bắc Kinh du lịch.\n\n*(Gắn **🔑 Gemini Key** ở góc trên để AI dịch tự do mọi câu dài nhé!)*`;
      }
      const cur = HSK_DATA.find(x => x.level === state.activeLevel) || HSK_DATA[0];
      return `📚 **Ôn tập ${cur.code}:**\n${cur.vocab.slice(0,3).map(v => `• **${v.hanzi}** (${v.pinyin}) — ${v.meaning}`).join("\n")}\n\n💡 Bạn hãy gõ bất kỳ **chữ Hán** hoặc **câu tiếng Trung** nào để mình giải thích ngay!`;
    }

    function openGeminiKeyModal() { document.getElementById("gemini-key-input").value = state.geminiKey; document.getElementById("gemini-modal").classList.remove("hidden"); }
    function saveGeminiKey() { state.geminiKey = document.getElementById("gemini-key-input").value.trim(); localStorage.setItem("quangphu_gemini_key", state.geminiKey); closeModal("gemini-modal"); renderChatMessages(); showToast("Đã lưu Gemini API Key!", "success"); }
    function clearGeminiKey() { state.geminiKey = ""; localStorage.removeItem("quangphu_gemini_key"); document.getElementById("gemini-key-input").value = ""; closeModal("gemini-modal"); renderChatMessages(); showToast("Đã chuyển về Gia sư nội bộ.", "info"); }

    // ==================== 9. GỬI THÔNG TIN HỌC VIÊN & PHẢN HỒI ĐÁNH GIÁ ====================
    function prefillReportForm() {
      if (state.user.isLoggedIn) {
        document.getElementById("rep-name").value = state.user.name || "";
        document.getElementById("rep-phone").value = state.user.phone || "";
        document.getElementById("rep-email").value = state.user.email || "";
        document.getElementById("rev-name").value = state.user.name || "";
      }
    }
    function buildProgressSummary() { return HSK_DATA.map(l => `${l.code}: ${state.progress[l.level] || 0}%`).join(", "); }

    async function submitStudentReport(e) {
      e.preventDefault();
      const report = {
        id: Date.now(), time: new Date().toLocaleString("vi-VN"),
        name: document.getElementById("rep-name").value.trim(),
        phone: document.getElementById("rep-phone").value.trim(),
        email: document.getElementById("rep-email").value.trim(),
        target: document.getElementById("rep-target").value,
        note: document.getElementById("rep-note").value.trim(),
        streak: state.streak, progressSummary: buildProgressSummary()
      };
      state.reports.unshift(report); saveState(); renderSubmittedReports();
      const webhook = document.getElementById("admin-webhook-url").value.trim();
      if (webhook) {
        try {
          const res = await fetch(webhook, { method: "POST", headers: { "Content-Type": "application/json", "Accept": "application/json" }, body: JSON.stringify(report) });
          if (res.ok) return showToast("✅ Đã gửi thông tin học viên lên Webhook!", "success");
        } catch { return showToast("Đã lưu cục bộ (Webhook lỗi). Hãy thử Mở app Email hoặc Xuất CSV.", "warning"); }
      }
      showToast("✅ Đã ghi nhận thông tin & tiến độ học viên!", "success");
    }

    function sendViaEmailApp() {
      const to = document.getElementById("admin-email-target").value.trim() || "quangphu.center@gmail.com";
      const name = document.getElementById("rep-name").value.trim() || state.user.name;
      const phone = document.getElementById("rep-phone").value.trim() || state.user.phone;
      const email = document.getElementById("rep-email").value.trim() || state.user.email;
      const target = document.getElementById("rep-target").value;
      const note = document.getElementById("rep-note").value.trim();
      window.location.href = `mailto:${to}?subject=${encodeURIComponent(`[Tiếng Trung Quang Phú] Báo cáo học viên: ${name}`)}&body=${encodeURIComponent(`Họ tên: ${name}\nSĐT/Zalo: ${phone}\nEmail: ${email}\nMục tiêu: ${target}\nChuỗi học: ${state.streak} ngày\nTiến độ: ${buildProgressSummary()}\nGhi chú: ${note || "Không có"}`)}`;
    }

    function exportReportsCSV() {
      if (!state.reports.length) return showToast("Chưa có báo cáo nào để xuất!", "warning");
      const header = ["Thoi gian", "Ho ten", "SDT", "Email", "Muc tieu", "Chuoi ngay", "Tien do", "Ghi chu"];
      const rows = state.reports.map(r => [r.time, r.name, r.phone, r.email, r.target, r.streak, r.progressSummary, r.note].map(v => `"${String(v||"").replace(/"/g,'""')}"`).join(","));
      const blob = new Blob(["\uFEFF" + [header.join(","), ...rows].join("\n")], { type: "text/csv;charset=utf-8;" });
      const a = document.createElement("a"); a.href = URL.createObjectURL(blob); a.download = `bao-cao-hoc-vien-${todayKey}.csv`; a.click();
    }

    function renderSubmittedReports() {
      document.getElementById("reports-count").textContent = state.reports.length;
      const list = document.getElementById("submitted-reports-list");
      list.innerHTML = state.reports.length ? state.reports.map(r => `
        <div class="p-2.5 rounded-xl border border-slate-200 bg-slate-50/60 text-xs space-y-0.5">
          <div class="flex justify-between font-bold text-slate-900"><span>👤 ${r.name} (${r.phone}) · ${r.target}</span><span class="text-slate-400 font-normal">${r.time}</span></div>
          <div class="text-slate-600">📊 ${r.progressSummary} · 🔥 ${r.streak} ngày</div>
        </div>
      `).join("") : `<div class="text-xs text-slate-400 italic">Chưa có báo cáo nào được gửi.</div>`;
    }

    function setRating(n) {
      state.selectedRating = n;
      const btns = document.getElementById("star-rating-picker").children;
      for (let i = 0; i < btns.length; i++) btns[i].className = i < n ? "text-amber-400" : "text-slate-300";
    }
    function submitReview(e) {
      e.preventDefault();
      state.reviews.unshift({ id: Date.now(), name: document.getElementById("rev-name").value.trim(), category: document.getElementById("rev-category").value, rating: state.selectedRating, comment: document.getElementById("rev-comment").value.trim(), date: "Vừa xong" });
      saveState(); document.getElementById("rev-comment").value = ""; renderReviews();
      showToast("Cảm ơn đánh giá của bạn!", "success");
    }
    function renderReviews() {
      const avg = (state.reviews.reduce((s, r) => s + r.rating, 0) / state.reviews.length).toFixed(1);
      document.getElementById("avg-rating-score").textContent = `${avg} ★`;
      document.getElementById("total-reviews-count").textContent = `${state.reviews.length} đánh giá`;
      document.getElementById("reviews-list").innerHTML = state.reviews.map(r => `
        <div class="p-3 rounded-2xl border border-slate-200 bg-slate-50/50 space-y-1">
          <div class="flex justify-between text-xs"><span class="font-extrabold text-slate-900">${r.name} <span class="font-normal text-slate-500">· ${r.category}</span></span><span class="font-bold text-amber-500">${"★".repeat(r.rating)}${"☆".repeat(5-r.rating)}</span></div>
          <p class="text-xs text-slate-700">${r.comment}</p>
        </div>
      `).join("");
    }

    // ==================== 10. TÀI KHOẢN, MXH & BẢO MẬT 2FA ====================
    function openAuthModal(m = "login") { switchAuthMode(m); document.getElementById("auth-modal").classList.remove("hidden"); }
    function closeModal(id) { document.getElementById(id).classList.add("hidden"); }
    function switchAuthMode(m) {
      state.authMode = m; const isReg = m === "register";
      document.getElementById("auth-modal-title").textContent = isReg ? "Tạo tài khoản mới" : "Đăng nhập Tiếng Trung Quang Phú";
      document.getElementById("auth-submit-btn").textContent = isReg ? "Đăng ký & Xác thực" : "Đăng nhập an toàn";
      document.getElementById("auth-tab-login").className = !isReg ? "py-2 rounded-lg bg-white text-slate-900 shadow-xs" : "py-2 rounded-lg text-slate-600";
      document.getElementById("auth-tab-register").className = isReg ? "py-2 rounded-lg bg-white text-slate-900 shadow-xs" : "py-2 rounded-lg text-slate-600";
      document.getElementById("register-name-group").classList.toggle("hidden", !isReg);
      document.getElementById("register-phone-group").classList.toggle("hidden", !isReg);
      document.getElementById("password-strength-box").classList.toggle("hidden", !isReg);
      const t = document.getElementById("register-terms-group"); t.classList.toggle("hidden", !isReg); t.classList.toggle("flex", isReg);
    }
    function togglePasswordVisibility(id, btn) { const i = document.getElementById(id); i.type = i.type === "password" ? "text" : "password"; btn.textContent = i.type === "password" ? "Hiện" : "Ẩn"; }
    function evaluatePasswordStrength(pw) {
      const bar = document.getElementById("password-strength-bar"), txt = document.getElementById("password-strength-text");
      let s = 0; if (pw.length >= 8) s++; if (/[A-Z]/.test(pw)) s++; if (/[0-9]/.test(pw)) s++; if (/[^A-Za-z0-9]/.test(pw)) s++;
      const st = [{w:"25%",c:"bg-rose-500",l:"Yếu"},{w:"50%",c:"bg-amber-500",l:"Trung bình"},{w:"75%",c:"bg-blue-500",l:"Khá mạnh"},{w:"100%",c:"bg-emerald-500",l:"Rất mạnh"}][Math.max(0,s-1)];
      bar.style.width = pw ? st.w : "0%"; bar.className = `h-full transition-all ${st.c}`; txt.textContent = pw ? st.l : "Gồm chữ hoa, thường, số & ký tự đặc biệt";
    }
    function handleAuthSubmit(e) {
      e.preventDefault();
      const email = document.getElementById("auth-email").value.trim();
      if (state.authMode === "register") {
        if (!document.getElementById("auth-terms").checked) return showToast("Hãy đồng ý Điều khoản & Chính sách bảo mật!", "error");
        state.user.name = document.getElementById("auth-name").value.trim() || "Học viên mới";
        state.user.phone = document.getElementById("auth-phone").value.trim() || "0987654321";
        state.user.email = email; state.user.isLoggedIn = true; saveState(); closeModal("auth-modal"); renderHeaderAuth(); prefillReportForm();
        return showToast("Đăng ký thành công!", "success");
      }
      state.user.email = email;
      if (state.user.mfaEnabled) { closeModal("auth-modal"); document.getElementById("mfa-login-code").value = ""; document.getElementById("mfa-challenge-modal").classList.remove("hidden"); }
      else { state.user.isLoggedIn = true; saveState(); closeModal("auth-modal"); renderHeaderAuth(); prefillReportForm(); showToast("Đăng nhập thành công!", "success"); }
    }
    function verifyLogin2FA(e) {
      e.preventDefault();
      const code = document.getElementById("mfa-login-code").value.trim();
      if (code === "123456" || state.user.backupCodes.includes(code)) { state.user.isLoggedIn = true; saveState(); closeModal("mfa-challenge-modal"); renderHeaderAuth(); prefillReportForm(); showToast("Xác thực 2FA thành công!", "success"); }
      else showToast("Mã chưa đúng (thử 123456)!", "error");
    }
    function handleSocialLogin(p) {
      state.user.linkedSocials[p] = true;
      if (state.user.mfaEnabled) { closeModal("auth-modal"); document.getElementById("mfa-challenge-modal").classList.remove("hidden"); }
      else { state.user.isLoggedIn = true; saveState(); closeModal("auth-modal"); renderHeaderAuth(); prefillReportForm(); showToast(`Đăng nhập qua ${p} thành công!`, "success"); }
    }
    function logoutUser() { state.user.isLoggedIn = false; saveState(); renderHeaderAuth(); showToast("Đã đăng xuất.", "info"); }
    function openSecurityModal(tab = "profile") {
      if (!state.user.isLoggedIn) { showToast("Hãy đăng nhập trước!", "info"); return openAuthModal("login"); }
      switchSecurityTab(tab); document.getElementById("security-modal").classList.remove("hidden");
    }
    function switchSecurityTab(tab) {
      state.securityTab = tab;
      ["profile", "security", "sessions"].forEach(t => {
        document.getElementById(`sec-tab-${t}`).className = t === tab ? "shrink-0 px-3.5 py-2 rounded-t-xl bg-white border border-b-0 border-slate-200 text-rose-600" : "shrink-0 px-3.5 py-2 rounded-t-xl text-slate-600";
      });
      renderSecurityModalBody();
    }
    function renderSecurityModalBody() {
      const body = document.getElementById("security-modal-body"), u = state.user;
      if (state.securityTab === "profile") {
        body.innerHTML = `<div class="grid sm:grid-cols-2 gap-4"><div class="p-4 rounded-2xl border border-slate-200 bg-slate-50/50 space-y-3"><div class="font-bold text-sm">Thông tin tài khoản</div><input id="prof-name" type="text" value="${u.name}" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm" /><input id="prof-email" type="email" value="${u.email}" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm" /><div class="flex gap-2"><input id="prof-phone" type="tel" value="${u.phone}" class="flex-1 px-3 py-2 rounded-xl border border-slate-200 text-sm" /><button onclick="verifyPhoneOTP()" class="px-3 rounded-xl bg-rose-50 text-rose-600 text-xs font-bold">${u.phoneVerified?'✓ Đã xác thực':'Xác minh'}</button></div><button onclick="saveProfileChanges()" class="w-full py-2 rounded-xl bg-rose-600 text-white font-bold text-xs">Lưu hồ sơ</button></div><div class="p-4 rounded-2xl border border-slate-200 bg-white space-y-2"><div class="font-bold text-sm">Liên kết Mạng xã hội</div>${["Google","Facebook","Zalo","Apple"].map(s=>`<div class="flex justify-between items-center p-2.5 rounded-xl border border-slate-200 text-xs font-bold"><span>${s} (${u.linkedSocials[s]?'Đã liên kết':'Chưa'})</span><button onclick="toggleSocialLink('${s}')" class="px-3 py-1 rounded-lg ${u.linkedSocials[s]?'bg-rose-50 text-rose-600':'bg-teal-600 text-white'}">${u.linkedSocials[s]?'Hủy':'Liên kết'}</button></div>`).join("")}</div></div>`;
      } else if (state.securityTab === "security") {
        let sc = 40 + (u.emailVerified?20:0) + (u.phoneVerified?15:0) + (u.mfaEnabled?25:0);
        body.innerHTML = `<div class="p-4 rounded-2xl border ${u.mfaEnabled?'border-emerald-300 bg-emerald-500/10':'border-amber-300 bg-amber-500/10'}"><div class="flex justify-between font-extrabold text-sm mb-2"><span>An toàn: ${sc}/100</span><span>${u.mfaEnabled?'🛡️ 2FA Bật':'⚠️ Chưa bật 2FA'}</span></div><div class="h-2 bg-white rounded-full overflow-hidden"><div class="h-full ${u.mfaEnabled?'bg-emerald-500':'bg-amber-500'}" style="width:${sc}%"></div></div></div><div class="p-4 rounded-2xl border border-slate-200 space-y-3"><div class="flex justify-between items-center"><h4 class="font-bold text-sm">Bảo mật 2 lớp (2FA)</h4><button onclick="toggle2FAStatus()" class="px-3 py-1.5 rounded-xl text-xs font-bold ${u.mfaEnabled?'bg-rose-50 text-rose-600':'bg-teal-600 text-white'}">${u.mfaEnabled?'Tắt 2FA':'Bật 2FA'}</button></div><div class="flex flex-wrap gap-2"><input id="setup-2fa-otp" type="text" maxlength="6" placeholder="Mã 123456" class="px-3 py-2 rounded-xl border border-slate-200 text-sm font-bold w-36" /><button onclick="confirmEnable2FA()" class="px-4 py-2 rounded-xl bg-teal-600 text-white text-xs font-bold">Kích hoạt</button><button onclick="downloadBackupCodes()" class="px-3 py-2 rounded-xl bg-slate-100 text-xs font-bold">⬇️ Mã dự phòng</button></div></div>`;
      } else {
        body.innerHTML = `<div class="space-y-3"><div class="flex justify-between items-center"><h4 class="font-bold text-sm">Thiết bị đăng nhập</h4><button onclick="signOutAllOtherDevices()" class="px-3 py-1.5 rounded-xl bg-rose-50 text-rose-600 text-xs font-bold">Đăng xuất thiết bị lạ</button></div>${u.sessions.map(s=>`<div class="p-3 rounded-xl border border-slate-200 text-xs"><div class="font-bold">${s.device} ${s.current?'(Hiện tại)':''}</div><div class="text-slate-500">${s.location} · ${s.time}</div></div>`).join("")}</div>`;
      }
    }
    function saveProfileChanges() { state.user.name = document.getElementById("prof-name").value.trim()||state.user.name; state.user.email = document.getElementById("prof-email").value.trim(); state.user.phone = document.getElementById("prof-phone").value.trim(); saveState(); renderHeaderAuth(); renderSecurityModalBody(); prefillReportForm(); showToast("Đã lưu hồ sơ!", "success"); }
    function verifyPhoneOTP() { state.user.phoneVerified = true; saveState(); renderSecurityModalBody(); showToast("Đã xác thực SĐT!", "success"); }
    function toggleSocialLink(p) { state.user.linkedSocials[p] = !state.user.linkedSocials[p]; saveState(); renderSecurityModalBody(); showToast(`Đã cập nhật ${p}.`, "info"); }
    function toggle2FAStatus() { if (state.user.mfaEnabled) { state.user.mfaEnabled = false; saveState(); renderSecurityModalBody(); showToast("Đã tắt 2FA.", "warning"); } else showToast("Nhập 123456 rồi bấm Kích hoạt!", "info"); }
    function confirmEnable2FA() { if (document.getElementById("setup-2fa-otp").value.trim() === "123456") { state.user.mfaEnabled = true; saveState(); renderSecurityModalBody(); showToast("🛡️ Đã bật 2FA!", "success"); } else showToast("Nhập 123456!", "error"); }
    function downloadBackupCodes() { const b = new Blob(["MÃ DỰ PHÒNG 2FA - TIẾNG TRUNG QUANG PHÚ\n" + state.user.backupCodes.join("\n")], { type: "text/plain;charset=utf-8" }); const a = document.createElement("a"); a.href = URL.createObjectURL(b); a.download = "quang-phu-backup-codes.txt"; a.click(); }
    function signOutAllOtherDevices() { state.user.sessions = state.user.sessions.filter(s => s.current); saveState(); renderSecurityModalBody(); showToast("Đã đăng xuất các thiết bị khác!", "success"); }

    // KHỞI CHẠY
    applyTheme(); renderHeaderAuth(); renderHSKCards(); renderLessonContent(); renderChatMessages(); updateStatsUI(); prefillReportForm(); renderSubmittedReports(); renderReviews(); setRating(5);
  </script>
</body>
</html>
