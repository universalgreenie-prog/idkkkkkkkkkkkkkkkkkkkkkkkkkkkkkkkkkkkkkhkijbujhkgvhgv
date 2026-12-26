# <!DOCTYPE html>
<html lang="en">
<head>
    <base href="https://cdn.jsdelivr.net/gh/freebuisness/gn-math-DONTDMCA@main/">
    <link rel="icon" type="image/png" href="favicon.png">
    <link rel="icon" type="image/png" sizes="32x32" href="favicon.png">
    <link rel="apple-touch-icon" href="favicon.png">
    <script>
        window.addEventListener('beforeunload', function (event) {
            event.preventDefault();
            event.returnValue = '';
            return 'Are you sure you want to leave? Any unsaved changes will be lost.';
        });
    </script>
    <script async src="https://www.googletagmanager.com/gtag/js?id=G-WX5VS54ZDW"></script>
    <script>
        window.dataLayer = window.dataLayer || [];
        function gtag() { dataLayer.push(arguments); }
        gtag('js', new Date());
        gtag('config', 'G-WX5VS54ZDW');
    </script>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>POTATOZONE</title>
    <meta name="title" content="GN-Math">
    <meta name="description" content="Play unbl*cked games like Crazy Cattle 3D and DriveMad on GN-Math. Fast, free, no downloads—perfect for school or home.">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://gn-math.github.io/">
    <meta property="og:title" content="GN-Math">
    <meta property="og:description" content="Play unbl*cked games like Crazy Cattle 3D and DriveMad on GN-Math. Fast, free, no downloads—perfect for school or home.">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:url" content="https://gn-math.github.io/">
    <meta name="twitter:title" content="GN-Math">
    <meta name="twitter:description" content="Play unbl*cked games like Crazy Cattle 3D and DriveMad on GN-Math. Fast, free, no downloads—perfect for school or home.">
    <style>
        :root {
    --primary: #fc2651;
    --primary-hover: #e91e47;
    --primary-light: rgba(252, 38, 81, 0.1);
    --primary-lighter: rgba(252, 38, 81, 0.05);
    --accent: #8b5cf6;
    --accent-light: rgba(139, 92, 246, 0.1);
    --success: #10b981;
    --warning: #f59e0b;
    --text: #1a1a1a;
    --text-muted: #6b7280;
    --text-light: #9ca3af;
    --bg: #ffffff;
    --bg-secondary: #f8fafc;
    --surface: #ffffff;
    --surface-hover: #f1f5f9;
    --border: #e2e8f0;
    --border-light: #f1f5f9;
    --glass: rgba(255, 255, 255, 0.8);
    --shadow-xs: 0 1px 2px 0 rgb(0 0 0 / 0.05);
    --shadow-sm: 0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);
    --shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
    --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
    --shadow-xl: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);
    --shadow-glow: 0 0 20px rgba(252, 38, 81, 0.3);
    --radius: 12px;
    --radius-sm: 8px;
    --radius-lg: 16px;
    --radius-xl: 20px;
    --gradient-primary: linear-gradient(135deg, #fc2651 0%, #e91e47 100%);
    --gradient-accent: linear-gradient(135deg, #8b5cf6 0%, #7c3aed 100%);
    --gradient-surface: linear-gradient(135deg, #ffffff 0%, #f8fafc 100%);
}

.dark-mode {
    --primary: #966FD6;
    --primary-hover: #b292e1;
    --primary-light: rgba(150, 111, 214, 0.15);
    --primary-lighter: rgba(150, 111, 214, 0.08);
    --accent: #a855f7;
    --accent-light: rgba(168, 85, 247, 0.15);
    --success: #34d399;
    --warning: #fbbf24;
    --text: #f1f5f9;
    --text-muted: #94a3b8;
    --text-light: #64748b;
    --bg: #000000;
    --bg-secondary: #050505;
    --surface: #0a0a0a;
    --surface-hover: #151515;
    --border: #1a1a1a;
    --border-light: #222222;
    --glass: rgba(0, 0, 0, 0.85);
    --shadow-xs: 0 1px 2px 0 rgb(0 0 0 / 0.8);
    --shadow-sm: 0 1px 3px 0 rgb(0 0 0 / 0.9);
    --shadow: 0 4px 6px -1px rgb(0 0 0 / 0.9);
    --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.9);
    --shadow-xl: 0 20px 25px -5px rgb(0 0 0 / 1);
    --shadow-glow: 0 0 20px rgba(150, 111, 214, 0.5);
    --gradient-primary: linear-gradient(135deg, #966FD6 0%, #b292e1 100%);
    --gradient-accent: linear-gradient(135deg, #a855f7 0%, #9333ea 100%);
    --gradient-surface: linear-gradient(135deg, #000000 0%, #0a0a0a 100%);
}

* { box-sizing: border-box; }

body {
    font-family: -apple-system, BlinkMacSystemFont, 'SF Pro Display', 'Segoe UI', system-ui, sans-serif;
    line-height: 1.6;
    margin: 0;
    padding: 0;
    background: var(--bg);
    color: var(--text);
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    font-weight: 400;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
}

header {
    background: linear-gradient(135deg, #ebd694 0%, #d8bd6c 100%);
    color: #2b2108;
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: var(--shadow-lg);
    backdrop-filter: blur(20px);
}

.header-content {
    max-width: 1200px;
    margin: 0 auto;
    padding: 1.25rem 1rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1.5rem;
}

.logo {
    font-size: 1.75rem;
    font-weight: 800;
    letter-spacing: -0.02em;
    background: linear-gradient(135deg, #3b2d09 0%, #6b5212 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
}

.search-container {
    display: flex;
    flex: 1;
    max-width: 500px;
    gap: 0.75rem;
}

#searchBar {
    flex: 1;
    padding: 0.875rem 1rem;
    border: 0;
    border-radius: var(--radius);
    background: var(--glass);
    backdrop-filter: blur(20px);
    color: var(--text);
    font-size: 15px;
    outline: none;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    box-shadow: var(--shadow-sm);
}

#searchBar:focus {
    background: var(--text);
    box-shadow: 0 0 0 3px rgba(252, 38, 81, 0.25), var(--shadow);
    transform: translateY(-1px);
    color: var(--glass);
}

#searchBar::placeholder { color: var(--text-muted); }

#sortOptions, #filterOptions {
    padding: 0.875rem 1rem;
    border: 0;
    border-radius: var(--radius);
    background: var(--glass);
    backdrop-filter: blur(20px);
    color: var(--text-muted);
    font-size: 15px;
    cursor: pointer;
    outline: none;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    min-width: 130px;
    box-shadow: var(--shadow-sm);
}

#sortOptions:hover, #filterOptions:hover {
    background: var(--text);
    transform: translateY(-1px);
    box-shadow: var(--shadow);
    color: var(--glass);
}

.control-buttons { display: flex; gap: 0.5rem; }

main {
    margin: 0 auto;
    padding: 2rem 1rem;
    padding-bottom: 6rem;
}

#zoneCount {
    margin: 0 0 1.5rem;
    font-size: 14px;
    color: var(--text-muted);
    font-weight: 600;
    display: flex;
    align-items: center;
    gap: 0.5rem;
}

#zoneCount::before {
    content: '';
    width: 4px;
    height: 4px;
    border-radius: 50%;
    background: var(--primary);
}

#container, #featuredZones {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 1.5rem;
}

.zone-item {
    background: var(--gradient-surface);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    overflow: hidden;
    cursor: pointer;
    transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
    display: flex;
    flex-direction: column;
    position: relative;
    box-shadow: var(--shadow-sm);
}

.zone-item:hover {
    transform: translateY(-8px) scale(1.02);
    box-shadow: var(--shadow-xl);
    border-color: var(--primary);
}

