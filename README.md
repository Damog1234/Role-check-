# Role-check-
Just your username you will see your role and rank
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GENLAYER ROLE CHECKER</title>
    <style>
        body { font-family: sans-serif; background: #0d1117; color: white; text-align: center; padding: 20px; }
        .main-card { background: #161b22; border: 1px solid #30363d; padding: 20px; border-radius: 15px; max-width: 400px; margin: auto; position: relative; }
        h1 { color: #5865F2; font-size: 1.4rem; margin-bottom: 20px; }
        
        /* Input & Suggestions */
        input { width: 90%; padding: 12px; border-radius: 8px; border: 1px solid #30363d; background: #010409; color: white; outline: none; }
        #suggestions { background: #1c2128; border: 1px solid #30363d; border-radius: 8px; position: absolute; width: 90%; left: 5%; z-index: 100; display: none; margin-top: 5px; }
        .s-item { padding: 10px; cursor: pointer; text-align: left; display: flex; align-items: center; border-bottom: 1px solid #30363d; }
        .s-item img { width: 25px; height: 25px; border-radius: 50%; margin-right: 10px; }
        
        /* Result Box */
        #result { margin-top: 25px; padding: 20px; border: 2px solid #5865F2; border-radius: 10px; display: none; }
        .avatar { width: 70px; height: 70px; border-radius: 50%; margin-bottom: 10px; }
        .role-txt { color: #f1c40f; font-weight: bold; font-size: 1.2rem; display: block; margin-top: 10px; }
        .btn-copy { background: #238636; color: white; border: none; padding: 10px; width: 100%; border-radius: 5px; cursor: pointer; margin-top: 15px; font-weight: bold; }
        
        .legend { font-size: 0.75rem; color: #8b949e; margin-bottom: 15px; line-height: 1.5; }
    </style>
</head>
<body>

    <div class="legend">
        Lvl 1-6: Molecule | 7-17: Neuron | 18-35: Synapse<br>
        36-53: Brain | 54+: Singularity
    </div>

    <div class="main-card">
        <h1>GENLAYER ROLE CHECKER</h1>
        
        <input type="text" id="userInput" placeholder="Type Discord Name..." oninput="doSearch()" autocomplete="off">
        <div id="suggestions"></div>

        <div id="result">
            <img id="resImg" class="avatar" src="">
            <div id="resName" style="font-weight:bold"></div>
            <div id="resStats" style="color:#8b949e; margin-top:5px;"></div>
            <span id="resRole" class="role-txt"></span>
            <button class="btn-copy" onclick="copyText()">📋 Copy & Post to Discord</button>
        </div>
    </div>

    <script>
        const SID = "1237055789441487021";
        let players = [];

        // Load Data from MEE6
        async function load() {
            try {
                const res = await fetch(`https://api.allorigins.win/get?url=${encodeURIComponent('https://mee6.xyz/api/plugins/levels/leaderboard/' + SID)}`);
                const data = await res.json();
                players = JSON.parse(data.contents).players;
            } catch (e) { console.log("MEE6 Load Error"); }
        }

        function getRole(lvl) {
            if (lvl >= 54) return "Singularity";
            if (lvl >= 36) return "Brain";
            if (lvl >= 18) return "Synapse";
            if (lvl >= 7) return "Neuron";
            return "Molecule";
        }

        function doSearch() {
            const val = document.getElementById('userInput').value.toLowerCase();
            const sBox = document.getElementById('suggestions');
            sBox.innerHTML = "";
            if (!val) { sBox.style.display = "none"; return; }

            const matches = players.filter(p => p.username.toLowerCase().includes(val)).slice(0, 5);
            if (matches.length > 0) {
                sBox.style.display = "block";
                matches.forEach(p => {
                    const avatar = p.avatar ? `https://cdn.discordapp.com/avatars/${p.id}/${p.avatar}.png` : `https://cdn.discordapp.com/embed/avatars/0.png`;
                    const div = document.createElement("div");
                    div.className = "s-item";
                    div.innerHTML = `<img src="${avatar}"> ${p.username}`;
                    div.onclick = () => showUser(p);
                    sBox.appendChild(div);
                });
            } else { sBox.style.display = "none"; }
        }

        function showUser(p) {
            document
