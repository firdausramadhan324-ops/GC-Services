<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GC Services</title>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f2f2f2;
}

/* SCREEN */
.screen {
  display: none;
  padding: 20px;
}

.active {
  display: block;
}

/* WELCOME */
#welcome {
  background: #1976D2;
  color: white;
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

/* HEADER */
.header {
  text-align: center;
  font-size: 22px;
  font-weight: bold;
  margin-bottom: 20px;
}

/* BUTTON */
.menu-btn, button {
  display: block;
  width: 100%;
  padding: 12px;
  margin: 10px 0;
  background: #1976D2;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}

.menu-btn:hover, button:hover {
  background: #125aa3;
}

input, textarea, select {
  width: 100%;
  padding: 8px;
  margin: 8px 0;
  border-radius: 6px;
  border: 1px solid #ccc;
}
</style>
</head>
<body>

<!-- SCREEN 1 -->
<div id="welcome" class="screen active">
  <h1>Selamat Datang</h1>
  <p>GC Services</p>
</div>

<!-- SCREEN 2 -->
<div id="home" class="screen">
  <div class="header">GC Services</div>

  <button class="menu-btn" onclick="openScreen('jadwal')">
    Fitur Konseling Online (Penjadwalan)
  </button>

  <button class="menu-btn" onclick="openScreen('chat')">
    Konseling Chat
  </button>

  <button class="menu-btn" onclick="openScreen('kotak')">
    Kotak Masalah Siswa (Anonim)
  </button>
</div>

<!-- FITUR 1 -->
<div id="jadwal" class="screen">
  <div class="header">Penjadwalan Konseling</div>

  <label>Nama:</label>
  <input type="text" placeholder="Masukkan nama">

  <label>Pilih Jenis Konseling:</label>
  <select>
    <option>Tatap Muka</option>
    <option>Virtual (Zoom/Meet)</option>
  </select>

  <label>Tanggal:</label>
  <input type="date">

  <button onclick="alert('Permintaan jadwal dikirim!')">Kirim</button>
  <button onclick="openScreen('home')">Kembali</button>
</div>

<!-- FITUR 2 -->
<div id="chat" class="screen">
  <div class="header">Konseling Chat</div>

  <div id="chatBox" style="height:200px; overflow:auto; background:#fff; padding:10px; border-radius:8px; margin-bottom:10px;"></div>

  <input type="text" id="chatInput" placeholder="Tulis pesan...">
  <button onclick="sendMessage()">Kirim</button>
  <button onclick="openScreen('home')">Kembali</button>
</div>

<!-- FITUR 3 -->
<div id="kotak" class="screen">
  <div class="header">Kotak Masalah Siswa (Anonim)</div>

  <textarea rows="5" placeholder="Tulis masalah kamu secara anonim..."></textarea>
  <button onclick="alert('Pesan anonim terkirim!')">Kirim</button>
  <button onclick="openScreen('home')">Kembali</button>
</div>

<script>

/* LOADING 2 DETIK */
setTimeout(() => {
  document.getElementById("welcome").classList.remove("active");
  document.getElementById("home").classList.add("active");
}, 2000);

/* PINDAH SCREEN */
function openScreen(id) {
  document.querySelectorAll(".screen").forEach(screen => {
    screen.classList.remove("active");
  });
  document.getElementById(id).classList.add("active");
}

/* CHAT */
function sendMessage() {
  let input = document.getElementById("chatInput");
  let chatBox = document.getElementById("chatBox");

  if(input.value.trim() !== "") {
    chatBox.innerHTML += "<p><b>Kamu:</b> " + input.value + "</p>";
    input.value = "";
    chatBox.scrollTop = chatBox.scrollHeight;
  }
}

</script>

</body>
</html>
