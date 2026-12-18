

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nova AI - Smart Chatbot</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', sans-serif;
}

body {
    background: #f3f4fb;
    color: #222;
    height: 100vh;
    overflow: hidden;
}

.app {
    display: flex;
    height: 100vh;
}

/* SIDEBAR */

.sidebar {
    width: 270px;
    background: #17172b;
    color: white;
    padding: 22px;
    display: flex;
    flex-direction: column;
}

.logo {
    font-size: 25px;
    font-weight: bold;
    margin-bottom: 35px;
    color: #a78bfa;
}

.new-chat {
    background: #7657ed;
    border: none;
    color: white;
    padding: 13px;
    border-radius: 10px;
    cursor: pointer;
    font-size: 15px;
}

.sidebar h4 {
    margin: 30px 0 15px;
    color: #aaa;
}

.history {
    flex: 1;
    overflow-y: auto;
}

.history-item {
    padding: 12px;
    border-radius: 8px;
    margin-bottom: 8px;
    cursor: pointer;
    color: #ddd;
    background: #252540;
    font-size: 14px;
}

.history-item:hover {
    background: #39395b;
}

.sidebar-bottom {
    border-top: 1px solid #444;
    padding-top: 18px;
    font-size: 13px;
    color: #aaa;
}

/* MAIN */

.main {
    flex: 1;
    display: flex;
    flex-direction: column;
    min-width: 0;
}

.topbar {
    height: 70px;
    background: white;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 30px;
    box-shadow: 0 2px 10px #0000000c;
}

.topbar h3 {
    color: #5b42c7;
}

.top-actions button {
    border: none;
    background: #f0edff;
    padding: 10px 13px;
    border-radius: 8px;
    cursor: pointer;
    margin-left: 8px;
}

/* CHAT AREA */

.chat-area {
    flex: 1;
    overflow-y: auto;
    padding: 30px 8%;
}

.welcome {
    text-align: center;
    margin: 80px auto 40px;
    max-width: 600px;
}

.welcome-icon {
    font-size: 55px;
    margin-bottom: 15px;
}

.welcome h1 {
    font-size: 35px;
    color: #5b42c7;
    margin-bottom: 12px;
}

.welcome p {
    color: #777;
    line-height: 1.6;
}

.suggestions {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
    max-width: 650px;
    margin: 25px auto;
}

.suggestion {
    background: white;
    padding: 17px;
    border-radius: 12px;
    border: 1px solid #e6e2f5;
    cursor: pointer;
    text-align: left;
}

.suggestion:hover {
    border-color: #7657ed;
    background: #f8f6ff;
}

/* MESSAGES */

.message {
    display: flex;
    gap: 12px;
    margin-bottom: 25px;
    align-items: flex-start;
}

.avatar {
    min-width: 38px;
    height: 38px;
    border-radius: 50%;
    display: grid;
    place-items: center;
    background: #7657ed;
    color: white;
}

.user-avatar {
    background: #22223b;
}

.message-content {
    background: white;
    padding: 15px 18px;
    border-radius: 12px;
    max-width: 80%;
    line-height: 1.7;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
    box-shadow: 0 2px 8px #00000008;
}

.user-message {
    flex-direction: row-reverse;
}

.user-message .message-content {
    background: #7657ed;
    color: white;
}

.typing {
    color: #7657ed;
    font-size: 14px;
    margin: 10px 0 20px 50px;
}

/* INPUT */

.input-container {
    padding: 18px 8% 25px;
    background: #f3f4fb;
}

.input-box {
    display: flex;
    align-items: center;
    gap: 10px;
    background: white;
    padding: 10px;
    border-radius: 15px;
    box-shadow: 0 3px 20px #00000010;
    border: 1px solid #e6e2f5;
}

.input-box textarea {
    flex: 1;
    border: none;
    outline: none;
    resize: none;
    max-height: 120px;
    min-height: 30px;
    padding: 8px;
    font-size: 15px;
}

.input-box button {
    border: none;
    cursor: pointer;
    border-radius: 10px;
    padding: 12px;
}

.voice-btn {
    background: #eeeaff;
}

