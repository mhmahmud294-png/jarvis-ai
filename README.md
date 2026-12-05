# jarvis-ai
Advanced Personal AI Assistant

<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#080d18">
<title>JARVIS AI</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#080d18;color:#e8f4ff;font-family:Arial,sans-serif}
header{text-align:center;padding:22px;color:#00d9ff;font-size:26px;letter-spacing:4px}
main{max-width:650px;margin:auto;padding:15px}
.orb{width:125px;height:125px;border-radius:50%;margin:20px auto;background:radial-gradient(circle,#00eaff,#07517b,#080d18);box-shadow:0 0 35px #00cfff;display:grid;place-items:center;font-size:30px}
#status{text-align:center;color:#80cddd;margin:15px}
#chat{height:42vh;overflow:auto;border:1px solid #183b53;border-radius:12px;padding:12px;background:#0d1726}
.msg{padding:11px;margin:9px 0;border-radius:10px;line-height:1.5;overflow-wrap:anywhere}
.user{background:#123c54;text-align:right}
.bot{background:#182437}
.controls{display:flex;gap:8px;margin-top:12px}
input{flex:1;min-width:0;padding:13px;border-radius:9px;border:1px solid #17617b;background:#101e30;color:white}
button{border:0;border-radius:9px;padding:12px;background:#00bde0;color:#00131d;font-weight:bold}
#mic{width:100%;margin-top:10px}
small{display:block;text-align:center;color:#8aa4b7;margin-top:15px}
</style>
</head>
<body>
<header>J.A.R.V.I.S</header>
<main>
<div class="orb">AI</div>
<div id="status">SYSTEM ONLINE</div>
<div id="chat">
<div class="msg bot">Hello Sir! আমি JARVIS। আমাকে বাংলায় অথবা ইংরেজিতে প্রশ্ন করতে পারো।</div>
</div>
<div class="controls">
<input id="input" placeholder="আপনার প্রশ্ন লিখুন...">
<button onclick="send()">SEND</button>
</div>
<button id="mic" onclick="listen()">🎙️ কথা বলুন</button>
<button id="mic" onclick="speechSynthesis.cancel()">🔇 কণ্ঠ বন্ধ করুন</button>
<small>JARVIS Personal Assistant · Version 1.0</small>
</main>
<script>
const chat=document.getElementById("chat");
const input=document.getElementById("input");
const status=document.getElementById("status");

function add(text,type){
 const div=document.createElement("div");
 div.className="msg "+type;
 div.textContent=text;
 chat.appendChild(div);
 chat.scrollTop=chat.scrollHeight;
 return div;
}

function speak(text){
 if(!("speechSynthesis" in window))return;
 speechSynthesis.cancel();
 const u=new SpeechSynthesisUtterance(text);
 u.lang=/[\u0980-\u09FF]/.test(text)?"bn-BD":"en-US";
 speechSynthesis.speak(u);
}

function send(){
 const q=input.value.trim();
 if(!q)return;
 add(q,"user");
 input.value="";
 const a=add("আমি তোমার প্রশ্ন পেয়েছি। কিন্তু এখনো AI Brain/API যুক্ত করা হয়নি।","bot");
 speak("আমি তোমার প্রশ্ন পেয়েছি। কিন্তু এখনো এ আই ব্রেইন যুক্ত করা হয়নি।");
 status.textContent="WAITING FOR AI CONNECTION";
}

function listen(){
 const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
 if(!SR){
 alert("তোমার Browser-এ Speech Recognition সমর্থিত নয়। Chrome ব্যবহার করো।");
 return;
 }
 const rec=new SR();
 rec.lang="bn-BD";
 rec.interimResults=false;
 rec.onstart=()=>status.textContent="LISTENING...";
 rec.onresult=e=>{
 input.value=e.results[0][0].transcript;
 status.textContent="VOICE RECEIVED";
 send();
 };
 rec.onerror=e=>status.textContent="VOICE ERROR: "+e.error;
 rec.onend=()=> {if(status.textContent==="LISTENING...")status.textContent="SYSTEM ONLINE"};
 rec.start();
}
input.addEventListener("keydown",e=>{if(e.key==="Enter")send()});
</script>
</body>
</html>
