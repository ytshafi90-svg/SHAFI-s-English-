<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Shafi's English</title>

<style>

*{
    box-sizing:border-box;
    margin:0;
    padding:0;
}

body{
    font-family:Arial, sans-serif;
    background:#07111f;
    color:#fff;
}

/* INTRO */

#intro{
    position:fixed;
    inset:0;
    z-index:100;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    background:linear-gradient(
        135deg,
        #07111f,
        #12385a,
        #07111f
    );
}

.intro-box{
    padding:30px;
}

.logo{
    width:90px;
    height:90px;
    margin:auto;
    border-radius:25px;
    display:flex;
    align-items:center;
    justify-content:center;
    background:linear-gradient(
        135deg,
        #5eead4,
        #60a5fa
    );
    color:#07111f;
    font-size:45px;
    font-weight:bold;
}

.intro-box h1{
    margin-top:20px;
    font-size:35px;
}

.intro-box p{
    margin:12px 0 25px;
    color:#a9b7c9;
}

.start-btn{
    padding:14px 25px;
    border:none;
    border-radius:15px;
    background:linear-gradient(
        135deg,
        #5eead4,
        #60a5fa
    );
    color:#07111f;
    font-weight:bold;
    cursor:pointer;
    font-size:16px;
}

/* HEADER */

header{
    position:sticky;
    top:0;
    z-index:50;
    background:#07111fee;
    backdrop-filter:blur(15px);
    border-bottom:1px solid #ffffff15;
}

.nav{
    max-width:1200px;
    margin:auto;
    padding:15px;
    display:flex;
    align-items:center;
    gap:15px;
}

.logo-text{
    font-size:22px;
    font-weight:bold;
    white-space:nowrap;
}

.logo-text span{
    color:#5eead4;
}

.search{
    flex:1;
    padding:12px;
    border-radius:12px;
    border:1px solid #ffffff20;
    background:#0d1c2e;
    color:white;
    outline:none;
}

.menu{
    max-width:1200px;
    margin:auto;
    display:flex;
    gap:8px;
    overflow-x:auto;
    padding:0 15px 12px;
}

.menu button{
    white-space:nowrap;
    padding:9px 14px;
    border-radius:10px;
    border:1px solid #ffffff15;
    background:#0d1c2e;
    color:#ddd;
    cursor:pointer;
}

.menu button.active{
    color:#5eead4;
    border-color:#5eead4;
}

/* MAIN */

.container{
    max-width:1200px;
    margin:auto;
    padding:25px 15px;
}

.page{
    display:none;
}

.page.active{
    display:block;
}

/* HERO */

.hero{
    padding:30px;
    border-radius:25px;
    background:linear-gradient(
        135deg,
        #112b48,
        #0b1727
    );
    border:1px solid #ffffff15;
}

.hero h2{
    font-size:40px;
    margin:10px 0;
}

.hero p{
    color:#a9b7c9;
    line-height:1.7;
}

.tag{
    color:#5eead4;
    font-weight:bold;
}

/* STATS */

.stats{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:12px;
    margin-top:20px;
}

.stat{
    background:#07111f99;
    border:1px solid #ffffff15;
    padding:15px;
    border-radius:15px;
}

.stat b{
    font-size:25px;
}

.stat small{
    display:block;
    color:#a9b7c9;
    margin-top:5px;
}

/* CARDS */

.grid{
    display:grid;
    grid-template-columns:
    repeat(auto-fit,minmax(230px,1fr));
    gap:15px;
    margin-top:20px;
}

.card{
    background:#0e1d31;
    border:1px solid #ffffff12;
    padding:20px;
    border-radius:18px;
}

.card h3{
    margin-bottom:10px;
}

.card p{
    color:#a9b7c9;
    line-height:1.7;
}

.card button{
    margin-top:15px;
    border:none;
    border-radius:10px;
    padding:10px 14px;
    background:#17384d;
    color:#5eead4;
    cursor:pointer;
    font-weight:bold;
}

/* VOCAB */

.tools{
    display:flex;
    gap:10px;
    flex-wrap:wrap;
    margin:20px 0;
}

.tools input,
.tools select{
    background:#0d1c2e;
    color:white;
    border:1px solid #ffffff20;
    padding:11px;
    border-radius:10px;
}

.vocab-grid{
    display:grid;
    grid-template-columns:
    repeat(auto-fit,minmax(250px,1fr));
    gap:12px;
}

