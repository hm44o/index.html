<!DOCTYPE html>
<html>
<head>
    <title>To-Do App</title>
    <style>
        body {
            font-family: Arial;
            text-align: center;
            background: #f0f0f0;
        }

        input {
            padding: 10px;
            width: 200px;
        }

        button {
            padding: 10px;
            margin-left: 5px;
        }

        li {
            list-style: none;
            margin: 10px;
            background: white;
            padding: 10px;
            border-radius: 5px;
        }
    </style>
</head>
<body>

<h1>📝 Meine To-Do Liste</h1>

<input id="taskInput" placeholder="Neue Aufgabe">
<button onclick="addTask()">Hinzufügen</button>

<ul id="taskList"></ul>

<script>
function addTask() {
    let input = document.getElementById("taskInput");
    let text = input.value;

    if (text === "") return;

    let li = document.createElement("li");
    li.textContent = text;

    // Klick = erledigt (durchstreichen)
    li.onclick = function() {
        li.style.textDecoration = "line-through";
    };

    // Löschen Button
    let delBtn = document.createElement("button");
    delBtn.textContent = "❌";
    delBtn.onclick = function() {
        li.remove();
    };

    li.appendChild(delBtn);

    document.getElementById("taskList").appendChild(li);

    input.value = "";
}
</script>

</body>
</html>
