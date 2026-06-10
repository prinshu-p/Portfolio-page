<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Portfolio Website</title>

<style>


*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}


:root{
    --bg:#83f1f1;
    --text:#0e0858;
    --primary:#100dd6;
    --secondary:#a6f18f;
    --card:#4ddfe4;
    --shadow:0 4px 12px rgba(0,0,0,0.1);
}

html{
    scroll-behavior:smooth;
}

body{
    font-family:Arial, sans-serif;
    background:var(--bg);
    color:var(--text);
    transition:0.3s;
}


#dark-toggle{
    display:none;
}

body:has(#dark-toggle:checked){
    --bg:#121212;
    --text:#1bf1f1;
    --secondary:#1e1e1e;
    --card:#222;
}

header{
    position:fixed;
    top:0;
    width:100%;
    background:var(--bg);
    box-shadow:var(--shadow);
    z-index:1000;
}

nav{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:20px 10%;
}

.logo{
    font-size:24px;
    font-weight:bold;
}

.nav-links{
    display:flex;
    gap:25px;
}

.nav-links a{
    text-decoration:none;
    color:var(--text);
    font-weight:bold;
    transition:0.3s;
}

.nav-links a:hover{
    color:var(--primary);
}

.toggle-label{
    cursor:pointer;
    font-size:20px;
}

.hero{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    text-align:center;
}

.hero h1{
    font-size:70px;
    font-weight:800;
    line-height:1.2;

    background:linear-gradient(
    to right,
    #2563eb,
    #9333ea
    );

    -webkit-background-clip:text;
    color:transparent;
}

.hero p{
    margin-top:15px;
    font-size:24px;
}

.projects{
    padding:100px 10%;
}

.projects h2{
    text-align:center;
    margin-bottom:40px;
    font-size:40px;
}

.project-grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:25px;
}

.card{
    background:var(--card);
    padding:25px;
    border-radius:15px;
    box-shadow:var(--shadow);
    transition:0.3s;
}

.card:hover{
    transform:translateY(-10px);
}

.card h3{
    margin-bottom:15px;
}

.contact{
    padding:100px 10%;
}

.contact h2{
    text-align:center;
    margin-bottom:30px;
    font-size:40px;
}

form{
    max-width:600px;
    margin:auto;
    display:flex;
    flex-direction:column;
    gap:20px;
}

input,
textarea{
    padding:15px;
    border:none;
    background:var(--secondary);
    border-radius:10px;
}

input:focus,
textarea:focus{
    outline:2px solid hsl(240, 57%, 13%);
}

button{
    padding:15px;
    border:none;
    background:var(--primary);
    color:rgb(159, 190, 236);
    border-radius:10px;
    cursor:pointer;
}

footer{
    text-align:center;
    padding:30px;
    background:var(--secondary);
}

footer a{
    text-decoration:none;
    margin:0 10px;
    color:var(--text);
    transition:0.3s;
}

footer a:hover{
    color:var(--primary);
}

.back-top{
    display:block;
    margin-top:15px;
}


@media(max-width:768px){

.hero h1{
    font-size:40px;
}

.hero p{
    font-size:18px;
}

.project-grid{
    grid-template-columns:1fr;
}

nav{
    flex-direction:column;
    gap:15px;
}
}

</style>
</head>

<body>

<input type="checkbox" id="dark-toggle">

<header id="top">
<nav>

<div class="logo"><b>@Ajay@</b></div>

<div class="nav-links">
<a href="#home">Home</a>
<a href="#projects">Projects</a>
<a href="#contact">Contact</a>

<label for="dark-toggle" class="toggle-label">
🌙
</label>
</div>

</nav>
</header>

<main>

<section class="hero" id="home">
<h1>Ajay Kumar</h1>
<p>Web Developer</p>
</section>

<section class="projects" id="projects">

<h2>My Projects</h2>

<div class="project-grid">

<div class="card">
<h3>Portfolio Website</h3>
<p>A modern responsive portfolio built using HTML and CSS.</p>
</div>

<div class="card">
<h3>Weather App UI</h3>
<p>Clean weather dashboard design with responsive layout.</p>
</div>

<div class="card">
<h3>E-Commerce Landing Page</h3>
<p>Product showcase page with modern card design.</p>
</div>

</div>

</section>

<section class="contact" id="contact">

<h2>Get In Touch</h2>

<form>

<input
type="text"
placeholder="Your Name"
required>

<input
type="email"
placeholder="Your Email"
required @ required>

<textarea
rows="6"
placeholder="Your Suggestions">
</textarea>

<button type="submit">
Send Message
</button>

</form>

</section>

</main>

<footer>

<p>
© 2026 Ajay Kumar. All Rights Reserved.
</p>

<br>

<a href="https://github.com/prinshu-p">Github</a>
<a href="https://www.linkedin.com/in/ajay-kumar-1538a7312/">LinkedIn</a>

<a href="https://instagram.com/coreprinshu">Instagram</a>

<a href="#home" class="back-top">
Click To Go To The Top
</a>

</footer>

</body>
</html>
