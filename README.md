# Longshot-VR-3D

<img width="1918" height="1078" alt="capture-3d-stereo" src="https://github.com/user-attachments/assets/fa013994-1e7f-4737-ad79-f5fa45cd1c75" />

**True stereoscopic 3D for Longshot 4.3.1, in a VR headset or on a 3D TV.**
The game draws one picture for each eye: no alternate frames, no depth trick.

[Français](#français) · [English](#english)

---

## Français

Longshot-VR-3D ajoute la VR et la vraie 3D à Longshot 4.3.1. Chaque œil reçoit sa propre image, dessinée par le jeu.

> **Aucun fichier du jeu n'est fourni ici.** Il vous faut votre propre copie du jeu, et Longshot 4.3.1 doit déjà marcher chez vous.

### Les modes

| Mode | Ce qu'il fait |
| --- | --- |
| Écran plat (2D) | Longshot normal |
| VR immersive (6DoF) | Le jeu autour de vous, à la troisième personne |
| 3D stéréo pour TV 3D (SBS / TAB) | Une image par œil, côte à côte ou haut et bas |
| Mode cinéma 3D en VR | Un grand écran 3D devant vous, dans le casque |

### Installation

1. Téléchargez `Longshot-VR-3D.zip` dans la page **Releases**, puis décompressez-le.
2. Posez `Longshot3D.exe` à côté du lanceur de Longshot.
3. Ouvrez-le une fois : il s'installe.
4. Lancez Longshot comme d'habitude et cliquez sur « Jouer ». Une fenêtre propose les quatre modes.

Pour la VR, branchez le casque d'abord (OpenXR). Si Longshot se met à jour ou refait son jeu, ouvrez `Longshot3D.exe` une nouvelle fois.

Pour tout enlever : « Retirer le mod » dans la fenêtre de `Longshot3D.exe`. Aucun fichier de Longshot n'est modifié.

### Touches

**3D stéréo et mode cinéma**

| Touche | Effet |
| --- | --- |
| Ctrl + F3 / F4 | Séparation |
| Ctrl + F5 / F6 | Convergence |
| Ctrl + F7 | Disposition : côte à côte, haut et bas, 2D (dans le casque : à plat ou 3D) |
| Ctrl + F8 | Inverser les yeux |
| Ctrl + F9 | Convergence automatique |
| Ctrl + F11 | Dessin de l'œil droit par un deuxième cœur du processeur, activé ou non |

**VR immersive**

| Touche | Effet |
| --- | --- |
| F3 / F4 | Relief, moins ou plus |
| F7 | Scènes du jeu autour de vous, ou sur grand écran |

### Vitesse

Mesures faites avec une RTX 3090, à 75 % de résolution de rendu, à l'entrée du village Kokiri, l'endroit le plus chargé qu'on ait testé :

- 3D sur écran : environ 55 images par seconde
- VR immersive : environ 51 images par seconde

À cet endroit, c'est le processeur qui limite, plus que la carte graphique.

### À savoir

- Le mod est fait uniquement pour Longshot **4.3.1**.
- Après un changement de résolution de rendu, redémarrez le jeu. Sinon, des ombres lointaines peuvent clignoter.
- DLSS, FSR et l'anticrénelage sont coupés en 3D : ils mélangent plusieurs images et ne connaissent qu'un œil.
- Testé sur un seul PC, avec un Quest 3 et Virtual Desktop. Vos retours sont les bienvenus dans **Issues**.

### Comment ce mod a été fait

L'idée, les choix et tous les tests en jeu sont de moi. Le code a été écrit avec l'aide de Claude, l'IA d'Anthropic.

---

## English

Longshot-VR-3D adds VR and true 3D to Longshot 4.3.1. Each eye gets its own picture, drawn by the game.

> **No game file is included here.** You need your own copy of the game, and Longshot 4.3.1 must already run on your PC.

### Modes

| Mode | What it does |
| --- | --- |
| Flat screen (2D) | Longshot as usual |
| Immersive VR (6DoF) | The game around you, in third person |
| Stereo 3D for 3D TV (SBS / TAB) | One picture per eye, side by side or top and bottom |
| 3D theater mode in VR | A big 3D screen in front of you, in the headset |

### Install

1. Download `Longshot-VR-3D.zip` from the **Releases** page and unzip it.
2. Put `Longshot3D.exe` next to Longshot's launcher.
3. Open it once: it installs itself.
4. Start Longshot as usual and click "Play". A window offers the four modes.

For VR, connect the headset first (OpenXR). If Longshot updates or makes its game again, open `Longshot3D.exe` once more.

To remove it: "Remove the mod" in the `Longshot3D.exe` window. None of Longshot's files are changed.

### Keys

**Stereo 3D and theater mode**

| Key | Effect |
| --- | --- |
| Ctrl + F3 / F4 | Separation |
| Ctrl + F5 / F6 | Convergence |
| Ctrl + F7 | Layout: side by side, top and bottom, 2D (in the headset: flat or 3D) |
| Ctrl + F8 | Swap eyes |
| Ctrl + F9 | Automatic convergence |
| Ctrl + F11 | Right eye drawn by a second CPU core, on or off |

**Immersive VR**

| Key | Effect |
| --- | --- |
| F3 / F4 | Depth, less or more |
| F7 | The game's scenes around you, or on a big screen |

### Speed

Measured with an RTX 3090 at 75% render resolution, at the entrance of Kokiri village, the heaviest place we tested:

- 3D on a screen: about 55 fps
- Immersive VR: about 51 fps

There, the CPU is the limit more than the graphics card.

### Good to know

- The mod is made for Longshot **4.3.1** only.
- After changing the render resolution, restart the game. Otherwise far shadows may flicker.
- DLSS, FSR and anti-aliasing are off in 3D: they mix several frames and know only one eye.
- Tested on one PC, with a Quest 3 and Virtual Desktop. Feedback is welcome in **Issues**.

### How it was made

The idea, the choices and all the in-game testing are mine. The code was written with the help of Claude, Anthropic's AI.

---

## Licence · License

GNU GPL, version 3 or later. The source code is in the `source` folder of the zip.

Made from:

- **Longshot 4.3.1**, by MagicBeanDev
- **OcarinaVR**, from the ReTraced project

This is an unofficial fan project. It is not affiliated with or endorsed by Nintendo, the authors of Longshot or OcarinaVR, or Anthropic.
