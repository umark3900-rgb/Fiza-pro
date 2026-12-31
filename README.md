# Fiza-pro
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fiza Pro - Fiza AI</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #080d18;
  color: white;
  height: 100vh;
  display: flex;
  justify-content: center;
}

.app {
  width: 100%;
  max-width: 650px;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #101827;
}

header {
  padding: 18px;
  background: #151f32;
  border-bottom: 1px solid #26344a;
}

header h2 {
  margin: 0;
  color: #54d6ff;
}

header p {
  margin: 6px 0 0;
  color: #aab8ca;
  font-size: 13px;
}

.chat {
  flex: 1;
  overflow-y: auto;
  padding: 18px;
}

.message {
  padding: 13px 15px;
  border-radius: 14px;
  margin-bottom: 12px;
  max-width: 85%;
  line-height: 1.5;
  overflow-wrap: anywhere;
}

.bot {
  background: #202e43;
  border: 1px solid #30425b;
}

.user {
  background: #087eaa;
  margin-left: auto;
}

.input-area {
  display: flex;
  gap: 9px;
  padding: 14px;
  background: #151f32;
}

input {
  flex: 1;
  min-width: 0;
  padding: 14px;
  border: 1px solid #34445d;
  border-radius: 12px;
  background: #0c1422;
  color: white;
  outline: none;
}

button {
  padding: 0 19px;
  border: none;
  border-radius: 12px;
  background: #13b8e8;
  color: #06111b;
  font-weight: bold;
  cursor: pointer;
}

button:disabled {
  opacity: .5;
}

</style>
</head>

<body>
<div class="app">

<header>
  <h2>✦ Fiza Pro</h2>
  <p>Fiza AI • Sajjad Project</p>
</header>

<div class="chat" id="chat">
  <div class="message bot">
    Assalamualaikum! Main Fiza AI hoon.
    Aap mujhe message bhej sakte hain.
  </div>
</div>

<div class="input-area">
  <input id="message" type="text"
    placeholder="Type your message..."
    autocomplete="off">
  <button id="send" onclick="sendMessage()">SEND</button>
</div>

</div>

<script>
const chat = document.getElementById("chat");
const input = document.getElementById("message");
const sendButton = document.getElementById("send");

function addMessage(text, type) {
  const div = document.createElement("div");
  div.className = "message " + type;
  div.textContent = text;
  chat.appendChild(div);
  chat.scrollTop = chat.scrollHeight;
  return div;
}

async function sendMessage() {
  const message = input.value.trim();

  if (!message || sendButton.disabled) return;

  addMessage(message, "user");
  input.value = "";

  sendButton.disabled = true;
  const loading = addMessage("Fiza AI is thinking...", "bot");

  try {
    const response = await fetch("/api/chat", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify({ message })
    });

    const data = await response.json();

    if (!response.ok) {
      throw new Error(data.error || "Server error");
    }

    loading.textContent =
      data.reply || data.response || "No reply received.";

  } catch (error) {
    loading.textContent =
      "Fiza AI server se connection nahi ho raha. Backend check karo.";
  } finally {
    sendButton.disabled = false;
    input.focus();
  }
}

input.addEventListener("keydown", function(event) {
  if (event.key === "Enter") {
    sendMessage();
  }
});
</script>

</body>
</html>
