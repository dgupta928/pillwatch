# PillWatch

An automatic pill dispenser with a touchscreen, built in a weekend at CruzHacks 2025. A caregiver sets up a patient and three daily doses on a web page. The dispenser drops the right number of pills and checks that they were picked up.

[Devpost](https://devpost.com/software/pillpass-v037sc)

<!-- PHOTO OR VIDEO GOES HERE -->

## How it works

```
 Caregiver's browser
        |
   Flask server (app.py)
     |             |
 USB serial    USB serial
 9600 baud     115200 baud
     |             |
  Arduino        ESP32
  2 servos       touchscreen
  2 ultrasonic   greeting and
  LED, buzzer    schedule
```

1. An ultrasonic sensor notices someone within 30 cm and the Arduino sends `wake`.
2. The server sends `dispense:<name>:<pill A count>:<pill B count>`.
3. The Arduino turns one servo per pill type, once per pill.
4. A second ultrasonic sensor sees the hand reach in and the Arduino sends `pills_taken:<name>`.

## Hardware

| Part | Arduino pin |
| --- | --- |
| Servo A, Servo B | 5, 6 |
| Ultrasonic 1 (person), trigger and echo | 7, 8 |
| Ultrasonic 2 (pickup), trigger and echo | 9, 10 |
| RGB LED red, green, blue | 13, 12, 11 |
| Buzzer | 4 |

The screen is an ESP32 "Cheap Yellow Display" with an ILI9341 panel and XPT2046 touch.

## Run it

    pip install -r requirements.txt
    ARDUINO_PORT=/dev/ttyACM0 ESP32_PORT=/dev/ttyUSB0 python app.py

Then open http://localhost:5001. Email alerts are off unless you set the variables in `.env.example`.

The display firmware builds with PlatformIO from `firmware/display`. The Arduino sketch is in `firmware/dispenser`.

`registration/` is a separate Node page that signs up a patient's face using face-api.js. Run it with `npm install && node server.js`.

## Limits

This is a hackathon prototype, not a medical device.

- The touchscreen shows a fixed sample schedule. It doesn't read the times the server sends yet.
- The server marks a dose as taken when it's sent. It doesn't read `wake` or `pills_taken` back from the Arduino yet.
- Face signup is here, but matching a face at the dispenser isn't in this repo.
- Patients are kept in memory and are lost on restart.

## Credits

Built by a team of four at CruzHacks 2025. See Devpost for the full team.
