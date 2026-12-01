![Heartbeat Sonifier](banner.svg)

# Heartbeat Sonifier

Your pulse becomes sound and light. Look at an artwork or listen to music, rate it, and see how your body was doing at that moment.

[Try it live](https://koushiki1122.github.io/heartbeat-sonifier/)

## How to use

1. Connect a pulse sensor to an Arduino and upload the sketch in `arduino/biosignal` (115200 baud).
2. Open the page in Chrome or Edge on desktop and press **Connect Arduino**. Web Serial is not available in other browsers.
3. Place a finger on the sensor. Each beat plays a pentatonic note and sends a ripple across the screen.
4. Type what you are looking at, then rate it from 1 to 5.

No hardware? Press **Try demo signal** for a simulated heartbeat.

## Data you can download

Every rating is saved to a CSV on your own device with these columns:

```
time,stimulus,bpm,rmssd_ms,rating
```

Ratings need a few detected heartbeats first. RMSSD is a standard short-term heart rate variability measure.

## Privacy

Sensor data stays in your browser. Nothing is uploaded to a server of mine.

## Built with

Canvas 2D, Web Audio, Web Serial. A single `index.html`, no build step. To run it locally, open the file in a browser, or serve the folder with `python3 -m http.server` (the camera and sensors need `localhost` or HTTPS).

## Note

This is a learning tool and a demonstration, not a validated research instrument.

By [Koushiki Roy](https://github.com/KOUSHIKI1122)
