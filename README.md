
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ResearchConnect | University Research Community</title>

<style>
:root {
  --navy:#102a43;
  --blue:#1769aa;
  --teal:#0f9d9a;
  --gold:#f2b544;
  --bg:#f4f7fb;
  --white:#fff;
  --text:#243b53;
  --muted:#627d98;
  --border:#e3eaf2;
}

* {
  box-sizing:border-box;
}

html {
  scroll-behavior:smooth;
}

body {
  margin:0;
  font-family:Arial,sans-serif;
  background:var(--bg);
  color:var(--text);
  overflow-x:hidden;
}

button,input,textarea,select {
  font:inherit;
}

button {
  cursor:pointer;
}

/* HEADER */

header {
  width:100%;
  min-height:76px;
  background:var(--navy);
  color:white;
  padding:18px 5%;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:15px;
  position:sticky;
  top:0;
  z-index:1000;
}

.logo {
  font-size:23px;
  font-weight:bold;
  white-space:nowrap;
}

.logo span {
  color:#42c4bd;
}

/* MAIN LAYOUT */

.layout {
  width:100%;
  max-width:1400px;
  margin:0 auto;
  padding:25px;
  display:grid;
  grid-template-columns:230px minmax(0,1fr);
  align-items:start;
  gap:25px;
}

/* SIDEBAR */

.sidebar {
  width:230px;
  background:white;
  border:1px solid var(--border);
  border-radius:14px;
  padding:15px;
  position:sticky;
  top:96px;
  align-self:start;
  max-height:calc(100vh - 115px);
  overflow-y:auto;
  z-index:100;
}

.nav {
  display:block;
  width:100%;
  border:0;
  background:white;
  padding:14px 12px;
  margin:4px 0;
  text-align:left;
  border-radius:8px;
  color:var(--text);
  font-weight:bold;
  transition:background .2s,color .2s;
}

.nav:hover,
.nav.active {
  background:#eaf4fb;
  color:var(--blue);
}

/* MAIN CONTENT */

main {
  width:100%;
  min-width:0;
  position:relative;
}

.page {
  display:none;
  width:100%;
  min-width:0;
  animation:fadeIn .2s ease;
}

.page.active {
  display:block;
}

@keyframes fadeIn {
  from {
    opacity:0;
    transform:translateY(5px);
  }
  to {
    opacity:1;
    transform:translateY(0);
  }
}

/* HERO */

.hero {
  background:linear-gradient(120deg,var(--navy),var(--blue));
  color:white;
  padding:35px;
  border-radius:17px;
  margin-bottom:20px;
}

.hero h1 {
  font-size:32px;
  margin:10px 0;
}

.hero p {
  max-width:650px;
  line-height:1.7;
  color:#dceaf5;
}

/* BUTTONS */

.btn {
  display:inline-block;
  border:0;
  padding:11px 17px;
  border-radius:8px;
  font-weight:bold;
  margin:5px 3px 5px 0;
  text-decoration:none;
  transition:opacity .2s;
}

.btn:hover {
  opacity:.85;
}

.primary {
  background:var(--teal);
  color:white;
}

.secondary {
  background:white;
  color:var(--navy);
}

.danger {
  background:#fee2e2;
  color:#991b1b;
}

/* STATISTICS */

.stats {
  display:grid;
  grid-template-columns:repeat(3,minmax(0,1fr));
  gap:12px;
  margin-bottom:20px;
}

.stat,
.panel,
.card {
  background:white;
  border:1px solid var(--border);
  border-radius:13px;
  padding:18px;
  min-width:0;
}

.stat strong {
  display:block;
  font-size:25px;
  color:var(--navy);
}

.stat small {
  color:var(--muted);
}

/* DASHBOARD GRID */

.grid {
  display:grid;
  grid-template-columns:minmax(0,1.3fr) minmax(0,.8fr);
  gap:15px;
  align-items:start;
}

