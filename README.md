# garageflow
GarageFlow — Vehicle Restoration &amp; Parts Management



<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>GarageFlow - Restoration Manager</title>
<style>
:root {
  --bg:#f3f5f7; --panel:#fff; --ink:#202b38;
  --muted:#748091; --accent:#176b55;
  --line:#e3e8ed; --orange:#e69a43;
  --red:#c84c4c; --green:#25845c;
}
* {box-sizing:border-box}
body {
  margin:0; background:var(--bg); color:var(--ink);
  font-family:Arial,sans-serif;
}
header {
  background:#172b32; color:white; padding:22px;
}
header h1 {margin:0;font-size:25px}
header p {color:#bdcbd0;margin:7px 0 0}
main {max-width:1100px;margin:auto;padding:20px}
button {
  border:0;border-radius:7px;padding:10px 14px;
  cursor:pointer;font-weight:600;background:var(--accent);
  color:white;margin:3px;
}
button.secondary {background:#e9eef0;color:var(--ink)}
button.danger {background:var(--red)}
button.warning {background:#a96822}
button:disabled {opacity:.4;cursor:not-allowed}
input,select,textarea {
  width:100%;padding:11px;border:1px solid var(--line);
  border-radius:7px;margin:5px 0 12px;
  font:inherit;background:white;color:var(--ink);
}
label {font-size:13px;font-weight:600}
.card {
  background:var(--panel);border:1px solid var(--line);
  border-radius:11px;padding:17px;margin:12px 0;
}
.grid {
  display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));
  gap:12px;
}
.stat {background:#edf4f1;padding:15px;border-radius:9px}
.stat strong {display:block;font-size:25px;margin-top:7px}
.muted {color:var(--muted);font-size:13px}
.tag {
  display:inline-block;background:#edf2f3;
  padding:5px 9px;border-radius:20px;font-size:12px;
}
.good {color:var(--green);font-weight:bold}
.pending {color:#a96822;font-weight:bold}
.part {border-top:1px solid var(--line);padding:14px 0}
.part:first-child {border:0}
.part h3 {margin:3px 0 8px}
.bar {height:9px;background:#e8ecee;border-radius:10px;overflow:hidden}
.bar div {height:100%;background:var(--green)}
.vendor {
  background:#f5f7f8;padding:9px;border-radius:7px;
  margin:5px 0;font-size:13px;
}
.vendor.best {border:1px solid var(--green)}
.actions {display:flex;flex-wrap:wrap;gap:4px}
.hidden {display:none!important}
.empty {text-align:center;padding:35px;color:var(--muted)}
footer {text-align:center;padding:20px;color:var(--muted);font-size:12px}
</style>
</head>
<body>

<header>
  <h1>🔧 GarageFlow</h1>
  <p>Vehicle Restoration & Parts Management</p>
</header>

<main>
  <div class="actions">
    <button onclick="addVehicle()">+ Add Vehicle</button>
    <button class="secondary" onclick="exportData()">↓ Backup Data</button>
    <button class="secondary" onclick="document.getElementById('importFile').click()">↑ Restore Backup</button>
    <input id="importFile" class="hidden" type="file"
      accept=".json,application/json" onchange="importData(event)">
  </div>

  <div id="dashboard"></div>
  <div id="workspace"></div>
</main>

<footer>
  GarageFlow • Vehicle Restoration Tracker
  <br>Data is stored locally in this browser.
</footer>

<script>
const KEY = "garageflow_projects_v1";
let vehicles = load();
let selected = null;

function load() {
  try { return JSON.parse(localStorage.getItem(KEY)) || []; }
  catch(e) { return []; }
}

function save() {
  localStorage.setItem(KEY,JSON.stringify(vehicles));
  render();
}

function id() {
  return Date.now().toString(36)+Math.random().toString(36).slice(2,7);
}

function esc(value) {
  return String(value ?? "").replace(/[&<>"']/g,c=>({
    "&":"&amp;","<":"&lt;",">":"&gt;",
    '"':"&quot;","'":"&#39;"
  }[c]));
}

function money(n) {
  return new Intl.NumberFormat("en-US",{
    style:"currency",currency:"USD"
  }).format(Number(n)||0);
}

function totals(v) {
  const parts=v.parts||[];
  return {
    count:parts.length,
    received:parts.filter(p=>p.received).length,
    installed:parts.filter(p=>p.installed).length,
    spent:parts.reduce((sum,p)=>sum+(Number(p.actual)||0),0)
  };
}

function progress(v) {
  const t=totals(v);
  return t.count ? Math.round(t.installed/t.count*100) : 0;
}

function addVehicle() {
  const year=prompt("Vehicle year:");
  if(!year) return;
  const make=prompt("Vehicle make:")||"";
  const model=prompt("Vehicle model:")||"";
  const vin=prompt("VIN (optional):")||"";
  const notes=prompt("Project notes (optional):")||"";

  vehicles.push({
    id:id(),year,make,model,vin,notes,
    stage:"Restoration",
    parts:[],
    created:new Date().toISOString()
  });
  save();
}

function deleteVehicle(vehicleId) {
  const v=vehicles.find(x=>x.id===vehicleId);
  if(!v) return;
  if(!confirm("Permanently delete "+v.year+" "+v.make+" "+v.model+
    " and all its parts and vendor records? This cannot be undone.")) return;

  vehicles=vehicles.filter(x=>x.id!==vehicleId);
  selected=null;
  save();
}

function editVehicle() {
  const v=current();
  if(!v) return;
  v.year=prompt("Year:",v.year)||v.year;
  v.make=prompt("Make:",v.make)||v.make;
  v.model=prompt("Model:",v.model)||v.model;
  v.vin=prompt("VIN:",v.vin)||v.vin;
  v.notes=prompt("Project notes:",v.notes)||v.notes;
  save();
}

function current() {
  return vehicles.find(v=>v.id===selected);
}

function addPart() {
  const v=current();
  if(!v) return;

  const name=prompt("Part name:");
  if(!name) return;
  const category=prompt("Category (Engine, Brakes, Body, Electrical, Interior, etc.):")||"Other";
  const qty=Math.max(1,Number(prompt("Quantity needed:","1"))||1);
  const notes=prompt("Part number / specifications / notes:")||"";

  v.parts.push({
    id:id(),name,category,qty,notes,
    received:false,installed:false,
    vendors:[],actual:0,selectedVendor:""
  });
  save();
}

function editPart(partId) {
  const v=current();
  const p=v.parts.find(x=>x.id===partId);
  if(!p) return;
  p.name=prompt("Part name:",p.name)||p.name;
  p.category=prompt("Category:",p.category)||p.category;
  p.qty=Math.max(1,Number(prompt("Quantity:",p.qty))||p.qty);
  p.notes=prompt("Part number / notes:",p.notes)||p.notes;
  save();
}

function deletePart(partId) {
  const v=current();
  if(!confirm("Delete this part and all vendor quotations?")) return;
  v.parts=v.parts.filter(p=>p.id!==partId);
  save();
}

function addVendor(partId) {
  const p=current().parts.find(x=>x.id===partId);
  const name=prompt("Vendor / supplier name:");
  if(!name) return;
  const price=Number(prompt("Unit price (USD):","0"));
  if(!Number.isFinite(price)||price<0) {
    alert("Enter a valid price.");return;
  }
  const shipping=Number(prompt("Shipping cost (USD):","0"));
  if(!Number.isFinite(shipping)||shipping<0) {
    alert("Enter valid shipping.");return;
  }
  const url=prompt("Product URL (optional):")||"";
  p.vendors.push({
    id:id(),name,price,shipping,url
  });
  save();
}

function removeVendor(partId,vendorId) {
  const p=current().parts.find(x=>x.id===partId);
  if(!confirm("Remove this vendor quotation?")) return;
  p.vendors=p.vendors.filter(x=>x.id!==vendorId);
  if(p.selectedVendor===vendorId) {
    p.selectedVendor="";
    p.actual=0;
  }
  save();
}

function selectVendor(partId,vendorId) {
  const p=current().parts.find(x=>x.id===partId);
  const vendor=p.vendors.find(x=>x.id===vendorId);
  if(!vendor) return;
  p.selectedVendor=vendorId;
  p.actual=(vendor.price*Number(p.qty))+vendor.shipping;
  save();
}

function toggleReceived(partId,checked) {
  const p=current().parts.find(x=>x.id===partId);
  p.received=checked;
  if(!checked) p.installed=false;
  save();
}

function toggleInstalled(partId,checked) {
  const p=current().parts.find(x=>x.id===partId);
  if(checked&&!p.received) {
    alert("Mark this part as received before installing it.");
    return;
  }
  p.installed=checked;
  save();
}

function readyForSale() {
  const v=current();
  if(!v||!v.parts.length) {
    alert("Add parts before completing the project.");
    return;
  }
  if(!v.parts.every(p=>p.installed)) {
    alert("All parts must be installed before marking ready for sale.");
    return;
  }
  if(confirm("Mark this vehicle as READY FOR SALE?")) {
    v.stage="Ready for Sale";
    save();
  }
}

function reopenProject() {
  const v=current();
  if(confirm("Move this vehicle back to restoration status?")) {
    v.stage="Restoration";
    save();
  }
}

function exportData() {
  const blob=new Blob([JSON.stringify(vehicles,null,2)],{
    type:"application/json"
  });
  const url=URL.createObjectURL(blob);
  const a=document.createElement("a");
  a.href=url;a.download="garageflow-backup.json";a.click();
  URL.revokeObjectURL(url);
}

function importData(event) {
  const file=event.target.files[0];
  if(!file)return;
  const reader=new FileReader();
  reader.onload=()=>{
    try {
      const data=JSON.parse(reader.result);
      if(!Array.isArray(data)||!data.every(v=>
        v&&typeof v.id==="string"&&Array.isArray(v.parts))) {
        throw new Error("Invalid backup format");
      }
      if(confirm("Replace all current projects with this backup?")) {
        vehicles=data;selected=null;save();
      }
    } catch(e) {alert("Could not import this backup.");}
    event.target.value="";
  };
  reader.readAsText(file);
}

function render() {
  const d=document.getElementById("dashboard");
  const w=document.getElementById("workspace");
  const ready=vehicles.filter(v=>v.stage==="Ready for Sale").length;
  const active=vehicles.length-ready;

  d.innerHTML=`
    <div class="grid">
      <div class="stat">Total vehicles<strong>${vehicles.length}</strong></div>
      <div class="stat">Active projects<strong>${active}</strong></div>
      <div class="stat">Ready for sale<strong>${ready}</strong></div>
    </div>
    <h2>My Restoration Projects</h2>
  `;

  if(!vehicles.length) {
    d.innerHTML+=`<div class="card empty">
      <h3>Your garage is empty</h3>
      Add your first vehicle to start tracking its restoration.
    </div>`;
  }

  d.innerHTML+=vehicles.map(v=>{
    const t=totals(v);
    return `
      <div class="card">
        <div class="actions" style="justify-content:space-between">
          <div>
            <h3>${esc(v.year)} ${esc(v.make)} ${esc(v.model)}</h3>
            <span class="tag">${esc(v.stage)}</span>
          </div>
          <button onclick="openVehicle('${v.id}')">Open Project</button>
        </div>
        <p class="muted">${esc(v.vin||"No VIN recorded")}</p>
        <div class="bar"><div style="width:${progress(v)}%"></div></div>
        <p class="muted">${progress(v)}% installed • ${t.installed}/${t.count} parts</p>
      </div>
    `;
  }).join("");

  const v=current();
  if(!v) {
    w.innerHTML="";
    return;
  }
  renderVehicle(v);
}

function openVehicle(vehicleId) {
  selected=vehicleId;
  render();
  document.getElementById("workspace").scrollIntoView({behavior:"smooth"});
}

function renderVehicle(v) {
  const t=totals(v);
  const remaining=t.count-t.installed;
  const parts=v.parts||[];

  document.getElementById("workspace").innerHTML=`
    <div class="card">
      <div class="actions">
        <button class="secondary" onclick="selected=null;render()">← Projects</button>
        <button class="secondary" onclick="editVehicle()">Edit Vehicle</button>
        <button class="danger" onclick="deleteVehicle('${v.id}')">Delete Vehicle</button>
      </div>
      <h2>${esc(v.year)} ${esc(v.make)} ${esc(v.model)}</h2>
      <p class="muted">VIN: ${esc(v.vin||"Not provided")}</p>
      <p>${esc(v.notes||"No project notes")}</p>
      <span class="tag">${esc(v.stage)}</span>

      <div class="grid" style="margin-top:15px">
        <div class="stat">Parts needed<strong>${t.count}</strong></div>
        <div class="stat">Received<strong>${t.received}</strong></div>
        <div class="stat">Installed<strong>${t.installed}</strong></div>
        <div class="stat">Remaining<strong>${remaining}</strong></div>
      </div>

      <h3>Installation progress: ${progress(v)}%</h3>
      <div class="bar"><div style="width:${progress(v)}%"></div></div>
      <p class="muted">Recorded purchase costs: ${money(t.spent)}</p>

      <div class="actions">
        ${v.stage!=="Ready for Sale"
          ? `<button onclick="readyForSale()"
             ${!parts.length||remaining>0?"disabled":""}>
             ✓ Mark Ready for Sale</button>`
          : `<button class="warning" onclick="reopenProject()">Reopen Project</button>`
        }
      </div>
      ${v.stage==="Ready for Sale"
        ? `<p class="good">✓ All parts installed. Vehicle is ready for sale.</p>`
        : ""}
    </div>

    <div class="card">
      <div class="actions" style="justify-content:space-between">
        <h2>Parts Checklist</h2>
        <button onclick="addPart()">+ Add Part</button>
      </div>
      ${parts.length?parts.map(p=>renderPart(p)).join("")
        : `<div class="empty">No parts added yet. Start your checklist.</div>`}
    </div>
  `;
}

function renderPart(p) {
  const quotes=[...(p.vendors||[])].sort((a,b)=>
    (a.price*p.qty+a.shipping)-(b.price*p.qty+b.shipping));
  const best=quotes[0];
  const selected=quotes.find(x=>x.id===p.selectedVendor);

  return `
    <div class="part">
      <div class="actions" style="justify-content:space-between">
        <div>
          <h3>${esc(p.name)}</h3>
          <span class="tag">${esc(p.category)}</span>
          <span class="tag">Qty: ${p.qty}</span>
          ${p.installed?'<span class="good">INSTALLED</span>':""}
        </div>
        <div class="actions">
          <button class="secondary" onclick="editPart('${p.id}')">Edit</button>
          <button class="danger" onclick="deletePart('${p.id}')">Delete</button>
        </div>
      </div>

      <p class="muted">${esc(p.notes||"No specifications recorded")}</p>

      <div class="grid">
        <label>
          <input style="width:auto" type="checkbox"
            ${p.received?"checked":""}
            onchange="toggleReceived('${p.id}',this.checked)">
          Part received
        </label>
        <label>
          <input style="width:auto" type="checkbox"
            ${p.installed?"checked":""}
            ${!p.received?"disabled":""}
            onchange="toggleInstalled('${p.id}',this.checked)">
          Part installed
        </label>
      </div>

      <h4>Vendor Price Comparison</h4>
      ${quotes.length?quotes.map(q=>`
        <div class="vendor ${best.id===q.id?"best":""}">
          <strong>${esc(q.name)}</strong>
          ${best.id===q.id?'<span class="good"> • Lowest quote</span>':""}
          <br>Unit price: ${money(q.price)}
          <br>Shipping: ${money(q.shipping)}
          <br>Quantity: ${p.qty}
          <br><strong>Total: ${money(q.price*p.qty+q.shipping)}</strong>
          ${q.url?`<br><a href="${esc(q.url)}" target="_blank" rel="noopener noreferrer">Visit vendor</a>`:""}
          <br>
          <button class="secondary" onclick="selectVendor('${p.id}','${q.id}')">
            ${p.selectedVendor===q.id?"✓ Selected":"Select Vendor"}
          </button>
          <button class="danger" onclick="removeVendor('${p.id}','${q.id}')">Remove</button>
        </div>
      `).join(""):`<p class="muted">No vendor quotes recorded.</p>`}

      <button class="secondary" onclick="addVendor('${p.id}')">+ Add Vendor Quote</button>

      ${selected?`
        <p class="good">Selected supplier: ${esc(selected.name)}</p>
        <p>Recorded purchase total: <strong>${money(p.actual)}</strong></p>
      `:""}
    </div>
  `;
}

render();
</script>
</body>
</html>