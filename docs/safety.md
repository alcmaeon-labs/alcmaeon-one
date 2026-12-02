# Safety

Alcmaeon One is **not a medical device**. It hasn't been tested or certified to any medical, safety or radio standard. Use it for research, education and hobby projects only, and never to diagnose or treat anything.

## Electrical safety

- **Don't have electrodes on a person while USB is connected to anything that's powered from the wall.** That includes a desktop PC, a laptop on its charger and a USB charger. If that equipment has a fault, it could reach the person through the electrodes. Run the board on its battery and stream over Bluetooth or Wi-Fi. If you really need a wired connection, use a USB isolator (for example one based on the ADuM3160 or ADuM4160).
- Don't use it on anyone with an implanted electronic device, like a pacemaker or neurostimulator.
- Don't put electrodes across the chest or heart for EMG experiments.
- The bias electrode is current limited by a 330 kΩ resistor to under 10 µA DC, even in a fault. If the firmware turns on lead-off detection, only use the 6 nA or 24 nA current settings on a person.
- If anything feels warm, tingles or hurts, stop and take the electrodes off.

## Battery safety

- Only use a protected 1-cell LiPo, meaning one with a protection board for over-discharge and short circuits. The board itself doesn't cut off a flat or shorted battery.
- Check the battery polarity against the + and - marks before plugging it in.
- Don't leave the battery charging unattended, and don't charge it while someone is wearing the board.
- The firmware should stop recording and shut down when the battery sense voltage shows the supply has dropped to about 3.3 V.
- Don't use a battery that's swollen, punctured or damaged.

## Handling

- The electrode inputs have ESD clamps, but touch something grounded before handling the leads anyway, especially when the air is dry.
- Keep metal away from the antenna end of the ESP32 module, and use a nylon screw in the hole next to it.
