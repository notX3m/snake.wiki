# How to Connect Your 16x16 LED Matrix

This is how to connect your new 16x16 LED matrix. If you look closely, you'll notice two middle wires with no casing at the very ends. 

1. Get an old USB-A cable and cut off the correct end (the end where the USB-A connector is still attached).
2. The cut end of the cable will reveal multiple wires and a metal casing. 

Next, slide a heat shrink tube onto the wire (make sure it's a good fit). We will need this later.

3. Solder the red wire to the red wire on the matrix and the black wire to the black wire on the matrix.
4. Now, take the heat shrink tube and slide it over the exposed ends of the wires. This step is necessary to protect the exposed wires.
5. Use a heat source (like a hot fan or heat gun) to shrink the tube and seal the wires. This will ensure the wires are insulated properly.

Now, you've successfully wired up the external power supply. 

6. Find a female plug and connect it to the male plug on the matrix.
7. Connect the green wire to any digital pin on the Arduino, and connect the white wire to GND (Ground).

You might be asking, "Where does the red wire go?" The answer is that the red wire typically serves as the power supply. However, since we've already connected an external power supply, we won't need the red wire.
