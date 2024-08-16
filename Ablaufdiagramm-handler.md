## Ablaufdiagramm: Handler

Um den Ablauf grob zu verdeutlichen, hier eine kleine Grafik, die zeigt, wann die Handler aufgerufen werden:

![image](https://github.com/user-attachments/assets/add3a5f5-e6f3-4055-a945-e2d0f911bef7)

In der Grafik wird auch ersichtlich, dass die Bildschirmanzeige erst durch den Aufruf der `lcd.invalidate()`-Methode aufgefrischt wird. Der `wakeup`-Handler sollte immer auch kontrollieren, ob sich auf der Anzeige etwas geändert hat (z.B. Werte etc.), und nur dann den aufwendigen Refresh durch `lcd.invalidate()` triggern.

*(Beim allerersten `widget`-Aufruf frischt Ethos übrigens ebenfalls das Display selbst auf.)*