.word{
    background:#0e1d31;
    padding:17px;
    border-radius:17px;
    border:1px solid #ffffff12;
}

.word-top{
    display:flex;
    justify-content:space-between;
}

.word-name{
    font-size:21px;
    font-weight:bold;
}

.meaning{
    margin-top:5px;
}

.pronunciation{
    color:#a9b7c9;
    font-size:13px;
    margin-top:7px;
}

.badge{
    display:inline-block;
    margin-top:8px;
    padding:5px 8px;
    border-radius:15px;
    background:#19324a;
    color:#5eead4;
    font-size:11px;
}

.listen{
    width:38px;
    height:38px;
    border:none;
    border-radius:50%;
    background:#17384d;
    color:#5eead4;
    cursor:pointer;
}

/* TABLE */

table{
    width:100%;
    border-collapse:collapse;
    margin-top:15px;
}

th,
td{
    border:1px solid #ffffff20;
    padding:10px;
    text-align:left;
}

th{
    color:#5eead4;
}

/* QUIZ */

.quiz{
    max-width:750px;
    margin:20px auto;
    background:#0e1d31;
    border-radius:20px;
    padding:25px;
}

.option{
    width:100%;
    padding:13px;
    margin:7px 0;
    background:#102035;
    color:white;
    border:1px solid #ffffff15;
    border-radius:10px;
    text-align:left;
    cursor:pointer;
}

.correct{
    background:#07543f !important;
}

.wrong{
    background:#5a2030 !important;
}

.score{
    font-size:30px;
    color:#fbbf24;
    font-weight:bold;
}

/* FOOTER */

footer{
    text-align:center;
    color:#71849b;
    padding:40px 10px;
}

/* MOBILE */

@media(max-width:700px){

    .nav{
        flex-wrap:wrap;
    }

    .logo-text{
        width:100%;
    }

    .stats{
        grid-template-columns:repeat(2,1fr);
    }

    .hero h2{
        font-size:28px;
    }

}

</style>
</head>

<body>


<!-- INTRO -->

<div id="intro">

    <div class="intro-box">

        <div class="logo">A</div>

        <h1>
            মজায় মজায় English শিখুন
        </h1>

        <p>
            Learn • Practice • Speak • Succeed
        </p>

        <button
            class="start-btn"
            onclick="startLearning()"
        >
            Start Learning 🚀
        </button>

    </div>

</div>


<!-- APP -->

<div id="app">


<header>

    <div class="nav">

        <div class="logo-text">
            Shafi's <span>English</span>
        </div>

        <input
            id="globalSearch"
            class="search"
            type="text"
            placeholder="Search English word..."
        >

    </div>


    <div class="menu">

        <button
            class="active"
            onclick="showPage('home',this)"
        >
            🏠 Home
        </button>

        <button
            onclick="showPage('grammar',this)"
        >
            📚 Grammar
        </button>

        <button
            onclick="showPage('vocabulary',this)"
        >
            🧠 500 Vocabulary
        </button>

        <button
            onclick="showPage('spoken',this)"
        >
            🗣️ Spoken English
        </button>

        <button
            onclick="showPage('writing',this)"
        >
            ✍️ Writing
        </button>

        <button
            onclick="showPage('quiz',this)"
        >
            🏆 Quiz
        </button>

    </div>

</header>


<main class="container">


<!-- HOME -->

<section
    id="home"
    class="page active"
>

    <div class="hero">

        <div class="tag">
            ✨ Learn English the Fun Way
        </div>

        <h2>
            মজায় মজায় English শিখুন
        </h2>

        <p>
            Grammar, Vocabulary, Spoken English,
            Writing এবং Quiz — English শেখার
            গুরুত্বপূর্ণ সব বিষয় এক জায়গায়।
        </p>


        <div class="stats">

            <div class="stat">
                <b>500</b>
                <small>Vocabulary</small>
            </div>

            <div class="stat">
                <b>12</b>
                <small>Tenses</small>
            </div>

            <div class="stat">
                <b>8</b>
                <small>Parts of Speech</small>
            </div>

            <div class="stat">
                <b>Quiz</b>
                <small>Practice</small>
            </div>

        </div>

    </div>


    <div class="grid">

        <div class="card">

            <h3>
                📚 Grammar
            </h3>

            <p>
                Parts of Speech, Tense,
                Voice, Narration, Clause,
                Degree এবং আরও অনেক কিছু।
            </p>

            <button onclick="openPage('grammar')">
                Learn →
            </button>

        </div>


        <div class="card">

            <h3>
                🧠 500 Vocabulary
            </h3>

            <p>
                English word, বাংলা অর্থ,
                উচ্চারণ এবং example sentence।
            </p>

            <button onclick="openPage('vocabulary')">
                Learn →
            </button>

        </div>


        <div class="card">

            <h3>
                🗣️ Spoken English
            </h3>

            <p>
                দৈনন্দিন জীবনে ব্যবহৃত
                English sentence practice করুন।
            </p>

            <button onclick="openPage('spoken')">
                Speak →
            </button>

        </div>


        <div class="card">

            <h3>
                🏆 English Quiz
            </h3>

            <p>
                আপনার English knowledge
                পরীক্ষা করুন।
            </p>

            <button onclick="openPage('quiz')">
                Start →
            </button>

        </div>

    </div>

