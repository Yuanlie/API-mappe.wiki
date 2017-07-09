# Bug1
## Autor
Lie Yuan
## Modul
Die Kontroll das Programms
## Beschreibung des Fehlers
Auf LCD wird kein Count-down,sondern die Vergrößerung der Zahl gezeigt.
## Wie ist der Fehler zu reproduzieren.
commit 479b78320a65cad24abffcd73d6fd03286e402c5


kommand if (millis() < minutes * 1) benutzen.
# Bug2
## Autor
Lie Yuan
## Modul
Fun-Spiel
## Beschreibung des Fehlers
Auf LCD wird kein "DANCE" vor dem Beginn des Spieles gezeigt.
## Wie ist der Fehler zu reproduzieren.
commit defe49b4879512fb97dd409e3dc4ed1b09865355


ZB:Kommand lcd.print("Dance! xwyz!"); Also muss das Zeichen "" da sein.


