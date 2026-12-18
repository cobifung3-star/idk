<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>helpyoustudy</title>
  <style>
    :root {
      --primary: #4f46e5;
      --primary-hover: #4338ca;
      --bg: #f3f4f6;
      --card: #ffffff;
      --text: #1f2937;
      --text-light: #6b7280;
      --correct-bg: #dcfce7;
      --correct-border: #22c55e;
      --correct-text: #166534;
      --wrong-bg: #fee2e2;
      --wrong-border: #ef4444;
      --wrong-text: #991b1b;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      padding: 16px;
      display: flex;
      justify-content: center;
      min-height: 100vh;
    }

    .container {
      width: 100%;
      max-width: 500px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    /* 頂部狀態列 */
    .header {
      background: var(--card);
      padding: 16px;
      border-radius: 16px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.05);
    }

    .title-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
    }

    .title-row h1 {
      font-size: 1.15rem;
      font-weight: 700;
    }

    .stats {
      font-size: 0.85rem;
      display: flex;
      gap: 10px;
      font-weight: 600;
    }

    .stat-correct { color: var(--correct-border); }
    .stat-wrong { color: var(--wrong-border); }

    .progress-bar {
      width: 100%;
      height: 8px;
      background: #e5e7eb;
      border-radius: 99px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      background: var(--primary);
      width: 0%;
      transition: width 0.3s ease;
    }

    /* 題目卡片 */
    .card {
      background: var(--card);
      padding: 20px;
      border-radius: 16px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.06);
    }

    .question-badge {
      display: inline-block;
      background: #e0e7ff;
      color: var(--primary);
      font-size: 0.8rem;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 99px;
      margin-bottom: 12px;
    }

    .question-text {
      font-size: 1.15rem;
      font-weight: 600;
      margin-bottom: 20px;
    }

    /* 選項按鈕 */
    .options {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .option-btn {
      width: 100%;
      text-align: left;
      padding: 14px 16px;
      font-size: 1rem;
      background: #f9fafb;
      border: 2px solid #e5e7eb;
      border-radius: 12px;
      cursor: pointer;
      transition: all 0.2s;
      color: var(--text);
      font-weight: 500;
    }

    .option-btn:active:not(:disabled) {
      transform: scale(0.98);
    }

    .option-btn:disabled {
      cursor: default;
    }

    .option-btn.correct {
      background: var(--correct-bg);
      border-color: var(--correct-border);
      color: var(--correct-text);
    }

    .option-btn.wrong {
      background: var(--wrong-bg);
      border-color: var(--wrong-border);
      color: var(--wrong-text);
    }

    /* 解析框 */
    .explanation {
      margin-top: 20px;
      padding: 14px 16px;
      background: #f8fafc;
      border-left: 4px solid var(--primary);
      border-radius: 8px;
      font-size: 0.95rem;
      display: none;
    }

    .explanation strong {
      display: block;
      margin-bottom: 4px;
      color: var(--primary);
    }

    /* 底部按鈕 */
    .action-btn {
      width: 100%;
      padding: 15px;
      margin-top: 20px;
      font-size: 1.05rem;
      font-weight: 700;
      color: #fff;
      background: var(--primary);
      border: none;
      border-radius: 12px;
      cursor: pointer;
      display: none;
    }

    .action-btn:active {
      background: var(--primary-hover);
      transform: scale(0.99);
    }

    .secondary-btn {
      background: #fff;
      color: var(--text);
      border: 2px solid #d1d5db;
      margin-top: 10px;
    }

    /* 結算畫面 */
    .result-box {
      text-align: center;
      display: none;
    }

    .score-circle {
      width: 110px;
      height: 110px;
      border-radius: 50%;
      background: #e0e7ff;
      color: var(--primary);
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      margin: 16px auto;
      font-weight: 800;
    }

    .score-circle span {
      font-size: 2rem;
      line-height: 1;
    }

    .score-circle small {
      font-size: 0.85rem;
      margin-top: 4px;
    }

    .result-details {
      margin: 16px 0;
      font-size: 0.95rem;
      color: var(--text-light);
    }
  </style>
</head>
<body>

  <div class="container">
    <!-- 頂部狀態與進度條 -->
    <div class="header">
      <div class="title-row">
        <h1>📚 隨身刷題本</h1>
        <div class="stats">
          <span class="stat-correct">✔ <span id="correctCount">0</span></span>
          <span class="stat-wrong">✘ <span id="wrongCount">0</span></span>
        </div>
      </div>
      <div class="progress-bar">
        <div class="progress-fill" id="progressFill"></div>
      </div>
    </div>

    <!-- 測驗區 -->
    <div class="card" id="quizCard">
      <div class="question-badge" id="questionBadge">第 1 / 4 題</div>
      <div class="question-text" id="questionText">題目載入中...</div>
      <div class="options" id="optionsContainer"></div>

      <div class="explanation" id="explanationBox">
        <strong>💡 解析</strong>
        <span id="explanationText"></span>
      </div>

      <button class="action-btn" id="nextBtn" onclick="nextQuestion()">下一題</button>
    </div>

    <!-- 結算畫面 -->
    <div class="card result-box" id="resultCard">
      <h2>🎉 刷題完成！</h2>
      <div class="score-circle">
        <span id="finalPercent">0%</span>
        <small>正確率</small>
      </div>
      <div class="result-details" id="resultDetails"></div>

      <button class="action-btn" id="retryWrongBtn" style="display: block; background: #ef4444;" onclick="retryWrong()">
        🔄 只重做錯題 (<span id="wrongBtnCount">0</span> 題)
      </button>
      <button class="action-btn secondary-btn" style="display: block;" onclick="restartAll()">
        全部重新開始
      </button>
    </div>
  </div>

  <script>
    // ==========================================
    // 📝 這裡是你的題庫！只要修改這裡就能換題目
    // answer 代表正確選項的編號（0=第1個, 1=第2個, 2=第3個, 3=第4個）
    // ==========================================
    const originalQuizData = [
      {
        subject: "數學",
        question: "解一元一次方程：2x + 5 = 17，請問 x 是多少？",
        options: ["5", "6", "7", "8"],
        answer: 1,
        explanation: "移項得 2x = 17 - 5，也就是 2x = 12，兩邊同時除以 2，得出 x = 6。"
      },
      {
        subject: "英文",
        question: "Choose the correct word: She ______ to school by bus every morning.",
        options: ["go", "goes", "going", "went"],
        answer: 1,
        explanation: "主詞 She 是第三人稱單數，加上 every morning 表示現在簡單式，動詞 go 須加上 es 變成 goes。"
      },
      {
        subject: "科學",
        question: "下列哪一種氣體在空氣中所佔的比例最高？",
        options: ["氧氣", "二氧化碳", "氮氣", "氫氣"],
        answer: 2,
        explanation: "空氣中氮氣約佔 78%，氧氣約佔 21%，其餘為氬氣、二氧化碳等氣體。"
      },
      {
        subject: "歷史",
        question: "中國歷史上第一個大一統的帝國是哪一個朝代？",
        options: ["周朝", "秦朝", "漢朝", "唐朝"],
        answer: 1,
        explanation: "西元前 221 年，秦始皇滅六國，建立了中國歷史上第一個大一統的封建帝國——秦朝。"
      }
    ];

    // 系統變數
    let currentQuiz = [];
    let currentIndex = 0;
    let correctCount = 0;
    let wrongQuestions = [];

    // 畫面元素
    const quizCard = document.getElementById('quizCard');
    const resultCard = document.getElementById('resultCard');
    const questionBadge = document.getElementById('questionBadge');
    const questionText = document.getElementById('questionText');
    const optionsContainer = document.getElementById('optionsContainer');
    const explanationBox = document.getElementById('explanationBox');
    const explanationText = document.getElementById('explanationText');
    const nextBtn = document.getElementById('nextBtn');
    const progressFill = document.getElementById('progressFill');
    const correctCountEl = document.getElementById('correctCount');
    const wrongCountEl = document.getElementById('wrongCount');

    // 開始測驗
    function startQuiz(questions) {
      currentQuiz = [...questions];
      currentIndex = 0;
      correctCount = 0;
      wrongQuestions = [];
      
      updateStats();
      quizCard.style.display = 'block';
      resultCard.style.display = 'none';
      loadQuestion();
    }

    // 載入單題
    function loadQuestion() {
      const q = currentQuiz[currentIndex];
      questionBadge.textContent = `${q.subject ? q.subject + ' · ' : ''}第 ${currentIndex + 1} / ${currentQuiz.length} 題`;
      questionText.textContent = q.question;
      
      // 更新進度條
      progressFill.style.width = `${(currentIndex / currentQuiz.length) * 100}%`;

      // 清空並產生選項
      optionsContainer.innerHTML = '';
      explanationBox.style.display = 'none';
      nextBtn.style.display = 'none';

      q.options.forEach((opt, idx) => {
        const btn = document.createElement('button');
        btn.className = 'option-btn';
        btn.textContent = opt;
        btn.onclick = () => selectAnswer(idx, btn);
        optionsContainer.appendChild(btn);
      });
    }

    // 選擇答案
    function selectAnswer(selectedIdx, selectedBtn) {
      const q = currentQuiz[currentIndex];
      const allBtns = optionsContainer.querySelectorAll('.option-btn');
      
      // 停用所有按鈕，避免重複點擊
      allBtns.forEach(btn => btn.disabled = true);

      if (selectedIdx === q.answer) {
        selectedBtn.classList.add('correct');
        correctCount++;
      } else {
        selectedBtn.classList.add('wrong');
        allBtns[q.answer].classList.add('correct'); // 標出正確答案
        wrongQuestions.push(q);
      }

      updateStats();

      // 顯示解析
      explanationText.textContent = q.explanation;
      explanationBox.style.display = 'block';

      // 顯示下一題或看結果按鈕
      nextBtn.textContent = (currentIndex === currentQuiz.length - 1) ? '查看統計結果' : '下一題';
      nextBtn.style.display = 'block';
    }

    // 更新頂部數據
    function updateStats() {
      correctCountEl.textContent = correctCount;
      wrongCountEl.textContent = wrongQuestions.length;
    }

    // 下一題
    function nextQuestion() {
      currentIndex++;
      if (currentIndex < currentQuiz.length) {
        loadQuestion();
      } else {
        showResult();
      }
    }

    // 顯示結算畫面
    function showResult() {
      progressFill.style.width = '100%';
      quizCard.style.display = 'none';
      resultCard.style.display = 'block';

      const total = currentQuiz.length;
      const percent = Math.round((correctCount / total) * 100);
      document.getElementById('finalPercent').textContent = `${percent}%`;
      document.getElementById('resultDetails').textContent = `總共 ${total} 題，答對 ${correctCount} 題，答錯 ${wrongQuestions.length} 題。`;

      const retryBtn = document.getElementById('retryWrongBtn');
      if (wrongQuestions.length > 0) {
        retryBtn.style.display = 'block';
        document.getElementById('wrongBtnCount').textContent = wrongQuestions.length;
      } else {
        retryBtn.style.display = 'none';
      }
    }

    // 只重做錯題
    function retryWrong() {
      startQuiz(wrongQuestions);
    }

    // 全部重來
    function restartAll() {
      startQuiz(originalQuizData);
    }

    // 網頁打開時自動開始
    startQuiz(originalQuizData);
  </script>
</body>
</html>