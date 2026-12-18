

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>CODEFLEX AI | Smart Career Platform</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/mammoth/1.8.0/mammoth.browser.min.js"></script>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
:root{--blue:#2563eb;--dark:#142b52;--light:#eff6ff;--text:#1e293b;--muted:#64748b}
body{background:#f4f7fc;color:var(--text)}
button,input,textarea{font:inherit}
button{cursor:pointer;border:0}
.hidden{display:none!important}
.primary{background:var(--blue);color:white;padding:12px 18px;border-radius:9px;font-weight:bold}
.primary:hover{background:#1d4ed8}
.secondary{background:#eaf1ff;color:var(--blue);padding:11px 16px;border-radius:9px;font-weight:bold}
.danger{background:#fee2e2;color:#b91c1c;padding:10px 15px;border-radius:8px}
.muted{color:var(--muted)}
.small{font-size:13px}
header{height:70px;background:white;display:flex;align-items:center;justify-content:space-between;padding:0 5%;box-shadow:0 2px 12px #dce5f5;position:sticky;top:0;z-index:10}
.logo{font-size:23px;font-weight:900;color:var(--blue)}
.logo span{color:var(--dark)}
.user-info{display:flex;align-items:center;gap:12px}
.avatar{width:38px;height:38px;border-radius:50%;background:#dbeafe;color:var(--blue);display:grid;place-items:center;font-weight:bold}
.auth-wrap{min-height:100vh;display:grid;place-items:center;padding:20px;background:linear-gradient(135deg,#eaf2ff,#fff)}
.auth-card{background:white;padding:35px;border-radius:18px;width:100%;max-width:420px;box-shadow:0 10px 40px #cbd5e1}
.auth-card h1{color:var(--blue);margin-bottom:10px}
.field{margin:16px 0}
.field label{display:block;font-weight:bold;font-size:14px;margin-bottom:8px}
.field input,.field textarea,.field select{width:100%;padding:13px;border:1px solid #cbd5e1;border-radius:9px;outline:none;background:white}
.field input:focus,.field textarea:focus{border-color:var(--blue)}
.auth-card button{width:100%;margin-top:10px}
.switch{text-align:center;margin-top:20px;font-size:14px}
.switch a{color:var(--blue);font-weight:bold;cursor:pointer}
.layout{display:flex;min-height:calc(100vh - 70px)}
.sidebar{width:245px;background:var(--dark);color:white;padding:25px 15px;flex-shrink:0}
.sidebar h3{padding:10px 13px;color:#93c5fd;font-size:13px}
.nav{display:flex;gap:12px;align-items:center;padding:13px;border-radius:9px;margin:5px 0;cursor:pointer;color:#dbeafe;font-size:14px}
.nav:hover,.nav.active{background:#294b7e;color:white}
.main{flex:1;padding:30px;min-width:0}
.page{display:none}
.page.active{display:block}
.heading{margin-bottom:23px}
.heading h1{font-size:27px;color:var(--dark);margin-bottom:7px}
.cards{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:18px;margin-bottom:23px}
.stat,.panel{background:white;padding:23px;border-radius:14px;box-shadow:0 3px 16px #e2e8f0;margin-bottom:18px}
.stat .number{font-size:30px;color:var(--blue);font-weight:800;margin:13px 0 5px}
.stat p{font-size:13px;color:var(--muted)}
.panel h2{font-size:19px;margin-bottom:18px;color:var(--dark)}
.quick{display:grid;grid-template-columns:repeat(2,1fr);gap:15px}
.quick button{text-align:left;padding:20px;background:#eff6ff;border-radius:12px;color:var(--dark);line-height:1.8}
.quick button:hover{background:#dbeafe}
.upload{border:2px dashed #60a5fa;background:#eff6ff;padding:35px;text-align:center;border-radius:12px;cursor:pointer}
.upload input{display:none}
textarea{width:100%;padding:14px;border:1px solid #cbd5e1;border-radius:9px;min-height:140px;resize:vertical}
.action{width:100%;margin-top:15px}
.tag{display:inline-block;padding:8px 12px;margin:4px;border-radius:20px;background:#dcfce7;color:#166534;font-size:13px}
.tag.missing{background:#fee2e2;color:#991b1b}
.scorebox{padding:24px;text-align:center;background:#eff6ff;border-radius:12px}
.score{font-size:48px;font-weight:900;color:var(--blue)}
.progress{height:12px;background:#dbeafe;border-radius:20px;margin-top:15px;overflow:hidden}
.progress div{height:100%;background:var(--blue);width:0;transition:width .5s}
.result-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.chat-area{height:380px;overflow:auto;padding:15px;background:#f8fafc;border-radius:10px;margin-bottom:15px}
.message{padding:12px 15px;border-radius:12px;margin:10px 0;max-width:85%;white-space:pre-wrap;line-height:1.5}
.bot{background:#eaf1ff;color:#1e3a8a}
.me{background:#2563eb;color:white;margin-left:auto}
.chat-controls{display:flex;gap:10px}
.chat-controls input{flex:1;min-width:0;padding:13px;border:1px solid #cbd5e1;border-radius:9px}
.history-item{padding:15px;border-bottom:1px solid #e2e8f0;display:flex;justify-content:space-between;gap:12px;align-items:center}
.history-item strong{display:block;margin-bottom:6px}
.notice{background:#fff7ed;color:#9a3412;border:1px solid #fed7aa;padding:13px;border-radius:9px;line-height:1.6;font-size:13px;margin:12px 0}
.success{background:#ecfdf5;color:#166534;padding:12px;border-radius:9px}
footer{text-align:center;padding:25px;color:#94a3b8}
@media(max-width:850px){
 .sidebar{width:65px;padding:15px 7px}
 .sidebar h3,.nav span{display:none}
 .nav{justify-content:center;font-size:20px}
 .main{padding:18px}
 .cards{grid-template-columns:1fr 1fr}
}
@media(max-width:550px){
 header{padding:0 15px}
 .logo{font-size:19px}
 .main{padding:12px}
 .cards,.result-grid,.quick{grid-template-columns:1fr}
 .heading h1{font-size:23px}
 .auth-card{padding:25px}
 .history-item{align-items:flex-start;flex-direction:column}
}
</style>
</head>

<body>

<!-- LOGIN -->
<section id="loginScreen" class="auth-wrap">
<div class="auth-card">
 <div class="logo">CODEFLEX <span>AI.</span></div>
 <h1 style="margin-top:25px">Welcome Back!</h1>
 <p class="muted">Login to your career dashboard</p>
 <form onsubmit="login(event)">
  <div class="field"><label>Email Address</label><input id="loginEmail" type="email" required placeholder="Enter email"></div>
  <div class="field"><label>Password</label><input id="loginPassword" type="password" required placeholder="Enter password"></div>
  <button class="primary">Login</button>
 </form>
 <button class="secondary" onclick="googleInfo()">Continue with Google</button>
 <p class="switch">Don't have an account? <a onclick="showSignup()">Sign Up</a></p>
 <p class="small muted" style="margin-top:18px">Demo authentication uses this browser's local storage.</p>
</div>
</section>

<!-- SIGNUP -->
<section id="signupScreen" class="auth-wrap hidden">
<div class="auth-card">
 <div class="logo">CODEFLEX <span>AI.</span></div>
 <h1 style="margin-top:25px">Create Account</h1>
 <p class="muted">Start your career journey today</p>
 <form onsubmit="signup(event)">
  <div class="field"><label>Full Name</label><input id="signupName" required placeholder="Your name"></div>
  <div class="field"><label>Email Address</label><input id="signupEmail" type="email" required placeholder="Your email"></div>
  <div class="field"><label>Password</label><input id="signupPassword" type="password" minlength="8" required placeholder="Minimum 8 characters"></div>
  <button class="primary">Create Account</button>
 </form>
 <p class="switch">Already registered? <a onclick="showLogin()">Login</a></p>
</div>
</section>

<!-- APPLICATION -->
<div id="app" class="hidden">
<header>
 <div class="logo">CODEFLEX <span>AI.</span></div>
 <div class="user-info">
  <div class="avatar" id="topAvatar">U</div>
  <strong id="topName">User</strong>
  <button class="danger small" onclick="logout()">Logout</button>
 </div>
</header>

<div class="layout">
<aside class="sidebar">
 <h3>MAIN MENU</h3>
 <div class="nav active" onclick="showPage('dashboard',this)">🏠 <span>Dashboard</span></div>
 <div class="nav" onclick="showPage('analyzer',this)">📄 <span>Resume Analyzer</span></div>
 <div class="nav" onclick="showPage('career',this)">🤖 <span>Career Assistant</span></div>
 <div class="nav" onclick="showPage('history',this)">📚 <span>Analysis History</span></div>
 <h3>ACCOUNT</h3>
 <div class="nav" onclick="showPage('profile',this)">👤 <span>My Profile</span></div>
 <div class="nav" onclick="showPage('settings',this)">⚙️ <span>Settings</span></div>
</aside>

<main class="main">

<!-- DASHBOARD -->
<section id="dashboard" class="page active">
 <div class="heading">
  <h1>Welcome, <span id="welcomeName">User</span> 👋</h1>
  <p class="muted">Your AI-powered career dashboard</p>
 </div>
 <div class="cards">
  <div class="stat"><span>📄 Total Analyses</span><div class="number" id="totalAnalyses">0</div><p>Resume reports saved</p></div>
  <div class="stat"><span>🎯 Latest Match</span><div class="number" id="latestScore">0%</div><p>Latest resume score</p></div>
  <div class="stat"><span>💡 Career Assistant</span><div class="number">AI</div><p>Career guidance available</p></div>
 </div>
 <div class="panel">
  <h2>Quick Actions</h2>
  <div class="quick">
   <button onclick="showPage('analyzer')">📄 <strong>Analyze Resume</strong><br><span class="muted">Upload and analyze your resume</span></button>
   <button onclick="showPage('career')">🤖 <strong>Ask Career AI</strong><br><span class="muted">Get career advice and guidance</span></button>
   <button onclick="showPage('history')">📚 <strong>View History</strong><br><span class="muted">See your previous analyses</span></button>
   <button onclick="showPage('profile')">👤 <strong>My Profile</strong><br><span class="muted">Manage your account details</span></button>
  </div>
 </div>
 <div class="panel"><h2>Recent Activity</h2><div id="recentActivity" class="muted">No activity yet.</div></div>
</section>

<!-- RESUME ANALYZER -->
<section id="analyzer" class="page">
 <div class="heading"><h1>AI Resume Analyzer</h1><p class="muted">Analyze your resume against your target job.</p></div>
 <div class="panel">
  <h2>1. Upload Resume</h2>
  <label class="upload">
   <input type="file" id="resumeFile" accept=".pdf,.docx,.txt">
   <div style="font-size:38px">☁️</div>
   <strong>Click here to upload resume</strong>
   <p class="muted small" style="margin-top:8px">PDF, DOCX or TXT • Maximum 5 MB</p>
   <p id="fileLabel" style="color:#2563eb;margin-top:10px">No file selected</p>
  </label>
  <p id="fileStatus" class="small muted" style="margin-top:10px"></p>
 </div>
 <div class="panel">
  <h2>2. Job Description</h2>
  <textarea id="jobInput" placeholder="Paste the target job description here..."></textarea>
  <button class="primary action" id="analyzeButton" onclick="analyzeResume()">✨ Analyze with Gemini AI</button>
  <p class="small muted" style="margin-top:12px">Add your Gemini API key in Settings to enable AI analysis. Without it, local keyword analysis is used.</p>
 </div>
 <div id="analysisResults" class="hidden">
  <div class="panel">
   <h2>📊 Analysis Results</h2>
   <div class="result-grid">
    <div class="scorebox"><div class="score" id="matchScore">0%</div><strong>Job Match Score</strong><div class="progress"><div id="scoreBar"></div></div></div>
    <div class="scorebox"><div class="score" id="detectedCount">0</div><strong>Detected Skills</strong></div>
   </div>
  </div>
  <div class="panel"><h2>✅ Matched Skills</h2><div id="matched"></div></div>
  <div class="panel"><h2>⚠️ Missing Skills</h2><div id="missing"></div></div>
  <div class="panel"><h2>💡 AI Feedback & Suggestions</h2><div id="feedback"></div></div>
  <div class="panel"><h2>📝 Resume Summary</h2><p id="resumeSummary" style="line-height:1.7"></p></div>
  <button class="primary" onclick="downloadReport()">⬇ Download Report</button>
 </div>
</section>

<!-- CAREER CHATBOT -->
<section id="career" class="page">
 <div class="heading"><h1>Career Assistant 🤖</h1><p class="muted">Ask anything about your career, skills and interviews.</p></div>
 <div class="panel">
  <h2>CODEFLEX AI Assistant</h2>
  <div class="notice">Connect your Gemini API key in Settings for AI responses. Otherwise, a basic demo assistant is used.</div>
  <div class="chat-area" id="chatMessages">
   <div class="message bot">Hello! 👋 I'm your CODEFLEX Career Assistant. Ask me about resumes, interviews, programming, jobs or career planning!</div>
  </div>
  <div class="chat-controls">
   <input id="chatInput" placeholder="Ask your career question..." onkeydown="if(event.key==='Enter')sendChat()">
   <button class="primary" onclick="sendChat()">Send</button>
  </div>
 </div>
</section>

<!-- HISTORY -->
<section id="history" class="page">
 <div class="heading"><h1>Analysis History</h1><p class="muted">Your previously saved reports.</p></div>
 <div class="panel">
  <h2>Previous Analyses</h2>
  <div id="historyList"></div>
  <button class="danger" onclick="clearHistory()">Clear All History</button>
 </div>
</section>

<!-- PROFILE -->
<section id="profile" class="page">
 <div class="heading"><h1>My Profile</h1><p class="muted">Manage your personal information.</p></div>
 <div class="panel">
  <h2>Personal Details</h2>
  <div class="field"><label>Full Name</label><input id="profileName"></div>
  <div class="field"><label>Email</label><input id="profileEmail" disabled></div>
  <div class="field"><label>Career Goal</label><input id="careerGoal" placeholder="e.g. Frontend Developer"></div>
  <button class="primary" onclick="saveProfile()">Save Profile</button>
 </div>
</section>

<!-- SETTINGS -->
<section id="settings" class="page">
 <div class="heading"><h1>Settings ⚙️</h1><p class="muted">Configure your application.</p></div>
 <div class="panel">
  <h2>Gemini AI Configuration</h2>
  <div class="notice">⚠️ GitHub Pages is a public frontend. A Gemini API key entered here can be exposed to anyone who can inspect your browser or local storage. This is for personal testing only. Never use a production or private key here.</div>
  <div class="field"><label>Gemini API Key</label><input type="password" id="apiKey" placeholder="Paste your Gemini API key"></div>
  <div class="field"><label>Gemini Model</label>
   <select id="modelName">
    <option value="gemini-3.5-flash-lite">Gemini 3.5 Flash-lite</option>
    <option value="gemini-2.5-flash">Gemini 2.5 Flash</option>
   </select>
  </div>
  <button class="primary" onclick="saveSettings()">Save AI Settings</button>
  <p id="settingsMessage" class="small" style="margin-top:12px"></p>
 </div>
 <div class="panel">
  <h2>Application Information</h2>
  <p class="muted">CODEFLEX AI - Smart Career Platform</p>
  <p class="muted small" style="margin-top:10px">Version 2.0 | HTML, CSS, JavaScript</p>
 </div>
</section>

</main>
</div>
<footer>© 2026 CODEFLEX AI | Smart Career Platform</footer>
</div>

<script>
// ======================================
// CODEFLEX AI - APPLICATION
// ======================================

const DB = "codeflex_users_v2";
const SESSION = "codeflex_session_v2";
const HISTORY = "codeflex_history_v2";
const SETTINGS = "codeflex_settings_v2";

let currentUser = null;
let resumeText = "";
let latestReport = null;

const skillList = [
"html","css","javascript","typescript","react","angular","vue",
"node.js","express","python","java","c++","sql","mysql",
"mongodb","firebase","php","django","flask","machine learning",
"artificial intelligence","deep learning","data analysis",
"power bi","excel","tableau","aws","azure","docker","git",
"github","rest api","communication","leadership",
"problem solving","teamwork","project management","figma",
"ui/ux","bootstrap","tailwind","next.js","data structures",
"algorithms","testing","cybersecurity","linux","c","c#",
"spring boot","tensorflow","pytorch","pandas","numpy"
];

function getUsers(){return JSON.parse(localStorage.getItem(DB)||"[]")}
function saveUsers(users){localStorage.setItem(DB,JSON.stringify(users))}
function getHistory(){return JSON.parse(localStorage.getItem(HISTORY)||"[]")}
function saveHistory(h){localStorage.setItem(HISTORY,JSON.stringify(h))}
function getSettings(){return JSON.parse(localStorage.getItem(SETTINGS)||"{}")}

function showSignup(){
 loginScreen.classList.add("hidden");
 signupScreen.classList.remove("hidden");
}
function showLogin(){
 signupScreen.classList.add("hidden");
 loginScreen.classList.remove("hidden");
}

async function hashPassword(password,salt){
 const data=new TextEncoder().encode(salt+password);
 const result=await crypto.subtle.digest("SHA-256",data);
 return Array.from(new Uint8Array(result)).map(x=>x.toString(16).padStart(2,"0")).join("");
}

async function signup(e){
 e.preventDefault();
 const name=signupName.value.trim();
 const email=signupEmail.value.trim().toLowerCase();
 const password=signupPassword.value;

 if(password.length<8){alert("Password must contain at least 8 characters.");return}
 const users=getUsers();
 if(users.some(u=>u.email===email)){alert("Email already registered!");return}

 const salt=crypto.randomUUID();
 const passwordHash=await hashPassword(password,salt);
 users.push({name,email,salt,passwordHash,goal:""});
 saveUsers(users);
 alert("Account created successfully! Please login.");
 e.target.reset();
 showLogin();
}

async function login(e){
 e.preventDefault();
 const email=loginEmail.value.trim().toLowerCase();
 const password=loginPassword.value;
 const user=getUsers().find(u=>u.email===email);

 if(!user){alert("Account not found. Please sign up.");return}
 const hash=await hashPassword(password,user.salt);
 if(hash!==user.passwordHash){alert("Incorrect password.");return}

 localStorage.setItem(SESSION,email);
 startApp(user);
}

function googleInfo(){
 alert("Google Sign-In needs a Google OAuth Client ID and Google Identity Services configuration. This demo button does not authenticate users. Configure real Google OAuth through an approved authentication provider for production.");
}

function startApp(user){
 currentUser=user;
 loginScreen.classList.add("hidden");
 signupScreen.classList.add("hidden");
 app.classList.remove("hidden");

 topName.textContent=user.name;
 welcomeName.textContent=user.name;
 topAvatar.textContent=user.name.charAt(0).toUpperCase();
 profileName.value=user.name;
 profileEmail.value=user.email;
 careerGoal.value=user.goal||"";

 const settings=getSettings();
 apiKey.value=settings.apiKey||"";
 modelName.value=settings.model||"gemini-2.5-flash";

 updateDashboard();
 renderHistory();
}

function logout(){
 localStorage.removeItem(SESSION);
 currentUser=null;
 app.classList.add("hidden");
 loginScreen.classList.remove("hidden");
 loginPassword.value="";
}

function showPage(id,el){
 document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
 document.getElementById(id).classList.add("active");
 document.querySelectorAll(".nav").forEach(n=>n.classList.remove("active"));
 if(el)el.classList.add("active");
 if(id==="history")renderHistory();
 if(id==="dashboard")updateDashboard();
}

function saveProfile(){
 const users=getUsers();
 const user=users.find(u=>u.email===currentUser.email);
 if(!user)return;
 user.name=profileName.value.trim()||user.name;
 user.goal=careerGoal.value.trim();
 saveUsers(users);
 currentUser=user;
 startApp(user);
 alert("Profile updated!");
}

function saveSettings(){
 const settings={
  apiKey:apiKey.value.trim(),
  model:modelName.value
 };
 localStorage.setItem(SETTINGS,JSON.stringify(settings));
 settingsMessage.textContent="Settings saved in this browser.";
 settingsMessage.style.color="green";
}

function updateDashboard(){
 const h=getHistory().filter(x=>x.email===currentUser.email);
 totalAnalyses.textContent=h.length;
 latestScore.textContent=h.length?h[0].score+"%":"0%";
 recentActivity.innerHTML=h.length
 ?h.slice(0,3).map(x=>`<p style="padding:10px 0;border-bottom:1px solid #eee">${escapeHTML(x.date)} — ${x.score}% match</p>`).join("")
 : "No activity yet.";
}

// ======================================
// RESUME FILE EXTRACTION
// ======================================

resumeFile.addEventListener("change",async function(){
 const file=this.files[0];
 if(!file)return;

 if(file.size>5*1024*1024){
  alert("Maximum file size is 5 MB.");
  this.value="";
  return;
 }

 fileLabel.textContent=file.name;
 fileStatus.textContent="Reading resume...";

 try{
  const ext=file.name.split(".").pop().toLowerCase();

  if(ext==="txt"){
   resumeText=await file.text();
  }
  else if(ext==="pdf"){
   if(!window.pdfjsLib)throw Error("PDF library failed to load.");
   pdfjsLib.GlobalWorkerOptions.workerSrc="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";
   const data=new Uint8Array(await file.arrayBuffer());
   const pdf=await pdfjsLib.getDocument({data}).promise;
   let pages=[];
   for(let i=1;i<=pdf.numPages;i++){
    const page=await pdf.getPage(i);
    const content=await page.getTextContent();
    pages.push(content.items.map(x=>x.str).join(" "));
   }
   resumeText=pages.join("\n");
  }
  else if(ext==="docx"){
   if(!window.mammoth)throw Error("DOCX library failed to load.");
   const result=await mammoth.extractRawText({arrayBuffer:await file.arrayBuffer()});
   resumeText=result.value;
  }
  else throw Error("Unsupported file type.");

  if(!resumeText.trim())throw Error("No readable text found. Scanned PDFs need OCR.");
  fileStatus.textContent="✓ Resume loaded successfully!";
  fileStatus.style.color="green";
 }catch(err){
  resumeText="";
  fileStatus.textContent=err.message;
  fileStatus.style.color="red";
 }
});

function escapeHTML(s){
 return String(s).replace(/[&<>"']/g,c=>({
 "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
 })[c]);
}

function findSkills(text){
 const normalized=text.toLowerCase();
 return skillList.filter(s=>{
  const escaped=s.replace(/[.*+?^${}()|[\]\\]/g,"\\$&");
  return new RegExp("(^|[^a-z0-9])"+escaped+"($|[^a-z0-9])","i").test(normalized);
 });
}

// ======================================
// GEMINI API
// ======================================

async function askGemini(prompt){
 const settings=getSettings();
 if(!settings.apiKey)return null;

 const model=settings.model||"gemini-2.5-flash";
 const url="https://generativelanguage.googleapis.com/v1beta/models/"+encodeURIComponent(model)+":generateContent";

 const response=await fetch(url,{
  method:"POST",
  headers:{
   "Content-Type":"application/json",
   "x-goog-api-key":settings.apiKey
  },
  body:JSON.stringify({
   contents:[{parts:[{text:prompt}]}],
   generationConfig:{temperature:0.4,maxOutputTokens:2500}
  })
 });

 const data=await response.json();
 if(!response.ok)throw Error(data.error?.message||"Gemini API request failed.");
 return data.candidates?.[0]?.content?.parts?.map(p=>p.text||"").join("\n")||"No response received.";
}

// ======================================
// RESUME ANALYSIS
// ======================================

async function analyzeResume(){
 const job=jobInput.value.trim();
 if(!resumeText){alert("Upload your resume first!");return}
 if(!job){alert("Enter the job description!");return}

 analyzeButton.disabled=true;
 analyzeButton.textContent="Analyzing...";

 try{
  const resumeSkills=findSkills(resumeText);
  const jobSkills=findSkills(job);
  const matched=jobSkills.filter(s=>resumeSkills.includes(s));
  const missing=jobSkills.filter(s=>!resumeSkills.includes(s));
  let score=jobSkills.length?Math.round(matched.length/jobSkills.length*100):0;

  let aiFeedback="";

  const prompt=`
You are a professional resume reviewer and career coach.

Analyze this resume against the job description.

RESUME:
${resumeText.slice(0,14000)}

JOB DESCRIPTION:
${job.slice(0,6000)}

Provide:
1. Professional resume summary.
2. Resume strengths.
3. Weaknesses and improvements.
4. Missing job skills.
5. ATS optimization suggestions.
6. Specific interview preparation tips.

Be honest. Never invent qualifications or experience.
Use clear headings and practical advice.
`;

  try{
   aiFeedback=await askGemini(prompt);
  }catch(err){
   aiFeedback="Gemini error: "+err.message+"\n\nShowing local keyword analysis instead.";
  }

  const suggestions=[
   missing.length?"Consider developing or highlighting relevant skills: "+missing.join(", "):"Your detected job keywords are well matched.",
   !/experience|worked|developed|built/i.test(resumeText)?"Add practical work or project experience.":"",
   !/\b\d+%|\b\d+\s*(users|clients|projects|years)\b/i.test(resumeText)?"Add measurable achievements and project results.":"",
   !/education|degree|bachelor|master|university|college/i.test(resumeText)?"Clearly mention your educational qualifications.":"",
   !/project/i.test(resumeText)?"Add relevant academic or personal projects.":""
  ].filter(Boolean);

  const localFeedback=suggestions.map(s=>"• "+s).join("\n");
  const summary=`Your resume contains ${resumeSkills.length} detected skills. ${matched.length} job-related skills matched and ${missing.length} were not found. Keyword match score: ${score}%.`;

  renderAnalysis(score,resumeSkills,matched,missing,aiFeedback||localFeedback,summary);

  latestReport={
   email:currentUser.email,
   date:new Date().toLocaleString(),
   score,
   matched,
   missing,
   feedback:aiFeedback||localFeedback,
   summary
  };

  const history=getHistory();
  history.unshift(latestReport);
  saveHistory(history.slice(0,50));
  updateDashboard();
  renderHistory();

 }catch(err){
  alert("Analysis failed: "+err.message);
 }finally{
  analyzeButton.disabled=false;
  analyzeButton.textContent="✨ Analyze with Gemini AI";
 }
}

function renderAnalysis(score,all,matched,missing,feedback,summary){
 analysisResults.classList.remove("hidden");
 matchScore.textContent=score+"%";
 detectedCount.textContent=all.length;
 scoreBar.style.width=score+"%";

 document.getElementById("matched").innerHTML=matched.length
 ?matched.map(s=>`<span class="tag">${escapeHTML(s)}</span>`).join("")
 :"<p>No matched skills found.</p>";

 document.getElementById("missing").innerHTML=missing.length
 ?missing.map(s=>`<span class="tag missing">${escapeHTML(s)}</span>`).join("")
 :"<p>All detected job skills are present!</p>";

 document.getElementById("feedback").textContent=feedback;
 document.getElementById("feedback").style.whiteSpace="pre-wrap";
 resumeSummary.textContent=summary;
 analysisResults.scrollIntoView({behavior:"smooth"});
}

function downloadReport(){
 if(!latestReport){alert("Analyze a resume first.");return}
 const content=`CODEFLEX AI - RESUME ANALYSIS

Date: ${latestReport.date}
Match Score: ${latestReport.score}%

Matched Skills:
${latestReport.matched.join(", ")}

Missing Skills:
${latestReport.missing.join(", ")}

AI Feedback:
${latestReport.feedback}

Summary:
${latestReport.summary}
`;
 const blob=new Blob([content],{type:"text/plain"});
 const a=document.createElement("a");
 a.href=URL.createObjectURL(blob);
 a.download="CODEFLEX_AI_Report.txt";
 a.click();
 URL.revokeObjectURL(a.href);
}

// ======================================
// CAREER ASSISTANT CHATBOT
// ======================================

function addMessage(message,type){
 const div=document.createElement("div");
 div.className="message "+type;
 div.textContent=message;
 chatMessages.appendChild(div);
 chatMessages.scrollTop=chatMessages.scrollHeight;
}

async function sendChat(){
 const message=chatInput.value.trim();
 if(!message)return;

 chatInput.value="";
 addMessage(message,"me");

 const loading=document.createElement("div");
 loading.className="message bot";
 loading.textContent="Thinking...";
 chatMessages.appendChild(loading);
 chatMessages.scrollTop=chatMessages.scrollHeight;

 try{
  let answer=await askGemini(
   "You are CODEFLEX AI, a helpful career assistant. Give practical and honest career advice.\nUser question: "+message
  );

  if(!answer){
   answer="I'm running in demo mode. Please add a Gemini API key in Settings to enable AI answers. You can ask about resume preparation, interviews, programming skills and career planning once connected.";
  }

  loading.textContent=answer;
 }catch(err){
  loading.textContent="Unable to connect to Gemini: "+err.message;
 }
}

// ======================================
// HISTORY
// ======================================

function renderHistory(){
 if(!currentUser)return;
 const h=getHistory().filter(x=>x.email===currentUser.email);
 historyList.innerHTML=h.length?h.map((item,index)=>`
  <div class="history-item">
   <div>
    <strong>Resume Analysis #${h.length-index}</strong>
    <span class="muted small">${escapeHTML(item.date)}</span>
   </div>
   <div><strong style="color:#2563eb">${item.score}%</strong></div>
   <button class="secondary small" onclick="viewHistory(${index})">View</button>
  </div>
 `).join(""):"<p class='muted'>No analysis history available.</p>";
}

function viewHistory(index){
 const h=getHistory().filter(x=>x.email===currentUser.email);
 const item=h[index];
 if(!item)return;
 latestReport=item;
 renderAnalysis(item.score,[...item.matched,...item.missing],item.matched,item.missing,item.feedback,item.summary);
 showPage("analyzer");
}

function clearHistory(){
 if(!confirm("Delete all your analysis history?"))return;
 saveHistory(getHistory().filter(x=>x.email!==currentUser.email));
 renderHistory();
 updateDashboard();
}

// ======================================
// SESSION RESTORE
// ======================================

window.addEventListener("DOMContentLoaded",()=>{
 const email=localStorage.getItem(SESSION);
 if(email){
  const user=getUsers().find(u=>u.email===email);
  if(user)startApp(user);
  else localStorage.removeItem(SESSION);
 }
});

</script>
</body>
</html>
