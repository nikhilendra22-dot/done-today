# done-today
Personal task management system 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DONE TODAY</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 25px 15px;
  font-family: Arial, sans-serif;
  background: #101411;
  color: #fff;
}

.app {
  max-width: 480px;
  margin: 25px auto;
  background: #1b211d;
  padding: 25px;
  border-radius: 20px;
  border: 1px solid #343d36;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 23px;
  font-weight: bold;
  letter-spacing: 1px;
}

.logo span {
  color: #a4e6a8;
}

.date {
  color: #a5afa7;
  font-size: 12px;
  margin-top: 8px;
}

.greeting {
  margin-top: 35px;
  font-size: 25px;
}

.subtitle {
  color: #9da89f;
  font-size: 14px;
}

.stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
  margin: 25px 0;
}

.stat {
  background: #272f29;
  padding: 15px 8px;
  border-radius: 12px;
  text-align: center;
}

.stat h2 {
  margin: 0;
  font-size: 25px;
}

.stat p {
  color: #aab4ac;
  font-size: 11px;
  margin-bottom: 0;
}

.progress-info {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  margin-bottom: 10px;
}

.progress-bar {
  height: 9px;
  background: #39433b;
  border-radius: 20px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  width: 0%;
  background: #a4e6a8;
  transition: width 0.3s;
}

.add-section {
  display: flex;
  gap: 8px;
  margin-top: 30px;
}

input {
  min-width: 0;
  flex: 1;
  padding: 14px;
  border: 1px solid #424d44;
  border-radius: 10px;
  background: #272f29;
  color: white;
  outline: none;
  font-size: 14px;
}

input:focus {
  border-color: #a4e6a8;
}

button {
  cursor: pointer;
  border: none;
  border-radius: 10px;
  padding: 12px 15px;
  font-weight: bold;
}

.add-btn {
  background: #a4e6a8;
  color: #142016;
}

.section-title {
  margin-top: 30px;
  margin-bottom: 15px;
  font-size: 16px;
}

ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.task {
  display: flex;
  align-items: center;
  gap: 10px;
  background: #272f29;
  padding: 14px;
  border-radius: 11px;
  margin-bottom: 10px;
}

.task-text {
  flex: 1;
  overflow-wrap: anywhere;
  font-size: 14px;
}

.task.completed .task-text {
  text-decoration: line-through;
  color: #89958c;
}

.check-btn {
  width: 23px;
  height: 23px;
  padding: 0;
  border: 1px solid #9aa89c;
  border-radius: 50%;
  background: transparent;
  color: #142016;
  flex-shrink: 0;
}

.task.completed .check-btn {
  background: #a4e6a8;
  border-color: #a4e6a8;
}

.delete-btn {
  background: transparent;
  color: #ed8c8c;
  padding: 5px;
  font-size: 17px;
}

.empty {
  text-align: center;
  color: #87928a;
  padding: 25px 5px;
  font-size: 14px;
}

.clear-btn {
  width: 100%;
  margin-top: 18px;
  background: transparent;
  color: #a4e6a8;
  border: 1px solid #414d43;
}

.footer {
  text-align: center;
  margin-top: 30px;
  color: #78847b;
  font-size: 11px;
}
</style>
</head>

<body>

