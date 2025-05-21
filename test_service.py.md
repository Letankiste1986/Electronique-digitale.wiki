```
from servo import Servo
from machine import Pin
import time
from ecran import oled

#servo
s = Servo(22)
angles = [38,69,105,140]
pos_base = 90

#pumps
P1 = Pin(16,Pin.OUT)
P2 = Pin(17,Pin.OUT)
P3 = Pin(18,Pin.OUT)
liste_pomp = [P1,P2,P3]

#laser
L1=Pin(10,Pin.IN)
L2=Pin(11,Pin.IN)
L3=Pin(12,Pin.IN)
L4=Pin(13,Pin.IN)
liste_laser = [L1,L2,L3,L4]

#boissons
def lire_boissons(fichier):
    boissons = []
    try:
        with open(fichier, 'r') as f:
            for ligne in f:
                boisson = ligne.split(':')
                boisson[0] = boisson[0].strip()
                if boisson[0] == 'boissons':
                    boissons = boisson[1].strip().split(',') 
    except OSError:
        print("Erreur : fichier introuvable.")
    return boissons

boissons = lire_boissons('specs.txt')
    

def analyse_commande(shots = list):
    for i in range(4):
        if shots[i] != None:
            p_nbr = boissons.index(shots[i])
            s.move(angles[i])
            oled.fill(0)
            oled.text("shot nÂ°" + str(i),10,25,1)
            oled.rect(10,45,60,15,1)
            oled.rect(10,45,15*(i+1),15,1,1)
            oled.show()
            print(liste_laser[i].value())
            if liste_laser[i].value() == 1:
                time.sleep(1)
                liste_pomp[p_nbr].value(1)
                time.sleep_ms(6000)
                liste_pomp[p_nbr].value(0)
                time.sleep(1)
    oled.fill(1)
    oled.text('FINI !!!',32,32,0)
    oled.show()
    time.sleep(3)
```