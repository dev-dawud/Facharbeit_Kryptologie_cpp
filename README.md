# Facharbeit_Kryptologie_cpp

> **Sind die Hashing Algorithmen MD5 und SHA-256 ihrem Alter gerecht ?**

Facharbeit_Kryptologie_cpp ist ein in C++ geschriebenes Programm, das im Rahmen meiner Facharbeit entwickelt wurde.
Es veranschaulicht, wie sich die Sicherheitsstandards bei der Passwortspeicherung über die Jahre entwickelt haben. 
Das Projekt enthält ein iterativ aufgebautes Authentifizierungssystem sowie verschiedene forensische Tools (Brute-Force, Rainbow-Tables), um diese Sicherheitsstandards einem praktischen Stresstest zu zeigen.

**[Facharbeit als PDF lesen](facharbeit_informatik_davidwahab.pdf) · [Code der Abgabe ansehen](https://github.com/dev-dawud/Facharbeit_Kryptologie_cpp/tree/v1.0.0) · [Zum Hauptmenü im Code](src/main.cpp)**

---


> **Hinweis**

> Verwende ausschließlich erfundene Testdaten. 
Version 1 speichert Passwörter absichtlich im Klartext. 
Das Programm ist ein Schulprojekt und für echte Benutzerkonten ungeeignet.


## Voraussetzungen

- Compiler version muss mind. die version **C++ 17** (oder neuer) sein
- Die Anwendung verwendet Windows-Funktionen über `<windows.h>` und ist somit nur für Windows optimiert.
- Für Linux/MacOS Alternativen müssen Bibliotheken wie `<chrono>` oder `<ctime>` als Ersatz implementiert und der Code leicht angepasst werden.
- Beliebige IDEs  funktionieren, am sichersten ist man bei visual Studio´.

> Hinweis:
> Die Bibliotheken für MD5 und SHA-256 sind im Repository enthalten. 
> Für den Vergleich der Login-Versionen brauchst du keine externe Passwortliste.


## Installation

### 1. Projekt herunterladen

Öffne PowerShell in dem Ordner, in dem du das Projekt ablegen möchtest.

```powershell
git clone https://github.com/dev-dawud/Facharbeit_Kryptologie_cpp.git
cd Facharbeit_Kryptologie_cpp
```

Alternativ kannst du auf der [Repository-Seite](https://github.com/dev-dawud/Facharbeit_Kryptologie_cpp) unter Code -> Download ZIP das Projekt herunterladen.
Entpacke das Archiv vollständig und öffne den entpackten Ordner.

Nachdem das Projekt heruntergeladen wurde, ist es wichtig, die ``rockyou.txt`` aus folgendem [Repository](https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt) von Github herunter zu laden und entpacken.

>WICHTIG: die datei muss in den Ordner ``data/list`` liegen bzw. verschoben werden:

 ```bash
 cd Facharbeit_Kryptologie_cpp/data/list
 ```

### 2. Projekt in beliebiger IDE öffnen und starten

>#### Compilereinstellungen & Sicherheitshinweise

>1. Bevor das Programm ausgeführt wird, wäre es ratsam in der IDE unbedingt vom **Debug**-Modus in den **Release (x64)**-Modus zu wechseln. 
>Nur so erhält man die volle Performance, die besonders für die Brute-Force Algorithmen entscheidend ist.
>2. Da das Programm auffällige Algorithmen wie Brute-Force simuliert, kann es vorkommen, dass der Windows Defender oder andere Antivirenprogramme fälschlicherweise beim ausführen anschlagen.
>Es wird empfohlen, den Projektordner vor dem Kompilieren auf die Whitelist zu setzen.

(Beispiel für Visual Studio)
1. Öffne die Projektmappe [AuthSystem_Facharbeit_2026.slnx](AuthSystem_Facharbeit_2026.slnx) in Visual Studio.
2. Starte die Anwendung mit **Strg + F5**. Im Konsolenfenster sollte jetzt das  abgebildete Hauptmenü erscheinen.

![menü Vorschau](data/img/menu_preview.png)


## Nutzung
Im folgenden wird ein Beispiel Programm ausgeführt: 

1. Wähle im Hauptmenü **1. Versionen** und anschließend **Version 3**.
2. Registriere zwei erfundene Konten, etwa `anna@example.org` und `ben@example.org`. Verwende für beide dasselbe erfundene Testpasswort.
3. Wiederhole die beiden Registrierungen in **Version 4** mit denselben Testdaten.
4. Öffne die folgenden `data/user/v3_users_dat.txt ` und `data/user/v4_users_dat.txt` Dateien in einem Texteditor und vergleiche die Hashwerte jeweils innerhalb einer Datei.

Weitere Nutzungsmöglichkeiten:
(start vom Hauptmenü)

1. Über Option 4 die Stärke des gewünschten Passworts messen
2. Über Option 3 einen Hash des Passworts erzeugen (MD5 oder SHA-256, mit ode ohne Salt)
3. Den Hash kopieren und über Option 2 mit den Hacker-Tools testen
4. Über Option 1 die verschiedenen Login versionen ausprobieren, testen und vergleichen
   

>Hinweis: Die [Git-Regeln](.gitignore) schließen die lokal erzeugten Textdateien unter `data/user/` von der Versionsverwaltung aus.

---

## Projektumfang

### Die sechs Versionen des Login-Systems

| Version | Was ändert sich? | Quellcode |
| --- | --- | --- |
| 1. Klartext | Das Passwort steht direkt in der Benutzerdatei. Dieses bewusst unsichere Beispiel bildet den Ausgangspunkt. | [Version 1](include/src/versionen/main_v1_unsicher.h) |
| 2. MD5 | Das Programm berechnet vor dem Speichern einen MD5-Hash des Passworts. | [Version 2](include/src/versionen/main_v2_hashing_MD5.h) |
| 3. SHA-256 | Die Hashfunktion wechselt zu SHA-256. Gleiche Passwörter ergeben weiterhin gleiche Hashwerte. | [Version 3](include/src/versionen/main_v3_hashing_SHA256.h) |
| 4. Salt | Bei jeder Registrierung erzeugt das Programm einen zufälligen Salt mit 16 Zeichen. | [Version 4](include/src/versionen/main_v4_salted_hashing.h) |
| 5. Pepper | Zusätzlich fließt ein gemeinsamer Wert in die Berechnung ein. Der Pepper steht hier zu Demonstrationszwecken im Quellcode und ist damit öffentlich. | [Version 5](include/src/versionen/main_v5_peppered_hashing.h) · [Logik](include/src/versionen/backend/AuthManager-v5.h) |
| 6. Simulierter zweiter Anmeldeschritt | Das Programm zeigt einen sechsstelligen Code im selben Konsolenfenster an. Eine SMS wird dabei nicht verschickt. | [Version 6](include/src/versionen/main_v6_2fa.h) · [Logik](include/src/versionen/backend/AuthManager.h) |


![Versionen Vorschau](data/img/versions_preview.png)

---

## Forensische Tools

Die Tools zeigen verschiedene Angriffsmethoden und zeigen, wie unsicher die früheren Versionen sind.

![tools Vorschau](data/img/tools_preview.png)

### Datei auslesen
- liest die gespeicherten Nutzerdaten jeder Version aus
- zeigt den Unterschied zwischen Klartext und Hash

### Rainbow-Table
[main_rainbow_table.h](include/src/tools/main_rainbow_table.h)

- nutzt die `rockyou.txt` Passwortliste zum Abgleich
- zusätzlich wird eine externe API für die Suche verwendet
- zeigt, wie schnell Passwörter ohne Salt geknackt werden können

### Brute-Force
[main_brute_force.h](include/src/tools/main_brute_force.h)

- generiert systematisch alle möglichen Zeichenkombinationen
- erkennt automatische den hashtyp anhand der Hash Länge
- Zeitmessung für die Dauer des Angriffs
- Funktioniert für Passwörter bis 7 Zeichen (ab 6 Zeichen sehr langsam)

### Automatischer Angriff
[main_hack.h](include/src/tools/main_hack.h)

- Kombiniert Rainbow Table und Brute Force
- erkennt automatisch, ob es sich um einen MD5- oder SHA-256-Hash handelt
- versucht zuerst die Passwortliste, dann die API, und als letzte Option Brute Force

---

## Zusätzliche Module

### Hash Generator

![hashgen Preview](data/img/hashgen_preview.png) 

[hashGenerator.h](include/src/hashGenerator.h)

- erzeugt MD5- oder SHA-256 Hashes
- Optional mit Salt für erhöhte Sicherheit
- Generierte Hashes können direkt mit den Hacker Tools getestet werden

### Passwortstärke tester (Entropie)
[entropy.h](include/src/entropy.h)

Berechnet die Passwortstärke mit der Shannon-Entropie.
Dabei hat die Entropieanzeige Grenzen.
Die Formel `H = n × log₂(96)` setzt voraus, dass jedes der `n` Zeichen unabhängig und gleichverteilt aus 96 Möglichkeiten gewählt wird. 
Für zwei gleich lange ASCII-Eingaben zeigt das Programm daher denselben Wert an, selbst wenn eine nur aus einem wiederholten Buchstaben besteht.

Tabelle der möglichen Ergebnisse:

| Entropie (Bits) | Bewertung |
|:---:|:---:|
| < 24     | Sehr schwach |
| 24 – 49  | Schwach      |
| 50 – 74  | Akzeptabel   |
| 75 – 100 | Stark        |
| ≥ 100    | Sehr stark   |

---
## Ergebnisse und Erkenntnisse

Im Rahmen meiner Facharbeit konnte ich untersuchen, welchen Einfluss
verschiedene Verfahren der Passwortspeicherung auf die Sicherheit
eines Authentifizierungssystems haben.

Dabei haben sich insbesondere folgende Erkenntnisse ergeben:

- Der Wechsel von MD5 zu SHA-256 allein reicht für eine sichere
  Passwortspeicherung nicht aus.
- Individuelle Salts sorgen dafür, dass identische Passwörter
  unterschiedliche Hashwerte erhalten.
- Ein Pepper kann eine zusätzliche Sicherheitsebene bieten,
  sofern er getrennt von den Benutzerdaten und dem Quellcode
  gespeichert wird.
- Die Sicherheit eines Authentifizierungssystems hängt vom
  Zusammenspiel mehrerer Sicherheitsmaßnahmen ab.

Für ein produktives Authentifizierungssystem würde ich heute
ein speziell für die Passwortspeicherung entwickeltes Verfahren
wie Argon2id verwenden.

Die vollständigen Versuchsergebnisse, Messwerte und deren
Auswertung sind in meiner [Facharbeit](facharbeit_informatik_davidwahab.pdf)
zu finden.


## Projektstand und Feedback

Die Facharbeit entstand im Schuljahr 2025/26. 
Der Tag [v1.0.0](https://github.com/dev-dawud/Facharbeit_Kryptologie_cpp/tree/v1.0.0) hält den ursprünglichen Code vom 17. Mai 2026 fest. 
Auf `main` liegen die öffentliche PDF ohne Unterschrift und die nach der Abgabe überarbeitete Dokumentation.

Feedback zur Verständlichkeit, zum C++ Code und zu den Beispielen ist willkommen. Wenn dir ein Fehler auffällt, kannst du ein [Issue eröffnen](https://github.com/dev-dawud/Facharbeit_Kryptologie_cpp/issues).


## Verwendete Bibliotheken

- [picosha2](https://github.com/okdshin/PicoSHA2) – Header only SHA-256 Implementierung
- [md5.h/md5.cpp](http://www.zedwood.com/article/cpp-md5-function) – Header only MD5 Implementierung
- [rockyou.txt](https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt) – Passwortliste
- weitere Quellen die für das Projekt verwendet wurden, finden Sie in der Datei [RESSOURCES.md](RESSOURCES.md)

---

## Lizenz

Dieses Projekt steht unter der MIT Lizenz - weitere Informationen finden Sie in der Datei [LICENSE](LICENSE).
Für die eingebundenen Bibliotheken gelten die jeweiligen Lizenzhinweise.