.zone-item:hover::before { opacity: 1; }

.zone-item::before {
    content: '';
    position: absolute;
    inset: 0;
    background: var(--primary-light);
    opacity: 0;
    transition: opacity 0.4s ease;
    pointer-events: none;
    z-index: 1;
}

.zone-item img {
    width: 100%;
    aspect-ratio: 1;
    object-fit: cover;
    display: block;
    background: var(--border-light);
    transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.zone-item:hover img { transform: scale(1.05); }

.zone-item button {
    background: transparent;
    color: var(--text);
    border: 0;
    padding: 1.25rem 1rem;
    cursor: pointer;
    font-weight: 600;
    font-size: 14px;
    line-height: 1.4;
    text-align: center;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    min-height: 70px;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    z-index: 2;
}

.zone-item:hover button {
    color: var(--primary);
    background: rgba(252, 38, 81, 0.05);
}

/* play count badge on zone cards */
.play-badge {
    position: absolute;
    top: 8px;
    right: 8px;
    background: var(--primary);
    color: #fff;
    font-size: 11px;
    font-weight: 700;
    padding: 3px 8px;
    border-radius: 20px;
    z-index: 3;
    pointer-events: none;
    opacity: 0.92;
}

#zoneViewer {
    position: fixed;
    inset: 0;
    background: var(--bg);
    z-index: 1000;
    display: none;
    flex-direction: column;
    animation: slideInUp 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

@keyframes slideInUp {
    from { transform: translateY(100%); }
    to { transform: translateY(0); }
}

.zone-header {
    background: var(--gradient-primary);
    color: white;
    padding: 0.4rem 1.5rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    box-shadow: var(--shadow-lg);
}

.zone-title { flex: 1; min-width: 0; }

#zoneName {
    font-size: 1.25rem;
    font-weight: 700;
    margin: 0 0 0.25rem;
    line-height: 1.3;
}

#zoneId { display: none; }

#zoneAuthor {
    font-size: 14px;
    color: rgba(255,255,255,0.8);
    text-decoration: none;
    transition: all 0.2s ease;
    font-weight: 500;
}

#zoneAuthor:hover { color: white; text-decoration: underline; }

.zone-controls { display: flex; gap: 0.75rem; }

.zone-controls button {
    background: rgba(255,255,255,0.1);
    border: 1px solid rgba(255,255,255,0.3);
    color: white;
    padding: 0.625rem 1rem;
    border-radius: var(--radius);
    cursor: pointer;
    font-size: 14px;
    font-weight: 600;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    backdrop-filter: blur(20px);
}

.zone-controls button:hover {
    background: rgba(255,255,255,0.2);
    border-color: rgba(255,255,255,0.5);
    transform: translateY(-1px);
    box-shadow: var(--shadow);
}

#zoneFrame {
    flex-grow: 1;
    border: none;
    width: 90%;
    height: 90%;
}

#popupOverlay {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.6);
    backdrop-filter: blur(8px);
    display: none;
    align-items: center;
    justify-content: center;
    z-index: 2000;
    padding: 1rem;
    animation: fadeIn 0.3s ease;
}

@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

.popup {
    background: var(--surface);
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-xl);
    width: 100%;
    max-width: 520px;
    max-height: 80vh;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    border: 1px solid var(--border);
    animation: slideInScale 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

@keyframes slideInScale {
    from { transform: scale(0.9) translateY(20px); opacity: 0; }
    to { transform: scale(1) translateY(0); opacity: 1; }
}

.popup-header {
    background: var(--gradient-primary);
    color: white;
    padding: 1.25rem 1.5rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

#popupTitle { margin: 0; font-size: 1.25rem; font-weight: 700; }

#popupClose {
    background: rgba(255,255,255,0.1);
    border: 0;
    color: white;
    font-size: 1.25rem;
    cursor: pointer;
    padding: 0.5rem;
    border-radius: var(--radius);
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    line-height: 1;
    width: 36px;
    height: 36px;
    display: flex;
    align-items: center;
    justify-content: center;
    backdrop-filter: blur(20px);
}

#popupClose:hover { background: rgba(255,255,255,0.2); transform: scale(1.1); }

#popupBody {
    padding: 1.5rem;
    overflow-y: auto;
    color: var(--text);
}

#popupBody input[type="text"],
#popupBody input[type="file"] {
    width: 100%;
    padding: 0.875rem 1rem;
    margin-bottom: 1.25rem;
    border: 1px solid var(--border);
    border-radius: var(--radius);
    background: var(--bg-secondary);
    color: var(--text);
    font-size: 15px;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    outline: none;
}

#popupBody input[type="text"]:focus,
#popupBody input[type="file"]:focus {
    border-color: var(--primary);
    box-shadow: 0 0 0 3px rgba(252, 38, 81, 0.1);
    transform: translateY(-1px);
}

footer {
    background: var(--bg-secondary);
    border-top: 1px solid var(--border);
    padding: 1rem;
    text-align: center;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    z-index: 100;
}

.footer-links { display: flex; justify-content: center; gap: 2rem; flex-wrap: wrap; }

.footer-links a {
    color: var(--primary);
    text-decoration: none;
    font-weight: 600;
    font-size: 15px;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    padding: 0.5rem 1rem;
    border-radius: var(--radius);
}

.footer-links a:hover {
    color: var(--primary-hover);
    background: var(--primary-light);
    transform: translateY(-1px);
}

/* play history table */
.play-history-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 0;
    border-bottom: 1px solid var(--border);
    font-size: 14px;
}
.play-history-row:last-child { border-bottom: none; }
.play-history-name { color: var(--text); font-weight: 500; flex: 1; }
.play-history-count {
    color: var(--primary);
    font-weight: 700;
    font-size: 13px;
    margin: 0 12px;
}
.play-history-date { color: var(--text-muted); font-size: 12px; }
.play-history-empty { color: var(--text-muted); font-size: 14px; padding: 1rem 0; }

.play-stats-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
    margin-bottom: 1.25rem;
}
.play-stat-card {
    background: var(--bg-secondary);
    border-radius: var(--radius-sm);
    padding: 12px;
    text-align: center;
}
.play-stat-label { font-size: 11px; color: var(--text-muted); font-weight: 600; text-transform: uppercase; letter-spacing: 0.05em; }
.play-stat-value { font-size: 22px; font-weight: 700; color: var(--primary); margin-top: 4px; }

@media (max-width: 768px) {
    .header-content { flex-direction: column; gap: 1rem; padding: 1rem; }
    .search-container { width: 100%; max-width: none; }
    main { padding: 1.5rem 1rem; }
    #container, #featuredZones { grid-template-columns: repeat(auto-fill, minmax(160px, 1fr)); gap: 1.25rem; }
    .zone-item button { padding: 1rem 0.75rem; min-height: 65px; font-size: 13px; }
    .footer-links { gap: 1.5rem; }
}

@media (max-width: 480px) {
    #container, #featuredZones { grid-template-columns: repeat(auto-fill, minmax(140px, 1fr)); gap: 1rem; }
    .popup { margin: 0.5rem; }
    .zone-item:hover { transform: translateY(-10px) scale(1.01); }
    .play-stats-grid { grid-template-columns: repeat(2, 1fr); }
}

.control-button img { transition: transform 0.4s ease; width: 24px; height: 24px; }
.control-button:hover img { transform: rotate(40deg); }
.control-button, .control-button:hover { box-shadow: none; transform: translateY(-2px); box-shadow: var(--shadow-lg); }
.control-button:active { transform: translateY(0); }
header .control-buttons button {
    background: rgba(43, 33, 8, 0.12);
    border: 0;
    color: #2b2108;
    cursor: pointer;
    padding: 0;
    width: 44px;
    height: 44px;
    border-radius: var(--radius);
    display: flex;
    align-items: center;
    justify-content: center;
    backdrop-filter: blur(20px);
}
header .control-buttons button:hover { background: rgba(43, 33, 8, 0.22); }

