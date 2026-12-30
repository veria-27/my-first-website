<!DOCTYPE html> 
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Panel BL story</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      background-color: #ffffff;
      color: #000000;
      font-family: Arial, Helvetica, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    .title {
      margin-top: 18vh;
      font-size: clamp(2rem, 6vw, 3.25rem);
      font-weight: 500;
      letter-spacing: -0.02em;
      text-align: center;
    }

    .start-btn {
      margin-top: 14vh;
      padding: 14px 28px;
      font-size: clamp(1.1rem, 3vw, 1.5rem);
      font-weight: 500; 
      color: #000000;
      background-color: #ffffff;
      border: 1.5px solid #000000;
      cursor: pointer;
      transition: background-color 0.15s ease, color 0.15s ease;
    }

    .start-btn:hover {
      background-color: #000000;
      color: #ffffff;
    }
  </style>
</head>
<body>
  <h1 class="title">Panel BL story</h1>
  <button class="start-btn" id="startCreatingBtn" type="button">start creating</button>

  <script>
    document.getElementById("startCreatingBtn").addEventListener("click", () => {
      // Replace with your next page or view transition, e.g.:
      // window.location.href = "creator.html";
      console.log("Start creating clicked");
    });
  </script>
</body>
</html>