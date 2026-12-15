```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>A little question</title>
  <style>
    body {
      min-height: 100vh;
      margin: 0;
      display: grid;
      place-items: center;
      background: #fff0f5;
      font-family: system-ui, sans-serif;
      color: #54243a;
    }

    main {
      width: min(90%, 420px);
      padding: 2.5rem;
      border-radius: 24px;
      background: white;
      text-align: center;
      box-shadow: 0 12px 40px #7c31521a;
    }

    h1 { font-size: clamp(1.7rem, 6vw, 2.4rem); }

    .choices {
      display: flex;
      justify-content: center;
      gap: 1.5rem;
      margin-top: 2rem;
    }

    label {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      padding: 0.8rem 1rem;
      border: 1px solid #f0c4d5;
      border-radius: 12px;
      cursor: pointer;
    }

    input { accent-color: #e64980; }
  </style>
</head>
<body>
  <main>
    <h1 id="question">Will you be my girlfriend?</h1>
    <div class="choices">
      <label><input id="first" type="checkbox"> <span>No</span></label>
      <label><input type="checkbox"> <span>Yes</span></label>
    </div>
  </main>

  <script>
    const question = document.querySelector("#question");
    const firstChoice = document.querySelector("#first");

    firstChoice.addEventListener("change", () => {
      if (!firstChoice.checked) return;

      firstChoice.checked = false;
      question.textContent = "No, seriously, will you be my girlfriend?";
      document.querySelectorAll(".choices label span").forEach(option => {
        option.textContent = "Yes";
      });
    });
  </script>
</body>
</html>
```
