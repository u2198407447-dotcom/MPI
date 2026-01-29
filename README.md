<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<title>PowerPoint Bewertung</title>

<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>

<style>
body {
  font-family: Arial, sans-serif;
  background: #f4f6f8;
  text-align: center;
  padding: 40px;
}
button {
  padding: 15px;
  margin: 10px;
  width: 260px;
  font-size: 18px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  background: #4CAF50;
  color: white;
}
.admin {
  background: #1976D2;
}
#results {
  margin-top: 20px;
  font-size: 18px;
}
</style>
</head>

<body>

<h1>Wie fandet ihr meine PowerPoint?</h1>

<button onclick="vote('sehr gut')">👍 Sehr gut</button><br>
<button onclick="vote('gut')">🙂 Gut</button><br>
<button onclick="vote('okay')">😐 Okay</button><br>
<button onclick="vote('schlecht')">👎 Schlecht</button>

<hr>

<button class="admin" onclick="showResults()">🔐 AUSZÄHLUNG (Admin)</button>

<div id="results">Noch keine Auswertung.</div>

<script>
/* 🔥 FIREBASE KONFIGURATION 🔥 */
const firebaseConfig = {
  apiKey: "DEIN_API_KEY",
  authDomain: "DEIN_AUTH_DOMAIN",
  projectId: "DEIN_PROJECT_ID",
};

firebase.initializeApp(firebaseConfig);
const db = firebase.firestore();

/* 🗳️ Abstimmen */
function vote(option) {
  db.collection("votes").add({ option });
  alert("Danke für deine Stimme!");
}

/* 🔐 Admin-Auswertung */
async function showResults() {
  const code = prompt("Admin-Code:");

  if (code !== "LEHRER123") {
    alert("Falscher Code");
    return;
  }

  const snapshot = await db.collection("votes").get();

  const counts = {
    "sehr gut": 0,
    "gut": 0,
    "okay": 0,
    "schlecht": 0
  };

  snapshot.forEach(doc => {
    counts[doc.data().option]++;
  });

  document.getElementById("results").innerHTML = `
    📊 <b>Auswertung</b><br><br>
    👍 Sehr gut: ${counts["sehr gut"]}<br>
    🙂 Gut: ${counts["gut"]}<br>
    😐 Okay: ${counts["okay"]}<br>
    👎 Schlecht: ${counts["schlecht"]}
  `;
}
</script>

</body>
</html>
