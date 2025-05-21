```
import network
import time
import uasyncio as asyncio
from ecran import oled
from Rotary import RotaryEncoder

wlan = network.WLAN(network.STA_IF)
wlan.active(True)
time.sleep(1)

networks_available = []
sel = 0
connected = False
running = False

def get_pswrd():
    try:
        with open('specs.txt','r') as f:
            for ligne in f:
                key, value = ligne.split(':')
                if key.strip() == 'MDPW':
                    return value.strip()
    except:
        oled.fill(0)
        oled.text('no file specs',0,15,1)
        oled.show()
        return ''
    return ''

def stop():
    global running
    running = False

def is_connected():
    return connected

def afficher_wifi(liste_network, sel, window_size=4):
    oled.fill(0)
    oled.text("Choix wifi:", 10, 5, 1)

    # Calcul du début de la fenêtre d'affichage
    start = max(0, sel - window_size + 1) if sel >= window_size else 0

    # Afficher seulement une "fenêtre" des éléments visibles
    for i in range(start, min(start + window_size, len(liste_network))):
        prefix = ">" if i == sel else " "
        oled.text(f"{prefix} {liste_network[i].decode()}", 10, 20 + (i - start) * 10, 1)

    oled.show()

async def sel_wifi():
    global networks_available, sel, connected, running

    password = get_pswrd()
    encoder = RotaryEncoder(9, 8, 6)

    # Lancer en arrière-plan les tâches du rotary
    asyncio.create_task(encoder.read_encoder())
    asyncio.create_task(encoder.read_button())

    networks = wlan.scan()
    networks_available = [ssid for ssid, *_ in networks]
    sel = 0
    last_pos = 0
    running = True
    connected = False

    while running:
        oled.fill(0)
        pos = encoder.get_position()
        if pos != last_pos:
            if pos > last_pos:
                sel = (sel + 1) % len(networks_available)
            else:
                sel = (sel - 1) % len(networks_available)
            last_pos = pos

        afficher_wifi(networks_available, sel)
        oled.show()

        if encoder.is_pressed():
            ssid = networks_available[sel].decode()
            oled.fill(0)
            oled.text(f"Connexion a", 10, 10, 1)
            oled.text(f"{ssid}", 10, 25, 1)
            oled.show()

            wlan.connect(ssid, password)
            for _ in range(20):
                if wlan.isconnected():
                    connected = True
                    try:
                        with open('specs.txt','a') as f:
                            f.write(f'wifi : {ssid}')
                    except:
                        print('erreur')
                    stop()
                    break
                await asyncio.sleep(0.5)
                oled.text(str(_),10,10,1)
                oled.show()

        await asyncio.sleep(0.1)
        
async def connect():
    global connected, running
    connected = False
    running = True
    await sel_wifi()
    return connected
```