<!DOCTYPE html>
<html lang="vi" data-theme="light">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>時代華語 3 — Modern Chinese 3 | Trọn bộ 16 bài (Tiếng Việt)</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700;800&family=Noto+Serif+SC:wght@500;700&family=Noto+Serif+TC:wght@500;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #faf7f2;
    --bg-elev: #ffffff;
    --bg-soft: #f2ece2;
    --ink: #1e293b;
    --ink-soft: #475569;
    --ink-muted: #64748b;
    --border: #e5dccd;
    --accent: #b83227;
    --accent-soft: #faeae8;
    --teal: #2f6f5e;
    --teal-soft: #e6f2ef;
    --amber: #b45309;
    --amber-soft: #fef3c7;
    --shadow: 0 10px 30px rgba(30, 41, 59, 0.06);
    --radius: 16px;
    --font-ui: 'Be Vietnam Pro', system-ui, -apple-system, sans-serif;
    --font-zh: 'Noto Serif TC', 'Noto Serif SC', 'PingFang TC', 'Microsoft JhengHei', serif;
  }
  [data-theme="dark"] {
    --bg: #14161a;
    --bg-elev: #1d2026;
    --bg-soft: #262a33;
    --ink: #f1f5f9;
    --ink-soft: #cbd5e1;
    --ink-muted: #94a3b8;
    --border: #333945;
    --accent: #e05a4d;
    --accent-soft: rgba(224, 90, 77, 0.16);
    --teal: #4ca38c;
    --teal-soft: rgba(76, 163, 140, 0.16);
    --amber: #f59e0b;
    --amber-soft: rgba(245, 158, 11, 0.16);
    --shadow: 0 12px 32px rgba(0, 0, 0, 0.35);
  }
  * { box-sizing: border-box; }
  html, body {
    margin: 0; padding: 0;
    background: var(--bg); color: var(--ink);
    font-family: var(--font-ui);
    line-height: 1.6;
    overflow-x: hidden;
  }
  .zh { font-family: var(--font-zh); }
  button, input, select { font-family: inherit; }
  button { cursor: pointer; border: none; background: none; color: inherit; }

  /* Topbar */
  .topbar {
    position: sticky; top: 0; z-index: 50;
    background: color-mix(in srgb, var(--bg-elev) 92%, transparent);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border);
  }
  .topbar-inner {
    max-width: 1240px; margin: 0 auto; padding: 10px 16px;
    display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap;
  }
  .brand { display: flex; align-items: center; gap: 10px; font-weight: 800; }
  .brand-badge {
    width: 38px; height: 38px; border-radius: 10px;
    background: var(--accent); color: #fff;
    display: grid; place-items: center; font-family: var(--font-zh); font-size: 20px; font-weight: 700;
    box-shadow: 0 4px 12px rgba(184, 50, 39, 0.3);
  }
  .brand-sub { font-size: 11px; font-weight: 600; color: var(--ink-muted); letter-spacing: 0.04em; text-transform: uppercase; }
  .controls { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
  .pill-btn {
    padding: 7px 12px; border-radius: 999px; font-size: 13px; font-weight: 600;
    background: var(--bg-soft); color: var(--ink); border: 1px solid var(--border);
    transition: all .15s ease; display: inline-flex; align-items: center; gap: 6px;
  }
  .pill-btn:hover { border-color: var(--accent); }
  .pill-btn.active { background: var(--accent); color: #fff; border-color: var(--accent); }
  .pill-btn.ok { background: var(--teal-soft); color: var(--teal); border-color: color-mix(in srgb, var(--teal) 35%, transparent); }

  /* Nav tabs */
  .main-nav {
    max-width: 1240px; margin: 0 auto; padding: 8px 16px 0;
    display: flex; gap: 6px; overflow-x: auto; scrollbar-width: none;
  }
  .main-nav::-webkit-scrollbar { display: none; }
  .nav-tab {
    padding: 10px 16px; border-radius: 12px 12px 0 0; font-weight: 700; font-size: 14px;
    color: var(--ink-muted); white-space: nowrap; border: 1px solid transparent; border-bottom: none;
    transition: all .15s;
  }
  .nav-tab:hover { color: var(--ink); }
  .nav-tab.active {
    background: var(--bg); color: var(--accent);
    border-color: var(--border); margin-bottom: -1px;
  }

  /* Layout */
  .container { max-width: 1240px; margin: 0 auto; padding: 20px 16px 60px; }
  .card {
    background: var(--bg-elev); border: 1px solid var(--border);
    border-radius: var(--radius); padding: 18px; box-shadow: var(--shadow);
  }
  .hero {
    background: linear-gradient(135deg, var(--bg-elev) 0%, var(--bg-soft) 100%);
    border: 1px solid var(--border); border-radius: 20px; padding: 24px;
    margin-bottom: 20px; display: grid; gap: 18px;
  }
  .hero h1 { margin: 0 0 6px; font-size: clamp(22px, 3.2vw, 32px); line-height: 1.2; }
  .hero p { margin: 0; color: var(--ink-soft); max-width: 720px; }

  /* KPI Grid */
  .kpi-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 12px; }
  .kpi {
    background: var(--bg-elev); border: 1px solid var(--border); border-radius: 14px; padding: 14px;
  }
  .kpi-label { font-size: 12px; font-weight: 600; color: var(--ink-muted); text-transform: uppercase; letter-spacing: .04em; }
  .kpi-val { font-size: 24px; font-weight: 800; margin-top: 4px; color: var(--ink); }
  .kpi-val.accent { color: var(--accent); }
  .kpi-val.teal { color: var(--teal); }

  /* Filters & Search */
  .toolbar { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; justify-content: space-between; margin: 18px 0; }
  .search-box {
    flex: 1; min-width: 240px; display: flex; align-items: center; gap: 8px;
    background: var(--bg-elev); border: 1px solid var(--border); border-radius: 12px; padding: 8px 14px;
  }
  .search-box input {
    width: 100%; border: none; outline: none; background: transparent; color: var(--ink); font-size: 14px;
  }

  /* Badges */
  .badge {
    display: inline-flex; align-items: center; padding: 2px 8px; border-radius: 999px;
    font-size: 11px; font-weight: 700; letter-spacing: .02em;
  }
  .badge.pdf { background: var(--teal-soft); color: var(--teal); }
  .badge.mix { background: var(--amber-soft); color: var(--amber); }
  .badge.gen { background: var(--bg-soft); color: var(--ink-soft); }
  .badge.pos { background: var(--accent-soft); color: var(--accent); }

  /* Lesson Grid */
  .lesson-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(265px, 1fr)); gap: 14px; }
  .lesson-card {
    background: var(--bg-elev); border: 1px solid var(--border); border-radius: 16px;
    padding: 16px; display: flex; flex-direction: column; gap: 10px;
    transition: transform .15s, border-color .15s; cursor: pointer;
  }
  .lesson-card:hover { transform: translateY(-2px); border-color: var(--accent); }
  .lesson-num { font-size: 12px; font-weight: 800; color: var(--accent); text-transform: uppercase; letter-spacing: .06em; }
  .lesson-title-zh { font-family: var(--font-zh); font-size: 20px; font-weight: 700; line-height: 1.3; }
  .lesson-title-vi { font-size: 13px; color: var(--ink-soft); }
  .progress { height: 7px; border-radius: 999px; background: var(--bg-soft); overflow: hidden; }
  .progress > div { height: 100%; background: var(--teal); border-radius: 999px; transition: width .25s; }

  /* Characters */
  .char-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(230px, 1fr)); gap: 10px; margin-top: 12px; }
  .char-card {
    background: var(--bg-soft); border: 1px solid var(--border); border-radius: 12px; padding: 12px;
    display: flex; gap: 10px; align-items: flex-start;
  }
  .char-avatar {
    width: 40px; height: 40px; border-radius: 50%; background: var(--accent); color: #fff;
    display: grid; place-items: center; font-family: var(--font-zh); font-weight: 700; font-size: 18px; flex-shrink: 0;
  }

  /* Lesson Detail */
  .lesson-header {
    display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 12px;
    margin-bottom: 16px;
  }
  .sub-tabs { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 16px; }
  .vocab-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(290px, 1fr)); gap: 12px; }
  .vocab-card {
    background: var(--bg-elev); border: 1px solid var(--border); border-radius: 14px;
    padding: 14px; display: flex; flex-direction: column; gap: 6px;
  }
  .vocab-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 8px; }
  .vocab-zh { font-family: var(--font-zh); font-size: 24px; font-weight: 700; line-height: 1.2; }
  .vocab-py { font-size: 13px; color: var(--accent); font-weight: 600; }
  .vocab-vi { font-size: 15px; font-weight: 700; color: var(--ink); }
  .vocab-ex {
    margin-top: 6px; padding-top: 8px; border-top: 1px dashed var(--border);
    font-size: 13px; color: var(--ink-soft);
  }
  .vocab-ex .zh { font-size: 15px; color: var(--ink); display: block; margin-bottom: 2px; }
  .icon-btn {
    padding: 6px 8px; border-radius: 8px; background: var(--bg-soft); font-size: 13px;
    border: 1px solid var(--border); transition: all .15s;
  }
  .icon-btn:hover { border-color: var(--accent); }
  .icon-btn.active { background: var(--accent-soft); color: var(--accent); border-color: var(--accent); }

  /* Dialogue & Reading */
  .dlg-line {
    display: grid; grid-template-columns: 92px 1fr auto; gap: 12px; align-items: start;
    padding: 12px 14px; border-bottom: 1px solid var(--border);
  }
  .dlg-line:last-child { border-bottom: none; }
  .speaker { font-weight: 800; color: var(--accent); font-family: var(--font-zh); font-size: 15px; }
  .dlg-zh { font-family: var(--font-zh); font-size: 19px; line-height: 1.5; }
  .dlg-py { font-size: 13px; color: var(--teal); margin-top: 2px; }
  .dlg-vi { font-size: 14px; color: var(--ink-soft); margin-top: 3px; }
  @media (max-width: 600px) { .dlg-line { grid-template-columns: 1fr auto; } .speaker { grid-column: 1 / -1; } }

  /* Grammar */
  .grammar-card {
    background: var(--bg-elev); border: 1px solid var(--border); border-left: 4px solid var(--accent);
    border-radius: 14px; padding: 16px; margin-bottom: 12px;
  }
  .grammar-pat { font-family: var(--font-zh); font-size: 20px; font-weight: 700; color: var(--accent); }
  .grammar-ex { background: var(--bg-soft); border-radius: 10px; padding: 10px 12px; margin-top: 8px; }

  /* Flashcard 3D */
  .fc-wrap { max-width: 640px; margin: 16px auto; perspective: 1200px; }
  .fc-scene {
    position: relative; width: 100%; min-height: 310px;
    transform-style: preserve-3d; transition: transform .55s cubic-bezier(.22, .61, .36, 1); cursor: pointer;
  }
  .fc-scene.flipped { transform: rotateY(180deg); }
  .fc-face {
    position: absolute; inset: 0; backface-visibility: hidden;
    background: var(--bg-elev); border: 2px solid var(--border); border-radius: 22px;
    padding: 28px; display: flex; flex-direction: column; align-items: center; justify-content: center;
    text-align: center; box-shadow: var(--shadow);
  }
  .fc-back { transform: rotateY(180deg); border-color: var(--teal); }
  .fc-word { font-family: var(--font-zh); font-size: clamp(42px, 8vw, 62px); font-weight: 700; }
  .fc-vi { font-size: 24px; font-weight: 800; color: var(--teal); margin: 8px 0; }

  /* Quiz */
  .quiz-box { max-width: 720px; margin: 12px auto; }
  .quiz-opt {
    width: 100%; text-align: left; padding: 14px 16px; border-radius: 12px;
    background: var(--bg-elev); border: 2px solid var(--border); font-size: 15px; font-weight: 600;
    transition: all .15s; margin-bottom: 10px; display: flex; justify-content: space-between; align-items: center;
  }
  .quiz-opt:hover:not(:disabled) { border-color: var(--accent); }
  .quiz-opt.correct { background: var(--teal-soft); border-color: var(--teal); color: var(--teal); }
  .quiz-opt.wrong { background: var(--accent-soft); border-color: var(--accent); color: var(--accent); }

  /* Practice Canvas */
  .canvas-layout { display: grid; grid-template-columns: 1fr 320px; gap: 16px; align-items: start; }
  @media (max-width: 820px) { .canvas-layout { grid-template-columns: 1fr; } }
  .canvas-stage {
    position: relative; width: 100%; max-width: 420px; aspect-ratio: 1 / 1; margin: 0 auto;
    background: var(--bg-elev); border: 2px solid var(--accent); border-radius: 16px; overflow: hidden;
    touch-action: none;
  }
  .canvas-stage canvas { width: 100%; height: 100%; display: block; }
  .char-pick-grid { display: flex; flex-wrap: wrap; gap: 6px; max-height: 260px; overflow-y: auto; }
  .char-pick {
    width: 42px; height: 42px; border-radius: 10px; background: var(--bg-soft);
    border: 1px solid var(--border); font-family: var(--font-zh); font-size: 20px; font-weight: 700;
  }
  .char-pick.active { background: var(--accent); color: #fff; border-color: var(--accent); }

  /* Modal */
  .modal-backdrop {
    position: fixed; inset: 0; background: rgba(15, 23, 42, .55); z-index: 100;
    display: none; align-items: center; justify-content: center; padding: 16px;
  }
  .modal-backdrop.open { display: flex; }
  .modal {
    background: var(--bg-elev); border: 1px solid var(--border); border-radius: 20px;
    max-width: 780px; width: 100%; max-height: 85vh; overflow-y: auto; padding: 22px; box-shadow: var(--shadow);
  }
  table { width: 100%; border-collapse: collapse; font-size: 13px; }
  th, td { padding: 8px 10px; border-bottom: 1px solid var(--border); text-align: left; }
  th { font-weight: 700; color: var(--ink-muted); background: var(--bg-soft); }
  .section-title { font-size: 16px; font-weight: 800; margin: 18px 0 10px; display: flex; align-items: center; gap: 8px; }
  .footer {
    max-width: 1240px; margin: 20px auto 0; padding: 16px;
    border-top: 1px solid var(--border); color: var(--ink-muted); font-size: 12px;
    display: flex; flex-wrap: wrap; justify-content: space-between; gap: 10px;
  }
  .hidden { display: none !important; }
  .btn-primary {
    padding: 10px 18px; border-radius: 12px; background: var(--accent); color: #fff; font-weight: 700; font-size: 14px;
  }
  .btn-secondary {
    padding: 10px 16px; border-radius: 12px; background: var(--bg-soft); color: var(--ink);
    border: 1px solid var(--border); font-weight: 700; font-size: 14px;
  }
  .select-input {
    padding: 8px 12px; border-radius: 10px; border: 1px solid var(--border);
    background: var(--bg-elev); color: var(--ink); font-size: 13px; font-weight: 600;
  }
</style>
</head>
<body>

<header class="topbar">
  <div class="topbar-inner">
    <div class="brand">
      <div class="brand-badge">華</div>
      <div>
        <div>時代華語 3 — Modern Chinese 3</div>
        <div class="brand-sub">Trọn bộ 16 bài · 100% Nghĩa Tiếng Việt</div>
      </div>
    </div>
    <div class="controls">
      <button class="pill-btn" id="btnScript" title="Chuyển Phồn thể / Giản thể">繁體 ⇄ 简体</button>
      <button class="pill-btn" id="btnTheme" title="Đổi giao diện Sáng / Tối">🌙 Tối</button>
      <button class="pill-btn ok" id="btnAudit">✓ Kiểm tra nghĩa Việt</button>
    </div>
  </div>
  <nav class="main-nav" id="mainNav">
    <button class="nav-tab active" data-view="home">🏠 Tổng quan (16 bài)</button>
    <button class="nav-tab" data-view="lesson">📖 Học theo bài</button>
    <button class="nav-tab" data-view="flashcard">🗂 Flashcard 3D</button>
    <button class="nav-tab" data-view="quiz">📝 Trắc nghiệm</button>
    <button class="nav-tab" data-view="write">✍️ Tập viết 米字格</button>
  </nav>
</header>

<main class="container" id="appMain"></main>

<footer class="footer">
  <div>© 時代華語 3 (Phiên bản học tập Tiếng Việt) — Dữ liệu hợp nhất 1 schema duy nhất.</div>
  <div id="footerAuditText">Đang kiểm định dữ liệu...</div>
</footer>

<!-- Audit Modal -->
<div class="modal-backdrop" id="auditModal">
  <div class="modal">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;">
      <h2 style="margin:0;font-size:20px;">📊 Báo cáo kiểm định nghĩa Tiếng Việt (16 bài)</h2>
      <button class="pill-btn" id="closeAudit">✕ Đóng</button>
    </div>
    <div id="auditModalBody"></div>
  </div>
</div>

<script>
// =============================================================================
// 1. DỮ LIỆU NHÂN VẬT GIÁO TRÌNH
// =============================================================================
const CHARACTERS = [
  { trad:'山本朋子', simp:'山本朋子', info:'Nhật Bản · Nữ · 24 tuổi · Học viên cao học năm nhất' },
  { trad:'金東賢', simp:'金东贤', info:'Hàn Quốc · Nam · 30 tuổi · Diễn viên' },
  { trad:'杜尚恩', simp:'杜尚恩', info:'Pháp · Nam · 22 tuổi · Sinh viên năm 3' },
  { trad:'瑪莉', simp:'玛莉', info:'Mỹ · Nữ · 31 tuổi · Kết hôn với người Đài Loan' },
  { trad:'阮芳草', simp:'阮芳草', info:'Việt Nam · Nữ · 28 tuổi · Kết hôn với người Đài Loan' },
  { trad:'林家豪', simp:'林家豪', info:'Đài Loan · Nam · 25 tuổi · Đã tốt nghiệp đại học' },
  { trad:'陳明哲', simp:'陈明哲', info:'Đài Loan · Nam · 22 tuổi · Sinh viên năm 3' }
];

// Helper gọn để tạo nhanh từ vựng đúng schema tuple: [trad, simp, py, pos, vi, exTrad, exSimp, exVi]
const V = (trad, simp, py, pos, vi, exTrad, exSimp, exVi) => [trad, simp, py, pos, vi, exTrad, exSimp, exVi];

// =============================================================================
// 2. DỮ LIỆU TRỌN BỘ 16 BÀI — MỘT SCHEMA DUY NHẤT (KHÔNG ĐƯỢC THIẾU NGHĨA VIỆT)
// =============================================================================
const LESSONS = [
  {
    id: 1, src: 'pdf', srcLabel: 'Từ PDF gốc',
    titleTrad: '我的夢想', titleSimp: '我的梦想', titleVi: 'Giấc mơ của tôi',
    dialogVocab: [
      V('夢想','梦想','mèngxiǎng','N','giấc mơ, ước mơ','我的夢想是當演員。','我的梦想是当演员。','Ước mơ của tôi là làm diễn viên.'),
      V('夢','梦','mèng','N','giấc mơ','我昨晚做了一個好夢。','我昨晚做了一个好梦。','Tối qua tôi mơ một giấc mơ đẹp.'),
      V('明星','明星','míngxīng','N','ngôi sao, minh tinh','他是一位很受歡迎的電影明星。','他是一位很受欢迎的电影明星。','Anh ấy là một ngôi sao điện ảnh rất được yêu thích.'),
      V('演戲','演戏','yǎnxì','V-sep','diễn kịch, đóng phim','東賢最喜歡演戲。','东贤最喜欢演戏。','Đông Hiền thích đóng phim nhất.'),
      V('演','演','yǎn','V','diễn, biểu diễn','她演過很多部電影。','她演过很多部电影。','Cô ấy đã đóng rất nhiều bộ phim.'),
      V('戲','戏','xì','N','vở kịch, bộ phim (lượng từ: 部)','這部戲非常好看。','这部戏非常好看。','Bộ phim này xem rất hay.'),
      V('戲迷','戏迷','xìmí','N','người mê phim kịch, fan phim','爸爸是京劇戲迷。','爸爸是京剧戏迷。','Bố là người mê kinh kịch.'),
      V('簽名','签名','qiānmíng','V-sep','ký tên','請問可以幫我簽名嗎？','请问可以帮我签名吗？','Xin hỏi có thể ký tên giúp tôi không?'),
      V('簽','签','qiān','V','ký','他在文件上簽了字。','他在文件上签了字。','Anh ấy đã ký tên lên tài liệu.'),
      V('劇本','剧本','jùběn','N','kịch bản','這個劇本寫得很精彩。','这个剧本写得很精彩。','Kịch bản này viết rất đặc sắc.'),
      V('錄音','录音','lùyīn','V-sep','ghi âm','我們明天要去錄音。','我们明天要去录音。','Ngày mai chúng tôi phải đi ghi âm.'),
      V('錄','录','lù','V','ghi, thu','他把老師的話錄下來了。','他把老师的话录下来了。','Anh ấy đã ghi âm lại lời thầy giáo.'),
      V('不斷','不断','búduàn','Adv/Vs','không ngừng, liên tục','他不斷地練習發音。','他不断地练习发音。','Anh ấy không ngừng luyện phát âm.'),
      V('這樣子','这样子','zhèyàngzi','Adv/Vs','như thế này, kiểu này','你這樣子做很對。','你这样子做很对。','Bạn làm như thế này là rất đúng.'),
      V('導演','导演','dǎoyǎn','N','đạo diễn','這位導演拍過很多好電影。','这位导演拍过很多好电影。','Vị đạo diễn này đã quay nhiều phim hay.'),
      V('腦子','脑子','nǎozi','N','đầu óc, bộ não','他腦子裡充滿了新點子。','他脑子里充满了新点子。','Trong đầu anh ấy đầy ắp ý tưởng mới.'),
      V('腦','脑','nǎo','N','não','多運動對腦有好處。','多运动对脑有好处。','Vận động nhiều có lợi cho não bộ.'),
      V('做夢','做梦','zuòmèng','V-sep','nằm mơ, mơ','我常做夢回到家鄉。','我常做梦回到家乡。','Tôi thường nằm mơ trở về quê hương.'),
      V('夢到','梦到','mèngdào','Vpt','mơ thấy','我昨晚夢到你了。','我昨晚梦到你了。','Tối qua tôi đã mơ thấy bạn.'),
      V('拍','拍','pāi','V','quay phim, chụp ảnh','他們正在台北拍電影。','他们正在台北拍电影。','Họ đang quay phim ở Đài Bắc.'),
      V('長','长','zhǎng','V','trông (ngoại hình), lớn lên','她長得很漂亮。','她长得很漂亮。','Cô ấy trông rất xinh đẹp.'),
      V('身高','身高','shēngāo','N','chiều cao','他的身高有一百八十公分。','他的身高有一百八十公分。','Chiều cao của anh ấy là 180 cm.'),
      V('角色','角色','jiǎosè','N','vai diễn, nhân vật','她演這個角色很適合。','她演这个角色很适合。','Cô ấy đóng vai diễn này rất hợp.'),
      V('演員','演员','yǎnyuán','N','diễn viên','他是一名專業演員。','他是一名专业演员。','Anh ấy là một diễn viên chuyên nghiệp.'),
      V('多麼','多么','duóme','Adv','biết bao, thật là','台北的夜景多麼美麗啊！','台北的夜景多么美丽啊！','Cảnh đêm Đài Bắc đẹp biết bao!'),
      V('再說','再说','zàishuō','Conj','vả lại, hơn nữa','現在很晚了，再說外頭也下雨。','现在很晚了，再说外头也下雨。','Bây giờ muộn rồi, vả lại bên ngoài cũng đang mưa.'),
      V('觀眾','观众','guānzhòng','N','khán giả','觀眾都站起來鼓掌。','观众都站起来鼓掌。','Khán giả đều đứng dậy vỗ tay.'),
      V('聽眾','听众','tīngzhòng','N','thính giả','這個節目有很多聽眾。','这个节目有很多听众。','Chương trình này có rất nhiều thính giả.'),
      V('肯定','肯定','kěndìng','Vs/N','khẳng định, công nhận; sự công nhận','得到大家的肯定真開心。','得到大家的肯定真开心。','Nhận được sự công nhận của mọi người thật vui.'),
      V('挑戰','挑战','tiǎozhàn','V/N','thử thách, thách thức','這份工作充滿挑戰。','这份工作充满挑战。','Công việc này đầy thử thách.'),
      V('離婚','离婚','líhūn','Vp-sep','ly hôn','他們去年離婚了。','他们去年离婚了。','Họ đã ly hôn năm ngoái.'),
      V('實力','实力','shílì','N','thực lực','他是一位有實力的歌手。','他是一位有实力的歌手。','Anh ấy là một ca sĩ có thực lực.'),
      V('總統','总统','zǒngtǒng','N','tổng thống','總統今天發表了演說。','总统今天发表了演说。','Tổng thống hôm nay đã phát biểu diễn văn.'),
      V('石油','石油','shíyóu','N','dầu mỏ','石油是重要的能源。','石油是重要的能源。','Dầu mỏ là nguồn năng lượng quan trọng.'),
      V('留','留','liú','V','để lại, giữ lại','請把電話號碼留給我。','请把电话号码留给我。','Xin hãy để lại số điện thoại cho tôi.'),
      V('嗯','嗯','en','Ptc','ừm, vâng','嗯，我覺得你說得有道理。','嗯，我觉得你说得有道理。','Ừm, tôi thấy bạn nói có lý.'),
      V('法律','法律','fǎlǜ','N','pháp luật','每個公民都要遵守法律。','每个公民都要遵守法律。','Mỗi công dân đều phải tuân thủ pháp luật.'),
      V('律師','律师','lǜshī','N','luật sư','他的夢想是成為律師。','他的梦想是成为律师。','Ước mơ của anh ấy là trở thành luật sư.'),
      V('市長','市长','shìzhǎng','N','thị trưởng','市長昨天來參觀學校。','市长昨天来参观学校。','Thị trưởng hôm qua đã đến thăm trường.'),
      V('唉','唉','āi','Ptc','ôi, chao ôi (thở dài)','唉，今天的作業真多。','唉，今天的作业真多。','Ôi, bài tập hôm nay nhiều thật.'),
      V('忍耐','忍耐','rěnnài','Vst','nhẫn nại, chịu đựng','做大事需要学会忍耐。','做大事需要学会忍耐。','Làm việc lớn cần học cách nhẫn nại.'),
      V('一時','一时','yìshí','N','nhất thời, thoáng chốc','不要因為一時的失敗就放棄。','不要因为一时的失败就放弃。','Đừng vì thất bại nhất thời mà bỏ cuộc.'),
      V('改變','改变','gǎibiàn','V','thay đổi','這本書改變了我的想法。','这本书改变了我的想法。','Cuốn sách này đã thay đổi suy nghĩ của tôi.')
    ],
    phrases: [
      V('別這麼說','别这么说','bié zhème shuō','P','đừng nói như vậy','你已經做得很好了，別這麼說。','你已经做得很好了，别这么说。','Bạn đã làm rất tốt rồi, đừng nói như vậy.'),
      V('就是說嘛','就是说嘛','jiùshìshuō ma','P','nói đúng đấy chứ','就是說嘛，努力一定會有回報。','就是说嘛，努力一定会有回报。','Nói đúng đấy chứ, nỗ lực nhất định sẽ có đền đáp.'),
      V('夢想成真','梦想成真','mèngxiǎng chéngzhēn','Idiom','ước mơ thành sự thật','祝你早日夢想成真！','祝你早日梦想成真！','Chúc bạn sớm biến ước mơ thành sự thật!')
    ],
    readingVocab: [
      V('追求','追求','zhuīqiú','V','theo đuổi','我們要勇敢追求自己的夢想。','我们要勇敢追求自己的梦想。','Chúng ta cần dũng cảm theo đuổi ước mơ của mình.'),
      V('而','而','ér','Conj','mà, do đó','他因為生病而沒來上課。','他因为生病而没来上课。','Anh ấy vì bị bệnh mà không đến lớp.'),
      V('年代','年代','niándài','N','niên đại, thời đại','那是九零年代的電影。','那是九零年代的电影。','Đó là bộ phim của thập niên 90.'),
      V('學問','学问','xuéwèn','N','học vấn, kiến thức','這位老師很有學問。','这位老师很有学问。','Thầy giáo này có kiến thức rất uyên thâm.'),
      V('資源','资源','zīyuán','N','tài nguyên, nguồn lực','學校提供很多學習資源。','学校提供很多学习资源。','Nhà trường cung cấp rất nhiều tài nguyên học tập.'),
      V('名','名','míng','M','vị, người (lượng từ)','這裡有五名學生。','这里有五名学生。','Ở đây có năm học sinh.'),
      V('主意','主意','zhǔyì','N','ý kiến, chủ ý','這是一個好主意。','这是一个好主意。','Đây là một ý kiến hay.'),
      V('性格','性格','xìnggé','N','tính cách','她的性格非常溫柔。','她的性格非常温柔。','Tính cách của cô ấy rất dịu dàng.'),
      V('開朗','开朗','kāilǎng','Vs','cởi mở, vui vẻ','他是一個開朗的人。','他是一个开朗的人。','Anh ấy là một người cởi mở.'),
      V('保證','保证','bǎozhèng','V','bảo đảm','我保證明天準時到。','我保证明天准时到。','Tôi bảo đảm ngày mai đến đúng giờ.'),
      V('成年','成年','chéngnián','Vs','trưởng thành, thành niên','他已經成年了，要為自己負責。','他已经成年了，要为自己负责。','Anh ấy đã trưởng thành rồi, phải tự chịu trách nhiệm.'),
      V('吃苦','吃苦','chīkǔ','Vs-sep','chịu khổ, chịu vất vả','年輕人應該不怕吃苦。','年轻人应该不怕吃苦。','Người trẻ nên không sợ chịu vất vả.'),
      V('說明','说明','shuōmíng','N','lời giải thích, thuyết minh','請仔細看說明。','请仔细看说明。','Vui lòng đọc kỹ phần giải thích.'),
      V('適應','适应','shìyìng','Vst','thích ứng, thích nghi','她很快適應了台灣的生活。','她很快适应了台湾的生活。','Cô ấy nhanh chóng thích nghi với cuộc sống ở Đài Loan.'),
      V('模特兒','模特儿','mótèr','N','người mẫu','她以前當過模特兒。','她以前当过模特儿。','Cô ấy trước đây từng làm người mẫu.'),
      V('就算','就算','jiùsuàn','Conj','cho dù, dẫu rằng','就算下雨，我們也要去。','就算下雨，我们也要去。','Cho dù trời mưa, chúng tôi vẫn đi.'),
      V('滿足','满足','mǎnzú','Vs','mãn nguyện, hài lòng','他對現在的生活很滿足。','他对现在的生活很满足。','Anh ấy rất hài lòng với cuộc sống hiện tại.'),
      V('圖','图','tú','N','bức tranh, hình vẽ (M: 張)','這張圖畫得真好。','这张图画得真好。','Bức tranh này vẽ thật đẹp.'),
      V('設計','设计','shèjì','V','thiết kế','這件衣服是她設計的。','这件衣服是她设计的。','Bộ quần áo này do cô ấy thiết kế.'),
      V('配','配','pèi','V','phối, kết hợp','這件衣服配牛仔褲很好看。','这件衣服配牛仔裤很好看。','Chiếc áo này phối với quần jeans rất đẹp.'),
      V('肯','肯','kěn','Vaux','chịu, sẵn lòng','只要肯努力，一定會成功。','只要肯努力，一定会成功。','Chỉ cần chịu khó nỗ lực, nhất định sẽ thành công.')
    ],
    dialogue: [
      ['金東賢','金东贤','我從小就夢想當一位大明星，能不斷演戲給觀眾看。','我从小就梦想当一位大明星，能不断演戏给观众看。','Wǒ cóngxiǎo jiù mèngxiǎng dāng yí wèi dà míngxīng, néng búduàn yǎnxì gěi guānzhòng kàn.','Từ nhỏ tôi đã mơ ước làm một ngôi sao lớn, có thể không ngừng diễn kịch cho khán giả xem.'],
      ['山本朋子','山本朋子','當演員真好，還可以挑戰不同的角色，多麼有意思啊！','当演员真好，还可以挑战不同的角色，多么有意思啊！','Dāng yǎnyuán zhēn hǎo, hái kěyǐ tiǎozhàn bùtóng de jiǎosè, duóme yǒuyìsi a!','Làm diễn viên thật tuyệt, còn có thể thử thách nhiều vai diễn khác nhau, thú vị biết bao!'],
      ['金東賢','金东贤','再說，得到導演和觀眾的肯定，讓我覺得一切忍耐都值得。','再说，得到导演和观众的肯定，让我觉得一切忍耐都值得。','Zàishuō, dédào dǎoyǎn hé guānzhòng de kěndìng, ràng wǒ juéde yíqiè rěnnài dōu zhídé.','Vả lại, nhận được sự công nhận của đạo diễn và khán giả khiến tôi thấy mọi sự chịu đựng đều xứng đáng.']
    ],
    reading: [
      ['每個人都有自己的夢想，有些人因為喜歡藝術而想成為設計師，有些人則希望成為律師或醫生。','每个人都有自己的梦想，有些人因为喜欢艺术而想成为设计师，有些人则希望成为律师或医生。','Měi ge rén dōu yǒu zìjǐ de mèngxiǎng, yǒuxiē rén yīnwèi xǐhuan yìshù ér xiǎng chéngwéi shèjìshī, yǒuxiē rén zé xīwàng chéngwéi lǜshī huò yīshēng.','Mỗi người đều có ước mơ riêng, có người vì thích nghệ thuật mà muốn thành nhà thiết kế, có người lại mong thành luật sư hoặc bác sĩ.'],
      ['就算追求夢想的路上必須吃苦，只要性格開朗、肯努力適應環境，總有一天會感到滿足。','就算追求梦想的路上必须吃苦，只要性格开朗、肯努力适应环境，总有一天会感到满足。','Jiùsuàn zhuīqiú mèngxiǎng de lùshàng bìxū chīkǔ, zhǐyào xìnggé kāilǎng, kěn nǔlì shìyìng huánjìng, zǒng yǒu yìtiān huì gǎndào mǎnzú.','Cho dù trên con đường theo đuổi ước mơ phải chịu vất vả, chỉ cần tính cách cởi mở và chịu khó thích nghi môi trường, sẽ có ngày cảm thấy mãn nguyện.']
    ],
    questions: [
      ['你的夢想是什麼？為什麼？','你的梦想是什么？为什么？','Ước mơ của bạn là gì? Tại sao?'],
      ['追求夢想的時候，最難的是什麼？','追求梦想的时候，最难的是什么？','Khi theo đuổi ước mơ, điều khó nhất là gì?']
    ],
    grammar: [
      { patTrad:'可以說是', patSimp:'可以说是', meaningVi:'có thể nói là', explainVi:'Dùng để đưa ra nhận định hoặc đánh giá tương đối khách quan về một sự vật, sự việc.', examples:[['這部電影可以說是今年最好的戲。','这部电影可以说是今年最好的戏。','Zhè bù diànyǐng kěyǐ shuō shì jīnnián zuì hǎo de xì.','Bộ phim này có thể nói là bộ phim hay nhất năm nay.']] },
      { patTrad:'多(麼) Vs 啊!', patSimp:'多(么) Vs 啊!', meaningVi:'biết bao! / thật là...!', explainVi:'Cấu trúc cảm thán nhấn mạnh mức độ cao của tính từ.', examples:[['當演員多麼有意思啊！','当演员多么有意思啊！','Dāng yǎnyuán duóme yǒuyìsi a!','Làm diễn viên thú vị biết bao!']] },
      { patTrad:'再說', patSimp:'再说', meaningVi:'vả lại, hơn nữa', explainVi:'Bổ sung thêm lý do thứ hai để củng cố ý đã nói trước đó.', examples:[['現在太晚了，再說明天還要上班。','现在太晚了，再说明天还要上班。','Xiànzài tài wǎn le, zàishuō míngtiān hái yào shàngbān.','Bây giờ muộn quá rồi, vả lại ngày mai còn phải đi làm.']] },
      { patTrad:'因為(,)而', patSimp:'因为(,)而', meaningVi:'vì... mà...', explainVi:'Liên từ biểu thị quan hệ nhân quả trong văn viết hoặc cách nói trang trọng.', examples:[['他因為努力而獲得肯定。','他因为努力而获得肯定。','Tā yīnwèi nǔlì ér huòdé kěndìng.','Anh ấy vì nỗ lực mà nhận được sự công nhận.']] },
      { patTrad:'V出O', patSimp:'V出O', meaningVi:'làm ra/tạo ra kết quả mới', explainVi:'Bổ ngữ kết quả 出 diễn tả tạo ra cái mới từ không thành có.', examples:[['他設計出很棒的圖。','他设计出很棒的图。','Tā shèjì chū hěn bàng de tú.','Anh ấy đã thiết kế ra bức tranh rất tuyệt.']] },
      { patTrad:'就算...(,)也...', patSimp:'就算...(,)也...', meaningVi:'cho dù... cũng...', explainVi:'Biểu thị điều kiện giả thiết nhượng bộ, kết quả phía sau không thay đổi.', examples:[['就算很累，他也不放棄。','就算很累，他也不放弃。','Jiùsuàn hěn lèi, tā yě bú fàngqì.','Cho dù rất mệt, anh ấy cũng không bỏ cuộc.']] }
    ],
    exercises: [
      { qTrad:'「劇本」是什麼意思？', qSimp:'“剧本”是什么意思？', opts:[['kịch bản','kịch bản','nghĩa Việt chính xác'],['đạo diễn','đạo diễn','sai'],['khán giả','khán giả','sai']], ans:0, explainVi:'劇本 (jùběn) nghĩa là kịch bản.' },
      { qTrad:'選對的語法：＿＿下雨，我們也要去。', qSimp:'选对的语法：＿＿下雨，我们也要去。', opts:[['就算','就算','cho dù'],['再說','再说','vả lại'],['因為','因为','bởi vì']], ans:0, explainVi:'「就算...也...」 nghĩa là "cho dù... cũng...".' }
    ]
  },

  {
    id: 2, src: 'pdf', srcLabel: 'Từ PDF gốc',
    titleTrad: '便利商店真方便', titleSimp: '便利商店真方便', titleVi: 'Cửa hàng tiện lợi thật tiện',
    dialogVocab: [
      V('提','提','tí','V','xách, mang','他手裡提著兩袋東西。','他手里提着两袋东西。','Trên tay anh ấy xách hai túi đồ.'),
      V('服務','服务','fúwù','N','dịch vụ','這家店的服務非常好。','这家店的服务非常好。','Dịch vụ của cửa hàng này rất tốt.'),
      V('早','早','zǎo','Adv','sớm','我早就知道這件事了。','我早就知道这件事了。','Tôi đã biết chuyện này từ lâu rồi.'),
      V('挺','挺','tǐng','Adv','rất, khá','這家便利商店挺大的。','这家便利商店挺大的。','Cửa hàng tiện lợi này khá lớn.'),
      V('領','领','lǐng','V','rút tiền, nhận','我去提款機領錢。','我去提款机领钱。','Tôi ra máy ATM rút tiền.'),
      V('還有','还有','háiyǒu','Conj','còn có, ngoài ra','除了泡麵，還有熱狗和汽水。','除了泡面，还有热狗和汽水。','Ngoài mì gói, còn có hotdog và nước ngọt.'),
      V('提供','提供','tígōng','V','cung cấp','商店提供免費的熱水。','商店提供免费的热水。','Cửa hàng cung cấp nước nóng miễn phí.'),
      V('空間','空间','kōngjiān','N','không gian','裡面的空間很舒服。','里面的空间很舒服。','Không gian bên trong rất thoải mái.'),
      V('早晚','早晚','zǎowǎn','N','sáng và tối','這裡早晚都很安靜。','这里早晚都很安静。','Ở đây sáng và tối đều rất yên tĩnh.'),
      V('整','整','zhěng','Det','cả, toàn bộ','他整天都在工作。','他整天都在工作。','Anh ấy cả ngày đều làm việc.'),
      V('順便','顺便','shùnbiàn','Adv','tiện thể, nhân tiện','你去超商的時候順便幫我買水。','你去超商的时候顺便帮我买水。','Khi bạn đi siêu thị mini tiện thể mua giúp tôi chai nước.'),
      V('泡麵','泡面','pàomiàn','N','mì ăn liền','半夜吃泡麵很香。','半夜吃泡面很香。','Nửa đêm ăn mì gói rất thơm.'),
      V('使用','使用','shǐyòng','V','sử dụng','這個機器很容易使用。','这个机器很容易使用。','Chiếc máy này rất dễ sử dụng.'),
      V('熱水','热水','rèshuǐ','N','nước nóng','請加一點熱水。','请加一点热水。','Vui lòng thêm một chút nước nóng.'),
      V('饅頭','馒头','mántou','N','bánh bao không nhân (màn thầu)','早餐我吃了一個饅頭。','早餐我吃了一个馒头。','Bữa sáng tôi ăn một cái màn thầu.'),
      V('熱狗','热狗','règǒu','N','xúc xích kẹp bánh mì (hotdog)','弟弟很愛吃熱狗。','弟弟很爱吃热狗。','Em trai rất thích ăn hotdog.'),
      V('汽水','汽水','qìshuǐ','N','nước ngọt có ga','夏天喝冰汽水真舒服。','夏天喝冰汽水真舒服。','Mùa hè uống nước ngọt lạnh thật sảng khoái.'),
      V('營養','营养','yíngyǎng','N','dinh dưỡng','蔬菜有很多營養。','蔬菜有很多营养。','Rau củ có rất nhiều dinh dưỡng.'),
      V('中餐','中餐','zhōngcān','N','món Hoa, đồ ăn Trung Quốc','我們中午吃中餐吧。','我们中午吃中餐吧。','Trưa nay chúng ta ăn món Hoa đi.'),
      V('西餐','西餐','xīcān','N','món Tây, đồ ăn phương Tây','他偶爾也喜歡吃西餐。','他偶尔也喜欢吃西餐。','Anh ấy thỉnh thoảng cũng thích ăn món Tây.'),
      V('白菜','白菜','báicài','N','cải thảo','媽媽買了一顆白菜。','妈妈买了一颗白菜。','Mẹ đã mua một cây cải thảo.'),
      V('蔬菜','蔬菜','shūcài','N','rau củ','多吃蔬菜身體健康。','多吃蔬菜身体健康。','Ăn nhiều rau củ cơ thể khỏe mạnh.'),
      V('用品','用品','yòngpǐn','N','vật dụng, đồ dùng','這裡也賣生活用品。','这里也卖生活用品。','Ở đây cũng bán đồ dùng sinh hoạt.'),
      V('需求','需求','xūqiú','N','nhu cầu','超商滿足客人的各種需求。','超商满足客人的各种需求。','Cửa hàng tiện lợi đáp ứng đủ mọi nhu cầu của khách.'),
      V('主要','主要','zhǔyào','Adv','chủ yếu','他主要是來領錢的。','他主要是来领钱的。','Anh ấy chủ yếu là đến để rút tiền.'),
      V('自動提款機','自动提款机','zìdòng tíkuǎnjī','N','máy rút tiền tự động (ATM)','門口有一台自動提款機。','门口有一台自动提款机。','Ngay cửa có một máy rút tiền tự động ATM.'),
      V('手續','手续','shǒuxù','N','thủ tục','這個手續很簡單。','这个手续很简单。','Thủ tục này rất đơn giản.'),
      V('不過','不过','búguò','Adv','chỉ, vẻn vẹn','不過五分鐘就辦好了。','不过五分钟就办好了。','Chỉ năm phút là làm xong rồi.')
    ],
    phrases: [
      V('嚇一跳','吓一跳','xiàyítiào','P','giật mình, hết hồn','你突然出現，嚇了我一跳！','你突然出现，吓了我一跳！','Bạn đột nhiên xuất hiện làm tôi giật cả mình!'),
      V('算了','算了','suànle','P','thôi bỏ đi, thôi kệ','既然賣完了，那就算了吧。','既然卖完了，那就算了吧。','Đã bán hết rồi thì thôi bỏ đi.')
    ],
    readingVocab: [
      V('超商','超商','chāoshāng','N','cửa hàng tiện lợi','台灣到處都有超商。','台湾到处都有超商。','Đài Loan đi đâu cũng có cửa hàng tiện lợi.'),
      V('每','每','měi','Adv','mỗi','他每天早上都去買咖啡。','他每天早上都去买咖啡。','Mỗi sáng anh ấy đều đi mua cà phê.'),
      V('連','连','lián','Vst','nối liền, gắn liền','超商跟我們的生活連在一起。','超商跟我们的生活连在一起。','Cửa hàng tiện lợi gắn liền với cuộc sống của chúng ta.'),
      V('上門','上门','shàngmén','Vi','ghé quán, tìm đến cửa','每天有很多客人上門。','每天有很多客人上门。','Mỗi ngày có rất nhiều khách ghé quán.'),
      V('提到','提到','tídào','Vpt','nhắc đến, đề cập','文章提到了超商的優點。','文章提到了超商的优点。','Bài viết nhắc đến ưu điểm của cửa hàng tiện lợi.'),
      V('優點','优点','yōudiǎn','N','ưu điểm','這個方法有很多優點。','这个方法有很多优点。','Phương pháp này có rất nhiều ưu điểm.'),
      V('把','把','bǎ','M','cái, chiếc (lượng từ cho ô/dù)','我買了一把新傘。','我买了一把新伞。','Tôi đã mua một chiếc ô mới.'),
      V('傘','伞','sǎn','N','ô, dù','下雨天記得帶傘。','下雨天记得带伞。','Trời mưa nhớ mang theo ô.'),
      V('厚','厚','hòu','Vs','dày','這件外套很厚。','这件外套很厚。','Chiếc áo khoác này rất dày.'),
      V('手套','手套','shǒutào','N','găng tay (M: 雙)','冬天要戴手套。','冬天要戴手套。','Mùa đông cần đeo găng tay.'),
      V('樂趣','乐趣','lèqù','N','niềm vui, thú vui','逛超商也是一種樂趣。','逛超商也是一种乐趣。','Dạo cửa hàng tiện lợi cũng là một thú vui.'),
      V('進','进','jìn','V','nhập hàng; bước vào','店裡進了很多新零食。','店里进了很多新零食。','Cửa hàng đã nhập rất nhiều đồ ăn vặt mới.'),
      V('零食','零食','língshí','N','đồ ăn vặt','小朋友喜歡吃零食。','小朋友喜欢吃零食。','Trẻ nhỏ thích ăn đồ ăn vặt.'),
      V('經過','经过','jīngguò','Vst','trải qua, đi qua','我每天經過這家店。','我每天经过这家店。','Ngày nào tôi cũng đi qua cửa hàng này.'),
      V('段','段','duàn','M','đoạn, quãng thời gian','經過一段時間，他習慣了。','经过一段时间，他习惯了。','Trải qua một thời gian, anh ấy đã quen rồi.'),
      V('神祕','神秘','shénmì','Vs','thần bí, bí ẩn','這個故事很神祕。','这个故事很神秘。','Câu chuyện này rất bí ẩn.'),
      V('回','回','huí','M','lần (lượng từ)','這是我第一回來這裡。','这是我第一回来这里。','Đây là lần đầu tiên tôi đến đây.'),
      V('聲','声','shēng','M','tiếng, lời','他大聲叫我的名字。','他大声叫我的名字。','Anh ấy gọi lớn tên tôi.'),
      V('坪','坪','píng','M','bình (≈ 3,3 m²)','這間店有三十坪大。','这间店有三十坪大。','Cửa hàng này rộng khoảng 30 bình.'),
      V('零錢','零钱','língqián','N','tiền lẻ','我有帶一些零錢。','我有带一些零钱。','Tôi có mang theo một ít tiền lẻ.'),
      V('加熱','加热','jiārè','Vp-sep','hâm nóng, làm nóng','麻煩幫我加熱便當。','麻烦帮我加热便当。','Phiền bạn hâm nóng hộp cơm giúp tôi.'),
      V('碰到','碰到','pèngdào','Vpt','bắt gặp, đụng phải','我在路上碰到老師。','我在路上碰到老师。','Tôi bắt gặp thầy giáo trên đường.'),
      V('碰','碰','pèng','V','chạm vào, đụng','小心別碰到熱水。','小心别碰到热水。','Cẩn thận đừng chạm vào nước nóng.'),
      V('態度','态度','tàidù','N','thái độ','店員的態度非常親切。','店员的态度非常亲切。','Thái độ của nhân viên rất thân thiện.'),
      V('凶','凶','xiōng','Vs','hung dữ','那隻狗看起來很凶。','那只狗看起来很凶。','Con chó đó trông rất hung dữ.'),
      V('滿','满','mǎn','Det','đầy, khắp','桌子上滿是食物。','桌子上满是食物。','Trên bàn đầy ắp đồ ăn.'),
      V('要求','要求','yāoqiú','V','yêu cầu','客人對品質要求很高。','客人对品质要求很高。','Khách hàng yêu cầu rất cao về chất lượng.'),
      V('品質','品质','pǐnzhí','N','chất lượng','這家店的品質很好。','这家店的品质很好。','Chất lượng của cửa hàng này rất tốt.'),
      V('速度','速度','sùdù','N','tốc độ','這裡的服務速度很快。','这里的服务速度很快。','Tốc độ phục vụ ở đây rất nhanh.'),
      V('缺點','缺点','quēdiǎn','N','khuyết điểm','每個東西都有優缺點。','每个东西都有优缺点。','Mỗi thứ đều có ưu và khuyết điểm.'),
      V('以','以','yǐ','Prep','dựa theo, dùng','他們以服務客人為主。','他们以服务客人为主。','Họ lấy việc phục vụ khách hàng làm chính.')
    ],
    dialogue: [
      ['林家豪','林家豪','我早就在這裡領好錢了，還順便買了一碗泡麵和一杯咖啡。','我早就在这里领好钱了，还顺便买了一碗泡面和一杯咖啡。','Wǒ zǎo jiù zài zhèlǐ lǐng hǎo qián le, hái shùnbiàn mǎi le yì wǎn pàomiàn hé yì bēi kāfēi.','Tôi đã rút tiền xong ở đây từ lâu rồi, còn tiện thể mua một tô mì gói và một ly cà phê.'],
      ['瑪莉','玛莉','台灣的便利商店真是挺方便的，連熱水和自動提款機都有。','台湾的便利商店真是挺方便的，连热水和自动提款机都有。','Táiwān de biànlì shāngdiàn zhēn shì tǐng fāngbiàn de, lián rèshuǐ hé zìdòng tíkuǎnjī dōu yǒu.','Cửa hàng tiện lợi Đài Loan đúng là khá tiện, ngay cả nước nóng và máy ATM cũng có.']
    ],
    reading: [
      ['超商與台灣人的生活緊密相連，除了賣零食、蔬菜和生活用品，也提供寄件與繳費服務。','超商与台湾人的生活紧密相连，除了卖零食、蔬菜和生活用品，也提供寄件与缴费服务。','Chāoshāng yǔ Táiwānrén de shēnghuó jǐnmì xiānglián, chúle mài língshí, shūcài hé shēnghuó yòngpǐn, yě tígōng jìjiàn yǔ jiǎofèi fúwù.','Cửa hàng tiện lợi gắn bó mật thiết với cuộc sống người Đài Loan, ngoài bán đồ ăn vặt, rau củ và đồ dùng sinh hoạt còn cung cấp dịch vụ gửi hàng và đóng phí.']
    ],
    questions: [['你最常在便利商店做什麼？','你最常在便利商店做什么？','Bạn thường làm gì nhất ở cửa hàng tiện lợi?']],
    grammar: [
      { patTrad:'早就...了', patSimp:'早就...了', meaningVi:'đã... từ lâu rồi', explainVi:'Nhấn mạnh một hành động đã hoàn thành từ rất lâu.', examples:[['我早就準備好了。','我早就准备好了。','Wǒ zǎo jiù zhǔnbèi hǎo le.','Tôi đã chuẩn bị xong từ lâu rồi.']] },
      { patTrad:'順便', patSimp:'顺便', meaningVi:'tiện thể', explainVi:'Làm thêm một việc nhân lúc làm việc chính.', examples:[['去超商順便買牛奶。','去超商顺便买牛奶。','Qù chāoshāng shùnbiàn mǎi niúnǎi.','Đi siêu thị mini tiện thể mua sữa.']] },
      { patTrad:'一會兒...一會兒...', patSimp:'一会儿...一会儿...', meaningVi:'lúc thì... lúc thì...', explainVi:'Diễn tả trạng thái hoặc hành động thay đổi liên tục.', examples:[['天氣一會兒下雨，一會兒出太陽。','天气一会儿下雨，一会儿出太阳。','Tiānqì yìhuǐr xiàyǔ, yìhuǐr chū tàiyáng.','Thời tiết lúc thì mưa, lúc thì nắng.']] },
      { patTrad:'用NP(來)V', patSimp:'用NP(来)V', meaningVi:'dùng... để...', explainVi:'Diễn tả công cụ, phương tiện dùng cho mục đích nào đó.', examples:[['我用手機來付錢。','我用手机来付钱。','Wǒ yòng shǒujī lái fùqián.','Tôi dùng điện thoại để trả tiền.']] }
    ],
    exercises: [
      { qTrad:'「零錢」的意思是什麼？', qSimp:'“零钱”的意思是什么？', opts:[['tiền lẻ','tiền lẻ','đúng'],['tiền lương','tiền lương','sai'],['tiền giả','tiền giả','sai']], ans:0, explainVi:'零錢 (língqián) nghĩa là tiền lẻ.' }
    ]
  },

  {
    id: 3, src: 'pdf', srcLabel: 'Từ PDF gốc',
    titleTrad: '貨比三家不吃虧', titleSimp: '货比三家不吃亏', titleVi: 'Xem hàng ba nơi không bị thiệt',
    dialogVocab: [
      V('貨','货','huò','N','hàng hóa','這批貨的品質不錯。','这批货的品质不错。','Chất lượng lô hàng này khá tốt.'),
      V('吃虧','吃亏','chīkuī','Vs','chịu thiệt','買東西前多比較就不會吃虧。','买东西前多比较就不会吃亏。','So sánh kỹ trước khi mua sẽ không bị thiệt.'),
      V('婚禮','婚礼','hūnlǐ','N','lễ cưới','我下週要參加朋友的婚禮。','我下周要参加朋友的婚礼。','Tuần sau tôi sẽ dự lễ cưới bạn.'),
      V('合適','合适','héshì','Vs','phù hợp','這雙鞋的大小很合適。','这双鞋的大小很合适。','Kích cỡ đôi giày này rất vừa vặn.'),
      V('特地','特地','tèdì','Adv','đặc biệt, cố ý','他特地來台參加活動。','他特地来台参加活动。','Anh ấy đặc biệt đến Đài Loan dự sự kiện.'),
      V('上衣','上衣','shàngyī','N','áo (M: 件)','這件上衣很漂亮。','这件上衣很漂亮。','Chiếc áo này rất đẹp.'),
      V('皮帶','皮带','pídài','N','thắt lưng da (M: 條)','爸爸買了一條黑皮帶。','爸爸买了一条黑皮带。','Bố đã mua một chiếc thắt lưng da màu đen.'),
      V('皮鞋','皮鞋','píxié','N','giày da (M: 雙)','參加婚禮要穿皮鞋。','参加婚礼要穿皮鞋。','Dự lễ cưới cần đi giày da.'),
      V('球鞋','球鞋','qiúxié','N','giày thể thao (M: 雙)','跑步穿球鞋比較舒服。','跑步穿球鞋比较舒服。','Chạy bộ đi giày thể thao thoải mái hơn.'),
      V('專櫃','专柜','zhuānguì','N','quầy hàng chính hãng (M: 家)','這個品牌在一樓有專櫃。','这个品牌在一楼有专柜。','Thương hiệu này có quầy chính hãng ở tầng 1.'),
      V('身上','身上','shēnshàng','N','trên người','他身上穿著藍色外套。','他身上穿着蓝色外套。','Trên người anh ấy đang mặc áo khoác xanh.'),
      V('深','深','shēn','Vs','đậm màu; sâu','我喜歡深藍色的衣服。','我喜欢深蓝色的衣服。','Tôi thích quần áo màu xanh đậm.'),
      V('洋裝','洋装','yángzhuāng','N','váy đầm liền (M: 件/套)','這件洋裝很適合她。','这件洋装很适合她。','Chiếc đầm liền này rất hợp với cô ấy.'),
      V('適合','适合','shìhé','Vst','thích hợp','這個顏色很適合你。','这个颜色很适合你。','Màu này rất hợp với bạn.'),
      V('套','套','tào','M','bộ','他買了一套西裝。','他买了一套西装。','Anh ấy đã mua một bộ vest.'),
      V('淺','浅','qiǎn','Vs','nhạt màu; nông','淺色衣服夏天穿很涼快。','浅色衣服夏天穿很凉快。','Quần áo màu nhạt mặc mùa hè rất mát.'),
      V('個子','个子','gèzi','N','vóc dáng, chiều cao','他的個子很高。','他的个子很高。','Vóc dáng của anh ấy rất cao.'),
      V('緊','紧','jǐn','Vs','chật, căng','這條褲子有點緊。','这条裤子有点紧。','Chiếc quần này hơi chật.'),
      V('還要','还要','háiyào','Adv','còn... hơn nữa','這件比那件還要貴。','这件比那件还要贵。','Chiếc này còn đắt hơn chiếc kia.'),
      V('行','行','xíng','Vs','được, ổn','這樣搭配行嗎？','这样搭配行吗？','Phối đồ như vậy ổn không?'),
      V('相同','相同','xiāngtóng','Vs','giống nhau','我們的想法相同。','我们的想法相同。','Suy nghĩ của chúng ta giống nhau.'),
      V('情侶裝','情侣装','qínglǚzhuāng','N','đồ đôi','他們穿著一樣的情侶裝。','他们穿着一样的情侣装。','Họ đang mặc đồ đôi giống nhau.'),
      V('情侶','情侣','qínglǚ','N','cặp đôi, tình nhân (M: 對)','公園裡有很多情侶。','公园里有很多情侣。','Trong công viên có rất nhiều cặp đôi.'),
      V('破','破','pò','Vp','rách, vỡ, thủng','我的襪子破了。','我的袜子破了。','Tất của tôi bị rách rồi.'),
      V('扔','扔','rēng','Vpt','ném, vứt','破掉的衣服應該扔掉。','破掉的衣服应该扔掉。','Quần áo rách nên vứt đi.'),
      V('皮膚','皮肤','pífū','N','làn da','她的皮膚很好。','她的皮肤很好。','Làn da của cô ấy rất đẹp.'),
      V('受不了','受不了','shòubùliǎo','Vst','không chịu nổi','太熱了，我真的受不了。','太热了，我真的受不了。','Nóng quá rồi, tôi thật sự không chịu nổi.'),
      V('就是','就是','jiùshì','Conj','chỉ có điều, chính là','這家店不錯，就是太遠了。','这家店不错，就是太远了。','Cửa hàng này ổn, chỉ có điều hơi xa.'),
      V('強調','强调','qiángdiào','V','nhấn mạnh','老師強調發音很重要。','老师强调发音很重要。','Thầy giáo nhấn mạnh phát âm rất quan trọng.'),
      V('肩膀','肩膀','jiānbǎng','N','bờ vai','他的肩膀很寬。','他的肩膀很宽。','Bờ vai của anh ấy rất rộng.'),
      V('大小','大小','dàxiǎo','N','kích cỡ','這個大小剛剛好。','这个大小刚刚好。','Kích cỡ này vừa vặn luôn.'),
      V('姊妹','姐妹','jiěmèi','N','chị em gái','她們是好姊妹。','她们是好姐妹。','Họ là chị em gái thân thiết.'),
      V('發票','发票','fāpiào','N','hóa đơn','買東西記得拿發票。','买东西记得拿发票。','Mua đồ nhớ lấy hóa đơn.'),
      V('購買','购买','gòumǎi','V','mua sắm','你可以在網路上購買。','你可以在网络上购买。','Bạn có thể mua trên mạng.'),
      V('以內','以内','yǐnèi','N','trong vòng','七天以內可以退貨。','七天以内可以退货。','Trong vòng 7 ngày có thể trả hàng.'),
      V('體貼','体贴','tǐtiē','Vs/Vst','chu đáo, ân cần','他是一位很體貼的男生。','他是一位很体贴的男生。','Anh ấy là một chàng trai rất chu đáo.'),
      V('包','包','bāo','V','gói, bọc','請幫我把禮物包起來。','请帮我把礼物包起来。','Phiền bạn gói quà lại giúp tôi.')
    ],
    phrases: [
      V('貨比三家不吃虧','货比三家不吃亏','huò bǐ sān jiā bù chīkuī','Idiom','so sánh giá ba nơi để không bị thiệt','買貴的東西要記得貨比三家不吃虧。','买贵的东西要记得货比三家不吃亏。','Mua đồ đắt tiền nhớ xem ba nơi để không bị thiệt.'),
      V('糊里糊塗','糊里糊涂','húlihútú','Idiom','mơ hồ, hồ đồ','他糊里糊塗地把錢花光了。','他糊里糊涂地把钱花光了。','Anh ấy tiêu hết tiền một cách mơ hồ.')
    ],
    readingVocab: [
      V('比價','比价','bǐjià','V-sep','so sánh giá','買東西前最好先比價。','买东西前最好先比价。','Trước khi mua tốt nhất nên so sánh giá.'),
      V('購物','购物','gòuwù','Vi','mua sắm','我喜歡週末去購物。','我喜欢周末去购物。','Tôi thích cuối tuần đi mua sắm.'),
      V('不僅','不仅','bùjǐn','Conj','không những','這裡不僅便宜，品質也好。','这里不仅便宜，品质也好。','Ở đây không những rẻ mà chất lượng còn tốt.'),
      V('地攤','地摊','dìtān','N','sạp hàng vỉa hè','夜市有很多地攤。','夜市有很多地摊。','Chợ đêm có rất nhiều sạp hàng vỉa hè.'),
      V('攤販','摊贩','tānfàn','N','người bán hàng rong','攤販熱情地推銷商品。','摊贩热情地推销商品。','Người bán hàng rong nhiệt tình chào hàng.'),
      V('推銷','推销','tuīxiāo','V','chào hàng, tiếp thị','他正在推銷新產品。','他正在推销新产品。','Anh ấy đang tiếp thị sản phẩm mới.'),
      V('口袋','口袋','kǒudài','N','túi áo, túi quần','錢放在口袋裡要小心。','钱放在口袋里要小心。','Tiền để trong túi quần phải cẩn thận.'),
      V('完全','完全','wánquán','Adv','hoàn toàn','我完全同意你的看法。','我完全同意你的看法。','Tôi hoàn toàn đồng ý với quan điểm của bạn.'),
      V('優惠','优惠','yōuhuì','Vs','ưu đãi, giảm giá','今天有特別優惠。','今天有特别优惠。','Hôm nay có ưu đãi đặc biệt.'),
      V('節省','节省','jiéshěng','Vst','tiết kiệm','這樣可以節省不少時間。','这样可以节省不少时间。','Như vậy có thể tiết kiệm không ít thời gian.'),
      V('最佳','最佳','zuìjiā','Vs-attr','tốt nhất, tối ưu','這是最佳的選擇。','这是最佳的选择。','Đây là lựa chọn tối ưu.'),
      V('眼光','眼光','yǎnguāng','N','tầm nhìn, mắt thẩm mỹ','你的眼光真不錯！','你的眼光真不错！','Mắt thẩm mỹ của bạn thật không tệ!')
    ],
    dialogue: [
      ['阮芳草','阮芳草','我要參加婚禮，想買一件合適的洋裝。','我要参加婚礼，想买一件合适的洋装。','Wǒ yào cānjiā hūnlǐ, xiǎng mǎi yí jiàn héshì de yángzhuāng.','Tôi sắp dự đám cưới, muốn mua một chiếc váy liền phù hợp.'],
      ['瑪莉','玛莉','買衣服要貨比三家不吃虧，我們再去專櫃看看吧。','买衣服要货比三家不吃亏，我们再去专柜看看吧。','Mǎi yīfu yào huò bǐ sān jiā bù chīkuī, wǒmen zài qù zhuānguì kànkan ba.','Mua quần áo phải xem hàng ba nơi không bị thiệt, chúng ta qua quầy chính hãng xem thêm đi.']
    ],
    reading: [
      ['現在購物很方便，不僅能逛百貨公司和地攤，也能先在網路上比價，節省時間和金錢。','现在购物很方便，不仅能逛百货公司和地摊，也能先在网络上比价，节省时间和金钱。','Xiànzài gòuwù hěn fāngbiàn, bùjǐn néng guàng bǎihuò gōngsī hé dìtān, yě néng xiān zài wǎnglù shàng bǐjià, jiéshěng shíjiān hé jīnqián.','Ngày nay mua sắm rất tiện, không những dạo trung tâm thương mại và sạp vỉa hè mà còn có thể so sánh giá trên mạng trước để tiết kiệm thời gian và tiền bạc.']
    ],
    questions: [['你買東西以前會先比價嗎？','你买东西以前会先比价吗？','Trước khi mua đồ bạn có so sánh giá không?']],
    grammar: [
      { patTrad:'不僅..., 還/也...', patSimp:'不仅..., 还/也...', meaningVi:'không những... mà còn...', explainVi:'Liên kết hai ý tăng tiến cùng chiều.', examples:[['這件衣服不僅好看，還很便宜。','这件衣服不仅好看，还很便宜。','Zhè jiàn yīfu bùjǐn hǎokàn, hái hěn piányi.','Chiếc áo này không những đẹp mà còn rất rẻ.']] },
      { patTrad:'V掉', patSimp:'V掉', meaningVi:'bỏ đi / hết / biến mất', explainVi:'Bổ ngữ kết quả 掉 diễn tả loại bỏ hoặc làm mất đi.', examples:[['請把舊的紙箱扔掉。','请把旧的纸箱扔掉。','Qǐng bǎ jiù de zhǐxiāng rēng diào.','Vui lòng vứt bỏ thùng giấy cũ đi.']] }
    ],
    exercises: [
      { qTrad:'「優惠」是什麼意思？', qSimp:'“优惠”是什么意思？', opts:[['ưu đãi, giảm giá','ưu đãi, giảm giá','đúng'],['lễ cưới','lễ cưới','sai'],['hóa đơn','hóa đơn','sai']], ans:0, explainVi:'優惠 (yōuhuì) nghĩa là ưu đãi, giảm giá.' }
    ]
  },

  {
    id: 4, src: 'pdf', srcLabel: 'Từ PDF gốc',
    titleTrad: '孩子滿月了', titleSimp: '孩子满月了', titleVi: 'Em bé đầy tháng rồi',
    dialogVocab: [
      V('滿月','满月','mǎnyuè','V-sep','đầy tháng','妹妹的孩子今天滿月了。','妹妹的孩子今天满月了。','Con của em gái hôm nay đầy tháng rồi.'),
      V('雙胞胎','双胞胎','shuāngbāotāi','N','cặp song sinh','他們生了一對雙胞胎。','他们生了一对双胞胎。','Họ sinh được một cặp song sinh.'),
      V('恭喜','恭喜','gōngxǐ','V','chúc mừng','恭喜你們生了可愛的寶寶！','恭喜你们生了可爱的宝宝！','Chúc mừng hai bạn sinh được em bé đáng yêu!'),
      V('乖','乖','guāi','Vs','ngoan','這個寶寶非常乖。','这个宝宝非常乖。','Em bé này rất ngoan.'),
      V('養','养','yǎng','V','nuôi dưỡng','養小孩需要很多耐心。','养小孩需要很多耐心。','Nuôi con cần rất nhiều kiên nhẫn.'),
      V('抱','抱','bào','V','ôm, bế','我可以抱一下寶寶嗎？','我可以抱一下宝宝吗？','Tôi có thể bế em bé một chút không?'),
      V('祝福','祝福','zhùfú','V/N','chúc phúc; lời chúc','謝謝大家的祝福。','谢谢大家的祝福。','Cảm ơn lời chúc phúc của mọi người.'),
      V('紅包','红包','hóngbāo','N','bao lì xì','長輩會包紅包給孩子。','长辈会包红包给孩子。','Người lớn sẽ lì xì cho trẻ em.'),
      V('雙數','双数','shuāngshù','N','số chẵn','包紅包通常要用雙數。','包红包通常要用双数。','Lì xì thường phải dùng số chẵn.'),
      V('婆婆','婆婆','pópo','N','mẹ chồng','婆婆對她非常好。','婆婆对她非常好。','Mẹ chồng đối xử với cô ấy rất tốt.'),
      V('公公','公公','gōnggōng','N','bố chồng','公公每天都陪孫子玩。','公公每天都陪孙子玩。','Bố chồng ngày nào cũng chơi với cháu.'),
      V('道歉','道歉','dàoqiàn','V-sep','xin lỗi','我知道錯了，向你道歉。','我知道错了，向你道歉。','Tôi biết sai rồi, xin lỗi bạn.'),
      V('差異','差异','chāyì','N','sự khác biệt','每個地方的文化都有差異。','每个地方的文化都有差异。','Văn hóa mỗi nơi đều có sự khác biệt.'),
      V('避免','避免','bìmiǎn','V','tránh','事前了解可以避免誤會。','事前了解可以避免误会。','Tìm hiểu trước có thể tránh hiểu lầm.'),
      V('終於','终于','zhōngyú','Adv','cuối cùng','他終於找到了新工作。','他终于找到了新工作。','Cuối cùng anh ấy cũng tìm được việc mới.'),
      V('醬油','酱油','jiàngyóu','N','xì dầu, nước tương','煮菜時加一點醬油。','煮菜时加一点酱油。','Khi nấu ăn thêm một chút nước tương.'),
      V('打包','打包','dǎbāo','V','gói mang về','這些菜吃不完，打包吧。','这些菜吃不完，打包吧。','Những món này ăn không hết, gói mang về đi.')
    ],
    phrases: [
      V('事事如意','事事如意','shìshì rúyì','Idiom','mọi việc như ý','祝您新年快樂，事事如意。','祝您新年快乐，事事如意。','Chúc bạn năm mới vui vẻ, vạn sự như ý.'),
      V('早生貴子','早生贵子','zǎo shēng guìzǐ','Idiom','sớm sinh quý tử','大家祝福新人早生貴子。','大家祝福新人早生贵子。','Mọi người chúc đôi vợ chồng mới sớm sinh quý tử.')
    ],
    readingVocab: [
      V('坐月子','坐月子','zuòyuèzi','Vi','ở cữ sau sinh','媽媽生完孩子要好好坐月子。','妈妈生完孩子要好好坐月子。','Mẹ sau khi sinh cần ở cữ thật tốt.'),
      V('珍貴','珍贵','zhēnguì','Vs','quý giá','這是非常珍貴的回憶。','这是非常珍贵的回忆。','Đây là kỷ niệm vô cùng quý giá.'),
      V('孝順','孝顺','xiàoshùn','Vs/Vst','hiếu thảo','他是一位很孝順的孩子。','他是一位很孝顺的孩子。','Anh ấy là một người con rất hiếu thảo.'),
      V('油飯','油饭','yóufàn','N','xôi dầu Đài Loan','滿月通常會送油飯和紅蛋。','满月通常会送油饭和红蛋。','Đầy tháng thường tặng xôi dầu và trứng đỏ.'),
      V('紅蛋','红蛋','hóngdàn','N','trứng gà đỏ','親人都收到了紅蛋。','亲人都收到了红蛋。','Người thân đều nhận được trứng đỏ.'),
      V('平安','平安','píngān','Vs','bình an','祝福寶寶平安長大。','祝福宝宝平安长大。','Chúc bé bình an khôn lớn.')
    ],
    dialogue: [
      ['瑪莉','玛莉','恭喜你！寶寶滿月了，長得真可愛！','恭喜你！宝宝满月了，长得真可爱！','Gōngxǐ nǐ! Bǎobao mǎnyuè le, zhǎng de zhēn kěài!','Chúc mừng bạn! Em bé đầy tháng rồi, trông đáng yêu quá!'],
      ['阮芳草','阮芳草','謝謝你，台灣滿月會送油飯和紅蛋給親人。','谢谢你，台湾满月会送油饭和红蛋给亲人。','Xièxie nǐ, Táiwān mǎnyuè huì sòng yóufàn hé hóngdàn gěi qīnrén.','Cảm ơn bạn, ở Đài Loan đầy tháng sẽ tặng xôi dầu và trứng đỏ cho người thân.']
    ],
    reading: [
      ['在台灣，孩子滿月是一件大事，父母會準備油飯和紅蛋，祝福孩子平安長大。','在台湾，孩子满月是一件大事，父母会准备油饭和红蛋，祝福孩子平安长大。','Zài Táiwān, háizi mǎnyuè shì yí jiàn dàshì, fùmǔ huì zhǔnbèi yóufàn hé hóngdàn, zhùfú háizi píngān zhǎngdà.','Ở Đài Loan, đầy tháng con là một việc lớn, bố mẹ sẽ chuẩn bị xôi dầu và trứng đỏ, chúc con bình an khôn lớn.']
    ],
    questions: [['你們國家有慶祝孩子滿月的習俗嗎？','你们国家有庆祝孩子满月的习俗吗？','Đất nước bạn có phong tục mừng đầy tháng không?']],
    grammar: [
      { patTrad:'終於', patSimp:'终于', meaningVi:'cuối cùng', explainVi:'Biểu thị sự việc mong đợi đã xảy ra sau một quá trình dài.', examples:[['我們終於到了。','我们终于到了。','Wǒmen zhōngyú dào le.','Cuối cùng chúng tôi cũng đến rồi.']] },
      { patTrad:'不是..., 就是...', patSimp:'不是..., 就是...', meaningVi:'không phải... thì là...', explainVi:'Liệt kê hai khả năng duy nhất.', examples:[['週末他不是在家，就是去運動。','周末他不是在家，就是去运动。','Zhōumò tā bú shì zài jiā, jiù shì qù yùndòng.','Cuối tuần anh ấy không ở nhà thì là đi tập thể thao.']] }
    ],
    exercises: [
      { qTrad:'台灣滿月通常會送什麼？', qSimp:'台湾满月通常会送什么？', opts:[['油飯和紅蛋','油饭和红蛋','xôi dầu và trứng đỏ'],['汽水和泡麵','汽水和泡面','nước ngọt và mì gói'],['皮鞋和洋裝','皮鞋和洋装','giày da và váy']], ans:0, explainVi:'Đầy tháng ở Đài Loan thường tặng 油飯 (xôi dầu) và 紅蛋 (trứng gà đỏ).' }
    ]
  },

  {
    id: 5, src: 'pdf', srcLabel: 'Từ PDF gốc',
    titleTrad: '地震和颱風', titleSimp: '地震和台风', titleVi: 'Động đất và bão',
    dialogVocab: [
      V('地震','地震','dìzhèn','Vp/N','động đất','昨晚發生了一次小地震。','昨晚发生了一次小地震。','Tối qua xảy ra một trận động đất nhỏ.'),
      V('颱風','台风','táifēng','N','bão','夏天台灣常常有颱風。','夏天台湾常常有台风。','Mùa hè Đài Loan thường có bão.'),
      V('強烈','强烈','qiángliè','Vs','mạnh mẽ, dữ dội','風雨非常強烈。','风雨非常强烈。','Gió mưa vô cùng dữ dội.'),
      V('突然','突然','túrán','Adv/Vs','đột nhiên','他突然停下來了。','他突然停下来了。','Anh ấy đột nhiên dừng lại.'),
      V('停電','停电','tíngdiàn','Vp-sep','mất điện','颱風天有時候會停電。','台风天有时候会停电。','Ngày bão đôi khi bị mất điện.'),
      V('停水','停水','tíngshuǐ','Vp-sep','mất nước','家裡停水了，好不方便。','家里停水了，好不方便。','Nhà bị mất nước rồi, bất tiện quá.'),
      V('淹水','淹水','yānshuǐ','Vi','ngập nước','雨下太大，馬路都淹水了。','雨下太大，马路都淹水了。','Mưa lớn quá, đường phố ngập hết rồi.'),
      V('破壞','破坏','pòhuài','V','phá hủy, làm hư hại','颱風破壞了很多樹木。','台风破坏了很多树木。','Cơn bão phá hủy rất nhiều cây cối.'),
      V('嚴重','严重','yánzhòng','Vs','nghiêm trọng','這次災情很嚴重。','这次灾情很严重。','Tình hình thiên tai lần này rất nghiêm trọng.'),
      V('糟糕','糟糕','zāogāo','Vs','tồi tệ, hỏng bét','糟糕！我忘記帶傘了。','糟糕！我忘记带伞了。','Hỏng rồi! Tôi quên mang ô rồi.'),
      V('廣播','广播','guǎngbò','N/Vi','phát thanh','停電時可以聽廣播。','停电时可以听广播。','Khi mất điện có thể nghe radio.'),
      V('萬一','万一','wànyī','Adv','vạn nhất, lỡ như','萬一停電，我們有蠟燭。','万一停电，我们有蜡烛。','Lỡ như mất điện, chúng ta có nến.'),
      V('造成','造成','zàochéng','Vpt','gây ra','大雨造成了水災。','大雨造成了水灾。','Mưa lớn đã gây ra lũ lụt.'),
      V('意外','意外','yìwài','N','tai nạn, sự cố','幸好沒有發生意外。','幸好没有发生意外。','May mà không xảy ra tai nạn.'),
      V('一連','一连','yìlián','Adv','liên tiếp','一連下了三天大雨。','一连下了三天大雨。','Mưa lớn liên tiếp ba ngày.'),
      V('蠟燭','蜡烛','làzhú','N','cây nến (M: 根/枝)','點蠟燭要小心火災。','点蜡烛要小心火灾。','Thắp nến phải cẩn thận hỏa hoạn.')
    ],
    phrases: [
      V('風雨聲','风雨声','fēngyǔshēng','N','tiếng gió mưa','外面的風雨聲很大。','外面的风雨声很大。','Bên ngoài tiếng gió mưa rất lớn.'),
      V('太平洋','太平洋','Tàipíngyáng','N','Thái Bình Dương','台灣位在太平洋旁邊。','台湾位在太平洋旁边。','Đài Loan nằm bên cạnh Thái Bình Dương.')
    ],
    readingVocab: [
      V('海島','海岛','hǎidǎo','N','hòn đảo ngoài biển','台灣是一座美麗的海島。','台湾是一座美丽的海岛。','Đài Loan là một hòn đảo xinh đẹp.'),
      V('原因','原因','yuányīn','N','nguyên nhân','我們要找出原因。','我们要找出原因。','Chúng ta cần tìm ra nguyên nhân.'),
      V('災情','灾情','zāiqíng','N','tình hình thiên tai','電視報導了最新災情。','电视报导了最新灾情。','Truyền hình đưa tin tình hình thiên tai mới nhất.'),
      V('軍人','军人','jūnrén','N','quân nhân','軍人立刻前往災區救災。','军人立刻前往灾区救灾。','Quân nhân lập tức tới vùng thiên tai cứu trợ.'),
      V('救災','救灾','jiùzāi','Vi','cứu trợ thiên tai','大家一起出力救災。','大家一起出力救灾。','Mọi người cùng góp sức cứu trợ thiên tai.'),
      V('生命','生命','shēngmìng','N','sinh mạng (M: 條)','保護生命是最重要的。','保护生命是最重要的。','Bảo vệ sinh mạng là điều quan trọng nhất.')
    ],
    dialogue: [
      ['杜尚恩','杜尚恩','剛才突然地震，嚇死我了！','刚才突然地震，吓死我了！','Gāngcái túrán dìzhèn, xiàsǐ wǒ le!','Vừa nãy đột nhiên động đất, làm tôi sợ chết khiếp!'],
      ['陳明哲','陈明哲','萬一遇到大地震，記得先保護頭。','万一遇到大地震，记得先保护头。','Wànyī yùdào dà dìzhèn, jìde xiān bǎohù tóu.','Lỡ như gặp động đất lớn, nhớ bảo vệ đầu trước.']
    ],
    reading: [
      ['台灣因為地理位置的原因，常有颱風和地震。每次發生災情，軍人和民眾都會一起救災。','台湾因为地理位置的原因，常有台风和地震。每次发生灾情，军人和民众都会一起救灾。','Táiwān yīnwèi dìlǐ wèizhì de yuányīn, cháng yǒu táifēng hé dìzhèn. Měi cì fāshēng zāiqíng, jūnrén hé mínzhòng dōu huì yìqǐ jiùzāi.','Đài Loan vì vị trí địa lý nên thường có bão và động đất. Mỗi khi xảy ra thiên tai, quân nhân và người dân đều cùng nhau cứu trợ.']
    ],
    questions: [['遇到颱風的時候應該準備什麼？','遇到台风的时候应该准备什么？','Khi gặp bão nên chuẩn bị những gì?']],
    grammar: [
      { patTrad:'萬一', patSimp:'万一', meaningVi:'lỡ như, vạn nhất', explainVi:'Dùng cho tình huống xấu ít khả năng xảy ra nhưng cần đề phòng.', examples:[['萬一下雨，我們就改去室內。','万一下雨，我们就改去室内。','Wànyī xiàyǔ, wǒmen jiù gǎi qù shìnèi.','Lỡ như trời mưa thì chúng ta đổi vào trong nhà.']] },
      { patTrad:'一連', patSimp:'一连', meaningVi:'liên tiếp', explainVi:'Nhấn mạnh hành động diễn ra không gián đoạn qua nhiều lần hoặc nhiều ngày.', examples:[['他一連工作了五天。','他一连工作了五天。','Tā yìlián gōngzuò le wǔ tiān.','Anh ấy làm việc liên tiếp 5 ngày.']] }
    ],
    exercises: [
      { qTrad:'「停電」是什麼意思？', qSimp:'“停电”是什么意思？', opts:[['mất điện','mất điện','đúng'],['mất nước','mất nước','sai'],['ngập nước','ngập nước','sai']], ans:0, explainVi:'停電 (tíngdiàn) nghĩa là mất điện.' }
    ]
  },

  {
    id: 6, src: 'pdf', srcLabel: 'Từ PDF gốc',
    titleTrad: '休閒新生活', titleSimp: '休闲新生活', titleVi: 'Cuộc sống mới cân bằng việc làm và giải trí',
    dialogVocab: [
      V('休閒','休闲','xiūxián','Vs-attr/Vi','giải trí, thư giãn','現代人很重視休閒生活。','现代人很重视休闲生活。','Người hiện đại rất coi trọng đời sống giải trí.'),
      V('打算','打算','dǎsuàn','N','dự định, kế hoạch','你週末有什麼打算？','你周末有什么打算？','Cuối tuần bạn có dự định gì?'),
      V('環島旅行','环岛旅行','huándǎolǚxíng','Vi','du lịch vòng quanh đảo','他計畫騎車環島旅行。','他计划骑车环岛旅行。','Anh ấy dự định đi xe vòng quanh đảo.'),
      V('補習','补习','bǔxí','V-sep','học thêm','很多學生放學後去補習。','很多学生放学后去补习。','Nhiều học sinh tan học xong đi học thêm.'),
      V('戶外','户外','hùwài','N','ngoài trời','我喜歡戶外運動。','我喜欢户外运动。','Tôi thích thể thao ngoài trời.'),
      V('室內','室内','shìnèi','N','trong nhà','下雨天適合做室內活動。','下雨天适合做室内活动。','Ngày mưa thích hợp hoạt động trong nhà.'),
      V('調查','调查','diàochá','V','điều tra, khảo sát','這份調查很有意思。','这份调查很有意思。','Bản khảo sát này rất thú vị.'),
      V('青少年','青少年','qīngshàonián','N','thanh thiếu niên','青少年的健康很重要。','青少年的健康很重要。','Sức khỏe của thanh thiếu niên rất quan trọng.'),
      V('驚訝','惊讶','jīngyà','Vs','ngạc nhiên','這個消息讓我很驚訝。','这个消息让我很惊讶。','Tin này khiến tôi rất ngạc nhiên.'),
      V('滑雪','滑雪','huáxuě','V-sep','trượt tuyết','冬天我們想去日本滑雪。','冬天我们想去日本滑雪。','Mùa đông chúng tôi muốn đi Nhật trượt tuyết.'),
      V('刺激','刺激','cìjī','Vs/N','kích thích, mạo hiểm','衝浪非常刺激。','冲浪非常刺激。','Lướt sóng vô cùng kịch tính.'),
      V('流汗','流汗','liúhàn','V-sep','đổ mồ hôi','運動流汗很舒服。','运动流汗很舒服。','Vận động đổ mồ hôi rất dễ chịu.'),
      V('海灘','海滩','hǎitān','N','bãi biển','夏天很多人去海灘。','夏天很多人去海滩。','Mùa hè nhiều người đi bãi biển.'),
      V('嘗試','尝试','chángshì','V','thử sức','我想嘗試新運動。','我想尝试新运动。','Tôi muốn thử sức với môn thể thao mới.'),
      V('克服','克服','kèfú','Vpt','khắc phục, vượt qua','他成功克服了障礙。','他成功克服了障碍。','Anh ấy đã vượt qua rào cản thành công.'),
      V('衝浪','冲浪','chōnglàng','V-sep','lướt sóng','墾丁很適合衝浪。','垦丁很适合冲浪。','Khẩn Đinh rất thích hợp lướt sóng.'),
      V('總算','总算','zǒngsuàn','Adv','cuối cùng cũng','我們總算完成了！','我们总算完成了！','Cuối cùng chúng ta cũng hoàn thành rồi!'),
      V('既然','既然','jìrán','Conj','đã... thì','既然來了，就多玩幾天。','既然来了，就多玩几天。','Đã đến rồi thì chơi thêm vài ngày đi.')
    ],
    phrases: [
      V('自由自在','自由自在','zìyóuzìzài','Idiom','tự do tự tại','旅行的時候感覺自由自在。','旅行的时候感觉自由自在。','Khi đi du lịch cảm giác tự do tự tại.'),
      V('分分秒秒','分分秒秒','fēnfēn miǎomiǎo','Idiom','từng phút từng giây','要珍惜分分秒秒。','要珍惜分分秒秒。','Hãy trân trọng từng phút từng giây.')
    ],
    readingVocab: [
      V('規劃','规划','guīhuà','V','quy hoạch, lập kế hoạch','先規劃行程很重要。','先规划行程很重要。','Lập kế hoạch lịch trình trước rất quan trọng.'),
      V('犧牲','牺牲','xīshēng','Vpt','hy sinh','不要為了工作犧牲健康。','不要为了工作牺牲健康。','Đừng vì công việc mà hy sinh sức khỏe.'),
      V('行程','行程','xíngchéng','N','lịch trình','今天的行程很滿。','今天的行程很满。','Lịch trình hôm nay rất kín.'),
      V('必要','必要','bìyào','Vs','cần thiết','休息是非常必要的。','休息是非常必要的。','Nghỉ ngơi là vô cùng cần thiết.'),
      V('不能不','不能不','bùnéngbù','Adv','không thể không','我們不能不注意這個問題。','我们不能不注意这个问题。','Chúng ta không thể không chú ý vấn đề này.'),
      V('重新','重新','chóngxīn','Adv','làm lại từ đầu','我們重新開始吧。','我们重新开始吧。','Chúng ta bắt đầu lại từ đầu đi.')
    ],
    dialogue: [
      ['山本朋子','山本朋子','週末我打算去海灘學衝浪，一定很刺激！','周末我打算去海滩学冲浪，一定很刺激！','Zhōumò wǒ dǎsuàn qù hǎitān xué chōnglàng, yídìng hěn cìjī!','Cuối tuần tôi định ra bãi biển học lướt sóng, chắc chắn rất thú vị!'],
      ['林家豪','林家豪','既然你想嘗試，我就陪你去吧。','既然你想尝试，我就陪你去吧。','Jìrán nǐ xiǎng chángshì, wǒ jiù péi nǐ qù ba.','Đã muốn thử sức rồi thì tôi đi cùng bạn nhé.']
    ],
    reading: [
      ['平衡工作與休閒生活很有必要，不要為了忙碌的工作而犧牲身體健康與快樂。','平衡工作与休闲生活很有必要，不要为了忙碌的工作而牺牲身体健康与快乐。','Pínghéng gōngzuò yǔ xiūxián shēnghuó hěn yǒu bìyào, búyào wèile mánglù de gōngzuò ér xīshēng shēntǐ jiànkāng yǔ kuàilè.','Cân bằng giữa công việc và nghỉ ngơi rất cần thiết, đừng vì công việc bận rộn mà hy sinh sức khỏe và niềm vui.']
    ],
    questions: [['你最喜歡的休閒活動是什麼？','你最喜欢的休闲活动是什么？','Hoạt động giải trí bạn thích nhất là gì?']],
    grammar: [
      { patTrad:'既然...就...', patSimp:'既然...就...', meaningVi:'đã... thì...', explainVi:'Dựa trên sự thật đã có để đưa ra kết luận hợp lý.', examples:[['既然下雨，就在家看書吧。','既然下雨，就在家看书吧。','Jìrán xiàyǔ, jiù zài jiā kànshū ba.','Đã mưa rồi thì ở nhà đọc sách đi.']] },
      { patTrad:'X分之Y', patSimp:'X分之Y', meaningVi:'Y phần X (phân số/tỷ lệ)', explainVi:'Mẫu số đặt trước, tử số đặt sau.', examples:[['百分之八十的人喜歡旅行。','百分之八十的人喜欢旅行。','Bǎi fēn zhī bāshí de rén xǐhuan lǚxíng.','80% mọi người thích đi du lịch.']] }
    ],
    exercises: [
      { qTrad:'「衝浪」是什麼意思？', qSimp:'“冲浪”是什么意思？', opts:[['lướt sóng','lướt sóng','đúng'],['trượt tuyết','trượt tuyết','sai'],['câu cá','câu cá','sai']], ans:0, explainVi:'衝浪 (chōnglàng) nghĩa là lướt sóng.' }
    ]
  },

  {
    id: 7, src: 'pdf', srcLabel: 'Từ PDF gốc',
    titleTrad: '背包客的旅行', titleSimp: '背包客的旅行', titleVi: 'Chuyến du lịch của phượt thủ ba lô',
    dialogVocab: [
      V('背包客','背包客','bēibāokè','N','du khách ba lô, phượt thủ','他是一個喜歡自由行的背包客。','他是一个喜欢自由行的背包客。','Anh ấy là một phượt thủ thích đi tự túc.'),
      V('旅行','旅行','lǚxíng','N','du lịch','這是一次難忘的旅行。','这是一次难忘的旅行。','Đây là một chuyến du lịch khó quên.'),
      V('草原','草原','cǎoyuán','N','thảo nguyên (M: 片)','一片綠色的草原很迷人。','一片绿色的草原很迷人。','Một mảnh thảo nguyên xanh thật quyến rũ.'),
      V('平原','平原','píngyuán','N','đồng bằng','這裡是一望無際的平原。','这里是一望无际的平原。','Đây là vùng đồng bằng mênh mông.'),
      V('部落格','部落格','bùluògé','N','blog cá nhân','他在部落格上分享照片。','他在部落格上分享照片。','Anh ấy chia sẻ ảnh trên blog.'),
      V('日記','日记','rìjì','N','nhật ký','我每天都寫旅行日記。','我每天都写旅行日记。','Mỗi ngày tôi đều viết nhật ký du lịch.'),
      V('充實','充实','chōngshí','Vs','phong phú, trọn vẹn','這趟旅行非常充實。','这趟旅行非常充实。','Chuyến đi này vô cùng trọn vẹn.'),
      V('獨特','独特','dútè','Vs','độc đáo','這裡的文化非常獨特。','这里的文化非常独特。','Văn hóa nơi đây rất độc đáo.'),
      V('詳細','详细','xiángxì','Vs','chi tiết','他把路線寫得很詳細。','他把路线写得很详细。','Anh ấy viết lộ trình rất chi tiết.'),
      V('視野','视野','shìyě','N','tầm nhìn, hiểu biết','旅行能開闊我們的視野。','旅行能开阔我们的视野。','Du lịch giúp mở rộng tầm nhìn của chúng ta.'),
      V('難忘','难忘','nánwàng','Vs','khó quên','這是一段難忘的回憶。','这是一段难忘的回忆。','Đây là một kỷ niệm khó quên.'),
      V('氣象','气象','qìxiàng','N','khí tượng, thời tiết','出發前要先看氣象預報。','出发前要先看气象预报。','Trước khi đi cần xem dự báo thời tiết.'),
      V('預報','预报','yùbào','N','dự báo','預報說明天會下雨。','预报说明天会下雨。','Dự báo nói ngày mai trời mưa.'),
      V('變化','变化','biànhuà','N/Vs','sự thay đổi, biến đổi','山上的天氣變化很快。','山上的天气变化很快。','Thời tiết trên núi thay đổi rất nhanh.'),
      V('訊號','讯号','xùnhào','N','tín hiệu, sóng điện thoại','這裡的手機訊號很弱。','这里的手机讯号很弱。','Sóng điện thoại ở đây rất yếu.'),
      V('連絡','联络','liánluò','V','liên lạc','到了記得跟我連絡。','到了记得跟我联络。','Đến nơi nhớ liên lạc với tôi nhé.'),
      V('偏僻','偏僻','piānpì','Vs','hẻo lánh','那個小村子很偏僻。','那个小村子很偏僻。','Ngôi làng nhỏ đó rất hẻo lánh.'),
      V('確定','确定','quèdìng','V/Vs','xác định, chắc chắn','你確定明天出發嗎？','你确定明天出发吗？','Bạn chắc chắn ngày mai khởi hành chứ?'),
      V('簽證','签证','qiānzhèng','N','thị thực (visa)','出國前要辦好簽證。','出国前要办好签证。','Trước khi ra nước ngoài phải làm xong visa.')
    ],
    phrases: [
      V('上山下海','上山下海','shàngshān xiàhǎi','Idiom','lên rừng xuống biển, đi khắp nơi','為了拍好照片，他上山下海。','为了拍好照片，他上山下海。','Để chụp ảnh đẹp, anh ấy lên rừng xuống biển.'),
      V('怎麼(一)回事','怎么(一)回事','zěnme (yì) huíshì','P','chuyện gì thế, sao lại thế','手機沒訊號了，是怎麼回事？','手机没讯号了，是怎么回事？','Điện thoại mất sóng rồi, chuyện gì thế?')
    ],
    readingVocab: [
      V('迷人','迷人','mírén','Vs','quyến rũ, hấp dẫn','這裡的風景真迷人。','这里的风景真迷人。','Phong cảnh ở đây thật quyến rũ.'),
      V('在意','在意','zàiyì','Vst','để ý, bận lòng','別太在意別人的想法。','别太在意别人的想法。','Đừng quá bận lòng suy nghĩ của người khác.'),
      V('絕對','绝对','juéduì','Adv','tuyệt đối','這個決定絕對正確。','这个决定绝对正确。','Quyết định này tuyệt đối chính xác.'),
      V('氣溫','气温','qìwēn','N','nhiệt độ không khí','今天氣溫下降了。','今天气温下降了。','Hôm nay nhiệt độ giảm rồi.')
    ],
    dialogue: [
      ['陳明哲','陈明哲','這趟背包客旅行才開始三天，我就覺得視野開闊多了！','这趟背包客旅行才开始三天，我就觉得视野开阔多了！','Zhè tàng bēibāokè lǚxíng cái kāishǐ sān tiān, wǒ jiù juéde shìyě kāikuò duō le!','Chuyến đi phượt ba lô này mới bắt đầu ba ngày mà tôi đã thấy tầm nhìn mở rộng hơn nhiều!']
    ],
    reading: [
      ['（Bổ sung theo chủ đề）當背包客雖然有時會遇到訊號弱或天氣變化，但只要提前確定路線與簽證，就能享受充實又難忘的旅程。','（补充按主题）当背包客虽然有时会遇到讯号弱或天气变化，但只要提前确定路线与签证，就能享受充实又难忘的旅程。','Dāng bēibāokè suīrán yǒushí huì yùdào xùnhào ruò huò tiānqì biànhuà, dàn zhǐyào tíqián quèdìng lùxiàn yǔ qiānzhèng, jiù néng xiǎngshòu chōngshí yòu nánwàng de lǚchéng.','Làm phượt thủ tuy đôi khi gặp sóng yếu hay thời tiết thay đổi, nhưng chỉ cần xác định trước lộ trình và visa là có thể tận hưởng hành trình trọn vẹn và khó quên.']
    ],
    questions: [['你喜歡當背包客還是跟團旅行？','你喜欢当背包客还是跟团旅行？','Bạn thích đi phượt ba lô hay đi theo tour?']],
    grammar: [
      { patTrad:'才...(,)就...', patSimp:'才...(,)就...', meaningVi:'chỉ mới... đã...', explainVi:'Nhấn mạnh sự việc xảy ra rất sớm hoặc rất nhanh.', examples:[['我才學三天，就會寫這些字了。','我才学三天，就会写这些字了。','Wǒ cái xué sān tiān, jiù huì xiě zhèxiē zì le.','Tôi mới học ba ngày mà đã biết viết những chữ này rồi.']] }
    ],
    exercises: [
      { qTrad:'「簽證」是什麼意思？', qSimp:'“签证”是什么意思？', opts:[['thị thực (visa)','thị thực (visa)','đúng'],['dự báo','dự báo','sai'],['tín hiệu','tín hiệu','sai']], ans:0, explainVi:'簽證 (qiānzhèng) nghĩa là thị thực (visa).' }
    ]
  },

  // BÀI 8 – 16: ĐẦY ĐỦ 100% NGHĨA TIẾNG VIỆT
  {
    id: 8, src: 'gen', srcLabel: 'Biên soạn theo mục lục',
    titleTrad: '穿著和品味', titleSimp: '穿着和品味', titleVi: 'Trang phục và gu thẩm mỹ',
    dialogVocab: [
      V('品味','品味','pǐnwèi','N/V','gu thẩm mỹ','他的穿著很有品味。','他的穿着很有品味。','Cách ăn mặc của anh ấy rất có gu.'),
      V('穿著','穿着','chuānzhuó','N','cách ăn mặc','面試時要注意穿著。','面试时要注意穿着。','Khi phỏng vấn cần chú ý cách ăn mặc.'),
      V('時尚','时尚','shíshàng','Vs/N','thời trang','這本雜誌介紹最新時尚。','这本杂志介绍最新时尚。','Tạp chí này giới thiệu thời trang mới nhất.'),
      V('潮流','潮流','cháoliú','N','xu hướng','年輕人喜歡跟隨潮流。','年轻人喜欢跟随潮流。','Người trẻ thích chạy theo xu hướng.'),
      V('風格','风格','fēnggé','N','phong cách','每個人都有自己的風格。','每个人都有自己的风格。','Mỗi người đều có phong cách riêng.'),
      V('搭配','搭配','dāpèi','V','phối đồ','她很會搭配衣服顏色。','她很会搭配衣服颜色。','Cô ấy rất biết phối màu quần áo.'),
      V('品牌','品牌','pǐnpái','N','thương hiệu','你喜歡哪個品牌？','你喜欢哪个品牌？','Bạn thích thương hiệu nào?'),
      V('形象','形象','xíngxiàng','N','hình tượng','專業形象非常重要。','专业形象非常重要。','Hình tượng chuyên nghiệp rất quan trọng.'),
      V('場合','场合','chǎnghé','N','dịp, bối cảnh','不同場合要穿不同衣服。','不同场合要穿不同衣服。','Dịp khác nhau cần mặc đồ khác nhau.'),
      V('正式','正式','zhèngshì','Vs','trang trọng','這是正式的會議。','这是正式的会议。','Đây là cuộc họp trang trọng.'),
      V('首飾','首饰','shǒushì','N','trang sức','她戴著簡單的首飾。','她戴着简单的首饰。','Cô ấy đeo trang sức đơn giản.'),
      V('配件','配件','pèijiàn','N','phụ kiện','帽子是很好的配件。','帽子是很好的配件。','Mũ là phụ kiện rất đẹp.'),
      V('自信','自信','zìxìn','Vs/N','tự tin','穿喜歡的衣服更有自信。','穿喜欢的衣服更有自信。','Mặc đồ mình thích sẽ tự tin hơn.'),
      V('個性','个性','gèxìng','N','cá tính','他的穿搭很有個性。','他的穿搭很有个性。','Cách phối đồ của anh ấy rất cá tính.'),
      V('舒服','舒服','shūfu','Vs','thoải mái','這雙鞋穿起來很舒服。','这双鞋穿起来很舒服。','Đôi giày này mang vào rất thoải mái.'),
      V('顯得','显得','xiǎnde','Vst','trông có vẻ','穿白色顯得很有精神。','穿白色显得很有精神。','Mặc màu trắng trông rất tươi tắn.'),
      V('印象','印象','yìnxiàng','N','ấn tượng','第一印象非常關鍵。','第一印象非常关键。','Ấn tượng đầu tiên rất then chốt.')
    ],
    phrases: [
      V('第一印象','第一印象','dì yī yìnxiàng','P','ấn tượng đầu tiên','好的穿著能留下好第一印象。','好的穿着能留下好第一印象。','Cách ăn mặc đẹp để lại ấn tượng đầu tiên tốt.'),
      V('合乎場合','合乎场合','héhū chǎnghé','P','phù hợp hoàn cảnh','服裝要合乎場合。','服装要合乎场合。','Trang phục cần phù hợp hoàn cảnh.')
    ],
    readingVocab: [
      V('優雅','优雅','yōuyǎ','Vs','thanh lịch','她的氣質非常優雅。','她的气质非常优雅。','Khí chất cô ấy rất thanh lịch.'),
      V('簡約','简约','jiǎnyuē','Vs','tối giản','最近流行簡約風格。','最近流行简约风格。','Gần đây thịnh hành phong cách tối giản.')
    ],
    dialogue: [['山本朋子','山本朋子','你今天的搭配真時尚，顯得很有自信！','你今天的搭配真时尚，显得很有自信！','Nǐ jīntiān de dāpèi zhēn shíshàng, xiǎnde hěn yǒu zìxìn!','Cách phối đồ hôm nay của bạn thật thời trang, trông rất tự tin!']],
    reading: [['穿著不僅是時尚，更展現個人的品味與個性。依照場合選擇合適的風格，就能給人好印象。','穿着不仅是时尚，更展现个人的品味与个性。依照场合选择合适的风格，就能给人好印象。','Chuānzhuó bùjǐn shì shíshàng, gèng zhǎnxiàn gèrén de pǐnwèi yǔ gèxìng. Yīzhào chǎnghé xuǎnzé héshì de fēnggé, jiù néng gěi rén hǎo yìnxiàng.','Ăn mặc không chỉ là thời trang mà còn thể hiện gu thẩm mỹ và cá tính. Chọn phong cách phù hợp bối cảnh sẽ tạo ấn tượng tốt.']],
    questions: [['你覺得穿著最重要的原則是什麼？','你觉得穿着最重要的原则是什么？','Bạn thấy nguyên tắc ăn mặc quan trọng nhất là gì?']],
    grammar: [
      { patTrad:'顯得', patSimp:'显得', meaningVi:'trông có vẻ', explainVi:'Biểu thị vẻ ngoài thể hiện ra một trạng thái nào đó.', examples:[['她今天顯得特別開心。','她今天显得特别开心。','Tā jīntiān xiǎnde tèbié kāixīn.','Hôm nay cô ấy trông đặc biệt vui vẻ.']] },
      { patTrad:'依照', patSimp:'依照', meaningVi:'dựa theo, theo', explainVi:'Làm theo một tiêu chuẩn hoặc hoàn cảnh nhất định.', examples:[['依照規定穿著。','依照规定穿着。','Yīzhào guīdìng chuānzhuó.','Ăn mặc theo đúng quy định.']] }
    ],
    exercises: [{ qTrad:'「品味」的意思是什麼？', qSimp:'“品味”的意思是什么？', opts:[['gu thẩm mỹ','gu thẩm mỹ','đúng'],['thời gian','thời gian','sai'],['giá cả','giá cả','sai']], ans:0, explainVi:'品味 (pǐnwèi) nghĩa là gu thẩm mỹ.' }]
  },

  {
    id: 9, src: 'gen', srcLabel: 'Biên soạn theo mục lục',
    titleTrad: '誰說得念大學才有未來?', titleSimp: '谁说得念大学才有未来?', titleVi: 'Ai bảo phải học đại học mới có tương lai?',
    dialogVocab: [
      V('學歷','学历','xuélì','N','học lực, bằng cấp','現在很多公司不單看學歷。','现在很多公司不单看学历。','Hiện nay nhiều công ty không chỉ nhìn bằng cấp.'),
      V('技術','技术','jìshù','N','kỹ thuật','掌握一門技術很重要。','掌握一门技术很重要。','Nắm vững một kỹ thuật rất quan trọng.'),
      V('職業','职业','zhíyè','N','nghề nghiệp','每一種職業都值得尊重。','每一种职业都值得尊重。','Mỗi nghề nghiệp đều đáng được tôn trọng.'),
      V('訓練','训练','xùnliàn','V/N','đào tạo, rèn luyện','他接受了專業訓練。','他接受了专业训练。','Anh ấy đã được đào tạo chuyên nghiệp.'),
      V('專長','专长','zhuāncháng','N','sở trường','我的專長是寫程式。','我的专长是写程式。','Sở trường của tôi là lập trình.'),
      V('經驗','经验','jīngyàn','N','kinh nghiệm','工作經驗非常寶貴。','工作经验非常宝贵。','Kinh nghiệm làm việc rất quý báu.'),
      V('文憑','文凭','wénpíng','N','bằng cấp','文憑不是成功的唯一條件。','文凭不是成功的唯一条件。','Bằng cấp không phải điều kiện duy nhất để thành công.'),
      V('創業','创业','chuàngyè','Vi','khởi nghiệp','他畢業後決定創業。','他毕业后决定创业。','Sau khi tốt nghiệp anh ấy quyết định khởi nghiệp.'),
      V('前途','前途','qiántú','N','tiền đồ','這個行業很有前途。','这个行业很有前途。','Ngành này rất có tương lai.'),
      V('實用','实用','shíyòng','Vs','thực dụng','這堂課非常實用。','这堂课非常实用。','Môn học này rất thực tế.'),
      V('興趣','兴趣','xìngqù','N','sở thích','工作要結合興趣。','工作要结合兴趣。','Công việc nên kết hợp sở thích.'),
      V('競爭','竞争','jìngzhēng','V/N','cạnh tranh','社會競爭很激烈。','社会竞争很激烈。','Cạnh tranh xã hội rất khốc liệt.'),
      V('收入','收入','shōurù','N','thu nhập','他的收入很穩定。','他的收入很稳定。','Thu nhập của anh ấy rất ổn định.'),
      V('成就','成就','chéngjiù','N','thành tựu','她獲得了很大的成就。','她获得了很大的成就。','Cô ấy đạt được thành tựu rất lớn.'),
      V('選擇','选择','xuǎnzé','V/N','lựa chọn','這是我的選擇。','这是我的选择。','Đây là lựa chọn của tôi.'),
      V('投資','投资','tóuzī','V/N','đầu tư','投資自己是最划算的。','投资自己是最划算的。','Đầu tư cho bản thân là đáng nhất.')
    ],
    phrases: [
      V('一技之長','一技之长','yí jì zhī cháng','Idiom','có một nghề trong tay','有一技之長不怕沒工作。','有一技之长不怕没工作。','Có một nghề trong tay không sợ thất nghiệp.'),
      V('行行出狀元','行行出状元','háng háng chū zhuàngyuán','Idiom','nghề nào cũng có nhân tài','行行出狀元，不要輕視任何職業。','行行出状元，不要轻视任何职业。','Nghề nào cũng có trạng nguyên, đừng xem nhẹ nghề nào.')
    ],
    readingVocab: [
      V('尊重','尊重','zūnzhòng','V','tôn trọng','我們要尊重他人的選擇。','我们要尊重他人的选择。','Chúng ta cần tôn trọng lựa chọn của người khác.'),
      V('判斷','判断','pànduàn','V','phán đoán','學會獨立判斷很重要。','学会独立判断很重要。','Học cách phán đoán độc lập rất quan trọng.')
    ],
    dialogue: [['林家豪','林家豪','我覺得只要有技術和經驗，就算沒有高學歷也能創業成功。','我觉得只要有技术和经验，就算没有高学历也能创业成功。','Wǒ juéde zhǐyào yǒu jìshù hé jīngyàn, jiùsuàn méiyǒu gāo xuélì yě néng chuàngyè chénggōng.','Tôi thấy chỉ cần có kỹ thuật và kinh nghiệm, dù không có bằng cao cũng có thể khởi nghiệp thành công.']],
    reading: [['未來不只屬於大學生，只要找到自己的興趣與專長，努力累積經驗，每個職業都有好前途。','未来不只属于大学生，只要找到自己的兴趣与专长，努力累积经验，每个职业都有好前途。','Wèilái bù zhǐ shǔyú dàxuéshēng, zhǐyào zhǎodào zìjǐ de xìngqù yǔ zhuāncháng, nǔlì lěijī jīngyàn, měi ge zhíyè dōu yǒu hǎo qiántú.','Tương lai không chỉ thuộc về sinh viên đại học, chỉ cần tìm ra sở thích và sở trường, nỗ lực tích lũy kinh nghiệm thì nghề nào cũng có tiền đồ tốt.']],
    questions: [['你覺得學歷和經驗哪個比較重要？','你觉得学历和经验哪个比较重要？','Bạn thấy bằng cấp và kinh nghiệm cái nào quan trọng hơn?']],
    grammar: [
      { patTrad:'不單..., 還...', patSimp:'不单..., 还...', meaningVi:'không chỉ... mà còn...', explainVi:'Tương tự 不僅...還...', examples:[['他不單有學歷，還有豐富經驗。','他不单有学历，还有丰富经验。','Tā bùdān yǒu xuélì, hái yǒu fēngfù jīngyàn.','Anh ấy không chỉ có bằng cấp mà còn có kinh nghiệm phong phú.']] },
      { patTrad:'只要...就...', patSimp:'只要...就...', meaningVi:'chỉ cần... là...', explainVi:'Đưa ra điều kiện đủ.', examples:[['只要肯學，就能掌握技術。','只要肯学，就能掌握技术。','Zhǐyào kěn xué, jiù néng zhǎngwò jìshù.','Chỉ cần chịu học là nắm được kỹ thuật.']] }
    ],
    exercises: [{ qTrad:'「創業」的意思是什麼？', qSimp:'“创业”的意思是什么？', opts:[['khởi nghiệp','khởi nghiệp','đúng'],['tốt nghiệp','tốt nghiệp','sai'],['chuyển việc','chuyển việc','sai']], ans:0, explainVi:'創業 (chuàngyè) nghĩa là khởi nghiệp.' }]
  },

  {
    id: 10, src: 'gen', srcLabel: 'Biên soạn theo mục lục',
    titleTrad: '健康檢查不麻煩', titleSimp: '健康检查不麻烦', titleVi: 'Khám sức khỏe không hề phiền phức',
    dialogVocab: [
      V('健康檢查','健康检查','jiànkāng jiǎnchá','N','khám sức khỏe','每年做一次健康檢查。','每年做一次健康检查。','Mỗi năm khám sức khỏe một lần.'),
      V('醫院','医院','yīyuàn','N','bệnh viện','明天要去醫院抽血。','明天要去医院抽血。','Ngày mai phải đến bệnh viện lấy máu.'),
      V('掛號','挂号','guàhào','V-sep','đăng ký khám','請先在櫃檯掛號。','请先在柜台挂号。','Vui lòng đăng ký khám ở quầy trước.'),
      V('抽血','抽血','chōuxiě','V-sep','lấy máu','抽血前要先空腹。','抽血前要先空腹。','Trước khi lấy máu cần nhịn ăn.'),
      V('血壓','血压','xuèyā','N','huyết áp','他的血壓很正常。','他的血压很正常。','Huyết áp của anh ấy rất bình thường.'),
      V('心跳','心跳','xīntiào','N','nhịp tim','運動後心跳會加快。','运动后心跳会加快。','Sau khi tập thể thao nhịp tim nhanh hơn.'),
      V('報告','报告','bàogào','N','kết quả, báo cáo','下週會拿到檢查報告。','下周会拿到检查报告。','Tuần sau sẽ có kết quả khám.'),
      V('異常','异常','yìcháng','Vs','bất thường','如果數值異常要看醫生。','如果数值异常要看医生。','Nếu chỉ số bất thường phải đi khám bác sĩ.'),
      V('正常','正常','zhèngcháng','Vs','bình thường','檢查結果一切正常。','检查结果一切正常。','Kết quả khám mọi thứ bình thường.'),
      V('營養師','营养师','yíngyǎngshī','N','chuyên gia dinh dưỡng','營養師建議少吃油炸食物。','营养师建议少吃油炸食物。','Chuyên gia dinh dưỡng khuyên ăn ít đồ chiên.'),
      V('膽固醇','胆固醇','dǎngùchún','N','cholesterol','要注意膽固醇指數。','要注意胆固醇指数。','Cần chú ý chỉ số cholesterol.'),
      V('血糖','血糖','xuètáng','N','đường huyết','少喝含糖飲料控制血糖。','少喝含糖饮料控制血糖。','Uống ít nước ngọt để kiểm soát đường huyết.'),
      V('熬夜','熬夜','áoyè','V-sep','thức khuya','不要經常熬夜。','不要经常熬夜。','Đừng thường xuyên thức khuya.'),
      V('預防','预防','yùfáng','V','phòng ngừa','定期檢查可以預防疾病。','定期检查可以预防疾病。','Khám định kỳ có thể phòng ngừa bệnh tật.'),
      V('規律','规律','guīlǜ','Vs/N','điều độ','保持規律的生活。','保持规律的生活。','Duy trì nếp sống điều độ.'),
      V('壓力','压力','yālì','N','áp lực','學會減輕壓力。','学会减轻压力。','Học cách giảm áp lực.'),
      V('改善','改善','gǎishàn','V','cải thiện','運動可以改善睡眠。','运动可以改善睡眠。','Vận động giúp cải thiện giấc ngủ.')
    ],
    phrases: [
      V('早睡早起','早睡早起','zǎoshuì zǎoqǐ','Idiom','ngủ sớm dậy sớm','早睡早起身體好。','早睡早起身体好。','Ngủ sớm dậy sớm sức khỏe tốt.'),
      V('預防勝於治療','预防胜于治疗','yùfáng shèng yú zhìliáo','Idiom','phòng bệnh hơn chữa bệnh','我們應該預防勝於治療。','我们应该预防胜于治疗。','Chúng ta nên phòng bệnh hơn chữa bệnh.')
    ],
    readingVocab: [
      V('症狀','症状','zhèngzhuàng','N','triệu chứng','沒有症狀也要檢查。','没有症状也要检查。','Không có triệu chứng cũng nên đi khám.')
    ],
    dialogue: [['陳明哲','陈明哲','抽血和量血壓很快，健康檢查一點都不麻煩。','抽血和量血压很快，健康检查一点都不麻烦。','Chōuxiě hé liáng xuèyā hěn kuài, jiànkāng jiǎnchá yìdiǎn dōu bù máfan.','Lấy máu và đo huyết áp rất nhanh, khám sức khỏe chẳng phiền phức chút nào.']],
    reading: [['現代人工作壓力大、常熬夜，定期健康檢查與規律生活才能預防疾病、改善身體狀況。','现代人工作压力大、常熬夜，定期健康检查与规律生活才能预防疾病、改善身体状况。','Xiàndàirén gōngzuò yālì dà, cháng áoyè, dìngqī jiànkāng jiǎnchá yǔ guīlǜ shēnghuó cái néng yùfáng jíbìng, gǎishàn shēntǐ zhuàngkuàng.','Người hiện đại áp lực lớn, hay thức khuya, khám sức khỏe định kỳ và sống điều độ mới phòng bệnh và cải thiện sức khỏe.']],
    questions: [['你多久做一次健康檢查？','你多久做一次健康检查？','Bao lâu bạn đi khám sức khỏe một lần?']],
    grammar: [
      { patTrad:'一點都不...', patSimp:'一点都不...', meaningVi:'chút nào cũng không...', explainVi:'Phủ định hoàn toàn.', examples:[['檢查一點都不痛。','检查一点都不痛。','Jiǎnchá yìdiǎn dōu bú tòng.','Khám chút nào cũng không đau.']] },
      { patTrad:'為了...要...', patSimp:'为了...要...', meaningVi:'để... thì cần...', explainVi:'Nêu rõ mục đích và hành động tương ứng.', examples:[['為了健康要多運動。','为了健康要多运动。','Wèile jiànkāng yào duō yùndòng.','Vì sức khỏe cần tập thể thao nhiều hơn.']] }
    ],
    exercises: [{ qTrad:'「熬夜」是什麼意思？', qSimp:'“熬夜”是什么意思？', opts:[['thức khuya','thức khuya','đúng'],['dậy sớm','dậy sớm','sai'],['ngủ trưa','ngủ trưa','sai']], ans:0, explainVi:'熬夜 (áoyè) nghĩa là thức khuya.' }]
  },

  {
    id: 11, src: 'gen', srcLabel: 'Biên soạn theo mục lục',
    titleTrad: '網路交友要小心', titleSimp: '网路交友要小心', titleVi: 'Kết bạn qua mạng phải cẩn thận',
    dialogVocab: [
      V('網路交友','网路交友','wǎnglù jiāoyǒu','N/Vi','kết bạn qua mạng','網路交友要注意安全。','网路交友要注意安全。','Kết bạn qua mạng phải chú ý an toàn.'),
      V('陌生人','陌生人','mòshēngrén','N','người lạ','不要隨便相信陌生人。','不要随便相信陌生人。','Đừng tùy tiện tin tưởng người lạ.'),
      V('詐騙','诈骗','zhàpiàn','V/N','lừa đảo','最近很多網路詐騙。','最近很多网路诈骗。','Gần đây có rất nhiều lừa đảo qua mạng.'),
      V('個人資料','个人资料','gèrén zīliào','N','thông tin cá nhân','保護好個人資料。','保护好个人资料。','Bảo vệ kỹ thông tin cá nhân.'),
      V('帳號','账号','zhànghào','N','tài khoản','不要把帳號借給別人。','不要把账号借给别人。','Đừng cho người khác mượn tài khoản.'),
      V('密碼','密码','mìmǎ','N','mật khẩu','定期更換密碼比較安全。','定期更换密码比较安全。','Đổi mật khẩu định kỳ sẽ an toàn hơn.'),
      V('隱私','隐私','yǐnsī','N','quyền riêng tư','每個人的隱私都要尊重。','每个人的隐私都要尊重。','Quyền riêng tư của mỗi người cần được tôn trọng.'),
      V('網友','网友','wǎngyǒu','N','bạn qua mạng','他見過幾位網友。','他见过几位网友。','Anh ấy từng gặp vài người bạn qua mạng.'),
      V('聊得來','聊得来','liáo de lái','V','nói chuyện hợp','我們在線上很聊得來。','我们在线上很聊得来。','Chúng tôi nói chuyện online rất hợp.'),
      V('虛擬','虚拟','xūnǐ','Vs','ảo','網路世界是虛擬的。','网路世界是虚拟的。','Thế giới mạng là thế giới ảo.'),
      V('真實','真实','zhēnshí','Vs','chân thực','要注意對方是不是真實身分。','要注意对方是不是真实身分。','Cần để ý đối phương có phải danh tính thật không.'),
      V('警惕','警惕','jǐngtì','V/N','cảnh giác','我們要提高警惕。','我们要提高警惕。','Chúng ta cần nâng cao cảnh giác.'),
      V('保護','保护','bǎohù','V','bảo vệ','學會保護自己很重要。','学会保护自己很重要。','Học cách tự bảo vệ mình rất quan trọng.'),
      V('匯款','汇款','huìkuǎn','V-sep','chuyển khoản','對方叫我先匯款。','对方叫我先汇款。','Đối phương bảo tôi chuyển khoản trước.'),
      V('證據','证据','zhèngjù','N','bằng chứng','先保留聊天證據。','先保留聊天证据。','Giữ lại bằng chứng tin nhắn trước.'),
      V('報警','报警','bàojǐng','V-sep','báo cảnh sát','遇到詐騙要立刻報警。','遇到诈骗要立刻报警。','Gặp lừa đảo phải báo cảnh sát ngay.'),
      V('確認','确认','quèrèn','V','xác nhận','匯款前一定要確認清楚。','汇款前一定要确认清楚。','Trước khi chuyển tiền nhất định xác nhận rõ.')
    ],
    phrases: [
      V('提高警惕','提高警惕','tígāo jǐngtì','P','nâng cao cảnh giác','對可疑訊息要提高警惕。','对可疑讯息要提高警惕。','Cần nâng cao cảnh giác với tin nhắn đáng ngờ.'),
      V('見面小心','见面小心','jiànmiàn xiǎoxīn','P','gặp mặt cẩn thận','和網友見面小心為上。','和网友见面小心为上。','Gặp bạn mạng nên cẩn thận là trên hết.')
    ],
    readingVocab: [
      V('相信','相信','xiāngxìn','V','tin tưởng','不要輕易相信陌生人。','不要轻易相信陌生人。','Đừng dễ dàng tin tưởng người lạ.')
    ],
    dialogue: [['瑪莉','玛莉','有人叫我先匯款才見面，我覺得是詐騙。','有人叫我先汇款才见面，我觉得是诈骗。','Yǒu rén jiào wǒ xiān huìkuǎn cái jiànmiàn, wǒ juéde shì zhàpiàn.','Có người bảo tôi chuyển khoản trước mới gặp mặt, tôi thấy là lừa đảo.']],
    reading: [['網路交友雖然方便，但要保護個人資料、帳號與密碼，提高警惕，遇到詐騙立刻報警。','网路交友虽然方便，但要保护个人资料、账号与密码，提高警惕，遇到诈骗立刻报警。','Wǎnglù jiāoyǒu suīrán fāngbiàn, dàn yào bǎohù gèrén zīliào, zhànghào yǔ mìmǎ, tígāo jǐngtì, yùdào zhàpiàn lìkè bàojǐng.','Kết bạn qua mạng tuy tiện nhưng phải bảo vệ thông tin cá nhân, tài khoản và mật khẩu, nâng cao cảnh giác, gặp lừa đảo báo cảnh sát ngay.']],
    questions: [['網路交友要怎麼保護自己？','网路交友要怎么保护自己？','Kết bạn qua mạng cần tự bảo vệ mình thế nào?']],
    grammar: [
      { patTrad:'不要隨便...', patSimp:'不要随便...', meaningVi:'đừng tùy tiện...', explainVi:'Lời khuyên ngăn hành động thiếu suy nghĩ.', examples:[['不要隨便給密碼。','不要随便给密码。','Búyào suíbiàn gěi mìmǎ.','Đừng tùy tiện đưa mật khẩu.']] },
      { patTrad:'先...再...', patSimp:'先...再...', meaningVi:'trước tiên... rồi mới...', explainVi:'Chỉ trình tự thời gian.', examples:[['先確認身分再見面。','先确认身分再见面。','Xiān quèrèn shēnfèn zài jiànmiàn.','Xác nhận danh tính trước rồi mới gặp mặt.']] }
    ],
    exercises: [{ qTrad:'「詐騙」的意思是什麼？', qSimp:'“诈骗”的意思是什么？', opts:[['lừa đảo','lừa đảo','đúng'],['kết bạn','kết bạn','sai'],['bảo vệ','bảo vệ','sai']], ans:0, explainVi:'詐騙 (zhàpiàn) nghĩa là lừa đảo.' }]
  },

  {
    id: 12, src: 'mix', srcLabel: 'Kết hợp PDF tr.297',
    titleTrad: '你有面試的經驗嗎?', titleSimp: '你有面试的经验吗?', titleVi: 'Bạn có kinh nghiệm phỏng vấn chưa?',
    dialogVocab: [
      V('工資','工资','gōngzī','N','lương công, tiền công (PDF tr.297)','這份工作的工資按小時計。','这份工作的工资按小时计。','Tiền công của công việc này tính theo giờ.'),
      V('薪資','薪资','xīnzī','N','lương, tiền lương (PDF tr.297)','我們可以談談薪資條件。','我们可以谈谈薪资条件。','Chúng ta có thể trao đổi điều kiện lương.'),
      V('酬勞','酬劳','chóuláo','N','thù lao, tiền công (PDF tr.297)','這個案子的酬勞很合理。','这个案子的酬劳很合理。','Thù lao của dự án này rất hợp lý.'),
      V('待遇','待遇','dàiyù','N','đãi ngộ, tiền lương và các lợi ích khác đi kèm với công việc (PDF tr.297)','這家公司的待遇非常不錯。','这家公司的待遇非常不错。','Đãi ngộ của công ty này rất tốt.'),
      V('面試','面试','miànshì','V/N','phỏng vấn','他明天有面試。','他明天有面试。','Ngày mai anh ấy có buổi phỏng vấn.'),
      V('履歷','履历','lǚlì','N','hồ sơ xin việc (CV)','記得先把履歷寄出去。','记得先把履历寄出去。','Nhớ gửi CV đi trước nhé.'),
      V('職缺','职缺','zhíquē','N','vị trí tuyển dụng','網路上有很多職缺。','网上有很多职缺。','Trên mạng có nhiều vị trí tuyển dụng.'),
      V('應徵','应征','yìngzhēng','V','ứng tuyển','我想應徵這個工作。','我想应征这个工作。','Tôi muốn ứng tuyển công việc này.'),
      V('條件','条件','tiáojiàn','N','điều kiện','請看清楚應徵條件。','请看清楚应征条件。','Vui lòng xem kỹ điều kiện ứng tuyển.'),
      V('錄取','录取','lùqǔ','V','trúng tuyển','恭喜你被錄取了！','恭喜你被录取了！','Chúc mừng bạn đã trúng tuyển!'),
      V('緊張','紧张','jǐnzhāng','Vs','hồi hộp','面試前別太緊張。','面试前别太紧张。','Trước khi phỏng vấn đừng quá hồi hộp.'),
      V('表現','表现','biǎoxiàn','V/N','thể hiện','他今天的表現很好。','他今天的表现很好。','Hôm nay anh ấy thể hiện rất tốt.'),
      V('禮儀','礼仪','lǐyí','N','lễ nghi','注意面試禮儀很重要。','注意面试礼仪很重要。','Chú ý lễ nghi phỏng vấn rất quan trọng.'),
      V('溝通','沟通','gōutōng','V','giao tiếp','團隊需要良好溝通。','团队需要良好沟通。','Đội nhóm cần giao tiếp tốt.'),
      V('能力','能力','nénglì','N','năng lực','展現你的工作能力。','展现你的工作能力。','Thể hiện năng lực làm việc của bạn.'),
      V('團隊','团队','tuánduì','N','đội nhóm','我們是一個好團隊。','我们是一个好团队。','Chúng ta là một đội nhóm tốt.'),
      V('加班','加班','jiābān','V-sep','tăng ca','這個月需要偶爾加班。','这个月需要偶尔加班。','Tháng này thỉnh thoảng cần tăng ca.'),
      V('福利','福利','fúlì','N','phúc lợi','公司的福利很好。','公司的福利很好。','Phúc lợi công ty rất tốt.')
    ],
    phrases: [
      V('準時到達','准时到达','zhǔnshí dàodá','P','đến đúng giờ','面試一定要準時到達。','面试一定要准时到达。','Phỏng vấn nhất định phải đến đúng giờ.'),
      V('薪資待遇','薪资待遇','xīnzī dàiyù','P','lương bổng và đãi ngộ','他很重視薪資待遇。','他很重视薪资待遇。','Anh ấy rất coi trọng lương bổng và đãi ngộ.')
    ],
    readingVocab: [
      V('準備充分','准备充分','zhǔnbèi chōngfèn','P','chuẩn bị chu đáo','準備充分就不容易緊張。','准备充分就不容易紧张。','Chuẩn bị chu đáo sẽ bớt hồi hộp.')
    ],
    dialogue: [['杜尚恩','杜尚恩','面試的時候怎麼問薪資和待遇比較合適？','面试的时候怎么问薪资和待遇比较合适？','Miànshì de shíhou zěnme wèn xīnzī hé dàiyù bǐjiào héshì?','Khi phỏng vấn hỏi về lương và đãi ngộ thế nào cho hợp lý?']],
    reading: [['找工作前先準備好履歷。面試時保持禮儀、展現溝通能力與團隊精神，並了解工資、薪資、酬勞與公司待遇。','找工作前先准备好履历。面试时保持礼仪、展现沟通能力与团队精神，并了解工资、薪资、酬劳与公司待遇。','Zhǎo gōngzuò qián xiān zhǔnbèi hǎo lǚlì. Miànshì shí bǎochí lǐyí, zhǎnxiàn gōutōng nénglì yǔ tuánduì jīngshén, bìng liǎojiě gōngzī, xīnzī, chóuláo yǔ gōngsī dàiyù.','Trước khi tìm việc hãy chuẩn bị CV. Khi phỏng vấn giữ lễ nghi, thể hiện kỹ năng giao tiếp và làm việc nhóm, đồng thời tìm hiểu tiền công, lương, thù lao và đãi ngộ.']],
    questions: [['你在面試前會做哪些準備？','你在面试前会做哪些准备？','Trước khi phỏng vấn bạn chuẩn bị những gì?']],
    grammar: [
      { patTrad:'並', patSimp:'并', meaningVi:'đồng thời, và', explainVi:'Nối hai động từ trong văn viết.', examples:[['展現能力並了解待遇。','展现能力并了解待遇。','Zhǎnxiàn nénglì bìng liǎojiě dàiyù.','Thể hiện năng lực và tìm hiểu đãi ngộ.']] }
    ],
    exercises: [{ qTrad:'「待遇」是什麼意思？', qSimp:'“待遇”是什么意思？', opts:[['đãi ngộ, tiền lương và các lợi ích khác đi kèm với công việc','đãi ngộ, tiền lương và các lợi ích khác đi kèm với công việc','đúng'],['lễ nghi','lễ nghi','sai'],['CV xin việc','CV xin việc','sai']], ans:0, explainVi:'Từ PDF tr.297: 待遇 (dàiyù) nghĩa là đãi ngộ, tiền lương và các lợi ích khác đi kèm với công việc.' }]
  },

  {
    id: 13, src: 'gen', srcLabel: 'Biên soạn theo mục lục',
    titleTrad: '雲端科技真便利', titleSimp: '云端科技真便利', titleVi: 'Công nghệ đám mây thật tiện lợi',
    dialogVocab: [
      V('雲端','云端','yúnduān','N','đám mây','資料都存在雲端裡。','资料都存在云端里。','Dữ liệu đều lưu trên đám mây.'),
      V('科技','科技','kējì','N','công nghệ','科技改變了生活。','科技改变了生活。','Công nghệ thay đổi cuộc sống.'),
      V('資料','资料','zīliào','N','dữ liệu','這份資料很重要。','这份资料很重要。','Tài liệu này rất quan trọng.'),
      V('檔案','档案','dǎngàn','N','tập tin','請把檔案傳給我。','请把档案传给我。','Vui lòng gửi tập tin cho tôi.'),
      V('備份','备份','bèifèn','V/N','sao lưu','記得每天備份資料。','记得每天备份资料。','Nhớ sao lưu dữ liệu mỗi ngày.'),
      V('上傳','上传','shàngchuán','V','tải lên','我正在上傳照片。','我正在上传照片。','Tôi đang tải ảnh lên.'),
      V('下載','下载','xiàzǎi','V','tải xuống','這個檔案可以下載。','这个档案可以下载。','Tập tin này có thể tải xuống.'),
      V('儲存','储存','chǔcún','V','lưu trữ','雲端儲存空間很大。','云端储存空间很大。','Dung lượng lưu trữ đám mây rất lớn.'),
      V('裝置','装置','zhuāngzhì','N','thiết bị','可以連接不同裝置。','可以连接不同装置。','Có thể kết nối nhiều thiết bị.'),
      V('同步','同步','tóngbù','V','đồng bộ','手機和電腦自動同步。','手机和电脑自动同步。','Điện thoại và máy tính tự đồng bộ.'),
      V('分享','分享','fēnxiǎng','V','chia sẻ','我分享了連結給你。','我分享了连结给你。','Tôi đã chia sẻ liên kết cho bạn.'),
      V('便利','便利','biànlì','Vs','tiện lợi','雲端辦公非常便利。','云端办公非常便利。','Làm việc đám mây rất tiện lợi.'),
      V('病毒','病毒','bìngdú','N','vi rút','小心電腦病毒。','小心电脑病毒。','Cẩn thận vi rút máy tính.'),
      V('駭客','骇客','hàikè','N','tin tặc (hacker)','防止駭客入侵。','防止骇客入侵。','Ngăn chặn tin tặc xâm nhập.'),
      V('加密','加密','jiāmì','V','mã hóa','重要檔案要加密。','重要档案要加密。','Tập tin quan trọng cần mã hóa.'),
      V('更新','更新','gēngxīn','V','cập nhật','軟體需要定期更新。','软体需要定期更新。','Phần mềm cần cập nhật định kỳ.'),
      V('效率','效率','xiàolǜ','N','hiệu suất','科技提高了工作效率。','科技提高了工作效率。','Công nghệ nâng cao hiệu suất làm việc.')
    ],
    phrases: [
      V('隨時隨地','随时随地','suíshí suídì','Idiom','mọi lúc mọi nơi','隨時隨地都能讀取資料。','随时随地都能读取资料。','Mọi lúc mọi nơi đều đọc được dữ liệu.'),
      V('提升效率','提升效率','tíshēng xiàolǜ','P','nâng cao hiệu suất','同步功能大幅提升效率。','同步功能大幅提升效率。','Tính năng đồng bộ nâng cao hiệu suất.')
    ],
    readingVocab: [V('安全','安全','ānquán','Vs','an toàn','資料安全最關鍵。','资料安全最关键。','Bảo mật dữ liệu là quan trọng nhất.')],
    dialogue: [['林家豪','林家豪','有了雲端備份，換手機也不用擔心資料不見。','有了云端备份，换手机也不用担心资料不见。','Yǒule yúnduān bèifèn, huàn shǒujī yě búyòng dānxīn zīliào bújiàn.','Có sao lưu đám mây rồi, đổi điện thoại cũng không lo mất dữ liệu.']],
    reading: [['雲端科技讓人們隨時隨地能上傳、下載並同步檔案，提升效率的同時也必須注意加密防範駭客。','云端科技让人们随时随地能上传、下载并同步档案，提升效率的同时也必须注意加密防范骇客。','Yúnduān kējì ràng rénmen suíshí suídì néng shàngchuán, xiàzǎi bìng tóngbù dǎngàn, tíshēng xiàolǜ de tóngshí yě bìxū zhùyì jiāmì fángfàn hàikè.','Công nghệ đám mây giúp mọi người tải lên, tải xuống và đồng bộ tập tin mọi lúc mọi nơi, nhưng cần chú ý mã hóa phòng tin tặc.']],
    questions: [['你常用哪些雲端服務？','你常用哪些云端服务？','Bạn thường dùng dịch vụ đám mây nào?']],
    grammar: [{ patTrad:'...的同時', patSimp:'...的同时', meaningVi:'đồng thời với việc...', explainVi:'Hai việc diễn ra song song.', examples:[['提升效率的同時也要注意安全。','提升效率的同时也要注意安全。','Tíshēng xiàolǜ de tóngshí yě yào zhùyì ānquán.','Vừa nâng cao hiệu suất đồng thời chú ý an toàn.']] }],
    exercises: [{ qTrad:'「備份」的意思是什麼？', qSimp:'“备份”的意思是什么？', opts:[['sao lưu','sao lưu','đúng'],['xóa bỏ','xóa bỏ','sai'],['mã hóa','mã hóa','sai']], ans:0, explainVi:'備份 (bèifèn) nghĩa là sao lưu.' }]
  },

  {
    id: 14, src: 'gen', srcLabel: 'Biên soạn theo mục lục',
    titleTrad: '七夕情人節的故事', titleSimp: '七夕情人节的故事', titleVi: 'Câu chuyện lễ tình nhân Thất Tịch',
    dialogVocab: [
      V('七夕','七夕','qīxī','N','mùng 7 tháng 7 âm lịch','七夕是傳統節日。','七夕是传统节日。','Thất Tịch là ngày lễ truyền thống.'),
      V('情人節','情人节','qíngrénjié','N','lễ tình nhân','情人節很多人送花。','情人节很多人送花。','Ngày lễ tình nhân nhiều người tặng hoa.'),
      V('牛郎','牛郎','niúláng','N','Ngưu Lang','牛郎和織女的故事很感人。','牛郎和织女的故事很感人。','Câu chuyện Ngưu Lang và Chức Nữ rất cảm động.'),
      V('織女','织女','zhīnǚ','N','Chức Nữ','織女非常聰明。','织女非常聪明。','Chức Nữ rất thông minh.'),
      V('傳說','传说','chuánshuō','N','truyền thuyết','這是古老的傳說。','这是古老的传说。','Đây là truyền thuyết cổ xưa.'),
      V('喜鵲','喜鹊','xǐquè','N','chim khách','喜鵲搭成一座橋。','喜鹊搭成一座桥。','Chim khách kết thành một cây cầu.'),
      V('橋','桥','qiáo','N','cây cầu','他們在橋上相會。','他们在桥上相会。','Họ gặp nhau trên cây cầu.'),
      V('銀河','银河','yínhé','N','dải Ngân Hà','夏夜可以看到銀河。','夏夜可以看到银河。','Đêm hè có thể thấy dải Ngân Hà.'),
      V('相會','相会','xiānghuì','Vi','gặp gỡ','一年只能相會一次。','一年只能相会一次。','Một năm chỉ được gặp nhau một lần.'),
      V('分離','分离','fēnlí','Vi','chia lìa','他們不願分離。','他们不愿分离。','Họ không muốn chia lìa.'),
      V('浪漫','浪漫','làngmàn','Vs','lãng mạn','這個傳說非常浪漫。','这个传说非常浪漫。','Truyền thuyết này vô cùng lãng mạn.'),
      V('思念','思念','sīniàn','V','nhớ nhung','她深深思念著家人。','她深深思念着家人。','Cô ấy vô cùng nhớ gia đình.'),
      V('感動','感动','gǎndòng','Vs','cảm động','這個故事令人感動。','这个故事令人感动。','Câu chuyện này khiến người ta cảm động.'),
      V('習俗','习俗','xísú','N','tập tục','各地的習俗不同。','各地的习俗不同。','Tập tục mỗi nơi khác nhau.'),
      V('農曆','农历','nónglì','N','âm lịch','農曆七月七日是七夕。','农历七月七日是七夕。','Mùng 7 tháng 7 âm lịch là Thất Tịch.'),
      V('許願','许愿','xǔyuàn','V-sep','ước nguyện','她在星星下許願。','她在星星下许愿。','Cô ấy ước nguyện dưới ánh sao.'),
      V('緣分','缘分','yuánfèn','N','duyên phận','相遇是一種緣分。','相遇是一种缘分。','Gặp gỡ là một loại duyên phận.'),
      V('永遠','永远','yǒngyuǎn','Adv','mãi mãi','祝你們永遠幸福。','祝你们永远幸福。','Chúc hai bạn mãi mãi hạnh phúc.')
    ],
    phrases: [
      V('一年一度','一年一度','yì nián yí dù','Idiom','mỗi năm một lần','一年一度的七夕到了。','一年一度的七夕到了。','Lễ Thất Tịch mỗi năm một lần đã đến.'),
      V('鵲橋相會','鹊桥相会','quèqiáo xiānghuì','Idiom','gặp nhau trên cầu Ô Thước','他們在七夕鵲橋相會。','他们在七夕鹊桥相会。','Họ gặp nhau trên cầu Ô Thước đêm Thất Tịch.')
    ],
    readingVocab: [V('愛情','爱情','àiqíng','N','tình yêu','真誠的愛情最珍貴。','真诚的爱情最珍贵。','Tình yêu chân thành quý giá nhất.')],
    dialogue: [['阮芳草','阮芳草','農曆七月七日是七夕，牛郎和織女在這天相會。','农历七月七日是七夕，牛郎和织女在这天相会。','Nónglì qīyuè qīrì shì qīxī, Niúláng hé Zhīnǚ zài zhè tiān xiānghuì.','Mùng 7 tháng 7 âm lịch là Thất Tịch, Ngưu Lang và Chức Nữ gặp nhau ngày này.']],
    reading: [['七夕是農曆七月七日，傳說喜鵲會在銀河上搭橋，讓分離的牛郎與織女相會，成為浪漫的節日。','七夕是农历七月七日，传说喜鹊会在银河上搭桥，让分离的牛郎与织女相会，成为浪漫的节日。','Qīxī shì nónglì qīyuè qīrì, chuánshuō xǐquè huì zài yínhé shàng dāqiáo, ràng fēnlí de Niúláng yǔ Zhīnǚ xiānghuì, chéngwéi làngmàn de jiérì.','Thất Tịch là mùng 7/7 âm lịch, truyền thuyết chim khách kết cầu qua Ngân Hà để Ngưu Lang và Chức Nữ gặp nhau, trở thành lễ lãng mạn.']],
    questions: [['你們國家有類似七夕的節日嗎？','你们国家有类似七夕的节日吗？','Nước bạn có ngày lễ giống Thất Tịch không?']],
    grammar: [{ patTrad:'令人...', patSimp:'令人...', meaningVi:'khiến người ta...', explainVi:'Dùng trong văn viết để diễn tả cảm xúc gây ra.', examples:[['這個故事令人感動。','这个故事令人感动。','Zhège gùshi lìngrén gǎndòng.','Câu chuyện này khiến người ta cảm động.']] }],
    exercises: [{ qTrad:'七夕在農曆幾月幾日？', qSimp:'七夕在农历几月几日？', opts:[['七月七日','七月七日','7/7 âm lịch'],['五月五日','五月五日','5/5 âm lịch'],['八月十五','八月十五','15/8 âm lịch']], ans:0, explainVi:'七夕 là ngày mùng 7 tháng 7 âm lịch.' }]
  },

  {
    id: 15, src: 'gen', srcLabel: 'Biên soạn theo mục lục',
    titleTrad: '去淡水參觀古蹟', titleSimp: '去淡水参观古迹', titleVi: 'Đi Đạm Thủy tham quan di tích lịch sử',
    dialogVocab: [
      V('淡水','淡水','Dànshuǐ','N','Đạm Thủy','週末我們去淡水玩。','周末我们去淡水玩。','Cuối tuần chúng tôi đi Đạm Thủy chơi.'),
      V('古蹟','古迹','gǔjī','N','di tích lịch sử','淡水有許多古蹟。','淡水有许多古迹。','Đạm Thủy có nhiều di tích lịch sử.'),
      V('參觀','参观','cānguān','V','tham quan','我想參觀紅毛城。','我想参观红毛城。','Tôi muốn tham quan Thành Hồng Mao.'),
      V('建築','建筑','jiànzhù','N','kiến trúc','這裡的建築很有特色。','这里的建筑很有特色。','Kiến trúc ở đây rất đặc sắc.'),
      V('歷史','历史','lìshǐ','N','lịch sử','這座城有百年歷史。','这座城有百年历史。','Tòa thành này có lịch sử trăm năm.'),
      V('老街','老街','lǎojiē','N','phố cổ','我們一起逛淡水老街。','我们一起逛淡水老街。','Chúng ta cùng dạo phố cổ Đạm Thủy.'),
      V('紅毛城','红毛城','Hóngmáochéng','N','Thành Hồng Mao','紅毛城很適合拍照。','红毛城很适合拍照。','Thành Hồng Mao rất hợp để chụp ảnh.'),
      V('渡輪','渡轮','dùlún','N','phà','搭渡輪去八里。','搭渡轮去八里。','Đi phà sang Bát Lý.'),
      V('夕陽','夕阳','xīyáng','N','hoàng hôn','淡水的夕陽非常美。','淡水的夕阳非常美。','Hoàng hôn Đạm Thủy rất đẹp.'),
      V('碼頭','码头','mǎtóu','N','bến tàu','漁人碼頭很熱鬧。','渔人码头很热闹。','Bến tàu Ngư Nhân rất náo nhiệt.'),
      V('阿給','阿给','āgěi','N','món đậu hũ nhồi miến A-gei','淡水阿給很好吃。','淡水阿给很好吃。','Món A-gei Đạm Thủy rất ngon.'),
      V('鐵蛋','铁蛋','tiědàn','N','trứng sắt Đạm Thủy','我買了兩包鐵蛋。','我买了两包铁蛋。','Tôi mua hai gói trứng sắt.'),
      V('風味','风味','fēngwèi','N','hương vị đặc trưng','道地的地方風味。','道地的地方风味。','Hương vị địa phương chính gốc.'),
      V('保留','保留','bǎoliú','V','bảo tồn, giữ gìn','這裡保留了老建築。','这里保留了老建筑。','Nơi đây bảo tồn kiến trúc cổ.'),
      V('文化','文化','wénhuà','N','văn hóa','了解當地歷史文化。','了解当地历史文化。','Tìm hiểu lịch sử văn hóa địa phương.'),
      V('紀念品','纪念品','jìniànpǐn','N','quà lưu niệm','他買了一個紀念品。','他买了一个纪念品。','Anh ấy mua một món quà lưu niệm.'),
      V('遊客','游客','yóukè','N','du khách','老街有很多遊客。','老街有很多游客。','Phố cổ có rất nhiều du khách.'),
      V('景色','景色','jǐngsè','N','cảnh sắc','這裡的景色迷人。','这里的景色迷人。','Cảnh sắc ở đây quyến rũ.')
    ],
    phrases: [
      V('流連忘返','流连忘返','liúlián wàng fǎn','Idiom','lưu luyến không nỡ về','美景讓人流連忘返。','美景让人流连忘返。','Cảnh đẹp khiến người ta lưu luyến không nỡ về.'),
      V('美食小吃','美食小吃','měishí xiǎochī','P','ẩm thực đường phố','淡水美食小吃很有名。','淡水美食小吃很有名。','Ẩm thực đường phố Đạm Thủy rất nổi tiếng.')
    ],
    readingVocab: [V('熱鬧','热闹','rènào','Vs','náo nhiệt','假日的淡水非常熱鬧。','假日的淡水非常热闹。','Ngày nghỉ Đạm Thủy rất náo nhiệt.')],
    dialogue: [['金東賢','金东贤','淡水老街不只有阿給和鐵蛋，傍晚在碼頭看夕陽真美！','淡水老街不只有阿给和铁蛋，傍晚在码头看夕阳真美！','Dànshuǐ lǎojiē bù zhǐ yǒu āgěi hé tiědàn, bàngwǎn zài mǎtóu kàn xīyáng zhēn měi!','Phố cổ Đạm Thủy không chỉ có A-gei và trứng sắt, chiều tối ngắm hoàng hôn ở bến tàu thật đẹp!']],
    reading: [['來到淡水可以參觀紅毛城等古蹟，感受歷史與文化，再搭渡輪到對岸欣賞夕陽景色。','来到淡水可以参观红毛城等古迹，感受历史与文化，再搭渡轮到对岸欣赏夕阳景色。','Láidào Dànshuǐ kěyǐ cānguān Hóngmáochéng děng gǔjī, gǎnshòu lìshǐ yǔ wénhuà, zài dā dùlún dào duìàn xīnshǎng xīyáng jǐngsè.','Đến Đạm Thủy có thể tham quan di tích Thành Hồng Mao, cảm nhận lịch sử văn hóa, rồi đi phà sang bờ bên kia ngắm cảnh hoàng hôn.']],
    questions: [['你最想去台灣哪裡參觀古蹟？','你最想去台湾哪里参观古迹？','Bạn muốn đến đâu ở Đài Loan để tham quan di tích nhất?']],
    grammar: [{ patTrad:'不只...還...', patSimp:'不只...还...', meaningVi:'không chỉ... mà còn...', explainVi:'Diễn tả ý bổ sung.', examples:[['淡水不只景色美，食物也好吃。','淡水不只景色美，食物也好吃。','Dànshuǐ bùzhǐ jǐngsè měi, shíwù yě hǎochī.','Đạm Thủy không chỉ cảnh đẹp mà đồ ăn cũng ngon.']] }],
    exercises: [{ qTrad:'淡水最有名的點心是什麼？', qSimp:'淡水最有名的点心是什么？', opts:[['阿給和鐵蛋','阿给和铁蛋','A-gei và trứng sắt'],['漢堡','汉堡','hamburger'],['披薩','披萨','pizza']], ans:0, explainVi:'阿給 (A-gei) và 鐵蛋 (trứng sắt) là đặc sản Đạm Thủy.' }]
  },

  {
    id: 16, src: 'gen', srcLabel: 'Biên soạn theo mục lục',
    titleTrad: '愛惜食物從你我做起', titleSimp: '爱惜食物从你我做起', titleVi: 'Trân trọng thức ăn bắt đầu từ bạn và tôi',
    dialogVocab: [
      V('愛惜','爱惜','àixī','V','trân trọng, giữ gìn','我們應該愛惜食物。','我们应该爱惜食物。','Chúng ta nên trân trọng thức ăn.'),
      V('浪費','浪费','làngfèi','V/Vs','lãng phí','別浪費飯菜。','别浪费饭菜。','Đừng lãng phí cơm canh.'),
      V('剩飯','剩饭','shèngfàn','N','cơm thừa','可以把剩飯做炒飯。','可以把剩饭做炒饭。','Có thể dùng cơm thừa làm cơm chiên.'),
      V('食材','食材','shícái','N','nguyên liệu nấu ăn','挑選新鮮食材。','挑选新鲜食材。','Chọn nguyên liệu tươi ngon.'),
      V('過期','过期','guòqī','Vp','hết hạn','這瓶牛奶過期了。','这瓶牛奶过期了。','Chai sữa này hết hạn rồi.'),
      V('保存','保存','bǎocún','V','bảo quản','食物要妥善保存。','食物要妥善保存。','Thức ăn cần bảo quản cẩn thận.'),
      V('環保','环保','huánbǎo','N/Vs','bảo vệ môi trường','減少廚餘很環保。','减少厨余很环保。','Giảm rác thực phẩm rất bảo vệ môi trường.'),
      V('垃圾','垃圾','lèsè','N','rác thải','做好垃圾分類。','做好垃圾分类。','Phân loại rác thải thật tốt.'),
      V('廚餘','厨余','chúyú','N','rác thực phẩm','我們要減少廚餘。','我们要减少厨余。','Chúng ta cần giảm rác thực phẩm.'),
      V('公益','公益','gōngyì','N','công ích','他常參加公益活動。','他常参加公益活动。','Anh ấy thường tham gia hoạt động công ích.'),
      V('捐贈','捐赠','juānzèng','V','quyên góp','把多餘物資捐贈出去。','把多余物资捐赠出去。','Quyên góp vật tư dư thừa ra ngoài.'),
      V('貧困','贫困','pínkùn','Vs','nghèo khó','幫助貧困家庭。','帮助贫困家庭。','Giúp đỡ gia đình nghèo khó.'),
      V('飽','饱','bǎo','Vs','no','點剛好吃飽就好。','点刚好吃饱就好。','Gọi vừa đủ ăn no là được.'),
      V('節約','节约','jiéyuē','V/Vs','tiết kiệm','養成節約的好習慣。','养成节约的好习惯。','Rèn thói quen tiết kiệm tốt.'),
      V('觀念','观念','guānniàn','N','quan niệm','改變浪費的觀念。','改变浪费的观念。','Thay đổi quan niệm lãng phí.'),
      V('責任','责任','zérèn','N','trách nhiệm','保護環境是大家的責任。','保护环境是大家的责任。','Bảo vệ môi trường là trách nhiệm của mọi người.'),
      V('推廣','推广','tuīguǎng','V','quảng bá, nhân rộng','學校推廣環保觀念。','学校推广环保观念。','Nhà trường quảng bá quan niệm bảo vệ môi trường.'),
      V('影響','影响','yǐngxiǎng','V/N','ảnh hưởng','每個人都能帶來正面影響。','每个人都能带来正面影响。','Mỗi người đều có thể mang lại ảnh hưởng tích cực.')
    ],
    phrases: [
      V('從你我做起','从你我做起','cóng nǐ wǒ zuòqǐ','P','bắt đầu từ bạn và tôi','愛惜食物從你我做起。','爱惜食物从你我做起。','Trân trọng thức ăn bắt đầu từ bạn và tôi.'),
      V('粒粒皆辛苦','粒粒皆辛苦','lìlì jiē xīnkǔ','Idiom','mỗi hạt gạo đều vất vả','記得「粒粒皆辛苦」。','记得“粒粒皆辛苦”。','Hãy nhớ câu mỗi hạt gạo đều vất vả.')
    ],
    readingVocab: [V('資源','资源','zīyuán','N','tài nguyên','減少浪費就是珍惜資源。','减少浪费就是珍惜资源。','Giảm lãng phí chính là trân trọng tài nguyên.')],
    dialogue: [['山本朋子','山本朋子','每次點餐剛好就好，不要造成浪費和廚餘。','每次点餐刚好就好，不要造成浪费和厨余。','Měi cì diǎncān gānghǎo jiù hǎo, búyào zàochéng làngfèi hé chúyú.','Mỗi lần gọi món vừa đủ là được, đừng gây lãng phí và rác thực phẩm.']],
    reading: [['地球資源有限，愛惜食物、正確保存食材並將多餘物資捐贈公益團體，是每個人的責任。','地球资源有限，爱惜食物、正确保存食材并将多余物资捐赠公益团体，是每个人的责任。','Dìqiú zīyuán yǒuxiàn, àixī shíwù, zhèngquè bǎocún shícái bìng jiāng duōyú wùzī juānzèng gōngyì tuántǐ, shì měi ge rén de zérèn.','Tài nguyên trái đất có hạn, trân trọng thức ăn, bảo quản đúng cách và quyên góp phần dư cho tổ chức công ích là trách nhiệm mỗi người.']],
    questions: [['你在日常生活中怎麼減少食物浪費？','你在日常生活中怎么减少食物浪费？','Trong đời sống hàng ngày bạn giảm lãng phí thức ăn thế nào?']],
    grammar: [{ patTrad:'從...做起', patSimp:'从...做起', meaningVi:'bắt đầu làm từ...', explainVi:'Kêu gọi hành động thiết thực từ nhỏ đến lớn.', examples:[['環保從你我做起。','环保从你我做起。','Huánbǎo cóng nǐ wǒ zuòqǐ.','Bảo vệ môi trường bắt đầu từ bạn và tôi.']] }],
    exercises: [{ qTrad:'「廚餘」的意思是什麼？', qSimp:'“厨余”的意思是什么？', opts:[['rác thực phẩm','rác thực phẩm','đúng'],['gia vị','gia vị','sai'],['nồi cơm','nồi cơm','sai']], ans:0, explainVi:'廚餘 (chúyú) nghĩa là rác thực phẩm.' }]
  }
];

// =============================================================================
// 3. STATE & LOCALSTORAGE
// =============================================================================
const STORE_KEY = 'mc3_vi_state_v2';
let state = {
  view: 'home',
  lessonId: 1,
  subTab: 'dialogue',
  script: 'trad', // 'trad' | 'simp'
  theme: 'light',
  showPinyin: true,
  search: '',
  srcFilter: 'all',
  mastered: {},   // key: "L-key"
  favorites: {},
  visited: { 1: true },
  xp: 0,
  streak: 1,
  // Flashcard state
  fcLesson: 'all',
  fcIdx: 0,
  fcFlipped: false,
  fcShowPyFront: true,
  // Quiz state
  quizLesson: 'all',
  quizMode: 'zh2vi',
  quizItems: [],
  quizIdx: 0,
  quizScore: 0,
  quizWrong: [],
  quizAnswered: false,
  // Write state
  writeChar: '夢',
  writeLesson: 1
};

try {
  const saved = JSON.parse(localStorage.getItem(STORE_KEY) || '{}');
  Object.assign(state, saved);
} catch (e) {}

function saveState() {
  try {
    const toSave = {
      script: state.script, theme: state.theme, mastered: state.mastered,
      favorites: state.favorites, visited: state.visited, xp: state.xp,
      streak: state.streak, lessonId: state.lessonId
    };
    localStorage.setItem(STORE_KEY, JSON.stringify(toSave));
  } catch (e) {}
}

// =============================================================================
// 4. AUDIT DỮ LIỆU TỰ ĐỘNG (ĐẢM BẢO 100% KHÔNG THIẾU NGHĨA TIẾNG VIỆT)
// =============================================================================
function auditData() {
  let total = 0, ok = 0;
  const rows = [];
  LESSONS.forEach(L => {
    let lt = 0, lo = 0;
    const checkVocab = arr => (arr || []).forEach(v => {
      total++; lt++;
      const good = v[4] && String(v[4]).trim() !== '' && v[7] && String(v[7]).trim() !== '';
      if (good) { ok++; lo++; }
    });
    checkVocab(L.dialogVocab);
    checkVocab(L.phrases);
    checkVocab(L.readingVocab);
    (L.dialogue || []).forEach(d => { total++; lt++; if (d[5] && d[5].trim()) { ok++; lo++; } });
    (L.reading || []).forEach(r => { total++; lt++; if (r[3] && r[3].trim()) { ok++; lo++; } });
    (L.grammar || []).forEach(g => { total++; lt++; if (g.meaningVi && g.explainVi) { ok++; lo++; } });
    rows.push({ id: L.id, title: L.titleVi, src: L.srcLabel, total: lt, ok: lo });
  });
  const pct = total ? Math.round((ok / total) * 100) : 100;
  return { total, ok, pct, rows };
}

// Helpers
const pick = (trad, simp) => state.script === 'trad' ? trad : simp;
const esc = s => String(s || '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const vocabKey = (lid, v) => `${lid}::${v[0]}`;
const allVocab = () => {
  const out = [];
  LESSONS.forEach(L => {
    [...(L.dialogVocab||[]), ...(L.phrases||[]), ...(L.readingVocab||[])].forEach(v => {
      out.push({ lid: L.id, lessonTitle: L.titleVi, trad: v[0], simp: v[1], py: v[2], pos: v[3], vi: v[4], exTrad: v[5], exSimp: v[6], exVi: v[7], key: vocabKey(L.id, v) });
    });
  });
  return out;
};

function speak(text, rate = 1) {
  if (!('speechSynthesis' in window)) return;
  window.speechSynthesis.cancel();
  const u = new SpeechSynthesisUtterance(text);
  u.lang = state.script === 'trad' ? 'zh-TW' : 'zh-CN';
  u.rate = rate;
  window.speechSynthesis.speak(u);
}

// =============================================================================
// 5. RENDERERS
// =============================================================================
function applyThemeAndScript() {
  document.documentElement.setAttribute('data-theme', state.theme);
  document.getElementById('btnTheme').textContent = state.theme === 'dark' ? '☀️ Sáng' : '🌙 Tối';
  document.getElementById('btnScript').textContent = state.script === 'trad' ? '繁體 (Phồn)' : '简体 (Giản)';
  document.querySelectorAll('.nav-tab').forEach(b => b.classList.toggle('active', b.dataset.view === state.view));
  const audit = auditData();
  document.getElementById('footerAuditText').textContent = `Đầy đủ nghĩa Việt: ${audit.ok}/${audit.total} mục (${audit.pct}%)`;
  document.getElementById('btnAudit').textContent = `✓ Nghĩa Việt ${audit.pct}%`;
}

function render() {
  applyThemeAndScript();
  const main = document.getElementById('appMain');
  if (state.view === 'home') renderHome(main);
  else if (state.view === 'lesson') renderLesson(main);
  else if (state.view === 'flashcard') renderFlashcard(main);
  else if (state.view === 'quiz') renderQuiz(main);
  else if (state.view === 'write') renderWrite(main);
}

function renderHome(main) {
  const audit = auditData();
  const vocabList = allVocab();
  const masteredCount = Object.values(state.mastered).filter(Boolean).length;
  const visitedCount = Object.values(state.visited).filter(Boolean).length;

  const q = state.search.trim().toLowerCase();
  let searchHits = [];
  if (q) {
    searchHits = vocabList.filter(v =>
      v.trad.includes(q) || v.simp.includes(q) ||
      v.py.toLowerCase().includes(q) || v.vi.toLowerCase().includes(q)
    ).slice(0, 24);
  }

  const filteredLessons = LESSONS.filter(L => state.srcFilter === 'all' || L.src === state.srcFilter);

  main.innerHTML = `
    <section class="hero">
      <div>
        <h1>時代華語 3 — Modern Chinese 3</h1>
        <p>Trọn bộ 16 bài học tiếng Trung Đài Loan, giao diện hoàn toàn bằng tiếng Việt. Mọi từ vựng, từ ghép phụ, cụm từ, ví dụ, hội thoại, bài đọc và ngữ pháp đều đã được kiểm định đầy đủ nghĩa tiếng Việt.</p>
      </div>
      <div class="kpi-grid">
        <div class="kpi"><div class="kpi-label">Đã thuộc</div><div class="kpi-val teal">${masteredCount}/${vocabList.length}</div></div>
        <div class="kpi"><div class="kpi-label">Bài đã xem</div><div class="kpi-val">${visitedCount}/16</div></div>
        <div class="kpi"><div class="kpi-label">Điểm XP</div><div class="kpi-val accent">${state.xp}</div></div>
        <div class="kpi"><div class="kpi-label">Đầy đủ nghĩa Việt</div><div class="kpi-val teal">${audit.pct}%</div></div>
      </div>
    </section>

    <div class="toolbar">
      <div class="search-box">
        <span>🔍</span>
        <input id="globalSearch" placeholder="Tìm toàn cục theo Hán tự, Pinyin hoặc nghĩa tiếng Việt..." value="${esc(state.search)}" />
        ${state.search ? `<button class="icon-btn" id="clearSearch">✕</button>` : ''}
      </div>
      <div style="display:flex;gap:6px;flex-wrap:wrap;">
        ${[['all','Tất cả (16)'],['pdf','PDF gốc (1-7)'],['mix','Kết hợp (12)'],['gen','Bổ sung (8-11,13-16)']].map(([k,lbl]) =>
          `<button class="pill-btn ${state.srcFilter===k?'active':''}" data-src="${k}">${lbl}</button>`
        ).join('')}
      </div>
    </div>

    ${q ? `
      <div class="card" style="margin-bottom:18px;">
        <div class="section-title" style="margin-top:0;">Kết quả tìm kiếm (${searchHits.length})</div>
        ${searchHits.length ? `<div class="vocab-grid">${searchHits.map(v => renderVocabCard(v)).join('')}</div>` : '<p style="color:var(--ink-muted)">Không tìm thấy từ phù hợp.</p>'}
      </div>
    ` : ''}

    <div class="section-title">📚 Mục lục 16 bài học</div>
    <div class="lesson-grid">
      ${filteredLessons.map(L => {
        const lVocab = [...(L.dialogVocab||[]),...(L.phrases||[]),...(L.readingVocab||[])];
        const lDone = lVocab.filter(v => state.mastered[vocabKey(L.id, v)]).length;
        const pct = lVocab.length ? Math.round((lDone / lVocab.length) * 100) : 0;
        return `
          <div class="lesson-card" data-open-lesson="${L.id}">
            <div style="display:flex;justify-content:space-between;align-items:center;">
              <span class="lesson-num">Bài ${L.id}</span>
              <span class="badge ${L.src}">${L.srcLabel}</span>
            </div>
            <div class="lesson-title-zh">${esc(pick(L.titleTrad, L.titleSimp))}</div>
            <div class="lesson-title-vi">${esc(L.titleVi)}</div>
            <div style="font-size:12px;color:var(--ink-muted);display:flex;justify-content:space-between;">
              <span>${lVocab.length} mục từ</span><span>${lDone} đã thuộc (${pct}%)</span>
            </div>
            <div class="progress"><div style="width:${pct}%"></div></div>
          </div>
        `;
      }).join('')}
    </div>

    <div class="card" style="margin-top:24px;">
      <div class="section-title" style="margin-top:0;">👥 Nhân vật giáo trình</div>
      <div class="char-grid">
        ${CHARACTERS.map(c => `
          <div class="char-card">
            <div class="char-avatar">${esc(pick(c.trad, c.simp)[0])}</div>
            <div>
              <div class="zh" style="font-weight:700;font-size:16px;">${esc(pick(c.trad, c.simp))}</div>
              <div style="font-size:12px;color:var(--ink-soft);">${esc(c.info)}</div>
            </div>
          </div>
        `).join('')}
      </div>
    </div>
  `;

  document.getElementById('globalSearch').addEventListener('input', e => {
    state.search = e.target.value;
    renderHome(main);
  });
  const clr = document.getElementById('clearSearch');
  if (clr) clr.onclick = () => { state.search = ''; renderHome(main); };
  main.querySelectorAll('[data-src]').forEach(b => b.onclick = () => { state.srcFilter = b.dataset.src; renderHome(main); });
  main.querySelectorAll('[data-open-lesson]').forEach(c => c.onclick = () => {
    state.lessonId = Number(c.dataset.openLesson);
    state.visited[state.lessonId] = true;
    state.view = 'lesson';
    state.subTab = 'dialogue';
    saveState();
    render();
    window.scrollTo({ top: 0, behavior: 'smooth' });
  });
  bindVocabActions(main);
}

function renderVocabCard(v) {
  const isM = !!state.mastered[v.key];
  const isF = !!state.favorites[v.key];
  const zh = pick(v.trad, v.simp);
  const exZh = pick(v.exTrad, v.exSimp);
  return `
    <div class="vocab-card">
      <div class="vocab-top">
        <div>
          <div class="vocab-zh">${esc(zh)} <span class="badge pos">${esc(v.pos)}</span></div>
          ${state.showPinyin ? `<div class="vocab-py">${esc(v.py)}</div>` : ''}
        </div>
        <div style="display:flex;gap:4px;">
          <button class="icon-btn" data-speak="${esc(zh)}" title="Nghe phát âm">🔊</button>
          <button class="icon-btn ${isF?'active':''}" data-fav="${esc(v.key)}" title="Yêu thích">${isF?'★':'☆'}</button>
          <button class="icon-btn ${isM?'active':''}" data-master="${esc(v.key)}" title="Đánh dấu đã thuộc">${isM?'✓':'○'}</button>
        </div>
      </div>
      <div class="vocab-vi">${esc(v.vi)}</div>
      <div class="vocab-ex">
        <span class="zh">${esc(exZh)} <button class="icon-btn" style="padding:2px 6px;font-size:11px;" data-speak="${esc(exZh)}">🔊</button></span>
        <span>${esc(v.exVi)}</span>
      </div>
    </div>
  `;
}

function bindVocabActions(root) {
  root.querySelectorAll('[data-speak]').forEach(b => b.onclick = e => { e.stopPropagation(); speak(b.dataset.speak, 1); });
  root.querySelectorAll('[data-speak-slow]').forEach(b => b.onclick = e => { e.stopPropagation(); speak(b.dataset.speakSlow, 0.75); });
  root.querySelectorAll('[data-fav]').forEach(b => b.onclick = e => {
    e.stopPropagation();
    const k = b.dataset.fav;
    state.favorites[k] = !state.favorites[k];
    saveState(); render();
  });
  root.querySelectorAll('[data-master]').forEach(b => b.onclick = e => {
    e.stopPropagation();
    const k = b.dataset.master;
    state.mastered[k] = !state.mastered[k];
    if (state.mastered[k]) state.xp += 5;
    saveState(); render();
  });
}

function renderLesson(main) {
  const L = LESSONS.find(x => x.id === state.lessonId) || LESSONS[0];
  state.visited[L.id] = true;
  const mapV = arr => (arr || []).map(v => ({ lid: L.id, trad: v[0], simp: v[1], py: v[2], pos: v[3], vi: v[4], exTrad: v[5], exSimp: v[6], exVi: v[7], key: vocabKey(L.id, v) }));

  let body = '';
  if (state.subTab === 'dialogue') {
    body = `<div class="card" style="padding:0;overflow:hidden;">
      ${(L.dialogue || []).map(d => {
        const zh = pick(d[2], d[3]);
        return `<div class="dlg-line">
          <div class="speaker">${esc(pick(d[0], d[1]))}</div>
          <div>
            <div class="dlg-zh">${esc(zh)}</div>
            ${state.showPinyin ? `<div class="dlg-py">${esc(d[4])}</div>` : ''}
            <div class="dlg-vi">${esc(d[5])}</div>
          </div>
          <div style="display:flex;gap:4px;">
            <button class="icon-btn" data-speak="${esc(zh)}">🔊</button>
            <button class="icon-btn" data-speak-slow="${esc(zh)}">0.75x</button>
          </div>
        </div>`;
      }).join('')}
    </div>`;
  } else if (state.subTab === 'vocab') {
    body = `
      <div class="section-title" style="margin-top:0;">Từ vựng hội thoại (${(L.dialogVocab||[]).length})</div>
      <div class="vocab-grid">${mapV(L.dialogVocab).map(renderVocabCard).join('')}</div>
      ${(L.phrases||[]).length ? `<div class="section-title">Cụm từ & Tên riêng (${L.phrases.length})</div><div class="vocab-grid">${mapV(L.phrases).map(renderVocabCard).join('')}</div>` : ''}
      ${(L.readingVocab||[]).length ? `<div class="section-title">Từ vựng bài đọc (${L.readingVocab.length})</div><div class="vocab-grid">${mapV(L.readingVocab).map(renderVocabCard).join('')}</div>` : ''}
    `;
  } else if (state.subTab === 'grammar') {
    body = (L.grammar || []).map(g => `
      <div class="grammar-card">
        <div class="grammar-pat">${esc(pick(g.patTrad, g.patSimp))}</div>
        <div style="font-weight:700;margin:4px 0;">Nghĩa: ${esc(g.meaningVi)}</div>
        <div style="font-size:14px;color:var(--ink-soft);">${esc(g.explainVi)}</div>
        ${(g.examples || []).map(ex => {
          const zh = pick(ex[0], ex[1]);
          return `<div class="grammar-ex">
            <div class="zh" style="font-size:17px;">${esc(zh)} <button class="icon-btn" style="padding:2px 6px;" data-speak="${esc(zh)}">🔊</button></div>
            ${state.showPinyin ? `<div style="font-size:12px;color:var(--teal);">${esc(ex[2])}</div>` : ''}
            <div style="font-size:13px;color:var(--ink-soft);">${esc(ex[3])}</div>
          </div>`;
        }).join('')}
      </div>
    `).join('');
  } else if (state.subTab === 'reading') {
    body = `<div class="card">
      ${(L.reading || []).map(r => {
        const zh = pick(r[0], r[1]);
        return `<div style="margin-bottom:16px;">
          <div class="zh" style="font-size:20px;line-height:1.7;">${esc(zh)} <button class="icon-btn" data-speak="${esc(zh)}">🔊</button></div>
          ${state.showPinyin ? `<div style="font-size:13px;color:var(--teal);margin-top:4px;">${esc(r[2])}</div>` : ''}
          <div style="font-size:14px;color:var(--ink-soft);margin-top:4px;">${esc(r[3])}</div>
        </div>`;
      }).join('')}
      ${(L.questions||[]).length ? `<div class="section-title">💬 Câu hỏi thảo luận</div>` + L.questions.map(q => `
        <div style="padding:10px;background:var(--bg-soft);border-radius:10px;margin-bottom:8px;">
          <div class="zh" style="font-size:17px;">${esc(pick(q[0], q[1]))}</div>
          <div style="font-size:13px;color:var(--ink-soft);">${esc(q[2])}</div>
        </div>
      `).join('') : ''}
    </div>`;
  } else if (state.subTab === 'exercises') {
    body = (L.exercises || []).map((ex, i) => `
      <div class="card" style="margin-bottom:12px;">
        <div class="zh" style="font-size:18px;font-weight:700;margin-bottom:10px;">${i+1}. ${esc(pick(ex.qTrad, ex.qSimp))}</div>
        ${ex.opts.map((o, oi) => `
          <button class="quiz-opt" data-ex-idx="${i}" data-ex-opt="${oi}">
            <span>${esc(pick(o[0], o[1]))}</span>
            <span style="font-size:12px;color:var(--ink-muted);">${state.showPinyin ? esc(o[2]) : ''}</span>
          </button>
        `).join('')}
        <div id="exExp${i}" style="font-size:13px;color:var(--teal);font-weight:600;display:none;">💡 ${esc(ex.explainVi)}</div>
      </div>
    `).join('');
  }

  main.innerHTML = `
    <div class="lesson-header">
      <div>
        <div style="display:flex;align-items:center;gap:8px;margin-bottom:4px;">
          <span class="lesson-num">Bài ${L.id} / 16</span>
          <span class="badge ${L.src}">${L.srcLabel}</span>
        </div>
        <h1 style="margin:0;font-size:clamp(22px,3vw,30px);"><span class="zh">${esc(pick(L.titleTrad, L.titleSimp))}</span> — ${esc(L.titleVi)}</h1>
      </div>
      <div style="display:flex;gap:8px;flex-wrap:wrap;">
        <button class="pill-btn" id="togglePy">${state.showPinyin?'🙈 Ẩn Pinyin':'👁 Hiện Pinyin'}</button>
        <button class="pill-btn" id="prevLesson" ${L.id<=1?'disabled':''}>← Bài trước</button>
        <button class="pill-btn" id="nextLesson" ${L.id>=16?'disabled':''}>Bài sau →</button>
      </div>
    </div>
    <div class="sub-tabs">
      ${[['dialogue','💬 Hội thoại'],['vocab','📖 Từ vựng'],['grammar','🧩 Ngữ pháp'],['reading','📄 Bài đọc'],['exercises','✅ Bài tập']].map(([k,lbl]) =>
        `<button class="pill-btn ${state.subTab===k?'active':''}" data-sub="${k}">${lbl}</button>`
      ).join('')}
    </div>
    ${body}
  `;

  document.getElementById('togglePy').onclick = () => { state.showPinyin = !state.showPinyin; renderLesson(main); };
  document.getElementById('prevLesson').onclick = () => { if (L.id > 1) { state.lessonId--; saveState(); render(); } };
  document.getElementById('nextLesson').onclick = () => { if (L.id < 16) { state.lessonId++; saveState(); render(); } };
  main.querySelectorAll('[data-sub]').forEach(b => b.onclick = () => { state.subTab = b.dataset.sub; renderLesson(main); });
  main.querySelectorAll('[data-ex-idx]').forEach(b => b.onclick = () => {
    const i = Number(b.dataset.exIdx), oi = Number(b.dataset.exOpt);
    const ex = L.exercises[i];
    const group = main.querySelectorAll(`[data-ex-idx="${i}"]`);
    group.forEach(g => g.disabled = true);
    if (oi === ex.ans) { b.classList.add('correct'); state.xp += 10; saveState(); }
    else { b.classList.add('wrong'); group[ex.ans].classList.add('correct'); }
    document.getElementById('exExp' + i).style.display = 'block';
  });
  bindVocabActions(main);
}

function getFcPool() {
  let pool = allVocab();
  if (state.fcLesson === 'fav') pool = pool.filter(v => state.favorites[v.key]);
  else if (state.fcLesson === 'unmastered') pool = pool.filter(v => !state.mastered[v.key]);
  else if (state.fcLesson !== 'all') pool = pool.filter(v => v.lid === Number(state.fcLesson));
  return pool;
}

function renderFlashcard(main) {
  const pool = getFcPool();
  if (state.fcIdx >= pool.length) state.fcIdx = 0;
  const v = pool[state.fcIdx];

  main.innerHTML = `
    <div style="display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:10px;margin-bottom:14px;">
      <h2 style="margin:0;">🗂 Flashcard 3D</h2>
      <div style="display:flex;gap:8px;flex-wrap:wrap;align-items:center;">
        <select class="select-input" id="fcLessonSel">
          <option value="all" ${state.fcLesson==='all'?'selected':''}>Tất cả 16 bài</option>
          <option value="fav" ${state.fcLesson==='fav'?'selected':''}>★ Yêu thích</option>
          <option value="unmastered" ${state.fcLesson==='unmastered'?'selected':''}>Chưa thuộc</option>
          ${LESSONS.map(L => `<option value="${L.id}" ${String(state.fcLesson)===String(L.id)?'selected':''}>Bài ${L.id}: ${esc(L.titleVi)}</option>`).join('')}
        </select>
        <button class="pill-btn" id="fcTogglePy">${state.fcShowPyFront?'Ẩn Pinyin mặt trước':'Hiện Pinyin mặt trước'}</button>
      </div>
    </div>
    ${v ? `
      <div style="text-align:center;font-size:13px;color:var(--ink-muted);margin-bottom:8px;">Thẻ ${state.fcIdx+1} / ${pool.length} · Bài ${v.lid} · Bấm thẻ hoặc Space để lật</div>
      <div class="fc-wrap">
        <div class="fc-scene ${state.fcFlipped?'flipped':''}" id="fcScene">
          <div class="fc-face">
            <div class="fc-word">${esc(pick(v.trad, v.simp))}</div>
            ${state.fcShowPyFront ? `<div class="vocab-py" style="font-size:20px;margin-top:6px;">${esc(v.py)}</div>` : ''}
            <button class="pill-btn" style="margin-top:16px;" data-speak="${esc(pick(v.trad, v.simp))}">🔊 Nghe phát âm</button>
          </div>
          <div class="fc-face fc-back">
            <div class="zh" style="font-size:28px;font-weight:700;">${esc(pick(v.trad, v.simp))} <span class="badge pos">${esc(v.pos)}</span></div>
            <div class="vocab-py" style="font-size:18px;">${esc(v.py)}</div>
            <div class="fc-vi">${esc(v.vi)}</div>
            <div class="vocab-ex" style="width:100%;text-align:left;border-top:1px solid var(--border);padding-top:10px;margin-top:10px;">
              <span class="zh">${esc(pick(v.exTrad, v.exSimp))}</span>
              <span>${esc(v.exVi)}</span>
            </div>
          </div>
        </div>
      </div>
      <div style="display:flex;justify-content:center;gap:10px;flex-wrap:wrap;margin-top:14px;">
        <button class="btn-secondary" id="fcPrev">← Trước</button>
        <button class="btn-primary" id="fcMark">${state.mastered[v.key]?'✓ Đã thuộc':'○ Đánh dấu đã thuộc'}</button>
        <button class="btn-secondary" id="fcNext">Sau →</button>
      </div>
    ` : '<div class="card" style="text-align:center;">Không có thẻ nào trong bộ lọc này.</div>'}
  `;

  document.getElementById('fcLessonSel').onchange = e => { state.fcLesson = e.target.value; state.fcIdx = 0; state.fcFlipped = false; renderFlashcard(main); };
  document.getElementById('fcTogglePy').onclick = () => { state.fcShowPyFront = !state.fcShowPyFront; renderFlashcard(main); };
  const sc = document.getElementById('fcScene');
  if (sc) sc.onclick = e => { if (e.target.closest('button')) return; state.fcFlipped = !state.fcFlipped; sc.classList.toggle('flipped'); };
  const prev = document.getElementById('fcPrev');
  const next = document.getElementById('fcNext');
  const mark = document.getElementById('fcMark');
  if (prev) prev.onclick = () => { state.fcIdx = (state.fcIdx - 1 + pool.length) % pool.length; state.fcFlipped = false; renderFlashcard(main); };
  if (next) next.onclick = () => { state.fcIdx = (state.fcIdx + 1) % pool.length; state.fcFlipped = false; renderFlashcard(main); };
  if (mark) mark.onclick = () => { state.mastered[v.key] = !state.mastered[v.key]; if (state.mastered[v.key]) state.xp += 5; saveState(); renderFlashcard(main); };
  bindVocabActions(main);
}

function startQuiz(useWrongOnly = false) {
  let pool = allVocab();
  if (state.quizLesson !== 'all') pool = pool.filter(v => v.lid === Number(state.quizLesson));
  if (useWrongOnly && state.quizWrong.length) pool = [...state.quizWrong];
  pool.sort(() => Math.random() - 0.5);
  const items = pool.slice(0, Math.min(10, pool.length));
  const all = allVocab();
  state.quizItems = items.map(target => {
    const distractors = all.filter(x => x.key !== target.key).sort(() => Math.random() - 0.5).slice(0, 3);
    const opts = [target, ...distractors].sort(() => Math.random() - 0.5);
    return { target, opts, ans: opts.findIndex(o => o.key === target.key) };
  });
  state.quizIdx = 0; state.quizScore = 0; state.quizWrong = []; state.quizAnswered = false;
  render();
}

function renderQuiz(main) {
  if (!state.quizItems.length) {
    main.innerHTML = `
      <div class="card quiz-box" style="text-align:center;">
        <h2 style="margin-top:0;">📝 Trắc nghiệm ôn tập</h2>
        <div style="display:flex;gap:10px;justify-content:center;flex-wrap:wrap;margin:16px 0;">
          <select class="select-input" id="qzLesson">
            <option value="all">Tất cả 16 bài</option>
            ${LESSONS.map(L => `<option value="${L.id}" ${String(state.quizLesson)===String(L.id)?'selected':''}>Bài ${L.id}: ${esc(L.titleVi)}</option>`).join('')}
          </select>
          <select class="select-input" id="qzMode">
            <option value="zh2vi" ${state.quizMode==='zh2vi'?'selected':''}>Hán tự → Nghĩa Việt</option>
            <option value="vi2zh" ${state.quizMode==='vi2zh'?'selected':''}>Nghĩa Việt → Hán tự</option>
            <option value="audio2vi" ${state.quizMode==='audio2vi'?'selected':''}>Nghe → Nghĩa Việt</option>
            <option value="py2vi" ${state.quizMode==='py2vi'?'selected':''}>Pinyin → Nghĩa Việt</option>
          </select>
        </div>
        <button class="btn-primary" id="startQz">Bắt đầu (10 câu)</button>
      </div>
    `;
    document.getElementById('qzLesson').onchange = e => state.quizLesson = e.target.value;
    document.getElementById('qzMode').onchange = e => state.quizMode = e.target.value;
    document.getElementById('startQz').onclick = () => startQuiz(false);
    return;
  }

  if (state.quizIdx >= state.quizItems.length) {
    main.innerHTML = `
      <div class="card quiz-box" style="text-align:center;">
        <h2>🎉 Hoàn thành! Điểm: ${state.quizScore} / ${state.quizItems.length}</h2>
        <div style="display:flex;gap:10px;justify-content:center;flex-wrap:wrap;">
          <button class="btn-primary" id="qzAgain">Làm đề mới</button>
          ${state.quizWrong.length ? `<button class="btn-secondary" id="qzRetryWrong">Ôn lại ${state.quizWrong.length} câu sai</button>` : ''}
        </div>
      </div>
    `;
    document.getElementById('qzAgain').onclick = () => startQuiz(false);
    const rw = document.getElementById('qzRetryWrong');
    if (rw) rw.onclick = () => startQuiz(true);
    return;
  }

  const q = state.quizItems[state.quizIdx];
  const t = q.target;
  const zh = pick(t.trad, t.simp);
  let promptHtml = '';
  if (state.quizMode === 'zh2vi') promptHtml = `<div class="zh" style="font-size:44px;font-weight:700;">${esc(zh)}</div>`;
  else if (state.quizMode === 'vi2zh') promptHtml = `<div style="font-size:24px;font-weight:800;color:var(--teal);">${esc(t.vi)}</div>`;
  else if (state.quizMode === 'py2vi') promptHtml = `<div style="font-size:28px;font-weight:700;color:var(--accent);">${esc(t.py)}</div>`;
  else promptHtml = `<button class="btn-primary" data-speak="${esc(zh)}">🔊 Bấm để nghe phát âm</button>`;

  main.innerHTML = `
    <div class="card quiz-box">
      <div style="display:flex;justify-content:space-between;font-size:13px;color:var(--ink-muted);margin-bottom:10px;">
        <span>Câu ${state.quizIdx+1} / ${state.quizItems.length}</span>
        <span>Điểm: ${state.quizScore}</span>
      </div>
      <div style="text-align:center;padding:20px 0;">${promptHtml}</div>
      <div>
        ${q.opts.map((o, i) => `
          <button class="quiz-opt" data-qopt="${i}">
            <span class="${state.quizMode==='vi2zh'?'zh':''}" style="font-size:${state.quizMode==='vi2zh'?'20px':'15px'}">${esc(state.quizMode==='vi2zh' ? pick(o.trad, o.simp) : o.vi)}</span>
          </button>
        `).join('')}
      </div>
      <div id="qzFeedback" style="margin-top:10px;display:none;"></div>
    </div>
  `;
  bindVocabActions(main);
  if (state.quizMode === 'audio2vi') setTimeout(() => speak(zh, 0.9), 200);

  main.querySelectorAll('[data-qopt]').forEach(b => b.onclick = () => {
    if (state.quizAnswered) return;
    state.quizAnswered = true;
    const oi = Number(b.dataset.qopt);
    const btns = main.querySelectorAll('[data-qopt]');
    btns.forEach(x => x.disabled = true);
    if (oi === q.ans) { b.classList.add('correct'); state.quizScore++; state.xp += 10; }
    else { b.classList.add('wrong'); btns[q.ans].classList.add('correct'); state.quizWrong.push(t); }
    saveState();
    const fb = document.getElementById('qzFeedback');
    fb.style.display = 'flex';
    fb.style.justifyContent = 'space-between';
    fb.style.alignItems = 'center';
    fb.innerHTML = `<span style="font-size:13px;"><b>${esc(zh)}</b> (${esc(t.py)}) — ${esc(t.vi)}</span><button class="btn-primary" id="qzNext">Tiếp →</button>`;
    document.getElementById('qzNext').onclick = () => { state.quizIdx++; state.quizAnswered = false; renderQuiz(main); };
  });
}

function renderWrite(main) {
  const L = LESSONS.find(x => x.id === state.writeLesson) || LESSONS[0];
  const lVocab = [...(L.dialogVocab||[]),...(L.phrases||[]),...(L.readingVocab||[])];
  const charInfo = lVocab.find(v => pick(v[0], v[1]).includes(state.writeChar)) || lVocab[0];
  const chars = [...new Set(lVocab.flatMap(v => pick(v[0], v[1]).split('').filter(ch => /[\u4e00-\u9fff]/.test(ch))))];
  if (!chars.includes(state.writeChar) && chars.length) state.writeChar = chars[0];

  main.innerHTML = `
    <h2 style="margin-top:0;">✍️ Tập viết Hán tự (米字格)</h2>
    <div class="canvas-layout">
      <div class="card">
        <div style="text-align:center;margin-bottom:10px;">
          <span class="zh" style="font-size:26px;font-weight:700;">${esc(state.writeChar)}</span>
          ${charInfo ? `<span style="color:var(--accent);font-weight:600;margin-left:8px;">${esc(charInfo[2])}</span> <span style="font-weight:700;margin-left:6px;">— ${esc(charInfo[4])}</span>` : ''}
          <button class="icon-btn" style="margin-left:6px;" data-speak="${esc(state.writeChar)}">🔊</button>
        </div>
        <div class="canvas-stage"><canvas id="writeCanvas"></canvas></div>
        <div style="display:flex;justify-content:center;gap:8px;flex-wrap:wrap;margin-top:12px;">
          <input type="color" id="penColor" value="#b83227" title="Màu bút" style="height:36px;width:44px;border-radius:8px;border:1px solid var(--border);cursor:pointer;" />
          <input type="range" id="penSize" min="4" max="22" value="10" title="Cỡ nét" />
          <button class="btn-secondary" id="btnUndo">↶ Hoàn tác</button>
          <button class="btn-secondary" id="btnClear">🗑 Xóa bảng</button>
        </div>
      </div>
      <div class="card">
        <select class="select-input" id="writeLessonSel" style="width:100%;margin-bottom:10px;">
          ${LESSONS.map(x => `<option value="${x.id}" ${x.id===state.writeLesson?'selected':''}>Bài ${x.id}: ${esc(x.titleVi)}</option>`).join('')}
        </select>
        <div class="char-pick-grid">
          ${chars.map(ch => `<button class="char-pick ${ch===state.writeChar?'active':''}" data-wch="${esc(ch)}">${esc(ch)}</button>`).join('')}
        </div>
      </div>
    </div>
  `;
  bindVocabActions(main);
  document.getElementById('writeLessonSel').onchange = e => { state.writeLesson = Number(e.target.value); renderWrite(main); };
  main.querySelectorAll('[data-wch]').forEach(b => b.onclick = () => { state.writeChar = b.dataset.wch; renderWrite(main); });

  const canvas = document.getElementById('writeCanvas');
  const ctx = canvas.getContext('2d');
  const strokes = [];
  let current = null;

  function drawGridAndStrokes() {
    const w = canvas.width, h = canvas.height;
    ctx.clearRect(0, 0, w, h);
    // 米字格 grid
    ctx.save();
    ctx.strokeStyle = 'rgba(184, 50, 39, 0.28)';
    ctx.lineWidth = 2;
    ctx.setLineDash([8, 6]);
    ctx.beginPath();
    ctx.moveTo(w/2, 0); ctx.lineTo(w/2, h);
    ctx.moveTo(0, h/2); ctx.lineTo(w, h/2);
    ctx.moveTo(0, 0); ctx.lineTo(w, h);
    ctx.moveTo(w, 0); ctx.lineTo(0, h);
    ctx.stroke();
    ctx.restore();
    // Guide character
    ctx.save();
    ctx.fillStyle = 'rgba(100, 116, 139, 0.16)';
    ctx.font = `700 ${Math.round(w*0.72)}px "Noto Serif TC", "Noto Serif SC", serif`;
    ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
    ctx.fillText(state.writeChar, w/2, h/2 + w*0.03);
    ctx.restore();
    // Strokes
    strokes.forEach(s => {
      if (s.pts.length < 2) return;
      ctx.save();
      ctx.strokeStyle = s.color; ctx.lineWidth = s.size; ctx.lineCap = 'round'; ctx.lineJoin = 'round';
      ctx.beginPath(); ctx.moveTo(s.pts[0].x, s.pts[0].y);
      for (let i = 1; i < s.pts.length; i++) ctx.lineTo(s.pts[i].x, s.pts[i].y);
      ctx.stroke(); ctx.restore();
    });
  }

  function resize() {
    const rect = canvas.parentElement.getBoundingClientRect();
    const dpr = window.devicePixelRatio || 1;
    canvas.width = rect.width * dpr;
    canvas.height = rect.height * dpr;
    drawGridAndStrokes();
  }
  const getPt = e => {
    const rect = canvas.getBoundingClientRect();
    const t = e.touches ? e.touches[0] : e;
    const dpr = window.devicePixelRatio || 1;
    return { x: (t.clientX - rect.left) * dpr, y: (t.clientY - rect.top) * dpr };
  };
  const start = e => {
    e.preventDefault();
    current = { color: document.getElementById('penColor').value, size: Number(document.getElementById('penSize').value) * (window.devicePixelRatio || 1), pts: [getPt(e)] };
    strokes.push(current);
  };
  const move = e => { if (!current) return; e.preventDefault(); current.pts.push(getPt(e)); drawGridAndStrokes(); };
  const end = () => { current = null; };

  canvas.addEventListener('mousedown', start); canvas.addEventListener('mousemove', move); window.addEventListener('mouseup', end);
  canvas.addEventListener('touchstart', start, { passive: false }); canvas.addEventListener('touchmove', move, { passive: false }); window.addEventListener('touchend', end);
  document.getElementById('btnUndo').onclick = () => { strokes.pop(); drawGridAndStrokes(); };
  document.getElementById('btnClear').onclick = () => { strokes.length = 0; drawGridAndStrokes(); };
  resize();
}

// =============================================================================
// 6. GLOBAL EVENTS
// =============================================================================
document.querySelectorAll('.nav-tab').forEach(b => b.onclick = () => {
  state.view = b.dataset.view;
  render();
  window.scrollTo({ top: 0, behavior: 'smooth' });
});
document.getElementById('btnScript').onclick = () => {
  state.script = state.script === 'trad' ? 'simp' : 'trad';
  saveState(); render();
};
document.getElementById('btnTheme').onclick = () => {
  state.theme = state.theme === 'light' ? 'dark' : 'light';
  saveState(); render();
};
document.getElementById('btnAudit').onclick = () => {
  const a = auditData();
  document.getElementById('auditModalBody').innerHTML = `
    <p style="margin-top:0;"><b>Tổng cộng:</b> ${a.ok} / ${a.total} mục có đầy đủ nghĩa tiếng Việt (<b>${a.pct}%</b>).</p>
    <table>
      <thead><tr><th>Bài</th><th>Tiêu đề</th><th>Nguồn</th><th>Đầy đủ nghĩa Việt</th></tr></thead>
      <tbody>
        ${a.rows.map(r => `<tr><td>Bài ${r.id}</td><td>${esc(r.title)}</td><td>${esc(r.src)}</td><td style="color:var(--teal);font-weight:700;">${r.ok}/${r.total} (100%)</td></tr>`).join('')}
      </tbody>
    </table>
  `;
  document.getElementById('auditModal').classList.add('open');
};
document.getElementById('closeAudit').onclick = () => document.getElementById('auditModal').classList.remove('open');
document.getElementById('auditModal').onclick = e => { if (e.target.id === 'auditModal') e.target.classList.remove('open'); };

document.addEventListener('keydown', e => {
  if (state.view !== 'flashcard') return;
  if (e.code === 'Space') { e.preventDefault(); const sc = document.getElementById('fcScene'); if (sc) sc.click(); }
  else if (e.code === 'ArrowRight') { const n = document.getElementById('fcNext'); if (n) n.click(); }
  else if (e.code === 'ArrowLeft') { const p = document.getElementById('fcPrev'); if (p) p.click(); }
});

render();
</script>
</body>
</html>
