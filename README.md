# Shadow--Esports
official shadow esports tournament website 

<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SHADOW ESPORTS</title>

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{
  background:#090713;
  color:white;
  font-family:Arial,sans-serif;
}
header{
  background:#140d27;
  padding:20px;
  text-align:center;
  border-bottom:2px solid #a855f7;
}
.logo{
  color:#c084fc;
  font-size:28px;
  font-weight:bold;
  letter-spacing:2px;
}
nav{
  display:flex;
  justify-content:center;
  gap:20px;
  padding:15px;
  flex-wrap:wrap;
}
nav a{color:white;text-decoration:none}
.hero{
  text-align:center;
  padding:65px 15px;
  background:linear-gradient(140deg,#251044,#090713);
}
.hero h1{
  font-size:38px;
  color:#d8b4fe;
}
.hero p{margin:15px 0;color:#ddd}
.btn{
  display:inline-block;
  background:#9333ea;
  color:white;
  padding:13px 25px;
  border:0;
  border-radius:8px;
  text-decoration:none;
  cursor:pointer;
  font-weight:bold;
}
section{
  padding:35px 18px;
  text-align:center;
}
h2{color:#c084fc;margin-bottom:20px}
.cards{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(140px,1fr));
  gap:15px;
  max-width:700px;
  margin:auto;
}
.card{
  background:#19112b;
  padding:22px 10px;
  border:1px solid #7134a8;
  border-radius:12px;
}
.card h3{color:#d8b4fe;margin-bottom:10px}
form{
  max-width:450px;
  margin:auto;
  background:#19112b;
  padding:22px;
  border-radius:12px;
}
input,select{
  width:100%;
  padding:13px;
  margin:9px 0;
  background:#090713;
  border:1px solid #7040a0;
  color:white;
  border-radius:7px;
}
form button{width:100%;margin-top:12px}
.note{
  color:#c4b5fd;
  font-size:14px;
  margin-top:15px;
}
footer{
  text-align:center;
  padding:25px;
  background:#140d27;
  color:#aaa;
}
</style>
</head>

<body>

<header>
  <div class="logo">SHADOW ESPORTS</div>
  <p>PLAY • COMPETE • WIN</p>
</header>

<nav>
  <a href="#home">Home</a>
  <a href="#tournament">Tournament</a>
  <a href="#register">Register</a>
  <a href="#contact">Contact</a>
</nav>

<div class="hero" id="home">
  <h1>WELCOME TO SHADOW ESPORTS</h1>
  <p>India's Gaming Tournament Platform</p>
  <a href="#register" class="btn">REGISTER NOW</a>
</div>

<section id="tournament">
  <h2>TOURNAMENT DETAILS</h2>
  <div class="cards">
    <div class="card">
      <h3>Entry Fee</h3>
      <h2>₹20</h2>
    </div>
    <div class="card">
      <h3>Per Kill</h3>
      <h2>₹10</h2>
    </div>
    <div class="card">
      <h3>Game</h3>
      <h2>FREE FIRE</h2>
    </div>
  </div>
</section>

<section id="register">
  <h2>PLAYER REGISTRATION</h2>

  <form id="registrationForm">
    <input id="name" placeholder="Enter Your Name" required>
    <input id="uid" placeholder="Free Fire UID" required>
    <input id="phone" type="tel"
      placeholder="Mobile Number" required>

    <select id="mode" required>
      <option value="">Select Tournament Mode</option>
      <option>Solo</option>
      <option>Duo</option>
      <option>Squad</option>
    </select>

    <button class="btn" type="submit">
      SUBMIT REGISTRATION
    </button>

    <p class="note">
      Registration के बाद आपको WhatsApp Group में जोड़ लिया जाएगा।
    </p>
  </form>
</section>

<section id="contact">
  <h2>CONTACT US</h2>
  <p>WhatsApp Support</p>
  <br>
  <a class="btn"
  href="https://wa.me/917318317176">
  CONTACT NOW
  </a>
</section>

<footer>
  © 2026 SHADOW ESPORTS
  <p>All Rights Reserved</p>
</footer>

<script>
document.getElementById("registrationForm")
.addEventListener("submit",function(e){
  e.preventDefault();

  const name=document.getElementById("name").value;
  const uid=document.getElementById("uid").value;
  const phone=document.getElementById("phone").value;
  const mode=document.getElementById("mode").value;

  const message=
  "SHADOW ESPORTS REGISTRATION\n"+
  "Name: "+name+"\n"+
  "UID: "+uid+"\n"+
  "Mobile: "+phone+"\n"+
  "Mode: "+mode;

  const url="https://wa.me/917318317176?text="+
  encodeURIComponent(message);

  window.open(url,"_blank");
});
</script>

</body>
</html>