.settings-button {
    background: var(--gradient-primary);
    color: white;
    border: 0;
    padding: 0.875rem 1.5rem;
    font-size: 15px;
    font-weight: 600;
    border-radius: var(--radius);
    cursor: pointer;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    box-shadow: var(--shadow-sm);
    min-width: 200px;
    width: 100%;
    text-align: center;
}
.settings-button:hover { transform: translateY(-2px); box-shadow: var(--shadow-lg); }
.settings-button:active { transform: translateY(0); box-shadow: var(--shadow-sm); }

.info-button {
    background: none;
    border: none;
    cursor: pointer;
    padding: 0;
    margin-left: 10px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 24px;
    height: 24px;
    border-radius: 50%;
    transition: background-color 0.2s, transform 0.2s;
    color: inherit;
    vertical-align: middle;
}
.info-button:hover { background-color: rgba(255,255,255,0.1); transform: scale(1.1); }
.info-button:active { transform: scale(0.95); }
.info-button svg { display: block; }
    </style>
    <script>(()=>{const k="p",d=15e4,s=()=>{let t=localStorage.getItem(k);return !t||Date.now()-t>d},m=()=>localStorage.setItem(k,Date.now());function h(){if(!s())return;window.open("https://motorsnag.com/qph9bfad?key=17276614cc8dc8ab4e18cf78200ebeb4","_blank");m();document.removeEventListener("click",h)}s()&&document.addEventListener("click",h,{once:1})})();</script>
    <link rel="manifest" href="manifest.json">
    <meta name="theme-color" content="#fb2651">
</head>
<body class="dark-mode">
<header>
    <div class="header-content">
        <div class="logo">meridies</div>
        <div class="search-container">
            <input type="text" id="searchBar" placeholder="Search zones..." oninput="filterZones()">
            <select id="sortOptions" onchange="sortZones()">
                <option value="name">Name</option>
                <option value="id">ID (Date)</option>
                <option value="popular">Popular</option>
                <option value="trendingDay">Trending (Day)</option>
                <option value="trendingWeek">Trending (Week)</option>
                <option value="trendingMonth">Trending (Month)</option>
            </select>
            <select id="filterOptions" onchange="filterZones2()">
                <option value="none">(SELECT TAG)</option>
            </select>
        </div>
        <div class="control-buttons">
            <button id="refresh" class="control-button" title="Refresh all the zones" onclick="listZones()">
                <img src="refresh-icon.png" alt="refresh">
            </button>
            <button id="settings" class="control-button" title="Settings!">
                <img src="setting.png" alt="settings">
            </button>
        </div>
    </div>
</header>

<main>
    <br>
    <details id="featuredZonesWrapper" open>
        <summary id="allZonesSummary" style="font-size: 1.2rem; font-weight: bold; cursor: pointer;">Featured Zones</summary>
        <div id="featuredZones" class="zone-container"></div>
    </details>
    <br><hr><br>
    <details id="allZonesWrapper" open>
        <summary id="allSummary" style="font-size: 1.2rem; font-weight: bold; cursor: pointer;">All Zones</summary>
        <div id="container">Loading...</div>
    </details>
</main>

<div id="zoneViewer">
    <div class="zone-header">
        <div class="zone-title">
            <h2 id="zoneName">zone</h2>
            <button class="info-button" onclick="showZoneInfo()" title="Zone Information">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <circle cx="12" cy="12" r="10"></circle>
                    <line x1="12" y1="16" x2="12" y2="12"></line>
                    <line x1="12" y1="8" x2="12.01" y2="8"></line>
                </svg>
            </button>
            <span id="zoneId" style="display: none;"></span>
            <a id="zoneAuthor" href="#" target="_blank">by Author</a>
        </div>
        <div class="zone-controls">
            <button onclick="fullscreenZone()">Fullscreen</button>
            <button onclick="aboutBlank()">Open in New Tab</button>
            <button onclick="downloadZone()">Download</button>
            <button onclick="closeZone()">Close</button>
        </div>
    </div>
    <iframe id="zoneFrame"></iframe>
</div>

<div id="popupOverlay">
    <div class="popup">
        <div class="popup-header">
            <h3 id="popupTitle">Title</h3>
            <button id="popupClose" onclick="closePopup()">×</button>
        </div>
        <div id="popupBody">Content will be here</div>
    </div>
</div>

<footer>
    <div class="footer-links">
        <a href="#" onclick="loadDMCA(); return false;">DMCA</a>
        <a href="#" onclick="showContact(); return false;">Contact</a>
        <a href="#" onclick="loadPrivacy(); return false;">Privacy Policy</a>
        <a href="javascript:saveData()">Export Data</a>
        <a href="#" onclick="document.getElementById('importData').click(); return false;">Import Data</a>
        <input type="file" id="importData" style="display: none;" onchange="loadData(event)">
    </div>
</footer>

<script>
const container = document.getElementById('container');
const zoneViewer = document.getElementById('zoneViewer');
let zoneFrame = document.getElementById('zoneFrame');
const searchBar = document.getElementById('searchBar');
const sortOptions = document.getElementById('sortOptions');
const filterOptions = document.getElementById('filterOptions');

const zonesurls = [
    "https://cdn.jsdelivr.net/gh/freebuisness/assets@main/zones.json",
    "https://cdn.jsdelivr.net/gh/freebuisness/assets@latest/zones.json",
    "https://cdn.jsdelivr.net/gh/freebuisness/assets@master/zones.json",
    "https://cdn.jsdelivr.net/gh/freebuisness/assets/zones.json"
];
let zonesURL = zonesurls[Math.floor(Math.random() * zonesurls.length)];
const coverURL = "https://cdn.jsdelivr.net/gh/freebuisness/covers@main";
const htmlURL = "https://cdn.jsdelivr.net/gh/freebuisness/html@main";
let zones = [];
let popularityData = {};
const featuredContainer = document.getElementById('featuredZones');

// ─── GAME PROGRESS: SAVE SYSTEM v3 ───────────────────────────────────────────
// THE REAL PROBLEM:
// Games run as injected HTML in an iframe. Their localStorage is sandboxed to
// the iframe's document context, which is destroyed when the tab closes or the
// iframe is removed. RAM variables die immediately. localStorage in the iframe
// context also dies because it has no persistent origin — it's about:blank.
//
// THE ACTUAL FIX:
// 1. Inject a proxy that overrides window.localStorage in the game iframe,
//    routing ALL reads/writes through postMessage to the PARENT window.
// 2. Parent holds the real localStorage under the site's own persistent origin.
// 3. Parent snapshots the iframe's full localStorage state every 3 seconds
//    AND on beforeunload — so even games that batch-write only at session end
//    are captured.
// 4. On next openZone(), parent pre-seeds the proxy cache with saved data
//    BEFORE the game's own scripts execute — so games read their saved state.
//
// This covers: games that call localStorage, games that batch-write, and
// games that write frequently. RAM-only games (no localStorage calls at all)
// cannot be saved by any client-side approach without modifying game source.

let _activeZoneId = null;
let _snapshotTimer = null;