</section>


<!-- GRAMMAR -->

<section
    id="grammar"
    class="page"
>

    <div class="hero">

        <div class="tag">
            📚 Grammar Academy
        </div>

        <h2>
            English Grammar
        </h2>

        <p>
            সহজ বাংলা explanation এবং
            English examples সহ।
        </p>

    </div>

    <div
        id="grammarGrid"
        class="grid"
    ></div>

</section>


<!-- VOCABULARY -->

<section
    id="vocabulary"
    class="page"
>

    <div class="hero">

        <div class="tag">
            🧠 Vocabulary Lab
        </div>

        <h2>
            500 Essential Vocabulary
        </h2>

        <p>
            Meaning + Pronunciation +
            Part of Speech + Example
        </p>

    </div>


    <div class="tools">

        <input
            id="vocabSearch"
            placeholder="Search vocabulary..."
        >

        <select id="posFilter">

            <option value="all">
                All Parts of Speech
            </option>

            <option value="noun">
                Noun
            </option>

            <option value="verb">
                Verb
            </option>

            <option value="adjective">
                Adjective
            </option>

            <option value="adverb">
                Adverb
            </option>

        </select>

    </div>


    <div
        id="vocabGrid"
        class="vocab-grid"
    ></div>

</section>


<!-- SPOKEN -->

<section
    id="spoken"
    class="page"
>

    <div class="hero">

        <div class="tag">
            🗣️ Spoken English
        </div>

        <h2>
            Speak English With Confidence
        </h2>

        <p>
            প্রতিদিনের কথোপকথনের
            practical sentence।
        </p>

    </div>


    <div
        id="spokenGrid"
        class="grid"
    ></div>

</section>


<!-- WRITING -->

<section
    id="writing"
    class="page"
>

    <div class="hero">

        <div class="tag">
            ✍️ Writing Zone
        </div>

        <h2>
            English Writing
        </h2>

        <p>
            Paragraph, Application,
            Email, Essay এবং Story।
        </p>

    </div>


    <div
        id="writingGrid"
        class="grid"
    ></div>

</section>


<!-- QUIZ -->

<section
    id="quiz"
    class="page"
>

    <div class="hero">

        <div class="tag">
            🏆 Practice Arena
        </div>

        <h2>
            Test Your English
        </h2>

        <p>
            প্রশ্নের উত্তর দিন এবং
            আপনার score দেখুন।
        </p>

    </div>


    <div
        id="quizBox"
        class="quiz"
    ></div>

</section>


<footer>

    Made with ❤️ for English Learners

    <br><br>

    <b>
        Shafi's English
    </b>

</footer>


</main>

</div>


<script>

/* ================================
   START WEBSITE
================================ */

function startLearning(){

    document.getElementById("intro").style.display="none";

    document.getElementById("app").style.display="block";

}


/* ================================
   PAGE NAVIGATION
================================ */

function showPage(id,button){

    document
        .querySelectorAll(".page")
        .forEach(page=>{
            page.classList.remove("active");
        });

    document
        .getElementById(id)
        .classList.add("active");


    document
        .querySelectorAll(".menu button")
        .forEach(btn=>{
            btn.classList.remove("active");
        });


    button.classList.add("active");

    window.scrollTo(0,0);

}


function openPage(id){

    const button =
        [...document.querySelectorAll(".menu button")]
        .find(btn =>
            btn.getAttribute("onclick")
            .includes("'" + id + "'")
        );

    showPage(id,button);

}


/* ================================
   TEXT TO SPEECH
================================ */

