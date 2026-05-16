<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Sleek Quiz Engine</title>

<style>
* {
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    margin: 0;
    height: 100vh;
    display: flex;
    background: radial-gradient(circle at top, #1a1a1f, #0a0a0c);
    color: #eaeaea;
    overflow: hidden;
}

/* SIDEBAR */
.sidebar {
    width: 280px;
    min-width: 280px;
    background: rgba(20,20,25,0.85);
    backdrop-filter: blur(12px);
    border-right: 1px solid #2a2a2a;
    padding: 15px;
    display: flex;
    flex-direction: column;
    overflow-y: auto;
}

.title {
    font-size: 13px;
    color: #aaa;
    margin-bottom: 10px;
}

.quiz-item {
    padding: 10px;
    margin: 6px 0;
    background: #1c1c22;
    border-radius: 8px;
    cursor: pointer;
    display: flex;
    justify-content: space-between;
}

.quiz-item:hover {
    background: #2a2a33;
}

.danger-btn {
    margin-top: 10px;
    padding: 10px;
    border-radius: 10px;
    border: none;
    background: #ff3b3b;
    color: white;
    cursor: pointer;
}

/* MAIN */
.main {
    flex: 1;
    display: flex;
    flex-direction: column;
    min-width: 0;
}

.topbar {
    padding: 15px;
    border-bottom: 1px solid #2a2a2a;
    background: rgba(20,20,25,0.6);
    backdrop-filter: blur(10px);
    font-size: 14px;
    color: #bbb;
}

.content {
    flex: 1;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

/* CARD */
.card {
    width: min(720px, 92%);
    background: rgba(30,30,40,0.7);
    border: 1px solid #333;
    border-radius: 16px;
    padding: 25px;
    box-shadow: 0 0 25px rgba(0,0,0,0.4);
    transition: 0.2s;
}

/* QUESTION */
.question {
    font-size: 18px;
    margin-bottom: 18px;
}

/* OPTIONS */
.option {
    background: #222;
    padding: 10px;
    margin: 8px 0;
    border-radius: 10px;
    cursor: pointer;
    transition: 0.15s;
}

.option:hover {
    background: #333;
}

/* INPUT */
input.answer-box {
    width: 100%;
    padding: 10px;
    border-radius: 10px;
    background: #1b1b1b;
    border: 1px solid #333;
    color: white;
}

/* HUD */
.hud {
    position: fixed;
    top: 10px;
    right: 10px;
    background: rgba(20,20,25,0.85);
    border: 1px solid #333;
    padding: 10px 14px;
    border-radius: 12px;
    font-size: 13px;
    color: #ddd;
}

/* FLASH */
@keyframes flashRed {
    0% { background: transparent; }
    40% { background: rgba(255,0,0,0.25); }
    100% { background: transparent; }
}

@keyframes flashGreen {
    0% { background: transparent; }
    40% { background: rgba(0,255,0,0.25); }
    100% { background: transparent; }
}

.flash-red { animation: flashRed 0.4s; }
.flash-green { animation: flashGreen 0.4s; }

</style>
</head>

<body>

<div class="hud" id="hud">
Score: 0 | Mistakes: 0 | Progress: 0%
</div>

<!-- SIDEBAR -->
<div class="sidebar">
    <div class="title">📁 Quiz Library</div>

    <div id="quizList"></div>

    <input type="file" id="upload" accept=".json"/>

    <button class="danger-btn" onclick="clearAll()">🗑 Clear All</button>
</div>

<!-- MAIN -->
<div class="main">
    <div class="topbar">Sleek Quiz Engine</div>

    <div class="content">
        <div class="card" id="card">
            <h2>Upload or select a quiz</h2>
        </div>
    </div>
</div>

<script>

let quizzes = [];
let current = null;
let i = 0;

let score = 0;
let wrong = 0;

/* LOAD */
function load() {
    try {
        quizzes = JSON.parse(localStorage.getItem("quizzes")) || [];
    } catch {
        quizzes = [];
    }
    render();
}
load();

/* SAVE */
function save() {
    localStorage.setItem("quizzes", JSON.stringify(quizzes));
}

/* HUD */
function hud() {
    const total = current ? current.questions.length : 0;
    const progress = total ? Math.round((i / total) * 100) : 0;

    document.getElementById("hud").innerText =
        `Score: ${score} | Mistakes: ${wrong} | Progress: ${progress}%`;
}

/* RENDER LIST */
function render() {
    const list = document.getElementById("quizList");
    list.innerHTML = "";

    quizzes.forEach((q, idx) => {
        const div = document.createElement("div");
        div.className = "quiz-item";

        const title = document.createElement("span");
        title.innerText = q.title || "Untitled";
        title.onclick = () => start(idx);

        const del = document.createElement("button");
        del.innerText = "✖";
        del.style.background = "transparent";
        del.style.border = "none";
        del.style.color = "#ff5c5c";
        del.onclick = (e) => {
            e.stopPropagation();
            quizzes.splice(idx, 1);
            save();
            render();
        };

        div.appendChild(title);
        div.appendChild(del);

        list.appendChild(div);
    });
}

/* UPLOAD */
document.getElementById("upload").onchange = e => {
    const reader = new FileReader();

    reader.onload = ev => {
        try {
            const quiz = JSON.parse(ev.target.result);

            if (!quiz.questions || !Array.isArray(quiz.questions)) {
                alert("Invalid quiz format");
                return;
            }

            quizzes.push(quiz);
            save();
            render();

            start(quizzes.length - 1);

        } catch {
            alert("Invalid JSON");
        }
    };

    reader.readAsText(e.target.files[0]);
};

/* START */
function start(idx) {
    const qz = quizzes[idx];

    if (!qz || !Array.isArray(qz.questions)) {
        alert("Broken quiz");
        return;
    }

    current = qz;
    i = 0;
    score = 0;
    wrong = 0;

    show();
}

/* NORMALIZE */
function norm(x) {
    return String(x).toLowerCase().trim();
}

/* FLASH */
function flash(type) {
    const card = document.getElementById("card");
    card.classList.add(type);
    setTimeout(() => card.classList.remove(type), 400);
}

/* SHOW */
function show() {
    const card = document.getElementById("card");

    if (!current) {
        card.innerHTML = "<h2>Select a quiz</h2>";
        return;
    }

    const q = current.questions[i];

    if (!q) {
        card.innerHTML = `
            <h2>Finished 🎉</h2>
            <p>Score: ${score}</p>
            <p>Mistakes: ${wrong}</p>
        `;
        hud();
        return;
    }

    let html = `<div class="question">Q${i+1}: ${q.question}</div>`;

    if (q.type === "mcq") {
        q.choices.forEach(c => {
            html += `<div class="option" onclick="answer('${c}')">${c}</div>`;
        });
    }

    if (q.type === "tf") {
        html += `
            <div class="option" onclick="answer(true)">True</div>
            <div class="option" onclick="answer(false)">False</div>
        `;
    }

    if (q.type === "id") {
        html += `
            <input class="answer-box" id="ans"/>
            <div class="option" onclick="answer(document.getElementById('ans').value)">Submit</div>
        `;
    }

    card.innerHTML = html;
    hud();
}

/* ANSWER */
function answer(val) {
    const q = current.questions[i];

    let correct = typeof q.answer === "string"
        ? norm(val) === norm(q.answer)
        : val === q.answer;

    if (correct) {
        score++;
        flash("flash-green");
    } else {
        wrong++;
        flash("flash-red");
    }

    i++;
    show();
}

/* CLEAR */
function clearAll() {
    quizzes = [];
    current = null;
    localStorage.removeItem("quizzes");
    render();
    show();
}

</script>

</body>
</html>
