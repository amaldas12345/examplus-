
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ExamPlus | Study Smart, Score High</title>
<meta name="description" content="ExamPlus - Subject-wise exam preparation materials for school boards, JEE and Assam government jobs.">

<style>
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Arial,sans-serif;
 background:#f5f8fc;
 color:#17233b;
}
header{
 background:linear-gradient(120deg,#102a56,#2563eb);
 color:white;
 padding:20px 6%;
}
.nav{
 display:flex;
 justify-content:space-between;
 align-items:center;
 flex-wrap:wrap;
 gap:15px;
}
.logo{font-size:27px;font-weight:bold}
.logo span{color:#bfdbfe}
nav a{
 color:white;
 text-decoration:none;
 margin-left:16px;
 font-weight:bold;
 font-size:14px;
}
.hero{
 max-width:1100px;
 margin:auto;
 padding:55px 0;
}
.hero h1{
 font-size:45px;
 line-height:1.1;
 margin:0 0 15px;
}
.hero p{font-size:17px;color:#e2eaff}
.hero button{
 background:white;
 color:#102a56;
 border:0;
 padding:13px 22px;
 border-radius:8px;
 font-weight:bold;
 cursor:pointer;
}
main{
 max-width:1150px;
 margin:auto;
 padding:35px 5%;
}
h2{color:#102a56}
.tools{
 display:flex;
 gap:10px;
 flex-wrap:wrap;
 margin:20px 0;
}
input,select{
 padding:12px;
 border:1px solid #dce3ee;
 border-radius:8px;
 font-size:14px;
 background:white;
}
.tools input,.tools select{flex:1;min-width:190px}
.grid{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
 gap:18px;
}
.card{
 background:white;
 padding:19px;
 border:1px solid #e1e7ef;
 border-radius:14px;
 box-shadow:0 5px 18px #102a560b;
}
.tag{
 display:inline-block;
 background:#edf3ff;
 color:#2563eb;
 padding:5px 9px;
 border-radius:6px;
 font-size:11px;
 font-weight:bold;
}
.card h3{color:#102a56;font-size:19px}
.date{font-size:13px;color:#64748b;margin:12px 0}
.subject{
 display:flex;
 justify-content:space-between;
 align-items:center;
 gap:8px;
 border-top:1px solid #edf0f5;
 padding:10px 0;
 font-size:14px;
}
.price{color:#087443;font-weight:bold;white-space:nowrap}
.edit{
 border:0;
 background:#edf2f8;
 color:#102a56;
 padding:7px 10px;
 border-radius:6px;
 cursor:pointer;
 font-weight:bold;
}
.admin{
 background:white;
 padding:20px;
 border:1px solid #e1e7ef;
 border-radius:13px;
 margin-top:35px;
}
.admin-row{
 display:flex;
 gap:10px;
 flex-wrap:wrap;
}
.admin-row select,.admin-row input{flex:1;min-width:180px}
.save{
 background:#102a56;
 color:white;
 border:0;
 border-radius:8px;
 padding:12px 18px;
 cursor:pointer;
 font-weight:bold;
}
.notice{
 background:#fff8e7;
 border:1px solid #f4dfaa;
 padding:12px;
 border-radius:8px;
 color:#79520b;
 font-size:13px;
 margin-top:14px;
}
footer{
 background:#0d1f3d;
 color:#cbd5e1;
 text-align:center;
 padding:25px;
 margin-top:35px;
}
@media(max-width:600px){
 .hero h1{font-size:35px}
 nav a{margin-left:8px}
}
</style>
</head>

<body>

<header>
 <div class="nav">
  <div class="logo">Exam<span>Plus</span></div>
  <nav>
   <a href="#exams">Exams</a>
   <a href="#date-editor">Edit Dates</a>
   <a href="#about">About</a>
  </nav>
 </div>

 <section class="hero">
  <h1>Study Smart.<br>Score High.</h1>
  <p>Find subject-wise preparation materials for school boards, JEE and Assam government examinations.</p>
  <button onclick="document.getElementById('exams').scrollIntoView({behavior:'smooth'})">
   Explore Study Materials
  </button>
 </section>
</header>

<main>

<section id="exams">
 <h2>Explore Exam Materials</h2>
 <p>Choose your examination and subject.</p>
 <p><strong>Price: ₹500 per subject</strong></p>

 <div class="tools">
  <input id="search" placeholder="Search exam or subject...">
  <select id="category">
   <option value="all">All Categories</option>
   <option value="School Board">School Board</option>
   <option value="Engineering Entrance">Engineering Entrance</option>
   <option value="Assam Government Jobs">Assam Government Jobs</option>
   <option value="Teaching Eligibility">Teaching Eligibility</option>
  </select>
 </div>

 <div class="grid" id="examGrid"></div>
</section>

<section class="admin" id="date-editor">
 <h2>Exam Date Editor</h2>
 <p>Select an exam and update its date.</p>

 <div class="admin-row">
  <select id="examSelect"></select>
  <input type="date" id="dateInput">
  <button class="save" id="saveDate">Save Date</button>
 </div>

 <div class="notice">
  Date changes saved here are stored only in this browser.
  To publish changes for every visitor, edit the exam date
  in the JavaScript data below and upload the updated file
  to GitHub Pages.
 </div>
</section>

<section id="about">
 <h2>About ExamPlus</h2>
 <p>ExamPlus provides organised subject-wise study resources
 for students and examination candidates.</p>
 <p>All materials must be original, authorised or properly licensed.</p>
</section>

</main>

<footer>
 <strong>ExamPlus</strong> — Study Smart, Score High<br>
 © <span id="year"></span> ExamPlus. All rights reserved.
</footer>

<script>

// EDIT EXAM DATES HERE.
// Date format: YYYY-MM-DD

const exams = [

{
 id:"seba10",
 name:"SEBA Board — Class 10",
 category:"School Board",
 date:"",
 subjects:["Assamese","Social Science","General Science","English","Mathematics"]
},

{
 id:"cbse10",
 name:"CBSE Board — Class 10",
 category:"School Board",
 date:"",
 subjects:["Assamese","Social Science","Science","English","Mathematics"]
},

{
 id:"cbse12",
 name:"CBSE Board — Class 12",
 category:"School Board",
 date:"",
 subjects:["Assamese","English","Physics","Chemistry","Mathematics","Biology"]
},

{
 id:"ahsec12",
 name:"AHSEC Board — Class 12",
 category:"School Board",
 date:"",
 subjects:["Assamese","English","Physics","Chemistry","Mathematics","Biology"]
},

{
 id:"jeeMain",
 name:"JEE Main",
 category:"Engineering Entrance",
 date:"",
 subjects:["Physics"]
},

{
 id:"jeeAdvanced",
 name:"JEE Advanced",
 category:"Engineering Entrance",
 date:"",
 subjects:["Physics"]
},

{
 id:"adreGraduate",
 name:"ADRE / SLRC — Grade III Graduate",
 category:"Assam Government Jobs",
 date:"",
 subjects:["General Studies","General Knowledge","Current Affairs","Reasoning","Mathematics","English","Reading Comprehension"]
},

{
 id:"adreHslc",
 name:"ADRE / SLRC — Grade III HSSLC",
 category:"Assam Government Jobs",
 date:"",
 subjects:["General Studies","General Knowledge","Reasoning","English","Mathematics"]
},

{
 id:"adreIV",
 name:"ADRE / SLRC — Grade IV",
 category:"Assam Government Jobs",
 date:"",
 subjects:["English","Social Studies","Mathematics","General Knowledge","Mental Ability","Logical Reasoning"]
},

{
 id:"policeSI",
 name:"Assam Police — Sub-Inspector",
 category:"Assam Government Jobs",
 date:"",
 subjects:["Reasoning","Aptitude","English Comprehension","History and Culture","General Knowledge"]
},

{
 id:"policeConstable",
 name:"Assam Police — Constable UB / AB",
 category:"Assam Government Jobs",
 date:"",
 subjects:["Arithmetic","English","Reasoning","Assam History","Geography","Polity and Economy","General Knowledge","Current Affairs"]
},

{
 id:"commando",
 name:"Assam Police — Commando / Battalions",
 category:"Assam Government Jobs",
 date:"",
 subjects:["General Knowledge","Current Affairs","Reasoning","Mathematics","English","Assam History","Geography and Culture"]
},

{
 id:"tetLP",
 name:"Assam TET — Lower Primary",
 category:"Teaching Eligibility",
 date:"",
 subjects:["Child Development and Pedagogy","Language I","English","Mathematics","Environmental Studies"]
},

{
 id:"tetUP",
 name:"Assam TET — Upper Primary",
 category:"Teaching Eligibility",
 date:"",
 subjects:["Child Development and Pedagogy","Language I","English","Mathematics and Science","Social Studies"]
},

{
 id:"tetHS",
 name:"Assam TET — High School",
 category:"Teaching Eligibility",
 date:"",
 subjects:["Pedagogy","Language","English","Subject Knowledge","Teaching Aptitude"]
}

];

const savedDates = JSON.parse(
 localStorage.getItem("examplusDates") || "{}"
);

const grid = document.getElementById("examGrid");
const search = document.getElementById("search");
const category = document.getElementById("category");
const examSelect = document.getElementById("examSelect");
const dateInput = document.getElementById("dateInput");

function getDate(exam){
 return Object.prototype.hasOwnProperty.call(savedDates,exam.id)
 ? savedDates[exam.id] : exam.date;
}

function formatDate(value){
 if(!value) return "Date to be announced";
 return new Date(value+"T00:00:00").toLocaleDateString(
  "en-IN",
  {day:"numeric",month:"long",year:"numeric"}
 );
}

function render(){

 const query = search.value.toLowerCase().trim();
 const selectedCategory = category.value;

 const filtered = exams.filter(exam => {

  const categoryMatch =
   selectedCategory === "all" ||
   exam.category === selectedCategory;

  const searchMatch =
   exam.name.toLowerCase().includes(query) ||
   exam.subjects.some(s=>s.toLowerCase().includes(query));

  return categoryMatch && searchMatch;
 });

 grid.innerHTML = filtered.map(exam => `

  <article class="card">

   <span class="tag">${exam.category}</span>

   <button class="edit"
    style="float:right"
    onclick="chooseExam('${exam.id}')">
    Edit Date
   </button>

   <h3>${exam.name}</h3>

   <div class="date">
    Exam Date: <strong>${formatDate(getDate(exam))}</strong>
   </div>

   <div>
    ${exam.subjects.map(subject => `
     <div class="subject">
      <span>${subject}</span>
      <span class="price">₹500</span>
     </div>
    `).join("")}
   </div>

  </article>

 `).join("");

 if(filtered.length===0){
  grid.innerHTML="<p>No matching exam or subject found.</p>";
 }

}

function loadDate(){
 const exam = exams.find(e=>e.id===examSelect.value);
 dateInput.value = exam ? getDate(exam) : "";
}

examSelect.innerHTML = exams.map(exam=>`
 <option value="${exam.id}">${exam.name}</option>
`).join("");

examSelect.addEventListener("change",loadDate);

window.chooseExam = function(id){
 examSelect.value=id;
 loadDate();
 document.getElementById("date-editor").scrollIntoView({
  behavior:"smooth"
 });
};

document.getElementById("saveDate").addEventListener("click",()=>{

 savedDates[examSelect.value]=dateInput.value;

 localStorage.setItem(
  "examplusDates",
  JSON.stringify(savedDates)
 );

 render();
 alert("Date saved in this browser.");

});

search.addEventListener("input",render);
category.addEventListener("change",render);

document.getElementById("year").textContent =
 new Date().getFullYear();

loadDate();
render();

</script>

</body>
</html>
