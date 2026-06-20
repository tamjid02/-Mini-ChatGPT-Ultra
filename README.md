<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mini ChatGPT Ultra</title>

<style>
:root{
    --bg:#343541;
    --card:#444654;
    --header:#202123;
    --text:white;
}

.light{
    --bg:#f4f4f4;
    --card:white;
    --header:#dddddd;
    --text:black;
}

body{
    margin:0;
    font-family:Arial,sans-serif;
    background:var(--bg);
    color:var(--text);
}

#loginPage{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
}

.login-box{
    background:var(--card);
    padding:30px;
    border-radius:10px;
    text-align:center;
}

input,button{
    padding:10px;
    border:none;
    border-radius:5px;
}

#chatPage{
    display:none;
    height:100vh;
}

.header{
    background:var(--header);
    padding:10px;
    display:flex;
    justify-content:space-between;
    flex-wrap:wrap;
}

.chat-box{
    height:calc(100vh - 130px);
    overflow-y:auto;
    padding:10px;
}

.user{
    background:#19c37d;
    color:white;
    padding:10px;
    margin:5px;
    border-radius:10px;
    text-align:right;
}

.bot{
    background:#666;
    color:white;
    padding:10px;
    margin:5px;
    border-radius:10px;
}

.controls{
    display:flex;
    gap:5px;
    padding:10px;
    background:var(--header);
}

.controls input{
    flex:1;
}
</style>
</head>

<body>

<div id="loginPage">
    <div class="login-box">
        <h2>🔒 Mini ChatGPT Ultra</h2>
        <input type="password" id="password" placeholder="Password">
        <br><br>
        <button onclick="login()">Login</button>
        <p id="error"></p>
    </div>
</div>

<div id="chatPage">

<div class="header">
    <span>🤖 Mini ChatGPT Ultra</span>
    <div>
        <button onclick="toggleTheme()">🌙/☀️</button>
        <button onclick="exportChat()">📄 Export</button>
        <button onclick="logout()">🚪 Logout</button>
    </div>
</div>

<div id="chatBox" class="chat-box"></div>

<div class="controls">
    <input id="userInput" placeholder="Type a message...">
    <button onclick="voiceInput()">🎤</button>
    <button onclick="sendMessage()">Send</button>
    <button onclick="clearChat()">Clear</button>
</div>

</div>

<script>

const PASSWORD="1234";

function login(){
    if(document.getElementById("password").value===PASSWORD){
        loginPage.style.display="none";
        chatPage.style.display="block";
        loadChat();
    }else{
        error.innerHTML="Wrong Password";
    }
}

function logout(){
    location.reload();
}

function addMessage(text,type){

    let div=document.createElement("div");
    div.className=type;
    div.innerHTML=text;

    chatBox.appendChild(div);
    chatBox.scrollTop=chatBox.scrollHeight;
}

function sendMessage(){

    let input=document.getElementById("userInput");
    let msg=input.value.trim();

    if(msg==="") return;

    addMessage(msg,"user");

    input.value="";

    let reply=getBotReply(msg);

    setTimeout(()=>{
        addMessage(reply,"bot");
        speak(reply);
        saveChat();
    },700);
}

function getBotReply(msg){

    msg=msg.toLowerCase();

    if(msg.includes("hello"))
        return "Hello! How can I help you?";

    if(msg.includes("hi"))
        return "Hi there!";

    if(msg.includes("name"))
        return "I am Mini ChatGPT Ultra.";

    if(msg.includes("date"))
        return new Date().toLocaleDateString();

    if(msg.includes("time"))
        return new Date().toLocaleTimeString();

    if(msg.includes("how are you"))
        return "I'm fine and ready to assist you.";

    try{
        let result=eval(msg);
        if(!isNaN(result))
            return "Answer: "+result;
    }catch(e){}

    const replies=[
        "Interesting!",
        "Tell me more.",
        "I understand.",
        "Good question.",
        "Let's think about it together.",
        "Can you explain further?"
    ];

    return replies[Math.floor(Math.random()*replies.length)];
}

function speak(text){

    let speech=new SpeechSynthesisUtterance(text);
    speech.lang="en-US";
    speechSynthesis.speak(speech);
}

function voiceInput(){

    if(!('webkitSpeechRecognition' in window)){
        alert("Voice input not supported.");
        return;
    }

    let recognition=new webkitSpeechRecognition();

    recognition.lang="en-US";

    recognition.start();

    recognition.onresult=function(event){
        document.getElementById("userInput").value=
        event.results[0][0].transcript;
    };
}

function saveChat(){
    localStorage.setItem(
        "chatHistory",
        chatBox.innerHTML
    );
}

function loadChat(){

    let history=
    localStorage.getItem("chatHistory");

    if(history){
        chatBox.innerHTML=history;
    }
}

function clearChat(){
    chatBox.innerHTML="";
    localStorage.removeItem("chatHistory");
}

function exportChat(){

    let text=chatBox.innerText;

    let blob=
    new Blob([text],{type:"text/plain"});

    let a=document.createElement("a");

    a.href=URL.createObjectURL(blob);

    a.download="chat.txt";

    a.click();
}

function toggleTheme(){
    document.body.classList.toggle("light");
}

document.addEventListener("keypress",function(e){
    if(e.key==="Enter"){
        sendMessage();
    }
});

</script>

</body>
</html>
