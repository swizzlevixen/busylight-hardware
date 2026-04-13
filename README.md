# Busy Light Hardware

Light that I built for my office door, so that my partner could easily see if I was busy, concentrating, or free to talk. Controlled by [my macOS menu bar item app, Busy Light](https://github.com/swizzlevixen/busylight/).

## Photos

<img src="./web/busylight-outside.jpeg" alt="A photo of the BusyLight hardware, showing a ring of LEDs lit up in red, attached to a 3D-printed clip that sits on top of a white door. A 3D-printed diffuser sits in front of the LEDs." width="50%"><img src="./web/busylight-inside.jpeg" alt="A photo of the BusyLight hardware, showing a grey box containing the battery and wardware, and a stick with a row of LEDs lit up in red, attached to a clip that sits on top of a white door. A 3D-printed diffuser sits in front of the LEDs. A short USB cable with a power switch extends outside of the enclosure." width="50%">

## Components

I am linking to Amazon, where I bought these myself. I may get a small kickback if you buy from these links.

- [ESP32s Development Board](https://amzn.to/3OdwR6I)
- [RGB LED Ring 12 x WS2912B](https://amzn.to/4sXTLxY)
- [RGB LED Stick 8 X WS2812B](https://amzn.to/4vsLBiY)
- [Anker 10,000mAh USB Power Bank](https://amzn.to/4ellkwy)
- [USB Cable with inline switch](https://amzn.to/47YTNgN) so that I can turn it off at night and conserve battery power
- A 3D-printed enclosure that hooks over the top edge of the door — [my model](./3d-print/busylight-door-hook.3mf)
- 3D-printed diffusers 3D-printed out of "clear" PLA or PETG — [my models](./3d-print/busylight-diffusers.3mf)

## Construction

The USB battery pack powers the board and the LEDs. It's passed though the USB cable with inline switch, and plugged in to the USB-Micro connector on the ESP board, which steps it down to 3.3V internally. However, since we are running very few LEDs, you can draw 5V off the USB input via the ESP32 `VIN` connector.

- Ring LEDs `DI` goes to `GPIO3`, on the outside of the door
- Ring `DO` passes a wire back to `DI` on the LED stick, which is mounted on the inside — having the inside LEDs be further down the chain acts as a sort of rudimentary witness lamp, showing that connections are good and the ring outside is getting signal, even when the door is closed
- Ring and stick `GND` goes to `GND`
- Ring and stick `VIN` tap 5V from the ESP32 `VIN`

The 3D-printed enclosure in this repo is currently a prototype. It fits the battery very snugly, but the other compartment with all of the hardware and wiring is basically just a bin to toss that stuff in, using breadboard jumper cables to hook it all together. It could definitely be improved and miniaturized with a custom circuit board and some soldering.

That said, I used 4 wires from a ribbon cable to/from the front ring, and they fit very neatly in the channel provided inside the door hook, even with the door closed.

## Software

I used the ESPHome Builder integration in Home Assistant to set up the ESP32 to control the lights, and also to connect via WiFi to my HomeAssistant instance. See [`busylight-esphome.yaml`](./busylight-esphome.yaml) in this repo for YAML setup details.

The `on_boot:` section is mostly a little light show to show that the board had booted up and was ready for commands.

The main function of the ESP32 is to run the [ESP32 RMT LED Strip](https://esphome.io/components/light/esp32_rmt_led_strip/) driver for the LEDs, which then appear in Home Assistant as if they were an RGB-controllable light. I'm just using simple colors for now, but animated effects seem possible to program.

It shows up as a lighting device in Home Assistant via ESPHome. I set up some scenes with Home Assistant, and they are very lightweight, but give [my macOS menu bar item app](https://github.com/swizzlevixen/busylight/) something to trigger. [Here is a sample scene](./busylight-scene-red.yaml), that turns the LEDs red.
