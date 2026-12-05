<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>Download rollo-tributes.zip</title>
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <style>
    body { font-family: system-ui, -apple-system, "Segoe UI", Roboto, Arial; background:#07101b; color:#eaf2ff; display:flex; align-items:center; justify-content:center; height:100vh; margin:0;}
    .card { width:100%; max-width:960px; background: linear-gradient(180deg,#07111b,#0e1722); padding:28px; border-radius:12px; box-shadow:0 20px 50px rgba(0,0,0,0.6); }
    h1 { margin:0 0 8px 0; color:#ff267f; font-size:1.4rem; }
    p.lead { color:#9fb8d6; margin:6px 0 18px 0; }
    button { padding:12px 18px; border-radius:999px; font-weight:800; border:0; cursor:pointer; color:white; background:linear-gradient(135deg,#ff267f,#ff6a00); box-shadow:0 6px 20px rgba(255,38,142,0.14); }
    pre { background:#04101a; color:#cfe8ff; padding:12px; border-radius:6px; overflow:auto; font-size:0.9rem; }
    .note { color:#7d98b5; margin-top:12px; }
    .spinner { display:inline-block; width:18px; height:18px; border-radius:50%; border:3px solid rgba(255,255,255,0.12); border-top-color:#ff267f; animation:spin 1s linear infinite; vertical-align:middle; margin-left:10px;}
    @keyframes spin { to { transform: rotate(360deg); } }
  </style>
</head>
<body>
  <div class="card">
    <h1>rollo-tributes.zip</h1>
    <p class="lead">Click the button to download a ZIP with the CSS and the header snippet. Upload the CSS files to <code>/media/_site/assets/css/</code> on Oncord.</p>

    <div style="display:flex; gap:12px; align-items:center;">
      <button id="downloadBtn">Download ZIP</button>
      <div id="status" class="note"></div>
    </div>

    <h3 style="margin-top:18px; color:#ffd0e8;">Contents</h3>
    <ul style="color:#cfe8ff;">
      <li>rollo-tributes.css (responsive, mobile-first v1.1)</li>
      <li>rollo-tributes-legacy.css (legacy fallback)</li>
      <li>rollo-header-snippet.txt (header & README)</li>
    </ul>

    <h3 style="margin-top:12px; color:#ffd0e8;">Header snippet</h3>
    <pre>&lt;link rel="stylesheet" href="/media/_site/assets/css/rollo-tributes.css?v=1.1" /&gt;</pre>

    <p class="note">After uploading, clear site cache and hard-refresh (Ctrl/Cmd+F5). If you want the CSS loaded only on the tributes page, let me know and I’ll give a conditional snippet.</p>
  </div>

  <!-- Load JSZip from CDN -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.7.1/jszip.min.js"></script>
  <script>
    // File contents
    const css1 = `/* rollo-tributes.css — responsive mobile-first version
v1.1
*/

/* --- Theme vars (tweak these to change the look) --- */
:root{
  --rollo-accent1: #ff267f;
  --rollo-accent2: #ff6a00;
  --rollo-card-bg: linear-gradient(180deg, rgba(12,14,20,0.92), rgba(18,12,30,0.94));
  --rollo-text: #eaf2ff;
  --rollo-meta: #9fb8d6;
  --rollo-radius: 10px;
  --rollo-gap: 14px;
  --rollo-max-width: 1200px;
}

/* --- Base: mobile-first (single column) --- */
.rollo-postrepeater {
  padding: 1rem 0;
  box-sizing: border-box;
  margin: 0 auto;
  width: 100%;
  max-width: var(--rollo-max-width);
  padding-left: 1rem;
  padding-right: 1rem;
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
}

/* Each card (stacked on mobile) */
.rollo-postrepeater article.post,
.rollo-postrepeater .post,
.rollo-postrepeater .post-item {
  background: var(--rollo-card-bg);
  border-radius: var(--rollo-radius);
  padding: 14px;
  margin-bottom: var(--rollo-gap);
  box-shadow: 0 10px 30px rgba(0,0,0,0.55);
  border: 1px solid rgba(255,255,255,0.03);
  color: var(--rollo-text);
  transition: transform .16s ease, box-shadow .16s ease;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

/* Tappable target & keyboard focus */
.rollo-postrepeater article.post a,
.rollo-postrepeater article.post button {
  outline: none;
}
.rollo-postrepeater article.post a:focus,
.rollo-postrepeater article.post button:focus,
.rollo-postrepeater article.post:focus-within {
  box-shadow: 0 0 0 4px rgba(255,38,142,0.12), 0 20px 40px rgba(0,0,0,0.55);
  transform: translateY(-4px);
}

/* Image: responsive with accessible alt text */
.rollo-postrepeater img {
  width: 100%;
  height: 160px;
  object-fit: cover;
  border-radius: 6px;
  border: 2px solid rgba(255,255,255,0.03);
  display: block;
  margin-bottom: 12px;
}

/* Headings and meta on mobile */
.rollo-postrepeater h2,
.rollo-postrepeater h3,
.rollo-postrepeater .post-title {
  color: var(--rollo-accent2);
  margin: 0 0 6px 0;
  font-size: 1.06rem;
  line-height: 1.15;
  word-break: break-word;
}

.rollo-postrepeater .meta {
  color: var(--rollo-meta);
  font-size: 0.9rem;
  margin-bottom: 10px;
  display:flex;
  gap:0.5rem;
  align-items:center;
  flex-wrap:wrap;
}

/* Excerpt grows to fill card; keep consistent line-height */
.rollo-postrepeater .excerpt,
.rollo-postrepeater p {
  color: #dfeaf6;
  line-height: 1.6;
  margin: 0 0 12px 0;
  flex: 1 1 auto;
  font-size: 0.98rem;
}

/* Read-more CTA (big enough for thumbs) */
.rollo-postrepeater .read-more,
.rollo-postrepeater a.read-more {
  color: #fff;
  background: linear-gradient(135deg, var(--rollo-accent1), var(--rollo-accent2));
  padding: 8px 12px;
  border-radius: 999px;
  font-weight: 800;
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  box-shadow: 0 6px 20px rgba(255,38,142,0.12);
  border: none;
  cursor: pointer;
  font-size: 0.95rem;
}

/* Pager: stacked on mobile but centered */
.rollo-postrepeater .pager,
.rollo-postrepeater .paging,
.rollo-postrepeater .post_pager {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-top: 1rem;
  flex-wrap:wrap;
}

.rollo-postrepeater .pager a,
.rollo-postrepeater .post_pager a,
.rollo-postrepeater .pager span,
.rollo-postrepeater .post_pager span {
  display: inline-block;
  padding: 8px 12px;
  border-radius: 6px;
  background: #081025;
  color: #cfe8ff;
  text-decoration: none;
  font-weight: 700;
  border: 1px solid rgba(255,255,255,0.03);
}

/* active/current page */
.rollo-postrepeater .pager .current,
.rollo-postrepeater .post_pager .current,
.rollo-postrepeater .pager a.current,
.rollo-postrepeater .post_pager a.current {
  background: linear-gradient(135deg, var(--rollo-accent1), var(--rollo-accent2));
  color: white;
  font-weight: 900;
  box-shadow: 0 10px 28px rgba(255,38,142,0.12);
}

/* --- Tablet and up: two column grid --- */
@media (min-width: 760px) {
  .rollo-postrepeater {
    padding-left: 1.5rem;
    padding-right: 1.5rem;
  }

  .rollo-postrepeater .post-list,
  .rollo-postrepeater .posts,
  .rollo-postrepeater .post-container {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: var(--rollo-gap);
    align-items: start;
  }

  .rollo-postrepeater img {
    height: 180px;
  }

  .rollo-postrepeater h2,
  .rollo-postrepeater h3,
  .rollo-postrepeater .post-title {
    font-size: 1.08rem;
  }

  .rollo-postrepeater .excerpt { font-size: 1rem; }
}

/* --- Desktop wide: three column grid and slightly larger cards --- */
@media (min-width: 1100px) {
  .rollo-postrepeater .post-list,
  .rollo-postrepeater .posts,
  .rollo-postrepeater .post-container {
    grid-template-columns: repeat(3, 1fr);
    gap: calc(var(--rollo-gap) + 6px);
  }

  .rollo-postrepeater img {
    height: 220px;
  }

  .rollo-postrepeater article.post,
  .rollo-postrepeater .post,
  .rollo-postrepeater .post-item {
    padding: 18px;
  }

  .rollo-postrepeater h2,
  .rollo-postrepeater h3,
  .rollo-postrepeater .post-title {
    font-size: 1.12rem;
  }

  .rollo-postrepeater .excerpt { font-size: 1.02rem; }
}

/* --- Extra wide screens: center container and limit width --- */
@media (min-width: 1400px) {
  .rollo-postrepeater {
    max-width: 1400px;
  }
}

/* --- hover & motion reduction support --- */
@media (prefers-reduced-motion: reduce) {
  .rollo-postrepeater article.post,
  .rollo-postrepeater .post,
  .rollo-postrepeater .post-item {
    transition: none;
  }
  .rollo-postrepeater article.post:hover,
  .rollo-postrepeater .post:hover,
  .rollo-postrepeater .post-item:hover {
    transform: none;
    box-shadow: 0 12px 30px rgba(0,0,0,0.45);
  }
}

/* --- minor utility and accessibility tweaks --- */
.rollo-postrepeater .meta .author { font-weight:700; color:var(--rollo-text); }
.rollo-postrepeater .meta .date { color:var(--rollo-meta); font-size:0.9rem; }

.rollo-postrepeater a { color:inherit; }
.rollo-postrepeater a:hover { text-decoration: none; }

/* Ensure images and videos are responsive inside cards */
.rollo-postrepeater video,
rollo-postrepeater iframe {
  width: 100%;
  border-radius: 6px;
  display:block;
}

/* Force font smoothing */
.rollo-postrepeater article.post,
rollo-postrepeater .post,
rollo-postrepeater .post-item {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
`;

    const css2 = `/* rollo-tributes-legacy.css
   Styling for the Rollo Tributes post repeater and cards.
   Scoped under .rollo-postrepeater to avoid global collisions.
*/

/* color vars for easy tuning */
:root {
  --rollo-accent1: #ff267f;
  --rollo-accent2: #ff6a00;
  --rollo-card-bg: linear-gradient(180deg, rgba(12,14,20,0.86), rgba(18,12,30,0.9));
  --rollo-text: #eaf2ff;
  --rollo-meta: #9fb8d6;
}

/* Container */
.rollo-postrepeater {
  padding-top: 1rem;
}

/* Generic post card */
.rollo-postrepeater article.post,
.rollo-postrepeater .post,
.rollo-postrepeater .post-item {
  background: var(--rollo-card-bg);
  border-radius: 10px;
  padding: 1.1rem;
  box-shadow: 0 14px 36px rgba(0,0,0,0.6);
  border: 1px solid rgba(255,255,255,0.04);
  color: var(--rollo-text);
  transition: transform .16s ease, box-shadow .16s ease;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

/* Hover */
.rollo-postrepeater article.post:hover,
.rollo-postrepeater .post:hover,
.rollo-postrepeater .post-item:hover {
  transform: translateY(-6px);
  box-shadow: 0 26px 60px rgba(0,0,0,0.75);
}

/* Image */
.rollo-postrepeater img {
  width: 100%;
  height: 180px;
  object-fit: cover;
  border-radius: 6px;
  border: 2px solid rgba(255,255,255,0.03);
  display: block;
  margin-bottom: 0.75rem;
}

/* Title and meta */
.rollo-postrepeater h2,
.rollo-postrepeater h3,
rollo-postrepeater .post-title {
  color: var(--rollo-accent2);
  margin: 0 0 0.35rem 0;
  font-size: 1.05rem;
  line-height: 1.15;
}

.rollo-postrepeater .meta {
  color: var(--rollo-meta);
  font-size: 0.9rem;
  margin-bottom: 0.6rem;
}

/* Excerpt */
.rollo-postrepeater .excerpt,
.rollo-postrepeater p {
  color: #dfeaf6;
  line-height: 1.6;
  margin: 0 0 0.6rem 0;
  flex: 1 0 auto;
}

/* Read more */
rollo-postrepeater .read-more,
.rollo-postrepeater a.read-more {
  color: #c9f0ff;
  font-weight: 700;
  text-decoration: none;
  margin-top: 0.6rem;
  align-self: flex-start;
}

/* Pager */
.rollo-postrepeater .pager,
.rollo-postrepeater .paging,
rollo-postrepeater .post_pager {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-top: 1.25rem;
  flex-wrap: wrap;
}

.rollo-postrepeater .pager a,
rollo-postrepeater .post_pager a,
.rollo-postrepeater .pager span,
rollo-postrepeater .post_pager span {
  display: inline-block;
  padding: 8px 12px;
  border-radius: 6px;
  background: #0b1220;
  color: #cfe8ff;
  text-decoration: none;
  font-weight: 600;
  border: 1px solid rgba(255,255,255,0.03);
}

.rollo-postrepeater .pager .current,
rollo-postrepeater .post_pager .current,
.rollo-postrepeater .pager a.current,
rollo-postrepeater .post_pager a.current {
  background: linear-gradient(135deg, var(--rollo-accent1), var(--rollo-accent2));
  color: white;
  font-weight: 800;
}

/* Grid layout if the theme outputs a plain list wrapper */
.rollo-postrepeater .post-list,
rollo-postrepeater .posts,
rollo-postrepeater .post-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 14px;
}

/* Mobile tweaks */
@media (max-width: 760px) {
  rollo-postrepeater img { height: 160px; }
  rollo-postrepeater .post-list,
  rollo-postrepeater .posts,
  rollo-postrepeater .post-container {
    grid-template-columns: 1fr;
  }
}

/* Final fallback increases specificity for conflicting theme rules */
.rollo-postrepeater article.post,
rollo-postrepeater .post,
rollo-postrepeater .post-item {
  /* forceable override */
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
`;

    const txt = `Readme - rollo-header-snippet.txt

1) Copy this <link> into your site header (Design → Templates → Header):
<link rel="stylesheet" href="/media/_site/assets/css/rollo-tributes.css?v=1.1" />

2) Place the file(s) in your Oncord media folder:
   /media/_site/assets/css/rollo-tributes.css
   /media/_site/assets/css/rollo-tributes-legacy.css

3) If you want the CSS to load only on the Rollo Tributes page:
   - Edit your header include and wrap the link with a server-side conditional
     or add it to the page template directly.

4) After upload:
   - Clear site cache and CDN (if any).
   - Hard refresh (Ctrl+F5) to see changes.
   - Test mobile (phones), tablet, desktop.

5) Troubleshooting:
   - If styles don't apply, ensure your postrepeater is wrapped:
     <div class="rollo-postrepeater">
       <data:postrepeater templatetype="list" postcategory="2" paging="true" pagingrows="10" />
     </div>
   - If theme rules override these styles, move the <link> later in the head or increment the v= querystring.
`;

    document.getElementById('downloadBtn').addEventListener('click', function() {
      const status = document.getElementById('status');
      status.innerHTML = 'Preparing ZIP <span class="spinner"></span>';
      const zip = new JSZip();
      zip.file('rollo-tributes.css', css1);
      zip.file('rollo-tributes-legacy.css', css2);
      zip.file('rollo-header-snippet.txt', txt);
      zip.generateAsync({type:'blob'}).then(function(content){
        const url = URL.createObjectURL(content);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'rollo-tributes.zip';
        document.body.appendChild(a);
        a.click();
        a.remove();
        URL.revokeObjectURL(url);
        status.textContent = 'Downloaded as rollo-tributes.zip';
      }).catch(function(err){
        console.error(err);
        status.textContent = 'Error creating ZIP: ' + err;
      });
    });
  </script>
</body>
</html>
