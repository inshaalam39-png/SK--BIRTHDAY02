# SK--BIRTHDAY02
Birthday surprise 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday SK 🎂</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;600&display=swap" rel="stylesheet">

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
}

body{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
background:linear-gradient(135deg,#ff9a9e,#fad0c4);
overflow:hidden;
}

.container{
text-align:center;
padding:30px;
background:rgba(255,255,255,0.2);
backdrop-filter:blur(10px);
border-radius:25px;
width:90%;
max-width:500px;
animation:fadeIn 2s ease;
box-shadow:0 0 20px rgba(0,0,0,0.2);
}

h1{
font-size:40px;
color:white;
margin-bottom:15px;
animation:bounce 2s infinite;
}

p{
color:white;
font-size:18px;
line-height:1.7;
}

.music{
font-size:55px;
margin:20px 0;
animation:float 3s infinite ease-in-out;
}

.btn{
display:inline-block;
margin-top:20px;
padding:12px 25px;
background:white;
color:#ff4f81;
border-radius:30px;
text-decoration:none;
font-weight:bold;
transition:0.3s;
}

.btn:hover{
transform:scale(1.1);
}

@keyframes bounce{
0%,100%{transform:translateY(0);}
50%{transform:translateY(-10px);}
}

@keyframes float{
0%,100%{transform:translateY(0);}
50%{transform:translateY(-15px);}
}

@keyframes fadeIn{
from{
opacity:0;
transform:scale(0.8);
}
to{
opacity:1;
transform:scale(1);
}
}

.hearts{
position:absolute;
width:100%;
height:100%;
top:0;
left:0;
overflow:hidden;
z-index:-1;
}

.hearts span{
position:absolute;
display:block;
color:white;
animation:animate 10s linear infinite;
font-size:20px;
}

@keyframes animate{
0%{
transform:translateY(100vh) scale(0);
opacity:1;
}
100%{
transform:translateY(-10vh) scale(1);
opacity:0;
}
}
</style>
</head>

<body>

<div class="hearts">
<span style="left:10%;">💖</span>
<span style="left:30%;animation-delay:2s;">✨</span>
<span style="left:50%;animation-delay:4s;">🎵</span>
<span style="left:70%;animation-delay:1s;">💫</span>
<span style="left:90%;animation-delay:3s;">🎂</span>
</div>

<div class="container">
<h1>Happy Birthday SK 🎂</h1>

<div class="music">🎤</div>

<p>
May your smile always shine bright ✨<br><br>

Wishing you endless happiness, success, and beautiful memories 💖<br><br>

And one day, may you become an amazing singer whose voice touches millions of hearts 🎶🌟
</p>

<a class="btn" href="#">
Best Wishes For You 💌
</a>

</div>

</body>
</html>
