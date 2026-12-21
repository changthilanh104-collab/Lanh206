<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Trang Chủ - 1W đến 5W</title>
  <style>
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body {
      margin: 0;
      min-height: 100vh;
      background: #0f172a;
      color: #f8fafc;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
    }
    .wrap {
      width: 100%;
      max-width: 720px;
      background: #1e293b;
      padding: 28px;
      border-radius: 16px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.4);
    }
    h1 { margin: 0 0 6px; text-align: center; font-size: 24px; }
    .sub { margin: 0 0 20px; text-align: center; color: #94a3b8; font-size: 14px; }

    .bar-bg {
      height: 10px;
      background: #0f172a;
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 6px;
    }
    .bar-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #38bdf8, #22c55e);
      transition: width 0.3s ease;
    }
    .bar-text { text-align: right; font-size: 13px; color: #94a3b8; margin-bottom: 20px; }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(115px, 1fr));
      gap: 12px;
      margin-bottom: 18px;
    }
    .card {
      text-decoration: none;
      border-radius: 12px;
      padding: 18px 10px;
      text-align: center;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 6px;
      transition: transform 0.15s, filter 0.15s;
      color: #fff;
    }
    .card.open { background: #0284c7; }
    .card.done { background: #16a34a; }
    .card.open:hover, .card.done:hover { transform: translateY(-3px); filter: brightness(1.08); }
    .card.locked {
      background: #0f172a;
      color: #64748b;
      cursor: not-allowed;
      opacity: 0.75;
    }
    .icon { font-size: 24px; }
    .name { font-size: 18px; font-weight: 800; }
    .desc { font-size: 12px; opacity: 0.9; }
    .status { font-size: 11px; margin-top: 4px; opacity: 0.85; }

    .notice {
      min-height: 22px;
      text-align: center;
      font-size: 14px;
      color: #facc15;
      margin-bottom: 14px;
      font-weight: 500;
    }
    .reset-btn {
      width: 100%;
      padding: 10px;
      border: 0;
      border-radius: 8px;
      background: #334155;
      color: #f8fafc;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
    }
    .reset-btn:hover { background: #475569; }
  </style>
</head>
<body>
  <div class="wrap">
    <h1>Trang Chủ: 1W – 5W</h1>
    <p class="sub">Bấm vào từng trang bé để chạy code bên trong và mở khoá cấp tiếp theo</p>

    <div class="bar-bg"><div class="bar-fill" id="barFill"></div></div>
    <div class="bar-text" id="barText">0 / 5 hoàn thành</div>

    <div class="grid" id="grid"></div>
    <div class="notice" id="notice"></div>

    <button class="reset-btn" id="resetBtn">Đặt lại toàn bộ về 1W</button>
  </div>

  <script>
    const KEY = "progress_5w";
    const PAGES = [
      { w: 1, title: "Bộ đếm click" },
      { w: 2, title: "Tính nhanh" },
      { w: 3, title: "Đoán số" },
      { w: 4, title: "Giải mật mã" },
      { w: 5, title: "Về đích" }
    ];

    function readProgress() {
      let val = 1;
      try {
        const saved = parseInt(localStorage.getItem(KEY) || "1", 10);
        if (!isNaN(saved)) val = saved;
      } catch (e) {}
      return Math.min(Math.max(val, 1), 6);
    }

    function saveProgress(val) {
      try { localStorage.setItem(KEY, String(val)); } catch (e) {}
    }

    // Hỗ trợ cả localStorage và tham số ?unlock= trên URL (tránh mất tiến độ khi mở file://)
    const params = new URLSearchParams(window.location.search);
    const unlockParam = parseInt(params.get("unlock") || "0", 10);
    let progress = readProgress();

    if (!isNaN(unlockParam) && unlockParam >= 1 && unlockParam <= 6 && unlockParam > progress) {
      progress = unlockParam;
      saveProgress(progress);
    }

    const doneCount = Math.min(progress - 1, 5);
    document.getElementById("barFill").style.width = `${(doneCount / 5) * 100}%`;
    document.getElementById("barText").textContent = `${doneCount} / 5 hoàn thành`;

    const grid = document.getElementById("grid");
    const notice = document.getElementById("notice");

    PAGES.forEach((p) => {
      if (p.w <= progress) {
        const isDone = p.w < progress;
        const a = document.createElement("a");
        a.href = `${p.w}w.html?ok=1&p=${progress}`;
        a.className = `card ${isDone ? "done" : "open"}`;
        a.innerHTML = `
          <span class="icon">${isDone ? "✅" : "🔓"}</span>
          <span class="name">${p.w}W</span>
          <span class="desc">${p.title}</span>
          <span class="status">${isDone ? "Đã xong" : "Đang mở"}</span>
        `;
        grid.appendChild(a);
      } else {
        const div = document.createElement("div");
        div.className = "card locked";
        div.innerHTML = `
          <span class="icon">🔒</span>
          <span class="name">${p.w}W</span>
          <span class="desc">${p.title}</span>
          <span class="status">Đang khoá</span>
        `;
        div.addEventListener("click", () => {
          notice.textContent = `Hoàn thành ${p.w - 1}W trước để mở khoá ${p.w}W!`;
        });
        grid.appendChild(div);
      }
    });

    if (progress === 6) {
      notice.textContent = "🎉 Chúc mừng! Bạn đã mở khoá và hoàn thành đủ 1W đến 5W.";
    }

    document.getElementById("resetBtn").addEventListener("click", () => {
      try { localStorage.removeItem(KEY); } catch (e) {}
      window.location.href = "index.html";
    });
  </script>
</body>
</html>
