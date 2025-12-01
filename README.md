<!DOCTYPE html>
<html lang="sr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AS Jagodina — Automatski Call Centar (Admin)</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #1e3a8a;
            --primary-dark: #1e40af;
            --secondary: #dc2626;
            --accent: #059669;
            --light: #f8fafc;
            --gray: #64748b;
            --dark: #0f172a;
            --success: #10b981;
            --warning: #f59e0b;
            --danger: #ef4444;
        }

        body {
            background: linear-gradient(135deg, #f0f9ff, #e0f2fe);
            color: var(--dark);
            min-height: 100vh;
            padding: 16px;
        }

        .container {
            max-width: 1300px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            padding: 20px 0;
            margin-bottom: 20px;
            background: linear-gradient(120deg, var(--primary), var(--primary-dark));
            color: white;
            border-radius: 16px;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.12);
            position: relative;
            overflow: hidden;
        }

        .clock {
            font-size: 2.2rem;
            font-weight: 700;
            background: rgba(0,0,0,0.2);
            padding: 12px 24px;
            border-radius: 12px;
            display: inline-block;
            margin-top: 10px;
            letter-spacing: 1px;
        }

        .refresh-info {
            font-size: 0.95rem;
            margin-top: 8px;
            opacity: 0.9;
        }

        .logo {
            font-size: 3rem;
            margin-bottom: 10px;
        }

        h1 {
            font-size: 2.3rem;
            font-weight: 800;
            margin-bottom: 6px;
        }

        .subtitle {
            font-size: 1.1rem;
            opacity: 0.9;
            max-width: 800px;
            margin: 0 auto;
        }

        .controls {
            display: flex;
            gap: 16px;
            margin: 24px 0;
            flex-wrap: wrap;
            justify-content: center;
        }

        .search-box {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
            justify-content: center;
            align-items: flex-end;
        }

        .input-group {
            display: flex;
            flex-direction: column;
        }

        .input-group label {
            font-weight: 600;
            margin-bottom: 6px;
            color: var(--primary-dark);
            font-size: 0.95rem;
        }

        input, select, button {
            padding: 12px 18px;
            border: 2px solid #e2e8f0;
            border-radius: 10px;
            font-size: 1rem;
            transition: all 0.25s ease;
            outline: none;
        }

        input:focus, select:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(30, 58, 138, 0.1);
        }

        button {
            background: var(--primary);
            color: white;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 6px;
            transition: all 0.25s ease;
            white-space: nowrap;
        }

        button:hover {
            background: var(--primary-dark);
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(30, 58, 138, 0.25);
        }

        .btn-secondary {
            background: var(--accent);
        }
        .btn-secondary:hover {
            background: #047857;
        }

        .btn-warning {
            background: var(--warning);
            color: white;
        }
        .btn-warning:hover {
            background: #d97706;
        }

        .btn-delay {
            background: #f97316;
            color: white;
        }
        .btn-delay:hover {
            background: #ea580c;
        }

        .btn-admin {
            background: #7e22ce;
            color: white;
        }
        .btn-admin:hover {
            background: #6b21a8;
        }

        .admin-panel {
            background: white;
            border-radius: 16px;
            padding: 20px;
            margin: 20px 0;
            box-shadow: 0 6px 16px rgba(0, 0, 0, 0.08);
            border-left: 5px solid #7e22ce;
            display: none;
        }

        .admin-form {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 16px;
            margin-top: 16px;
        }

        .admin-btns {
            display: flex;
            gap: 10px;
            margin-top: 16px;
        }

        .info-panel {
            background: white;
            border-radius: 16px;
            padding: 20px;
            margin: 20px 0;
            box-shadow: 0 6px 16px rgba(0, 0, 0, 0.08);
            border-left: 5px solid var(--primary);
        }

        .schedule-container {
            background: white;
            border-radius: 16px;
            overflow: hidden;
            box-shadow: 0 6px 16px rgba(0, 0, 0, 0.08);
            margin-top: 24px;
        }

        .schedule-header {
            background: var(--primary);
            color: white;
            padding: 16px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
        }

        .schedule-title {
            font-size: 1.5rem;
            font-weight: 700;
        }

        .schedule-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.95rem;
        }

        .schedule-table th {
            background: #f1f5f9;
            padding: 14px 16px;
            text-align: left;
            font-weight: 700;
            color: var(--dark);
            border-bottom: 2px solid #e2e8f0;
        }

        .schedule-table td {
            padding: 14px 16px;
            border-bottom: 1px solid #e2e8f0;
            vertical-align: middle;
        }

        .schedule-table tr:last-child td {
            border-bottom: none;
        }

        .schedule-table tr:hover {
            background-color: #f8fafc;
        }

        .status {
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            text-align: center;
            min-width: 85px;
            display: inline-block;
        }

        .status.on-time { background: rgba(16, 185, 129, 0.15); color: var(--success); }
        .status.soon { background: rgba(245, 158, 11, 0.15); color: var(--warning); }
        .status.departed { background: rgba(100, 116, 139, 0.15); color: var(--gray); }
        .status.on-demand { background: rgba(99, 102, 241, 0.15); color: #4f46e5; }
        .status.delayed { background: rgba(249, 115, 22, 0.2); color: #ea580c; font-weight: 700; }

        .platform {
            background: var(--primary);
            color: white;
            padding: 3px 8px;
            border-radius: 6px;
            font-size: 0.85rem;
            font-weight: 600;
        }

        .carrier {
            font-size: 0.9rem;
            color: var(--gray);
        }

        .bus-icon {
            color: var(--primary);
            font-size: 1.3rem;
            margin-right: 8px;
            width: 24px;
            text-align: center;
        }

        .time-display {
            font-size: 1.3rem;
            font-weight: 700;
            color: var(--primary);
        }

        .destination {
            font-weight: 600;
            color: var(--dark);
        }

        .voice-output {
            background: #f1f5f9;
            border-radius: 12px;
            padding: 16px;
            margin: 20px 0;
            font-style: italic;
            color: var(--gray);
            min-height: 60px;
            display: flex;
            align-items: center;
        }

        .notification-permission {
            background: #fffbeb;
            border-left: 4px solid var(--warning);
            padding: 12px 16px;
            border-radius: 8px;
            margin: 16px 0;
            font-size: 0.95rem;
        }

        .login-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.7);
            z-index: 1000;
            align-items: center;
            justify-content: center;
        }

        .login-box {
            background: white;
            padding: 30px;
            border-radius: 16px;
            width: 400px;
            text-align: center;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
        }

        .login-box h2 {
            margin-bottom: 20px;
            color: var(--primary);
        }

        .login-box input {
            width: 100%;
            margin: 10px 0;
        }

        @media (max-width: 768px) {
            h1 { font-size: 2rem; }
            .controls { flex-direction: column; }
            .search-box { width: 100%; justify-content: center; }
            input, select, button { width: 100%; max-width: 280px; }
            .schedule-table { font-size: 0.85rem; }
            .schedule-table th, .schedule-table td { padding: 10px 12px; }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <div class="logo"><i class="fas fa-bus"></i></div>
            <h1>AUTOMATSKI CALL CENTAR</h1>
            <p class="subtitle">Autobuska stanica Jagodina — Polasci u realnom vremenu</p>
            <div class="clock" id="real-clock">--:--:--</div>
            <div class="refresh-info">🔄 Stranica se automatski osvežava svakih <strong>30 sekundi</strong></div>
        </header>

        <button id="admin-btn" class="btn-admin" style="display:block; margin:0 auto 20px; width:fit-content;">
            <i class="fas fa-lock"></i> Administratorski panel
        </button>

        <div class="notification-permission" id="notif-perm" style="display:none;">
            <i class="fas fa-bell"></i> 
            Dozvolite obaveštenja da biste dobijali podsetnike na telefon.
            <button id="req-notif" class="btn-warning" style="margin-left:10px; padding:6px 12px; font-size:0.9rem;">
                <i class="fas fa-check"></i> Dozvoli
            </button>
        </div>

        <div class="controls">
            <div class="search-box">
                <div class="input-group">
                    <label for="destination">Destinacija</label>
                    <select id="destination">
                        <option value="">Izaberite...</option>
                        <!-- Dinamički popunjava se -->
                    </select>
                </div>
                <div class="input-group">
                    <label for="departure-time">Vreme polaska</label>
                    <select id="departure-time">
                        <option value="">—</option>
                    </select>
                </div>
                <button id="search-btn"><i class="fas fa-search"></i> Pretraži</button>
                <button id="voice-btn" class="btn-secondary" disabled>
                    <i class="fas fa-volume-up"></i> Glasovni izveštaj
                </button>
                <button id="delay-btn" class="btn-delay" disabled>
                    <i class="fas fa-clock"></i> Kašnjenje +15 min
                </button>
                <button id="remind-btn" class="btn-warning" disabled>
                    <i class="fas fa-bell"></i> Podseti me 5′ pre
                </button>
            </div>
        </div>

        <div class="admin-panel" id="admin-panel">
            <h2><i class="fas fa-tools"></i> Administratorski panel</h2>
            <div class="admin-form">
                <div class="input-group">
                    <label for="admin-time">Vreme (HH:MM)</label>
                    <input type="text" id="admin-time" placeholder="npr. 14:30" value="14:30">
                </div>
                <div class="input-group">
                    <label for="admin-dest">Destinacija</label>
                    <input type="text" id="admin-dest" placeholder="npr. Leskovac" value="Leskovac">
                </div>
                <div class="input-group">
                    <label for="admin-carrier">Prevoznik</label>
                    <input type="text" id="admin-carrier" placeholder="npr. Lasta" value="Lasta">
                </div>
                <div class="input-group">
                    <label for="admin-platform">Peron</label>
                    <input type="number" id="admin-platform" placeholder="npr. 7" min="1" max="20" value="7">
                </div>
            </div>
            <div class="admin-btns">
                <button id="add-departure" class="btn-admin"><i class="fas fa-plus"></i> Dodaj polazak</button>
                <button id="clear-all" class="btn-warning"><i class="fas fa-trash"></i> Obriši sve korisničke polaske</button>
            </div>
            <div id="admin-message" style="margin-top:12px; padding:10px; border-radius:8px;"></div>
        </div>

        <div class="voice-output" id="voice-output">
            <i class="fas fa-microphone"></i> &nbsp; Izaberite destinaciju i vreme polaska, pa pritisnite „Glasovni izveštaj“.
        </div>

        <div class="schedule-container">
            <div class="schedule-header">
                <div class="schedule-title"><i class="fas fa-map-marked-alt"></i> Polasci — Jagodina</div>
            </div>
            <table class="schedule-table">
                <thead>
                    <tr>
                        <th>Vreme</th>
                        <th>Destinacija</th>
                        <th>Prevoznik</th>
                        <th>Peron</th>
                        <th>Status</th>
                    </tr>
                </thead>
                <tbody id="schedule-body">
                    <!-- Dynamically filled -->
                </tbody>
            </table>
        </div>

        <div style="text-align: center; margin-top: 24px; padding: 16px; color: var(--gray); font-size: 0.95rem;">
            <p><i class="fas fa-info-circle"></i> Podaci preuzeti iz Reda vožnje i Knjige prolaza AS Jagodina za 2025.</p>
            <p style="margin-top: 8px;">
                <i class="fas fa-phone"></i> Call centar: <strong>035 / 8-221-241</strong>
            </p>
        </div>
    </div>

    <!-- Login Modal -->
    <div class="login-modal" id="login-modal">
        <div class="login-box">
            <h2><i class="fas fa-user-shield"></i> Administratorska prijava</h2>
            <input type="password" id="admin-pass" placeholder="Unesite lozinku" autocomplete="off">
            <button id="login-btn" class="btn-admin" style="width:100%; margin-top:10px;">
                <i class="fas fa-sign-in-alt"></i> Prijavi se
            </button>
            <p style="margin-top:15px; font-size:0.9rem; color:#64748b;">
                Lozinka: <code>admin123</code>
            </p>
        </div>
    </div>

    <script>
        // ✅ BAZA POLAZAKA — iz PDF-a
        const BASE_DEPARTURES = [
            { time: "04:30", dest: "Beograd", carrier: "Euroline Paraćin", platform: "4", source: "base" },
            { time: "06:05", dest: "Beograd", carrier: "Euroline Paraćin", platform: "4", source: "base" },
            { time: "06:15", dest: "Beograd", carrier: "Božur-021", platform: "14", source: "base" },
            { time: "07:30", dest: "Beograd", carrier: "Euroline Paraćin", platform: "4", source: "base" },
            { time: "10:20", dest: "Beograd", carrier: "Kavim Vranje", platform: "12", source: "base" },
            { time: "10:30", dest: "Beograd", carrier: "Euroline Paraćin", platform: "4", source: "base" },
            { time: "11:25", dest: "Beograd", carrier: "Niš ekspres", platform: "11", source: "base" },
            { time: "13:00", dest: "Beograd", carrier: "Kavim Vranje", platform: "12", source: "base" },
            { time: "14:10", dest: "Beograd", carrier: "Niš ekspres", platform: "11", source: "base" },
            { time: "16:50", dest: "Beograd", carrier: "Euroline Paraćin", platform: "4", source: "base" },
            { time: "16:55", dest: "Beograd", carrier: "Niš ekspres", platform: "11", source: "base" },
            { time: "17:50", dest: "Beograd", carrier: "Euroline Paraćin", platform: "4", source: "base" },
            { time: "18:00", dest: "Beograd", carrier: "Kavim Vranje", platform: "12", source: "base" },
            { time: "18:05", dest: "Beograd", carrier: "Auto Kodeks", platform: "15", source: "base" },
            { time: "18:05", dest: "Beograd", carrier: "Euroline Paraćin", platform: "4", source: "base" },
            { time: "19:30", dest: "Beograd", carrier: "Niš ekspres", platform: "11", source: "base" },
            { time: "20:55", dest: "Beograd", carrier: "Euroline Paraćin", platform: "4", note: "po najavi", source: "base" },
            { time: "08:30", dest: "Beč", carrier: "Zoran Reisen", platform: "2", days: ["PON", "UTORAK", "SREDA", "ČETVRTAK", "PETAK"], source: "base" },
            { time: "20:25", dest: "Beč", carrier: "Zoran Reisen", platform: "2", days: ["SUBOTA"], source: "base" },
            { time: "06:00", dest: "Beč", carrier: "Zoran Reisen", platform: "2", days: ["NEDELJA"], source: "base" },
            { time: "05:30", dest: "Kragujevac", carrier: "Euroline Paraćin", platform: "4", source: "base" },
            { time: "08:15", dest: "Kragujevac", carrier: "Autoprevoz Janjušević", platform: "10", source: "base" },
            { time: "11:15", dest: "Kragujevac", carrier: "Frenki Komerc", platform: "15", source: "base" },
            { time: "12:30", dest: "Kragujevac", carrier: "Autoprevoz Janjušević", platform: "10", source: "base" },
            { time: "16:30", dest: "Kragujevac", carrier: "Autoprevoz Janjušević", platform: "10", source: "base" },
            { time: "18:45", dest: "Kragujevac", carrier: "Frenki Komerc", platform: "15", source: "base" },
            { time: "19:30", dest: "Kragujevac", carrier: "Autoprevoz Janjušević", platform: "10", source: "base" },
            { time: "16:05", dest: "Požarevac", carrier: "Litas Požarevac", platform: "14", source: "base" }
        ];

        // ✅ INICIJALIZACIJA — učitaj iz localStorage ili koristi bazu
        let DEPARTURES = JSON.parse(localStorage.getItem('as_jagodina_departures')) || JSON.parse(JSON.stringify(BASE_DEPARTURES));
        DEPARTURES.forEach(dep => dep.delay = dep.delay || 0);

        // DOM elements
        const clockEl = document.getElementById('real-clock');
        const destSelect = document.getElementById('destination');
        const timeSelect = document.getElementById('departure-time');
        const searchBtn = document.getElementById('search-btn');
        const voiceBtn = document.getElementById('voice-btn');
        const delayBtn = document.getElementById('delay-btn');
        const remindBtn = document.getElementById('remind-btn');
        const voiceOutput = document.getElementById('voice-output');
        const scheduleBody = document.getElementById('schedule-body');
        const notifPerm = document.getElementById('notif-perm');
        const reqNotifBtn = document.getElementById('req-notif');
        const adminBtn = document.getElementById('admin-btn');
        const adminPanel = document.getElementById('admin-panel');
        const loginModal = document.getElementById('login-modal');
        const adminPass = document.getElementById('admin-pass');
        const loginBtn = document.getElementById('login-btn');
        const addDepartureBtn = document.getElementById('add-departure');
        const clearAllBtn = document.getElementById('clear-all');
        const adminMessage = document.getElementById('admin-message');
        const adminTime = document.getElementById('admin-time');
        const adminDest = document.getElementById('admin-dest');
        const adminCarrier = document.getElementById('admin-carrier');
        const adminPlatform = document.getElementById('admin-platform');

        let selectedDeparture = null;
        let autoRefreshTimer = null;

        // ✅ ČUVANJE U LOCALSTORAGE
        function saveToStorage() {
            localStorage.setItem('as_jagodina_departures', JSON.stringify(DEPARTURES));
        }

        // ✅ ČUVANJE ADMIN STANJA
        function saveAdminState() {
            sessionStorage.setItem('as_admin_logged_in', 'true');
            sessionStorage.setItem('as_admin_time', adminTime.value);
            sessionStorage.setItem('as_admin_dest', adminDest.value);
            sessionStorage.setItem('as_admin_carrier', adminCarrier.value);
            sessionStorage.setItem('as_admin_platform', adminPlatform.value);
        }

        function restoreAdminState() {
            if (sessionStorage.getItem('as_admin_logged_in') === 'true') {
                adminPanel.style.display = 'block';
                adminTime.value = sessionStorage.getItem('as_admin_time') || '14:30';
                adminDest.value = sessionStorage.getItem('as_admin_dest') || 'Leskovac';
                adminCarrier.value = sessionStorage.getItem('as_admin_carrier') || 'Lasta';
                adminPlatform.value = sessionStorage.getItem('as_admin_platform') || '7';
            }
        }

        // ✅ NOVA FUNKCIJA: AŽURIRAJ PADAJUĆI MENI DESTINACIJA
        function updateDestinationSelect() {
            // Uzmi sve unikatne destinacije
            const uniqueDests = [...new Set(DEPARTURES.map(d => d.dest))].sort();
            
            destSelect.innerHTML = '<option value="">Izaberite...</option>';
            uniqueDests.forEach(dest => {
                const opt = document.createElement('option');
                opt.value = dest;
                opt.textContent = dest;
                destSelect.appendChild(opt);
            });
        }

        // ✅ SAT
        function updateClock() {
            const now = new Date();
            const h = String(now.getHours()).padStart(2, '0');
            const m = String(now.getMinutes()).padStart(2, '0');
            const s = String(now.getSeconds()).padStart(2, '0');
            clockEl.textContent = `${h}:${m}:${s}`;
        }

        // ✅ AUTO-OSVEŽAVANJE SVAKIH 30 SEKUNDI — SA ČUVANJEM STANJA
        function startAutoRefresh() {
            if (autoRefreshTimer) clearInterval(autoRefreshTimer);
            autoRefreshTimer = setInterval(() => {
                saveAdminState();
                location.reload();
            }, 30000);
        }

        // ✅ IZGOVOR VREMENA
        function formatTimeForSpeech(timeStr, delay = 0) {
            let [h, m] = timeStr.split(':').map(Number);
            m += delay;
            h += Math.floor(m / 60);
            m = m % 60;
            const sati = h;
            const minuta = m;

            function minutDeclension(n) {
                if (n % 10 === 1 && n % 100 !== 11) return "minut";
                if (n % 10 >= 2 && n % 10 <= 4 && (n % 100 < 10 || n % 100 >= 20)) return "minuta";
                return "minuta";
            }

            if (minuta === 0) {
                return `u ${sati} sati`;
            } else {
                return `u ${sati} sati i ${minuta} ${minutDeclension(minuta)}`;
            }
        }

        const platformWords = {
            "1": "jedan", "2": "dva", "3": "tri", "4": "četiri", "5": "pet",
            "6": "šest", "7": "sedam", "8": "osam", "9": "devet", "10": "deset",
            "11": "jedanaest", "12": "dvanaest", "13": "trinaest", "14": "četrnaest",
            "15": "petnaest"
        };

        // ✅ RENDER TABELA
        function renderSchedule() {
            const now = new Date();
            const dayNames = ["NEDELJA", "PON", "UTORAK", "SREDA", "ČETVRTAK", "PETAK", "SUBOTA"];
            const today = dayNames[now.getDay()];
            const nowMin = now.getHours() * 60 + now.getMinutes();

            const rows = DEPARTURES.filter(dep => !dep.days || dep.days.includes(today))
                .sort((a, b) => {
                    const [ha, ma] = a.time.split(':').map(Number);
                    const [hb, mb] = b.time.split(':').map(Number);
                    return (ha * 60 + ma + a.delay) - (hb * 60 + mb + b.delay);
                })
                .map(dep => {
                    let [h, m] = dep.time.split(':').map(Number);
                    m += dep.delay;
                    h += Math.floor(m / 60);
                    m = m % 60;
                    const depMin = h * 60 + m;
                    const diff = depMin - nowMin;

                    let status = "on-time";
                    if (dep.delay > 0) status = "delayed";
                    else if (diff < -5) status = "departed";
                    else if (diff <= 5 && diff >= 0) status = "soon";
                    else if (dep.time === "20:55") status = "on-demand";

                    const displayTime = dep.delay > 0 
                        ? `${dep.time} <small style="color:#f97316">(+${dep.delay} min)</small>`
                        : dep.time;

                    const statusText = {
                        departed: "Otpremljen",
                        soon: "Uskoro",
                        "on-demand": "Po najavi",
                        "on-time": "Na vreme",
                        delayed: `Kašnjenje ${dep.delay} min`
                    }[status];

                    return `
                        <tr data-status="${status}">
                            <td><i class="fas fa-bus bus-icon"></i><span class="time-display">${displayTime}</span></td>
                            <td class="destination">${dep.dest}</td>
                            <td class="carrier">${dep.carrier}</td>
                            <td><span class="platform">${dep.platform}</span></td>
                            <td><span class="status ${status}">${statusText}</span></td>
                        </tr>
                    `;
                }).join('');

            scheduleBody.innerHTML = rows || '<tr><td colspan="5" style="text-align:center;padding:20px;color:#94a3b8">Nema polazaka za danas.</td></tr>';
        }

        // ✅ ADMIN FUNKCIJE — SA ČUVANJEM STANJA I AŽURIRANJEM MENIJA
        adminBtn.addEventListener('click', () => {
            loginModal.style.display = 'flex';
        });

        loginBtn.addEventListener('click', () => {
            if (adminPass.value === 'admin123') {
                loginModal.style.display = 'none';
                adminPanel.style.display = 'block';
                sessionStorage.setItem('as_admin_logged_in', 'true');
                adminMessage.innerHTML = `<i class="fas fa-check" style="color:#10b981;"></i> Uspesno ste prijavljeni.`;
                setTimeout(() => adminMessage.innerHTML = '', 3000);
                updateDestinationSelect(); // Ažuriraj meni odmah nakon prijave
            } else {
                adminMessage.innerHTML = `<i class="fas fa-exclamation-triangle" style="color:#ef4444;"></i> Pogrešna lozinka.`;
            }
        });

        loginModal.addEventListener('click', (e) => {
            if (e.target === loginModal) loginModal.style.display = 'none';
        });

        addDepartureBtn.addEventListener('click', () => {
            const time = adminTime.value.trim();
            const dest = adminDest.value.trim();
            const carrier = adminCarrier.value.trim();
            const platform = adminPlatform.value;

            if (!time || !dest || !carrier || !platform) {
                adminMessage.innerHTML = `<i class="fas fa-exclamation-triangle" style="color:#ef4444;"></i> Sva polja su obavezna.`;
                return;
            }

            const timeRegex = /^([01]?[0-9]|2[0-3]):[0-5][0-9]$/;
            if (!timeRegex.test(time)) {
                adminMessage.innerHTML = `<i class="fas fa-exclamation-triangle" style="color:#ef4444;"></i> Vreme mora biti u formatu HH:MM.`;
                return;
            }

            const newDep = {
                time,
                dest,
                carrier,
                platform,
                delay: 0,
                source: "admin"
            };

            DEPARTURES.push(newDep);
            saveToStorage();
            renderSchedule();
            updateDestinationSelect(); // ✅ KLJUČNO: ažuriraj destinacije nakon dodavanja
            saveAdminState();
            adminMessage.innerHTML = `<i class="fas fa-plus" style="color:#10b981;"></i> Polazak <strong>${time} → ${dest}</strong> uspešno dodat.`;
            setTimeout(() => adminMessage.innerHTML = '', 3000);
        });

        clearAllBtn.addEventListener('click', () => {
            if (confirm('Da li ste sigurni da želite da obrišete SVE korisničke polaske? (Bazni polasci ostaju.)')) {
                DEPARTURES = DEPARTURES.filter(dep => dep.source === 'base');
                saveToStorage();
                renderSchedule();
                updateDestinationSelect(); // ✅ Ažuriraj meni nakon brisanja
                adminMessage.innerHTML = `<i class="fas fa-trash" style="color:#ef4444;"></i> Svi korisnički polasci su obrisani.`;
                setTimeout(() => adminMessage.innerHTML = '', 3000);
            }
        });

        // ✅ IZMENJENA FUNKCIJA: dinamičko punjenje vremena po destinaciji
        destSelect.addEventListener('change', () => {
            timeSelect.innerHTML = '<option value="">—</option>';
            voiceBtn.disabled = true;
            delayBtn.disabled = true;
            remindBtn.disabled = true;
            selectedDeparture = null;
            voiceOutput.innerHTML = '<i class="fas fa-microphone"></i> &nbsp; Izaberite vreme polaska.';

            if (!destSelect.value) return;

            const now = new Date();
            const dayNames = ["NEDELJA", "PON", "UTORAK", "SREDA", "ČETVRTAK", "PETAK", "SUBOTA"];
            const today = dayNames[now.getDay()];

            // ✅ Filtriraj SVE polaske (i bazne, i korisničke) za izabranu destinaciju
            const relevant = DEPARTURES.filter(d => 
                d.dest === destSelect.value && 
                (!d.days || d.days.includes(today))
            ).sort((a, b) => {
                const [ha, ma] = a.time.split(':').map(Number);
                const [hb, mb] = b.time.split(':').map(Number);
                return (ha * 60 + ma + a.delay) - (hb * 60 + mb + b.delay);
            });

            relevant.forEach(dep => {
                const opt = document.createElement('option');
                opt.value = dep.time + '|' + dep.carrier;
                opt.textContent = `${dep.time}${dep.delay ? ` (+${dep.delay} min)` : ''} — ${dep.carrier}`;
                timeSelect.appendChild(opt);
            });
        });

        timeSelect.addEventListener('change', () => {
            if (!timeSelect.value) {
                voiceBtn.disabled = true;
                delayBtn.disabled = true;
                remindBtn.disabled = true;
                selectedDeparture = null;
                voiceOutput.innerHTML = '<i class="fas fa-microphone"></i> &nbsp; Izaberite vreme polaska.';
                return;
            }

            const [time, carrier] = timeSelect.value.split('|');
            selectedDeparture = DEPARTURES.find(d => d.time === time && d.carrier === carrier);
            voiceBtn.disabled = !selectedDeparture;
            delayBtn.disabled = !selectedDeparture;
            remindBtn.disabled = !selectedDeparture;
            voiceOutput.innerHTML = selectedDeparture 
                ? `<i class="fas fa-headphones"></i> &nbsp; Spreman za glasovni izveštaj ili kašnjenje za polazak u ${selectedDeparture.time}.`
                : '<i class="fas fa-microphone"></i> &nbsp; Izaberite vreme polaska.';
        });

        // ✅ OSTALE FUNKCIJE (identične prethodnoj verziji)
        delayBtn.addEventListener('click', () => {
            if (!selectedDeparture) return;

            DEPARTURES.filter(d => 
                d.dest === selectedDeparture.dest && 
                d.carrier === selectedDeparture.carrier
            ).forEach(d => {
                d.delay += 15;
            });

            saveToStorage();
            renderSchedule();
            // Ažuriraj i vremena u padajućem meniju
            const event = new Event('change');
            destSelect.dispatchEvent(event);
            
            const newTime = addMinutes(selectedDeparture.time, selectedDeparture.delay);
            voiceOutput.innerHTML = `<i class="fas fa-clock" style="color:#f97316;"></i> &nbsp; <strong>Kašnjenje od 15 minuta postavljeno.</strong><br>Novo vreme za ${selectedDeparture.carrier}: <strong>${newTime}</strong>`;
        });

        function addMinutes(timeStr, mins) {
            let [h, m] = timeStr.split(':').map(Number);
            m += mins;
            h += Math.floor(m / 60);
            m = m % 60;
            return `${String(h).padStart(2, '0')}:${String(m).padStart(2, '0')}`;
        }

        voiceBtn.addEventListener('click', () => {
            if (!selectedDeparture) return;

            const now = new Date();
            let [h, m] = selectedDeparture.time.split(':').map(Number);
            m += selectedDeparture.delay;
            h += Math.floor(m / 60);
            m = m % 60;
            const depTime = new Date();
            depTime.setHours(h, m, 0, 0);
            const diffMin = Math.round((depTime - now) / 60000);

            let statusMsg = "";
            if (selectedDeparture.delay > 0) {
                const newTimeSpeech = formatTimeForSpeech(selectedDeparture.time, selectedDeparture.delay);
                statusMsg = `Polazak ima kašnjenje od ${selectedDeparture.delay} minuta. Novo vreme: ${newTimeSpeech}. `;
            } else {
                if (diffMin < -5) {
                    statusMsg = "Polazak je već otpremljen. ";
                } else if (diffMin <= 5 && diffMin >= 0) {
                    statusMsg = `Polazak je uskoro — preostalo je ${Math.abs(diffMin)} minut${Math.abs(diffMin) === 1 ? '' : 'a'}. `;
                } else {
                    const sati = Math.floor(diffMin / 60);
                    const min = diffMin % 60;
                    const satStr = sati === 1 ? "sat" : sati < 5 ? "sata" : "sati";
                    const minStr = min === 1 ? "minut" : min < 5 ? "minuta" : "minuta";
                    statusMsg = `Polazak je za ${sati} ${satStr} i ${min} ${minStr}. `;
                }
            }

            const baseTimeSpeech = formatTimeForSpeech(selectedDeparture.time);
            const platformWord = platformWords[selectedDeparture.platform] || selectedDeparture.platform;

            const msg = `Dobrodošli u Automatski Call Centar Autobuske stanice Jagodina. ` +
                `Za relaciju Jagodina–${selectedDeparture.dest}, polazak je ${baseTimeSpeech}. ` +
                `Prevoznik: ${selectedDeparture.carrier}. ` +
                `Sledeći autobus polazi sa perona ${platformWord}. ` +
                `${statusMsg}Hvala na pozivu.`;

            voiceOutput.innerHTML = `<i class="fas fa-volume-up" style="color:#059669;"></i> &nbsp; <strong>Reprodukuje se...</strong><br><small>${msg}</small>`;

            const utterance = new SpeechSynthesisUtterance(msg);
            utterance.lang = 'sr-RS';
            utterance.rate = 0.92;
            utterance.pitch = 1.0;

            const voices = speechSynthesis.getVoices();
            const serbianVoice = voices.find(v => 
                (v.lang === 'sr-RS' || v.lang === 'sr') && 
                !v.name.toLowerCase().includes('female')
            );
            if (serbianVoice) utterance.voice = serbianVoice;

            speechSynthesis.speak(utterance);
            utterance.onend = () => {
                voiceOutput.innerHTML = `<i class="fas fa-check-circle" style="color:#10b981;"></i> &nbsp; Glasovni izveštaj završen.`;
            };
        });

        remindBtn.addEventListener('click', () => {
            if (!selectedDeparture) return;

            if (Notification.permission !== "granted") {
                notifPerm.style.display = 'block';
                return;
            }

            let [h, m] = selectedDeparture.time.split(':').map(Number);
            m += selectedDeparture.delay - 5;
            h += Math.floor(m / 60);
            m = m % 60;

            const now = new Date();
            const target = new Date();
            target.setHours(h, m, 0, 0);

            if (target < now) {
                alert('Polazak je već prošao.');
                return;
            }

            const delay = target.getTime() - now.getTime();
            setTimeout(() => {
                if (Notification.permission === "granted") {
                    new Notification("⏰ Podsetnik: Polazak uskoro!", {
                        body: `Jagodina → ${selectedDeparture.dest}\n${selectedDeparture.time}${selectedDeparture.delay ? ` (+${selectedDeparture.delay} min)` : ''} | ${selectedDeparture.carrier}\nPeron: ${selectedDeparture.platform}`,
                        icon: "https://cdn-icons-png.flaticon.com/512/1998/1998640.png"
                    });
                }
            }, delay);

            voiceOutput.innerHTML = `<i class="fas fa-bell" style="color:#f59e0b;"></i> &nbsp; <strong>Podsetnik postavljen!</strong><br>Bićete obavešteni 5 minuta pre polaska (nakon kašnjenja).`;
        });

        reqNotifBtn.addEventListener('click', async () => {
            const perm = await Notification.requestPermission();
            notifPerm.style.display = 'none';
            voiceOutput.innerHTML = perm === "granted" 
                ? `<i class="fas fa-check" style="color:#10b981;"></i> &nbsp; Obaveštenja su omogućena.` 
                : `<i class="fas fa-exclamation-triangle" style="color:#f59e0b;"></i> &nbsp; Obaveštenja su odbijena.`;
        });

        // ✅ INICIJALIZACIJA — SA RESTORACIJOM ADMIN SESIJE I AŽURIRANJEM MENIJA
        document.addEventListener('DOMContentLoaded', () => {
            updateClock();
            setInterval(updateClock, 1000);
            
            renderSchedule();
            updateDestinationSelect(); // ✅ KLJUČNO: popuni meni pri pokretanju
            restoreAdminState();
            
            speechSynthesis.getVoices();
            speechSynthesis.onvoiceschanged = () => {};
            
            startAutoRefresh();
        });
    </script>
</body>
</html>

