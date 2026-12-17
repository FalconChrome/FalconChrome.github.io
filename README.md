// <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Z/pZ fuse</title>
<style>
  html,body{margin:0;height:100%;background:#111;color:#ddd;
            font:13px/1 system-ui,sans-serif;overflow:hidden;
            -webkit-user-select:none;user-select:none;touch-action:none;}
  body{display:flex;flex-direction:column;align-items:center;
       justify-content:center;gap:10px;}
  #hdr{display:flex;align-items:center;gap:14px;height:22px;}
  #rst{background:none;border:1px solid #444;color:#ddd;border-radius:6px;
       padding:2px 8px;font:inherit;cursor:pointer;}
  input{background:#1e1e1e;color:#ddd;border:1px solid #555;border-radius:4px;
      font:inherit;text-align:center;color-scheme:dark;}
  canvas{touch-action:none;display:block;border-radius:10px;}
</style>
</head>
<body>
<div id="hdr">
  <span>&larr;&rarr; Σ &emsp; &uarr;&darr; Π &nbsp;&emsp; Z/<input id="p" type="number" min="2" max="10" value="7"
      style="width:2.2em">Z</span>
  <label>&nbsp; N = <input id="n" type="number" min="2" max="6" value="7" style="width:2.2em"></label>
  <button id="rst">&#8635;</button>
</div>
<canvas id="c"></canvas>
<script>
/* ---------------- config ---------------- */
let P = 7;              // modulus of the ring (also number of colors)
let N = 7;              // grid side

const cvs = document.getElementById('c');
const ctx = cvs.getContext('2d');

let g = [];               // g[r][c] = value in 0..P-1, or null
let S = 0, cell = 0;      // canvas size / cell size (px)

/* ---------------- board helpers ---------------- */
const rnd = () => Math.floor(Math.random() * P);

// choose a value that differs from the neighbour below and to the left
function pick(r, c) {
  const bad = new Set();
  if (r + 1 < N && g[r + 1][c] !== null) bad.add(g[r + 1][c]);
  if (c > 0     && g[r][c - 1] !== null) bad.add(g[r][c - 1]);
  const ok = [];
  for (let v = 0; v < P; v++) if (!bad.has(v)) ok.push(v);
  return ok.length ? ok[Math.floor(Math.random() * ok.length)] : rnd();
}

// everything falls down inside each column
function gravity() {
  for (let c = 0; c < N; c++) {
    const col = [];
    for (let r = N - 1; r >= 0; r--) if (g[r][c] !== null) col.push(g[r][c]);
    for (let r = N - 1, k = 0; r >= 0; r--, k++)
      g[r][c] = k < col.length ? col[k] : null;
  }
}

// a new tile drops onto the top of the column that lost one
function dropNew() {
  const free = [];
  for (let c = 0; c < N; c++) if (g[0][c] === null) free.push(c);
  if (!free.length) return;
  const c = free[Math.floor(Math.random() * free.length)];
  let r = 0;
  while (r + 1 < N && g[r + 1][c] === null) r++;   // top of the stack
  g[r][c] = pick(r, c);
}

function reset() {
  g = Array.from({ length: N }, () => Array(N).fill(null));
  for (let r = N - 1; r >= 0; r--)               // fill from the bottom up
    for (let c = 0; c < N; c++) g[r][c] = pick(r, c);
  draw();
}

/* ---------------- the move ---------------- */
// push the tile at (r,c) one step in direction (dr,dc); it slides over empties
// until it hits a tile (=> fuse) or the wall (=> just slides).
function move(r, c, dr, dc) {
  const v = g[r][c];
  if (v === null) return false;

  let rr = r + dr, cc = c + dc;
  while (rr >= 0 && rr < N && cc >= 0 && cc < N && g[rr][cc] === null) {
    rr += dr; cc += dc;
  }

  if (rr < 0 || rr >= N || cc < 0 || cc >= N) {
    // nothing to fuse with — slide as far as possible
    let er = r + dr, ec = c + dc;
    if (er < 0 || er >= N || ec < 0 || ec >= N) return false;
    while (er + dr >= 0 && er + dr < N && ec + dc >= 0 && ec + dc < N &&
           g[er + dr][ec + dc] === null) { er += dr; ec += dc; }
    g[er][ec] = v;
    g[r][c] = null;
  } else {
    // fuse: horizontal = +, vertical = *
    const other = g[rr][cc];
    g[r][c] = null;
    g[rr][cc] = dr !== 0 ? (v * other) % P : (v + other) % P;
  }

  gravity();     // the hole left behind is filled by the column above
  dropNew();     // and a fresh tile comes in from the top
  return true;
}