<div class="app">

  <div class="header">
    <div class="logo">DONE <span>TODAY.</span></div>
    <div>✦</div>
  </div>

  <div class="date" id="date"></div>

  <div class="greeting">Make today count.</div>
  <div class="subtitle">Small steps. Consistent progress.</div>

  <div class="stats">
    <div class="stat">
      <h2 id="total">0</h2>
      <p>TOTAL</p>
    </div>
    <div class="stat">
      <h2 id="completed">0</h2>
      <p>DONE</p>
    </div>
    <div class="stat">
      <h2 id="pending">0</h2>
      <p>PENDING</p>
    </div>
  </div>

  <div class="progress-info">
    <span>Daily progress</span>
    <span id="percentage">0%</span>
  </div>

  <div class="progress-bar">
    <div class="progress-fill" id="progress"></div>
  </div>

  <form class="add-section" id="taskForm">
    <input
      id="taskInput"
      type="text"
      placeholder="What needs to be done?"
      maxlength="100"
      autocomplete="off"
    >
    <button class="add-btn" type="submit">+ Add</button>
  </form>

  <div class="section-title">YOUR TASKS</div>

  <ul id="taskList"></ul>

  <button class="clear-btn" id="clearBtn">
    Clear completed tasks
  </button>

  <div class="footer">
    BUILT WITH PURPOSE. ONE DAY AT A TIME.
  </div>

</div>

<script>
const input = document.getElementById("taskInput");
const taskList = document.getElementById("taskList");

let tasks = [];

try {
  tasks = JSON.parse(
    localStorage.getItem("doneTodayTasks")
  ) || [];
  if (!Array.isArray(tasks)) tasks = [];
} catch (error) {
  tasks = [];
}

document.getElementById("date").textContent =
  new Date().toLocaleDateString("en-IN", {
    weekday: "long",
    day: "numeric",
    month: "long",
    year: "numeric"
  });

function saveTasks() {
  localStorage.setItem(
    "doneTodayTasks",
    JSON.stringify(tasks)
  );
}

function addTask(text) {
  if (!text.trim()) return;

  tasks.push({
    id: Date.now() + Math.random(),
    text: text.trim(),
    completed: false
  });

  saveTasks();
  render();
}

function toggleTask(id) {
  tasks = tasks.map(task =>
    task.id === id
      ? {...task, completed: !task.completed}
      : task
  );

  saveTasks();
  render();
}

function deleteTask(id) {
  tasks = tasks.filter(task => task.id !== id);
  saveTasks();
  render();
}

function clearCompleted() {
  tasks = tasks.filter(task => !task.completed);
  saveTasks();
  render();
}

function render() {
  const total = tasks.length;
  const completed = tasks.filter(
    task => task.completed
  ).length;

  const pending = total - completed;

  const percent = total === 0
    ? 0
    : Math.round((completed / total) * 100);

  document.getElementById("total").textContent = total;
  document.getElementById("completed").textContent = completed;
  document.getElementById("pending").textContent = pending;
  document.getElementById("percentage").textContent =
    percent + "%";

  document.getElementById("progress").style.width =
    percent + "%";

  taskList.innerHTML = "";

  if (total === 0) {
    const empty = document.createElement("div");
    empty.className = "empty";
    empty.textContent = "No tasks yet. Add your first task!";
    taskList.appendChild(empty);
  }

  tasks.forEach(task => {
    const li = document.createElement("li");
    li.className = "task";

    if (task.completed) {
      li.classList.add("completed");
    }

    const check = document.createElement("button");
    check.className = "check-btn";
    check.textContent = task.completed ? "✓" : "";
    check.setAttribute("aria-label", "Toggle task");

    check.addEventListener("click", () => {
      toggleTask(task.id);
    });

    const text = document.createElement("span");
    text.className = "task-text";
    text.textContent = task.text;

    const del = document.createElement("button");
    del.className = "delete-btn";
    del.textContent = "✕";
    del.setAttribute("aria-label", "Delete task");

    del.addEventListener("click", () => {
      deleteTask(task.id);
    });

    li.append(check, text, del);
    taskList.appendChild(li);
  });

  document.getElementById("clearBtn").disabled =
    completed === 0;
}

document.getElementById("taskForm").addEventListener(
  "submit",
  function(event) {
    event.preventDefault();
    addTask(input.value);
    input.value = "";
    input.focus();
  }
);

document.getElementById("clearBtn").addEventListener(
  "click",
  clearCompleted
);

render();
</script>

</body>
</html>