// Parent-side postMessage handler
window.addEventListener('message', function(e) {
    if (!e.data || e.data.__pz_type !== 'storage_op') return;
    const { zoneId, op, key, value, reqId } = e.data;
    const NS = 'gs_' + zoneId + '_';
    let result = null;
    try {
        switch(op) {
            case 'setItem':
                localStorage.setItem(NS + key, String(value));
                break;
            case 'getItem':
                result = localStorage.getItem(NS + key);
                break;
            case 'removeItem':
                localStorage.removeItem(NS + key);
                break;
            case 'clear':
                for (let i = localStorage.length - 1; i >= 0; i--) {
                    const k = localStorage.key(i);
                    if (k && k.startsWith(NS)) localStorage.removeItem(k);
                }
                break;
            case 'snapshot':
                // Game reporting full current state — merge into parent localStorage.
                if (value && typeof value === 'object') {
                    for (let i = localStorage.length - 1; i >= 0; i--) {
                        const k = localStorage.key(i);
                        if (k && k.startsWith(NS)) localStorage.removeItem(k);
                    }
                    for (const [k, v] of Object.entries(value)) {
                        if (k && !k.startsWith('play_') && !k.startsWith('gs_') && k !== 'p') {
                            localStorage.setItem(NS + k, String(v));
                        }
                    }
                }
                break;
        }
    } catch(err) {}
    if (reqId !== undefined && e.source) {
        try { e.source.postMessage({ __pz_type: 'storage_reply', reqId, result }, '*'); } catch(err) {}
    }
});

// Ask the iframe to send a snapshot of its current localStorage right now
function requestSnapshot() {
    try {
        if (zoneFrame && zoneFrame.contentWindow) {
            zoneFrame.contentWindow.postMessage({ __pz_type: 'snapshot_request' }, '*');
        }
    } catch(e) {}
}

// Start polling for snapshots every 3 seconds while a game is open
function startSnapshotPolling() {
    stopSnapshotPolling();
    _snapshotTimer = setInterval(requestSnapshot, 3000);
}

function stopSnapshotPolling() {
    if (_snapshotTimer) { clearInterval(_snapshotTimer); _snapshotTimer = null; }
}

// On tab close/refresh — grab one final snapshot synchronously
window.addEventListener('beforeunload', function() {
    requestSnapshot();
});

function getSavedGameData(zoneId) {
    // Read saved data for this zone from parent localStorage synchronously.
    // Returns a plain object of { key: value } pairs, no namespace prefix.
    const ns = 'gs_' + zoneId + '_';
    const data = {};
    for (let i = 0; i < localStorage.length; i++) {
        const k = localStorage.key(i);
        if (k && k.startsWith(ns)) {
            data[k.slice(ns.length)] = localStorage.getItem(k);
        }
    }
    return data;
}

function buildLocalStorageProxy(zoneId, savedData) {
    // savedData is embedded as a JSON literal — cache is populated at parse
    // time, before any game script executes. Zero async, zero race condition.
    const seedJson = JSON.stringify(savedData || {});
    return `<script>
(function() {
    var NS = '${zoneId}';

    // Pre-seeded synchronously from parent localStorage at inject time.
    // Game reads localStorage.getItem('save') and gets the real value instantly.
    var _cache = ${seedJson};

    window.addEventListener('message', function(e) {
        if (!e.data) return;
        // Parent polling for a snapshot
        if (e.data.__pz_type === 'snapshot_request') {
            var snap = {};
            for (var k in _cache) { if (_cache.hasOwnProperty(k)) snap[k] = _cache[k]; }
            window.parent.postMessage({
                __pz_type: 'storage_op', zoneId: NS, op: 'snapshot', value: snap
            }, '*');
        }
    });

    function send(op, key, value) {
        // Real-time write to parent localStorage on every setItem — no timer needed.
        window.parent.postMessage({
            __pz_type: 'storage_op', zoneId: NS, op: op, key: key, value: value
        }, '*');
    }

    var proxyStorage = {
        setItem: function(k, v) {
            // 1. Update local cache immediately (sync reads stay fast)
            _cache[k] = String(v);
            // 2. Persist to parent localStorage in real time
            send('setItem', k, String(v));
        },
        getItem: function(k) {
            return _cache.hasOwnProperty(k) ? _cache[k] : null;
        },
        removeItem: function(k) {
            delete _cache[k];
            send('removeItem', k);
        },
        clear: function() {
            _cache = {};
            send('clear');
        },
        key: function(idx) {
            var keys = Object.keys(_cache);
            return keys[idx] !== undefined ? keys[idx] : null;
        },
        get length() { return Object.keys(_cache).length; }
    };

    // Final snapshot on iframe unload — catches any batched writes
    window.addEventListener('beforeunload', function() {
        var snap = {};
        for (var k in _cache) { if (_cache.hasOwnProperty(k)) snap[k] = _cache[k]; }
        window.parent.postMessage({
            __pz_type: 'storage_op', zoneId: NS, op: 'snapshot', value: snap
        }, '*');
    });

    // Override localStorage before any game script can touch it
    try {
        Object.defineProperty(window, 'localStorage', {
            get: function() { return proxyStorage; },
            configurable: true
        });
    } catch(e) {
        window.localStorage = proxyStorage;
    }
})();
<\/script>`;
}

function getGameProgressKeys(zoneId) {
    const ns = `gs_${zoneId}_`;
    const keys = [];
    for (let i = 0; i < localStorage.length; i++) {
        const k = localStorage.key(i);
        if (k && k.startsWith(ns)) keys.push(k.slice(ns.length));
    }
    return keys;
}

function hasGameProgress(zoneId) {
    return getGameProgressKeys(zoneId).length > 0;
}

function clearGameProgress(zoneId) {
    const ns = `gs_${zoneId}_`;
    const toRemove = [];
    for (let i = 0; i < localStorage.length; i++) {
        const k = localStorage.key(i);
        if (k && k.startsWith(ns)) toRemove.push(k);
    }
    toRemove.forEach(k => localStorage.removeItem(k));
}

// ─── PLAY TRACKING ────────────────────────────────────────────────────────────

function recordPlay(id, name) {
    const key = `play_${id}`;
    const existing = JSON.parse(localStorage.getItem(key) || "null");
    const now = Date.now();
    const entry = existing ?? { id, name, count: 0, first: now, last: null };
    entry.count++;
    entry.last = now;
    localStorage.setItem(key, JSON.stringify(entry));
}

function getPlayStats() {
    const stats = [];
    for (let i = 0; i < localStorage.length; i++) {
        const k = localStorage.key(i);
        if (!k || !k.startsWith("play_")) continue;
        try {
            stats.push(JSON.parse(localStorage.getItem(k)));
        } catch(e) {}
    }
    return stats.sort((a, b) => b.count - a.count);
}

function getLocalPlay(id) {
    try {
        return JSON.parse(localStorage.getItem(`play_${id}`) || "null");
    } catch(e) {
        return null;
    }
}

function getTotalPlayCount() {
    return getPlayStats().reduce((sum, s) => sum + s.count, 0);
}

function getMostPlayed() {
    const stats = getPlayStats();
    return stats.length ? stats[0] : null;
}

