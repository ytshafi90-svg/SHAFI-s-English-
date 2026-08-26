<!doctype html>
<html lang="bn">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#07111f">
<title>Shafi's English</title>
<style>
:root{--bg:#07111f;--card:#0e1d31;--a:#5eead4;--b:#60a5fa;--muted:#a9b7c9;--gold:#fbbf24}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:#f5f7fb;font-family:Arial,sans-serif}
button,input,select{font:inherit}button{cursor:pointer}
#intro{position:fixed;inset:0;z-index:99;display:grid;place-items:center;text-align:center;background:radial-gradient(circle,#173b5c,#07111f 70%);transition:.7s}
#intro.hide{opacity:0;visibility:hidden}.introBox{padding:30px;animation:up .8s ease}
.logo{width:88px;height:88px;margin:auto;border-radius:26px;display:grid;place-items:center;background:linear-gradient(135deg,var(--a),var(--b));color:#06111f;font-size:44px;font-weight:900}
h1{font-size:32px;margin:20px 0 8px}.introBox p{color:var(--muted)}@keyframes up{from{opacity:0;transform:translateY(20px)}to{opacity:1;transform:none}}
.start,.primary{border:0;border-radius:15px;padding:13px 20px;background:linear-gradient(135deg,var(--a),var(--b));color:#06111f;font-weight:800}
#app{display:none}#app.on{display:block}header{position:sticky;top:0;z-index:20;background:#07111fee;backdrop-filter:blur(16px);border-bottom:1px solid #fff1}
.nav,.menu,.main{max-width:1180px;margin:auto}.nav{padding:14px 18px;display:flex;gap:15px;align-items:center}
.brand{font-size:21px;font-weight:900;white-space:nowrap}.brand span{color:var(--a)}.search{flex:1;background:#0d1c2e;color:#fff;border:1px solid #fff1;border-radius:13px;padding:11px 13px;outline:0}
.menu{display:flex;gap:8px;overflow:auto;padding:0 18px 10px}.menu button{border:1px solid #fff1;background:#0d1c2e;color:#ccd6e4;border-radius:11px;padding:8px 12px;white-space:nowrap}.menu .active{color:var(--a);border-color:#5eead455;background:#153649}
.main{padding:22px 18px 50px}.page{display:none}.page.active{display:block}.hero{background:linear-gradient(135deg,#112b48,#0b1727);border:1px solid #fff1;border-radius:25px;padding:26px}
.hero h2{font-size:clamp(26px,5vw,42px);margin:8px 0}.hero p{color:var(--muted);line-height:1.7}.tag{color:var(--a);font-weight:800}
.stats,.grid{display:grid;gap:13px}.stats{grid-template-columns:repeat(4,1fr);margin-top:20px}.grid{grid-template-columns:repeat(auto-fit,minmax(220px,1fr));margin-top:16px}
.card,.word{background:var(--card);border:1px solid #fff1;border-radius:18px;padding:17px}.card p,.small{color:var(--muted);line-height:1.6;font-size:14px}
.stat{background:#07111f99;border:1px solid #fff1;border-radius:14px;padding:12px}.stat b{font-size:21px}.stat small{display:block;color:var(--muted);margin-top:3px}
.card button,.toolBtn{border:0;border-radius:10px;padding:9px 12px;background:#17384d;color:var(--a);font-weight:700}.back{border:1px solid #fff1;background:#0d1c2e;color:#fff;padding:9px 13px;border-radius:11px;margin-bottom:12px}
table{width:100%;border-collapse:collapse;background:#0b1929}th,td{padding:10px;border:1px solid #fff1;text-align:left}th{color:var(--a)}
.tools{display:flex;gap:8px;flex-wrap:wrap;margin:15px 0}.tools input,.tools select{background:#0d1c2e;color:#fff;border:1px solid #fff1;border-radius:11px;padding:10px}
.vocabGrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(245px,1fr));gap:12px}.wordTop{display:flex;justify-content:space-between;gap:8px}.wordName{font-size:20px;font-weight:800}.meaning{margin-top:4px}.pron{color:#aebdd0;font-size:13px;margin-top:6px}.badge{display:inline-block;background:#19324a;color:var(--a);padding:4px 8px;border-radius:15px;font-size:10px;margin-top:8px}.listen{width:36px;height:36px;border:0;border-radius:50%;background:#17384d;color:var(--a)}
.quiz{max-width:760px;margin:16px auto;background:var(--card);border:1px solid #fff1;border-radius:20px;padding:20px}.option{display:block;width:100%;text-align:left;border:1px solid #fff1;background:#102035;color:#fff;border-radius:11px;padding:12px;margin:8px 0}.correct{background:#0b4539!important;border-color:#34d399!important}.wrong{background:#4a1f2d!important;border-color:#fb7185!important}
footer{text-align:center;color:#74879d;padding:30px}.score{font-size:28px;color:var(--gold);font-weight:900}
@media(max-width:650px){.stats{grid-template-columns:repeat(2,1fr)}.nav{flex-wrap:wrap}.brand{width:100%}.main{padding:15px 12px 40px}}

/* ===== CINEMATIC ANIMATED INTRO ===== */
#intro{
  position:fixed;inset:0;z-index:9999;overflow:hidden;
  display:flex;align-items:center;justify-content:center;text-align:center;
  background:
    radial-gradient(circle at 50% 15%,rgba(86,227,207,.20),transparent 30%),
    radial-gradient(circle at 15% 80%,rgba(74,150,255,.16),transparent 28%),
    radial-gradient(circle at 90% 75%,rgba(126,87,255,.16),transparent 25%),
    #06111f;
  transition:opacity .8s ease,transform .8s ease;
}
#intro.hide{opacity:0;transform:scale(1.04);pointer-events:none}
.introBox{position:relative;z-index:4;width:min(920px,94vw);padding:35px 20px}
.introGlow{position:absolute;border-radius:50%;filter:blur(35px);opacity:.75;animation:glowMove 7s ease-in-out infinite alternate}
.glow1{width:45vw;height:45vw;max-width:560px;max-height:560px;top:-20%;left:-12%;background:rgba(35,190,255,.18)}
.glow2{width:42vw;height:42vw;max-width:520px;max-height:520px;bottom:-25%;right:-10%;background:rgba(104,82,255,.20);animation-delay:-3s}
@keyframes glowMove{to{transform:translate(80px,45px) scale(1.2)}}

.bigLogo{
  width:170px;height:170px;margin:0 auto 26px;border-radius:48px;
  display:grid;place-items:center;position:relative;
  background:linear-gradient(145deg,#70f1d4,#54a7ff 55%,#7d68ff);
  box-shadow:0 0 0 10px rgba(255,255,255,.04),0 25px 80px rgba(43,173,255,.28);
  animation:logoFloat 3.6s ease-in-out infinite,logoIn 1s cubic-bezier(.2,.8,.2,1) both;
}
.logoBook{font-size:82px;filter:drop-shadow(0 8px 8px rgba(0,0,0,.18))}
@keyframes logoFloat{50%{transform:translateY(-13px) rotate(2deg)}}
@keyframes logoIn{from{opacity:0;transform:scale(.3) rotate(-20deg)}to{opacity:1}}
.spark{position:absolute;color:white;text-shadow:0 0 18px white;animation:sparkle 1.8s ease-in-out infinite}
.s1{right:-8px;top:-10px;font-size:34px}.s2{left:-16px;bottom:15px;font-size:24px;animation-delay:.6s}.s3{right:8px;bottom:-12px;font-size:30px;animation-delay:1.1s}
@keyframes sparkle{50%{transform:scale(1.8) rotate(30deg);opacity:.35}}

.orbit{position:absolute;left:50%;top:85px;border:1px solid rgba(114,230,255,.22);border-radius:50%;transform:translate(-50%,-50%);pointer-events:none}
.orbit1{width:235px;height:235px;animation:orbitPulse 3s ease-in-out infinite}
.orbit2{width:310px;height:310px;animation:orbitPulse 3s 1.2s ease-in-out infinite}
@keyframes orbitPulse{0%,100%{opacity:.12;transform:translate(-50%,-50%) scale(.85)}50%{opacity:.6;transform:translate(-50%,-50%) scale(1.05)}}

.introPill{
  display:inline-block;padding:10px 18px;border-radius:999px;
  border:1px solid rgba(116,238,218,.28);background:rgba(18,45,67,.68);
  color:#8ff9e5;font-size:12px;font-weight:900;letter-spacing:2px;
  animation:fadeUp .8s .35s both;
}
.introTitle{margin:18px 0 12px;font-size:clamp(42px,8vw,92px);line-height:.98;font-weight:950;letter-spacing:-3px}
.introTitle span{display:block}
.lineBangla{color:#fff;animation:fadeUp .8s .5s both}
.lineEnglish{
  margin-top:10px;
  background:linear-gradient(90deg,#76f5d8,#69b7ff,#a78bfa,#76f5d8);
  background-size:250% 100%;-webkit-background-clip:text;background-clip:text;color:transparent;
  animation:fadeUp .8s .68s both,gradientMove 4s linear infinite;
}
@keyframes gradientMove{to{background-position:250% 0}}
.introSub{max-width:700px;margin:0 auto;color:#b8c8d9;font-size:clamp(15px,2vw,20px);line-height:1.75;animation:fadeUp .8s .85s both}
@keyframes fadeUp{from{opacity:0;transform:translateY(35px)}to{opacity:1;transform:translateY(0)}}

.introStats{
  margin:27px auto 25px;display:flex;justify-content:center;gap:0;
  width:min(620px,94%);border:1px solid rgba(255,255,255,.10);
  background:rgba(11,28,47,.60);backdrop-filter:blur(18px);border-radius:22px;
  overflow:hidden;animation:fadeUp .8s 1s both;
}
.introStats div{flex:1;padding:14px 8px;border-right:1px solid rgba(255,255,255,.08)}
.introStats div:last-child{border:0}.introStats b{display:block;color:#fff;font-size:22px}.introStats span{font-size:11px;color:#92a9bf}

.megaStart{
  min-width:240px;padding:18px 28px;border:0;border-radius:20px;cursor:pointer;
  color:#06111f;font-size:18px;font-weight:950;
  background:linear-gradient(135deg,#78f5d8,#65a9ff);
  box-shadow:0 18px 45px rgba(70,177,255,.25);
  animation:fadeUp .8s 1.15s both,pulseBtn 2.2s 2s ease-in-out infinite;
  transition:.25s;
}
.megaStart:hover{transform:translateY(-4px) scale(1.04);box-shadow:0 25px 60px rgba(70,177,255,.38)}
.megaStart b{font-size:25px;margin-left:13px}
@keyframes pulseBtn{50%{box-shadow:0 0 0 14px rgba(105,209,255,0),0 18px 45px rgba(70,177,255,.25)}}
.brandIntro{margin-top:18px;color:#667d95;font-weight:800;letter-spacing:1px;animation:fadeUp .8s 1.3s both}.brandIntro span{color:#74efd9}

.floatingWords{position:absolute;z-index:1;color:rgba(139,225,255,.22);font-weight:950;font-size:clamp(35px,7vw,90px);animation:floatWord 8s ease-in-out infinite}
.w1{left:7%;top:18%}.w2{right:8%;top:20%;animation-delay:-2s}.w3{left:12%;bottom:13%;animation-delay:-4s}.w4{right:13%;bottom:12%;animation-delay:-6s}
@keyframes floatWord{50%{transform:translateY(-32px) rotate(10deg);opacity:.6}}

@media(max-width:650px){
  .bigLogo{width:130px;height:130px;border-radius:38px}.logoBook{font-size:62px}
  .orbit1{width:185px;height:185px}.orbit2{width:240px;height:240px}
  .introTitle{font-size:clamp(40px,13vw,62px);letter-spacing:-2px}
  .introBox{padding:24px 10px}.introStats b{font-size:18px}.introStats span{font-size:9px}
  .floatingWords{font-size:45px}
}

</style>
</head>
<body>
<div id="intro">
  <div class="introGlow glow1"></div>
  <div class="introGlow glow2"></div>
  <div class="floatingWords w1">A</div>
  <div class="floatingWords w2">B</div>
  <div class="floatingWords w3">C</div>
  <div class="floatingWords w4">?</div>

  <div class="introBox">
    <div class="orbit orbit1"></div>
    <div class="orbit orbit2"></div>

    <div class="bigLogo">
      <span class="logoBook">📘</span>
      <span class="spark s1">✦</span>
      <span class="spark s2">✦</span>
      <span class="spark s3">✧</span>
    </div>

    <div class="introPill">✨ LEARN • PRACTICE • SPEAK • GROW</div>

    <h1 class="introTitle">
      <span class="lineBangla">মজায় মজায়</span>
      <span class="lineEnglish">ENGLISH শিখুন</span>
    </h1>

    <p class="introSub">একটি সুন্দর, সহজ এবং মজার উপায়ে English শেখার সম্পূর্ণ প্ল্যাটফর্ম</p>

    <div class="introStats">
      <div><b>500+</b><span>Vocabulary</span></div>
      <div><b>12</b><span>Tenses</span></div>
      <div><b>8</b><span>Parts of Speech</span></div>
    </div>

    <button class="start megaStart" id="start">
      <span>Start Learning</span>
      <b>→</b>
    </button>

    <p class="brandIntro">Shafi's <span>English</span></p>
  </div>
</div>
<div id="app">
<header><div class="nav"><div class="brand">Shafi's <span>English</span></div><input class="search" id="search" placeholder="Search English word or topic..."></div>
<div class="menu" id="menu"><button class="active" data-page="home">🏠 Home</button><button data-page="grammar">📚 Grammar</button><button data-page="vocab">🧠 500 Vocabulary</button><button data-page="spoken">🗣️ Spoken</button><button data-page="writing">✍️ Writing</button><button data-page="quiz">🏆 Quiz</button></div></header>
<main class="main">
<section id="home" class="page active"><div class="hero"><div class="tag">✨ Learn English the fun way</div><h2>মজায় মজায় English শিখুন</h2><p>Grammar, Vocabulary, Spoken English, Writing এবং Quiz—English শেখার দরকারি বিষয়গুলো এক জায়গায়।</p><div class="stats"><div class="stat"><b>500</b><small>Vocabulary</small></div><div class="stat"><b>12</b><small>Tenses</small></div><div class="stat"><b>8</b><small>Parts of Speech</small></div><div class="stat"><b>Quiz</b><small>Practice</small></div></div></div>
<div class="grid"><div class="card"><h3>📚 Grammar</h3><p>Parts of Speech থেকে Tense, Voice, Narration, Clause পর্যন্ত।</p><button onclick="page('grammar')">Learn →</button></div><div class="card"><h3>🧠 500 Vocabulary</h3><p>অর্থ, বাংলা উচ্চারণ, Part of Speech এবং example সহ।</p><button onclick="page('vocab')">Learn →</button></div><div class="card"><h3>🗣️ Spoken English</h3><p>Daily conversation ও practical English practice।</p><button onclick="page('spoken')">Speak →</button></div><div class="card"><h3>🏆 Quiz</h3><p>নিজের English knowledge পরীক্ষা করুন।</p><button onclick="page('quiz')">Start →</button></div></div></section>
<section id="grammar" class="page"><div class="hero"><div class="tag">📚 Grammar Academy</div><h2>English Grammar সহজভাবে</h2><p>উদাহরণসহ গুরুত্বপূর্ণ grammar topics।</p></div><div id="grammarGrid" class="grid"></div></section>
<section id="vocab" class="page"><div class="hero"><div class="tag">🧠 Vocabulary Lab</div><h2>500 Essential Vocabulary</h2><p>শব্দের অর্থ, বাংলা উচ্চারণ এবং English pronunciation শুনুন।</p></div><div class="tools"><input id="vsearch" placeholder="Search word..."><select id="cat"><option value="all">All</option></select><select id="pos"><option value="all">All Parts of Speech</option><option>noun</option><option>verb</option><option>adjective</option><option>adverb</option><option>preposition</option><option>conjunction</option><option>modal</option></select></div><div id="vocabGrid" class="vocabGrid"></div></section>
<section id="spoken" class="page"><div class="hero"><div class="tag">🗣️ Spoken English</div><h2>Speak with Confidence</h2><p>দৈনন্দিন জীবনের সহজ English sentence শুনে অনুশীলন করুন।</p></div><div id="spokenGrid" class="grid"></div></section>
<section id="writing" class="page"><div class="hero"><div class="tag">✍️ Writing Zone</div><h2>English Writing</h2><p>Paragraph, Application, Email, Letter ও Essay-এর basic structure।</p></div><div id="writingGrid" class="grid"></div></section>
<section id="quiz" class="page"><div class="hero"><div class="tag">🏆 Practice Arena</div><h2>Test Your English</h2><p>প্রশ্নের উত্তর দিন এবং score দেখুন।</p></div><div class="quiz" id="quizBox"></div></section>
<footer>Made with ❤️ for English learners • <b>Shafi's English</b></footer>
</main></div>
<script>
const V=[["accept", "গ্রহণ করা", "অ্যাকসেপ্ট", "verb"], ["achieve", "অর্জন করা", "অ্যাচিভ", "verb"], ["answer", "উত্তর", "আনসার", "noun"], ["arrive", "পৌঁছানো", "অ্যারাইভ", "verb"], ["ask", "জিজ্ঞাসা করা", "আস্ক", "verb"], ["begin", "শুরু করা", "বিগিন", "verb"], ["believe", "বিশ্বাস করা", "বিলিভ", "verb"], ["bring", "আনা", "ব্রিং", "verb"], ["build", "নির্মাণ করা", "বিল্ড", "verb"], ["buy", "কেনা", "বাই", "verb"], ["change", "পরিবর্তন করা", "চেঞ্জ", "verb"], ["choose", "বেছে নেওয়া", "চুজ", "verb"], ["clean", "পরিষ্কার করা", "ক্লিন", "verb"], ["close", "বন্ধ করা", "ক্লোজ", "verb"], ["come", "আসা", "কাম", "verb"], ["continue", "চালিয়ে যাওয়া", "কন্টিনিউ", "verb"], ["cook", "রান্না করা", "কুক", "verb"], ["create", "তৈরি করা", "ক্রিয়েট", "verb"], ["decide", "সিদ্ধান্ত নেওয়া", "ডিসাইড", "verb"], ["develop", "উন্নত করা", "ডেভেলপ", "verb"], ["discover", "আবিষ্কার করা", "ডিসকভার", "verb"], ["drink", "পান করা", "ড্রিঙ্ক", "verb"], ["drive", "গাড়ি চালানো", "ড্রাইভ", "verb"], ["eat", "খাওয়া", "ইট", "verb"], ["enjoy", "উপভোগ করা", "এনজয়", "verb"], ["explain", "ব্যাখ্যা করা", "এক্সপ্লেইন", "verb"], ["feel", "অনুভব করা", "ফিল", "verb"], ["find", "খুঁজে পাওয়া", "ফাইন্ড", "verb"], ["finish", "শেষ করা", "ফিনিশ", "verb"], ["follow", "অনুসরণ করা", "ফলো", "verb"], ["forget", "ভুলে যাওয়া", "ফরগেট", "verb"], ["get", "পাওয়া", "গেট", "verb"], ["give", "দেওয়া", "গিভ", "verb"], ["go", "যাওয়া", "গো", "verb"], ["grow", "বেড়ে ওঠা", "গ্রো", "verb"], ["help", "সাহায্য করা", "হেল্প", "verb"], ["keep", "রাখা", "কিপ", "verb"], ["know", "জানা", "নো", "verb"], ["learn", "শেখা", "লার্ন", "verb"], ["leave", "ত্যাগ করা", "লিভ", "verb"], ["listen", "শোনা", "লিসেন", "verb"], ["live", "বাস করা", "লিভ", "verb"], ["look", "তাকানো", "লুক", "verb"], ["make", "তৈরি করা", "মেক", "verb"], ["meet", "সাক্ষাৎ করা", "মিট", "verb"], ["move", "সরানো", "মুভ", "verb"], ["need", "প্রয়োজন হওয়া", "নিড", "verb"], ["open", "খোলা", "ওপেন", "verb"], ["pay", "পরিশোধ করা", "পে", "verb"], ["play", "খেলা", "প্লে", "verb"], ["practice", "অনুশীলন করা", "প্র্যাকটিস", "verb"], ["read", "পড়া", "রিড", "verb"], ["remember", "মনে রাখা", "রিমেম্বার", "verb"], ["run", "দৌড়ানো", "রান", "verb"], ["say", "বলা", "সে", "verb"], ["see", "দেখা", "সি", "verb"], ["send", "পাঠানো", "সেন্ড", "verb"], ["show", "দেখানো", "শো", "verb"], ["sit", "বসা", "সিট", "verb"], ["sleep", "ঘুমানো", "স্লিপ", "verb"], ["speak", "কথা বলা", "স্পিক", "verb"], ["start", "শুরু করা", "স্টার্ট", "verb"], ["stay", "থাকা", "স্টে", "verb"], ["stop", "থামা", "স্টপ", "verb"], ["study", "পড়াশোনা করা", "স্টাডি", "verb"], ["take", "নেওয়া", "টেক", "verb"], ["teach", "শেখানো", "টিচ", "verb"], ["tell", "বলা", "টেল", "verb"], ["think", "চিন্তা করা", "থিঙ্ক", "verb"], ["travel", "ভ্রমণ করা", "ট্রাভেল", "verb"], ["try", "চেষ্টা করা", "ট্রাই", "verb"], ["understand", "বোঝা", "আন্ডারস্ট্যান্ড", "verb"], ["use", "ব্যবহার করা", "ইউজ", "verb"], ["visit", "পরিদর্শন করা", "ভিজিট", "verb"], ["wait", "অপেক্ষা করা", "ওয়েট", "verb"], ["walk", "হাঁটা", "ওয়াক", "verb"], ["want", "চাওয়া", "ওয়ান্ট", "verb"], ["watch", "দেখা", "ওয়াচ", "verb"], ["win", "জেতা", "উইন", "verb"], ["work", "কাজ করা", "ওয়ার্ক", "verb"], ["write", "লেখা", "রাইট", "verb"], ["adult", "প্রাপ্তবয়স্ক", "অ্যাডাল্ট", "noun"], ["baby", "শিশু", "বেবি", "noun"], ["brother", "ভাই", "ব্রাদার", "noun"], ["child", "শিশু", "চাইল্ড", "noun"], ["friend", "বন্ধু", "ফ্রেন্ড", "noun"], ["girl", "মেয়ে", "গার্ল", "noun"], ["father", "বাবা", "ফাদার", "noun"], ["mother", "মা", "মাদার", "noun"], ["parent", "অভিভাবক", "প্যারেন্ট", "noun"], ["sister", "বোন", "সিস্টার", "noun"], ["son", "ছেলে", "সান", "noun"], ["daughter", "মেয়ে", "ডটার", "noun"], ["student", "শিক্ষার্থী", "স্টুডেন্ট", "noun"], ["teacher", "শিক্ষক", "টিচার", "noun"], ["book", "বই", "বুক", "noun"], ["classroom", "শ্রেণিকক্ষ", "ক্লাসরুম", "noun"], ["school", "বিদ্যালয়", "স্কুল", "noun"], ["lesson", "পাঠ", "লেসন", "noun"], ["grammar", "ব্যাকরণ", "গ্রামার", "noun"], ["question", "প্রশ্ন", "কোয়েশ্চন", "noun"], ["sentence", "বাক্য", "সেন্টেন্স", "noun"], ["word", "শব্দ", "ওয়ার্ড", "noun"], ["exam", "পরীক্ষা", "এগজ্যাম", "noun"], ["education", "শিক্ষা", "এডুকেশন", "noun"], ["library", "গ্রন্থাগার", "লাইব্রেরি", "noun"], ["apple", "আপেল", "অ্যাপল", "noun"], ["banana", "কলা", "বানানা", "noun"], ["bread", "রুটি", "ব্রেড", "noun"], ["breakfast", "সকালের নাশতা", "ব্রেকফাস্ট", "noun"], ["coffee", "কফি", "কফি", "noun"], ["dinner", "রাতের খাবার", "ডিনার", "noun"], ["egg", "ডিম", "এগ", "noun"], ["fish", "মাছ", "ফিশ", "noun"], ["food", "খাবার", "ফুড", "noun"], ["fruit", "ফল", "ফ্রুট", "noun"], ["juice", "রস", "জুস", "noun"], ["lunch", "দুপুরের খাবার", "লাঞ্চ", "noun"], ["milk", "দুধ", "মিল্ক", "noun"], ["rice", "ভাত", "রাইস", "noun"], ["salt", "লবণ", "সল্ট", "noun"], ["sugar", "চিনি", "সুগার", "noun"], ["tea", "চা", "টি", "noun"], ["water", "পানি", "ওয়াটার", "noun"], ["vegetable", "সবজি", "ভেজিটেবল", "noun"], ["animal", "প্রাণী", "অ্যানিম্যাল", "noun"], ["bird", "পাখি", "বার্ড", "noun"], ["flower", "ফুল", "ফ্লাওয়ার", "noun"], ["forest", "বন", "ফরেস্ট", "noun"], ["garden", "বাগান", "গার্ডেন", "noun"], ["mountain", "পাহাড়", "মাউন্টেন", "noun"], ["river", "নদী", "রিভার", "noun"], ["sea", "সমুদ্র", "সি", "noun"], ["tree", "গাছ", "ট্রি", "noun"], ["weather", "আবহাওয়া", "ওয়েদার", "noun"], ["beautiful", "সুন্দর", "বিউটিফুল", "adjective"], ["big", "বড়", "বিগ", "adjective"], ["brave", "সাহসী", "ব্রেভ", "adjective"], ["bright", "উজ্জ্বল", "ব্রাইট", "adjective"], ["busy", "ব্যস্ত", "বিজি", "adjective"], ["careful", "সতর্ক", "কেয়ারফুল", "adjective"], ["clever", "চতুর", "ক্লেভার", "adjective"], ["cold", "ঠান্ডা", "কোল্ড", "adjective"], ["difficult", "কঠিন", "ডিফিকাল্ট", "adjective"], ["easy", "সহজ", "ইজি", "adjective"], ["famous", "বিখ্যাত", "ফেমাস", "adjective"], ["fast", "দ্রুত", "ফাস্ট", "adjective"], ["friendly", "বন্ধুসুলভ", "ফ্রেন্ডলি", "adjective"], ["happy", "সুখী", "হ্যাপি", "adjective"], ["healthy", "সুস্থ", "হেলদি", "adjective"], ["honest", "সৎ", "অনেস্ট", "adjective"], ["important", "গুরুত্বপূর্ণ", "ইম্পর্ট্যান্ট", "adjective"], ["kind", "দয়ালু", "কাইন্ড", "adjective"], ["large", "বড়", "লার্জ", "adjective"], ["lazy", "অলস", "লেজি", "adjective"], ["modern", "আধুনিক", "মডার্ন", "adjective"], ["new", "নতুন", "নিউ", "adjective"], ["old", "পুরোনো", "ওল্ড", "adjective"], ["polite", "ভদ্র", "পোলাইট", "adjective"], ["popular", "জনপ্রিয়", "পপুলার", "adjective"], ["quiet", "শান্ত", "কোয়ায়েট", "adjective"], ["rich", "ধনী", "রিচ", "adjective"], ["strong", "শক্তিশালী", "স্ট্রং", "adjective"], ["afraid", "ভীত", "অ্যাফ্রেইড", "adjective"], ["angry", "রাগান্বিত", "অ্যাংগ্রি", "adjective"], ["calm", "শান্ত", "কাম", "adjective"], ["confident", "আত্মবিশ্বাসী", "কনফিডেন্ট", "adjective"], ["excited", "উত্তেজিত", "এক্সাইটেড", "adjective"], ["glad", "আনন্দিত", "গ্ল্যাড", "adjective"], ["lonely", "একাকী", "লোনলি", "adjective"], ["nervous", "উদ্বিগ্ন", "নার্ভাস", "adjective"], ["proud", "গর্বিত", "প্রাউড", "adjective"], ["sad", "দুঃখিত", "স্যাড", "adjective"], ["surprised", "বিস্মিত", "সারপ্রাইজড", "adjective"], ["tired", "ক্লান্ত", "টায়ার্ড", "adjective"], ["worried", "চিন্তিত", "ওয়ারিড", "adjective"], ["amazing", "অসাধারণ", "অ্যামেজিং", "adjective"], ["excellent", "চমৎকার", "এক্সেলেন্ট", "adjective"], ["possible", "সম্ভব", "পসিবল", "adjective"], ["useful", "উপকারী", "ইউসফুল", "adjective"], ["wonderful", "চমৎকার", "ওয়ান্ডারফুল", "adjective"], ["young", "তরুণ", "ইয়াং", "adjective"], ["wise", "জ্ঞানী", "ওয়াইজ", "adjective"], ["always", "সবসময়", "অলওয়েজ", "adverb"], ["usually", "সাধারণত", "ইউজুয়ালি", "adverb"], ["often", "প্রায়ই", "অফেন", "adverb"], ["sometimes", "মাঝে মাঝে", "সামটাইমস", "adverb"], ["never", "কখনো না", "নেভার", "adverb"], ["again", "আবার", "অ্যাগেইন", "adverb"], ["together", "একসাথে", "টুগেদার", "adverb"], ["quickly", "দ্রুত", "কুইকলি", "adverb"], ["slowly", "ধীরে", "স্লোলি", "adverb"], ["carefully", "সতর্কভাবে", "কেয়ারফুলি", "adverb"], ["easily", "সহজে", "ইজিলি", "adverb"], ["really", "সত্যিই", "রিয়েলি", "adverb"], ["very", "খুব", "ভেরি", "adverb"], ["almost", "প্রায়", "অলমোস্ট", "adverb"], ["because", "কারণ", "বিকজ", "conjunction"], ["although", "যদিও", "অলদো", "conjunction"], ["with", "সঙ্গে", "উইথ", "preposition"], ["under", "নিচে", "আন্ডার", "preposition"], ["above", "উপরে", "অ্যাবাভ", "preposition"], ["before", "আগে", "বিফোর", "preposition"], ["after", "পরে", "আফটার", "preposition"], ["between", "মাঝে", "বিটুইন", "preposition"], ["behind", "পিছনে", "বিহাইন্ড", "preposition"], ["during", "চলাকালীন", "ডিউরিং", "preposition"], ["without", "ছাড়া", "উইদাউট", "preposition"], ["could", "পারত", "কুড", "modal"], ["should", "উচিত", "শুড", "modal"], ["must", "অবশ্যই করতে হবে", "মাস্ট", "modal"], ["might", "হতে পারে", "মাইট", "modal"], ["may", "হতে পারে/অনুমতি", "মে", "modal"], ["can", "পারা", "ক্যান", "modal"], ["would", "করত/হতো", "উড", "modal"], ["ability", "বাংলা অর্থ দেখুন", "ability", "noun"], ["advantage", "বাংলা অর্থ দেখুন", "advantage", "noun"], ["attention", "বাংলা অর্থ দেখুন", "attention", "noun"], ["chance", "বাংলা অর্থ দেখুন", "chance", "noun"], ["choice", "বাংলা অর্থ দেখুন", "choice", "noun"], ["culture", "বাংলা অর্থ দেখুন", "culture", "noun"], ["decision", "বাংলা অর্থ দেখুন", "decision", "noun"], ["difference", "বাংলা অর্থ দেখুন", "difference", "noun"], ["example", "বাংলা অর্থ দেখুন", "example", "noun"], ["experience", "বাংলা অর্থ দেখুন", "experience", "noun"], ["future", "বাংলা অর্থ দেখুন", "future", "noun"], ["goal", "বাংলা অর্থ দেখুন", "goal", "noun"], ["habit", "বাংলা অর্থ দেখুন", "habit", "noun"], ["health", "বাংলা অর্থ দেখুন", "health", "noun"], ["history", "বাংলা অর্থ দেখুন", "history", "noun"], ["idea", "বাংলা অর্থ দেখুন", "idea", "noun"], ["information", "বাংলা অর্থ দেখুন", "information", "noun"], ["interest", "বাংলা অর্থ দেখুন", "interest", "noun"], ["language", "বাংলা অর্থ দেখুন", "language", "noun"], ["method", "বাংলা অর্থ দেখুন", "method", "noun"], ["mistake", "বাংলা অর্থ দেখুন", "mistake", "noun"], ["opportunity", "বাংলা অর্থ দেখুন", "opportunity", "noun"], ["problem", "বাংলা অর্থ দেখুন", "problem", "noun"], ["reason", "বাংলা অর্থ দেখুন", "reason", "noun"], ["result", "বাংলা অর্থ দেখুন", "result", "noun"], ["skill", "বাংলা অর্থ দেখুন", "skill", "noun"], ["success", "বাংলা অর্থ দেখুন", "success", "noun"], ["target", "বাংলা অর্থ দেখুন", "target", "noun"], ["technology", "বাংলা অর্থ দেখুন", "technology", "noun"], ["website", "বাংলা অর্থ দেখুন", "website", "noun"], ["airport", "বাংলা অর্থ দেখুন", "airport", "noun"], ["beach", "বাংলা অর্থ দেখুন", "beach", "noun"], ["boat", "বাংলা অর্থ দেখুন", "boat", "noun"], ["bus", "বাংলা অর্থ দেখুন", "bus", "noun"], ["car", "বাংলা অর্থ দেখুন", "car", "noun"], ["country", "বাংলা অর্থ দেখুন", "country", "noun"], ["flight", "বাংলা অর্থ দেখুন", "flight", "noun"], ["hotel", "বাংলা অর্থ দেখুন", "hotel", "noun"], ["journey", "বাংলা অর্থ দেখুন", "journey", "noun"], ["map", "বাংলা অর্থ দেখুন", "map", "noun"], ["passport", "বাংলা অর্থ দেখুন", "passport", "noun"], ["place", "বাংলা অর্থ দেখুন", "place", "noun"], ["road", "বাংলা অর্থ দেখুন", "road", "noun"], ["station", "বাংলা অর্থ দেখুন", "station", "noun"], ["ticket", "বাংলা অর্থ দেখুন", "ticket", "noun"], ["train", "বাংলা অর্থ দেখুন", "train", "noun"], ["trip", "বাংলা অর্থ দেখুন", "trip", "noun"], ["vacation", "বাংলা অর্থ দেখুন", "vacation", "noun"], ["village", "বাংলা অর্থ দেখুন", "village", "noun"], ["city", "বাংলা অর্থ দেখুন", "city", "noun"], ["app", "বাংলা অর্থ দেখুন", "app", "noun"], ["computer", "বাংলা অর্থ দেখুন", "computer", "noun"], ["camera", "বাংলা অর্থ দেখুন", "camera", "noun"], ["data", "বাংলা অর্থ দেখুন", "data", "noun"], ["download", "বাংলা অর্থ দেখুন", "download", "noun"], ["email", "বাংলা অর্থ দেখুন", "email", "noun"], ["file", "বাংলা অর্থ দেখুন", "file", "noun"], ["internet", "বাংলা অর্থ দেখুন", "internet", "noun"], ["keyboard", "বাংলা অর্থ দেখুন", "keyboard", "noun"], ["laptop", "বাংলা অর্থ দেখুন", "laptop", "noun"], ["message", "বাংলা অর্থ দেখুন", "message", "noun"], ["mobile", "বাংলা অর্থ দেখুন", "mobile", "noun"], ["network", "বাংলা অর্থ দেখুন", "network", "noun"], ["online", "বাংলা অর্থ দেখুন", "online", "noun"], ["password", "বাংলা অর্থ দেখুন", "password", "noun"], ["phone", "বাংলা অর্থ দেখুন", "phone", "noun"], ["screen", "বাংলা অর্থ দেখুন", "screen", "noun"], ["search", "বাংলা অর্থ দেখুন", "search", "noun"], ["software", "বাংলা অর্থ দেখুন", "software", "noun"], ["video", "বাংলা অর্থ দেখুন", "video", "noun"], ["improve", "বাংলা অর্থ দেখুন", "improve", "noun"], ["increase", "বাংলা অর্থ দেখুন", "increase", "noun"], ["reduce", "বাংলা অর্থ দেখুন", "reduce", "noun"], ["prepare", "বাংলা অর্থ দেখুন", "prepare", "noun"], ["protect", "বাংলা অর্থ দেখুন", "protect", "noun"], ["provide", "বাংলা অর্থ দেখুন", "provide", "noun"], ["receive", "বাংলা অর্থ দেখুন", "receive", "noun"], ["return", "বাংলা অর্থ দেখুন", "return", "noun"], ["save", "বাংলা অর্থ দেখুন", "save", "noun"], ["share", "বাংলা অর্থ দেখুন", "share", "noun"], ["solve", "বাংলা অর্থ দেখুন", "solve", "noun"], ["support", "বাংলা অর্থ দেখুন", "support", "noun"], ["touch", "বাংলা অর্থ দেখুন", "touch", "noun"], ["wear", "বাংলা অর্থ দেখুন", "wear", "noun"], ["wish", "বাংলা অর্থ দেখুন", "wish", "noun"], ["wonder", "বাংলা অর্থ দেখুন", "wonder", "noun"], ["communication", "বাংলা অর্থ দেখুন", "communication", "noun"], ["communicate", "বাংলা অর্থ দেখুন", "communicate", "noun"], ["competition", "বাংলা অর্থ দেখুন", "competition", "noun"], ["conversation", "বাংলা অর্থ দেখুন", "conversation", "noun"], ["creative", "বাংলা অর্থ দেখুন", "creative", "noun"], ["daily", "বাংলা অর্থ দেখুন", "daily", "noun"], ["danger", "বাংলা অর্থ দেখুন", "danger", "noun"], ["discussion", "বাংলা অর্থ দেখুন", "discussion", "noun"], ["energy", "বাংলা অর্থ দেখুন", "energy", "noun"], ["environment", "বাংলা অর্থ দেখুন", "environment", "noun"], ["event", "বাংলা অর্থ দেখুন", "event", "noun"], ["failure", "বাংলা অর্থ দেখুন", "failure", "noun"], ["family", "বাংলা অর্থ দেখুন", "family", "noun"], ["freedom", "বাংলা অর্থ দেখুন", "freedom", "noun"], ["life", "বাংলা অর্থ দেখুন", "life", "noun"], ["memory", "বাংলা অর্থ দেখুন", "memory", "noun"], ["moment", "বাংলা অর্থ দেখুন", "moment", "noun"], ["nature", "বাংলা অর্থ দেখুন", "nature", "noun"], ["peace", "বাংলা অর্থ দেখুন", "peace", "noun"], ["power", "বাংলা অর্থ দেখুন", "power", "noun"], ["purpose", "বাংলা অর্থ দেখুন", "purpose", "noun"], ["respect", "বাংলা অর্থ দেখুন", "respect", "noun"], ["responsibility", "বাংলা অর্থ দেখুন", "responsibility", "noun"], ["time", "বাংলা অর্থ দেখুন", "time", "noun"], ["truth", "বাংলা অর্থ দেখুন", "truth", "noun"], ["value", "বাংলা অর্থ দেখুন", "value", "noun"], ["voice", "বাংলা অর্থ দেখুন", "voice", "noun"], ["world", "বাংলা অর্থ দেখুন", "world", "noun"], ["honesty", "বাংলা অর্থ দেখুন", "honesty", "noun"], ["patience", "বাংলা অর্থ দেখুন", "patience", "noun"], ["progress", "বাংলা অর্থ দেখুন", "progress", "noun"], ["pronunciation", "বাংলা অর্থ দেখুন", "pronunciation", "noun"], ["reading", "বাংলা অর্থ দেখুন", "reading", "noun"], ["relationship", "বাংলা অর্থ দেখুন", "relationship", "noun"], ["speaking", "বাংলা অর্থ দেখুন", "speaking", "noun"], ["strength", "বাংলা অর্থ দেখুন", "strength", "noun"], ["training", "বাংলা অর্থ দেখুন", "training", "noun"], ["understanding", "বাংলা অর্থ দেখুন", "understanding", "noun"], ["writing", "বাংলা অর্থ দেখুন", "writing", "noun"], ["basic", "বাংলা অর্থ দেখুন", "basic", "noun"], ["advanced", "বাংলা অর্থ দেখুন", "advanced", "noun"], ["correct", "বাংলা অর্থ দেখুন", "correct", "noun"], ["wrong", "বাংলা অর্থ দেখুন", "wrong", "noun"], ["common", "বাংলা অর্থ দেখুন", "common", "noun"], ["special", "বাংলা অর্থ দেখুন", "special", "noun"], ["necessary", "বাংলা অর্থ দেখুন", "necessary", "noun"], ["available", "বাংলা অর্থ দেখুন", "available", "noun"], ["effective", "বাংলা অর্থ দেখুন", "effective", "noun"], ["personal", "বাংলা অর্থ দেখুন", "personal", "noun"], ["general", "বাংলা অর্থ দেখুন", "general", "noun"], ["local", "বাংলা অর্থ দেখুন", "local", "noun"], ["national", "বাংলা অর্থ দেখুন", "national", "noun"], ["international", "বাংলা অর্থ দেখুন", "international", "noun"], ["real", "বাংলা অর্থ দেখুন", "real", "noun"], ["true", "বাংলা অর্থ দেখুন", "true", "noun"], ["false", "বাংলা অর্থ দেখুন", "false", "noun"], ["early", "বাংলা অর্থ দেখুন", "early", "noun"], ["late", "বাংলা অর্থ দেখুন", "late", "noun"], ["today", "বাংলা অর্থ দেখুন", "today", "noun"], ["tomorrow", "বাংলা অর্থ দেখুন", "tomorrow", "noun"], ["yesterday", "বাংলা অর্থ দেখুন", "yesterday", "noun"], ["here", "বাংলা অর্থ দেখুন", "here", "noun"], ["there", "বাংলা অর্থ দেখুন", "there", "noun"], ["now", "বাংলা অর্থ দেখুন", "now", "noun"], ["then", "বাংলা অর্থ দেখুন", "then", "noun"], ["soon", "বাংলা অর্থ দেখুন", "soon", "noun"], ["perhaps", "বাংলা অর্থ দেখুন", "perhaps", "noun"], ["also", "বাংলা অর্থ দেখুন", "also", "noun"], ["only", "বাংলা অর্থ দেখুন", "only", "noun"], ["first", "বাংলা অর্থ দেখুন", "first", "noun"], ["last", "বাংলা অর্থ দেখুন", "last", "noun"], ["next", "বাংলা অর্থ দেখুন", "next", "noun"], ["same", "বাংলা অর্থ দেখুন", "same", "noun"], ["another", "বাংলা অর্থ দেখুন", "another", "noun"], ["each", "বাংলা অর্থ দেখুন", "each", "noun"], ["every", "বাংলা অর্থ দেখুন", "every", "noun"], ["many", "বাংলা অর্থ দেখুন", "many", "noun"], ["much", "বাংলা অর্থ দেখুন", "much", "noun"], ["few", "বাংলা অর্থ দেখুন", "few", "noun"], ["little", "বাংলা অর্থ দেখুন", "little", "noun"], ["more", "বাংলা অর্থ দেখুন", "more", "noun"], ["less", "বাংলা অর্থ দেখুন", "less", "noun"], ["enough", "বাংলা অর্থ দেখুন", "enough", "noun"], ["whole", "বাংলা অর্থ দেখুন", "whole", "noun"], ["part", "বাংলা অর্থ দেখুন", "part", "noun"], ["number", "বাংলা অর্থ দেখুন", "number", "noun"], ["thing", "বাংলা অর্থ দেখুন", "thing", "noun"], ["way", "বাংলা অর্থ দেখুন", "way", "noun"], ["rule", "বাংলা অর্থ দেখুন", "rule", "noun"], ["plan", "বাংলা অর্থ দেখুন", "plan", "noun"], ["project", "বাংলা অর্থ দেখুন", "project", "noun"], ["test", "বাংলা অর্থ দেখুন", "test", "noun"], ["score", "বাংলা অর্থ দেখুন", "score", "noun"], ["level", "বাংলা অর্থ দেখুন", "level", "noun"], ["topic", "বাংলা অর্থ দেখুন", "topic", "noun"], ["meaning", "বাংলা অর্থ দেখুন", "meaning", "noun"], ["sound", "বাংলা অর্থ দেখুন", "sound", "noun"], ["accent", "বাংলা অর্থ দেখুন", "accent", "noun"], ["pronounce", "বাংলা অর্থ দেখুন", "pronounce", "noun"], ["repeat", "বাংলা অর্থ দেখুন", "repeat", "noun"], ["translate", "বাংলা অর্থ দেখুন", "translate", "noun"], ["compare", "বাংলা অর্থ দেখুন", "compare", "noun"], ["memorize", "বাংলা অর্থ দেখুন", "memorize", "noun"], ["spell", "বাংলা অর্থ দেখুন", "spell", "noun"], ["check", "বাংলা অর্থ দেখুন", "check", "noun"], ["review", "বাংলা অর্থ দেখুন", "review", "noun"], ["discuss", "বাংলা অর্থ দেখুন", "discuss", "noun"], ["join", "বাংলা অর্থ দেখুন", "join", "noun"], ["imagine", "বাংলা অর্থ দেখুন", "imagine", "noun"], ["schoolwork", "বাংলা অর্থ দেখুন", "schoolwork", "noun"], ["classmate", "বাংলা অর্থ দেখুন", "classmate", "noun"], ["cousin", "বাংলা অর্থ দেখুন", "cousin", "noun"], ["guest", "বাংলা অর্থ দেখুন", "guest", "noun"], ["neighbor", "বাংলা অর্থ দেখুন", "neighbor", "noun"], ["uncle", "বাংলা অর্থ দেখুন", "uncle", "noun"], ["wife", "বাংলা অর্থ দেখুন", "wife", "noun"], ["woman", "বাংলা অর্থ দেখুন", "woman", "noun"], ["man", "বাংলা অর্থ দেখুন", "man", "noun"], ["people", "বাংলা অর্থ দেখুন", "people", "noun"], ["person", "বাংলা অর্থ দেখুন", "person", "noun"], ["college", "বাংলা অর্থ দেখুন", "college", "noun"], ["course", "বাংলা অর্থ দেখুন", "course", "noun"], ["desk", "বাংলা অর্থ দেখুন", "desk", "noun"], ["dictionary", "বাংলা অর্থ দেখুন", "dictionary", "noun"], ["homework", "বাংলা অর্থ দেখুন", "homework", "noun"], ["mark", "বাংলা অর্থ দেখুন", "mark", "noun"], ["subject", "বাংলা অর্থ দেখুন", "subject", "noun"], ["chapter", "বাংলা অর্থ দেখুন", "chapter", "noun"], ["knowledge", "বাংলা অর্থ দেখুন", "knowledge", "noun"], ["cake", "বাংলা অর্থ দেখুন", "cake", "noun"], ["fresh", "বাংলা অর্থ দেখুন", "fresh", "noun"], ["meal", "বাংলা অর্থ দেখুন", "meal", "noun"], ["plant", "বাংলা অর্থ দেখুন", "plant", "noun"], ["sky", "বাংলা অর্থ দেখুন", "sky", "noun"], ["sun", "বাংলা অর্থ দেখুন", "sun", "noun"], ["moon", "বাংলা অর্থ দেখুন", "moon", "noun"], ["star", "বাংলা অর্থ দেখুন", "star", "noun"], ["rain", "বাংলা অর্থ দেখুন", "rain", "noun"], ["cloud", "বাংলা অর্থ দেখুন", "cloud", "noun"], ["wind", "বাংলা অর্থ দেখুন", "wind", "noun"], ["season", "বাংলা অর্থ দেখুন", "season", "noun"], ["spring", "বাংলা অর্থ দেখুন", "spring", "noun"], ["summer", "বাংলা অর্থ দেখুন", "summer", "noun"], ["autumn", "বাংলা অর্থ দেখুন", "autumn", "noun"], ["winter", "বাংলা অর্থ দেখুন", "winter", "noun"], ["morning", "বাংলা অর্থ দেখুন", "morning", "noun"], ["evening", "বাংলা অর্থ দেখুন", "evening", "noun"], ["night", "বাংলা অর্থ দেখুন", "night", "noun"], ["day", "বাংলা অর্থ দেখুন", "day", "noun"], ["week", "বাংলা অর্থ দেখুন", "week", "noun"], ["month", "বাংলা অর্থ দেখুন", "month", "noun"], ["year", "বাংলা অর্থ দেখুন", "year", "noun"], ["hour", "বাংলা অর্থ দেখুন", "hour", "noun"], ["minute", "বাংলা অর্থ দেখুন", "minute", "noun"], ["second", "বাংলা অর্থ দেখুন", "second", "noun"], ["money", "বাংলা অর্থ দেখুন", "money", "noun"], ["price", "বাংলা অর্থ দেখুন", "price", "noun"], ["shop", "বাংলা অর্থ দেখুন", "shop", "noun"], ["market", "বাংলা অর্থ দেখুন", "market", "noun"], ["store", "বাংলা অর্থ দেখুন", "store", "noun"], ["office", "বাংলা অর্থ দেখুন", "office", "noun"], ["job", "বাংলা অর্থ দেখুন", "job", "noun"], ["worker", "বাংলা অর্থ দেখুন", "worker", "noun"], ["doctor", "বাংলা অর্থ দেখুন", "doctor", "noun"], ["nurse", "বাংলা অর্থ দেখুন", "nurse", "noun"], ["engineer", "বাংলা অর্থ দেখুন", "engineer", "noun"], ["farmer", "বাংলা অর্থ দেখুন", "farmer", "noun"], ["artist", "বাংলা অর্থ দেখুন", "artist", "noun"], ["writer", "বাংলা অর্থ দেখুন", "writer", "noun"], ["driver", "বাংলা অর্থ দেখুন", "driver", "noun"], ["police", "বাংলা অর্থ দেখুন", "police", "noun"], ["music", "বাংলা অর্থ দেখুন", "music", "noun"], ["song", "বাংলা অর্থ দেখুন", "song", "noun"], ["movie", "বাংলা অর্থ দেখুন", "movie", "noun"], ["game", "বাংলা অর্থ দেখুন", "game", "noun"], ["sport", "বাংলা অর্থ দেখুন", "sport", "noun"], ["football", "বাংলা অর্থ দেখুন", "football", "noun"], ["cricket", "বাংলা অর্থ দেখুন", "cricket", "noun"], ["team", "বাংলা অর্থ দেখুন", "team", "noun"], ["player", "বাংলা অর্থ দেখুন", "player", "noun"], ["home", "বাংলা অর্থ দেখুন", "home", "noun"], ["room", "বাংলা অর্থ দেখুন", "room", "noun"], ["door", "বাংলা অর্থ দেখুন", "door", "noun"], ["window", "বাংলা অর্থ দেখুন", "window", "noun"], ["chair", "বাংলা অর্থ দেখুন", "chair", "noun"], ["table", "বাংলা অর্থ দেখুন", "table", "noun"], ["bed", "বাংলা অর্থ দেখুন", "bed", "noun"], ["kitchen", "বাংলা অর্থ দেখুন", "kitchen", "noun"], ["bathroom", "বাংলা অর্থ দেখুন", "bathroom", "noun"], ["bridge", "বাংলা অর্থ দেখুন", "bridge", "noun"], ["building", "বাংলা অর্থ দেখুন", "building", "noun"], ["town", "বাংলা অর্থ দেখুন", "town", "noun"], ["capital", "বাংলা অর্থ দেখুন", "capital", "noun"], ["community", "বাংলা অর্থ দেখুন", "community", "noun"], ["care", "বাংলা অর্থ দেখুন", "care", "noun"], ["love", "বাংলা অর্থ দেখুন", "love", "noun"], ["hope", "বাংলা অর্থ দেখুন", "hope", "noun"], ["dream", "বাংলা অর্থ দেখুন", "dream", "noun"], ["smile", "বাংলা অর্থ দেখুন", "smile", "noun"]];
function speak(t){if(!window.speechSynthesis)return;speechSynthesis.cancel();let u=new SpeechSynthesisUtterance(t);u.lang="en-US";u.rate=.82;speechSynthesis.speak(u)}
function page(id){document.querySelectorAll(".page").forEach(x=>x.classList.remove("active"));document.getElementById(id).classList.add("active");document.querySelectorAll("#menu button").forEach(b=>b.classList.toggle("active",b.dataset.page===id));scrollTo(0,0)}
document.querySelectorAll("#menu button").forEach(b=>b.onclick=()=>page(b.dataset.page));
$("start").onclick=()=>{$("intro").classList.add("hide");$("app").classList.add("on")};
const $=id=>document.getElementById(id);
const grammar=[
["Parts of Speech","Noun, Pronoun, Verb, Adjective, Adverb, Preposition, Conjunction ও Interjection।"],
["12 Tenses","Present, Past ও Future—Simple, Continuous, Perfect ও Perfect Continuous।"],
["Sentence","Assertive, Interrogative, Imperative, Optative ও Exclamatory sentence।"],
["WH Questions","Who, What, When, Where, Why, Which, Whose, Whom এবং How।"],
["Articles","A, An ও The-এর ব্যবহার।"],
["Subject–Verb Agreement","He plays. They play. She does her homework."],
["Voice","Active ও Passive voice-এর basic transformation।"],
["Narration","Direct Speech থেকে Indirect/Reported Speech।"],
["Phrase & Clause","Phrase ও Clause-এর পার্থক্য।"],
["Simple, Compound & Complex","তিন ধরনের sentence structure।"],
["Degree","Positive, Comparative ও Superlative।"],
["Modal Verbs","Can, Could, May, Might, Must, Should, Would।"],
["Conditionals","If-clause ও conditional sentence।"],
["Gerund & Infinitive","I enjoy reading. I want to learn."],
["Phrasal Verbs","give up, look after, find out, carry on।"],
["Synonyms & Antonyms","একই অর্থ ও বিপরীত অর্থের শব্দ।"],
["Right Form of Verb","Subject ও tense অনুযায়ী verb-এর সঠিক form।"],
["Prepositions","in, on, at, by, for, from, to ইত্যাদির ব্যবহার।"]
];
function renderGrammar(){$("grammarGrid").innerHTML=grammar.map((g,i)=>`<div class="card"><h3>${i+1}. ${g[0]}</h3><p>${g[1]}</p><button onclick="lesson(${i})">Open Lesson →</button></div>`).join("")}
function lesson(i){let g=grammar[i];$("grammarGrid").innerHTML=`<button class="back" onclick="renderGrammar()">← Back</button><div class="card"><h2>${g[0]}</h2><p>${g[1]}</p><div class="card"><b>Example:</b><p>${g[0]==="12 Tenses"?"I play. / I am playing. / I played. / I will play.":"Practice this topic with your own sentences."}</p></div></div>`}
function example(v){if(v[3]==="verb")return`I ${v[0]} every day.`;if(v[3]==="adjective")return`It is very ${v[0]}.`;if(v[3]==="adverb")return`He speaks ${v[0]}.`;return`This is an example of "${v[0]}".`}
function renderVocab(){let q=$("vsearch").value.toLowerCase(),p=$("pos").value,a=V.filter(v=>(!q||v[0].toLowerCase().includes(q)||v[1].includes(q))&&(p==="all"||v[3]===p));$("vocabGrid").innerHTML=a.map(v=>`<div class="word"><div class="wordTop"><div><div class="wordName">${v[0]}</div><div class="meaning">${v[1]}</div></div><button class="listen" onclick='speak(${JSON.stringify(v[0])})'>🔊</button></div><div class="pron">উচ্চারণ: <b>${v[2]}</b></div><span class="badge">${v[3]}</span><div class="small" style="margin-top:10px">Example: ${example(v)}</div></div>`).join("")}
const spoken=[["Greetings","Hello! How are you?"],["Introduction","My name is Shafi. I am a student."],["Daily Talk","What are you doing? I am studying English."],["Help","Could you help me, please?"],["Shopping","How much is this? I would like to buy this."],["Phone","May I speak to Rahim? I will call you back."],["Expressions","Excuse me. Thank you. You're welcome."],["Confidence","I can speak English. I am improving every day."]];
const writing=[["Paragraph","Introduction → Main ideas → Examples → Conclusion."],["Application","Date → To → Subject → Salutation → Body → Closing → Name/Class."],["Email","To → Subject → Greeting → Message → Closing."],["Essay","Introduction → Body paragraphs → Supporting ideas → Conclusion."],["Story","Beginning → Problem → Events → Solution → Ending."],["Translation","Subject → Verb → Object চিনে English word order-এ sentence বানান."]];
function renderSpoken(){$("spokenGrid").innerHTML=spoken.map(x=>`<div class="card"><h3>${x[0]}</h3><p>${x[1]}</p><button onclick='speak(${JSON.stringify(x[1])})'>🔊 Listen</button></div>`).join("")}
function renderWriting(){$("writingGrid").innerHTML=writing.map(x=>`<div class="card"><h3>${x[0]}</h3><p>${x[1]}</p></div>`).join("")}
const Q=[["He ___ to school every day.","goes",["go","goes","going","gone"]],["I ___ a student.","am",["is","are","am","be"]],["She is ___ an apple.","eating",["eat","eats","eating","ate"]],["They ___ football yesterday.","played",["play","played","playing","plays"]],["Beautiful is a/an?","adjective",["noun","verb","adjective","adverb"]],["The book is ___ the table.","on",["at","on","by","to"]],["You ___ obey your parents.","should",["should","couldn't","wouldn't","mightn't"]]];
let qi=0,score=0,answered=false;
function quiz(){let q=Q[qi];$("quizBox").innerHTML=`<div class="small">Question ${qi+1}/${Q.length}</div><h2>${q[0]}</h2>${q[2].map(o=>`<button class="option" data-x="${o}">${o}</button>`).join("")}<div id="fb"></div>`;document.querySelectorAll(".option").forEach(b=>b.onclick=()=>answer(b,q[1]))}
function answer(b,c){if(answered)return;answered=true;document.querySelectorAll(".option").forEach(x=>{if(x.dataset.x===c)x.classList.add("correct")});if(b.dataset.x===c){score++;$("fb").innerHTML='<p style="color:#34d399;font-weight:bold">Correct! 🎉</p>'}else{b.classList.add("wrong");$("fb").innerHTML=`<p style="color:#fb7185">Correct answer: <b>${c}</b></p>`}setTimeout(()=>{qi++;answered=false;if(qi<Q.length)quiz();else{$("quizBox").innerHTML=`<div class="score">Score: ${score}/${Q.length}</div><p>Keep practicing and improve every day! 🚀</p><button class="primary" onclick="qi=0;score=0;quiz()">Try Again</button>`}},850)}
$("search").oninput=e=>{if(e.target.value.trim()){page("vocab");$("vsearch").value=e.target.value;renderVocab()}}
$("vsearch").oninput=renderVocab;$("pos").onchange=renderVocab;
renderGrammar();renderVocab();renderSpoken();renderWriting();quiz();

/* =========================================================
   EXTENDED LEARNING LIBRARY
   This section contains a large lesson bank for future UI use.
========================================================= */
const extendedLearningLibrary = [
  // Lesson 1
  {
    id: 1,
    topic: "Noun",
    title: "Noun Practice 1",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Noun lesson 1.",
    level: "Beginner"
  },
  // Lesson 2
  {
    id: 2,
    topic: "Pronoun",
    title: "Pronoun Practice 2",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Pronoun lesson 2.",
    level: "Intermediate"
  },
  // Lesson 3
  {
    id: 3,
    topic: "Verb",
    title: "Verb Practice 3",
    description: "Example: I practice English every day.",
    example: "I am learning Verb lesson 3.",
    level: "Advanced"
  },
  // Lesson 4
  {
    id: 4,
    topic: "Adjective",
    title: "Adjective Practice 4",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Adjective lesson 4.",
    level: "Beginner"
  },
  // Lesson 5
  {
    id: 5,
    topic: "Adverb",
    title: "Adverb Practice 5",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Adverb lesson 5.",
    level: "Intermediate"
  },
  // Lesson 6
  {
    id: 6,
    topic: "Preposition",
    title: "Preposition Practice 6",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Preposition lesson 6.",
    level: "Advanced"
  },
  // Lesson 7
  {
    id: 7,
    topic: "Conjunction",
    title: "Conjunction Practice 7",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Conjunction lesson 7.",
    level: "Beginner"
  },
  // Lesson 8
  {
    id: 8,
    topic: "Interjection",
    title: "Interjection Practice 8",
    description: "Example: I practice English every day.",
    example: "I am learning Interjection lesson 8.",
    level: "Intermediate"
  },
  // Lesson 9
  {
    id: 9,
    topic: "Present Simple",
    title: "Present Simple Practice 9",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Present Simple lesson 9.",
    level: "Advanced"
  },
  // Lesson 10
  {
    id: 10,
    topic: "Present Continuous",
    title: "Present Continuous Practice 10",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Present Continuous lesson 10.",
    level: "Beginner"
  },
  // Lesson 11
  {
    id: 11,
    topic: "Present Perfect",
    title: "Present Perfect Practice 11",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Present Perfect lesson 11.",
    level: "Intermediate"
  },
  // Lesson 12
  {
    id: 12,
    topic: "Present Perfect Continuous",
    title: "Present Perfect Continuous Practice 12",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Present Perfect Continuous lesson 12.",
    level: "Advanced"
  },
  // Lesson 13
  {
    id: 13,
    topic: "Past Simple",
    title: "Past Simple Practice 13",
    description: "Example: I practice English every day.",
    example: "I am learning Past Simple lesson 13.",
    level: "Beginner"
  },
  // Lesson 14
  {
    id: 14,
    topic: "Past Continuous",
    title: "Past Continuous Practice 14",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Past Continuous lesson 14.",
    level: "Intermediate"
  },
  // Lesson 15
  {
    id: 15,
    topic: "Past Perfect",
    title: "Past Perfect Practice 15",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Past Perfect lesson 15.",
    level: "Advanced"
  },
  // Lesson 16
  {
    id: 16,
    topic: "Past Perfect Continuous",
    title: "Past Perfect Continuous Practice 16",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Past Perfect Continuous lesson 16.",
    level: "Beginner"
  },
  // Lesson 17
  {
    id: 17,
    topic: "Future Simple",
    title: "Future Simple Practice 17",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Future Simple lesson 17.",
    level: "Intermediate"
  },
  // Lesson 18
  {
    id: 18,
    topic: "Future Continuous",
    title: "Future Continuous Practice 18",
    description: "Example: I practice English every day.",
    example: "I am learning Future Continuous lesson 18.",
    level: "Advanced"
  },
  // Lesson 19
  {
    id: 19,
    topic: "Future Perfect",
    title: "Future Perfect Practice 19",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Future Perfect lesson 19.",
    level: "Beginner"
  },
  // Lesson 20
  {
    id: 20,
    topic: "Future Perfect Continuous",
    title: "Future Perfect Continuous Practice 20",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Future Perfect Continuous lesson 20.",
    level: "Intermediate"
  },
  // Lesson 21
  {
    id: 21,
    topic: "Article",
    title: "Article Practice 21",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Article lesson 21.",
    level: "Advanced"
  },
  // Lesson 22
  {
    id: 22,
    topic: "Voice",
    title: "Voice Practice 22",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Voice lesson 22.",
    level: "Beginner"
  },
  // Lesson 23
  {
    id: 23,
    topic: "Narration",
    title: "Narration Practice 23",
    description: "Example: I practice English every day.",
    example: "I am learning Narration lesson 23.",
    level: "Intermediate"
  },
  // Lesson 24
  {
    id: 24,
    topic: "Phrase",
    title: "Phrase Practice 24",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Phrase lesson 24.",
    level: "Advanced"
  },
  // Lesson 25
  {
    id: 25,
    topic: "Clause",
    title: "Clause Practice 25",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Clause lesson 25.",
    level: "Beginner"
  },
  // Lesson 26
  {
    id: 26,
    topic: "Sentence",
    title: "Sentence Practice 26",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Sentence lesson 26.",
    level: "Intermediate"
  },
  // Lesson 27
  {
    id: 27,
    topic: "Question",
    title: "Question Practice 27",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Question lesson 27.",
    level: "Advanced"
  },
  // Lesson 28
  {
    id: 28,
    topic: "Modal Verb",
    title: "Modal Verb Practice 28",
    description: "Example: I practice English every day.",
    example: "I am learning Modal Verb lesson 28.",
    level: "Beginner"
  },
  // Lesson 29
  {
    id: 29,
    topic: "Conditional",
    title: "Conditional Practice 29",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Conditional lesson 29.",
    level: "Intermediate"
  },
  // Lesson 30
  {
    id: 30,
    topic: "Subject Verb Agreement",
    title: "Subject Verb Agreement Practice 30",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Subject Verb Agreement lesson 30.",
    level: "Advanced"
  },
  // Lesson 31
  {
    id: 31,
    topic: "Degree",
    title: "Degree Practice 31",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Degree lesson 31.",
    level: "Beginner"
  },
  // Lesson 32
  {
    id: 32,
    topic: "Gerund",
    title: "Gerund Practice 32",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Gerund lesson 32.",
    level: "Intermediate"
  },
  // Lesson 33
  {
    id: 33,
    topic: "Infinitive",
    title: "Infinitive Practice 33",
    description: "Example: I practice English every day.",
    example: "I am learning Infinitive lesson 33.",
    level: "Advanced"
  },
  // Lesson 34
  {
    id: 34,
    topic: "Phrasal Verb",
    title: "Phrasal Verb Practice 34",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Phrasal Verb lesson 34.",
    level: "Beginner"
  },
  // Lesson 35
  {
    id: 35,
    topic: "Noun",
    title: "Noun Practice 35",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Noun lesson 35.",
    level: "Intermediate"
  },
  // Lesson 36
  {
    id: 36,
    topic: "Pronoun",
    title: "Pronoun Practice 36",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Pronoun lesson 36.",
    level: "Advanced"
  },
  // Lesson 37
  {
    id: 37,
    topic: "Verb",
    title: "Verb Practice 37",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Verb lesson 37.",
    level: "Beginner"
  },
  // Lesson 38
  {
    id: 38,
    topic: "Adjective",
    title: "Adjective Practice 38",
    description: "Example: I practice English every day.",
    example: "I am learning Adjective lesson 38.",
    level: "Intermediate"
  },
  // Lesson 39
  {
    id: 39,
    topic: "Adverb",
    title: "Adverb Practice 39",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Adverb lesson 39.",
    level: "Advanced"
  },
  // Lesson 40
  {
    id: 40,
    topic: "Preposition",
    title: "Preposition Practice 40",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Preposition lesson 40.",
    level: "Beginner"
  },
  // Lesson 41
  {
    id: 41,
    topic: "Conjunction",
    title: "Conjunction Practice 41",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Conjunction lesson 41.",
    level: "Intermediate"
  },
  // Lesson 42
  {
    id: 42,
    topic: "Interjection",
    title: "Interjection Practice 42",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Interjection lesson 42.",
    level: "Advanced"
  },
  // Lesson 43
  {
    id: 43,
    topic: "Present Simple",
    title: "Present Simple Practice 43",
    description: "Example: I practice English every day.",
    example: "I am learning Present Simple lesson 43.",
    level: "Beginner"
  },
  // Lesson 44
  {
    id: 44,
    topic: "Present Continuous",
    title: "Present Continuous Practice 44",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Present Continuous lesson 44.",
    level: "Intermediate"
  },
  // Lesson 45
  {
    id: 45,
    topic: "Present Perfect",
    title: "Present Perfect Practice 45",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Present Perfect lesson 45.",
    level: "Advanced"
  },
  // Lesson 46
  {
    id: 46,
    topic: "Present Perfect Continuous",
    title: "Present Perfect Continuous Practice 46",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Present Perfect Continuous lesson 46.",
    level: "Beginner"
  },
  // Lesson 47
  {
    id: 47,
    topic: "Past Simple",
    title: "Past Simple Practice 47",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Past Simple lesson 47.",
    level: "Intermediate"
  },
  // Lesson 48
  {
    id: 48,
    topic: "Past Continuous",
    title: "Past Continuous Practice 48",
    description: "Example: I practice English every day.",
    example: "I am learning Past Continuous lesson 48.",
    level: "Advanced"
  },
  // Lesson 49
  {
    id: 49,
    topic: "Past Perfect",
    title: "Past Perfect Practice 49",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Past Perfect lesson 49.",
    level: "Beginner"
  },
  // Lesson 50
  {
    id: 50,
    topic: "Past Perfect Continuous",
    title: "Past Perfect Continuous Practice 50",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Past Perfect Continuous lesson 50.",
    level: "Intermediate"
  },
  // Lesson 51
  {
    id: 51,
    topic: "Future Simple",
    title: "Future Simple Practice 51",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Future Simple lesson 51.",
    level: "Advanced"
  },
  // Lesson 52
  {
    id: 52,
    topic: "Future Continuous",
    title: "Future Continuous Practice 52",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Future Continuous lesson 52.",
    level: "Beginner"
  },
  // Lesson 53
  {
    id: 53,
    topic: "Future Perfect",
    title: "Future Perfect Practice 53",
    description: "Example: I practice English every day.",
    example: "I am learning Future Perfect lesson 53.",
    level: "Intermediate"
  },
  // Lesson 54
  {
    id: 54,
    topic: "Future Perfect Continuous",
    title: "Future Perfect Continuous Practice 54",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Future Perfect Continuous lesson 54.",
    level: "Advanced"
  },
  // Lesson 55
  {
    id: 55,
    topic: "Article",
    title: "Article Practice 55",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Article lesson 55.",
    level: "Beginner"
  },
  // Lesson 56
  {
    id: 56,
    topic: "Voice",
    title: "Voice Practice 56",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Voice lesson 56.",
    level: "Intermediate"
  },
  // Lesson 57
  {
    id: 57,
    topic: "Narration",
    title: "Narration Practice 57",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Narration lesson 57.",
    level: "Advanced"
  },
  // Lesson 58
  {
    id: 58,
    topic: "Phrase",
    title: "Phrase Practice 58",
    description: "Example: I practice English every day.",
    example: "I am learning Phrase lesson 58.",
    level: "Beginner"
  },
  // Lesson 59
  {
    id: 59,
    topic: "Clause",
    title: "Clause Practice 59",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Clause lesson 59.",
    level: "Intermediate"
  },
  // Lesson 60
  {
    id: 60,
    topic: "Sentence",
    title: "Sentence Practice 60",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Sentence lesson 60.",
    level: "Advanced"
  },
  // Lesson 61
  {
    id: 61,
    topic: "Question",
    title: "Question Practice 61",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Question lesson 61.",
    level: "Beginner"
  },
  // Lesson 62
  {
    id: 62,
    topic: "Modal Verb",
    title: "Modal Verb Practice 62",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Modal Verb lesson 62.",
    level: "Intermediate"
  },
  // Lesson 63
  {
    id: 63,
    topic: "Conditional",
    title: "Conditional Practice 63",
    description: "Example: I practice English every day.",
    example: "I am learning Conditional lesson 63.",
    level: "Advanced"
  },
  // Lesson 64
  {
    id: 64,
    topic: "Subject Verb Agreement",
    title: "Subject Verb Agreement Practice 64",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Subject Verb Agreement lesson 64.",
    level: "Beginner"
  },
  // Lesson 65
  {
    id: 65,
    topic: "Degree",
    title: "Degree Practice 65",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Degree lesson 65.",
    level: "Intermediate"
  },
  // Lesson 66
  {
    id: 66,
    topic: "Gerund",
    title: "Gerund Practice 66",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Gerund lesson 66.",
    level: "Advanced"
  },
  // Lesson 67
  {
    id: 67,
    topic: "Infinitive",
    title: "Infinitive Practice 67",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Infinitive lesson 67.",
    level: "Beginner"
  },
  // Lesson 68
  {
    id: 68,
    topic: "Phrasal Verb",
    title: "Phrasal Verb Practice 68",
    description: "Example: I practice English every day.",
    example: "I am learning Phrasal Verb lesson 68.",
    level: "Intermediate"
  },
  // Lesson 69
  {
    id: 69,
    topic: "Noun",
    title: "Noun Practice 69",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Noun lesson 69.",
    level: "Advanced"
  },
  // Lesson 70
  {
    id: 70,
    topic: "Pronoun",
    title: "Pronoun Practice 70",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Pronoun lesson 70.",
    level: "Beginner"
  },
  // Lesson 71
  {
    id: 71,
    topic: "Verb",
    title: "Verb Practice 71",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Verb lesson 71.",
    level: "Intermediate"
  },
  // Lesson 72
  {
    id: 72,
    topic: "Adjective",
    title: "Adjective Practice 72",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Adjective lesson 72.",
    level: "Advanced"
  },
  // Lesson 73
  {
    id: 73,
    topic: "Adverb",
    title: "Adverb Practice 73",
    description: "Example: I practice English every day.",
    example: "I am learning Adverb lesson 73.",
    level: "Beginner"
  },
  // Lesson 74
  {
    id: 74,
    topic: "Preposition",
    title: "Preposition Practice 74",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Preposition lesson 74.",
    level: "Intermediate"
  },
  // Lesson 75
  {
    id: 75,
    topic: "Conjunction",
    title: "Conjunction Practice 75",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Conjunction lesson 75.",
    level: "Advanced"
  },
  // Lesson 76
  {
    id: 76,
    topic: "Interjection",
    title: "Interjection Practice 76",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Interjection lesson 76.",
    level: "Beginner"
  },
  // Lesson 77
  {
    id: 77,
    topic: "Present Simple",
    title: "Present Simple Practice 77",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Present Simple lesson 77.",
    level: "Intermediate"
  },
  // Lesson 78
  {
    id: 78,
    topic: "Present Continuous",
    title: "Present Continuous Practice 78",
    description: "Example: I practice English every day.",
    example: "I am learning Present Continuous lesson 78.",
    level: "Advanced"
  },
  // Lesson 79
  {
    id: 79,
    topic: "Present Perfect",
    title: "Present Perfect Practice 79",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Present Perfect lesson 79.",
    level: "Beginner"
  },
  // Lesson 80
  {
    id: 80,
    topic: "Present Perfect Continuous",
    title: "Present Perfect Continuous Practice 80",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Present Perfect Continuous lesson 80.",
    level: "Intermediate"
  },
  // Lesson 81
  {
    id: 81,
    topic: "Past Simple",
    title: "Past Simple Practice 81",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Past Simple lesson 81.",
    level: "Advanced"
  },
  // Lesson 82
  {
    id: 82,
    topic: "Past Continuous",
    title: "Past Continuous Practice 82",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Past Continuous lesson 82.",
    level: "Beginner"
  },
  // Lesson 83
  {
    id: 83,
    topic: "Past Perfect",
    title: "Past Perfect Practice 83",
    description: "Example: I practice English every day.",
    example: "I am learning Past Perfect lesson 83.",
    level: "Intermediate"
  },
  // Lesson 84
  {
    id: 84,
    topic: "Past Perfect Continuous",
    title: "Past Perfect Continuous Practice 84",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Past Perfect Continuous lesson 84.",
    level: "Advanced"
  },
  // Lesson 85
  {
    id: 85,
    topic: "Future Simple",
    title: "Future Simple Practice 85",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Future Simple lesson 85.",
    level: "Beginner"
  },
  // Lesson 86
  {
    id: 86,
    topic: "Future Continuous",
    title: "Future Continuous Practice 86",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Future Continuous lesson 86.",
    level: "Intermediate"
  },
  // Lesson 87
  {
    id: 87,
    topic: "Future Perfect",
    title: "Future Perfect Practice 87",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Future Perfect lesson 87.",
    level: "Advanced"
  },
  // Lesson 88
  {
    id: 88,
    topic: "Future Perfect Continuous",
    title: "Future Perfect Continuous Practice 88",
    description: "Example: I practice English every day.",
    example: "I am learning Future Perfect Continuous lesson 88.",
    level: "Beginner"
  },
  // Lesson 89
  {
    id: 89,
    topic: "Article",
    title: "Article Practice 89",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Article lesson 89.",
    level: "Intermediate"
  },
  // Lesson 90
  {
    id: 90,
    topic: "Voice",
    title: "Voice Practice 90",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Voice lesson 90.",
    level: "Advanced"
  },
  // Lesson 91
  {
    id: 91,
    topic: "Narration",
    title: "Narration Practice 91",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Narration lesson 91.",
    level: "Beginner"
  },
  // Lesson 92
  {
    id: 92,
    topic: "Phrase",
    title: "Phrase Practice 92",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Phrase lesson 92.",
    level: "Intermediate"
  },
  // Lesson 93
  {
    id: 93,
    topic: "Clause",
    title: "Clause Practice 93",
    description: "Example: I practice English every day.",
    example: "I am learning Clause lesson 93.",
    level: "Advanced"
  },
  // Lesson 94
  {
    id: 94,
    topic: "Sentence",
    title: "Sentence Practice 94",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Sentence lesson 94.",
    level: "Beginner"
  },
  // Lesson 95
  {
    id: 95,
    topic: "Question",
    title: "Question Practice 95",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Question lesson 95.",
    level: "Intermediate"
  },
  // Lesson 96
  {
    id: 96,
    topic: "Modal Verb",
    title: "Modal Verb Practice 96",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Modal Verb lesson 96.",
    level: "Advanced"
  },
  // Lesson 97
  {
    id: 97,
    topic: "Conditional",
    title: "Conditional Practice 97",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Conditional lesson 97.",
    level: "Beginner"
  },
  // Lesson 98
  {
    id: 98,
    topic: "Subject Verb Agreement",
    title: "Subject Verb Agreement Practice 98",
    description: "Example: I practice English every day.",
    example: "I am learning Subject Verb Agreement lesson 98.",
    level: "Intermediate"
  },
  // Lesson 99
  {
    id: 99,
    topic: "Degree",
    title: "Degree Practice 99",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Degree lesson 99.",
    level: "Advanced"
  },
  // Lesson 100
  {
    id: 100,
    topic: "Gerund",
    title: "Gerund Practice 100",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Gerund lesson 100.",
    level: "Beginner"
  },
  // Lesson 101
  {
    id: 101,
    topic: "Infinitive",
    title: "Infinitive Practice 101",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Infinitive lesson 101.",
    level: "Intermediate"
  },
  // Lesson 102
  {
    id: 102,
    topic: "Phrasal Verb",
    title: "Phrasal Verb Practice 102",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Phrasal Verb lesson 102.",
    level: "Advanced"
  },
  // Lesson 103
  {
    id: 103,
    topic: "Noun",
    title: "Noun Practice 103",
    description: "Example: I practice English every day.",
    example: "I am learning Noun lesson 103.",
    level: "Beginner"
  },
  // Lesson 104
  {
    id: 104,
    topic: "Pronoun",
    title: "Pronoun Practice 104",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Pronoun lesson 104.",
    level: "Intermediate"
  },
  // Lesson 105
  {
    id: 105,
    topic: "Verb",
    title: "Verb Practice 105",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Verb lesson 105.",
    level: "Advanced"
  },
  // Lesson 106
  {
    id: 106,
    topic: "Adjective",
    title: "Adjective Practice 106",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Adjective lesson 106.",
    level: "Beginner"
  },
  // Lesson 107
  {
    id: 107,
    topic: "Adverb",
    title: "Adverb Practice 107",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Adverb lesson 107.",
    level: "Intermediate"
  },
  // Lesson 108
  {
    id: 108,
    topic: "Preposition",
    title: "Preposition Practice 108",
    description: "Example: I practice English every day.",
    example: "I am learning Preposition lesson 108.",
    level: "Advanced"
  },
  // Lesson 109
  {
    id: 109,
    topic: "Conjunction",
    title: "Conjunction Practice 109",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Conjunction lesson 109.",
    level: "Beginner"
  },
  // Lesson 110
  {
    id: 110,
    topic: "Interjection",
    title: "Interjection Practice 110",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Interjection lesson 110.",
    level: "Intermediate"
  },
  // Lesson 111
  {
    id: 111,
    topic: "Present Simple",
    title: "Present Simple Practice 111",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Present Simple lesson 111.",
    level: "Advanced"
  },
  // Lesson 112
  {
    id: 112,
    topic: "Present Continuous",
    title: "Present Continuous Practice 112",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Present Continuous lesson 112.",
    level: "Beginner"
  },
  // Lesson 113
  {
    id: 113,
    topic: "Present Perfect",
    title: "Present Perfect Practice 113",
    description: "Example: I practice English every day.",
    example: "I am learning Present Perfect lesson 113.",
    level: "Intermediate"
  },
  // Lesson 114
  {
    id: 114,
    topic: "Present Perfect Continuous",
    title: "Present Perfect Continuous Practice 114",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Present Perfect Continuous lesson 114.",
    level: "Advanced"
  },
  // Lesson 115
  {
    id: 115,
    topic: "Past Simple",
    title: "Past Simple Practice 115",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Past Simple lesson 115.",
    level: "Beginner"
  },
  // Lesson 116
  {
    id: 116,
    topic: "Past Continuous",
    title: "Past Continuous Practice 116",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Past Continuous lesson 116.",
    level: "Intermediate"
  },
  // Lesson 117
  {
    id: 117,
    topic: "Past Perfect",
    title: "Past Perfect Practice 117",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Past Perfect lesson 117.",
    level: "Advanced"
  },
  // Lesson 118
  {
    id: 118,
    topic: "Past Perfect Continuous",
    title: "Past Perfect Continuous Practice 118",
    description: "Example: I practice English every day.",
    example: "I am learning Past Perfect Continuous lesson 118.",
    level: "Beginner"
  },
  // Lesson 119
  {
    id: 119,
    topic: "Future Simple",
    title: "Future Simple Practice 119",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Future Simple lesson 119.",
    level: "Intermediate"
  },
  // Lesson 120
  {
    id: 120,
    topic: "Future Continuous",
    title: "Future Continuous Practice 120",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Future Continuous lesson 120.",
    level: "Advanced"
  },
  // Lesson 121
  {
    id: 121,
    topic: "Future Perfect",
    title: "Future Perfect Practice 121",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Future Perfect lesson 121.",
    level: "Beginner"
  },
  // Lesson 122
  {
    id: 122,
    topic: "Future Perfect Continuous",
    title: "Future Perfect Continuous Practice 122",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Future Perfect Continuous lesson 122.",
    level: "Intermediate"
  },
  // Lesson 123
  {
    id: 123,
    topic: "Article",
    title: "Article Practice 123",
    description: "Example: I practice English every day.",
    example: "I am learning Article lesson 123.",
    level: "Advanced"
  },
  // Lesson 124
  {
    id: 124,
    topic: "Voice",
    title: "Voice Practice 124",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Voice lesson 124.",
    level: "Beginner"
  },
  // Lesson 125
  {
    id: 125,
    topic: "Narration",
    title: "Narration Practice 125",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Narration lesson 125.",
    level: "Intermediate"
  },
  // Lesson 126
  {
    id: 126,
    topic: "Phrase",
    title: "Phrase Practice 126",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Phrase lesson 126.",
    level: "Advanced"
  },
  // Lesson 127
  {
    id: 127,
    topic: "Clause",
    title: "Clause Practice 127",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Clause lesson 127.",
    level: "Beginner"
  },
  // Lesson 128
  {
    id: 128,
    topic: "Sentence",
    title: "Sentence Practice 128",
    description: "Example: I practice English every day.",
    example: "I am learning Sentence lesson 128.",
    level: "Intermediate"
  },
  // Lesson 129
  {
    id: 129,
    topic: "Question",
    title: "Question Practice 129",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Question lesson 129.",
    level: "Advanced"
  },
  // Lesson 130
  {
    id: 130,
    topic: "Modal Verb",
    title: "Modal Verb Practice 130",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Modal Verb lesson 130.",
    level: "Beginner"
  },
  // Lesson 131
  {
    id: 131,
    topic: "Conditional",
    title: "Conditional Practice 131",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Conditional lesson 131.",
    level: "Intermediate"
  },
  // Lesson 132
  {
    id: 132,
    topic: "Subject Verb Agreement",
    title: "Subject Verb Agreement Practice 132",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Subject Verb Agreement lesson 132.",
    level: "Advanced"
  },
  // Lesson 133
  {
    id: 133,
    topic: "Degree",
    title: "Degree Practice 133",
    description: "Example: I practice English every day.",
    example: "I am learning Degree lesson 133.",
    level: "Beginner"
  },
  // Lesson 134
  {
    id: 134,
    topic: "Gerund",
    title: "Gerund Practice 134",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Gerund lesson 134.",
    level: "Intermediate"
  },
  // Lesson 135
  {
    id: 135,
    topic: "Infinitive",
    title: "Infinitive Practice 135",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Infinitive lesson 135.",
    level: "Advanced"
  },
  // Lesson 136
  {
    id: 136,
    topic: "Phrasal Verb",
    title: "Phrasal Verb Practice 136",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Phrasal Verb lesson 136.",
    level: "Beginner"
  },
  // Lesson 137
  {
    id: 137,
    topic: "Noun",
    title: "Noun Practice 137",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Noun lesson 137.",
    level: "Intermediate"
  },
  // Lesson 138
  {
    id: 138,
    topic: "Pronoun",
    title: "Pronoun Practice 138",
    description: "Example: I practice English every day.",
    example: "I am learning Pronoun lesson 138.",
    level: "Advanced"
  },
  // Lesson 139
  {
    id: 139,
    topic: "Verb",
    title: "Verb Practice 139",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Verb lesson 139.",
    level: "Beginner"
  },
  // Lesson 140
  {
    id: 140,
    topic: "Adjective",
    title: "Adjective Practice 140",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Adjective lesson 140.",
    level: "Intermediate"
  },
  // Lesson 141
  {
    id: 141,
    topic: "Adverb",
    title: "Adverb Practice 141",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Adverb lesson 141.",
    level: "Advanced"
  },
  // Lesson 142
  {
    id: 142,
    topic: "Preposition",
    title: "Preposition Practice 142",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Preposition lesson 142.",
    level: "Beginner"
  },
  // Lesson 143
  {
    id: 143,
    topic: "Conjunction",
    title: "Conjunction Practice 143",
    description: "Example: I practice English every day.",
    example: "I am learning Conjunction lesson 143.",
    level: "Intermediate"
  },
  // Lesson 144
  {
    id: 144,
    topic: "Interjection",
    title: "Interjection Practice 144",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Interjection lesson 144.",
    level: "Advanced"
  },
  // Lesson 145
  {
    id: 145,
    topic: "Present Simple",
    title: "Present Simple Practice 145",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Present Simple lesson 145.",
    level: "Beginner"
  },
  // Lesson 146
  {
    id: 146,
    topic: "Present Continuous",
    title: "Present Continuous Practice 146",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Present Continuous lesson 146.",
    level: "Intermediate"
  },
  // Lesson 147
  {
    id: 147,
    topic: "Present Perfect",
    title: "Present Perfect Practice 147",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Present Perfect lesson 147.",
    level: "Advanced"
  },
  // Lesson 148
  {
    id: 148,
    topic: "Present Perfect Continuous",
    title: "Present Perfect Continuous Practice 148",
    description: "Example: I practice English every day.",
    example: "I am learning Present Perfect Continuous lesson 148.",
    level: "Beginner"
  },
  // Lesson 149
  {
    id: 149,
    topic: "Past Simple",
    title: "Past Simple Practice 149",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Past Simple lesson 149.",
    level: "Intermediate"
  },
  // Lesson 150
  {
    id: 150,
    topic: "Past Continuous",
    title: "Past Continuous Practice 150",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Past Continuous lesson 150.",
    level: "Advanced"
  },
  // Lesson 151
  {
    id: 151,
    topic: "Past Perfect",
    title: "Past Perfect Practice 151",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Past Perfect lesson 151.",
    level: "Beginner"
  },
  // Lesson 152
  {
    id: 152,
    topic: "Past Perfect Continuous",
    title: "Past Perfect Continuous Practice 152",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Past Perfect Continuous lesson 152.",
    level: "Intermediate"
  },
  // Lesson 153
  {
    id: 153,
    topic: "Future Simple",
    title: "Future Simple Practice 153",
    description: "Example: I practice English every day.",
    example: "I am learning Future Simple lesson 153.",
    level: "Advanced"
  },
  // Lesson 154
  {
    id: 154,
    topic: "Future Continuous",
    title: "Future Continuous Practice 154",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Future Continuous lesson 154.",
    level: "Beginner"
  },
  // Lesson 155
  {
    id: 155,
    topic: "Future Perfect",
    title: "Future Perfect Practice 155",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Future Perfect lesson 155.",
    level: "Intermediate"
  },
  // Lesson 156
  {
    id: 156,
    topic: "Future Perfect Continuous",
    title: "Future Perfect Continuous Practice 156",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Future Perfect Continuous lesson 156.",
    level: "Advanced"
  },
  // Lesson 157
  {
    id: 157,
    topic: "Article",
    title: "Article Practice 157",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Article lesson 157.",
    level: "Beginner"
  },
  // Lesson 158
  {
    id: 158,
    topic: "Voice",
    title: "Voice Practice 158",
    description: "Example: I practice English every day.",
    example: "I am learning Voice lesson 158.",
    level: "Intermediate"
  },
  // Lesson 159
  {
    id: 159,
    topic: "Narration",
    title: "Narration Practice 159",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Narration lesson 159.",
    level: "Advanced"
  },
  // Lesson 160
  {
    id: 160,
    topic: "Phrase",
    title: "Phrase Practice 160",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Phrase lesson 160.",
    level: "Beginner"
  },
  // Lesson 161
  {
    id: 161,
    topic: "Clause",
    title: "Clause Practice 161",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Clause lesson 161.",
    level: "Intermediate"
  },
  // Lesson 162
  {
    id: 162,
    topic: "Sentence",
    title: "Sentence Practice 162",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Sentence lesson 162.",
    level: "Advanced"
  },
  // Lesson 163
  {
    id: 163,
    topic: "Question",
    title: "Question Practice 163",
    description: "Example: I practice English every day.",
    example: "I am learning Question lesson 163.",
    level: "Beginner"
  },
  // Lesson 164
  {
    id: 164,
    topic: "Modal Verb",
    title: "Modal Verb Practice 164",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Modal Verb lesson 164.",
    level: "Intermediate"
  },
  // Lesson 165
  {
    id: 165,
    topic: "Conditional",
    title: "Conditional Practice 165",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Conditional lesson 165.",
    level: "Advanced"
  },
  // Lesson 166
  {
    id: 166,
    topic: "Subject Verb Agreement",
    title: "Subject Verb Agreement Practice 166",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Subject Verb Agreement lesson 166.",
    level: "Beginner"
  },
  // Lesson 167
  {
    id: 167,
    topic: "Degree",
    title: "Degree Practice 167",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Degree lesson 167.",
    level: "Intermediate"
  },
  // Lesson 168
  {
    id: 168,
    topic: "Gerund",
    title: "Gerund Practice 168",
    description: "Example: I practice English every day.",
    example: "I am learning Gerund lesson 168.",
    level: "Advanced"
  },
  // Lesson 169
  {
    id: 169,
    topic: "Infinitive",
    title: "Infinitive Practice 169",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Infinitive lesson 169.",
    level: "Beginner"
  },
  // Lesson 170
  {
    id: 170,
    topic: "Phrasal Verb",
    title: "Phrasal Verb Practice 170",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Phrasal Verb lesson 170.",
    level: "Intermediate"
  },
  // Lesson 171
  {
    id: 171,
    topic: "Noun",
    title: "Noun Practice 171",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Noun lesson 171.",
    level: "Advanced"
  },
  // Lesson 172
  {
    id: 172,
    topic: "Pronoun",
    title: "Pronoun Practice 172",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Pronoun lesson 172.",
    level: "Beginner"
  },
  // Lesson 173
  {
    id: 173,
    topic: "Verb",
    title: "Verb Practice 173",
    description: "Example: I practice English every day.",
    example: "I am learning Verb lesson 173.",
    level: "Intermediate"
  },
  // Lesson 174
  {
    id: 174,
    topic: "Adjective",
    title: "Adjective Practice 174",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Adjective lesson 174.",
    level: "Advanced"
  },
  // Lesson 175
  {
    id: 175,
    topic: "Adverb",
    title: "Adverb Practice 175",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Adverb lesson 175.",
    level: "Beginner"
  },
  // Lesson 176
  {
    id: 176,
    topic: "Preposition",
    title: "Preposition Practice 176",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Preposition lesson 176.",
    level: "Intermediate"
  },
  // Lesson 177
  {
    id: 177,
    topic: "Conjunction",
    title: "Conjunction Practice 177",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Conjunction lesson 177.",
    level: "Advanced"
  },
  // Lesson 178
  {
    id: 178,
    topic: "Interjection",
    title: "Interjection Practice 178",
    description: "Example: I practice English every day.",
    example: "I am learning Interjection lesson 178.",
    level: "Beginner"
  },
  // Lesson 179
  {
    id: 179,
    topic: "Present Simple",
    title: "Present Simple Practice 179",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Present Simple lesson 179.",
    level: "Intermediate"
  },
  // Lesson 180
  {
    id: 180,
    topic: "Present Continuous",
    title: "Present Continuous Practice 180",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Present Continuous lesson 180.",
    level: "Advanced"
  },
  // Lesson 181
  {
    id: 181,
    topic: "Present Perfect",
    title: "Present Perfect Practice 181",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Present Perfect lesson 181.",
    level: "Beginner"
  },
  // Lesson 182
  {
    id: 182,
    topic: "Present Perfect Continuous",
    title: "Present Perfect Continuous Practice 182",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Present Perfect Continuous lesson 182.",
    level: "Intermediate"
  },
  // Lesson 183
  {
    id: 183,
    topic: "Past Simple",
    title: "Past Simple Practice 183",
    description: "Example: I practice English every day.",
    example: "I am learning Past Simple lesson 183.",
    level: "Advanced"
  },
  // Lesson 184
  {
    id: 184,
    topic: "Past Continuous",
    title: "Past Continuous Practice 184",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Past Continuous lesson 184.",
    level: "Beginner"
  },
  // Lesson 185
  {
    id: 185,
    topic: "Past Perfect",
    title: "Past Perfect Practice 185",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Past Perfect lesson 185.",
    level: "Intermediate"
  },
  // Lesson 186
  {
    id: 186,
    topic: "Past Perfect Continuous",
    title: "Past Perfect Continuous Practice 186",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Past Perfect Continuous lesson 186.",
    level: "Advanced"
  },
  // Lesson 187
  {
    id: 187,
    topic: "Future Simple",
    title: "Future Simple Practice 187",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Future Simple lesson 187.",
    level: "Beginner"
  },
  // Lesson 188
  {
    id: 188,
    topic: "Future Continuous",
    title: "Future Continuous Practice 188",
    description: "Example: I practice English every day.",
    example: "I am learning Future Continuous lesson 188.",
    level: "Intermediate"
  },
  // Lesson 189
  {
    id: 189,
    topic: "Future Perfect",
    title: "Future Perfect Practice 189",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Future Perfect lesson 189.",
    level: "Advanced"
  },
  // Lesson 190
  {
    id: 190,
    topic: "Future Perfect Continuous",
    title: "Future Perfect Continuous Practice 190",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Future Perfect Continuous lesson 190.",
    level: "Beginner"
  },
  // Lesson 191
  {
    id: 191,
    topic: "Article",
    title: "Article Practice 191",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Article lesson 191.",
    level: "Intermediate"
  },
  // Lesson 192
  {
    id: 192,
    topic: "Voice",
    title: "Voice Practice 192",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Voice lesson 192.",
    level: "Advanced"
  },
  // Lesson 193
  {
    id: 193,
    topic: "Narration",
    title: "Narration Practice 193",
    description: "Example: I practice English every day.",
    example: "I am learning Narration lesson 193.",
    level: "Beginner"
  },
  // Lesson 194
  {
    id: 194,
    topic: "Phrase",
    title: "Phrase Practice 194",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Phrase lesson 194.",
    level: "Intermediate"
  },
  // Lesson 195
  {
    id: 195,
    topic: "Clause",
    title: "Clause Practice 195",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Clause lesson 195.",
    level: "Advanced"
  },
  // Lesson 196
  {
    id: 196,
    topic: "Sentence",
    title: "Sentence Practice 196",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Sentence lesson 196.",
    level: "Beginner"
  },
  // Lesson 197
  {
    id: 197,
    topic: "Question",
    title: "Question Practice 197",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Question lesson 197.",
    level: "Intermediate"
  },
  // Lesson 198
  {
    id: 198,
    topic: "Modal Verb",
    title: "Modal Verb Practice 198",
    description: "Example: I practice English every day.",
    example: "I am learning Modal Verb lesson 198.",
    level: "Advanced"
  },
  // Lesson 199
  {
    id: 199,
    topic: "Conditional",
    title: "Conditional Practice 199",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Conditional lesson 199.",
    level: "Beginner"
  },
  // Lesson 200
  {
    id: 200,
    topic: "Subject Verb Agreement",
    title: "Subject Verb Agreement Practice 200",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Subject Verb Agreement lesson 200.",
    level: "Intermediate"
  },
  // Lesson 201
  {
    id: 201,
    topic: "Degree",
    title: "Degree Practice 201",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Degree lesson 201.",
    level: "Advanced"
  },
  // Lesson 202
  {
    id: 202,
    topic: "Gerund",
    title: "Gerund Practice 202",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Gerund lesson 202.",
    level: "Beginner"
  },
  // Lesson 203
  {
    id: 203,
    topic: "Infinitive",
    title: "Infinitive Practice 203",
    description: "Example: I practice English every day.",
    example: "I am learning Infinitive lesson 203.",
    level: "Intermediate"
  },
  // Lesson 204
  {
    id: 204,
    topic: "Phrasal Verb",
    title: "Phrasal Verb Practice 204",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Phrasal Verb lesson 204.",
    level: "Advanced"
  },
  // Lesson 205
  {
    id: 205,
    topic: "Noun",
    title: "Noun Practice 205",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Noun lesson 205.",
    level: "Beginner"
  },
  // Lesson 206
  {
    id: 206,
    topic: "Pronoun",
    title: "Pronoun Practice 206",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Pronoun lesson 206.",
    level: "Intermediate"
  },
  // Lesson 207
  {
    id: 207,
    topic: "Verb",
    title: "Verb Practice 207",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Verb lesson 207.",
    level: "Advanced"
  },
  // Lesson 208
  {
    id: 208,
    topic: "Adjective",
    title: "Adjective Practice 208",
    description: "Example: I practice English every day.",
    example: "I am learning Adjective lesson 208.",
    level: "Beginner"
  },
  // Lesson 209
  {
    id: 209,
    topic: "Adverb",
    title: "Adverb Practice 209",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Adverb lesson 209.",
    level: "Intermediate"
  },
  // Lesson 210
  {
    id: 210,
    topic: "Preposition",
    title: "Preposition Practice 210",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Preposition lesson 210.",
    level: "Advanced"
  },
  // Lesson 211
  {
    id: 211,
    topic: "Conjunction",
    title: "Conjunction Practice 211",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Conjunction lesson 211.",
    level: "Beginner"
  },
  // Lesson 212
  {
    id: 212,
    topic: "Interjection",
    title: "Interjection Practice 212",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Interjection lesson 212.",
    level: "Intermediate"
  },
  // Lesson 213
  {
    id: 213,
    topic: "Present Simple",
    title: "Present Simple Practice 213",
    description: "Example: I practice English every day.",
    example: "I am learning Present Simple lesson 213.",
    level: "Advanced"
  },
  // Lesson 214
  {
    id: 214,
    topic: "Present Continuous",
    title: "Present Continuous Practice 214",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Present Continuous lesson 214.",
    level: "Beginner"
  },
  // Lesson 215
  {
    id: 215,
    topic: "Present Perfect",
    title: "Present Perfect Practice 215",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Present Perfect lesson 215.",
    level: "Intermediate"
  },
  // Lesson 216
  {
    id: 216,
    topic: "Present Perfect Continuous",
    title: "Present Perfect Continuous Practice 216",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Present Perfect Continuous lesson 216.",
    level: "Advanced"
  },
  // Lesson 217
  {
    id: 217,
    topic: "Past Simple",
    title: "Past Simple Practice 217",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Past Simple lesson 217.",
    level: "Beginner"
  },
  // Lesson 218
  {
    id: 218,
    topic: "Past Continuous",
    title: "Past Continuous Practice 218",
    description: "Example: I practice English every day.",
    example: "I am learning Past Continuous lesson 218.",
    level: "Intermediate"
  },
  // Lesson 219
  {
    id: 219,
    topic: "Past Perfect",
    title: "Past Perfect Practice 219",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Past Perfect lesson 219.",
    level: "Advanced"
  },
  // Lesson 220
  {
    id: 220,
    topic: "Past Perfect Continuous",
    title: "Past Perfect Continuous Practice 220",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Past Perfect Continuous lesson 220.",
    level: "Beginner"
  },
  // Lesson 221
  {
    id: 221,
    topic: "Future Simple",
    title: "Future Simple Practice 221",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Future Simple lesson 221.",
    level: "Intermediate"
  },
  // Lesson 222
  {
    id: 222,
    topic: "Future Continuous",
    title: "Future Continuous Practice 222",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Future Continuous lesson 222.",
    level: "Advanced"
  },
  // Lesson 223
  {
    id: 223,
    topic: "Future Perfect",
    title: "Future Perfect Practice 223",
    description: "Example: I practice English every day.",
    example: "I am learning Future Perfect lesson 223.",
    level: "Beginner"
  },
  // Lesson 224
  {
    id: 224,
    topic: "Future Perfect Continuous",
    title: "Future Perfect Continuous Practice 224",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Future Perfect Continuous lesson 224.",
    level: "Intermediate"
  },
  // Lesson 225
  {
    id: 225,
    topic: "Article",
    title: "Article Practice 225",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Article lesson 225.",
    level: "Advanced"
  },
  // Lesson 226
  {
    id: 226,
    topic: "Voice",
    title: "Voice Practice 226",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Voice lesson 226.",
    level: "Beginner"
  },
  // Lesson 227
  {
    id: 227,
    topic: "Narration",
    title: "Narration Practice 227",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Narration lesson 227.",
    level: "Intermediate"
  },
  // Lesson 228
  {
    id: 228,
    topic: "Phrase",
    title: "Phrase Practice 228",
    description: "Example: I practice English every day.",
    example: "I am learning Phrase lesson 228.",
    level: "Advanced"
  },
  // Lesson 229
  {
    id: 229,
    topic: "Clause",
    title: "Clause Practice 229",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Clause lesson 229.",
    level: "Beginner"
  },
  // Lesson 230
  {
    id: 230,
    topic: "Sentence",
    title: "Sentence Practice 230",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Sentence lesson 230.",
    level: "Intermediate"
  },
  // Lesson 231
  {
    id: 231,
    topic: "Question",
    title: "Question Practice 231",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Question lesson 231.",
    level: "Advanced"
  },
  // Lesson 232
  {
    id: 232,
    topic: "Modal Verb",
    title: "Modal Verb Practice 232",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Modal Verb lesson 232.",
    level: "Beginner"
  },
  // Lesson 233
  {
    id: 233,
    topic: "Conditional",
    title: "Conditional Practice 233",
    description: "Example: I practice English every day.",
    example: "I am learning Conditional lesson 233.",
    level: "Intermediate"
  },
  // Lesson 234
  {
    id: 234,
    topic: "Subject Verb Agreement",
    title: "Subject Verb Agreement Practice 234",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Subject Verb Agreement lesson 234.",
    level: "Advanced"
  },
  // Lesson 235
  {
    id: 235,
    topic: "Degree",
    title: "Degree Practice 235",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Degree lesson 235.",
    level: "Beginner"
  },
  // Lesson 236
  {
    id: 236,
    topic: "Gerund",
    title: "Gerund Practice 236",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Gerund lesson 236.",
    level: "Intermediate"
  },
  // Lesson 237
  {
    id: 237,
    topic: "Infinitive",
    title: "Infinitive Practice 237",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Infinitive lesson 237.",
    level: "Advanced"
  },
  // Lesson 238
  {
    id: 238,
    topic: "Phrasal Verb",
    title: "Phrasal Verb Practice 238",
    description: "Example: I practice English every day.",
    example: "I am learning Phrasal Verb lesson 238.",
    level: "Beginner"
  },
  // Lesson 239
  {
    id: 239,
    topic: "Noun",
    title: "Noun Practice 239",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Noun lesson 239.",
    level: "Intermediate"
  },
  // Lesson 240
  {
    id: 240,
    topic: "Pronoun",
    title: "Pronoun Practice 240",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Pronoun lesson 240.",
    level: "Advanced"
  },
  // Lesson 241
  {
    id: 241,
    topic: "Verb",
    title: "Verb Practice 241",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Verb lesson 241.",
    level: "Beginner"
  },
  // Lesson 242
  {
    id: 242,
    topic: "Adjective",
    title: "Adjective Practice 242",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Adjective lesson 242.",
    level: "Intermediate"
  },
  // Lesson 243
  {
    id: 243,
    topic: "Adverb",
    title: "Adverb Practice 243",
    description: "Example: I practice English every day.",
    example: "I am learning Adverb lesson 243.",
    level: "Advanced"
  },
  // Lesson 244
  {
    id: 244,
    topic: "Preposition",
    title: "Preposition Practice 244",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Preposition lesson 244.",
    level: "Beginner"
  },
  // Lesson 245
  {
    id: 245,
    topic: "Conjunction",
    title: "Conjunction Practice 245",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Conjunction lesson 245.",
    level: "Intermediate"
  },
  // Lesson 246
  {
    id: 246,
    topic: "Interjection",
    title: "Interjection Practice 246",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Interjection lesson 246.",
    level: "Advanced"
  },
  // Lesson 247
  {
    id: 247,
    topic: "Present Simple",
    title: "Present Simple Practice 247",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Present Simple lesson 247.",
    level: "Beginner"
  },
  // Lesson 248
  {
    id: 248,
    topic: "Present Continuous",
    title: "Present Continuous Practice 248",
    description: "Example: I practice English every day.",
    example: "I am learning Present Continuous lesson 248.",
    level: "Intermediate"
  },
  // Lesson 249
  {
    id: 249,
    topic: "Present Perfect",
    title: "Present Perfect Practice 249",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Present Perfect lesson 249.",
    level: "Advanced"
  },
  // Lesson 250
  {
    id: 250,
    topic: "Present Perfect Continuous",
    title: "Present Perfect Continuous Practice 250",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Present Perfect Continuous lesson 250.",
    level: "Beginner"
  },
  // Lesson 251
  {
    id: 251,
    topic: "Past Simple",
    title: "Past Simple Practice 251",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Past Simple lesson 251.",
    level: "Intermediate"
  },
  // Lesson 252
  {
    id: 252,
    topic: "Past Continuous",
    title: "Past Continuous Practice 252",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Past Continuous lesson 252.",
    level: "Advanced"
  },
  // Lesson 253
  {
    id: 253,
    topic: "Past Perfect",
    title: "Past Perfect Practice 253",
    description: "Example: I practice English every day.",
    example: "I am learning Past Perfect lesson 253.",
    level: "Beginner"
  },
  // Lesson 254
  {
    id: 254,
    topic: "Past Perfect Continuous",
    title: "Past Perfect Continuous Practice 254",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Past Perfect Continuous lesson 254.",
    level: "Intermediate"
  },
  // Lesson 255
  {
    id: 255,
    topic: "Future Simple",
    title: "Future Simple Practice 255",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Future Simple lesson 255.",
    level: "Advanced"
  },
  // Lesson 256
  {
    id: 256,
    topic: "Future Continuous",
    title: "Future Continuous Practice 256",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Future Continuous lesson 256.",
    level: "Beginner"
  },
  // Lesson 257
  {
    id: 257,
    topic: "Future Perfect",
    title: "Future Perfect Practice 257",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Future Perfect lesson 257.",
    level: "Intermediate"
  },
  // Lesson 258
  {
    id: 258,
    topic: "Future Perfect Continuous",
    title: "Future Perfect Continuous Practice 258",
    description: "Example: I practice English every day.",
    example: "I am learning Future Perfect Continuous lesson 258.",
    level: "Advanced"
  },
  // Lesson 259
  {
    id: 259,
    topic: "Article",
    title: "Article Practice 259",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Article lesson 259.",
    level: "Beginner"
  },
  // Lesson 260
  {
    id: 260,
    topic: "Voice",
    title: "Voice Practice 260",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Voice lesson 260.",
    level: "Intermediate"
  },
  // Lesson 261
  {
    id: 261,
    topic: "Narration",
    title: "Narration Practice 261",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Narration lesson 261.",
    level: "Advanced"
  },
  // Lesson 262
  {
    id: 262,
    topic: "Phrase",
    title: "Phrase Practice 262",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Phrase lesson 262.",
    level: "Beginner"
  },
  // Lesson 263
  {
    id: 263,
    topic: "Clause",
    title: "Clause Practice 263",
    description: "Example: I practice English every day.",
    example: "I am learning Clause lesson 263.",
    level: "Intermediate"
  },
  // Lesson 264
  {
    id: 264,
    topic: "Sentence",
    title: "Sentence Practice 264",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Sentence lesson 264.",
    level: "Advanced"
  },
  // Lesson 265
  {
    id: 265,
    topic: "Question",
    title: "Question Practice 265",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Question lesson 265.",
    level: "Beginner"
  },
  // Lesson 266
  {
    id: 266,
    topic: "Modal Verb",
    title: "Modal Verb Practice 266",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Modal Verb lesson 266.",
    level: "Intermediate"
  },
  // Lesson 267
  {
    id: 267,
    topic: "Conditional",
    title: "Conditional Practice 267",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Conditional lesson 267.",
    level: "Advanced"
  },
  // Lesson 268
  {
    id: 268,
    topic: "Subject Verb Agreement",
    title: "Subject Verb Agreement Practice 268",
    description: "Example: I practice English every day.",
    example: "I am learning Subject Verb Agreement lesson 268.",
    level: "Beginner"
  },
  // Lesson 269
  {
    id: 269,
    topic: "Degree",
    title: "Degree Practice 269",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Degree lesson 269.",
    level: "Intermediate"
  },
  // Lesson 270
  {
    id: 270,
    topic: "Gerund",
    title: "Gerund Practice 270",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Gerund lesson 270.",
    level: "Advanced"
  },
  // Lesson 271
  {
    id: 271,
    topic: "Infinitive",
    title: "Infinitive Practice 271",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Infinitive lesson 271.",
    level: "Beginner"
  },
  // Lesson 272
  {
    id: 272,
    topic: "Phrasal Verb",
    title: "Phrasal Verb Practice 272",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Phrasal Verb lesson 272.",
    level: "Intermediate"
  },
  // Lesson 273
  {
    id: 273,
    topic: "Noun",
    title: "Noun Practice 273",
    description: "Example: I practice English every day.",
    example: "I am learning Noun lesson 273.",
    level: "Advanced"
  },
  // Lesson 274
  {
    id: 274,
    topic: "Pronoun",
    title: "Pronoun Practice 274",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Pronoun lesson 274.",
    level: "Beginner"
  },
  // Lesson 275
  {
    id: 275,
    topic: "Verb",
    title: "Verb Practice 275",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Verb lesson 275.",
    level: "Intermediate"
  },
  // Lesson 276
  {
    id: 276,
    topic: "Adjective",
    title: "Adjective Practice 276",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Adjective lesson 276.",
    level: "Advanced"
  },
  // Lesson 277
  {
    id: 277,
    topic: "Adverb",
    title: "Adverb Practice 277",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Adverb lesson 277.",
    level: "Beginner"
  },
  // Lesson 278
  {
    id: 278,
    topic: "Preposition",
    title: "Preposition Practice 278",
    description: "Example: I practice English every day.",
    example: "I am learning Preposition lesson 278.",
    level: "Intermediate"
  },
  // Lesson 279
  {
    id: 279,
    topic: "Conjunction",
    title: "Conjunction Practice 279",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Conjunction lesson 279.",
    level: "Advanced"
  },
  // Lesson 280
  {
    id: 280,
    topic: "Interjection",
    title: "Interjection Practice 280",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Interjection lesson 280.",
    level: "Beginner"
  },
  // Lesson 281
  {
    id: 281,
    topic: "Present Simple",
    title: "Present Simple Practice 281",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Present Simple lesson 281.",
    level: "Intermediate"
  },
  // Lesson 282
  {
    id: 282,
    topic: "Present Continuous",
    title: "Present Continuous Practice 282",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Present Continuous lesson 282.",
    level: "Advanced"
  },
  // Lesson 283
  {
    id: 283,
    topic: "Present Perfect",
    title: "Present Perfect Practice 283",
    description: "Example: I practice English every day.",
    example: "I am learning Present Perfect lesson 283.",
    level: "Beginner"
  },
  // Lesson 284
  {
    id: 284,
    topic: "Present Perfect Continuous",
    title: "Present Perfect Continuous Practice 284",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Present Perfect Continuous lesson 284.",
    level: "Intermediate"
  },
  // Lesson 285
  {
    id: 285,
    topic: "Past Simple",
    title: "Past Simple Practice 285",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Past Simple lesson 285.",
    level: "Advanced"
  },
  // Lesson 286
  {
    id: 286,
    topic: "Past Continuous",
    title: "Past Continuous Practice 286",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Past Continuous lesson 286.",
    level: "Beginner"
  },
  // Lesson 287
  {
    id: 287,
    topic: "Past Perfect",
    title: "Past Perfect Practice 287",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Past Perfect lesson 287.",
    level: "Intermediate"
  },
  // Lesson 288
  {
    id: 288,
    topic: "Past Perfect Continuous",
    title: "Past Perfect Continuous Practice 288",
    description: "Example: I practice English every day.",
    example: "I am learning Past Perfect Continuous lesson 288.",
    level: "Advanced"
  },
  // Lesson 289
  {
    id: 289,
    topic: "Future Simple",
    title: "Future Simple Practice 289",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Future Simple lesson 289.",
    level: "Beginner"
  },
  // Lesson 290
  {
    id: 290,
    topic: "Future Continuous",
    title: "Future Continuous Practice 290",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Future Continuous lesson 290.",
    level: "Intermediate"
  },
  // Lesson 291
  {
    id: 291,
    topic: "Future Perfect",
    title: "Future Perfect Practice 291",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Future Perfect lesson 291.",
    level: "Advanced"
  },
  // Lesson 292
  {
    id: 292,
    topic: "Future Perfect Continuous",
    title: "Future Perfect Continuous Practice 292",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Future Perfect Continuous lesson 292.",
    level: "Beginner"
  },
  // Lesson 293
  {
    id: 293,
    topic: "Article",
    title: "Article Practice 293",
    description: "Example: I practice English every day.",
    example: "I am learning Article lesson 293.",
    level: "Intermediate"
  },
  // Lesson 294
  {
    id: 294,
    topic: "Voice",
    title: "Voice Practice 294",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Voice lesson 294.",
    level: "Advanced"
  },
  // Lesson 295
  {
    id: 295,
    topic: "Narration",
    title: "Narration Practice 295",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Narration lesson 295.",
    level: "Beginner"
  },
  // Lesson 296
  {
    id: 296,
    topic: "Phrase",
    title: "Phrase Practice 296",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Phrase lesson 296.",
    level: "Intermediate"
  },
  // Lesson 297
  {
    id: 297,
    topic: "Clause",
    title: "Clause Practice 297",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Clause lesson 297.",
    level: "Advanced"
  },
  // Lesson 298
  {
    id: 298,
    topic: "Sentence",
    title: "Sentence Practice 298",
    description: "Example: I practice English every day.",
    example: "I am learning Sentence lesson 298.",
    level: "Beginner"
  },
  // Lesson 299
  {
    id: 299,
    topic: "Question",
    title: "Question Practice 299",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Question lesson 299.",
    level: "Intermediate"
  },
  // Lesson 300
  {
    id: 300,
    topic: "Modal Verb",
    title: "Modal Verb Practice 300",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Modal Verb lesson 300.",
    level: "Advanced"
  },
  // Lesson 301
  {
    id: 301,
    topic: "Conditional",
    title: "Conditional Practice 301",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Conditional lesson 301.",
    level: "Beginner"
  },
  // Lesson 302
  {
    id: 302,
    topic: "Subject Verb Agreement",
    title: "Subject Verb Agreement Practice 302",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Subject Verb Agreement lesson 302.",
    level: "Intermediate"
  },
  // Lesson 303
  {
    id: 303,
    topic: "Degree",
    title: "Degree Practice 303",
    description: "Example: I practice English every day.",
    example: "I am learning Degree lesson 303.",
    level: "Advanced"
  },
  // Lesson 304
  {
    id: 304,
    topic: "Gerund",
    title: "Gerund Practice 304",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Gerund lesson 304.",
    level: "Beginner"
  },
  // Lesson 305
  {
    id: 305,
    topic: "Infinitive",
    title: "Infinitive Practice 305",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Infinitive lesson 305.",
    level: "Intermediate"
  },
  // Lesson 306
  {
    id: 306,
    topic: "Phrasal Verb",
    title: "Phrasal Verb Practice 306",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Phrasal Verb lesson 306.",
    level: "Advanced"
  },
  // Lesson 307
  {
    id: 307,
    topic: "Noun",
    title: "Noun Practice 307",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Noun lesson 307.",
    level: "Beginner"
  },
  // Lesson 308
  {
    id: 308,
    topic: "Pronoun",
    title: "Pronoun Practice 308",
    description: "Example: I practice English every day.",
    example: "I am learning Pronoun lesson 308.",
    level: "Intermediate"
  },
  // Lesson 309
  {
    id: 309,
    topic: "Verb",
    title: "Verb Practice 309",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Verb lesson 309.",
    level: "Advanced"
  },
  // Lesson 310
  {
    id: 310,
    topic: "Adjective",
    title: "Adjective Practice 310",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Adjective lesson 310.",
    level: "Beginner"
  },
  // Lesson 311
  {
    id: 311,
    topic: "Adverb",
    title: "Adverb Practice 311",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Adverb lesson 311.",
    level: "Intermediate"
  },
  // Lesson 312
  {
    id: 312,
    topic: "Preposition",
    title: "Preposition Practice 312",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Preposition lesson 312.",
    level: "Advanced"
  },
  // Lesson 313
  {
    id: 313,
    topic: "Conjunction",
    title: "Conjunction Practice 313",
    description: "Example: I practice English every day.",
    example: "I am learning Conjunction lesson 313.",
    level: "Beginner"
  },
  // Lesson 314
  {
    id: 314,
    topic: "Interjection",
    title: "Interjection Practice 314",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Interjection lesson 314.",
    level: "Intermediate"
  },
  // Lesson 315
  {
    id: 315,
    topic: "Present Simple",
    title: "Present Simple Practice 315",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Present Simple lesson 315.",
    level: "Advanced"
  },
  // Lesson 316
  {
    id: 316,
    topic: "Present Continuous",
    title: "Present Continuous Practice 316",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Present Continuous lesson 316.",
    level: "Beginner"
  },
  // Lesson 317
  {
    id: 317,
    topic: "Present Perfect",
    title: "Present Perfect Practice 317",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Present Perfect lesson 317.",
    level: "Intermediate"
  },
  // Lesson 318
  {
    id: 318,
    topic: "Present Perfect Continuous",
    title: "Present Perfect Continuous Practice 318",
    description: "Example: I practice English every day.",
    example: "I am learning Present Perfect Continuous lesson 318.",
    level: "Advanced"
  },
  // Lesson 319
  {
    id: 319,
    topic: "Past Simple",
    title: "Past Simple Practice 319",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Past Simple lesson 319.",
    level: "Beginner"
  },
  // Lesson 320
  {
    id: 320,
    topic: "Past Continuous",
    title: "Past Continuous Practice 320",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Past Continuous lesson 320.",
    level: "Intermediate"
  },
  // Lesson 321
  {
    id: 321,
    topic: "Past Perfect",
    title: "Past Perfect Practice 321",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Past Perfect lesson 321.",
    level: "Advanced"
  },
  // Lesson 322
  {
    id: 322,
    topic: "Past Perfect Continuous",
    title: "Past Perfect Continuous Practice 322",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Past Perfect Continuous lesson 322.",
    level: "Beginner"
  },
  // Lesson 323
  {
    id: 323,
    topic: "Future Simple",
    title: "Future Simple Practice 323",
    description: "Example: I practice English every day.",
    example: "I am learning Future Simple lesson 323.",
    level: "Intermediate"
  },
  // Lesson 324
  {
    id: 324,
    topic: "Future Continuous",
    title: "Future Continuous Practice 324",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Future Continuous lesson 324.",
    level: "Advanced"
  },
  // Lesson 325
  {
    id: 325,
    topic: "Future Perfect",
    title: "Future Perfect Practice 325",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Future Perfect lesson 325.",
    level: "Beginner"
  },
  // Lesson 326
  {
    id: 326,
    topic: "Future Perfect Continuous",
    title: "Future Perfect Continuous Practice 326",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Future Perfect Continuous lesson 326.",
    level: "Intermediate"
  },
  // Lesson 327
  {
    id: 327,
    topic: "Article",
    title: "Article Practice 327",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Article lesson 327.",
    level: "Advanced"
  },
  // Lesson 328
  {
    id: 328,
    topic: "Voice",
    title: "Voice Practice 328",
    description: "Example: I practice English every day.",
    example: "I am learning Voice lesson 328.",
    level: "Beginner"
  },
  // Lesson 329
  {
    id: 329,
    topic: "Narration",
    title: "Narration Practice 329",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Narration lesson 329.",
    level: "Intermediate"
  },
  // Lesson 330
  {
    id: 330,
    topic: "Phrase",
    title: "Phrase Practice 330",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Phrase lesson 330.",
    level: "Advanced"
  },
  // Lesson 331
  {
    id: 331,
    topic: "Clause",
    title: "Clause Practice 331",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Clause lesson 331.",
    level: "Beginner"
  },
  // Lesson 332
  {
    id: 332,
    topic: "Sentence",
    title: "Sentence Practice 332",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Sentence lesson 332.",
    level: "Intermediate"
  },
  // Lesson 333
  {
    id: 333,
    topic: "Question",
    title: "Question Practice 333",
    description: "Example: I practice English every day.",
    example: "I am learning Question lesson 333.",
    level: "Advanced"
  },
  // Lesson 334
  {
    id: 334,
    topic: "Modal Verb",
    title: "Modal Verb Practice 334",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Modal Verb lesson 334.",
    level: "Beginner"
  },
  // Lesson 335
  {
    id: 335,
    topic: "Conditional",
    title: "Conditional Practice 335",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Conditional lesson 335.",
    level: "Intermediate"
  },
  // Lesson 336
  {
    id: 336,
    topic: "Subject Verb Agreement",
    title: "Subject Verb Agreement Practice 336",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Subject Verb Agreement lesson 336.",
    level: "Advanced"
  },
  // Lesson 337
  {
    id: 337,
    topic: "Degree",
    title: "Degree Practice 337",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Degree lesson 337.",
    level: "Beginner"
  },
  // Lesson 338
  {
    id: 338,
    topic: "Gerund",
    title: "Gerund Practice 338",
    description: "Example: I practice English every day.",
    example: "I am learning Gerund lesson 338.",
    level: "Intermediate"
  },
  // Lesson 339
  {
    id: 339,
    topic: "Infinitive",
    title: "Infinitive Practice 339",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Infinitive lesson 339.",
    level: "Advanced"
  },
  // Lesson 340
  {
    id: 340,
    topic: "Phrasal Verb",
    title: "Phrasal Verb Practice 340",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Phrasal Verb lesson 340.",
    level: "Beginner"
  },
  // Lesson 341
  {
    id: 341,
    topic: "Noun",
    title: "Noun Practice 341",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Noun lesson 341.",
    level: "Intermediate"
  },
  // Lesson 342
  {
    id: 342,
    topic: "Pronoun",
    title: "Pronoun Practice 342",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Pronoun lesson 342.",
    level: "Advanced"
  },
  // Lesson 343
  {
    id: 343,
    topic: "Verb",
    title: "Verb Practice 343",
    description: "Example: I practice English every day.",
    example: "I am learning Verb lesson 343.",
    level: "Beginner"
  },
  // Lesson 344
  {
    id: 344,
    topic: "Adjective",
    title: "Adjective Practice 344",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Adjective lesson 344.",
    level: "Intermediate"
  },
  // Lesson 345
  {
    id: 345,
    topic: "Adverb",
    title: "Adverb Practice 345",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Adverb lesson 345.",
    level: "Advanced"
  },
  // Lesson 346
  {
    id: 346,
    topic: "Preposition",
    title: "Preposition Practice 346",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Preposition lesson 346.",
    level: "Beginner"
  },
  // Lesson 347
  {
    id: 347,
    topic: "Conjunction",
    title: "Conjunction Practice 347",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Conjunction lesson 347.",
    level: "Intermediate"
  },
  // Lesson 348
  {
    id: 348,
    topic: "Interjection",
    title: "Interjection Practice 348",
    description: "Example: I practice English every day.",
    example: "I am learning Interjection lesson 348.",
    level: "Advanced"
  },
  // Lesson 349
  {
    id: 349,
    topic: "Present Simple",
    title: "Present Simple Practice 349",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Present Simple lesson 349.",
    level: "Beginner"
  },
  // Lesson 350
  {
    id: 350,
    topic: "Present Continuous",
    title: "Present Continuous Practice 350",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Present Continuous lesson 350.",
    level: "Intermediate"
  },
  // Lesson 351
  {
    id: 351,
    topic: "Present Perfect",
    title: "Present Perfect Practice 351",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Present Perfect lesson 351.",
    level: "Advanced"
  },
  // Lesson 352
  {
    id: 352,
    topic: "Present Perfect Continuous",
    title: "Present Perfect Continuous Practice 352",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Present Perfect Continuous lesson 352.",
    level: "Beginner"
  },
  // Lesson 353
  {
    id: 353,
    topic: "Past Simple",
    title: "Past Simple Practice 353",
    description: "Example: I practice English every day.",
    example: "I am learning Past Simple lesson 353.",
    level: "Intermediate"
  },
  // Lesson 354
  {
    id: 354,
    topic: "Past Continuous",
    title: "Past Continuous Practice 354",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Past Continuous lesson 354.",
    level: "Advanced"
  },
  // Lesson 355
  {
    id: 355,
    topic: "Past Perfect",
    title: "Past Perfect Practice 355",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Past Perfect lesson 355.",
    level: "Beginner"
  },
  // Lesson 356
  {
    id: 356,
    topic: "Past Perfect Continuous",
    title: "Past Perfect Continuous Practice 356",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Past Perfect Continuous lesson 356.",
    level: "Intermediate"
  },
  // Lesson 357
  {
    id: 357,
    topic: "Future Simple",
    title: "Future Simple Practice 357",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Future Simple lesson 357.",
    level: "Advanced"
  },
  // Lesson 358
  {
    id: 358,
    topic: "Future Continuous",
    title: "Future Continuous Practice 358",
    description: "Example: I practice English every day.",
    example: "I am learning Future Continuous lesson 358.",
    level: "Beginner"
  },
  // Lesson 359
  {
    id: 359,
    topic: "Future Perfect",
    title: "Future Perfect Practice 359",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Future Perfect lesson 359.",
    level: "Intermediate"
  },
  // Lesson 360
  {
    id: 360,
    topic: "Future Perfect Continuous",
    title: "Future Perfect Continuous Practice 360",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Future Perfect Continuous lesson 360.",
    level: "Advanced"
  },
  // Lesson 361
  {
    id: 361,
    topic: "Article",
    title: "Article Practice 361",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Article lesson 361.",
    level: "Beginner"
  },
  // Lesson 362
  {
    id: 362,
    topic: "Voice",
    title: "Voice Practice 362",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Voice lesson 362.",
    level: "Intermediate"
  },
  // Lesson 363
  {
    id: 363,
    topic: "Narration",
    title: "Narration Practice 363",
    description: "Example: I practice English every day.",
    example: "I am learning Narration lesson 363.",
    level: "Advanced"
  },
  // Lesson 364
  {
    id: 364,
    topic: "Phrase",
    title: "Phrase Practice 364",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Phrase lesson 364.",
    level: "Beginner"
  },
  // Lesson 365
  {
    id: 365,
    topic: "Clause",
    title: "Clause Practice 365",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Clause lesson 365.",
    level: "Intermediate"
  },
  // Lesson 366
  {
    id: 366,
    topic: "Sentence",
    title: "Sentence Practice 366",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Sentence lesson 366.",
    level: "Advanced"
  },
  // Lesson 367
  {
    id: 367,
    topic: "Question",
    title: "Question Practice 367",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Question lesson 367.",
    level: "Beginner"
  },
  // Lesson 368
  {
    id: 368,
    topic: "Modal Verb",
    title: "Modal Verb Practice 368",
    description: "Example: I practice English every day.",
    example: "I am learning Modal Verb lesson 368.",
    level: "Intermediate"
  },
  // Lesson 369
  {
    id: 369,
    topic: "Conditional",
    title: "Conditional Practice 369",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Conditional lesson 369.",
    level: "Advanced"
  },
  // Lesson 370
  {
    id: 370,
    topic: "Subject Verb Agreement",
    title: "Subject Verb Agreement Practice 370",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Subject Verb Agreement lesson 370.",
    level: "Beginner"
  },
  // Lesson 371
  {
    id: 371,
    topic: "Degree",
    title: "Degree Practice 371",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Degree lesson 371.",
    level: "Intermediate"
  },
  // Lesson 372
  {
    id: 372,
    topic: "Gerund",
    title: "Gerund Practice 372",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Gerund lesson 372.",
    level: "Advanced"
  },
  // Lesson 373
  {
    id: 373,
    topic: "Infinitive",
    title: "Infinitive Practice 373",
    description: "Example: I practice English every day.",
    example: "I am learning Infinitive lesson 373.",
    level: "Beginner"
  },
  // Lesson 374
  {
    id: 374,
    topic: "Phrasal Verb",
    title: "Phrasal Verb Practice 374",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Phrasal Verb lesson 374.",
    level: "Intermediate"
  },
  // Lesson 375
  {
    id: 375,
    topic: "Noun",
    title: "Noun Practice 375",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Noun lesson 375.",
    level: "Advanced"
  },
  // Lesson 376
  {
    id: 376,
    topic: "Pronoun",
    title: "Pronoun Practice 376",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Pronoun lesson 376.",
    level: "Beginner"
  },
  // Lesson 377
  {
    id: 377,
    topic: "Verb",
    title: "Verb Practice 377",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Verb lesson 377.",
    level: "Intermediate"
  },
  // Lesson 378
  {
    id: 378,
    topic: "Adjective",
    title: "Adjective Practice 378",
    description: "Example: I practice English every day.",
    example: "I am learning Adjective lesson 378.",
    level: "Advanced"
  },
  // Lesson 379
  {
    id: 379,
    topic: "Adverb",
    title: "Adverb Practice 379",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Adverb lesson 379.",
    level: "Beginner"
  },
  // Lesson 380
  {
    id: 380,
    topic: "Preposition",
    title: "Preposition Practice 380",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Preposition lesson 380.",
    level: "Intermediate"
  },
  // Lesson 381
  {
    id: 381,
    topic: "Conjunction",
    title: "Conjunction Practice 381",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Conjunction lesson 381.",
    level: "Advanced"
  },
  // Lesson 382
  {
    id: 382,
    topic: "Interjection",
    title: "Interjection Practice 382",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Interjection lesson 382.",
    level: "Beginner"
  },
  // Lesson 383
  {
    id: 383,
    topic: "Present Simple",
    title: "Present Simple Practice 383",
    description: "Example: I practice English every day.",
    example: "I am learning Present Simple lesson 383.",
    level: "Intermediate"
  },
  // Lesson 384
  {
    id: 384,
    topic: "Present Continuous",
    title: "Present Continuous Practice 384",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Present Continuous lesson 384.",
    level: "Advanced"
  },
  // Lesson 385
  {
    id: 385,
    topic: "Present Perfect",
    title: "Present Perfect Practice 385",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Present Perfect lesson 385.",
    level: "Beginner"
  },
  // Lesson 386
  {
    id: 386,
    topic: "Present Perfect Continuous",
    title: "Present Perfect Continuous Practice 386",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Present Perfect Continuous lesson 386.",
    level: "Intermediate"
  },
  // Lesson 387
  {
    id: 387,
    topic: "Past Simple",
    title: "Past Simple Practice 387",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Past Simple lesson 387.",
    level: "Advanced"
  },
  // Lesson 388
  {
    id: 388,
    topic: "Past Continuous",
    title: "Past Continuous Practice 388",
    description: "Example: I practice English every day.",
    example: "I am learning Past Continuous lesson 388.",
    level: "Beginner"
  },
  // Lesson 389
  {
    id: 389,
    topic: "Past Perfect",
    title: "Past Perfect Practice 389",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Past Perfect lesson 389.",
    level: "Intermediate"
  },
  // Lesson 390
  {
    id: 390,
    topic: "Past Perfect Continuous",
    title: "Past Perfect Continuous Practice 390",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Past Perfect Continuous lesson 390.",
    level: "Advanced"
  },
  // Lesson 391
  {
    id: 391,
    topic: "Future Simple",
    title: "Future Simple Practice 391",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Future Simple lesson 391.",
    level: "Beginner"
  },
  // Lesson 392
  {
    id: 392,
    topic: "Future Continuous",
    title: "Future Continuous Practice 392",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Future Continuous lesson 392.",
    level: "Intermediate"
  },
  // Lesson 393
  {
    id: 393,
    topic: "Future Perfect",
    title: "Future Perfect Practice 393",
    description: "Example: I practice English every day.",
    example: "I am learning Future Perfect lesson 393.",
    level: "Advanced"
  },
  // Lesson 394
  {
    id: 394,
    topic: "Future Perfect Continuous",
    title: "Future Perfect Continuous Practice 394",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Future Perfect Continuous lesson 394.",
    level: "Beginner"
  },
  // Lesson 395
  {
    id: 395,
    topic: "Article",
    title: "Article Practice 395",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Article lesson 395.",
    level: "Intermediate"
  },
  // Lesson 396
  {
    id: 396,
    topic: "Voice",
    title: "Voice Practice 396",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Voice lesson 396.",
    level: "Advanced"
  },
  // Lesson 397
  {
    id: 397,
    topic: "Narration",
    title: "Narration Practice 397",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Narration lesson 397.",
    level: "Beginner"
  },
  // Lesson 398
  {
    id: 398,
    topic: "Phrase",
    title: "Phrase Practice 398",
    description: "Example: I practice English every day.",
    example: "I am learning Phrase lesson 398.",
    level: "Intermediate"
  },
  // Lesson 399
  {
    id: 399,
    topic: "Clause",
    title: "Clause Practice 399",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Clause lesson 399.",
    level: "Advanced"
  },
  // Lesson 400
  {
    id: 400,
    topic: "Sentence",
    title: "Sentence Practice 400",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Sentence lesson 400.",
    level: "Beginner"
  },
  // Lesson 401
  {
    id: 401,
    topic: "Question",
    title: "Question Practice 401",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Question lesson 401.",
    level: "Intermediate"
  },
  // Lesson 402
  {
    id: 402,
    topic: "Modal Verb",
    title: "Modal Verb Practice 402",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Modal Verb lesson 402.",
    level: "Advanced"
  },
  // Lesson 403
  {
    id: 403,
    topic: "Conditional",
    title: "Conditional Practice 403",
    description: "Example: I practice English every day.",
    example: "I am learning Conditional lesson 403.",
    level: "Beginner"
  },
  // Lesson 404
  {
    id: 404,
    topic: "Subject Verb Agreement",
    title: "Subject Verb Agreement Practice 404",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Subject Verb Agreement lesson 404.",
    level: "Intermediate"
  },
  // Lesson 405
  {
    id: 405,
    topic: "Degree",
    title: "Degree Practice 405",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Degree lesson 405.",
    level: "Advanced"
  },
  // Lesson 406
  {
    id: 406,
    topic: "Gerund",
    title: "Gerund Practice 406",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Gerund lesson 406.",
    level: "Beginner"
  },
  // Lesson 407
  {
    id: 407,
    topic: "Infinitive",
    title: "Infinitive Practice 407",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Infinitive lesson 407.",
    level: "Intermediate"
  },
  // Lesson 408
  {
    id: 408,
    topic: "Phrasal Verb",
    title: "Phrasal Verb Practice 408",
    description: "Example: I practice English every day.",
    example: "I am learning Phrasal Verb lesson 408.",
    level: "Advanced"
  },
  // Lesson 409
  {
    id: 409,
    topic: "Noun",
    title: "Noun Practice 409",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Noun lesson 409.",
    level: "Beginner"
  },
  // Lesson 410
  {
    id: 410,
    topic: "Pronoun",
    title: "Pronoun Practice 410",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Pronoun lesson 410.",
    level: "Intermediate"
  },
  // Lesson 411
  {
    id: 411,
    topic: "Verb",
    title: "Verb Practice 411",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Verb lesson 411.",
    level: "Advanced"
  },
  // Lesson 412
  {
    id: 412,
    topic: "Adjective",
    title: "Adjective Practice 412",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Adjective lesson 412.",
    level: "Beginner"
  },
  // Lesson 413
  {
    id: 413,
    topic: "Adverb",
    title: "Adverb Practice 413",
    description: "Example: I practice English every day.",
    example: "I am learning Adverb lesson 413.",
    level: "Intermediate"
  },
  // Lesson 414
  {
    id: 414,
    topic: "Preposition",
    title: "Preposition Practice 414",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Preposition lesson 414.",
    level: "Advanced"
  },
  // Lesson 415
  {
    id: 415,
    topic: "Conjunction",
    title: "Conjunction Practice 415",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Conjunction lesson 415.",
    level: "Beginner"
  },
  // Lesson 416
  {
    id: 416,
    topic: "Interjection",
    title: "Interjection Practice 416",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Interjection lesson 416.",
    level: "Intermediate"
  },
  // Lesson 417
  {
    id: 417,
    topic: "Present Simple",
    title: "Present Simple Practice 417",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Present Simple lesson 417.",
    level: "Advanced"
  },
  // Lesson 418
  {
    id: 418,
    topic: "Present Continuous",
    title: "Present Continuous Practice 418",
    description: "Example: I practice English every day.",
    example: "I am learning Present Continuous lesson 418.",
    level: "Beginner"
  },
  // Lesson 419
  {
    id: 419,
    topic: "Present Perfect",
    title: "Present Perfect Practice 419",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Present Perfect lesson 419.",
    level: "Intermediate"
  },
  // Lesson 420
  {
    id: 420,
    topic: "Present Perfect Continuous",
    title: "Present Perfect Continuous Practice 420",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Present Perfect Continuous lesson 420.",
    level: "Advanced"
  },
  // Lesson 421
  {
    id: 421,
    topic: "Past Simple",
    title: "Past Simple Practice 421",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Past Simple lesson 421.",
    level: "Beginner"
  },
  // Lesson 422
  {
    id: 422,
    topic: "Past Continuous",
    title: "Past Continuous Practice 422",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Past Continuous lesson 422.",
    level: "Intermediate"
  },
  // Lesson 423
  {
    id: 423,
    topic: "Past Perfect",
    title: "Past Perfect Practice 423",
    description: "Example: I practice English every day.",
    example: "I am learning Past Perfect lesson 423.",
    level: "Advanced"
  },
  // Lesson 424
  {
    id: 424,
    topic: "Past Perfect Continuous",
    title: "Past Perfect Continuous Practice 424",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Past Perfect Continuous lesson 424.",
    level: "Beginner"
  },
  // Lesson 425
  {
    id: 425,
    topic: "Future Simple",
    title: "Future Simple Practice 425",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Future Simple lesson 425.",
    level: "Intermediate"
  },
  // Lesson 426
  {
    id: 426,
    topic: "Future Continuous",
    title: "Future Continuous Practice 426",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Future Continuous lesson 426.",
    level: "Advanced"
  },
  // Lesson 427
  {
    id: 427,
    topic: "Future Perfect",
    title: "Future Perfect Practice 427",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Future Perfect lesson 427.",
    level: "Beginner"
  },
  // Lesson 428
  {
    id: 428,
    topic: "Future Perfect Continuous",
    title: "Future Perfect Continuous Practice 428",
    description: "Example: I practice English every day.",
    example: "I am learning Future Perfect Continuous lesson 428.",
    level: "Intermediate"
  },
  // Lesson 429
  {
    id: 429,
    topic: "Article",
    title: "Article Practice 429",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Article lesson 429.",
    level: "Advanced"
  },
  // Lesson 430
  {
    id: 430,
    topic: "Voice",
    title: "Voice Practice 430",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Voice lesson 430.",
    level: "Beginner"
  },
  // Lesson 431
  {
    id: 431,
    topic: "Narration",
    title: "Narration Practice 431",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Narration lesson 431.",
    level: "Intermediate"
  },
  // Lesson 432
  {
    id: 432,
    topic: "Phrase",
    title: "Phrase Practice 432",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Phrase lesson 432.",
    level: "Advanced"
  },
  // Lesson 433
  {
    id: 433,
    topic: "Clause",
    title: "Clause Practice 433",
    description: "Example: I practice English every day.",
    example: "I am learning Clause lesson 433.",
    level: "Beginner"
  },
  // Lesson 434
  {
    id: 434,
    topic: "Sentence",
    title: "Sentence Practice 434",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Sentence lesson 434.",
    level: "Intermediate"
  },
  // Lesson 435
  {
    id: 435,
    topic: "Question",
    title: "Question Practice 435",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Question lesson 435.",
    level: "Advanced"
  },
  // Lesson 436
  {
    id: 436,
    topic: "Modal Verb",
    title: "Modal Verb Practice 436",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Modal Verb lesson 436.",
    level: "Beginner"
  },
  // Lesson 437
  {
    id: 437,
    topic: "Conditional",
    title: "Conditional Practice 437",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Conditional lesson 437.",
    level: "Intermediate"
  },
  // Lesson 438
  {
    id: 438,
    topic: "Subject Verb Agreement",
    title: "Subject Verb Agreement Practice 438",
    description: "Example: I practice English every day.",
    example: "I am learning Subject Verb Agreement lesson 438.",
    level: "Advanced"
  },
  // Lesson 439
  {
    id: 439,
    topic: "Degree",
    title: "Degree Practice 439",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Degree lesson 439.",
    level: "Beginner"
  },
  // Lesson 440
  {
    id: 440,
    topic: "Gerund",
    title: "Gerund Practice 440",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Gerund lesson 440.",
    level: "Intermediate"
  },
  // Lesson 441
  {
    id: 441,
    topic: "Infinitive",
    title: "Infinitive Practice 441",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Infinitive lesson 441.",
    level: "Advanced"
  },
  // Lesson 442
  {
    id: 442,
    topic: "Phrasal Verb",
    title: "Phrasal Verb Practice 442",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Phrasal Verb lesson 442.",
    level: "Beginner"
  },
  // Lesson 443
  {
    id: 443,
    topic: "Noun",
    title: "Noun Practice 443",
    description: "Example: I practice English every day.",
    example: "I am learning Noun lesson 443.",
    level: "Intermediate"
  },
  // Lesson 444
  {
    id: 444,
    topic: "Pronoun",
    title: "Pronoun Practice 444",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Pronoun lesson 444.",
    level: "Advanced"
  },
  // Lesson 445
  {
    id: 445,
    topic: "Verb",
    title: "Verb Practice 445",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Verb lesson 445.",
    level: "Beginner"
  },
  // Lesson 446
  {
    id: 446,
    topic: "Adjective",
    title: "Adjective Practice 446",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Adjective lesson 446.",
    level: "Intermediate"
  },
  // Lesson 447
  {
    id: 447,
    topic: "Adverb",
    title: "Adverb Practice 447",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Adverb lesson 447.",
    level: "Advanced"
  },
  // Lesson 448
  {
    id: 448,
    topic: "Preposition",
    title: "Preposition Practice 448",
    description: "Example: I practice English every day.",
    example: "I am learning Preposition lesson 448.",
    level: "Beginner"
  },
  // Lesson 449
  {
    id: 449,
    topic: "Conjunction",
    title: "Conjunction Practice 449",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Conjunction lesson 449.",
    level: "Intermediate"
  },
  // Lesson 450
  {
    id: 450,
    topic: "Interjection",
    title: "Interjection Practice 450",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Interjection lesson 450.",
    level: "Advanced"
  },
  // Lesson 451
  {
    id: 451,
    topic: "Present Simple",
    title: "Present Simple Practice 451",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Present Simple lesson 451.",
    level: "Beginner"
  },
  // Lesson 452
  {
    id: 452,
    topic: "Present Continuous",
    title: "Present Continuous Practice 452",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Present Continuous lesson 452.",
    level: "Intermediate"
  },
  // Lesson 453
  {
    id: 453,
    topic: "Present Perfect",
    title: "Present Perfect Practice 453",
    description: "Example: I practice English every day.",
    example: "I am learning Present Perfect lesson 453.",
    level: "Advanced"
  },
  // Lesson 454
  {
    id: 454,
    topic: "Present Perfect Continuous",
    title: "Present Perfect Continuous Practice 454",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Present Perfect Continuous lesson 454.",
    level: "Beginner"
  },
  // Lesson 455
  {
    id: 455,
    topic: "Past Simple",
    title: "Past Simple Practice 455",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Past Simple lesson 455.",
    level: "Intermediate"
  },
  // Lesson 456
  {
    id: 456,
    topic: "Past Continuous",
    title: "Past Continuous Practice 456",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Past Continuous lesson 456.",
    level: "Advanced"
  },
  // Lesson 457
  {
    id: 457,
    topic: "Past Perfect",
    title: "Past Perfect Practice 457",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Past Perfect lesson 457.",
    level: "Beginner"
  },
  // Lesson 458
  {
    id: 458,
    topic: "Past Perfect Continuous",
    title: "Past Perfect Continuous Practice 458",
    description: "Example: I practice English every day.",
    example: "I am learning Past Perfect Continuous lesson 458.",
    level: "Intermediate"
  },
  // Lesson 459
  {
    id: 459,
    topic: "Future Simple",
    title: "Future Simple Practice 459",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Future Simple lesson 459.",
    level: "Advanced"
  },
  // Lesson 460
  {
    id: 460,
    topic: "Future Continuous",
    title: "Future Continuous Practice 460",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Future Continuous lesson 460.",
    level: "Beginner"
  },
  // Lesson 461
  {
    id: 461,
    topic: "Future Perfect",
    title: "Future Perfect Practice 461",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Future Perfect lesson 461.",
    level: "Intermediate"
  },
  // Lesson 462
  {
    id: 462,
    topic: "Future Perfect Continuous",
    title: "Future Perfect Continuous Practice 462",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Future Perfect Continuous lesson 462.",
    level: "Advanced"
  },
  // Lesson 463
  {
    id: 463,
    topic: "Article",
    title: "Article Practice 463",
    description: "Example: I practice English every day.",
    example: "I am learning Article lesson 463.",
    level: "Beginner"
  },
  // Lesson 464
  {
    id: 464,
    topic: "Voice",
    title: "Voice Practice 464",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Voice lesson 464.",
    level: "Intermediate"
  },
  // Lesson 465
  {
    id: 465,
    topic: "Narration",
    title: "Narration Practice 465",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Narration lesson 465.",
    level: "Advanced"
  },
  // Lesson 466
  {
    id: 466,
    topic: "Phrase",
    title: "Phrase Practice 466",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Phrase lesson 466.",
    level: "Beginner"
  },
  // Lesson 467
  {
    id: 467,
    topic: "Clause",
    title: "Clause Practice 467",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Clause lesson 467.",
    level: "Intermediate"
  },
  // Lesson 468
  {
    id: 468,
    topic: "Sentence",
    title: "Sentence Practice 468",
    description: "Example: I practice English every day.",
    example: "I am learning Sentence lesson 468.",
    level: "Advanced"
  },
  // Lesson 469
  {
    id: 469,
    topic: "Question",
    title: "Question Practice 469",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Question lesson 469.",
    level: "Beginner"
  },
  // Lesson 470
  {
    id: 470,
    topic: "Modal Verb",
    title: "Modal Verb Practice 470",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Modal Verb lesson 470.",
    level: "Intermediate"
  },
  // Lesson 471
  {
    id: 471,
    topic: "Conditional",
    title: "Conditional Practice 471",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Conditional lesson 471.",
    level: "Advanced"
  },
  // Lesson 472
  {
    id: 472,
    topic: "Subject Verb Agreement",
    title: "Subject Verb Agreement Practice 472",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Subject Verb Agreement lesson 472.",
    level: "Beginner"
  },
  // Lesson 473
  {
    id: 473,
    topic: "Degree",
    title: "Degree Practice 473",
    description: "Example: I practice English every day.",
    example: "I am learning Degree lesson 473.",
    level: "Intermediate"
  },
  // Lesson 474
  {
    id: 474,
    topic: "Gerund",
    title: "Gerund Practice 474",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Gerund lesson 474.",
    level: "Advanced"
  },
  // Lesson 475
  {
    id: 475,
    topic: "Infinitive",
    title: "Infinitive Practice 475",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Infinitive lesson 475.",
    level: "Beginner"
  },
  // Lesson 476
  {
    id: 476,
    topic: "Phrasal Verb",
    title: "Phrasal Verb Practice 476",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Phrasal Verb lesson 476.",
    level: "Intermediate"
  },
  // Lesson 477
  {
    id: 477,
    topic: "Noun",
    title: "Noun Practice 477",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Noun lesson 477.",
    level: "Advanced"
  },
  // Lesson 478
  {
    id: 478,
    topic: "Pronoun",
    title: "Pronoun Practice 478",
    description: "Example: I practice English every day.",
    example: "I am learning Pronoun lesson 478.",
    level: "Beginner"
  },
  // Lesson 479
  {
    id: 479,
    topic: "Verb",
    title: "Verb Practice 479",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Verb lesson 479.",
    level: "Intermediate"
  },
  // Lesson 480
  {
    id: 480,
    topic: "Adjective",
    title: "Adjective Practice 480",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Adjective lesson 480.",
    level: "Advanced"
  },
  // Lesson 481
  {
    id: 481,
    topic: "Adverb",
    title: "Adverb Practice 481",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Adverb lesson 481.",
    level: "Beginner"
  },
  // Lesson 482
  {
    id: 482,
    topic: "Preposition",
    title: "Preposition Practice 482",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Preposition lesson 482.",
    level: "Intermediate"
  },
  // Lesson 483
  {
    id: 483,
    topic: "Conjunction",
    title: "Conjunction Practice 483",
    description: "Example: I practice English every day.",
    example: "I am learning Conjunction lesson 483.",
    level: "Advanced"
  },
  // Lesson 484
  {
    id: 484,
    topic: "Interjection",
    title: "Interjection Practice 484",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Interjection lesson 484.",
    level: "Beginner"
  },
  // Lesson 485
  {
    id: 485,
    topic: "Present Simple",
    title: "Present Simple Practice 485",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Present Simple lesson 485.",
    level: "Intermediate"
  },
  // Lesson 486
  {
    id: 486,
    topic: "Present Continuous",
    title: "Present Continuous Practice 486",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Present Continuous lesson 486.",
    level: "Advanced"
  },
  // Lesson 487
  {
    id: 487,
    topic: "Present Perfect",
    title: "Present Perfect Practice 487",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Present Perfect lesson 487.",
    level: "Beginner"
  },
  // Lesson 488
  {
    id: 488,
    topic: "Present Perfect Continuous",
    title: "Present Perfect Continuous Practice 488",
    description: "Example: I practice English every day.",
    example: "I am learning Present Perfect Continuous lesson 488.",
    level: "Intermediate"
  },
  // Lesson 489
  {
    id: 489,
    topic: "Past Simple",
    title: "Past Simple Practice 489",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Past Simple lesson 489.",
    level: "Advanced"
  },
  // Lesson 490
  {
    id: 490,
    topic: "Past Continuous",
    title: "Past Continuous Practice 490",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Past Continuous lesson 490.",
    level: "Beginner"
  },
  // Lesson 491
  {
    id: 491,
    topic: "Past Perfect",
    title: "Past Perfect Practice 491",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Past Perfect lesson 491.",
    level: "Intermediate"
  },
  // Lesson 492
  {
    id: 492,
    topic: "Past Perfect Continuous",
    title: "Past Perfect Continuous Practice 492",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Past Perfect Continuous lesson 492.",
    level: "Advanced"
  },
  // Lesson 493
  {
    id: 493,
    topic: "Future Simple",
    title: "Future Simple Practice 493",
    description: "Example: I practice English every day.",
    example: "I am learning Future Simple lesson 493.",
    level: "Beginner"
  },
  // Lesson 494
  {
    id: 494,
    topic: "Future Continuous",
    title: "Future Continuous Practice 494",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Future Continuous lesson 494.",
    level: "Intermediate"
  },
  // Lesson 495
  {
    id: 495,
    topic: "Future Perfect",
    title: "Future Perfect Practice 495",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Future Perfect lesson 495.",
    level: "Advanced"
  },
  // Lesson 496
  {
    id: 496,
    topic: "Future Perfect Continuous",
    title: "Future Perfect Continuous Practice 496",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Future Perfect Continuous lesson 496.",
    level: "Beginner"
  },
  // Lesson 497
  {
    id: 497,
    topic: "Article",
    title: "Article Practice 497",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Article lesson 497.",
    level: "Intermediate"
  },
  // Lesson 498
  {
    id: 498,
    topic: "Voice",
    title: "Voice Practice 498",
    description: "Example: I practice English every day.",
    example: "I am learning Voice lesson 498.",
    level: "Advanced"
  },
  // Lesson 499
  {
    id: 499,
    topic: "Narration",
    title: "Narration Practice 499",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Narration lesson 499.",
    level: "Beginner"
  },
  // Lesson 500
  {
    id: 500,
    topic: "Phrase",
    title: "Phrase Practice 500",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Phrase lesson 500.",
    level: "Intermediate"
  },
  // Lesson 501
  {
    id: 501,
    topic: "Clause",
    title: "Clause Practice 501",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Clause lesson 501.",
    level: "Advanced"
  },
  // Lesson 502
  {
    id: 502,
    topic: "Sentence",
    title: "Sentence Practice 502",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Sentence lesson 502.",
    level: "Beginner"
  },
  // Lesson 503
  {
    id: 503,
    topic: "Question",
    title: "Question Practice 503",
    description: "Example: I practice English every day.",
    example: "I am learning Question lesson 503.",
    level: "Intermediate"
  },
  // Lesson 504
  {
    id: 504,
    topic: "Modal Verb",
    title: "Modal Verb Practice 504",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Modal Verb lesson 504.",
    level: "Advanced"
  },
  // Lesson 505
  {
    id: 505,
    topic: "Conditional",
    title: "Conditional Practice 505",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Conditional lesson 505.",
    level: "Beginner"
  },
  // Lesson 506
  {
    id: 506,
    topic: "Subject Verb Agreement",
    title: "Subject Verb Agreement Practice 506",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Subject Verb Agreement lesson 506.",
    level: "Intermediate"
  },
  // Lesson 507
  {
    id: 507,
    topic: "Degree",
    title: "Degree Practice 507",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Degree lesson 507.",
    level: "Advanced"
  },
  // Lesson 508
  {
    id: 508,
    topic: "Gerund",
    title: "Gerund Practice 508",
    description: "Example: I practice English every day.",
    example: "I am learning Gerund lesson 508.",
    level: "Beginner"
  },
  // Lesson 509
  {
    id: 509,
    topic: "Infinitive",
    title: "Infinitive Practice 509",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Infinitive lesson 509.",
    level: "Intermediate"
  },
  // Lesson 510
  {
    id: 510,
    topic: "Phrasal Verb",
    title: "Phrasal Verb Practice 510",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Phrasal Verb lesson 510.",
    level: "Advanced"
  },
  // Lesson 511
  {
    id: 511,
    topic: "Noun",
    title: "Noun Practice 511",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Noun lesson 511.",
    level: "Beginner"
  },
  // Lesson 512
  {
    id: 512,
    topic: "Pronoun",
    title: "Pronoun Practice 512",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Pronoun lesson 512.",
    level: "Intermediate"
  },
  // Lesson 513
  {
    id: 513,
    topic: "Verb",
    title: "Verb Practice 513",
    description: "Example: I practice English every day.",
    example: "I am learning Verb lesson 513.",
    level: "Advanced"
  },
  // Lesson 514
  {
    id: 514,
    topic: "Adjective",
    title: "Adjective Practice 514",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Adjective lesson 514.",
    level: "Beginner"
  },
  // Lesson 515
  {
    id: 515,
    topic: "Adverb",
    title: "Adverb Practice 515",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Adverb lesson 515.",
    level: "Intermediate"
  },
  // Lesson 516
  {
    id: 516,
    topic: "Preposition",
    title: "Preposition Practice 516",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Preposition lesson 516.",
    level: "Advanced"
  },
  // Lesson 517
  {
    id: 517,
    topic: "Conjunction",
    title: "Conjunction Practice 517",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Conjunction lesson 517.",
    level: "Beginner"
  },
  // Lesson 518
  {
    id: 518,
    topic: "Interjection",
    title: "Interjection Practice 518",
    description: "Example: I practice English every day.",
    example: "I am learning Interjection lesson 518.",
    level: "Intermediate"
  },
  // Lesson 519
  {
    id: 519,
    topic: "Present Simple",
    title: "Present Simple Practice 519",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Present Simple lesson 519.",
    level: "Advanced"
  },
  // Lesson 520
  {
    id: 520,
    topic: "Present Continuous",
    title: "Present Continuous Practice 520",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Present Continuous lesson 520.",
    level: "Beginner"
  },
  // Lesson 521
  {
    id: 521,
    topic: "Present Perfect",
    title: "Present Perfect Practice 521",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Present Perfect lesson 521.",
    level: "Intermediate"
  },
  // Lesson 522
  {
    id: 522,
    topic: "Present Perfect Continuous",
    title: "Present Perfect Continuous Practice 522",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Present Perfect Continuous lesson 522.",
    level: "Advanced"
  },
  // Lesson 523
  {
    id: 523,
    topic: "Past Simple",
    title: "Past Simple Practice 523",
    description: "Example: I practice English every day.",
    example: "I am learning Past Simple lesson 523.",
    level: "Beginner"
  },
  // Lesson 524
  {
    id: 524,
    topic: "Past Continuous",
    title: "Past Continuous Practice 524",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Past Continuous lesson 524.",
    level: "Intermediate"
  },
  // Lesson 525
  {
    id: 525,
    topic: "Past Perfect",
    title: "Past Perfect Practice 525",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Past Perfect lesson 525.",
    level: "Advanced"
  },
  // Lesson 526
  {
    id: 526,
    topic: "Past Perfect Continuous",
    title: "Past Perfect Continuous Practice 526",
    description: "সহজ নিয়মটি বুঝুন এবং নিজের একটি বাক্য তৈরি করুন।",
    example: "I am learning Past Perfect Continuous lesson 526.",
    level: "Beginner"
  },
  // Lesson 527
  {
    id: 527,
    topic: "Future Simple",
    title: "Future Simple Practice 527",
    description: "এই বিষয়টি প্রতিদিনের English sentence-এ ব্যবহার করার অনুশীলন করুন।",
    example: "I am learning Future Simple lesson 527.",
    level: "Intermediate"
  },
  // Lesson 528
  {
    id: 528,
    topic: "Future Continuous",
    title: "Future Continuous Practice 528",
    description: "Example: I practice English every day.",
    example: "I am learning Future Continuous lesson 528.",
    level: "Advanced"
  },
  // Lesson 529
  {
    id: 529,
    topic: "Future Perfect",
    title: "Future Perfect Practice 529",
    description: "বাংলা থেকে English অনুবাদ করে নিয়মটি মনে রাখুন।",
    example: "I am learning Future Perfect lesson 529.",
    level: "Beginner"
  },
  // Lesson 530
  {
    id: 530,
    topic: "Future Perfect Continuous",
    title: "Future Perfect Continuous Practice 530",
    description: "ভুল উদাহরণ এবং সঠিক উদাহরণের পার্থক্য লক্ষ্য করুন।",
    example: "I am learning Future Perfect Continuous lesson 530.",
    level: "Intermediate"
  },
  // Lesson 531
