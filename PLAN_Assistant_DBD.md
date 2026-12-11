# Plan de projet — Assistant DBD
> Document de spécification technique destiné à Claude Code pour la réalisation du projet.

---

## Vue d'ensemble

L'assistant est un overlay Python qui tourne en arrière-plan pendant une partie de Dead by Daylight (côté Tueur). Il capture en temps réel les portraits des 4 survivants, détecte les changements d'état, identifie les perks actives et affiche des timers dans une fenêtre transparente par-dessus le jeu.

**Version cible : V.1.1**
- Détection automatique : Coup Décisif, Fardeau
- Indicateur : barre de Wiggle
- OS : Windows

---

## Structure des fichiers

```
assistant_dbd/
│
├── main.py                  # Point d'entrée, gestion des threads
│
├── capture.py               # Capture d'écran (mss)
├── vision.py                # Analyse visuelle (OpenCV)
├── logic.py                 # Machine à états + détection perks
├── timers.py                # Gestion des timers
├── overlay.py               # Affichage tkinter
│
├── config.py                # Constantes (résolution, ROI, chemins)
├── state.py                 # GameState partagé entre modules
│
└── assets/
    └── icons/               # Templates des icônes centrales uniquement (silhouettes d'état)
        ├── icon_downed.png      # silhouette allongée (à terre)
        ├── icon_carried.png     # silhouette portée
        ├── icon_hooked.png      # symbole crochet
        ├── icon_dead.png        # tête de mort
        ├── icon_escaped.png     # porte + personnage
        └── icon_disconnected.png
```

---

## Module 1 — `config.py`

Toutes les constantes du projet. **Aucune valeur hardcodée ailleurs.**

```python
# Résolution cible
RESOLUTION = (1920, 1080)

# ROI : zone des 4 portraits en haut à gauche de l'écran
# À calibrer une fois selon la résolution réelle
PORTRAITS_ROI = {
    "x": 60,
    "y": 330,
    "w": 220,
    "h": 280
}

# Position de chaque portrait dans la ROI (relatif à la ROI)
PORTRAIT_POSITIONS = [
    {"x": 0,   "y": 0,   "w": 55, "h": 55},  # Survivant 1
    {"x": 0,   "y": 70,  "w": 55, "h": 55},  # Survivant 2
    {"x": 0,   "y": 140, "w": 55, "h": 55},  # Survivant 3
    {"x": 0,   "y": 210, "w": 55, "h": 55},  # Survivant 4
]

# Fréquence de capture (FPS)
CAPTURE_FPS = 10

# Seuil de similarité pour le template matching (0.0 à 1.0)
TEMPLATE_THRESHOLD = 0.80

# Durées des timers (secondes)
TIMER_DECISIVE_STRIKE = 60
TIMER_FARDEAU = 40
TIMER_WIGGLE = 16
TIMER_WIGGLE_BONUS = 4      # bonus si le tueur lâche le survivant
TIMER_DEEP_WOUNDS = 20

# Fenêtre de détection décrochage rapide (Coup Décisif)
UNHOOK_DETECTION_WINDOW = 1.0  # secondes

# Touches clavier (layout AZERTY français)
KEY_CANCEL = "²"
KEY_SELECT = ["&", "é", '"', "'"]
KEY_PERKS  = ["(", "-", "è", "_", "ç", "à"]
```

---

## Module 2 — `state.py`

Structure de données centrale, partagée entre tous les modules via un objet unique.

```python
from dataclasses import dataclass, field
from typing import Optional
import threading

# États possibles d'un survivant
class SurvivorState:
    HEALTHY      = "healthy"
    INJURED      = "injured"
    DEEP_WOUNDS  = "deep_wounds"
    DOWNED       = "downed"
    CARRIED      = "carried"
    HOOKED       = "hooked"
    DEAD         = "dead"
    ESCAPED      = "escaped"
    DISCONNECTED = "disconnected"
    TRAPPED      = "trapped"

@dataclass
class SurvivorData:
    state: str = SurvivorState.HEALTHY
    hook_count: int = 0          # 0, 1 ou 2
    
    # Perks détectées
    has_decisive_strike: bool = False
    decisive_strike_active: bool = False
    has_fardeau: bool = False
    fardeau_active: bool = False
    
    # Timers actifs (valeur = temps restant en secondes, None = inactif)
    decisive_strike_timer: Optional[float] = None
    fardeau_timer: Optional[float] = None
    wiggle_timer: Optional[float] = None    # None si pas porté
    deep_wounds_timer: Optional[float] = None
    
    # Timestamps pour détection des transitions rapides
    last_state_change: float = 0.0
    last_unhook_time: Optional[float] = None

@dataclass
class GameState:
    survivors: list = field(default_factory=lambda: [SurvivorData() for _ in range(4)])
    selected_survivor: Optional[int] = None  # None ou 0-3
    game_active: bool = False
    lock: threading.Lock = field(default_factory=threading.Lock)
    
    def reset(self):
        """Reset complet en début de partie."""
        with self.lock:
            self.survivors = [SurvivorData() for _ in range(4)]
            self.selected_survivor = None

# Instance globale unique
game_state = GameState()
```

