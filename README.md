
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
  --bg:#f3f6fa;
  --white:#ffffff;
  --text:#243b53;
  --muted:#627d98;
  --border:#e1e8f0;
}

* {
  box-sizing:border-box;
}

html {
  scroll-behavior:smooth;
}

body {
  margin:0;
  min-height:100vh;
  font-family:Arial, sans-serif;
  background:var(--bg);
  color:var(--text);
}

button,input,textarea,select {
  font:inherit;
}

button {
  cursor:pointer;
}

/* HEADER */

.header {
  width:100%;
  background:var(--navy);
  color:white;
}

.header-inner {
  max-width:1250px;
  margin:auto;
  padding:22px 25px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:15px;
}

.logo {
  font-size:25px;
  font-weight:bold;
}

.logo span {
  color:#42c4bd;
}

.header-description {
  font-size:13px;
  color:#dceaf5;
}

/* HORIZONTAL NAVIGATION */

.navigation {
  width:100%;
  background:white;
  border-bottom:1px solid var(--border);
}

.navigation-inner {
  max-width:1250px;
  margin:auto;
  padding:0 25px;
  display:flex;
  align-items:center;
  flex-wrap:wrap;
  gap:5px;
}

.nav {
  border:0;
  background:transparent;
  color:var(--text);
  padding:17px 16px;
  font-weight:bold;
  font-size:14px;
  border-bottom:3px solid transparent;
}

.nav:hover {
  color:var(--blue);
  background:#f5f9fd;
}

.nav.active {
  color:var(--blue);
  border-bottom-color:var(--teal);
}

/* PAGE CONTAINER */

.container {
  width:100%;
  max-width:1250px;
  margin:30px auto;
  padding:0 25px;
}

.page {
  display:none;
  width:100%;
}

.page.active {
  display:block;
}

/* INTRODUCTION */

.hero {
  background:linear-gradient(120deg,#102a43,#1769aa);
  border-radius:15px;
  color:white;
  padding:45px;
  margin-bottom:25px;
}

.hero-label {
  color:#83e2dc;
  font-size:12px;
  font-weight:bold;
  letter-spacing:1.5px;
}

.hero h1 {
  font-size:34px;
  margin:14px 0;
}

.hero p {
  max-width:700px;
  line-height:1.8;
  color:#e0edf7;
}

.hero-actions {
  margin-top:22px;
}

/* BUTTONS */

.btn {
  display:inline-block;
  border:0;
  padding:12px 18px;
  border-radius:7px;
  font-weight:bold;
  margin:4px 5px 4px 0;
  text-decoration:none;
}

.primary {
  background:var(--teal);
  color:white;
}

.secondary {
  background:white;
  color:var(--navy);
}

.btn:hover {
  opacity:.85;
}

/* STATISTICS */

.stats {
  display:grid;
  grid-template-columns:repeat(3,minmax(0,1fr));
  gap:18px;
  margin-bottom:25px;
}

.stat {
  background:white;
  border:1px solid var(--border);
  border-radius:12px;
  padding:22px;
}

.stat strong {
  display:block;
  font-size:30px;
  color:var(--navy);
  margin-bottom:7px;
}

.stat span {
  color:var(--muted);
  font-size:13px;
}

/* DASHBOARD PANELS */

.dashboard-grid {
  display:grid;
  grid-template-columns:repeat(2,minmax(0,1fr));
  gap:20px;
}

.panel {
  background:white;
  border:1px solid var(--border);
  border-radius:12px;
  padding:22px;
  min-width:0;
}

h2 {
  color:var(--navy);
  font-size:21px;
  margin-top:0;
}

h3 {
  color:var(--navy);
}

.page-title {
  font-size:29px;
  margin:0 0 10px;
  color:var(--navy);
}

.subtitle {
  color:var(--muted);
  line-height:1.7;
  margin-bottom:25px;
}

/* FORMS */

.field {
  display:block;
  width:100%;
  padding:13px;
  border:1px solid #d6e0ea;
  border-radius:7px;
  margin:7px 0 17px;
  background:white;
  color:var(--text);
}

textarea.field {
  min-height:120px;
  resize:vertical;
}

label {
  display:block;
  font-size:13px;
  font-weight:bold;
  color:var(--text);
}

/* CONTENT ITEMS */

.item {
  padding:14px 0;
  border-bottom:1px solid var(--border);
}

.item:last-child {
  border-bottom:0;
}

.item strong {
  color:var(--navy);
}

.meta {
  font-size:12px;
  color:var(--muted);
  margin-top:6px;
}

.tag {
  display:inline-block;
  background:#eaf4fb;
  color:var(--blue);
  padding:5px 10px;
  border-radius:20px;
  font-size:11px;
  margin-bottom:7px;
}

/* RESOURCE CARDS */

.resource-grid {
  display:grid;
  grid-template-columns:repeat(2,minmax(0,1fr));
  gap:18px;
}

.card {
  background:white;
  border:1px solid var(--border);
  border-radius:12px;
  padding:22px;
  min-width:0;
}

.card p {
  line-height:1.7;
}

.card h3 {
  margin:8px 0;
}

.card a {
  margin-top:10px;
}

/* COMMUNITY */

.reply {
  background:#f0f5f9;
  padding:12px;
  border-radius:7px;
  margin:10px 0;
  font-size:13px;
  line-height:1.6;
  overflow-wrap:anywhere;
}

.reply-form {
  display:flex;
  gap:8px;
  align-items:center;
  margin-top:15px;
}

.reply-form input {
  flex:1;
  min-width:0;
  margin:0;
}

.reply-form button {
  flex-shrink:0;
}

.notice {
  padding:16px;
  background:#eaf7f5;
  color:#176b68;
  border-radius:8px;
  line-height:1.6;
  margin-top:15px;
}

/* VERIFICATION */

.check-item {
  padding:17px 0;
  border-bottom:1px solid var(--border);
  line-height:1.7;
}

.check-item:last-child {
  border-bottom:0;
}

/* FOOTER */

footer {
  width:100%;
  margin-top:45px;
  background:var(--navy);
  color:#dceaf5;
  text-align:center;
  padding:28px 15px;
  font-size:12px;
  line-height:1.8;
}

/* NOTIFICATIONS */

#toast {
  display:none;
  position:fixed;
  bottom:20px;
  right:20px;
  max-width:calc(100% - 40px);
  background:var(--navy);
  color:white;
  padding:15px 20px;
  border-radius:8px;
  z-index:1000;
  box-shadow:0 5px 20px rgba(0,0,0,.15);
}

