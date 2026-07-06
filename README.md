<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
    <title>ابر سامانه مدیریت تردد هوشمند سالن مطالعه | نسخه هیبریدی نهایی</title>
    <link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@200;300;400;500;600;700;800;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    
    <style>
        :root {
            --bg-main: #f4f7fc;
            --bg-card: #ffffff;
            --text-main: #2d3748;
            --text-muted: #718096;
            --border-color: #e2e8f0;
            --primary: linear-gradient(135deg, #3182ce, #2b6cb0);
            --success: linear-gradient(135deg, #48bb78, #38a169);
            --danger: linear-gradient(135deg, #f56565, #e53e3e);
            --warning: linear-gradient(135deg, #ed8936, #dd6b20);
            --accent: linear-gradient(135deg, #9f7aea, #805ad5);
            --shadow: 0 10px 25px rgba(0, 0, 0, 0.05);
            --radius-lg: 24px; --radius-md: 16px; --radius-sm: 12px;
            --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        [data-theme="dark"] {
            --bg-main: #0f172a; --bg-card: #1e293b; --text-main: #f1f5f9; --text-muted: #94a3b8; --border-color: #334155;
            --shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        }

        * { box-sizing: border-box; margin: 0; padding: 0; font-family: "Vazirmatn", tahoma, sans-serif; }
        body { background-color: var(--bg-main); color: var(--text-main); padding-bottom: 140px; transition: var(--transition); min-height: 100vh; overflow-x: hidden; }
        .container { max-width: 1300px; margin: 0 auto; padding: 20px; }

        @keyframes slideUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
        .page { display: none; animation: slideUp 0.5s cubic-bezier(0.4, 0, 0.2, 1) forwards; }
        .page.active { display: block; }

        .card { background: var(--bg-card); border-radius: var(--radius-lg); padding: 24px; margin-bottom: 24px; box-shadow: var(--shadow); border: 1px solid var(--border-color); transition: var(--transition); }
        h1, h2, h3, h4 { font-weight: 700; margin-bottom: 16px; display: flex; align-items: center; gap: 10px; }

        .form-group { margin-bottom: 16px; position: relative; }
        .form-group label { display: block; margin-bottom: 6px; font-size: 13px; font-weight: 600; color: var(--text-muted); }
        input, select { width: 100%; padding: 14px 16px; border-radius: var(--radius-md); border: 2px solid var(--border-color); background: var(--bg-main); color: var(--text-main); font-size: 14px; outline: none; }
        input:focus, select:focus { border-color: #3182ce; }

        button { width: 100%; padding: 14px 20px; border: none; border-radius: var(--radius-md); background: var(--primary); color: #ffffff; font-size: 14px; font-weight: 700; cursor: pointer; transition: var(--transition); display: inline-flex; align-items: center; justify-content: center; gap: 8px; }
        button:hover { transform: translateY(-2px); }
        button.ok { background: var(--success); } button.bad { background: var(--danger); } button.warn { background: var(--warning); } button.accent { background: var(--accent); }
        button.secondary { background: var(--bg-main); color: var(--text-main); border: 2px solid var(--border-color); }

        .nav-wrapper { position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%); width: 95%; max-width: 850px; z-index: 999; }
        .nav-container { background: rgba(var(--bg-card) == #ffffff ? 255 : 30, var(--bg-card) == #ffffff ? 255 : 41, var(--bg-card) == #ffffff ? 255 : 59, 0.85); backdrop-filter: blur(16px); border: 1px solid var(--border-color); padding: 12px 20px; border-radius: 40px; box-shadow: 0 20px 40px rgba(0,0,0,0.15); display: flex; gap: 6px; overflow-x: auto; justify-content: space-between; align-items: center; }
        .nav-container button { width: auto; padding: 10px 16px; font-size: 13px; border-radius: 30px; white-space: nowrap; flex: 1; background: transparent; color: var(--text-main); box-shadow: none; }
        .nav-container button.active-nav { background: var(--primary); color: white; font-weight: 700; }

        .header-panel { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; flex-wrap: wrap; gap: 12px; }
        .brand { display: flex; align-items: center; gap: 12px; font-size: 22px; font-weight: 900; color: #3182ce; }
        .sys-widgets { display: flex; gap: 8px; align-items: center; }
        .widget-btn { width: 44px; height: 44px; padding: 0; border-radius: 50%; background: var(--bg-card); color: var(--text-main); border: 1px solid var(--border-color); }

        .motion-overlay { position: fixed; inset: 0; background: rgba(15, 23, 42, 0.85); backdrop-filter: blur(12px); z-index: 99999; display: flex; align-items: center; justify-content: center; transition: var(--transition); opacity: 1; }
        .motion-overlay.hidden { opacity: 0; pointer-events: none; }
        .motion-card { background: var(--bg-card); padding: 40px; border-radius: var(--radius-lg); text-align: center; max-width: 450px; width: 90%; transform: scale(0.9); animation: popIn 0.4s forwards; }
        @keyframes popIn { to { transform: scale(1); } }
        .motion-card i { font-size: 70px; margin-bottom: 20px; }
        .motion-overlay.in i { color: #48bb78; } .motion-overlay.out i { color: #f56565; } .motion-overlay.error i { color: #ed8936; }

        .interactive-list { max-height: 350px; overflow-y: auto; border: 2px solid var(--border-color); border-radius: var(--radius-md); margin-top: 12px; background: var(--bg-main); }
        .interactive-item { padding: 14px 18px; border-bottom: 1px solid var(--border-color); display: flex; justify-content: space-between; align-items: center; cursor: pointer; background: var(--bg-card); }
        .interactive-item.selected { background: rgba(49, 130, 206, 0.12); border-right: 5px solid #3182ce; }

        .badge { padding: 4px 12px; border-radius: 20px; font-size: 12px; font-weight: 700; background: var(--bg-main); color: var(--text-main); }
        .badge.primary { background: #ebf8ff; color: #2b6cb0; } .badge.success { background: #c6f6d5; color: #22543d; } .badge.danger { background: #fed7d7; color: #742a2a; }

        .toast-box { position: fixed; top: 20px; left: 20px; z-index: 10000; display: flex; flex-direction: column; gap: 10px; max-width: 350px; width: 100%; }
        .toast { background: var(--bg-card); border-left: 5px solid #3182ce; padding: 16px; border-radius: var(--radius-sm); box-shadow: var(--shadow); display: flex; align-items: center; gap: 12px; animation: slideInLeft 0.3s forwards; }
        @keyframes slideInLeft { from { transform: translateX(-100%); opacity:0; } to { transform: translateX(0); opacity:1; } }

        .dashboard-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 16px; margin-bottom: 24px; }
        .stat-mini-card { background: var(--bg-card); padding: 20px; border-radius: var(--radius-md); border: 1px solid var(--border-color); display: flex; align-items: center; justify-content: space-between; }
        .stat-mini-card .icon { width: 50px; height: 50px; border-radius: var(--radius-sm); display: flex; align-items: center; justify-content: center; font-size: 24px; }

        .terminal-report { background: #1e293b; color: #38bdf8; padding: 20px; border-radius: var(--radius-md); overflow-x: auto; direction: rtl; text-align: right; white-space: pre-wrap; line-height: 1.8; border: 3px solid #0f172a; }
        .flex-row-layout { display: flex; gap: 12px; flex-wrap: wrap; } .flex-row-layout > * { flex: 1; min-width: 200px; }
    </style>
</head>
<body>

<div id="toastContainer" class="toast-box"></div>

<div id="motionOverlay" class="motion-overlay">
    <div class="motion-card">
        <i id="motionIcon" class="fa-solid fa-spinner fa-spin"></i>
        <h2 id="motionHeadline">در حال احراز هویت اولیه سیستم...</h2>
        <p id="motionSubline" style="margin-top: 10px; font-weight: 500; color: var(--text-muted);"></p>
    </div>
</div>

<div class="container">
    <div class="header-panel">
        <div class="brand">
            <i class="fa-solid fa-shield-halved"></i>
            <span>سامانه تردد هیبریدی کتابخانه</span>
            <span id="systemRoleBadge" class="badge primary" style="display:none;">مهمان</span>
        </div>
        <div class="sys-widgets">
            <span id="serverStatusBadge" class="badge warn" style="font-size:10px; margin-left: 10px;">در حال بررسی سرور...</span>
            <button class="widget-btn" id="themeToggleBtn"><i class="fa-solid fa-moon"></i></button>
            <span id="liveClockDisplay" style="font-weight: 800; font-size: 14px; margin-right: 6px;">--:--:--</span>
        </div>
    </div>

    <div id="page_login" class="page active">
        <div class="card" style="max-width: 500px; margin: 60px auto;">
            <div style="text-align: center; margin-bottom: 20px;">
                <i class="fa-solid fa-lock-open" style="font-size: 44px; color: #3182ce;"></i>
                <h2 style="margin-top: 10px;">ورود پورتال مرکزی</h2>
            </div>
            <div class="form-group">
                <label>شناسه کاربری (کد ملی)</label>
                <input type="text" id="input_username" placeholder="مثال: 0960072144">
            </div>
            <div class="form-group">
                <label>رمز عبور</label>
                <input type="password" id="input_password" placeholder="••••••••">
            </div>
            <button id="action_submit_login" class="ok"><i class="fa-solid fa-right-to-bracket"></i> ورود</button>
        </div>
    </div>

    <div id="page_dashboard" class="page">
        <div class="dashboard-grid">
            <div class="stat-mini-card">
                <div>
                    <p style="color: var(--text-muted); font-size: 13px; font-weight:600;">کل دانش‌آموزان</p>
                    <h2 id="widget_stat_total" style="margin-bottom:0; font-size: 28px;">0</h2>
                </div>
                <div class="icon" style="background: #ebf8ff; color: #3182ce;"><i class="fa-solid fa-users"></i></div>
            </div>
            <div class="stat-mini-card">
                <div>
                    <p style="color: var(--text-muted); font-size: 13px; font-weight:600;">حاضر در سالن</p>
                    <h2 id="widget_stat_present" style="margin-bottom:0; font-size: 28px; color: #38a169;">0</h2>
                </div>
                <div class="icon" style="background: #c6f6d5; color: #38a169;"><i class="fa-solid fa-door-open"></i></div>
            </div>
            <div class="stat-mini-card">
                <div>
                    <p style="color: var(--text-muted); font-size: 13px; font-weight:600;">غایبین امروز</p>
                    <h2 id="widget_stat_absent" style="margin-bottom:0; font-size: 28px; color: #e53e3e;">0</h2>
                </div>
                <div class="icon" style="background: #fed7d7; color: #e53e3e;"><i class="fa-solid fa-user-slash"></i></div>
            </div>
        </div>
        <div class="flex-row-layout">
            <div class="card" style="flex: 2;">
                <h3><i class="fa-solid fa-chart-pie"></i> مانیتورینگ سالن</h3>
                <div style="position: relative; height:250px; width:100%;"><canvas id="dashboardAnalyticsChart"></canvas></div>
            </div>
        </div>
    </div>

    <div id="page_attendance" class="page">
        <div class="card">
            <h3><i class="fa-solid fa-fingerprint"></i> کنترل تردد و شیفت‌ها</h3>
            <input type="text" id="search_attendance_input" placeholder="🔍 جستجوی دانش‌آموز (نام، کلاس، کدملی)...">
            <div class="interactive-list" id="attendance_students_target_list"></div>
            
            <div id="consoleSelectedStudentSection" style="margin-top: 20px; display: none;">
                <div class="card" style="background: var(--bg-main); border: 2px solid #3182ce;">
                    <h4 id="console_student_title">مشخصات انتخاب شده: </h4>
                    <div id="console_student_history_summary" style="margin: 10px 0;"></div>
                    
                    <div class="flex-row-layout" style="margin-top: 15px;">
                        <button id="gate_trigger_in" class="ok"><i class="fa-solid fa-sign-in-alt"></i> ثبت ورود مجاز</button>
                        <button id="gate_trigger_out" class="bad"><i class="fa-solid fa-sign-out-alt"></i> ثبت خروج مجاز</button>
                    </div>
                </div>
            </div>
            <div id="gateEnvironmentAlert" style="margin-top: 15px;"></div>
        </div>
    </div>

    <div id="page_reports" class="page">
        <div class="card">
            <h3><i class="fa-solid fa-file-invoice"></i> گزارشات تفکیکی و خروجی</h3>
            <div class="flex-row-layout" style="margin-bottom: 15px;">
                <button id="report_action_copy" class="warn"><i class="fa-solid fa-copy"></i> کپی متن گزارش (ایتا)</button>
                <button id="report_action_excel" class="ok"><i class="fa-solid fa-file-excel"></i> خروجی اکسل (CSV)</button>
            </div>
            <h4 style="margin-top: 20px;"><i class="fa-solid fa-terminal"></i> پیش‌نمایش گزارش:</h4>
            <div id="textReportTerminalContainer" class="terminal-report"></div>
        </div>
    </div>

    <div id="page_students" class="page">
        <div class="card">
            <h3><i class="fa-solid fa-user-plus"></i> دانش‌آموز جدید</h3>
            <div class="flex-row-layout">
                <div class="form-group"><input type="text" id="reg_stu_name" placeholder="نام و نام خانوادگی"></div>
                <div class="form-group"><input type="text" id="reg_stu_id" placeholder="شناسه / کدملی"></div>
                <div class="form-group"><input type="text" id="reg_stu_class" placeholder="پایه تحصیلی"></div>
            </div>
            <button id="action_save_student" class="ok"><i class="fa-solid fa-floppy-disk"></i> ذخیره</button>
        </div>
        <div class="card">
            <h3><i class="fa-solid fa-address-book"></i> لیست دانش‌آموزان</h3>
            <div id="crudStudentDatabaseContainer"></div>
        </div>
    </div>

</div>

<div class="nav-wrapper">
    <div class="nav-container" id="globalNavigationAnchors" style="display: none;"></div>
</div>

<script>
    (function() {
        const $ = id => document.getElementById(id);
        const CORE_STORAGE_KEY = 'smart_attendance_db';

        const INITIAL_MOCK_DATABASE = {
            students: [], guards: [], logs: [], schedule: {}, config: { startHour: 7, endHour: 20, endMinute: 1 }
        };

        let DB = INITIAL_MOCK_DATABASE;
        let currentUser = null;
        let appServerTime = new Date();
        let targetSelectedStudentIndex = null;
        let globalChartInstance = null;
        let serverModeActive = false; // نشان می‌دهد آیا سرور متصل است یا از لوکال استوریج استفاده می‌کنیم

        function displayToastMessage(msg, type = "info") {
            const container = $('toastContainer');
            if(!container) return;
            const toast = document.createElement('div');
            toast.className = 'toast';
            let borderCol = type === 'success' ? '#48bb78' : type === 'error' ? '#f56565' : type === 'warn' ? '#ed8936' : '#3182ce';
            toast.style.borderLeftColor = borderCol;
            toast.innerHTML = `<i class="fa-solid fa-bell" style="color:${borderCol}"></i> <span style="font-size:13px; font-weight:600;">${msg}</span>`;
            container.appendChild(toast);
            setTimeout(() => { toast.style.opacity = '0'; setTimeout(() => toast.remove(), 300); }, 4000);
        }

        function triggerFlashOverlayAnimation(type, title, subtitle = "") {
            const overlay = $('motionOverlay');
            const icon = $('motionIcon');
            $('motionHeadline').textContent = title; $('motionSubline').textContent = subtitle;
            overlay.className = 'motion-overlay ' + type;
            icon.className = type === 'in' ? 'fa-solid fa-circle-check-to-slot' : type === 'out' ? 'fa-solid fa-door-open' : type === 'error' ? 'fa-solid fa-circle-exclamation' : 'fa-solid fa-spinner fa-spin';
            setTimeout(() => { overlay.classList.add('hidden'); }, 1800);
        }

        // --- سیستم دیتابیس هیبریدی قدرتمند ---
        async function initializeDatabaseHearth() {
            try {
                // تلاش اول: اتصال به سرور Node.js
                const response = await fetch('/api/db');
                if (response.ok) {
                    const parsed = await response.json();
                    DB = parsed;
                    serverModeActive = true;
                    $('serverStatusBadge').textContent = '✅ سرور آنلاین';
                    $('serverStatusBadge').className = 'badge success';
                } else throw new Error('API Failed');
            } catch (e) {
                // تلاش دوم: خواندن از لوکال مرورگر
                console.warn("سرور متصل نیست، استفاده از دیتابیس مرورگر");
                serverModeActive = false;
                $('serverStatusBadge').textContent = '⚠️ آفلاین (ذخیره در مرورگر)';
                $('serverStatusBadge').className = 'badge warn';
                
                const localData = localStorage.getItem(CORE_STORAGE_KEY);
                if(localData) DB = JSON.parse(localData);
                else DB = INITIAL_MOCK_DATABASE;
            }

            if(!DB.students) DB.students = [];
            if(!DB.logs) DB.logs = [];
        }

        async function commitDataToStorage() {
            if(serverModeActive) {
                try {
                    const res = await fetch('/api/db', {
                        method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(DB)
                    });
                    if(!res.ok) throw new Error("Server Reject");
                } catch(e) {
                    displayToastMessage("خطا در ارسال به سرور، نسخه در مرورگر ذخیره شد.", "warn");
                    localStorage.setItem(CORE_STORAGE_KEY, JSON.stringify(DB));
                }
            } else {
                localStorage.setItem(CORE_STORAGE_KEY, JSON.stringify(DB));
            }
        }

        function getPersianFormattedDateTime(date) {
            return new Intl.DateTimeFormat('fa-IR', { year: 'numeric', month: '2-digit', day: '2-digit', hour: '2-digit', minute: '2-digit', second: '2-digit' }).format(date);
        }

        function synchronizeGlobalTimeFramework() {
            const overlay = $('motionOverlay');
            overlay.classList.remove('hidden');
            setInterval(() => {
                appServerTime = new Date(appServerTime.getTime() + 1000);
                $('liveClockDisplay').textContent = appServerTime.toLocaleTimeString('fa-IR');
                if(currentUser && $('page_dashboard').classList.contains('active')) refreshDashboardMetricsData();
                if(currentUser && $('page_reports').classList.contains('active')) renderSystemLiveTerminalReport();
            }, 1000);
            setTimeout(() => { overlay.classList.add('hidden'); }, 800);
        }

        function assemblePortalNavigationAnchors() {
            const nav = $('globalNavigationAnchors');
            nav.innerHTML = '';
            if(!currentUser) { nav.style.display = 'none'; return; }
            nav.style.display = 'flex';

            const registerAnchor = (text, pageId, icon) => {
                const btn = document.createElement('button');
                btn.innerHTML = `<i class="fa-solid ${icon}"></i> <span>${text}</span>`;
                btn.onclick = () => {
                    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
                    $(pageId).classList.add('active');
                    document.querySelectorAll('#globalNavigationAnchors button').forEach(b => b.classList.remove('active-nav'));
                    btn.classList.add('active-nav');
                    if(pageId === 'page_dashboard') refreshDashboardMetricsData();
                    if(pageId === 'page_attendance') populateAttendanceStudentsRoster();
                    if(pageId === 'page_reports') renderSystemLiveTerminalReport();
                    if(pageId === 'page_students') renderStudentCrudGridTable();
                };
                nav.appendChild(btn);
            };

            registerAnchor('خانه', 'page_dashboard', 'fa-house');
            registerAnchor('ثبت تردد', 'page_attendance', 'fa-fingerprint');
            registerAnchor('گزارشات', 'page_reports', 'fa-file-invoice');
            registerAnchor('دانش‌آموزان', 'page_students', 'fa-user-group');
            
            const logoutBtn = document.createElement('button');
            logoutBtn.innerHTML = `<i class="fa-solid fa-power-off"></i>`;
            logoutBtn.style.background = 'var(--danger)'; logoutBtn.style.color = 'white'; logoutBtn.style.flex = '0 0 auto';
            logoutBtn.onclick = () => { currentUser = null; location.reload(); };
            nav.appendChild(logoutBtn);
        }

        // سیستم لاگین
        $('action_submit_login').onclick = function() {
            const user = $('input_username').value.trim();
            const pass = $('input_password').value.trim();
            
            // ادمین مخفی پیش‌فرض سیستم
            if(user === "admin" && pass === "admin") {
                currentUser = { id: 'admin', name: 'مدیر کل', role: 'admin' };
            } else {
                const student = DB.students.find(s => s.id === user);
                if(student && (student.pass === pass || pass === student.id)) currentUser = { ...student, role: 'student' };
                else { displayToastMessage("کاربر یافت نشد یا رمز اشتباه است.", "error"); return; }
            }

            $('systemRoleBadge').style.display = 'inline-block';
            $('systemRoleBadge').textContent = currentUser.role === 'admin' ? 'مدیر سیستم' : 'دانش‌آموز';
            displayToastMessage(`خوش آمدید ${currentUser.name}`, "success");
            assemblePortalNavigationAnchors();
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            $('page_dashboard').classList.add('active');
            refreshDashboardMetricsData();
        };

        // داشبورد
        function refreshDashboardMetricsData() {
            if(!currentUser) return;
            const totalCount = DB.students.length;
            let presentCount = 0;
            DB.students.forEach(s => {
                const logs = DB.logs.filter(l => l.studentId === s.id);
                if(logs.length > 0 && logs[logs.length - 1].type === 'in') presentCount++;
            });
            $('widget_stat_total').textContent = totalCount;
            $('widget_stat_present').textContent = presentCount;
            $('widget_stat_absent').textContent = totalCount - presentCount;

            const ctx = $('dashboardAnalyticsChart');
            if(globalChartInstance) globalChartInstance.destroy();
            globalChartInstance = new Chart(ctx, { type: 'doughnut', data: { labels: ['حاضر', 'غایب'], datasets: [{ data: [presentCount, totalCount - presentCount], backgroundColor: ['#48bb78', '#f56565'], borderWidth: 0 }] }, options: { responsive: true, maintainAspectRatio: false } });
        }

        // ماژول پیشرفته ورود و خروج چندگانه (Infinite Shifts)
        function populateAttendanceStudentsRoster() {
            const container = $('attendance_students_target_list');
            container.innerHTML = '';
            const searchKey = $('search_attendance_input').value.trim();
            const filtered = DB.students.filter(s => s.name.includes(searchKey) || s.id.includes(searchKey) || s.cls.includes(searchKey));

            filtered.forEach(s => {
                const item = document.createElement('div');
                const realDbIndex = DB.students.findIndex(x => x.id === s.id);
                item.className = 'interactive-item' + (targetSelectedStudentIndex === realDbIndex ? ' selected' : '');
                const indLogs = DB.logs.filter(l => l.studentId === s.id);
                const currentStatus = (indLogs.length > 0 && indLogs[indLogs.length - 1].type === 'in') ? `<span class="badge success">داخل سالن</span>` : `<span class="badge">خارج از سالن</span>`;

                item.innerHTML = `<div><strong>${s.name}</strong> <small style="color:var(--text-muted)">کلاس ${s.cls}</small></div><div>${currentStatus}</div>`;
                item.onclick = function() { targetSelectedStudentIndex = realDbIndex; populateAttendanceStudentsRoster(); displaySelectedStudentConsoleDashboard(s); };
                container.appendChild(item);
            });
        }

        function displaySelectedStudentConsoleDashboard(student) {
            $('consoleSelectedStudentSection').style.display = 'block';
            $('console_student_title').innerHTML = `<i class="fa-solid fa-circle-user"></i> کنسول تردد: ${student.name}`;
            const todayISOString = appServerTime.toISOString().slice(0, 10);
            const todayLogs = DB.logs.filter(l => l.studentId === student.id && l.isoTime.slice(0, 10) === todayISOString).sort((a,b) => new Date(a.isoTime) - new Date(b.isoTime));

            let summaryHtml = '<div style="font-size:13px;">';
            if(todayLogs.length === 0) summaryHtml += `🟢 <span style="color:var(--text-muted)">امروز ترددی ندارد.</span>`;
            else {
                summaryHtml += `<strong>ترددهای امروز (پارت‌ها):</strong><br>`;
                todayLogs.forEach(l => {
                    const badge = l.type === 'in' ? '<span style="color:#48bb78"> ورود</span>' : '<span style="color:#f56565"> خروج</span>';
                    summaryHtml += `🔹 ${badge} : ${l.time.split('،')[1] || l.time}<br>`;
                });
            }
            summaryHtml += '</div>';
            $('console_student_history_summary').innerHTML = summaryHtml;
        }

        function commitGateAttendanceLog(direction) {
            if(targetSelectedStudentIndex === null || !DB.students[targetSelectedStudentIndex]) return;
            const student = DB.students[targetSelectedStudentIndex];
            const allIndividualLogs = DB.logs.filter(l => l.studentId === student.id);
            
            // بررسی وضعیت آخرین تردد شخص جهت جلوگیری از دو ورود یا دو خروج متوالی
            if(allIndividualLogs.length > 0) {
                const ultimateLog = allIndividualLogs[allIndividualLogs.length - 1];
                if(direction === 'in' && ultimateLog.type === 'in') {
                    triggerFlashOverlayAnimation('error', 'خطای منطقی', 'دانش‌آموز در حال حاضر داخل سالن است. ابتدا باید خروج او ثبت شود.');
                    return;
                }
                if(direction === 'out' && ultimateLog.type === 'out') {
                    triggerFlashOverlayAnimation('error', 'خطای منطقی', 'دانش‌آموز خارج از سالن است. ثبت خروج مجدد غیرممکن است.');
                    return;
                }
            } else if (direction === 'out') {
                triggerFlashOverlayAnimation('error', 'خطای سیستمی', 'هیچ ورودی برای این شخص یافت نشد. نمی‌تواند خارج شود.');
                return;
            }

            // ذخیره لاگ جدید (هیچ محدودیتی در تعداد ثبت‌های روزانه وجود ندارد)
            DB.logs.push({
                studentId: student.id,
                type: direction,
                time: getPersianFormattedDateTime(appServerTime),
                isoTime: appServerTime.toISOString()
            });
            commitDataToStorage();

            triggerFlashOverlayAnimation(direction, direction === 'in' ? 'ورود با موفقیت ثبت شد' : 'خروج با موفقیت ثبت شد', student.name);
            populateAttendanceStudentsRoster();
            displaySelectedStudentConsoleDashboard(student);
            refreshDashboardMetricsData();
        }

        $('gate_trigger_in').onclick = () => commitGateAttendanceLog('in');
        $('gate_trigger_out').onclick = () => commitGateAttendanceLog('out');
        $('search_attendance_input').oninput = () => populateAttendanceStudentsRoster();

        // گزارشات تفکیکی
        function renderSystemLiveTerminalReport() {
            const todayStr = appServerTime.toISOString().slice(0, 10);
            const tracking = new Map();
            DB.students.forEach(s => tracking.set(s.id, { name: s.name, cls: s.cls, intervals: [] }));

            const todayLogs = DB.logs.filter(l => l.isoTime.slice(0, 10) === todayStr).sort((a,b) => new Date(a.isoTime) - new Date(b.isoTime));
            
            todayLogs.forEach(l => {
                const record = tracking.get(l.studentId);
                if(record) {
                    const cleanHm = (l.time.split('،')[1] || l.time).trim().substring(0, 5);
                    if(l.type === 'in') record.intervals.push({ in: cleanHm, out: null });
                    else if(l.type === 'out') {
                        if(record.intervals.length > 0 && record.intervals[record.intervals.length - 1].out === null)
                            record.intervals[record.intervals.length - 1].out = cleanHm;
                        else record.intervals.push({ in: '؟', out: cleanHm });
                    }
                }
            });

            const groups = new Map();
            tracking.forEach(data => { if(data.intervals.length > 0) { if(!groups.has(data.cls)) groups.set(data.cls, []); groups.get(data.cls).push(data); } });
            
            let report = `🔰 گزارش هوشمند تردد سالن مطالعه 🔰\n\n`;
            Array.from(groups.keys()).sort().forEach(cls => {
                report += `📌 کلاس: ${cls}\n`;
                groups.get(cls).forEach(s => {
                    let ints = s.intervals.map(i => i.in && i.out ? `[${i.in} تا ${i.out}]` : i.in ? `[${i.in} وارد شد - داخل]` : `[خروج در ${i.out}]`).join(' | ');
                    report += `👤 ${s.name} 👈 ${ints}\n`;
                });
                report += `\n`;
            });
            $('textReportTerminalContainer').textContent = report;
        }

        $('report_action_copy').onclick = () => { navigator.clipboard.writeText($('textReportTerminalContainer').textContent); displayToastMessage("گزارش کپی شد", "success"); };
        
        $('report_action_excel').onclick = () => {
            let csv = "\uFEFFشناسه,نام,کلاس,تردد,زمان\n";
            DB.logs.forEach(l => { const s = DB.students.find(x => x.id === l.studentId); csv += `"${l.studentId}","${s?s.name:'-'}","${s?s.cls:'-'}","${l.type==='in'?'ورود':'خروج'}","${l.time}"\n`; });
            const link = document.createElement("a"); link.href = URL.createObjectURL(new Blob([csv], { type: 'text/csv;charset=utf-8;' })); link.download = `Report_${appServerTime.toISOString().slice(0,10)}.csv`; link.click();
        };

        // مدیریت دانش‌آموز
        function renderStudentCrudGridTable() {
            const box = $('crudStudentDatabaseContainer');
            if(DB.students.length === 0) { box.innerHTML = `<p style="text-align:center;">خالی</p>`; return; }
            let html = `<table style="width:100%; border-collapse:collapse; text-align:right;"><thead><tr style="border-bottom:1px solid #ddd;"><th>نام</th><th>کدملی</th><th>کلاس</th><th>حذف</th></tr></thead><tbody>`;
            DB.students.forEach((s, i) => { html += `<tr><td style="padding:10px;">${s.name}</td><td>${s.id}</td><td>${s.cls}</td><td><button onclick="deleteStudent(${i})" class="bad" style="padding:5px 10px;">حذف</button></td></tr>`; });
            box.innerHTML = html + `</tbody></table>`;
        }

        $('action_save_student').onclick = () => {
            const name = $('reg_stu_name').value, id = $('reg_stu_id').value, cls = $('reg_stu_class').value;
            if(!name || !id || !cls) return displayToastMessage("تکمیل فیلدها اجباریست", "error");
            if(DB.students.some(x => x.id === id)) return displayToastMessage("کدملی تکراری", "error");
            DB.students.push({ id, name, cls, pass: id });
            commitDataToStorage(); displayToastMessage("ثبت شد", "success");
            $('reg_stu_name').value = ''; $('reg_stu_id').value = ''; $('reg_stu_class').value = ''; renderStudentCrudGridTable();
        };

        window.deleteStudent = (i) => { if(confirm("حذف شود؟")) { DB.logs = DB.logs.filter(l => l.studentId !== DB.students[i].id); DB.students.splice(i, 1); commitDataToStorage(); renderStudentCrudGridTable(); } };

        const themeBtn = $('themeToggleBtn');
        let currentTheme = localStorage.getItem('app_sys_theme') || 'light';
        document.documentElement.setAttribute('data-theme', currentTheme);
        themeBtn.onclick = () => { currentTheme = currentTheme === 'light' ? 'dark' : 'light'; document.documentElement.setAttribute('data-theme', currentTheme); localStorage.setItem('app_sys_theme', currentTheme); };

        // اجرای اولیه
        initializeDatabaseHearth().then(() => synchronizeGlobalTimeFramework());

    })();
</script>
</body>
</html>