function speak(text){

    if(!window.speechSynthesis){

        alert("Your browser does not support speech.");

        return;
    }

    speechSynthesis.cancel();

    const speech =
        new SpeechSynthesisUtterance(text);

    speech.lang="en-US";

    speech.rate=0.8;

    speechSynthesis.speak(speech);

}


/* ================================
   GRAMMAR
================================ */

const grammar=[

[
"Parts of Speech",
"Noun, Pronoun, Verb, Adjective, Adverb, Preposition, Conjunction এবং Interjection।"
],

[
"12 Tenses",
"Present, Past এবং Future-এর Simple, Continuous, Perfect এবং Perfect Continuous form।"
],

[
"Sentence",
"Assertive, Interrogative, Imperative, Optative এবং Exclamatory sentence।"
],

[
"WH Questions",
"Who, What, When, Where, Why, Which, Whose, Whom এবং How।"
],

[
"Articles",
"A, An এবং The-এর সঠিক ব্যবহার।"
],

[
"Subject Verb Agreement",
"He plays. They play. She does her homework."
],

[
"Voice",
"Active Voice থেকে Passive Voice এবং Passive থেকে Active।"
],

[
"Narration",
"Direct Speech থেকে Indirect Speech।"
],

[
"Phrase and Clause",
"Phrase এবং Clause-এর পার্থক্য ও ব্যবহার।"
],

[
"Simple Compound Complex",
"তিন ধরনের sentence structure।"
],

[
"Degree",
"Positive, Comparative এবং Superlative Degree।"
],

[
"Modal Verbs",
"Can, Could, May, Might, Must, Should এবং Would।"
],

[
"Conditional",
"If clause এবং conditional sentence।"
],

[
"Gerund and Infinitive",
"I enjoy reading. I want to learn English."
],

[
"Phrasal Verbs",
"Give up, look after, find out, carry on ইত্যাদি।"
],

[
"Synonym and Antonym",
"একই অর্থ এবং বিপরীত অর্থের শব্দ।"
]

];


function loadGrammar(){

    const grid =
        document.getElementById("grammarGrid");

    grid.innerHTML="";


    grammar.forEach((item,index)=>{

        grid.innerHTML += `

        <div class="card">

            <h3>
                ${index+1}. ${item[0]}
            </h3>

            <p>
                ${item[1]}
            </p>

            <button
                onclick="showGrammar(${index})"
            >
                Open Lesson →
            </button>

        </div>

        `;

    });

}


function showGrammar(index){

    const item=grammar[index];

    document.getElementById("grammarGrid").innerHTML=`

        <button
            onclick="loadGrammar()"
            style="
            padding:10px 15px;
            border:none;
            border-radius:10px;
            background:#17384d;
            color:#5eead4;
            cursor:pointer;
            "
        >
            ← Back
        </button>

        <div class="card">

            <h2>
                ${item[0]}
            </h2>

            <p style="margin-top:15px">
                ${item[1]}
            </p>

            <br>

            <h3>
                Example
            </h3>

            <p>
                I am learning English.
            </p>

        </div>

    `;

}


/* ================================
   500 VOCABULARY
================================ */

