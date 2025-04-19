# 🎯 How It Works – Full Attack Walkthrough (Story Mode)

Welcome to the **step-by-step simulation** of a stealth attack using Ashveil. This page walks you through the entire lifecycle of an attack: from reconnaissance to execution, C2 control, and persistence.

📚 This is written as a dialogue-based story between an attacker and the victim environment, with technical notes included so you can learn the "why" behind every step.

---

## 🧑‍💻 Scene 1: The Hacker's Lab

*Location: A quiet office, neon lights humming. Screens filled with terminals and scripts.*

**Attacker (you):**  
“I need to test how far I can go with stealthy persistence. Let’s set up Ashveil and target a test VM.”

- Loads up `attacker.py`
- Confirms payload in `server.py`
- Starts the C2 server on port `5000`

```bash
cd server
python server.py
</code></pre>
<blockquote>
<p>🛠️ <strong>Note:</strong> The Flask C2 server is now waiting for connections.</p>
</blockquote>
<hr>
<h2>🎯 Scene 2: Selecting a Target</h2>
<blockquote>
<p><em>You open Process Hacker to enumerate vulnerable processes on the victim.</em></p>
</blockquote>
<p><strong>Attacker:</strong><br>
“There’s <code inline="">explorer.exe</code>... stable, always running. Perfect for injection.”</p>
<p>Runs:</p>
<pre><code class="language-bash">python attacker.py
</code></pre>
<ul>
<li>
<p><code inline="">attacker.py</code> loads a shellcode payload</p>
</li>
<li>
<p>Injects into <code inline="">explorer.exe</code></p>
</li>
<li>
<p>Executes in <strong>memory only</strong>, avoiding disk writes</p>
</li>
</ul>
<blockquote>
<p>⚙️ <strong>Technique Used:</strong> DLL injection + memory-only payloads</p>
</blockquote>
<hr>
<h2>🖥️ Scene 3: The Victim Reacts</h2>
<blockquote>
<p><em>Victim’s VM runs silently. Nothing suspicious in Task Manager. Antivirus doesn't trigger.</em></p>
</blockquote>
<p><strong>Victim (internally):</strong><br>
“I feel like something’s off... but all looks clean. No new processes. No warnings.”</p>
<blockquote>
<p>🔍 <strong>Rootkit:</strong> Conceals injected thread and payload by hooking Windows APIs<br>
🕵️ <strong>Stealth:</strong> No new files written to disk. No alerts.</p>
</blockquote>
<hr>
<h2>🛰️ Scene 4: C2 Link Established</h2>
<blockquote>
<p><em>On your attacker terminal...</em></p>
</blockquote>
<pre><code class="language-text">[+] Victim connected from 192.168.56.103
[+] Session ID: 01a2b3c4
</code></pre>
<p><strong>Attacker:</strong><br>
“Gotcha. Let’s try an in-memory keylogger next.”</p>
<p>Sends an updated payload:</p>
<pre><code class="language-python">payload = """
// C# code to start a basic keylogger
"""
</code></pre>
<blockquote>
<p>⚙️ Payload compiled and executed entirely in RAM on the victim.</p>
</blockquote>
<hr>
<h2>🧠 Scene 5: Payload Evolution</h2>
<ul>
<li>
<p>Payloads can be modified mid-session from the C2</p>
</li>
<li>
<p>Behavior changes instantly — surveillance, beaconing, or privilege escalation</p>
</li>
<li>
<p>No restart needed</p>
</li>
</ul>
<blockquote>
<p>💡 <strong>Realism Tip:</strong> In actual malware, this live payload switching makes analysis difficult.</p>
</blockquote>
<hr>
<h2>🛡️ Scene 6: Defender Tries to Fight Back</h2>
<blockquote>
<p><em>A hypothetical defender installs Sysinternals, Wireshark... still nothing.</em></p>
</blockquote>
<p><strong>Defender:</strong><br>
“This machine looks clean. No new binaries, no outbound traffic except Chrome.”</p>
<blockquote>
<p>🔥 C2 traffic is obfuscated using regular HTTP requests<br>
🧩 No malware files on disk = no signature detection</p>
</blockquote>
<hr>
<h2>🧹 Scene 7: Cleanup (Optional)</h2>
<p>When the attacker disconnects:</p>
<ul>
<li>
<p>Payload is wiped from memory</p>
</li>
<li>
<p>Threads terminated</p>
</li>
<li>
<p>System appears clean</p>
</li>
</ul>
<hr>
<h2>📘 Key Takeaways</h2>

Technique | Description
-- | --
Memory-based Execution | Avoids writing to disk
DLL Injection | Injects into live processes
Rootkit Use | Hides activity from user and OS tools
C2 Communication | Allows live remote control
Dynamic Payloads | Modify attacks on the fly


<hr>
<h2>🧪 Try It Yourself</h2>
<blockquote>
<p>Recreate this scenario in your VM lab. Start with a simple payload and walk through:</p>
</blockquote>
<ul>
<li>
<p>Injection</p>
</li>
<li>
<p>C2 control</p>
</li>
<li>
<p>Payload upgrade</p>
</li>
<li>
<p>Cleanup</p>
</li>
</ul>
<p>👉 Then go to <a href="https://chatgpt.com/c/Payloads.md">Payloads</a> to learn how to build your own.</p>
<hr>
<blockquote>
<p>⚠️ Never deploy Ashveil on any device or network you don’t fully control.</p>
</blockquote>
<pre><code>
---

Ready for the next one?  
✅ `Payloads.md` — how to use and write payloads (with code samples).
</code></pre></body></html><!--EndFragment-->
</body>
</html>Awesome — here comes the **big one**:

---

### 📄 `How-It-Works.md`

```md
# 🎯 How It Works – Full Attack Walkthrough (Story Mode)