---

## Module 3 — `capture.py`

Capture d'écran légère, uniquement sur la ROI des portraits.

```python
"""
Logique :
1. Capture la ROI des portraits avec mss (ultra-rapide)
2. Compare avec la frame précédente (delta check)
3. Si aucun changement → skip (ne pas analyser inutilement)
4. Si changement → retourner la frame pour analyse

Le delta check compare la moyenne des pixels.
Si diff < DELTA_THRESHOLD → considéré comme identique → skip.
"""

import mss
import numpy as np
import cv2
from config import PORTRAITS_ROI, CAPTURE_FPS, RESOLUTION

DELTA_THRESHOLD = 3.0  # différence moyenne acceptable (sur 0-255)

class ScreenCapture:
    def __init__(self):
        self.sct = mss.mss()
        self.last_frame = None
        self.monitor = {
            "top":    PORTRAITS_ROI["y"],
            "left":   PORTRAITS_ROI["x"],
            "width":  PORTRAITS_ROI["w"],
            "height": PORTRAITS_ROI["h"]
        }
    
    def capture(self) -> np.ndarray | None:
        """
        Retourne la frame si changement détecté, None sinon.
        """
        raw = self.sct.grab(self.monitor)
        frame = np.array(raw)[:, :, :3]  # BGR, sans alpha
        
        if self.last_frame is not None:
            diff = np.mean(np.abs(frame.astype(float) - self.last_frame.astype(float)))
            if diff < DELTA_THRESHOLD:
                return None  # pas de changement
        
        self.last_frame = frame.copy()
        return frame
```

---

## Module 4 — `vision.py`

Analyse visuelle des portraits. Cœur de la détection.

### Principe fondamental : détection par signaux combinés, pas par template global

Le fond derrière les portraits varie énormément selon la map (forêt, feu, champ de maïs, zone rocheuse...). Un template matching sur le portrait entier serait donc fragile et produirait de faux positifs.

La solution est de décomposer la détection en **4 signaux indépendants**, chacun insensible au fond :

| Signal | Zone analysée | Ce qu'il détecte |
|---|---|---|
| **Masque circulaire** | Intérieur du cercle uniquement | Exclure le fond carré |
| **Couleur de la bordure** | Anneau du cercle (~5px) | État global (vivant/mort/DW) |
| **Griffures rouges** | Intérieur du cercle masqué | Blessé vs bonne santé |
| **Icône centrale** | Zone centrale 50% du cercle | À terre, Porté, Accroché, Mort... |

