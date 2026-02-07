# For-safeer-
❤️
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Please wait...</title>

  <style>
    body {
      background: linear-gradient(120deg, #1e1e2f, #2b2b45);
      color: #ffffff;
      font-family: Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      text-align: center;
    }

    #hint {
      font-size: 1.5rem;
      opacity: 1;
      transition: opacity 1s ease;
    }

    #secret {
      font-size: 2.2rem;
      opacity: 0;
      position: absolute;
      transition: opacity 2s ease;
    }

    .show {
      opacity: 1;
    }

    .hide {
      opacity: 0;
    }
  </style>
</head>

<body>
  <div id="hint">Just wait a moment… 💭</div>
  <div id="secret">💖 I love sheeli jaaaaannnnn 💖</div>

  <script>
    setTimeout(() => {
      document.getElementById("hint").classList.add("hide");
      document.getElementById("secret").classList.add("show");
    }, 5000);
  </script>
</body>
</html>
