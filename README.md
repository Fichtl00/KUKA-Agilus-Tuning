# KUKA KR AGILUS: Antriebs-Tuning in Isaac Sim 6.2

Tuning der Gelenkantriebe für **KR 10 R900-2** und **KR 10 R1100-2** (KR AGILUS, 2. Generation)
in Isaac Sim 6.2 / PhysX. Erstellt am 02.12.2026 mit dem Skill `robotune` (Repo
KUKA-Physical-AI, `.claude/skills/robotune`). Dort stehen die Auslegungsregeln und die
Stolperfallen.

## Ergebnis in Kürze
- **Asset:** `robots/<modell>/usd/<modell>/<modell>.usda` enthält getunte Gains und
  Gelenkreibung. Die Momentgrenzen sind die URDF-Werte. Variante `Physics = physx` muss
  gewählt werden.
- **Spec-Version:** `scenes/tuning_spec[_load].usda` mit angehobenen Maximalmomenten und
  Geschwindigkeitsgrenzen. Damit erreicht der Roboter mit **Nennlast 5 kg** im ungünstigsten Fall
  des Lastdiagramms seine Achsgeschwindigkeiten in t_a.
- **Mit URDF-Grenzen und Nennlast** erreichen die Achsen nur 77–98 % der Nenngeschwindigkeit, bei
  Bahnfehlern bis 38°.

