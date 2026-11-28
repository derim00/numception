# NUMCEPTION : une NumWorks dans ta NumWorks

**NUMCEPTION remplace l'écran d'accueil de la calculatrice NumWorks (n0110,
n0115 ou n0120) par… une NumWorks.** Une calculatrice dessinée au milieu de
l'écran, avec son propre petit écran qui affiche le menu, et ses touches qui
**s'allument quand tu appuies sur les vraies**. Et si tu plonges dans son
écran, il y a une NumWorks dedans. Qui a une NumWorks dans son écran. Qui…

![Aperçu de NUMCEPTION](docs/accueil.png)

<p align="center"><img src="docs/plongee.gif" alt="La plongée infinie de NUMCEPTION" width="480"></p>

## Ce que fait NUMCEPTION

### La NumWorks dans la NumWorks (touche 1)

- **Le petit écran** affiche le menu des applis et de **tes jeux `.nwa`**
  (12 par page), avec sa barre jaune et sa batterie.
- **Les touches dessinées s'allument** : flèches, OK, Retour, et les
  chiffres 0 à 9 quand tu tapes sur les vrais.
- À droite : l'appli choisie, en grand, avec sa description.
- **OK** : la caméra **entre dans le petit écran** jusqu'à ce qu'il remplisse
  le tien, puis l'appli s'ouvre.

### La plongée infinie (touche 2)

Le zoom ne s'arrête jamais : le petit écran contient toute la scène, avec
une NumWorks dedans, et ainsi de suite. Le compteur monte : **Niveau 2,
Niveau 3**… (« Une NumWorks dans une NumWorks dans ta… »). Chaque niveau a
sa couleur. Une touche pour remonter ; Retour revient au niveau 1. **Au bout
d'une minute sans toucher à rien, la plongée devient l'économiseur
d'écran.**

### Les couleurs (touche 3)

Classique, Nuit, Or, Bonbon ou Menthe.

## Images