.send-btn {
    background: #7657ed;
    color: white;
    font-size: 17px;
}

.input-container p {
    text-align: center;
    font-size: 11px;
    color: #999;
    margin-top: 12px;
}

/* DARK MODE */

body.dark {
    background: #10101e;
    color: white;
}

body.dark .topbar,
body.dark .message-content,
body.dark .suggestion,
body.dark .input-box {
    background: #202039;
    color: white;
    border-color: #393957;
}

body.dark .input-container {
    background: #10101e;
}

body.dark .input-box textarea {
    background: transparent;
    color: white;
}

body.dark .welcome p {
    color: #bbb;
}

body.dark .suggestion:hover {
    background: #30304c;
}

@media(max-width:750px) {
    .sidebar {
        width: 65px;
        padding: 15px 8px;
        align-items: center;
    }

    .logo {
        font-size: 22px;
    }

    .sidebar .new-chat {
        font-size: 0;
        width: 45px;
    }

    .sidebar .new-chat::after {
        content: "+";
        font-size: 22px;
    }

    .sidebar h4,
    .history,
    .sidebar-bottom {
        display: none;
    }

    .topbar {
        padding: 0 12px;
    }

    .chat-area {
        padding: 20px 12px;
    }

    .welcome {
        margin-top: 50px;
    }

    .welcome h1 {
        font-size: 27px;
    }

    .suggestions {
        grid-template-columns: 1fr;
    }

    .input-container {
        padding: 12px;
    }

    .message-content {
        max-width: 85%;
    }
}
</style>
</head>

<body>

<div class="app">

    <aside class="sidebar">

        <div class="logo">✦ NOVA AI</div>

        <button class="new-chat" onclick="newChat()">＋ New Chat</button>

        <h4>RECENT CHATS</h4>

        <div class="history" id="history"></div>

        <div class="sidebar-bottom">
            ✨ Powered by Nova AI<br><br>
            Smart Assistant v1.0
        </div>

    </aside>

    <main class="main">

        <header class="topbar">
            <h3>Nova AI Assistant</h3>

            <div class="top-actions">
                <button onclick="toggleDark()">🌙</button>
                <button onclick="newChat()">＋</button>
            </div>
        </header>

        <section class="chat-area" id="chatArea">

            <div class="welcome" id="welcome">

                <div class="welcome-icon">🤖</div>

                <h1>Hello! I'm Nova AI</h1>

                <p>
                    Your intelligent virtual assistant.
                    Ask me anything and let's explore new ideas together!
                </p>

            </div>

            <div class="suggestions" id="suggestions">

                <button class="suggestion" onclick="askSuggestion('Explain Artificial Intelligence')">
                    💡 Explain Artificial Intelligence
                </button>

                <button class="suggestion" onclick="askSuggestion('Write a Python program')">
                    💻 Write a Python program
                </button>

                <button class="suggestion" onclick="askSuggestion('Give me project ideas')">
                    🚀 Give me project ideas
                </button>

                <button class="suggestion" onclick="askSuggestion('Help me learn English')">
                    📚 Help me learn English
                </button>

            </div>

            <div id="messages"></div>

        </section>

        <footer class="input-container">

            <div class="input-box">

                <button class="voice-btn" onclick="startVoice()" title="Voice input">
                    🎤
                </button>

                <textarea
                    id="userInput"
                    placeholder="Message Nova AI..."
                    rows="1"
                    onkeydown="handleKey(event)"
                ></textarea>

                <button class="send-btn" onclick="sendMessage()">
                    ➤
                </button>

            </div>

            <p>Nova AI can make mistakes. Verify important information.</p>

        </footer>

    </main>

</div>

<script>
const messages = document.getElementById("messages");
const input = document.getElementById("userInput");
const welcome = document.getElementById("welcome");
const suggestions = document.getElementById("suggestions");

let chatHistory = [];

