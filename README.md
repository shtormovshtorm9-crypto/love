
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Для тебя ❤️</title>
<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", sans-serif;
  background: linear-gradient(135deg, #ffd6e7, #f8b9d4, #e9c9ff);
}

.card {
  width: 88%;
  max-width: 380px;
  padding: 40px 25px;
  text-align: center;
  border-radius: 32px;
  background: rgba(255,255,255,.48);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255,255,255,.7);
  box-shadow: 0 15px 50px rgba(180,70,120,.18);
  z-index: 2;
}

.emoji {
  font-size: 75px;
  animation: beat 1.2s infinite;
}

h1 {
  color: #d63384;
  font-size: 32px;
  margin-bottom: 12px;
}

p {
  color: #91436c;
  font-size: 17px;
  line-height: 1.6;
}

button {
  margin-top: 20px;
  border: none;
  border-radius: 30px;
  padding: 15px 30px;
  color: white;
  background: linear-gradient(135deg,#ff5794,#e84393);
  font-size: 16px;
  box-shadow: 0 8px 20px #e8439355;
}

#message {
  display: none;
  color: #d63384;
  font-size: 19px;
  margin-top: 20px;
}

.heart {
  position: absolute;
  bottom: -40px;
  animation: float 7s linear infinite;
  opacity: .7;
}

@keyframes beat {
  50% { transform: scale(1.18); }
}

@keyframes float {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}
</style>
</head>
<body>

<div class="card">
  <div class="emoji">🩷</div>
  <h1>Я люблю тебя</h1>
  <p>Ты — моё самое прекрасное<br>событие ❤️</p>
  <button onclick="showLove()">Нажми на меня 💌</button>
  <div id="message">
    Ты невероятная! 🥹💕<br>
    Я очень сильно тебя люблю ❤️
  </div>
</div>

<script>
function showLove() {
  document.getElementById("message").style.display = "block";
}

const emojis = ["💗","💕","❤️","🩷","💖","🥹"];

setInterval(() => {
  const heart = document.createElement("div");
  heart.className = "heart";
  heart.textContent = emojis[Math.floor(Math.random()*emojis.length)];
  heart.style.left = Math.random()*100 + "vw";
  heart.style.fontSize = (20+Math.random()*25) + "px";
  heart.style.animationDuration = (5+Math.random()*5) + "s";
  document.body.appendChild(heart);
  setTimeout(() => heart.remove(), 10000);
}, 400);
</script>

</body>
</html>