| | | |
| --- | --- | --- |
| ![Démarrage](docs/demarrage.png) | ![Touche allumée](docs/touche.png) | ![Chiffre allumé](docs/chiffre.png) |
| ![On entre dans l'écran](docs/entrer.png) | ![Presque dedans](docs/entrer_fin.png) | ![Plongée](docs/plongee.png) |
| ![Niveau 3](docs/plongee_niveau3.png) | ![Nuit](docs/couleur_nuit.png) | ![Or](docs/couleur_or.png) |

<p align="center"><img src="docs/bureau.gif" alt="Les touches qui s'allument" width="480"></p>

## Touches

| Touche | Action |
| --- | --- |
| ◀ ▶ ▲ ▼ | choisir une appli sur le petit écran |
| OK ou EXE | entrer dans le petit écran et ouvrir l'appli |
| 2 | plonger à l'infini |
| 3 | changer la couleur de la calculatrice |
| 0 à 9 | allumer la touche dessinée |
| Retour | revenir au niveau 1 (puis à la première appli) |

## Installation

### 1. Obtenir NUMCEPTION

Depuis juillet 2021, le code d'Epsilon (le logiciel de la NumWorks) n'est plus
sous licence libre. NUMCEPTION ne publie donc **aucun code ni aucun firmware
de NumWorks** : seulement un **patch** (`patches/numception-epsilon.patch`) et
son propre code. Le firmware se compile à partir des sources officielles de
NumWorks, dans ton compte GitHub ou sur ton Mac.

**Sans rien compiler (Mac ou Windows)**

1. En haut de cette page : **Use this template** > **Create a new
   repository**, coche **Private** (obligatoire : la compilation refuse de
   tourner dans un dépôt public, pour que le firmware ne soit pas
   téléchargeable par tous).
2. Facultatif : ajoute tes jeux `.nwa` dans le dossier `games/` de ta copie
   privée (*Add file* > *Upload files*). Chaque jeu apparaît sur
   l'accueil.
3. Dans ta copie : onglet **Actions** > **Build NUMCEPTION** > **Run
   workflow**.
4. Environ 30 minutes plus tard (un firmware par modèle), en bas de la page
   de la compilation, télécharge **NUMCEPTION-Mac** ou **NUMCEPTION-Windows**
   et décompresse-le (deux fois pour la version Mac : GitHub met le zip dans
   un zip).

**En compilant sur ton Mac**

```bash
brew install make dfu-util libusb
brew install --cask gcc-arm-embedded
git clone https://github.com/derim00/numception.git && cd numception
./scripts/build-firmware.sh
```

Le script télécharge Epsilon au commit indiqué dans `EPSILON_COMMIT`,
applique le patch, compile, prépare les jeux de `games/` et remplit le
dossier `installer/`.

### 2. Installer sur la calculatrice

**Sur Mac**

1. Une seule fois : `brew install libusb dfu-util` (et
   `brew install --cask gcc-arm-embedded` pour ajouter d'autres jeux).
2. Double-clique sur **`Installer NUMCEPTION.command`** (la première fois :
   clic droit > **Ouvrir**). La page de l'installateur s'ouvre
   (http://127.0.0.1:8788).

**Sur Windows** (rien à installer : ni Python, ni pilote)

1. Décompresse **NUMCEPTION-Windows** (clic droit > *Extraire tout*).
2. Double-clique sur **`Installer NUMCEPTION.exe`** (si SmartScreen
   s'affiche : *Informations complémentaires* > *Exécuter quand même*).
   Laisse la fenêtre noire ouverte, ferme-la à la fin pour quitter.

**Ensuite, sur les deux**

3. Branche la calculatrice en USB et appuie sur **Reset** au dos : elle
   redémarre sur le système officiel.
4. Quand le voyant passe au vert, glisse tes jeux `.nwa` dans la page si tu
   veux, puis clique sur **Installer NUMCEPTION**.

Seul le **slot B** est écrit : le système officiel (slot A) n'est jamais
modifié.

## À savoir

- **Calculatrice** : NumWorks **n0110**, **n0115** ou **n0120**, logiciel
  officiel **26.4.1** dans le slot A. L'installateur choisit tout seul le
  firmware du modèle branché.
- **Un seul système dans le slot B** : NUMCEPTION remplace TEL AVIV OS, AERO-OS,
  PS5-OS… (et inversement). Les installateurs peuvent tourner en même temps
  (NUMCEPTION utilise le port 8788).
- **Combien de niveaux ?** Le compteur va jusqu'à 99 puis recommence ; à l'écran, trois calculatrices sont dessinées les unes dans les autres (en dessous, elles font moins d'un pixel).
- **Mode examen** : les jeux sont refusés, et Python, Éléments ou Équations
  suivent les règles de l'examen comme d'habitude.
- **Accents** : la police de la NumWorks n'a pas de lettres accentuées ; les
  textes s'affichent sans accents.
- **Home et On/Off** : le correctif du plantage Home / On-Off de Windows-OS
  est repris. Home ramène toujours à l'accueil.
- **Jeux** : seulement des applis `.nwa` dont tu as le droit de te servir, et
  uniquement dans ta copie privée : jamais dans un dépôt public.

## Comment c'est fait

| Fichier (dans le patch) | Rôle |
| --- | --- |
| `apps/home/ds/shell.cpp` | toute la scène : la calculatrice dessinée à n'importe quelle taille (corps, écran, touches), le petit menu, le zoom dans l'écran, la plongée infinie, les couleurs |
| `apps/home/ds/base.inc` | la liste des applis et des jeux, l'horloge, les petits outils communs |
| `apps/home/ds/gfx.cpp` | rendu par bandes en RAM (repris de mes autres systèmes), images avec transparence, texte, formes arrondies, traits antialiasés |
| `apps/home/ds/gen_icons.py` + `iconlib.py` | dessine les icônes des applis dans `ds_icons.h` |
| `apps/home/controller.cpp` | relie l'accueil à Escher et dessine les animations directement à l'écran |
| `escher/include/escher/palette.h`, `theme/light_theme.h` | la couleur de toute la calculatrice |
| `escher/src/run_loop.cpp` | animations : l'appli d'accueil peut demander une image toutes les 40 ms |
| `scripts/photos.py` | transforme la séance photo du simulateur (`DS_SHOTS=dossier`) en PNG et GIF |

## Licence

Le code de NUMCEPTION est sous licence **CC BY-NC-SA 4.0** (voir `LICENSE`).
Epsilon reste la propriété de NumWorks et n'est pas inclus dans ce dépôt.
Les icônes, les logos et les images sont des dessins originaux.
