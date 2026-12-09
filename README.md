<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="ResearchConnect — a university research-help community prototype.">
<title>ResearchConnect | University Research Community</title>
<style>
:root{--navy:#102a43;--blue:#1769aa;--teal:#0f9d9a;--gold:#f2b544;--ink:#243b53;--muted:#627d98;--bg:#f4f7fb;--line:#e3eaf2;--white:#fff;--shadow:0 10px 28px rgba(16,42,67,.08)}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.55 Inter,system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif}button,input,textarea,select{font:inherit}button{cursor:pointer}.app{min-height:100vh}.topbar{height:70px;background:var(--navy);color:white;display:flex;align-items:center;justify-content:space-between;padding:0 max(22px,calc((100% - 1180px)/2));position:sticky;top:0;z-index:10;box-shadow:0 3px 12px #102a4322}.brand{display:flex;align-items:center;gap:11px;color:white;text-decoration:none;font-weight:800;font-size:19px;letter-spacing:-.4px}.brand-mark{width:38px;height:38px;border-radius:12px;background:linear-gradient(135deg,var(--teal),#42c4bd);display:grid;place-items:center;font-weight:900;font-size:20px}.top-actions{display:flex;align-items:center;gap:12px}.user-pill{font-size:13px;color:#d8e6f3}.container{max-width:1180px;margin:auto;padding:28px 22px 60px;display:grid;grid-template-columns:225px minmax(0,1fr);gap:25px}.sidebar{background:white;border:1px solid var(--line);border-radius:17px;padding:16px;height:max-content;position:sticky;top:91px}.side-label{font-size:11px;text-transform:uppercase;letter-spacing:1.1px;color:#829ab1;font-weight:800;padding:8px 10px}.nav-btn{border:0;background:transparent;color:#486581;width:100%;padding:11px 12px;text-align:left;border-radius:10px;display:flex;gap:11px;align-items:center;margin:2px 0;font-weight:650}.nav-btn:hover,.nav-btn.active{background:#eaf4fb;color:var(--blue)}.nav-icon{width:20px;text-align:center;font-size:17px}.side-note{margin-top:20px;padding:14px;background:#eff8f7;border-radius:12px;color:#276b69;font-size:12px}.main{min-width:0}.view{display:none}.view.active{display:block}.welcome{background:linear-gradient(115deg,#102a43,#1769aa);color:white;border-radius:20px;padding:27px 30px;margin-bottom:22px;position:relative;overflow:hidden}.welcome:after{content:"";position:absolute;width:240px;height:240px;border:1px solid #ffffff25;border-radius:50%;right:-60px;top:-95px;box-shadow:0 0 0 30px #ffffff0b,0 0 0 60px #ffffff08}.eyebrow{font-size:12px;text-transform:uppercase;letter-spacing:1.3px;color:#a8d9e7;font-weight:800}.welcome h1{font-size:30px;line-height:1.2;margin:8px 0}.welcome p{color:#d7e7f4;max-width:620px;margin:8px 0 18px}.btn{border:0;border-radius:10px;padding:10px 15px;font-weight:750;transition:.15s}.btn-primary{background:var(--teal);color:white}.btn-primary:hover{background:#0b8582;transform:translateY(-1px)}.btn-light{background:white;color:var(--navy)}.btn-outline{background:white;border:1px solid var(--line);color:var(--ink)}.btn-small{padding:7px 10px;font-size:12px}.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:13px;margin-bottom:22px}.stat,.panel,.card{background:white;border:1px solid var(--line);border-radius:15px;box-shadow:0 3px 12px rgba(16,42,67,.025)}.stat{padding:16px 18px}.stat strong{display:block;font-size:24px;color:var(--navy)}.stat span{font-size:12px;color:var(--muted)}.section-head{display:flex;justify-content:space-between;align-items:center;gap:12px;margin:23px 0 12px}.section-head h2{font-size:19px;margin:0;color:var(--navy)}.muted{color:var(--muted)}.small{font-size:12px}.content-grid{display:grid;grid-template-columns:1.35fr .85fr;gap:16px}.panel{padding:18px}.question{padding:14px 0;border-bottom:1px solid var(--line)}.question:last-child{border:0;padding-bottom:0}.q-title{font-weight:750;color:var(--navy);font-size:15px}.meta{font-size:12px;color:var(--muted);margin:5px 0}.tag{display:inline-block;padding:3px 8px;border-radius:30px;background:#eaf4fb;color:#1769aa;font-size:11px;font-weight:750;margin:3px 4px 0 0}.tag.green{background:#e7f6f2;color:#16816f}.tag.gold{background:#fff5df;color:#9a6a0a}.resource{padding:12px 0;border-bottom:1px solid var(--line)}.resource:last-child{border:0}.resource strong{display:block;color:var(--navy)}.page-title{margin:2px 0 5px;color:var(--navy);font-size:27px}.page-intro{margin:0 0 20px;color:var(--muted)}.toolbar{display:flex;gap:10px;flex-wrap:wrap;margin:15px 0}.field{width:100%;padding:11px 12px;border:1px solid #d6e0ea;border-radius:10px;background:white;color:var(--ink);outline:none}.field:focus{border-color:var(--blue);box-shadow:0 0 0 3px #1769aa18}textarea.field{min-height:105px;resize:vertical}.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}.form-group{margin-bottom:12px}.form-group label{display:block;font-size:12px;font-weight:800;color:#486581;margin-bottom:5px}.form-group.full{grid-column:1/-1}.empty{padding:25px;text-align:center;color:var(--muted);border:1px dashed #cbd8e5;border-radius:12px}.discussion-card{padding:17px;margin-bottom:13px}.discussion-card h3{margin:0;color:var(--navy);font-size:17px}.discussion-card p{margin:8px 0;color:#486581}.reply-box{display:flex;gap:8px;margin-top:12px}.reply-box input{flex:1;min-width:0}.reply{background:#f3f7fb;border-radius:9px;padding:9px 11px;margin-top:8px;font-size:13px}.resource-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:13px}.resource-card{padding:17px}.resource-card h3{margin:5px 0;color:var(--navy);font-size:16px}.resource-card p{font-size:13px;color:var(--muted);margin:7px 0 12px}.status{font-size:11px;font-weight:800;color:#16816f}.footer{text-align:center;color:#829ab1;font-size:12px;padding:28px 10px}.toast{position:fixed;bottom:22px;right:22px;background:var(--navy);color:white;padding:12px 17px;border-radius:10px;box-shadow:var(--shadow);display:none;z-index:30}.modal-backdrop{position:fixed;inset:0;background:#0b1f33a8;display:none;place-items:center;padding:18px;z-index:20}.modal{background:white;border-radius:16px;padding:22px;max-width:520px;width:100%;box-shadow:var(--shadow)}.modal h2{margin:0 0 14px;color:var(--navy)}.modal-actions{display:flex;justify-content:flex-end;gap:8px;margin-top:14px}
@media(max-width:850px){.container{grid-template-columns:1fr;padding-top:16px}.sidebar{position:static;display:flex;overflow:auto;gap:4px;padding:8px}.side-label,.side-note{display:none}.nav-btn{white-space:nowrap;width:auto;padding:9px 11px}.content-grid{grid-template-columns:1fr}.topbar{padding:0 16px}.user-pill{display:none}}
@media(max-width:560px){.welcome{padding:22px}.welcome h1{font-size:25px}.stats{gap:8px}.stat{padding:12px}.stat strong{font-size:20px}.stat span{font-size:11px}.resource-grid,.form-grid{grid-template-columns:1fr}.form-group.full{grid-column:auto}.topbar{height:62px}.container{padding-left:13px;padding-right:13px}.brand{font-size:17px}}
</style>
</head>
<body>
<div class="app">
<header class="topbar">
  <a class="brand" href="#" aria-label="ResearchConnect home"><span class="brand-mark">R</span>ResearchConnect</a>
  <div class="top-actions"><span class="user-pill">University Research-Help Community</span><button class="btn btn-light btn-small" id="profileBtn">Guest researcher ▾</button></div>
</header>
<div class="container">
  <aside class="sidebar">
    <div class="side-label">Workspace</div>
    <button class="nav-btn active" data-view="home"><span class="nav-icon">⌂</span>Home</button>
    <button class="nav-btn" data-view="ask"><span class="nav-icon">＋</span>Ask a question</button>
    <button class="nav-btn" data-view="resources"><span class="nav-icon">▤</span>Research resources</button>
    <button class="nav-btn" data-view="community"><span class="nav-icon">◎</span>Community</button>
    <button class="nav-btn" data-view="verify"><span class="nav-icon">✓</span>Review & verification</button>
    <div class="side-note"><strong>Our purpose</strong><br>Share knowledge. Support research. Build trust.</div>
  </aside>
  <main class="main">
    <section class="view active" id="home">
      <div class="welcome">
        <div class="eyebrow">Learn together · Research better</div>
        <h1>Welcome to ResearchConnect</h1>
        <p>A collaborative space where students, researchers and librarians find academic information, exchange ideas and support one another.</p>
        <button class="btn btn-primary" data-go="ask">＋ Ask the community</button>
        <button class="btn btn-light" data-go="resources">Explore resources</button>
      </div>
      <div class="stats">
        <div class="stat"><strong id="questionCount">3</strong><span>Research questions</span></div>
        <div class="stat"><strong id="resourceCount">4</strong><span>Shared resources</span></div>
        <div class="stat"><strong id="discussionCount">2</strong><span>Community discussions</span></div>
      </div>
      <div class="content-grid">
        <div class="panel">
          <div class="section-head"><h2>Recent research questions</h2><button class="btn btn-outline btn-small" data-go="community">View community</button></div>
          <div id="homeQuestions"></div>
        </div>
        <div class="panel">
          <div class="section-head"><h2>Recommended resources</h2></div>
          <div id="homeResources"></div>
          <button class="btn btn-outline btn-small" data-go="resources" style="margin-top:12px">Browse all resources →</button>
        </div>
      </div>
    </section>

    <section class="view" id="ask">
      <h1 class="page-title">Ask a research question</h1>
      <p class="page-intro">Describe the academic challenge you are facing. The community can share guidance and useful sources.</p>
      <div class="panel">
        <form id="questionForm">
          <div class="form-grid">
            <div class="form-group full"><label for="qTitle">Question title *</label><input class="field" id="qTitle" required maxlength="120" placeholder="e.g. How do I identify credible sources for a literature review?"></div>
            <div class="form-group"><label for="qCategory">Research category *</label><select class="field" id="qCategory" required><option value="">Select a category</option><option>Literature Review</option><option>Research Methods</option><option>Referencing</option><option>Information Sources</option><option>Data Analysis</option><option>Other</option></select></div>
            <div class="form-group"><label for="qRole">I am a *</label><select class="field" id="qRole"><option>Student</option><option>Researcher</option><option>Librarian</option></select></div>
            <div class="form-group full"><label for="qDetails">Explain your question *</label><textarea class="field" id="qDetails" required maxlength="1000" placeholder="Add context so other members can give useful guidance..."></textarea></div>
          </div>
          <button class="btn btn-primary" type="submit">Post question</button>
          <p class="small muted">Prototype note: questions are saved in this browser on this device only.</p>
        </form>
      </div>
    </section>

    <section class="view" id="resources">
      <h1 class="page-title">Research resources</h1>
      <p class="page-intro">Explore a starter collection of academic discovery tools and research guidance.</p>
      <div class="toolbar"><input class="field" id="resourceSearch" style="max-width:390px" placeholder="Search resources or topics..."><select class="field" id="resourceFilter" style="max-width:190px"><option value="">All types</option><option>Academic database</option><option>Research guide</option><option>Open access</option></select></div>
      <div class="resource-grid" id="resourceList"></div>
    </section>

    <section class="view" id="community">
      <h1 class="page-title">Community discussions</h1>
      <p class="page-intro">Exchange research ideas, respond to questions and recommend useful academic information.</p>
      <div class="toolbar"><button class="btn btn-primary" data-go="ask">＋ Start with a question</button><input class="field" id="communitySearch" style="max-width:330px" placeholder="Search discussions..."></div>
      <div id="discussionList"></div>
    </section>

    <section class="view" id="verify">
      <h1 class="page-title">Review & verification</h1>
      <p class="page-intro">Use these checks before relying on information shared by the community.</p>
      <div class="panel">
        <h2 style="margin-top:0;color:var(--navy)">Academic source-checking guide</h2>
        <div class="question"><strong>1. Authority</strong><div class="muted">Who is the author? Are their qualifications or institutional affiliations provided?</div></div>
        <div class="question"><strong>2. Accuracy</strong><div class="muted">Does the source provide evidence, references and a method that can be examined?</div></div>
        <div class="question"><strong>3. Currency</strong><div class="muted">Is the publication date appropriate for the research topic?</div></div>
        <div class="question"><strong>4. Relevance</strong><div class="muted">Does the material directly answer the research question?</div></div>
        <div class="question"><strong>5. Purpose and bias</strong><div class="muted">Is the source intended to inform, persuade, advertise or promote a particular position?</div></div>
      </div>
      <div class="panel" style="margin-top:15px">
        <h2 style="margin-top:0;color:var(--navy)">Report a concern</h2>
        <form id="reportForm">
          <div class="form-group"><label for="reportType">Concern type</label><select class="field" id="reportType"><option>Misinformation or unsupported claim</option><option>Privacy concern</option><option>Copyright concern</option><option>Harassment or inappropriate content</option><option>Other</option></select></div>
          <div class="form-group"><label for="reportDetails">Describe the concern</label><textarea class="field" id="reportDetails" required placeholder="Describe what should be reviewed..."></textarea></div>
          <button class="btn btn-primary" type="submit">Submit report</button>
        </form>
        <p class="small muted">Reports in this prototype are stored locally for demonstration; they are not sent to a moderator.</p>
      </div>
    </section>
    <div class="footer">ResearchConnect · University Research-Help Community · Academic prototype</div>
  </main>
</div>
<div class="toast" id="toast" role="status"></div>
<div class="modal-backdrop" id="profileModal"><div class="modal"><h2>Demo profile</h2><p class="muted">This prototype uses a local demonstration identity. It does not provide real university authentication.</p><div class="form-group"><label for="displayName">Display name</label><input class="field" id="displayName" value="Guest researcher"></div><div class="modal-actions"><button class="btn btn-outline" id="closeProfile">Cancel</button><button class="btn btn-primary" id="saveProfile">Save name</button></div></div></div>
<script>
const seedQuestions=[
{id:1,title:"How can I identify credible sources for a literature review?",category:"Literature Review",role:"Student",details:"I am starting a literature review and would like to know which criteria I should use to assess the credibility of journal articles.",author:"Amina · Student",date:"Today",answers:["Check the author's expertise, journal peer-review process, references, publication date and relevance to your research question."]},
{id:2,title:"Which research method is suitable for studying student experiences?",category:"Research Methods",role:"Researcher",details:"I want to understand how students experience digital library services. What methods could help?",author:"Brian · Researcher",date:"Yesterday",answers:["Interviews or focus groups can provide detailed experiences. A survey can help if you need responses from a larger group."]},
{id:3,title:"How should APA in-text citations be used?",category:"Referencing",role:"Student",details:"I need guidance on citing a source with two authors in APA style.",author:"Lydia · Student",date:"2 days ago",answers:[]}
];
const seedResources=[
{title:"Google Scholar",type:"Academic database",description:"Discover scholarly literature across disciplines. Check the publication and publisher details before citing.",url:"https://scholar.google.com/",verified:true},
{title:"DOAJ – Directory of Open Access Journals",type:"Open access",description:"Find open access journals and articles. Evaluate each article for relevance and quality.",url:"https://doaj.org/",verified:true},
{title:"OpenAlex",type:"Academic database",description:"Explore scholarly works, authors, institutions and research topics.",url:"https://openalex.org/",verified:true},
{title:"Literature review planning guide",type:"Research guide",description:"A demonstration guide: define your question, develop keywords, search, evaluate and synthesise sources.",url:"https://libguides.usc.edu/writingguide/literaturereview",verified:false}
];
const seedDiscussions=[
{id:1,title:"What makes an academic source trustworthy?",body:"Let's share the checks we use before including a source in an assignment or research project.",author:"ResearchConnect team",category:"Information Sources",replies:["I check the author, references, publication date and whether the journal uses peer review."]},
{id:2,title:"Useful strategies for organising a literature review",body:"How do you organise themes and compare findings from different studies?",author:"ResearchConnect team",category:"Literature Review",replies:["A literature matrix can help compare authors, methods, themes and findings."]}
];
const get=(key,fallback)=>{try{return JSON.parse(localStorage.getItem("rc_"+key))??fallback}catch{return fallback}};
const save=(key,val)=>localStorage.setItem("rc_"+key,JSON.stringify(val));
let questions=get("questions",seedQuestions),resources=get("resources",seedResources),discussions=get("discussions",seedDiscussions),reports=get("reports",[]);
let displayName=localStorage.getItem("rc_name")||"Guest researcher";
const esc=s=>String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
function toast(msg){const t=document.getElementById("toast");t.textContent=msg;t.style.display="block";setTimeout(()=>t.style.display="none",2600)}
function go(view){document.querySelectorAll(".view").forEach(v=>v.classList.toggle("active",v.id===view));document.querySelectorAll(".nav-btn").forEach(b=>b.classList.toggle("active",b.dataset.view===view));window.scrollTo({top:0,behavior:"smooth"});if(view==="home")renderHome();if(view==="community")renderCommunity();if(view==="resources")renderResources()}
document.querySelectorAll("[data-view]").forEach(b=>b.addEventListener("click",()=>go(b.dataset.view)));
document.querySelectorAll("[data-go]").forEach(b=>b.addEventListener("click",()=>go(b.dataset.go)));
function questionHTML(q){return `<div class="question"><div class="q-title">${esc(q.title)}</div><div class="meta">${esc(q.author)} · ${esc(q.date)} · ${esc(q.category)}</div><div>${esc(q.details)}</div><div class="tag">${esc(q.category)}</div><span class="tag green">${q.answers.length} answer(s)</span></div>`}
function renderHome(){document.getElementById("questionCount").textContent=questions.length;document.getElementById("resourceCount").textContent=resources.length;document.getElementById("discussionCount").textContent=discussions.length;document.getElementById("homeQuestions").innerHTML=questions.slice(0,3).map(questionHTML).join("")||'<div class="empty">No questions yet. Be the first to ask.</div>';document.getElementById("homeResources").innerHTML=resources.slice(0,3).map(r=>`<div class="resource"><strong>${esc(r.title)}</strong><span class="small muted">${esc(r.type)}</span></div>`).join("")}
function renderResources(){const q=(document.getElementById("resourceSearch").value||"").toLowerCase(),f=document.getElementById("resourceFilter").value;const list=resources.filter(r=>(!f||r.type===f)&&(`${r.title} ${r.description} ${r.type}`.toLowerCase().includes(q)));document.getElementById("resourceList").innerHTML=list.map(r=>`<article class="card resource-card"><span class="tag">${esc(r.type)}</span>${r.verified?'<span class="tag green">Starter resource</span>':''}<h3>${esc(r.title)}</h3><p>${esc(r.description)}</p><a class="btn btn-outline btn-small" href="${esc(r.url)}" target="_blank" rel="noopener noreferrer">Open resource ↗</a></article>`).join("")||'<div class="empty">No matching resources found.</div>'}
function renderCommunity(){const q=(document.getElementById("communitySearch").value||"").toLowerCase();const questionCards=questions.filter(x=>(x.title+" "+x.details+" "+x.category).toLowerCase().includes(q)).map(x=>`<article class="card discussion-card"><span class="tag">${esc(x.category)}</span><h3>${esc(x.title)}</h3><div class="meta">Asked by ${esc(x.author)} · ${esc(x.date)}</div><p>${esc(x.details)}</p><strong class="small">${x.answers.length} response(s)</strong>${x.answers.map(a=>`<div class="reply">${esc(a)}</div>`).join("")}<form class="reply-box" data-reply="${x.id}"><input class="field" name="answer" required maxlength="500" placeholder="Write a helpful response..."><button class="btn btn-primary btn-small">Reply</button></form><button class="btn btn-outline btn-small" style="margin-top:8px" data-report-question="${x.id}">Report concern</button></article>`);const discussionCards=discussions.filter(x=>(x.title+" "+x.body+" "+x.category).toLowerCase().includes(q)).map(x=>`<article class="card discussion-card"><span class="tag">${esc(x.category)}</span><h3>${esc(x.title)}</h3><div class="meta">Started by ${esc(x.author)}</div><p>${esc(x.body)}</p>${x.replies.map(a=>`<div class="reply">${esc(a)}</div>`).join("")}<form class="reply-box" data-discussion-reply="${x.id}"><input class="field" name="answer" required maxlength="500" placeholder="Add to the discussion..."><button class="btn btn-primary btn-small">Reply</button></form></article>`);document.getElementById("discussionList").innerHTML=[...questionCards,...discussionCards].join("")||'<div class="empty">No discussions match your search.</div>'}
document.getElementById("questionForm").addEventListener("submit",e=>{e.preventDefault();const q={id:Date.now(),title:document.getElementById("qTitle").value.trim(),category:document.getElementById("qCategory").value,role:document.getElementById("qRole").value,details:document.getElementById("qDetails").value.trim(),author:displayName+" · "+document.getElementById("qRole").value,date:"Just now",answers:[]};questions.unshift(q);save("questions",questions);e.target.reset();toast("Your question has been posted.");go("community")});
document.getElementById("discussionList").addEventListener("submit",e=>{e.preventDefault();const form=e.target;if(form.matches("[data-reply]")){const q=questions.find(x=>x.id===Number(form.dataset.reply));if(q){q.answers.push(form.answer.value.trim());save("questions",questions);renderCommunity();toast("Reply added.")}}else if(form.matches("[data-discussion-reply]")){const d=discussions.find(x=>x.id===Number(form.dataset.discussionReply));if(d){d.replies.push(form.answer.value.trim());save("discussions",discussions);renderCommunity();toast("Discussion reply added.")}}});
document.getElementById("discussionList").addEventListener("click",e=>{const b=e.target.closest("[data-report-question]");if(b){const q=questions.find(x=>x.id===Number(b.dataset.reportQuestion));reports.push({type:"Question content",details:q?.title||"Question",date:new Date().toISOString()});save("reports",reports);toast("Concern recorded for demonstration.")}});
document.getElementById("resourceSearch").addEventListener("input",renderResources);document.getElementById("resourceFilter").addEventListener("change",renderResources);document.getElementById("communitySearch").addEventListener("input",renderCommunity);
document.getElementById("reportForm").addEventListener("submit",e=>{e.preventDefault();reports.push({type:document.getElementById("reportType").value,details:document.getElementById("reportDetails").value.trim(),date:new Date().toISOString()});save("reports",reports);e.target.reset();toast("Report recorded locally for demonstration.")});
document.getElementById("profileBtn").addEventListener("click",()=>{document.getElementById("displayName").value=displayName;document.getElementById("profileModal").style.display="grid"});document.getElementById("closeProfile").addEventListener("click",()=>document.getElementById("profileModal").style.display="none");document.getElementById("saveProfile").addEventListener("click",()=>{displayName=document.getElementById("displayName").value.trim()||"Guest researcher";localStorage.setItem("rc_name",displayName);document.getElementById("profileBtn").textContent=displayName+" ▾";document.getElementById("profileModal").style.display="none";toast("Demo profile updated.")});
document.getElementById("profileBtn").textContent=displayName+" ▾";
renderHome();renderResources();renderCommunity();
</script>
</body>
</html>
