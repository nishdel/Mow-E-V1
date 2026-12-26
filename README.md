# Mow-E-V1

Mow-E is a mower control project. One program handles the keypad, battery
display and network messages. A second program reads sensor inputs and
chooses a path. You can follow both programs here without running hardware.

```mermaid
flowchart TD
    K[Keypad] -->|Menu choices| N[NodeMCU controller]
    N -->|Battery readings| L[LCD screen]
    N -->|Status messages| B[MQTT message broker]
    B -->|Incoming messages| N
    S[Serial input] -->|Mode selection| A[Arduino controller]
    F[Boundary sensors] -->|Boundary readings| A
    A -->|Navigation decision| P[Path planner]
```

The NodeMCU handles interaction and messages. MQTT is a way to exchange
messages through a broker. The Arduino reads serial input and sensors.
The diagram keeps these two paths separate because the sketches alone do
not verify how the boards are wired together.

**Contents** / [First walkthrough](#first-walkthrough) ·
[Navigation](#navigation) / [Interfaces](#interfaces) ·
[Dependencies and limits](#dependencies-and-limits)

## First walkthrough

Start with the [NodeMCU program](Code/NodeMCUMow-E/MOW-E/MOW-E.ino#L48).
The function called `setup()` prepares the board once. The function called
[`loop()`](Code/NodeMCUMow-E/MOW-E/MOW-E.ino#L67) repeats while it runs.

1. Find [`readBatteryLevel()`](Code/NodeMCUMow-E/MOW-E/MOW-E.ino#L322).
   Follow the battery value to the outgoing message.
2. Return to the loop and find the next call to
   [`printOnLCD()`](Code/NodeMCUMow-E/MOW-E/MOW-E.ino#L356).
   This is where the display gets updated.
3. Compare that outgoing path with
   [`callback()`](Code/NodeMCUMow-E/MOW-E/MOW-E.ino#L372),
   which receives network messages.

## Navigation

In the [Arduino loop](Code/ArduinoPathPlanning/ArduinoPathPlanning.ino#L48),
serial input selects a mode. During
[free navigation](Code/ArduinoPathPlanning/ArduinoPathPlanning.ino#L112),
a boundary reading can lead to
[path planning](Code/ArduinoPathPlanning/ArduinoPathPlanning.ino#L240).
Trace this branch on screen before considering any hardware test.

## Interfaces

The project includes [desktop](Code/Mow-E%20UI%20Desktop.html) and
[phone](Code/UI%20S10e.html) HTML files. Their presence does not establish
a live connection to a controller.

## Dependencies and limits

The [NodeMCU header](Code/NodeMCUMow-E/MOW-E/MOW-E.h) lists the libraries for
Wi-Fi, MQTT, keypad input and the LCD. The [Arduino sketch](Code/ArduinoPathPlanning/ArduinoPathPlanning.ino)
uses NewPing for distance readings. If a build reports a missing header,
check which board and sketch it belongs to first. Keep network settings
private. This guide covers source navigation only. Board configuration,
wiring and hardware operation have not been verified here.
