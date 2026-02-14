<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Iman | Front-End Developer</title>
<link rel="stylesheet" href="style.css">
</head>

<body>

<header>
    <h1>Hi, I'm Iman 💗</h1>
    <p>Front-End Web Developer</p>
    <button onclick="showMessage()">My Projects</button>
</header>

<section class="about">
    <h2>About Me</h2>
    <p>
        Passionate Front-End Developer specialized in building beautiful,
        responsive and user-friendly web interfaces using modern technologies.
    </p>
</section>

<section class="skills">
    <h2>My Skills</h2>
    <div class="card">HTML</div>
    <div class="card">CSS</div>
    <div class="card">JavaScript</div>
</section>

<section class="contact">
    <h2>Contact</h2>
    <p>GitHub: github.com/imanalmadhoun</p>
</section>

<script src="script.js"></script>
</body>
</html>
body{
    margin:0;
    font-family:Arial, sans-serif;
    background:#fff0f6;
    color:#333;
    text-align:center;
}

header{
    background:linear-gradient(135deg,#ff4da6,#ff99cc);
    color:white;
    padding:60px 20px;
}

button{
    margin-top:20px;
    padding:12px 25px;
    border:none;
    background:white;
    color:#ff4da6;
    border-radius:6px;
    font-weight:bold;
    cursor:pointer;
}

section{
    padding:50px 20px;
}

.card{
    background:white;
    margin:15px auto;
    padding:15px;
    max-width:300px;
    border-radius:10px;
    box-shadow:0 4px 10px rgba(0,0,0,0.1);
}
function showMessage(){
    alert("Welcome to my projects 💗");
}
