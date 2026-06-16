<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes, viewport-fit=cover">
    <title>陆辛&ixin的休time</title>
    <style>
        * {
            user-select: none;
            -webkit-tap-highlight-color: transparent;
            box-sizing: border-box;
        }

        body {
            margin: 0;
            min-height: 100vh;
            background: #0a0418;
            font-family: 'Segoe UI', 'Poppins', 'Quicksand', system-ui, -apple-system, 'Segoe UI Emoji', sans-serif;
            padding: 12px;
            display: flex;
            justify-content: center;
            align-items: flex-start;
            position: relative;
            overflow-x: hidden;
        }

        /* 动态黑紫爱心网格背景 */
        .dynamic-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
            pointer-events: none;
            background: radial-gradient(circle at 40% 50%, #0e0722, #020006);
            overflow: hidden;
        }

        .floating-heart {
            position: absolute;
            color: rgba(90, 40, 120, 0.35);
            font-size: 26px;
            user-select: none;
            animation: floatHeart 12s infinite linear;
            opacity: 0.5;
            font-family: 'Segoe UI', 'Arial', sans-serif;
        }

        @keyframes floatHeart {
            0% {
                transform: translateY(100vh) rotate(0deg);
                opacity: 0.3;
            }
            50% {
                opacity: 0.7;
            }
            100% {
                transform: translateY(-20vh) rotate(360deg);
                opacity: 0.1;
            }
        }

        /* 主游戏面板 */
        .game-card {
            position: relative;
            z-index: 2;
            background: rgba(12, 5, 28, 0.78);
            backdrop-filter: blur(12px);
            border-radius: 68px 56px 80px 56px;
            box-shadow: 0 25px 40px rgba(0, 0, 0, 0.7), inset 0 1px 1px rgba(255, 150, 255, 0.2);
            padding: 16px 18px 28px;
            border: 1.5px solid #5a2c8e;
            max-width: 650px;
            width: 100%;
            margin: 0 auto;
        }

        /* ===== 标题区域 — 显示在界面最上方 ===== */
        .game-title {
            text-align: center;
            font-size: 1.8rem;
            font-weight: 700;
            color: #f0d6ff;
            text-shadow: 0 0 20px #a06eff, 0 0 60px #5a2c8e, 0 4px 8px black;
            padding: 6px 0 14px 0;
            letter-spacing: 2px;
            font-family: 'Poppins', 'Segoe UI', 'Quicksand', system-ui, sans-serif;
            word-break: keep-all;
            border-bottom: 1px solid rgba(150, 80, 255, 0.25);
            margin-bottom: 12px;
        }
        .game-title .amp {
            color: #c28aff;
        }

        /* 头部区域 — 关卡/分数/按钮 */
        .love-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: #1e113fcc;
            padding: 8px 16px;
            border-radius: 60px;
            margin-bottom: 16px;
            border: 1px solid #9147ff;
            flex-wrap: wrap;
            gap: 10px;
            backdrop-filter: blur(4px);
        }

        .level-badge {
            background: linear-gradient(145deg, #341f5e, #1f0f42);
            padding: 6px 18px;
            border-radius: 50px;
            color: #f1d5ff;
            font-weight: bold;
            font-size: 1.1rem;
            box-shadow: inset 0 1px 2px #b77eff40, 0 4px 12px black;
            display: flex;
            align-items: center;
            gap: 4px;
        }
        .level-badge span:first-child {
            display: none;
        }
        .plain-level-text {
            display: inline-flex;
            align-items: center;
            gap: 4px;
        }

        .score-panel {
            background: #150c32;
            padding: 6px 16px;
            border-radius: 50px;
            color: #e7c5ff;
            font-weight: bold;
            font-size: 1.1rem;
            display: flex;
            align-items: center;
            gap: 6px;
            box-shadow: inset 0 0 0 1px #a06eff, 0 5px 10px black;
        }

        .action-buttons {
            display: flex;
            gap: 10px;
        }

        .heart-btn {
            background: #2e1a56;
            border: none;
            font-weight: bold;
            color: #ffccff;
            padding: 6px 16px;
            border-radius: 50px;
            font-family: inherit;
            font-size: 0.85rem;
            cursor: pointer;
            box-shadow: 0 4px 0 #120a24;
            transition: 0.07s linear;
            display: flex;
            align-items: center;
            gap: 4px;
        }

        .heart-btn:active {
            transform: translateY(2px);
            box-shadow: 0 1px 0 #120a24;
        }

        /* 网格区域 */
        .grid-wrapper {
            display: flex;
            justify-content: center;
            margin: 8px 0 14px;
        }

        .game-grid {
            display: grid;
            gap: 12px;
            background: rgba(0, 0, 0, 0.45);
            padding: 18px;
            border-radius: 60px;
            box-shadow: 0 0 0 2px #683fcb, inset 0 0 20px rgba(0, 0, 0, 0.6);
        }

        .card {
            width: 70px;
            height: 70px;
            background: #241d42;
            border-radius: 28px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.12s ease;
            box-shadow: 0 7px 0 #0f0827;
            border: 1px solid #aa7eff;
            position: relative;
        }

        .card img {
            width: 82%;
            height: 82%;
            object-fit: contain;
            filter: drop-shadow(0 2px 4px black);
            pointer-events: none;
        }

        .card.selected {
            background: #7a47d1;
            box-shadow: 0 0 0 3px #f0bcff, 0 5px 0 #3e1f7a;
            transform: scale(0.96);
            border-color: #ffbbea;
        }

        .card.eliminate-anim {
            animation: vanishHeart 0.22s cubic-bezier(0.34, 1.2, 0.64, 1);
        }

        @keyframes vanishHeart {
            0% { transform: scale(1); opacity: 1; background: #ae7aff; box-shadow: 0 0 15px #ff95ed; }
            100% { transform: scale(0.7); opacity: 0; background: #ff54e0; }
        }

        .message-love {
            background: #1e123eb3;
            border-radius: 60px;
            padding: 8px 14px;
            text-align: center;
            margin-top: 12px;
            font-size: 0.85rem;
            color: #eaceff;
            backdrop-filter: blur(4px);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            border: 1px solid #9d6eff;
        }

        /* 移动端适配 */
        @media (max-width: 550px) {
            .card { width: 58px; height: 58px; }
            .game-grid { gap: 10px; padding: 14px; }
            .heart-btn { padding: 5px 12px; font-size: 0.75rem; }
            .level-badge, .score-panel { font-size: 0.95rem; padding: 4px 12px; }
            .game-title { font-size: 1.4rem; padding: 4px 0 10px; }
        }

        @media (max-width: 420px) {
            .card { width: 48px; height: 48px; }
            .game-grid { gap: 8px; padding: 12px; }
            .game-title { font-size: 1.2rem; }
        }

        /* 通关弹窗 */
        .modal-love {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.82);
            backdrop-filter: blur(12px);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            font-family: inherit;
        }
        .modal-card-love {
            background: #1d0f42;
            border-radius: 70px;
            padding: 32px 28px;
            text-align: center;
            max-width: 290px;
            width: 80%;
            border: 2px solid #be94ff;
            box-shadow: 0 0 40px rgba(130, 0, 255, 0.4);
            animation: bouncePop 0.3s ease;
        }
        @keyframes bouncePop {
            0% { transform: scale(0.7); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }
        .modal-card-love h3 { color: #ffc4f0; font-size: 1.9rem; margin: 5px 0; }
        .modal-card-love p { color: #e2bcff; font-size: 1.1rem; }
        .next-love-btn {
            background: #b87eff;
            border: none;
            color: #1b0a33;
            font-weight: bold;
            font-size: 1.2rem;
            padding: 8px 28px;
            border-radius: 40px;
            margin-top: 18px;
            cursor: pointer;
        }
    </style>
</head>
<body>
<div class="dynamic-bg" id="dynamicBg"></div>

<div class="game-card">
    <!-- ===== 标题展示在界面最上方 ===== -->
    <div class="game-title">陆辛<span class="amp">&amp;</span>ixin的休time</div>

    <div class="love-header">
        <div class="level-badge">
            <span class="plain-level-text">第 <span id="levelValue">1</span> 关</span>
        </div>
        <div class="score-panel">
            💜 得分 <span id="scoreValue">0</span> 💜
        </div>
        <div class="action-buttons">
            <button class="heart-btn" id="shuffleBtn">🖤 洗牌 🖤</button>
            <button class="heart-btn" id="resetBtn">♾️ 重来 ♾️</button>
        </div>
    </div>

    <div class="grid-wrapper">
        <div class="game-grid" id="gameGrid"></div>
    </div>

    <div class="message-love">
        <span>🖤</span> 点击相邻相同图案消除 · 清空所有卡片闯关 <span>🖤</span>
    </div>
</div>

<script>
    // ============================================================
    // ⭐ 专属9张图片链接（已替换为您提供的链接）⭐
    // ============================================================
    const FIXED_IMAGES = [
        "https://s41.ax1x.com/2026/06/16/pmlx5dA.png",
        "https://s41.ax1x.com/2026/06/16/pmlx4Zd.png",
        "https://s41.ax1x.com/2026/06/16/pmlxfqH.png",
        "https://s41.ax1x.com/2026/06/16/pmlxRMD.png",
        "https://s41.ax1x.com/2026/06/16/pmlxWse.png",
        "https://s41.ax1x.com/2026/06/16/pmlxIII.png",
        "https://s41.ax1x.com/2026/06/16/pmlx7JP.png",
        "https://s41.ax1x.com/2026/06/16/pmlxTit.png",
        "https://s41.ax1x.com/2026/06/16/pmlxHRf.png"
    ];

    // ============================================================
    // 游戏逻辑
    // ============================================================
    let currentLevel = 1;
    let currentScore = 0;
    let targetScore = 0;
    let rows = 4, cols = 4;
    let gridData = [];
    let selectedRow = -1, selectedCol = -1;
    let lock = false;

    const gridContainer = document.getElementById('gameGrid');
    const levelSpan = document.getElementById('levelValue');
    const scoreSpan = document.getElementById('scoreValue');
    const shuffleBtn = document.getElementById('shuffleBtn');
    const resetBtn = document.getElementById('resetBtn');

    function showMessage(msg) {
        const msgDiv = document.querySelector('.message-love');
        if (!msgDiv) return;
        msgDiv.innerHTML = `<span>🖤</span> ${msg} <span>🖤</span>`;
        setTimeout(() => {
            if (msgDiv.innerHTML === `<span>🖤</span> ${msg} <span>🖤</span>`)
                msgDiv.innerHTML = `<span>🖤</span> 点击相邻相同图案消除 · 清空所有卡片闯关 <span>🖤</span>`;
        }, 1800);
    }

    function updateUI() {
        scoreSpan.innerText = currentScore;
        levelSpan.innerText = currentLevel;
    }

    function configureLevel() {
        if (currentLevel === 1) { rows = 4; cols = 4; }
        else if (currentLevel === 2) { rows = 4; cols = 5; }
        else if (currentLevel === 3) { rows = 5; cols = 5; }
        else if (currentLevel >= 3 && currentLevel <= 4) { rows = 5; cols = 6; }
        else { rows = 6; cols = 6; }
        let total = rows * cols;
        if (total % 2 !== 0) {
            if (cols % 2 === 0) rows += 1;
            else cols += 1;
            rows = Math.min(rows, 7);
            cols = Math.min(cols, 7);
        }
        const totalPairs = (rows * cols) / 2;
        targetScore = totalPairs * 10;
    }

    function initNewGrid() {
        const totalCells = rows * cols;
        const pairCount = totalCells / 2;
        const iconTypesCount = Math.min(FIXED_IMAGES.length, pairCount);
        let pool = [];
        let baseEach = Math.floor(pairCount / iconTypesCount);
        let remainder = pairCount % iconTypesCount;
        for (let i = 0; i < iconTypesCount; i++) {
            let numPairs = baseEach + (i < remainder ? 1 : 0);
            for (let p = 0; p < numPairs; p++) {
                pool.push(i);
                pool.push(i);
            }
        }
        while (pool.length < totalCells) pool.push(0, 0);
        if (pool.length > totalCells) pool = pool.slice(0, totalCells);
        for (let i = pool.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [pool[i], pool[j]] = [pool[j], pool[i]];
        }
        gridData = [];
        let idx = 0;
        for (let i = 0; i < rows; i++) {
            gridData[i] = [];
            for (let j = 0; j < cols; j++) {
                gridData[i][j] = pool[idx++];
            }
        }
    }

    function renderGrid() {
        gridContainer.style.gridTemplateColumns = `repeat(${cols}, minmax(0, 1fr))`;
        gridContainer.innerHTML = '';
        for (let i = 0; i < rows; i++) {
            for (let j = 0; j < cols; j++) {
                const val = gridData[i][j];
                const card = document.createElement('div');
                card.className = 'card';
                if (selectedRow === i && selectedCol === j) card.classList.add('selected');
                if (val !== -1 && val !== undefined) {
                    const img = document.createElement('img');
                    img.src = FIXED_IMAGES[val % FIXED_IMAGES.length];
                    img.alt = "icon";
                    img.onerror = () => { img.src = FIXED_IMAGES[0]; };
                    card.appendChild(img);
                } else {
                    card.style.background = "#1c0f38";
                    card.style.boxShadow = "inset 0 0 0 1px #774fcf";
                }
                card.setAttribute('data-row', i);
                card.setAttribute('data-col', j);
                card.addEventListener('click', (function (row, col) {
                    return function () { onCardClick(row, col); };
                })(i, j));
                gridContainer.appendChild(card);
            }
        }
    }

    function applyGravityAndRefill() {
        for (let c = 0; c < cols; c++) {
            let columnVals = [];
            for (let r = rows - 1; r >= 0; r--) {
                if (gridData[r][c] !== -1) {
                    columnVals.push(gridData[r][c]);
                }
            }
            let missing = rows - columnVals.length;
            for (let i = 0; i < missing; i++) {
                const randType = Math.floor(Math.random() * FIXED_IMAGES.length);
                columnVals.unshift(randType);
            }
            for (let r = 0; r < rows; r++) {
                gridData[r][c] = columnVals[rows - 1 - r];
            }
        }
    }

    async function tryEliminate(pos1, pos2) {
        const [r1, c1] = pos1;
        const [r2, c2] = pos2;
        if (gridData[r1][c1] === -1 || gridData[r2][c2] === -1) return false;
        if (gridData[r1][c1] !== gridData[r2][c2]) return false;
        const isAdj = (Math.abs(r1 - r2) + Math.abs(c1 - c2)) === 1;
        if (!isAdj) return false;

        const card1 = document.querySelector(`.card[data-row='${r1}'][data-col='${c1}']`);
        const card2 = document.querySelector(`.card[data-row='${r2}'][data-col='${c2}']`);
        if (card1) card1.classList.add('eliminate-anim');
        if (card2) card2.classList.add('eliminate-anim');
        await new Promise(r => setTimeout(r, 160));

        gridData[r1][c1] = -1;
        gridData[r2][c2] = -1;
        currentScore += 10;
        updateUI();
        if (card1) card1.classList.remove('eliminate-anim');
        if (card2) card2.classList.remove('eliminate-anim');

        applyGravityAndRefill();
        selectedRow = -1;
        selectedCol = -1;
        renderGrid();
        checkLevelComplete();
        return true;
    }

    function checkLevelComplete() {
        let remaining = 0;
        for (let i = 0; i < rows; i++) {
            for (let j = 0; j < cols; j++) {
                if (gridData[i][j] !== -1) remaining++;
            }
        }
        if (remaining === 0) {
            levelCompleteModal();
        } else if (remaining > 0 && !hasAnyAdjacentMatch()) {
            showMessage("🖤 没有相邻相同卡片了，点击洗牌继续～ 🖤");
        }
    }

    function hasAnyAdjacentMatch() {
        for (let i = 0; i < rows; i++) {
            for (let j = 0; j < cols; j++) {
                if (gridData[i][j] === -1) continue;
                const val = gridData[i][j];
                if (i + 1 < rows && gridData[i + 1][j] === val) return true;
                if (j + 1 < cols && gridData[i][j + 1] === val) return true;
            }
        }
        return false;
    }

    function shuffleBoard() {
        if (lock) return;
        let items = [];
        for (let i = 0; i < rows; i++) {
            for (let j = 0; j < cols; j++) {
                if (gridData[i][j] !== -1) {
                    items.push(gridData[i][j]);
                }
            }
        }
        for (let i = items.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [items[i], items[j]] = [items[j], items[i]];
        }
        let idx = 0;
        for (let i = 0; i < rows; i++) {
            for (let j = 0; j < cols; j++) {
                if (gridData[i][j] !== -1) {
                    gridData[i][j] = items[idx++];
                }
            }
        }
        selectedRow = -1;
        selectedCol = -1;
        renderGrid();
        showMessage("🖤 暗夜洗牌完成，继续消除！ 🖤");
        if (!hasAnyAdjacentMatch()) showMessage("⚠️ 暂时无相邻配对，可再洗牌一次");
    }

    function resetCurrentLevel() {
        if (lock) return;
        currentScore = 0;
        updateUI();
        initNewGrid();
        selectedRow = -1;
        selectedCol = -1;
        renderGrid();
        showMessage("♾️ 重来本关，黑心之力回归 ♾️");
    }

    async function onCardClick(row, col) {
        if (lock) return;
        if (gridData[row][col] === -1) return;
        if (selectedRow === -1 && selectedCol === -1) {
            selectedRow = row;
            selectedCol = col;
            renderGrid();
            return;
        }
        const sRow = selectedRow, sCol = selectedCol;
        if (sRow === row && sCol === col) {
            selectedRow = -1;
            selectedCol = -1;
            renderGrid();
            return;
        }
        lock = true;
        const success = await tryEliminate([sRow, sCol], [row, col]);
        lock = false;
        if (!success) {
            selectedRow = row;
            selectedCol = col;
            renderGrid();
            showMessage("❌ 需要相邻且图案相同哦～ 🖤", true);
        } else {
            renderGrid();
        }
    }

    function levelCompleteModal() {
        if (lock) return;
        lock = true;
        const modalDiv = document.createElement('div');
        modalDiv.className = 'modal-love';
        let isFinal = (currentLevel >= 5);
        modalDiv.innerHTML = `
            <div class="modal-card-love">
                <h3>🖤 通关 🖤</h3>
                <p>第 ${currentLevel} 关完成！<br>${isFinal ? '⭐ 暗夜领主毕业 ⭐' : '进入下一关'}</p>
                <button class="next-love-btn" id="nextLevelLoveBtn">${isFinal ? '🎉 完美谢幕 🎉' : '➡️ 下一关 ⬅️'}</button>
            </div>
        `;
        document.body.appendChild(modalDiv);
        const nextBtn = document.getElementById('nextLevelLoveBtn');
        nextBtn.onclick = () => {
            modalDiv.remove();
            if (isFinal) {
                showMessage("🖤💜 恭喜通关全部！刷新可再玩 💜🖤");
                lock = false;
                return;
            }
            currentLevel++;
            currentScore = 0;
            updateUI();
            configureLevel();
            initNewGrid();
            selectedRow = -1;
            selectedCol = -1;
            renderGrid();
            lock = false;
            showMessage(`💜 进入第 ${currentLevel} 关，清空所有卡片闯关！ 💜`);
        };
    }

    function createDynamicHearts() {
        const bgContainer = document.getElementById('dynamicBg');
        if (!bgContainer) return;
        const heartSymbols = ['🖤', '💜', '🖤', '💗', '🖤', '♠️', '🖤', '💟'];
        for (let i = 0; i < 45; i++) {
            const heart = document.createElement('div');
            heart.className = 'floating-heart';
            heart.innerText = heartSymbols[Math.floor(Math.random() * heartSymbols.length)];
            const size = Math.floor(Math.random() * 28) + 18;
            heart.style.fontSize = size + 'px';
            heart.style.left = Math.random() * 100 + '%';
            heart.style.animationDuration = 10 + Math.random() * 15 + 's';
            heart.style.animationDelay = Math.random() * 8 + 's';
            heart.style.opacity = 0.2 + Math.random() * 0.5;
            bgContainer.appendChild(heart);
        }
    }

    function initGame() {
        configureLevel();
        initNewGrid();
        selectedRow = -1;
        selectedCol = -1;
        currentScore = 0;
        updateUI();
        renderGrid();
        lock = false;
        createDynamicHearts();
    }

    shuffleBtn.addEventListener('click', () => shuffleBoard());
    resetBtn.addEventListener('click', () => resetCurrentLevel());

    initGame();
</script>
</body>
</html>
# -ixin-time