Les icônes centrales (silhouettes d'état) remplacent le portrait du personnage et sont suffisamment distinctes pour un template matching sur la zone centrale uniquement.

### Tableau des signaux par état

| État | Bordure | Griffures | Icône centrale |
|---|---|---|---|
| Bonne santé | blanc/gris | non | aucune (portrait normal) |
| Blessé | blanc/gris | oui (rouge saturé) | aucune |
| Blessé + Deep Wounds | cyan/turquoise | oui | aucune |
| À terre | blanc/gris | non | silhouette allongée rouge |
| Porté | blanc/gris | non | silhouette portée |
| Accroché | blanc/gris | non | symbole crochet |
| Mort / Sacrifié | très sombre / violet | non | tête de mort |
| Sorti | blanc/gris | non | porte + personnage |
| Déconnecté | très sombre | non | icône déco |

```python
"""
Fonctionnement par signaux combinés :
1. Masque circulaire → ignorer le fond carré de la ROI
2. Signal bordure   → couleur de l'anneau du cercle (HSV)
3. Signal griffures → pixels rouge saturé dans le cercle masqué
4. Signal icône     → template matching sur la zone centrale uniquement
5. Combinaison      → état final déduit des signaux

Retourne un SurvivorSnapshot par survivant.
"""

import cv2
import numpy as np
from config import PORTRAIT_POSITIONS, TEMPLATE_THRESHOLD

class SurvivorSnapshot:
    """État visuel brut d'un survivant à un instant T."""
    def __init__(self):
        self.state: str = None
        self.confidence: float = 0.0
        self.hook_bars: int = 0        # 0, 1 ou 2
        self.has_yellow_bar: bool = False

class VisionAnalyzer:
    def __init__(self):
        # Seules les icônes centrales ont des templates
        # (pas les états bonne santé / blessé : détectés par signaux HSV)
        self.icon_templates = self._load_icon_templates()
    
    def _load_icon_templates(self) -> dict:
        """
        Charge uniquement les templates d'icônes centrales.
        Retourne un dict { état: image_numpy }
        États couverts : downed, carried, hooked, dead, escaped, disconnected
        """
        ...
    
    def analyze_frame(self, frame: np.ndarray) -> list[SurvivorSnapshot]:
        """Analyse les 4 portraits et retourne 4 SurvivorSnapshot."""
        snapshots = []
        for i, pos in enumerate(PORTRAIT_POSITIONS):
            roi = frame[pos["y"]:pos["y"]+pos["h"], pos["x"]:pos["x"]+pos["w"]]
            snapshot = self._analyze_portrait(roi)
            snapshots.append(snapshot)
        return snapshots
    
    def _analyze_portrait(self, roi: np.ndarray) -> SurvivorSnapshot:
        """
        Pipeline de détection par signaux combinés.
        Ordre de priorité : icône centrale > bordure > griffures
        """
        snap = SurvivorSnapshot()
        h, w = roi.shape[:2]
        
        # --- Signal 1 : masque circulaire ---
        # Crée un masque binaire en forme de cercle inscrit dans le carré du portrait
        # Permet d'exclure le fond lors de toutes les analyses suivantes
        circle_mask = self._make_circle_mask(h, w)
        roi_masked = cv2.bitwise_and(roi, roi, mask=circle_mask)
        
        # --- Signal 2 : icône centrale ---
        # Template matching uniquement sur les 50% centraux du cercle
        # Ces icônes (silhouettes, crochet, tête de mort) remplacent le portrait
        # et sont insensibles au fond car situées au centre
        center_y1, center_y2 = h // 4, 3 * h // 4
        center_x1, center_x2 = w // 4, 3 * w // 4
        center_roi = roi[center_y1:center_y2, center_x1:center_x2]
        icon_state, icon_score = self._match_icon(center_roi)
        
        if icon_state and icon_score >= TEMPLATE_THRESHOLD:
            # Une icône centrale a été trouvée → état non-vivant confirmé
            snap.state = icon_state
            snap.confidence = icon_score
            snap.hook_bars = self._count_white_bars(roi)
            return snap  # pas besoin d'analyser davantage
        
        # --- Signal 3 : couleur de la bordure de l'anneau ---
        # L'anneau est toujours visible indépendamment du fond
        # Cyan/turquoise → Deep Wounds ; très sombre → mort/déco ; blanc → vivant
        ring_color = self._sample_ring_color(roi, h, w)
        
        if ring_color == "dark":
            snap.state = "dead"  # mort ou déconnecté (affiné par l'icône si besoin)
            snap.hook_bars = self._count_white_bars(roi)
            return snap
        
        # --- Signal 4 : griffures rouges (blessé) ---
        # Rouge très saturé dans le cercle masqué = griffures de blessé
        # Distinct du fond orange/rouge car beaucoup plus saturé (S > 180 en HSV)
        has_scratches = self._detect_red_scratches(roi_masked)
        
        # --- Signal 5 : barre jaune (Deep Wounds) ---
        # Barre jaune visible au bas du portrait (indépendante du fond)
        has_yellow_bar = self._detect_yellow_bar(roi)
        snap.has_yellow_bar = has_yellow_bar
        
        # --- Combinaison finale ---
        if ring_color == "cyan" or has_yellow_bar:
            snap.state = "deep_wounds"
        elif has_scratches:
            snap.state = "injured"
        else:
            snap.state = "healthy"
        
        snap.hook_bars = self._count_white_bars(roi)
        return snap
    
    # ----------------------------------------------------------------
    # Méthodes de détection
    # ----------------------------------------------------------------
    
    def _make_circle_mask(self, h: int, w: int) -> np.ndarray:
        """
        Crée un masque binaire circulaire inscrit dans le rectangle h×w.
        Les pixels hors du cercle sont mis à 0 (fond ignoré).
        """
        mask = np.zeros((h, w), dtype=np.uint8)
        center = (w // 2, h // 2)
        radius = min(w, h) // 2 - 2  # légèrement en retrait pour éviter la bordure
        cv2.circle(mask, center, radius, 255, -1)  # -1 = remplir
        return mask
    
    def _sample_ring_color(self, roi: np.ndarray, h: int, w: int) -> str:
        """
        Analyse la couleur dominante de l'anneau (bordure du cercle).
        Retourne : "cyan", "dark", ou "white" (vivant normal)
        
        Méthode :
        - Créer deux masques circulaires : extérieur (r) et intérieur (r - ring_width)
        - L'anneau = masque_ext XOR masque_int
        - Convertir en HSV et analyser la teinte moyenne des pixels de l'anneau
        
        Valeurs HSV attendues :
        - Blanc/gris (bonne santé, blessé) : S < 50
        - Cyan (Deep Wounds)              : H ≈ 85-100, S > 100
        - Très sombre (mort/déco)         : V < 50
        """
        ring_width = max(3, min(h, w) // 10)
        center = (w // 2, h // 2)
        radius_outer = min(w, h) // 2 - 1
        radius_inner = radius_outer - ring_width
        
        mask_outer = np.zeros((h, w), dtype=np.uint8)
        mask_inner = np.zeros((h, w), dtype=np.uint8)
        cv2.circle(mask_outer, center, radius_outer, 255, -1)
        cv2.circle(mask_inner, center, radius_inner, 255, -1)
        ring_mask = cv2.bitwise_xor(mask_outer, mask_inner)
        
        hsv = cv2.cvtColor(roi, cv2.COLOR_BGR2HSV)
        ring_pixels = hsv[ring_mask == 255]
        
        if len(ring_pixels) == 0:
            return "white"
        
        mean_h = float(np.mean(ring_pixels[:, 0]))  # teinte
        mean_s = float(np.mean(ring_pixels[:, 1]))  # saturation
        mean_v = float(np.mean(ring_pixels[:, 2]))  # valeur (luminosité)
        
        if mean_v < 50:
            return "dark"   # mort, déconnecté, portrait très assombri
        if 85 <= mean_h <= 100 and mean_s > 100:
            return "cyan"   # Deep Wounds
        return "white"      # état vivant normal (bonne santé ou blessé)
    
    def _detect_red_scratches(self, roi_masked: np.ndarray) -> bool:
        """
        Détecte la présence de griffures rouges (état Blessé).
        
        Les griffures sont un rouge très saturé et lumineux, distinct :
        - du fond orange (moins saturé, teinte différente)
        - du fond vert/bleu (teinte très différente)
        - du sang à terre (rouge moins saturé)
        
        Plage HSV griffures : H=0-10 ou H=170-180, S>180, V>120
        Seuil : au moins 30 pixels correspondants dans le cercle
        """
        hsv = cv2.cvtColor(roi_masked, cv2.COLOR_BGR2HSV)
        
        # Rouge en HSV est en deux plages (H=0-10 et H=170-180)
        mask1 = cv2.inRange(hsv, np.array([0,   180, 120]), np.array([10,  255, 255]))
        mask2 = cv2.inRange(hsv, np.array([170, 180, 120]), np.array([180, 255, 255]))
        red_mask = cv2.bitwise_or(mask1, mask2)
        
        return int(np.sum(red_mask > 0)) > 30
    
    def _detect_yellow_bar(self, roi: np.ndarray) -> bool:
        """
        Détecte la barre jaune de Deep Wounds.
        
        La barre jaune est positionnée en bas du portrait, dans une zone fixe.
        On analyse uniquement le tiers inférieur du portrait pour éviter
        les faux positifs liés à des fonds jaunes (champ de maïs, etc.).
        
        Plage HSV jaune DBD : H=20-35, S>150, V>150
        Seuil : au moins 40 pixels consécutifs horizontalement (= une barre)
        """
        h, w = roi.shape[:2]
        # Zone de la barre jaune : tiers inférieur du portrait
        bar_zone = roi[2*h//3 : h, :]
        
        hsv = cv2.cvtColor(bar_zone, cv2.COLOR_BGR2HSV)
        yellow_mask = cv2.inRange(hsv,
                                  np.array([20, 150, 150]),
                                  np.array([35, 255, 255]))
        
        # Vérifier qu'il y a une ligne horizontale continue de pixels jaunes
        # (une barre, pas des pixels isolés)
        row_sums = np.sum(yellow_mask > 0, axis=1)
        return bool(np.any(row_sums > w * 0.4))  # au moins 40% de la largeur
    
    def _match_icon(self, center_roi: np.ndarray) -> tuple[str | None, float]:
        """
        Template matching sur la zone centrale du portrait uniquement.
        Couvre les états : downed, carried, hooked, dead, escaped, disconnected
        
        Ces icônes remplacent le portrait du personnage → matching fiable
        même avec des fonds variés car la zone centrale est occupée par l'icône.
        """
        best_state, best_score = None, 0.0
        for state_name, template in self.icon_templates.items():
            # Redimensionner le template à la taille du center_roi si nécessaire
            t_h, t_w = template.shape[:2]
            c_h, c_w = center_roi.shape[:2]
            if t_h > c_h or t_w > c_w:
                template = cv2.resize(template, (c_w, c_h))
            
            result = cv2.matchTemplate(center_roi, template, cv2.TM_CCOEFF_NORMED)
            score = float(np.max(result))
            if score > best_score:
                best_score = score
                best_state = state_name
        
        return best_state, best_score
    
    def _count_white_bars(self, roi: np.ndarray) -> int:
        """
        Compte les barres blanches (hook count : 0, 1 ou 2).
        
        Les barres sont situées à droite du cercle, dans une zone fixe.
        Ce sont des rectangles blancs très lumineux (V > 200 en HSV, S < 30).
        
        Méthode :
        - Analyser la zone à droite du cercle (x = w+2 à w+15, y = 0 à h)
        - Diviser en deux moitiés verticales (barre haute = 1er hook, barre basse = 2ème)
        - Compter combien de moitiés contiennent des pixels blancs
        """
        h, w = roi.shape[:2]
        # Zone des barres : bande verticale à droite du cercle
        # À calibrer selon la résolution (valeurs indicatives pour 1080p)
        bars_zone = roi[:, w:w+15] if roi.shape[1] > w else roi
        
        if bars_zone.size == 0:
            return 0
        
        hsv = cv2.cvtColor(bars_zone, cv2.COLOR_BGR2HSV)
        white_mask = cv2.inRange(hsv, np.array([0, 0, 200]), np.array([180, 30, 255]))
        
        count = 0
        half = h // 2
        if np.sum(white_mask[:half] > 0) > 10:
            count += 1
        if np.sum(white_mask[half:] > 0) > 10:
            count += 1
        
        return count
```

---

## Module 5 — `logic.py`

Machine à états. Reçoit les snapshots et met à jour GameState.

```python
"""
Principe :
- Reçoit les 4 SurvivorSnapshot à chaque frame
- Compare avec l'état précédent dans GameState
- Détecte les transitions et déclenche les effets

Transitions surveillées :
  Accroché → Blessé (< 1s)  → activer Coup Décisif
  Porté    → Blessé          → Coup Décisif utilisé (si timer actif)
  Barre blanche +1 (B) ET -1 (A) simultané → activer Fardeau sur B
  Porté    → start wiggle timer
  Porté    → À terre         → wiggle bonus +4s
  Blessé   → Blessé+DW (+ M1 pressé) → Dead Hard détecté

États finaux (pas de timer) :
  Mort, Sorti, Déconnecté → ignorer ce survivant
"""

import time
from state import game_state, SurvivorData, SurvivorState
from timers import TimerManager
from config import UNHOOK_DETECTION_WINDOW

class StateLogic:
    def __init__(self, timer_manager: TimerManager):
        self.timers = timer_manager
        self.m1_pressed_time: float = 0.0  # timestamp du dernier M1
    
    def process_snapshots(self, snapshots: list) -> None:
        """Point d'entrée principal, appelé à chaque frame analysée."""
        with game_state.lock:
            for i, snap in enumerate(snapshots):
                if snap.state is None:
                    continue
                survivor = game_state.survivors[i]
                old_state = survivor.state
                new_state = snap.state
                
                if old_state != new_state:
                    self._handle_transition(i, survivor, old_state, new_state, snap)
                
                # Mise à jour des barres blanches
                self._handle_hook_bars(i, survivor, snap.hook_bars)
    
    def _handle_transition(self, idx, survivor, old_state, new_state, snap):
        now = time.time()
        
        # === Coup Décisif ===
        # Accroché → Blessé rapidement = décrochage = CD potentiellement actif
        if old_state == SurvivorState.HOOKED and new_state == SurvivorState.INJURED:
            elapsed = now - survivor.last_state_change
            if elapsed < UNHOOK_DETECTION_WINDOW:
                survivor.has_decisive_strike = True
                survivor.decisive_strike_active = True
                survivor.last_unhook_time = now
                self.timers.start(idx, "decisive_strike", 60, 
                                  on_end=lambda: self._expire_decisive_strike(idx))
        
        # Porté → Blessé pendant le timer = CD utilisé
        if old_state == SurvivorState.CARRIED and new_state == SurvivorState.INJURED:
            if survivor.decisive_strike_active:
                survivor.decisive_strike_active = False
                self.timers.cancel(idx, "decisive_strike")
        
        # === Wiggle ===
        # À terre → Porté : démarrer le timer wiggle
        if old_state == SurvivorState.DOWNED and new_state == SurvivorState.CARRIED:
            self.timers.start(idx, "wiggle", 16,
                              on_end=lambda: self._wiggle_complete(idx))
        
        # Porté → À terre : tueur lâche, ajouter +4s
        if old_state == SurvivorState.CARRIED and new_state == SurvivorState.DOWNED:
            self.timers.add_time(idx, "wiggle", 4)
        
        # Porté → Accroché : reset wiggle
        if old_state == SurvivorState.CARRIED and new_state == SurvivorState.HOOKED:
            self.timers.cancel(idx, "wiggle")
        
        # === Deep Wounds ===
        if old_state == SurvivorState.INJURED and new_state == SurvivorState.DEEP_WOUNDS:
            self.timers.start(idx, "deep_wounds", 20,
                              on_end=lambda: self._deep_wounds_expire(idx))
        
        if old_state == SurvivorState.DEEP_WOUNDS and new_state == SurvivorState.INJURED:
            self.timers.cancel(idx, "deep_wounds")
        
        # Mise à jour état + timestamp
        survivor.state = new_state
        survivor.last_state_change = now
    
    def _handle_hook_bars(self, idx, survivor, new_bars):
        """Détecte échange de barres simultané → Fardeau."""
        # Cherche si simultanément un autre survivant a perdu une barre
        # → voir _check_fardeau()
        old_bars = survivor.hook_count
        survivor.hook_count = new_bars
        
        if new_bars > old_bars:
            self._check_fardeau(idx, new_bars)
    
    def _check_fardeau(self, gainer_idx, gainer_new_bars):
        """
        Si un survivant gagne une barre ET un autre en perd une simultanément
        → Fardeau potentiel sur le gainer.
        """
        for i, s in enumerate(game_state.survivors):
            if i == gainer_idx:
                continue
            # Vérifier si s a perdu une barre dans la même frame
            # (implémenté via snapshot précédent stocké dans state)
            ...
    
    def on_m1_pressed(self):
        """Appelé par le listener clavier quand M1 est pressé."""
        self.m1_pressed_time = time.time()
        # Si dans les 200ms un survivant passe en Deep Wounds → Dead Hard
    
    def _expire_decisive_strike(self, idx):
        game_state.survivors[idx].decisive_strike_active = False
    
    def _wiggle_complete(self, idx):
        """Timer wiggle à 100% → survivant libéré → état Blessé."""
        pass  # la détection visuelle s'en chargera
    
    def _deep_wounds_expire(self, idx):
        """Barre DW à 0 → survivant à terre."""
        pass  # la détection visuelle confirmera
```

---

## Module 6 — `timers.py`

Gestion centralisée de tous les timers, avec start / cancel / add_time.

```python
"""
Chaque timer est identifié par (survivor_idx, timer_name).
Exemples : (0, "wiggle"), (2, "decisive_strike"), (1, "fardeau")

Stocke le temps de départ et la durée pour permettre add_time().
Notifie l'overlay à chaque tick (via callback ou queue).
"""

import threading
import time
from typing import Callable, Optional

class TimerEntry:
    def __init__(self, total: float, on_end: Callable):
        self.start_time = time.time()
        self.total = total
        self.on_end = on_end
        self._thread: Optional[threading.Timer] = None
    
    @property
    def elapsed(self) -> float:
        return time.time() - self.start_time
    
    @property
    def remaining(self) -> float:
        return max(0.0, self.total - self.elapsed)
    
    @property
    def progress(self) -> float:
        """0.0 à 1.0"""
        return min(1.0, self.elapsed / self.total)

class TimerManager:
    def __init__(self):
        self._timers: dict[tuple, TimerEntry] = {}
        self._lock = threading.Lock()
    
    def start(self, survivor_idx: int, name: str, duration: float, on_end: Callable):
        key = (survivor_idx, name)
        with self._lock:
            self.cancel(survivor_idx, name)  # annuler l'éventuel timer précédent
            entry = TimerEntry(duration, on_end)
            entry._thread = threading.Timer(duration, self._fire, args=[key])
            entry._thread.daemon = True
            entry._thread.start()
            self._timers[key] = entry
    
    def cancel(self, survivor_idx: int, name: str):
        key = (survivor_idx, name)
        with self._lock:
            if key in self._timers:
                self._timers[key]._thread.cancel()
                del self._timers[key]
    
    def add_time(self, survivor_idx: int, name: str, seconds: float):
        """Ajoute du temps à un timer existant (cas wiggle bonus)."""
        key = (survivor_idx, name)
        with self._lock:
            if key in self._timers:
                entry = self._timers[key]
                entry.total += seconds  # étend la durée totale
                entry._thread.cancel()
                remaining = entry.remaining
                entry._thread = threading.Timer(remaining, self._fire, args=[key])
                entry._thread.daemon = True
                entry._thread.start()
    
    def get_remaining(self, survivor_idx: int, name: str) -> Optional[float]:
        key = (survivor_idx, name)
        entry = self._timers.get(key)
        return entry.remaining if entry else None
    
    def get_all_for_survivor(self, survivor_idx: int) -> dict:
        """Retourne tous les timers actifs d'un survivant."""
        result = {}
        for (idx, name), entry in self._timers.items():
            if idx == survivor_idx:
                result[name] = entry.remaining
        return result
    
    def _fire(self, key: tuple):
        with self._lock:
            entry = self._timers.pop(key, None)
        if entry:
            entry.on_end()
```

---

## Module 7 — `overlay.py`

Fenêtre transparente par-dessus le jeu.

```python
"""
Fenêtre tkinter :
- Transparente, toujours au premier plan, sans décoration
- Positionnée en haut à gauche (au-dessus des portraits)
- Rafraîchissement : 10 FPS (cohérent avec la capture)

Affichage par survivant :
- Fond légèrement teinté selon l'état (rouge = danger, etc.)
- Icônes de perks détectées
- Timers en cours (barre de progression + secondes)
- Cadre jaune = survivant sélectionné manuellement
- Icône crochet verte = sur le crochet

Sélection manuelle :
- Touches &/é/"/' = sélectionner survivant 1/2/3/4
- Touches suivantes = assigner perk manuelle
- Touche ² = annuler sélection
"""

import tkinter as tk
from state import game_state
from timers import TimerManager
from config import PORTRAITS_ROI

class Overlay:
    def __init__(self, timer_manager: TimerManager):
        self.timers = timer_manager
        self.root = tk.Tk()
        self._setup_window()
        self._build_ui()
    
    def _setup_window(self):
        self.root.overrideredirect(True)          # sans bordure
        self.root.attributes("-topmost", True)    # toujours au premier plan
        self.root.attributes("-transparentcolor", "#000001")  # fond transparent
        self.root.attributes("-alpha", 0.92)
        # Positionner l'overlay sur les portraits
        self.root.geometry(f"+{PORTRAITS_ROI['x']}+{PORTRAITS_ROI['y']}")
    
    def _build_ui(self):
        """Crée les 4 blocs de portrait avec leurs zones d'info."""
        self.survivor_frames = []
        for i in range(4):
            frame = SurvivorFrame(self.root, i)
            frame.pack(pady=2)
            self.survivor_frames.append(frame)
    
    def update(self):
        """Mise à jour de l'affichage. Appelée toutes les 100ms."""
        with game_state.lock:
            for i, frame in enumerate(self.survivor_frames):
                survivor = game_state.survivors[i]
                timers = self.timers.get_all_for_survivor(i)
                is_selected = (game_state.selected_survivor == i)
                frame.update(survivor, timers, is_selected)
        self.root.after(100, self.update)
    
    def run(self):
        self.root.after(100, self.update)
        self.root.mainloop()

class SurvivorFrame(tk.Frame):
    """Bloc d'affichage pour un survivant."""
    def __init__(self, parent, idx):
        super().__init__(parent, bg="#000001", width=200, height=60)
        self.idx = idx
        # Labels, barres, icônes à créer ici
    
    def update(self, survivor, timers, is_selected):
        """Met à jour visuellement le bloc selon l'état actuel."""
        # Cadre jaune si sélectionné
        # Barres de timer pour wiggle, CD, fardeau, DW
        # Icônes de perks
        ...
```

---

## Module 8 — `main.py`

Point d'entrée. Orchestre tous les modules dans des threads séparés.

```python
"""
Architecture des threads :
  Thread principal  → overlay tkinter (obligatoire, tkinter = single-threaded)
  Thread capture    → boucle capture + vision + logic à 10 FPS
  Thread clavier    → pynput listener (non-bloquant)

Communication : GameState partagé (thread-safe via lock)

Détection nouvelle partie :
  Option simple : écouter une touche dédiée pour reset manuel
  Option avancée (future) : détecter l'écran de lobby
"""

import threading
import time
from pynput import keyboard

from capture import ScreenCapture
from vision import VisionAnalyzer
from logic import StateLogic
from timers import TimerManager
from overlay import Overlay
from state import game_state
from config import CAPTURE_FPS, KEY_CANCEL, KEY_SELECT, KEY_PERKS

def main():
    # Initialisation des modules
    timer_manager = TimerManager()
    capture = ScreenCapture()
    vision = VisionAnalyzer()
    logic = StateLogic(timer_manager)
    overlay = Overlay(timer_manager)
    
    # Thread de capture + analyse
    def capture_loop():
        interval = 1.0 / CAPTURE_FPS
        while True:
            frame = capture.capture()
            if frame is not None:
                snapshots = vision.analyze_frame(frame)
                logic.process_snapshots(snapshots)
            time.sleep(interval)
    
    capture_thread = threading.Thread(target=capture_loop, daemon=True)
    capture_thread.start()
    
    # Listener clavier
    def on_press(key):
        try:
            k = key.char
        except AttributeError:
            return
        
        # Sélection survivant
        if k in KEY_SELECT:
            idx = KEY_SELECT.index(k)
            with game_state.lock:
                game_state.selected_survivor = idx
        
        # Annulation
        elif k == KEY_CANCEL:
            with game_state.lock:
                game_state.selected_survivor = None
        
        # Perks manuelles
        elif k in KEY_PERKS and game_state.selected_survivor is not None:
            perk_idx = KEY_PERKS.index(k)
            # Assigner la perk manuelle au survivant sélectionné
            ...
        
        # M1 pour Dead Hard
        # (à mapper selon la touche d'attaque du jeu)
        elif k == "m":
            logic.on_m1_pressed()
    
    listener = keyboard.Listener(on_press=on_press)
    listener.start()
    
    # Lancement de l'overlay (bloquant, dans le thread principal)
    overlay.run()

if __name__ == "__main__":
    main()
```

---

## Étapes de réalisation (ordre recommandé)

**Étape 1 — Squelette + config**
Créer tous les fichiers vides avec leurs imports. Définir les constantes dans `config.py`. Valider la structure.

**Étape 2 — Capture + calibration ROI**
Implémenter `capture.py`. Lancer un script de test qui affiche la ROI capturée en temps réel pour calibrer les coordonnées exactes des portraits sur la résolution de l'utilisateur.

**Étape 3 — Templates d'icônes centrales**
Créer un script `tools/capture_icon.py` qui permet de sauvegarder manuellement la zone centrale d'un portrait dans un état précis. Seuls 6 états nécessitent un template : downed, carried, hooked, dead, escaped, disconnected. Les états healthy, injured et deep_wounds sont détectés par signaux HSV — aucun template nécessaire pour eux.

**Étape 4 — Vision**
Implémenter `vision.py`. Créer un script de test `tools/test_vision.py` qui affiche en temps réel l'état détecté de chaque portrait avec le score de confiance.

**Étape 5 — Logic + Timers**
Implémenter `logic.py` et `timers.py`. Tester avec des transitions simulées (logs console).

**Étape 6 — Overlay**
Implémenter `overlay.py`. Tester l'affichage avec des données GameState mockées.

**Étape 7 — Intégration**
Relier tout dans `main.py`. Test end-to-end en jeu.

---

## Notes importantes pour la réalisation

- **Calibration** : les coordonnées ROI dépendent de la résolution et des paramètres d'affichage. Prévoir une étape de calibration ou un fichier `calibration.json` généré automatiquement.
- **Fond variable** : le fond derrière les portraits change selon la map (forêt, feu, champ de maïs...). Ne jamais faire de template matching sur le portrait entier. Toujours appliquer le masque circulaire en premier. C'est la règle la plus importante de `vision.py`.
- **Icônes centrales uniquement** : le template matching ne s'applique qu'aux icônes d'état (downed, carried, hooked, dead, escaped, disconnected) sur la zone centrale du portrait. Les états healthy/injured/deep_wounds sont détectés exclusivement par signaux HSV.
- **Calibration HSV** : les valeurs HSV des seuils (rouge griffures, cyan bordure, jaune barre) sont des points de départ. Il faudra les affiner avec un script de debug qui affiche les valeurs HSV en temps réel sur les portraits.
- **Barre jaune Deep Wounds** : vérifier la continuité horizontale (au moins 40% de la largeur) pour éviter les faux positifs avec des fonds jaunes comme le champ de maïs.
- **Barres blanches** : la zone de détection est à droite du cercle. Elle dépend de la résolution. À calibrer avec le script de test vision.
- **Fardeau** : la détection simultanée de gain/perte de barres blanches nécessite de stocker le snapshot précédent pour comparer.
- **Thread safety** : tout accès à `GameState` doit être protégé par `game_state.lock`.
- **tkinter + threads** : tkinter n'est pas thread-safe. Toutes les mises à jour UI doivent passer par `root.after()` depuis le thread principal.
