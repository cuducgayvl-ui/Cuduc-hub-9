<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Script Locker · Lưu trữ Code</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/github-dark.min.css">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/lua.min.js"></script>
    <style>
        :root {
            --bg: #080d17;
            --surface: #0f1623;
            --surface2: #151e2e;
            --surface3: #1c2738;
            --text: #e8eef7;
            --text2: #9aa8bc;
            --text3: #6b7a90;
            --accent: #2dd4bf;
            --accent-dim: rgba(45, 212, 191, 0.12);
            --accent-border: rgba(45, 212, 191, 0.35);
            --purple: #a78bfa;
            --purple-dim: rgba(167, 139, 250, 0.12);
            --red: #f87171;
            --red-dim: rgba(248, 113, 113, 0.12);
            --orange: #fb923c;
            --green: #4ade80;
            --border: #1e2a3a;
            --border2: #273548;
            --radius: 12px;
            --radius-sm: 8px;
            --shadow: 0 4px 24px rgba(0,0,0,0.35);
        }

        * { box-sizing: border-box; margin: 0; padding: 0; }

        body {
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            background: var(--bg);
            color: var(--text);
            min-height: 100vh;
            line-height: 1.5;
            -webkit-font-smoothing: antialiased;
        }

        body::before {
            content: '';
            position: fixed;
            inset: 0;
            background-image:
                radial-gradient(ellipse 80% 50% at 20% -10%, rgba(45,212,191,0.06), transparent),
                radial-gradient(ellipse 60% 40% at 90% 100%, rgba(167,139,250,0.05), transparent);
            pointer-events: none;
            z-index: 0;
        }

        .app {
            position: relative;
            z-index: 1;
            max-width: 1280px;
            margin: 0 auto;
            padding: 16px 14px 32px;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        .topbar {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            margin-bottom: 16px;
            flex-wrap: wrap;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .brand-icon {
            width: 36px;
            height: 36px;
            background: linear-gradient(135deg, var(--accent), var(--purple));
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.1rem;
            box-shadow: 0 0 20px rgba(45,212,191,0.25);
        }

        .brand h1 {
            font-size: 1.25rem;
            font-weight: 700;
            letter-spacing: -0.02em;
        }

        .brand h1 span {
            background: linear-gradient(135deg, var(--accent), var(--purple));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .brand-sub {
            font-size: 0.7rem;
            color: var(--text3);
            font-weight: 500;
        }

        .top-actions {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            padding: 8px 14px;
            border-radius: var(--radius-sm);
            font-size: 0.84rem;
            font-weight: 600;
            border: none;
            cursor: pointer;
            transition: all 0.15s ease;
            white-space: nowrap;
            font-family: inherit;
        }

        .btn:active { transform: scale(0.97); }

        .btn-primary {
            background: var(--accent);
            color: #042f2e;
        }
        .btn-primary:hover {
            background: #5eead4;
            box-shadow: 0 0 16px rgba(45,212,191,0.3);
        }

        .btn-secondary {
            background: var(--surface3);
            color: var(--text);
            border: 1px solid var(--border2);
        }
        .btn-secondary:hover {
            background: var(--border2);
            border-color: var(--text3);
        }

        .btn-ghost {
            background: transparent;
            color: var(--text2);
            border: 1px solid transparent;
        }
        .btn-ghost:hover {
            background: var(--surface3);
            color: var(--text);
            border-color: var(--border);
        }

        .btn-danger {
            background: var(--red-dim);
            color: var(--red);
            border: 1px solid rgba(248,113,113,0.25);
        }
        .btn-danger:hover {
            background: rgba(248,113,113,0.22);
        }

        .btn-purple {
            background: var(--purple-dim);
            color: var(--purple);
            border: 1px solid rgba(167,139,250,0.3);
        }
        .btn-purple:hover {
            background: rgba(167,139,250,0.22);
        }

        .btn-sm {
            padding: 6px 10px;
            font-size: 0.78rem;
        }

        .btn:disabled {
            opacity: 0.4;
            cursor: not-allowed;
            transform: none !important;
            box-shadow: none !important;
        }

        .layout {
            display: grid;
            grid-template-columns: 300px 1fr;
            gap: 14px;
            flex: 1;
            min-height: 0;
        }

        @media (max-width: 820px) {
            .layout { grid-template-columns: 1fr; }
            .sidebar { max-height: 280px; }
        }

        .sidebar {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: var(--radius);
            display: flex;
            flex-direction: column;
            overflow: hidden;
            box-shadow: var(--shadow);
        }

        .sidebar-top {
            padding: 12px;
            border-bottom: 1px solid var(--border);
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .search-wrap { position: relative; }

        .search-wrap input {
            width: 100%;
            background: var(--bg);
            border: 1px solid var(--border);
            border-radius: var(--radius-sm);
            padding: 9px 12px 9px 34px;
            color: var(--text);
            font-size: 0.85rem;
            outline: none;
            transition: border-color 0.15s, box-shadow 0.15s;
        }

        .search-wrap input:focus {
            border-color: var(--accent);
            box-shadow: 0 0 0 3px var(--accent-dim);
        }

        .search-wrap input::placeholder { color: var(--text3); }

        .search-wrap .si {
            position: absolute;
            left: 10px;
            top: 50%;
            transform: translateY(-50%);
            color: var(--text3);
            font-size: 0.85rem;
            pointer-events: none;
        }

        .chips {
            display: flex;
            gap: 5px;
            flex-wrap: wrap;
        }

        .chip {
            font-size: 0.7rem;
            font-weight: 600;
            padding: 4px 10px;
            border-radius: 999px;
            background: var(--surface2);
            border: 1px solid var(--border);
            color: var(--text3);
            cursor: pointer;
            transition: all 0.12s;
            user-select: none;
        }

        .chip:hover { color: var(--text2); border-color: var(--border2); }

        .chip.on {
            background: var(--accent-dim);
            border-color: var(--accent-border);
            color: var(--accent);
        }

        .list {
            flex: 1;
            overflow-y: auto;
            padding: 8px;
            scrollbar-width: thin;
            scrollbar-color: var(--border2) transparent;
        }

        .item {
            padding: 10px 11px;
            border-radius: 9px;
            cursor: pointer;
            border: 1px solid transparent;
            margin-bottom: 3px;
            transition: all 0.12s;
        }

        .item:hover { background: var(--surface2); }

        .item.active {
            background: var(--accent-dim);
            border-color: var(--accent-border);
        }

        .item .t {
            font-weight: 600;
            font-size: 0.88rem;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
            margin-bottom: 3px;
        }

        .item .m {
            font-size: 0.7rem;
            color: var(--text3);
            display: flex;
            align-items: center;
            gap: 6px;
            flex-wrap: wrap;
        }

        .item .tag {
            background: var(--purple-dim);
            color: var(--purple);
            padding: 1px 6px;
            border-radius: 4px;
            font-weight: 600;
            font-size: 0.65rem;
            text-transform: uppercase;
            letter-spacing: 0.03em;
        }

        .empty-side {
            text-align: center;
            padding: 36px 14px;
            color: var(--text3);
            font-size: 0.85rem;
            line-height: 1.6;
        }

        .side-foot {
            padding: 9px 14px;
            border-top: 1px solid var(--border);
            font-size: 0.72rem;
            color: var(--text3);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .side-foot .dot {
            width: 6px;
            height: 6px;
            border-radius: 50%;
            background: var(--green);
            display: inline-block;
            margin-right: 5px;
        }

        .main {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: var(--radius);
            display: flex;
            flex-direction: column;
            overflow: hidden;
            box-shadow: var(--shadow);
            min-height: 520px;
        }

        .main-bar {
            padding: 12px 16px;
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            flex-wrap: wrap;
            min-height: 52px;
        }

        .main-bar h2 {
            font-size: 1.05rem;
            font-weight: 650;
            max-width: 360px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .main-bar .unsaved {
            font-size: 0.72rem;
            color: var(--orange);
            font-weight: 600;
            margin-left: 8px;
        }

        .bar-actions {
            display: flex;
            gap: 6px;
            flex-wrap: wrap;
        }

        .body {
            flex: 1;
            display: flex;
            flex-direction: column;
            padding: 16px;
            gap: 12px;
            overflow: auto;
        }

        .row2 {
            display: grid;
            grid-template-columns: 1fr 150px;
            gap: 12px;
        }

        @media (max-width: 560px) {
            .row2 { grid-template-columns: 1fr; }
        }

        .field label {
            display: block;
            font-size: 0.75rem;
            font-weight: 600;
            color: var(--text3);
            margin-bottom: 5px;
            text-transform: uppercase;
            letter-spacing: 0.04em;
        }

        .field input,
        .field select,
        .field textarea {
            width: 100%;
            background: var(--bg);
            border: 1px solid var(--border);
            border-radius: var(--radius-sm);
            padding: 10px 12px;
            color: var(--text);
            font-size: 0.9rem;
            outline: none;
            font-family: inherit;
            transition: border-color 0.15s, box-shadow 0.15s;
        }

        .field input:focus,
        .field select:focus,
        .field textarea:focus {
            border-color: var(--accent);
            box-shadow: 0 0 0 3px var(--accent-dim);
        }

        .field input::placeholder,
        .field textarea::placeholder { color: var(--text3); }

        .field select { cursor: pointer; }

        .field textarea.code {
            font-family: 'JetBrains Mono', 'Fira Code', Consolas, monospace;
            font-size: 13px;
            line-height: 1.55;
            min-height: 300px;
            resize: vertical;
            color: #5eead4;
            tab-size: 4;
        }

        .meta-row {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
        }

        .meta-pill {
            font-size: 0.75rem;
            color: var(--text2);
            background: var(--surface2);
            border: 1px solid var(--border);
            padding: 4px 10px;
            border-radius: 6px;
        }

        .meta-pill strong {
            color: var(--purple);
            font-weight: 600;
        }

        .preview {
            background: var(--bg);
            border: 1px solid var(--border);
            border-radius: var(--radius-sm);
            padding: 14px 16px;
            overflow: auto;
            flex: 1;
            min-height: 300px;
        }

        .preview pre {
            margin: 0;
            background: transparent !important;
            font-size: 13px;
            line-height: 1.55;
        }

        .preview code {
            background: transparent !important;
            padding: 0 !important;
            font-family: 'JetBrains Mono', 'Fira Code', Consolas, monospace;
        }

        #rawBox {
            width: 100%;
            background: var(--bg);
            border: 1px solid var(--border);
            border-radius: var(--radius-sm);
            padding: 14px 16px;
            color: #e8eef7;
            font-family: 'JetBrains Mono', 'Fira Code', Consolas, monospace;
            font-size: 13px;
            line-height: 1.55;
            resize: vertical;
            outline: none;
            tab-size: 4;
        }

        #rawBox:focus {
            border-color: var(--accent);
            box-shadow: 0 0 0 3px var(--accent-dim);
        }

        .empty-main {
            flex: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 14px;
            color: var(--text3);
            text-align: center;
            padding: 48px 20px;
        }

        .empty-main .ico {
            width: 64px;
            height: 64px;
            border-radius: 16px;
            background: var(--surface2);
            border: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
        }

        .empty-main p {
            font-size: 0.9rem;
            max-width: 260px;
            line-height: 1.55;
        }

        .panel { display: none; flex-direction: column; flex: 1; min-height: 0; }
        .panel.show { display: flex; }

        .toast {
            position: fixed;
            bottom: 22px;
            right: 22px;
            background: var(--surface2);
            border: 1px solid var(--border2);
            color: var(--text);
            padding: 11px 16px;
            border-radius: 10px;
            font-size: 0.85rem;
            font-weight: 500;
            box-shadow: 0 8px 28px rgba(0,0,0,0.45);
            transform: translateY(90px);
            opacity: 0;
            transition: all 0.28s cubic-bezier(0.22, 1, 0.36, 1);
            z-index: 200;
            max-width: 300px;
        }

        .toast.show {
            transform: translateY(0);
            opacity: 1;
        }

        .toast.ok { border-color: rgba(74,222,128,0.4); }
        .toast.err { border-color: rgba(248,113,113,0.4); }

        .overlay {
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.55);
            backdrop-filter: blur(4px);
            display: none;
            align-items: center;
            justify-content: center;
            z-index: 150;
            padding: 16px;
        }

        .overlay.show { display: flex; }

        .modal {
            background: var(--surface);
            border: 1px solid var(--border2);
            border-radius: 14px;
            padding: 22px;
            max-width: 460px;
            width: 100%;
            box-shadow: 0 20px 50px rgba(0,0,0,0.5);
        }

        .modal h3 { font-size: 1.05rem; margin-bottom: 6px; }

        .modal p {
            color: var(--text2);
            font-size: 0.88rem;
            margin-bottom: 16px;
            line-height: 1.5;
        }

        .modal-acts {
            display: flex;
            gap: 8px;
            justify-content: flex-end;
        }

        .share-box {
            background: var(--bg);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 10px 12px;
            font-size: 0.78rem;
            word-break: break-all;
            color: var(--accent);
            margin-bottom: 14px;
            max-height: 90px;
            overflow-y: auto;
            font-family: monospace;
        }

        .save-hint {
            font-size: 0.72rem;
            color: var(--text3);
            margin-top: 8px;
        }

        .save-hint kbd {
            background: var(--surface3);
            border: 1px solid var(--border);
            border-radius: 4px;
            padding: 1px 5px;
            font-size: 0.68rem;
            font-family: inherit;
            color: var(--text2);
        }
    </style>
</head>
<body>
<div class="app">
    <div class="topbar">
        <div class="brand">
            <div class="brand-icon">📜</div>
            <div>
                <h1><span>Script Locker</span></h1>
                <div class="brand-sub">Lưu trữ code · Local · Riêng tư</div>
            </div>
        </div>
        <div class="top-actions">
            <button class="btn btn-secondary btn-sm" onclick="exportAll()">📤 Export</button>
            <button class="btn btn-secondary btn-sm" onclick="document.getElementById('importFile').click()">📥 Import</button>
            <input type="file" id="importFile" accept=".json" hidden onchange="importAll(event)">
            <button class="btn btn-purple btn-sm" onclick="newScript()">➕ Mới</button>
        </div>
    </div>

    <div class="layout">
        <aside class="sidebar">
            <div class="sidebar-top">
                <div class="search-wrap">
                    <span class="si">🔍</span>
                    <input type="text" id="searchInput" placeholder="Tìm script..." oninput="renderList()">
                </div>
                <div class="chips" id="chips">
                    <span class="chip on" data-lang="all" onclick="setFilter('all')">Tất cả</span>
                    <span class="chip" data-lang="lua" onclick="setFilter('lua')">Lua</span>
                    <span class="chip" data-lang="js" onclick="setFilter('js')">JS</span>
                    <span class="chip" data-lang="python" onclick="setFilter('python')">Py</span>
                    <span class="chip" data-lang="other" onclick="setFilter('other')">Khác</span>
                </div>
            </div>
            <div class="list" id="scriptList"></div>
            <div class="side-foot">
                <span><span class="dot"></span><span id="countLabel">0 script</span></span>
                <span>localStorage</span>
            </div>
        </aside>

        <section class="main">
            <div class="panel show" id="panelEmpty">
                <div class="empty-main">
                    <div class="ico">📜</div>
                    <p>Chọn script bên trái<br>hoặc tạo script mới để bắt đầu</p>
                    <button class="btn btn-primary" onclick="newScript()">➕ Tạo script mới</button>
                </div>
            </div>

            <div class="panel" id="panelView">
                <div class="main-bar">
                    <h2 id="viewTitle">—</h2>
                    <div class="bar-actions">
                        <button class="btn btn-ghost btn-sm" onclick="copyCode()">📋 Copy</button>
                        <button class="btn btn-ghost btn-sm" id="btnRawToggle" onclick="toggleRaw()">📄 Raw</button>
                        <button class="btn btn-ghost btn-sm" onclick="openRawTab()">↗ Raw tab</button>
                        <button class="btn btn-ghost btn-sm" onclick="shareScript()">🔗 Link</button>
                        <button class="btn btn-secondary btn-sm" onclick="editCurrent()">✏️ Sửa</button>
                        <button class="btn btn-danger btn-sm" onclick="openDelete()">🗑️</button>
                    </div>
                </div>
                <div class="body">
                    <div class="meta-row" id="viewMeta"></div>
                    <div class="preview" id="previewBox"><pre><code id="viewCode"></code></pre></div>
                    <textarea id="rawBox" class="code" style="display:none; min-height:300px; flex:1; color:#e8eef7;" readonly></textarea>
                </div>
            </div>

            <div class="panel" id="panelEdit">
                <div class="main-bar">
                    <h2 id="editTitle">Script mới <span class="unsaved" id="unsavedBadge" style="display:none">● Chưa lưu</span></h2>
                    <div class="bar-actions">
                        <button class="btn btn-ghost btn-sm" onclick="cancelEdit()">Hủy</button>
                        <button class="btn btn-primary btn-sm" id="btnSave" onclick="saveScript()">💾 Lưu</button>
                    </div>
                </div>
                <div class="body">
                    <div class="row2">
                        <div class="field">
                            <label>Tiêu đề</label>
                            <input type="text" id="fTitle" placeholder="Tên script..." oninput="markDirty()">
                        </div>
                        <div class="field">
                            <label>Ngôn ngữ</label>
                            <select id="fLang" onchange="markDirty()">
                                <option value="lua">Lua</option>
                                <option value="js">JavaScript</option>
                                <option value="python">Python</option>
                                <option value="html">HTML</option>
                                <option value="css">CSS</option>
                                <option value="other">Khác</option>
                            </select>
                        </div>
                    </div>
                    <div class="field">
                        <label>Tags</label>
                        <input type="text" id="fTags" placeholder="roblox, util, exploit..." oninput="markDirty()">
                    </div>
                    <div class="field" style="flex:1; display:flex; flex-direction:column;">
                        <label>Code</label>
                        <textarea id="fCode" class="code" placeholder="Dán code vào đây..." oninput="markDirty()"></textarea>
                        <div class="save-hint">Nhấn <kbd>Ctrl</kbd> + <kbd>S</kbd> để lưu nhanh</div>
                    </div>
                </div>
            </div>
        </section>
    </div>
</div>

<div class="toast" id="toast"></div>

<div class="overlay" id="shareModal">
    <div class="modal">
        <h3>🔗 Link script</h3>
        <p>Link chứa chứa chứa nội dung (không cần server). Mở trên thiết bị khác sẽ tự import.</p>
        <div class="share-box" id="shareUrl"></div>
        <div class="modal-acts">
            <button class="btn btn-secondary btn-sm" onclick="closeShare()">Đóng</button>
            <button class="btn btn-primary btn-sm" onclick="copyShare()">📋 Copy link</button>
        </div>
    </div>
</div>

<div class="overlay" id="deleteModal">
    <div class="modal">
        <h3>Xóa script?</h3>
        <p>Hành động này không thể hoàn tác.</p>
        <div class="modal-acts">
            <button class="btn btn-secondary btn-sm" onclick="closeDelete()">Hủy</button>
            <button class="btn btn-danger btn-sm" onclick="doDelete()">Xóa</button>
        </div>
    </div>
</div>

<script>
const KEY = 'script_locker_v2';
let scripts = [];
let currentId = null;
let editingId = null;
let filter = 'all';
let dirty = false;

function load() {
    try {
        const raw = localStorage.getItem(KEY);
        scripts = raw ? JSON.parse(raw) : [];
        if (!Array.isArray(scripts)) scripts = [];
    } catch { scripts = []; }
}

function persist() {
    localStorage.setItem(KEY, JSON.stringify(scripts));
}

function uid() {
    return Date.now().toString(36) + Math.random().toString(36).slice(2, 7);
}

function toast(msg, type = 'ok') {
    const el = document.getElementById('toast');
    el.textContent = msg;
    el.className = 'toast show ' + type;
    clearTimeout(el._t);
    el._t = setTimeout(() => el.classList.remove('show'), 2400);
}

function showPanel(name) {
    ['panelEmpty', 'panelView', 'panelEdit'].forEach(id => {
        document.getElementById(id).classList.toggle('show', id === name);
    });
}

function escapeHtml(s) {
    return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}

function fmtDate(ts) {
    const d = new Date(ts);
    const diff = (Date.now() - d) / 1000;
    if (diff < 60) return 'vừa xong';
    if (diff < 3600) return Math.floor(diff/60) + ' phút trước';
    if (diff < 86400) return Math.floor(diff/3600) + ' giờ trước';
    return d.toLocaleDateString('vi-VN');
}

function markDirty() {
    dirty = true;
    const badge = document.getElementById('unsavedBadge');
    if (badge) badge.style.display = 'inline';
}

function clearDirty() {
    dirty = false;
    const badge = document.getElementById('unsavedBadge');
    if (badge) badge.style.display = 'none';
}

function setFilter(lang) {
    filter = lang;
    document.querySelectorAll('.chip').forEach(c => c.classList.toggle('on', c.dataset.lang === lang));
    renderList();
}

function renderList() {
    const q = document.getElementById('searchInput').value.trim().toLowerCase();
    const list = document.getElementById('scriptList');
    let items = scripts.slice().sort((a,b) => b.updated - a.updated);

    if (filter !== 'all') items = items.filter(s => s.lang === filter);
    if (q) {
        items = items.filter(s =>
            (s.title||'').toLowerCase().includes(q) ||
            (s.tags||'').toLowerCase().includes(q) ||
            (s.code||'').toLowerCase().includes(q)
        );
    }

    document.getElementById('countLabel').textContent = scripts.length + ' script';

    if (!items.length) {
        list.innerHTML = `<div class="empty-side">${scripts.length ? 'Không tìm thấy.' : 'Chưa có script.<br>Bấm <b>Mới</b> để tạo.'}</div>`;
        return;
    }

    list.innerHTML = items.map(s => `
        <div class="item ${s.id === currentId ? 'active' : ''}" onclick="selectScript('${s.id}')">
            <div class="t">${escapeHtml(s.title || 'Không tên')}</div>
            <div class="m">
                <span class="tag">${s.lang || 'other'}</span>
                <span>${fmtDate(s.updated)}</span>
                <span>${(s.code||'').length.toLocaleString()} ch</span>
            </div>
        </div>
    `).join('');
}

function selectScript(id) {
    if (dirty && !confirm('Bạn có thay đổi chưa lưu. Bỏ qua?')) return;
    clearDirty();

    const s = scripts.find(x => x.id === id);
    if (!s) return;
    currentId = id;
    editingId = null;

    showPanel('panelView');
    setRawMode(false);
    document.getElementById('viewTitle').textContent = s.title || 'Không tên';
    document.getElementById('viewMeta').innerHTML = `
        <span class="meta-pill">Ngôn ngữ: <strong>${s.lang}</strong></span>
        <span class="meta-pill">${fmtDate(s.updated)}</span>
        <span class="meta-pill">${s.code.length.toLocaleString()} ký tự</span>
        ${s.tags ? `<span class="meta-pill">${escapeHtml(s.tags)}</span>` : ''}
    `;

    const codeEl = document.getElementById('viewCode');
    const langMap = { js: 'javascript', other: 'plaintext' };
    codeEl.className = 'language-' + (langMap[s.lang] || s.lang);
    codeEl.textContent = s.code;
    try { hljs.highlightElement(codeEl); } catch {}

    renderList();
}

function newScript() {
    if (dirty && !confirm('Bạn có thay đổi chưa lưu. Bỏ qua?')) return;
    clearDirty();

    currentId = null;
    editingId = null;
    showPanel('panelEdit');
    document.getElementById('editTitle').innerHTML = 'Script mới <span class="unsaved" id="unsavedBadge" style="display:none">● Chưa lưu</span>';
    document.getElementById('fTitle').value = '';
    document.getElementById('fLang').value = 'lua';
    document.getElementById('fTags').value = '';
    document.getElementById('fCode').value = '';
    document.getElementById('fTitle').focus();
    renderList();
}

function editCurrent() {
    const s = scripts.find(x => x.id === currentId);
    if (!s) return;
    editingId = s.id;
    clearDirty();
    showPanel('panelEdit');
    document.getElementById('editTitle').innerHTML = 'Sửa script <span class="unsaved" id="unsavedBadge" style="display:none">● Chưa lưu</span>';
    document.getElementById('fTitle').value = s.title;
    document.getElementById('fLang').value = s.lang || 'lua';
    document.getElementById('fTags').value = s.tags || '';
    document.getElementById('fCode').value = s.code;
}

function cancelEdit() {
    if (dirty && !confirm('Bạn có thay đổi chưa lưu. Bỏ qua?')) return;
    clearDirty();
    if (currentId) selectScript(currentId);
    else {
        showPanel('panelEmpty');
        currentId = null;
        renderList();
    }
}

function saveScript() {
    const title = document.getElementById('fTitle').value.trim() || 'Không tên';
    const lang = document.getElementById('fLang').value;
    const tags = document.getElementById('fTags').value.trim();
    const code = document.getElementById('fCode').value;

    if (!code.trim()) {
        toast('Code không được để trống', 'err');
        document.getElementById('fCode').focus();
        return;
    }

    const btn = document.getElementById('btnSave');
    btn.disabled = true;
    btn.textContent = '⏳ Đang lưu...';

    setTimeout(() => {
        if (editingId) {
            const s = scripts.find(x => x.id === editingId);
            if (s) {
                s.title = title;
                s.lang = lang;
                s.tags = tags;
                s.code = code;
                s.updated = Date.now();
            }
            currentId = editingId;
        } else {
            const s = {
                id: uid(),
                title, lang, tags, code,
                created: Date.now(),
                updated: Date.now()
            };
            scripts.push(s);
            currentId = s.id;
            editingId = s.id;
        }

        persist();
        clearDirty();
        btn.disabled = false;
        btn.textContent = '💾 Lưu';
        toast('Đã lưu thành công');
        selectScript(currentId);
    }, 180);
}

function openDelete() {
    document.getElementById('deleteModal').classList.add('show');
}
function closeDelete() {
    document.getElementById('deleteModal').classList.remove('show');
}
function doDelete() {
    scripts = scripts.filter(x => x.id !== currentId);
    persist();
    currentId = null;
    clearDirty();
    closeDelete();
    showPanel('panelEmpty');
    renderList();
    toast('Đã xóa script');
}

function copyCode() {
    const s = scripts.find(x => x.id === currentId);
    if (!s) return;
    navigator.clipboard.writeText(s.code).then(() => toast('Đã copy code'));
}

let rawMode = false;

function setRawMode(on) {
    rawMode = on;
    const preview = document.getElementById('previewBox');
    const rawBox = document.getElementById('rawBox');
    const btn = document.getElementById('btnRawToggle');
    if (!preview || !rawBox) return;
    if (on) {
        const s = scripts.find(x => x.id === currentId);
        rawBox.value = s ? s.code : '';
        preview.style.display = 'none';
        rawBox.style.display = 'block';
        if (btn) btn.textContent = '✨ Highlight';
    } else {
        preview.style.display = 'block';
        rawBox.style.display = 'none';
        if (btn) btn.textContent = '📄 Raw';
    }
}

function toggleRaw() {
    setRawMode(!rawMode);
}

function openRawTab() {
    const s = scripts.find(x => x.id === currentId);
    if (!s) return;
    const blob = new Blob([s.code], { type: 'text/plain; charset=utf-8' });
    const url = URL.createObjectURL(blob);
    window.open(url, '_blank');
    setTimeout(() => URL.revokeObjectURL(url), 10000);
    toast('Đã mở Raw trong tab mới');
}

function shareScript() {
    const s = scripts.find(x => x.id === currentId);
    if (!s) return;
    try {
        const payload = { t: s.title, l: s.lang, g: s.tags, c: s.code };
        const encoded = btoa(unescape(encodeURIComponent(JSON.stringify(payload))));
        const url = location.origin + location.pathname + '#import=' + encoded;
        if (url.length > 30000) {
            toast('Script quá lớn để share qua URL', 'err');
            return;
        }
        document.getElementById('shareUrl').textContent = url;
        document.getElementById('shareModal').classList.add('show');
    } catch {
        toast('Không tạo được link share', 'err');
    }
}

function closeShare() {
    document.getElementById('shareModal').classList.remove('show');
}

function copyShare() {
    navigator.clipboard.writeText(document.getElementById('shareUrl').textContent)
        .then(() => toast('Đã copy link share'));
}

function exportAll() {
    if (!scripts.length) { toast('Chưa có script', 'err'); return; }
    const blob = new Blob([JSON.stringify(scripts, null, 2)], { type: 'application/json' });
    const a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = `script-locker-${new Date().toISOString().slice(0,10)}.json`;
    a.click();
    URL.revokeObjectURL(a.href);
    toast('Đã export ' + scripts.length + ' script');
}

function importAll(e) {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = () => {
        try {
            const data = JSON.parse(reader.result);
            if (!Array.isArray(data)) throw 0;
            let n = 0;
            data.forEach(item => {
                if (item && typeof item.code === 'string') {
                    scripts.push({
                        id: uid(),
                        title: item.title || 'Imported',
                        lang: item.lang || 'other',
                        tags: item.tags || '',
                        code: item.code,
                        created: item.created || Date.now(),
                        updated: Date.now()
                    });
                    n++;
                }
            });
            persist();
            renderList();
            toast('Đã import ' + n + ' script');
        } catch {
            toast('File không hợp lệ', 'err');
        }
        e.target.value = '';
    };
    reader.readAsText(file);
}

function tryHashImport() {
    if (!location.hash.startsWith('#import=')) return;
    try {
        const encoded = location.hash.slice(8);
        const p = JSON.parse(decodeURIComponent(escape(atob(encoded))));
        if (!p.c) return;
        const s = {
            id: uid(),
            title: p.t || 'Shared script',
            lang: p.l || 'other',
            tags: p.g || '',
            code: p.c,
            created: Date.now(),
            updated: Date.now()
        };
        scripts.push(s);
        persist();
        history.replaceState(null, '', location.pathname);
        renderList();
        selectScript(s.id);
        toast('Đã import từ link share');
    } catch {
        toast('Link share lỗi', 'err');
    }
}

document.addEventListener('keydown', e => {
    if ((e.ctrlKey || e.metaKey) && e.key === 's') {
        e.preventDefault();
        if (document.getElementById('panelEdit').classList.contains('show')) {
            saveScript();
        }
    }
});

load();
renderList();
tryHashImport();
</script>
</body>
</html>