function addMessage(text, sender) {

    welcome.style.display = "none";
    suggestions.style.display = "none";

    const message = document.createElement("div");
    message.className = "message " +
        (sender === "user" ? "user-message" : "");

    const avatar = document.createElement("div");
    avatar.className = "avatar " +
        (sender === "user" ? "user-avatar" : "");

    avatar.textContent = sender === "user" ? "👤" : "🤖";

    const content = document.createElement("div");
    content.className = "message-content";
    content.textContent = text;

    message.appendChild(avatar);
    message.appendChild(content);

    messages.appendChild(message);

    document.getElementById("chatArea").scrollTop =
        document.getElementById("chatArea").scrollHeight;

    return message;
}

function sendMessage() {

    const text = input.value.trim();

    if (!text) return;

    addMessage(text, "user");

    input.value = "";

    chatHistory.push({
        role: "user",
        content: text
    });

    showTyping();

    // Demo response logic. Connect an AI API for real AI answers.
    setTimeout(() => {

        removeTyping();

        const reply = getDemoResponse(text);

        addMessage(reply, "bot");

        chatHistory.push({
            role: "assistant",
            content: reply
        });

        updateHistory(text);

    }, 1000);

}

function getDemoResponse(question) {

    const q = question.toLowerCase();

    if (q.includes("hello") || q.includes("hi")) {
        return "Hello! 👋 Welcome to Nova AI. How can I help you today?";
    }

    if (q.includes("artificial intelligence") || q.includes("what is ai")) {
        return "Artificial Intelligence (AI) is a technology that enables computers to perform tasks that usually require human intelligence, such as learning, problem-solving and understanding language.\n\nExamples:\n• Chatbots\n• Self-driving cars\n• Image recognition\n• Voice assistants";
    }

    if (q.includes("python")) {
        return "Python is a popular programming language.\n\nExample:\n\nprint('Hello World!')\n\nThis program prints Hello World on the screen. 🐍";
    }

    if (q.includes("project")) {
        return "Here are some interesting project ideas:\n\n1. AI PDF Chatbot\n2. Online Shopping Website\n3. Student Management System\n4. Weather Application\n5. Voice Assistant\n6. Smart Library System\n\nWhich project would you like to build?";
    }

    if (q.includes("english")) {
        return "Let's improve your English! 📚\n\nStart with these daily sentences:\n\n1. How are you?\n2. I am learning English.\n3. Could you please help me?\n4. Thank you very much.\n\nPractice speaking every day!";
    }

    if (q.includes("thank")) {
        return "You're welcome! 💜 I'm always happy to help.";
    }

    return "Thanks for your question! 😊\n\nI'm currently running in demo mode. To get real AI answers for any question, connect this website to an AI backend using an API such as Gemini.\n\nYour question: " + question;
}

function showTyping() {

    const typing = document.createElement("div");
    typing.className = "typing";
    typing.id = "typing";
    typing.textContent = "🤖 Nova is thinking...";

    messages.appendChild(typing);

}

function removeTyping() {

    const typing = document.getElementById("typing");

    if (typing) typing.remove();

}

function askSuggestion(text) {
    input.value = text;
    sendMessage();
}

function handleKey(event) {

    if (event.key === "Enter" && !event.shiftKey) {
        event.preventDefault();
        sendMessage();
    }

}

function newChat() {

    messages.innerHTML = "";
    chatHistory = [];

    welcome.style.display = "block";
    suggestions.style.display = "grid";

    input.value = "";

}

function toggleDark() {
    document.body.classList.toggle("dark");
}

function updateHistory(text) {

    const history = document.getElementById("history");

    const item = document.createElement("div");
    item.className = "history-item";
    item.textContent = "💬 " + text.substring(0, 25);

    history.prepend(item);

}

function startVoice() {

    const SpeechRecognition =
        window.SpeechRecognition ||
        window.webkitSpeechRecognition;

    if (!SpeechRecognition) {
        alert("Voice recognition is not supported in this browser.");
        return;
    }

    const recognition = new SpeechRecognition();

    recognition.lang = "en-IN";
    recognition.start();

    recognition.onresult = function(event) {
        input.value = event.results[0][0].transcript;
    };

    recognition.onerror = function() {
        alert("Voice input failed. Please try again.");
    };

}
</script>

</body>
</html>
