<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Command Center | التتبع اليومي</title>
    <style>
        :root {
            --bg-dark: #0d1117;
            --card-bg: #161b22;
            --border: #30363d;
            --text-main: #c9d1d9;
            --text-muted: #8b949e;
            --accent: #58a6ff;
            --accent-hover: #3182ce;
            --success: #2ea043;
            --warning: #d29922;
            --danger: #f85149;
            --cyber: #a371f7;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-main);
            line-height: 1.6;
            padding-bottom: 50px;
        }

        /* Lock Screen */
        #lock-screen {
            position: fixed;
            inset: 0;
            background: var(--bg-dark);
            z-index: 9999;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .lock-box {
            background: var(--card-bg);
            border: 1px solid var(--border);
            padding: 30px 25px;
            border-radius: 12px;
            width: 100%;
            max-width: 380px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }

        .lock-box h2 {
            margin-bottom: 10px;
            color: var(--accent);
            font-size: 1.4rem;
        }

        .lock-box p {
            color: var(--text-muted);
            font-size: 0.9rem;
            margin-bottom: 20px;
        }

        input[type="password"] {
            width: 100%;
            padding: 12px;
            background: var(--bg-dark);
            border: 1px solid var(--border);
            border-radius: 8px;
            color: #fff;
            font-size: 1rem;
            margin-bottom: 15px;
            text-align: center;
            letter-spacing: 2px;
        }

        input[type="password"]:focus {
            outline: none;
            border-color: var(--accent);
        }

        button {
            cursor: pointer;
            border: none;
            border-radius: 8px;
            font-weight: 600;
            transition: 0.2s;
        }

        .btn-primary {
            background: var(--accent);
            color: #000;
            padding: 12px 20px;
            width: 100%;
            font-size: 1rem;
        }

        .btn-primary:hover {
            background: var(--accent-hover);
            color: #fff;
        }

        /* Main App */
        #app {
            display: none;
            max-width: 700px;
            margin: 0 auto;
            padding: 15px;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-bottom: 15px;
            border-bottom: 1px solid var(--border);
            margin-bottom: 20px;
        }

        .header-title h1 {
            font-size: 1.3rem;
            color: #fff;
        }

        .header-title span {
            font-size: 0.85rem;
            color: var(--text-muted);
        }

        .header-actions {
            display: flex;
            gap: 8px;
        }

        .btn-icon {
            background: var(--card-bg);
            color: var(--text-main);
            border: 1px solid var(--border);
            padding: 8px 12px;
            font-size: 0.85rem;
        }

        /* Stats & Progress */
        .stats-grid {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 12px;
            margin-bottom: 20px;
        }

        .stat-card {
            background: var(--card-bg);
            border: 1px solid var(--border);
            padding: 15px;
            border-radius: 10px;
        }

        .progress-bar-bg {
            background: var(--bg-dark);
            height: 10px;
            border-radius: 5px;
            margin-top: 10px;
            overflow: hidden;
        }

        .progress-bar-fill {
            background: var(--success);
            height: 100%;
            width: 0%;
            transition: width 0.3s ease;
        }

        .streak-val {
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--warning);
        }

        /* Selectors */
        .controls-section {
            background: var(--card-bg);
            border: 1px solid var(--border);
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 20px;
        }

        .control-group {
            margin-bottom: 12px;
        }

        .control-group:last-child {
            margin-bottom: 0;
        }

        .control-label {
            display: block;
            font-size: 0.85rem;
            color: var(--text-muted);
            margin-bottom: 6px;
        }

        .pill-group {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
        }

        .pill {
            flex: 1;
            min-width: 80px;
            padding: 8px 10px;
            background: var(--bg-dark);
            color: var(--text-muted);
            border: 1px solid var(--border);
            font-size: 0.85rem;
            text-align: center;
        }

        .pill.active {
            background: var(--accent);
            color: #000;
            border-color: var(--accent);
        }

        /* Macros Summary */
        .macros-banner {
            display: flex;
            justify-content: space-around;
            background: rgba(88, 166, 255, 0.1);
            border: 1px solid rgba(88, 166, 255, 0.3);
            padding: 10px;
            border-radius: 8px;
            margin-top: 12px;
            font-size: 0.85rem;
            text-align: center;
        }

        .macros-banner div strong {
            display: block;
            color: #fff;
            font-size: 0.95rem;
        }

        /* Timeline Items */
        .section-title {
            font-size: 1rem;
            color: var(--accent);
            margin: 20px 0 10px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .task-card {
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: 10px;
            padding: 14px;
            margin-bottom: 10px;
            display: flex;
            align-items: flex-start;
            gap: 12px;
            transition: 0.2s;
        }

        .task-card.completed {
            opacity: 0.55;
            border-color: var(--success);
        }

        .task-card.completed .task-title {
            text-decoration: line-through;
        }

        .checkbox {
            width: 22px;
            height: 22px;
            min-width: 22px;
            border-radius: 6px;
            border: 2px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: center;
            margin-top: 2px;
            cursor: pointer;
        }

        .task-card.completed .checkbox {
            background: var(--success);
            border-color: var(--success);
            color: #fff;
        }

        .task-content {
            flex: 1;
        }

        .task-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 4px;
        }

        .task-time {
            font-size: 0.8rem;
            color: var(--accent);
            font-weight: bold;
            background: rgba(88, 166, 255, 0.1);
            padding: 2px 8px;
            border-radius: 4px;
        }

        .task-tag {
            font-size: 0.75rem;
            padding: 2px 6px;
            border-radius: 4px;
            background: var(--bg-dark);
            color: var(--text-muted);
        }

        .tag-cyber { color: var(--cyber); border: 1px solid rgba(163, 113, 247, 0.3); }
        .tag-diet { color: var(--success); border: 1px solid rgba(46, 160, 67, 0.3); }
        .tag-gym { color: var(--warning); border: 1px solid rgba(210, 153, 34, 0.3); }

        .task-title {
            font-size: 1rem;
            font-weight: 600;
            color: #fff;
            margin-bottom: 4px;
        }

        .task-details {
            font-size: 0.88rem;
            color: var(--text-muted);
            white-space: pre-line;
        }

        /* Water Tracker */
        .water-box {
            background: var(--card-bg);
            border: 1px solid var(--border);
            padding: 15px;
            border-radius: 10px;
            margin-top: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .water-controls {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .btn-water {
            background: rgba(88, 166, 255, 0.15);
            color: var(--accent);
            border: 1px solid var(--accent);
            padding: 6px 12px;
            font-size: 0.9rem;
        }

        /* Footer Backup */
        .footer-tools {
            margin-top: 30px;
            padding-top: 20px;
            border-top: 1px solid var(--border);
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .btn-secondary {
            background: var(--card-bg);
            color: var(--text-main);
            border: 1px solid var(--border);
            padding: 10px 14px;
            font-size: 0.85rem;
            flex: 1;
        }

        #error-msg {
            color: var(--danger);
            font-size: 0.85rem;
            margin-top: 10px;
            display: none;
        }
    </style>
</head>
<body>

    <!-- LOCK SCREEN -->
    <div id="lock-screen">
        <div class="lock-box">
            <h2 id="lock-title">🔒 النظام محمي</h2>
            <p id="lock-desc">أدخل كلمة المرور للوصول إلى برنامجك اليومي</p>
            <input type="password" id="pass-input" placeholder="••••••" onkeypress="if(event.key==='Enter') handleAuth()">
            <button class="btn-primary" onclick="handleAuth()" id="lock-btn">دخول</button>
            <div id="error-msg">كلمة المرور غير صحيحة!</div>
        </div>
    </div>

    <!-- MAIN APP -->
    <div id="app">
        <header>
            <div class="header-title">
                <h1>Command Center</h1>
                <span id="current-date-display"></span>
            </div>
            <div class="header-actions">
                <button class="btn-icon" onclick="changeDate(-1)">◀ الأمس</button>
                <button class="btn-icon" onclick="resetToToday()">اليوم</button>
                <button class="btn-icon" onclick="changeDate(1)">غداً ▶</button>
                <button class="btn-icon" onclick="lockApp()" title="قفل">🔒</button>
            </div>
        </header>

        <!-- STATS -->
        <div class="stats-grid">
            <div class="stat-card">
                <div style="display:flex; justify-content:space-between; font-size:0.9rem;">
                    <span>إنجاز اليوم</span>
                    <strong id="progress-text" style="color:var(--success)">0%</strong>
                </div>
                <div class="progress-bar-bg">
                    <div class="progress-bar-fill" id="progress-fill"></div>
                </div>
            </div>
            <div class="stat-card" style="text-align:center;">
                <span style="font-size:0.8rem; color:var(--text-muted); display:block;">الالتزام المتتالي</span>
                <span class="streak-val" id="streak-count">🔥 0</span>
            </div>
        </div>

        <!-- CONTROLS (CARB & WORKOUT) -->
        <div class="controls-section">
            <div class="control-group">
                <span class="control-label">نظام الكارب لهاد النهار (Carb Cycling):</span>
                <div class="pill-group" id="carb-selector">
                    <button class="pill" data-val="high" onclick="setDayConfig('carb', 'high')">عالي (أرجل/ظهر)</button>
                    <button class="pill" data-val="med" onclick="setDayConfig('carb', 'med')">متوسط (علوي)</button>
                    <button class="pill" data-val="low" onclick="setDayConfig('carb', 'low')">منخفض (راحة)</button>
                </div>
            </div>

            <div class="control-group">
                <span class="control-label">حصة التمرين اليوم:</span>
                <div class="pill-group" id="workout-selector">
                    <button class="pill" data-val="push" onclick="setDayConfig('workout', 'push')">Push (دفع)</button>
                    <button class="pill" data-val="pull" onclick="setDayConfig('workout', 'pull')">Pull (سحب)</button>
                    <button class="pill" data-val="legs" onclick="setDayConfig('workout', 'legs')">Legs (أرجل)</button>
                    <button class="pill" data-val="upper" onclick="setDayConfig('workout', 'upper')">Upper</button>
                    <button class="pill" data-val="lower" onclick="setDayConfig('workout', 'lower')">Lower</button>
                    <button class="pill" data-val="rest" onclick="setDayConfig('workout', 'rest')">راحة / كارديو</button>
                </div>
            </div>

            <div class="macros-banner" id="macros-display">
                <!-- Populated by JS -->
            </div>
        </div>

        <!-- WATER TRACKER -->
        <div class="water-box">
            <div>
                <strong style="color:#fff; display:block;">💧 تتبع الماء (الهدف: 4.0 لتر)</strong>
                <span style="font-size:0.85rem; color:var(--accent);" id="water-display">0.0 / 4.0 لتر</span>
            </div>
            <div class="water-controls">
                <button class="btn-water" onclick="addWater(-0.25)">-250ml</button>
                <button class="btn-water" onclick="addWater(0.5)">+500ml</button>
            </div>
        </div>

        <!-- TIMELINE -->
        <div class="section-title">📋 البرنامج اليومي من الاستيقاظ إلى النوم</div>
        <div id="timeline-container"></div>

        <!-- BACKUP & SETTINGS -->
        <div class="footer-tools">
            <button class="btn-secondary" onclick="exportData()">📥 تحميل نسخة احتياطية (JSON)</button>
            <button class="btn-secondary" onclick="document.getElementById('import-file').click()">📤 استرجاع نسخة</button>
            <input type="file" id="import-file" style="display:none" accept=".json" onchange="importData(event)">
            <button class="btn-secondary" onclick="resetPassword()" style="color:var(--warning)">🔑 تغيير كلمة المرور</button>
        </div>
    </div>

    <script>
        // --- SECURITY (SHA-256) ---
        async function hashPassword(password) {
            const encoder = new TextEncoder();
            const data = encoder.encode(password + "_SALT_CC_2026");
            const hashBuffer = await crypto.subtle.digest('SHA-256', data);
            const hashArray = Array.from(new Uint8Array(hashBuffer));
            return hashArray.map(b => b.toString(16).padStart(2, '0')).join('');
        }

        function checkLockState() {
            const savedHash = localStorage.getItem('cc_pass_hash');
            const title = document.getElementById('lock-title');
            const desc = document.getElementById('lock-desc');
            const btn = document.getElementById('lock-btn');

            if (!savedHash) {
                title.innerText = "🛡️ إعداد كلمة مرور جديدة";
                desc.innerText = "اختر كلمة مرور لحماية بياناتك محلياً على هذا الجهاز";
                btn.innerText = "حفظ والدخول";
            } else {
                title.innerText = "🔒 النظام محمي";
                desc.innerText = "أدخل كلمة المرور للوصول إلى برنامجك اليومي";
                btn.innerText = "دخول";
            }
        }

        async function handleAuth() {
            const input = document.getElementById('pass-input').value;
            const errorMsg = document.getElementById('error-msg');
            if (!input || input.length < 3) {
                errorMsg.innerText = "أدخل كلمة مرور من 3 أحرف على الأقل";
                errorMsg.style.display = 'block';
                return;
            }

            const hashed = await hashPassword(input);
            const savedHash = localStorage.getItem('cc_pass_hash');

            if (!savedHash) {
                localStorage.setItem('cc_pass_hash', hashed);
                unlockApp();
            } else if (hashed === savedHash) {
                unlockApp();
            } else {
                errorMsg.innerText = "كلمة المرور غير صحيحة!";
                errorMsg.style.display = 'block';
            }
        }

        function unlockApp() {
            document.getElementById('lock-screen').style.display = 'none';
            document.getElementById('app').style.display = 'block';
            document.getElementById('pass-input').value = '';
            document.getElementById('error-msg').style.display = 'none';
            renderApp();
        }

        function lockApp() {
            document.getElementById('app').style.display = 'none';
            document.getElementById('lock-screen').style.display = 'flex';
            checkLockState();
        }

        function resetPassword() {
            if (confirm("هل تريد فعلاً إعادة تعيين كلمة المرور؟")) {
                localStorage.removeItem('cc_pass_hash');
                lockApp();
            }
        }

        // --- DATA TEMPLATES ---
        const DIET_PLANS = {
            high: {
                macros: { kcal: "2300", p: "165g", c: "280g", f: "55g" },
                breakfast: "80غ شوفان (جاف) + موزة متوسطة (110غ) + 3 بياض بيض + 1 بيضة كاملة + 300ml ماء.",
                lunch: "160غ صدر دجاج مشوي + 220غ أرز أبيض مطبوخ + 150غ خضار + ملعقة صغيرة زيت زيتون (5غ).",
                pre: "خليط السيريال (60غ) مع سكوب واي بروتين (30غ) + 500ml ماء (طاقة سريعة قبل الحصة).",
                post: "150غ صدر دجاج أو سكوب بروتين + 180غ أرز أبيض مطبوخ (أو 2 توست أبيض مع 15غ عسل).",
                dinner: "180غ زبادي يوناني خالي الدسم + 20غ لوز أو جوز + سلطة خضراء خفيفة."
            },
            med: {
                macros: { kcal: "1950", p: "170g", c: "185g", f: "60g" },
                breakfast: "55غ شوفان (جاف) + نصف تفاحة أو 80غ توت + 3 بياض بيض + 2 بيضة كاملة.",
                lunch: "170غ صدر دجاج أو سمك أبيض + 150غ أرز مطبوخ + 150غ خضار + ملعقة زيت زيتون (8غ).",
                pre: "خليط السيريال (45غ) مع سكوب واي بروتين (30غ) + 500ml ماء.",
                post: "140غ صدر دجاج + 120غ أرز أبيض مطبوخ أو بطاطس مشوية.",
                dinner: "180غ زبادي يوناني أو جبن قريش + 25غ مكسرات نيئة + سلطة خضراء."
            },
            low: {
                macros: { kcal: "1600", p: "175g", c: "70g", f: "70g" },
                breakfast: "3 بيضات كاملة + 2 بياض بيض + نصف أفوكادو (60غ) + سبانخ وفلفل أخضر.",
                lunch: "180غ صدر دجاج أو لحم بقري قليل الدهن + 100غ بطاطا حلوة مشوية + 200غ خضار + 10غ زيت زيتون.",
                pre: "سناك العصر: 150غ تونة في الماء + 20غ لوز نيء + خيار وخس.",
                post: "مشي خفيف 30-40 دقيقة (Zone 2) أو استشفاء تام.",
                dinner: "180غ سلمون أو دجاج مشوي + سلطة كبيرة (10غ زيت زيتون) + 150غ زبادي يوناني قبل النوم."
            }
        };

        const WORKOUT_PLANS = {
            push: "بنش برس مائل بالدمبل (4×8-10)\nبنش برس مستوي (3×8-10)\nتفتيح بالكابل (3×12-15)\nرفرفة جانبية (4×12-15)\nتمديد ترايسبس بالحبل (3×10-12)",
            pull: "سحب علوي واسع أو عقلة (4×8-10)\nتجديف بالبار أو الجهاز (4×8-10)\nسحب أرضي قبضة ضيقة (3×10-12)\nفراشة عكسية للكتف الخلفي (3×12-15)\nمرجحة بايسبس (3×10-12)",
            legs: "سكوات بالبار أو هاك سكوات (4×6-10)\nدفع أرجل Leg Press (3×10-12)\nرفرفة أمامي Leg Extension (3×12-15)\nمرجحة خلفي Leg Curl (3×10-12)\nسمانة واقف (4×12-15)",
            upper: "ضغط صدر بالدمبل (3×10-12)\nتجديف بالدمبل بيد واحدة (3×10-12)\nضغط كتف جالس (3×8-12)\nرفرفة جانبية (3×12-15)\nسوبر ست بايسبس + ترايسبس (3×12)",
            lower: "ديدليفت روماني RDL (4×8-10)\nدفع حوض Hip Thrust أو لانجز (3×10-12)\nمرجحة أرجل خلفي جالس (3×12-15)\nسمانة جالس (4×12-15)\nتمارين بطن (3×12-15)",
            rest: "يوم راحة من الحديد: 8,000 إلى 10,000 خطوة مشي خفيف أو 35 دقيقة كارديو على منحدر (Incline Walk) مع إطالات."
        };

        // --- STATE MANAGEMENT ---
        let selectedDate = new Date().toISOString().split('T')[0];

        function getStorage() {
            return JSON.parse(localStorage.getItem('cc_tracker_data') || '{}');
        }

        function saveStorage(data) {
            localStorage.setItem('cc_tracker_data', JSON.stringify(data));
        }

        function getDayData(dateStr) {
            const db = getStorage();
            if (!db[dateStr]) {
                const dayOfWeek = new Date(dateStr).getDay(); // 0 = Sun, 1 = Mon...
                const defaultCarb = [1, 4].includes(dayOfWeek) ? 'high' : ([2, 5].includes(dayOfWeek) ? 'med' : 'low');
                const defaultWo = {1:'push', 2:'pull', 3:'legs', 4:'rest', 5:'upper', 6:'lower', 0:'rest'}[dayOfWeek];
                db[dateStr] = {
                    carb: defaultCarb,
                    workout: defaultWo,
                    water: 0,
                    completed: {}
                };
                saveStorage(db);
            }
            return db[dateStr];
        }

        function setDayConfig(key, value) {
            const db = getStorage();
            const day = getDayData(selectedDate);
            day[key] = value;
            db[selectedDate] = day;
            saveStorage(db);
            renderApp();
        }

        function addWater(amount) {
            const db = getStorage();
            const day = getDayData(selectedDate);
            day.water = Math.max(0, Math.min(6, +(day.water + amount).toFixed(2)));
            db[selectedDate] = day;
            saveStorage(db);
            renderApp();
        }

        function toggleTask(taskId) {
            const db = getStorage();
            const day = getDayData(selectedDate);
            day.completed[taskId] = !day.completed[taskId];
            db[selectedDate] = day;
            saveStorage(db);
            renderApp();
        }

        function changeDate(offset) {
            const d = new Date(selectedDate);
            d.setDate(d.getDate() + offset);
            selectedDate = d.toISOString().split('T')[0];
            renderApp();
        }

        function resetToToday() {
            selectedDate = new Date().toISOString().split('T')[0];
            renderApp();
        }

        // --- RENDERING ---
        function renderApp() {
            document.getElementById('current-date-display').innerText = selectedDate;
            const day = getDayData(selectedDate);
            const diet = DIET_PLANS[day.carb];

            // Update pills
            document.querySelectorAll('#carb-selector .pill').forEach(btn => {
                btn.classList.toggle('active', btn.dataset.val === day.carb);
            });
            document.querySelectorAll('#workout-selector .pill').forEach(btn => {
                btn.classList.toggle('active', btn.dataset.val === day.workout);
            });

            // Macros Banner
            document.getElementById('macros-display').innerHTML = `
                <div><span>السعرات</span><strong>${diet.macros.kcal} kcal</strong></div>
                <div><span>بروتين</span><strong>${diet.macros.p}</strong></div>
                <div><span>كارب</span><strong>${diet.macros.c}</strong></div>
                <div><span>دهون</span><strong>${diet.macros.f}</strong></div>
            `;

            // Water
            document.getElementById('water-display').innerText = `${day.water.toFixed(2)} / 4.00 لتر`;

            // Build Timeline Tasks
            const tasks = [
                { id: 'wake', time: '08:00', tag: 'روتين', tagClass: '', title: 'الاستيقاظ والترطيب الصباحي', desc: '500ml ماء فاتر + رشة ملح بحري + 15 دقيقة بدون هاتف.' },
                { id: 'm1', time: '08:30', tag: 'تغذية', tagClass: 'tag-diet', title: 'الوجبة 1: الإفطار', desc: diet.breakfast },
                { id: 'cyber1', time: '09:30 - 12:30', tag: 'Cyber & Low-Level', tagClass: 'tag-cyber', title: 'جلسة تعلم عميقة (3 ساعات)', desc: 'التركيز على: لغة C (Pointers, Memory Management)، معمارية x86-64 Assembly، أو تحليل الملفات بـ Ghidra / GDB.' },
                { id: 'm2', time: '13:00', tag: 'تغذية', tagClass: 'tag-diet', title: 'الوجبة 2: الغداء', desc: diet.lunch },
                { id: 'rest_mid', time: '14:00 - 15:30', tag: 'استراحة', tagClass: '', title: 'وقت حر / قيلولة / ترفيه محدود', desc: 'سقف السوشيال ميديا (إنستغرام): 30 دقيقة كحد أقصى في اليوم.' },
                { id: 'pre', time: '16:00', tag: 'Pre-Workout', tagClass: 'tag-diet', title: 'الوجبة 3: قبل التمرين', desc: diet.pre },
                { id: 'gym', time: '17:00 - 18:30', tag: 'تدريب', tagClass: 'tag-gym', title: `التمرين اليومي (${day.workout.toUpperCase()})`, desc: WORKOUT_PLANS[day.workout] + '\n💧 اشرب 750ml ماء أثناء الحصة.' },
                { id: 'post', time: '18:45', tag: 'تغذية', tagClass: 'tag-diet', title: 'الوجبة 4: بعد التمرين', desc: diet.post },
                { id: 'cyber2', time: '19:30 - 21:00', tag: 'تطبيق عملي', tagClass: 'tag-cyber', title: 'تطبيق عملي: Crackmes / Linux / Malware Basics', desc: 'تطبيق ما تعلمته صباحاً على تحديات بسيطة أو كتابة كود C من الصفر.' },
                { id: 'm5', time: '21:15', tag: 'تغذية', tagClass: 'tag-diet', title: 'الوجبة 5: العشاء', desc: diet.dinner },
                { id: 'fun', time: '21:45 - 23:15', tag: 'ترفيه', tagClass: '', title: 'وقت الترفيه (Netflix / Gaming)', desc: 'ساعة ونصف للاستمتاع بدون ضغط (فيلم أو ألعاب).' },
                { id: 'sleep', time: '23:30', tag: 'استشفاء', tagClass: '', title: 'إغلاق الشاشات والنوم', desc: '7.5 إلى 8 ساعات نوم ضرورية لحرق الدهون وبناء العضل وتثبيت المعلومات.' }
            ];

            const container = document.getElementById('timeline-container');
            container.innerHTML = '';

            let completedCount = 0;

            tasks.forEach(t => {
                const isDone = !!day.completed[t.id];
                if (isDone) completedCount++;

                const card = document.createElement('div');
                card.className = `task-card ${isDone ? 'completed' : ''}`;
                card.innerHTML = `
                    <div class="checkbox" onclick="toggleTask('${t.id}')">${isDone ? '✓' : ''}</div>
                    <div class="task-content">
                        <div class="task-header">
                            <span class="task-time">${t.time}</span>
                            <span class="task-tag ${t.tagClass}">${t.tag}</span>
                        </div>
                        <div class="task-title">${t.title}</div>
                        <div class="task-details">${t.desc}</div>
                    </div>
                `;
                container.appendChild(card);
            });

            // Update Progress Bar
            const pct = Math.round((completedCount / tasks.length) * 100);
            document.getElementById('progress-text').innerText = `${pct}%`;
            document.getElementById('progress-fill').style.width = `${pct}%`;

            // Calculate Streak
            updateStreak();
        }

        function updateStreak() {
            const db = getStorage();
            let streak = 0;
            let checkDate = new Date();
            
            while (true) {
                const dStr = checkDate.toISOString().split('T')[0];
                const dayData = db[dStr];
                if (dayData && dayData.completed) {
                    const doneCount = Object.values(dayData.completed).filter(Boolean).length;
                    if (doneCount >= 8) { // At least ~65% of daily tasks
                        streak++;
                        checkDate.setDate(checkDate.getDate() - 1);
                        continue;
                    }
                }
                // Allow today to be incomplete without breaking yesterday's streak
                if (dStr === new Date().toISOString().split('T')[0]) {
                    checkDate.setDate(checkDate.getDate() - 1);
                    continue;
                }
                break;
            }
            document.getElementById('streak-count').innerText = `🔥 ${streak} أيام`;
        }

        // --- EXPORT / IMPORT ---
        function exportData() {
            const data = localStorage.getItem('cc_tracker_data') || '{}';
            const blob = new Blob([data], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `tracker-backup-${new Date().toISOString().split('T')[0]}.json`;
            a.click();
        }

        function importData(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const parsed = JSON.parse(e.target.result);
                    localStorage.setItem('cc_tracker_data', JSON.stringify(parsed));
                    alert("تم استرجاع البيانات بنجاح!");
                    renderApp();
                } catch (err) {
                    alert("ملف غير صالح!");
                }
            };
            reader.readAsText(file);
        }

        // Init
        checkLockState();
    </script>
</body>
</html>