## Quellen
| Was | Quelle |
|---|---|
| Kinematik, Massen, Trägheiten, Grenzen | [kuka-ros/kuka_robot_descriptions](https://github.com/kuka-ros/kuka_robot_descriptions) (KUKA) Commit `5ddbc41`, `kuka_agilus_support`. Nachfolger des archivierten [kroshu/kuka_robot_descriptions](https://github.com/kroshu/kuka_robot_descriptions); die beiden Makros sind dort (`master`, `d2fa437`) identisch (Apache-2.0, `robots/LICENSE.kuka_robot_descriptions`), Makros `kr10_r900_2_macro.xacro` / `kr10_r1100_2_macro.xacro`. Die Trägheiten sind keine Platzhalter. |
| Nenn-/Maximallast, Lastdiagramm, Achsbereiche | KUKA-Datenblätter KR 10 R900-2 (0000-290-002) und KR 10 R1100-2 (0000-290-003), V10.1, 06.05.2019 |
| Achsgeschwindigkeiten 300/225/330/360/360/438 °/s | KUKA-Herstellerangabe zur KR AGILUS 2. Generation. Dort steht **nicht** „mit Nenntraglast“; die URDF hat bei A6 433 °/s. |

Nennlast laut Datenblatt: **5 kg**. Zitat: „designed for a rated payload of 5 kg in order to optimize the
dynamic performance … higher loads up to the maximum payload may be used … verified using
KUKA.Load“. Maximallast 11,1 kg (R900-2) bzw. 10,9 kg (R1100-2), nur bei Lz = Lxy = 0.
Lastdiagramm (aus der Grafik abgelesen, ungefähr):
- 5 kg: Lz ≈ 311 mm bei Lxy = 0, Lz ≈ 257 mm bei Lxy ≈ 203 mm
- 10 kg: Lz ≈ 111 mm bei Lxy = 0, Lz ≈ 86 mm bei Lxy ≈ 101 mm

## Auslegung
Regeln (Details im Skill):
- **Kp:** A1–A3 mit ωn = 30 Hz auf die Trägheit ohne Last (Posen-Scan); A4–A6 mindestens 500 Nm/°.
- **Kd:** ζ = 1 bei der größten Trägheit über alle Lastfälle bis 10 kg, inklusive Eigenträgheit der
  Last (Würfel 0,1 m, Annahme).
- **Reibung:** iiwa7-Wert aus Isaac Lab (1,0 Nm), skaliert mit den URDF-Momenten (Annahme).
- **Spec-Kriterium (Annahme):** Mit 5 kg im ungünstigsten Fall erreicht jede Achse v_N in t_a. t_a
  ist die Zeit, die A2 ohne Last mit URDF-Momenten braucht. τ = J·v_N/t_a + τ_g + τ_c, nie unter
  URDF.
- **Geschwindigkeitsgrenze:** 1,1 × v_N, A6 1,25 × v_N. Die PhysX-Grenze drosselt die
  Beschleunigung schon darunter; mit 1,1 erreichte A6 im Lastdiagramm-Eck nur 93 %.

### KR 10 R900-2 (Reichweite 901 mm)

t_a = 0.189 s (derived: joint_2 without payload, URDF torque)

| | A1 | A2 | A3 | A4 | A5 | A6 |
|---|---|---|---|---|---|---|
| J0 ohne Last [kg·m²] (max. Posen-Scan) | 7.6010 | 6.9176 | 0.9420 | 0.0187 | 0.0062 | 0.0003 |
| JL mit Last [kg·m²] (alle Lastfälle) | 19.6976 | 18.5182 | 4.8213 | 0.8351 | 0.8185 | 0.2147 |
| τ_g Nennlast, ungünstigst [Nm] | 0.0 | 170.2 | 65.9 | 10.7 | 20.3 | 9.9 |
| **Kp [Nm/°]** | 4713.6 | 4289.8 | 584.2 | 500.0 | 500.0 | 500.0 |
| **Kd [Nm·s/°]** | 80.510 | 74.471 | 14.022 | 5.399 | 5.345 | 2.737 |
| **Coulomb-Reibung [Nm]** | 1.807 | 1.429 | 1.408 | 0.460 | 1.040 | 0.701 |
| Max Force URDF / Asset [Nm] | 318.1 | 251.5 | 154.9 | 50.6 | 41.6 | 28.0 |
| **Max Force Spec [Nm]** | 447.0 | 485.0 | 200.0 | 50.6 | 49.0 | 28.0 |
| Geschwindigkeitsgrenze URDF [°/s] | 300 | 225 | 330 | 360 | 360 | 433 |
| **Geschwindigkeitsgrenze Spec [°/s]** | 330 | 248 | 363 | 396 | 396 | 548 |
| Zeit bis v_N mit Nennlast, URDF-Momente [s] | 0.266 | 0.741 | 0.284 | 0.133 | 0.253 | 0.094 |

### KR 10 R1100-2 (Reichweite 1101 mm)

t_a = 0.249 s (derived: joint_2 without payload, URDF torque)

| | A1 | A2 | A3 | A4 | A5 | A6 |
|---|---|---|---|---|---|---|
| J0 ohne Last [kg·m²] (max. Posen-Scan) | 11.7250 | 10.8969 | 1.4326 | 0.0205 | 0.0062 | 0.0003 |
| JL mit Last [kg·m²] (alle Lastfälle) | 28.5981 | 27.2016 | 6.5821 | 0.8369 | 0.8185 | 0.2147 |
| τ_g Nennlast, ungünstigst [Nm] | 0.0 | 212.3 | 77.2 | 10.7 | 20.3 | 9.9 |
| **Kp [Nm/°]** | 7271.0 | 6757.5 | 888.4 | 500.0 | 500.0 | 500.0 |
| **Kd [Nm·s/°]** | 120.485 | 113.281 | 20.205 | 5.405 | 5.345 | 2.737 |
| **Coulomb-Reibung [Nm]** | 1.638 | 1.773 | 1.089 | 0.419 | 1.040 | 0.701 |
| Max Force URDF / Asset [Nm] | 288.4 | 312.0 | 119.8 | 46.1 | 41.6 | 28.0 |
| **Max Force Spec [Nm]** | 485.0 | 559.0 | 209.0 | 46.1 | 42.0 | 28.0 |
| Geschwindigkeitsgrenze URDF [°/s] | 300 | 225 | 330 | 360 | 360 | 433 |
| **Geschwindigkeitsgrenze Spec [°/s]** | 330 | 248 | 363 | 396 | 396 | 548 |
| Zeit bis v_N mit Nennlast, URDF-Momente [s] | 0.419 | 0.874 | 0.783 | 0.151 | 0.253 | 0.094 |
## Abnahme (Physik 240 Hz)
Läufe in `robots/<modell>/runs/`, Zusammenfassung in `robots/<modell>/summary.md`
(`summarize_runs.py`).

| Prüfung | KR 10 R900-2 | KR 10 R1100-2 |
|---|---|---|
| Trapez v/v_N, Nennlast 5 kg (Würfel, Lz 311, Eck 257/203), Spec | 100–102 % alle Achsen | 100–103 % alle Achsen |
| Trapez v/v_N, Nennlast 5 kg Eck, URDF-Grenzen | 77–98 % | 77–95 % |
| max. Bahnfehler Trapez 5 kg Spec / ohne Last | ≤ 7,5° / ≤ 7,4° | ≤ 7,0° / ≤ 7,2° |
| Überschwingen 0,1°-Sprung, 5 kg Spec | ≤ 2,8 % | ≤ 2,7 % |
| 10 kg (Lz 111 mm), Spec | A1 100 %, Bahnfehler A1 32° | A1 90 %, Bahnfehler A1 46° |
| Stresstest (Random Walk, Adversarial) | stabil | stabil |

Zu 10 kg: Laut Datenblatt ist der Roboter auf die Dynamik mit 5 kg ausgelegt. Für höhere Lasten
macht KUKA keine Dynamikzusage, daher wurde das Kriterium nur auf 5 kg angewendet.

## Struktur
```
robots/<modell>/
  <modell>.urdf, meshes/      flache URDF (xacro_to_urdf.py), ohne ros2_control
  robot_config.json           Eingaben (Geschwindigkeiten, Lastfälle, Regeln, Quellen)
  design.json                 Auslegung (design_drives.py)
  usd/<modell>/               USD-Asset (URDF USD Converter; Gains/Reibung eingetragen)
  scenes/tuning_{nominal,spec}[_load].usda   Tuning-Szenen (Overrides, 240 Hz, Würfel 5 kg bei Lz 311 mm)
  runs/*.json, summary.md     Messläufe (joint_drive_eval.py)
```

## Farbe
Die bewegten Glieder (link_1–link_5) sind im USD-Asset **KUKA-Orange**; Base und Flansch bleiben
schwarz bzw. dunkelgrau, die roten Akzente an link_2/link_4 bleiben unverändert. Geändert ist
nur das gemeinsame Material der vorher weißen Teile in `usd/<modell>/payloads/materials.usda`.
Die URDF-Meshes (`meshes/`) sind unverändert und bleiben weiß.

- Quelle: KUKA-Spezifikation KR AGILUS sixx (Spez KR AGILUS sixx V12, 26.03.2015), „Standard
  colors: Base (stationary) and covers on link arm: black (RAL 9011); moving parts: KUKA orange
  2567“. Das ist die 1. Generation. Für die 2. Generation ist die Farbe laut Hersteller wählbar
  (Standard weiß).
- Farbwert: Für „KUKA orange 2567“ liegt kein RGB-Wert vor. Verwendet ist das Web-Orange von
  kuka.com, sRGB `#FF5800` (linear 1.0 / 0.0976 / 0.0) — eine Näherung (OFFEN).
- Die schwarzen Abdeckungen am Arm sind im Mesh nicht als eigene Teile getrennt und daher
  ebenfalls orange.

## OFFEN
- Achsgeschwindigkeiten aus einem offiziellen Datenblatt bzw. der Betriebsanleitung (BA KR
  AGILUS-2, Abschnitt 4.5.2), insbesondere ob sie mit Nennlast gelten. Abweichung A6: 433 vs.
  438 °/s.
- Herkunft der URDF-Momente (`effort`); reale Gelenkmomente, Beschleunigungen, Bremsdaten.
- Lastdiagramm-Werte nur aus der Grafik abgelesen; Eigenträgheit der Last angenommen.
- Reibung und Armature: keine Herstellerdaten (Armature = 0).
- Geprüft wurde ein Posen-Scan (Dynamik) und die Stellung q = 0 (Simulation), nicht der ganze
  Arbeitsraum.
- Abgleich mit dem realen Roboter: Vorgehen und Werkzeuge in KUKA-Physical-AI
  `platform/sim/sim2real/MESSPLAN.md`; für den Agilus `sim2real_common.py` anpassen.

## Lizenz
Eigene Inhalte (Auslegung, Konfigurationen, Szenen, Auswertungen, Doku): Apache License 2.0, siehe
`LICENSE`. URDF, Meshes und daraus erzeugte USD-Assets stammen aus
[kuka-ros/kuka_robot_descriptions](https://github.com/kuka-ros/kuka_robot_descriptions)
(vormals `kroshu`; Copyright KUKA Hungaria Kft., Apache-2.0, `robots/LICENSE.kuka_robot_descriptions`) und wurden
verändert, siehe `NOTICE`.
