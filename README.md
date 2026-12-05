# Dharachal-Water-.android-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<meta name="theme-color" content="#0b5d8c">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Dharachal">
<title>Dharachal Water – Management</title>
<style>
  :root { --bg:#f2f7fb; --card:#fff; --ink:#15293a; --muted:#67808f; --accent:#0b5d8c; --ok:#15803d; --warn:#b45309; --bad:#b91c1c; --line:#dde7ee; }
  * { box-sizing:border-box; }
  body { margin:0; font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif; background:var(--bg); color:var(--ink); padding-bottom:env(safe-area-inset-bottom); }
  header { background:var(--accent); color:#fff; padding:12px 16px; padding-top:calc(12px + env(safe-area-inset-top)); position:sticky; top:0; z-index:5; }
  header h1 { font-size:18px; margin:0 0 8px; }
  nav { display:flex; gap:6px; overflow-x:auto; }
  nav button { flex:0 0 auto; background:rgba(255,255,255,.15); color:#fff; border:0; padding:8px 12px; border-radius:8px; font-size:14px; cursor:pointer; }
  nav button.active { background:#fff; color:var(--accent); font-weight:600; }
  main { padding:14px; max-width:1100px; margin:auto; }
  .grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(150px,1fr)); gap:12px; margin-bottom:16px; }
  .stat { background:var(--card); border-radius:12px; padding:14px; box-shadow:0 1px 3px rgba(0,0,0,.06); }
  .stat .label { color:var(--muted); font-size:12px; }
  .stat .value { font-size:22px; font-weight:700; margin-top:4px; }
  .stat.low .value { color:var(--bad); }
  .card { background:var(--card); border-radius:12px; padding:16px; box-shadow:0 1px 3px rgba(0,0,0,.06); margin-bottom:16px; }
  .card h2 { font-size:16px; margin:0 0 12px; }
  .scroll { overflow-x:auto; }
  table { width:100%; border-collapse:collapse; font-size:14px; min-width:480px; }
  th, td { text-align:left; padding:8px; border-bottom:1px solid var(--line); white-space:nowrap; }
  th { color:var(--muted); font-weight:600; font-size:12px; }
  form { display:grid; grid-template-columns:repeat(auto-fit,minmax(160px,1fr)); gap:10px; align-items:end; }
  label { font-size:12px; color:var(--muted); display:flex; flex-direction:column; gap:4px; }
  input, select { padding:9px; border:1px solid var(--line); border-radius:8px; font-size:15px; width:100%; background:#fff; }
  button.primary { background:var(--accent); color:#fff; border:0; padding:10px 14px; border-radius:8px; font-size:15px; cursor:pointer; }
  button.small { background:#e6f1f8; color:var(--accent); border:0; padding:5px 9px; border-radius:6px; cursor:pointer; font-size:12px; margin-right:4px; }
  button.danger { background:#fde2e2; color:var(--bad); }
  .muted { color:var(--muted); font-size:13px; }
  .msg { margin-top:10px; font-size:14px; min-height:18px; }
  .hidden { display:none; }
  .empty { color:var(--muted); padding:10px 0; }
  .tag { padding:2px 8px; border-radius:999px; font-size:12px; font-weight:600; color:#fff; background:var(--ok); }
  .tag.due { background:var(--warn); }
  .tag.low { background:var(--bad); }
  .row-actions { display:flex; gap:6px; flex-wrap:wrap; }
</style>
</head>
<body>
<header>
  <h1>💧 Dharachal Water – Factory Management</h1>
  <nav>
    <button data-tab="dashboard" class="active">Dashboard</button>
    <button data-tab="production">Production</button>
    <button data-tab="inventory">Inventory</button>
    <button data-tab="sales">Sales</button>
    <button data-tab="expenses">Expenses</button>
    <button data-tab="backup">Backup</button>
  </nav>
</header>

<main>
  <section id="tab-dashboard">
    <div class="grid" id="stats"></div>
    <div class="card"><h2>Low-stock alerts</h2><div id="alerts"></div></div>
    <div class="card"><h2>Recent sales</h2><div class="scroll" id="recentSales"></div></div>
  </section>

  <section id="tab-production" class="hidden">
    <div class="card">
      <h2>Record production batch</h2>
      <form id="prodForm">
        <label>Product
          <select name="product" id="prodProduct" required></select>
        </label>
        <label>Bottles / jars produced<input name="qty" type="number" min="1" required></label>
        <label>Rejected (damaged/leaks)<input name="rejected" type="number" min="0" value="0"></label>
        <label>Date<input name="date" type="date" required></label>
        <button class="primary" type="submit">Start batch</button>
      </form>
      <div class="msg" id="prodMsg"></div>
      <p class="muted">Each good unit uses 1 container, 1 cap, 1 label and its litres of RO water from inventory.</p>
    </div>
    <div class="card"><h2>Batch history</h2><div class="scroll" id="batchList"></div></div>
  </section>

  <section id="tab-inventory" class="hidden">
    <div class="card">
      <h2>Add stock / adjust</h2>
      <form id="stockForm">
        <label>Item
          <select name="item" id="stockItem" required></select>
        </label>
        <label>Quantity (+ add / − remove)<input name="qty" type="number" step="1" required></label>
        <label>Note<input name="note" placeholder="e.g. Purchase from supplier"></label>
        <button class="primary" type="submit">Update stock</button>
      </form>
      <div class="msg" id="stockMsg"></div>
    </div>
    <div class="card">
      <h2>Stock levels</h2>
      <div class="scroll" id="itemList"></div>
    </div>
  </section>

  <section id="tab-sales" class="hidden">
    <div class="card">
      <h2>New sale / delivery</h2>
      <form id="saleForm">
        <label>Customer<input name="customer" required placeholder="Shop / person"></label>
        <label>Product
          <select name="product" id="saleProduct" required></select>
        </label>
        <label>Quantity<input name="qty" type="number" min="1" required></label>
        <label>Price per unit (₹)<input name="price" type="number" min="0" step="0.5" id="salePrice" required></label>
        <label>Payment
          <select name="paid"><option value="paid">Paid</option><option value="due">Due (credit)</option></select>
        </label>
        <label>Date<input name="date" type="date" required></label>
        <button class="primary" type="submit">Record sale</button>
      </form>
      <div class="msg" id="saleMsg"></div>
    </div>
    <div class="card">
      <h2>Sales history</h2>
      <div class="scroll" id="saleList"></div>
    </div>
  </section>

  <section id="tab-expenses" class="hidden">
    <div class="card">
      <h2>Add expense</h2>
      <form id="expForm">
        <label>Category
          <select name="category">
            <option>Electricity</option><option>Salary</option><option>Transport</option>
            <option>Maintenance</option><option>Water testing / filters</option><option>Other</option>
          </select>
        </label>
        <label>Amount (₹)<input name="amount" type="number" min="0" step="1" required></label>
        <label>Date<input name="date" type="date" required></label>
        <label>Note<input name="note"></label>
        <button class="primary" type="submit">Save expense</button>
      </form>
      <div class="msg" id="expMsg"></div>
    </div>
    <div class="card"><h2>Expense history</h2><div class="scroll" id="expList"></div></div>
  </section>

  <section id="tab-backup" class="hidden">
    <div class="card">
      <h2>Backup & restore</h2>
      <p class="muted">Data is stored on this device. Export regularly to keep a copy, and import it to restore on another device.</p>
      <div class="row-actions">
        <button class="primary" id="exportBtn">Export backup (.json)</button>
        <label style="flex:0 0 auto">
          <input type="file" id="importFile" accept="application/json" style="width:auto">
        </label>
      </div>
      <div class="msg" id="backupMsg"></div>
    </div>
  </section>
</main>

<script>
(function () {
  const KEY = "dharachal-water-v1";
  const today = () => new Date().toISOString().slice(0, 10);
  const $ = id => document.getElementById(id);
  const money = n => "₹" + Number(n || 0).toLocaleString("en-IN", { maximumFractionDigits: 2 });
  const esc = s => String(s ?? "").replace(/[&<>"']/g, c => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[c]));
  const uid = () => ++db.nextId;

  const defaultItems = [
    { id: "bottle500", name: "500 ml bottles", unit: "pcs", qty: 5000, min: 1000 },
    { id: "bottle1l",  name: "1 L bottles",    unit: "pcs", qty: 3000, min: 800 },
    { id: "jar20l",    name: "20 L jars",      unit: "pcs", qty: 400,  min: 100 },
    { id: "caps",      name: "Caps",           unit: "pcs", qty: 9000, min: 2000 },
    { id: "labels",    name: "Labels",         unit: "pcs", qty: 9000, min: 2000 },
    { id: "water",     name: "RO water",       unit: "L",   qty: 20000, min: 2000 },
    { id: "fg500",     name: "Finished 500 ml", unit: "pcs", qty: 0, min: 300 },
    { id: "fg1l",      name: "Finished 1 L",    unit: "pcs", qty: 0, min: 200 },
    { id: "fg20l",     name: "Finished 20 L",   unit: "pcs", qty: 0, min: 50 }
  ];
  const products = [
    { id: "p500", name: "Dharachal 500 ml", container: "bottle500", fg: "fg500", litres: 0.5, price: 10 },
    { id: "p1l",  name: "Dharachal 1 L",    container: "bottle1l",  fg: "fg1l",  litres: 1,   price: 18 },
    { id: "p20l", name: "Dharachal 20 L jar", container: "jar20l",  fg: "fg20l", litres: 20,  price: 60 }
  ];

  const defaults = {
    items: defaultItems,
    batches: [], sales: [], expenses: [], movements: [], nextId: 100
  };
  let db = load();

  function load() {
    try { const r = localStorage.getItem(KEY); if (r) return JSON.parse(r); } catch (e) {}
    return JSON.parse(JSON.stringify(defaults));
  }
  function save() { try { localStorage.setItem(KEY, JSON.stringify(db)); } catch (e) {} }
  const item = id => db.items.find(i => i.id === id);
  const prod = id => products.find(p => p.id === id);
  const isLow = i => i.qty <= i.min;
  function move(itemId, delta, note) {
    const i = item(itemId); i.qty += delta;
    db.movements.push({ id: uid(), item: itemId, delta, note, date: today() });
  }
  function msg(el, text, ok) { el.textContent = text; el.style.color = ok ? "var(--ok)" : "var(--bad)"; }

  document.querySelectorAll("nav button").forEach(b => b.addEventListener("click", () => showTab(b.dataset.tab)));
  function showTab(name) {
    document.querySelectorAll("nav button").forEach(b => b.classList.toggle("active", b.dataset.tab === name));
    document.querySelectorAll("main section").forEach(s => s.classList.toggle("hidden", s.id !== "tab-" + name));
    render();
  }

  function renderDashboard() {
    const month = today().slice(0, 7);
    const monthSales = db.sales.filter(s => s.date.startsWith(month));
    const revenue = monthSales.reduce((a, s) => a + s.qty * s.price, 0);
    const due = db.sales.filter(s => s.paid === "due").reduce((a, s) => a + s.qty * s.price, 0);
    const expenses = db.expenses.filter(e => e.date.startsWith(month)).reduce((a, e) => a + e.amount, 0);
    const fgTotal = products.reduce((a, p) => a + item(p.fg).qty, 0);
    const lowCount = db.items.filter(isLow).length;

    $("stats").innerHTML = [
      ["Sales this month", money(revenue)],
      ["Expenses this month", money(expenses)],
      ["Profit (approx.)", money(revenue - expenses)],
      ["Outstanding credit", money(due)],
      ["Finished goods in stock", fgTotal],
      ["Low-stock items", lowCount]
    ].map(([l, v], i) => `<div class="stat ${i === 5 && lowCount ? "low" : ""}"><div class="label">${l}</div><div class="value">${v}</div></div>`).join("");

    const alerts = db.items.filter(isLow);
    $("alerts").innerHTML = alerts.length
      ? alerts.map(i => `<div>⚠️ <b>${esc(i.name)}</b>: ${i.qty} ${esc(i.unit)} left (min ${i.min})</div>`).join("")
      : `<div class="empty">All stock levels are healthy.</div>`;

    const recent = db.sales.slice(-8).reverse();
    $("recentSales").innerHTML = recent.length ? `
      <table><tr><th>Date</th><th>Customer</th><th>Product</th><th>Qty</th><th>Total</th><th>Payment</th></tr>
      ${recent.map(s => `<tr><td>${esc(s.date)}</td><td>${esc(s.customer)}</td><td>${esc(prod(s.product)?.name)}</td>
        <td>${s.qty}</td><td>${money(s.qty * s.price)}</td>
        <td><span class="tag ${s.paid === "due" ? "due" : ""}">${s.paid === "due" ? "Due" : "Paid"}</span></td></tr>`).join("")}
      </table>` : `<div class="empty">No sales yet.</div>`;
  }

  function renderProduction() {
    $("prodProduct").innerHTML = products.map(p => `<option value="${p.id}">${esc(p.name)}</option>`).join("");
    if (!document.querySelector('#prodForm [name="date"]').value)
      document.querySelector('#prodForm [name="date"]').value = today();
    const list = db.batches.slice(-30).reverse();
    $("batchList").innerHTML = list.length ? `
      <table><tr><th>Date</th><th>Product</th><th>Produced</th><th>Rejected</th><th>Good</th><th>RO water used</th></tr>
      ${list.map(b => `<tr><td>${esc(b.date)}</td><td>${esc(prod(b.product)?.name)}</td><td>${b.qty}</td>
        <td>${b.rejected}</td><td>${b.qty - b.rejected}</td><td>${(b.qty - b.rejected) * prod(b.product).litres} L</td></tr>`).join("")}
      </table>` : `<div class="empty">No batches yet.</div>`;
  }
  $("prodForm").addEventListener("submit", e => {
    e.preventDefault();
    const f = new FormData(e.target);
    const p = prod(f.get("product"));
    const qty = Number(f.get("qty")), rejected = Number(f.get("rejected") || 0);
    const good = qty - rejected;
    if (good < 0) return msg($("prodMsg"), "Rejected cannot be more than produced.", false);
    const need = { [p.container]: qty, caps: qty, labels: qty, water: good * p.litres };
    const short = Object.entries(need).filter(([id, n]) => item(id).qty < n);
    if (short.length) return msg($("prodMsg"), "Not enough stock: " + short.map(([id]) => item(id).name).join(", "), false);

    move(p.container, -qty, "Batch " + p.name);
    move("caps", -qty, "Batch " + p.name);
    move("labels", -qty, "Batch " + p.name);
    move("water", -good * p.litres, "Batch " + p.name);
    move(p.fg, good, "Batch output");
    db.batches.push({ id: uid(), product: p.id, date: f.get("date"), qty, rejected });
    save(); e.target.reset(); $("prodProduct").value = p.id;
    msg($("prodMsg"), `Batch recorded: ${good} good units added to finished stock.`, true);
    render();
  });

  function renderInventory() {
    $("stockItem").innerHTML = db.items.map(i => `<option value="${i.id}">${esc(i.name)} (${esc(i.unit)})</option>`).join("");
    $("itemList").innerHTML = `
      <table><tr><th>Item</th><th>Stock</th><th>Unit</th><th>Minimum</th><th>Status</th></tr>
      ${db.items.map(i => `<tr><td>${esc(i.name)}</td><td><b>${i.qty}</b></td><td>${esc(i.unit)}</td><td>${i.min}</td>
        <td>${isLow(i) ? '<span class="tag low">Low</span>' : '<span class="tag">OK</span>'}</td></tr>`).join("")}
      </table>`;
  }
  $("stockForm").addEventListener("submit", e => {
    e.preventDefault();
    const f = new FormData(e.target);
    const delta = Number(f.get("qty"));
    const i = item(f.get("item"));
    if (!delta) return msg($("stockMsg"), "Enter a non-zero quantity.", false);
    if (i.qty + delta < 0) return msg($("stockMsg"), "Stock cannot go below zero.", false);
    move(i.id, delta, f.get("note") || "Manual adjustment");
    save(); e.target.reset();
    msg($("stockMsg"), `${i.name} updated to ${i.qty} ${i.unit}.`, true);
    render();
  });

  function renderSales() {
    $("saleProduct").innerHTML = products.map(p => `<option value="${p.id}" data-price="${p.price}">${esc(p.name)} – ${money(p.price)}</option>`).join("");
    if (!$("salePrice").value) $("salePrice").value = products[0].price;
    if (!document.querySelector('#saleForm [name="date"]').value)
      document.querySelector('#saleForm [name="date"]').value = today();
    const list = db.sales.slice().reverse();
    $("saleList").innerHTML = list.length ? `
      <table><tr><th>Date</th><th>Customer</th><th>Product</th><th>Qty</th><th>Price</th><th>Total</th><th>Payment</th><th></th></tr>
      ${list.map(s => `<tr><td>${esc(s.date)}</td><td>${esc(s.customer)}</td><td>${esc(prod(s.product)?.name)}</td>
        <td>${s.qty}</td><td>${money(s.price)}</td><td>${money(s.qty * s.price)}</td>
        <td><span class="tag ${s.paid === "due" ? "due" : ""}">${s.paid === "due" ? "Due" : "Paid"}</span></td>
        <td>${s.paid === "due" ? `<button class="small" data-settle="${s.id}">Mark paid</button>` : ""}</td></tr>`).join("")}
      </table>` : `<div class="empty">No sales yet.</div>`;
  }
  $("saleProduct").addEventListener("change", e => {
    $("salePrice").value = prod(e.target.value).price;
  });
  $("saleForm").addEventListener("submit", e => {
    e.preventDefault();
    const f = new FormData(e.target);
    const p = prod(f.get("product"));
    const qty = Number(f.get("qty"));
    if (item(p.fg).qty < qty) return msg($("saleMsg"), `Only ${item(p.fg).qty} units of ${p.name} in stock.`, false);
    move(p.fg, -qty, "Sale to " + f.get("customer"));
    db.sales.push({ id: uid(), customer: f.get("customer").trim(), product: p.id, qty,
      price: Number(f.get("price")), paid: f.get("paid"), date: f.get("date") });
    save(); e.target.reset(); $("salePrice").value = p.price;
    document.querySelector('#saleForm [name="date"]').value = today();
    msg($("saleMsg"), "Sale recorded.", true);
    render();
  });
  $("saleList").addEventListener("click", e => {
    const id = e.target.dataset.settle;
    if (!id) return;
    const s = db.sales.find(x => x.id === +id);
    if (s) { s.paid = "paid"; save(); render(); }
  });

  function renderExpenses() {
    if (!document.querySelector('#expForm [name="date"]').value)
      document.querySelector('#expForm [name="date"]').value = today();
    const list = db.expenses.slice().reverse();
    $("expList").innerHTML = list.length ? `
      <table><tr><th>Date</th><th>Category</th><th>Amount</th><th>Note</th><th></th></tr>
      ${list.map(x => `<tr><td>${esc(x.date)}</td><td>${esc(x.category)}</td><td>${money(x.amount)}</td>
        <td>${esc(x.note)}</td><td><button class="small danger" data-del="${x.id}">Delete</button></td></tr>`).join("")}
      </table>` : `<div class="empty">No expenses yet.</div>`;
  }
  $("expForm").addEventListener("submit", e => {
    e.preventDefault();
    const f = new FormData(e.target);
    db.expenses.push({ id: uid(), category: f.get("category"), amount: Number(f.get("amount")),
      date: f.get("date"), note: f.get("note") || "" });
    save(); e.target.reset();
    document.querySelector('#expForm [name="date"]').value = today();
    msg($("expMsg"), "Expense saved.", true);
    render();
  });
  $("expList").addEventListener("click", e => {
    const id = e.target.dataset.del;
    if (!id) return;
    db.expenses = db.expenses.filter(x => x.id !== +id);
    save(); render();
  });

  $("exportBtn").addEventListener("click", () => {
    const blob = new Blob([JSON.stringify(db, null, 2)], { type: "application/json" });
    const a = document.createElement("a");
    a.href = URL.createObjectURL(blob);
    a.download = "dharachal-backup-" + today() + ".json";
    document.body.appendChild(a); a.click(); a.remove();
  });
  $("importFile").addEventListener("change", e => {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = () => {
      try {
        const data = JSON.parse(reader.result);
        if (!Array.isArray(data.items)) throw new Error("bad file");
        db = data; save(); render();
        msg($("backupMsg"), "Backup restored.", true);
      } catch (err) { msg($("backupMsg"), "Could not read that file.", false); }
    };
    reader.readAsText(file);
  });

  function render() {
    const tab = document.querySelector("nav button.active").dataset.tab;
    if (tab === "dashboard") renderDashboar
