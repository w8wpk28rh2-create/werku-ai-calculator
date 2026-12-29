index.html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
  <meta name="theme-color" content="#101827">
  <title>WERKU AI CALCULATOR v2.1</title>
  <style>
    :root {
      --bg: #0b1220;
      --panel: #172338;
      --screen: #101a2d;
      --key: #263751;
      --op: #354866;
      --accent: #7867f5;
      --accent-hover: #6755e8;
      --txt: #f7f8ff;
      --muted: #aab7cc;
      --clear: #713e56;
      --border: rgba(255, 255, 255, 0.12);
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 14px;
      background: var(--bg);
      color: var(--txt);
      font: 16px -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }
    main {
      max-width: 580px;
      margin: auto;
      background: var(--panel);
      padding: 18px;
      border-radius: 24px;
      box-shadow: 0 14px 40px #0006;
    }
    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 14px;
    }
    h1 { font-size: 19px; margin: 0; letter-spacing: 0.3px; }
    .sub, .muted { font-size: 12px; color: var(--muted); margin-top: 3px; }
    select, input, textarea {
      background: var(--screen);
      color: var(--txt);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 10px 12px;
      font: inherit;
      outline: none;
    }
    textarea { width: 100%; min-height: 74px; resize: vertical; }
    select:focus, input:focus, textarea:focus { border-color: var(--accent); }
    .tabs {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 12px;
    }
    .tab, button {
      border: 0;
      border-radius: 12px;
      background: var(--key);
      color: var(--txt);
      font-weight: 600;
      cursor: pointer;
      touch-action: manipulation;
      -webkit-tap-highlight-color: transparent;
      transition: transform 0.06s ease, filter 0.12s ease;
    }
    button:disabled { opacity: 0.55; cursor: not-allowed; }
    button:active:not(:disabled) { transform: scale(0.95); filter: brightness(1.15); }
    .tab { padding: 11px; }
    .tab.active, .eq { background: var(--accent); }
    .tab.active:hover, .eq:hover { background: var(--accent-hover); }
    .panel { display: none; }
    .panel.active { display: block; }
    .screen {
      background: var(--screen);
      padding: 14px 16px;
      border-radius: 16px;
      min-height: 106px;
      margin-bottom: 10px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      overflow-wrap: anywhere;
      border: 1px solid var(--border);
    }
    .screen-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 8px;
    }
    #expression { font-size: 14px; color: var(--muted); min-height: 20px; }
    #copyBtn {
      background: transparent;
      color: var(--muted);
      font-size: 11px;
      padding: 3px 7px;
      min-height: auto;
      border-radius: 6px;
      border: 1px solid var(--border);
    }
    #result { font-size: 33px; text-align: right; font-weight: 700; min-height: 40px; }
    .keys {
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr));
      gap: 8px;
    }
    button { min-height: 49px; font-size: 16px; padding: 8px; }
    .fn { color: #d0caff; font-size: 15px; }
    .op { background: var(--op); }
    .clear { background: var(--clear); }
    .eq { font-size: 20px; }
    .history-box, .graph-box {
      margin-top: 12px;
      background: var(--screen);
      border-radius: 13px;
      padding: 10px 12px;
      border: 1px solid var(--border);
    }
    .history-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 12px;
      color: var(--muted);
      margin-bottom: 6px;
      gap: 8px;
      flex-wrap: wrap;
    }
    .history-head button {
      min-height: auto;
      padding: 4px 8px;
      font-size: 11px;
      background: transparent;
      color: var(--muted);
      border: 1px solid var(--border);
    }
    #historyList {
      display: flex;
      flex-direction: column;
      gap: 4px;
      max-height: 110px;
      overflow-y: auto;
    }
    .hist-item {
      display: flex;
      justify-content: space-between;
      padding: 6px 8px;
      border-radius: 8px;
      background: rgba(255, 255, 255, 0.04);
      font-size: 13px;
      cursor: pointer;
    }
    .hist-item:hover { background: rgba(255, 255, 255, 0.1); }
    .field { width: 100%; margin: 8px 0; }
    .actions { display: flex; gap: 8px; flex-wrap: wrap; margin: 8px 0; }
    .actions button { min-height: 40px; padding: 9px 13px; font-size: 14px; }
    .output, .note {
      background: var(--screen);
      padding: 13px;
      border-radius: 13px;
      line-height: 1.55;
      white-space: pre-wrap;
      overflow-wrap: anywhere;
      border: 1px solid var(--border);
    }
    .note { font-size: 12px; color: var(--muted); margin-top: 12px; border: 0; }
    .preview {
      display: none;
      max-width: 100%;
      max-height: 250px;
      object-fit: contain;
      margin: 10px auto;
      border-radius: 12px;
      border: 1px solid var(--border);
    }
    canvas#graphCanvas {
      width: 100%;
      height: 230px;
      display: block;
      border-radius: 10px;
      background: rgba(0, 0, 0, 0.18);
    }
    .badge {
      display: inline-block;
      background: rgba(255, 255, 255, 0.08);
      color: var(--muted);
      border-radius: 20px;
      padding: 5px 10px;
      font-size: 12px;
      margin: 2px 3px 2px 0;
    }
    .progress {
      height: 7px;
      background: rgba(255,255,255,0.1);
      border-radius: 999px;
      overflow: hidden;
      margin: 8px 0;
      display: none;
    }
    .progress > div {
      height: 100%;
      width: 0%;
      background: var(--accent);
      transition: width 0.15s ease;
    }
    body.classic {
      --bg: #dce3eb;
      --panel: #aeb9c7;
      --screen: #fff;
      --key: #edf1f5;
      --op: #d8e0e8;
      --txt: #172335;
      --muted: #526173;
      --accent: #2866aa;
      --accent-hover: #1e528c;
      --clear: #b84b62;
      --border: #aab5c2;
      color-scheme: light;
    }
    body.classic .fn { color: #285282; }
    body.classic .clear, body.classic .eq, body.classic .tab.active { color: #fff; }
    body.classic button { border: 1px solid #aab5c2; box-shadow: 0 2px 0 #8795a5; }
    body.classic .hist-item { background: #f2f5f9; }
    body.classic canvas#graphCanvas { background: #f7f9fc; }
    @media (max-width: 380px) {
      main { padding: 12px; }
      .keys { gap: 6px; }
      button { min-height: 45px; font-size: 14px; }
      #result { font-size: 28px; }
    }
  </style>
</head>
<body>
<main>
  <header>
    <div>
      <h1>WERKU AI CALCULATOR</h1>
      <div class="sub">v2.1 · OCR local + gráficas + tutor + calc. científica</div>
    </div>
    <select id="design" aria-label="Diseño">
      <option value="modern">Moderno</option>
      <option value="classic">Clásico KADIO</option>
    </select>
  </header>

  <div class="tabs">
    <button class="tab active" data-tab="calc">Calculadora</button>
    <button class="tab" data-tab="tutor">Tutor</button>
    <button class="tab" data-tab="photo">Foto</button>
  </div>

  <!-- CALCULADORA -->
  <section id="calc" class="panel active">
    <div class="screen" aria-live="polite">
      <div class="screen-top">
        <div id="expression">Lista para calcular</div>
        <button id="copyBtn" title="Copiar resultado">Copiar</button>
      </div>
      <div id="result">0</div>
    </div>

    <div class="keys" id="keys">
      <button class="fn" data-v="sin(">sin</button>
      <button class="fn" data-v="cos(">cos</button>
      <button class="fn" data-v="tan(">tan</button>
      <button class="fn" data-v="log(">log</button>
      <button class="fn" data-v="ln(">ln</button>

      <button class="fn" data-v="sqrt(">√</button>
      <button class="fn" data-v="^2">x²</button>
      <button class="fn" data-v="^">xʸ</button>
      <button class="fn" data-v="(">(</button>
      <button class="fn" data-v=")">)</button>

      <button class="fn" data-v="pi">π</button>
      <button class="fn" data-v="e">e</button>
      <button class="clear" data-a="clear">AC</button>
      <button class="clear" data-a="del">DEL</button>
      <button class="op" data-v="/">÷</button>

      <button data-v="7">7</button>
      <button data-v="8">8</button>
      <button data-v="9">9</button>
      <button class="op" data-v="*">×</button>
      <button class="op" data-v="-">−</button>

      <button data-v="4">4</button>
      <button data-v="5">5</button>
      <button data-v="6">6</button>
      <button class="op" data-v="+">+</button>
      <button class="fn" data-v="Ans">Ans</button>

      <button data-v="1">1</button>
      <button data-v="2">2</button>
      <button data-v="3">3</button>
      <button data-v=".">.</button>
      <button class="eq" data-a="equals">=</button>

      <button data-v="0" style="grid-column:span 2">0</button>
      <button data-v="^(-1)">1/x</button>
      <button data-v="%">mod</button>
      <button class="fn" data-a="angle">DEG</button>
    </div>

    <div class="history-box">
      <div class="history-head">
        <span>Historial (toca para reutilizar)</span>
        <button id="clearHistory">Borrar</button>
      </div>
      <div id="historyList"><div class="muted">Sin cálculos recientes.</div></div>
    </div>

    <div class="note" id="calcNote">Modo grados (DEG). Multiplicación implícita activa. Guardado local en el dispositivo.</div>
  </section>

  <!-- TUTOR -->
  <section id="tutor" class="panel">
    <span class="badge">Operaciones</span>
    <span class="badge">Lineales</span>
    <span class="badge">Cuadráticas</span>
    <span class="badge">Gráficas y(x)</span>
    <input id="tutorInput" class="field" placeholder="Ej.: 2x+3=7x-12 o x^2-5x+6=0 o y=sin(x)">
    <div class="actions">
      <button class="eq" id="solve">Resolver y explicar</button>
      <button id="plotBtn">Graficar</button>
      <button id="example">Otro ejemplo</button>
      <button id="clearTutor">Limpiar</button>
    </div>
    <div id="tutorOutput" class="output">Escribe una operación, ecuación de 1º/2º grado o función (ej. y = x^2 - 4).</div>

    <div class="graph-box">
      <div class="history-head">
        <span id="graphLabel">Gráfica: sin dibujar</span>
        <div>
          <button id="zoomOut">Zoom −</button>
          <button id="zoomIn">Zoom +</button>
        </div>
      </div>
      <canvas id="graphCanvas" width="540" height="230"></canvas>
    </div>
  </section>

  <!-- FOTO -->
  <section id="photo" class="panel">
    <span class="badge">Vista previa local</span>
    <span class="badge">OCR Tesseract.js</span>
    <input id="photoInput" class="field" type="file" accept="image/*" capture="environment">
    <img id="preview" class="preview" alt="Vista previa del ejercicio">
    <div class="actions">
      <button class="eq" id="runOcr" disabled>Leer operación (OCR)</button>
      <button id="sendToCalc" disabled>Enviar a Calculadora</button>
      <button id="sendToTutor" disabled>Enviar a Tutor</button>
      <button id="removePhoto">Quitar foto</button>
    </div>
    <div class="progress" id="ocrProgress"><div id="ocrBar"></div></div>
    <textarea id="ocrText" class="field" placeholder="Aquí aparecerá el texto detectado (puedes corregirlo antes de enviar)."></textarea>
    <div id="photoInfo" class="output">Selecciona una fotografía para leerla con OCR local.</div>
    <div class="note">Consejo: recorta o acerca la cámara solo a la ecuación y usa buena iluminación para mejorar la precisión del OCR.</div>
  </section>
</main>

<script>
(() => {
  'use strict';
  let expr = '', ans = 0, degrees = true, history = [];
  let exIndex = 0, graphRange = 10, currentPlotExpr = '';
  const examples = [
    '3x + 5 = 2x + 11',
    'x^2 - 5x + 6 = 0',
    'y = x^2 - 4',
    '2(8 + 3)^2 - 4 * 5'
  ];
  const $ = id => document.getElementById(id);

  function saveState() {
    try {
      localStorage.setItem('werku_v21', JSON.stringify({
        design: document.body.classList.contains('classic') ? 'classic' : 'modern',
        degrees, ans, history
      }));
    } catch (_) {}
  }

  function loadState() {
    try {
      const raw = JSON.parse(localStorage.getItem('werku_v21') || 'null');
      if (!raw) return;
      if (raw.design === 'classic') {
        document.body.classList.add('classic');
        $('design').value = 'classic';
      }
      if (typeof raw.degrees === 'boolean') {
        degrees = raw.degrees;
        document.querySelector('[data-a="angle"]').textContent = degrees ? 'DEG' : 'RAD';
      }
      if (typeof raw.ans === 'number' && Number.isFinite(raw.ans)) ans = raw.ans;
      if (Array.isArray(raw.history)) history = raw.history.slice(-15);
    } catch (_) {}
  }

  function show() {
    $('expression').textContent = expr || 'Lista para calcular';
  }

  function fmt(n) {
    if (!Number.isFinite(n)) return 'Error';
    const rounded = Number(n.toFixed(10));
    return Object.is(rounded, -0) ? '0' : rounded.toString();
  }

  function normalizeMathText(s) {
    return s
      .replace(/−/g, '-')
      .replace(/×/g, '*')
      .replace(/÷/g, '/')
      .replace(/²/g, '^2')
      .replace(/³/g, '^3');
  }

  function lex(s, allowX = false) {
    s = normalizeMathText(s);
    let raw = [], i = 0;
    while (i < s.length) {
      if (/\s/.test(s[i])) { i++; continue; }
      let m = s.slice(i).match(/^(?:\d+(?:\.\d*)?|\.\d+)(?:e[+-]?\d+)?/i);
      if (m) { raw.push({ k: 'n', v: +m[0] }); i += m[0].length; continue; }
      m = s.slice(i).match(/^[a-z]+/i);
      if (m) {
        const word = m[0].toLowerCase();
        if (allowX && word === 'x') {
          raw.push({ k: 'x', v: 'x' });
        } else {
          raw.push({ k: 'id', v: word });
        }
        i += m[0].length;
        continue;
      }
      if ('+-*/^()%'.includes(s[i])) { raw.push({ k: s[i], v: s[i] }); i++; continue; }
      throw Error('Carácter no válido: ' + s[i]);
    }
    const isValEnd = t => t.k === 'n' || t.k === 'x' || t.k === ')' || (t.k === 'id' && ['pi', 'e', 'ans'].includes(t.v));
    const isValStart = t => t.k === 'n' || t.k === 'x' || t.k === '(' || t.k === 'id';
    let out = [];
    for (let j = 0; j < raw.length; j++) {
      if (j > 0 && isValEnd(raw[j - 1]) && isValStart(raw[j])) {
        out.push({ k: '*', v: '*' });
      }
      out.push(raw[j]);
    }
    return out;
  }

  function evaluate(s, vars = null) {
    const allowX = Boolean(vars && 'x' in vars);
    const t = lex(s, allowX);
    let p = 0;
    const peek = () => t[p];
    const take = () => t[p++];

    function atom() {
      let x = take();
      if (!x) throw Error('Expresión incompleta');
      if (x.k === 'n') return x.v;
      if (x.k === 'x') return vars.x;
      if (x.k === '+') return unary();
      if (x.k === '-') return -unary();
      if (x.k === '(') {
        let n = sum();
        if (!peek() || take().k !== ')') throw Error('Falta cerrar paréntesis');
        return n;
      }
      if (x.k === 'id') {
        if (x.v === 'pi') return Math.PI;
        if (x.v === 'e') return Math.E;
        if (x.v === 'ans') return ans;
        if (['sin', 'cos', 'tan', 'sqrt', 'log', 'ln', 'abs'].includes(x.v)) {
          if (!peek() || take().k !== '(') throw Error('Falta ( tras ' + x.v);
          let n = sum();
          if (!peek() || take().k !== ')') throw Error('Falta )');
          if (x.v === 'abs') return Math.abs(n);
          if (x.v === 'sqrt') {
            if (n < 0) return NaN;
            return Math.sqrt(n);
          }
          if (x.v === 'log' || x.v === 'ln') {
            if (n <= 0) return NaN;
            return x.v === 'log' ? Math.log10(n) : Math.log(n);
          }
          return Math[x.v](degrees ? n * Math.PI / 180 : n);
        }
      }
      throw Error('Operación no reconocida');
    }
    function power() {
      let n = atom();
      if (peek() && peek().k === '^') {
        take();
        n = Math.pow(n, unary());
      }
      return n;
    }
    function unary() { return power(); }
    function mul() {
      let n = unary();
      while (peek() && ['*', '/', '%'].includes(peek().k)) {
        let op = take().k, r = unary();
        if (op === '/' && r === 0) return NaN;
        n = op === '*' ? n * r : op === '/' ? n / r : n % r;
      }
      return n;
    }
    function sum() {
      let n = mul();
      while (peek() && ['+', '-'].includes(peek().k)) {
        let op = take().k, r = mul();
        n = op === '+' ? n + r : n - r;
      }
      return n;
    }
    let v = sum();
    if (p < t.length) throw Error('Revisa la expresión');
    if (!allowX && !Number.isFinite(v)) throw Error('Resultado no finito');
    return v;
  }

  function renderHistory() {
    const list = $('historyList');
    if (!history.length) {
      list.innerHTML = '<div class="muted">Sin cálculos recientes.</div>';
      return;
    }
    list.innerHTML = '';
    history.slice().reverse().forEach(item => {
      const div = document.createElement('div');
      div.className = 'hist-item';
      div.innerHTML = `<span>${item.e}</span><strong>${item.r}</strong>`;
      div.addEventListener('click', () => {
        expr = item.r;
        show();
      });
      list.appendChild(div);
    });
  }

  function calcEquals() {
    if (!expr) return;
    let old = expr;
    try {
      let v = evaluate(expr);
      let resStr = fmt(v);
      ans = v;
      $('result').textContent = resStr;
      $('expression').textContent = old + ' =';
      history.push({ e: old, r: resStr });
      if (history.length > 15) history.shift();
      renderHistory();
      saveState();
      expr = '';
    } catch (e) {
      $('result').textContent = 'Error';
      $('expression').textContent = e.message;
    }
  }

  $('keys').addEventListener('click', e => {
    let b = e.target.closest('button');
    if (!b) return;
    let a = b.dataset.a, v = b.dataset.v;
    if (a === 'clear') {
      expr = '';
      $('result').textContent = '0';
      show();
    } else if (a === 'del') {
      expr = expr.slice(0, -1);
      show();
    } else if (a === 'equals') {
      calcEquals();
    } else if (a === 'angle') {
      degrees = !degrees;
      b.textContent = degrees ? 'DEG' : 'RAD';
      $('calcNote').textContent = `Modo ${degrees ? 'grados (DEG)' : 'radianes (RAD)'}. Guardado local.`;
      saveState();
    } else if (v !== undefined) {
      expr += v;
      show();
    }
  });

  $('clearHistory').addEventListener('click', () => {
    history = [];
    renderHistory();
    saveState();
  });

  $('copyBtn').addEventListener('click', () => {
    const val = $('result').textContent;
    if (navigator.clipboard && val !== 'Error') {
      navigator.clipboard.writeText(val).then(() => {
        $('copyBtn').textContent = '¡Copiado!';
        setTimeout(() => $('copyBtn').textContent = 'Copiar', 1200);
      });
    }
  });

  function switchTab(name) {
    document.querySelectorAll('.tab,.panel').forEach(x => x.classList.remove('active'));
    document.querySelector(`.tab[data-tab="${name}"]`).classList.add('active');
    $(name).classList.add('active');
  }

  document.querySelectorAll('.tab').forEach(b => b.addEventListener('click', () => switchTab(b.dataset.tab)));

  $('design').addEventListener('change', e => {
    document.body.classList.toggle('classic', e.target.value === 'classic');
    saveState();
    if (currentPlotExpr) drawGraph(currentPlotExpr);
  });

  document.addEventListener('keydown', e => {
    const tag = document.activeElement.tagName;
    if (tag === 'INPUT' || tag === 'TEXTAREA') {
      if (e.key === 'Enter' && !e.shiftKey && $('tutor').classList.contains('active')) {
        e.preventDefault();
        tutor();
      }
      return;
    }
    if (!$('calc').classList.contains('active')) return;
    if (/^[0-9.+\-*/()%^]$/.test(e.key)) { expr += e.key; show(); }
    else if (e.key === 'Enter') { e.preventDefault(); calcEquals(); }
    else if (e.key === 'Backspace') { expr = expr.slice(0, -1); show(); }
    else if (e.key === 'Escape') { expr = ''; $('result').textContent = '0'; show(); }
  });

  // --- GRÁFICAS ---
  function extractFunctionExpr(raw) {
    let s = normalizeMathText(raw).trim();
    s = s.replace(/^f\s*\(\s*x\s*\)\s*=\s*/i, '').replace(/^y\s*=\s*/i, '');
    return s;
  }

  function drawGraph(fnExpr) {
    const canvas = $('graphCanvas');
    const ctx = canvas.getContext('2d');
    const w = canvas.width, h = canvas.height;
    const isClassic = document.body.classList.contains('classic');
    const r = graphRange;

    ctx.clearRect(0, 0, w, h);

    // Cuadrícula y ejes
    ctx.strokeStyle = isClassic ? 'rgba(23,35,53,0.12)' : 'rgba(255,255,255,0.08)';
    ctx.lineWidth = 1;
    const step = r <= 6 ? 1 : r <= 15 ? 2 : 5;
    for (let x = -r; x <= r; x += step) {
      const px = ((x + r) / (2 * r)) * w;
      ctx.beginPath(); ctx.moveTo(px, 0); ctx.lineTo(px, h); ctx.stroke();
    }
    for (let y = -r; y <= r; y += step) {
      const py = h - ((y + r) / (2 * r)) * h;
      ctx.beginPath(); ctx.moveTo(0, py); ctx.lineTo(w, py); ctx.stroke();
    }

    ctx.strokeStyle = isClassic ? '#172335' : '#aab7cc';
    ctx.lineWidth = 1.5;
    const zeroX = w / 2, zeroY = h / 2;
    ctx.beginPath(); ctx.moveTo(0, zeroY); ctx.lineTo(w, zeroY); ctx.stroke();
    ctx.beginPath(); ctx.moveTo(zeroX, 0); ctx.lineTo(zeroX, h); ctx.stroke();

    // Curva
    ctx.strokeStyle = isClassic ? '#2866aa' : '#7867f5';
    ctx.lineWidth = 2.4;
    ctx.beginPath();
    let penDown = false;
    for (let px = 0; px <= w; px++) {
      const x = -r + (px / w) * (2 * r);
      let y;
      try {
        y = evaluate(fnExpr, { x });
      } catch (_) {
        penDown = false;
        continue;
      }
      if (!Number.isFinite(y) || Math.abs(y) > r * 4) {
        penDown = false;
        continue;
      }
      const py = h - ((y + r) / (2 * r)) * h;
      if (!penDown) { ctx.moveTo(px, py); penDown = true; }
      else ctx.lineTo(px, py);
    }
    ctx.stroke();
    $('graphLabel').textContent = `y = ${fnExpr}  (±${r})`;
  }

  function plotCurrent() {
    const raw = $('tutorInput').value.trim();
    if (!raw) return;
    const fnExpr = extractFunctionExpr(raw);
    try {
      evaluate(fnExpr, { x: 0 });
      currentPlotExpr = fnExpr;
      drawGraph(fnExpr);
    } catch (e) {
      $('tutorOutput').textContent = 'No se pudo graficar: ' + e.message;
    }
  }

  $('plotBtn').addEventListener('click', plotCurrent);
  $('zoomIn').addEventListener('click', () => {
    graphRange = Math.max(2, Math.round(graphRange * 0.7));
    if (currentPlotExpr) drawGraph(currentPlotExpr);
  });
  $('zoomOut').addEventListener('click', () => {
    graphRange = Math.min(50, Math.round(graphRange * 1.4));
    if (currentPlotExpr) drawGraph(currentPlotExpr);
  });

  // --- TUTOR ALGEBRAICO ---
  function parsePolySide(side) {
    side = normalizeMathText(side).replace(/\s+/g, '');
    if (!side) return { a: 0, b: 0, c: 0 };
    if (side[0] !== '+' && side[0] !== '-') side = '+' + side;
    const terms = side.match(/[+-][^+-]+/g);
    if (!terms) throw Error('No se pudo leer el lado: ' + side);
    let a = 0, b = 0, c = 0;
    for (const term of terms) {
      let m = term.match(/^([+-]?(?:\d+(?:\.\d*)?|\.\d+)?)x\^2$/i);
      if (m) { a += (m[1] === '' || m[1] === '+' ? 1 : (m[1] === '-' ? -1 : Number(m[1]))); continue; }
      m = term.match(/^([+-]?(?:\d+(?:\.\d*)?|\.\d+)?)x$/i);
      if (m) { b += (m[1] === '' || m[1] === '+' ? 1 : (m[1] === '-' ? -1 : Number(m[1]))); continue; }
      m = term.match(/^[+-]?(?:\d+(?:\.\d*)?|\.\d+)$/);
      if (m) { c += Number(m[0]); continue; }
      throw Error('Término no reconocido: ' + term);
    }
    return { a, b, c };
  }

  function tutor() {
    let raw = $('tutorInput').value.trim();
    const o = $('tutorOutput');
    if (!raw) { o.textContent = 'Escribe una operación o ecuación.'; return; }

    try {
      if (/^(y|f\(x\))\s*=/i.test(raw)) {
        plotCurrent();
        o.textContent = `Función graficada: ${raw}\nUsa Zoom + / Zoom − para explorar el dominio.`;
        return;
      }

      if (raw.includes('=')) {
        const parts = raw.split('=');
        if (parts.length !== 2) throw Error('Solo se admite un signo = por ecuación.');
        const L = parsePolySide(parts[0]);
        const R = parsePolySide(parts[1]);
        const a = L.a - R.a, b = L.b - R.b, c = L.c - R.c;

        if (a === 0 && b === 0) {
          o.textContent = c === 0 ? 'Identidad (infinitas soluciones).' : 'Contradicción (sin solución).';
          return;
        }
        if (a === 0) {
          const x = -c / b;
          currentPlotExpr = `${fmt(b)}*x + (${fmt(c)})`;
          drawGraph(currentPlotExpr);
          o.textContent =
            `Ecuación lineal: ${raw}\n` +
            `1. Forma reducida: ${fmt(b)}x ${c < 0 ? '− ' + fmt(-c) : '+ ' + fmt(c)} = 0\n` +
            `2. Despeje: x = ${fmt(-c)} / ${fmt(b)} = ${fmt(x)}`;
          return;
        }
        const d = b * b - 4 * a * c;
        currentPlotExpr = `${fmt(a)}*x^2 + (${fmt(b)})*x + (${fmt(c)})`;
        drawGraph(currentPlotExpr);
        let out =
          `Ecuación de 2º grado: ${raw}\n` +
          `1. Coeficientes: a = ${fmt(a)}, b = ${fmt(b)}, c = ${fmt(c)}\n` +
          `2. Δ = b² − 4ac = ${fmt(d)}\n`;
        if (d < 0) out += 'Sin soluciones reales (Δ < 0).';
        else if (d === 0) out += `Solución doble: x = ${fmt(-b / (2 * a))}`;
        else {
          const x1 = (-b + Math.sqrt(d)) / (2 * a);
          const x2 = (-b - Math.sqrt(d)) / (2 * a);
          out += `Soluciones: x₁ = ${fmt(x1)} y x₂ = ${fmt(x2)}`;
        }
        o.textContent = out;
        return;
      }

      const value = evaluate(raw);
      o.textContent = `Operación: ${raw}\nResultado: ${fmt(value)}`;
    } catch (e) {
      o.textContent = 'No se pudo resolver: ' + e.message;
    }
  }

  $('solve').addEventListener('click', tutor);
  $('example').addEventListener('click', () => {
    $('tutorInput').value = examples[exIndex];
    exIndex = (exIndex + 1) % examples.length;
    tutor();
  });
  $('clearTutor').addEventListener('click', () => {
    $('tutorInput').value = '';
    $('tutorOutput').textContent = 'Escribe una operación, ecuación de 1º/2º grado o función (ej. y = x^2 - 4).';
  });

  // --- FOTO + OCR LOCAL (Tesseract.js) ---
  let photoURL = null, tesseractPromise = null;

  function loadTesseract() {
    if (window.Tesseract) return Promise.resolve(window.Tesseract);
    if (tesseractPromise) return tesseractPromise;
    tesseractPromise = new Promise((resolve, reject) => {
      const s = document.createElement('script');
      s.src = 'https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js';
      s.onload = () => window.Tesseract ? resolve(window.Tesseract) : reject(Error('No se cargó Tesseract'));
      s.onerror = () => reject(Error('Sin conexión para descargar Tesseract.js'));
      document.head.appendChild(s);
    });
    return tesseractPromise;
  }

  function cleanOcrText(txt) {
    return txt
      .replace(/[|]/g, '1')
      .replace(/[oO](?=\d)/g, '0')
      .replace(/×/g, '*')
      .replace(/÷/g, '/')
      .replace(/\s+/g, ' ')
      .trim();
  }

  $('photoInput').addEventListener('change', e => {
    let f = e.target.files && e.target.files[0];
    if (!f) return;
    if (photoURL) URL.revokeObjectURL(photoURL);
    photoURL = URL.createObjectURL(f);
    $('preview').src = photoURL;
    $('preview').style.display = 'block';
    $('runOcr').disabled = false;
    $('photoInfo').textContent = `Imagen lista (${Math.round(f.size / 1024)} KB). Pulsa «Leer operación (OCR)».`;
  });

  $('runOcr').addEventListener('click', async () => {
    if (!photoURL) return;
    const prog = $('ocrProgress'), bar = $('ocrBar');
    $('runOcr').disabled = true;
    prog.style.display = 'block';
    bar.style.width = '10%';
    $('photoInfo').textContent = 'Cargando motor OCR...';
    try {
      const T = await loadTesseract();
      const { data } = await T.recognize(photoURL, 'eng', {
        logger: m => {
          if (m.status === 'recognizing text' && typeof m.progress === 'number') {
            bar.style.width = Math.round(m.progress * 100) + '%';
          }
        }
      });
      const cleaned = cleanOcrText(data.text || '');
      $('ocrText').value = cleaned;
      $('sendToCalc').disabled = !cleaned;
      $('sendToTutor').disabled = !cleaned;
      $('photoInfo').textContent = cleaned
        ? 'Texto detectado. Revísalo arriba y envíalo a Calculadora o Tutor.'
        : 'No se detectó texto claro. Prueba recortando más la imagen.';
    } catch (err) {
      $('photoInfo').textContent = 'Error OCR: ' + err.message;
    } finally {
      $('runOcr').disabled = false;
      setTimeout(() => { prog.style.display = 'none'; bar.style.width = '0%'; }, 600);
    }
  });

  $('sendToCalc').addEventListener('click', () => {
    expr = normalizeMathText($('ocrText').value.trim());
    show();
    switchTab('calc');
  });

  $('sendToTutor').addEventListener('click', () => {
    $('tutorInput').value = normalizeMathText($('ocrText').value.trim());
    switchTab('tutor');
    tutor();
  });

  $('removePhoto').addEventListener('click', () => {
    if (photoURL) URL.revokeObjectURL(photoURL);
    photoURL = null;
    $('photoInput').value = '';
    $('preview').removeAttribute('src');
    $('preview').style.display = 'none';
    $('ocrText').value = '';
    $('runOcr').disabled = true;
    $('sendToCalc').disabled = true;
    $('sendToTutor').disabled = true;
    $('photoInfo').textContent = 'Selecciona una fotografía.';
  });

  loadState();
  renderHistory();
  show();
})();
</script>
</body>
</html>