    <!DOCTYPE html>
<html lang="vi" class="light">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>QuizLab - Tạo &amp; Ôn Tập Trắc Nghiệm AI</title>
    <!-- Tải Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Be Vietnam Pro & Inter hỗ trợ tiếng Việt sắc nét -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700;800&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Be Vietnam Pro"', 'Inter', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style>
        body {
            font-family: 'Be Vietnam Pro', 'Inter', sans-serif;
        }
        /* Ẩn input file đúng chuẩn .sr-only: TUYỆT ĐỐI KHÔNG dùng display: none để <label for="..."> luôn bấm được trên iOS/iframe */
        .sr-file-input {
            position: absolute;
            width: 1px;
            height: 1px;
            padding: 0;
            margin: -1px;
            overflow: hidden;
            clip: rect(0, 0, 0, 0);
            white-space: nowrap;
            border: 0;
            opacity: 0;
            pointer-events: none;
        }
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(148, 163, 184, 0.45);
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(148, 163, 184, 0.75);
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-fade-in {
            animation: fadeIn 0.22s ease-out forwards;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-100 min-h-screen flex flex-col transition-colors duration-200">

    <!-- CÁC INPUT FILE CỐ ĐỊNH (Dùng <label for="..."> trực tiếp, không gọi .click() bằng JS) -->
    <input id="singleImageInput" type="file" accept="image/*" class="sr-file-input">
    <input id="attachImageInput" type="file" accept="image/*" class="sr-file-input">
    <input id="multiImageInput" type="file" accept="image/*" multiple class="sr-file-input">
    <input id="libraryUploadInput" type="file" accept="image/*" multiple class="sr-file-input">
    <input id="deckJsonFileInput" type="file" accept="application/json,.json" class="sr-file-input">
    <input id="backupFileInput" type="file" accept="application/json,.json" class="sr-file-input">

    <!-- Thanh điều hướng trên cùng (Header) -->
    <header class="sticky top-0 z-30 bg-white/85 dark:bg-slate-900/85 backdrop-blur-md border-b border-slate-200 dark:border-slate-800">
        <div class="max-w-7xl mx-auto px-3 sm:px-6 h-16 flex items-center justify-between gap-2 sm:gap-3">
            <div class="flex items-center gap-2 sm:gap-3 min-w-0">
                <button type="button" id="mobileMenuBtn" class="lg:hidden p-2 rounded-xl text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition shrink-0" aria-label="Mở danh sách bộ đề">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/></svg>
                </button>
                <div class="flex items-center gap-2.5 min-w-0">
                    <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-indigo-500 to-violet-600 flex items-center justify-center text-white shadow-sm shrink-0">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                    </div>
                    <div class="hidden sm:block min-w-0">
                        <h1 class="font-bold text-lg leading-tight tracking-tight">QuizLab</h1>
                        <p class="text-[11px] text-slate-500 dark:text-slate-400 truncate">IndexedDB · Hỗ trợ 10 GB</p>
                    </div>
                </div>
            </div>

            <!-- Chuyển đổi chế độ -->
            <div class="flex items-center bg-slate-100 dark:bg-slate-800 p-1 rounded-xl shrink-0">
                <button type="button" id="tabManageBtn" class="px-2.5 sm:px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all">Quản lý</button>
                <button type="button" id="tabStudyBtn" class="px-2.5 sm:px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all">Ôn tập</button>
                <button type="button" id="tabHistoryBtn" class="px-2.5 sm:px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all">Lịch sử</button>
            </div>

            <!-- Nút Lưu trữ & Sáng / Tối -->
            <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
                <button type="button" id="openStorageModalBtn" class="inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-2 rounded-xl bg-indigo-50 dark:bg-indigo-950/60 hover:bg-indigo-100 dark:hover:bg-indigo-900/60 text-indigo-700 dark:text-indigo-300 border border-indigo-200/80 dark:border-indigo-800/60 text-xs font-semibold transition" title="Quản lý lưu trữ IndexedDB 10 GB &amp; đồng bộ">
                    <span id="headerStatusDot" class="w-2 h-2 rounded-full bg-emerald-500 shrink-0"></span>
                    <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 7v10c0 2.21 3.582 4 8 4s8-1.79 8-4V7M4 7c0 2.21 3.582 4 8 4s8-1.79 8-4M4 7c0-2.21 3.582-4 8-4s8 1.79 8 4m0 5c0 2.21-3.582 4-8 4s-8-1.79-8-4"/></svg>
                    <span id="headerStorageLabel" class="hidden md:inline">0 B / 10 GB</span>
                </button>
                <button type="button" id="themeToggleBtn" class="p-2 sm:p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700 transition" title="Đổi giao diện Sáng/Tối" aria-label="Đổi giao diện Sáng/Tối">
                    <svg id="sunIcon" class="w-5 h-5 hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"/></svg>
                    <svg id="moonIcon" class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"/></svg>
                </button>
            </div>
        </div>
    </header>

    <!-- Khung nội dung chính -->
    <div class="flex-1 max-w-7xl w-full mx-auto flex relative">
        <div id="sidebarOverlay" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-40 hidden lg:hidden"></div>

        <!-- Sidebar quản lý Bộ đề -->
        <aside id="sidebar" class="fixed lg:sticky top-0 lg:top-16 left-0 z-50 lg:z-10 w-72 h-full lg:h-[calc(100vh-4rem)] bg-white dark:bg-slate-900 border-r border-slate-200 dark:border-slate-800 flex flex-col transform -translate-x-full lg:translate-x-0 transition-transform duration-200">
            <div class="p-4 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between">
                <h2 class="font-bold text-xs uppercase tracking-wider text-slate-500 dark:text-slate-400">Bộ đề của bạn</h2>
                <button type="button" id="createDeckBtn" class="inline-flex items-center gap-1 px-2.5 py-1.5 rounded-lg bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition shadow-xs">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"/></svg>
                    Tạo mới
                </button>
            </div>

            <div id="deckList" class="flex-1 overflow-y-auto p-3 space-y-1.5"></div>

            <!-- Chân sidebar: Trạng thái IndexedDB 10 GB -->
            <div class="p-3 border-t border-slate-200 dark:border-slate-800 bg-slate-50/70 dark:bg-slate-900/90 space-y-2">
                <button type="button" id="sidebarStorageBtn" class="w-full flex flex-col gap-1.5 px-3 py-2.5 rounded-xl bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-indigo-400 dark:hover:border-indigo-600 text-left transition">
                    <div class="flex items-center justify-between gap-2 w-full">
                        <div class="flex items-center gap-2 min-w-0">
                            <span id="sidebarStatusDot" class="w-2 h-2 rounded-full bg-emerald-500 shrink-0"></span>
                            <span id="sidebarStatusText" class="text-[11px] font-semibold text-slate-700 dark:text-slate-200 truncate">IndexedDB · Sẵn sàng</span>
                        </div>
                        <svg class="w-3.5 h-3.5 text-slate-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/></svg>
                    </div>
                    <div class="w-full h-1.5 bg-slate-100 dark:bg-slate-700 rounded-full overflow-hidden">
                        <div id="sidebarStorageMiniBar" class="h-full bg-indigo-600 rounded-full transition-all duration-300" style="width: 1%"></div>
                    </div>
                    <div id="sidebarStorageBytes" class="text-[10px] text-slate-500 dark:text-slate-400">0 B / 10 GB</div>
                </button>
                <div class="flex items-center justify-between px-1 text-[11px] text-slate-400 dark:text-slate-500">
                    <span id="sidebarCloudLabel" class="truncate">Chưa kết nối Cloud</span>
                    <button type="button" id="sidebarCloudActionBtn" class="font-semibold text-indigo-600 dark:text-indigo-400 hover:underline shrink-0">Cloud</button>
                </div>
            </div>
        </aside>

        <!-- Khu vực hiển thị chính -->
        <main class="flex-1 min-w-0 p-4 sm:p-6 lg:p-8">

            <!-- ==================== TAB 1: QUẢN LÝ CÂU HỎI ==================== -->
            <section id="manageView" class="space-y-6 animate-fade-in">
                <!-- Trạng thái trống khi chưa có bộ đề nào -->
                <div id="noDecksEmptyState" class="hidden max-w-2xl mx-auto mt-6 sm:mt-12 bg-white dark:bg-slate-900 p-8 sm:p-10 rounded-3xl border border-slate-200 dark:border-slate-800 shadow-sm text-center space-y-6">
                    <div class="w-16 h-16 mx-auto rounded-2xl bg-indigo-50 dark:bg-indigo-950/60 text-indigo-600 dark:text-indigo-400 flex items-center justify-center">
                        <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"/></svg>
                    </div>
                    <div class="space-y-2">
                        <h2 class="text-2xl font-bold text-slate-900 dark:text-white">Chưa có bộ đề nào</h2>
                        <p class="text-sm text-slate-500 dark:text-slate-400 max-w-md mx-auto leading-relaxed">
                            Dữ liệu được lưu bằng <strong>IndexedDB</strong> (mục tiêu dung lượng lớn <strong>10 GB</strong> kèm lưu trữ ảnh gốc dạng nhị phân Blob). Hãy tạo bộ đề đầu tiên hoặc khôi phục từ file sao lưu.
                        </p>
                    </div>
                    <div class="flex flex-wrap items-center justify-center gap-3 pt-2">
                        <button type="button" id="emptyCreateDeckBtn" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold shadow-sm transition">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"/></svg>
                            Tạo bộ đề mới
                        </button>
                        <button type="button" id="emptyOpenAiBtn" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-gradient-to-r from-violet-600 to-indigo-600 hover:from-violet-700 hover:to-indigo-700 text-white text-sm font-semibold shadow-sm transition">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                            Quét ảnh AI
                        </button>
                        <label for="backupFileInput" class="cursor-pointer select-none inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 text-sm font-semibold transition">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"/></svg>
                            Khôi phục file sao lưu (.json)
                        </label>
                    </div>
                </div>

                <!-- Khu vực quản lý bộ đề hiện tại -->
                <div id="activeDeckManageContainer" class="space-y-6">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-xs">
                        <div>
                            <div class="flex items-center gap-2">
                                <h2 id="currentDeckTitle" class="text-xl sm:text-2xl font-bold text-slate-900 dark:text-white">Tên bộ đề</h2>
                                <button type="button" id="renameDeckBtn" class="p-1.5 rounded-lg text-slate-400 hover:text-indigo-600 hover:bg-indigo-50 dark:hover:bg-indigo-950/50 transition" title="Đổi tên bộ đề">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.232 5.232l3.536 3.536m-2.036-5.036a2.5 2.5 0 113.536 3.536L6.5 21.036H3v-3.572L16.732 3.732z"/></svg>
                                </button>
                            </div>
                            <p id="currentDeckStats" class="text-sm text-slate-500 dark:text-slate-400 mt-0.5">0 câu hỏi</p>
                        </div>
                        <div class="flex flex-wrap items-center gap-2.5">
                            <button type="button" id="openAiModalBtn" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-gradient-to-r from-violet-600 to-indigo-600 hover:from-violet-700 hover:to-indigo-700 text-white text-sm font-semibold shadow-sm transition">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                                Quét ảnh AI
                            </button>
                            <button type="button" id="openBulkModalBtn" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 text-sm font-semibold transition">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"/></svg>
                                Nhập / Xuất nhanh
                            </button>
                            <button type="button" id="goStudyBtn" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold shadow-sm transition">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                                Ôn tập ngay
                            </button>
                        </div>
                    </div>

                    <!-- Form Thêm / Sửa câu hỏi -->
                    <div id="questionFormCard" class="bg-white dark:bg-slate-900 p-5 sm:p-6 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-xs">
                        <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                            <h3 id="formHeading" class="text-base font-bold flex items-center gap-2">
                                <span class="w-2 h-6 rounded-full bg-indigo-600 inline-block"></span>
                                Thêm câu hỏi mới
                            </h3>
                            <div class="flex flex-wrap items-center gap-2">
                                <label for="singleImageInput" id="formAiFillLabel" class="cursor-pointer select-none inline-flex items-center gap-1.5 text-xs font-semibold text-violet-700 dark:text-violet-300 bg-violet-50 dark:bg-violet-950/60 hover:bg-violet-100 dark:hover:bg-violet-900/60 border border-violet-200 dark:border-violet-800/70 px-3 py-1.5 rounded-lg transition">
                                    <svg class="w-3.5 h-3.5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/></svg>
                                    <span id="formAiFillText">Tự điền từ ảnh (AI)</span>
                                </label>
                                <label for="attachImageInput" class="cursor-pointer select-none inline-flex items-center gap-1.5 text-xs font-semibold text-slate-700 dark:text-slate-200 bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 border border-slate-200 dark:border-slate-700 px-3 py-1.5 rounded-lg transition">
                                    <svg class="w-3.5 h-3.5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"/></svg>
                                    Đính kèm ảnh gốc
                                </label>
                                <button type="button" id="cancelEditBtn" class="hidden text-xs font-semibold text-rose-600 hover:text-rose-700 dark:text-rose-400 px-3 py-1.5 rounded-lg bg-rose-50 dark:bg-rose-950/50 transition">
                                    Hủy chỉnh sửa
                                </button>
                            </div>
                        </div>

                        <form id="questionForm" class="space-y-4">
                            <input type="hidden" id="editQuestionId" value="">

                            <!-- Công tắc lưu ảnh gốc -->
                            <div class="flex flex-wrap items-center justify-between gap-2 px-3 py-2 rounded-xl bg-indigo-50/60 dark:bg-indigo-950/25 border border-indigo-200/70 dark:border-indigo-900/60 text-xs">
                                <label class="inline-flex items-center gap-2 cursor-pointer font-medium text-indigo-800 dark:text-indigo-200">
                                    <input type="checkbox" id="formSaveOriginalToggle" checked class="w-4 h-4 rounded text-indigo-600 focus:ring-indigo-500">
                                    Lưu ảnh gốc vào bộ nhớ 10 GB (IndexedDB)
                                </label>
                                <span id="formAttachedImageInfo" class="hidden inline-flex items-center gap-2 font-semibold text-emerald-700 dark:text-emerald-300">
                                    <button type="button" id="formPreviewAttachedBtn" class="underline hover:opacity-80">Xem ảnh đính kèm</button>
                                    <button type="button" id="formRemoveAttachedBtn" class="text-rose-600 dark:text-rose-400 hover:underline">Gỡ</button>
                                </span>
                            </div>

                            <div>
                                <label for="qText" class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-1.5">Nội dung câu hỏi <span class="text-rose-500">*</span></label>
                                <textarea id="qText" rows="2" required placeholder="Nhập nội dung câu hỏi tại đây..." class="w-full px-4 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800/60 focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none transition text-sm"></textarea>
                            </div>

                            <div>
                                <label class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-2">Các đáp án &amp; Chọn đáp án đúng <span class="text-rose-500">*</span></label>
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                    <div class="flex items-center gap-2 p-2 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50/70 dark:bg-slate-800/40 focus-within:border-indigo-500 focus-within:ring-1 focus-within:ring-indigo-500 transition">
                                        <label class="flex items-center justify-center cursor-pointer pl-1">
                                            <input type="radio" name="correctOption" value="0" checked class="w-4 h-4 text-emerald-600 focus:ring-emerald-500 cursor-pointer">
                                            <span class="ml-2 font-bold text-sm text-slate-600 dark:text-slate-300">A</span>
                                        </label>
                                        <input type="text" id="opt0" required placeholder="Nhập đáp án A..." class="flex-1 min-w-0 bg-transparent px-2 py-1.5 text-sm outline-none">
                                    </div>
                                    <div class="flex items-center gap-2 p-2 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50/70 dark:bg-slate-800/40 focus-within:border-indigo-500 focus-within:ring-1 focus-within:ring-indigo-500 transition">
                                        <label class="flex items-center justify-center cursor-pointer pl-1">
                                            <input type="radio" name="correctOption" value="1" class="w-4 h-4 text-emerald-600 focus:ring-emerald-500 cursor-pointer">
                                            <span class="ml-2 font-bold text-sm text-slate-600 dark:text-slate-300">B</span>
                                        </label>
                                        <input type="text" id="opt1" required placeholder="Nhập đáp án B..." class="flex-1 min-w-0 bg-transparent px-2 py-1.5 text-sm outline-none">
                                    </div>
                                    <div class="flex items-center gap-2 p-2 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50/70 dark:bg-slate-800/40 focus-within:border-indigo-500 focus-within:ring-1 focus-within:ring-indigo-500 transition">
                                        <label class="flex items-center justify-center cursor-pointer pl-1">
                                            <input type="radio" name="correctOption" value="2" class="w-4 h-4 text-emerald-600 focus:ring-emerald-500 cursor-pointer">
                                            <span class="ml-2 font-bold text-sm text-slate-600 dark:text-slate-300">C</span>
                                        </label>
                                        <input type="text" id="opt2" required placeholder="Nhập đáp án C..." class="flex-1 min-w-0 bg-transparent px-2 py-1.5 text-sm outline-none">
                                    </div>
                                    <div class="flex items-center gap-2 p-2 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50/70 dark:bg-slate-800/40 focus-within:border-indigo-500 focus-within:ring-1 focus-within:ring-indigo-500 transition">
                                        <label class="flex items-center justify-center cursor-pointer pl-1">
                                            <input type="radio" name="correctOption" value="3" class="w-4 h-4 text-emerald-600 focus:ring-emerald-500 cursor-pointer">
                                            <span class="ml-2 font-bold text-sm text-slate-600 dark:text-slate-300">D</span>
                                        </label>
                                        <input type="text" id="opt3" required placeholder="Nhập đáp án D..." class="flex-1 min-w-0 bg-transparent px-2 py-1.5 text-sm outline-none">
                                    </div>
                                </div>
                            </div>

                            <div>
                                <label for="qExplanation" class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-1.5">Giải thích đáp án <span class="text-xs text-slate-400 font-normal">(Tùy chọn)</span></label>
                                <input type="text" id="qExplanation" placeholder="Nhập giải thích ngắn gọn (nếu có)..." class="w-full px-4 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800/60 focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none transition text-sm">
                            </div>

                            <div class="flex justify-end pt-1">
                                <button type="submit" id="saveQuestionBtn" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold shadow-sm transition">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"/></svg>
                                    Thêm câu hỏi
                                </button>
                            </div>
                        </form>
                    </div>

                    <!-- Danh sách câu hỏi -->
                    <div class="space-y-3">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                            <h3 class="text-base font-bold text-slate-800 dark:text-slate-200">Danh sách câu hỏi</h3>
                            <div class="relative w-full sm:w-64">
                                <input type="text" id="searchQuestionInput" placeholder="Tìm kiếm câu hỏi..." class="w-full pl-9 pr-4 py-2 rounded-xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 text-sm focus:ring-2 focus:ring-indigo-500 outline-none">
                                <svg class="w-4 h-4 text-slate-400 absolute left-3 top-2.5 pointer-events-none" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/></svg>
                            </div>
                        </div>
                        <div id="questionListContainer" class="space-y-3"></div>
                    </div>
                </div>
            </section>

            <!-- ==================== TAB 2: ÔN TẬP / LÀM BÀI ==================== -->
            <section id="studyView" class="hidden animate-fade-in max-w-3xl mx-auto">
                <div id="studySetupScreen" class="bg-white dark:bg-slate-900 p-6 sm:p-8 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm space-y-6">
                    <div class="text-center space-y-2">
                        <div class="w-14 h-14 mx-auto rounded-2xl bg-indigo-50 dark:bg-indigo-950/60 text-indigo-600 dark:text-indigo-400 flex items-center justify-center">
                            <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/></svg>
                        </div>
                        <h2 id="setupDeckTitle" class="text-2xl font-bold">Chưa chọn bộ đề</h2>
                        <p id="setupDeckCount" class="text-sm text-slate-500 dark:text-slate-400">Tổng cộng 0 câu hỏi</p>
                    </div>

                    <div class="space-y-3">
                        <label class="block text-sm font-semibold text-slate-700 dark:text-slate-300">Chọn chế độ học</label>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <label id="modePracticeLabel" class="relative flex items-start gap-3 p-4 rounded-xl border-2 border-indigo-600 bg-indigo-50/50 dark:bg-indigo-950/30 cursor-pointer transition">
                                <input type="radio" name="quizMode" value="practice" checked class="mt-1 text-indigo-600 focus:ring-indigo-500">
                                <div>
                                    <div class="font-bold text-sm">Chế độ Ôn tập</div>
                                    <div class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Hiện đáp án đúng &amp; giải thích ngay sau khi chọn.</div>
                                </div>
                            </label>
                            <label id="modeExamLabel" class="relative flex items-start gap-3 p-4 rounded-xl border-2 border-slate-200 dark:border-slate-700 hover:border-slate-300 dark:hover:border-slate-600 cursor-pointer transition">
                                <input type="radio" name="quizMode" value="exam" class="mt-1 text-indigo-600 focus:ring-indigo-500">
                                <div>
                                    <div class="font-bold text-sm">Chế độ Thi thử</div>
                                    <div class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Làm hết tất cả câu hỏi rồi nộp bài để chấm điểm.</div>
                                </div>
                            </label>
                        </div>
                    </div>

                    <div class="space-y-3 pt-2 border-t border-slate-100 dark:border-slate-800">
                        <label class="flex items-center justify-between cursor-pointer p-2 rounded-xl hover:bg-slate-50 dark:hover:bg-slate-800/50 transition">
                            <div>
                                <div class="font-medium text-sm">Xáo trộn thứ tự câu hỏi</div>
                                <div class="text-xs text-slate-500 dark:text-slate-400">Tránh học vẹt theo thứ tự cố định</div>
                            </div>
                            <input type="checkbox" id="shuffleQuestionsToggle" checked class="w-5 h-5 rounded text-indigo-600 focus:ring-indigo-500 cursor-pointer">
                        </label>
                        <label class="flex items-center justify-between cursor-pointer p-2 rounded-xl hover:bg-slate-50 dark:hover:bg-slate-800/50 transition">
                            <div>
                                <div class="font-medium text-sm">Xáo trộn thứ tự đáp án (A, B, C, D)</div>
                                <div class="text-xs text-slate-500 dark:text-slate-400">Đảo vị trí các lựa chọn trong mỗi câu</div>
                            </div>
                            <input type="checkbox" id="shuffleOptionsToggle" checked class="w-5 h-5 rounded text-indigo-600 focus:ring-indigo-500 cursor-pointer">
                        </label>
                    </div>

                    <div id="emptyDeckWarning" class="hidden p-4 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800 text-amber-800 dark:text-amber-300 text-sm text-center">
                        Chưa có câu hỏi nào để ôn tập. Hãy quay lại tab <strong>Quản lý</strong> để tạo bộ đề và thêm câu hỏi trước nhé!
                    </div>

                    <button type="button" id="startQuizBtn" class="w-full py-3.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 disabled:opacity-50 disabled:cursor-not-allowed text-white font-bold text-base shadow-md shadow-indigo-500/20 transition">
                        Bắt đầu làm bài
                    </button>
                </div>

                <!-- Đang làm bài -->
                <div id="studyQuizScreen" class="hidden space-y-5">
                    <div class="bg-white dark:bg-slate-900 p-4 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-xs space-y-3">
                        <div class="flex items-center justify-between text-sm">
                            <span id="quizProgressText" class="font-bold text-indigo-600 dark:text-indigo-400">Câu 1 / 1</span>
                            <div class="flex items-center gap-3">
                                <span id="quizModeBadge" class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300">Ôn tập</span>
                                <button type="button" id="exitQuizBtn" class="text-xs font-semibold text-slate-500 hover:text-rose-600 transition">Thoát</button>
                            </div>
                        </div>
                        <div class="w-full h-2.5 bg-slate-100 dark:bg-slate-800 rounded-full overflow-hidden">
                            <div id="quizProgressBar" class="h-full bg-indigo-600 rounded-full transition-all duration-300" style="width: 100%"></div>
                        </div>
                    </div>

                    <div class="bg-white dark:bg-slate-900 p-6 sm:p-8 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm space-y-6">
                        <div class="space-y-3">
                            <h3 id="quizQuestionText" class="text-lg sm:text-xl font-bold leading-relaxed text-slate-900 dark:text-white">Nội dung câu hỏi</h3>
                            <div id="quizImageBtnWrap" class="hidden">
                                <button type="button" id="quizViewImageBtn" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-indigo-50 dark:bg-indigo-950/60 hover:bg-indigo-100 dark:hover:bg-indigo-900/60 text-indigo-700 dark:text-indigo-300 border border-indigo-200/70 dark:border-indigo-800/60 text-xs font-semibold transition">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"/></svg>
                                    Xem ảnh gốc đính kèm
                                </button>
                            </div>
                        </div>

                        <div id="quizOptionsContainer" class="space-y-3"></div>

                        <div id="quizExplanationBox" class="hidden p-4 rounded-xl bg-indigo-50/70 dark:bg-indigo-950/40 border border-indigo-200 dark:border-indigo-800/60 text-sm animate-fade-in">
                            <div class="font-bold text-indigo-800 dark:text-indigo-300 mb-1 flex items-center gap-1.5">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                                Giải thích:
                            </div>
                            <p id="quizExplanationText" class="text-slate-700 dark:text-slate-300 leading-relaxed"></p>
                        </div>
                    </div>

                    <div class="flex items-center justify-between gap-3">
                        <button type="button" id="prevQuestionBtn" class="px-4 py-2.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 hover:bg-slate-50 dark:hover:bg-slate-800 text-sm font-semibold transition disabled:opacity-40">← Câu trước</button>
                        <span class="hidden sm:inline-block text-xs text-slate-400">Phím tắt: 1-4 / A-D chọn • Enter / Space tiếp</span>
                        <button type="button" id="nextQuestionBtn" class="px-6 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold shadow-sm transition">Câu tiếp theo →</button>
                    </div>
                </div>

                <!-- Tổng kết -->
                <div id="studyResultScreen" class="hidden space-y-6 animate-fade-in">
                    <div class="bg-white dark:bg-slate-900 p-6 sm:p-8 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm text-center space-y-5">
                        <div id="resultEmoji" class="text-5xl">🎉</div>
                        <div>
                            <h2 class="text-2xl font-extrabold">Hoàn thành bài làm!</h2>
                            <p id="resultMessage" class="text-sm text-slate-500 dark:text-slate-400 mt-1">Kết quả đã được lưu vào IndexedDB.</p>
                        </div>

                        <div class="flex items-center justify-center gap-6 py-3">
                            <div class="px-5 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200 dark:border-slate-700">
                                <div class="text-xs text-slate-500 dark:text-slate-400 uppercase font-semibold">Số câu đúng</div>
                                <div id="resultScoreText" class="text-2xl font-extrabold text-indigo-600 dark:text-indigo-400 mt-0.5">0 / 0</div>
                            </div>
                            <div class="px-5 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200 dark:border-slate-700">
                                <div class="text-xs text-slate-500 dark:text-slate-400 uppercase font-semibold">Chính xác</div>
                                <div id="resultPercentText" class="text-2xl font-extrabold text-emerald-600 dark:text-emerald-400 mt-0.5">0%</div>
                            </div>
                        </div>

                        <div class="flex flex-wrap items-center justify-center gap-3 pt-2">
                            <button type="button" id="retryWrongBtn" class="hidden px-5 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-sm font-semibold shadow-sm transition">Làm lại các câu sai</button>
                            <button type="button" id="restartQuizBtn" class="px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold shadow-sm transition">Làm lại toàn bộ</button>
                            <button type="button" id="backToSetupBtn" class="px-5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-sm font-semibold transition">Về màn hình thiết lập</button>
                        </div>
                    </div>

                    <div class="space-y-3">
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <h3 class="text-base font-bold">Xem lại chi tiết</h3>
                            <div class="flex items-center bg-slate-200/70 dark:bg-slate-800 p-1 rounded-xl text-xs font-semibold">
                                <button type="button" id="filterAllBtn" class="px-3 py-1.5 rounded-lg bg-white dark:bg-slate-700 shadow-xs transition">Tất cả</button>
                                <button type="button" id="filterCorrectBtn" class="px-3 py-1.5 rounded-lg text-slate-600 dark:text-slate-400 transition">Câu đúng</button>
                                <button type="button" id="filterWrongBtn" class="px-3 py-1.5 rounded-lg text-slate-600 dark:text-slate-400 transition">Câu sai</button>
                            </div>
                        </div>
                        <div id="reviewListContainer" class="space-y-3"></div>
                    </div>
                </div>
            </section>

            <!-- ==================== TAB 3: LỊCH SỬ LÀM BÀI ==================== -->
            <section id="historyView" class="hidden animate-fade-in max-w-4xl mx-auto space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-xs">
                    <div>
                        <h2 class="text-xl sm:text-2xl font-bold text-slate-900 dark:text-white">Lịch sử làm bài</h2>
                        <p id="historySummaryText" class="text-sm text-slate-500 dark:text-slate-400 mt-0.5">0 lượt làm bài đã lưu</p>
                    </div>
                    <button type="button" id="clearHistoryBtn" class="hidden inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-rose-50 dark:bg-rose-950/50 hover:bg-rose-100 dark:hover:bg-rose-900/60 text-rose-600 dark:text-rose-400 text-sm font-semibold transition">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
                        Xóa toàn bộ lịch sử
                    </button>
                </div>
                <div id="historyListContainer" class="space-y-3"></div>
            </section>
        </main>
    </div>

    <!-- ==================== MODAL: QUẢN LÝ LƯU TRỮ INDEXEDDB 10 GB ==================== -->
    <div id="storageModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-4 bg-slate-900/60 backdrop-blur-xs">
        <div class="bg-white dark:bg-slate-900 w-full max-w-3xl max-h-[92vh] flex flex-col rounded-2xl border border-slate-200 dark:border-slate-800 shadow-xl overflow-hidden animate-fade-in">
            <!-- Header -->
            <div class="p-4 sm:p-5 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between gap-3">
                <div class="flex items-center gap-2.5">
                    <div class="w-9 h-9 rounded-xl bg-indigo-50 dark:bg-indigo-950/60 text-indigo-600 dark:text-indigo-400 flex items-center justify-center shrink-0">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 7v10c0 2.21 3.582 4 8 4s8-1.79 8-4V7M4 7c0 2.21 3.582 4 8 4s8-1.79 8-4M4 7c0-2.21 3.582-4 8-4s8 1.79 8 4m0 5c0 2.21-3.582 4-8 4s-8-1.79-8-4"/></svg>
                    </div>
                    <div>
                        <h3 class="text-base sm:text-lg font-bold leading-tight">Lưu trữ IndexedDB (Mục tiêu 10 GB)</h3>
                        <p id="storageModalSubStatus" class="text-xs text-slate-500 dark:text-slate-400">Hỗ trợ lưu ảnh gốc dạng nhị phân Blob</p>
                    </div>
                </div>
                <button type="button" data-close-modal="storageModal" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>

            <!-- Thanh Tabs -->
            <div class="px-4 sm:px-5 pt-3 flex gap-3 sm:gap-5 border-b border-slate-200 dark:border-slate-800 text-xs sm:text-sm font-semibold overflow-x-auto">
                <button type="button" data-st-tab="overview" class="st-tab-btn pb-2.5 border-b-2 border-indigo-600 text-indigo-600 dark:text-indigo-400 whitespace-nowrap">Tổng quan</button>
                <button type="button" data-st-tab="library" class="st-tab-btn pb-2.5 border-b-2 border-transparent text-slate-500 hover:text-slate-700 dark:hover:text-slate-300 whitespace-nowrap">Thư viện ảnh gốc</button>
                <button type="button" data-st-tab="backup" class="st-tab-btn pb-2.5 border-b-2 border-transparent text-slate-500 hover:text-slate-700 dark:hover:text-slate-300 whitespace-nowrap">Sao lưu &amp; Khôi phục</button>
                <button type="button" data-st-tab="cloud" class="st-tab-btn pb-2.5 border-b-2 border-transparent text-slate-500 hover:text-slate-700 dark:hover:text-slate-300 whitespace-nowrap">Đám mây (Firebase)</button>
            </div>

            <!-- Nội dung các Tab -->
            <div class="p-4 sm:p-5 overflow-y-auto flex-1 space-y-5">
                <!-- TAB 1: TỔNG QUAN -->
                <div id="stPaneOverview" class="space-y-5">
                    <!-- Thẻ tiến trình mục tiêu 10 GB -->
                    <div class="p-4 rounded-2xl bg-slate-50 dark:bg-slate-800/50 border border-slate-200 dark:border-slate-700 space-y-3">
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <span class="text-xs font-bold uppercase tracking-wider text-slate-600 dark:text-slate-300">Dung lượng đã dùng / Mục tiêu 10 GB</span>
                            <span id="statUsedVsTarget" class="text-sm font-extrabold text-indigo-600 dark:text-indigo-400">0 B / 10 GB</span>
                        </div>
                        <div class="w-full h-3 bg-slate-200 dark:bg-slate-700 rounded-full overflow-hidden">
                            <div id="statStorageBar" class="h-full bg-indigo-600 rounded-full transition-all duration-300" style="width: 1%"></div>
                        </div>
                        <div class="flex flex-wrap items-center justify-between gap-2 text-[11px] text-slate-500 dark:text-slate-400">
                            <span id="statBrowserQuotaText">Hạn mức thực tế trình duyệt cấp: Đang kiểm tra...</span>
                            <button type="button" id="refreshStorageBtn" class="font-semibold text-indigo-600 dark:text-indigo-400 hover:underline">Làm mới kiểm tra</button>
                        </div>
                    </div>

                    <!-- Cảnh báo nếu hạn mức trình duyệt < 10 GB -->
                    <div id="quotaWarningBox" class="hidden p-3.5 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800 text-amber-800 dark:text-amber-300 text-xs leading-relaxed"></div>

                    <!-- Phân tách dung lượng -->
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                        <div class="p-3.5 rounded-2xl bg-white dark:bg-slate-800/70 border border-slate-200 dark:border-slate-700">
                            <div class="text-xs text-slate-500 dark:text-slate-400">Bộ đề &amp; Câu hỏi</div>
                            <div id="statQuestionsBytes" class="text-lg font-extrabold text-indigo-600 dark:text-indigo-400 mt-0.5">0 B</div>
                            <div id="statQuestionsSub" class="text-[11px] text-slate-400 mt-0.5">0 bộ đề · 0 câu</div>
                        </div>
                        <div class="p-3.5 rounded-2xl bg-white dark:bg-slate-800/70 border border-slate-200 dark:border-slate-700">
                            <div class="text-xs text-slate-500 dark:text-slate-400">Lịch sử làm bài</div>
                            <div id="statHistoryBytes" class="text-lg font-extrabold text-emerald-600 dark:text-emerald-400 mt-0.5">0 B</div>
                            <div id="statHistorySub" class="text-[11px] text-slate-400 mt-0.5">0 lượt làm bài</div>
                        </div>
                        <div class="p-3.5 rounded-2xl bg-white dark:bg-slate-800/70 border border-slate-200 dark:border-slate-700">
                            <div class="text-xs text-slate-500 dark:text-slate-400">Ảnh gốc (Blob)</div>
                            <div id="statImagesBytes" class="text-lg font-extrabold text-violet-600 dark:text-violet-400 mt-0.5">0 B</div>
                            <div id="statImagesSub" class="text-[11px] text-slate-400 mt-0.5">0 tệp ảnh</div>
                        </div>
                    </div>

                    <!-- Persistent Storage -->
                    <div class="p-4 rounded-2xl bg-indigo-50/50 dark:bg-indigo-950/25 border border-indigo-200/80 dark:border-indigo-900/60 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div class="space-y-1">
                            <div class="flex items-center gap-2">
                                <span class="text-sm font-bold text-slate-800 dark:text-slate-100">Lưu trữ bền vững (Persistent Storage)</span>
                                <span id="persistStatusBadge" class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-slate-200 dark:bg-slate-700 text-slate-600 dark:text-slate-300">Đang kiểm tra</span>
                            </div>
                            <p class="text-xs text-slate-600 dark:text-slate-400">Hạn chế trình duyệt tự dọn dẹp dữ liệu IndexedDB khi ổ đĩa thiết bị sắp đầy.</p>
                        </div>
                        <button type="button" id="requestPersistBtn" class="shrink-0 px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold shadow-xs transition">
                            Kích hoạt lưu trữ bền vững
                        </button>
                    </div>

                    <div class="p-3.5 rounded-xl bg-slate-50 dark:bg-slate-800/40 border border-slate-200 dark:border-slate-800 text-xs text-slate-500 dark:text-slate-400 leading-relaxed">
                        <strong>Sự khác biệt:</strong> <code class="px-1 rounded bg-slate-200/70 dark:bg-slate-700">localStorage</code> cũ bị giới hạn ~5 MB và chỉ lưu chuỗi văn bản. <strong>IndexedDB</strong> tận dụng dung lượng ổ đĩa thật của máy (có thể đạt 10 GB+ trên Chrome/Edge khi còn đủ trống) và lưu trực tiếp ảnh gốc nhị phân <code class="px-1 rounded bg-slate-200/70 dark:bg-slate-700">Blob</code> không làm nặng RAM.
                    </div>
                </div>

                <!-- TAB 2: THƯ VIỆN ẢNH GỐC -->
                <div id="stPaneLibrary" class="hidden space-y-4">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <div>
                            <h4 class="text-sm font-bold">Ảnh gốc đã lưu trong IndexedDB</h4>
                            <p id="librarySummaryText" class="text-xs text-slate-500 dark:text-slate-400">0 ảnh · 0 B</p>
                        </div>
                        <div class="flex flex-wrap items-center gap-2">
                            <label for="libraryUploadInput" class="cursor-pointer select-none inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition">
                                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"/></svg>
                                Tải ảnh lên thư viện
                            </label>
                            <button type="button" id="clearAllImagesBtn" class="px-3 py-1.5 rounded-xl bg-rose-50 dark:bg-rose-950/50 hover:bg-rose-100 dark:hover:bg-rose-900/60 text-rose-600 dark:text-rose-400 text-xs font-semibold transition">
                                Xóa toàn bộ ảnh gốc
                            </button>
                        </div>
                    </div>
                    <div id="libraryGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-3"></div>
                </div>

                <!-- TAB 3: SAO LƯU & KHÔI PHỤC -->
                <div id="stPaneBackup" class="hidden space-y-5">
                    <div class="p-4 rounded-2xl bg-slate-50 dark:bg-slate-800/50 border border-slate-200 dark:border-slate-700 space-y-3">
                        <h4 class="text-sm font-bold">Xuất file sao lưu (.json)</h4>
                        <label class="inline-flex items-center gap-2 text-xs font-medium text-slate-700 dark:text-slate-300 cursor-pointer">
                            <input type="checkbox" id="backupIncludeImagesToggle" class="w-4 h-4 rounded text-indigo-600 focus:ring-indigo-500">
                            Bao gồm ảnh gốc (mã hóa base64 trong file JSON)
                        </label>
                        <div id="backupLargeWarning" class="hidden p-3 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800 text-amber-800 dark:text-amber-300 text-xs">
                            Cảnh báo: Tổng dung lượng ảnh gốc lớn hơn 100 MB. Xuất kèm base64 vào file JSON có thể gây tràn RAM trình duyệt! Khuyên bỏ chọn để sao lưu bộ đề &amp; câu hỏi gọn nhẹ.
                        </div>
                        <div class="flex flex-wrap items-center gap-3 pt-1">
                            <button type="button" id="downloadFullBackupBtn" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-semibold shadow-xs transition">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/></svg>
                                Tải file sao lưu (.json)
                            </button>
                            <label for="backupFileInput" class="cursor-pointer select-none inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-white dark:bg-slate-900 hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-800 dark:text-slate-100 text-sm font-semibold border border-slate-300 dark:border-slate-700 transition">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"/></svg>
                                Khôi phục từ file (.json)
                            </label>
                        </div>
                    </div>

                    <div class="p-4 rounded-2xl bg-rose-50/60 dark:bg-rose-950/25 border border-rose-200 dark:border-rose-900/60 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div>
                            <div class="text-sm font-bold text-rose-700 dark:text-rose-300">Xóa toàn bộ dữ liệu IndexedDB</div>
                            <div class="text-xs text-rose-600/80 dark:text-rose-400/80">Xóa sạch mọi bộ đề, câu hỏi, lịch sử và toàn bộ ảnh gốc. Có xác nhận 2 bước.</div>
                        </div>
                        <button type="button" id="wipeAllDataBtn" class="shrink-0 px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold transition">Xóa toàn bộ</button>
                    </div>
                </div>

                <!-- TAB 4: ĐÁM MÂY (FIREBASE) -->
                <div id="stPaneCloud" class="hidden space-y-4">
                    <div class="flex items-center justify-between gap-2">
                        <h4 class="text-sm font-bold">Đồng bộ văn bản lên Cloud (Firebase)</h4>
                        <span id="cloudStatusBadge" class="px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-400">Chưa kết nối</span>
                    </div>
                    <div class="p-4 rounded-2xl bg-indigo-50/50 dark:bg-indigo-950/25 border border-indigo-200/80 dark:border-indigo-900/60 space-y-3">
                        <p class="text-xs sm:text-sm text-slate-600 dark:text-slate-300 leading-relaxed">
                            Đồng bộ <strong>văn bản bộ đề, câu hỏi và lịch sử làm bài</strong> qua tài khoản. Ảnh gốc dung lượng lớn luôn được lưu cục bộ trong <strong>IndexedDB</strong> trên máy để không vượt hạn mức đám mây miễn phí.
                        </p>
                        <div id="cloudUserInfo" class="hidden text-xs bg-white/80 dark:bg-slate-900/70 px-3 py-2 rounded-xl border border-indigo-200/60 dark:border-indigo-800/50 flex items-center justify-between gap-2">
                            <span class="truncate">Tài khoản: <strong id="cloudUserLabel" class="font-mono"></strong></span>
                            <button type="button" id="cloudSignOutBtn" class="text-rose-600 dark:text-rose-400 font-semibold hover:underline shrink-0">Đăng xuất</button>
                        </div>
                        <div class="flex flex-wrap items-center gap-2">
                            <button type="button" id="cloudSignInBtn" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs sm:text-sm font-semibold shadow-xs transition">
                                Đăng nhập để đồng bộ Cloud
                            </button>
                            <button type="button" id="cloudPushBtn" class="hidden inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition">Đẩy lên Cloud</button>
                            <button type="button" id="cloudPullBtn" class="hidden inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-slate-200 dark:bg-slate-800 hover:bg-slate-300 dark:hover:bg-slate-700 text-xs font-semibold transition">Tải từ Cloud</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL: LIGHTBOX XEM ẢNH GỐC ==================== -->
    <div id="imageLightboxModal" class="fixed inset-0 z-[80] hidden items-center justify-center p-4 bg-black/85 backdrop-blur-xs">
        <div class="relative max-w-5xl w-full max-h-[92vh] flex flex-col items-center gap-3 animate-fade-in">
            <div class="w-full flex items-center justify-between text-white px-2">
                <span id="lightboxCaption" class="text-sm font-semibold truncate">Ảnh gốc</span>
                <button type="button" id="closeLightboxBtn" class="p-2 rounded-xl bg-white/10 hover:bg-white/20 transition" aria-label="Đóng">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>
            <img id="lightboxImg" src="" alt="Ảnh gốc" class="max-w-full max-h-[82vh] object-contain rounded-2xl shadow-2xl bg-slate-900">
        </div>
    </div>

    <!-- ==================== MODAL: CHỌN CHẾ ĐỘ KHÔI PHỤC BACKUP ==================== -->
    <div id="restoreModeModal" class="fixed inset-0 z-[55] hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-xs">
        <div class="bg-white dark:bg-slate-900 w-full max-w-md rounded-2xl border border-slate-200 dark:border-slate-800 shadow-xl p-6 space-y-4 animate-fade-in">
            <h3 class="text-lg font-bold">Khôi phục file sao lưu</h3>
            <p id="restoreSummaryText" class="text-sm text-slate-600 dark:text-slate-400 leading-relaxed"></p>
            <div class="space-y-2.5 pt-1">
                <button type="button" id="restoreMergeBtn" class="w-full p-3.5 rounded-xl border-2 border-indigo-200 dark:border-indigo-800 bg-indigo-50/60 dark:bg-indigo-950/40 hover:border-indigo-500 text-left transition">
                    <div class="font-bold text-sm text-indigo-700 dark:text-indigo-300">Gộp thêm dữ liệu (Merge)</div>
                    <div class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Giữ dữ liệu hiện tại và thêm bộ đề/ảnh/lịch sử từ file vào.</div>
                </button>
                <button type="button" id="restoreOverwriteBtn" class="w-full p-3.5 rounded-xl border-2 border-rose-200 dark:border-rose-900/60 bg-rose-50/50 dark:bg-rose-950/30 hover:border-rose-500 text-left transition">
                    <div class="font-bold text-sm text-rose-700 dark:text-rose-300">Thay thế toàn bộ (Overwrite)</div>
                    <div class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Xóa dữ liệu hiện tại và dùng hoàn toàn dữ liệu trong file sao lưu.</div>
                </button>
            </div>
            <div class="flex justify-end pt-1">
                <button type="button" data-close-modal="restoreModeModal" class="px-4 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-sm font-semibold transition">Hủy</button>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL: TẠO / ĐỔI TÊN BỘ ĐỀ ==================== -->
    <div id="deckModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-xs">
        <div class="bg-white dark:bg-slate-900 w-full max-w-md rounded-2xl border border-slate-200 dark:border-slate-800 shadow-xl p-6 space-y-4 animate-fade-in">
            <h3 id="deckModalTitle" class="text-lg font-bold">Tạo bộ đề mới</h3>
            <form id="deckForm" class="space-y-4">
                <div>
                    <label for="deckNameInput" class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-1.5">Tên bộ đề</label>
                    <input type="text" id="deckNameInput" required placeholder="Ví dụ: Tiếng Anh chuyên ngành, Lịch sử 12..." class="w-full px-4 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800/60 focus:ring-2 focus:ring-indigo-500 outline-none text-sm">
                </div>
                <div class="flex justify-end gap-2 pt-2">
                    <button type="button" data-close-modal="deckModal" class="px-4 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-sm font-semibold transition">Hủy</button>
                    <button type="submit" class="px-5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold transition">Lưu</button>
                </div>
            </form>
        </div>
    </div>

    <!-- ==================== MODAL: XÁC NHẬN ==================== -->
    <div id="confirmModal" class="fixed inset-0 z-[70] hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-xs">
        <div class="bg-white dark:bg-slate-900 w-full max-w-sm rounded-2xl border border-slate-200 dark:border-slate-800 shadow-xl p-6 space-y-4 animate-fade-in">
            <h3 id="confirmModalTitle" class="text-lg font-bold">Xác nhận</h3>
            <p id="confirmModalText" class="text-sm text-slate-600 dark:text-slate-400"></p>
            <div class="flex justify-end gap-2 pt-2">
                <button type="button" data-close-modal="confirmModal" class="px-4 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-sm font-semibold transition">Hủy</button>
                <button type="button" id="confirmActionBtn" class="px-5 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-sm font-semibold transition">Xác nhận</button>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL: NHẬP / XUẤT NHANH ==================== -->
    <div id="bulkModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-xs">
        <div class="bg-white dark:bg-slate-900 w-full max-w-2xl max-h-[90vh] flex flex-col rounded-2xl border border-slate-200 dark:border-slate-800 shadow-xl overflow-hidden animate-fade-in">
            <div class="p-5 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between">
                <h3 class="text-lg font-bold">Nhập / Xuất câu hỏi nhanh</h3>
                <button type="button" data-close-modal="bulkModal" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>
            <div class="px-5 pt-4 flex gap-4 border-b border-slate-200 dark:border-slate-800 text-sm font-semibold">
                <button type="button" id="bulkTabText" class="pb-2.5 border-b-2 border-indigo-600 text-indigo-600 dark:text-indigo-400">Nhập văn bản nhanh</button>
                <button type="button" id="bulkTabJson" class="pb-2.5 border-b-2 border-transparent text-slate-500 hover:text-slate-700 dark:hover:text-slate-300">Nhập / Xuất JSON</button>
            </div>
            <div class="p-5 overflow-y-auto flex-1 space-y-4">
                <div id="bulkTextPane" class="space-y-3">
                    <p class="text-xs sm:text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
                        Hỗ trợ 2 định dạng: nhiều dòng (<code class="px-1 rounded bg-slate-100 dark:bg-slate-800">Câu hỏi</code>, 4 đáp án <code class="px-1 rounded bg-slate-100 dark:bg-slate-800">A./B./C./D.</code> kèm <code class="px-1 rounded bg-slate-100 dark:bg-slate-800">Đáp án: B</code> hoặc <code class="px-1 rounded bg-slate-100 dark:bg-slate-800 font-bold text-emerald-600">*</code>) hoặc 1 dòng <code class="px-1.5 py-0.5 rounded bg-slate-100 dark:bg-slate-800 font-semibold">Câu hỏi | A | B | C | D | B</code>.
                    </p>
                    <textarea id="bulkTextInput" rows="9" placeholder="Dán danh sách câu hỏi vào đây..." class="w-full px-4 py-3 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800/60 text-sm font-mono focus:ring-2 focus:ring-indigo-500 outline-none"></textarea>
                    <div class="flex justify-end">
                        <button type="button" id="processBulkTextBtn" class="px-5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold transition">Nhập câu hỏi</button>
                    </div>
                </div>
                <div id="bulkJsonPane" class="hidden space-y-4">
                    <div class="flex flex-wrap gap-2">
                        <button type="button" id="exportDeckJsonBtn" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-semibold transition">Tải JSON bộ đề này</button>
                        <button type="button" id="copyDeckJsonBtn" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-xs sm:text-sm font-semibold transition">Sao chép JSON</button>
                        <label for="deckJsonFileInput" class="cursor-pointer select-none inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-indigo-50 dark:bg-indigo-950/60 hover:bg-indigo-100 dark:hover:bg-indigo-900/60 text-indigo-700 dark:text-indigo-300 border border-indigo-200 dark:border-indigo-800/60 text-xs sm:text-sm font-semibold transition">Chọn file JSON</label>
                    </div>
                    <textarea id="bulkJsonInput" rows="7" placeholder='[{"question":"...","options":["A","B","C","D"],"correctIndex":0,"explanation":"..."}]' class="w-full px-4 py-3 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800/60 text-xs font-mono focus:ring-2 focus:ring-indigo-500 outline-none"></textarea>
                    <div class="flex justify-end">
                        <button type="button" id="processBulkJsonBtn" class="px-5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold transition">Nhập từ JSON</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL: QUÉT NHIỀU ẢNH AI (TỐI ĐA 10 ẢNH) ==================== -->
    <div id="aiImageModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-xs">
        <div class="bg-white dark:bg-slate-900 w-full max-w-4xl max-h-[92vh] flex flex-col rounded-2xl border border-slate-200 dark:border-slate-800 shadow-xl overflow-hidden animate-fade-in">
            <div class="p-4 sm:p-5 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between gap-3">
                <div class="flex items-center gap-2.5 min-w-0">
                    <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-violet-600 to-indigo-600 text-white flex items-center justify-center shrink-0">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/></svg>
                    </div>
                    <div class="min-w-0">
                        <div class="flex flex-wrap items-center gap-2">
                            <h3 class="text-base sm:text-lg font-bold leading-tight">Quét nhiều ảnh tạo trắc nghiệm (AI)</h3>
                            <span id="aiQueueCountBadge" class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-indigo-100 dark:bg-indigo-950 text-indigo-700 dark:text-indigo-300">0 / 10 ảnh</span>
                        </div>
                        <p class="text-xs text-slate-500 dark:text-slate-400">Chọn tối đa 10 ảnh, kéo thả hoặc nhấn Ctrl+V để dán ảnh đề thi</p>
                    </div>
                </div>
                <button type="button" id="closeAiModalBtn" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800 transition shrink-0" aria-label="Đóng">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>

            <div class="p-4 sm:p-5 overflow-y-auto flex-1 space-y-4">
                <!-- Công tắc lưu ảnh gốc vào IndexedDB -->
                <div class="flex flex-wrap items-center justify-between gap-2 px-3.5 py-2.5 rounded-xl bg-indigo-50/60 dark:bg-indigo-950/30 border border-indigo-200/70 dark:border-indigo-900/60 text-xs">
                    <label class="inline-flex items-center gap-2 cursor-pointer font-semibold text-indigo-800 dark:text-indigo-200">
                        <input type="checkbox" id="aiSaveOriginalToggle" checked class="w-4 h-4 rounded text-indigo-600 focus:ring-indigo-500">
                        Lưu ảnh gốc vào bộ nhớ 10 GB (IndexedDB) khi nhập câu hỏi
                    </label>
                    <span class="text-slate-500 dark:text-slate-400">Quét AI vẫn dùng bản nén nhanh</span>
                </div>

                <!-- Dropzone dùng <label for="multiImageInput"> trực tiếp -->
                <div id="aiDropZoneWrapper" class="space-y-3">
                    <label for="multiImageInput" id="aiDropZone" class="block border-2 border-dashed border-slate-300 dark:border-slate-700 hover:border-indigo-500 dark:hover:border-indigo-500 rounded-2xl p-6 sm:p-8 text-center cursor-pointer bg-slate-50/70 dark:bg-slate-800/30 transition select-none">
                        <div class="w-12 h-12 mx-auto rounded-2xl bg-indigo-50 dark:bg-indigo-950/60 text-indigo-600 dark:text-indigo-400 flex items-center justify-center mb-3">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"/></svg>
                        </div>
                        <p class="text-sm font-semibold text-slate-800 dark:text-slate-200">Kéo thả ảnh vào đây, bấm để chọn (tối đa 10 ảnh), hoặc nhấn <kbd class="px-1.5 py-0.5 text-xs rounded bg-slate-200 dark:bg-slate-700 font-mono">Ctrl+V</kbd></p>
                        <p class="text-xs text-slate-500 dark:text-slate-400 mt-1 mb-4">Hỗ trợ PNG, JPG, WEBP... Lưu ảnh gốc dạng nhị phân Blob</p>
                        <span class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold shadow-sm transition">Chọn ảnh từ máy</span>
                    </label>
                </div>

                <!-- Hàng đợi ảnh -->
                <div id="aiQueueSection" class="hidden space-y-4">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <div class="flex items-center gap-2">
                            <h4 class="text-sm font-bold text-slate-800 dark:text-slate-200">Danh sách ảnh đã chọn</h4>
                            <span id="aiQueueSubStats" class="text-xs text-slate-500 dark:text-slate-400"></span>
                        </div>
                        <div class="flex flex-wrap items-center gap-2">
                            <label for="multiImageInput" id="aiAddMoreLabel" class="cursor-pointer select-none inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 text-xs font-semibold transition">Thêm ảnh</label>
                            <button type="button" id="aiClearAllBtn" class="px-3 py-1.5 rounded-xl bg-rose-50 dark:bg-rose-950/40 hover:bg-rose-100 dark:hover:bg-rose-900/50 text-rose-600 dark:text-rose-400 text-xs font-semibold transition disabled:opacity-40">Xóa tất cả</button>
                            <button type="button" id="aiStartScanBtn" class="inline-flex items-center gap-1.5 px-4 py-1.5 rounded-xl bg-gradient-to-r from-violet-600 to-indigo-600 hover:from-violet-700 hover:to-indigo-700 text-white text-xs font-semibold shadow-sm transition disabled:opacity-50">Bắt đầu quét tất cả</button>
                            <button type="button" id="aiStopScanBtn" class="hidden inline-flex items-center gap-1.5 px-4 py-1.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-semibold shadow-sm transition">Dừng quét</button>
                        </div>
                    </div>

                    <div id="aiBatchProgressBox" class="hidden p-3.5 rounded-xl bg-indigo-50/70 dark:bg-indigo-950/30 border border-indigo-200 dark:border-indigo-800/60 space-y-2">
                        <div class="flex items-center justify-between text-xs font-semibold text-indigo-700 dark:text-indigo-300">
                            <span id="aiBatchProgressText">Đang xử lý...</span>
                            <span id="aiBatchProgressPercent">0%</span>
                        </div>
                        <div class="w-full h-2 bg-indigo-200/70 dark:bg-indigo-900/60 rounded-full overflow-hidden">
                            <div id="aiBatchProgressBar" class="h-full bg-indigo-600 rounded-full transition-all duration-300" style="width: 0%"></div>
                        </div>
                    </div>

                    <div id="aiQueueGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-3"></div>
                </div>

                <!-- Kết quả AI trích xuất -->
                <div id="aiResultsContainer" class="hidden space-y-4 pt-3 border-t border-slate-200 dark:border-slate-800">
                    <div class="flex items-center justify-between">
                        <h4 id="aiResultsCountTitle" class="text-sm font-bold text-slate-800 dark:text-slate-200">Kết quả trích xuất (0 câu)</h4>
                        <label class="inline-flex items-center gap-2 text-xs font-semibold text-slate-600 dark:text-slate-300 cursor-pointer">
                            <input type="checkbox" id="aiSelectAllCheckbox" checked class="w-4 h-4 rounded text-indigo-600 focus:ring-indigo-500">
                            Chọn tất cả
                        </label>
                    </div>
                    <div id="aiResultsList" class="space-y-4"></div>
                </div>
            </div>

            <div id="aiModalFooter" class="hidden p-4 border-t border-slate-200 dark:border-slate-800 bg-slate-50/70 dark:bg-slate-900/80 flex flex-wrap items-center justify-between gap-3">
                <span id="aiSelectedSummary" class="text-xs font-medium text-slate-500 dark:text-slate-400">Đã chọn 0 câu hỏi</span>
                <div class="flex items-center gap-2.5">
                    <button type="button" id="aiFooterCloseBtn" class="px-4 py-2 rounded-xl bg-slate-200/70 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-sm font-semibold transition">Đóng</button>
                    <button type="button" id="aiImportBtn" class="px-5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 disabled:opacity-50 text-white text-sm font-semibold shadow-sm transition">Thêm 0 câu đã chọn vào bộ đề</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Thông báo nổi (Toast) -->
    <div id="toastContainer" class="fixed bottom-5 right-5 z-[90] flex flex-col gap-2 pointer-events-none max-w-sm"></div>

    <!-- ==================== JAVASCRIPT (INDEXEDDB + FIREBASE MODULE) ==================== -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import {
            getAuth, signInAnonymously, signInWithCustomToken,
            GoogleAuthProvider, signInWithPopup, signOut, onAuthStateChanged
        } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, getDoc, setDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // --- 1. HẰNG SỐ ---
        const DB_NAME = 'QuizLabDB';
        const DB_VERSION = 1;
        const TARGET_QUOTA_BYTES = 10 * 1024 * 1024 * 1024; // 10 GB
        const OPTION_LABELS = ['A', 'B', 'C', 'D'];
        const MAX_AI_IMAGES = 10;

        const $ = (id) => document.getElementById(id);

        // --- 2. TRẠNG THÁI ỨNG DỤNG ---
        let db = null;
        let decks = [];
        let questions = [];
        let historyRecords = [];
        let imagesMeta = []; // metadata ảnh gốc (không giữ toàn bộ Blob trong RAM)
        let currentDeckId = null;
        let currentMainTab = 'manage';
        let deckModalMode = 'create';
        let lastSavedAt = null;
        let saveOriginalImagesPref = true;
        let pendingBackupData = null;

        // Ảnh đang đính kèm tạm trong form Thêm/Sửa câu hỏi
        let formPendingBlob = null; // { id?, name, mimeType, size, blob, isExisting }

        // Trạng thái làm bài
        let quizState = {
            active: false, mode: 'practice', questions: [], currentIndex: 0,
            userAnswers: {}, finished: false, startedAt: 0
        };

        // Trạng thái quét ảnh AI
        let aiImageQueue = [];
        let aiExtractedQuestions = [];
        let isAiScanning = false;
        let stopAiScanRequested = false;

        // Quản lý Object URL để thu hồi tránh rò rỉ bộ nhớ
        let activeLightboxUrl = null;
        let libraryObjectUrls = [];

        // Firebase Cloud (tùy chọn)
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        let fbAuth = null;
        let fbDb = null;
        let currentUser = null;
        let cloudAvailable = false;

        // --- 3. TIỆN ÍCH ---
        function escapeHtml(str) {
            return String(str ?? '')
                .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;').replace(/'/g, '&#039;');
        }

        function formatBytes(bytes) {
            const b = Number(bytes) || 0;
            if (b < 1024) return `${b} B`;
            if (b < 1024 * 1024) return `${(b / 1024).toFixed(1)} KB`;
            if (b < 1024 * 1024 * 1024) return `${(b / (1024 * 1024)).toFixed(2)} MB`;
            return `${(b / (1024 * 1024 * 1024)).toFixed(2)} GB`;
        }

        function formatTimeHHMM(isoStr) {
            if (!isoStr) return '';
            try { return new Date(isoStr).toLocaleTimeString('vi-VN', { hour: '2-digit', minute: '2-digit' }); }
            catch { return ''; }
        }

        function formatDateTime(isoStr) {
            if (!isoStr) return '';
            try {
                return new Date(isoStr).toLocaleString('vi-VN', {
                    day: '2-digit', month: '2-digit', year: 'numeric', hour: '2-digit', minute: '2-digit'
                });
            } catch { return String(isoStr); }
        }

        function estimateJsonBytes(obj) {
            try { return new Blob([JSON.stringify(obj)]).size; } catch { return 0; }
        }

        function shuffleArray(arr) {
            const copy = [...arr];
            for (let i = copy.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [copy[i], copy[j]] = [copy[j], copy[i]];
            }
            return copy;
        }

        function showToast(message, type = 'success') {
            const container = $('toastContainer');
            if (!container) return;
            const toast = document.createElement('div');
            const bg = type === 'error' ? 'bg-rose-600' : type === 'warning' ? 'bg-amber-600' : 'bg-slate-900 dark:bg-indigo-600';
            toast.className = `pointer-events-auto px-4 py-3 rounded-xl shadow-lg text-sm font-medium text-white animate-fade-in ${bg}`;
            toast.textContent = message;
            container.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transition = 'opacity 0.25s';
                setTimeout(() => toast.remove(), 260);
            }, 3400);
        }

        function openModal(id) {
            const el = $(id);
            if (!el) return;
            el.classList.remove('hidden');
            el.classList.add('flex');
        }

        function closeModal(id) {
            const el = $(id);
            if (!el) return;
            el.classList.add('hidden');
            el.classList.remove('flex');
        }

        function openConfirmModal(title, text, onConfirm, confirmLabel = 'Xác nhận') {
            $('confirmModalTitle').textContent = title;
            $('confirmModalText').textContent = text;
            const btn = $('confirmActionBtn');
            btn.textContent = confirmLabel;
            btn.onclick = () => {
                closeModal('confirmModal');
                if (typeof onConfirm === 'function') onConfirm();
            };
            openModal('confirmModal');
        }

        function toggleMobileSidebar(show) {
            $('sidebar')?.classList.toggle('-translate-x-full', !show);
            $('sidebarOverlay')?.classList.toggle('hidden', !show);
        }

        function handleStorageError(err) {
            console.error('Lỗi IndexedDB:', err);
            const msg = err?.name === 'QuotaExceededError'
                ? 'Đã hết dung lượng lưu trữ trên thiết bị/trình duyệt! Hãy xóa bớt ảnh gốc hoặc giải phóng ổ đĩa.'
                : 'Không thể ghi vào IndexedDB (có thể trình duyệt đang ở chế độ ẩn danh hoặc bị chặn quyền lưu trữ).';
            showToast(msg, 'error');
            setStorageIndicator('Lỗi bộ nhớ!', 'error');
        }

        // --- 4. LỚP INDEXEDDB (`QuizLabDB`, version 1) ---
        function openDatabase() {
            return new Promise((resolve, reject) => {
                if (!window.indexedDB) {
                    reject(new Error('Trình duyệt không hỗ trợ IndexedDB.'));
                    return;
                }
                const req = indexedDB.open(DB_NAME, DB_VERSION);
                req.onupgradeneeded = (e) => {
                    const idb = e.target.result;
                    if (!idb.objectStoreNames.contains('decks')) {
                        idb.createObjectStore('decks', { keyPath: 'id' });
                    }
                    if (!idb.objectStoreNames.contains('questions')) {
                        const qStore = idb.createObjectStore('questions', { keyPath: 'id' });
                        qStore.createIndex('deckId', 'deckId', { unique: false });
                    }
                    if (!idb.objectStoreNames.contains('history')) {
                        idb.createObjectStore('history', { keyPath: 'id' });
                    }
                    if (!idb.objectStoreNames.contains('images')) {
                        const iStore = idb.createObjectStore('images', { keyPath: 'id' });
                        iStore.createIndex('deckId', 'deckId', { unique: false });
                        iStore.createIndex('questionId', 'questionId', { unique: false });
                    }
                    if (!idb.objectStoreNames.contains('meta')) {
                        idb.createObjectStore('meta', { keyPath: 'key' });
                    }
                };
                req.onsuccess = () => resolve(req.result);
                req.onerror = () => reject(req.error);
            });
        }

        function idbReq(request) {
            return new Promise((resolve, reject) => {
                request.onsuccess = () => resolve(request.result);
                request.onerror = () => reject(request.error);
            });
        }

        function idbPut(storeName, value) {
            const tx = db.transaction(storeName, 'readwrite');
            return idbReq(tx.objectStore(storeName).put(value));
        }

        function idbGet(storeName, key) {
            const tx = db.transaction(storeName, 'readonly');
            return idbReq(tx.objectStore(storeName).get(key));
        }

        function idbGetAll(storeName) {
            const tx = db.transaction(storeName, 'readonly');
            return idbReq(tx.objectStore(storeName).getAll());
        }

        function idbDelete(storeName, key) {
            const tx = db.transaction(storeName, 'readwrite');
            return idbReq(tx.objectStore(storeName).delete(key));
        }

        function idbClear(storeName) {
            const tx = db.transaction(storeName, 'readwrite');
            return idbReq(tx.objectStore(storeName).clear());
        }

        async function setMeta(key, value) {
            try { await idbPut('meta', { key, value }); } catch {}
        }

        async function getMeta(key) {
            try {
                const res = await idbGet('meta', key);
                return res ? res.value : undefined;
            } catch { return undefined; }
        }

        async function markSaved() {
            lastSavedAt = new Date().toISOString();
            await setMeta('lastSaved', lastSavedAt);
            setStorageIndicator(`IndexedDB · Đã lưu ${formatTimeHHMM(lastSavedAt)}`, currentUser ? 'cloud' : 'ok');
            await updateStorageMetricsUI();
        }

        // Di chuyển tự động dữ liệu cũ từ localStorage sang IndexedDB
        async function migrateFromLocalStorageIfNeeded() {
            const alreadyMigrated = await getMeta('migrated');
            if (alreadyMigrated) return;

            const legacyDeckKeys = ['quizlab_decks_v3', 'quizlab_decks_v2', 'quizlab_decks_v1'];
            const legacyHistKeys = ['quizlab_history_v3', 'quizlab_history_v2'];
            let migratedCount = 0;

            try {
                for (const key of legacyDeckKeys) {
                    const raw = localStorage.getItem(key);
                    if (!raw) continue;
                    const parsed = JSON.parse(raw);
                    if (!Array.isArray(parsed) || parsed.length === 0) continue;

                    for (const d of parsed) {
                        if (!d || !d.name) continue;
                        const now = new Date().toISOString();
                        const deckId = d.id || ('deck_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6));
                        await idbPut('decks', {
                            id: deckId,
                            name: String(d.name),
                            description: d.description || '',
                            createdAt: d.createdAt || now,
                            updatedAt: now
                        });
                        const qs = Array.isArray(d.questions) ? d.questions : [];
                        for (const q of qs) {
                            if (!q || !q.question || !Array.isArray(q.options)) continue;
                            await idbPut('questions', {
                                id: q.id || ('q_' + Date.now() + '_' + Math.random().toString(36).slice(2, 7)),
                                deckId,
                                question: String(q.question),
                                options: q.options.slice(0, 4).map(String),
                                correctIndex: Math.max(0, Math.min(3, Number(q.correctIndex) || 0)),
                                explanation: q.explanation ? String(q.explanation) : '',
                                imageId: q.imageId || null,
                                createdAt: q.createdAt || now,
                                updatedAt: now
                            });
                            migratedCount++;
                        }
                    }
                    break;
                }

                for (const key of legacyHistKeys) {
                    const raw = localStorage.getItem(key);
                    if (!raw) continue;
                    const parsed = JSON.parse(raw);
                    if (!Array.isArray(parsed)) continue;
                    for (const h of parsed) {
                        if (!h) continue;
                        await idbPut('history', {
                            id: h.id || ('hist_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6)),
                            deckId: h.deckId || '',
                            deckName: h.deckName || 'Bộ đề',
                            mode: h.mode || 'practice',
                            total: Number(h.total) || 0,
                            correct: Number(h.correct) || 0,
                            wrong: Math.max(0, (Number(h.total) || 0) - (Number(h.correct) || 0)),
                            accuracy: Number(h.accuracy ?? h.percent) || 0,
                            durationSec: Number(h.durationSec) || 0,
                            timestamp: h.timestamp || h.date || new Date().toISOString(),
                            details: Array.isArray(h.details) ? h.details : []
                        });
                    }
                    break;
                }

                await setMeta('migrated', true);
                if (migratedCount > 0) {
                    showToast(`Đã tự động chuyển ${migratedCount} câu hỏi cũ từ localStorage sang IndexedDB!`);
                }
            } catch (err) {
                console.warn('Lỗi di chuyển localStorage:', err);
                await setMeta('migrated', true);
            }
        }

        async function loadAllFromIndexedDB() {
            decks = (await idbGetAll('decks')).sort((a, b) => new Date(b.updatedAt || 0) - new Date(a.updatedAt || 0));
            questions = (await idbGetAll('questions')).sort((a, b) => new Date(b.createdAt || 0) - new Date(a.createdAt || 0));
            historyRecords = (await idbGetAll('history')).sort((a, b) => new Date(b.timestamp || 0) - new Date(a.timestamp || 0));
            await refreshImagesMeta();

            lastSavedAt = (await getMeta('lastSaved')) || null;
            const savedTheme = await getMeta('theme');
            if (savedTheme) applyTheme(savedTheme === 'dark');
            else applyTheme(window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches);

            const prefSaveImg = await getMeta('saveOriginalImages');
            saveOriginalImagesPref = prefSaveImg !== false;
            $('formSaveOriginalToggle').checked = saveOriginalImagesPref;
            $('aiSaveOriginalToggle').checked = saveOriginalImagesPref;
        }

        async function refreshImagesMeta() {
            imagesMeta = [];
            const tx = db.transaction('images', 'readonly');
            const store = tx.objectStore('images');
            return new Promise((resolve) => {
                const req = store.openCursor();
                req.onsuccess = (e) => {
                    const cursor = e.target.result;
                    if (cursor) {
                        const val = cursor.value;
                        imagesMeta.push({
                            id: val.id,
                            deckId: val.deckId || '',
                            questionId: val.questionId || '',
                            name: val.name || 'image',
                            mimeType: val.mimeType || 'image/png',
                            size: val.size || (val.blob ? val.blob.size : 0),
                            createdAt: val.createdAt || ''
                        });
                        cursor.continue();
                    } else {
                        imagesMeta.sort((a, b) => new Date(b.createdAt || 0) - new Date(a.createdAt || 0));
                        resolve();
                    }
                };
                req.onerror = () => resolve();
            });
        }

        // --- 5. THEO DÕI DUNG LƯỢNG 10 GB & PERSISTENT STORAGE ---
        function setStorageIndicator(text, tone = 'ok') {
            const dotCls = tone === 'error' ? 'bg-rose-500' : tone === 'syncing' ? 'bg-amber-400 animate-pulse' : tone === 'cloud' ? 'bg-sky-500' : 'bg-emerald-500';
            if ($('headerStatusDot')) $('headerStatusDot').className = `w-2 h-2 rounded-full shrink-0 ${dotCls}`;
            if ($('sidebarStatusDot')) $('sidebarStatusDot').className = `w-2 h-2 rounded-full shrink-0 ${dotCls}`;
            if ($('sidebarStatusText')) $('sidebarStatusText').textContent = text;
            if ($('storageModalSubStatus')) $('storageModalSubStatus').textContent = text;
        }

        async function updateStorageMetricsUI() {
            const qBytes = estimateJsonBytes(decks) + estimateJsonBytes(questions);
            const hBytes = estimateJsonBytes(historyRecords);
            const imgBytes = imagesMeta.reduce((sum, im) => sum + (Number(im.size) || 0), 0);
            const totalUsed = qBytes + hBytes + imgBytes;
            const pct = Math.min(100, Math.max(totalUsed > 0 ? 1 : 0, (totalUsed / TARGET_QUOTA_BYTES) * 100));

            $('statUsedVsTarget').textContent = `${formatBytes(totalUsed)} / 10 GB`;
            $('headerStorageLabel').textContent = `${formatBytes(totalUsed)} / 10 GB`;
            $('sidebarStorageBytes').textContent = `${formatBytes(totalUsed)} / 10 GB`;
            $('statStorageBar').style.width = `${Math.max(1, pct)}%`;
            $('sidebarStorageMiniBar').style.width = `${Math.max(1, pct)}%`;

            $('statQuestionsBytes').textContent = formatBytes(qBytes);
            $('statQuestionsSub').textContent = `${decks.length} bộ đề · ${questions.length} câu`;
            $('statHistoryBytes').textContent = formatBytes(hBytes);
            $('statHistorySub').textContent = `${historyRecords.length} lượt làm bài`;
            $('statImagesBytes').textContent = formatBytes(imgBytes);
            $('statImagesSub').textContent = `${imagesMeta.length} tệp ảnh`;

            $('backupLargeWarning').classList.toggle('hidden', imgBytes <= 100 * 1024 * 1024);

            // Kiểm tra hạn mức thực tế từ trình duyệt
            if (navigator.storage && typeof navigator.storage.estimate === 'function') {
                try {
                    const est = await navigator.storage.estimate();
                    const quota = est.quota || 0;
                    const usage = est.usage || 0;
                    $('statBrowserQuotaText').textContent = `Hạn mức trình duyệt cấp: ${formatBytes(quota)} (đang dùng ~${formatBytes(usage)})`;
                    const warnBox = $('quotaWarningBox');
                    if (quota > 0 && quota < TARGET_QUOTA_BYTES) {
                        warnBox.classList.remove('hidden');
                        warnBox.textContent = `Lưu ý: Trình duyệt hiện chỉ cấp tối đa ${formatBytes(quota)} cho trang này (thấp hơn mục tiêu 10 GB). Dung lượng thực tế phụ thuộc vào ổ đĩa trống của thiết bị và chính sách của trình duyệt (Safari/iframe thường giới hạn thấp hơn Chrome/Edge).`;
                    } else {
                        warnBox.classList.add('hidden');
                    }
                } catch {
                    $('statBrowserQuotaText').textContent = 'Không thể đọc hạn mức trình duyệt.';
                }
            } else {
                $('statBrowserQuotaText').textContent = 'Trình duyệt không hỗ trợ Storage Estimate API.';
            }

            // Kiểm tra trạng thái Persistent Storage
            if (navigator.storage && typeof navigator.storage.persisted === 'function') {
                try {
                    const persisted = await navigator.storage.persisted();
                    const badge = $('persistStatusBadge');
                    const btn = $('requestPersistBtn');
                    if (persisted) {
                        badge.textContent = 'Đã bật bền vững';
                        badge.className = 'px-2 py-0.5 rounded-full text-[10px] font-bold bg-emerald-100 dark:bg-emerald-950 text-emerald-700 dark:text-emerald-300';
                        btn.textContent = 'Đã kích hoạt';
                        btn.disabled = true;
                        btn.classList.add('opacity-60', 'cursor-default');
                    } else {
                        badge.textContent = 'Chưa bật';
                        badge.className = 'px-2 py-0.5 rounded-full text-[10px] font-bold bg-amber-100 dark:bg-amber-950 text-amber-700 dark:text-amber-300';
                        btn.disabled = false;
                        btn.classList.remove('opacity-60', 'cursor-default');
                    }
                } catch {}
            }
        }

        async function requestPersistentStorage() {
            if (!navigator.storage || typeof navigator.storage.persist !== 'function') {
                showToast('Trình duyệt này không hỗ trợ yêu cầu lưu trữ bền vững.', 'warning');
                return;
            }
            try {
                const granted = await navigator.storage.persist();
                showToast(
                    granted ? 'Đã kích hoạt lưu trữ bền vững thành công!' : 'Trình duyệt chưa cấp quyền bền vững (vẫn lưu bình thường trong IndexedDB).',
                    granted ? 'success' : 'warning'
                );
                await updateStorageMetricsUI();
            } catch {
                showToast('Không thể yêu cầu quyền lưu trữ bền vững.', 'error');
            }
        }

        // --- 6. THƯ VIỆN ẢNH GỐC & LIGHTBOX (BLOB) ---
        function revokeLibraryUrls() {
            libraryObjectUrls.forEach(u => { try { URL.revokeObjectURL(u); } catch {} });
            libraryObjectUrls = [];
        }

        async function openImageLightbox(imageId, fallbackCaption = 'Ảnh gốc') {
            try {
                const rec = await idbGet('images', imageId);
                if (!rec || !rec.blob) {
                    showToast('Không tìm thấy ảnh gốc này trong IndexedDB!', 'warning');
                    return;
                }
                if (activeLightboxUrl) URL.revokeObjectURL(activeLightboxUrl);
                activeLightboxUrl = URL.createObjectURL(rec.blob);
                $('lightboxImg').src = activeLightboxUrl;
                $('lightboxCaption').textContent = `${rec.name || fallbackCaption} (${formatBytes(rec.size || rec.blob.size)})`;
                openModal('imageLightboxModal');
            } catch (err) {
                showToast('Không thể mở ảnh gốc: ' + err.message, 'error');
            }
        }

        function closeImageLightbox() {
            closeModal('imageLightboxModal');
            $('lightboxImg').src = '';
            if (activeLightboxUrl) {
                URL.revokeObjectURL(activeLightboxUrl);
                activeLightboxUrl = null;
            }
        }

        async function renderLibraryGrid() {
            revokeLibraryUrls();
            const grid = $('libraryGrid');
            const totalSize = imagesMeta.reduce((s, im) => s + (im.size || 0), 0);
            $('librarySummaryText').textContent = `${imagesMeta.length} ảnh · ${formatBytes(totalSize)}`;

            if (imagesMeta.length === 0) {
                grid.innerHTML = `<div class="col-span-full p-8 text-center text-xs text-slate-400 border border-dashed border-slate-300 dark:border-slate-700 rounded-2xl">Chưa có ảnh gốc nào trong thư viện IndexedDB.</div>`;
                return;
            }

            grid.innerHTML = '';
            for (const im of imagesMeta) {
                const rec = await idbGet('images', im.id);
                if (!rec || !rec.blob) continue;
                const url = URL.createObjectURL(rec.blob);
                libraryObjectUrls.push(url);

                const deck = decks.find(d => d.id === im.deckId);
                const card = document.createElement('div');
                card.className = 'rounded-xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-800 overflow-hidden flex flex-col';
                card.innerHTML = `
                    <div class="relative aspect-square bg-slate-100 dark:bg-slate-900 cursor-pointer overflow-hidden" data-lb-id="${escapeHtml(im.id)}">
                        <img src="${url}" alt="${escapeHtml(im.name)}" class="w-full h-full object-cover hover:scale-105 transition">
                        <button type="button" data-del-img="${escapeHtml(im.id)}" class="absolute top-1.5 right-1.5 w-6 h-6 rounded-full bg-black/70 hover:bg-rose-600 text-white flex items-center justify-center transition" title="Xóa ảnh này">
                            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
                        </button>
                    </div>
                    <div class="p-2 text-[11px] space-y-0.5">
                        <div class="font-semibold truncate" title="${escapeHtml(im.name)}">${escapeHtml(im.name)}</div>
                        <div class="text-slate-500 dark:text-slate-400 flex items-center justify-between">
                            <span>${formatBytes(im.size)}</span>
                            <span class="truncate max-w-[90px]">${deck ? escapeHtml(deck.name) : 'Tự do'}</span>
                        </div>
                    </div>
                `;
                grid.appendChild(card);
            }
        }

        async function clearAllOriginalImages() {
            openConfirmModal(
                'Xóa toàn bộ ảnh gốc?',
                'Tất cả ảnh gốc trong IndexedDB sẽ bị xóa để giải phóng dung lượng. Bộ đề và câu hỏi vẫn được giữ nguyên.',
                async () => {
                    try {
                        await idbClear('images');
                        for (const q of questions) {
                            if (q.imageId) {
                                q.imageId = null;
                                await idbPut('questions', q);
                            }
                        }
                        await refreshImagesMeta();
                        await markSaved();
                        renderLibraryGrid();
                        refreshAllViews();
                        showToast('Đã xóa toàn bộ ảnh gốc để giải phóng dung lượng!');
                    } catch (err) {
                        handleStorageError(err);
                    }
                },
                'Xóa hết ảnh'
            );
        }

        // --- 7. GIAO DIỆN SÁNG / TỐI ---
        function applyTheme(isDark) {
            document.documentElement.classList.toggle('dark', isDark);
            $('sunIcon')?.classList.toggle('hidden', !isDark);
            $('moonIcon')?.classList.toggle('hidden', isDark);
        }

        async function toggleTheme() {
            const nextDark = !document.documentElement.classList.contains('dark');
            applyTheme(nextDark);
            await setMeta('theme', nextDark ? 'dark' : 'light');
        }

        // --- 8. QUẢN LÝ BỘ ĐỀ & CÂU HỎI ---
        function getCurrentDeck() {
            if (!decks.length) return null;
            return decks.find(d => d.id === currentDeckId) || decks[0];
        }

        function getQuestionsOfDeck(deckId) {
            return questions.filter(q => q.deckId === deckId);
        }

        function renderDeckList() {
            const container = $('deckList');
            if (!container) return;
            if (decks.length === 0) {
                container.innerHTML = `<div class="p-4 text-center text-xs text-slate-400 border border-dashed border-slate-200 dark:border-slate-800 rounded-xl">Chưa có bộ đề nào.<br>Bấm <strong>Tạo mới</strong> ở trên để bắt đầu.</div>`;
                return;
            }
            container.innerHTML = decks.map(deck => {
                const isActive = deck.id === currentDeckId;
                const qCount = getQuestionsOfDeck(deck.id).length;
                return `
                    <div data-deck-id="${escapeHtml(deck.id)}" class="group flex items-center justify-between p-3 rounded-xl cursor-pointer transition ${
                        isActive ? 'bg-indigo-50 dark:bg-indigo-950/60 text-indigo-700 dark:text-indigo-300 font-semibold' : 'hover:bg-slate-100 dark:hover:bg-slate-800/70 text-slate-700 dark:text-slate-300'
                    }">
                        <div class="min-w-0 flex-1 pr-2">
                            <div class="truncate text-sm">${escapeHtml(deck.name)}</div>
                            <div class="text-xs ${isActive ? 'text-indigo-500 dark:text-indigo-400' : 'text-slate-400'}">${qCount} câu hỏi</div>
                        </div>
                        <button type="button" data-delete-deck="${escapeHtml(deck.id)}" class="opacity-100 sm:opacity-0 sm:group-hover:opacity-100 p-1.5 rounded-lg text-slate-400 hover:text-rose-600 hover:bg-rose-50 dark:hover:bg-rose-950/50 transition" title="Xóa bộ đề">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
                        </button>
                    </div>
                `;
            }).join('');
        }

        function refreshAllViews() {
            if (!decks.length) {
                currentDeckId = null;
                $('noDecksEmptyState').classList.remove('hidden');
                $('activeDeckManageContainer').classList.add('hidden');
            } else {
                if (!decks.some(d => d.id === currentDeckId)) currentDeckId = decks[0].id;
                const deck = getCurrentDeck();
                const deckQs = getQuestionsOfDeck(deck.id);
                $('noDecksEmptyState').classList.add('hidden');
                $('activeDeckManageContainer').classList.remove('hidden');
                $('currentDeckTitle').textContent = deck.name;
                $('currentDeckStats').textContent = `${deckQs.length} câu hỏi`;
                renderQuestionList();
            }
            renderDeckList();
            renderHistoryList();
            if (currentMainTab === 'study') exitQuiz();
        }

        async function ensureDeckExists(defaultName = 'Bộ đề mới') {
            let deck = getCurrentDeck();
            if (!deck) {
                const now = new Date().toISOString();
                deck = { id: 'deck_' + Date.now(), name: defaultName, description: '', createdAt: now, updatedAt: now };
                await idbPut('decks', deck);
                decks.unshift(deck);
                currentDeckId = deck.id;
            }
            return deck;
        }

        function openDeckModal(mode) {
            if (mode === 'rename' && !getCurrentDeck()) return;
            deckModalMode = mode;
            $('deckModalTitle').textContent = mode === 'create' ? 'Tạo bộ đề mới' : 'Đổi tên bộ đề';
            $('deckNameInput').value = mode === 'create' ? '' : getCurrentDeck().name;
            openModal('deckModal');
            setTimeout(() => $('deckNameInput').focus(), 50);
        }

        async function handleSaveDeck(e) {
            e.preventDefault();
            const name = $('deckNameInput').value.trim();
            if (!name) return;
            const now = new Date().toISOString();
            try {
                if (deckModalMode === 'create') {
                    const newDeck = { id: 'deck_' + Date.now(), name, description: '', createdAt: now, updatedAt: now };
                    await idbPut('decks', newDeck);
                    decks.unshift(newDeck);
                    currentDeckId = newDeck.id;
                    showToast(`Đã tạo bộ đề "${name}"`);
                } else {
                    const deck = getCurrentDeck();
                    if (deck) {
                        deck.name = name;
                        deck.updatedAt = now;
                        await idbPut('decks', deck);
                        showToast('Đã đổi tên bộ đề');
                    }
                }
                closeModal('deckModal');
                await markSaved();
                refreshAllViews();
            } catch (err) { handleStorageError(err); }
        }

        function confirmDeleteDeck(deckId) {
            const deck = decks.find(d => d.id === deckId);
            if (!deck) return;
            const deckQs = getQuestionsOfDeck(deckId);
            openConfirmModal(
                'Xóa bộ đề?',
                `Bạn có chắc muốn xóa "${deck.name}" cùng ${deckQs.length} câu hỏi bên trong?`,
                async () => {
                    try {
                        await idbDelete('decks', deckId);
                        for (const q of deckQs) await idbDelete('questions', q.id);
                        decks = decks.filter(d => d.id !== deckId);
                        questions = questions.filter(q => q.deckId !== deckId);
                        if (currentDeckId === deckId) currentDeckId = decks[0]?.id || null;
                        await markSaved();
                        refreshAllViews();
                        showToast('Đã xóa bộ đề');
                    } catch (err) { handleStorageError(err); }
                },
                'Xóa'
            );
        }

        function updateFormAttachedUI() {
            const wrap = $('formAttachedImageInfo');
            if (formPendingBlob) {
                wrap.classList.remove('hidden');
            } else {
                wrap.classList.add('hidden');
            }
        }

        function resetQuestionForm() {
            $('questionForm')?.reset();
            $('editQuestionId').value = '';
            formPendingBlob = null;
            updateFormAttachedUI();
            const firstRadio = document.querySelector('input[name="correctOption"][value="0"]');
            if (firstRadio) firstRadio.checked = true;
            $('formHeading').innerHTML = `<span class="w-2 h-6 rounded-full bg-indigo-600 inline-block"></span> Thêm câu hỏi mới`;
            $('saveQuestionBtn').innerHTML = `<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"/></svg> Thêm câu hỏi`;
            $('cancelEditBtn').classList.add('hidden');
        }

        async function handleSaveQuestion(e) {
            e.preventDefault();
            try {
                const deck = await ensureDeckExists();
                const editId = $('editQuestionId').value;
                const questionText = $('qText').value.trim();
                const options = [0, 1, 2, 3].map(i => $(`opt${i}`).value.trim());
                const correctIndex = parseInt(document.querySelector('input[name="correctOption"]:checked')?.value || '0', 10);
                const explanation = $('qExplanation').value.trim();
                if (!questionText || options.some(o => !o)) {
                    showToast('Vui lòng nhập đầy đủ câu hỏi và 4 đáp án!', 'error');
                    return;
                }

                const now = new Date().toISOString();
                const qId = editId || ('q_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6));
                let imageId = null;

                // Xử lý lưu ảnh gốc dạng Blob nếu có
                if (formPendingBlob) {
                    if (formPendingBlob.isExisting && formPendingBlob.id) {
                        imageId = formPendingBlob.id;
                    } else if ($('formSaveOriginalToggle').checked && formPendingBlob.blob) {
                        imageId = 'img_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6);
                        await idbPut('images', {
                            id: imageId,
                            deckId: deck.id,
                            questionId: qId,
                            name: formPendingBlob.name || 'image.png',
                            mimeType: formPendingBlob.mimeType || 'image/png',
                            size: formPendingBlob.blob.size,
                            blob: formPendingBlob.blob,
                            createdAt: now
                        });
                        await refreshImagesMeta();
                    }
                }

                if (editId) {
                    const idx = questions.findIndex(q => q.id === editId);
                    if (idx !== -1) {
                        questions[idx] = { ...questions[idx], question: questionText, options, correctIndex, explanation, imageId, updatedAt: now };
                        await idbPut('questions', questions[idx]);
                        showToast('Đã cập nhật câu hỏi');
                    }
                } else {
                    const newQ = { id: qId, deckId: deck.id, question: questionText, options, correctIndex, explanation, imageId, createdAt: now, updatedAt: now };
                    await idbPut('questions', newQ);
                    questions.unshift(newQ);
                    showToast('Đã thêm câu hỏi mới vào IndexedDB');
                }

                deck.updatedAt = now;
                await idbPut('decks', deck);
                resetQuestionForm();
                await markSaved();
                refreshAllViews();
            } catch (err) { handleStorageError(err); }
        }

        function editQuestion(questionId) {
            const q = questions.find(item => item.id === questionId);
            if (!q) return;
            $('editQuestionId').value = q.id;
            $('qText').value = q.question;
            q.options.forEach((opt, idx) => { $(`opt${idx}`).value = opt; });
            const radio = document.querySelector(`input[name="correctOption"][value="${q.correctIndex}"]`);
            if (radio) radio.checked = true;
            $('qExplanation').value = q.explanation || '';

            if (q.imageId) {
                formPendingBlob = { id: q.imageId, isExisting: true };
            } else {
                formPendingBlob = null;
            }
            updateFormAttachedUI();

            $('formHeading').innerHTML = `<span class="w-2 h-6 rounded-full bg-amber-500 inline-block"></span> Chỉnh sửa câu hỏi`;
            $('saveQuestionBtn').textContent = 'Lưu thay đổi';
            $('cancelEditBtn').classList.remove('hidden');
            $('questionForm').scrollIntoView({ behavior: 'smooth', block: 'center' });
        }

        function confirmDeleteQuestion(questionId) {
            openConfirmModal(
                'Xóa câu hỏi?',
                'Bạn có chắc chắn muốn xóa câu hỏi này khỏi bộ đề?',
                async () => {
                    try {
                        await idbDelete('questions', questionId);
                        questions = questions.filter(q => q.id !== questionId);
                        await markSaved();
                        refreshAllViews();
                        showToast('Đã xóa câu hỏi');
                    } catch (err) { handleStorageError(err); }
                },
                'Xóa'
            );
        }

        function renderQuestionList() {
            const deck = getCurrentDeck();
            const container = $('questionListContainer');
            if (!container || !deck) return;
            const deckQs = getQuestionsOfDeck(deck.id);
            const keyword = ($('searchQuestionInput')?.value || '').trim().toLowerCase();
            const filtered = deckQs.filter(q =>
                q.question.toLowerCase().includes(keyword) || q.options.some(o => o.toLowerCase().includes(keyword))
            );

            if (deckQs.length === 0) {
                container.innerHTML = `
                    <div class="bg-white dark:bg-slate-900 p-8 rounded-2xl border border-dashed border-slate-300 dark:border-slate-700 text-center space-y-4">
                        <p class="text-slate-500 dark:text-slate-400 text-sm">Bộ đề này chưa có câu hỏi nào.</p>
                        <div class="flex flex-wrap items-center justify-center gap-2.5">
                            <button type="button" data-empty-action="focus-form" class="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition">+ Thêm câu hỏi</button>
                            <button type="button" data-empty-action="open-ai" class="px-4 py-2 rounded-xl bg-violet-600 hover:bg-violet-700 text-white text-xs font-semibold transition">Quét ảnh AI</button>
                            <button type="button" data-empty-action="open-bulk" class="px-4 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-xs font-semibold transition">Nhập nhanh</button>
                        </div>
                    </div>
                `;
                return;
            }
            if (filtered.length === 0) {
                container.innerHTML = `<div class="bg-white dark:bg-slate-900 p-8 rounded-2xl border border-dashed border-slate-300 dark:border-slate-700 text-center text-slate-500 text-sm">Không tìm thấy câu hỏi phù hợp.</div>`;
                return;
            }

            container.innerHTML = filtered.map((q, idx) => `
                <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-xs hover:border-indigo-300 dark:hover:border-indigo-800 transition">
                    <div class="flex items-start justify-between gap-3">
                        <div class="font-semibold text-slate-900 dark:text-white text-sm sm:text-base leading-relaxed">
                            <span class="text-indigo-600 dark:text-indigo-400 mr-1.5">#${idx + 1}</span>
                            ${escapeHtml(q.question)}
                            ${q.imageId ? `
                                <button type="button" data-view-q-img="${escapeHtml(q.imageId)}" class="ml-2 inline-flex items-center gap-1 px-2 py-0.5 rounded-lg text-[11px] font-semibold bg-violet-50 dark:bg-violet-950/60 text-violet-700 dark:text-violet-300 border border-violet-200 dark:border-violet-800/60 hover:bg-violet-100 transition">
                                    <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"/></svg>
                                    Xem ảnh gốc
                                </button>
                            ` : ''}
                        </div>
                        <div class="flex items-center gap-1 shrink-0">
                            <button type="button" data-edit-q="${escapeHtml(q.id)}" class="p-2 rounded-lg text-slate-400 hover:text-indigo-600 hover:bg-indigo-50 dark:hover:bg-indigo-950/50 transition" title="Sửa">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"/></svg>
                            </button>
                            <button type="button" data-delete-q="${escapeHtml(q.id)}" class="p-2 rounded-lg text-slate-400 hover:text-rose-600 hover:bg-rose-50 dark:hover:bg-rose-950/50 transition" title="Xóa">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
                            </button>
                        </div>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 mt-3">
                        ${q.options.map((opt, optIdx) => `
                            <div class="px-3 py-2 rounded-xl text-xs sm:text-sm flex items-center gap-2 ${
                                optIdx === q.correctIndex ? 'bg-emerald-50 dark:bg-emerald-950/40 text-emerald-700 dark:text-emerald-300 border border-emerald-200 dark:border-emerald-800/60 font-medium' : 'bg-slate-50 dark:bg-slate-800/50 text-slate-600 dark:text-slate-400'
                            }">
                                <span class="font-bold">${OPTION_LABELS[optIdx]}.</span>
                                <span class="truncate">${escapeHtml(opt)}</span>
                            </div>
                        `).join('')}
                    </div>
                    ${q.explanation ? `<div class="mt-3 text-xs text-slate-500 dark:text-slate-400 bg-slate-50 dark:bg-slate-800/40 px-3 py-2 rounded-lg"><strong>Giải thích:</strong> ${escapeHtml(q.explanation)}</div>` : ''}
                </div>
            `).join('');
        }

        // --- 9. NHẬP / XUẤT NHANH ---
        function switchBulkTab(tab) {
            const isText = tab === 'text';
            $('bulkTextPane').classList.toggle('hidden', !isText);
            $('bulkJsonPane').classList.toggle('hidden', isText);
            $('bulkTabText').className = isText ? 'pb-2.5 border-b-2 border-indigo-600 text-indigo-600 dark:text-indigo-400' : 'pb-2.5 border-b-2 border-transparent text-slate-500 hover:text-slate-700 dark:hover:text-slate-300';
            $('bulkTabJson').className = !isText ? 'pb-2.5 border-b-2 border-indigo-600 text-indigo-600 dark:text-indigo-400' : 'pb-2.5 border-b-2 border-transparent text-slate-500 hover:text-slate-700 dark:hover:text-slate-300';
        }

        async function processBulkTextImport() {
            const raw = $('bulkTextInput').value.trim();
            if (!raw) { showToast('Vui lòng dán nội dung câu hỏi!', 'error'); return; }
            const ansMap = { A: 0, B: 1, C: 2, D: 3, '1': 0, '2': 1, '3': 2, '4': 3 };
            const parsed = [];
            raw.split(/\n\s*\n/).forEach(block => {
                const lines = block.split('\n').map(l => l.trim()).filter(Boolean);
                lines.forEach(line => {
                    if (line.includes('|')) {
                        const parts = line.split('|').map(p => p.trim());
                        if (parts.length >= 6) {
                            parsed.push({ question: parts[0], options: parts.slice(1, 5), correctIndex: ansMap[parts[5].toUpperCase()] ?? 0, explanation: parts[6] || '' });
                        }
                    }
                });
                if (lines.length >= 5 && !lines[0].includes('|')) {
                    const question = lines[0].replace(/^(Câu\s*\d+\s*[:.]\s*)/i, '').trim();
                    let correctIndex = 0;
                    const options = lines.slice(1, 5).map((opt, idx) => {
                        let c = opt;
                        if (c.startsWith('*')) { correctIndex = idx; c = c.slice(1).trim(); }
                        return c.replace(/^[A-D][.)]\s*/i, '').trim();
                    });
                    let explanation = '';
                    for (let i = 5; i < lines.length; i++) {
                        const m = lines[i].match(/^(đáp án|answer)\s*[:.]\s*([A-D1-4])/i);
                        if (m) correctIndex = ansMap[m[2].toUpperCase()] ?? correctIndex;
                        else explanation = lines[i].replace(/^giải thích\s*:\s*/i, '').trim();
                    }
                    parsed.push({ question, options, correctIndex, explanation });
                }
            });
            if (!parsed.length) { showToast('Không nhận diện được câu hỏi hợp lệ!', 'error'); return; }
            const deck = await ensureDeckExists();
            const now = new Date().toISOString();
            for (const item of parsed) {
                const newQ = { id: 'q_' + Date.now() + '_' + Math.random().toString(36).slice(2, 7), deckId: deck.id, ...item, imageId: null, createdAt: now, updatedAt: now };
                await idbPut('questions', newQ);
                questions.unshift(newQ);
            }
            $('bulkTextInput').value = '';
            closeModal('bulkModal');
            await markSaved();
            refreshAllViews();
            showToast(`Đã nhập ${parsed.length} câu hỏi!`);
        }

        async function importDeckJsonString(raw) {
            try {
                const parsed = JSON.parse(raw);
                if (!Array.isArray(parsed)) throw new Error('Dữ liệu phải là một mảng JSON');
                const deck = await ensureDeckExists();
                const now = new Date().toISOString();
                let count = 0;
                for (const item of parsed) {
                    if (!item || !item.question || !Array.isArray(item.options) || item.options.length !== 4) continue;
                    const newQ = {
                        id: 'q_' + Date.now() + '_' + Math.random().toString(36).slice(2, 7),
                        deckId: deck.id,
                        question: String(item.question),
                        options: item.options.map(String),
                        correctIndex: Math.max(0, Math.min(3, Number(item.correctIndex) || 0)),
                        explanation: item.explanation ? String(item.explanation) : '',
                        imageId: null,
                        createdAt: now,
                        updatedAt: now
                    };
                    await idbPut('questions', newQ);
                    questions.unshift(newQ);
                    count++;
                }
                if (!count) throw new Error('Không có câu hỏi hợp lệ');
                $('bulkJsonInput').value = '';
                closeModal('bulkModal');
                await markSaved();
                refreshAllViews();
                showToast(`Đã nhập ${count} câu hỏi từ JSON!`);
            } catch (err) { showToast('Lỗi JSON: ' + err.message, 'error'); }
        }

        // --- 10. SAO LƯU & KHÔI PHỤC FULL BACKUP ---
        function blobToDataUrl(blob) {
            return new Promise((resolve, reject) => {
                const r = new FileReader();
                r.onload = () => resolve(String(r.result));
                r.onerror = reject;
                r.readAsDataURL(blob);
            });
        }

        function dataUrlToBlob(dataUrl, fallbackMime = 'image/png') {
            const arr = dataUrl.split(',');
            const mime = (arr[0].match(/:(.*?);/) || [])[1] || fallbackMime;
            const bstr = atob(arr[1]);
            let n = bstr.length;
            const u8 = new Uint8Array(n);
            while (n--) u8[n] = bstr.charCodeAt(n);
            return new Blob([u8], { type: mime });
        }

        function downloadJson(data, filename) {
            const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = filename;
            document.body.appendChild(a);
            a.click();
            a.remove();
            URL.revokeObjectURL(url);
        }

        async function downloadFullBackup() {
            const includeImages = $('backupIncludeImagesToggle').checked;
            const now = new Date();
            const pad = (n) => String(n).padStart(2, '0');
            const stamp = `${now.getFullYear()}${pad(now.getMonth() + 1)}${pad(now.getDate())}_${pad(now.getHours())}${pad(now.getMinutes())}`;
            const payload = {
                app: 'QuizLab',
                version: 4,
                storage: 'IndexedDB',
                exportedAt: now.toISOString(),
                decks,
                questions,
                history: historyRecords,
                images: []
            };
            if (includeImages && imagesMeta.length > 0) {
                showToast('Đang đóng gói ảnh gốc vào file sao lưu...');
                const allImgs = await idbGetAll('images');
                for (const im of allImgs) {
                    if (!im.blob) continue;
                    const dataUrl = await blobToDataUrl(im.blob);
                    payload.images.push({
                        id: im.id, deckId: im.deckId, questionId: im.questionId,
                        name: im.name, mimeType: im.mimeType, size: im.size, createdAt: im.createdAt, dataUrl
                    });
                }
            }
            downloadJson(payload, `QuizLab_Backup_${stamp}.json`);
            showToast('Đã tải file sao lưu (.json)!');
        }

        function handleBackupFileSelected(file) {
            if (!file) return;
            const reader = new FileReader();
            reader.onload = () => {
                try {
                    const parsed = JSON.parse(String(reader.result));
                    if (!parsed || !Array.isArray(parsed.decks)) throw new Error('File không đúng định dạng sao lưu QuizLab.');
                    let qs = Array.isArray(parsed.questions) ? parsed.questions : [];
                    if (!qs.length) {
                        // Hỗ trợ file backup v3 cũ (questions lồng trong deck)
                        parsed.decks.forEach(d => {
                            if (Array.isArray(d.questions)) {
                                d.questions.forEach(q => qs.push({ ...q, deckId: d.id }));
                            }
                        });
                    }
                    pendingBackupData = {
                        decks: parsed.decks,
                        questions: qs,
                        history: Array.isArray(parsed.history) ? parsed.history : [],
                        images: Array.isArray(parsed.images) ? parsed.images : []
                    };
                    $('restoreSummaryText').textContent = `File chứa ${pendingBackupData.decks.length} bộ đề, ${pendingBackupData.questions.length} câu hỏi, ${pendingBackupData.history.length} lượt làm bài và ${pendingBackupData.images.length} ảnh gốc. Bạn muốn khôi phục theo cách nào?`;
                    openModal('restoreModeModal');
                } catch (err) {
                    showToast('Không thể đọc file sao lưu: ' + err.message, 'error');
                }
            };
            reader.readAsText(file);
        }

        async function applyBackupRestore(mode) {
            if (!pendingBackupData) return;
            try {
                if (mode === 'overwrite') {
                    await idbClear('decks');
                    await idbClear('questions');
                    await idbClear('history');
                    if (pendingBackupData.images.length > 0) await idbClear('images');
                }
                const now = new Date().toISOString();
                for (const d of pendingBackupData.decks) {
                    if (!d || !d.name) continue;
                    await idbPut('decks', { id: d.id || ('deck_' + Date.now() + Math.random()), name: String(d.name), description: d.description || '', createdAt: d.createdAt || now, updatedAt: d.updatedAt || now });
                }
                for (const q of pendingBackupData.questions) {
                    if (!q || !q.question || !Array.isArray(q.options)) continue;
                    await idbPut('questions', {
                        id: q.id || ('q_' + Date.now() + Math.random()),
                        deckId: q.deckId,
                        question: String(q.question),
                        options: q.options.slice(0, 4).map(String),
                        correctIndex: Math.max(0, Math.min(3, Number(q.correctIndex) || 0)),
                        explanation: q.explanation ? String(q.explanation) : '',
                        imageId: q.imageId || null,
                        createdAt: q.createdAt || now,
                        updatedAt: q.updatedAt || now
                    });
                }
                for (const h of pendingBackupData.history) {
                    if (!h) continue;
                    await idbPut('history', { ...h, id: h.id || ('hist_' + Date.now() + Math.random()) });
                }
                for (const im of pendingBackupData.images) {
                    if (!im || !im.dataUrl) continue;
                    const blob = dataUrlToBlob(im.dataUrl, im.mimeType);
                    await idbPut('images', {
                        id: im.id, deckId: im.deckId || '', questionId: im.questionId || '',
                        name: im.name || 'image.png', mimeType: im.mimeType || blob.type, size: blob.size, blob, createdAt: im.createdAt || now
                    });
                }
                pendingBackupData = null;
                closeModal('restoreModeModal');
                closeModal('storageModal');
                await loadAllFromIndexedDB();
                await markSaved();
                refreshAllViews();
                showToast('Khôi phục dữ liệu vào IndexedDB thành công!');
            } catch (err) { handleStorageError(err); }
        }

        function requestWipeAllData() {
            openConfirmModal(
                'Xóa toàn bộ dữ liệu? (Bước 1/2)',
                'Toàn bộ bộ đề, câu hỏi, lịch sử và ảnh gốc trong IndexedDB sẽ bị xóa sạch.',
                () => {
                    openConfirmModal(
                        'Xác nhận xóa vĩnh viễn (Bước 2/2)',
                        'Thao tác này không thể hoàn tác nếu bạn chưa sao lưu file (.json). Chắc chắn xóa?',
                        async () => {
                            try {
                                await idbClear('decks');
                                await idbClear('questions');
                                await idbClear('history');
                                await idbClear('images');
                                decks = []; questions = []; historyRecords = []; imagesMeta = []; currentDeckId = null;
                                await markSaved();
                                closeModal('storageModal');
                                refreshAllViews();
                                showToast('Đã xóa toàn bộ dữ liệu IndexedDB!');
                            } catch (err) { handleStorageError(err); }
                        },
                        'Xóa vĩnh viễn'
                    );
                },
                'Tiếp tục'
            );
        }

        // --- 11. ĐÁM MÂY (FIREBASE - CHỈ ĐỒNG BỘ VĂN BẢN) ---
        function initFirebaseIfConfigured() {
            try {
                if (typeof __firebase_config === 'undefined' || !__firebase_config) return;
                const cfg = JSON.parse(__firebase_config);
                if (!cfg || !cfg.apiKey) return;
                const app = initializeApp(cfg);
                fbAuth = getAuth(app);
                fbDb = getFirestore(app);
                cloudAvailable = true;
                onAuthStateChanged(fbAuth, (user) => {
                    currentUser = user || null;
                    updateCloudUI();
                });
                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    signInWithCustomToken(fbAuth, __initial_auth_token).catch(() => {});
                }
            } catch { cloudAvailable = false; }
            updateCloudUI();
        }

        function updateCloudUI() {
            const badge = $('cloudStatusBadge');
            const label = $('sidebarCloudLabel');
            if (!cloudAvailable) {
                badge.textContent = 'Chế độ cục bộ';
                label.textContent = 'Chỉ lưu IndexedDB';
                $('cloudUserInfo').classList.add('hidden');
                $('cloudPushBtn').classList.add('hidden');
                $('cloudPullBtn').classList.add('hidden');
                return;
            }
            if (currentUser) {
                badge.textContent = 'Đã kết nối';
                badge.className = 'px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-emerald-100 dark:bg-emerald-950 text-emerald-700 dark:text-emerald-300';
                label.textContent = 'Đã kết nối Cloud';
                $('cloudUserLabel').textContent = currentUser.email || currentUser.uid;
                $('cloudUserInfo').classList.remove('hidden');
                $('cloudSignInBtn').classList.add('hidden');
                $('cloudPushBtn').classList.remove('hidden');
                $('cloudPullBtn').classList.remove('hidden');
            } else {
                badge.textContent = 'Chưa đăng nhập';
                label.textContent = 'Chưa đăng nhập Cloud';
                $('cloudUserInfo').classList.add('hidden');
                $('cloudSignInBtn').classList.remove('hidden');
                $('cloudPushBtn').classList.add('hidden');
                $('cloudPullBtn').classList.add('hidden');
            }
        }

        async function handleCloudSignIn() {
            if (!cloudAvailable || !fbAuth) {
                showToast('Môi trường chưa cấu hình Firebase. Dữ liệu vẫn an toàn trong IndexedDB!', 'warning');
                return;
            }
            try {
                try { await signInWithPopup(fbAuth, new GoogleAuthProvider()); }
                catch { await signInAnonymously(fbAuth); }
                showToast('Đăng nhập Cloud thành công!');
            } catch { showToast('Không thể đăng nhập Cloud.', 'error'); }
        }

        async function pushToCloud() {
            if (!fbDb || !currentUser) return;
            try {
                const ref = doc(fbDb, 'artifacts', appId, 'users', currentUser.uid, 'quizlab', 'workspace');
                await setDoc(ref, {
                    decksJson: JSON.stringify(decks),
                    questionsJson: JSON.stringify(questions),
                    historyJson: JSON.stringify(historyRecords),
                    updatedAt: new Date().toISOString()
                });
                showToast('Đã đồng bộ văn bản lên Cloud!');
            } catch { showToast('Lỗi đẩy dữ liệu lên Cloud.', 'error'); }
        }

        async function pullFromCloud() {
            if (!fbDb || !currentUser) return;
            try {
                const ref = doc(fbDb, 'artifacts', appId, 'users', currentUser.uid, 'quizlab', 'workspace');
                const snap = await getDoc(ref);
                if (!snap.exists()) { showToast('Chưa có bản sao lưu trên Cloud.', 'warning'); return; }
                const data = snap.data();
                const remoteDecks = data.decksJson ? JSON.parse(data.decksJson) : [];
                const remoteQs = data.questionsJson ? JSON.parse(data.questionsJson) : [];
                const remoteHist = data.historyJson ? JSON.parse(data.historyJson) : [];
                await idbClear('decks');
                await idbClear('questions');
                await idbClear('history');
                for (const d of remoteDecks) await idbPut('decks', d);
                for (const q of remoteQs) await idbPut('questions', q);
                for (const h of remoteHist) await idbPut('history', h);
                await loadAllFromIndexedDB();
                await markSaved();
                refreshAllViews();
                showToast('Đã tải dữ liệu từ Cloud về IndexedDB!');
            } catch { showToast('Lỗi tải dữ liệu từ Cloud.', 'error'); }
        }

        // --- 12. ÔN TẬP, THI THỬ & LỊCH SỬ ---
        function switchMainTab(tab) {
            currentMainTab = tab;
            $('manageView').classList.toggle('hidden', tab !== 'manage');
            $('studyView').classList.toggle('hidden', tab !== 'study');
            $('historyView').classList.toggle('hidden', tab !== 'history');

            const activeCls = 'bg-white dark:bg-slate-700 text-indigo-600 dark:text-white shadow-xs';
            const inactiveCls = 'text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-slate-200';
            $('tabManageBtn').className = `px-2.5 sm:px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all ${tab === 'manage' ? activeCls : inactiveCls}`;
            $('tabStudyBtn').className = `px-2.5 sm:px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all ${tab === 'study' ? activeCls : inactiveCls}`;
            $('tabHistoryBtn').className = `px-2.5 sm:px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all ${tab === 'history' ? activeCls : inactiveCls}`;
            if (tab === 'study') exitQuiz();
            if (tab === 'history') renderHistoryList();
        }

        function updateModeCards() {
            const mode = document.querySelector('input[name="quizMode"]:checked')?.value || 'practice';
            const act = 'border-indigo-600 bg-indigo-50/50 dark:bg-indigo-950/30';
            const inact = 'border-slate-200 dark:border-slate-700 hover:border-slate-300 dark:hover:border-slate-600';
            $('modePracticeLabel').className = `relative flex items-start gap-3 p-4 rounded-xl border-2 cursor-pointer transition ${mode === 'practice' ? act : inact}`;
            $('modeExamLabel').className = `relative flex items-start gap-3 p-4 rounded-xl border-2 cursor-pointer transition ${mode === 'exam' ? act : inact}`;
        }

        function exitQuiz() {
            quizState.active = false;
            const deck = getCurrentDeck();
            const deckQs = deck ? getQuestionsOfDeck(deck.id) : [];
            if (!deck) {
                $('setupDeckTitle').textContent = 'Chưa có bộ đề nào';
                $('setupDeckCount').textContent = 'Tổng cộng 0 câu hỏi';
                $('emptyDeckWarning').classList.remove('hidden');
                $('startQuizBtn').disabled = true;
            } else {
                $('setupDeckTitle').textContent = deck.name;
                $('setupDeckCount').textContent = `Tổng cộng ${deckQs.length} câu hỏi`;
                $('emptyDeckWarning').classList.toggle('hidden', deckQs.length > 0);
                $('startQuizBtn').disabled = deckQs.length === 0;
            }
            $('studySetupScreen').classList.remove('hidden');
            $('studyQuizScreen').classList.add('hidden');
            $('studyResultScreen').classList.add('hidden');
        }

        function startQuiz(customQs = null) {
            const deck = getCurrentDeck();
            const source = customQs || (deck ? getQuestionsOfDeck(deck.id) : []);
            if (!source.length) return;
            const mode = document.querySelector('input[name="quizMode"]:checked')?.value || 'practice';
            const shuffleQ = $('shuffleQuestionsToggle').checked;
            const shuffleO = $('shuffleOptionsToggle').checked;

            let prepared = source.map(q => {
                let opts = q.options.map((text, idx) => ({ text, isCorrect: idx === q.correctIndex }));
                if (shuffleO) opts = shuffleArray(opts);
                return {
                    id: q.id, question: q.question, imageId: q.imageId || null,
                    options: opts.map(o => o.text),
                    correctIndex: opts.findIndex(o => o.isCorrect),
                    explanation: q.explanation || '', originalRef: q
                };
            });
            if (shuffleQ) prepared = shuffleArray(prepared);
            quizState = { active: true, mode, questions: prepared, currentIndex: 0, userAnswers: {}, finished: false, startedAt: Date.now() };
            $('quizModeBadge').textContent = mode === 'practice' ? 'Chế độ Ôn tập' : 'Chế độ Thi thử';
            $('studySetupScreen').classList.add('hidden');
            $('studyResultScreen').classList.add('hidden');
            $('studyQuizScreen').classList.remove('hidden');
            renderCurrentQuizQuestion();
        }

        function renderCurrentQuizQuestion() {
            const q = quizState.questions[quizState.currentIndex];
            const total = quizState.questions.length;
            const selected = quizState.userAnswers[quizState.currentIndex];
            const isPractice = quizState.mode === 'practice';
            const isAnswered = selected !== undefined;

            $('quizProgressText').textContent = `Câu ${quizState.currentIndex + 1} / ${total}`;
            $('quizProgressBar').style.width = `${((quizState.currentIndex + 1) / total) * 100}%`;
            $('quizQuestionText').textContent = q.question;
            $('quizImageBtnWrap').classList.toggle('hidden', !q.imageId);

            $('quizOptionsContainer').innerHTML = q.options.map((optText, idx) => {
                let stateClass = 'border-slate-200 dark:border-slate-700 bg-slate-50/50 dark:bg-slate-800/40 hover:border-indigo-400';
                let badgeClass = 'bg-slate-200/80 dark:bg-slate-700 text-slate-700 dark:text-slate-200';
                if (isPractice && isAnswered) {
                    if (idx === q.correctIndex) {
                        stateClass = 'border-emerald-500 bg-emerald-50 dark:bg-emerald-950/50 text-emerald-800 dark:text-emerald-200 font-semibold';
                        badgeClass = 'bg-emerald-500 text-white';
                    } else if (idx === selected) {
                        stateClass = 'border-rose-500 bg-rose-50 dark:bg-rose-950/50 text-rose-800 dark:text-rose-200';
                        badgeClass = 'bg-rose-500 text-white';
                    } else { stateClass = 'border-slate-200 dark:border-slate-800 opacity-50'; }
                } else if (!isPractice && selected === idx) {
                    stateClass = 'border-indigo-600 bg-indigo-50 dark:bg-indigo-950/60 text-indigo-800 dark:text-indigo-200 font-semibold ring-1 ring-indigo-600';
                    badgeClass = 'bg-indigo-600 text-white';
                }
                return `
                    <button type="button" data-quiz-opt="${idx}" ${isPractice && isAnswered ? 'disabled' : ''} class="w-full text-left p-4 rounded-xl border-2 flex items-center gap-3.5 transition-all ${stateClass}">
                        <span class="w-8 h-8 rounded-lg flex items-center justify-center text-sm font-bold shrink-0 ${badgeClass}">${OPTION_LABELS[idx]}</span>
                        <span class="text-sm sm:text-base leading-snug">${escapeHtml(optText)}</span>
                    </button>
                `;
            }).join('');

            if (isPractice && isAnswered && q.explanation) {
                $('quizExplanationText').textContent = q.explanation;
                $('quizExplanationBox').classList.remove('hidden');
            } else { $('quizExplanationBox').classList.add('hidden'); }

            $('prevQuestionBtn').disabled = quizState.currentIndex === 0;
            $('nextQuestionBtn').textContent = quizState.currentIndex === total - 1 ? (isPractice ? 'Xem kết quả' : 'Nộp bài') : 'Câu tiếp theo →';
        }

        function selectQuizOption(idx) {
            if (quizState.mode === 'practice' && quizState.userAnswers[quizState.currentIndex] !== undefined) return;
            quizState.userAnswers[quizState.currentIndex] = idx;
            renderCurrentQuizQuestion();
        }

        async function finishQuiz() {
            quizState.finished = true;
            let correctCount = 0;
            const details = quizState.questions.map((q, idx) => {
                const isCorrect = quizState.userAnswers[idx] === q.correctIndex;
                if (isCorrect) correctCount++;
                return { questionId: q.id, selected: quizState.userAnswers[idx] ?? null, correctIndex: q.correctIndex, isCorrect };
            });
            const total = quizState.questions.length;
            const accuracy = Math.round((correctCount / total) * 100);
            const durationSec = Math.max(1, Math.round((Date.now() - quizState.startedAt) / 1000));
            const deck = getCurrentDeck();

            const rec = {
                id: 'hist_' + Date.now(),
                deckId: deck?.id || '',
                deckName: deck?.name || 'Bộ đề',
                mode: quizState.mode,
                total, correct: correctCount, wrong: total - correctCount, accuracy, durationSec,
                timestamp: new Date().toISOString(), details
            };
            try {
                await idbPut('history', rec);
                historyRecords.unshift(rec);
                await markSaved();
            } catch (err) { handleStorageError(err); }

            $('resultScoreText').textContent = `${correctCount} / ${total}`;
            $('resultPercentText').textContent = `${accuracy}%`;
            $('resultEmoji').textContent = accuracy === 100 ? '🏆' : accuracy >= 80 ? '🎉' : accuracy >= 50 ? '👍' : '💪';
            $('retryWrongBtn').classList.toggle('hidden', correctCount === total);
            $('studyQuizScreen').classList.add('hidden');
            $('studyResultScreen').classList.remove('hidden');
            renderReviewList('all');
            renderHistoryList();
        }

        function renderReviewList(filter) {
            const act = 'px-3 py-1.5 rounded-lg bg-white dark:bg-slate-700 shadow-xs transition';
            const inact = 'px-3 py-1.5 rounded-lg text-slate-600 dark:text-slate-400 transition';
            $('filterAllBtn').className = filter === 'all' ? act : inact;
            $('filterCorrectBtn').className = filter === 'correct' ? act : inact;
            $('filterWrongBtn').className = filter === 'wrong' ? act : inact;

            const items = quizState.questions.map((q, idx) => ({
                q, idx, userAns: quizState.userAnswers[idx], isCorrect: quizState.userAnswers[idx] === q.correctIndex
            })).filter(it => filter === 'all' || (filter === 'correct' ? it.isCorrect : !it.isCorrect));

            const container = $('reviewListContainer');
            if (!items.length) {
                container.innerHTML = `<div class="p-6 text-center text-sm text-slate-500 bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800">Không có câu hỏi nào trong mục này.</div>`;
                return;
            }
            container.innerHTML = items.map(({ q, idx, userAns, isCorrect }) => `
                <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border ${isCorrect ? 'border-emerald-200 dark:border-emerald-900/60' : 'border-rose-200 dark:border-rose-900/60'} shadow-xs space-y-2">
                    <div class="flex items-start justify-between gap-2">
                        <div class="font-semibold text-sm sm:text-base"><span class="text-slate-400 mr-1">Câu ${idx + 1}:</span> ${escapeHtml(q.question)}</div>
                        <span class="shrink-0 px-2.5 py-0.5 rounded-full text-xs font-bold ${isCorrect ? 'bg-emerald-100 dark:bg-emerald-950 text-emerald-700 dark:text-emerald-300' : 'bg-rose-100 dark:bg-rose-950 text-rose-700 dark:text-rose-300'}">${isCorrect ? 'Đúng' : 'Sai'}</span>
                    </div>
                    <div class="text-xs sm:text-sm space-y-1">
                        <div>Bạn chọn: <strong class="${isCorrect ? 'text-emerald-600' : 'text-rose-600'}">${userAns !== undefined ? `${OPTION_LABELS[userAns]}. ${escapeHtml(q.options[userAns])}` : 'Chưa chọn'}</strong></div>
                        ${!isCorrect ? `<div>Đáp án đúng: <strong class="text-emerald-600">${OPTION_LABELS[q.correctIndex]}. ${escapeHtml(q.options[q.correctIndex])}</strong></div>` : ''}
                    </div>
                    ${q.explanation ? `<div class="text-xs text-slate-600 dark:text-slate-400 bg-slate-50 dark:bg-slate-800/50 p-3 rounded-xl"><strong>Giải thích:</strong> ${escapeHtml(q.explanation)}</div>` : ''}
                </div>
            `).join('');
        }

        function renderHistoryList() {
            const container = $('historyListContainer');
            if (!container) return;
            $('historySummaryText').textContent = `${historyRecords.length} lượt làm bài đã lưu`;
            $('clearHistoryBtn').classList.toggle('hidden', historyRecords.length === 0);
            if (!historyRecords.length) {
                container.innerHTML = `<div class="bg-white dark:bg-slate-900 p-10 rounded-2xl border border-dashed border-slate-300 dark:border-slate-700 text-center text-sm text-slate-500">Chưa có lịch sử làm bài nào.</div>`;
                return;
            }
            container.innerHTML = historyRecords.map(item => `
                <div class="bg-white dark:bg-slate-900 p-4 sm:p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-xs flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="space-y-1 min-w-0">
                        <div class="flex flex-wrap items-center gap-2">
                            <span class="font-bold text-sm sm:text-base truncate">${escapeHtml(item.deckName)}</span>
                            <span class="px-2 py-0.5 rounded-full text-[11px] font-semibold ${item.mode === 'exam' ? 'bg-violet-100 dark:bg-violet-950 text-violet-700 dark:text-violet-300' : 'bg-indigo-100 dark:bg-indigo-950 text-indigo-700 dark:text-indigo-300'}">${item.mode === 'exam' ? 'Thi thử' : 'Ôn tập'}</span>
                        </div>
                        <div class="text-xs text-slate-500">${formatDateTime(item.timestamp)} · ${item.durationSec || 0} giây</div>
                    </div>
                    <div class="flex items-center gap-3 shrink-0">
                        <div class="text-right">
                            <div class="text-sm font-extrabold ${item.accuracy >= 80 ? 'text-emerald-600' : item.accuracy >= 50 ? 'text-amber-600' : 'text-rose-600'}">${item.accuracy}%</div>
                            <div class="text-xs text-slate-500">${item.correct} / ${item.total} câu đúng</div>
                        </div>
                        <button type="button" data-delete-hist="${escapeHtml(item.id)}" class="p-2 rounded-lg text-slate-400 hover:text-rose-600 hover:bg-rose-50 dark:hover:bg-rose-950/50 transition" title="Xóa lượt này">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
                        </button>
                    </div>
                </div>
            `).join('');
        }

        // --- 13. QUÉT ẢNH AI (TỐI ĐA 10 ẢNH) + GIỮ ẢNH GỐC BLOB ---
        function readFileAsDataUrl(file) {
            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                reader.onload = () => resolve(String(reader.result));
                reader.onerror = () => reject(new Error('Không thể đọc tệp ảnh.'));
                reader.readAsDataURL(file);
            });
        }

        async function prepareCompressedForAi(file) {
            const rawDataUrl = await readFileAsDataUrl(file);
            try {
                const img = await new Promise((resolve, reject) => {
                    const i = new Image();
                    i.onload = () => resolve(i);
                    i.onerror = reject;
                    i.src = rawDataUrl;
                });
                const maxSide = 1600;
                let w = img.naturalWidth || img.width;
                let h = img.naturalHeight || img.height;
                if (w > maxSide || h > maxSide) {
                    const ratio = Math.min(maxSide / w, maxSide / h);
                    w = Math.round(w * ratio);
                    h = Math.round(h * ratio);
                }
                const canvas = document.createElement('canvas');
                canvas.width = w; canvas.height = h;
                const ctx = canvas.getContext('2d');
                if (ctx) {
                    ctx.drawImage(img, 0, 0, w, h);
                    const url = canvas.toDataURL('image/jpeg', 0.85);
                    return { previewUrl: url, base64Data: url.split(',')[1], mimeType: 'image/jpeg' };
                }
            } catch {}
            return { previewUrl: rawDataUrl, base64Data: rawDataUrl.split(',')[1], mimeType: file.type || 'image/png' };
        }

        async function callGeminiVisionForQuiz(base64Data, mimeType, singleMode = false) {
            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
            const systemPrompt = `Bạn là trợ lý giáo dục AI trích xuất câu hỏi trắc nghiệm từ hình ảnh. Trả về JSON array, mỗi phần tử gồm question, options (đúng 4 chuỗi), correctIndex (0-3), explanation (ngắn gọn tiếng Việt). Nếu không có câu hỏi rõ ràng trả về [].`;
            const userPrompt = singleMode ? 'Trích xuất 1 câu hỏi trắc nghiệm chính từ ảnh này.' : 'Trích xuất TẤT CẢ câu hỏi trắc nghiệm từ ảnh này.';
            const payload = {
                systemInstruction: { parts: [{ text: systemPrompt }] },
                contents: [{ role: 'user', parts: [{ text: userPrompt }, { inlineData: { mimeType, data: base64Data } }] }],
                generationConfig: {
                    responseMimeType: 'application/json',
                    responseSchema: {
                        type: 'ARRAY',
                        items: {
                            type: 'OBJECT',
                            properties: {
                                question: { type: 'STRING' },
                                options: { type: 'ARRAY', items: { type: 'STRING' } },
                                correctIndex: { type: 'INTEGER' },
                                explanation: { type: 'STRING' }
                            },
                            required: ['question', 'options', 'correctIndex', 'explanation']
                        }
                    }
                }
            };
            let delay = 1000;
            for (let attempt = 0; attempt <= 3; attempt++) {
                const res = await fetch(apiUrl, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(payload) });
                if (!res.ok) {
                    if ((res.status === 429 || res.status >= 500) && attempt < 3) { await new Promise(r => setTimeout(r, delay)); delay *= 2; continue; }
                    throw new Error(`Lỗi kết nối AI (Mã ${res.status}).`);
                }
                const data = await res.json();
                const text = data?.candidates?.[0]?.content?.parts?.[0]?.text;
                if (!text) throw new Error('AI không trả về dữ liệu.');
                const parsed = JSON.parse(text);
                return (Array.isArray(parsed) ? parsed : []).filter(it => it && it.question && Array.isArray(it.options) && it.options.length >= 2).map(it => {
                    const opts = it.options.slice(0, 4).map(String);
                    while (opts.length < 4) opts.push('');
                    return { selected: true, question: String(it.question).trim(), options: opts, correctIndex: Math.max(0, Math.min(3, Number(it.correctIndex) || 0)), explanation: it.explanation ? String(it.explanation).trim() : '' };
                });
            }
        }

        async function handleSingleImageUpload(file) {
            if (!file) return;
            const label = $('formAiFillLabel');
            const textEl = $('formAiFillText');
            label.classList.add('opacity-60', 'pointer-events-none');
            textEl.textContent = 'AI đang đọc...';
            try {
                const aiImg = await prepareCompressedForAi(file);
                const extracted = await callGeminiVisionForQuiz(aiImg.base64Data, aiImg.mimeType, true);
                if (!extracted.length) { showToast('Không tìm thấy câu hỏi rõ ràng trong ảnh!', 'warning'); return; }
                const q = extracted[0];
                $('qText').value = q.question;
                q.options.forEach((opt, i) => { $(`opt${i}`).value = opt; });
                const r = document.querySelector(`input[name="correctOption"][value="${q.correctIndex}"]`);
                if (r) r.checked = true;
                $('qExplanation').value = q.explanation || '';
                if ($('formSaveOriginalToggle').checked) {
                    formPendingBlob = { name: file.name || 'image.png', mimeType: file.type || 'image/png', size: file.size, blob: file, isExisting: false };
                    updateFormAttachedUI();
                }
                showToast('AI đã điền xong câu hỏi!');
            } catch (err) { showToast(err.message, 'error'); }
            finally {
                label.classList.remove('opacity-60', 'pointer-events-none');
                textEl.textContent = 'Tự điền từ ảnh (AI)';
            }
        }

        function openAiImageModal() {
            openModal('aiImageModal');
            renderAiQueueUI();
            renderAiResults();
        }

        function resetAiModal() {
            if (isAiScanning) return;
            aiImageQueue = [];
            aiExtractedQuestions = [];
            $('aiBatchProgressBox').classList.add('hidden');
            renderAiQueueUI();
            renderAiResults();
        }

        async function addImagesToAiQueue(fileList) {
            const imgs = Array.from(fileList || []).filter(f => f.type && f.type.startsWith('image/'));
            if (!imgs.length) { showToast('Vui lòng chọn tệp hình ảnh hợp lệ.', 'error'); return; }
            const remaining = MAX_AI_IMAGES - aiImageQueue.length;
            if (remaining <= 0) { showToast(`Đã đạt tối đa ${MAX_AI_IMAGES} ảnh!`, 'warning'); return; }
            for (const file of imgs.slice(0, remaining)) {
                const prep = await prepareCompressedForAi(file);
                aiImageQueue.push({
                    id: 'qimg_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
                    name: file.name || `Ảnh #${aiImageQueue.length + 1}`,
                    originalBlob: file,
                    mimeType: file.type || 'image/png',
                    size: file.size || 0,
                    previewUrl: prep.previewUrl,
                    base64Data: prep.base64Data,
                    aiMime: prep.mimeType,
                    status: 'pending', errorMsg: '', extractedCount: 0
                });
            }
            renderAiQueueUI();
        }

        function renderAiQueueUI() {
            const count = aiImageQueue.length;
            $('aiQueueCountBadge').textContent = `${count} / ${MAX_AI_IMAGES} ảnh`;
            $('aiDropZoneWrapper').classList.toggle('hidden', count > 0);
            $('aiQueueSection').classList.toggle('hidden', count === 0);
            if (!count) return;
            const pendingCount = aiImageQueue.filter(i => i.status === 'pending' || i.status === 'error').length;
            const successCount = aiImageQueue.filter(i => i.status === 'success').length;
            $('aiQueueSubStats').textContent = `(${successCount} xong, ${pendingCount} chờ quét)`;
            $('aiAddMoreLabel').classList.toggle('opacity-40', isAiScanning || count >= MAX_AI_IMAGES);
            $('aiAddMoreLabel').classList.toggle('pointer-events-none', isAiScanning || count >= MAX_AI_IMAGES);
            $('aiClearAllBtn').disabled = isAiScanning;
            $('aiStartScanBtn').classList.toggle('hidden', isAiScanning);
            $('aiStopScanBtn').classList.toggle('hidden', !isAiScanning);
            $('aiStartScanBtn').disabled = pendingCount === 0;

            $('aiQueueGrid').innerHTML = aiImageQueue.map((img, idx) => {
                const badge = img.status === 'scanning' ? `<span class="px-2 py-0.5 rounded-md text-[10px] font-bold bg-indigo-600 text-white">Đang quét</span>`
                    : img.status === 'success' ? `<span class="px-2 py-0.5 rounded-md text-[10px] font-bold bg-emerald-600 text-white">✓ ${img.extractedCount} câu</span>`
                    : img.status === 'error' ? `<span class="px-2 py-0.5 rounded-md text-[10px] font-bold bg-rose-600 text-white">Lỗi</span>`
                    : `<span class="px-2 py-0.5 rounded-md text-[10px] font-bold bg-slate-800/80 text-white">Chờ quét</span>`;
                return `
                    <div class="relative rounded-xl overflow-hidden border border-slate-200 dark:border-slate-700 bg-slate-100 dark:bg-slate-800 flex flex-col">
                        <div class="relative aspect-square overflow-hidden">
                            <img src="${img.previewUrl}" class="w-full h-full object-cover">
                            <span class="absolute top-1.5 left-1.5 px-1.5 py-0.5 rounded-md text-[10px] font-bold bg-black/65 text-white">#${idx + 1}</span>
                            ${!isAiScanning ? `<button type="button" data-remove-img="${escapeHtml(img.id)}" class="absolute top-1.5 right-1.5 w-6 h-6 rounded-full bg-black/70 hover:bg-rose-600 text-white flex items-center justify-center">×</button>` : ''}
                            <div class="absolute bottom-1.5 left-1.5 right-1.5 flex items-center justify-between gap-1">
                                ${badge}
                                ${img.status === 'error' && !isAiScanning ? `<button type="button" data-retry-img="${escapeHtml(img.id)}" class="px-2 py-0.5 rounded-md text-[10px] font-bold bg-white text-rose-600">Thử lại</button>` : ''}
                            </div>
                        </div>
                        <div class="px-2 py-1 text-[10px] truncate bg-white dark:bg-slate-900">${escapeHtml(img.name)} · ${formatBytes(img.size)}</div>
                    </div>
                `;
            }).join('');
        }

        async function scanOneQueueImage(img, num) {
            img.status = 'scanning'; renderAiQueueUI();
            try {
                const res = await callGeminiVisionForQuiz(img.base64Data, img.aiMime, false);
                aiExtractedQuestions = aiExtractedQuestions.filter(q => q.sourceImageId !== img.id);
                const tagged = res.map(q => ({ ...q, sourceImageId: img.id, sourceImageIndex: num }));
                aiExtractedQuestions.push(...tagged);
                img.status = 'success'; img.extractedCount = tagged.length;
            } catch (err) { img.status = 'error'; img.errorMsg = err.message; }
            renderAiQueueUI(); renderAiResults();
        }

        async function startBatchAiScan() {
            const targets = aiImageQueue.filter(i => i.status === 'pending' || i.status === 'error');
            if (!targets.length || isAiScanning) return;
            isAiScanning = true; stopAiScanRequested = false;
            $('aiBatchProgressBox').classList.remove('hidden');
            renderAiQueueUI();
            let done = 0;
            for (const img of targets) {
                if (stopAiScanRequested) break;
                const num = aiImageQueue.findIndex(i => i.id === img.id) + 1;
                $('aiBatchProgressText').textContent = `Đang xử lý ảnh #${num} (${done + 1}/${targets.length})...`;
                $('aiBatchProgressPercent').textContent = `${Math.round((done / targets.length) * 100)}%`;
                $('aiBatchProgressBar').style.width = `${Math.round((done / targets.length) * 100)}%`;
                await scanOneQueueImage(img, num);
                done++;
                $('aiBatchProgressPercent').textContent = `${Math.round((done / targets.length) * 100)}%`;
                $('aiBatchProgressBar').style.width = `${Math.round((done / targets.length) * 100)}%`;
            }
            isAiScanning = false;
            $('aiBatchProgressText').textContent = `Hoàn tất ${done}/${targets.length} ảnh (${aiExtractedQuestions.length} câu).`;
            renderAiQueueUI(); renderAiResults();
        }

        function renderAiResults() {
            const has = aiExtractedQuestions.length > 0;
            $('aiResultsContainer').classList.toggle('hidden', !has);
            $('aiModalFooter').classList.toggle('hidden', !has);
            if (!has) return;
            $('aiResultsCountTitle').textContent = `Kết quả trích xuất (${aiExtractedQuestions.length} câu)`;
            $('aiResultsList').innerHTML = aiExtractedQuestions.map((q, idx) => `
                <div class="p-4 rounded-2xl border ${q.selected ? 'border-indigo-300 dark:border-indigo-800 bg-white dark:bg-slate-900' : 'border-slate-200 dark:border-slate-800 opacity-60'} space-y-2.5">
                    <div class="flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2">
                            <input type="checkbox" data-ai-toggle="${idx}" ${q.selected ? 'checked' : ''} class="w-4 h-4 rounded text-indigo-600">
                            <span class="text-xs font-bold text-indigo-600">Câu ${idx + 1}</span>
                            <span class="px-2 py-0.5 rounded-md text-[11px] font-semibold bg-violet-100 dark:bg-violet-950 text-violet-700 dark:text-violet-300">Từ ảnh #${q.sourceImageIndex}</span>
                        </div>
                        <button type="button" data-ai-to-form="${idx}" class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-slate-100 dark:bg-slate-800">Đưa vào form</button>
                    </div>
                    <textarea rows="2" data-ai-field="question" data-ai-idx="${idx}" class="w-full px-3 py-2 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800/60 text-sm">${escapeHtml(q.question)}</textarea>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                        ${q.options.map((opt, oi) => `
                            <div class="flex items-center gap-2 px-2.5 py-1.5 rounded-xl border ${q.correctIndex === oi ? 'border-emerald-400 bg-emerald-50/50 dark:bg-emerald-950/30' : 'border-slate-200 dark:border-slate-700'}">
                                <input type="radio" name="aiC_${idx}" data-ai-correct="${idx}" data-opt-idx="${oi}" ${q.correctIndex === oi ? 'checked' : ''} class="w-4 h-4 text-emerald-600">
                                <span class="text-xs font-bold">${OPTION_LABELS[oi]}</span>
                                <input type="text" data-ai-opt="${idx}" data-opt-idx="${oi}" value="${escapeHtml(opt)}" class="flex-1 min-w-0 bg-transparent text-xs outline-none">
                            </div>
                        `).join('')}
                    </div>
                    <input type="text" data-ai-field="explanation" data-ai-idx="${idx}" value="${escapeHtml(q.explanation)}" placeholder="Giải thích..." class="w-full px-3 py-1.5 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50/60 dark:bg-slate-800/40 text-xs">
                </div>
            `).join('');
            const selCount = aiExtractedQuestions.filter(q => q.selected).length;
            $('aiSelectedSummary').textContent = `Đã chọn ${selCount} / ${aiExtractedQuestions.length} câu hỏi`;
            $('aiImportBtn').disabled = selCount === 0;
            $('aiImportBtn').textContent = `Thêm ${selCount} câu đã chọn vào bộ đề`;
        }

        async function importSelectedAiQuestions() {
            const selected = aiExtractedQuestions.filter(q => q.selected && q.question.trim());
            if (!selected.length) return;
            try {
                const deck = await ensureDeckExists('Bộ đề từ ảnh AI');
                const saveOriginal = $('aiSaveOriginalToggle').checked;
                const savedImageIdMap = {};
                const now = new Date().toISOString();

                for (const q of selected) {
                    let imageId = null;
                    if (saveOriginal && q.sourceImageId) {
                        if (!savedImageIdMap[q.sourceImageId]) {
                            const srcImg = aiImageQueue.find(i => i.id === q.sourceImageId);
                            if (srcImg && srcImg.originalBlob) {
                                const newImgId = 'img_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6);
                                await idbPut('images', {
                                    id: newImgId, deckId: deck.id, questionId: '',
                                    name: srcImg.name, mimeType: srcImg.mimeType,
                                    size: srcImg.originalBlob.size, blob: srcImg.originalBlob, createdAt: now
                                });
                                savedImageIdMap[q.sourceImageId] = newImgId;
                            }
                        }
                        imageId = savedImageIdMap[q.sourceImageId] || null;
                    }
                    const newQ = {
                        id: 'q_' + Date.now() + '_' + Math.random().toString(36).slice(2, 7),
                        deckId: deck.id, question: q.question.trim(),
                        options: q.options.map(o => o.trim() || '---'),
                        correctIndex: q.correctIndex, explanation: q.explanation.trim(),
                        imageId, createdAt: now, updatedAt: now
                    };
                    await idbPut('questions', newQ);
                    questions.unshift(newQ);
                }
                await refreshImagesMeta();
                resetAiModal();
                closeModal('aiImageModal');
                await markSaved();
                refreshAllViews();
                showToast(`Đã thêm ${selected.length} câu hỏi vào IndexedDB!`);
            } catch (err) { handleStorageError(err); }
        }

        // --- 14. SWITCH TAB TRONG MODAL LƯU TRỮ ---
        function switchStorageTab(tabName) {
            ['overview', 'library', 'backup', 'cloud'].forEach(t => {
                const pane = $('stPane' + t.charAt(0).toUpperCase() + t.slice(1));
                pane?.classList.toggle('hidden', t !== tabName);
            });
            document.querySelectorAll('.st-tab-btn').forEach(btn => {
                const active = btn.getAttribute('data-st-tab') === tabName;
                btn.className = `st-tab-btn pb-2.5 border-b-2 whitespace-nowrap ${active ? 'border-indigo-600 text-indigo-600 dark:text-indigo-400' : 'border-transparent text-slate-500 hover:text-slate-700 dark:hover:text-slate-300'}`;
            });
            if (tabName === 'library') renderLibraryGrid();
            if (tabName === 'overview') updateStorageMetricsUI();
        }

        // --- 15. GẮN SỰ KIỆN ---
        function bindEvents() {
            $('mobileMenuBtn')?.addEventListener('click', () => toggleMobileSidebar(true));
            $('sidebarOverlay')?.addEventListener('click', () => toggleMobileSidebar(false));
            $('themeToggleBtn')?.addEventListener('click', toggleTheme);
            $('tabManageBtn')?.addEventListener('click', () => switchMainTab('manage'));
            $('tabStudyBtn')?.addEventListener('click', () => switchMainTab('study'));
            $('tabHistoryBtn')?.addEventListener('click', () => switchMainTab('history'));
            $('goStudyBtn')?.addEventListener('click', () => switchMainTab('study'));

            // Modal Lưu trữ
            const openStorage = (tab = 'overview') => { switchStorageTab(tab); updateCloudUI(); openModal('storageModal'); };
            $('openStorageModalBtn')?.addEventListener('click', () => openStorage('overview'));
            $('sidebarStorageBtn')?.addEventListener('click', () => openStorage('overview'));
            $('sidebarCloudActionBtn')?.addEventListener('click', () => openStorage('cloud'));
            document.querySelectorAll('.st-tab-btn').forEach(btn => {
                btn.addEventListener('click', () => switchStorageTab(btn.getAttribute('data-st-tab')));
            });
            $('refreshStorageBtn')?.addEventListener('click', async () => {
                await refreshImagesMeta();
                await updateStorageMetricsUI();
                showToast('Đã làm mới kiểm tra dung lượng!');
            });
            $('requestPersistBtn')?.addEventListener('click', requestPersistentStorage);
            $('clearAllImagesBtn')?.addEventListener('click', clearAllOriginalImages);
            $('downloadFullBackupBtn')?.addEventListener('click', downloadFullBackup);
            $('restoreMergeBtn')?.addEventListener('click', () => applyBackupRestore('merge'));
            $('restoreOverwriteBtn')?.addEventListener('click', () => applyBackupRestore('overwrite'));
            $('wipeAllDataBtn')?.addEventListener('click', requestWipeAllData);

            // Cloud
            $('cloudSignInBtn')?.addEventListener('click', handleCloudSignIn);
            $('cloudSignOutBtn')?.addEventListener('click', () => fbAuth && signOut(fbAuth));
            $('cloudPushBtn')?.addEventListener('click', pushToCloud);
            $('cloudPullBtn')?.addEventListener('click', pullFromCloud);

            // Thư viện ảnh
            $('libraryGrid')?.addEventListener('click', async (e) => {
                const delBtn = e.target.closest('[data-del-img]');
                if (delBtn) {
                    e.stopPropagation();
                    const id = delBtn.getAttribute('data-del-img');
                    await idbDelete('images', id);
                    for (const q of questions) {
                        if (q.imageId === id) { q.imageId = null; await idbPut('questions', q); }
                    }
                    await refreshImagesMeta();
                    await markSaved();
                    renderLibraryGrid();
                    refreshAllViews();
                    showToast('Đã xóa ảnh gốc');
                    return;
                }
                const lb = e.target.closest('[data-lb-id]');
                if (lb) openImageLightbox(lb.getAttribute('data-lb-id'));
            });

            // Lightbox
            $('closeLightboxBtn')?.addEventListener('click', closeImageLightbox);
            $('imageLightboxModal')?.addEventListener('click', (e) => {
                if (e.target === $('imageLightboxModal')) closeImageLightbox();
            });

            // Lưu ảnh gốc pref
            $('formSaveOriginalToggle')?.addEventListener('change', async (e) => {
                saveOriginalImagesPref = e.target.checked;
                $('aiSaveOriginalToggle').checked = saveOriginalImagesPref;
                await setMeta('saveOriginalImages', saveOriginalImagesPref);
            });
            $('aiSaveOriginalToggle')?.addEventListener('change', async (e) => {
                saveOriginalImagesPref = e.target.checked;
                $('formSaveOriginalToggle').checked = saveOriginalImagesPref;
                await setMeta('saveOriginalImages', saveOriginalImagesPref);
            });
            $('formPreviewAttachedBtn')?.addEventListener('click', () => {
                if (!formPendingBlob) return;
                if (formPendingBlob.isExisting && formPendingBlob.id) openImageLightbox(formPendingBlob.id);
                else if (formPendingBlob.blob) {
                    if (activeLightboxUrl) URL.revokeObjectURL(activeLightboxUrl);
                    activeLightboxUrl = URL.createObjectURL(formPendingBlob.blob);
                    $('lightboxImg').src = activeLightboxUrl;
                    $('lightboxCaption').textContent = formPendingBlob.name || 'Ảnh đính kèm';
                    openModal('imageLightboxModal');
                }
            });
            $('formRemoveAttachedBtn')?.addEventListener('click', () => {
                formPendingBlob = null;
                updateFormAttachedUI();
            });

            // Bộ đề & câu hỏi
            $('createDeckBtn')?.addEventListener('click', () => openDeckModal('create'));
            $('emptyCreateDeckBtn')?.addEventListener('click', () => openDeckModal('create'));
            $('emptyOpenAiBtn')?.addEventListener('click', openAiImageModal);
            $('renameDeckBtn')?.addEventListener('click', () => openDeckModal('rename'));
            $('openAiModalBtn')?.addEventListener('click', openAiImageModal);
            $('openBulkModalBtn')?.addEventListener('click', () => { switchBulkTab('text'); openModal('bulkModal'); });
            document.querySelectorAll('[data-close-modal]').forEach(btn => {
                btn.addEventListener('click', () => closeModal(btn.getAttribute('data-close-modal')));
            });
            $('deckList')?.addEventListener('click', (e) => {
                const del = e.target.closest('[data-delete-deck]');
                if (del) { e.stopPropagation(); confirmDeleteDeck(del.getAttribute('data-delete-deck')); return; }
                const item = e.target.closest('[data-deck-id]');
                if (item) { currentDeckId = item.getAttribute('data-deck-id'); resetQuestionForm(); refreshAllViews(); toggleMobileSidebar(false); }
            });
            $('deckForm')?.addEventListener('submit', handleSaveDeck);
            $('questionForm')?.addEventListener('submit', handleSaveQuestion);
            $('cancelEditBtn')?.addEventListener('click', resetQuestionForm);
            $('searchQuestionInput')?.addEventListener('input', renderQuestionList);

            $('questionListContainer')?.addEventListener('click', (e) => {
                const viewImg = e.target.closest('[data-view-q-img]');
                if (viewImg) { openImageLightbox(viewImg.getAttribute('data-view-q-img')); return; }
                const emp = e.target.closest('[data-empty-action]');
                if (emp) {
                    const a = emp.getAttribute('data-empty-action');
                    if (a === 'focus-form') $('qText')?.focus();
                    else if (a === 'open-ai') openAiImageModal();
                    else if (a === 'open-bulk') { switchBulkTab('text'); openModal('bulkModal'); }
                    return;
                }
                const edit = e.target.closest('[data-edit-q]');
                if (edit) { editQuestion(edit.getAttribute('data-edit-q')); return; }
                const del = e.target.closest('[data-delete-q]');
                if (del) confirmDeleteQuestion(del.getAttribute('data-delete-q'));
            });

            // Lịch sử
            $('clearHistoryBtn')?.addEventListener('click', () => {
                openConfirmModal('Xóa lịch sử?', 'Xóa toàn bộ lịch sử làm bài?', async () => {
                    await idbClear('history');
                    historyRecords = [];
                    await markSaved();
                    renderHistoryList();
                    showToast('Đã xóa lịch sử');
                }, 'Xóa');
            });
            $('historyListContainer')?.addEventListener('click', async (e) => {
                const del = e.target.closest('[data-delete-hist]');
                if (del) {
                    const id = del.getAttribute('data-delete-hist');
                    await idbDelete('history', id);
                    historyRecords = historyRecords.filter(h => h.id !== id);
                    await markSaved();
                    renderHistoryList();
                }
            });

            // Bulk
            $('bulkTabText')?.addEventListener('click', () => switchBulkTab('text'));
            $('bulkTabJson')?.addEventListener('click', () => switchBulkTab('json'));
            $('processBulkTextBtn')?.addEventListener('click', processBulkTextImport);
            $('exportDeckJsonBtn')?.addEventListener('click', () => {
                const d = getCurrentDeck();
                if (d) downloadJson(getQuestionsOfDeck(d.id), `${d.name.replace(/\s+/g, '_')}.json`);
            });
            $('copyDeckJsonBtn')?.addEventListener('click', () => {
                const d = getCurrentDeck();
                if (!d) return;
                const t = document.createElement('textarea');
                t.value = JSON.stringify(getQuestionsOfDeck(d.id), null, 2);
                document.body.appendChild(t); t.select(); document.execCommand('copy'); t.remove();
                showToast('Đã sao chép JSON');
            });
            $('processBulkJsonBtn')?.addEventListener('click', () => importDeckJsonString($('bulkJsonInput').value.trim()));

            // Ôn tập / Thi thử
            document.querySelectorAll('input[name="quizMode"]').forEach(r => r.addEventListener('change', updateModeCards));
            $('startQuizBtn')?.addEventListener('click', () => startQuiz());
            $('exitQuizBtn')?.addEventListener('click', exitQuiz);
            $('prevQuestionBtn')?.addEventListener('click', () => { if (quizState.currentIndex > 0) { quizState.currentIndex--; renderCurrentQuizQuestion(); } });
            $('nextQuestionBtn')?.addEventListener('click', () => { if (quizState.currentIndex < quizState.questions.length - 1) { quizState.currentIndex++; renderCurrentQuizQuestion(); } else finishQuiz(); });
            $('quizViewImageBtn')?.addEventListener('click', () => {
                const q = quizState.questions[quizState.currentIndex];
                if (q && q.imageId) openImageLightbox(q.imageId);
            });
            $('restartQuizBtn')?.addEventListener('click', () => startQuiz());
            $('backToSetupBtn')?.addEventListener('click', exitQuiz);
            $('retryWrongBtn')?.addEventListener('click', () => {
                const wrong = quizState.questions.filter((q, idx) => quizState.userAnswers[idx] !== q.correctIndex).map(q => q.originalRef);
                if (wrong.length) startQuiz(wrong);
            });
            $('filterAllBtn')?.addEventListener('click', () => renderReviewList('all'));
            $('filterCorrectBtn')?.addEventListener('click', () => renderReviewList('correct'));
            $('filterWrongBtn')?.addEventListener('click', () => renderReviewList('wrong'));
            $('quizOptionsContainer')?.addEventListener('click', (e) => {
                const btn = e.target.closest('[data-quiz-opt]');
                if (btn && !btn.disabled) selectQuizOption(parseInt(btn.getAttribute('data-quiz-opt'), 10));
            });

            // Phím tắt
            document.addEventListener('keydown', (e) => {
                if (!quizState.active || quizState.finished) return;
                if (['INPUT', 'TEXTAREA'].includes(document.activeElement?.tagName)) return;
                const k = e.key.toLowerCase();
                if (k === '1' || k === 'a') selectQuizOption(0);
                else if (k === '2' || k === 'b') selectQuizOption(1);
                else if (k === '3' || k === 'c') selectQuizOption(2);
                else if (k === '4' || k === 'd') selectQuizOption(3);
                else if (k === 'enter' || k === ' ' || k === 'arrowright') { e.preventDefault(); $('nextQuestionBtn').click(); }
                else if (k === 'arrowleft') { e.preventDefault(); $('prevQuestionBtn').click(); }
            });

            // INPUT FILE CỐ ĐỊNH (luôn reset value = '')
            $('singleImageInput')?.addEventListener('change', (e) => { const f = e.target.files?.[0]; e.target.value = ''; if (f) handleSingleImageUpload(f); });
            $('attachImageInput')?.addEventListener('change', (e) => {
                const f = e.target.files?.[0]; e.target.value = '';
                if (f && f.type.startsWith('image/')) {
                    formPendingBlob = { name: f.name, mimeType: f.type, size: f.size, blob: f, isExisting: false };
                    updateFormAttachedUI();
                    showToast('Đã đính kèm ảnh gốc (bấm Lưu câu hỏi để ghi vào IndexedDB).');
                }
            });
            $('multiImageInput')?.addEventListener('change', (e) => { const fs = Array.from(e.target.files || []); e.target.value = ''; if (fs.length) addImagesToAiQueue(fs); });
            $('libraryUploadInput')?.addEventListener('change', async (e) => {
                const fs = Array.from(e.target.files || []).filter(f => f.type.startsWith('image/')); e.target.value = '';
                if (!fs.length) return;
                try {
                    const now = new Date().toISOString();
                    for (const f of fs) {
                        await idbPut('images', {
                            id: 'img_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
                            deckId: currentDeckId || '', questionId: '',
                            name: f.name, mimeType: f.type, size: f.size, blob: f, createdAt: now
                        });
                    }
                    await refreshImagesMeta();
                    await markSaved();
                    renderLibraryGrid();
                    showToast(`Đã tải ${fs.length} ảnh gốc vào IndexedDB!`);
                } catch (err) { handleStorageError(err); }
            });
            $('deckJsonFileInput')?.addEventListener('change', (e) => {
                const f = e.target.files?.[0]; e.target.value = '';
                if (f) { const r = new FileReader(); r.onload = () => importDeckJsonString(String(r.result)); r.readAsText(f); }
            });
            $('backupFileInput')?.addEventListener('change', (e) => {
                const f = e.target.files?.[0]; e.target.value = '';
                if (f) handleBackupFileSelected(f);
            });

            // Kéo thả & dán Ctrl+V vào modal AI
            const dz = $('aiDropZone');
            if (dz) {
                ['dragenter', 'dragover'].forEach(ev => dz.addEventListener(ev, (e) => { e.preventDefault(); dz.classList.add('border-indigo-500'); }));
                ['dragleave', 'drop'].forEach(ev => dz.addEventListener(ev, (e) => { e.preventDefault(); dz.classList.remove('border-indigo-500'); }));
                dz.addEventListener('drop', (e) => { if (!isAiScanning) addImagesToAiQueue(e.dataTransfer?.files || []); });
            }
            document.addEventListener('paste', (e) => {
                const m = $('aiImageModal');
                if (!m || m.classList.contains('hidden') || isAiScanning) return;
                const pasted = [];
                for (const it of (e.clipboardData?.items || [])) {
                    if (it.type?.startsWith('image/')) { const f = it.getAsFile(); if (f) pasted.push(f); }
                }
                if (pasted.length) { e.preventDefault(); addImagesToAiQueue(pasted); }
            });

            // Điều khiển AI
            $('closeAiModalBtn')?.addEventListener('click', () => { if (isAiScanning) stopAiScanRequested = true; closeModal('aiImageModal'); });
            $('aiFooterCloseBtn')?.addEventListener('click', () => { if (isAiScanning) stopAiScanRequested = true; closeModal('aiImageModal'); });
            $('aiClearAllBtn')?.addEventListener('click', resetAiModal);
            $('aiStartScanBtn')?.addEventListener('click', startBatchAiScan);
            $('aiStopScanBtn')?.addEventListener('click', () => { stopAiScanRequested = true; });
            $('aiImportBtn')?.addEventListener('click', importSelectedAiQuestions);
            $('aiSelectAllCheckbox')?.addEventListener('change', (e) => { aiExtractedQuestions.forEach(q => { q.selected = e.target.checked; }); renderAiResults(); });
            $('aiQueueGrid')?.addEventListener('click', async (e) => {
                const rem = e.target.closest('[data-remove-img]');
                if (rem && !isAiScanning) {
                    const id = rem.getAttribute('data-remove-img');
                    aiImageQueue = aiImageQueue.filter(i => i.id !== id);
                    aiExtractedQuestions = aiExtractedQuestions.filter(q => q.sourceImageId !== id);
                    renderAiQueueUI(); renderAiResults(); return;
                }
                const ret = e.target.closest('[data-retry-img]');
                if (ret && !isAiScanning) {
                    const idx = aiImageQueue.findIndex(i => i.id === ret.getAttribute('data-retry-img'));
                    if (idx !== -1) { isAiScanning = true; renderAiQueueUI(); await scanOneQueueImage(aiImageQueue[idx], idx + 1); isAiScanning = false; renderAiQueueUI(); renderAiResults(); }
                }
            });
            $('aiResultsList')?.addEventListener('change', (e) => {
                const t = e.target.closest('[data-ai-toggle]');
                if (t) { aiExtractedQuestions[parseInt(t.getAttribute('data-ai-toggle'), 10)].selected = t.checked; renderAiResults(); return; }
                const r = e.target.closest('[data-ai-correct]');
                if (r) { aiExtractedQuestions[parseInt(r.getAttribute('data-ai-correct'), 10)].correctIndex = parseInt(r.getAttribute('data-opt-idx'), 10); renderAiResults(); }
            });
            $('aiResultsList')?.addEventListener('input', (e) => {
                const f = e.target.closest('[data-ai-field]');
                if (f) { aiExtractedQuestions[parseInt(f.getAttribute('data-ai-idx'), 10)][f.getAttribute('data-ai-field')] = f.value; return; }
                const o = e.target.closest('[data-ai-opt]');
                if (o) { aiExtractedQuestions[parseInt(o.getAttribute('data-ai-opt'), 10)].options[parseInt(o.getAttribute('data-opt-idx'), 10)] = o.value; }
            });
            $('aiResultsList')?.addEventListener('click', (e) => {
                const btn = e.target.closest('[data-ai-to-form]');
                if (!btn) return;
                const q = aiExtractedQuestions[parseInt(btn.getAttribute('data-ai-to-form'), 10)];
                if (!q) return;
                closeModal('aiImageModal');
                $('qText').value = q.question;
                q.options.forEach((opt, i) => { $(`opt${i}`).value = opt; });
                const r = document.querySelector(`input[name="correctOption"][value="${q.correctIndex}"]`);
                if (r) r.checked = true;
                $('qExplanation').value = q.explanation || '';
                const srcImg = aiImageQueue.find(i => i.id === q.sourceImageId);
                if (srcImg?.originalBlob && $('aiSaveOriginalToggle').checked) {
                    formPendingBlob = { name: srcImg.name, mimeType: srcImg.mimeType, size: srcImg.size, blob: srcImg.originalBlob, isExisting: false };
                    updateFormAttachedUI();
                }
                showToast('Đã đưa câu hỏi vào form để chỉnh sửa!');
            });
        }

        // --- 16. KHỞI CHẠY ---
        async function initApp() {
            try {
                db = await openDatabase();
                await migrateFromLocalStorageIfNeeded();
                await loadAllFromIndexedDB();
                bindEvents();
                refreshAllViews();
                switchMainTab('manage');
                await updateStorageMetricsUI();
                setStorageIndicator(lastSavedAt ? `IndexedDB · Đã lưu ${formatTimeHHMM(lastSavedAt)}` : 'IndexedDB · Sẵn sàng', 'ok');
                initFirebaseIfConfigured();
            } catch (err) {
                handleStorageError(err);
                bindEvents();
                refreshAllViews();
            }
        }

        if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', initApp);
        else initApp();
    </script>
</body>
</html>
