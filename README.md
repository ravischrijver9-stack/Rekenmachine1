
<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Geheime Rekenmachine</title>
<script src="https://cdn.tailwindcss.com"></script>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">

<style>
:root {
    --primary-color: #3b82f6;
    --background-color: #f3f4f6;
    --card-color: #ffffff;
    --text-color: #1f2937;
    --shadow: 0 10px 15px -3px rgba(0,0,0,0.1),0 4px 6 -2px rgba(0,0,0,0.05);
}
body {
    font-family: 'Inter', sans-serif;
    background-color: var(--background-color);
    color: var(--text-color);
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
    margin:0;
    padding:20px;
}
.calculator-container {
    width:100%;
    max-width:400px;
    background-color:var(--card-color);
    border-radius:1.5rem;
    box-shadow:var(--shadow);
    padding:20px;
    transition:all 0.5s ease-in-out;
    border:2px solid var(--primary-color);
}
.display-screen {
    background-color:#e5e7eb;
    color:var(--text-color);
    font-size:2.5rem;
    text-align:right;
    padding:1rem;
    border-radius:0.75rem;
    margin-bottom:20px;
    width:100%;
    height:80px;
    line-height:1;
    box-shadow:inset 0 2px 4px rgba(0,0,0,0.1);
}
.buttons-grid {
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:12px;
}
.calc-button {
    background-color:#f9fafb;
    color:var(--text-color);
    border:none;
    padding:1.5rem 1rem;
    font-size:1.5rem;
    border-radius:0.75rem;
    cursor:pointer;
    transition: background-color 0.15s, transform 0.1s, box-shadow 0.15s;
    box-shadow:0 3px 0 #d1d5db;
}
.calc-button:hover { background-color:#e5e7eb; transform:translateY(-1px);}
.calc-button:active { transform:translateY(3px); box-shadow:none;}
.operator { background-color:#dbeafe; color:var(--primary-color); box-shadow:0 3px 0 #93c5fd;}
.operator:hover { background-color:#bfdbfe;}
.equals { background-color:var(--primary-color); color:white; box-shadow:0 3px 0 #1e40af;}
.equals:hover { background-color:#2563eb;}
.clear { background-color:#fee2e2; color:#ef4444; box-shadow:0 3px 0 #fca5a5;}
.clear:hover { background-color:#fecaca;}
.notes-container {
    width:100%;
    height:100%;
    display:none;
    flex-direction:column;
    gap:15px;
    padding:1rem;
    background-color:#fef3c7;
    border-radius:1rem;
    border:3px dashed #f59e0b;
}
.notes-container h2 {
    font-size:1.75rem;
    color:#b45309;
    border-bottom:2px solid #fcd34d;
    padding-bottom:5px;
}
#secret-notes {
    width:100%;
    height:300px;
    min-height:250px;
    padding:15px;
    border:1px solid #f59e0b;
    border-radius:0.5rem;
    font-size:1rem;
    background-color:#fffbeb;
    resize:vertical;
    transition:all 0.3s ease;
}
#secret-notes:focus {
    outline:2px solid #f59e0b;
    box-shadow:0 0 0 4px rgba(253,186,116,0.4);
}
#toast-container {
    position:fixed;
    bottom:20px;
    right:20px;
    z-index:1000;
    display:flex;
    flex-direction:column;
    gap:10px;
}
.toast {
    padding:10px 15px;
    border-radius:8px;
    box-shadow:0 4px 6px rgba(0,0,0,0.1);
    color:white;
    font-weight:600;
    opacity:0;
    transition:opacity 0.3s, transform 0.3s;
    transform:translateX(100%);
}
.toast.show { opacity:1; transform:translateX(0);}
.toast.success { background-color:#10b981;}
.toast.error { background-color:#ef4444;}
.toast.info { background-color:#3b82f6;}
@media(max-width:600px){
    body{padding:10px;}
    .calculator-container{border-radius:1rem;padding:15px;}
    .display-screen{font-size:2rem;height:70px;}
    .calc-button{padding:1.2rem 0.5rem;font-size:1.3rem;}
}
</style>
</head>
<body>
<div class="calculator-container" id="main-container">
    <div id="calculator-view">
        <input type="text" id="display" class="display-screen" value="0" readonly>
        <div class="buttons-grid">
            <button class="calc-button clear" onclick="clearDisplay()">AC</button>
            <button class="calc-button operator" onclick="appendToDisplay('(')">(</button>
            <button class="calc-button operator" onclick="appendToDisplay(')')">)</button>
            <button class="calc-button operator" onclick="appendToDisplay('/')">/</button>

            <button class="calc-button" onclick="appendToDisplay('7')">7</button>
            <button class="calc-button" onclick="appendToDisplay('8')">8</button>
            <button class="calc-button" onclick="appendToDisplay('9')">9</button>
            <button class="calc-button operator" onclick="appendToDisplay('*')">x</button>

            <button class="calc-button" onclick="appendToDisplay('4')">4</button>
            <button class="calc-button" onclick="appendToDisplay('5')">5</button>
            <button class="calc-button" onclick="appendToDisplay('6')">6</button>
            <button class="calc-button operator" onclick="appendToDisplay('-')">-</button>

            <button class="calc-button" onclick="appendToDisplay('1')">1</button>
            <button class="calc-button" onclick="appendToDisplay('2')">2</button>
            <button class="calc-button" onclick="appendToDisplay('3')">3</button>
            <button class="calc-button operator" onclick="appendToDisplay('+')">+</button>

            <button class="calc-button" onclick="changeSign()">+/-</button>
            <button class="calc-button" onclick="appendToDisplay('0')">0</button>
            <button class="calc-button" onclick="appendToDisplay('.')">.</button>
            <button class="calc-button equals" onclick="calculate()">=</button>
        </div>
    </div>

    <div id="notes-view" class="notes-container">
        <h2 class="font-bold">Geheim Notitieboek</h2>
        <textarea id="secret-notes" placeholder="Typ hier je geheime notities." oninput="debounceSave()"></textarea>
        <button class="calc-button clear" onclick="toggleView(false)">Terug naar Rekenmachine</button>
        <div id="save-status" class="text-sm text-amber-700 text-center font-semibold"></div>
    </div>
</div>
<div id="toast-container"></div>

<script>
const display = document.getElementById('display');
const calcView = document.getElementById('calculator-view');
const notesView = document.getElementById('notes-view');
const notesTextarea = document.getElementById('secret-notes');
const saveStatus = document.getElementById('save-status');
let debounceTimer = null;

// Laad notities uit localStorage
notesTextarea.value = localStorage.getItem('secretNotes') || "";

function appendToDisplay(value) {
    if (display.value === '0' && '0123456789'.includes(value)) display.value = value;
    else if (display.value === '0' && value === '.') display.value += value;
    else {
        const lastChar = display.value.slice(-1);
        if (['+', '-', '*', '/'].includes(lastChar) && ['+', '-', '*', '/'].includes(value))
            display.value = display.value.slice(0, -1) + value;
        else display.value += value;
    }
}

function changeSign() {
    let val = parseFloat(display.value);
    if (!isNaN(val)) display.value = (-val).toString();
    else showToast("+/- werkt alleen op eenvoudige getallen.", 'info');
}

function clearDisplay() { display.value = '0'; }

function calculate() {
    // Controleer geheime code 1237
    if (display.value === '1237') {
        toggleView(true);
        display.value = '1237';
        return;
    }
    try {
        let result = eval(display.value.replace(/x/g,'*'));
        if (!isFinite(result)) display.value = 'Ongeldig';
        else display.value = result.toFixed(6).replace(/\.?0+$/,'');
    } catch {
        display.value = 'Fout';
    }
}

function toggleView(showNotes) {
    if (showNotes) {
        calcView.style.display = 'none';
        notesView.style.display = 'flex';
        notesTextarea.focus();
        showToast("Geheim Notitieboek geopend!", 'success');
    } else {
        notesView.style.display = 'none';
        calcView.style.display = 'block';
        showToast("Terug naar Rekenmachine.", 'info');
    }
}

function debounceSave() {
    saveStatus.textContent = "Bezig met opslaan...";
    clearTimeout(debounceTimer);
    debounceTimer = setTimeout(() => {
        localStorage.setItem('secretNotes', notesTextarea.value);
        saveStatus.textContent = "Opgeslagen!";
        setTimeout(() => saveStatus.textContent = "", 2000);
    },1000);
}

function showToast(message,type='info'){
    const container=document.getElementById('toast-container');
    const toast=document.createElement('div');
    toast.className=`toast ${type}`;
    toast.textContent=message;
    container.appendChild(toast);
    setTimeout(()=>toast.classList.add('show'),10);
    setTimeout(()=>{
        toast.classList.remove('show');
        toast.addEventListener('transitionend',()=>toast.remove());
    },3000);
}
</script>
</body>
</html>
