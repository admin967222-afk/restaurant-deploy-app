<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="mobile-web-app-capable" content="yes">
  <meta name="theme-color" content="#0f172a">
  <title>Site Deploy App</title>
  <style>
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body { background: #0f172a; color: #f8fafc; margin: 0; padding: 16px; }
    .header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px; }
    h1 { font-size: 1.25rem; margin: 0; }
    .settings-btn { background: #334155; color: #f8fafc; border: none; padding: 8px 12px; border-radius: 8px; font-size: 0.9rem; }
    #settings-panel { display: none; background: #1e293b; padding: 16px; border-radius: 12px; margin-bottom: 16px; border: 1px solid #334155; }
    label { display: block; font-size: 0.8rem; color: #94a3b8; margin-bottom: 4px; margin-top: 10px; }
    input, textarea { width: 100%; background: #020617; color: #f8fafc; border: 1px solid #334155; border-radius: 8px; padding: 12px; font-size: 1rem; }
    textarea { height: 48vh; font-family: monospace; font-size: 0.85rem; resize: none; margin-top: 8px; }
    .btn-row { display: flex; gap: 10px; margin-top: 12px; }
    button.primary { flex: 2; background: #00ad9f; color: #0f172a; font-weight: bold; font-size: 1.05rem; padding: 15px; border: none; border-radius: 10px; }
    button.secondary { flex: 1; background: #334155; color: #f8fafc; font-weight: 600; font-size: 0.95rem; padding: 15px; border: none; border-radius: 10px; }
    #status { margin-top: 14px; padding: 12px; border-radius: 8px; text-align: center; font-weight: 600; display: none; }
    .success { background: #064e3b; color: #34d399; border: 1px solid #10b981; }
    .error { background: #7f1d1d; color: #fca5a5; border: 1px solid #ef4444; }
    .loading { background: #1e3a8a; color: #93c5fd; border: 1px solid #3b82f6; }
  </style>
</head>
<body>

  <div class="header">
    <h1>🚀 Restaurant Deploy App</h1>
    <button class="settings-btn" onclick="toggleSettings()">⚙️ Setup</button>
  </div>

  <div id="settings-panel">
    <label>GitHub Username</label>
    <input type="text" id="owner" placeholder="e.g. rahul-dev">
    <label>Website Repo Name</label>
    <input type="text" id="repo" placeholder="e.g. my-restaurant-site">
    <label>Target File Name</label>
    <input type="text" id="path" value="index.html">
    <label>GitHub Token (ghp_...)</label>
    <input type="password" id="token" placeholder="Paste your GitHub token">
    <button class="primary" style="width:100%; margin-top:14px;" onclick="saveSettings()">Save Settings</button>
  </div>

  <textarea id="code" placeholder="1. Copy updated HTML from Claude&#10;2. Tap 'Paste' below&#10;3. Tap 'Deploy Live'"></textarea>

  <div class="btn-row">
    <button class="secondary" onclick="pasteFromClipboard()">📋 Paste</button>
    <button class="primary" id="deployBtn" onclick="deployCode()">🚀 Deploy Live</button>
  </div>

  <div id="status"></div>

  <script>
    const fields = ['owner', 'repo', 'path', 'token'];
    window.onload = () => {
      fields.forEach(f => {
        if (localStorage.getItem(f)) document.getElementById(f).value = localStorage.getItem(f);
      });
      if (!localStorage.getItem('token')) document.getElementById('settings-panel').style.display = 'block';
    };

    function toggleSettings() {
      const p = document.getElementById('settings-panel');
      p.style.display = p.style.display === 'none' ? 'block' : 'none';
    }

    function saveSettings() {
      fields.forEach(f => localStorage.setItem(f, document.getElementById(f).value.trim()));
      toggleSettings();
      showStatus('✅ Settings saved on your phone!', 'success');
    }

    async function pasteFromClipboard() {
      try {
        const text = await navigator.clipboard.readText();
        document.getElementById('code').value = text;
        showStatus('📋 Pasted HTML from clipboard!', 'success');
      } catch (err) {
        showStatus('⚠️ Tap inside the box and paste manually.', 'error');
      }
    }

    function showStatus(msg, type) {
      const s = document.getElementById('status');
      s.innerText = msg;
      s.className = type;
      s.style.display = 'block';
    }

    function utf8ToBase64(str) {
      return btoa(unescape(encodeURIComponent(str)));
    }

    async function deployCode() {
      const owner = localStorage.getItem('owner');
      const repo = localStorage.getItem('repo');
      const path = localStorage.getItem('path') || 'index.html';
      const token = localStorage.getItem('token');
      const content = document.getElementById('code').value;

      if (!owner || !repo || !token) {
        document.getElementById('settings-panel').style.display = 'block';
        return showStatus('⚠️ Please fill in your GitHub setup first.', 'error');
      }
      if (!content.trim()) return showStatus('⚠️ Paste your HTML code first!', 'error');

      const btn = document.getElementById('deployBtn');
      btn.disabled = true;
      showStatus('⏳ Deploying to live site...', 'loading');

      const apiUrl = `https://github.com{owner}/${repo}/contents/${path}`;
      const headers = {
        'Authorization': `Bearer ${token}`,
        'Accept': 'application/vnd.github.v3+json',
        'Content-Type': 'application/json'
      };

      try {
        let sha = null;
        const getRes = await fetch(apiUrl, { headers });
        if (getRes.ok) {
          const fileData = await getRes.json();
          sha = fileData.sha;
        }

        const body = {
          message: 'Update site via Mobile Deploy App',
          content: utf8ToBase64(content)
        };
        if (sha) body.sha = sha;

        const putRes = await fetch(apiUrl, {
          method: 'PUT',
          headers,
          body: JSON.stringify(body)
        });

        if (!putRes.ok) {
          const err = await putRes.json();
          throw new Error(err.message || 'Failed to push to GitHub');
        }

        showStatus('✅ Pushed! Live on Netlify in ~15 seconds (0 credits).', 'success');
      } catch (e) {
        showStatus('❌ Error: ' + e.message, 'error');
      } finally {
        btn.disabled = false;
      }
    }
  </script>
</body>
</html>
