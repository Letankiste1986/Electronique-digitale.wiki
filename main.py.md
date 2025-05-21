```import sys
import wifi_step
from ecran import oled
import uasyncio as asyncio
import time
import network
import manual_shot
from machine import Pin



def get_pswrd_and_ssid():
    ssid = ''
    pswrd = ''
    try:
        with open('specs.txt','r') as f:
            for ligne in f:
                key, value = ligne.split(':')
                if key.strip() == 'MDPW':
                    pswrd = value.strip()
                elif key.strip() == 'wifi':
                    ssid = value.strip()
            return ssid,pswrd
    except:
        oled.fill(0)
        oled.text('no file specs',0,15,1)
        oled.show()
        return ''
    return ''


def connect():
    ssid,password = get_pswrd_and_ssid()
    oled.fill(0)
    timer = 0
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    wlan.connect(ssid, password)
    while not wlan.isconnected():
        for i in range(3):
            oled.fill(0)
            oled.text('initialisation',5,0,1)
            oled.hline(0,12,128,1)
            if i == 0:
                oled.text(f'wifi .   {timer}',5,15,1)
                print('1')
            elif i == 1:
                oled.text(f'wifi ..  {timer}',5,15,1)
                print('2')
            elif i == 2:
                oled.text(f'wifi ... {timer}',5,15,1)
                print('3')
            oled.show()
            time.sleep_ms(333)
        print(timer)
        timer += 1
    return timer
                
button = Pin(7, Pin.IN, Pin.PULL_UP)
current_mode = None 
online_task = None
manual_task = None

async def online_mode():
    while True:
        oled.fill(0)
        oled.text("online mode", 10, 10, 1)
        oled.show()
        print("Idle...")
        await asyncio.sleep(1)


async def control_loop():
    global current_mode, online_task, manual_task

    while True:
        switch_state = button.value()  # 0 = manual, 1 = idle

        if switch_state == 0 and current_mode != "manual":
            print("🔁 Passage en mode MANUAL")
            # Stopper l'idle si actif
            if online_task:
                online_task.cancel()
                try:
                    await online_task
                except asyncio.CancelledError:
                    pass
                online_task = None

            await manual_shot.start()
            current_mode = "manual"

        elif switch_state == 1 and current_mode != "online":
            print("🔁 Passage en mode Online")
            # Stopper le manual si actif
            online_task = asyncio.create_task(online_mode())
            current_mode = "online"

        await asyncio.sleep(0.1)

async def main():
    try:
        with open('specs.txt','x') as f:
            oled.text('waiting data...',5,10,1)
            oled.show()
            for _ in range(2):
                data = sys.stdin.readline()
                if data:
                    f.write(data)
                    f.flush()
                    print(f"Reçu : {data.strip()}")
        oled.fill(0)
        oled.text('Données reçues', 5, 20, 1)
        oled.show()
        time.sleep(2)
        connection = await wifi_step.main()
        oled.fill(0)
        oled.text(connection,0,15,1)
        oled.show()
    except:
        oled.fill(0)
        oled.text('Configuration OK',5,20,1)
        oled.show()

    time.sleep(2)
    ok_time = connect()
    oled.fill(0)
    oled.text('initialisation',5,0,1)
    oled.hline(0,12,128,1)
    oled.text(f'wifi OK {ok_time}',5,15,1)
    oled.show()

    # ✅ Lancer control_loop() une fois pour toutes
    asyncio.create_task(control_loop())
    while True:
        await asyncio.sleep(1)
        oled.text('welcome in shot_n_go',0,15,1)

 
    
    
try:
    asyncio.run(main())
except Exception as e:
    oled.fill(0)
    oled.text("Erreur",5,5,1)
    oled.show()
```