
<!DOCTYPE html>
<html lang="no">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tysk Ordstorm 🇩🇪</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #d9e4f5, #f7f9fc);
    text-align: center;
    padding: 40px;
  }
  h1 { color: #1a237e; }
  #game { margin-top: 30px; }
  input { padding: 10px; width: 200px; font-size: 16px; }
  button { padding: 10px 20px; font-size: 16px; margin: 10px; }
  #feedback { margin-top: 15px; font-weight: bold; }
  #score, #timer { font-size: 18px; margin-top: 10px; }
</style>
</head>
<body>

<h1>Tysk Ordstorm 🇩🇪</h1>
<p>Oversett det norske ordet til tysk. Du har 2 minutter!</p>

<div id="game">
  <h2 id="norskOrd"></h2>
  <input type="text" id="svar" placeholder="Skriv tysk ord her" autofocus>
  <button onclick="sjekkSvar()">Send</button>
  <div id="feedback"></div>
  <div id="score">Poeng: 0</div>
  <div id="timer">Tid igjen: 120 sek</div>
</div>

<script>
const words = {
  // Substantiv
  "bil": {tysk: "das Auto", strong: false},
  "hund": {tysk: "der Hund", strong: false},
  "katt": {tysk: "die Katze", strong: false},
  "bok": {tysk: "das Buch", strong: false},
  "vindu": {tysk: "das Fenster", strong: false},
  "sol": {tysk: "die Sonne", strong: false},
  "vind": {tysk: "der Wind", strong: false},
  "sky": {tysk: "die Wolke", strong: false},
  "tåke": {tysk: "der Nebel", strong: false},
  "regn": {tysk: "der Regen", strong: false},
  "snø": {tysk: "der Schnee", strong: false},
  "mor": {tysk: "die Mutter", strong: false},
  "far": {tysk: "der Vater", strong: false},
  "søster": {tysk: "die Schwester", strong: false},
  "bror": {tysk: "der Bruder", strong: false},
  "bestemor": {tysk: "die Oma", strong: false},
  "bestefar": {tysk: "der Opa", strong: false},
  "barn": {tysk: "das Kind", strong: false},
  "tante": {tysk: "die Tante", strong: false},
  "onkel": {tysk: "der Onkel", strong: false},

  // Adjektiv
  "stor": {tysk: "groß", strong: false},
  "liten": {tysk: "klein", strong: false},
  "vakker": {tysk: "schön", strong: false},
  "rask": {tysk: "schnell", strong: false},
  "trist": {tysk: "traurig", strong: false},
  "glad": {tysk: "glücklich", strong: false},
  "rolig": {tysk: "ruhig", strong: false},

  // Verb (sterke + svake)
  "å gå": {tysk: "zu gehen", strong: true},
  "å spise": {tysk: "zu essen", strong: true},
  "å sove": {tysk: "zu schlafen", strong: true},
  "å snakke": {tysk: "zu sprechen", strong: false},
  "å skrive": {tysk: "zu schreiben", strong: false},
  "å begynne": {tysk: "zu beginnen", strong: true},
  "å få": {tysk: "zu bekommen", strong: true},
  "å falle": {tysk: "zu fallen", strong: true},
  "å finne": {tysk: "zu finden", strong: true},
  "å fly": {tysk: "zu fliegen", strong: true},
  "å fryse": {tysk: "zu frieren", strong: true},
  "å gi": {tysk: "zu geben", strong: true},
  "å like": {tysk: "zu mögen", strong: true}
};

let norskOrd = "";
let poeng = 0;
let tidIgjen = 120;
let spillAktivt = true;

const norskEl = document.getElementById("norskOrd");
const svarEl = document.getElementById("svar");
const feedbackEl = document.getElementById("feedback");
const scoreEl = document.getElementById("score");
const timerEl = document.getElementById("timer");

function nyttOrd() {
  const keys = Object.keys(words);
  norskOrd = keys[Math.floor(Math.random() * keys.length)];
  norskEl.textContent = norskOrd;
  svarEl.value = "";
  svarEl.focus();
}

function sjekkSvar() {
  if (!spillAktivt) return;
  const brukersvar = svarEl.value.trim().toLowerCase();
  const riktig = words[norskOrd].tysk.toLowerCase();

  if (brukersvar === riktig) {
    const ekstra = words[norskOrd].strong ? 200 : 100;
    poeng += ekstra;
    feedbackEl.textContent = `✅ Riktig! +${ekstra} poeng`;
  } else {
    feedbackEl.textContent = `❌ Feil! Riktig svar: ${words[norskOrd].tysk}`;
  }

  scoreEl.textContent = `Poeng: ${poeng}`;
  nyttOrd();
}

function startTimer() {
  const countdown = setInterval(() => {
    if (!spillAktivt) return clearInterval(countdown);
    tidIgjen--;
    timerEl.textContent = `Tid igjen: ${tidIgjen} sek`;
    if (tidIgjen <= 0) {
      spillAktivt = false;
      norskEl.textContent = "⏰ Tida er ute!";
      feedbackEl.textContent = `Du fikk ${poeng} poeng!`;
      svarEl.disabled = true;
    }
  }, 1000);
}

nyttOrd();
startTimer();

svarEl.addEventListener("keydown", e => {
  if (e.key === "Enter") sjekkSvar();
});
</script>

</body>
</html>
