```
import uasyncio as asyncio
from machine import Pin

class RotaryEncoder:
    def __init__(self, clk_pin, dt_pin, sw_pin):
        self.clk = Pin(clk_pin, Pin.IN, Pin.PULL_UP)
        self.dt = Pin(dt_pin, Pin.IN, Pin.PULL_UP)
        self.sw = Pin(sw_pin, Pin.IN, Pin.PULL_UP)
        self.position = 0
        self.last_clk = self.clk.value()
        self.button_pressed = False

    async def read_encoder(self):
        while True:
            clk_now = self.clk.value()
            dt_now = self.dt.value()

            if clk_now != self.last_clk:
                if dt_now != clk_now:
                    self.position += 1
                else:
                    self.position -= 1
            self.last_clk = clk_now
            await asyncio.sleep_ms(1)  # Rapide mais non bloquant

    async def read_button(self):
        while True:
            if not self.sw.value():
                await asyncio.sleep_ms(20)  # Anti-rebond
                if not self.sw.value():
                    self.button_pressed = True
                    print("Bouton appuyé !")
                    while not self.sw.value():
                        await asyncio.sleep_ms(10)  # Attente relâchement
            await asyncio.sleep_ms(10)

    def get_position(self):
        return self.position

    def is_pressed(self):
        return self.button_pressed
```