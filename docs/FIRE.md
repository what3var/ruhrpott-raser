# Was Ruhrpott-Raser in fire findet

Das Projekt ist der Extremtest für fire. Hier steht, was dabei an fire auffällt und noch offen ist: Fehler, Lücken und Umwege, mit dem Stand, auf
dem es gefunden wurde. Erledigtes fliegt raus (die Geschichte steht in git). Zuletzt geprüft mit fire `clippy` 0340c7c1 (26.12.2026).

## Sprache und Meldungen

| Fund | Umweg im Projekt | Stand |
|---|---|---|
| **Interner Fehler statt einer Meldung:** wer einen Enum-Wert wie eine Methode aufruft, bekommt „internal: The variable 'N' has no place in the program (an error of the compiler)“ - ohne Datei und Zeile. `namespace N { enum K { A = 1 } }`, dann `k == N.K.A()`. (Früher waren die Tasten von `ui` Methoden: `UI.Keys.Up()` in altem Code trifft genau das.) | die Klammern weg | offen |
| **Enum einer Bibliothek und gleichnamige Klasse eines anderen Pakets:** ruft eine Bibliothek `Mine.Material.Parse(v)` (oder `Values`) ihres eigenen Enums auf und importiert das Programm auch scene3d (mit der Klasse `Material`), bricht der Bau ab: E6003 „'my.lib' calls the method 'Parse' of 'Material' (module scene3d), which this version of scene3d does not have“. Der Namensraum geht im Verweis der Bibliothek offenbar verloren; `Mine.Material.A` und `v!Mine.Material` gehen. | `Raser.Materials.Parse` sucht den Namen selbst | offen, **stoppt den Bau** |
| **Die Diagnosen von `forge build` nennen keine Datei**, nur „(line 86)“ - auch `--report json` hat `"file": null`. In einem Projekt mit 117 Dateien ist die Stelle so nicht zu finden. `forge serve` (`checkProject`) kennt sie. | `forge serve` | offen (Wunsch: Datei und Spalte auch in `build` und `test`) |
| **`Math.Sqrt` gibt für den Typprüfer `any`** (wegen der Einheiten: die Wurzel aus m² ist m): `float d = Math.Sqrt(dx * dx + dy * dy)` ist eine Warnung TC001, rund 160 im Projekt. | keiner, nur Warnungen | offen (Wunsch: ein `float` ohne Einheit hinein gibt ein `float` heraus) |
| **`new float[32][n]` ist ein Feld von Feldern**, kein Feld aus `float[32]` (gelesen als `new float` mit zwei Größen). Ein gepacktes Feld mit Größe zur Laufzeit in ein Klassenfeld geht nur über eine Deklaration. | `float[32] fresh[n]`, dann `this.values = take fresh` (`Raser.HeightRaster`) | offen |
| Ein Objekt, das einem Konstruktor übergeben und in einem Feld gespeichert wird, stirbt mit dem Aufrufer, wenn es ein Temporärwert war (`new Voxelizer(Sample.Make(), ...)`). | `try x.TakeTo(this)` in den Konstruktoren | Absicht (Besitzmodell); der Typprüfer warnt inzwischen (TC031) |

## Bibliotheken

| Was | Warum | Stand |
|---|---|---|
| **`Http.Download` hat keinen Zugang mehr zu `userAgent`, `timeout`, `maxRedirects` und `tls`:** die Felder sind privat und haben keine Property (bei `Http.Client` heißen sie `UserAgent`, `Timeout`, ...). Vermutlich beim Umstellen auf „ohne Modifikator privat“ übersehen. | `raser fetch` lädt mit den Standardwerten; die OSM-API (sie verlangt einen eigenen User-Agent) über `Http.Client` | offen |
| `UI.Stepper` und `UI.Slider`: wo die Pfeile bzw. die Spur liegen (`ArrowAt`, `TrackStart`, `TrackEnd`, `ThumbX`), ist privat - ein eigenes Aussehen muss die Maus selbst auswerten. | `MenuChoice`, `MenuSlider` (src/Raser.Game/menu.fire) überschreiben `MouseUp`/`MouseDown`/`MouseMove` | offen (Wunsch: `protected`) |

## scene3d

| Was | Warum | Stand |
|---|---|---|
| **Die GPU lädt jedes neue Netz einzeln und wartet zweimal darauf** (`s3d_gpu_deviceBuffer`: Vertices und Indizes je ein `submitAndWait`), und zwar in dem Bild, das es zuerst zeigt; ohne DirectDrawing wird außerdem jedes Bild zurückgelesen und gewartet. Kommen viele Blöcke auf einmal, stockt das Bild. Mit `RenderAsync` geschieht beides im Render-Thread von scene3d. | `--async 1` (Standard) | mit diesem Stand nicht nachgemessen |
| **Kompakte Netze runden Texturkoordinaten auf 1/1024** (`s3d_meshCompact`: `uvStep` ist für alles bis 32 fest 1/1024, auch wenn das Netz nur 0 .. 1 benutzt). Bei einer Textur von 2048 Pixeln sind das 2 Texel, im Atlas des Spiels bis zu 20 cm je Ecke: Muster, die nicht nach der Weltachse liegen, bekommen von Viereck zu Viereck versetzte, wellige Fugen (Platten auf Plätzen). | keiner | offen (Vorschlag: nach der Zeile mit `uvStep` halbieren, solange es passt: `while (m->uvStep > 1.0f / 65536.0f && uvMax <= m->uvStep * 0.5f * 32767.0f) m->uvStep *= 0.5f;` - Zweierpotenzen, ganze Texel bleiben genau) |
| Keine Instanzen: ein Model an vielen Stellen braucht je Stelle ein `Object` (eine Zeichnung je Bild). Wunsch: `Object.Instances` (Lage und Drehung je Kopie, ein Model). | Laternen, Bänke, Bäume (um 1000 Props je Kachel): Raser.PropMesher setzt gedrehte Kopien der Vorlagen ins Netz des Blocks (im Worker) | offen |

## Werkzeuge

- **`forge build` nimmt TinyCC, wenn es auf dem Rechner eins gibt** (der „Build“-Compiler; gcc nur für `forge publish`). Ein Release ohne
  `--toolchain gcc` ist dann rund zehnmal langsamer (gemessen am 18.11.: Voxelisieren einer Kachel 534 s statt 74 s). Darum steht `--toolchain gcc`
  in allen Bauanleitungen. Wunsch: `-m RELEASE` nimmt den optimierenden Compiler.
