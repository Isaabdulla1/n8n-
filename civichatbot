<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <title>Chat Widget Test</title>
</head>
<body>
<button id="chat-toggle" onclick="toggleChat()" style="position:fixed;bottom:24px;right:24px;width:60px;height:60px;border-radius:50%;background:linear-gradient(135deg,#0F265C,#E6007D);border:none;cursor:pointer;z-index:9999">
  <img src="https://i.postimg.cc/G3MP8ptY/images-(1).png" style="width:32px;height:32px;border-radius:50%">
</button>

<div id="chat-window" style="display:none;position:fixed;bottom:96px;right:24px;width:400px;height:580px;background:#fff;border-radius:16px;box-shadow:0 8px 40px rgba(0,0,0,0.18);flex-direction:column;z-index:9998;overflow:hidden">
  <div style="background:linear-gradient(135deg,#0F265C,#1a3a8a);padding:16px 20px;display:flex;align-items:center;gap:12px">
    <img src="https://i.postimg.cc/G3MP8ptY/images-(1).png" style="width:40px;height:40px;border-radius:50%;border:2px solid #E6007D">
    <div><h3 style="color:#fff;font-size:15px;margin:0">Civi Chatbot</h3><p style="color:rgba(255,255,255,0.7);font-size:12px;margin:0">CiviCRM Assistent</p></div>
    <button onclick="toggleChat()" style="margin-left:auto;background:none;border:none;color:#fff;font-size:22px;cursor:pointer">×</button>
  </div>
  <div id="chat-messages" style="flex:1;overflow-y:auto;padding:16px;display:flex;flex-direction:column;gap:12px;background:#f8f9fb">
    <div style="background:#fff;padding:10px 14px;border-radius:16px;border-bottom-left-radius:4px;max-width:85%;font-size:14px;box-shadow:0 1px 4px rgba(0,0,0,0.08)">Hi 👋, wie kann ich helfen?</div>
  </div>
  <div style="padding:12px 16px;border-top:1px solid #eee;display:flex;gap:8px;background:#fff">
    <input id="chat-input" type="text" placeholder="Nachricht eingeben..." onkeydown="if(event.key==='Enter')sendMessage()" style="flex:1;border:1.5px solid #e0e0e0;border-radius:24px;padding:10px 16px;font-size:14px;outline:none">
    <button onclick="sendMessage()" style="width:42px;height:42px;border-radius:50%;background:linear-gradient(135deg,#0F265C,#E6007D);border:none;cursor:pointer">
      <svg viewBox="0 0 24 24" style="width:18px;height:18px;fill:#fff"><path d="M2 21l21-9L2 3v7l15 2-15 2v7z"/></svg>
    </button>
  </div>
  <div style="text-align:center;font-size:11px;color:#aaa;padding:6px;background:#fff">powered by CiviCRM × n8n</div>
</div>

<script>
const WEBHOOK_URL = 'http://localhost:5678/webhook/4d558230-bb11-4138-91bf-918db2fea056/chat';
let sessionId = 'session_' + Math.random().toString(36).substr(2, 9);

function toggleChat() {
  const w = document.getElementById('chat-window');
  w.style.display = w.style.display === 'flex' ? 'none' : 'flex';
  if(w.style.display === 'flex') document.getElementById('chat-input').focus();
}

function addMsg(text, who) {
  const m = document.getElementById('chat-messages');
  const d = document.createElement('div');
  d.style = who === 'user'
    ? 'background:linear-gradient(135deg,#0F265C,#E6007D);color:#fff;padding:10px 14px;border-radius:16px;border-bottom-right-radius:4px;max-width:85%;align-self:flex-end;font-size:14px;word-break:break-word'
    : 'background:#fff;color:#333;padding:10px 14px;border-radius:16px;border-bottom-left-radius:4px;max-width:85%;font-size:14px;box-shadow:0 1px 4px rgba(0,0,0,0.08);line-height:1.6';
  d.innerHTML = who === 'bot' ? text.replace(/\*\*(.+?)\*\*/g,'<strong>$1</strong>').replace(/\n/g,'<br>') : text;
  m.appendChild(d);
  m.scrollTop = m.scrollHeight;
}

function showTyping() {
  const m = document.getElementById('chat-messages');
  const d = document.createElement('div');
  d.id = 'typing';
  d.style = 'display:flex;gap:5px;padding:12px 16px;background:#fff;border-radius:16px;align-self:flex-start;box-shadow:0 1px 4px rgba(0,0,0,0.08)';
  d.innerHTML = '<div style="width:8px;height:8px;background:#0F265C;border-radius:50%;animation:b 1.2s infinite"></div><div style="width:8px;height:8px;background:#6b4a8a;border-radius:50%;animation:b 1.2s 0.2s infinite"></div><div style="width:8px;height:8px;background:#E6007D;border-radius:50%;animation:b 1.2s 0.4s infinite"></div><style>@keyframes b{0%,60%,100%{transform:translateY(0)}30%{transform:translateY(-6px)}}</style>';
  m.appendChild(d);
  m.scrollTop = m.scrollHeight;
}

async function sendMessage() {
  const inp = document.getElementById('chat-input');
  const text = inp.value.trim();
  if(!text) return;
  inp.value = '';
  addMsg(text, 'user');
  showTyping();
  try {
    const r = await fetch(WEBHOOK_URL, {
      method:'POST',
      headers:{'Content-Type':'application/json'},
      body: JSON.stringify({chatInput:text, sessionId:sessionId, action:'sendMessage'})
    });
    const d = await r.json();
    document.getElementById('typing')?.remove();
    addMsg(d.output || d.text || d.message || JSON.stringify(d), 'bot');
  } catch(e) {
    document.getElementById('typing')?.remove();
    addMsg('❌ Verbindungsfehler – ist n8n aktiv?', 'bot');
  }
}
</script>
</body>
</html>
