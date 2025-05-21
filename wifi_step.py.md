```
import uasyncio as asyncio
import wifi_manager
from ecran import oled 

async def main():
    print("Connexion en cours...")
    success = await wifi_manager.connect()
    oled.text(str(success),5,15,1)
    oled.show()
    if success:
        oled.fill(0)
        oled.text('connected !!',5,15,1)
        oled.show()
        return("✅ Connexion réussie !")
        # Lancer autre chose
    else:
        return("❌ Échec de connexion.")
```