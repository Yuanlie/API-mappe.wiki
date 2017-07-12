# Bug1
## Autor
Lie Yuan
## Modul
Die Kontroll das Programms
## Beschreibung des Fehlers
Auf LCD wird kein Count-down,sondern die Vergrößerung der Zahl gezeigt.
## Wie ist der Fehler zu reproduzieren.
commit 184c31dc97aa19912f3b598f6b701ff2d345a6e1


kommand if (millis() < minutes) benutzen.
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


