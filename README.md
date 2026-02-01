<!DOCTYPE html>
<html>
<head>
  <title>For You ❤️</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      background: linear-gradient(135deg, #ff758c, #ff7eb3);
      font-family: Arial, sans-serif;
      color: white;
      text-align: center;
      overflow: hidden;
    }

    h1 { font-size: 2.5em; }

    .buttons {
      margin-top: 30px;
      position: relative;
      width: 300px;
      height: 150px;
    }

    button {
      padding: 15px 30px;
      font-size: 18px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
    }

    #yes {
      background: white;
      color: #ff4d6d;
    }

    #no {
      background: #ff4d6d;
      color: white;
      position: absolute;
      transition: left 0.05s, top 0.05s;
    }
  </style>
</head>
<body>

  <h1>Hey HER_NAME ❤️</h1>
  <p>You make my world brighter every day ✨</p>
  <h2>Will you be my Valentine? 💖</h2>

  <div class="buttons">
    <button id="yes" onclick="yesClicked()">YES 💕</button>
    <button id="no" onmouseover="moveNo()" onclick="moveNo()">NO 😜</button>
  </div>

  <script>
    function moveNo() {
      const noBtn = document.getElementById("no");
      const x = Math.random() * (window.innerWidth - 120);
      const y = Math.random() * (window.innerHeight - 120);
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    function yesClicked() {
      document.body.innerHTML = `
        <h1>YAY!!! 😍💖</h1>
        <p>Happy Valentine’s Day, HER_NAME ❤️</p>
        <p>You just made me the happiest person 🥰</p>
      `;
    }
  </script>

</body>
</html>
