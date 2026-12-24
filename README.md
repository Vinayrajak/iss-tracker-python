# Live ISS Tracker

A Python desktop app that tracks the live position of the International Space Station on a world map using the [Open Notify API](http://open-notify.org/) and `turtle` graphics. It also logs the astronauts currently aboard the ISS and your approximate IP-based coordinates to `iss.txt`.

## Install dependencies
```bash
pip install -r requirements.txt
```

## Run
```bash
python main.py
```

> **Note:** Keep `map.gif` and `iss.gif` in the same folder as `main.py`. The generated `iss.txt` file contains your approximate location and is listed in `.gitignore` so it is not committed.
