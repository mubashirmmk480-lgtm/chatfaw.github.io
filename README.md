from flask import Flask, request, render_template_string, redirect, session, jsonify
import sqlite3
import requests

app = Flask(__name__)

# 🔑 SECRET KEY (CHANGE THIS)
app.secret_key = "mmkasr"

# 🔑 API KEY (PASTE HERE)
OPENROUTER_API_KEY = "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"

# ================= DATABASE =================
def init_db():
    conn = sqlite3.connect("db.db")
    c = conn.cursor()
    c.execute("CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, username TEXT, password TEXT)")
    conn.commit()
    conn.close()

init_db()

# ================= AI FUNCTION =================
def get_ai_reply(message):
    url = "https://openrouter.ai/api/v1/chat/completions"

    headers = {
        "Authorization": f"Bearer {OPENROUTER_API_KEY}",
        "Content-Type": "application/json"
    }

    data = {
        "model": "openai/gpt-3.5-turbo",  # ✅ ChatGPT model
        "messages": [
            {"role": "user", "content": message}
        ]
    }

    try:
        res = requests.post(url, headers=headers, json=data)
        return res.json()["choices"][0]["message"]["content"]
    except:
        return "⚠️ AI error (API check karo)"

# ================= ROUTES =================

@app.route("/")
def home():
    if "user" in session:
        return redirect("/chat")
    return redirect("/login")

# -------- SIGNUP --------
@app.route("/signup", methods=["GET","POST"])
def signup():
    if request.method == "POST":
        u = request.form["username"]
        p = request.form["password"]

        conn = sqlite3.connect("db.db")
        c = conn.cursor()
        c.execute("INSERT INTO users (username,password) VALUES (?,?)",(u,p))
        conn.commit()
        conn.close()

        return redirect("/login")

    return render_template_string("""
    <h2>Signup</h2>
    <form method="post">
    <input name="username" placeholder="Username"><br><br>
    <input name="password" type="password" placeholder="Password"><br><br>
    <button>Signup</button>
    </form>
    <br><a href="/login">Login</a>
    """)

# -------- LOGIN --------
@app.route("/login", methods=["GET","POST"])
def login():
    if request.method == "POST":
        u = request.form["username"]
        p = request.form["password"]

        conn = sqlite3.connect("db.db")
        c = conn.cursor()
        c.execute("SELECT * FROM users WHERE username=? AND password=?",(u,p))
        data = c.fetchone()
        conn.close()

        if data:
            session["user"] = u
            return redirect("/chat")

    return render_template_string("""
    <h2>Login</h2>
    <form method="post">
    <input name="username"><br><br>
    <input name="password" type="password"><br><br>
    <button>Login</button>
    </form>
    <br><a href="/signup">Signup</a>
    """)

# -------- CHAT UI --------
@app.route("/chat")
def chat():
    if "user" not in session:
        return redirect("/login")

    return render_template_string("""
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
body {background:#0f172a; color:white; font-family:sans-serif;}
#chat {height:350px; overflow:auto; border:1px solid gray; padding:10px; margin-bottom:10px;}
input {width:75%; padding:10px;}
button {padding:10px;}
</style>
</head>

<body>

<h3>AI Chat - {{user}}</h3>

<div id="chat"></div>

<input id="msg" placeholder="Type message...">
<button onclick="send()">Send</button>
<a href="/logout">Logout</a>

<script>
async function send(){
    let msg = document.getElementById("msg").value;

    let res = await fetch("/ask", {
        method:"POST",
        headers:{"Content-Type":"application/json"},
        body: JSON.stringify({msg:msg})
    });

    let data = await res.json();

    let chat = document.getElementById("chat");
    chat.innerHTML += "<div><b>You:</b> "+msg+"</div>";
    chat.innerHTML += "<div><b>AI:</b> "+data.reply+"</div>";

    document.getElementById("msg").value="";
    chat.scrollTop = chat.scrollHeight;
}
</script>

</body>
</html>
    """, user=session["user"])

# -------- AI API --------
@app.route("/ask", methods=["POST"])
def ask():
    data = request.get_json()
    msg = data["msg"]

    reply = get_ai_reply(msg)

    return jsonify({"reply": reply})

# -------- LOGOUT --------
@app.route("/logout")
def logout():
    session.pop("user", None)
    return redirect("/login")

# ================= RUN =================
if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5001, debug=True)
