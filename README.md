<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>German Pro Mobile</title>
    <link rel="apple-touch-icon" href="https://cdn-icons-png.flaticon.com/512/197/197571.png">
    <style>
        :root {
            --primary: #2563eb; --success: #22c55e; --danger: #ef4444;
            --bg: #f8fafc; --card: #ffffff;
            --der: #007bff; --die: #e83e8c; --das: #28a745;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: var(--bg); color: #1e293b;
            margin: 0; padding: 15px;
            display: flex; flex-direction: column; align-items: center;
            overflow-x: hidden;
        }

        .container { width: 100%; max-width: 450px; }

        h1 { font-size: 24px; color: var(--primary); text-align: center; margin: 10px 0; }

        /* Selector mượt mà hơn */
        .topic-selector {
            width: 100%; padding: 14px; border-radius: 12px;
            border: 2px solid #e2e8f0; margin-bottom: 15px;
            font-size: 16px; background: white; appearance: none;
        }

        .card {
            background: var(--card); padding: 35px 20px; border-radius: 24px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.06); margin-bottom: 15px;
            min-height: 180px; display: flex; flex-direction: column;
            align-items: center; justify-content: center; text-align: center;
            position: relative; border: 3px solid transparent;
        }

        .topic-tag {
            position: absolute; top: 12px; right: 15px;
            font-size: 11px; background: #f1f5f9; padding: 4px 10px;
            border-radius: 20px; color: #94a3b8; font-weight: bold;
        }

        .word-display { font-size: 32px; font-weight: 800; margin-bottom: 15px; }

        .input-field {
            width: 100%; padding: 16px; font-size: 18px; border: 2px solid #e2e8f0;
            border-radius: 16px; outline: none; text-align: center;
            transition: border-color 0.3s; margin-bottom: 10px;
            -webkit-appearance: none; /* Sửa lỗi bo góc trên iOS */
        }
        .input-field:focus { border-color: var(--primary); background: #fff; }

        /* Nút bấm kiểu Mobile */
        .btn-group { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 20px; }
        button {
            padding: 16px; border: none; border-radius: 14px; cursor: pointer;
            font-weight: 700; font-size: 16px; color: white; background: #64748b;
            display: flex; align-items: center; justify-content: center; gap: 8px;
        }
        button:active { transform: scale(0.97); opacity: 0.9; }
        button.primary { background: var(--primary); }
        button.success { background: var(--success); grid-column: span 2; }
        button.danger { background: var(--danger); font-size: 13px; padding: 8px; margin-top: 10px; }

        .config-box {
            background: white; padding: 20px; border-radius: 20px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.03); margin-top: 10px;
        }

        #hint { font-size: 16px; font-weight: 600; min-height: 24px; margin-top: 8px; line-height: 1.4; }
        .der { color: var(--der); } .die { color: var(--die); } .das { color: var(--das); }
        #status-msg { font-size: 12px; text-align: center; color: #94a3b8; margin-top: 5px; }
    </style>
</head>
<body>

<div class="container">
    <h1>🇩🇪 German Master</h1>
    
    <select class="topic-selector" id="topicSelect" onchange="changeTopic()">
        <option value="all">🌟 Tất cả chủ đề</option>
        <optgroup label="Của bạn" id="customGroup"></optgroup>
        <optgroup label="Mặc định">
            <option value="def_Gia đình">👨‍👩‍👧‍👦 Gia đình</option>
            <option value="def_Thực phẩm">🍕 Thực phẩm</option>
            <option value="def_Giao tiếp">💬 Giao tiếp</option>
        </optgroup>
    </select>
    
    <div class="card" id="card">
        <div class="topic-tag" id="currentTopicTag">TOPIC</div>
        <div class="word-display" id="question">Bereit?</div>
        <div id="hint"></div>
        <button id="delBtn" class="danger" style="display: none;" onclick="deleteCurrentWord()">🗑️ Xóa từ này</button>
    </div>

    <input type="text" id="answer" class="input-field" placeholder="Nhập câu trả lời..." autocomplete="off">

    <div class="btn-group">
        <button class="primary" onclick="playAudio()">🔊 Nghe lại</button>
        <button onclick="skip()">➡️ Bỏ qua</button>
        <button class="success" onclick="check()">KIỂM TRA ĐÁP ÁN</button>
    </div>

    <div class="config-box">
        <h3 style="margin: 0 0 10px 0; font-size: 16px;">📂 Thêm Chủ đề / Từ vựng</h3>
        <input type="text" id="newTopicName" class="input-field" style="padding:10px; font-size: 14px;" placeholder="Tạo Topic mới (VD: Du lịch)">
        <button onclick="createNewTopic()" style="width:100%; padding:10px; margin-bottom:15px; background: var(--primary);">+ Tạo Topic</button>

        <div style="border-top: 1px solid #f1f5f9; padding-top: 15px;">
            <p style="font-size: 12px; margin-bottom: 5px; color:#64748b">Thêm vào: <b id="targetTopicLabel">Chọn topic trên</b></p>
            <input type="text" id="viInput" class="input-field" style="padding:10px; font-size: 14px;" placeholder="Nhập tiếng Việt...">
            <button class="primary" id="addBtn" onclick="smartAdd()" style="width:100%; background: var(--success);">⚡ Tra & Thêm tự động</button>
            <div id="status-msg"></div>
        </div>
    </div>
</div>