Welcome to the **step-by-step simulation** of a stealth attack using Ashveil. This page walks you through the entire lifecycle of an attack: from reconnaissance to execution, C2 control, and persistence.

> 📚 This is written as a dialogue-based story between an attacker and the victim environment, with technical notes included so you can learn the "why" behind every step.

---

## 🧑‍💻 Scene 1: The Hacker's Lab

> *Location: A quiet office, neon lights humming. Screens filled with terminals and scripts.*

**Attacker (you):**  
“I need to test how far I can go with stealthy persistence. Let’s set up Ashveil and target a test VM.”

- Loads up `attacker.py`
- Confirms payload in `server.py`
- Starts the C2 server on port `5000`

```bash
cd server
python server.py
```

> 🛠️ **Note:** The Flask C2 server is now waiting for connections.

---

## 🎯 Scene 2: Selecting a Target

> *You open Process Hacker to enumerate vulnerable processes on the victim.*

**Attacker:**  
“There’s `explorer.exe`... stable, always running. Perfect for injection.”

Runs:

```bash
python attacker.py
```

- `attacker.py` loads a shellcode payload
- Injects into `explorer.exe`
- Executes in **memory only**, avoiding disk writes

> ⚙️ **Technique Used:** DLL injection + memory-only payloads

---

## 🖥️ Scene 3: The Victim Reacts

> *Victim’s VM runs silently. Nothing suspicious in Task Manager. Antivirus doesn't trigger.*

**Victim (internally):**  
“I feel like something’s off... but all looks clean. No new processes. No warnings.”

> 🔍 **Rootkit:** Conceals injected thread and payload by hooking Windows APIs  
> 🕵️ **Stealth:** No new files written to disk. No alerts.

---

## 🛰️ Scene 4: C2 Link Established

> *On your attacker terminal...*

```text
[+] Victim connected from 192.168.56.103
[+] Session ID: 01a2b3c4
```

**Attacker:**  
“Gotcha. Let’s try an in-memory keylogger next.”

Sends an updated payload:

```python
payload = """
// C# code to start a basic keylogger
"""
```

> ⚙️ Payload compiled and executed entirely in RAM on the victim.

---

## 🧠 Scene 5: Payload Evolution

- Payloads can be modified mid-session from the C2
- Behavior changes instantly — surveillance, beaconing, or privilege escalation
- No restart needed

> 💡 **Realism Tip:** In actual malware, this live payload switching makes analysis difficult.

---

## 🛡️ Scene 6: Defender Tries to Fight Back

> *A hypothetical defender installs Sysinternals, Wireshark... still nothing.*

**Defender:**  
“This machine looks clean. No new binaries, no outbound traffic except Chrome.”

> 🔥 C2 traffic is obfuscated using regular HTTP requests  
> 🧩 No malware files on disk = no signature detection

---

## 🧹 Scene 7: Cleanup (Optional)

When the attacker disconnects:

- Payload is wiped from memory
- Threads terminated
- System appears clean

---

## 📘 Key Takeaways

