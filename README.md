# 🌿 Mood Journal

A command-line mood tracker built with Python. Each time you log your mood, it fetches a piece of advice from the [Advice Slip API](https://api.adviceslip.com/). I made it while learning how to work with APIs and files in Python.

## ✨ Features

- Log your mood with an optional note
- Get a piece of advice with each entry
- View past entries, newest first
- See a summary of how often each mood appears
- Search entries by keyword
- Delete the last entry, with confirmation

## 🚀 Getting Started

You need Python 3. No API key is required.

```bash
pip install -r requirements.txt
python mood_journal.py
```

## 🔒 Your Data

Entries are saved on your computer in `journal.json`, which is created when you add your first entry. It is listed in `.gitignore` to keep your journal private.

## 🖥️ Sample Output

```
How are you feeling?
  1. 😄 Happy
  2. 😐 Neutral
  3. 😔 Sad
  4. 😤 Frustrated
  5. 😰 Anxious
  6. ⚡ Energetic
Pick a number (1–6): 1
Add a note (or press Enter to skip): Finished my mood journal project!
Fetching advice for you... done.

✅ Saved!
💡 Today's advice: Always do your best, and people will respect you for it.
```

## 🧠 What I Learned

- Calling an API with `requests` and handling errors
- Reading and writing JSON files
- Organising a program into functions
- Using dictionaries to build a menu
- Working with dates using `datetime`

## 🛠️ Tech Stack

Python, Requests, JSON and the Advice Slip API.
