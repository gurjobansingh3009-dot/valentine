<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Karman 💕</title>
  <style>
    body {
      height: 100vh;
      margin: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      font-family: 'Arial', sans-serif;
      overflow: hidden;
    }

    .container {
      text-align: center;
      position: relative;
    }

    h1 {
      font-size: 2.6rem;
      color: #b3003b;
      margin-bottom: 40px;
    }

    button {
      font-size: 1.2rem;
      padding: 12px 28px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      transition: 0.3s;
    }

    #yesBtn {
      background-color: #ff3366;
      color: white;
      margin-right: 20px;
    }

    #yesBtn:hover {
      background-color: #e6004c;
      transform: scale(1.05);
    }

    #noBtn {
      background-color: white;
      color: #ff3366;
      position: absolute;
    }
  </style>
</head>
<body>

  <div class="container">
    <h1>Karman 💖<br>Will you be my Valentine?</h1>
    <button id="yesBtn" onclick="yesClicked()">YES 😍</button>
    <button id="noBtn">NO 🙄</button>
  </div>

  <script>
    const noBtn = document.getElementById("noBtn");

    noBtn.addEventListener("mouseover", moveButton);
    noBtn.addEventListener("click", moveButton);

    function moveButton() {
      const x = Math.random() * (window.innerWidth - 160);
      const y = Math.random() * (window.innerHeight - 120);

      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    function yesClicked() {
      document.body.innerHTML = `
        <div style="
          height:100vh;
          display:flex;
          justify-content:center;
          align-items:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Arial;
          text-align:center;
          padding:20px;">
          <h1 style="color:#b3003b;font-size:2.5rem;">
            Yayyyy Karman!!! 💕😍<br><br>
            You just made me the happiest person ❤️<br>
            Happy Valentine’s Day 🌹
          </h1>
        </div>
      `;
    }
  </script>

</body>
</html>

