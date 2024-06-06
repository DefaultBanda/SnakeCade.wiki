# FAQ

**Q1: How do I change the game speed?**
**A1**: Modify the `GAME_SPEED` constant in the code to adjust the game's speed.

**Q2: Can I add more LEDs to the NeoPixel strip?**
**A2**: Yes, but update the `NUM_LEDS` constant and ensure your power supply can handle the extra current.

**Q3: How do I reset the game manually?**
**A3**: Press the reset button wired to `BUTTON_RESET`.

**Q4: How can I modify the color of the snake or food?**
**A4**: Change the parameters in `strip.setPixelColor()` calls within the `drawGame()` function.

**Q5: What should I do if the LEDs flicker or show incorrect colors?**
**A5**: Check for voltage mismatches, ensure proper timing in your NeoPixel library, or consider using a logic level shifter.
