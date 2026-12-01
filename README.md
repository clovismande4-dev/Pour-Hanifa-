# Pour-Hanifa-
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Joyeux Anniversaire Hanifa 🎂✨</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background: linear-gradient(160deg, #faf5f3 0%, #f3e6e3 100%);
      font-family: 'Georgia', serif;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 20px;
      color: #2c2c2c;
      overflow-x: hidden;
    }

    .card {
      background: #ffffff;
      padding: 36px 26px;
      border-radius: 18px;
      box-shadow: 0 14px 36px rgba(112, 28, 39, 0.08);
      text-align: center;
      max-width: 450px;
      width: 100%;
      border: 1px solid #eedad6;
      transition: all 0.35s ease;
      position: relative;
      z-index: 2;
    }

    .hidden {
      display: none !important;
    }

    .progress-wrap {
      width: 100%;
      height: 6px;
      background-color: #f4e8e6;
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 18px;
    }

    .progress-bar {
      height: 100%;
      width: 10%;
      background-color: #701c27;
      border-radius: 999px;
      transition: width 0.4s ease;
    }

    .step-counter {
      font-size: 11px;
      color: #a08e8c;
      margin-bottom: 8px;
      letter-spacing: 1px;
    }

    .heart-icon {
      font-size: 38px;
      margin-bottom: 12px;
      line-height: 1.2;
    }

    .subtitle {
      font-size: 11px;
      letter-spacing: 2.2px;
      text-transform: uppercase;
      color: #8c7b79;
      margin-bottom: 10px;
    }

    h1 {
      font-size: 22px;
      color: #701c27;
      margin-bottom: 14px;
      font-weight: normal;
      line-height: 1.4;
    }

    p.joke {
      font-size: 12.5px;
      font-style: italic;
      color: #96817f;
      margin-bottom: 20px;
      line-height: 1.5;
    }

    .btn-container {
      display: flex;
      flex-direction: column;
      gap: 10px;
      align-items: center;
      margin-top: 18px;
    }

    .btn-row {
      display: flex;
      gap: 10px;
      width: 100%;
      margin-top: 18px;
      align-items: center;
    }

    button {
      padding: 12px 18px;
      border-radius: 10px;
      font-family: inherit;
      font-size: 14px;
      cursor: pointer;
      border: 1px solid #701c27;
      transition: transform 0.2s, background-color 0.2s, opacity 0.2s;
      width: 100%;
    }

    button:active {
      transform: scale(0.98);
    }

    .btn-primary {
      background-color: #701c27;
      color: white;
    }

    .btn-primary:hover {
      background-color: #58141e;
    }

    .btn-option {
      background-color: white;
      color: #701c27;
      border-color: #e8d5d3;
    }

    .btn-option:hover {
      background-color: #fcebe9;
      border-color: #701c27;
    }

    .banner-box {
      background-color: #701c27;
      color: white;
      padding: 16px;
      border-radius: 12px;
      font-size: 16px;
      font-weight: bold;
      margin: 18px 0;
      letter-spacing: 0.4px;
      line-height: 1.45;
    }

    .candles-stage {
      background-color: #fdf8f6;
      border: 1px dashed #e2c8c4;
      border-radius: 14px;
      padding: 20px 14px;
      margin: 16px 0;
    }

    .candles-row {
      display: flex;
      justify-content: center;
      gap: 12px;
      font-size: 28px;
      margin-bottom: 12px;
      flex-wrap: wrap;
    }

    .candle-btn {
      width: auto;
      padding: 8px 12px;
      font-size: 22px;
      background: #fff;
      border: 1px solid #ead6d3;
      border-radius: 10px;
    }

    .letter-box {
      text-align: left;
      background-color: #fcf9f8;
      border: 1px solid #efe2df;
      border-radius: 12px;
      padding: 18px;
      margin: 16px 0;
      max-height: 260px;
      overflow-y: auto;
      font-size: 14px;
      line-height: 1.65;
      color: #3a3433;
    }

    .letter-box p {
      margin-bottom: 12px;
    }

    .letter-box p:last-child {
      margin-bottom: 0;
    }

    textarea {
      width: 100%;
      height: 85px;
      padding: 12px;
      border: 1px solid #e0d0ce;
      border-radius: 10px;
      margin-top: 12px;
      margin-bottom: 16px;
      font-family: inherit;
      font-size: 13px;
      outline: none;
      resize: none;
    }

    textarea:focus {
      border-color: #701c27;
    }

    .confetti {
      position: fixed;
      top: -20px;
      font-size: 22px;
      animation: fall linear forwards;
      z-index: 1;
      pointer-events: none;
    }

    @keyframes fall {
      to {
        transform: translateY(108vh) rotate(360deg);
      }
    }
  </style>