/* TABLET */

@media(max-width:800px) {
  .container {
    padding:0 18px;
  }

  .navigation-inner {
    padding:0 12px;
  }

  .nav {
    padding:14px 11px;
    font-size:12px;
  }

  .hero {
    padding:32px;
  }

  .dashboard-grid {
    grid-template-columns:1fr;
  }
}

/* MOBILE */

@media(max-width:550px) {

  .header-inner {
    flex-direction:column;
    align-items:flex-start;
    padding:18px;
  }

  .logo {
    font-size:22px;
  }

  .navigation-inner {
    display:flex;
    flex-wrap:nowrap;
    overflow-x:auto;
    overflow-y:hidden;
    padding:0 8px;
  }

  .nav {
    flex:0 0 auto;
    white-space:nowrap;
    padding:15px 12px;
  }

  .container {
    margin:20px auto;
    padding:0 12px;
  }

  .hero {
    padding:25px 20px;
  }

  .hero h1 {
    font-size:26px;
  }

  .hero p {
    font-size:14px;
  }

  .stats {
    grid-template-columns:1fr;
    gap:10px;
  }

  .stat {
    padding:17px;
  }

  .stat strong {
    font-size:25px;
  }

  .resource-grid {
    grid-template-columns:1fr;
  }

  .page-title {
    font-size:25px;
  }

  .panel,.card {
    padding:17px;
  }

  .reply-form {
    flex-wrap:wrap;
  }

  .reply-form input {
    flex-basis:100%;
  }
}
</style>
</head>

<body>

<!-- HEADER -->

<header class="header">
  <div class="header-inner">
    <div class="logo">Research<span>Connect</span></div>
    <div class="header-description">
      University Research Community
    </div>
  </div>
</header>

<!-- NAVIGATION -->

<nav class="navigation">
  <div class="navigation-inner">

    <button class="nav active" data-page="home">⌂ Home</button>

    <button class="nav" data-page="ask">＋ Ask a Question</button>

    <button class="nav" data-page="resources">▤ Research Resources</button>

    <button class="nav" data-page="community">◎ Community</button>

    <button class="nav" data-page="verify">✓ Verification</button>

  </div>
</nav>

<!-- MAIN CONTENT -->

<div class="container">

<!-- HOME -->

<section class="page active" id="home">

  <div class="hero">

    <div class="hero-label">
      LEARN TOGETHER · RESEARCH BETTER
    </div>

    <h1>Welcome to ResearchConnect</h1>

    <p>
      A collaborative university community connecting students,
      researchers and librarians through academic information,
      knowledge sharing and research support.
    </p>

    <div class="hero-actions">

      <button class="btn primary" onclick="showPage('ask')">
        Ask the Community
      </button>

      <button class="btn secondary" onclick="showPage('resources')">
        Explore Resources
      </button>

    </div>

  </div>

  <div class="stats">

    <div class="stat">
      <strong id="questionCount">3</strong>
      <span>Research Questions</span>
    </div>

    <div class="stat">
      <strong id="resourceCount">4</strong>
      <span>Academic Resources</span>
    </div>

    <div class="stat">
      <strong id="discussionCount">2</strong>
      <span>Community Discussions</span>
    </div>

  </div>

  <div class="dashboard-grid">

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
    Explain your academic challenge and receive contributions from the community.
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

    <div class="check-item">
      <strong>1. Authority</strong>
      <p>Who is the author? Are their qualifications and institutional affiliations known?</p>
    </div>

    <div class="check-item">
      <strong>2. Accuracy</strong>
      <p>Does the source contain evidence, references and reliable information?</p>
    </div>

    <div class="check-item">
      <strong>3. Currency</strong>
      <p>Is the information recent enough for your research topic?</p>
    </div>

    <div class="check-item">
      <strong>4. Relevance</strong>
      <p>Does the information directly address your research question?</p>
    </div>

    <div class="check-item">
      <strong>5. Purpose</strong>
      <p>Was the information created to inform, persuade, advertise or influence?</p>
    </div>

  </div>

  <div class="panel" style="margin-top:20px">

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

/* STORAGE */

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
    console.error("Storage error:",error);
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

  window.scrollTo(0,0);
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

/* DASHBOARD */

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
    `).join("") || "<p>No questions yet.</p>";

  document.getElementById("recentResources").innerHTML =
    resources.slice(0,3).map(r => `
      <div class="item">
        <strong>${escapeHTML(r.title)}</strong>
        <div class="meta">${escapeHTML(r.type)}</div>
      </div>
    `).join("");
}

/* ASK QUESTION */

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

/* RESOURCES */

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

/* INITIALISE */

renderHome();
renderResources();
renderCommunity();

</script>

</body>
</html>