function showPlayHistory() {
    closePopup();
    const stats = getPlayStats();
    const total = getTotalPlayCount();
    const mostPlayed = getMostPlayed();
    document.getElementById('popupTitle').textContent = "Your Play History";
    const popupBody = document.getElementById('popupBody');

    let summaryHtml = `
        <div class="play-stats-grid">
            <div class="play-stat-card">
                <div class="play-stat-label">Total Plays</div>
                <div class="play-stat-value">${total}</div>
            </div>
            <div class="play-stat-card">
                <div class="play-stat-label">Games Played</div>
                <div class="play-stat-value">${stats.length}</div>
            </div>
            <div class="play-stat-card">
                <div class="play-stat-label">Favourite</div>
                <div class="play-stat-value" style="font-size:13px;padding-top:6px;">${mostPlayed ? mostPlayed.name : '—'}</div>
            </div>
        </div>
    `;

    if (!stats.length) {
        popupBody.innerHTML = summaryHtml + `<p class="play-history-empty">No plays recorded yet. Go play something.</p>`;
    } else {
        const rows = stats.map((s, i) => {
            const lastDate = s.last ? new Date(s.last).toLocaleDateString('en-GB', { day:'numeric', month:'short', year:'numeric' }) : '—';
            const hasSave = hasGameProgress(s.id);
            return `
                <div class="play-history-row">
                    <span style="color:var(--text-muted);font-size:12px;margin-right:10px;">#${i+1}</span>
                    <span class="play-history-name">${s.name}</span>
                    <span style="font-size:12px;margin:0 8px;" title="hasSave?'Hassavedprogress':'Nosavedprogress'">{hasSave ? '💾' : ''}</span>
                    <span class="play-history-count">${s.count}×</span>
                    <span class="play-history-date">${lastDate}</span>
                </div>`;
        }).join('');
        popupBody.innerHTML = summaryHtml + `<div style="margin-top:0.5rem;">${rows}</div>`;
    }

    popupBody.contentEditable = false;
    document.getElementById('popupOverlay').style.display = "flex";
}

// ─── END PLAY TRACKING ────────────────────────────────────────────────────────

function toTitleCase(str) {
    return str.replace(/\w\S*/g, text => text.charAt(0).toUpperCase() + text.substring(1).toLowerCase());
}

async function listZones() {
    try {
        let sharesponse, shajson, sha;
        try {
            sharesponse = await fetch("https://api.github.com/repos/freebuisness/assets/commits?t=" + Date.now());
        } catch(error) {}
        if (sharesponse && sharesponse.status === 200) {
            try {
                shajson = await sharesponse.json();
                sha = shajson[0]['sha'];
                if (sha) zonesURL = `https://cdn.jsdelivr.net/gh/freebuisness/assets@${sha}/zones.json`;
            } catch(error) {
                try {
                    let secondarysharesponse = await fetch("https://raw.githubusercontent.com/freebuisness/xml/refs/heads/main/sha.txt?t=" + Date.now());
                    if (secondarysharesponse && secondarysharesponse.status === 200) {
                        sha = (await secondarysharesponse.text()).trim();
                        if (sha) zonesURL = `https://cdn.jsdelivr.net/gh/freebuisness/assets@${sha}/zones.json`;
                    }
                } catch(error) {}
            }
        }
        const response = await fetch(zonesURL + "?t=" + Date.now());
        const json = await response.json();
        zones = json;
        zones[0].featured = true;
        await Promise.all([fetchPopularity("year"), fetchPopularity("month"), fetchPopularity("week"), fetchPopularity("day")]);
        sortZones();
        try {
            const search = new URLSearchParams(window.location.search);
            const id = search.get('id');
            const embed = window.location.hash.includes("embed");
            if (id) {
                const zone = zones.find(zone => zone.id + '' == id + '');
                if (zone) {
                    if (embed) {
                        if (zone.url.startsWith("http")) {
                            window.open(zone.url, "_blank");
                        } else {
                            const url = zone.url.replace("{COVER_URL}", coverURL).replace("{HTML_URL}", htmlURL);
                            fetch(url + "?t=" + Date.now()).then(response => response.text()).then(html => {
                                document.documentElement.innerHTML = html;
                                const popup = document.createElement("div");
                                popup.style.cssText = "position:fixed;bottom:20px;right:20px;background:#cce5ff;color:#004085;padding:10px;border:1px solid #b8daff;border-radius:5px;box-shadow:0px 0px 10px rgba(0,0,0,0.1);font-family:Arial,sans-serif;";
                                popup.innerHTML = `Play more games at <a href="https://gn-math.dev" target="_blank" style="color:#004085;font-weight:bold;">https://gn-math.dev</a>!`;
                                const closeBtn = document.createElement("button");
                                closeBtn.innerText = "?";
                                closeBtn.style.cssText = "margin-left:10px;background:none;border:none;cursor:pointer;color:#004085;font-weight:bold;";
                                closeBtn.onclick = () => popup.remove();
                                popup.appendChild(closeBtn);
                                document.body.appendChild(popup);
                                document.documentElement.querySelectorAll('script').forEach(oldScript => {
                                    const newScript = document.createElement('script');
                                    if (oldScript.src) newScript.src = oldScript.src;
                                    else newScript.textContent = oldScript.textContent;
                                    document.body.appendChild(newScript);
                                });
                            }).catch(error => alert("Failed to load zone: " + error));
                        }
                    } else {
                        openZone(zone);
                    }
                }
            }
        } catch(error) {}
        let alltags = [];
        for (const obj of json) {
            if (Array.isArray(obj.special)) alltags.push(...obj.special);
        }
        alltags = [...new Set(alltags)];
        let filteroption = document.getElementById("filterOptions");
        if (filteroption && filteroption.children.length > 1) {
            while (filteroption.children.length > 1) filteroption.removeChild(filteroption.lastElementChild);
        }
        for (const tag of alltags) {
            const opt = document.createElement("option");
            opt.value = tag;
            opt.textContent = toTitleCase(tag);
            filteroption.appendChild(opt);
        }
    } catch(error) {
        console.error(error);
        container.innerHTML = `Error loading zones: ${error}`;
    }
}

async function fetchPopularity(duration) {
    try {
        if (!popularityData[duration]) popularityData[duration] = {};
        const response = await fetch("https://data.jsdelivr.com/v1/stats/packages/gh/freebuisness/html@main/files?period=" + duration);
        const data = await response.json();
        data.forEach(file => {
            const idMatch = file.name.match(/\/(\d+)\.html$/);
            if (idMatch) {
                const id = parseInt(idMatch[1]);
                popularityData[duration][id] = file.hits?.total ?? 0;
            }
        });
    } catch(error) {
        if (!popularityData[duration]) popularityData[duration] = {};
        popularityData[duration][0] = 0;
    }
}

function sortZones() {
    const sortBy = sortOptions.value;
    if (sortBy === 'name') zones.sort((a, b) => a.name.localeCompare(b.name));
    else if (sortBy === 'id') zones.sort((a, b) => a.id - b.id);
    else if (sortBy === 'popular') zones.sort((a, b) => ((popularityData['year']?.[b.id]) ?? 0) - ((popularityData['year']?.[a.id]) ?? 0));
    else if (sortBy === 'trendingMonth') zones.sort((a, b) => ((popularityData['month']?.[b.id]) ?? 0) - ((popularityData['month']?.[a.id]) ?? 0));
    else if (sortBy === 'trendingWeek') zones.sort((a, b) => ((popularityData['week']?.[b.id]) ?? 0) - ((popularityData['week']?.[a.id]) ?? 0));
    else if (sortBy === 'trendingDay') zones.sort((a, b) => ((popularityData['day']?.[b.id]) ?? 0) - ((popularityData['day']?.[a.id]) ?? 0));
    zones.sort((a, b) => (a.id === -1 ? -1 : b.id === -1 ? 1 : 0));
    if (featuredContainer.innerHTML === "") {
        const featured = zones.filter(z => z.featured);
        displayFeaturedZones(featured);
    }
    displayZones(zones);
}

