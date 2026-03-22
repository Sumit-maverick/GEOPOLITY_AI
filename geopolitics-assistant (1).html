<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GeoPolity AI – UPSC Geopolitics Assistant</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  :root {
    --bg: #0f1117;
    --bg2: #1a1d27;
    --bg3: #22263a;
    --accent: #4f8ef7;
    --accent2: #7c5af7;
    --gold: #f5c842;
    --green: #2ecc71;
    --red: #e74c3c;
    --text: #e8eaf6;
    --text2: #9ba3c7;
    --border: rgba(79,142,247,0.18);
    --card: #1e2235;
    --radius: 14px;
    --radius-sm: 8px;
  }
  body {
    font-family: 'Segoe UI', system-ui, sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    display: flex;
    flex-direction: column;
  }

  /* HEADER */
  header {
    display: flex; align-items: center; justify-content: space-between;
    padding: 14px 24px;
    background: var(--bg2);
    border-bottom: 1px solid var(--border);
    position: sticky; top: 0; z-index: 100;
  }
  .logo { display: flex; align-items: center; gap: 10px; }
  .logo-icon {
    width: 36px; height: 36px; border-radius: 10px;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    display: flex; align-items: center; justify-content: center;
    font-size: 18px;
  }
  .logo-text h1 { font-size: 17px; font-weight: 700; color: var(--text); }
  .logo-text p { font-size: 11px; color: var(--text2); }
  .header-badges { display: flex; gap: 8px; }
  .badge {
    padding: 4px 10px; border-radius: 20px; font-size: 11px; font-weight: 600;
    border: 1px solid;
  }
  .badge-upsc { color: var(--gold); border-color: var(--gold); background: rgba(245,200,66,0.08); }
  .badge-geo { color: var(--accent); border-color: var(--accent); background: rgba(79,142,247,0.08); }

  /* LAYOUT */
  .main { display: flex; flex: 1; overflow: hidden; height: calc(100vh - 61px); }

  /* SIDEBAR */
  .sidebar {
    width: 260px; min-width: 260px;
    background: var(--bg2);
    border-right: 1px solid var(--border);
    display: flex; flex-direction: column;
    overflow-y: auto;
  }
  .sidebar-section { padding: 16px; border-bottom: 1px solid var(--border); }
  .sidebar-section h3 { font-size: 11px; font-weight: 700; color: var(--text2); text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 10px; }
  .topic-btn {
    display: flex; align-items: center; gap: 8px;
    width: 100%; padding: 8px 10px;
    background: transparent; border: 1px solid transparent;
    border-radius: var(--radius-sm); color: var(--text2);
    cursor: pointer; font-size: 13px; text-align: left;
    transition: all 0.15s;
  }
  .topic-btn:hover { background: var(--bg3); border-color: var(--border); color: var(--text); }
  .topic-btn.active { background: rgba(79,142,247,0.12); border-color: var(--accent); color: var(--accent); }
  .topic-icon { font-size: 15px; }
  .quick-q-btn {
    width: 100%; padding: 7px 10px;
    background: var(--bg3); border: 1px solid var(--border);
    border-radius: var(--radius-sm); color: var(--text2);
    cursor: pointer; font-size: 12px; text-align: left;
    margin-bottom: 6px; transition: all 0.15s; line-height: 1.4;
  }
  .quick-q-btn:hover { border-color: var(--accent); color: var(--text); background: rgba(79,142,247,0.07); }
  .mode-toggle {
    display: flex; gap: 6px; flex-wrap: wrap;
  }
  .mode-btn {
    flex: 1; padding: 7px 6px; border-radius: var(--radius-sm);
    border: 1px solid var(--border); background: transparent;
    color: var(--text2); cursor: pointer; font-size: 11px; font-weight: 600;
    transition: all 0.15s; text-align: center;
  }
  .mode-btn.active { background: rgba(79,142,247,0.15); border-color: var(--accent); color: var(--accent); }

  /* CHAT AREA */
  .chat-area { flex: 1; display: flex; flex-direction: column; overflow: hidden; }
  .chat-messages {
    flex: 1; overflow-y: auto; padding: 20px 24px;
    scroll-behavior: smooth;
  }
  .chat-messages::-webkit-scrollbar { width: 4px; }
  .chat-messages::-webkit-scrollbar-track { background: transparent; }
  .chat-messages::-webkit-scrollbar-thumb { background: var(--border); border-radius: 2px; }

  /* WELCOME */
  .welcome {
    text-align: center; padding: 40px 20px; max-width: 600px; margin: 0 auto;
  }
  .welcome-globe { font-size: 52px; margin-bottom: 16px; }
  .welcome h2 { font-size: 22px; font-weight: 700; margin-bottom: 8px; }
  .welcome p { color: var(--text2); font-size: 14px; line-height: 1.7; margin-bottom: 24px; }
  .welcome-chips { display: flex; flex-wrap: wrap; gap: 8px; justify-content: center; }
  .welcome-chip {
    padding: 7px 14px; border-radius: 20px;
    border: 1px solid var(--border); background: var(--bg3);
    color: var(--text2); cursor: pointer; font-size: 12px;
    transition: all 0.15s;
  }
  .welcome-chip:hover { border-color: var(--accent); color: var(--accent); }

  /* MESSAGES */
  .message { display: flex; gap: 12px; margin-bottom: 20px; animation: fadeUp 0.25s ease; }
  @keyframes fadeUp { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }
  .message.user { flex-direction: row-reverse; }
  .avatar {
    width: 34px; height: 34px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 15px; flex-shrink: 0; margin-top: 2px;
  }
  .avatar-ai { background: linear-gradient(135deg, var(--accent), var(--accent2)); }
  .avatar-user { background: var(--bg3); border: 1px solid var(--border); }
  .bubble {
    max-width: 78%; padding: 13px 16px;
    border-radius: var(--radius); font-size: 14px; line-height: 1.7;
  }
  .bubble-ai {
    background: var(--card); border: 1px solid var(--border);
    border-bottom-left-radius: 4px;
  }
  .bubble-user {
    background: rgba(79,142,247,0.15); border: 1px solid rgba(79,142,247,0.3);
    border-bottom-right-radius: 4px; color: var(--text);
  }
  .bubble-label {
    font-size: 10px; font-weight: 700; text-transform: uppercase;
    letter-spacing: 0.07em; margin-bottom: 6px; display: flex; align-items: center; gap: 6px;
  }
  .lbl-upsc { color: var(--gold); }
  .lbl-geo { color: var(--accent); }
  .lbl-counter { color: #a78bfa; }

  /* Answer sections */
  .ans-section { margin-bottom: 12px; }
  .ans-tag {
    display: inline-block; font-size: 10px; font-weight: 700;
    padding: 2px 8px; border-radius: 4px; margin-bottom: 5px; text-transform: uppercase;
  }
  .tag-intro { background: rgba(79,142,247,0.15); color: var(--accent); }
  .tag-body { background: rgba(46,204,113,0.12); color: var(--green); }
  .tag-upsc { background: rgba(245,200,66,0.15); color: var(--gold); }
  .tag-counter { background: rgba(167,139,250,0.15); color: #a78bfa; }
  .ans-text { color: var(--text); font-size: 14px; line-height: 1.75; }
  .bullet-list { padding-left: 16px; margin-top: 6px; }
  .bullet-list li { margin-bottom: 5px; color: var(--text); font-size: 13.5px; line-height: 1.65; }
  .counter-questions { margin-top: 12px; }
  .cq-label { font-size: 11px; font-weight: 700; color: #a78bfa; text-transform: uppercase; letter-spacing: 0.06em; margin-bottom: 8px; }
  .cq-btn {
    display: block; width: 100%; padding: 8px 12px; margin-bottom: 6px;
    background: rgba(167,139,250,0.07); border: 1px solid rgba(167,139,250,0.25);
    border-radius: var(--radius-sm); color: #c4b5fd;
    cursor: pointer; font-size: 12.5px; text-align: left; transition: all 0.15s;
  }
  .cq-btn:hover { background: rgba(167,139,250,0.15); border-color: rgba(167,139,250,0.5); }
  .thinking {
    display: flex; align-items: center; gap: 8px;
    padding: 12px 16px; background: var(--card);
    border: 1px solid var(--border); border-radius: var(--radius);
    border-bottom-left-radius: 4px; max-width: 200px;
    color: var(--text2); font-size: 13px;
  }
  .dots { display: flex; gap: 4px; }
  .dot { width: 6px; height: 6px; border-radius: 50%; background: var(--accent); animation: bounce 1.2s infinite; }
  .dot:nth-child(2) { animation-delay: 0.2s; }
  .dot:nth-child(3) { animation-delay: 0.4s; }
  @keyframes bounce { 0%,60%,100% { transform: translateY(0); } 30% { transform: translateY(-6px); } }

  /* VOICE STATUS */
  .voice-status {
    display: none; align-items: center; gap: 8px;
    padding: 8px 16px; background: rgba(231,76,60,0.1);
    border-top: 1px solid rgba(231,76,60,0.2);
    font-size: 13px; color: #e74c3c;
  }
  .voice-status.active { display: flex; }
  .pulse { width: 8px; height: 8px; border-radius: 50%; background: var(--red); animation: pulse 1s infinite; }
  @keyframes pulse { 0%,100% { transform: scale(1); opacity: 1; } 50% { transform: scale(1.4); opacity: 0.6; } }

  /* TTS PLAYING */
  .tts-bar {
    display: none; align-items: center; gap: 10px;
    padding: 8px 16px; background: rgba(79,142,247,0.08);
    border-top: 1px solid var(--border); font-size: 13px; color: var(--accent);
  }
  .tts-bar.active { display: flex; }
  .tts-wave { display: flex; align-items: center; gap: 2px; height: 16px; }
  .tts-bar-el { width: 3px; border-radius: 2px; background: var(--accent); animation: wave 0.8s infinite; }
  .tts-bar-el:nth-child(1) { height: 6px; animation-delay: 0s; }
  .tts-bar-el:nth-child(2) { height: 12px; animation-delay: 0.1s; }
  .tts-bar-el:nth-child(3) { height: 8px; animation-delay: 0.2s; }
  .tts-bar-el:nth-child(4) { height: 14px; animation-delay: 0.15s; }
  .tts-bar-el:nth-child(5) { height: 6px; animation-delay: 0.05s; }
  @keyframes wave { 0%,100% { transform: scaleY(1); } 50% { transform: scaleY(1.8); } }

  /* INPUT AREA */
  .input-area {
    padding: 16px 24px;
    background: var(--bg2);
    border-top: 1px solid var(--border);
  }
  .input-row { display: flex; gap: 10px; align-items: flex-end; }
  .input-wrapper { flex: 1; position: relative; }
  textarea {
    width: 100%; padding: 12px 16px;
    background: var(--bg3); border: 1px solid var(--border);
    border-radius: var(--radius); color: var(--text);
    font-size: 14px; font-family: inherit; resize: none;
    outline: none; line-height: 1.5; max-height: 120px;
    transition: border-color 0.15s;
  }
  textarea:focus { border-color: var(--accent); }
  textarea::placeholder { color: var(--text2); }
  .btn-icon {
    width: 42px; height: 42px; border-radius: 12px;
    border: 1px solid var(--border); background: var(--bg3);
    color: var(--text2); cursor: pointer; display: flex;
    align-items: center; justify-content: center; font-size: 18px;
    transition: all 0.15s; flex-shrink: 0;
  }
  .btn-icon:hover { border-color: var(--accent); color: var(--accent); background: rgba(79,142,247,0.1); }
  .btn-send {
    width: 42px; height: 42px; border-radius: 12px;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    border: none; color: white; cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    font-size: 18px; flex-shrink: 0; transition: all 0.15s;
  }
  .btn-send:hover { transform: scale(1.05); }
  .btn-mic.listening { background: rgba(231,76,60,0.15); border-color: var(--red); color: var(--red); }
  .btn-stop { display: none; }
  .hint-row { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 10px; }
  .hint-chip {
    padding: 4px 10px; border-radius: 12px; font-size: 11px;
    background: var(--bg3); border: 1px solid var(--border);
    color: var(--text2); cursor: pointer; transition: all 0.15s;
  }
  .hint-chip:hover { color: var(--accent); border-color: var(--accent); }
</style>
</head>
<body>

<header>
  <div class="logo">
    <div class="logo-icon">🌐</div>
    <div class="logo-text">
      <h1>GeoPolity AI</h1>
      <p>Geopolitics · UPSC · Competitive Exams</p>
    </div>
  </div>
  <div class="header-badges">
    <span class="badge badge-upsc">UPSC Ready</span>
    <span class="badge badge-geo">Geopolitics</span>
  </div>
</header>

<div class="main">
  <!-- SIDEBAR -->
  <div class="sidebar">
    <div class="sidebar-section">
      <h3>Answer Mode</h3>
      <div class="mode-toggle">
        <button class="mode-btn active" onclick="setMode('upsc')" id="mode-upsc">📝 UPSC</button>
        <button class="mode-btn" onclick="setMode('quick')" id="mode-quick">⚡ Quick</button>
        <button class="mode-btn" onclick="setMode('debate')" id="mode-debate">⚔️ Debate</button>
      </div>
    </div>
    <div class="sidebar-section">
      <h3>Key Topics</h3>
      <button class="topic-btn active" onclick="setTopic('India Foreign Policy')"><span class="topic-icon">🇮🇳</span>India Foreign Policy</button>
      <button class="topic-btn" onclick="setTopic('India-China Relations')"><span class="topic-icon">🤝</span>India-China Relations</button>
      <button class="topic-btn" onclick="setTopic('Russia-Ukraine War')"><span class="topic-icon">⚔️</span>Russia-Ukraine War</button>
      <button class="topic-btn" onclick="setTopic('Middle East Crisis')"><span class="topic-icon">🛢️</span>Middle East Crisis</button>
      <button class="topic-btn" onclick="setTopic('US-China Rivalry')"><span class="topic-icon">🏛️</span>US-China Rivalry</button>
      <button class="topic-btn" onclick="setTopic('Climate Geopolitics')"><span class="topic-icon">🌱</span>Climate Geopolitics</button>
      <button class="topic-btn" onclick="setTopic('BRICS & Multilateralism')"><span class="topic-icon">🌍</span>BRICS & Multilateralism</button>
      <button class="topic-btn" onclick="setTopic('Indo-Pacific Strategy')"><span class="topic-icon">🌊</span>Indo-Pacific Strategy</button>
    </div>
    <div class="sidebar-section">
      <h3>Quick Questions</h3>
      <button class="quick-q-btn" onclick="sendQuick('What is India\'s stand on the Russia-Ukraine conflict?')">India's stand on Russia-Ukraine?</button>
      <button class="quick-q-btn" onclick="sendQuick('Explain the significance of the Quad alliance for India')">Significance of Quad for India?</button>
      <button class="quick-q-btn" onclick="sendQuick('What are the key issues in India-China border dispute?')">India-China border issues?</button>
      <button class="quick-q-btn" onclick="sendQuick('How does BRICS expansion affect global order?')">BRICS expansion impact?</button>
      <button class="quick-q-btn" onclick="sendQuick('What is the significance of the South China Sea dispute?')">South China Sea dispute?</button>
    </div>
    <div class="sidebar-section">
      <h3>Voice Controls</h3>
      <button class="mode-btn" id="tts-toggle" onclick="toggleTTS()" style="width:100%;margin-bottom:6px;">🔊 Auto-Speak: OFF</button>
      <div style="font-size:11px;color:var(--text2);line-height:1.5;">Click 🎤 to ask by voice. Click 🔊 on any answer to listen.</div>
    </div>
  </div>

  <!-- CHAT -->
  <div class="chat-area">
    <div class="chat-messages" id="chat-messages">
      <div class="welcome" id="welcome-screen">
        <div class="welcome-globe">🌐</div>
        <h2>GeoPolity AI Assistant</h2>
        <p>Your expert companion for Geopolitics, International Relations, and UPSC/Competitive Exam preparation. Ask anything — I'll answer with structured UPSC-style analysis and offer counter-questions to deepen your understanding.</p>
        <div class="welcome-chips">
          <button class="welcome-chip" onclick="sendQuick('What is India\'s foreign policy doctrine?')">🇮🇳 India Foreign Policy</button>
          <button class="welcome-chip" onclick="sendQuick('Explain the concept of multipolar world order')">🌍 Multipolar World</button>
          <button class="welcome-chip" onclick="sendQuick('What is the Belt and Road Initiative?')">🛤️ BRI Explained</button>
          <button class="welcome-chip" onclick="sendQuick('How does the UN Security Council work?')">🏛️ UN Security Council</button>
          <button class="welcome-chip" onclick="sendQuick('What are the causes of the Israel-Palestine conflict?')">⚔️ Israel-Palestine</button>
          <button class="welcome-chip" onclick="sendQuick('Explain NATO expansion and Russia\'s concerns')">🛡️ NATO & Russia</button>
        </div>
      </div>
    </div>

    <div class="voice-status" id="voice-status">
      <div class="pulse"></div>
      <span id="voice-text">Listening... speak your question</span>
    </div>
    <div class="tts-bar" id="tts-bar">
      <div class="tts-wave">
        <div class="tts-bar-el"></div><div class="tts-bar-el"></div>
        <div class="tts-bar-el"></div><div class="tts-bar-el"></div>
        <div class="tts-bar-el"></div>
      </div>
      <span id="tts-text">Speaking answer...</span>
      <button onclick="stopSpeaking()" style="margin-left:auto;background:none;border:none;color:var(--accent);cursor:pointer;font-size:13px;">■ Stop</button>
    </div>

    <div class="input-area">
      <div class="input-row">
        <div class="input-wrapper">
          <textarea id="user-input" rows="1" placeholder="Ask any geopolitics question... (or click 🎤 to speak)" onkeydown="handleKey(event)" oninput="autoResize(this)"></textarea>
        </div>
        <button class="btn-icon btn-mic" id="mic-btn" onclick="toggleMic()" title="Voice Input">🎤</button>
        <button class="btn-send" onclick="sendMessage()" title="Send">➤</button>
      </div>
      <div class="hint-row">
        <span class="hint-chip" onclick="insertHint('Compare the foreign policies of')">Compare policies</span>
        <span class="hint-chip" onclick="insertHint('What are the implications of')">Implications of...</span>
        <span class="hint-chip" onclick="insertHint('Critically analyze')">Critical analysis</span>
        <span class="hint-chip" onclick="insertHint('Discuss the role of India in')">India\'s role in...</span>
        <span class="hint-chip" onclick="insertHint('What are the challenges faced by')">Challenges of...</span>
      </div>
    </div>
  </div>
</div>

<script>
const API_URL = "https://api.anthropic.com/v1/messages";
let currentMode = "upsc";
let currentTopic = "India Foreign Policy";
let autoSpeak = false;
let isListening = false;
let speechSynth = window.speechSynthesis;
let recognition = null;
let conversationHistory = [];

const systemPrompt = `You are GeoPolity AI — an expert geopolitics assistant and UPSC/competitive exam preparation coach. You are deeply knowledgeable about:
- International Relations and Diplomacy
- India's Foreign Policy (Neighbourhood First, Act East, etc.)
- Global conflicts, treaties, alliances (NATO, BRICS, SCO, Quad, G20, etc.)
- Geopolitical hotspots: Ukraine, Middle East, South China Sea, Arctic, etc.
- UN bodies, international law, sovereignty issues
- Economic geopolitics: trade wars, sanctions, energy politics
- Historical context of current events

ANSWER FORMAT BASED ON MODE:
When mode is UPSC: Structure answers as:
[INTRODUCTION] 1-2 line intro
[MAIN BODY] Structured points with context, causes, implications
[UPSC ANGLE] Key dimensions - political, economic, strategic, humanitarian
[WAY FORWARD / CONCLUSION] India's stance or global perspective
Always add: [COUNTER QUESTIONS] 2-3 follow-up questions to deepen understanding

When mode is quick: Give a concise 3-5 line factual answer with the most important points.
When mode is debate: Present both sides of the argument clearly with pros/cons/different perspectives.

ALWAYS:
- Use precise dates, agreements, names (e.g., "Simla Agreement 1972", "Article 370", "UNCLOS")
- Connect events to India's strategic interests when relevant
- Provide counter-questions that challenge thinking
- Be factual, balanced, and exam-focused
- Format your response as a JSON object with this exact structure:
{
  "mode": "upsc|quick|debate",
  "intro": "brief introduction text",
  "main_points": ["point 1", "point 2", "point 3"],
  "upsc_angle": "UPSC exam angle / key dimensions (only for upsc mode)",
  "conclusion": "conclusion/way forward/India's stance",
  "counter_questions": ["question 1", "question 2", "question 3"],
  "spoken_summary": "2-3 sentence summary for text-to-speech"
}`;

function setMode(m) {
  currentMode = m;
  document.querySelectorAll('.mode-btn[id^=mode-]').forEach(b => b.classList.remove('active'));
  document.getElementById('mode-' + m)?.classList.add('active');
}

function setTopic(t) {
  currentTopic = t;
  document.querySelectorAll('.topic-btn').forEach(b => b.classList.remove('active'));
  event.target.closest('.topic-btn').classList.add('active');
}

function insertHint(text) {
  const input = document.getElementById('user-input');
  input.value = text + ' ';
  input.focus();
  autoResize(input);
}

function handleKey(e) {
  if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); sendMessage(); }
}

function autoResize(el) {
  el.style.height = 'auto';
  el.style.height = Math.min(el.scrollHeight, 120) + 'px';
}

function sendQuick(q) {
  document.getElementById('user-input').value = q;
  sendMessage();
}

function hideWelcome() {
  const w = document.getElementById('welcome-screen');
  if (w) w.remove();
}

function addUserBubble(text) {
  hideWelcome();
  const div = document.createElement('div');
  div.className = 'message user';
  div.innerHTML = `
    <div class="avatar avatar-user">👤</div>
    <div class="bubble bubble-user">${escHtml(text)}</div>
  `;
  document.getElementById('chat-messages').appendChild(div);
  scrollBottom();
}

function addThinking() {
  const div = document.createElement('div');
  div.className = 'message'; div.id = 'thinking-msg';
  div.innerHTML = `<div class="avatar avatar-ai">🌐</div>
    <div class="thinking"><div class="dots"><div class="dot"></div><div class="dot"></div><div class="dot"></div></div>Analyzing...</div>`;
  document.getElementById('chat-messages').appendChild(div);
  scrollBottom();
  return div;
}

function removeThinking() {
  const t = document.getElementById('thinking-msg');
  if (t) t.remove();
}

function escHtml(s) {
  return s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
}

function renderAnswer(data, mode) {
  const div = document.createElement('div');
  div.className = 'message';

  let modeLabel = mode === 'upsc' ? '📝 UPSC Analysis' : mode === 'debate' ? '⚔️ Debate View' : '⚡ Quick Answer';
  let modeClass = mode === 'upsc' ? 'lbl-upsc' : mode === 'debate' ? 'lbl-counter' : 'lbl-geo';

  let pointsHtml = '';
  if (data.main_points && data.main_points.length) {
    pointsHtml = `<ul class="bullet-list">${data.main_points.map(p => `<li>${escHtml(p)}</li>`).join('')}</ul>`;
  }

  let upscHtml = '';
  if (mode === 'upsc' && data.upsc_angle) {
    upscHtml = `<div class="ans-section">
      <span class="ans-tag tag-upsc">UPSC Angle</span>
      <div class="ans-text">${escHtml(data.upsc_angle)}</div>
    </div>`;
  }

  let cqHtml = '';
  if (data.counter_questions && data.counter_questions.length) {
    cqHtml = `<div class="counter-questions">
      <div class="cq-label">🔄 Counter Questions — Test Your Depth</div>
      ${data.counter_questions.map(q => `<button class="cq-btn" onclick="sendQuick(${JSON.stringify(q)})">❓ ${escHtml(q)}</button>`).join('')}
    </div>`;
  }

  const spokenText = data.spoken_summary || (data.intro + ' ' + (data.conclusion || ''));

  div.innerHTML = `
    <div class="avatar avatar-ai">🌐</div>
    <div class="bubble bubble-ai" style="max-width:85%">
      <div class="bubble-label ${modeClass}">${modeLabel}</div>
      <div class="ans-section">
        <span class="ans-tag tag-intro">Introduction</span>
        <div class="ans-text">${escHtml(data.intro || '')}</div>
      </div>
      ${data.main_points?.length ? `<div class="ans-section"><span class="ans-tag tag-body">Key Points</span>${pointsHtml}</div>` : ''}
      ${upscHtml}
      ${data.conclusion ? `<div class="ans-section"><span class="ans-tag tag-upsc">Way Forward</span><div class="ans-text">${escHtml(data.conclusion)}</div></div>` : ''}
      ${cqHtml}
      <div style="margin-top:12px;display:flex;gap:8px;align-items:center;">
        <button onclick="speakText(${JSON.stringify(spokenText)})" style="background:none;border:1px solid var(--border);border-radius:6px;padding:4px 10px;color:var(--text2);cursor:pointer;font-size:11px;">🔊 Listen</button>
        <span style="font-size:11px;color:var(--text2);">Click counter questions above to go deeper</span>
      </div>
    </div>`;
  document.getElementById('chat-messages').appendChild(div);
  scrollBottom();
  if (autoSpeak) speakText(spokenText);
}

function scrollBottom() {
  const c = document.getElementById('chat-messages');
  c.scrollTop = c.scrollHeight;
}

async function sendMessage() {
  const input = document.getElementById('user-input');
  const text = input.value.trim();
  if (!text) return;
  input.value = ''; autoResize(input);

  addUserBubble(text);
  const thinking = addThinking();

  conversationHistory.push({ role: 'user', content: text });

  const prompt = `Mode: ${currentMode}\nTopic context: ${currentTopic}\n\nUser question: ${text}\n\nRespond ONLY with a valid JSON object as specified in your instructions. No markdown, no extra text.`;

  try {
    const res = await fetch(API_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model: 'claude-sonnet-4-20250514',
        max_tokens: 1000,
        system: systemPrompt,
        messages: [{ role: 'user', content: prompt }]
      })
    });

    const raw = await res.json();
    removeThinking();

    const textContent = raw.content?.find(b => b.type === 'text')?.text || '';
    let data;
    try {
      const cleaned = textContent.replace(/```json|```/g, '').trim();
      data = JSON.parse(cleaned);
    } catch {
      data = {
        mode: currentMode,
        intro: textContent.slice(0, 300),
        main_points: [],
        conclusion: '',
        counter_questions: [],
        spoken_summary: textContent.slice(0, 200)
      };
    }

    conversationHistory.push({ role: 'assistant', content: textContent });
    renderAnswer(data, currentMode);

  } catch (err) {
    removeThinking();
    const div = document.createElement('div');
    div.className = 'message';
    div.innerHTML = `<div class="avatar avatar-ai">🌐</div>
      <div class="bubble bubble-ai" style="color:var(--red)">Error: ${escHtml(err.message)}. Please try again.</div>`;
    document.getElementById('chat-messages').appendChild(div);
    scrollBottom();
  }
}

