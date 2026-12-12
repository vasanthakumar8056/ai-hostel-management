
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>AI Hostel Management</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;font-family:Arial,sans-serif;
 background:#f1f5f9;color:#172554
}
header{
 background:#123b70;color:white;
 padding:20px;text-align:center
}
nav{
 display:flex;overflow-x:auto;
 background:#1e293b;gap:3px;padding:7px
}
nav button{
 color:white;background:none;border:0;
 padding:13px;white-space:nowrap;cursor:pointer
}
nav button.active,nav button:hover{background:#2563eb}
.container{max-width:1000px;margin:auto;padding:12px}
.page{display:none}
.page.active{display:block}
.card{
 background:white;padding:17px;margin:12px 0;
 border-radius:12px;box-shadow:0 2px 8px #0001
}
h2{color:#123b70;margin-top:0}
input,select,textarea{
 width:100%;padding:12px;margin:7px 0 12px;
 border:1px solid #cbd5e1;border-radius:7px;
 font-size:15px
}
button{cursor:pointer}
.btn{
 background:#2563eb;color:white;border:0;
 padding:11px 15px;border-radius:7px;margin:3px
}
.red{background:#dc2626}
.green{background:#16a34a}
.orange{background:#d97706}
.stat{
 display:inline-block;background:#dbeafe;
 padding:15px;margin:5px;border-radius:9px;
 min-width:125px
}
.item{padding:12px 0;border-bottom:1px solid #ddd}
.small{color:#64748b;font-size:13px}
.tag{
 display:inline-block;padding:5px 9px;
 border-radius:15px;background:#dbeafe;
 font-size:12px
}
table{width:100%;border-collapse:collapse}
td,th{padding:10px;border-bottom:1px solid #ddd;text-align:left}
.tablewrap{overflow-x:auto}
footer{text-align:center;padding:20px;color:#64748b}
</style>
</head>

<body>

<header>
<h1>🏨 AI HOSTEL MANAGEMENT</h1>
<p>Smart Hostel Administration System</p>
</header>

<nav id="nav">
<button class="active" onclick="showPage('home',this)">Dashboard</button>
<button onclick="showPage('students',this)">Students</button>
<button onclick="showPage('rooms',this)">Rooms</button>
<button onclick="showPage('attendance',this)">Attendance</button>
<button onclick="showPage('fees',this)">Fees</button>
<button onclick="showPage('complaints',this)">Complaints</button>
<button onclick="showPage('notices',this)">Notices</button>
<button onclick="showPage('reports',this)">Reports</button>
</nav>

<div class="container">

<!-- DASHBOARD -->
<section id="home" class="page active">
<div class="card">
<h2>📊 Hostel Dashboard</h2>
<div class="stat">Students<br><b id="sc">0</b></div>
<div class="stat">Rooms<br><b id="rc">0</b></div>
<div class="stat">Complaints<br><b id="cc">0</b></div>
<div class="stat">Pending Fees<br>₹<b id="fc">0</b></div>
<div class="stat">Notices<br><b id="nc">0</b></div>
</div>
<div class="card">
<h2>Welcome, Hostel Administrator!</h2>
<p>Manage hostel activities from one application.</p>
<p id="today"></p>
</div>
<div class="card">
<h2>Recent Activity</h2>
<div id="recent"></div>
</div>
</section>

<!-- STUDENTS -->
<section id="students" class="page">
<div class="card">
<h2>👨‍🎓 Student Registration</h2>
<form id="studentForm">
<label>Student ID</label>
<input id="sid" required placeholder="Example: 101">
<label>Student Name</label>
<input id="sname" required placeholder="Student name">
<label>Department</label>
<input id="dept" required placeholder="AI & DS">
<label>Class / Year</label>
<input id="year" required placeholder="2nd Year">
<label>Room Number</label>
<select id="sroom" required></select>
<label>Total Hostel Fee (₹)</label>
<input id="totalFee" type="number" min="0" value="30000" required>
<button class="btn" id="studentSubmit">Register Student</button>
<button type="button" class="btn red" onclick="cancelEdit()">Cancel Edit</button>
</form>
</div>
<div class="card">
<h2>Student List</h2>
<input id="studentSearch" placeholder="Search by ID or name" oninput="displayStudents()">
<div id="studentList"></div>
</div>
</section>

<!-- ROOMS -->
<section id="rooms" class="page">
<div class="card">
<h2>🛏️ Room Management</h2>
<form id="roomForm">
<label>Room Number</label>
<input id="roomNo" required placeholder="101">
<label>Room Capacity</label>
<input id="capacity" type="number" min="1" required>
<button class="btn">Add Room</button>
</form>
</div>
<div class="card">
<h2>Room Details</h2>
<div id="roomList"></div>
</div>
</section>

<!-- ATTENDANCE -->
<section id="attendance" class="page">
<div class="card">
<h2>📅 Student Attendance</h2>
<label>Select Date</label>
<input type="date" id="attDate">
<button class="btn" onclick="loadAttendance()">Load Students</button>
<div id="attendanceList"></div>
</div>
</section>

<!-- FEES -->
<section id="fees" class="page">
<div class="card">
<h2>💰 Hostel Fee Management</h2>
<label>Select Student</label>
<select id="feeStudent"></select>
<label>Payment Amount (₹)</label>
<input id="payment" type="number" min="1" placeholder="Enter amount">
<button class="btn green" onclick="payFee()">Record Payment</button>
</div>
<div class="card">
<h2>Fee Details</h2>
<div id="feeList"></div>
</div>
</section>

<!-- COMPLAINTS -->
<section id="complaints" class="page">
<div class="card">
<h2>📝 Submit Complaint</h2>
<form id="complaintForm">
<label>Student ID</label>
<input id="cid" required placeholder="Student ID">
<label>Complaint Details</label>
<textarea id="complaintText" required placeholder="Enter complaint"></textarea>
<button class="btn">Submit Complaint</button>
</form>
</div>
<div class="card">
<h2>AI Complaint Classification</h2>
<div id="complaintList"></div>
</div>
</section>

<!-- NOTICES -->
<section id="notices" class="page">
<div class="card">
<h2>📢 Hostel Notice Board</h2>
<form id="noticeForm">
<label>Notice Title</label>
<input id="noticeTitle" required placeholder="Notice title">
<label>Notice Details</label>
<textarea id="noticeText" required placeholder="Notice message"></textarea>
<button class="btn">Publish Notice</button>
</form>
</div>
<div class="card">
<h2>Published Notices</h2>
<div id="noticeList"></div>
</div>
</section>

<!-- REPORTS -->
<section id="reports" class="page">
<div class="card">
<h2>📈 Hostel Reports</h2>
<div id="reportDetails"></div>
<button class="btn" onclick="exportCSV()">Download Student CSV</button>
<button class="btn green" onclick="backup()">Backup All Data</button>
<label>Restore Backup (JSON)</label>
<input type="file" id="restoreFile" accept=".json">
<button class="btn orange" onclick="restore()">Restore Data</button>
</div>
<div class="card">
<h2>Storage Information</h2>
<p>Data is stored in this browser using localStorage.</p>
<p class="small">Export a backup regularly to avoid losing your records.</p>
</div>
</section>

</div>

<footer>AI Hostel Management System | Version 2.0</footer>

<script>
const KEY="AI_HOSTEL_V2";

let data={students:[],rooms:[],complaints:[],
 notices:[],attendance:{},payments:[]};

let editingId=null;

function loadData(){
 try{
  const saved=localStorage.getItem(KEY);
  if(saved){
   const parsed=JSON.parse(saved);
   data={...data,...parsed};
  }
 }catch(e){alert("Stored data could not be loaded.");}
}

function save(){
 try{
  localStorage.setItem(KEY,JSON.stringify(data));
  updateAll();
 }catch(e){
  alert("Storage is full or unavailable. Export a backup.");
 }
}

function esc(v){
 return String(v??"").replace(/[&<>"']/g,c=>({
 "&":"&amp;","<":"&lt;",">":"&gt;",
 '"':"&quot;","'":"&#39;"
 })[c]);
}

function showPage(id,btn){
 document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
 document.getElementById(id).classList.add("active");
 document.querySelectorAll("nav button").forEach(b=>b.classList.remove("active"));
 if(btn)btn.classList.add("active");
 updateAll();
}

function updateAll(){
 document.getElementById("sc").textContent=data.students.length;
 document.getElementById("rc").textContent=data.rooms.length;
 document.getElementById("cc").textContent=data.complaints.filter(c=>c.status==="Pending").length;
 document.getElementById("nc").textContent=data.notices.length;

 let pending=data.students.reduce((sum,s)=>
 sum+Math.max(0,Number(s.totalFee)-Number(s.paid||0)),0);

 document.getElementById("fc").textContent=pending;
 document.getElementById("today").textContent="Today: "+new Date().toLocaleDateString();

 displayStudents();
 displayRooms();
 displayComplaints();
 displayNotices();
 displayFees();
 updateSelects();
 displayReports();

 document.getElementById("recent").innerHTML=
 data.students.slice(-3).reverse().map(s=>
 `<div class="item">${esc(s.name)} registered <span class="tag">Student</span></div>`
 ).join("")||"No recent activity.";
}

// STUDENT MODULE

function updateSelects(){
 let options='<option value="">Select Room</option>';
 data.rooms.forEach(r=>{
  let occupied=data.students.filter(s=>s.room===r.number && s.id!==editingId).length;
  if(occupied<r.capacity)
   options+=`<option value="${esc(r.number)}">Room ${esc(r.number)} (${occupied}/${r.capacity})</option>`;
 });
 document.getElementById("sroom").innerHTML=options;

 let feeOptions='<option value="">Select Student</option>';
 data.students.forEach(s=>{
  feeOptions+=`<option value="${esc(s.id)}">${esc(s.name)} - ${esc(s.id)}</option>`;
 });
 document.getElementById("feeStudent").innerHTML=feeOptions;
}

document.getElementById("studentForm").onsubmit=e=>{
 e.preventDefault();

 let id=document.getElementById("sid").value.trim();
 let room=document.getElementById("sroom").value;
 let old=data.students.find(s=>s.id===editingId);
 let existing=data.students.find(s=>s.id===id && s.id!==editingId);
 let roomData=data.rooms.find(r=>r.number===room);

 if(existing){alert("Student ID already exists.");return;}
 if(!roomData){alert("Please add and select a valid room.");return;}

 let occupied=data.students.filter(s=>s.room===room && s.id!==editingId).length;
 if(occupied>=roomData.capacity){alert("Room is full.");return;}

 let student={
  id,
  name:document.getElementById("sname").value.trim(),
  dept:document.getElementById("dept").value.trim(),
  year:document.getElementById("year").value.trim(),
  room,
  totalFee:Number(document.getElementById("totalFee").value),
  paid:old?Number(old.paid||0):0
 };

 if(old){
  data.students=data.students.map(s=>s.id===editingId?student:s);
 }else{
  data.students.push(student);
 }

 editingId=null;
 document.getElementById("studentForm").reset();
 document.getElementById("totalFee").value=30000;
 document.getElementById("studentSubmit").textContent="Register Student";
 save();
 alert("Student saved successfully!");
};

function displayStudents(){
 let q=document.getElementById("studentSearch").value.toLowerCase();
 let list=data.students.filter(s=>
 s.id.toLowerCase().includes(q)||s.name.toLowerCase().includes(q));

 document.getElementById("studentList").innerHTML=list.map(s=>
 `<div class="item">
 <b>${esc(s.name)}</b>
 <br>ID: ${esc(s.id)}
 <br>Department: ${esc(s.dept)}
 <br>Class: ${esc(s.year)}
 <br>Room: ${esc(s.room)}
 <br><button class="btn" onclick="editStudent('${esc(s.id)}')">Edit</button>
 <button class="btn red" onclick="deleteStudent('${esc(s.id)}')">Delete</button>
 </div>`
 ).join("")||"No students found.";
}

function editStudent(id){
 let s=data.students.find(x=>x.id===id);
 if(!s)return;
 editingId=id;
 updateSelects();
 document.getElementById("sid").value=s.id;
 document.getElementById("sid").disabled=true;
 document.getElementById("sname").value=s.name;
 document.getElementById("dept").value=s.dept;
 document.getElementById("year").value=s.year;
 document.getElementById("sroom").value=s.room;
 document.getElementById("totalFee").value=s.totalFee;
 document.getElementById("studentSubmit").textContent="Update Student";
 showPage("students",document.querySelectorAll("nav button")[1]);
}

function cancelEdit(){
 editingId=null;
 document.getElementById("studentForm").reset();
 document.getElementById("sid").disabled=false;
 document.getElementById("totalFee").value=30000;
 document.getElementById("studentSubmit").textContent="Register Student";
 updateSelects();
}

function deleteStudent(id){
 if(!confirm("Delete this student?"))return;
 data.students=data.students.filter(s=>s.id!==id);
 save();
}

// ROOM MODULE

document.getElementById("roomForm").onsubmit=e=>{
 e.preventDefault();
 let number=document.getElementById("roomNo").value.trim();
 let capacity=Number(document.getElementById("capacity").value);
 if(data.rooms.some(r=>r.number===number)){
  alert("Room already exists.");return;
 }
 data.rooms.push({number,capacity});
 e.target.reset();
 save();
 alert("Room added successfully!");
};

function displayRooms(){
 document.getElementById("roomList").innerHTML=data.rooms.map(r=>{
 let count=data.students.filter(s=>s.room===r.number).length;
 return `<div class="item">
 <b>Room ${esc(r.number)}</b>
 <br>Capacity: ${r.capacity}
 <br>Occupied: ${count}
 <br>Available: ${r.capacity-count}
 <br><button class="btn red" onclick="deleteRoom('${esc(r.number)}')">Delete Room</button>
 </div>`;
 }).join("")||"No rooms added.";
}

function deleteRoom(number){
 if(data.students.some(s=>s.room===number)){
  alert("Move the students to another room first.");return;
 }
 if(confirm("Delete room?")){
  data.rooms=data.rooms.filter(r=>r.number!==number);
  save();
 }
}

// ATTENDANCE MODULE

document.getElementById("attDate").value=new Date().toISOString().slice(0,10);

function loadAttendance(){
 let date=document.getElementById("attDate").value;
 if(!date){alert("Select a date.");return;}
 let records=data.attendance[date]||{};

 document.getElementById("attendanceList").innerHTML=data.students.map(s=>{
 let status=records[s.id]||"Not Marked";
 return `<div class="item">
 <b>${esc(s.name)}</b> - ${esc(s.id)}
 <br><span class="tag">${esc(status)}</span>
 <br><button class="btn green" onclick="markAttendance('${esc(s.id)}','Present')">Present</button>
 <button class="btn red" onclick="markAttendance('${esc(s.id)}','Absent')">Absent</button>
 </div>`;
 }).join("")||"Register students first.";
}

function markAttendance(id,status){
 let date=document.getElementById("attDate").value;
 if(!date)return;
 if(!data.attendance[date])data.attendance[date]={};
 data.attendance[date][id]=status;
 save();
 loadAttendance();
}

// FEE MODULE

function payFee(){
 let id=document.getElementById("feeStudent").value;
 let amount=Number(document.getElementById("payment").value);
 let s=data.students.find(x=>x.id===id);
 if(!s||!amount||amount<=0){alert("Enter valid student and payment.");return;}
 if(amount>s.totalFee-s.paid){alert("Payment exceeds pending fees.");return;}

 s.paid+=amount;
 data.payments.push({
  studentId:id,amount,date:new Date().toLocaleDateString()
 });
 document.getElementById("payment").value="";
 save();
 alert("Payment recorded successfully!");
}

function displayFees(){
 document.getElementById("feeList").innerHTML=data.students.map(s=>{
 let pending=Math.max(0,s.totalFee-s.paid);
 return `<div class="item">
 <b>${esc(s.name)}</b>
 <br>Total: ₹${s.totalFee}
 <br>Paid: ₹${s.paid}
 <br>Pending: <b>₹${pending}</b>
 <br><span class="tag">${pending===0?"Paid":"Pending"}</span>
 </div>`;
 }).join("")||"No student records.";
}

// COMPLAINT MODULE

function classifyComplaint(t){
 t=t.toLowerCase();
 if(/food|meal|mess|breakfast|lunch|dinner/.test(t))return "Food";
 if(/water|tap|bathroom|toilet|plumbing/.test(t))return "Water / Plumbing";
 if(/light|fan|electric|power/.test(t))return "Electrical";
 if(/wifi|internet|network/.test(t))return "Internet";
 if(/clean|garbage|dust/.test(t))return "Cleaning";
 return "General";
}

document.getElementById("complaintForm").onsubmit=e=>{
 e.preventDefault();
 let id=document.getElementById("cid").value.trim();
 let s=data.students.find(x=>x.id===id);
 if(!s){alert("Student ID not found.");return;}

 let text=document.getElementById("complaintText").value.trim();
 data.complaints.push({
  studentId:id,name:s.name,text,
  category:classifyComplaint(text),status:"Pending"
 });
 e.target.reset();
 save();
 alert("Complaint submitted!");
};

function displayComplaints(){
 document.getElementById("complaintList").innerHTML=data.complaints.map((c,i)=>
 `<div class="item">
 <b>${esc(c.name)}</b>
 <br>${esc(c.text)}
 <br>AI Category: <span class="tag">${esc(c.category)}</span>
 <br>Status: ${esc(c.status)}
 ${c.status==="Pending"?`<br><button class="btn green" onclick="resolveComplaint(${i})">Mark Resolved</button>`:""}
 </div>`
 ).join("")||"No complaints.";
}

function resolveComplaint(i){
 if(data.complaints[i]){
  data.complaints[i].status="Resolved";
  save();
 }
}

// NOTICE MODULE

document.getElementById("noticeForm").onsubmit=e=>{
 e.preventDefault();
 data.notices.push({
  title:document.getElementById("noticeTitle").value.trim(),
  text:document.getElementById("noticeText").value.trim(),
  date:new Date().toLocaleString()
 });
 e.target.reset();
 save();
 alert("Notice published!");
};

function displayNotices(){
 document.getElementById("noticeList").innerHTML=data.notices.map((n,i)=>
 `<div class="item">
 <b>${esc(n.title)}</b>
 <p>${esc(n.text)}</p>
 <span class="small">${esc(n.date)}</span>
 <br><button class="btn red" onclick="deleteNotice(${i})">Delete</button>
 </div>`
 ).join("")||"No notices published.";
}

function deleteNotice(i){
 if(confirm("Delete this notice?")){
  data.notices.splice(i,1);
  save();
 }
}

// REPORTS AND BACKUP

function displayReports(){
 let present=0,absent=0;
 Object.values(data.attendance).forEach(day=>{
  Object.values(day).forEach(v=>{
   if(v==="Present")present++;
   if(v==="Absent")absent++;
  });
 });

 let resolved=data.complaints.filter(c=>c.status==="Resolved").length;

 document.getElementById("reportDetails").innerHTML=`
 <p>Total Students: <b>${data.students.length}</b></p>
 <p>Total Rooms: <b>${data.rooms.length}</b></p>
 <p>Attendance Present: <b>${present}</b></p>
 <p>Attendance Absent: <b>${absent}</b></p>
 <p>Complaints Resolved: <b>${resolved}</b></p>
 <p>Total Fee Collected: <b>₹${data.students.reduce((a,s)=>a+s.paid,0)}</b></p>
 `;
}

function downloadFile(content,name,type){
 let blob=new Blob([content],{type});
 let url=URL.createObjectURL(blob);
 let a=document.createElement("a");
 a.href=url;a.download=name;a.click();
 setTimeout(()=>URL.revokeObjectURL(url),1000);
}

function backup(){
 downloadFile(JSON.stringify(data,null,2),
 "hostel_backup.json","application/json");
}

function restore(){
 let file=document.getElementById("restoreFile").files[0];
 if(!file){alert("Select a backup file.");return;}
 let reader=new FileReader();
 reader.onload=()=>{
  try{
   let d=JSON.parse(reader.result);
   if(!d||!Array.isArray(d.students)||
      !Array.isArray(d.rooms)||
      !Array.isArray(d.complaints)||
      !Array.isArray(d.notices)||
      !d.attendance||typeof d.attendance!=="object"||
      !Array.isArray(d.payments)){
    throw new Error("Invalid backup");
   }
   if(confirm("Replace current data with backup?")){
    data=d;save();alert("Backup restored!");
   }
  }catch(e){alert("Invalid backup file.");}
 };
 reader.readAsText(file);
}

function exportCSV(){
 let rows=[["ID","Name","Department","Year","Room","Total Fee","Paid","Pending"]];
 data.students.forEach(s=>rows.push([
  s.id,s.name,s.dept,s.year,s.room,
  s.totalFee,s.paid,s.totalFee-s.paid
 ]));
 let csv=rows.map(row=>row.map(v=>
  '"'+String(v).replace(/"/g,'""')+'"'
 ).join(",")).join("\n");
 downloadFile("\uFEFF"+csv,"hostel_students.csv","text/csv;charset=utf-8");
}

// START APPLICATION
loadData();
updateAll();
loadAttendance();

</script>
</body>
</html>

