<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Nordicslots - Top 10</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: Arial, sans-serif;
      color: white;
      overflow-x: hidden;
      background-color: #000;
    }

    /* Background money rain GIF */
    .background {
      position: fixed;
      top: 0;
      left: 0;
      z-index: -1;
      width: 100%;
      height: 100%;
      background: black url("https://media.giphy.com/media/l41lFw057lAJQMwg0/giphy.gif") center center repeat;
      background-size: cover;
      opacity: 0.15;
    }

    header {
      padding: 2rem;
      text-align: center;
      background-color: rgba(0, 0, 0, 0.8);
    }

    header h1 {
      color: #39ff14; /* neon green (giftgrün) */
      font-size: 2.5rem;
      margin: 0;
    }

    header p {
      margin-top: 0.5rem;
      color: #ccc;
    }

    .user-list {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      padding: 2rem;
      gap: 1rem;
    }

    .user-card {
      background: rgba(0, 0, 0, 0.7);
      border: 1px solid #444;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,255,0,0.3);
      padding: 1rem;
      width: 250px;
      text-align: center;
    }

    .user-card h3 {
      margin-bottom: 0.5rem;
    }

    .user-card a.button {
      display: inline-block;
      margin-top: 0.5rem;
      padding: 0.5rem 1rem;
      background: #00cc66;
      color: white;
      border-radius: 5px;
      text-decoration: none;
    }

    footer {
      margin-top: 2rem;
      padding: 1rem;
      background: rgba(0, 0, 0, 0.8);
      text-align: center;
    }

    .social-links a {
      margin: 0 1rem;
      color: #00ccff;
      text-decoration: none;
      font-weight: bold;
    }

    .social-links a:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>

  <div class="background"></div>

  <header>
    <h1>Nordicslots</h1>
    <p>Top 10 Players Overview</p>
  </header>

  <main>
    <div class="user-list" id="userList">
      <!-- User cards will be injected here -->
    </div>
  </main>

  <footer>
    <div class="social-links">
      <a href="https://discord.com" target="_blank">Discord</a>
      <a href="https://twitter.com" target="_blank">Twitter</a>
      <a href="https://instagram.com" target="_blank">Instagram</a>
    </div>
  </footer>

  <script>
    const apiData = [
      { name: "Alice", value: 1200, link: "https://yourlink.com/alice" },
      { name: "Bob", value: 1150, link: "https://yourlink.com/bob" },
      { name: "Charlie", value: 1100, link: "https://yourlink.com/charlie" },
      { name: "David", value: 1075, link: "https://yourlink.com/david" },
      { name: "Eva", value: 1050, link: "https://yourlink.com/eva" },
      { name: "Fritz", value: 1020, link: "https://yourlink.com/fritz" },
      { name: "Greta", value: 1000, link: "https://yourlink.com/greta" },
      { name: "Hans", value: 980, link: "https://yourlink.com/hans" },
      { name: "Ines", value: 960, link: "https://yourlink.com/ines" },
      { name: "Jonas", value: 940, link: "https://yourlink.com/jonas" }
    ];

    const userList = document.getElementById("userList");

    apiData.forEach(user => {
      const card = document.createElement("div");
      card.className = "user-card";
      card.innerHTML = `
        <h3>${user.name}</h3>
        <p>Score: ${user.value}</p>
        <a href="${user.link}" class="button" target="_blank">View Profile</a>
      `;
      userList.appendChild(card);
    });
  </script>

</body>
</html>