/* ---- VOICE INPUT ---- */
function toggleMic() {
  if (!('webkitSpeechRecognition' in window || 'SpeechRecognition' in window)) {
    alert('Speech recognition not supported in this browser. Try Chrome.');
    return;
  }
  if (isListening) { stopListening(); return; }
  startListening();
}

function startListening() {
  const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  recognition = new SR();
  recognition.lang = 'en-IN';
  recognition.interimResults = true;
  recognition.maxAlternatives = 1;

  recognition.onstart = () => {
    isListening = true;
    document.getElementById('mic-btn').classList.add('listening');
    document.getElementById('mic-btn').textContent = '🛑';
    document.getElementById('voice-status').classList.add('active');
    document.getElementById('voice-text').textContent = 'Listening... speak your question';
  };

  recognition.onresult = (e) => {
    let transcript = '';
    for (let i = e.resultIndex; i < e.results.length; i++) {
      transcript += e.results[i][0].transcript;
    }
    document.getElementById('user-input').value = transcript;
    autoResize(document.getElementById('user-input'));
    if (e.results[e.results.length - 1].isFinal) {
      document.getElementById('voice-text').textContent = 'Got it! Processing...';
      stopListening();
      setTimeout(sendMessage, 400);
    }
  };

  recognition.onerror = (e) => {
    stopListening();
    document.getElementById('voice-text').textContent = 'Error: ' + e.error;
  };

  recognition.onend = () => stopListening();
  recognition.start();
}

