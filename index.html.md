<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <title>Shaila 💖</title>  
  <style>  
    body {  
      height: 100vh;  
      margin: 0;  
      overflow: hidden;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);  
      font-family: "Comic Sans MS", cursive, sans-serif;  
    }  
  
    .card {  
      background: white;  
      padding: 45px 55px;  
      border-radius: 25px;  
      text-align: center;  
      box-shadow: 0 25px 50px rgba(0,0,0,0.25);  
      z-index: 10;  
    }  
  
    h1 {  
      color: #ff4d6d;  
      margin-bottom: 30px;  
    }  
  
    button {  
      font-size: 18px;  
      padding: 12px 30px;  
      border-radius: 30px;  
      border: none;  
      cursor: pointer;  
    }  
  
    #yes {  
      background: #ff4d6d;  
      color: white;  
      margin-right: 20px;  
    }  
  
    #yes:hover {  
      transform: scale(1.1);  
    }  
  
    #no {  
      background: #ccc;  
      color: #333;  
      position: absolute;  
    }  
  
    /* Floating hearts */  
    .heart {  
      position: absolute;  
      bottom: -20px;  
      color: #ff4d6d;  
      font-size: 20px;  
      animation: floatUp linear infinite;  
      opacity: 0.8;  
    }  
  
    @keyframes floatUp {  
      from {  
        transform: translateY(0) scale(1);  
        opacity: 1;  
      }  
      to {  
        transform: translateY(-110vh) scale(1.5);  
        opacity: 0;  
      }  
    }  
  </style>  
</head>  
<body>  
  
  <div class="card">  
    <h1>Shaila, will you be my Valentine? 💕</h1>  
    <button id="yes">Yes 💖</button>  
  </div>  
  
  <button id="no">No 🙄</button>  
  
  <script>  
    const noBtn = document.getElementById("no");  
  
    function moveNoButton() {  
      const padding = 20;  
      const maxX = window.innerWidth - noBtn.offsetWidth - padding;  
      const maxY = window.innerHeight - noBtn.offsetHeight - padding;  
  
      const randomX = Math.random() * maxX;  
      const randomY = Math.random() * maxY;  
  
      noBtn.style.left = randomX + "px";  
      noBtn.style.top = randomY + "px";  
    }  
  
    noBtn.addEventListener("mouseover", moveNoButton);  
    noBtn.addEventListener("click", moveNoButton);  
    moveNoButton();  
  
    document.getElementById("yes").addEventListener("click", () => {  
      document.body.innerHTML = `  
        <div style="  
          height:100vh;  
          display:flex;  
          align-items:center;  
          justify-content:center;  
          font-family: Comic Sans MS, cursive;  
          background: linear-gradient(135deg, #ff9a9e, #fad0c4);  
          color:#ff1e56;  
          font-size:38px;  
          text-align:center;  
        ">  
          YAY SHAILA!!! 💘💘💘<br>  
          Best Valentine Ever 😍  
        </div>  
      `;  
    });  
  
    // Create floating hearts  
    function createHeart() {  
      const heart = document.createElement("div");  
      heart.className = "heart";  
      heart.innerHTML = "💖";  
      heart.style.left = Math.random() * 100 + "vw";  
      heart.style.animationDuration = 4 + Math.random() * 3 + "s";  
      heart.style.fontSize = 16 + Math.random() * 24 + "px";  
      document.body.appendChild(heart);  
  
      setTimeout(() => heart.remove(), 7000);  
    }  
  
    setInterval(createHeart, 300);  
  </script>  
  
</body>  
</html>  
