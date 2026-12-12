# van-wyk-built-it
Construction
from pathlib import Path

html = r'''<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#172b3a">
<title>MICCOBUILD | Construction Management</title>
<style>
:root{--navy:#172b3a;--navy2:#203d50;--green:#2f9b78;--bg:#f3f6f8;--text:#1c2933;--muted:#687985;--line:#e2e9ed;--white:#fff;--red:#c84c4c;--amber:#bd8428}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font:15px/1.45 Inter,Segoe UI,Arial,sans-serif}
button,input,select,textarea{font:inherit}button{cursor:pointer}.app{min-height:100vh}.sidebar{position:fixed;inset:0 auto 0 0;width:245px;background:var(--navy);color:white;padding:24px 16px;display:flex;flex-direction:column;z-index:5}.brand{font-size:23px;font-weight:800;letter-spacing:1px;padding:0 12px}.brand small{display:block;color:#b7c8d2;font-size:11px;font-weight:500;letter-spacing:1.4px;margin-top:3px}.nav{margin-top:35px;display:grid;gap:7px}.nav button{border:0;background:transparent;color:#d1dce2;text-align:left;padding:12px 14px;border-radius:9px;font-weight:600}.nav button:hover,.nav button.active{background:#2b4a5c;color:white}.side-foot{margin-top:auto;color:#a9bbc5;font-size:12px;padding:12px}
.main{margin-left:245px;padding:28px;max-width:1600px}.topbar{display:flex;justify-content:space-between;align-items:center;gap:16px;margin-bottom:25px}.topbar h1{margin:0;font-size:25px}.sub{color:var(--muted);margin-top:4px;font-size:13px}.btn{border:0;border-radius:8px;background:var(--green);color:white;padding:10px 15px;font-weight:700}.btn:hover{filter:brightness(.95)}.btn.secondary{background:#e8eff2;color:var(--navy)}.btn.danger{background:#fbeaea;color:var(--red)}.stats{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:15px;margin-bottom:22px}.stat,.panel{background:white;border:1px solid var(--line);border-radius:13px;padding:18px}.stat .label{color:var(--muted);font-size:13px}.stat .value{font-size:25px;font-weight:800;margin-top:8px}.stat .hint{font-size:12px;color:var(--muted);margin-top:3px}.grid2{display:grid;grid-template-columns:1.3fr 1fr;gap:17px}.panel h2{font-size:17px;margin:0 0 15px}.section-head{display:flex;align-items:center;justify-content:space-between;gap:10px;margin:5px 0 17px}.section-head h2{margin:0;font-size:19px}.table-wrap{overflow:auto}table{width:100%;border-collapse:collapse;min-width:600px}th,td{text-align:left;padding:12px 10px;border-bottom:1px solid var(--line);font-size:13px}th{color:var(--muted);font-weight:700;background:#fbfcfd}td strong{font-size:13px}.muted{color:var(--muted)}.pill{display:inline-block;border-radius:20px;padding:4px 9px;font-size:11px;font-weight:700;background:#edf2f5;color:#52636e}.pill.Active,.pill.In-progress{background:#e5f4ee;color:#28785e}.pill.Completed{background:#e8efff;color:#405f9a}.pill.On-hold{background:#fff3df;color:#96651c}.empty{padding:26px;text-align:center;color:var(--muted);font-size:13px}.form-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:13px}.field{display:grid;gap:6px}.field.full{grid-column:1/-1}.field label{font-size:12px;font-weight:700;color:#52616b}.field input,.field select,.field textarea,.search{width:100%;border:1px solid #d8e1e6;border-radius:8px;padding:10px 11px;background:white;outline:none}.field input:focus,.field select:focus,.field textarea:focus,.search:focus{border-color:var(--green);box-shadow:0 0 0 3px #2f9b7818}.field textarea{min-height:75px;resize:vertical}.actions{display:flex;gap:8px;justify-content:flex-end;margin-top:18px}.toolbar{display:flex;gap:9px;align-items:center}.toolbar .search{max-width:260px}.hidden{display:none!important}.list-cards{display:grid;gap:10px}.project-card{border:1px solid var(--line);border-radius:10px;padding:14px;display:flex;justify-content:space-between;gap:12px}.project-card h3{margin:0 0 4px;font-size:15px}.project-card p{margin:0;color:var(--muted);font-size:12px}.progress{height:7px;background:#edf1f3;border-radius:10px;margin-top:10px;overflow:hidden;max-width:300px}.progress span{display:block;height:100%;background:var(--green)}.modal{position:fixed;inset:0;background:#0d1c25a8;display:grid;place-items:center;padding:18px;z-index:10}.modal-box{background:white;border-radius:14px;width:min(620px,100%);max-height:90vh;overflow:auto;padding:22px}.modal-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:18px}.modal-head h2{margin:0;font-size:19px}.close{border:0;background:#edf2f4;border-radius:8px;padding:6px 10px}.notice{padding:12px 14px;border-radius:9px;background:#fff7e8;color:#77551d;font-size:12px;margin-bottom:17px}.footer{text-align:center;color:#8a979e;font-size:11px;padding:30px 0 8px}
@media(max-width:900px){.sidebar{width:70px;padding:18px 8px}.brand{font-size:0;padding:0 8px}.brand:before{content:"MB";font-size:20px}.brand small,.nav button span,.side-foot{display:none}.nav{margin-top:30px}.nav button{text-align:center;font-size:0;padding:13px 4px}.nav button:before{font-size:17px}.nav button[data-page="dashboard"]:before{content:"⌂"}.nav button[data-page="projects"]:before{content:"▦"}.nav button[data-page="clients"]:before{content:"♙"}.nav button[data-page="expenses"]:before{content:"¤"}.nav button[data-page="materials"]:before{content:"▤"}.nav button[data-page="reports"]:before{content:"▥"}.main{margin-left:70px;padding:22px 17px}.stats{grid-template-columns:repeat(2,minmax(0,1fr))}.grid2{grid-template-columns:1fr}}
@media(max-width:560px){.main{padding:18px 12px}.topbar{align-items:flex-start}.topbar h1{font-size:21px}.topbar .btn{padding:9px 10px;font-size:12px}.stats{gap:9px}.stat{padding:13px}.stat .value{font-size:20px}.form-grid{grid-template-columns:1fr}.field.full{grid-column:auto}.toolbar{flex-wrap:wrap}.toolbar .search{max-width:none}.project-card{flex-direction:column}.section-head{align-items:flex-start}}
</style>
</head>
<body>
<div class="app">
<aside class="sidebar">
  <div class="brand">MICCOBUILD<small>CONSTRUCTION MANAGEMENT</small></div>
  <nav class="nav">
    <button class="active" data-page="dashboard"><span>Dashboard</span></button>
    <button data-page="projects"><span>Projects</span></button>
    <button data-page="clients"><span>Clients</span></button>
    <button data-page="expenses"><span>Expenses</span></button>
    <button data-page="materials"><span>Materials</span></button>
    <button data-page="reports"><span>Reports</span></button>
  </nav>
  <div class="side-foot">MICCOBUILD · Version 1.0<br>© 2026</div>
</aside>
<main class="main">
  <header class="topbar">
    <div><h1 id="pageTitle">Dashboard</h1><div class="sub" id="pageSub">Overview of your construction business</div></div>
    <button class="btn" id="primaryAction">+ New project</button>
  </header>
  <section id="dashboardPage">
    <div class="stats">
      <div class="stat"><div class="label">Active projects</div><div class="value" id="activeCount">0</div><div class="hint">Projects currently underway</div></div>
      <div class="stat"><div class="label">Completed projects</div><div class="value" id="completedCount">0</div><div class="hint">Successfully completed</div></div>
      <div class="stat"><div class="label">Total project value</div><div class="value" id="revenueValue">N$0.00</div><div class="hint">Combined project budgets</div></div>
      <div class="stat"><div class="label">Recorded expenses</div><div class="value" id="expenseValue">N$0.00</div><div class="hint">All recorded business expenses</div></div>
      <div class="stat"><div class="label">Estimated balance</div><div class="value" id="balanceValue">N$0.00</div><div class="hint">Project value less recorded expenses</div></div>
      <div class="stat"><div class="label">Registered clients</div><div class="value" id="clientCount">0</div><div class="hint">Clients in your records</div></div>
    </div>
    <div class="grid2">
      <div class="panel"><h2>Recent projects</h2><div id="recentProjects" class="list-cards"></div></div>
      <div class="panel"><h2>Recent expenses</h2><div id="recentExpenses"></div></div>
    </div>
  </section>
  <section id="projectsPage" class="hidden">
    <div class="section-head"><h2>All projects</h2><div class="toolbar"><input class="search" id="projectSearch" placeholder="Search projects..."><button class="btn" onclick="openModal('project')">+ Add project</button></div></div>
    <div class="panel table-wrap"><table><thead><tr><th>Project</th><th>Client</th><th>Start date</th><th>Budget</th><th>Status</th><th>Progress</th><th></th></tr></thead><tbody id="projectsTable"></tbody></table></div>
  </section>
  <section id="clientsPage" class="hidden">
    <div class="section-head"><h2>Client register</h2><button class="btn" onclick="openModal('client')">+ Add client</button></div>
    <div class="panel table-wrap"><table><thead><tr><th>Client</th><th>Phone</th><th>Email</th><th>Address</th><th></th></tr></thead><tbody id="clientsTable"></tbody></table></div>
  </section>
  <section id="expensesPage" class="hidden">
    <div class="section-head"><h2>Expense register</h2><button class="btn" onclick="openModal('expense')">+ Record expense</button></div>
    <div class="panel table-wrap"><table><thead><tr><th>Date</th><th>Project</th><th>Category</th><th>Description</th><th>Amount</th><th></th></tr></thead><tbody id="expensesTable"></tbody></table></div>
  </section>
  <section id="materialsPage" class="hidden">
    <div class="section-head"><h2>Materials register</h2><button class="btn" onclick="openModal('material')">+ Add material</button></div>
    <div class="panel table-wrap"><table><thead><tr><th>Material</th><th>Unit</th><th>Quantity</th><th>Unit cost</th><th>Stock value</th><th></th></tr></thead><tbody id="materialsTable"></tbody></table></div>
  </section>
  <section id="reportsPage" class="hidden">
    <div class="section-head"><h2>Business reports</h2><button class="btn" onclick="exportCSV()">Export data (CSV)</button></div>
    <div class="grid2">
      <div class="panel"><h2>Financial summary</h2><div id="reportSummary"></div></div>
      <div class="panel"><h2>Data backup</h2><p class="muted">Download a backup of all your MICCOBUILD records. Keep it somewhere safe.</p><button class="btn" onclick="backupData()">Download backup</button> <label class="btn secondary" for="restoreFile">Restore backup</label><input id="restoreFile" type="file" accept="application/json" class="hidden" onchange="restoreData(event)"></div>
    </div>
  </section>
  <div class="footer">MICCOBUILD Construction Management · © 2026</div>
</main>
</div>
<div class="modal hidden" id="modal">
 <div class="modal-box">
  <div class="modal-head"><h2 id="modalTitle">Add record</h2><button class="close" onclick="closeModal()">✕</button></div>
  <form id="recordForm"><div id="formFields" class="form-grid"></div><div class="actions"><button type="button" class="btn secondary" onclick="closeModal()">Cancel</button><button class="btn" type="submit">Save record</button></div></form>
 </div>
</div>
<script>
const KEY='miccobuild_v1';
let db=loadDB(), currentPage='dashboard', modalType='';
function loadDB(){try{return JSON.parse(localStorage.getItem(KEY))||{projects:[],clients:[],expenses:[],materials:[]}}catch(e){return{projects:[],clients:[],expenses:[],materials:[]}}}
function save(){localStorage.setItem(KEY,JSON.stringify(db));render()}
function money(n){return 'N$'+Number(n||0).toLocaleString('en-NA',{minimumFractionDigits:2,maximumFractionDigits:2})}
function esc(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function id(){return Date.now().toString(36)+Math.random().toString(36).slice(2,7)}
const today=()=>new Date().toISOString().slice(0,10);
const pageInfo={dashboard:['Dashboard','Overview of your construction business'],projects:['Projects','Create and monitor construction projects'],clients:['Clients','Keep your customer contact details'],expenses:['Expenses','Track project and business spending'],materials:['Materials','Monitor construction materials and stock'],reports:['Reports','Review and back up your business records']};
document.querySelectorAll('.nav button').forEach(b=>b.addEventListener('click',()=>showPage(b.dataset.page)));
function showPage(p){currentPage=p;document.querySelectorAll('.nav button').forEach(b=>b.classList.toggle('active',b.dataset.page===p));Object.keys(pageInfo).forEach(k=>document.getElementById(k+'Page').classList.toggle('hidden',k!==p));document.getElementById('pageTitle').textContent=pageInfo[p][0];document.getElementById('pageSub').textContent=pageInfo[p][1];document.getElementById('primaryAction').classList.toggle('hidden',p!=='dashboard');render()}
document.getElementById('primaryAction').onclick=()=>openModal('project');
function field(name,label,type='text',opts={},full=false){let idn='f_'+name;let el='';if(type==='select'){el=`<select id="${idn}" name="${name}" ${opts.required?'required':''}>${(opts.options||[]).map(x=>`<option value="${esc(x.value)}">${esc(x.label)}</option>`).join('')}</select>`}else if(type==='textarea'){el=`<textarea id="${idn}" name="${name}" placeholder="${esc(opts.placeholder||'')}"></textarea>`}else{el=`<input id="${idn}" name="${name}" type="${type}" ${opts.required?'required':''} ${opts.step?'step="'+opts.step+'"':''} ${opts.min!==undefined?'min="'+opts.min+'"':''} placeholder="${esc(opts.placeholder||'')}">`}return `<div class="field ${full?'full':''}"><label for="${idn}">${label}</label>${el}</div>`}
function openModal(type){modalType=type;let title='',fields='';const clients=db.clients.map(c=>({value:c.id,label:c.name}));const projects=db.projects.map(p=>({value:p.id,label:p.name}));
if(type==='project'){title='Add new project';fields=field('name','Project name','text',{required:true})+field('clientId','Client','select',{options:[{value:'',label:'Select client'},...clients]})+field('location','Project location')+field('start','Start date','date',{required:true})+field('deadline','Expected completion','date')+field('budget','Agreed project value (N$)','number',{required:true,min:0,step:'0.01'})+field('status','Status','select',{options:['Planning','In progress','On hold','Completed'].map(x=>({value:x,label:x}))})+field('progress','Progress (%)','number',{min:0,step:1})+field('notes','Notes','textarea',{},true)}
if(type==='client'){title='Add client';fields=field('name','Client / company name','text',{required:true})+field('phone','Phone number')+field('email','Email address','email')+field('address','Address / location','text',{},true)}
if(type==='expense'){title='Record expense';fields=field('date','Date','date',{required:true})+field('projectId','Related project','select',{options:[{value:'',label:'General business expense'},...projects]})+field('category','Category','select',{options:['Materials','Labour','Transport','Equipment','Subcontractor','Utilities','Other'].map(x=>({value:x,label:x}))})+field('description','Description','text',{required:true})+field('amount','Amount (N$)','number',{required:true,min:0,step:'0.01'})}
if(type==='material'){title='Add material / stock';fields=field('name','Material name','text',{required:true})+field('unit','Unit (bags, tonnes, pieces...)','text',{required:true})+field('quantity','Quantity','number',{required:true,min:0,step:'0.01'})+field('unitCost','Cost per unit (N$)','number',{required:true,min:0,step:'0.01'})}
document.getElementById('modalTitle').textContent=title;document.getElementById('formFields').innerHTML=fields;document.getElementById('modal').classList.remove('hidden');document.getElementById('recordForm').reset();if(document.getElementById('f_start'))document.getElementById('f_start').value=today();if(document.getElementById('f_date'))document.getElementById('f_date').value=today();if(document.getElementById('f_progress'))document.getElementById('f_progress').value=0}
function closeModal(){document.getElementById('modal').classList.add('hidden')}
document.getElementById('recordForm').addEventListener('submit',e=>{e.preventDefault();const data=Object.fromEntries(new FormData(e.target).entries());data.id=id();if(['budget','progress','amount','quantity','unitCost'].some(k=>k in data))['budget','progress','amount','quantity','unitCost'].forEach(k=>{if(k in data)data[k]=Number(data[k]||0)});if(modalType==='project'){data.status=data.status||'Planning';data.progress=Math.min(100,Math.max(0,data.progress||0));db.projects.unshift(data)}if(modalType==='client')db.clients.unshift(data);if(modalType==='expense')db.expenses.unshift(data);if(modalType==='material')db.materials.unshift(data);closeModal();save()});
function removeRecord(type,recordId){if(!confirm('Delete this record? This cannot be undone unless you have a backup.'))return;db[type]=db[type].filter(x=>x.id!==recordId);save()}
function clientName(id){return db.clients.find(c=>c.id===id)?.name||'—'}
function projectName(id){return db.projects.find(p=>p.id===id)?.name||'General'}
function render(){renderDashboard();renderProjects();renderClients();renderExpenses();renderMaterials();renderReports()}
function renderDashboard(){const active=db.projects.filter(p=>p.status==='In progress').length,done=db.projects.filter(p=>p.status==='Completed').length,budget=db.projects.reduce((s,p)=>s+(p.budget||0),0),spent=db.expenses.reduce((s,x)=>s+(x.amount||0),0);document.getElementById('activeCount').textContent=active;document.getElementById('completedCount').textContent=done;document.getElementById('revenueValue').textContent=money(budget);document.getElementById('expenseValue').textContent=money(spent);document.getElementById('balanceValue').textContent=money(budget-spent);document.getElementById('clientCount').textContent=db.clients.length;
document.getElementById('recentProjects').innerHTML=db.projects.length?db.projects.slice(0,4).map(p=>`<div class="project-card"><div><h3>${esc(p.name)}</h3><p>${esc(clientName(p.clientId))} · ${esc(p.location||'No location')}</p><div class="progress"><span style="width:${p.progress||0}%"></span></div></div><div><span class="pill ${esc(p.status)}">${esc(p.status)}</span><p>${p.progress||0}%</p></div></div>`).join(''):'<div class="empty">No projects added yet. Create your first project.</div>';
document.getElementById('recentExpenses').innerHTML=db.expenses.length?`<div class="table-wrap"><table><thead><tr><th>Description</th><th>Date</th><th>Amount</th></tr></thead><tbody>${db.expenses.slice(0,5).map(x=>`<tr><td>${esc(x.description)}</td><td>${esc(x.date)}</td><td>${money(x.amount)}</td></tr>`).join('')}</tbody></table></div>`:'<div class="empty">No expenses recorded yet.</div>'}
function renderProjects(){const q=(document.getElementById('projectSearch')?.value||'').toLowerCase();let arr=db.projects.filter(p=>(p.name+' '+p.location+' '+clientName(p.clientId)).toLowerCase().includes(q));document.getElementById('projectsTable').innerHTML=arr.length?arr.map(p=>`<tr><td><strong>${esc(p.name)}</strong><br><span class="muted">${esc(p.location||'')}</span></td><td>${esc(clientName(p.clientId))}</td><td>${esc(p.start||'—')}</td><td>${money(p.budget)}</td><td><span class="pill ${esc(p.status)}">${esc(p.status)}</span></td><td>${p.progress||0}%</td><td><button class="btn danger" onclick="removeRecord('projects','${p.id}')">Delete</button></td></tr>`).join(''):'<tr><td colspan="7" class="empty">No projects found.</td></tr>'}
function renderClients(){document.getElementById('clientsTable').innerHTML=db.clients.length?db.clients.map(c=>`<tr><td><strong>${esc(c.name)}</strong></td><td>${esc(c.phone||'—')}</td><td>${esc(c.email||'—')}</td><td>${esc(c.address||'—')}</td><td><button class="btn danger" onclick="removeRecord('clients','${c.id}')">Delete</button></td></tr>`).join(''):'<tr><td colspan="5" class="empty">No clients registered.</td></tr>'}
function renderExpenses(){document.getElementById('expensesTable').innerHTML=db.expenses.length?db.expenses.map(x=>`<tr><td>${esc(x.date)}</td><td>${esc(projectName(x.projectId))}</td><td>${esc(x.category)}</td><td>${esc(x.description)}</td><td>${money(x.amount)}</td><td><button class="btn danger" onclick="removeRecord('expenses','${x.id}')">Delete</button></td></tr>`).join(''):'<tr><td colspan="6" class="empty">No expenses recorded.</td></tr>'}
function renderMaterials(){document.getElementById('materialsTable').innerHTML=db.materials.length?db.materials.map(m=>`<tr><td><strong>${esc(m.name)}</strong></td><td>${esc(m.unit)}</td><td>${m.quantity}</td><td>${money(m.unitCost)}</td><td>${money(m.quantity*m.unitCost)}</td><td><button class="btn danger" onclick="removeRecord('materials','${m.id}')">Delete</button></td></tr>`).join(''):'<tr><td colspan="6" class="empty">No materials registered.</td></tr>'}
function renderReports(){const b=db.projects.reduce((s,p)=>s+(p.budget||0),0),e=db.expenses.reduce((s,x)=>s+(x.amount||0),0),stock=db.materials.reduce((s,m)=>s+m.quantity*m.unitCost,0);document.getElementById('reportSummary').innerHTML=`<p>Project value <strong style="float:right">${money(b)}</strong></p><p>Recorded expenses <strong style="float:right">${money(e)}</strong></p><p>Materials stock value <strong style="float:right">${money(stock)}</strong></p><hr><p>Estimated balance <strong style="float:right">${money(b-e)}</strong></p><p class="muted" style="font-size:12px">This is a basic estimate, not an accounting statement. Project value is not the same as cash received.</p>`}
document.getElementById('projectSearch').addEventListener('input',renderProjects);
function backupData(){download('miccobuild-backup.json',JSON.stringify(db,null,2),'application/json')}
function exportCSV(){let rows=[['Record Type','Name / Description','Date','Category','Amount / Value'],...db.projects.map(p=>['Project',p.name,p.start,'',p.budget]),...db.expenses.map(x=>['Expense',x.description,x.date,x.category,x.amount]),...db.materials.map(m=>['Material',m.name,'','',m.quantity*m.unitCost]),...db.clients.map(c=>['Client',c.name,'','',''])];download('miccobuild-report.csv',rows.map(r=>r.map(v=>'"'+String(v??'').replace(/"/g,'""')+'"').join(',')).join('\n'),'text/csv')}
function download(name,content,type){const a=document.createElement('a'),url=URL.createObjectURL(new Blob([content],{type}));a.href=url;a.download=name;a.click();URL.revokeObjectURL(url)}
function restoreData(event){const file=event.target.files[0];if(!file)return;const reader=new FileReader();reader.onload=()=>{try{const x=JSON.parse(reader.result);if(!x.projects||!x.clients||!x.expenses||!x.materials)throw Error();db=x;save();alert('Backup restored.')}catch(e){alert('Could not restore: invalid MICCOBUILD backup.')}};reader.readAsText(file);event.target.value=''}
render();
</script>
</body>
</html>'''
path = Path("/mnt/data/index.html")
path.write_text(html, encoding="utf-8")
print(f"Created {path} ({path.stat().st_size:,} bytes)")