function stopListening() {
  isListening = false;
  if (recognition) { try { recognition.stop(); } catch(e) {} }
  document.getElementById('mic-btn').classList.remove('listening');
  document.getElementById('mic-btn').textContent = '🎤';
  setTimeout(() => document.getElementById('voice-status').classList.remove('active'), 1000);
}

/* ---- TEXT TO SPEECH ---- */
function speakText(text) {
  if (!speechSynth) return;
  speechSynth.cancel();
  const utter = new SpeechSynthesisUtterance(text);
  utter.lang = 'en-IN';
  utter.rate = 0.92;
  utter.pitch = 1.0;

  const voices = speechSynth.getVoices();
  const pref = voices.find(v => v.lang.startsWith('en') && v.name.includes('India'))
    || voices.find(v => v.lang.startsWith('en-IN'))
    || voices.find(v => v.lang.startsWith('en'));
  if (pref) utter.voice = pref;

  utter.onstart = () => {
    document.getElementById('tts-bar').classList.add('active');
    document.getElementById('tts-text').textContent = 'Speaking answer...';
  };
  utter.onend = () => document.getElementById('tts-bar').classList.remove('active');
  utter.onerror = () => document.getElementById('tts-bar').classList.remove('active');
  speechSynth.speak(utter);
}

function stopSpeaking() {
  speechSynth.cancel();
  document.getElementById('tts-bar').classList.remove('active');
}

function toggleTTS() {
  autoSpeak = !autoSpeak;
  document.getElementById('tts-toggle').textContent = '🔊 Auto-Speak: ' + (autoSpeak ? 'ON' : 'OFF');
  document.getElementById('tts-toggle').style.color = autoSpeak ? 'var(--green)' : '';
  document.getElementById('tts-toggle').style.borderColor = autoSpeak ? 'var(--green)' : '';
}

speechSynth.onvoiceschanged = () => {};
</script>
</body>
</html>
