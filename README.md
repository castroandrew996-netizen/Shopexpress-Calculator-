# Shopexpress-Calculator-
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Shop Express — Calculadora de Compras</title>
  <style>
    :root {
      --bg: #f4f6f9; --card: #ffffff; --ink: #16202a; --muted: #5c6b7a;
      --line: #dce3ec; --brand: #0f4c81; --brand-2: #1976d2; --accent: #0d9488;
      --warn: #b45309; --soft: #eef4fa; --radius: 14px;
      --shadow: 0 8px 24px rgba(15,35,58,0.06);
    }
    * { box-sizing: border-box; }
    body { margin:0; font-family:"Segoe UI",system-ui,-apple-system,Roboto,sans-serif; background:var(--bg); color:var(--ink); line-height:1.45; }
    .wrap { max-width:1240px; margin:0 auto; padding:20px 16px 48px; }
    header {
      background:linear-gradient(135deg,var(--brand),var(--brand-2)); color:#fff;
      padding:22px 24px; border-radius:var(--radius); box-shadow:var(--shadow);
      display:flex; flex-wrap:wrap; align-items:center; justify-content:space-between; gap:16px; margin-bottom:18px;
    }
    header h1 { margin:0 0 4px; font-size:1.45rem; }
    header p { margin:0; opacity:.9; font-size:.92rem; }
    .seg-group { display:inline-flex; background:rgba(255,255,255,.16); padding:4px; border-radius:10px; border:1px solid rgba(255,255,255,.25); }
    .seg-btn { border:none; background:transparent; color:#fff; padding:8px 14px; border-radius:7px; font-weight:600; font-size:.88rem; cursor:pointer; }
    .seg-btn.active { background:#fff; color:var(--brand); box-shadow:0 2px 8px rgba(0,0,0,.12); }
    .grid { display:grid; grid-template-columns:1.05fr 1fr; gap:18px; align-items:start; }
    @media(max-width:960px){ .grid{ grid-template-columns:1fr; } }
    .card { background:var(--card); border:1px solid var(--line); border-radius:var(--radius); padding:20px; box-shadow:var(--shadow); margin-bottom:18px; }
    .card h2 { margin:0 0 14px; font-size:1.08rem; color:var(--brand); display:flex; align-items:center; justify-content:space-between; gap:8px; }
    .sub-note { font-size:.82rem; color:var(--muted); margin-top:-8px; margin-bottom:14px; }
    .form-grid { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:12px; }
    .form-grid-3 { display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:10px; }
    .field { display:flex; flex-direction:column; gap:5px; }
    .field.full { grid-column:1/-1; }
    label { font-size:.84rem; font-weight:600; color:#2b3a4a; }
    input[type=number], select { width:100%; padding:9px 11px; border:1px solid var(--line); border-radius:9px; font-size:.95rem; background:#fff; color:var(--ink); }
    input:focus, select:focus { outline:2px solid rgba(25,118,210,.25); border-color:var(--brand-2); }
    .vol-box { background:var(--soft); border:1px dashed #9ec0e0; border-radius:10px; padding:12px; margin-top:12px; }
    .vol-summary { display:flex; flex-wrap:wrap; gap:14px; margin-top:10px; font-size:.86rem; color:#243b53; }
    .kpi-hero {
      background:linear-gradient(135deg,#f0f9ff,#e6f4f1); border:1px solid #b8dcd6; border-radius:12px;
      padding:16px; margin-bottom:14px; display:flex; justify-content:space-between; align-items:center; gap:12px; flex-wrap:wrap;
    }
    .kpi-hero .label { font-size:.82rem; text-transform:uppercase; letter-spacing:.04em; color:var(--muted); font-weight:700; }
    .kpi-hero .big { font-size:2rem; font-weight:800; color:var(--brand); }
    .kpi-hero .abono { text-align:right; }
    .kpi-hero .abono strong { display:block; font-size:1.35rem; color:var(--accent); }
    .breakdown { width:100%; border-collapse:collapse; font-size:.92rem; }
    .breakdown tr { border-bottom:1px solid #edf1f6; }
    .breakdown td { padding:8px 4px; }
    .breakdown td:last-child { text-align:right; font-weight:600; font-variant-numeric:tabular-nums; }
    .breakdown tr.total-row td { padding-top:12px; font-size:1.02rem; font-weight:800; color:var(--brand); }
    .badge { display:inline-block; padding:3px 8px; border-radius:999px; font-size:.75rem; font-weight:700; background:var(--soft); color:var(--brand); }
    .btn { border:none; border-radius:9px; padding:10px 14px; font-weight:600; font-size:.9rem; cursor:pointer; display:inline-flex; align-items:center; gap:6px; }
    .btn-primary { background:var(--brand); color:#fff; }
    .btn-primary:hover { background:#0b3b64; }
    .btn-outline { background:#fff; color:var(--ink); border:1px solid var(--line); }
    .btn-outline:hover { background:var(--soft); }
    .actions { display:flex; flex-wrap:wrap; gap:10px; margin-top:14px; }
    textarea.wa-box { width:100%; min-height:150px; border:1px solid var(--line); border-radius:10px; padding:10px 12px; font-family:inherit; font-size:.88rem; background:#fafbfd; margin-top:10px; resize:vertical; }
    .table-wrap { overflow-x:auto; border:1px solid var(--line); border-radius:12px; background:#fff; }
    table.comp { width:100%; border-collapse:collapse; font-size:.84rem; min-width:820px; }
    table.comp th, table.comp td { padding:8px 10px; border-bottom:1px solid #edf1f6; text-align:right; white-space:nowrap; font-variant-numeric:tabular-nums; }
    table.comp th:first-child, table.comp td:first-child { text-align:left; position:sticky; left:0; background:#fff; font-weight:600; }
    table.comp th { background:#f1f5f9; color:#1e293b; font-weight:700; }
    table.comp tr.active-cat td { background:#e8f2fc; }
    table.comp tr.active-cat td:first-child { background:#d8e9fa; color:var(--brand); }
    .hint-warn { font-size:.8rem; color:var(--warn); margin-top:8px; }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div>
        <h1>Shop Express — Calculadora de Compras</h1>
        <p>Cotizador de compra, impuestos, servicio, ITBMS y transporte Miami–Panamá</p>
      </div>
      <div class="seg-group">
        <button type="button" class="seg-btn active" id="btnPerfilRegular" onclick="setPerfil('REGULAR')">REGULAR</button>
        <button type="button" class="seg-btn" id="btnPerfilJubilado" onclick="setPerfil('JUBILADOS')">JUBILADOS</button>
      </div>
    </header>

    <div class="grid">
      <div>
        <section class="card">
          <h2>Datos del artículo y envío <span class="badge" id="badgeModo">REGULAR</span></h2>
          <div class="form-grid">
            <div class="field">
              <label for="precioArticulo">Precio Total de Artículo ($)</label>
              <input type="number" id="precioArticulo" step="0.01" min="0" value="1.00" oninput="recalcular()" />
            </div>
            <div class="field">
              <label for="pesoReal">Peso Real Estimado (LBS)</label>
              <input type="number" id="pesoReal" step="0.01" min="0" value="1" oninput="recalcular()" />
            </div>
            <div class="field full">
              <label for="categoria">Categoría</label>
              <select id="categoria" onchange="recalcular()">
                <option value="CUALQUIER_ARTICULO">CUALQUIER ARTICULO</option>
                <option value="AUTOS_MOTOS">AUTOS - MOTOS</option>
                <option value="CALZADOS">CALZADOS</option>
                <option value="CELULARES">CELULARES</option>
                <option value="ARTICULO_MENOR_25">ARTICULO MENOR A 25.00</option>
                <option value="ARTICULO_EXENTO">ARTICULO EXENTO</option>
                <option value="AUTOS_MOTOS_EXENTO">AUTOS - MOTOS EXENTO</option>
                <option value="CALZADOS_EXENTO">CALZADOS EXENTO</option>
                <option value="CELULARES_EXENTO">CELULARES EXENTO</option>
                <option value="ARTICULO_MENOR_25_EXENTO">ARTICULO MENOR A 25.00 (EXENTO)</option>
                <option value="MARITIMO">MARITIMO</option>
                <option value="MARITIMO_PIEZAS">MARITIMO PIEZAS</option>
                <option value="MARITIMO_EXENTO">MARITIMO EXENTO</option>
                <option value="MARITIMO_PIEZAS_EXENTO">MARITIMO PIEZAS EXENTO</option>
              </select>
            </div>
          </div>

          <div class="vol-box">
            <label style="display:block;margin-bottom:6px;">Calcular Volumen (pulgadas, unidades enteras)</label>
            <div class="form-grid-3">
              <div class="field"><label for="largo">Largo (in)</label><input type="number" id="largo" step="1" min="0" value="0" oninput="recalcular()" /></div>
              <div class="field"><label for="ancho">Ancho (in)</label><input type="number" id="ancho" step="1" min="0" value="0" oninput="recalcular()" /></div>
              <div class="field"><label for="alto">Alto (in)</label><input type="number" id="alto" step="1" min="0" value="0" oninput="recalcular()" /></div>
            </div>
            <div class="vol-summary">
              <span>Peso volumétrico (÷166): <strong id="pesoVolTxt">0.00 lbs</strong></span>
              <span>Peso facturable final: <strong id="pesoFactTxt">1 lb</strong></span>
            </div>
          </div>
        </section>

        <section class="card">
          <h2>Adicionales de Servicio de Compra</h2>
          <p class="sub-note">E4 / G4 / H4 según tu hoja de cálculo.</p>
          <div class="form-grid-3">
            <div class="field"><label for="addE4">Adicional E4 ($)</label><input type="number" id="addE4" step="0.01" value="0" oninput="recalcular()" /></div>
            <div class="field"><label for="addG4">Adicional G4 ($)</label><input type="number" id="addG4" step="0.01" value="0" oninput="recalcular()" /></div>
            <div class="field"><label for="addH4">Adicional H4 ($)</label><input type="number" id="addH4" step="0.01" value="0" oninput="recalcular()" /></div>
          </div>
          <div class="actions">
            <button type="button" class="btn btn-outline" onclick="resetValores()">Restablecer valores</button>
          </div>
        </section>
      </div>

      <div>
        <section class="card">
          <h2>Desglose de Cotización</h2>
          <div class="kpi-hero">
            <div>
              <div class="label">Total Estimado</div>
              <div class="big" id="totalEstimadoTxt">$0.00</div>
            </div>
            <div class="abono">
              <span class="label">Abono Mínimo</span>
              <strong id="abonoMinimoTxt">$0.00</strong>
            </div>
          </div>
          <table class="breakdown">
            <tbody>
              <tr><td>Precio Total de Artículo</td><td id="resPrecio">$0.00</td></tr>
              <tr><td>Impuesto del Artículo (<span id="resImpPctLabel">7%</span>)</td><td id="resImpArticulo">$0.00</td></tr>
              <tr><td>Servicio de Compra</td><td id="resServicio">$0.00</td></tr>
              <tr><td>ITBMS Servicio de Compra (7%)</td><td id="resItbmsServicio">$0.00</td></tr>
              <tr><td>Transporte Miami–Panamá</td><td id="resTransporte">$0.00</td></tr>
              <tr class="total-row"><td>Total Estimado</td><td id="resTotalBottom">$0.00</td></tr>
            </tbody>
          </table>
          <p class="hint-warn">ITBMS 7% sobre el Servicio de Compra siempre aplica.</p>
          <textarea class="wa-box" id="waOutput" readonly></textarea>
          <div class="actions">
            <button type="button" class="btn btn-primary" onclick="copiarWhatsApp()">Copiar resumen para WhatsApp</button>
            <span id="copyStatus" style="font-size:.85rem;color:var(--accent);font-weight:600;align-self:center;"></span>
          </div>
        </section>
      </div>
    </div>

    <section class="card">
      <h2>Comparativa de todas las categorías (<span id="compHeaderTag">REGULAR</span>)</h2>
      <div class="table-wrap">
        <table class="comp">
          <thead>
            <tr>
              <th>Categoría</th><th>Precio</th><th>Imp. Art.</th><th>Serv. Compra</th>
              <th>ITBMS Serv.</th><th>LBS</th><th>Transporte</th><th>Total Est.</th><th>Abono Mín.</th>
            </tr>
          </thead>
          <tbody id="compBody"></tbody>
        </table>
      </div>
    </section>
  </div>

  <script>
    // @ts-nocheck
    const CATEGORIAS = [
      { id:"CUALQUIER_ARTICULO", nombre:"CUALQUIER ARTICULO", tipo:"AEREO", imp:true },
      { id:"AUTOS_MOTOS", nombre:"AUTOS - MOTOS", tipo:"AEREO", imp:true },
      { id:"CALZADOS", nombre:"CALZADOS", tipo:"AEREO", imp:true },
      { id:"CELULARES", nombre:"CELULARES", tipo:"AEREO", imp:true },
      { id:"ARTICULO_MENOR_25", nombre:"ARTICULO MENOR A 25.00", tipo:"AEREO", imp:true },
      { id:"ARTICULO_EXENTO", nombre:"ARTICULO EXENTO", tipo:"AEREO", imp:false },
      { id:"AUTOS_MOTOS_EXENTO", nombre:"AUTOS - MOTOS EXENTO", tipo:"AEREO", imp:false },
      { id:"CALZADOS_EXENTO", nombre:"CALZADOS EXENTO", tipo:"AEREO", imp:false },
      { id:"CELULARES_EXENTO", nombre:"CELULARES EXENTO", tipo:"AEREO", imp:false },
      { id:"ARTICULO_MENOR_25_EXENTO", nombre:"ARTICULO MENOR A 25.00 (EXENTO)", tipo:"AEREO", imp:false },
      { id:"MARITIMO", nombre:"MARITIMO", tipo:"MARITIMO", imp:true },
      { id:"MARITIMO_PIEZAS", nombre:"MARITIMO PIEZAS", tipo:"MARITIMO", imp:true },
      { id:"MARITIMO_EXENTO", nombre:"MARITIMO EXENTO", tipo:"MARITIMO", imp:false },
      { id:"MARITIMO_PIEZAS_EXENTO", nombre:"MARITIMO PIEZAS EXENTO", tipo:"MARITIMO", imp:false }
    ];

    let estado = { perfil: "REGULAR" };

    function fmt(n){ return "$" + (Number.isFinite(n)?n:0).toFixed(2); }

    function setPerfil(p){
      estado.perfil = p;
      document.getElementById("btnPerfilRegular").classList.toggle("active", p==="REGULAR");
      document.getElementById("btnPerfilJubilado").classList.toggle("active", p==="JUBILADOS");
      recalcular();
    }

    function getAdicional(catId, e4, g4, h4){
      if(catId==="MARITIMO_EXENTO") return g4;
      if(catId==="MARITIMO_PIEZAS_EXENTO") return h4;
      return e4;
    }

    function calcularServicio(catId, precio, perfil, e4, g4, h4){
      const p = Math.max(0, precio);
      const add = getAdicional(catId, e4, g4, h4);
      let base = 5;

      if(["AUTOS_MOTOS","AUTOS_MOTOS_EXENTO","MARITIMO_PIEZAS","MARITIMO_PIEZAS_EXENTO"].includes(catId)){
        base = 5 + p * 0.12;
      } else if(["ARTICULO_MENOR_25","ARTICULO_MENOR_25_EXENTO"].includes(catId)){
        base = 2.50;
      } else if(["CALZADOS","CALZADOS_EXENTO"].includes(catId)){
        base = 5 + p * 0.07;
      } else if(["CELULARES","CELULARES_EXENTO"].includes(catId)){
        base = 5 + p * 0.10;
      } else {
        base = (p <= 99.99) ? 5 : 5 + p * 0.05;
      }
      base += add;

      if(perfil === "JUBILADOS"){
        if(catId === "ARTICULO_MENOR_25") return 2.50;
        if(catId === "ARTICULO_MENOR_25_EXENTO") return 2.00;
        return +(base * 0.8).toFixed(2);
      }
      return +base.toFixed(2);
    }

    function rateAereo(lbs){
      if(lbs <= 10) return 3.00;
      if(lbs <= 25) return 2.75;
      if(lbs <= 75) return 2.50;
      return 2.25;
    }

    function calcularTransporte(tipo, pesoFact, perfil){
      const lbs = Math.max(0.1, pesoFact);
      if(tipo === "AEREO") return +(lbs * rateAereo(lbs)).toFixed(2);
      const rate = (perfil === "JUBILADOS") ? 8.50 : 8.90;
      return +(lbs * rate).toFixed(2);
    }

    // Fórmula exacta del Abono Mínimo de la hoja
    function calcularAbono(total){
      if(total <= 0) return 0;
      let pct = 0.60;
      if(total > 200) pct = 0.75;
      else if(total > 100) pct = 0.65;
      // 1–100 → 60%
      return Math.round(total * pct);
    }

    function calcularTodo(catId, precio, pesoReal, largo, ancho, alto, perfil, e4, g4, h4){
      const cat = CATEGORIAS.find(c => c.id === catId) || CATEGORIAS[0];
      const pesoVol = (largo * ancho * alto) / 166;
      const pesoFact = Math.max(pesoReal, pesoVol, 0.1);

      const aplicaImp = cat.imp;
      const impuesto = aplicaImp ? +(precio * 0.07).toFixed(2) : 0;
      const servicio = calcularServicio(catId, precio, perfil, e4, g4, h4);
      const itbms = +(servicio * 0.07).toFixed(2);
      const transporte = calcularTransporte(cat.tipo, pesoFact, perfil);
      const total = +(precio + impuesto + servicio + itbms + transporte).toFixed(2);
      const abono = calcularAbono(total);

      return { cat, precio, impuesto, servicio, itbms, pesoFact, pesoVol, transporte, total, abono, aplicaImp };
    }

    function recalcular(){
      const precio = parseFloat(document.getElementById("precioArticulo").value) || 0;
      const pesoReal = parseFloat(document.getElementById("pesoReal").value) || 0;
      const largo = parseFloat(document.getElementById("largo").value) || 0;
      const ancho = parseFloat(document.getElementById("ancho").value) || 0;
      const alto = parseFloat(document.getElementById("alto").value) || 0;
      const catId = document.getElementById("categoria").value;
      const e4 = parseFloat(document.getElementById("addE4").value) || 0;
      const g4 = parseFloat(document.getElementById("addG4").value) || 0;
      const h4 = parseFloat(document.getElementById("addH4").value) || 0;

      const r = calcularTodo(catId, precio, pesoReal, largo, ancho, alto, estado.perfil, e4, g4, h4);

      document.getElementById("pesoVolTxt").textContent = r.pesoVol.toFixed(2) + " lbs";
      document.getElementById("pesoFactTxt").textContent = r.pesoFact.toFixed(2) + " lb";
      document.getElementById("resPrecio").textContent = fmt(r.precio);
      document.getElementById("resImpArticulo").textContent = fmt(r.impuesto);
      document.getElementById("resImpPctLabel").textContent = r.aplicaImp ? "7%" : "0%";
      document.getElementById("resServicio").textContent = fmt(r.servicio);
      document.getElementById("resItbmsServicio").textContent = fmt(r.itbms);
      document.getElementById("resTransporte").textContent = fmt(r.transporte);
      document.getElementById("resTotalBottom").textContent = fmt(r.total);
      document.getElementById("totalEstimadoTxt").textContent = fmt(r.total);
      document.getElementById("abonoMinimoTxt").textContent = fmt(r.abono);
      document.getElementById("badgeModo").textContent = estado.perfil;
      document.getElementById("compHeaderTag").textContent = estado.perfil;

      document.getElementById("waOutput").value =
`*Shop Express — Cotización*
Perfil: ${estado.perfil}
Categoría: ${r.cat.nombre}
────────────────
Precio Artículo: ${fmt(r.precio)}
Impuesto Art.: ${fmt(r.impuesto)}
Servicio Compra: ${fmt(r.servicio)}
ITBMS (7%): ${fmt(r.itbms)}
Peso facturable: ${r.pesoFact.toFixed(2)} lb
Transporte: ${fmt(r.transporte)}
────────────────
*TOTAL ESTIMADO: ${fmt(r.total)}*
*Abono Mínimo: ${fmt(r.abono)}*`;

      const tbody = document.getElementById("compBody");
      tbody.innerHTML = "";
      CATEGORIAS.forEach(c => {
        const row = calcularTodo(c.id, precio, pesoReal, largo, ancho, alto, estado.perfil, e4, g4, h4);
        const tr = document.createElement("tr");
        if(c.id === catId) tr.classList.add("active-cat");
        tr.innerHTML = `
          <td>${c.nombre}</td>
          <td>${fmt(row.precio)}</td>
          <td>${fmt(row.impuesto)}</td>
          <td>${fmt(row.servicio)}</td>
          <td>${fmt(row.itbms)}</td>
          <td>${row.pesoFact.toFixed(1)}</td>
          <td>${fmt(row.transporte)}</td>
          <td><strong>${fmt(row.total)}</strong></td>
          <td>${fmt(row.abono)}</td>`;
        tr.style.cursor = "pointer";
        tr.onclick = () => { document.getElementById("categoria").value = c.id; recalcular(); };
        tbody.appendChild(tr);
      });
    }

    function resetValores(){
      document.getElementById("precioArticulo").value = "1.00";
      document.getElementById("pesoReal").value = "1";
      document.getElementById("largo").value = "0";
      document.getElementById("ancho").value = "0";
      document.getElementById("alto").value = "0";
      document.getElementById("addE4").value = "0";
      document.getElementById("addG4").value = "0";
      document.getElementById("addH4").value = "0";
      document.getElementById("categoria").value = "CUALQUIER_ARTICULO";
   setPerfil("REGULAR");
    }

    function copiarWhatsApp(){
      navigator.clipboard.writeText(document.getElementById("waOutput").value).then(()=>{
        const st = document.getElementById("copyStatus");
        st.textContent = "¡Copiado!";
        setTimeout(()=> st.textContent = "", 2000);
      });
    }

    recalcular();
  </script>
</body>
</html>
