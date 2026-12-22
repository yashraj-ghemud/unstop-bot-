![Hackathon cards ride a conveyor through a filter gate; the good ones fly to a phone](.github/readme-assets/hero.svg)

# Unstop Bot (earlier version)

The first version of the Unstop alert bot. The tested one with filters you can change from chat is [**unstop-scraper**](https://github.com/yashraj-ghemud/unstop-scraper).

- Finds new Unstop events and sends them to Telegram.
- Remembers what it has already sent in `seen.json`.

## Run it

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

---

Made by [Yashraj Ghemud](https://github.com/yashraj-ghemud).
