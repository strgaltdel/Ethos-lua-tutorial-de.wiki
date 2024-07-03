## **Ethos lua Basiswissen**
<br/><br/>
Ich möchte mit den absoluten Grundlagen starten, die überhaupt nichts zum Wissen um die Programmierung beitragen:
<br/><br/>
### **Lua Dateien: Namenskonvention und Ordnerstruktur**
<br/><br/>


#### **Wo gehören diese scripte hin, wo finde ich sie, wie gehe ich mit Ihnen als Datei um ?**

Grundsätzlich müssen sich alle scripte in einem Unterverzeichnis namens „scripts“ befinden.

Dieses Verzeichnis befindet sich standardmässig bei Sendern mit grösserem NAND Speicher auf dem Datenvolume / „Laufwerk“ namens „NAND“, bei Sendern mit kleinem NAND, wie z.B. X20 / X20s , auf der SD Card.

(Bei ersteren kann der Anwender übrigens selbst entscheiden, ob die scripte auf SD card auslagern möchte)

Lua scripte erkennt man am Suffix „\*.lua“ (unkompiliert), bzw „\*.luac“ (kompiliert)

Ein einfaches script, was ausschliesslich als eine Datei existiert  kann direkt mit einem frei wählbaren Dateinamen unter dem Ordner „/scripts“ abgelegt werden.

Als Alternative kann ein Unterordner angelegt werden, dann MUSS die Datei aber in „main.lua“ bzw „main.luac“ benannt sein !

Grundsätzlich empfehle ich die Variante mit dem Unterordner, da dies der Übersichtlichkeit dient.

Dem Ordner sollte ein eindeutig identifizierbarer Name gegeben werden.

Wie immer gilt es, sich an Namenskonventionen für Ethos zu halten

(maximale Dateilänge beachten+, Thema Sonderzeichen etc..)

<br/><br/>


### **Die unterschiedlichen Lua script Typen in Ethos**

Unter Ethos existieren diverse Lua-Script Typen, die hinsichtlich Funktionsumfang auf Ihr Aufgabengebiet „optimiert“ sind.

Die häufigsten sind:
<br/><br/>

 #### **Widget**

Der bekannteste Typ dürfte wohl das widget sein. Diese Luas werden in den Home screen verwendet.

Home Screens, also die screens, die man nach dem Einschalten sofort sieht bzw durch die man danach blättern kann, besitzen vom Benutzer definierte unterschiedliche layouts und damit Rahmengrössen für ein widget. (bis hin zum Vollbild).  Pro Rahmen kann ein lua konfiguriert werden. Das lua „lebt“ quasi in diesem Rahmen und sieht ihn als „Gültigkeitshorizont“.

Das bedeutet z.B. dass bei Zeichnen nicht aus diesem Rahmen hinaus gezeichnet werden kann, die obere linke Ecke hat immer die Koordinaten 0,0, Egal wo sich auf dem Bildschirm der Rahmen befindet.
<br/><br/>


#### **System-tool**



<br/><br/>
#### **Sourcescripte**


<br/><br/>
#### **die Registrierung**

Was bedeutet "Registrierung" ?

Alle auf dem Sender gefunden scripte werden beim Start "registriert" und daher dem Betriebssystem bekannt, er besitzt quasi einen "Katalog" von verfüfbaren scripts und kann Ihn während der Bedienung für Vorschlagslisten bzw Auflisten der Einmalscripte verwenden.

