<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Quiz Engine FIXED</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
    margin: 0;
    font-family: Arial;
    display: flex;
    height: 100vh;
    background: #0d0d10;
    color: white;
}

/* SIDEBAR */
#sidebar {
    width: 260px;
    background: #15151a;
    padding: 10px;
    overflow-y: auto;
    border-right: 1px solid #222;
}

.quiz {
    padding: 10px;
    margin: 5px 0;
    background: #222;
    cursor: pointer;
    border-radius: 6px;
}

.quiz:hover { background: #333; }

/* MAIN */
#main {
    flex: 1;
    display: flex;
    flex-direction: column;
}

#top {
    padding: 10px;
    background: #15151a;
    border-bottom: 1px solid #222;
}

#card {
    flex: 1;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

.box {
    width: 600px;
    background: #1c1c22;
    padding: 20px;
    border-radius: 10px;
}

/* OPTIONS */
.opt {
    padding: 10px;
    margin: 6px 0;
    background: #2a2a33;
    border-radius: 6px;
    cursor: pointer;
}

.opt:hover {
    background: #3a3a44;
}

/* FLASH */
.flash-red { background: rgba(255,0,0,0.25); }
.flash-green { background: rgba(0,255,0,0.25); }

</style>
</head>

<body>

<div id="sidebar">
    <h3>Quizzes</h3>
    <input type="file" id="file">

    <div id="list"></div>

    <button onclick="clearAll()">Clear All</button>
</div>

<div id="main">
    <div id="top">Quiz Engine (Debug Mode ON)</div>
    <div id="card"><div class="box">Upload a quiz JSON</div></div>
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

/* RENDER LIST */
function render() {
    const list = document.getElementById("list");
    list.innerHTML = "";

    quizzes.forEach((q, index) => {
        const div = document.createElement("div");
        div.className = "quiz";
        div.innerText = q.title || "Untitled";

        div.onclick = () => start(index);

        list.appendChild(div);
    });
}

/* FILE UPLOAD */
document.getElementById("file").onchange = e => {
    const reader = new FileReader();

    reader.onload = ev => {
        try {
            const quiz = JSON.parse(ev.target.result);

            console.log("Loaded quiz:", quiz);

            if (!quiz.questions) {
                alert("Invalid quiz (no questions)");
                return;
            }

            quizzes.push(quiz);
            save();
            render();

            start(quizzes.length - 1);

        } catch (err) {
            alert("Invalid JSON file");
            console.error(err);
        }
    };

    reader.readAsText(e.target.files[0]);
};

/* START QUIZ */
function start(index) {
    current = quizzes[index];
    i = 0;
    score = 0;
    wrong = 0;

    console.log("Starting quiz:", current);

    show();
}

/* SHOW QUESTION (SAFE RENDER) */
function show() {
    const card = document.getElementById("card");

    if (!current) {
        card.innerHTML = "<div class='box'>No quiz selected</div>";
        return;
    }

    const q = current.questions[i];

    if (!q) {
        card.innerHTML = `
            <div class="box">
                <h2>Done</h2>
                <p>Score: ${score}</p>
                <p>Wrong: ${wrong}</p>
            </div>
        `;
        return;
    }

    let html = `<div class="box">
        <h3>Q${i+1}: ${q.question}</h3>
    `;

    if (q.type === "mcq") {
        q.choices.forEach(choice => {
            html += `<div class="opt" onclick="answer('${choice}')">${choice}</div>`;
        });
    }

    if (q.type === "tf") {
        html += `
            <div class="opt" onclick="answer(true)">True</div>
            <div class="opt" onclick="answer(false)">False</div>
        `;
    }

    if (q.type === "id") {
        html += `
            <input id="input" placeholder="answer"/>
            <button onclick="answer(document.getElementById('input').value)">Submit</button>
        `;
    }

    html += `</div>`;
    card.innerHTML = html;
}

/* ANSWER */
function answer(val) {
    const q = current.questions[i];

    console.log("Answer:", val, "Correct:", q.answer);

    let correct = false;

    if (typeof q.answer === "string") {
        correct = String(val).toLowerCase().trim() === q.answer.toLowerCase().trim();
    } else {
        correct = val === q.answer;
    }

    const box = document.querySelector(".box");

    if (correct) {
        score++;
        box.classList.add("flash-green");
    } else {
        wrong++;
        box.classList.add("flash-red");
    }

    setTimeout(() => {
        box.classList.remove("flash-green", "flash-red");
        i++;
        show();
    }, 300);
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
