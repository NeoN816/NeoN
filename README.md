<!doctype html>
<html lang="uz">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>MyCompany — Ichki Intranet</title>
  <meta name="description" content="MyCompany ichki intranet sahifasi — xodimlar ro'yxati, hujjatlar va tezkor boshqaruv paneli. Demo frontend (localStorage) bilan." />
  <meta name="robots" content="index, follow" />
  <link rel="canonical" href="https://example.com/" />
  <!-- Open Graph -->
  <meta property="og:type" content="website" />
  <meta property="og:title" content="MyCompany — Ichki Intranet" />
  <meta property="og:description" content="Xodimlar ro'yxati, hujjatlar va ichki interfeys demo." />
  <meta property="og:url" content="https://example.com/" />
  <meta property="og:site_name" content="MyCompany Intranet" />
  <meta name="theme-color" content="#f8fafc" />
  <!-- JSON-LD (organization) -->
  <script type="application/ld+json">
  {
    "@context":"https://schema.org",
    "@type":"Organization",
    "name":"MyCompany",
    "url":"https://example.com",
    "logo":"https://example.com/logo.png",
    "sameAs":[]
  }
  </script>

  <!-- Google Font: Poppins -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

  <style>
    :root{
      --bg-1: #eef2ff;
      --bg-2: #fff7ed;
      --accent: #2563eb;
      --accent-2: #6d28d9;
      --muted: #6b7280;
      --card:#ffffff;
      --glass: rgba(255,255,255,0.55);
      --radius:14px;
      --maxw:1150px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family:"Poppins", Inter, system-ui, Arial, sans-serif;
      color:#0f172a;
      background: linear-gradient(160deg, rgba(38,70,255,0.06), rgba(109,40,217,0.03)) fixed,
                  radial-gradient(600px 400px at 10% 10%, rgba(99,102,241,0.08), transparent 20%),
                  radial-gradient(500px 300px at 90% 80%, rgba(255,199,95,0.06), transparent 20%),
                  #f6f9fc;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      padding:28px;
      display:flex;
      justify-content:center;
    }

    /* main container */
    .wrap{
      width:100%;
      max-width:var(--maxw);
      display:grid;
      grid-template-columns:280px 1fr;
      gap:22px;
      align-items:start;
    }

    /* SIDEBAR */
    .sidebar{
      position:sticky;
      top:28px;
      height:calc(100vh - 56px);
      background: linear-gradient(180deg, rgba(255,255,255,0.75), rgba(255,255,255,0.6));
      border-radius:var(--radius);
      padding:18px;
      box-shadow: 0 10px 30px rgba(8,15,50,0.06);
      backdrop-filter: blur(6px);
      overflow:auto;
      border: 1px solid rgba(255,255,255,0.6);
    }
    .brand{
      display:flex;gap:8px;align-items:center;margin-bottom:12px;
      font-weight:700;color:var(--accent-2);font-size:18px;
    }
    .brand .logoCircle{
      width:36px;height:36px;border-radius:10px;
      background: linear-gradient(135deg,#2563eb,#6d28d9);
      display:inline-flex;align-items:center;justify-content:center;color:white;font-weight:700;
      box-shadow: 0 6px 18px rgba(37,99,235,0.12);
    }

    .nav{display:flex; flex-direction:column; gap:8px; margin-top:8px}
    .nav button{
      display:flex;align-items:center; gap:10px; padding:10px; border-radius:10px;
      border:0; background:transparent; color:#0f172a; cursor:pointer; font-weight:600;
      transition:all .18s ease;
    }
    .nav button:hover{ transform:translateX(6px); color:var(--accent-2) }
    .nav button.active{
      background: linear-gradient(90deg, rgba(37,99,235,0.08), rgba(109,40,217,0.03));
      box-shadow: inset 0 0 0 1px rgba(37,99,235,0.06);
      color:var(--accent-2);
    }

    .quick{
      margin-top:14px; display:flex; gap:8px; flex-wrap:wrap;
    }
    .btn{
      background:linear-gradient(90deg,var(--accent),var(--accent-2));
      color:white;border:0;padding:8px 12px;border-radius:10px;cursor:pointer;font-weight:600;
      box-shadow: 0 8px 22px rgba(37,99,235,0.12);
    }
    .btn.secondary{
      background:transparent;border:1px solid rgba(15,23,42,0.06);color:var(--accent-2);
      box-shadow:none;
    }
    .muted{color:var(--muted);font-size:13px;margin-top:12px;display:block}

    /* MAIN */
    .main{
      min-height:70vh;
    }
    .topbar{
      display:flex;justify-content:space-between;align-items:center;margin-bottom:18px;gap:12px;
    }
    .search{
      flex:1; display:flex; gap:8px; align-items:center;
      background: linear-gradient(180deg, rgba(255,255,255,0.9), rgba(255,255,255,0.8));
      padding:10px;border-radius:12px;border:1px solid rgba(10,20,60,0.03);
      box-shadow: 0 8px 20px rgba(8,15,50,0.04);
    }
    .search input{border:0;outline:0;font-size:15px;width:100%;background:transparent}

    /* cards */
    .card{
      background: linear-gradient(180deg, rgba(255,255,255,0.86), rgba(255,255,255,0.72));
      border-radius:14px;padding:16px;border:1px solid rgba(10,20,60,0.03);
      box-shadow: 0 12px 40px rgba(10,14,30,0.05);
      transition:transform .18s ease, box-shadow .18s ease;
    }
    .card:hover{ transform:translateY(-6px); box-shadow: 0 20px 60px rgba(10,14,30,0.07) }

    .grid{display:grid; grid-template-columns:repeat(3,1fr); gap:14px; align-items:start}
    .large{grid-column:span 2}

    h2,h3{margin:0 0 10px 0;font-weight:700}
    p.muted{color:var(--muted); margin:0}

    /* stats */
    .stat{
      display:flex; justify-content:space-between; gap:12px; align-items:center;
    }
    .stat .num{font-size:22px;font-weight:800;color:var(--accent-2)}
    .badge{
      display:inline-flex; align-items:center; gap:8px; padding:6px 10px; border-radius:999px;
      background: linear-gradient(90deg,#e6eefc,#f8f6ff);
      color:var(--accent-2); font-weight:700; font-size:13px;
      box-shadow: 0 6px 18px rgba(37,99,235,0.06);
    }

    table{width:100%; border-collapse:collapse; font-size:14px}
    th,td{padding:12px 10px; text-align:left; border-bottom:1px solid rgba(10,20,60,0.04)}
    th{color:var(--muted); font-weight:700; font-size:13px}

    .actionsRow{display:flex; gap:8px; justify-content:flex-end}

    /* modal with blur */
    .modal-back{
      position:fixed; inset:0; display:none; align-items:center; justify-content:center;
      background: linear-gradient(rgba(8,12,30,0.35), rgba(8,12,30,0.35));
      backdrop-filter: blur(6px) saturate(1.05);
      z-index:60;
      padding:20px;
    }
    .modal{
      width:580px; max-width:96%; padding:18px; border-radius:14px;
    }

    /* footer small */
    footer.small{
      margin-top:18px; text-align:center; color:var(--muted); font-size:13px;
    }

    /* responsive */
    @media (max-width:980px){
      .wrap{grid-template-columns:1fr; padding-bottom:30px}
      .grid{grid-template-columns:1fr}
      .large{grid-column:span 1}
      .sidebar{position:relative;height:auto;top:0}
    }
  </style>
</head>
<body>
  <div class="wrap" role="application">
    <aside class="sidebar" aria-label="Sidebar">
      <div class="brand">
        <div class="logoCircle">M</div>
        <div>MyCompany <small style="display:block;font-weight:500;color:var(--muted);font-size:12px">Ichki Intranet</small></div>
      </div>

      <nav class="nav" role="navigation" aria-label="Asosiy menyu">
        <button class="nav-btn active" data-view="dashboard">🏠 Dashboard</button>
        <button class="nav-btn" data-view="employees">👥 Xodimlar</button>
        <button class="nav-btn" data-view="docs">📁 Hujjatlar</button>
        <button class="nav-btn" data-view="calendar">📅 Taqvim</button>
        <button class="nav-btn" data-view="settings">⚙ Sozlamalar</button>
      </nav>

      <div class="quick">
        <button class="btn" id="newEmployeeBtn">+ Yangi xodim</button>
        <button class="btn secondary" id="uploadDoc">Hujjat yuklash</button>
      </div>

      <div class="muted">Siz tizimga kirdingiz: <strong id="userName">Admin</strong></div>
    </aside>

    <main class="main" aria-live="polite">
      <div class="topbar">
        <div style="display:flex; gap:12px; align-items:center; flex:1">
          <div class="search card" style="flex:1">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" style="opacity:.6"><path d="M21 21l-4.35-4.35" stroke="#000" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/><circle cx="11" cy="11" r="6" stroke="#000" stroke-width="1.6"/></svg>
            <input type="search" id="globalSearch" placeholder="Nom, bo'lim yoki hujjat bo'yicha izlash..." aria-label="Global search" />
          </div>
        </div>

        <div style="display:flex; gap:12px; align-items:center">
          <div class="muted" id="todayDate"></div>
          <div style="display:flex; gap:8px; align-items:center">
            <img src="" alt="avatar" id="avatar" style="width:44px;height:44px;border-radius:10px;background:linear-gradient(135deg,#fff,#eef2ff);box-shadow:0 6px 18px rgba(37,99,235,0.06)">
          </div>
        </div>
      </div>

      <!-- VIEWS -->
      <section id="view-dashboard" class="view">
        <div class="grid">
          <div class="card">
            <div style="display:flex;justify-content:space-between;align-items:center">
              <div>
                <h3>Tezkor ko‘rsatkichlar</h3>
                <p class="muted">Xodimlar va hujjatlar — real vaqt demo</p>
              </div>
              <div class="badge">Online</div>
            </div>

            <div style="display:flex; gap:12px; margin-top:14px;">
              <div style="flex:1; padding:12px; border-radius:12px; background: linear-gradient(90deg,#ffffff,#fbfdff); box-shadow: inset 0 1px 0 rgba(255,255,255,0.6)">
                <div class="muted">Xodimlar</div>
                <div class="num" id="statEmployees">0</div>
              </div>
              <div style="flex:1; padding:12px; border-radius:12px; background: linear-gradient(90deg,#fff9f6,#fff);">
                <div class="muted">Hujjatlar</div>
                <div class="num" id="statDocs">0</div>
              </div>
            </div>
          </div>

          <div class="card large">
            <h3>Oxirgi yangiliklar</h3>
            <ul id="newsList" style="margin-top:12px; padding-left:18px; color:var(--muted)">
              <li>Hozircha yangiliklar yo'q — demo rejim.</li>
            </ul>
          </div>

          <div class="card">
            <h3>Tez ishlar</h3>
            <div style="display:flex;gap:8px;margin-top:12px">
              <button class="btn" id="goEmployees">Xodimlar ro'yxati</button>
              <button class="btn secondary" id="goDocs" style="color:var(--accent-2)">Hujjatlar</button>
            </div>
          </div>
        </div>
      </section>

      <section id="view-employees" class="view" style="display:none; margin-top:8px">
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px">
          <h2>Xodimlar</h2>
          <div style="display:flex; gap:8px; align-items:center">
            <input id="filterDept" placeholder="Bo'lim bo'yicha filtrlash" style="padding:10px;border-radius:10px;border:1px solid rgba(10,20,60,0.04)" />
            <button class="btn" id="addEmployee">+ Qo'shish</button>
          </div>
        </div>

        <div class="card">
          <table aria-label="Xodimlar jadvali">
            <thead>
              <tr><th>Ism Familiya</th><th>Bo'lim</th><th>Lavozim</th><th>Kontakt</th><th style="text-align:right">Amal</th></tr>
            </thead>
            <tbody id="employeesTable"></tbody>
          </table>
        </div>
      </section>

      <section id="view-docs" class="view" style="display:none; margin-top:8px">
        <h2>Hujjatlar</h2>
        <div class="card">
          <table>
            <thead><tr><th>Nom</th><th>Tur</th><th>Yuklagan</th><th>Hajm</th><th style="text-align:right">Amal</th></tr></thead>
            <tbody id="docsTable"></tbody>
          </table>
        </div>
      </section>

      <section id="view-calendar" class="view" style="display:none; margin-top:8px">
        <h2>Taqvim</h2>
        <div class="card">
          <p class="muted">Taqvim integratsiyasi demo — backend bo‘lsa Google Calendar bilan bog'lanadi.</p>
        </div>
      </section>

      <section id="view-settings" class="view" style="display:none; margin-top:8px">
        <h2>Sozlamalar</h2>
        <div class="card">
          <label style="display:block;font-weight:600">Sayt nomi:
            <input id="siteName" value="MyCompany — Ichki Sahifa" style="width:100%;padding:10px;border-radius:10px;margin-top:8px;border:1px solid rgba(10,20,60,0.04)" />
          </label>
          <div style="margin-top:12px">
            <button class="btn" id="saveSettings">Saqlash</button>
          </div>
        </div>
      </section>

      <footer class="small">© <span id="year"></span> MyCompany — Ichki foydalanish uchun demo</footer>
    </main>
  </div>

  <!-- modal -->
  <div class="modal-back" id="modalBack" aria-hidden="true">
    <div class="modal card" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
      <h3 id="modalTitle">Yangi xodim qo'shish</h3>
      <div style="display:grid; gap:10px; margin-top:8px">
        <input id="inpName" placeholder="Ism Familiya" style="padding:10px;border-radius:10px;border:1px solid rgba(10,20,60,0.04)"/>
        <input id="inpDept" placeholder="Bo'lim" style="padding:10px;border-radius:10px;border:1px solid rgba(10,20,60,0.04)"/>
        <input id="inpRole" placeholder="Lavozim" style="padding:10px;border-radius:10px;border:1px solid rgba(10,20,60,0.04)"/>
        <input id="inpContact" placeholder="Email yoki telefon" style="padding:10px;border-radius:10px;border:1px solid rgba(10,20,60,0.04)"/>
        <div style="display:flex; gap:8px; justify-content:flex-end; margin-top:6px">
          <button onclick="closeModal()" style="padding:10px 12px;border-radius:10px;border:0;background:#f3f4f6;cursor:pointer">Bekor</button>
          <button class="btn" id="saveEmployeeBtn">Saqlash</button>
        </div>
      </div>
    </div>
  </div>

<script>
/* Demo ma'lumotlar va frontend mantiq (localStorage) */
const DEFAULT_EMPLOYEES = [
  {id:1,name:"Ali Vahobov", dept:"IT", role:"Frontend", contact:"ali@example.uz"},
  {id:2,name:"Madina Juraeva", dept:"HR", role:"HR Manager", contact:"madina@example.uz"},
  {id:3,name:"Karim Islomov", dept:"Moliyaviy", role:"Buxgalter", contact:"karim@example.uz"}
];
const DEFAULT_DOCS = [
  {id:1,title:"Qoidalar.pdf", type:"Politika", uploader:"Admin", size:"120KB"},
  {id:2,title:"Ish_jadvali.xlsx", type:"Jadval", uploader:"Madina", size:"42KB"}
];

let employees = JSON.parse(localStorage.getItem('demo_employees') || 'null') || DEFAULT_EMPLOYEES;
let docs = JSON.parse(localStorage.getItem('demo_docs') || 'null') || DEFAULT_DOCS;

const views = document.querySelectorAll('.view');
const navBtns = document.querySelectorAll('.nav-btn');
const employeesTable = document.getElementById('employeesTable');
const docsTable = document.getElementById('docsTable');
const statEmployees = document.getElementById('statEmployees');
const statDocs = document.getElementById('statDocs');
const globalSearch = document.getElementById('globalSearch');
const modalBack = document.getElementById('modalBack');

function renderStats(){
  statEmployees.textContent = employees.length;
  statDocs.textContent = docs.length;
}
function renderEmployees(filter){
  employeesTable.innerHTML = '';
  const list = employees.filter(e => {
    if(!filter) return true;
    const q = filter.toLowerCase();
    return e.name.toLowerCase().includes(q) || e.dept.toLowerCase().includes(q) || e.role.toLowerCase().includes(q);
  });
  if(list.length === 0){
    employeesTable.innerHTML = '<tr><td colspan="5" class="muted">Xodimlar topilmadi</td></tr>';
    return;
  }
  for(const e of list){
    const tr = document.createElement('tr');
    tr.innerHTML = `<td>${e.name}</td><td>${e.dept}</td><td>${e.role}</td><td class="muted">${e.contact}</td>
      <td style="text-align:right">
        <button style="margin-right:8px;background:transparent;border:0;cursor:pointer;color:var(--accent-2)" onclick="editEmployee(${e.id})">Tahrirlash</button>
        <button onclick="deleteEmployee(${e.id})" style="background:#fee2e2;border:0;padding:6px;border-radius:8px;cursor:pointer">O'chirish</button>
      </td>`;
    employeesTable.appendChild(tr);
  }
}
function renderDocs(){
  docsTable.innerHTML = '';
  if(docs.length === 0){
    docsTable.innerHTML = '<tr><td colspan="5" class="muted">Hujjatlar yo‘q</td></tr>';
    return;
  }
  for(const d of docs){
    const tr = document.createElement('tr');
    tr.innerHTML = `<td>${d.title}</td><td class="muted">${d.type}</td><td>${d.uploader}</td><td>${d.size}</td>
      <td style="text-align:right"><button onclick="downloadDoc(${d.id})" style="background:transparent;border:0;cursor:pointer;color:var(--accent-2)">Yuklab olish</button></td>`;
    docsTable.appendChild(tr);
  }
}

/* nav */
navBtns.forEach(b=>{
  b.addEventListener('click', ()=> {
    navBtns.forEach(x=>x.classList.remove('active'));
    b.classList.add('active');
    const view = b.dataset.view;
    showView(view);
  });
});
function showView(name){
  views.forEach(v=>v.style.display='none');
  const el = document.getElementById('view-' + name);
  if(el) el.style.display = '';
}

/* modal controls */
document.getElementById('newEmployeeBtn').addEventListener('click', openModal);
document.getElementById('addEmployee').addEventListener('click', openModal);
function openModal(){
  modalBack.style.display = 'flex';
  document.getElementById('inpName').value = '';
  document.getElementById('inpDept').value = '';
  document.getElementById('inpRole').value = '';
  document.getElementById('inpContact').value = '';
  modalBack.setAttribute('aria-hidden','false');
}
function closeModal(){
  modalBack.style.display = 'none';
  modalBack.setAttribute('aria-hidden','true');
}

/* save employee */
document.getElementById('saveEmployeeBtn').addEventListener('click', ()=>{
  const name = document.getElementById('inpName').value.trim();
  const dept = document.getElementById('inpDept').value.trim() || 'Boshqa';
  const role = document.getElementById('inpRole').value.trim() || 'Xodim';
  const contact = document.getElementById('inpContact').value.trim() || '-';
  if(!name){ alert('Iltimos, ism kiriting'); return; }
  const id = employees.length ? Math.max(...employees.map(e=>e.id))+1 : 1;
  employees.push({id,name,dept,role,contact});
  saveState();
  renderEmployees();
  renderStats();
  closeModal();
});

/* edit/delete */
window.editEmployee = function(id){
  const e = employees.find(x=>x.id===id);
  if(!e) return;
  openModal();
  document.getElementById('inpName').value = e.name;
  document.getElementById('inpDept').value = e.dept;
  document.getElementById('inpRole').value = e.role;
  document.getElementById('inpContact').value = e.contact;
  // replace save handler temporarily
  const saveBtn = document.getElementById('saveEmployeeBtn');
  const old = saveBtn.onclick;
  saveBtn.onclick = function(){
    e.name = document.getElementById('inpName').value.trim() || e.name;
    e.dept = document.getElementById('inpDept').value.trim() || e.dept;
    e.role = document.getElementById('inpRole').value.trim() || e.role;
    e.contact = document.getElementById('inpContact').value.trim() || e.contact;
    saveState();
    renderEmployees();
    closeModal();
    saveBtn.onclick = old;
  };
};
window.deleteEmployee = function(id){
  if(!confirm('Oʻchirilsinmi?')) return;
  employees = employees.filter(x=>x.id!==id);
  saveState();
  renderEmployees();
  renderStats();
}

/* docs */
document.getElementById('uploadDoc').addEventListener('click', ()=>{
  const title = prompt('Hujjat nomi kiriting (masalan: Narxlar.pdf)');
  if(!title) return;
  const id = docs.length ? Math.max(...docs.map(d=>d.id))+1 : 1;
  docs.push({id,title,type:'Umumiy',uploader:'Admin',size: Math.floor(Math.random()*200)+10 + 'KB'});
  saveState();
  renderDocs();
  renderStats();
});
window.downloadDoc = function(id){
  const d = docs.find(x=>x.id===id);
  alert('Hujjatni yuklab olish: ' + (d ? d.title : 'noma\'lum'));
}

/* search */
globalSearch.addEventListener('input', e=>{
  const q = e.target.value.trim().toLowerCase();
  if(!q){ renderEmployees(); renderDocs(); return; }
  renderEmployees(q);
  renderDocs();
});

/* small helpers */
function saveState(){
  localStorage.setItem('demo_employees', JSON.stringify(employees));
  localStorage.setItem('demo_docs', JSON.stringify(docs));
}
function init(){
  renderStats();
  renderEmployees();
  renderDocs();
  // default view
  showView('dashboard');

  document.getElementById('goEmployees').addEventListener('click', ()=> {
    document.querySelector('.nav-btn[data-view="employees"]').click();
  });
  document.getElementById('goDocs').addEventListener('click', ()=> {
    document.querySelector('.nav-btn[data-view="docs"]').click();
  });

  // filter by dept input
  document.getElementById('filterDept').addEventListener('input', e=>{
    renderEmployees(e.target.value);
  });

  // settings save
  document.getElementById('saveSettings').addEventListener('click', ()=> {
    const v = document.getElementById('siteName').value.trim();
    if(v) document.querySelector('.brand').childNodes[1].textContent = v;
    alert('Sozlamalar saqlandi (local demo).');
  });

  // keyboard shortcut: Ctrl/Cmd + N = yangi xodim
  window.addEventListener('keydown', e=>{
    if((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'n'){
      openModal();
      e.preventDefault();
    }
  });

  // populate some UI bits
  document.getElementById('year').textContent = new Date().getFullYear();
  document.getElementById('todayDate').textContent = new Date().toLocaleDateString('uz-UZ', {weekday:'short', year:'numeric', month:'short', day:'numeric'});
}

init();

</script>
</body>
</html>