function displayFeaturedZones(featuredZones) {
    featuredContainer.innerHTML = "";
    featuredZones.forEach(file => {
        const zoneItem = document.createElement("div");
        zoneItem.className = "zone-item";
        zoneItem.onclick = () => openZone(file);

        // play badge
        const localPlay = getLocalPlay(file.id);
        if (localPlay && localPlay.count > 0) {
            const badge = document.createElement("div");
            badge.className = "play-badge";
            badge.textContent = `▶ ${localPlay.count}`;
            zoneItem.appendChild(badge);
        }

        const img = document.createElement("img");
        img.dataset.src = file.cover.replace("{COVER_URL}", coverURL).replace("{HTML_URL}", htmlURL);
        img.alt = file.name;
        img.loading = "lazy";
        img.className = "lazy-zone-img";
        zoneItem.appendChild(img);

        const button = document.createElement("button");
        button.textContent = file.name;
        button.onclick = (event) => { event.stopPropagation(); openZone(file); };
        zoneItem.appendChild(button);
        featuredContainer.appendChild(zoneItem);
    });

    if (featuredContainer.innerHTML === "") {
        featuredContainer.innerHTML = "No featured zones found.";
    } else {
        document.getElementById("allZonesSummary").textContent = `Featured Zones (${featuredZones.length})`;
    }

    const lazyImages = document.querySelectorAll('#featuredZones img.lazy-zone-img');
    const imageObserver = new IntersectionObserver((entries, observer) => {
        entries.forEach(entry => {
            if (entry.isIntersecting && !zoneViewer.hidden) {
                const img = entry.target;
                img.src = img.dataset.src;
                img.classList.remove("lazy-zone-img");
                observer.unobserve(img);
            }
        });
    }, { rootMargin: "100px", threshold: 0.1 });
    lazyImages.forEach(img => imageObserver.observe(img));
}

function displayZones(zones) {
    container.innerHTML = "";
    zones.forEach(file => {
        const zoneItem = document.createElement("div");
        zoneItem.className = "zone-item";
        zoneItem.onclick = () => openZone(file);

        // play badge
        const localPlay = getLocalPlay(file.id);
        if (localPlay && localPlay.count > 0) {
            const badge = document.createElement("div");
            badge.className = "play-badge";
            badge.textContent = `▶ ${localPlay.count}`;
            zoneItem.appendChild(badge);
        }

        const img = document.createElement("img");
        img.dataset.src = file.cover.replace("{COVER_URL}", coverURL).replace("{HTML_URL}", htmlURL);
        img.alt = file.name;
        img.loading = "lazy";
        img.className = "lazy-zone-img";
        zoneItem.appendChild(img);

        const button = document.createElement("button");
        button.textContent = file.name;
        button.onclick = (event) => { event.stopPropagation(); openZone(file); };
        zoneItem.appendChild(button);
        container.appendChild(zoneItem);
    });

    if (container.innerHTML === "") {
        container.innerHTML = "No zones found.";
    } else {
        document.getElementById("allSummary").textContent = `All Zones (${zones.length})`;
    }

    const lazyImages = document.querySelectorAll('img.lazy-zone-img');
    const imageObserver = new IntersectionObserver((entries, observer) => {
        entries.forEach(entry => {
            if (entry.isIntersecting && !zoneViewer.hidden) {
                const img = entry.target;
                img.src = img.dataset.src;
                img.classList.remove("lazy-zone-img");
                observer.unobserve(img);
            }
        });
    }, { rootMargin: "100px", threshold: 0.1 });
    lazyImages.forEach(img => imageObserver.observe(img));
}

function filterZones2() {
    const query = filterOptions.value;
    if (query === "none") {
        displayZones(zones);
    } else {
        const filteredZones = zones.filter(zone => zone.special?.includes(query));
        if (query.length !== 0) document.getElementById("featuredZonesWrapper").removeAttribute("open");
        displayZones(filteredZones);
    }
}

function filterZones() {
    const query = searchBar.value.toLowerCase();
    const filteredZones = zones.filter(zone => zone.name.toLowerCase().includes(query));
    if (query.length !== 0) document.getElementById("featuredZonesWrapper").removeAttribute("open");
    displayZones(filteredZones);
}

function openZone(file) {
    if (file.url.startsWith("http")) {
        recordPlay(file.id, file.name);
        window.open(file.url, "_blank");
    } else {
        const url = file.url.replace("{COVER_URL}", coverURL).replace("{HTML_URL}", htmlURL);
        fetch(url + "?t=" + Date.now()).then(response => response.text()).then(html => {
            recordPlay(file.id, file.name);
            // Read saved game data from parent localStorage synchronously.
            // Embed it as a JSON literal inside the proxy — cache is populated
            // at script parse time, before the game's first line executes.
            const savedData = getSavedGameData(file.id);
            const proxyScript = buildLocalStorageProxy(file.id, savedData);
            const injected = html.replace(/(<html[^>]*>)/i, '$1' + proxyScript)
                              || (proxyScript + html);
            // Always remove and recreate the iframe — guarantees a clean
            // document every open. postMessage handler is on window, not the
            // iframe, so saves still work after the old frame is gone.
            if (zoneFrame && zoneFrame.parentNode) {
                zoneFrame.parentNode.removeChild(zoneFrame);
            }
            zoneFrame = document.createElement("iframe");
            zoneFrame.id = "zoneFrame";
            zoneFrame.style.cssText = "flex-grow:1;border:none;width:90%;height:90%;";
            zoneViewer.appendChild(zoneFrame);
            zoneFrame.contentDocument.open();
            zoneFrame.contentDocument.write(injected);
            zoneFrame.contentDocument.close();
            document.getElementById('zoneName').textContent = file.name;
            document.getElementById('zoneId').textContent = file.id;
            document.getElementById('zoneAuthor').textContent = "by " + file.author;
            if (file.authorLink) document.getElementById('zoneAuthor').href = file.authorLink;
            _activeZoneId = file.id;
            startSnapshotPolling();
            zoneViewer.style.display = "flex";
            try {
                const urlObj = new URL(window.location);
                urlObj.searchParams.set('id', file.id);
                history.pushState(null, '', urlObj.toString());
            } catch(error) {}
        }).catch(error => alert("Failed to load zone: " + error));
    }
}

function aboutBlank() {
    const newWindow = window.open("about:blank", "_blank");
    let zone = zones.find(zone => zone.id + '' === document.getElementById('zoneId').textContent).url.replace("{COVER_URL}", coverURL).replace("{HTML_URL}", htmlURL);
    fetch(zone + "?t=" + Date.now()).then(response => response.text()).then(html => {
        if (newWindow) {
            newWindow.document.open();
            newWindow.document.write(html);
            newWindow.document.close();
        }
    });
}

function closeZone() {
    requestSnapshot();        // final snapshot before hiding
    stopSnapshotPolling();
    _activeZoneId = null;
    zoneViewer.style.display = "none";
    displayZones(zones);
    try {
        const url = new URL(window.location);
        url.searchParams.delete('id');
        history.pushState(null, '', url.toString());
    } catch(error) {}
}

function downloadZone() {
    let zone = zones.find(zone => zone.id + '' === document.getElementById('zoneId').textContent);
    fetch(zone.url.replace("{HTML_URL}", htmlURL) + "?t=" + Date.now()).then(res => res.text()).then(text => {
        const blob = new Blob([text], { type: "text/plain;charset=utf-8" });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = zone.name + ".html";
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
    });
}

function fullscreenZone() {
    if (zoneFrame.requestFullscreen) zoneFrame.requestFullscreen();
    else if (zoneFrame.mozRequestFullScreen) zoneFrame.mozRequestFullScreen();
    else if (zoneFrame.webkitRequestFullscreen) zoneFrame.webkitRequestFullscreen();
    else if (zoneFrame.msRequestFullscreen) zoneFrame.msRequestFullscreen();
}

