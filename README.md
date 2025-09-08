<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Cyber-Ancestral Offerings</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    body {
      background-color: #1a1a1a;
      color: #ffffff;
      font-family: Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      padding: 20px;
    }
    .container {
      text-align: center;
      max-width: 600px;
      padding: 20px;
      background-color: #2d2d2d;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.5);
    }
    .offering-button {
      width: 100px;
      height: 100px;
      margin: 10px;
      border-radius: 10px;
      cursor: pointer;
      transition: transform 0.2s;
    }
    .offering-button:hover {
      transform: scale(1.1);
    }
    .offering-item {
      display: flex;
      align-items: center;
      margin: 10px 0;
      opacity: 0;
      transition: opacity 0.5s;
    }
    .offering-image {
      width: 80px;
      height: 80px;
      border-radius: 10px;
      margin-right: 10px;
    }
    .offering-message {
      font-size: 1.1em;
      color: #ffd700; /* Gold for traditional aesthetic */
    }
  </style>
</head>
<body>
  <div class="container">
    <h1 class="text-3xl font-bold mb-6">Cyber-Ancestral Offerings</h1>
    <p class="mb-6">Click an offering to honor the ancestors:</p>
    <div class="flex justify-center flex-wrap">
      <img class="offering-button" src="https://via.placeholder.com/100x100.png?text=Incense" alt="Incense" onclick="offer('incense', 'Incense offered to the ancestors')">
      <img class="offering-button" src="https://via.placeholder.com/100x100.png?text=Flowers" alt="Flowers" onclick="offer('flowers', 'Flowers offered to the ancestors')">
      <img class="offering-button" src="https://via.placeholder.com/100x100.png?text=Fruits" alt="Fruits" onclick="offer('fruits', 'Fruits offered to the ancestors')">
    </div>
    <div id="offeringsList" class="mt-6"></div>
  </div>

  <script>
    function offer(type, message) {
      const offeringsList = document.getElementById('offeringsList');
      const images = {
        incense: 'https://via.placeholder.com/80x80.png?text=Incense',
        flowers: 'https://via.placeholder.com/80x80.png?text=Flowers',
        fruits: 'https://via.placeholder.com/80x80.png?text=Fruits'
      };

      // Create new offering item
      const offeringDiv = document.createElement('div');
      offeringDiv.className = 'offering-item';
      offeringDiv.innerHTML = `
        <img class="offering-image" src="${images[type]}" alt="${type}">
        <p class="offering-message">${message}</p>
      `;
      offeringsList.appendChild(offeringDiv);

      // Fade-in animation
      setTimeout(() => {
        offeringDiv.style.opacity = 1;
      }, 10);
    }
  </script>
</body>
</html>
