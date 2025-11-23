mr-sandeepji/
 ├─ index.html       → वेबसाइट का main page
 ├─ style.css        → website के लिए CSS
 ├─ script.js        → JavaScript functionality
 └─ assets/          → images, PDFs, icons आदि

`<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RTU Papers - Mr. Sandeep</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>RTU Old Question Papers Portal</h1>
    <button class="admin-btn" onclick="openLogin()">Admin Login</button>
</header>

<!-- --------- ADMIN LOGIN POPUP --------- -->
<div class="modal" id="loginModal">
    <div class="modal-content">
        <h2>Admin Login</h2>
        <input id="adminUser" placeholder="Username">
        <input id="adminPass" type="password" placeholder="Password">
        <button onclick="loginAdmin()">Login</button>
        <p id="loginMessage"></p>
    </div>
</div>

<!-- --------- ADMIN DASHBOARD --------- -->
<div id="adminDashboard" class="dashboard" style="display:none;">
    <h2>Admin Dashboard</h2>

    <div class="card">
        <h3>Upload New Paper</h3>

        <label>Branch:</label>
        <select id="branchSelect">
            <option value="CSE">CSE</option>
            <option value="ME">ME</option>
            <option value="EE">EE</option>
            <option value="CE">CE</option>
            <option value="ECE">ECE</option>
        </select>

        <label>Semester:</label>
        <select id="semesterSelect">
            <option value="1">1st Semester</option>
            <option value="2">2nd Semester</option>
            <option value="3">3rd Semester</option>
            <option value="4">4th Semester</option>
            <option value="5">5th Semester</option>
            <option value="6">6th Semester</option>
            <option value="7">7th Semester</option>
            <option value="8">8th Semester</option>
        </select>

        <label>Subject:</label>
        <input type="text" id="subjectInput" placeholder="Subject Name">

        <input type="file" id="fileInput" accept="application/pdf">
        <button onclick="uploadPaper()">Upload</button>
    </div>
</div>

<!-- --------- STUDENT PANEL --------- -->
<section class="student-panel">
    <h2>Find Question Papers</h2>

    <input id="searchBar" placeholder="Search by PDF name..." onkeyup="searchPapers()">

    <label>Branch:</label>
    <select id="filterBranch" onchange="filterPapers()">
        <option value="all">All</option>
        <option value="CSE">CSE</option>
        <option value="ME">ME</option>
        <option value="EE">EE</option>
        <option value="CE">CE</option>
        <option value="ECE">ECE</option>
    </select>

    <label>Semester:</label>
    <select id="filterSem" onchange="filterPapers()">
        <option value="all">All</option>
        <option value="1">1st</option>
        <option value="2">2nd</option>
        <option value="3">3rd</option>
        <option value="4">4th</option>
        <option value="5">5th</option>
        <option value="6">6th</option>
        <option value="7">7th</option>
        <option value="8">8th</option>
    </select>

    <ul id="paperContainer"></ul>
</section>

<!-- --------- PDF VIEWER POPUP --------- -->
<div id="pdfViewer" class="modal">
    <div class="modal-content pdf-box">
        <iframe id="pdfFrame"></iframe>
        <button onclick="closePDF()">Close</button>
    </div>
</div>

<script src="script.js"></script>

</body>
</html>
`
`body {
    font-family: Arial;
    background: #f4f4f4;
    margin: 0;
}

header {
    background: #0047ab;
    color: white;
    padding: 20px;
    text-align: center;
    position: relative;
}

.admin-btn {
    position: absolute;
    right: 20px;
    top: 20px;
    padding: 8px 15px;
    background: white;
    color: #0047ab;
    border-radius: 5px;
    border: none;
}

.dashboard, .student-panel {
    width: 80%;
    margin: 20px auto;
}

.card {
    background: white;
    padding: 20px;
    border-radius: 8px;
}

input, select, button {
    margin-top: 10px;
    width: 100%;
    padding: 10px;
    border-radius: 5px;
}

ul li {
    background: #eaeaea;
    padding: 15px;
    margin-top: 10px;
    border-radius: 5px;
}

.modal {
    display: none;
    position: fixed;
    top: 0; left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.7);
}

.modal-content {
    background: white;
    padding: 20px;
    width: 350px;
    margin: 100px auto;
    border-radius: 5px;
}

.pdf-box {
    width: 90%;
    height: 90%;
}

iframe {
    width: 100%;
    height: 80%;
}
`
`let adminLogged = false;
let papers = [];

// ----- ADMIN LOGIN -----
function openLogin() {
    document.getElementById("loginModal").style.display = "block";
}

function loginAdmin() {
    let u = document.getElementById("adminUser").value;
    let p = document.getElementById("adminPass").value;

    if (u === "admin" && p === "1234") {
        adminLogged = true;
        document.getElementById("loginModal").style.display = "none";
        document.getElementById("adminDashboard").style.display = "block";
    } else {
        document.getElementById("loginMessage").innerText = "Wrong Credentials!";
    }
}

// ----- UPLOAD PAPER -----
function uploadPaper() {
    let file = document.getElementById("fileInput").files[0];
    let branch = document.getElementById("branchSelect").value;
    let sem = document.getElementById("semesterSelect").value;
    let subject = document.getElementById("subjectInput").value;

    if (!file) return alert("Upload a PDF!");

    let url = URL.createObjectURL(file);

    papers.push({
        name: file.name,
        branch: branch,
        semester: sem,
        subject: subject,
        pdf: url
    });

    alert("Paper Uploaded Successfully!");
    showPapers(papers);
}

// ----- FILTER -----
function filterPapers() {
    let b = document.getElementById("filterBranch").value;
    let s = document.getElementById("filterSem").value;

    let result = papers.filter(p =>
        (b === "all" || p.branch === b) &&
        (s === "all" || p.semester === s)
    );

    showPapers(result);
}

// ----- SEARCH -----
function searchPapers() {
    let text = document.getElementById("searchBar").value.toLowerCase();
    let result = papers.filter(p => p.name.toLowerCase().includes(text));
    showPapers(result);
}

// ----- SHOW PAPERS -----
function showPapers(list) {
    let box = document.getElementById("paperContainer");
    box.innerHTML = "";

    list.forEach(p => {
        let li = document.createElement("li");

        li.innerHTML = `
            <b>${p.name}</b> <br>
            Branch: ${p.branch} | Sem: ${p.semester} <br>
            Subject: ${p.subject} <br><br>
            <button onclick="viewPDF('${p.pdf}')">View PDF</button>
            <a href="${p.pdf}" download>
                <button>Download</button>
            </a>
        `;

        box.appendChild(li);
    });
}

// ----- PDF ONLINE VIEWER -----
function viewPDF(url) {
    document.getElementById("pdfViewer").style.display = "block";
    document.getElementById("pdfFrame").src = url;
}

function closePDF() {
    document.getElementById("pdfViewer").style.display = "none";
}
# ## ![alt](url)`