const vocabulary=[

["accept","গ্রহণ করা","অ্যাকসেপ্ট","verb"],
["achieve","অর্জন করা","অ্যাচিভ","verb"],
["answer","উত্তর","আনসার","noun"],
["arrive","পৌঁছানো","অ্যারাইভ","verb"],
["ask","জিজ্ঞাসা করা","আস্ক","verb"],
["begin","শুরু করা","বিগিন","verb"],
["believe","বিশ্বাস করা","বিলিভ","verb"],
["bring","আনা","ব্রিং","verb"],
["build","নির্মাণ করা","বিল্ড","verb"],
["buy","কেনা","বাই","verb"],
["change","পরিবর্তন করা","চেঞ্জ","verb"],
["choose","বেছে নেওয়া","চুজ","verb"],
["clean","পরিষ্কার করা","ক্লিন","verb"],
["close","বন্ধ করা","ক্লোজ","verb"],
["come","আসা","কাম","verb"],
["continue","চালিয়ে যাওয়া","কন্টিনিউ","verb"],
["cook","রান্না করা","কুক","verb"],
["create","তৈরি করা","ক্রিয়েট","verb"],
["decide","সিদ্ধান্ত নেওয়া","ডিসাইড","verb"],
["develop","উন্নত করা","ডেভেলপ","verb"],
["drink","পান করা","ড্রিঙ্ক","verb"],
["drive","গাড়ি চালানো","ড্রাইভ","verb"],
["eat","খাওয়া","ইট","verb"],
["enjoy","উপভোগ করা","এনজয়","verb"],
["explain","ব্যাখ্যা করা","এক্সপ্লেইন","verb"],
["feel","অনুভব করা","ফিল","verb"],
["find","খুঁজে পাওয়া","ফাইন্ড","verb"],
["finish","শেষ করা","ফিনিশ","verb"],
["follow","অনুসরণ করা","ফলো","verb"],
["forget","ভুলে যাওয়া","ফরগেট","verb"],
["get","পাওয়া","গেট","verb"],
["give","দেওয়া","গিভ","verb"],
["go","যাওয়া","গো","verb"],
["grow","বেড়ে ওঠা","গ্রো","verb"],
["help","সাহায্য করা","হেল্প","verb"],
["keep","রাখা","কিপ","verb"],
["know","জানা","নো","verb"],
["learn","শেখা","লার্ন","verb"],
["leave","ত্যাগ করা","লিভ","verb"],
["listen","শোনা","লিসেন","verb"],
["live","বাস করা","লিভ","verb"],
["look","তাকানো","লুক","verb"],
["make","তৈরি করা","মেক","verb"],
["meet","সাক্ষাৎ করা","মিট","verb"],
["move","সরানো","মুভ","verb"],
["need","প্রয়োজন হওয়া","নিড","verb"],
["open","খোলা","ওপেন","verb"],
["pay","পরিশোধ করা","পে","verb"],
["play","খেলা","প্লে","verb"],
["practice","অনুশীলন করা","প্র্যাকটিস","verb"],
["read","পড়া","রিড","verb"],
["remember","মনে রাখা","রিমেম্বার","verb"],
["run","দৌড়ানো","রান","verb"],
["say","বলা","সে","verb"],
["see","দেখা","সি","verb"],
["send","পাঠানো","সেন্ড","verb"],
["show","দেখানো","শো","verb"],
["sit","বসা","সিট","verb"],
["sleep","ঘুমানো","স্লিপ","verb"],
["speak","কথা বলা","স্পিক","verb"],
["start","শুরু করা","স্টার্ট","verb"],
["stay","থাকা","স্টে","verb"],
["stop","থামা","স্টপ","verb"],
["study","পড়াশোনা করা","স্টাডি","verb"],
["take","নেওয়া","টেক","verb"],
["teach","শেখানো","টিচ","verb"],
["tell","বলা","টেল","verb"],
["think","চিন্তা করা","থিঙ্ক","verb"],
["travel","ভ্রমণ করা","ট্রাভেল","verb"],
["try","চেষ্টা করা","ট্রাই","verb"],
["understand","বোঝা","আন্ডারস্ট্যান্ড","verb"],
["use","ব্যবহার করা","ইউজ","verb"],
["visit","পরিদর্শন করা","ভিজিট","verb"],
["wait","অপেক্ষা করা","ওয়েট","verb"],
["walk","হাঁটা","ওয়াক","verb"],
["want","চাওয়া","ওয়ান্ট","verb"],
["watch","দেখা","ওয়াচ","verb"],
["win","জেতা","উইন","verb"],
["work","কাজ করা","ওয়ার্ক","verb"],
["write","লেখা","রাইট","verb"],

["adult","প্রাপ্তবয়স্ক","অ্যাডাল্ট","noun"],
["baby","শিশু","বেবি","noun"],
["brother","ভাই","ব্রাদার","noun"],
["child","শিশু","চাইল্ড","noun"],
["friend","বন্ধু","ফ্রেন্ড","noun"],
["girl","মেয়ে","গার্ল","noun"],
["father","বাবা","ফাদার","noun"],
["mother","মা","মাদার","noun"],
["parent","অভিভাবক","প্যারেন্ট","noun"],
["sister","বোন","সিস্টার","noun"],
["son","ছেলে","সান","noun"],
["daughter","মেয়ে","ডটার","noun"],
["student","শিক্ষার্থী","স্টুডেন্ট","noun"],
["teacher","শিক্ষক","টিচার","noun"],
["book","বই","বুক","noun"],
["school","বিদ্যালয়","স্কুল","noun"],
["lesson","পাঠ","লেসন","noun"],
["grammar","ব্যাকরণ","গ্রামার","noun"],
["questi