<script>
    const defaultVocab = {
        "Gia đình": { "der Vater": "bố", "die Mutter": "mẹ", "das Kind": "đứa trẻ" },
        "Thực phẩm": { "der Apfel": "quả táo", "das Brot": "bánh mì", "die Milch": "sữa" },
        "Giao tiếp": { "Hallo": "xin chào", "Danke": "cảm ơn", "Ja": "vâng" }
    };

    let customTopics = JSON.parse(localStorage.getItem("ger_v4_topics")) || {};
    let activeVocab = {};
    let currentWord = "";
    let isTransitioning = false;

    function initTopics() {
        const group = document.getElementById("customGroup");
        group.innerHTML = "";
        for (let t in customTopics) {
            group.innerHTML += `<option value="cus_${t}">${t}</option>`;
        }
        updateLabel();
    }

    function updateLabel() {
        let val = document.getElementById("topicSelect").value;
        if (val.startsWith("cus_")) {
            document.getElementById("targetTopicLabel").innerText = val.replace("cus_", "");
            document.getElementById("addBtn").disabled = false;
        } else {
            document.getElementById("targetTopicLabel").innerText = "(Chọn Topic của bạn để thêm)";
            document.getElementById("addBtn").disabled = true;
        }
    }

    function createNewTopic() {
        let name = document.getElementById("newTopicName").value.trim();
        if (!name) return;
        if (!customTopics[name]) {
            customTopics[name] = {};
            localStorage.setItem("ger_v4_topics", JSON.stringify(customTopics));
            document.getElementById("newTopicName").value = "";
            initTopics();
            document.getElementById("topicSelect").value = "cus_" + name;
            changeTopic();
        }
    }

    function changeTopic() {
        let val = document.getElementById("topicSelect").value;
        updateLabel();
        if (val === "all") {
            activeVocab = {};
            Object.values(defaultVocab).forEach(v => Object.assign(activeVocab, v));
            Object.values(customTopics).forEach(v => Object.assign(activeVocab, v));
        } else if (val.startsWith("def_")) {
            activeVocab = defaultVocab[val.replace("def_", "")];
        } else {
            activeVocab = customTopics[val.replace("cus_", "")] || {};
        }
        next();
    }

    function next() {
        isTransitioning = false;
        document.getElementById("delBtn").style.display = "none";
        let keys = Object.keys(activeVocab);
        if (keys.length === 0) {
            document.getElementById("question").innerText = "Chưa có từ";
            return;
        }
        currentWord = keys[Math.floor(Math.random() * keys.length)];
        document.getElementById("answer").value = "";
        document.getElementById("hint").innerHTML = "";
        document.getElementById("card").style.borderColor = "transparent";
        document.getElementById("question").innerText = "???";
        document.getElementById("currentTopicTag").innerText = document.getElementById("topicSelect").selectedOptions[0].text.toUpperCase();
        playAudio();
        // Tự động focus bàn phím (một số trình duyệt mobile yêu cầu click)
        setTimeout(() => document.getElementById("answer").focus(), 300);
    }

    function check() {
        if (isTransitioning || !currentWord) return;
        let input = document.getElementById("answer").value.toLowerCase().trim();
        let correct = activeVocab[currentWord].toLowerCase();

        if (input === correct) {
            isTransitioning = true;
            document.getElementById("hint").innerHTML = `✅ Chính xác: <br><b>${currentWord}</b>`;
            document.getElementById("card").style.borderColor = "var(--success)";
            setTimeout(next, 1200);
        } else {
            document.getElementById("hint").innerHTML = `❌ Sai rồi! Đáp án là: <br><b>${activeVocab[currentWord]}</b>`;
            document.getElementById("card").style.borderColor = "var(--danger)";
            if (document.getElementById("topicSelect").value.startsWith("cus_")) {
                document.getElementById("delBtn").style.display = "block";
            }
        }
    }

    function skip() {
        if (isTransitioning || !currentWord) return;
        isTransitioning = true;
        document.getElementById("hint").innerHTML = `Đáp án: <b>${currentWord}</b> <br>= ${activeVocab[currentWord]}`;
        document.getElementById("card").style.borderColor = "#cbd5e1";
        if (document.getElementById("topicSelect").value.startsWith("cus_")) {
            document.getElementById("delBtn").style.display = "block";
        }
        setTimeout(next, 2500);
    }

    async function smartAdd() {
        let topicKey = document.getElementById("topicSelect").value.replace("cus_", "");
        const viText = document.getElementById("viInput").value.trim();
        if (!viText) return;
        document.getElementById("status-msg").innerText = "⏳ Đang tra...";
        try {
            const res = await fetch(`https://api.mymemory.translated.net/get?q=${encodeURIComponent(viText)}&langpair=vi|de`);
            const data = await res.json();
            let deText = data.responseData.translatedText;
            deText = deText.charAt(0).toUpperCase() + deText.slice(1);
            customTopics[topicKey][deText] = viText;
            localStorage.setItem("ger_v4_topics", JSON.stringify(customTopics));
            document.getElementById("viInput").value = "";
            document.getElementById("status-msg").innerText = `✅ Đã thêm "${deText}"`;
            changeTopic();
        } catch (e) { document.getElementById("status-msg").innerText = "❌ Lỗi mạng!"; }
    }

    function deleteCurrentWord() {
        let topicKey = document.getElementById("topicSelect").value.replace("cus_", "");
        if (confirm(`Xóa từ "${currentWord}"?`)) {
            delete customTopics[topicKey][currentWord];
            localStorage.setItem("ger_v4_topics", JSON.stringify(customTopics));
            changeTopic();
        }
    }

    function playAudio() {
        window.speechSynthesis.cancel();
        let speech = new SpeechSynthesisUtterance(currentWord);
        speech.lang = "de-DE";
        window.speechSynthesis.speak(speech);
    }

    document.getElementById("answer").addEventListener("keypress", (e) => { if (e.key === "Enter") check(); });
    initTopics();
    changeTopic();
</script>
</body>
</html>
