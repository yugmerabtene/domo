# Cours « De l'électronique au robot mobile » (14 chapitres)

> Repo privé : https://github.com/yugmerabtene/domotique-2

---

## Sommaire

### Chapitre 1 : Grandeurs électriques, sécurité et prise en main du multimètre

* **1.1 Grandeurs de base :** tension (V), intensité (A), résistance (Ω) et puissance (W).
* **1.2 Lois fondamentales :** loi d'Ohm (U = R · I) et puissance électrique (P = U · I).
* **1.3 Alimentation et masse :** capacité d'une source vs consommation réelle, courant DC vs AC, référence de masse (GND) et masse commune.
* **1.4 Niveaux logiques :** seuils `0` et `1`, logique **3,3 V** vs **5 V** et prévention des surtensions.
* **1.5 Utilisation du multimètre :** continuité, tension DC en parallèle, résistance hors circuit et courant DC en série.

**Statut :** `Done` — [`chapitre-01.md`](chapitre-01.md)

---

### Chapitre 2 : Composants électroniques et TP sans carte programmable

* **2.1 Composants passifs :** résistances (code couleurs, limitation de courant, pont diviseur) et condensateurs (capacité, polarité, découplage, charge/décharge RC).
* **2.2 Composants semi-conducteurs :** diodes (redressement, protection, roue libre), LED (chute de tension directe) et transistors (BJT et MOSFET en commutation).
* **2.3 Capteurs et actionneurs simples :** boutons-poussoirs, capteurs résistifs, charges légères et pilotage de puissance.
* **2.4 TP sur breadboard (sans carte) :** câblage et mesures réelles d'une LED protégée, d'un pont diviseur, d'un circuit RC et d'une commutation par transistor.

**Statut :** `Done` — [`chapitre-02.md`](chapitre-02.md)

---

### Chapitre 3 : Microprocesseur, microcontrôleur et ordinateur système

* **3.1 Microprocesseur (MPU) :** cœur de calcul, gestion mémoire (MMU), caches et exécution d'un système d'exploitation complet.
* **3.2 Microcontrôleur (MCU) :** intégration CPU, mémoire (SRAM, Flash) et périphériques (GPIO, ADC, timers, bus série) ; déterminisme et basse consommation.
* **3.3 Système / ordinateur complet (SBC) :** assemblage matériel (calcul, mémoire, stockage, alimentation, E/S) et pile logicielle (firmware, noyau, OS, espace utilisateur).
* **3.4 Rôles dans un robot :** pourquoi confier le temps réel bas niveau au microcontrôleur et la supervision/réseau/vision au Raspberry Pi.

**Statut :** `Done` — [`chapitre-03.md`](chapitre-03.md)

---

### Chapitre 4 : Présentation du Raspberry Pi et architecture matérielle

* **4.1 Vue d'ensemble de la carte :** SoC (CPU ARM, GPU), RAM, stockage (microSD / NVMe selon modèle) et alimentation.
* **4.2 Connectivité et interfaces :** Wi-Fi et Bluetooth (architecture matérielle/logicielle, usages, limites), Ethernet, USB et vidéo.
* **4.3 Préparation système :** installation de l'OS, accès terminal/SSH, vérifications matérielles et bonnes pratiques d'administration.

**Statut :** `In Progress` (cadrage terminé, livrables produits, relecture en cours) — [`chapitre-04.md`](chapitre-04.md)

---

### Chapitre 5 : Les broches GPIO du Raspberry Pi en détail

* **5.1 Repérage et brochage :** numérotation physique (1–40) vs numérotation BCM, rails 5 V / 3,3 V et broches GND.
* **5.2 Modes d'utilisation des GPIO :** entrée (`Input`) avec pull-up / pull-down, sortie (`Output`) en 3,3 V et limites de courant.
* **5.3 Fonctions alternatives et bus :** UART, I2C, SPI et PWM.
* **5.4 Limites sous Linux et sécurité :** absence de temps réel strict depuis l'espace utilisateur, protection des broches 3,3 V et câblage fiable.

**Statut :** `Not Started`

---

### Chapitre 6 : Premiers montages et pilotage sur Raspberry Pi

* **6.1 Sorties numériques :** commander une LED ou une charge via transistor depuis un script.
* **6.2 Entrées numériques :** lire un bouton-poussoir ou un capteur tout-ou-rien en gérant l'état de repos et le rebond.
* **6.3 Premiers capteurs/actionneurs sur bus :** lecture d'un capteur simple (I2C) et génération d'un signal modulé (PWM).

**Statut :** `Not Started`

---

### Chapitre 7 : Introduction aux microcontrôleurs pour l'embarqué

* **7.1 Architecture d'une carte MCU :** broches d'E/S, alimentation, oscillateur, mémoires et interfaces de programmation/débogage.
* **7.2 Cycle d'exécution d'un firmware :** initialisation (`setup`), boucle principale (`loop`), lecture d'entrées et pilotage de sorties sans OS lourd.
* **7.3 TP de prise en main MCU :** câblage minimal, téléversement et validation au multimètre des signaux générés.

**Statut :** `Not Started`

---

### Chapitre 8 : Temps réel, interruptions et contrôle moteur sur le robot