/* ---------------- rendering ---------------- */
function round(x, y, w, h, r) {
  ctx.beginPath();
  ctx.moveTo(x + r, y);
  ctx.arcTo(x + w, y,     x + w, y + h, r);
  ctx.arcTo(x + w, y + h, x,     y + h, r);
  ctx.arcTo(x,     y + h, x,     y,     r);
  ctx.arcTo(x,     y,     x + w, y,     r);
  ctx.closePath();
}

function draw() {
  if (!S) return;
  ctx.clearRect(0, 0, S, S);
  ctx.fillStyle = '#1a1a1a';
  ctx.fillRect(0, 0, S, S);

  const pad = cell * 0.07;
  for (let r = 0; r < N; r++) for (let c = 0; c < N; c++) {
    const x = c * cell + pad, y = r * cell + pad, w = cell - pad * 2;
    round(x, y, w, w, cell * 0.14);
    const v = g[r][c];
    if (v === null) { ctx.fillStyle = '#262626'; ctx.fill(); continue; }
    ctx.fillStyle = `hsl(${Math.round(v * 360 / P)},70%,55%)`;
    ctx.fill();
    ctx.fillStyle = '#fff';
    ctx.font = `bold ${Math.round(cell * 0.38)}px system-ui,sans-serif`;
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.fillText(v, x + w / 2, y + w / 2 + cell * 0.02);
  }
}

function resize() {
  const avail = Math.min(window.innerWidth, window.innerHeight - 46) - 28;
  S = Math.max(120, avail);
  const dpr = window.devicePixelRatio || 1;
  cvs.width  = Math.round(S * dpr);
  cvs.height = Math.round(S * dpr);
  cvs.style.width  = S + 'px';
  cvs.style.height = S + 'px';
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  cell = S / N;
  draw();
}

/* ---------------- touch / mouse ---------------- */
let drag = null;

function hit(e) {
  const b = cvs.getBoundingClientRect();
  const c = Math.floor((e.clientX - b.left) / cell);
  const r = Math.floor((e.clientY - b.top) / cell);
  return (r >= 0 && r < N && c >= 0 && c < N) ? { r, c } : null;
}

cvs.addEventListener('pointerdown', e => {
  const p = hit(e);
  if (!p || g[p.r][p.c] === null) return;
  drag = { r: p.r, c: p.c, x: e.clientX, y: e.clientY };
  cvs.setPointerCapture(e.pointerId);
  e.preventDefault();
});

cvs.addEventListener('pointermove', e => {
  if (!drag) return;
  const dx = e.clientX - drag.x, dy = e.clientY - drag.y;
  if (Math.hypot(dx, dy) < Math.max(12, cell * 0.3)) return;

  const dr = Math.abs(dy) > Math.abs(dx) ? Math.sign(dy) : 0;
  const dc = Math.abs(dx) >= Math.abs(dy) ? Math.sign(dx) : 0;
  const { r, c } = drag;
  drag = null;

  if (move(r, c, dr, dc)) draw();
  e.preventDefault();
});

cvs.addEventListener('pointerup',     () => { drag = null; });
cvs.addEventListener('pointercancel', () => { drag = null; });

document.getElementById('rst').addEventListener('click', () => {
  P = Math.max(2, Math.min(10, parseInt(document.getElementById('p').value) || P));
   N = Math.max(2, Math.min(80, parseInt(document.getElementById('n').value) || N));
   document.getElementById('p').value = P;   // echo clamped values back
   document.getElementById('n').value = N;
   reset();                                  // rebuild g at the new N
   resize();                                 // recompute cell = S/N, redraw
});
window.addEventListener('resize', resize);

/* ---------------- go ---------------- */
reset();
resize();
</script>
</body>
</html>
