**<!DOCTYPE html>**

**<html lang="en">**

**<head>**

**<meta charset="UTF-8">**

**<meta name="viewport" content="width=device-width, initial-scale=1.0">**

**<title>🎀 Noble Gases Answer Checker 🎀</title>**

**<style>**

    **body {**

        **font-family: 'Comic Sans MS', cursive, sans-serif;**

        **background: linear-gradient(120deg, #FDE2FF, #E3F5FF);**

        **display: flex;**

        **justify-content: center;**

        **align-items: center;**

        **min-height: 100vh;**

        **margin: 0;**

    **}**

    **.container {**

        **background-color: #fff;**

        **padding: 30px 40px;**

        **border-radius: 25px;**

        **box-shadow: 0 15px 25px rgba(0,0,0,0.15);**

        **text-align: center;**

        **max-width: 400px;**

        **width: 90%;**

    **}**

    **h1 {**

        **color: #8746A0;**

        **font-size: 26px;**

        **margin-bottom: 10px;**

        **text-shadow: 1px 1px 2px #F7EFFF;**

    **}**

    **p {**

        **color: #555;**

        **font-size: 14px;**

        **margin-bottom: 25px;**

    **}**

    **input\[type="number"] {**

        **padding: 15px;**

        **font-size: 18px;**

        **width: 80%;**

        **border-radius: 15px;**

        **border: 3px solid #C8A2FF;**

        **outline: none;**

        **margin-bottom: 20px;**

    **}**

    **button {**

        **padding: 12px 25px;**

        **font-size: 16px;**

        **background-color: #E3F5FF;**

        **border: 3px solid #C8A2FF;**

        **border-radius: 15px;**

        **cursor: pointer;**

        **transition: 0.2s;**

        **font-weight: bold;**

    **}**

    **button:hover {**

        **background-color: #D0F0FF;**

    **}**

    **.answer-box {**

        **margin-top: 25px;**

        **padding: 20px;**

        **border-radius: 20px;**

        **background-color: #F7EFFF;**

        **font-weight: bold;**

        **font-size: 18px;**

        **min-height: 50px;**

        **display: flex;**

        **justify-content: center;**

        **align-items: center;**

        **opacity: 0;**

        **transition: opacity 0.5s ease-in;**

    **}**

    **.visible {**

        **opacity: 1;**

    **}**

**</style>**

**</head>**

**<body>**



**<div class="container">**

    **<h1>🎀 Noble Gases Answer Checker 🎀</h1>**

    **<p>✨ Type your question number (1–39) below and see the magic! ✨</p>**

    **<input type="number" id="qnum" placeholder="Type question number">**

    **<br>**

    **<button onclick="checkAnswer()">Show Answer 🎉</button>**

    **<div class="answer-box" id="answerBox"></div>**

**</div>**



**<script>**

**const answers = {**

**1:"💎 B -- GROUP 18",2:"🎈 A - HELIUM",3:"✨ A - NEON",4:"💡 B - HELIUM",5:"☢️ C - RADON",**

**6:"🛡️ C - UNREACTIVE",7:"🎯 A - ARGON",8:"☢️ A - RADON",9:"2️⃣ B - 2",10:"✅ A - TRUE",**

**11:"He",12:"🔟 10",13:"🌍 Atmosphere",14:"👑 Noble",15:"🧪 Fluorine",16:"☢️ Radioactive",**

**17:"⬇️ Low",18:"🟠 Orange-Red",19:"💨 Air",20:"Ar",21:"🎈 Balloons",22:"🔵 Full Shells",**

**23:"🎯 Argon",24:"👑 Noble Gases",25:"💨 Gas",26:"⚛️ Nonmetals",27:"💙 Blue-Violet",**

**28:"🟪 Krypton",29:"1s²",30:"🟡 Xenon",31:"✅ TRUE",32:"❌ FALSE",33:"✅ TRUE",34:"✅ TRUE",**

**35:"❌ FALSE",36:"✅ TRUE",37:"✅ TRUE",38:"❌ FALSE",39:"✅ TRUE"**

**};**



**function checkAnswer() {**

    **const q = document.getElementById("qnum").value;**

    **const box = document.getElementById("answerBox");**

    **if(answers\[q]) {**

        **box.textContent = answers\[q];**

        **box.classList.add("visible");**

    **} else {**

        **box.textContent = "❌ No such question number";**

        **box.classList.add("visible");**

    **}**

**}**

**</script>**



**</body>**

**</html>**