* **8.1 Limites de la boucle bloquante sur un robot :** pourquoi `delay()` et le `polling` empêchent de réagir à temps à un obstacle ou un arrêt d'urgence.
* **8.2 Interruptions matérielles (IRQ) :** déclenchement sur front (fin de course, codeur de roue), règles d'écriture d'une ISR (`volatile`, traitement court) et anti-rebond.
* **8.3 Timers matériels et PWM :** réglage de fréquence et rapport cyclique pour la vitesse moteur et cadencement périodique sans bloquer le CPU.
* **8.4 Machine à états pour le robot :** modélisation des états (*Attente*, *Avancer*, *Obstacle*, *Évitement*, *Sécurité*) et transitions propres.
* **8.5 TP :** déplacement réactif et arrêt immédiat sur interruption matérielle.

**Statut :** `Not Started`

---

### Chapitre 9 : Alimentation embarquée et motorisation du châssis

* **9.1 Énergie sur batterie :** choix des accus, autonomie, chutes de tension au démarrage moteur et régulation (buck / linéaire).
* **9.2 Séparation puissance / logique :** découplage, filtrage des parasites moteurs, diodes de roue libre et masse commune propre.
* **9.3 Drivers moteurs et ponts en H :** contrôle du sens de rotation (avant, arrière, freinage, roue libre) et de la vitesse via PWM.
* **9.4 TP châssis :** câblage des moteurs et drivers, mesures de courant en charge et validation des manœuvres de base (avancer, reculer, pivoter).

**Statut :** `Not Started`

---

### Chapitre 10 : Capteurs de navigation et acquisition analogique

* **10.1 Conversion analogique-numérique (ADC) :** résolution, tension de référence, échantillonnage et bruit électrique.
* **10.2 Capteurs de proximité et d'environnement :** télémétrie (ultrasons, infrarouge ou laser), suivi de ligne et capteurs de contact.
* **10.3 Filtrage et calibration :** moyennage, rejet des mesures aberrantes et étalonnage sur le terrain réel.
* **10.4 TP perception :** acquisition multi-capteurs sur le robot et détection fiable d'obstacles.

**Statut :** `Not Started`

---

### Chapitre 11 : Bus de communication et télémétrie embarquée

* **11.1 Bus locaux sur le robot :** I2C (capteurs inertiels / télémètres, pull-ups, adresses), SPI (périphériques rapides) et UART (liaison série).
* **11.2 Diagnostic matériel des bus :** vérification des niveaux logiques, identification des conflits d'adresses et pannes de câblage.
* **11.3 Protocole de communication simple :** formatage des trames (commandes moteur / retours capteurs), délimiteurs, contrôle d'intégrité (checksum/CRC) et gestion des timeouts.

**Statut :** `Not Started`

---

### Chapitre 12 : Architecture hybride — coupler MCU et Raspberry Pi sur le robot

* **12.1 Répartition des responsabilités :** le MCU pilote les moteurs, encodeurs et capteurs temps réel ; le Raspberry Pi gère le réseau (Wi-Fi), la supervision, les logs et les traitements lourds.
* **12.2 Liaison physique et logicielle MCU ↔ Raspberry Pi :** interconnexion série (UART ou USB) en **3,3 V** strict, synchronisation et sécurité en cas de perte de liaison (arrêt automatique des moteurs).
* **12.3 Interface de contrôle et télémétrie :** envoi d'ordres de déplacement et remontée de l'état du robot (batterie, capteurs, état courant) vers le Raspberry Pi.

**Statut :** `Not Started`

---

### Chapitre 13 : Intégration mécanique, câblage propre et fiabilisation

* **13.1 Passage de la breadboard au châssis :** fixation des cartes, routage des câbles puissance vs signal, connectique fiable et protection contre les courts-circuits.
* **13.2 Sûreté de fonctionnement :** watchdog sur MCU, bouton/coupure d'arrêt d'urgence, surveillance de tension batterie et gestion des pannes capteurs.
* **13.3 Tests unitaires et validation au multimètre :** procédure systématique de vérification avant toute mise sous tension complète.

**Statut :** `Not Started`

---

### Chapitre 14 : Projet final — Robot autonome et supervisé

* **14.1 Cahier des charges du robot :** objectifs de déplacement (évitement d'obstacles, suivi de parcours ou pilotage hybride) et critères de réussite.
* **14.2 Intégration et mise au point :** assemblage complet, calibration des vitesses et des seuils capteurs sur piste d'essai.
* **14.3 Recette et démonstration :** tests en conditions réelles et dégradées, analyse des journaux/mesures et présentation technique du fonctionnement.

**Statut :** `Not Started`

---

## Convention des schémas techniques

**Tous les schémas techniques des chapitres 4 à 14 doivent être rédigés en Mermaid** (diagrammes de blocs, flux, séquences, architecture). Plus de schémas ASCII.

Les chapitres 1 à 3 ont été validés avec des schémas ASCII ; ils sont conservés en l'état.

Le chapitre 4 utilise déjà des schémas Mermaid.

---

## Structure du dépôt

```
chapitre-01.md   # Grandeurs électriques, sécurité, multimètre (Done)
chapitre-02.md   # Composants électroniques, TP sans carte (Done)
chapitre-03.md   # MPU / MCU / SBC (Done)
chapitre-04.md   # Raspberry Pi et architecture matérielle (In Progress)
...
chapitre-14.md   # Projet final (à faire)
README.md        # Ce fichier (sommaire)
sommaire.md      # Sommaire détaillé (source)
memory/          # État du projet, backlog, décisions, sprints
```
