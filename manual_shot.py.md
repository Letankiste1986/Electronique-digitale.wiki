```
from Rotary import RotaryEncoder
from servo import Servo
from ecran import oled
from machine import Pin
import time
import uasyncio as asyncio
from test_service import analyse_commande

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


liste_menu = [(0, 0), (43, 0), (86, 0)]
liste_menu_texte = ["stock", "shots", "drink"]
shot_boissons = [None, None, None, None]
menu_pos = 1
shot_selection = 0
boissons_dispo = lire_boissons('specs.txt')
etat_menu = "principal"
etat_commande = "vide"
boisson_selection = 0
button = Pin(7, Pin.IN, Pin.PULL_UP)


def afficher_menu_principal():
    for i in range(3):
        boutton = liste_menu[i]
        if i != menu_pos:
            oled.rect(boutton[0], boutton[1], 42, 15, 1)
            oled.text(liste_menu_texte[i], boutton[0] + 2, boutton[1] + 2, 1)
        else:
            oled.rect(boutton[0], boutton[1], 42, 15, 1, 1)
            oled.text(liste_menu_texte[i], boutton[0] + 2, boutton[1] + 2, 0)

def afficher_shots():
    largeur = 10
    hauteur = 15
    espacement = 15
    marge_gauche = (128 - (4 * largeur + 3 * espacement)) // 2
    y = 30
    for i in range(4):
        x = marge_gauche + i * (largeur + espacement)
        if i == shot_selection:
            if shot_boissons[i] != None:
                oled.rect(x - 7, y - 2, largeur + 15, hauteur + 4, 1)  # contour sélection
            else:
                oled.rect(x - 2, y - 2, largeur + 4, hauteur + 4, 1)  # contour sélection
        if shot_boissons[i] != None:
            oled.text(shot_boissons[i][:2], x-3, y+3, 1)  # Boisson abrégée
        else:
            oled.rect(x, y, largeur, hauteur, 1)
            
            
    if shot_selection == 4:
        oled.rect(18,48,90,20,1,1)
        oled.text("confirmer?",20,50,0)
        
    else:
        oled.text("confirmer ?",20,50,1)


def afficher_boisson_selection():
    oled.text("Choix boisson:", 10, 20, 1)
    for i, b in enumerate(boissons_dispo):
        prefix = ">" if i == boisson_selection else " "
        oled.text(f"{prefix} {b}", 20, 35 + i * 10, 1)

def afficher_confirmation():
    oled.text("Appuie sur 'drink'", 10, 30, 1)
    oled.text("pour valider", 20, 40, 1)

async def afficher_menu(encoder):
    global etat_menu,menu_pos,shot_selection,shot_boissons,boissons_dispo,boisson_selection
    
    
    
    oled.invert(False)
    last_pos = encoder.get_position()
    while True:
        oled.fill(0)
        pos = encoder.get_position()
        # Navigation par rotation
        if last_pos < pos:
            last_pos = pos
            if etat_menu == "principal" or etat_menu == "confirmation":
                menu_pos = (menu_pos + 1) % 3
            elif etat_menu == "shots_selection":
                shot_selection = (shot_selection + 1) % 5
            elif etat_menu == "boisson_selection":
                boisson_selection = (boisson_selection + 1) % len(boissons_dispo)
        elif last_pos > pos:
            last_pos = pos
            if etat_menu == "principal" or etat_menu == "confirmation":
                menu_pos = (menu_pos - 1) % 3
            elif etat_menu == "shots_selection":
                shot_selection = (shot_selection - 1) % 5
            elif etat_menu == "boisson_selection":
                boisson_selection = (boisson_selection - 1) % len(boissons_dispo)

        # Affichage selon état
        afficher_menu_principal()

        if etat_menu == "principal":
            if menu_pos == 1:
                afficher_shots()

        elif etat_menu == "shots_selection":
            afficher_shots()

        elif etat_menu == "boisson_selection":
            afficher_boisson_selection()

        elif etat_menu == "confirmation":
            afficher_confirmation()

        oled.show()
        # Simulation du bouton clic (remplace avec ton bouton réel)
        if encoder.is_pressed():
            if etat_menu == "principal":
                if menu_pos == 1:
                    etat_menu = "shots_selection"
            
            elif etat_menu == "shots_selection" and shot_selection == 4:
                print('goooooooooooo')
                etat_menu = "confirmation"
                compteur = 0
                for i in shot_boissons:
                    if i == None:
                        compteur += 1
                if compteur == 4:
                    etat_commande = "vide"
                elif compteur > 0:
                    etat_commande = "partiel"
                else:
                    etat_commande = "complet"
            
            elif etat_menu == "shots_selection":
                etat_menu = "boisson_selection"
            
            elif etat_menu == "boisson_selection" :
                # Associe boisson au shot sélectionné
                shot_boissons[shot_selection] = boissons_dispo[boisson_selection]
                etat_menu = "shots_selection"
            
            elif etat_menu == "confirmation" and etat_commande != "vide":
                if menu_pos == 2:  # Drink
                    # Ici, tu peux déclencher le processus de distribution
                    print("Drinks en cours :", shot_boissons)
                    analyse_commande(shot_boissons)
                    shot_selection = 0
                    shot_boissons = [None, None, None, None]
                    etat_menu = "principal"
                    etat_commande = "vide"
            encoder.button_pressed = False
        if button.value() == 1:
            stop()
        await asyncio.sleep(0.1)

async def move_servo(encoder):
    while True:
        if not button.value():  # Appuyé = 0 (LOW)
            print("Bouton pressé !")
        S = Servo(22)
        await asyncio.sleep(0.15)

running_task = None

async def main():
    print('main')
    encoder = RotaryEncoder(9, 8, 6)
    await asyncio.gather(
        encoder.read_encoder(),
        encoder.read_button(),
        afficher_menu(encoder),
        move_servo(encoder)
    )

async def start():
    global running_task
    if running_task is None:
        running_task = asyncio.create_task(main())

def stop():
    global running_task
    if running_task is not None:
        running_task.cancel()
        running_task = None

```