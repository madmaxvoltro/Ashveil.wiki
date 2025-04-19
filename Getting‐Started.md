
# 🚀 Getting Started with Ashveil

This guide helps you set up a **safe, isolated lab environment** to experiment with Ashveil without harming your real system. Always use **virtual machines** for testing.

---

## 🖥️ Lab Setup (Strongly Recommended)

To simulate attacks and defenses safely:

### 🔧 Tools You'll Need
| Tool              | Purpose                                |
|-------------------|----------------------------------------|
| VirtualBox / VMware | Create isolated test environments     |
| Windows 10 VM     | Victim machine                          |
| Kali Linux / Another Windows VM | Attacker machine         |
| Python 3.x        | Required for running Ashveil           |
| Flask             | For running the Command & Control server |
| Optional: Process Hacker, Wireshark | For deeper insight    |

---

## 📂 Cloning the Repository

```bash
git clone https://github.com/madmaxvoltro/Ashveil.git
cd Ashveil
```

---

## 🐍 Installing Python & Flask

Make sure Python 3.1+ is installed on the attacker VM. Then install Flask:

```bash
pip install flask
```

You can check that it's installed using:

```bash
python --version
pip show flask
```

---

## 🔌 File Structure Overview

| File/Folder       | Description |
|------------------|-------------|
| `attacker/`      | Sends payload and initiates the attack |
| `server/`        | Hosts the C2 server |
| `payloads/`      | Holds payload code (optional folder you can create) |
| `rootkit/`       | Rootkit components (see Credits) |
| `README.md`      | Full overview of the tool |
| `*.py`           | Main scripts to execute the tool |

---

## ⚙️ Running the Tool

### Step 1: Start the C2 Server

From the `server/` directory:

```bash
python server.py
```

This launches a Flask server (by default on port `5000`) and waits for incoming connections from infected machines.

### Step 2: Run the Attacker Module

In a second terminal or machine:

```bash
python attacker.py
```

This will inject the rootkit, deploy the payload in memory, and cause the victim machine to connect back to the C2 server.

---

## ✅ Next Step

Now that your lab is up and running, head over to:

👉 [How It Works](./How-It-Works.md)  
for a full **story-based walkthrough** of an attack from start to finish.

---

> 💡 Tip: Snapshot your virtual machines before starting so you can restore easily after testing!
```
