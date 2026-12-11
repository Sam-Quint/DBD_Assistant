# Contexte — Dead by Daylight (DBD)

Ce fichier décrit les mécaniques de jeu de Dead by Daylight nécessaires à la compréhension du projet **Assistant DBD**. Il est destiné à être fourni comme contexte à un agent IA pour faciliter le développement.

---

# Présentation du jeu

Dead by Daylight est un jeu asymétrique 4v1 :
- **1 Tueur** : tente d'accrocher et de sacrifier les survivants
- **4 Survivants** : tentent de réparer des générateurs et de s'échapper

---

# Interface du tueur

L'interface du tueur (point de vue utilisé par l'assistant) affiche :

## Ce qui est analysé
- **4 portraits de survivants** en haut à gauche de l'écran, empilés verticalement
- Chaque portrait reflète l'état de santé du survivant en temps réel
- Les **barres blanches** à droite de chaque portrait (nombre d'accrochages)

## Ce qui est ignoré
- Bas gauche : pouvoir, addon et items du tueur
- Bas droite : les 4 perks du tueur (losanges violets)
- Haut droite : points de score (CHASE, HIT, GOT 'EM, etc.)

---

# Les Portraits des Survivants

## Les états de santé

| État | Description visuelle | Notes |
|---|---|---|
| **Bonne santé** | Portrait classique, aucune altération | — |
| **Blessé** | Griffures rouges sur le portrait | — |
| **Blessé + Deep Wounds** | Griffures rouges + barre jaune | Barre jaune se vide en 20s si immobile |
| **À terre** | Silhouette humaine allongée + barre rouge | Barre rouge = Bleed Out (240s), affichée par le jeu |
| **Porté** | Silhouette humaine portée par le tueur | — |
| **Trapped** | Icône spécifique (piège) | Spécifique au tueur Trappeur |
| **Accroché** | Symbole de crochet + barre rouge | Barre rouge = timer de crochet |
| **Sacrifié** | Tête de mort (crâne avec flammes) | 3ème accrochage = mort |
| **Bleed Out / Mori** | Tête de mort (crâne classique) | Barre Bleed Out à 0, ou tué de la main du tueur |
| **Sorti** | Porte avec personnage qui court vers la sortie | — |
| **Déconnecté** | Icône de déconnexion | — |

> **Note :** Sacrifié, Bleed Out et Mori sont tous considérés comme **Mort** pour le projet. La distinction visuelle est mineure.

---

## Transitions d'état principales

- Tueur frappe un survivant **en bonne santé** → **Blessé**
- Tueur frappe un survivant **blessé** → **À terre**
- Tueur frappe un survivant **Blessé + Deep Wounds** → **À terre**
- Tueur porte un survivant **à terre** → **Porté**
- Tueur accroche un survivant **porté** → **Accroché**
- Camarade décroche un survivant **accroché** → **Blessé**
- Camarade soigne un survivant **blessé** → **Bonne santé**
- Survivant libéré du wiggle → **Blessé**
- Tueur lâche un survivant **porté** → **À terre**
- Barre de Bleed Out à 0 → **Mort**
- 3ème accrochage → **Sacrifié**

## Transitions Trapped (Trappeur uniquement)

- Survivant marche dans un piège → **Trapped** *(peu importe l'état de santé avant)*
- Libéré d'un piège (soi-même ou camarade) → **Blessé** *(peu importe l'état de santé avant)*
- Tueur frappe un survivant **Trapped** → **À terre**
- Tueur attrape un survivant **Trapped** → **Porté**

---

# Les Barres de Statut (Barres blanches)

Chaque survivant peut avoir **0, 1 ou 2 barres blanches** à côté de son portrait = nombre de fois accroché.

- 0 barre = jamais accroché
- 1 barre = accroché une fois
- 2 barres = accroché deux fois (prochain accrochage = mort)

**Lors d'un décrochage avec perk Fardeau :**
- Le survivant qui décroche (B) **gagne une barre**
- Le survivant décroché (A) **perd une barre**

## Barre de timer de crochet (barre rouge sous le symbole crochet)

- La barre commence **pleine** et se vide de gauche à droite
- À **50%** → le survivant gagne un **second état de crochet**
- Si le survivant est accroché avec déjà **1 état de crochet**, la barre démarre à **50%**
- Barre à **0%** avec 2 états de crochet → **Sacrifié**

> Cette barre est **affichée par le jeu**, l'assistant n'a pas besoin de la recalculer, seulement de la lire visuellement.

---

# Mécaniques de jeu importantes

## Le Wiggle (Débattement)

Quand un survivant est à l'état **Porté**, il peut se débattre :
- Barre de progression invisible pour le tueur
- Durée totale : **16 secondes** pour atteindre 100%
- Si 100% → survivant **libéré** → état **Blessé**

**Cas particulier — Tueur lâche le survivant :**
- Transition détectée : **Porté** → **À terre**
- Bonus fixe de **+25%** (= +4 secondes) ajouté à la progression actuelle
- Exemple : barre à 8s/16s (50%) + lâcher → 12s/16s (75%)
- Le timer continue depuis cette nouvelle valeur

---

## Deep Wounds

État secondaire combiné avec **Blessé**, visible via une **barre jaune** sur le portrait.

- La barre se vide en **20 secondes** si le survivant ne court pas
- **Courir suspend la barre** (ne se vide pas tant que le survivant court)
- Si la barre atteint 0 → **Blessé** → **À terre**
- Se recoudre / être recousu → **Blessé + Deep Wounds** → **Blessé**
- Si un survivant vient d'être décroché et que le tueur le frappe dans les **15 secondes** suivantes → **Blessé** → **Blessé + Deep Wounds**

---

# Les Perks (Compétences)

Les perks sont des compétences équipées par les survivants, invisibles pour le tueur. Leurs effets sont détectables via les changements d'état des portraits.

---

## Coup Décisif

**Description :** Après avoir été décroché, le survivant peut frapper le tueur s'il se fait porter à nouveau, forçant sa libération.

**Conditions d'activation :**
- Portrait passe de **Accroché** → **Blessé** en moins de 1 seconde
- → Perk considérée **active** sur ce survivant

**Durée :** 60 secondes

**Désactivation :**
- Timer à 0
- Perk utilisée : portrait passe de **Porté** → **Blessé** pendant le timer

---

## Fardeau

**Description :** Permet de prendre volontairement une barre de statut d'un autre survivant lors d'un décrochage, au prix d'une vulnérabilité temporaire.

**Conditions d'activation :**
- Survivant B décroche survivant A
- B gagne une barre **au même moment** qu'A en perd une → B a potentiellement **Fardeau**

**Effet :**
- Pendant **40 secondes** : un coup du tueur fait passer B directement de **Bonne santé** → **À terre**

---

## Dead Hard

**Description :** Perk active disponible uniquement quand le survivant est **Blessé**. Permet d'encaisser un coup en échange d'un état Deep Wounds plutôt que de tomber à terre.

**Conditions d'activation :**
- Le survivant est **Blessé**
- Le joueur appuie sur une touche dédiée pour activer la perk
- Si le tueur frappe pendant ce moment → **Blessé + Deep Wounds** (au lieu de **À terre**)

**Détection dans l'assistant :**
- L'utilisateur appuie sur `M1` ET un survivant passe en **Blessé + Deep Wounds** simultanément
- → Ce survivant est identifié comme ayant **Dead Hard**

---

# Résumé des timers (mécaniques du jeu)

| Mécanique | Déclencheur | Durée | Fin anticipée |
|---|---|---|---|
| **Coup Décisif** | Accroché → Blessé (< 1s) | 60s | Perk utilisée (Porté → Blessé) ou timer à 0 |
| **Fardeau** | Survivant gagne une barre lors d'un décrochage | 40s | Timer à 0 |
| **Wiggle** | Survivant passe à l'état Porté | 16s | Barre à 100% ou Accroché |
| **Wiggle bonus** | Porté → À terre (tueur lâche) | +4s fixes | — |
| **Deep Wounds post-décrochage** | Accroché → Blessé | 15s | Timer à 0 |
| **Bleed Out** | Survivant à terre | 240s | Relevé ou mort (affiché par le jeu) |
