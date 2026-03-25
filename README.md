<!DOCTYPE html>
<html>
<head>
<title>Personal Portfolio</title>

<style>

body{
    margin:0;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg,#1e3c72,#2a5298);
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

/* Frame */

.container{
    width:900px;
    background:white;
    border-radius:15px;
    padding:30px;
    box-shadow:0 10px 30px rgba(0,0,0,0.3);
}

/* Navbar */

nav{
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-bottom:20px;
}

nav h2{
    color:#2a5298;
}

nav ul{
    display:flex;
    list-style:none;
    padding:0;
}

nav ul li{
    margin-left:20px;
}

nav ul li a{
    text-decoration:none;
    color:#333;
    font-weight:500;
}

/* Sections */

.section{
    margin-top:20px;
}

.section h2{
    color:#2a5298;
    border-bottom:2px solid #eee;
    padding-bottom:5px;
}

/* Profile */

.profile{
    display:flex;
    align-items:center;
    gap:20px;
}

.profile img{
    width:120px;
    border-radius:50%;
}

/* Skills */

.skill{
    margin:10px 0;
}

.bar{
    background:#ddd;
    height:10px;
    border-radius:10px;
}

.progress{
    height:10px;
    background:#2a5298;
    border-radius:10px;
}

/* Contact */

input,textarea{
    width:100%;
    padding:8px;
    margin-top:8px;
    border-radius:5px;
    border:1px solid #ccc;
}

button{
    margin-top:10px;
    padding:10px 20px;
    border:none;
    background:#2a5298;
    color:white;
    border-radius:5px;
}

</style>
</head>

<body>

<div class="container">

<nav>
<h2>My Portfolio</h2>

<ul>
<li><a href="#">Home</a></li>
<li><a href="#">About</a></li>
<li><a href="#">Skills</a></li>
<li><a href="#">Projects</a></li>
<li><a href="#">Certificates</a></li>
<li><a href="#">Contact</a></li>
</ul>
</nav>

<div class="section profile">
<div>
<h2>Hello, I'm Shrey</h2>
<p>A student learning web development.</p>
<div class="section profile">
<div>
<h2>Hello, I'm Shrey</h2>
<img src="img/shrey wanjule.jpeg"alt= shrey style= "height:550px; width:300px">
 <p>I am currently pursuing my B.Tech degree from 'Walchand Institute of Technology,Solapur'.</p>
 <p> I am a student who is passionate about technology and learning new skills.</p>
 <p> I enjoy coding, problem-solving, and building creative projects.</p>
<p>A student learning web development.</p>
</div>         
</div>
</div>

<div class="section">
<h2>Skills</h2>

<div class="skill">
HTML
<div class="bar"><div class="progress" style="width:90%"></div></div>
</div>

<div class="skill">
CSS
<div class="bar"><div class="progress" style="width:80%"></div></div>
</div>

<div class="skill">
JavaScript
<div class="bar"><div class="progress" style="width:60%"></div></div>
</div>

</div>

<div class="section">
<h2>Projects</h2>
<p>• Portfolio Website</p>
<p>• Restaurant Website</p>
</div>

<div class="section">
<h2>Certificates</h2>
<p>Web Development Certificate</p>
</div>

<div class="section">
<h2>Contact</h2>

<input type="text" placeholder="Your Name">
<input type="email" placeholder="Your Email">
<textarea rows="3" placeholder="Message"></textarea>
<button>Send</button>

</div>

</div>

</body>
</html>