h2,h3 {
  color:var(--navy);
}

.page-title {
  font-size:28px;
  margin-top:5px;
}

.subtitle {
  color:var(--muted);
  margin-bottom:20px;
  line-height:1.6;
}

/* FORMS */

.field {
  display:block;
  width:100%;
  max-width:100%;
  padding:12px;
  border:1px solid #d6e0ea;
  border-radius:8px;
  margin:6px 0 14px;
  background:white;
  color:var(--text);
}

textarea.field {
  min-height:110px;
  resize:vertical;
}

label {
  display:block;
  font-weight:bold;
  font-size:13px;
}

/* QUESTIONS AND RESOURCES */

.item {
  padding:14px 0;
  border-bottom:1px solid var(--border);
}

.item:last-child {
  border:0;
}

.item strong {
  color:var(--navy);
}

.meta {
  font-size:12px;
  color:var(--muted);
  margin:5px 0;
}

.tag {
  display:inline-block;
  background:#eaf4fb;
  color:var(--blue);
  padding:4px 9px;
  border-radius:20px;
  font-size:11px;
  margin-top:6px;
}

.card {
  margin-bottom:13px;
}

.card p {
  line-height:1.6;
  overflow-wrap:anywhere;
}

.resource-grid {
  display:grid;
  grid-template-columns:repeat(2,minmax(0,1fr));
  gap:13px;
}

/* COMMUNITY REPLIES */

.reply {
  background:#f0f5f9;
  padding:10px;
  border-radius:8px;
  margin:8px 0;
  font-size:13px;
  overflow-wrap:anywhere;
}

.reply-form {
  display:flex;
  align-items:center;
  gap:7px;
  margin-top:12px;
}

.reply-form input {
  flex:1;
  min-width:0;
  margin-bottom:0;
}

.reply-form button {
  flex-shrink:0;
}

.notice {
  background:#eaf7f5;
  padding:15px;
  border-radius:10px;
  color:#176b68;
  margin-top:15px;
  line-height:1.6;
}

/* FOOTER */

footer {
  text-align:center;
  color:var(--muted);
  padding:30px;
  font-size:12px;
  line-height:1.8;
}

/* NOTIFICATION */

#toast {
  position:fixed;
  bottom:20px;
  right:20px;
  max-width:calc(100% - 40px);
  background:var(--navy);
  color:white;
  padding:14px 20px;
  border-radius:9px;
  display:none;
  z-index:2000;
  box-shadow:0 5px 20px rgba(0,0,0,.15);
}

/* TABLET */

@media(max-width:900px) {
  .layout {
    grid-template-columns:200px minmax(0,1fr);
    padding:18px;
    gap:15px;
  }

  .sidebar {
    width:200px;
  }

  .grid {
    grid-template-columns:1fr;
  }
}

/* MOBILE */

@media(max-width:700px) {

  header {
    padding:15px;
    min-height:70px;
    flex-wrap:wrap;
  }

  .layout {
    display:flex;
    flex-direction:column;
    width:100%;
    padding:12px;
    gap:15px;
  }

  .sidebar {
    position:sticky;
    top:70px;
    width:100%;
    max-width:100%;
    max-height:none;
    padding:8px;
    display:flex;
    flex-direction:row;
    flex-wrap:nowrap;
    align-items:center;
    gap:5px;
    overflow-x:auto;
    overflow-y:hidden;
    white-space:nowrap;
    z-index:900;
  }

  .nav {
    display:inline-block;
    flex:0 0 auto;
    width:auto;
    margin:0;
    padding:12px;
    white-space:nowrap;
  }

  main {
    width:100%;
    min-width:0;
  }

  .grid {
    grid-template-columns:1fr;
  }

  .resource-grid {
    grid-template-columns:1fr;
  }
}

/* SMALL MOBILE */