function sanitizeData(obj, maxStringLen = 1000, maxArrayLen = 10000) {
    if (typeof obj === 'string') return obj.length > maxStringLen ? obj.slice(0, maxStringLen) + '...[truncated]' : obj;
    if (obj instanceof Uint8Array) return obj.length > maxArrayLen ? `[Uint8Array too large (${obj.length} bytes), truncated]` : obj;
    if (Array.isArray(obj)) return obj.map(item => sanitizeData(item, maxStringLen, maxArrayLen));
    if (obj && typeof obj === 'object') {
        const newObj = {};
        for (const key in obj) { if (obj.hasOwnProperty(key)) newObj[key] = sanitizeData(obj[key], maxStringLen, maxArrayLen); }
        return newObj;
    }
    return obj;
}

async function saveData() {
    alert("This might take a while, dont touch anything other than this OK button");
    const result = {};
    result.playHistory = getPlayStats();
    result.cookies = document.cookie;
    result.localStorage = {...localStorage};
    result.sessionStorage = {...sessionStorage};
    result.indexedDB = {};
    const dbs = await indexedDB.databases();
    for (const dbInfo of dbs) {
        if (!dbInfo.name) continue;
        result.indexedDB[dbInfo.name] = {};
        await new Promise((resolve, reject) => {
            const openRequest = indexedDB.open(dbInfo.name, dbInfo.version);
            openRequest.onerror = () => reject(openRequest.error);
            openRequest.onsuccess = () => {
                const db = openRequest.result;
                const storeNames = Array.from(db.objectStoreNames);
                if (storeNames.length === 0) { resolve(); return; }
                const transaction = db.transaction(storeNames, "readonly");
                const storePromises = [];
                for (const storeName of storeNames) {
                    result.indexedDB[dbInfo.name][storeName] = [];
                    const store = transaction.objectStore(storeName);
                    const getAllRequest = store.getAll();
                    const p = new Promise((res, rej) => {
                        getAllRequest.onsuccess = () => {
                            result.indexedDB[dbInfo.name][storeName] = sanitizeData(getAllRequest.result, 1000, 100);
                            res();
                        };
                        getAllRequest.onerror = () => rej(getAllRequest.error);
                    });
                    storePromises.push(p);
                }
                Promise.all(storePromises).then(() => resolve());
            };
        });
    }
    result.caches = {};
    const cacheNames = await caches.keys();
    for (const cacheName of cacheNames) {
        const cache = await caches.open(cacheName);
        const requests = await cache.keys();
        result.caches[cacheName] = [];
        for (const req of requests) {
            const response = await cache.match(req);
            if (!response) continue;
            const cloned = response.clone();
            const contentType = cloned.headers.get('content-type') || '';
            let body;
            try {
                if (contentType.includes('application/json')) body = await cloned.json();
                else if (contentType.includes('text') || contentType.includes('javascript')) body = await cloned.text();
                else {
                    const buffer = await cloned.arrayBuffer();
                    body = btoa(String.fromCharCode(...new Uint8Array(buffer)));
                }
            } catch(e) { body = '[Unable to read body]'; }
            result.caches[cacheName].push({ url: req.url, body, contentType });
        }
    }
    alert("Done, wait for the download to come");
    const link = document.createElement("a");
    link.href = URL.createObjectURL(new Blob([JSON.stringify(result)], { type: "application/octet-stream" }));
    link.download = `${Date.now()}.data`;
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
}

async function loadData(event) {
    const file = event.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = async function(e) {
        const data = JSON.parse(e.target.result);
        if (data.cookies) data.cookies.split(';').forEach(cookie => { document.cookie = cookie.trim(); });
        if (data.localStorage) { for (const key in data.localStorage) localStorage.setItem(key, data.localStorage[key]); }
        if (data.sessionStorage) { for (const key in data.sessionStorage) sessionStorage.setItem(key, data.sessionStorage[key]); }
        if (data.indexedDB) {
            for (const dbName in data.indexedDB) {
                const stores = data.indexedDB[dbName];
                await new Promise((resolve, reject) => {
                    const request = indexedDB.open(dbName, 1);
                    request.onupgradeneeded = e => {
                        const db = e.target.result;
                        for (const storeName in stores) {
                            if (!db.objectStoreNames.contains(storeName)) db.createObjectStore(storeName, { keyPath: 'id', autoIncrement: true });
                        }
                    };
                    request.onsuccess = e => {
                        const db = e.target.result;
                        const transaction = db.transaction(Object.keys(stores), 'readwrite');
                        transaction.onerror = () => reject(transaction.error);
                        let pendingStores = Object.keys(stores).length;
                        for (const storeName in stores) {
                            const objectStore = transaction.objectStore(storeName);
                            objectStore.clear().onsuccess = () => {
                                for (const item of stores[storeName]) objectStore.put(item);
                                pendingStores--;
                                if (pendingStores === 0) resolve();
                            };
                        }
                    };
                    request.onerror = () => reject(request.error);
                });
            }
        }
        if (data.caches) {
            for (const cacheName in data.caches) {
                const cache = await caches.open(cacheName);
                await cache.keys().then(keys => Promise.all(keys.map(k => cache.delete(k))));
                for (const entry of data.caches[cacheName]) {
                    let responseBody;
                    if (entry.contentType.includes('application/json')) responseBody = JSON.stringify(entry.body);
                    else if (entry.contentType.includes('text') || entry.contentType.includes('javascript')) responseBody = entry.body;
                    else {
                        const binaryStr = atob(entry.body);
                        const bytes = new Uint8Array(binaryStr.length);
                        for (let i = 0; i < binaryStr.length; i++) bytes[i] = binaryStr.charCodeAt(i);
                        responseBody = bytes.buffer;
                    }
                    const headers = new Headers({ 'content-type': entry.contentType });
                    await cache.put(entry.url, new Response(responseBody, { headers }));
                }
            }
        }
        alert("Data loaded");
    };
    alert("This might take a while, dont touch anything other than this OK button");
    reader.readAsText(file);
}

function darkMode() { document.body.classList.toggle("dark-mode"); }

function cloakIcon(url) {
    const link = document.querySelector("link[rel~='icon']");
    link.rel = "icon";
    link.href = ((url + "").trim().length === 0) ? "favicon.png" : url;
    document.head.appendChild(link);
}

function cloakName(string) {
    document.title = ((string + "").trim().length === 0) ? "gn-math" : string;
}

function tabCloak() {
    closePopup();
    document.getElementById('popupTitle').textContent = "Tab Cloak";
    const popupBody = document.getElementById('popupBody');
    popupBody.innerHTML = `
        <label style="font-weight: bold;">Set Tab Title:</label><br>
        <input type="text" placeholder="Enter new tab name..." oninput="cloakName(this.value)">
        <br><br>
        <label style="font-weight: bold;">Set Tab Icon:</label><br>
        <input type="text" placeholder="Enter new tab icon..." oninput="cloakIcon(this.value)">
        <br><br>
    `;
    popupBody.contentEditable = false;
    document.getElementById('popupOverlay').style.display = "flex";
}

const settingsBtn = document.getElementById('settings');
settingsBtn.addEventListener('click', () => {
    document.getElementById('popupTitle').textContent = "Settings";
    const popupBody = document.getElementById('popupBody');
    popupBody.innerHTML = `
        <button class="settings-button" onclick="darkMode()">Toggle Dark Mode</button>
        <br><br>
        <button class="settings-button" onclick="tabCloak()">Tab Cloak</button>
        <br><br>
        <button class="settings-button" onclick="showPlayHistory()">▶ Play History</button>
        <br>
    `;
    popupBody.contentEditable = false;
    document.getElementById('popupOverlay').style.display = "flex";
});

function showContact() {
    document.getElementById('popupTitle').textContent = "Contact";
    const popupBody = document.getElementById('popupBody');
    popupBody.innerHTML = `
        <p>Email: americadirtydeedsdonedirtcheap@gmail.com</p>`;
    popupBody.contentEditable = false;
    document.getElementById('popupOverlay').style.display = "flex";
}

