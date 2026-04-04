## Hi there 👋

<!--
**sheysmith-web/sheysmith-web** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Bible Connections - Passover Edition for Kids</title>
  <style>
    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      margin: 0;
      background: #fff9e6;
      color: #222;
      display: flex;
      flex-direction: column;
      min-height: 100vh;
    }
    header {
      padding: 1rem 1.5rem;
      background: linear-gradient(135deg, #8b4513, #d2691e);
      color: white;
    }
    header h1 {
      margin: 0;
      font-size: 1.6rem;
    }
    header p {
      margin: 0.25rem 0 0;
      font-size: 0.95rem;
    }

    main {
      flex: 1;
      padding: 1.5rem;
      max-width: 900px;
      margin: 0 auto;
    }

    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      margin-bottom: 1rem;
      flex-wrap: wrap;
    }

    .lives {
      font-weight: 600;
    }
    .lives span {
      color: #c0392b;
    }

    .controls button {
      border: none;
      border-radius: 999px;
      padding: 0.45rem 0.9rem;
      margin-right: 0.4rem;
      cursor: pointer;
      font-size: 0.9rem;
    }
    .btn-primary {
      background: #8b4513;
      color: white;
    }
    .btn-secondary {
      background: #ecf0f1;
      color: #2c3e50;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 0.5rem;
      margin-bottom: 1rem;
    }

    .tile {
      background: white;
      border-radius: 0.75rem;
      padding: 0.9rem 0.4rem;
      text-align: center;
      font-size: 0.95rem;
      font-weight: 500;
      cursor: pointer;
      border: 2px solid transparent;
      user-select: none;
      min-height: 3.4rem;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 4px rgba(0,0,0,0.08);
    }
    .tile.selected {
      border-color: #f1c40f;
      background: #fff9d9;
    }
    .tile.solved {
      cursor: default;
      opacity: 0.85;
    }

    .category-row {
      border-radius: 0.75rem;
      padding: 0.7rem 0.9rem;
      margin-bottom: 0.4rem;
      font-size: 0.9rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      color: #222;
    }
    .category-label {
      font-weight: 600;
    }
    .category-difficulty {
      font-size: 0.8rem;
      opacity: 0.9;
    }

    .cat-easy   { background: #ffe4b5; }
    .cat-medium { background: #deb887; }
    .cat-hard   { background: #cd853f; }
    .cat-tricky { background: #d2691e; color: white; }

    .message {
      min-height: 1.4rem;
      margin-bottom: 0.75rem;
      font-size: 0.95rem;
    }
    .message.success { color: #27ae60; }
    .message.error   { color: #c0392b; }

    .footer-note {
      font-size: 0.85rem;
      color: #555;
      margin-top: 1rem;
      border-top: 1px solid #ddd;
      padding-top: 0.75rem;
    }
  </style>
</head>
<body>
  <header>
    <h1>🐑 Bible Connections - Passover Edition 🐑</h1>
    <p>Find groups of four words that belong together from the Passover and Exodus story!</p>
  </header>

  <main>
    <div class="top-bar">
      <div class="lives">Strikes left: <span id="lives">4</span></div>
      <div class="controls">
        <button class="btn-primary" id="btn-check">Check Group</button>
        <button class="btn-secondary" id="btn-clear">Clear Selection</button>
        <button class="btn-secondary" id="btn-new">New Puzzle</button>
      </div>
    </div>

    <div class="message" id="message"></div>

    <div class="grid" id="grid"></div>

    <div id="solvedContainer"></div>

    <div class="footer-note">
      <strong>Passover Tip:</strong> Remember the story of how God rescued His people from slavery in Egypt. Christ is our Passover Lamb! (1 Corinthians 5:7)
    </div>
  </main>

  <script>
    // Passover-themed Bible Connections puzzles for kids:
    const PUZZLES = [
      // Puzzle 1 - Passover Basics
      {
        categories: [
          {
            name: "The Ten Plagues on Egypt",
            difficulty: "easy",
            words: ["FROGS", "LOCUSTS", "DARKNESS", "HAIL"]
          },
          {
            name: "Things Needed for First Passover",
            difficulty: "medium",
            words: ["LAMB", "BLOOD", "UNLEAVENED BREAD", "BITTER HERBS"]
          },
          {
            name: "People in the Exodus Story",
            difficulty: "hard",
            words: ["MOSES", "AARON", "PHARAOH", "MIRIAM"]
          },
          {
            name: "What God Provided in the Wilderness",
            difficulty: "tricky",
            words: ["MANNA", "WATER FROM ROCK", "CLOUD BY DAY", "FIRE BY NIGHT"]
          }
        ]
      },
      // Puzzle 2 - Passover Symbols & Journey
      {
        categories: [
          {
            name: "Items on the Seder Plate",
            difficulty: "easy",
            words: ["SHANK BONE", "EGG", "BITTER HERBS", "PARSLEY"]
          },
          {
            name: "What Happened at the Red Sea",
            difficulty: "medium",
            words: ["WALLS OF WATER", "DRY GROUND", "EGYPTIANS DROWNED", "ISRAEL CROSSED"]
          },
          {
            name: "Instructions for Passover Night",
            difficulty: "hard",
            words: ["SANDALS ON", "STAFF IN HAND", "EAT IN HASTE", "BLOOD ON DOORPOSTS"]
          },
          {
            name: "Things Jesus Did at Last Supper",
            difficulty: "tricky",
            words: ["WASHED FEET", "BROKE BREAD", "GAVE THANKS", "SHARED CUP"]
          }
        ]
      },
      // Puzzle 3 - Passover Meaning & Christ
      {
        categories: [
          {
            name: "What Passover Celebrates",
            difficulty: "easy",
            words: ["FREEDOM", "DELIVERANCE", "REDEMPTION", "GOD'S PROTECTION"]
          },
          {
            name: "Requirements for Passover Lamb",
            difficulty: "medium",
            words: ["UNBLEMISHED", "ONE YEAR OLD", "MALE", "NO BROKEN BONES"]
          },
          {
            name: "Christ Our Passover Lamb",
            difficulty: "hard",
            words: ["SINLESS", "SACRIFICED", "SHED BLOOD", "SAVES US"]
          },
          {
            name: "The Journey to the Promised Land",
            difficulty: "tricky",
            words: ["FORTY YEARS", "MOUNT SINAI", "TEN COMMANDMENTS", "JORDAN RIVER"]
          }
        ]
      },
      // Puzzle 4 - Feast of Unleavened Bread
      {
        categories: [
          {
            name: "Days of Unleavened Bread Facts",
            difficulty: "easy",
            words: ["SEVEN DAYS", "NO LEAVEN", "HOLY CONVOCATION", "SPRING FESTIVAL"]
          },
          {
            name: "What Leaven Represents",
            difficulty: "medium",
            words: ["SIN", "PRIDE", "CORRUPTION", "HYPOCRISY"]
          },
          {
            name: "Moses' Early Life",
            difficulty: "hard",
            words: ["BASKET IN NILE", "PHARAOH'S DAUGHTER", "GREW UP IN PALACE", "BURNING BUSH"]
          },
          {
            name: "After Crossing Red Sea",
            difficulty: "tricky",
            words: ["SANG TO GOD", "MIRIAM DANCED", "BITTER WATER HEALED", "TRAVELED TO SINAI"]
          }
        ]
      },
      // Puzzle 5 - Passover & New Testament
      {
        categories: [
          {
            name: "Jesus' Crucifixion Timing",
            difficulty: "easy",
            words: ["PASSOVER WEEK", "14TH OF NISAN", "LAMB SLAIN", "SAME HOUR"]
          },
          {
            name: "Blood on the Doorposts Meaning",
            difficulty: "medium",
            words: ["FAITH", "OBEDIENCE", "SIGN TO GOD", "DEATH PASSED OVER"]
          },
          {
            name: "New Testament Passover Elements",
            difficulty: "hard",
            words: ["FOOT WASHING", "BREAD", "WINE", "IN REMEMBRANCE"]
          },
          {
            name: "From Bondage to Freedom",
            difficulty: "tricky",
            words: ["SLAVERY TO LIBERTY", "EGYPT TO CANAAN", "SIN TO GRACE", "DEATH TO LIFE"]
          }
        ]
      }
    ];

    const livesEl = document.getElementById("lives");
    const gridEl = document.getElementById("grid");
    const messageEl = document.getElementById("message");
    const solvedContainer = document.getElementById("solvedContainer");
    const btnCheck = document.getElementById("btn-check");
    const btnClear = document.getElementById("btn-clear");
    const btnNew = document.getElementById("btn-new");

    let currentPuzzle = null;
    let tiles = [];
    let selectedIds = new Set();
    let lives = 4;
    let solvedCount = 0;

    function pickRandomPuzzle() {
      const idx = Math.floor(Math.random() * PUZZLES.length);
      return JSON.parse(JSON.stringify(PUZZLES[idx]));
    }

    function difficultyClass(diff) {
      switch (diff) {
        case "easy": return "cat-easy";
        case "medium": return "cat-medium";
        case "hard": return "cat-hard";
        case "tricky": return "cat-tricky";
        default: return "cat-easy";
      }
    }

    function shuffle(array) {
      for (let i = array.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [array[i], array[j]] = [array[j], array[i]];
      }
    }

    function buildGrid() {
      gridEl.innerHTML = "";
      solvedContainer.innerHTML = "";
      messageEl.textContent = "";
      selectedIds.clear();
      tiles = [];
      solvedCount = 0;
      lives = 4;
      livesEl.textContent = lives;

      const allTiles = [];
      currentPuzzle.categories.forEach((cat, catIndex) => {
        cat.words.forEach(word => {
          allTiles.push({
            id: allTiles.length,
            word,
            categoryIndex: catIndex,
            solved: false
          });
        });
      });

      shuffle(allTiles);

      allTiles.forEach(tile => {
        const div = document.createElement("div");
        div.className = "tile";
        div.textContent = tile.word;
        div.dataset.id = tile.id;
        div.addEventListener("click", () => onTileClick(tile.id, div));
        gridEl.appendChild(div);
        tiles.push({ ...tile, element: div });
      });
    }

    function onTileClick(id, element) {
      if (tiles.find(t => t.id === id).solved) return;
      if (selectedIds.has(id)) {
        selectedIds.delete(id);
        element.classList.remove("selected");
      } else {
        if (selectedIds.size >= 4) return;
        selectedIds.add(id);
        element.classList.add("selected");
      }
      messageEl.textContent = "";
      messageEl.className = "message";
    }

    function clearSelection() {
      selectedIds.forEach(id => {
        const t = tiles.find(tile => tile.id === id);
        if (t) t.element.classList.remove("selected");
      });
      selectedIds.clear();
      messageEl.textContent = "";
      messageEl.className = "message";
    }

    function checkGroup() {
      if (selectedIds.size !== 4) {
        messageEl.textContent = "Pick exactly four words from the Passover story!";
        messageEl.className = "message error";
        return;
      }

      const chosen = Array.from(selectedIds).map(id => tiles.find(t => t.id === id));
      const catIndex = chosen[0].categoryIndex;
      const allSameCategory = chosen.every(t => t.categoryIndex === catIndex);

      if (allSameCategory) {
        handleCorrectGroup(chosen, catIndex);
      } else {
        lives--;
        livesEl.textContent = lives;
        messageEl.textContent = "Not quite. Think about the Passover story and what connects these words.";
        messageEl.className = "message error";
        if (lives <= 0) {
          endGame(false);
        }
      }
      clearSelection();
    }

    function handleCorrectGroup(chosenTiles, catIndex) {
      chosenTiles.forEach(t => {
        t.solved = true;
        t.element.classList.add("solved");
        t.element.style.visibility = "hidden";
      });

      const cat = currentPuzzle.categories[catIndex];

      const row = document.createElement("div");
      row.className = "category-row " + difficultyClass(cat.difficulty);
      const label = document.createElement("div");
      label.className = "category-label";
      label.textContent = cat.name;

      const words = document.createElement("div");
      words.textContent = cat.words.join(" · ");

      const diff = document.createElement("div");
      diff.className = "category-difficulty";
      diff.textContent = cat.difficulty.toUpperCase();

      row.appendChild(label);
      row.appendChild(diff);
      row.appendChild(words);
      solvedContainer.appendChild(row);

      solvedCount++;
      messageEl.textContent = "Excellent! You found a Passover connection!";
      messageEl.className = "message success";

      if (solvedCount === 4) {
        endGame(true);
      }
    }

    function endGame(won) {
      if (won) {
        messageEl.textContent = "Amazing! You solved the Passover Connections. Remember: Christ is our Passover Lamb who saves us!";
        messageEl.className = "message success";
      } else {
        messageEl.textContent = "Keep learning about Passover! Try again and think about the Exodus story.";
        messageEl.className = "message error";
      }
      tiles.forEach(t => {
        t.element.style.pointerEvents = "none";
      });
    }

    btnCheck.addEventListener("click", checkGroup);
    btnClear.addEventListener("click", clearSelection);
    btnNew.addEventListener("click", () => {
      currentPuzzle = pickRandomPuzzle();
      buildGrid();
    });

    currentPuzzle = pickRandomPuzzle();
    buildGrid();
  </script>
</body>
</html>
