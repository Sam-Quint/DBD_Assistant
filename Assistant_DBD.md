# Objectif

Créer un overlay Python qui tourne en arrière-plan pendant une partie de Dead by Daylight (côté tueur). Il analyse les portraits des survivants en temps réel via capture d'écran, déduit les perks actives et affiche les informations utiles sur une fenêtre transparente par-dessus le jeu.

---

# Stack Technique

- **Langage** : Python
- **Capture d'écran** : `mss` (rapide et léger)
- **Analyse visuelle** : `OpenCV` (détection des changements d'état des portraits)
- **Écoute clavier** : `pynput`
- **Overlay** : `tkinter` (fenêtre transparente par-dessus le jeu)
- **Gestion des timers** : `threading` + `time` (modules natifs Python)
- **OS cible** : Windows (Linux/Mac envisagé dans les futures versions)

---

# Contraintes techniques

- **Résolution cible** : 1920x1080, plein écran
- **Point de vue** : tueur uniquement
- **Capture** : lecture de l'écran sans injection (compatible EasyAntiCheat)
- **Zone analysée** : portraits des survivants en haut à gauche de l'écran uniquement

## Coordonnées des portraits (1920x1080)

Les 4 portraits sont des cercles d'environ 55px de diamètre, empilés verticalement :

| Survivant | x | y |
|---|---|---|
| Survivant 1 | 70–125 | 330–375 |
| Survivant 2 | 70–125 | 395–435 |
| Survivant 3 | 70–125 | 455–500 |
| Survivant 4 | 70–125 | 520–565 |

## Zones ignorées
- Bas gauche : pouvoir, addon, items du tueur
- Bas droite : 4 perks du tueur (losanges violets)
- Haut droite : scores (CHASE, HIT, GOT 'EM, etc.)

---

# États de santé d'un survivant

Un portrait de survivant possède plusieurs états, détectables visuellement :

| État | Description visuelle | Notes |
|---|---|---|
| **Bonne santé** | Portrait classique | — |
| **Blessé** | Griffures rouges sur le portrait | — |
| **Blessé + Deep Wounds** | Griffures rouges + barre jaune | — |
| **À terre** | Silhouette humaine allongée + barre rouge | Barre rouge = Bleed Out (240s) |
| **Porté** | Silhouette humaine portée par le tueur | — |
| **Trapped** | Icône spécifique (piège) | Spécifique au tueur Trappeur |
| **Accroché** | Symbole de crochet + barre rouge | Barre rouge = timer de crochet |
| **Sacrifié** | Tête de mort (style crâne avec flammes) | 3ème accrochage |
| **Bleed Out / Mori** | Tête de mort (style crâne classique) | Barre rouge à 0 ou tué par le tueur |
| **Sorti** | Porte avec personnage qui court | — |
| **Déconnecté** | Icône de déconnexion | — |

---

# Perks à identifier

## V.1.0
**Automatique :**
- Coup Décisif
- Fardeau

**Timers :**
- Deep Wounds post-décrochage (15s)

## V.1.1
**Automatique :**
- Coup Décisif
- Fardeau

**Indicateur :**
- Barre de Wiggle (débattement du survivant porté)

## V.2.0
**Automatique :**
- Coup Décisif
- Fardeau

**Manuel :**
- Souplesse
- Finesse
- Dead Hard
- Mine Explosif
- Champion de la Lumière
- Pièges Chimiques

## V.3.0
**Automatique :**
- Coup Décisif
- Fardeau
- Souplesse
- Finesse
- Dead Hard
- Mine Explosif
- Champion de la Lumière
- Pièges Chimiques

---

# Description des Perks et Mécaniques

## Coup Décisif
**Détection (automatique) :**
- Le portrait d'un survivant passe de l'état **Accroché** → **Blessé** en moins de 1 seconde (décrochage)
- → La perk est considérée comme **active** sur ce survivant

**Comportement du timer :**
- Durée : **60 secondes**
- Se désactive si :
  - Le timer arrive à 0
  - La perk est utilisée : le portrait passe de **Porté** → **Blessé** pendant la durée du timer

---

## Fardeau
**Explication de la mécanique :**
- Quand un survivant B décroche un survivant A : B gagne une barre, A en perd une
- Avec Fardeau : B prend volontairement la barre de A (même comportement visuel)

**Détection (automatique) :**
- Un survivant gagne une barre blanche **au même moment** qu'un autre en perd une lors d'un décrochage
- → Le survivant qui gagne la barre a potentiellement **Fardeau**

**Comportement du timer :**
- Durée : **40 secondes**
- Pendant ce temps : un coup du tueur fait passer le survivant directement de **Bonne santé** → **À terre**

---

## Deep Wounds post-décrochage

> *(Timer ajouté en V.1.0 — pas une perk, mais une mécanique de jeu à afficher)*

**Explication :**
- Après un décrochage (**Accroché** → **Blessé**), si le tueur frappe le survivant dans les **15 secondes**, celui-ci passe en **Blessé + Deep Wounds** au lieu de **À terre**
- L'assistant ne time pas la barre jaune elle-même, uniquement cette fenêtre de 15 secondes post-décrochage

**Détection (automatique) :**
- Dès qu'un survivant passe **Accroché** → **Blessé** → démarrage d'un timer de **15 secondes**
- Affiché à côté du portrait du survivant concerné

**Fin :**
- Timer à 0
- Le survivant est à nouveau accroché ou mort

---

## Wiggle (Débattement)

> *(Indicateur ajouté en V.1.1 — pas une perk, mais une mécanique de jeu à afficher)*

**Explication de la mécanique :**
- Quand un survivant est **Porté**, il peut se débattre (invisible pour le tueur)
- Durée totale : **16 secondes** → survivant libéré → état **Blessé**

**Détection (automatique) :**
- Dès qu'un survivant passe à l'état **Porté** → démarrage automatique d'un timer de 16 secondes
- La barre de wiggle est affichée à côté du portrait du survivant concerné

**Cas particulier — Tueur lâche le survivant :**
- Transition : **Porté** → **À terre**
- Bonus fixe de **+25%** (= +4 secondes) ajouté à la progression actuelle
- Exemple : barre à 8s/16s (50%) → après le lâcher : 12s/16s (75%)

**Fin du wiggle :**
- Barre à 100% → survivant libéré → état **Blessé**, timer reset
- Survivant accroché avant la fin → état **Accroché**, timer reset

---

## Dead Hard

**Description :**
Perk active disponible uniquement quand le survivant est **Blessé**. Permet d'esquiver un coup du tueur en échange d'un état Deep Wounds.

**Détection (automatique, V.3.0) :**
- L'utilisateur appuie sur `M1` ET un survivant passe en **Blessé + Deep Wounds** au même moment
- → Ce survivant est identifié comme ayant **Dead Hard**

**Effet :**
- Survivant **Blessé** + coup du tueur pendant l'activation → **Blessé + Deep Wounds** (au lieu de **À terre**)

---

# Méthode de détection

## Automatique
Analyse les transitions d'état des portraits et en déduit les perks des survivants.

## Manuel (V.2.0)

### Comment ça marche ?
- Sélectionner un survivant avec les touches de sélection
- Un carré jaune s'affiche autour du portrait du survivant sélectionné
- Attribuer une perk manuelle prédéfinie avec les touches de perk

### Combinaisons de touches (AZERTY)

| Touche | Action |
|---|---|
| `²` | Annuler |
| `&` | Sélectionner survivant 1 |
| `é` | Sélectionner survivant 2 |
| `"` | Sélectionner survivant 3 |
| `'` | Sélectionner survivant 4 |
| `(` | Perk manuelle 1 |
| `-` | Perk manuelle 2 |
| `è` | Perk manuelle 3 |
| `_` | Perk manuelle 4 |
| `ç` | Perk manuelle 5 |
| `à` | Perk manuelle 6 |

---

# Affichage (Overlay)

L'overlay tkinter se superpose au jeu en fenêtre transparente.

**Éléments affichés par portrait :**
- **Zone gauche du portrait** : icônes des perks déduites (automatiques ou manuelles)
- **Cercle jaune** : survivant actuellement sélectionné (mode manuel)
- **Cercle vert** : survivant actuellement sur le crochet
- **Timers actifs** : Coup Décisif (60s), Fardeau (40s), Deep Wounds post-décrochage (15s), Wiggle (16s)

---

# Conditions de Reset

- **Nouvelle partie** : reset complet de tous les survivants, états et timers

---

# Résumé des timers à gérer

| Mécanique | Déclencheur | Durée | Fin anticipée |
|---|---|---|---|
| **Coup Décisif** | Accroché → Blessé (< 1s) | 60s | Perk utilisée (Porté → Blessé) ou timer à 0 |
| **Fardeau** | Survivant gagne une barre lors d'un décrochage | 40s | Timer à 0 |
| **Deep Wounds post-décrochage** | Accroché → Blessé | 15s | Timer à 0 |
| **Wiggle** | Survivant passe à l'état Porté | 16s | Barre à 100% ou Accroché |
| **Wiggle bonus** | Porté → À terre (tueur lâche) | +4s fixes | — |
| **Bleed Out** | Survivant à terre (affiché par le jeu) | 240s | Relevé ou mort |