function loadPrivacy() {
    document.getElementById('popupTitle').textContent = "Privacy Policy";
    const popupBody = document.getElementById('popupBody');
    popupBody.innerHTML = `
        <div style="max-height: 60vh; overflow-y: auto;">
            <h2>PRIVACY POLICY</h2>
            <p>Last updated Feburary 20, 2026</p>
            <p>This Privacy Notice for gn-math ("we," "us," or "our"), describes how and why we might access, collect, store, use, and/or share ("process") your personal information when you use our services ("Services"), including when you:</p>
            <ul>
                <li>Visit our website at <a href="https://gn-math.dev">https://gn-math.dev</a>, or any website of ours that links to this Privacy Notice</li>
                <li>Engage with us in other related ways, including any sales, marketing, or events</li>
            </ul>
            <h3>SUMMARY OF KEY POINTS</h3>
            <p><strong>What personal information do we process?</strong> When you visit, use, or navigate our Services, we may process personal information depending on how you interact with us and the Services, the choices you make, and the products and features you use.</p>
            <p><strong>Do we process any sensitive personal information?</strong> We do not process sensitive personal information.</p>
            <p><strong>Do we collect any information from third parties?</strong> We do not collect any information from third parties.</p>
            <p><strong>How do we process your information?</strong> We process your information to provide, improve, and administer our Services, communicate with you, for security and fraud prevention, and to comply with law.</p>
            <p><strong>How do we keep your information safe?</strong> We have adequate organizational and technical processes and procedures in place to protect your personal information. However, no electronic transmission over the internet or information storage technology can be guaranteed to be 100% secure.</p>
        </div>
    `;
    popupBody.contentEditable = false;
    document.getElementById('popupOverlay').style.display = "flex";
}

function loadDMCA() {
    document.getElementById('popupTitle').textContent = "DMCA";
    const popupBody = document.getElementById('popupBody');
    popupBody.innerHTML = `
        <div>
            <p>If you own or developed a game that is on <strong>meridies</strong> and would like it removed, please do one of the following:</p>
            <ol>
                <li><a href="https://discord.gg/D4c9VFYWyU" target="_blank" rel="noopener noreferrer">Join the Discord</a> and DM <strong>breadbb</strong> or ping me in a public channel <strong>[INSTANT RESPONSE]</strong></li>
                <li>Email me at <a href="mailto:gn.math.business@gmail.com">americadirtydeedsdonedirtcheap@gmail.com</a> with the subject starting with <code>!DMCA</code>. <strong>[DELAYED RESPONSE]</strong></li>
            </ol>
            <p>If you are going to do an email, please show proof you own the game before I have to ask.</p>
        </div>
    `;
    popupBody.contentEditable = false;
    document.getElementById('popupOverlay').style.display = "flex";
}

let _allStatsCache = null;

async function getAllStats() {
    if (_allStatsCache) return _allStatsCache;
    const BASE_URL = "https://data.jsdelivr.com/v1/stats/packages/gh/freebuisness/html@main/files";
    const PERIOD = "year";
    const PAGE_BATCH = 5;
    let page = 1, done = false;
    const combinedMap = Object.create(null);
    while (!done) {
        const pages = Array.from({ length: PAGE_BATCH }, (_, i) => page + i);
        const responses = await Promise.all(
            pages.map(p => fetch(`BASEURL?period={PERIOD}&page=${p}&limit=100`).then(r => (r.ok ? r.json() : [])))
        );
        for (const data of responses) {
            if (!Array.isArray(data) || data.length === 0) { done = true; break; }
            for (const item of data) {
                if (!item?.name) continue;
                const match = item.name.match(/^\/(\d+)([.-])/);
                if (!match) continue;
                const id = match[1];
                if (!combinedMap[id]) combinedMap[id] = { hits: 0, bandwidth: 0 };
                combinedMap[id].hits += item.hits?.total ?? 0;
                combinedMap[id].bandwidth += item.bandwidth?.total ?? 0;
            }
        }
        page += PAGE_BATCH;
    }
    _allStatsCache = combinedMap;
    return combinedMap;
}

async function getStats(id) {
    id = String(id);
    const allStats = await getAllStats();
    return allStats[id]?.hits ?? 0;
}

async function showZoneInfo() {
    let id = Number(document.getElementById('zoneId').textContent);
    document.getElementById('popupTitle').textContent = "Info";
    const popupBody = document.getElementById('popupBody');
    popupBody.innerHTML = `<p>Loading...</p>`;
    popupBody.contentEditable = false;
    document.getElementById('popupOverlay').style.display = "flex";
    fetch(`https://api.github.com/repos/freebuisness/html/commits?path=${id}.html`).then(res => res.json()).then(async json => {
        let stats = await getStats(id);
        const idjson = zones.filter(a => a.id === id)[0];
        const localPlay = getLocalPlay(id);
        document.getElementById('popupTitle').textContent = `${idjson.name} Info`;
        const date = new Date(json.at(-1).commit.author.date);
        let formatteddate = new Intl.DateTimeFormat("en-US", {
            month: "long", day: "numeric", year: "numeric",
            hour: "numeric", minute: "2-digit", hour12: true
        }).format(date);
        const localPlayHtml = localPlay
            ? `<b>Your Play Count</b>: ${localPlay.count}<br>
               <b>You First Played</b>: ${new Date(localPlay.first).toLocaleString('en-GB', {day:'numeric',month:'short',year:'numeric'})}<br>
               <b>You Last Played</b>: ${new Date(localPlay.last).toLocaleString('en-GB', {day:'numeric',month:'short',year:'numeric', hour:'numeric', minute:'2-digit'})}<br>`
            : `<b>Your Play Count</b>: 0<br>`;
        const hasSave = hasGameProgress(id);
        const saveHtml = hasSave
            ? `<b>Saved Progress</b>: ✅ Yes &nbsp;<button onclick="clearGameProgress(${id}); this.parentElement.innerHTML='<b>Saved Progress</b>: ❌ Cleared';" style="font-size:12px;padding:2px 8px;border-radius:6px;border:1px solid var(--border);background:var(--bg-secondary);color:var(--text);cursor:pointer;">Clear Save</button><br>`
            : `<b>Saved Progress</b>: ❌ None<br>`;
        popupBody.innerHTML = `
            <p>
            <b>Id</b>: ${id}<br>
            <b>Name</b>: ${idjson.name}<br>
            ${idjson.author ? `<b>Game Author</b>: ${idjson.author}<br>` : ""}
            ${idjson.authorLink ? `<b>Game Author Link</b>: <a style="color:#FFFF00;" href=${idjson.authorLink}>${idjson.authorLink}</a><br>` : ""}
            ${idjson.special ? `<b>Tags</b>: ${idjson.special}<br>` : ""}
            <b>Gn-Math Adder</b>: ${json.at(-1).commit.author.name}<br>
            <b>Date Added</b>: ${formatteddate}<br>
            <b>Times Played (Globally)</b>: ${Number(stats).toLocaleString("en-US")}<br>
            <hr style="border-color:var(--border);margin:10px 0;">
            ${localPlayHtml}
            ${saveHtml}
            </p>`;
    });
}

function closePopup() {
    document.getElementById('popupOverlay').style.display = "none";
}

listZones();

HTMLCanvasElement.prototype.toDataURL = function (...args) { return ""; };
</script>

<script>
    try {
        const search = new URLSearchParams(window.location.search);
        const privacy = search.get('privacy');
        if (privacy) loadPrivacy();
    } catch(error) {}
</script>
<script>
    navigator.serviceWorker.register(location.protocol + '//' + location.hostname + '/sw.js');
</script>
</body>
</html>
