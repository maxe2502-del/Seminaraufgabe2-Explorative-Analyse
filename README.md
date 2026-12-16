# Seminaraufgabe 2 – Explorative Analyse der ZfP-Daten von Zahnrädern

**KI in der Materialdiagnostik** – BTU Cottbus-Senftenberg, WiSe 2026/27, Prof. Dr.-Ing. Constanze Tschöpe

Gruppe: Max Geisler, Marvin Drabik, Karl Jaeger

## Inhalt

| Datei | Beschreibung |
|---|---|
| `Seminaraufgabe2.ipynb` | Jupyter-Notebook mit dem vollständigen Code und allen gespeicherten Ausgaben und Grafiken |
| `requirements.txt` | benötigte Python-Pakete |

## Vorgehen im Notebook

1. 440 WAV-Signale der Zahnräder Z01–Z05 laden und in einen DataFrame schreiben (fn, sig, spec, pos, mID, time, rID, sID)
2. Gleichanteil entfernen, Zeitsignale je Zahnrad darstellen
3. Primäre Merkmalanalyse: 7 Merkmale je Signal (Leistung, Spitzenwert, spektraler Schwerpunkt, drei Bandenergien, Abklingzeit)
4. Sekundäre Merkmalanalyse: Standardisierung (StandardScaler) und Hauptkomponentenanalyse (PCA)
5. 2D-Darstellung der ersten beiden Hauptkomponenten nach Zahnrad (Z01–Z05), nach Kanal und nach Zustand (0 = beschädigt, 1 = gut)
6. Diskussion der Ergebnisse

## Ausführen

```
pip install -r requirements.txt
```

Die Messdaten sind nicht im Repository enthalten (Kursdaten aus Moodle). Zum Ausführen den Datensatz-Ordner `Seminaraufgabe_2_Datei` (mit dem Unterordner `sig`) neben das Notebook legen. Die Ergebnisse und Grafiken sind im Notebook bereits gespeichert und auch ohne Ausführen sichtbar.
