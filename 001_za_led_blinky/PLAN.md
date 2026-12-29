# LED Blinky on a custom board
## What I will do:
1. Create a custom board port by adding a new `board` folder, a `DTS` from scratch, an optional pin `control include`, a board `YAML` file, `Kconfig` files, and `CMakeLists` .
2. `Enable required on chip` peripherals in the DTS, add a leds node and an aliases section for `led0` and the console `UART`, then build the new board target with west.
3. Write a minimal `blinky` that uses the `GPIO` subsystem. Configure the `LED pin` and toggle it every `500` ms using `gpio_pin_configure_dt` and `gpio_pin_toggle_dt`.
4. Get device building from the devicetree using `DEVICE_DT_GET` or `device_get_binding`, and verify readiness with `device_is_ready`.
5. Inspect the merged devicetree with `west build -t devicetree` to confirm that the LED alias `maps` to the expected pin.
6. Keep the app `portable` by using device tree aliases instead of hard coded pins