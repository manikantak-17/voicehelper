<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>VoiceSetu – Speak. Done.</title>
<style>
:root{--bg:#FBF9FF;--card:#fff;--ink:#1F1433;--mute:#6B5F80;--pu:#5B2A9E;--pl:#EDE4FA;--or:#FF8A1F;--line:#E0D4F3;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#150E24;--card:#221736;--ink:#F5EFFF;--mute:#B7A9D1;--pl:#33224F;--line:#3F2D5E;--pu:#9B6FE8;color-scheme:dark}}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--ink);font:20px/1.4 "Noto Sans","Segoe UI",system-ui,sans-serif}
#app{max-width:480px;margin:0 auto;min-height:100vh}
header{padding:14px 18px 6px}
.logo{font-weight:800;font-size:24px;color:var(--pu)}.logo b{color:var(--or)}
main{padding:8px 18px 100px}
.s{display:none}.s.on{display:block}
h2{font-size:26px;margin:0}.sub{color:var(--mute);font-size:17px;margin:0 0 14px}
.top{display:flex;align-items:center;gap:12px;margin:6px 0}
.back{width:56px;height:56px;border-radius:50%;border:2px solid var(--line);background:var(--card);color:var(--pu);font-size:30px;line-height:1;cursor:pointer;flex:none}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0}
.chip{min-height:48px;padding:0 16px;border-radius:24px;border:2px solid var(--line);background:var(--card);color:var(--ink);font:inherit;font-size:18px;cursor:pointer}
.chip.on{background:var(--pu);border-color:var(--pu);color:#fff}
.micwrap{display:flex;flex-direction:column;align-items:center;margin:18px 0 8px}
.mic{width:min(58vw,230px);aspect-ratio:1;border-radius:50%;border:0;background:var(--pu);color:#fff;font-size:76px;cursor:pointer;box-shadow:0 0 0 10px var(--pl),0 10px 30px rgba(91,42,158,.35)}
.mic.live{background:var(--or);animation:pulse 1.1s infinite}
@keyframes pulse{50%{box-shadow:0 0 0 22px rgba(255,138,31,.25),0 10px 30px rgba(255,138,31,.4)}}
@media (prefers-reduced-motion:reduce){.mic.live{animation:none}}
.big{font-size:30px;font-weight:800;margin:18px 0 0;color:var(--pu)}
.state{color:var(--or);font-weight:700;min-height:28px;margin-top:6px;text-align:center}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:12px}
.qa{min-height:84px;border-radius:18px;border:2px solid var(--line);background:var(--card);color:var(--ink);font:inherit;font-size:18px;font-weight:700;cursor:pointer;display:flex;flex-direction:column;align-items:center;justify-content:center}
.qa span{font-size:30px}
.btn{min-height:56px;padding:0 20px;border-radius:16px;border:0;font:inherit;font-weight:700;font-size:19px;cursor:pointer;background:var(--pu);color:#fff}
.btn.or{background:var(--or);color:#2A1500}.btn.gh{background:var(--pl);color:var(--pu)}.btn.sm{min-height:48px;font-size:17px;padding:0 14px}
.row{display:flex;gap:10px;flex-wrap:wrap;margin-top:12px}.row .btn{flex:1}
a.btn{display:flex;align-items:center;justify-content:center;gap:6px;text-decoration:none}
body.pc #app{max-width:760px}body.pc nav div{max-width:760px}body.pc .mic{width:190px;font-size:64px}body.pc .grid{grid-template-columns:repeat(4,1fr)}body.pc .btn:hover,body.pc .chip:hover,body.pc .qa:hover{filter:brightness(1.08)}
.box{background:var(--card);border:2px solid var(--line);border-radius:18px;padding:14px 16px;margin-top:12px}
.box small{display:block;color:var(--mute);font-size:15px;margin-bottom:4px}
.box.pol{border-color:var(--pu)}
.ok{background:#E3F6E8;color:#14602B;border-radius:14px;padding:12px 14px;font-weight:700;margin-top:12px}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) .ok{background:#16351F;color:#8EE0A6}}
.task{display:flex;align-items:center;gap:10px;background:var(--card);border:2px solid var(--line);border-left:8px solid var(--or);border-radius:16px;padding:12px;margin-top:10px}
.task.done{opacity:.55;border-left-color:#3BA55C}.task.done .t{text-decoration:line-through}
.task .t{flex:1;word-break:break-word}.task .w{display:block;color:var(--mute);font-size:15px}
.fld{width:100%;min-height:56px;border-radius:14px;border:2px solid var(--line);background:var(--card);color:var(--ink);font:inherit;padding:0 14px}
label.l{display:block;margin:16px 0 6px;font-weight:700}
.tg{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:14px 0;border-bottom:1px solid var(--line)}
.sw{width:64px;height:36px;border-radius:18px;background:var(--line);position:relative;border:0;cursor:pointer;flex:none}
.sw::after{content:"";position:absolute;top:4px;left:4px;width:28px;height:28px;border-radius:50%;background:#fff;transition:.2s}
.sw.on{background:var(--pu)}.sw.on::after{left:32px}
nav{position:fixed;bottom:0;left:0;right:0;background:var(--card);border-top:2px solid var(--line);padding-bottom:env(safe-area-inset-bottom,0px)}
nav div{max-width:480px;margin:0 auto;display:flex}
nav button{flex:1;min-height:64px;border:0;background:none;color:var(--mute);font:inherit;font-size:13px;cursor:pointer}
nav button span{display:block;font-size:24px}nav button.on{color:var(--pu);font-weight:800}
#toast{position:fixed;left:50%;bottom:84px;transform:translateX(-50%);background:var(--ink);color:var(--bg);padding:10px 18px;border-radius:20px;font-size:16px;opacity:0;pointer-events:none;transition:.25s;max-width:90%;text-align:center}
#toast.on{opacity:1}
:focus-visible{outline:3px solid var(--or);outline-offset:2px}
</style>
</head>
<body>
<div id="app">
<header><div class="logo">Voice<b>Setu</b></div><div class="sub" id="dev" style="margin:2px 0 0"></div></header>
<main>

<section class="s on" id="home">
<h2>Namaste, <span class="nm">friend</span> 👋</h2>
<p class="sub">Speak. Done.</p>
<div class="chips" id="langs"></div>
<div class="micwrap">
<button class="mic" id="homeMic" aria-label="Tap and speak">🎤</button>
<div class="big">Tap and Speak</div><div class="state" id="hint"></div>
</div>
<div class="sub" id="homeSay" style="text-align:center"></div>
<div class="grid">
<button class="qa" data-go="send"><span>✉️</span>Send Message</button>
<button class="qa" data-go="learn"><span>💡</span>Ask Question</button>
<button class="qa" data-go="org"><span>📝</span>Make Note</button>
<button class="qa" data-go="org"><span>⏰</span>Set Reminder</button>
</div>
</section>

<section class="s" id="send">
<div class="top"><button class="back" data-go="home" aria-label="Back to Home">←</button><h2>Speak to Send</h2></div>
<p class="sub">Say your message. It becomes polite and clear.</p>
<div class="micwrap"><button class="mic" id="sendMic" aria-label="Start speaking">🎤</button><div class="state" id="sendState">Tap the mic and speak</div></div>
<div class="box"><small>You said</small><div id="raw">…</div></div>
<div id="polWrap" hidden>
<div class="box pol"><small>Polished message</small><div id="pol"></div></div>
<div class="ok" id="ready">✅ Message Ready to Send</div>
<div class="row"><button class="btn gh" id="play">🔊 Play Voice</button><button class="btn gh" id="edit">✏️ Edit</button><button class="btn or" id="sendBtn">Send via…</button></div>
<div class="row" id="apps" hidden></div>
</div>
</section>

<section class="s" id="learn">
<div class="top"><button class="back" data-go="home" aria-label="Back to Home">←</button><h2>Speak to Learn</h2></div>
<p class="sub">Ask anything. Hear a simple answer.</p>
<div class="micwrap"><button class="mic" id="learnMic" aria-label="Ask by voice">🎤</button><div class="state" id="learnState">Tap the mic and ask</div></div>
<div class="box"><small>Your question</small><div id="q">…</div></div>
<div class="box pol"><small>Answer</small><div id="a">Ask a question to hear the answer.</div></div>
<div class="row"><button class="btn or" id="ansPlay">🔊 Speaker</button></div>
<button class="btn gh" id="fixAI" hidden style="margin-top:10px;width:100%">🔑 Fix answer permission</button>
<p class="sub" style="margin-top:16px">Try asking:</p>
<div class="chips" id="ex"></div>
</section>

<section class="s" id="org">
<div class="top"><button class="back" data-go="home" aria-label="Back to Home">←</button><h2>Speak to Organise</h2></div>
<p class="sub">Say a note, to-do or reminder.</p>
<div class="micwrap"><button class="mic" id="orgMic" aria-label="Speak a reminder">🎤</button><div class="state" id="orgState">Tap the mic and speak</div></div>
<div class="box"><small>You said</small><div id="orgSay">…</div></div>
<div id="list"></div>
</section>

<section class="s" id="set">
<div class="top"><button class="back" data-go="home" aria-label="Back to Home">←</button><h2>Profile and Settings</h2></div>
<label class="l" for="uname">Your name</label><input class="fld" id="uname" placeholder="Type your name">
<label class="l" for="ulang">Preferred language</label><select class="fld" id="ulang"></select>
<label class="l" for="spd">Voice speed: <span id="spdv">Normal</span></label><input type="range" id="spd" min="0.6" max="1.4" step="0.2" value="1" style="width:100%;height:40px;accent-color:#5B2A9E">
<div class="tg"><span>Voice Confirmation Before Sending</span><button class="sw" id="tConf" aria-label="Toggle voice confirmation"></button></div>
<div class="tg"><span>Professional Tone</span><button class="sw" id="tTone" aria-label="Toggle professional tone"></button></div>
<label class="l">Contacts for voice sending</label>
<p class="sub" style="margin:0 0 8px">Save a friend once, then say: “Hey Jarvis, send this to Mani on WhatsApp”.</p>
<input class="fld" id="cn" placeholder="Name (e.g. Mani)"><input class="fld" id="cp2" placeholder="Phone with country code, e.g. 919876543210" inputmode="tel" style="margin-top:8px"><input class="fld" id="ce" placeholder="Email (optional)" inputmode="email" style="margin-top:8px">
<div class="row"><button class="btn or" id="addC">Add contact</button></div><div id="clist"></div>
</section>

</main>
<nav><div id="nav"></div></nav>
<div id="toast"></div>
</div>

<script>
const $=s=>document.querySelector(s),$$=s=>[...document.querySelectorAll(s)];
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const L={Hindi:'hi-IN',Telugu:'te-IN',Tamil:'ta-IN',Bengali:'bn-IN',Marathi:'mr-IN',Kannada:'kn-IN',Malayalam:'ml-IN',English:'en-IN'};
const SH={Hindi:'hi',Telugu:'te',Tamil:'ta',Bengali:'bn',Marathi:'mr',Kannada:'kn',Malayalam:'ml',English:'en-IN'};
const hints={Hindi:'बोलिए',Telugu:'మాట్లాడండి',Tamil:'பேசுங்கள்',Bengali:'বলুন',Marathi:'बोला',Kannada:'ಮಾತನಾಡಿ',Malayalam:'സംസാരിക്കൂ',English:'Speak now'};
const st={lang:'English',speed:1,conf:true,tone:true,tasks:[],name:'',contacts:[]};
try{Object.assign(st,JSON.parse(localStorage.getItem('vs')||'{}'))}catch(e){}
const save=()=>{try{localStorage.setItem('vs',JSON.stringify(st))}catch(e){}};
let tt;const toast=m=>{const t=$('#toast');t.textContent=m;t.classList.add('on');clearTimeout(tt);tt=setTimeout(()=>t.classList.remove('on'),2600)};
const speak=x=>{if(!window.speechSynthesis)return;speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(x);u.lang=L[st.lang];u.rate=st.speed;speechSynthesis.speak(u)};

/* Claude + dictation (loaded when this page runs inside Claude) */
let AI=null,D=null;
const ask=async p=>{await ready;if(!AI){try{AI=await window.claude.use('sample')}catch(e){}}if(!AI)throw new Error('no-ai');const r=await AI(p,{cache:false});const x=(r&&r.text||'').trim();if(!x)throw new Error('empty');return x};
const ready=(async()=>{try{AI=await window.claude.use('sample')}catch(e){}try{D=await window.claude.use('dictation');if(D){D.onPartial(e=>{if(V.a&&e.text)V.a.live.textContent=(V.txt+' '+e.text).trim()});D.onFinal(e=>{if(V.a){V.txt+=e.text;V.a.live.textContent=V.txt.trim()}});D.onState(e=>{if(e.state==='idle')end(e.reason||'stopped')})}}catch(e){}})();

/* real microphone */
const V={a:null,txt:'',sr:null,noLang:false,err:''};
function typeBox(a){const w=a.btn.closest('.micwrap');if(w.nextElementSibling&&w.nextElementSibling.classList.contains('tb'))return;const d=document.createElement('div');d.className='tb row';d.innerHTML='<input class="fld" placeholder="Type, or tap your keyboard’s 🎤 to speak" style="flex:1 1 100%"><button class="btn or go">Go</button>'+(D?'<button class="btn gh fx" style="flex:1 1 100%">🎤 Fix mic permission</button>':'');w.after(d);const i=d.querySelector('input');i.onkeydown=e=>{if(e.key==='Enter')d.querySelector('.go').click()};const f=d.querySelector('.fx');if(f)f.onclick=async()=>{try{await (await window.claude.use('permissions')).manage()}catch(e){toast('Open this page’s Permissions menu and allow the microphone')}};d.querySelector('.go').onclick=()=>{if(i.value.trim()){a.live.textContent=i.value.trim();a.done(i.value.trim());i.value=''}}}
function end(r){const a=V.a;if(!a)return;V.a=null;a.btn.classList.remove('live');const t=V.txt.trim();
 if(t){a.st.textContent='Thinking…';a.done(t);return}
 const M={not_granted:D?'Mic is turned off for this page. Tap “Fix mic permission” below and allow it. Also check Chrome’s lock icon > Microphone > Allow. Then tap the mic again.':'The mic is blocked in this view. Use the box below and tap your keyboard’s 🎤 to speak, or open this link in Chrome on a computer.',unavailable:'Voice is not available here. Type below instead.',nomic:'This browser has no voice input. Open in Chrome, or type below.',rate_limited:'Mic is busy. Try again in a moment.'};
 a.st.textContent=M[r]||('I did not hear any '+st.lang+'. Pick the language you speak on Home, speak closer to the phone, and tap the mic again.');
 if(r==='unavailable'||r==='nomic'||r==='not_granted')typeBox(a)}
function mic(a){
 if(V.a){D?D.stop():V.sr&&V.sr.stop();return}
 V.txt='';V.a=a;a.live.textContent='…';a.btn.classList.add('live');a.st.textContent='Listening in '+st.lang+'… speak, then tap again';
 if(D){D.start(V.noLang?{}:{language:SH[st.lang]}).catch(e=>{if(e.code==='unavailable'&&!V.noLang){V.noLang=true;V.a=null;a.btn.classList.remove('live');a.st.textContent='Tap the mic once more';return}if(e.code!=='stopped')end(e.code)});return}
 const SR=window.SpeechRecognition||window.webkitSpeechRecognition;if(!SR)return end('nomic');
 try{const r=new SR();r.lang=L[st.lang];r.interimResults=true;r.continuous=false;V.err='';
  r.onresult=e=>{let t='';for(const x of e.results)t+=x[0].transcript+' ';V.txt=t.trim();a.live.textContent=V.txt};
  r.onerror=e=>{V.err=e.error};r.onend=()=>end(V.err==='not-allowed'||V.err==='service-not-allowed'?'not_granted':'stopped');
  V.sr=r;r.start()}catch(e){end('nomic')}}

/* navigation */
const N=[['home','🏠','Home'],['send','✉️','Send'],['learn','💡','Learn'],['org','📝','Organise'],['set','⚙️','Profile']];
$('#nav').innerHTML=N.map(n=>`<button data-go="${n[0]}"><span>${n[1]}</span>${n[2]}</button>`).join('');
function go(id){window.speechSynthesis&&speechSynthesis.cancel();$$('.s').forEach(s=>s.classList.toggle('on',s.id===id));$$('nav button').forEach(b=>b.classList.toggle('on',b.dataset.go===id));scrollTo(0,0)}
document.addEventListener('click',e=>{const b=e.target.closest('[data-go]');if(b)go(b.dataset.go)});
go('home');

/* language */
function langUI(){$('#langs').innerHTML=Object.keys(L).map(l=>`<button class="chip${l===st.lang?' on':''}" data-l="${l}">${l}</button>`).join('');$('#ulang').innerHTML=Object.keys(L).map(l=>`<option${l===st.lang?' selected':''}>${l}</option>`).join('');$('#hint').textContent=hints[st.lang]}
$('#langs').onclick=e=>{const l=e.target.dataset.l;if(l){st.lang=l;V.noLang=false;save();langUI()}};
$('#ulang').onchange=e=>{st.lang=e.target.value;V.noLang=false;save();langUI()};
langUI();

/* SEND */
async function doSend(t){$('#raw').textContent=t;$('#polWrap').hidden=true;$('#sendState').textContent='Polishing…';$('#apps').hidden=true;let p;
 try{p=await ask((st.tone?'Rewrite this spoken message as a polite, clear, professional message':'Fix only the grammar and punctuation of this spoken message and keep it casual')+'. Keep the same language and meaning. Output only the final message.\n\nSpoken: '+t)}
 catch(e){p=t.charAt(0).toUpperCase()+t.slice(1)+(/[.!?]$/.test(t)?'':'.');toast('AI polish unavailable here, showing plain text')}
 $('#pol').textContent=p;$('#pol').contentEditable='false';$('#edit').textContent='✏️ Edit';$('#ready').textContent='✅ Message Ready to Send';$('#sendBtn').textContent='Send via…';$('#sendBtn').dataset.c='';$('#polWrap').hidden=false;$('#sendState').textContent='Done ✔';if(st.conf)speak(p)}
$('#play').onclick=()=>speak($('#pol').textContent);
function showApps(m){const t=encodeURIComponent(m),A=[['WhatsApp','💬','https://wa.me/?text='+t],['Telegram','✈️','https://t.me/share/url?url=%20&text='+t],['SMS','📱','sms:?&body='+t],['Email','✉️','mailto:?subject=Message&body='+t]];const h=$('#apps');h.innerHTML=A.map(a=>`<a class="btn gh" style="flex:1 1 45%" target="_blank" rel="noopener" href="${a[2]}">${a[1]} ${a[0]}</a>`).join('')+(navigator.share?'<button class="btn or" style="flex:1 1 45%" id="more">📤 More apps</button>':'')+'<button class="btn gh" style="flex:1 1 45%" id="cp">📋 Copy</button>';h.hidden=false;const mo=$('#more');if(mo)mo.onclick=()=>navigator.share({text:m}).catch(()=>{});$('#cp').onclick=()=>{try{navigator.clipboard.writeText(m);toast('Copied')}catch(e){toast('Copy not allowed here')}}}
$('#edit').onclick=()=>{const p=$('#pol'),on=p.contentEditable!=='true';p.contentEditable=on;$('#edit').textContent=on?'✔ Save':'✏️ Edit';if(on)p.focus();else toast('Saved')};
$('#sendBtn').onclick=e=>{const b=e.target,m=$('#pol').textContent;
 if(st.conf&&!b.dataset.c){b.dataset.c='1';b.textContent='Tap again to confirm';speak('Send this message?');return}
 b.dataset.c='';b.textContent='Send via…';
 showApps(m);
 
 $('#ready').textContent='👇 Choose the app to send your message';};

/* VOICE COMMAND: "Hey Jarvis, send ... to Mani on WhatsApp" */
async function doSendCmd(t){let c={};const m0=t.replace(/^\s*hey\s+jarvis[,\s]*/i,'');
 try{const r=await ask('The user said a command to send a message (it may start with "Hey Jarvis"). Return ONLY JSON {"app":"whatsapp or telegram or sms or email, else empty","contact":"recipient name, else empty","message":"only the message to deliver, without the command words"}. Said: '+t);c=JSON.parse(r.match(/\{[\s\S]*\}/)[0])}catch(e){}
 await doSend(c.message||m0);if(c.contact||c.app)target(c)}
function target(c){const q=(c.contact||'').toLowerCase().trim(),f=st.contacts.find(x=>q&&(x.n.toLowerCase().includes(q)||q.includes(x.n.toLowerCase())));const app=(c.app||'whatsapp').toLowerCase(),t=encodeURIComponent($('#pol').textContent);let u='';
 if(!f){toast(q?'No contact “'+c.contact+'” yet. Add it in Profile > Contacts.':'Say who to send it to, or pick an app below');return}
 if(app==='sms'&&f.p)u='sms:+'+f.p+'?&body='+t;else if(app==='email'&&f.e)u='mailto:'+f.e+'?subject=Message&body='+t;else if(app==='telegram')u='https://t.me/share/url?url=%20&text='+t;else if(f.p)u='https://wa.me/'+f.p+'?text='+t;else if(f.e)u='mailto:'+f.e+'?subject=Message&body='+t;
 if(!u)return;const h=$('#apps');h.hidden=false;h.innerHTML=`<a class="btn or" style="flex:1 1 100%" target="_blank" rel="noopener" href="${u}">🚀 Open ${esc(app)} for ${esc(f.n)}</a>`;
 $('#ready').textContent='✅ Ready for '+f.n+'. Tap the orange button to open '+app;speak('Message ready for '+f.n+'. Tap to open '+app)}
/* LEARN */
async function doAsk(t){$('#q').textContent=t;$('#a').textContent='…';$('#learnState').textContent='Thinking…';let a,ok=1;
 try{a=await ask('Answer this question in '+st.lang+', in very simple words for a person with limited reading skills. Maximum 3 short sentences. No lists. Question: '+t)}catch(e){const k=localAnswer(t);if(k)a=k;else{ok=0;a='I could not reach the answer service. Tap “Fix answer permission”, allow it, then ask again.';$('#fixAI').hidden=false}}
 $('#a').textContent=a;$('#learnState').textContent=ok?'Done ✔':'';if(ok){speak(a);$('#fixAI').hidden=true}}
const EX=['What is photosynthesis?','How to check PM Kisan status?','What is UPI?'];
$('#ex').innerHTML=EX.map(q=>`<button class="chip" data-q="${esc(q)}">${esc(q)}</button>`).join('');
$('#ex').onclick=e=>{if(e.target.dataset.q)doAsk(e.target.dataset.q)};
$('#ansPlay').onclick=()=>speak($('#a').textContent);
$('#fixAI').onclick=async()=>{try{await (await window.claude.use('permissions')).manage()}catch(e){toast('Open this page’s Permissions menu and allow “Ask Claude”, then reload')}};
function localAnswer(t){const K=[[/photosyn/i,'Plants make their own food from sunlight, water and air. Green leaves catch the light and turn it into sugar. They also give out the oxygen we breathe.'],[/pm.?kisan|kisan.*status/i,'Open the PM Kisan website or app and tap Know Your Status. Enter your registration number and the code, then tap Get Data. You can also ask at your nearest common service centre.'],[/\bupi\b/i,'UPI lets you pay from your bank account using your phone. You scan a QR code or enter a mobile number, then type your secret PIN. Never share your PIN with anyone.'],[/aadh?aar/i,'Aadhaar is a 12-digit identity number given by the Government of India. It is used as proof of identity for bank accounts, SIM cards and government schemes. Never share your OTP with anyone.'],[/gravity/i,'Gravity is the force that pulls things towards the Earth. It is why a ball falls down when you drop it. It also keeps the Moon moving around the Earth.'],[/water cycle/i,'The sun heats water in rivers and oceans and it rises as vapour. High up it cools and makes clouds. Then it falls back to the ground as rain.']];const k=K.find(z=>z[0].test(t));return k?k[1]:''}

/* ORGANISE */
function draw(){$('#list').innerHTML=st.tasks.length?st.tasks.map((k,i)=>`<div class="task${k.d?' done':''}"><div class="t">${esc(k.t)}${k.w?`<span class="w">⏰ ${esc(k.w)}</span>`:''}</div><button class="btn sm gh" data-d="${i}">Done</button><button class="btn sm or" data-x="${i}">Delete</button></div>`).join(''):'<p class="sub" style="margin-top:14px">Nothing here yet. Tap the mic and speak.</p>'}
$('#list').onclick=e=>{const d=e.target.dataset.d,x=e.target.dataset.x;if(d!=null)st.tasks[d].d=!st.tasks[d].d;if(x!=null)st.tasks.splice(x,1);save();draw()};
async function doOrg(t){$('#orgSay').textContent=t;let m={title:t,when:''};
 try{const r=await ask('From what the user said, return ONLY JSON like {"title":"short task in the same language","when":"time or date if said, else empty"}. Said: '+t);const j=JSON.parse(r.match(/\{[\s\S]*\}/)[0]);m={title:j.title||t,when:j.when||''}}catch(e){}
 st.tasks.unshift({t:m.title,w:m.when,d:false});save();draw();$('#orgState').textContent='Added ✔';speak('Added: '+m.title)}
draw();

/* HOME: say anything, it picks the right screen */
async function route(t){$('#homeSay').textContent='“'+t+'”';$('#hint').textContent='Thinking…';let k='send';
 try{const r=(await ask('Classify what the user said as ONE word: send (a message to send to someone), ask (a question), or task (a note, to-do or reminder). Reply with only the word. Said: '+t)).toLowerCase();k=r.includes('task')?'task':r.includes('ask')?'ask':'send'}catch(e){}
 $('#hint').textContent=hints[st.lang];
 if(k==='ask'){go('learn');doAsk(t)}else if(k==='task'){go('org');doOrg(t)}else{go('send');doSendCmd(t)}}

const U={home:{btn:$('#homeMic'),st:$('#hint'),live:$('#homeSay'),done:route},send:{btn:$('#sendMic'),st:$('#sendState'),live:$('#raw'),done:doSendCmd},learn:{btn:$('#learnMic'),st:$('#learnState'),live:$('#q'),done:doAsk},org:{btn:$('#orgMic'),st:$('#orgState'),live:$('#orgSay'),done:doOrg}};
for(const k in U)U[k].btn.onclick=()=>mic(U[k]);
for(const k in U)typeBox(U[k]);

/* SETTINGS */
$('#uname').value=st.name||'';$$('.nm').forEach(n=>n.textContent=st.name||'friend');
$('#uname').oninput=e=>{st.name=e.target.value;save();$$('.nm').forEach(n=>n.textContent=st.name||'friend')};
const sp=()=>{$('#spd').value=st.speed;$('#spdv').textContent=st.speed<1?'Slow':st.speed>1?'Fast':'Normal'};sp();
$('#spd').oninput=e=>{st.speed=+e.target.value;sp();save();speak('This is my speaking speed')};
const tg=(id,k)=>{const el=$(id);el.classList.toggle('on',!!st[k]);el.onclick=()=>{st[k]=!st[k];el.classList.toggle('on',st[k]);save()}};tg('#tConf','conf');tg('#tTone','tone');
function drawC(){$('#clist').innerHTML=st.contacts.map((c,i)=>`<div class="task"><div class="t">${esc(c.n)}<span class="w">${esc(c.p||'')} ${esc(c.e||'')}</span></div><button class="btn sm or" data-rc="${i}">Delete</button></div>`).join('')}
$('#clist').onclick=e=>{const i=e.target.dataset.rc;if(i!=null){st.contacts.splice(i,1);save();drawC()}};
$('#addC').onclick=()=>{const n=$('#cn').value.trim(),p=$('#cp2').value.replace(/[^\d]/g,''),m=$('#ce').value.trim();if(!n||(!p&&!m))return toast('Add a name and a phone or email');st.contacts.push({n,p,e:m});save();drawC();$('#cn').value='';$('#cp2').value='';$('#ce').value='';toast('Contact saved')};drawC();
/* ALL MESSENGERS (these later definitions replace the older ones above) */
const APPS_ALL=[['WhatsApp','💬',(t,f)=>'https://wa.me/'+(f&&f.p||'')+'?text='+t],['Telegram','✈️',t=>'https://t.me/share/url?url=%20&text='+t],['SMS','📱',(t,f)=>'sms:'+(f&&f.p?'+'+f.p:'')+'?&body='+t],['Email','✉️',(t,f)=>'mailto:'+(f&&f.e||'')+'?subject=Message&body='+t],['Gmail','📧',(t,f)=>'https://mail.google.com/mail/?view=cm&to='+(f&&f.e||'')+'&body='+t],['Outlook','📨',(t,f)=>'https://outlook.live.com/mail/0/deeplink/compose?to='+(f&&f.e||'')+'&body='+t],['Viber','💜',t=>'viber://forward?text='+t],['X','🐦',t=>'https://twitter.com/intent/tweet?text='+t]];
/* DEVICE DETECTION: the app adapts to phone vs laptop/PC */
const UA=navigator.userAgent,iOS=/iPhone|iPad|iPod/.test(UA)||(/Macintosh/.test(UA)&&navigator.maxTouchPoints>1);
const isMobile=!!(navigator.userAgentData&&navigator.userAgentData.mobile)||iOS||/Android|Mobile/i.test(UA);
const OS=iOS?'iOS':/Android/.test(UA)?'Android':/Windows/.test(UA)?'Windows':/Mac/.test(UA)?'macOS':/CrOS/.test(UA)?'ChromeOS':/Linux/.test(UA)?'Linux':'your device';
const BR=/Edg\//.test(UA)?'Edge':/OPR\//.test(UA)?'Opera':/Firefox\//.test(UA)?'Firefox':/Chrome\//.test(UA)?'Chrome':/Safari\//.test(UA)?'Safari':'browser';
const EXTRA=[['Yahoo Mail','📮',(t,f)=>'https://compose.mail.yahoo.com/?to='+(f&&f.e||'')+'&body='+t],['LinkedIn','💼',t=>'https://www.linkedin.com/feed/?shareActive=true&text='+t]];
const APPS=isMobile?APPS_ALL:APPS_ALL.filter(a=>a[0]!=='SMS').concat(EXTRA);
document.body.classList.add(isMobile?'mob':'pc');
$('#dev').textContent=(isMobile?'📱 Mobile':'💻 Laptop / PC')+' detected · '+OS+' · '+BR;
function showApps(m,key,f){const t=encodeURIComponent(m),h=$('#apps');
 const tile=(a,p)=>`<a class="btn ${p?'or':'gh'}" style="flex:1 1 ${p?'100%':'45%'}" target="_blank" rel="noopener" href="${a[2](t,f)}">${a[1]} ${p?'Open '+a[0]+(f?' for '+esc(f.n):''):a[0]}</a>`;
 h.innerHTML=APPS.filter(a=>a[0]===key).map(a=>tile(a,1)).join('')+APPS.filter(a=>a[0]!==key).map(a=>tile(a,0)).join('')+'<button class="btn or" style="flex:1 1 45%" id="more">📤 More apps</button>'+'<button class="btn gh" style="flex:1 1 45%" id="cp">📋 Copy</button>';h.hidden=false;
 h.querySelectorAll('a').forEach(x=>x.addEventListener('click',()=>{try{navigator.clipboard.writeText(m)}catch(e){}}));
 const mo=$('#more');if(mo)mo.onclick=()=>(navigator.share?navigator.share({text:m}):Promise.reject()).catch(()=>toast('No system share menu in this browser or view. Use the apps listed or Copy.'));
 $('#cp').onclick=()=>{try{navigator.clipboard.writeText(m);toast('Copied')}catch(e){toast('Copy not allowed here')}}}
function target(c){const q=(c.contact||'').toLowerCase().trim(),f=q?st.contacts.find(x=>x.n.toLowerCase().includes(q)||q.includes(x.n.toLowerCase())):null;
 const map={whatsapp:'WhatsApp',telegram:'Telegram',sms:'SMS',email:'Email',gmail:'Gmail',outlook:'Outlook',viber:'Viber',x:'X',twitter:'X'};
 let key=map[(c.app||'').toLowerCase()]||(f?(f.p?'WhatsApp':'Email'):null);if(!APPS.some(a=>a[0]===key))key=null;
 showApps($('#pol').textContent,key,f);
 if(q&&!f)toast('No saved contact “'+c.contact+'”. The app opens so you can pick them.');
 if(key){$('#ready').textContent='✅ Ready'+(f?' for '+f.n:'')+'. Tap the orange button to open '+key;speak('Message ready. Tap to open '+key)}}
async function doSendCmd(t){let c={};const m0=t.replace(/^\s*hey\s+jarvis[,\s]*/i,'');
 try{const r=await ask('The user said a command to send a message (it may start with "Hey Jarvis"). Return ONLY JSON {"app":"whatsapp or telegram or sms or email or gmail or outlook or viber or twitter, else empty","contact":"recipient name, else empty","message":"only the message to deliver, without the command words"}. Said: '+t);c=JSON.parse(r.match(/\{[\s\S]*\}/)[0])}catch(e){}
 if(!c.app){const k=[['whatsapp',/whats\s*app/i],['telegram',/telegram/i],['sms',/\bsms\b|text message/i],['gmail',/gmail/i],['outlook',/outlook/i],['email',/e-?mail/i],['viber',/viber/i],['twitter',/twitter/i]].find(z=>z[1].test(t));if(k)c.app=k[0]}
 if(!c.contact){const f=st.contacts.find(x=>t.toLowerCase().includes(x.n.toLowerCase()));if(f)c.contact=f.n}
 await doSend(c.message||m0);if(c.contact||c.app)target(c)}
</script>
</body>
</html>