| Technique              | Description                                |
|------------------------|--------------------------------------------|
| Memory-based Execution | Avoids writing to disk                     |
| DLL Injection          | Injects into live processes                |
| Rootkit Use            | Hides activity from user and OS tools      |
| C2 Communication       | Allows live remote control                 |
| Dynamic [Payloads](https://chatgpt.com/c/Payloads.md)       | Modify attacks on the fly                  |

---

## 🧪 Try It Yourself

> Recreate this scenario in your VM lab. Start with a simple payload and walk through:
- Injection
- C2 control
- Payload upgrade
- Cleanup

👉 Then go to [Payloads](./Payloads.md) to learn how to build your own.

---

> ⚠️ Never deploy Ashveil on any device or network you don’t fully control.
```

---

Ready for the next one?  
✅ `Payloads.md` — how to use and write payloads (with code samples).
<body>
<!--StartFragment--><html><head></head><body><p>Awesome — here comes the <strong>big one</strong>:</p>
<hr>
<h3>📄 <code inline="">How-It-Works.md</code></h3>
<pre><code class<html>
<body>
<!--StartFragment--><html><head></head><body><p>Awesome — here comes the <strong>big one</strong>:</p>
<hr>
<h3>📄 <code inline="">How-It-Works.md</code></h3>
<pre><code class="language-md"># 🎯 How It Works – Full Attack Walkthrough (Story Mode)

Welcome to the **step-by-step simulation** of a stealth attack using Ashveil. This page walks you through the entire lifecycle of an attack: from reconnaissance to execution, C2 control, and persistence.

&gt; 📚 This is written as a dialogue-based story between an attacker and the victim environment, with technical notes included so you can learn the "why" behind every step.

---

## 🧑‍💻 Scene 1: The Hacker's Lab

&gt; *Location: A quiet office, neon lights humming. Screens filled with terminals and scripts.*

**Attacker (you):**  
“I need to test how far I can go with stealthy persistence. Let’s set up Ashveil and target a test VM.”

- Loads up `attacker.py`
- Confirms payload in `server.py`
- Starts the C2 server on port `5000`

```bash
cd server
python server.py
</code></pre>
<blockquote>
<p>🛠️ <strong>Note:</strong> The Flask C2 server is now waiting for connections.</p>
</blockquote>
<hr>
<h2>🎯 Scene 2: Selecting a Target</h2>
<blockquote>
<p><em>You open Process Hacker to enumerate vulnerable processes on the victim.</em></p>
</blockquote>
<p><strong>Attacker:</strong><br>
“There’s <code inline="">explorer.exe</code>... stable, always running. Perfect for injection.”</p>
<p>Runs:</p>
<pre><code class="language-bash">python attacker.py
</code></pre>
<ul>
<li>
<p><code inline="">attacker.py</code> loads a shellcode payload</p>
</li>
<li>
<p>Injects into <code inline="">explorer.exe</code></p>
</li>
<li>
<p>Executes in <strong>memory only</strong>, avoiding disk writes</p>
</li>
</ul>
<blockquote>
<p>⚙️ <strong>Technique Used:</strong> DLL injection + memory-only payloads</p>
</blockquote>
<hr>
<h2>🖥️ Scene 3: The Victim Reacts</h2>
<blockquote>
<p><em>Victim’s VM runs silently. Nothing suspicious in Task Manager. Antivirus doesn't trigger.</em></p>
</blockquote>
<p><strong>Victim (internally):</strong><br>
“I feel like something’s off... but all looks clean. No new processes. No warnings.”</p>
<blockquote>
<p>🔍 <strong>Rootkit:</strong> Conceals injected thread and payload by hooking Windows APIs<br>
🕵️ <strong>Stealth:</strong> No new files written to disk. No alerts.</p>
</blockquote>
<hr>
<h2>🛰️ Scene 4: C2 Link Established</h2>
<blockquote>
<p><em>On your attacker terminal...</em></p>
</blockquote>
<pre><code class="language-text">[+] Victim connected from 192.168.56.103
[+] Session ID: 01a2b3c4
</code></pre>
<p><strong>Attacker:</strong><br>
“Gotcha. Let’s try an in-memory keylogger next.”</p>
<p>Sends an updated payload:</p>
<pre><code class="language-python">payload = """
// C# code to start a basic keylogger
"""
</code></pre>
<blockquote>
<p>⚙️ Payload compiled and executed entirely in RAM on the victim.</p>
</blockquote>
<hr>
<h2>🧠 Scene 5: Payload Evolution</h2>
<ul>
<li>
<p>Payloads can be modified mid-session from the C2</p>
</li>
<li>
<p>Behavior changes instantly — surveillance, beaconing, or privilege escalation</p>
</li>
<li>
<p>No restart needed</p>
</li>
</ul>
<blockquote>
<p>💡 <strong>Realism Tip:</strong> In actual malware, this live payload switching makes analysis difficult.</p>
</blockquote>
<hr>
<h2>🛡️ Scene 6: Defender Tries to Fight Back</h2>
<blockquote>
<p><em>A hypothetical defender installs Sysinternals, Wireshark... still nothing.</em></p>
</blockquote>
<p><strong>Defender:</strong><br>
“This machine looks clean. No new binaries, no outbound traffic except Chrome.”</p>
<blockquote>
<p>🔥 C2 traffic is obfuscated using regular HTTP requests<br>
🧩 No malware files on disk = no signature detection</p>
</blockquote>
<hr>
<h2>🧹 Scene 7: Cleanup (Optional)</h2>
<p>When the attacker disconnects:</p>
<ul>
<li>
<p>Payload is wiped from memory</p>
</li>
<li>
<p>Threads terminated</p>
</li>
<li>
<p>System appears clean</p>
</li>
</ul>
<hr>
<h2>📘 Key Takeaways</h2>

Technique | Description
-- | --
Memory-based Execution | Avoids writing to disk
DLL Injection | Injects into live processes
Rootkit Use | Hides activity from user and OS tools
C2 Communication | Allows live remote control
Dynamic Payloads | Modify attacks on the fly


<hr>
<h2>🧪 Try It Yourself</h2>
<blockquote>
<p>Recreate this scenario in your VM lab. Start with a simple payload and walk through:</p>
</blockquote>
<ul>
<li>
<p>Injection</p>
</li>
<li>
<p>C2 control</p>
</li>
<li>
<p>Payload upgrade</p>
</li>
<li>
<p>Cleanup</p>
</li>
</ul>
<p>👉 Then go to <a href="https://chatgpt.com/c/Payloads.md">Payloads</a> to learn how to build your own.</p>
<hr>
<blockquote>
<p>⚠️ Never deploy Ashveil on any device or network you don’t fully control.</p>
</blockquote>
<pre><code>
---

Ready for the next one?  
✅ `Payloads.md` — how to use and write payloads (with code samples).
</code></pre></body></html><!--EndFragment-->
</body>
</html>Awesome — here comes the **big one**:

---

### 📄 `How-It-Works.md`

```md
# 🎯 How It Works – Full Attack Walkthrough (Story Mode)

Welcome to the **step-by-step simulation** of a stealth attack using Ashveil. This page walks you through the entire lifecycle of an attack: from reconnaissance to execution, C2 control, and persistence.

> 📚 This is written as a dialogue-based story between an attacker and the victim environment, with technical notes included so you can learn the "why" behind every step.

---

## 🧑‍💻 Scene 1: The Hacker's Lab

> *Location: A quiet office, neon lights humming. Screens filled with terminals and scripts.*

**Attacker (you):**  
“I need to test how far I can go with stealthy persistence. Let’s set up Ashveil and target a test VM.”

- Loads up `attacker.py`
- Confirms payload in `server.py`
- Starts the C2 server on port `5000`

```bash
cd server
python server.py
```

> 🛠️ **Note:** The Flask C2 server is now waiting for connections.

---

## 🎯 Scene 2: Selecting a Target

> *You open Process Hacker to enumerate vulnerable processes on the victim.*

**Attacker:**  
“There’s `explorer.exe`... stable, always running. Perfect for injection.”

Runs:

```bash
python attacker.py
```

- `attacker.py` loads a shellcode payload
- Injects into `explorer.exe`
- Executes in **memory only**, avoiding disk writes

> ⚙️ **Technique Used:** DLL injection + memory-only payloads

---

## 🖥️ Scene 3: The Victim Reacts

> *Victim’s VM runs silently. Nothing suspicious in Task Manager. Antivirus doesn't trigger.*

**Victim (internally):**  
“I feel like something’s off... but all looks clean. No new processes. No warnings.”

> 🔍 **Rootkit:** Conceals injected thread and payload by hooking Windows APIs  
> 🕵️ **Stealth:** No new files written to disk. No alerts.

---

## 🛰️ Scene 4: C2 Link Established

> *On your attacker terminal...*

```text
[+] Victim connected from 192.168.56.103
[+] Session ID: 01a2b3c4
```

**Attacker:**  
“Gotcha. Let’s try an in-memory keylogger next.”

Sends an updated payload:

```python
payload = """
// C# code to start a basic keylogger
"""
```

> ⚙️ Payload compiled and executed entirely in RAM on the victim.

---

## 🧠 Scene 5: Payload Evolution

- Payloads can be modified mid-session from the C2
- Behavior changes instantly — surveillance, beaconing, or privilege escalation
- No restart needed

> 💡 **Realism Tip:** In actual malware, this live payload switching makes analysis difficult.

---

## 🛡️ Scene 6: Defender Tries to Fight Back

> *A hypothetical defender installs Sysinternals, Wireshark... still nothing.*

**Defender:**  
“This machine looks clean. No new binaries, no outbound traffic except Chrome.”

> 🔥 C2 traffic is obfuscated using regular HTTP requests  
> 🧩 No malware files on disk = no signature detection

---

## 🧹 Scene 7: Cleanup (Optional)

When the attacker disconnects:

- Payload is wiped from memory
- Threads terminated
- System appears clean

---

## 📘 Key Takeaways

| Technique              | Description                                |
|------------------------|--------------------------------------------|
| Memory-based Execution | Avoids writing to disk                     |
| DLL Injection          | Injects into live processes                |
| Rootkit Use            | Hides activity from user and OS tools      |
| C2 Communication       | Allows live remote control                 |
| Dynamic [Payloads](https://chatgpt.com/c/Payloads.md)       | Modify attacks on the fly                  |

---

## 🧪 Try It Yourself

> Recreate this scenario in your VM lab. Start with a simple payload and walk through:
- Injection
- C2 control
- Payload upgrade
- Cleanup

👉 Then go to [Payloads](./Payloads.md) to learn how to build your own.

---

> ⚠️ Never deploy Ashveil on any device or network you don’t fully control.
```

---

Ready for the next one?  
✅ `Payloads.md` — how to use and write payloads (with code samples).="language-md"># 🎯 Ho<html>
<body>
<!--StartFragment--><html><head></head><body><p>Awesome — here comes the <strong>big one</strong>:</p>
<hr>
<h3>📄 <code inline="">How-It-Works.md</code></h3>
<pre><code class="language-md"># 🎯 How It Works – Full Attack Walkthrough (Story Mode)

Welcome to the **step-by-step simulation** of a stealth attack using Ashveil. This page walks you through the entire lifecycle of an attack: from reconnaissance to execution, C2 control, and persistence.

&gt; 📚 This is written as a dialogue-based story between an attacker and the victim environment, with technical notes included so you can learn the "why" behind every step.

---

## 🧑‍💻 Scene 1: The Hacker's Lab

&gt; *Location: A quiet office, neon lights humming. Screens filled with terminals and scripts.*

**Attacker (you):**  
“I need to test how far I can go with stealthy persistence. Let’s set up Ashveil and target a test VM.”

- Loads up `attacker.py`
- Confirms payload in `server.py`
- Starts the C2 server on port `5000`

```bash
cd server
python server.py
</code></pre>
<blockquote>
<p>🛠️ <strong>Note:</strong> The Flask C2 server is now waiting for connections.</p>
</blockquote>
<hr>
<h2>🎯 Scene 2: Selecting a Target</h2>
<blockquote>
<p><em>You open Process Hacker to enumerate vulnerable processes on the victim.</em></p>
</blockquote>
<p><strong>Attacker:</strong><br>
“There’s <code inline="">explorer.exe</code>... stable, always running. Perfect for injection.”</p>
<p>Runs:</p>
<pre><code class="language-bash">python attacker.py
</code></pre>
<ul>
<li>
<p><code inline="">attacker.py</code> loads a shellcode payload</p>
</li>
<li>
<p>Injects into <code inline="">explorer.exe</code></p>
</li>
<li>
<p>Executes in <strong>memory only</strong>, avoiding disk writes</p>
</li>
</ul>
<blockquote>
<p>⚙️ <strong>Technique Used:</strong> DLL injection + memory-only payloads</p>
</blockquote>
<hr>
<h2>🖥️ Scene 3: The Victim Reacts</h2>
<blockquote>
<p><em>Victim’s VM runs silently. Nothing suspicious in Task Manager. Antivirus doesn't trigger.</em></p>
</blockquote>
<p><strong>Victim (internally):</strong><br>
“I feel like something’s off... but all looks clean. No new processes. No warnings.”</p>
<blockquote>
<p>🔍 <strong>Rootkit:</strong> Conceals injected thread and payload by hooking Windows APIs<br>
🕵️ <strong>Stealth:</strong> No new files written to disk. No alerts.</p>
</blockquote>
<hr>
<h2>🛰️ Scene 4: C2 Link Established</h2>
<blockquote>
<p><em>On your attacker terminal...</em></p>
</blockquote>
<pre><code class="language-text">[+] Victim connected from 192.168.56.103
[+] Session ID: 01a2b3c4
</code></pre>
<p><strong>Attacker:</strong><br>
“Gotcha. Let’s try an in-memory keylogger next.”</p>
<p>Sends an updated payload:</p>
<pre><code class="language-python">payload = """
// C# code to start a basic keylogger
"""
</code></pre>
<blockquote>
<p>⚙️ Payload compiled and executed entirely in RAM on the victim.</p>
</blockquote>
<hr>
<h2>🧠 Scene 5: Payload Evolution</h2>
<ul>
<li>
<p>Payloads can be modified mid-session from the C2</p>
</li>
<li>
<p>Behavior changes instantly — surveillance, beaconing, or privilege escalation</p>
</li>
<li>
<p>No restart needed</p>
</li>
</ul>
<blockquote>
<p>💡 <strong>Realism Tip:</strong> In actual malware, this live payload switching makes analysis difficult.</p>
</blockquote>
<hr>
<h2>🛡️ Scene 6: Defender Tries to Fight Back</h2>
<blockquote>
<p><em>A hypothetical defender installs Sysinternals, Wireshark... still nothing.</em></p>
</blockquote>
<p><strong>Defender:</strong><br>
“This machine looks clean. No new binaries, no outbound traffic except Chrome.”</p>
<blockquote>
<p>🔥 C2 traffic is obfuscated using regular HTTP requests<br>
🧩 No malware files on disk = no signature detection</p>
</blockquote>
<hr>
<h2>🧹 Scene 7: Cleanup (Optional)</h2>
<p>When the attacker disconnects:</p>
<ul>
<li>
<p>Payload is wiped from memory</p>
</li>
<li>
<p>Threads terminated</p>
</li>
<li>
<p>System appears clean</p>
</li>
</ul>
<hr>
<h2>📘 Key Takeaways</h2>

Technique | Description
-- | --
Memory-based Execution | Avoids writing to disk
DLL Injection | Injects into live processes
Rootkit Use | Hides activity from user and OS tools
C2 Communication | Allows live remote control
Dynamic Payloads | Modify attacks on the fly


<hr>
<h2>🧪 Try It Yourself</h2>
<blockquote>
<p>Recreate this scenario in your VM lab. Start with a simple payload and walk through:</p>
</blockquote>
<ul>
<li>
<p>Injection</p>
</li>
<li>
<p>C2 control</p>
</li>
<li>
<p>Payload upgrade</p>
</li>
<li>
<p>Cleanup</p>
</li>
</ul>
<p>👉 Then go to <a href="https://chatgpt.com/c/Payloads.md">Payloads</a> to learn how to build your own.</p>
<hr>
<blockquote>
<p>⚠️ Never deploy Ashveil on any device or network you don’t fully control.</p>
</blockquote>
<pre><code>
---

Ready for the next one?  
✅ `Payloads.md` — how to use and write payloads (with code samples).
</code></pre></body></html><!--EndFragment-->
</body>
</html>Awesome — here comes the **big one**:

---

### 📄 `How-It-Works.md`

```md
# 🎯 How It Works – Full Attack Walkthrough (Story Mode)

Welcome to the **step-by-step simulation** of a stealth attack using Ashveil. This page walks you through the entire lifecycle of an attack: from reconnaissance to execution, C2 control, and persistence.

> 📚 This is written as a dialogue-based story between an attacker and the victim environment, with technical notes included so you can learn the "why" behind every step.

---

## 🧑‍💻 Scene 1: The Hacker's Lab

> *Location: A quiet office, neon lights humming. Screens filled with terminals and scripts.*

**Attacker (you):**  
“I need to test how far I can go with stealthy persistence. Let’s set up Ashveil and target a test VM.”

- Loads up `attacker.py`
- Confirms payload in `server.py`
- Starts the C2 server on port `5000`

```bash
cd server
python server.py
```

> 🛠️ **Note:** The Flask C2 server is now waiting for connections.

---

## 🎯 Scene 2: Selecting a Target

> *You open Process Hacker to enumerate vulnerable processes on the victim.*

**Attacker:**  
“There’s `explorer.exe`... stable, always running. Perfect for injection.”

Runs:

```bash
python attacker.py
```

- `attacker.py` loads a shellcode payload
- Injects into `explorer.exe`
- Executes in **memory only**, avoiding disk writes

> ⚙️ **Technique Used:** DLL injection + memory-only payloads

---

## 🖥️ Scene 3: The Victim Reacts

> *Victim’s VM runs silently. Nothing suspicious in Task Manager. Antivirus doesn't trigger.*

**Victim (internally):**  
“I feel like something’s off... but all looks clean. No new processes. No warnings.”

> 🔍 **Rootkit:** Conceals injected thread and payload by hooking Windows APIs  
> 🕵️ **Stealth:** No new files written to disk. No alerts.

---

## 🛰️ Scene 4: C2 Link Established

> *On your attacker terminal...*

```text
[+] Victim connected from 192.168.56.103
[+] Session ID: 01a2b3c4
```

**Attacker:**  
“Gotcha. Let’s try an in-memory keylogger next.”

Sends an updated payload:

```python
payload = """
// C# code to start a basic keylogger
"""
```

> ⚙️ Payload compiled and executed entirely in RAM on the victim.

---

## 🧠 Scene 5: Payload Evolution

- Payloads can be modified mid-session from the C2
- Behavior changes instantly — surveillance, beaconing, or privilege escalation
- No restart needed

> 💡 **Realism Tip:** In actual malware, this live payload switching makes analysis difficult.

---

## 🛡️ Scene 6: Defender Tries to Fight Back

> *A hypothetical defender installs Sysinternals, Wireshark... still nothing.*

**Defender:**  
“This machine looks clean. No new binaries, no outbound traffic except Chrome.”

> 🔥 C2 traffic is obfuscated using regular HTTP requests  
> 🧩 No malware files on disk = no signature detection

---

## 🧹 Scene 7: Cleanup (Optional)

When the attacker disconnects:

- Payload is wiped from memory
- Threads terminated
- System appears clean

---

## 📘 Key Takeaways

| Technique              | Description                                |
|------------------------|--------------------------------------------|
| Memory-based Execution | Avoids writing to disk                     |
| DLL Injection          | Injects into live processes                |
| Rootkit Use            | Hides activity from user and OS tools      |
| C2 Communication       | Allows live remote control                 |
| Dynamic [Payloads](https://chatgpt.com/c/Payloads.md)       | Modify attacks on the fly                  |

---

## 🧪 Try It Yourself

> Recreate this scenario in your VM lab. Start with a simple payload and walk through:
- Injection
- C2 control
- Payload upgrade
- Cleanup

👉 Then go to [Payloads](./Payloads.md) to learn how to build your own.

---

> ⚠️ Never deploy Ashveil on any device or network you don’t fully control.
```

---

Ready for the next one?  
✅ `Payloads.md` — how to use and write payloads (with code samples).w It Works – Full Attack Walkthrough (Story Mode)

Welcome to the **step-by-step simulation** of a stealth attack using Ashveil. This page walks you through the entire lifecycle of an attack: from reconnaissance to execution, C2 control, and persistence.

&gt; 📚 This is written as a dialogue-based story between an attacker and the victim environment, with technical notes included so you can learn the "why" behind every step.

---

## 🧑‍💻 Scene 1: The Hacker's Lab

&gt; *Location: A quiet office, neon lights humming. Screens filled with terminals and scripts.*

**Attacker (you):**  
“I need to test how far I can go with stealthy persistence. Let’s set up Ashveil and target a test VM.”

- Loads up `attacker.py`
- Confirms payload in `server.py`
- Starts the C2 server on port `5000`

```bash
cd server
python server.py
</code></pre>
<blockquote>
<p>🛠️ <strong>Note:</strong> The Flask C2 server is now waiting for connections.</p>
</blockquote>
<hr>
<h2>🎯 Scene 2: Selecting a Target</h2>
<blockquote>
<p><em>You open Process Hacker to enumerate vulnerable processes on the victim.</em></p>
</blockquote>
<p><strong>Attacker:</strong><br>
“There’s <code inline="">explorer.exe</code>... stable, always running. Perfect for injection.”</p>
<p>Runs:</p>
<pre><code class="language-bash">python attacker.py
</code></pre>
<ul>
<li>
<p><code inline="">attacker.py</code> loads a shellcode payload</p>
</li>
<li>
<p>Injects into <code inline="">explorer.exe</code></p>
</li>
<li>
<p>Executes in <strong>memory only</strong>, avoiding disk writes</p>
</li>
</ul>
<blockquote>
<p>⚙️ <strong>Technique Used:</strong> DLL injection + memory-only payloads</p>
</blockquote>
<hr>
<h2>🖥️ Scene 3: The Victim Reacts</h2>
<blockquote>
<p><em>Victim’s VM runs silently. Nothing suspicious in Task Manager. Antivirus doesn't trigger.</em></p>
</blockquote>
<p><strong>Victim (internally):</strong><br>
“I feel like something’s off... but all looks clean. No new processes. No warnings.”</p>
<blockquote>
<p>🔍 <strong>Rootkit:</strong> Conceals injected thread and payload by hooking Windows APIs<br>
🕵️ <strong>Stealth:</strong> No new files written to disk. No alerts.</p>
</blockquote>
<hr>
<h2>🛰️ Scene 4: C2 Link Established</h2>
<blockquote>
<p><em>On your attacker terminal...</em></p>
</blockquote>
<pre><code class="language-text">[+] Victim connected from 192.168.56.103
[+] Session ID: 01a2b3c4
</code></pre>
<p><strong>Attacker:</strong><br>
“Gotcha. Let’s try an in-memory keylogger next.”</p>
<p>Sends an updated payload:</p>
<pre><code class="language-python">payload = """
// C# code to start a basic keylogger
"""
</code></pre>
<blockquote>
<p>⚙️ Payload compiled and executed entirely in RAM on the victim.</p>
</blockquote>
<hr>
<h2>🧠 Scene 5: Payload Evolution</h2>
<ul>
<li>
<p>Payloads can be modified mid-session from the C2</p>
</li>
<li>
<p>Behavior changes instantly — surveillance, beaconing, or privilege escalation</p>
</li>
<li>
<p>No restart needed</p>
</li>
</ul>
<blockquote>
<p>💡 <strong>Realism Tip:</strong> In actual malware, this live payload switching makes analysis difficult.</p>
</blockquote>
<hr>
<h2>🛡️ Scene 6: Defender Tries to Fight Back</h2>
<blockquote>
<p><em>A hypothetical defender installs Sysinternals, Wireshark... still nothing.</em></p>
</blockquote>
<p><strong>Defender:</strong><br>
“This machine looks clean. No new binaries, no outbound traffic except Chrome.”</p>
<blockquote>
<p>🔥 C2 traffic is obfuscated using regular HTTP requests<br>
🧩 No malware files on disk = no signature detection</p>
</blockquote>
<hr>
<h2>🧹 Scene 7: Cleanup (Optional)</h2>
<p>When the attacker disconnects:</p>
<ul>
<li>
<p>Payload is wiped from memory</p>
</li>
<li>
<p>Threads terminated</p>
</li>
<li>
<p>System appears clean</p>
</li>
</ul>
<hr>
<h2>📘 Key Takeaways</h2>

Technique | Description
-- | --
Memory-based Execution | Avoids writing to disk
DLL Injection | Injects into live processes
Rootkit Use | Hides activity from user and OS tools
C2 Communication | Allows live remote control
Dynamic Payloads | Modify attacks on the fly


<hr>
<h2>🧪 Try It Yourself</h2>
<blockquote>
<p>Recreate this scenario in your VM lab. Start with a simple payload and walk through:</p>
</blockquote>
<ul>
<li>
<p>Injection</p>
</li>
<li>
<p>C2 control</p>
</li>
<li>
<p>Payload upgrade</p>
</li>
<li>
<p>Cleanup</p>
</li>
</ul>
<p>👉 Then go to <a href="https://chatgpt.com/c/Payloads.md">Payloads</a> to learn how to build your own.</p>
<hr>
<blockquote>
<p>⚠️ Never deploy Ashveil on any device or network you don’t fully control.</p>
</blockquote>
<pre><code>
---

Ready for the next one?  
✅ `Payloads.md` — how to use and write payloads (with code samples).
</code></pre></body></html><!--EndFragment-->
</body>
</html>Awesome — here comes the **big one**:

---

### 📄 `How-It-Works.md`

```md
# 🎯 How It Works – Full Attack Walkthrough (Story Mode)

Welcome to the **step-by-step simulation** of a stealth attack using Ashveil. This page walks you through the entire lifecycle of an attack: from reconnaissance to execution, C2 control, and persistence.

> 📚 This is written as a dialogue-based story between an attacker and the victim environment, with technical notes included so you can learn the "why" behind every step.

---

## 🧑‍💻 Scene 1: The Hacker's Lab

> *Location: A quiet office, neon lights humming. Screens filled with terminals and scripts.*

**Attacker (you):**  
“I need to test how far I can go with stealthy persistence. Let’s set up Ashveil and target a test VM.”

- Loads up `attacker.py`
- Confirms payload in `server.py`
- Starts the C2 server on port `5000`

```bash
cd server
python server.py
```

> 🛠️ **Note:** The Flask C2 server is now waiting for connections.

---

## 🎯 Scene 2: Selecting a Target

> *You open Process Hacker to enumerate vulnerable processes on the victim.*

**Attacker:**  
“There’s `explorer.exe`... stable, always running. Perfect for injection.”

Runs:

```bash
python attacker.py
```

- `attacker.py` loads a shellcode payload
- Injects into `explorer.exe`
- Executes in **memory only**, avoiding disk writes

> ⚙️ **Technique Used:** DLL injection + memory-only payloads

---

## 🖥️ Scene 3: The Victim Reacts

> *Victim’s VM runs silently. Nothing suspicious in Task Manager. Antivirus doesn't trigger.*

**Victim (internally):**  
“I feel like something’s off... but all looks clean. No new processes. No warnings.”

> 🔍 **Rootkit:** Conceals injected thread and payload by hooking Windows APIs  
> 🕵️ **Stealth:** No new files written to disk. No alerts.

---

## 🛰️ Scene 4: C2 Link Established

> *On your attacker terminal...*

```text
[+] Victim connected from 192.168.56.103
[+] Session ID: 01a2b3c4
```

**Attacker:**  
“Gotcha. Let’s try an in-memory keylogger next.”

Sends an updated payload:

```python
payload = """
// C# code to start a basic keylogger
"""
```

> ⚙️ Payload compiled and executed entirely in RAM on the victim.

---

## 🧠 Scene 5: Payload Evolution

- Payloads can be modified mid-session from the C2
- Behavior changes instantly — surveillance, beaconing, or privilege escalation
- No restart needed

> 💡 **Realism Tip:** In actual malware, this live payload switching makes analysis difficult.

---

## 🛡️ Scene 6: Defender Tries to Fight Back

> *A hypothetical defender installs Sysinternals, Wireshark... still nothing.*

**Defender:**  
“This machine looks clean. No new binaries, no outbound traffic except Chrome.”

> 🔥 C2 traffic is obfuscated using regular HTTP requests  
> 🧩 No malware files on disk = no signature detection

---

## 🧹 Scene 7: Cleanup (Optional)

When the attacker disconnects:

- Payload is wiped from memory
- Threads terminated
- System appears clean

---

## 📘 Key Takeaways

| Technique              | Description                                |
|------------------------|--------------------------------------------|
| Memory-based Execution | Avoids writing to disk                     |
| DLL Injection          | Injects into live processes                |
| Rootkit Use            | Hides activity from user and OS tools      |
| C2 Communication       | Allows live remote control                 |
| Dynamic [Payloads](https://chatgpt.com/c/Payloads.md)       | Modify attacks on the fly                  |

---

## 🧪 Try It Yourself

> Recreate this scenario in your VM lab. Start with a simple payload and walk through:
- Injection
- C2 control
- Payload upgrade
- Cleanup

👉 Then go to [Payloads](./Payloads.md) to learn how to build your own.

---

> ⚠️ Never deploy Ashveil on any device or network you don’t fully control.
```

---

Ready for the next one?  
✅ `Payloads.md` — how to use and write payloads (with code samples).