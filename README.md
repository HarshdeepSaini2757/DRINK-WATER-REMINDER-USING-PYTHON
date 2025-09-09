# Hydration Reminder 💧

A simple Python script that reminds you to drink water at regular intervals using desktop notifications.

---

## 🚀 Features
- Sends hourly reminders to stay hydrated.
- Works on Windows, Linux, and macOS.
- Uses `plyer` for cross-platform notifications.

---

## 📂 File
- `reminder.py` – The hydration reminder script.

---

## 🔧 Installation

Clone the repository:
```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

Install required libraries:
```bash
pip install plyer
```

---

## ▶️ Usage

Run the script:
```bash
python reminder.py
```

The script will send a notification every **1 hour** with the message:  
*"Please drink water!"*

---

## ⚙️ Customization
You can change the reminder interval in `reminder.py`:

```python
time.sleep(60*60)  # Currently set to 1 hour
```

For example, set to 30 minutes:
```python
time.sleep(60*30)
```

---

## 📜 License
This project is licensed under the MIT License.