</head>
<body>

  <div class="card">
    <div class="step-counter" id="step-counter">Étape 1 / 9</div>
    <div class="progress-wrap">
      <div class="progress-bar" id="progress-bar"></div>
    </div>

    <!-- ÉTAPE 1 -->
    <div id="step1">
      <div class="heart-icon">🕵️‍♀️</div>
      <div class="subtitle">Contrôle d'identité</div>
      <h1>On est quel jour aujourd'hui exactement ??? 🧐</h1>
      <p class="joke">Réfléchis bien avant de cliquer, je vérifie tout...</p>
      <div class="btn-container">
        <button class="btn-option" onclick="goTo(2, 'normal')">Un jour ordinaire, comme tous les autres 🙄</button>
        <button class="btn-option" onclick="goTo(2, 'special')">Le jour le plus important de l'année ✨👑</button>
      </div>
    </div>

    <!-- ÉTAPE 2 -->
    <div class="hidden" id="step2">
      <div class="heart-icon">📅</div>
      <div class="subtitle">Confirmation du dossier</div>
      <h1 id="s2-title">Tu es sûre de ta réponse ? 🤔</h1>
      <p class="joke">Parce que selon mes archives secrètes, quelqu'un fête son anniversaire aujourd'hui !</p>
      <div class="btn-container">
        <button class="btn-option" onclick="goTo(3, 'denial')">Je ne vois pas du tout de qui tu parles 😇</button>
        <button class="btn-option" onclick="goTo(3, 'proud')">Eh oui, c'est bien mon jour ! 🥳❤️</button>
      </div>
    </div>

    <!-- ÉTAPE 3 -->
    <div class="hidden" id="step3">
      <div class="heart-icon">⏳</div>
      <div class="subtitle">Bilan de l'année écoulée</div>
      <h1 id="s3-title">Un an de plus au compteur... ça te fait quel effet ? 😂</h1>
      <p class="joke">Ne t'inquiète pas, l'âge c'est juste un chiffre (mais j'avais envie de te taquiner).</p>
      <div class="btn-container">
        <button class="btn-option" onclick="goTo(4, 'young')">Toujours aussi fraîche et imbattable ! 😤✨</button>
        <button class="btn-option" onclick="goTo(4, 'wise')">Plus belle, plus forte et encore plus rayonnante 💖</button>
      </div>
    </div>

    <!-- ÉTAPE 4 -->
    <div class="hidden" id="step4">
      <div class="heart-icon">🕯️</div>
      <div class="subtitle">Rituel du gâteau</div>
      <h1>Clique sur chaque bougie pour la souffler et faire un vœu !</h1>
      <p class="joke" id="candle-status">Bougies allumées : 5 / 5</p>

      <div class="candles-stage">
        <div class="candles-row" id="candles-row"></div>
        <p id="wish-hint" style="font-size: 13px; color: #701c27;">
          Souffle les 5 bougies pour débloquer la suite...
        </p>
      </div>

      <button class="btn-primary hidden" id="btn-after-candles" onclick="goTo(5)">
        Continuer vers la surprise suivante ✨
      </button>
    </div>

    <!-- ÉTAPE 5 -->
    <div class="hidden" id="step5">
      <div class="heart-icon">🎁</div>
      <div class="subtitle">Question piège</div>
      <h1>Est-ce que tu veux ton cadeau d'anniversaire ? 😜</h1>
      <p class="joke" id="joke-text-1">Fais attention au bouton d'à côté...</p>

      <div class="btn-row">
        <button class="btn-primary" onclick="goTo(6)">Oui, j'accepte tout ! 😍❤️</button>
        <button class="btn-option" id="btn-no-1" style="width: auto;" onclick="handleNo1()">Non</button>
      </div>
    </div>

    <!-- ÉTAPE 6 -->
    <div class="hidden" id="step6">
      <div class="heart-icon">🥂</div>
      <div class="subtitle">Programme de fête</div>
      <h1>Si on devait fêter ça ensemble, tu préfères quoi ?</h1>
      <p class="joke">Choisis ton ambiance idéale pour célébrer ça comme il se doit.</p>

      <div class="btn-container">
        <button class="btn-option" onclick="goTo(7, 'Dîner & douceurs')">Un bon repas + des douceurs sucrées 🍽️🍰</button>
        <button class="btn-option" onclick="goTo(7, 'Soirée chill & rires')">Un moment calme, des fous rires et de la musique 🎶✨</button>
        <button class="btn-option" onclick="goTo(7, 'Surprise totale')">Je te laisse gérer la surprise de A à Z 🎁😉</button>
      </div>
    </div>

    <!-- ÉTAPE 7 -->
    <div class="hidden" id="step7">
      <div class="heart-icon">💌</div>
      <div class="subtitle">Petit mot pour toi, Hanifa</div>
      <h1>Joyeux Anniversaire mon cœur ! ❤️</h1>

      <div class="banner-box" id="chosen-vibe-box">
        🎂 Une nouvelle année pleine de lumière ✨
      </div>

      <div class="letter-box">
        <p>Joyeux anniversaire, Hanifa.</p>
        <p>
          Aujourd'hui est un jour spécial parce que c'est le tien. Je voulais prendre le temps de te dire à quel point ta présence, ton sourire, ta façon d'être et tout ce que tu apportes comptent énormément.
        </p>
        <p>
          Je te souhaite une année remplie de paix intérieure, de réussite dans tout ce que tu entreprends, de belles surprises, de santé et de moments qui te font vraiment vibrer.
        </p>
        <p>
          Que chaque jour de cette nouvelle année te rapproche un peu plus de tes rêves, et que tu n'oublies jamais à quel point tu mérites d'être heureuse et entourée d'amour.
        </p>
        <p>
          Profite pleinement de ta journée, souris sans retenue, et garde cette belle énergie qui te caractérise. ❤️
        </p>
      </div>

      <button class="btn-primary" onclick="goTo(8)">Lire la suite →</button>
    </div>

    <!-- ÉTAPE 8 -->
    <div class="hidden" id="step8">
      <div class="heart-icon">📝</div>
      <div class="subtitle">Ton tour de parler</div>
      <h1>Un petit mot pour ton anniversaire ?</h1>
      <p class="joke">Écris ce que tu veux : un vœu, une réaction, une demande spéciale ou juste un mot doux.</p>

      <textarea id="hanifa-note" placeholder="Écris ton message ici... (facultatif)"></textarea>
      <button class="btn-primary" onclick="finishCard()">Sceller ma carte d'anniversaire 🎉</button>
    </div>

    <!-- ÉTAPE 9 : FINALE -->
    <div class="hidden" id="step9">
      <div class="heart-icon">🎂🥳💖🎈</div>
      <div class="subtitle">Carte complétée</div>
      <h1>Encore Joyeux Anniversaire, Hanifa !</h1>

      <div class="banner-box">
        ✨ Que cette nouvelle année soit la plus belle jusqu'ici ✨
      </div>

      <p id="final-vibe" style="color: #701c27; font-weight: bold; font-size: 15px; margin-bottom: 12px;"></p>
      <p id="final-note" style="color: #555; font-size: 14px; font-style: italic; line-height: 1.6; margin-bottom: 20px;"></p>

      <button class="btn-option" onclick="restartCard()">Rejouer la carte depuis le début 🔄</button>
    </div>
  </div>

  <script>
    const totalSteps = 9;
    let currentStep = 1;
    let noCount1 = 0;
    let blownCandles = 0;
    const totalCandles = 5;
    let selectedVibe = "Une nouvelle année pleine de lumière ✨";

    const state = {
      dayChoice: "",
      moodChoice: "",
      ageChoice: ""
    };

    const noJokes1 = [
      "Oups... le bouton 'Non' a glissé ! 😜",
      "Tu es sûre ? Le 'Oui' est beaucoup plus joli ❤️",
      "Allez, ne fais pas semblant de refuser 🎁😂",
      "Bon, on va dire que c'est un oui d'office ! 😉"
    ];

    function initCandles() {
      blownCandles = 0;
      const row = document.getElementById("candles-row");
      const status = document.getElementById("candle-status");
      const hint = document.getElementById("wish-hint");
      const nextBtn = document.getElementById("btn-after-candles");

      row.innerHTML = "";
      status.innerText = `Bougies allumées : ${totalCandles} / ${totalCandles}`;
      hint.innerText = "Souffle les 5 bougies pour débloquer la suite...";
      nextBtn.classList.add("hidden");

      for (let i = 0; i < totalCandles; i++) {
        const btn = document.createElement("button");
        btn.className = "candle-btn";
        btn.innerText = "🕯️🔥";
        btn.title = "Souffler cette bougie";
        btn.onclick = function () {
          if (!btn.dataset.blown) {
            btn.dataset.blown = "true";
            btn.innerText = "💨";
            btn.style.opacity = "0.65";
            blownCandles++;

            const remaining = totalCandles - blownCandles;
            status.innerText = `Bougies allumées : ${remaining} / ${totalCandles}`;

            if (blownCandles === totalCandles) {
              hint.innerText = "Toutes les bougies sont soufflées ! Ton vœu est en route ✨";
              nextBtn.classList.remove("hidden");
              launchConfetti(22);
            }
          }
        };
        row.appendChild(btn);
      }
    }

    function goTo(stepNumber, optionValue = "") {
      if (currentStep === 1 && optionValue) {
        state.dayChoice = optionValue;
        const s2Title = document.getElementById("s2-title");
        s2Title.innerText = optionValue === "normal"
          ? "Vraiment un jour ordinaire ?! Tu es sûre ? 🤨"
          : "J'aime cette assurance ! Alors tu confirmes ? 😉";
      }

      if (currentStep === 2 && optionValue) {
        state.moodChoice = optionValue;
        const s3Title = document.getElementById("s3-title");
        s3Title.innerText = optionValue === "denial"
          ? "Menteuse va ! 😂 Un an de plus, ça te fait quel effet ?"
          : "Bien dit ! Et un an de plus, ça te fait quel effet ? 🥳";
      }

      if (currentStep === 3 && optionValue) {
        state.ageChoice = optionValue;
      }

      if (currentStep === 6 && optionValue) {
        selectedVibe = optionValue;
        document.getElementById("chosen-vibe-box").innerText = `🎉 Ambiance choisie : ${selectedVibe}`;
      }

      document.getElementById("step" + currentStep).classList.add("hidden");
      currentStep = stepNumber;
      document.getElementById("step" + currentStep).classList.remove("hidden");

      document.getElementById("step-counter").innerText = `Étape ${currentStep} / ${totalSteps}`;
      document.getElementById("progress-bar").style.width = `${(currentStep / totalSteps) * 100}%`;

      if (currentStep === 4) {
        initCandles();
      }

      if (currentStep === 7) {
        launchConfetti(28);
      }
    }

    function handleNo1() {
      const btnNo = document.getElementById("btn-no-1");
      const jokeText = document.getElementById("joke-text-1");

      noCount1++;
      if (noCount1 < noJokes1.length) {
        jokeText.innerText = noJokes1[noCount1];
        btnNo.style.transform = `scale(${Math.max(0.45, 1 - noCount1 * 0.18)})`;
      } else {
        btnNo.style.display = "none";
        jokeText.innerText = "Le bouton 'Non' a pris des vacances. Clique sur 'Oui' ! ❤️";
      }
    }

    function finishCard() {
      const note = document.getElementById("hanifa-note").value.trim();
      document.getElementById("final-vibe").innerText = `Ambiance retenue : ${selectedVibe}`;

      const finalNoteEl = document.getElementById("final-note");
      if (note) {
        finalNoteEl.innerText = `Ton petit mot : « ${note} » 💖`;
      } else {
        finalNoteEl.innerText = "Aucun mot laissé, mais le cœur y est déjà ! Joyeux anniversaire encore une fois 🥰✨";
      }

      goTo(9);
      launchConfetti(45);
    }

    function restartCard() {
      noCount1 = 0;
      const btnNo = document.getElementById("btn-no-1");
      btnNo.style.display = "inline-block";
      btnNo.style.transform = "scale(1)";
      document.getElementById("joke-text-1").innerText = "Fais attention au bouton d'à côté...";
      document.getElementById("hanifa-note").value = "";
      goTo(1);
    }

    function launchConfetti(count = 30) {
      const emojis = ["🎂", "🎉", "❤️", "✨", "🥳", "🎈", "💖", "🕯️"];
      for (let i = 0; i < count; i++) {
        setTimeout(() => {
          const el = document.createElement("div");
          el.className = "confetti";
          el.innerText = emojis[Math.floor(Math.random() * emojis.length)];
          el.style.left = Math.random() * 98 + "vw";
          el.style.animationDuration = (Math.random() * 2 + 2.5) + "s";
          document.body.appendChild(el);
          setTimeout(() => el.remove(), 4800);
        }, i * 70);
      }
    }
  </script>
</body>
</html>
