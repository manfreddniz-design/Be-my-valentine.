# Be-my-valentine.
<!DOCTYPE html>
<html>
<head>
  <title>Be My Valentine 💘</title>
  <style>
    body {
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      font-family: Arial, sans-serif;
      height: 100vh;
      margin: 0;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
    }

    h1 {
      color: white;
      font-size: 42px;
      margin-bottom: 40px;
    }

    button {
      font-size: 22px;
      padding: 15px 35px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    #yes {
      background-color: #ff4d6d;
      color: white;
      margin-right: 20px;
    }

    #no {
      background-color: white;
      color: #ff4d6d;
      position: absolute;
    }
  </style>
</head>
<body>

<div>
  <h1>💖 Bunda,Will You Be My Valentine♥️? 💖</h1>
  <button id="yes" onclick="yes()">YES 😍</button>
  <button id="no" onmouseover="moveNo()">NO 🙃</button>
</div>

<script>
  let attempts = 0;
  let scale = 1;

  function yes() {
    confetti();
    setTimeout(() => {
      alert("YAY!! ❤️ Best decision ever 😘💖");
    }, 300);
  }

  function moveNo() {
    attempts++;
    scale -= 0.1;

    const noBtn = document.getElementById("no");
    noBtn.style.transform = `scale(${Math.max(scale, 0.3)})`;

    const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
    const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";

    if (attempts === 3) {
      alert("👀 Hey… that button is getting tired");
    }
    if (attempts === 5) {
      alert("😌 Just press YES already");
    }
    if (attempts === 7) {
      alert("💔 This is emotional abuse");
    }
  }

  function confetti() {
    for (let i = 0; i < 150; i++) {
      const conf = document.createElement("div");
      conf.style.position = "absolute";
      conf.style.width = "8px";
      conf.style.height = "8px";
      conf.style.background = `hsl(${Math.random() * 360}, 100%, 70%)`;
      conf.style.left = Math.random() * window.innerWidth + "px";
      conf.style.top = "-10px";
      conf.style.opacity = 0.8;
      conf.style.borderRadius = "50%";
      document.body.appendChild(conf);

      let fall = Math.random() * 5 + 2;
      let left = parseFloat(conf.style.left);

      const interval = setInterval(() => {
        conf.style.top = parseFloat(conf.style.top) + fall + "px";
        left += Math.random() * 4 - 2;
        conf.style.left = left + "px";

        if (parseFloat(conf.style.top) > window.innerHeight) {
          conf.remove();
          clearInterval(interval);
        }
      }, 16);
    }
  }
</script>

</body>
</html>