@media(max-width:450px) {

  .logo {
    font-size:19px;
  }

  header div:last-child {
    font-size:12px;
  }

  .hero {
    padding:22px;
  }

  .hero h1 {
    font-size:25px;
  }

  .stats {
    gap:7px;
  }

  .stat {
    padding:11px;
  }

  .stat strong {
    font-size:20px;
  }

  .stat small {
    font-size:10px;
  }

  .page-title {
    font-size:24px;
  }

  .panel,
  .card {
    padding:14px;
  }

  .reply-form {
    flex-wrap:wrap;
  }

  .reply-form input {
    width:100%;
    flex-basis:100%;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">Research<span>Connect</span></div>
  <div>University Research Community</div>
</header>

<div class="layout">

<aside class="sidebar">

  <button class="nav active" data-page="home">⌂ Home</button>

  <button class="nav" data-page="ask">＋ Ask a Question</button>

  <button class="nav" data-page="resources">▤ Research Resources</button>

  <button class="nav" data-page="community">◎ Community</button>

  <button class="nav" data-page="verify">✓ Verification</button>

</aside>

<main>

<!-- HOME DASHBOARD -->

<section class="page active" id="home">

  <div class="hero">

    <div>LEARN TOGETHER · RESEARCH BETTER</div>

    <h1>Welcome to ResearchConnect</h1>

    <p>
      A collaborative university community connecting students,
      researchers and librarians through academic information,
      knowledge sharing and research support.
    </p>

    <button class="btn primary" onclick="showPage('ask')">
      Ask the Community
    </button>

    <button class="btn secondary" onclick="showPage('resources')">
      Explore Resources
    </button>

  </div>

  <div class="stats">

    <div class="stat">
      <strong id="questionCount">3</strong>
      <small>Research Questions</small>
    </div>

    <div class="stat">
      <strong id="resourceCount">4</strong>
      <small>Academic Resources</small>
    </div>

    <div class="stat">
      <strong id="discussionCount">2</strong>
      <small>Discussions</small>
    </div>

  </div>

  <div class="grid">

    <div class="panel">
      <h2>Recent Research Questions</h2>

      <div id="recentQuestions"></div>

      <button class="btn primary" onclick="showPage('community')">
        View Community
      </button>
    </div>

    <div class="panel">
      <h2>Recommended Resources</h2>

      <div id="recentResources"></div>

      <button class="btn primary" onclick="showPage('resources')">
        Browse Resources
      </button>
    </div>

  </div>

</section>

<!-- ASK QUESTION -->

<section class="page" id="ask">

  <h1 class="page-title">Ask a Research Question</h1>

  <p class="subtitle">
    Get assistance from students, researchers and librarians.
  </p>

  <div class="panel">

    <form id="questionForm">

      <label>Question Title</label>

      <input class="field" id="title" required
      placeholder="Enter your research question title">

      <label>Research Category</label>

      <select class="field" id="category" required>
        <option value="">Select category</option>
        <option>Literature Review</option>
        <option>Research Methods</option>
        <option>Referencing</option>
        <option>Information Sources</option>
        <option>Data Analysis</option>
        <option>Other</option>
      </select>

      <label>Your Role</label>

      <select class="field" id="role">
        <option>Student</option>
        <option>Researcher</option>
        <option>Librarian</option>
      </select>

      <label>Explain Your Question</label>

      <textarea class="field" id="details" required
      placeholder="Describe the academic challenge you are experiencing..."></textarea>

      <button class="btn primary" type="submit">
        Submit Question
      </button>

    </form>

    <div class="notice">
      Your contribution helps other members learn and share knowledge.
    </div>

  </div>

</section>

<!-- RESOURCES -->

<section class="page" id="resources">

  <h1 class="page-title">Research Resources</h1>

  <p class="subtitle">
    Discover academic databases, open-access publications and research guides.
  </p>

  <input class="field" id="resourceSearch"
  placeholder="Search academic resources...">

  <div class="resource-grid" id="resourceList"></div>

</section>

<!-- COMMUNITY -->

<section class="page" id="community">

  <h1 class="page-title">Research Community</h1>

  <p class="subtitle">
    Ask questions, share knowledge and participate in academic discussions.
  </p>

  <input class="field" id="communitySearch"
  placeholder="Search community discussions...">

  <div id="communityList"></div>

</section>

<!-- VERIFICATION -->

<section class="page" id="verify">

  <h1 class="page-title">Review and Verification</h1>

  <p class="subtitle">
    Evaluate academic information before using or sharing it.
  </p>

  <div class="panel">

    <h2>Academic Source Verification Checklist</h2>

    <div class="item">
      <strong>1. Authority</strong>
      <p>Who is the author? Are their qualifications and institutional affiliations known?</p>
    </div>

    <div class="item">
      <strong>2. Accuracy</strong>
      <p>Does the source contain evidence, references and reliable information?</p>
    </div>

    <div class="item">
      <strong>3. Currency</strong>
      <p>Is the information recent enough for your research topic?</p>
    </div>

    <div class="item">
      <strong>4. Relevance</strong>
      <p>Does the information directly address your research question?</p>
    </div>

    <div class="item">
      <strong>5. Purpose</strong>
      <p>Was the information created to inform, persuade, advertise or influence?</p>
    </div>

  </div>

  <div class="panel" style="margin-top:15px">

    <h2>Report Unreliable Information</h2>

    <form id="reportForm">

      <label>Type of Concern</label>

      <select class="field" id="reportType">
        <option>Misinformation</option>
        <option>Privacy Violation</option>
        <option>Copyright Violation</option>
        <option>Inappropriate Content</option>
        <option>Other</option>
      </select>

      <label>Describe the Concern</label>

      <textarea class="field" id="reportDetails" required></textarea>

      <button class="btn primary" type="submit">
        Submit Report
      </button>

    </form>

  </div>

</section>

</main>
</div>

<footer>
  ResearchConnect | University Research-Help Community<br>
  Academic Prototype · Social Computing and Informatics
</footer>

<div id="toast"></div>

<script>

/* INITIAL DATA */

const initialQuestions = [
 {
  id:1,
  title:"How can I identify credible academic sources?",
  category:"Literature Review",
  author:"Amina",
  details:"I need guidance on identifying credible sources for my literature review.",
  answers:[
   "Check the author's qualifications, publication date, references and journal peer-review process."
  ]
 },
 {
  id:2,
  title:"Which research method is suitable for studying students?",
  category:"Research Methods",
  author:"Brian",
  details:"I want to investigate students' experiences with digital library services.",
  answers:[
   "Interviews and focus groups can provide detailed information about user experiences."
  ]
 },
 {
  id:3,
  title:"How do I use APA in-text citations?",
  category:"Referencing",
  author:"Lydia",
  details:"I need help understanding APA referencing.",
  answers:[]
 }
];

const initialResources = [
 {
  title:"Google Scholar",
  type:"Academic Database",
  description:"Search scholarly articles, books and academic publications.",
  url:"https://scholar.google.com/"
 },
 {
  title:"DOAJ",
  type:"Open Access",
  description:"Discover open-access scholarly journals and articles.",
  url:"https://doaj.org/"
 },
 {
  title:"OpenAlex",
  type:"Academic Database",
  description:"Explore academic publications, authors and institutions.",
  url:"https://openalex.org/"
 },
 {
  title:"Literature Review Guide",
  type:"Research Guide",
  description:"Learn how to plan, organise and synthesise a literature review.",
  url:"https://libguides.usc.edu/writingguide/literaturereview"
 }
];

const initialDiscussions = [
 {
  id:1,
  title:"What makes an academic source trustworthy?",
  details:"Share the criteria you use to evaluate academic sources.",
  answers:["Check author expertise, references and peer-review status."]
 },
 {
  id:2,
  title:"How do you organise a literature review?",
  details:"Share your strategies for organising research themes.",
  answers:["A literature matrix helps compare different studies."]
 }
];

/* LOCAL STORAGE */

function loadData(key,fallback) {
  try {
    const saved = localStorage.getItem("researchconnect_" + key);
    return saved ? JSON.parse(saved) : fallback;
  } catch(error) {
    return fallback;
  }
}

function saveData(key,value) {
  try {
    localStorage.setItem(
      "researchconnect_" + key,
      JSON.stringify(value)
    );
  } catch(error) {
    notify("Unable to save data in this browser.");
  }
}

let questions = loadData("questions",initialQuestions);
let resources = initialResources;
let discussions = loadData("discussions",initialDiscussions);

/* NAVIGATION */

function showPage(page) {

  const selectedPage = document.getElementById(page);

  if(!selectedPage) return;

  document.querySelectorAll(".page").forEach(section => {
    section.classList.remove("active");
  });

  document.querySelectorAll(".nav").forEach(button => {
    button.classList.toggle(
      "active",
      button.dataset.page === page
    );
  });

  selectedPage.classList.add("active");

  if(page === "home") renderHome();
  if(page === "community") renderCommunity();
  if(page === "resources") renderResources();

  window.scrollTo({
    top:0,
    behavior:"smooth"
  });
}

document.querySelectorAll(".nav").forEach(button => {
  button.addEventListener("click",() => {
    showPage(button.dataset.page);
  });
});

/* NOTIFICATIONS */

let toastTimer;

function notify(message) {

  const toast = document.getElementById("toast");

  toast.textContent = message;
  toast.style.display = "block";

  clearTimeout(toastTimer);

  toastTimer = setTimeout(() => {
    toast.style.display = "none";
  },2500);
}

/* HOME DASHBOARD */

function renderHome() {

  document.getElementById("questionCount").textContent =
    questions.length;

  document.getElementById("resourceCount").textContent =
    resources.length;

  document.getElementById("discussionCount").textContent =
    discussions.length;

  document.getElementById("recentQuestions").innerHTML =
    questions.slice(0,3).map(q => `
      <div class="item">
        <strong>${escapeHTML(q.title)}</strong>
        <div class="meta">
          ${escapeHTML(q.author)} · ${escapeHTML(q.category)}
        </div>
        <span class="tag">${q.answers.length} responses</span>
      </div>
    `).join("");

  document.getElementById("recentResources").innerHTML =
    resources.slice(0,3).map(r => `
      <div class="item">
        <strong>${escapeHTML(r.title)}</strong>
        <div class="meta">${escapeHTML(r.type)}</div>
      </div>
    `).join("");
}

/* SUBMIT QUESTION */

document.getElementById("questionForm").addEventListener(
  "submit",
  function(e) {

    e.preventDefault();

    const question = {
      id:Date.now(),
      title:document.getElementById("title").value.trim(),
      category:document.getElementById("category").value,
      author:document.getElementById("role").value,
      details:document.getElementById("details").value.trim(),
      answers:[]
    };

    questions.unshift(question);

    saveData("questions",questions);

    this.reset();

    renderHome();

    notify("Research question submitted successfully!");

    showPage("community");
  }
);

/* COMMUNITY */

function renderCommunity() {

  const search = document.getElementById(
    "communitySearch"
  ).value.toLowerCase();

  const questionHTML = questions
    .filter(q =>
      (q.title + q.details + q.category)
      .toLowerCase()
      .includes(search)
    )
    .map(q => `
      <div class="card">

        <span class="tag">${escapeHTML(q.category)}</span>

        <h3>${escapeHTML(q.title)}</h3>

        <div class="meta">
          Posted by ${escapeHTML(q.author)}
        </div>

        <p>${escapeHTML(q.details)}</p>

        <strong>${q.answers.length} response(s)</strong>

        ${q.answers.map(answer => `
          <div class="reply">${escapeHTML(answer)}</div>
        `).join("")}

        <form class="reply-form" data-id="${q.id}">

          <input class="field" name="answer" required
          placeholder="Write a helpful response...">

          <button class="btn primary" type="submit">
            Reply
          </button>

        </form>

      </div>
    `).join("");

  const discussionHTML = discussions
    .filter(d =>
      (d.title + d.details)
      .toLowerCase()
      .includes(search)
    )
    .map(d => `
      <div class="card">

        <span class="tag">Community Discussion</span>

        <h3>${escapeHTML(d.title)}</h3>

        <p>${escapeHTML(d.details)}</p>

        ${d.answers.map(a => `
          <div class="reply">${escapeHTML(a)}</div>
        `).join("")}

        <form class="discussion-reply" data-id="${d.id}">

          <input class="field" name="answer" required
          placeholder="Share your contribution...">

          <button class="btn primary" type="submit">
            Reply
          </button>

        </form>

      </div>
    `).join("");

  document.getElementById("communityList").innerHTML =
    questionHTML + discussionHTML ||
    "<p>No discussions found.</p>";
}

/* COMMUNITY REPLIES */

document.getElementById("communityList").addEventListener(
  "submit",
  function(e) {

    e.preventDefault();

    const form = e.target;

    if(
      !form.classList.contains("reply-form") &&
      !form.classList.contains("discussion-reply")
    ) return;

    const answer = form.elements.answer.value.trim();
    const id = Number(form.dataset.id);

    if(!answer) return;

    if(form.classList.contains("reply-form")) {

      const question = questions.find(q => q.id === id);

      if(question) {
        question.answers.push(answer);
        saveData("questions",questions);
      }

    } else {

      const discussion = discussions.find(d => d.id === id);

      if(discussion) {
        discussion.answers.push(answer);
        saveData("discussions",discussions);
      }
    }

    renderCommunity();
    renderHome();

    notify("Your contribution has been added!");
  }
);

/* RESEARCH RESOURCES */

function renderResources() {

  const search = document.getElementById(
    "resourceSearch"
  ).value.toLowerCase();

  const filtered = resources.filter(r =>
    (r.title + r.type + r.description)
    .toLowerCase()
    .includes(search)
  );

  document.getElementById("resourceList").innerHTML =
    filtered.map(r => `
      <div class="card">

        <span class="tag">${escapeHTML(r.type)}</span>

        <h3>${escapeHTML(r.title)}</h3>

        <p>${escapeHTML(r.description)}</p>

        <a href="${escapeHTML(r.url)}"
        target="_blank"
        rel="noopener noreferrer"
        class="btn primary">
          Open Resource ↗
        </a>

      </div>
    `).join("") || "<p>No resources found.</p>";
}

document.getElementById("resourceSearch").addEventListener(
  "input",
  renderResources
);

/* COMMUNITY SEARCH */

document.getElementById("communitySearch").addEventListener(
  "input",
  renderCommunity
);

/* REPORTING */

document.getElementById("reportForm").addEventListener(
  "submit",
  function(e) {

    e.preventDefault();

    const report = {
      type:document.getElementById("reportType").value,
      details:document.getElementById("reportDetails").value.trim(),
      date:new Date().toISOString()
    };

    const reports = loadData("reports",[]);

    reports.push(report);

    saveData("reports",reports);

    this.reset();

    notify("Report recorded for demonstration.");
  }
);

/* HTML ESCAPING */

function escapeHTML(value) {

  return String(value).replace(/[&<>"']/g,char => ({
    "&":"&amp;",
    "<":"&lt;",
    ">":"&gt;",
    '"':"&quot;",
    "'":"&#39;"
  })[char]);
}

/* INITIALISE WEBSITE */

renderHome();
renderResources();
renderCommunity();

</script>

</body>
</html>
