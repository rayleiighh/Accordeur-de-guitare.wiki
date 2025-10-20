
# Stratégie de validation et robustesse

## 1. Objectifs de validation  
La validation de l’accordeur repose sur quatre critères principaux.  
- **Précision** : vérifier si la note détectée et l’écart (en cents) sont corrects.  
- **Latence** : mesurer le délai entre l’attaque de la corde et l’affichage de la note.  
- **Stabilité** : s’assurer que l’affichage ne présente pas de variations erratiques.  
- **Robustesse** : tester la tenue du système dans des conditions réalistes (bruit ambiant, distance micro, dynamique de jeu et qualité du matériel).  

## 2. Jeu de tests (plan d’échantillonnage)  

### 2.1. Set de référence (“clean”)  
Le premier jeu de données, dit de référence, comprend les six cordes standards de la guitare (E2, A2, D3, G3, B3, E4). Chaque corde est jouée dans trois états d’accordage : juste (0), −50 cents et +50 cents. Trois répétitions sont réalisées par configuration, pour une durée de 3 à 4 secondes par prise. L’enregistrement se fait dans une pièce calme, avec un micro USB placé à 30 cm, et une attaque constante au médiator.  
Au total, ce set comprend **54 prises** (6 cordes × 3 états × 3 répétitions), représentant environ 4 à 5 minutes d’enregistrement effectif.  

### 2.2. Set de robustesse (conditions variées)  
Un second jeu de données vise à tester la robustesse du système. Les conditions d’enregistrement sont modifiées :  
- distance micro (30 cm vs 1 m),  
- présence d’un bruit ambiant léger (parole à 50 dBA ou ventilateur),  
- dynamiques de jeu contrastées (attaque douce vs forte),  
- et, en option, variation du matériel (micro USB vs micro intégré).  

Ce set représente environ **100 à 120 prises** (10 à 15 minutes nettes d’enregistrement), ce qui assure une base statistique fiable.  

## 3. Protocoles d’enregistrement  
Les prises sont réalisées avec un taux d’échantillonnage de 48 kHz, en mono 16 bits. Le micro est placé face à la rosace, à 30 cm ou 1 m, avec un angle de 0 à 30°. Le niveau est réglé de manière à éviter tout clipping. Le guitariste joue une seule corde à la fois, laisse résonner 2 à 3 secondes, puis observe une seconde de silence avant la prise suivante.  

Les fichiers sont nommés selon une convention structurée, par exemple :  
`E2_m-50_rep2_dist30cm_quiet.wav`  

Un fichier CSV associé consigne les métadonnées (nom du fichier, note cible, écart en cents, distance, bruit, type de micro, timestamp).  

## 4. Mesures et métriques  

### 4.1. Précision “note/écart”  
La précision est évaluée par la moyenne absolue des écarts en cents (**MAE**) sur la portion stable de la note. On peut également calculer la racine de l’erreur quadratique (**RMSE**), le taux de notes correctes et le taux d’erreurs d’octave.  
- Critères d’acceptation : MAE ≤ 10 cents pour le set de référence et ≤ 15 cents en robustesse ; note correcte ≥ 95 % en référence et ≥ 90 % en robustesse ; erreurs d’octave ≤ 1 % en référence et ≤ 3 % en robustesse.  

### 4.2. Stabilité  
La stabilité est mesurée par l’écart-type (σ) et le jitter (p95–p50) des cents. Les cibles fixées sont : σ ≤ 5 cents et jitter ≤ 8 cents.  

### 4.3. Latence  
La latence correspond au temps entre l’attaque (détectée lorsque l’enveloppe dépasse un seuil) et le premier affichage stable. Deux méthodes sont proposées : filmer la guitare et l’écran pour mesurer manuellement (précision ~16 ms à 60 fps), ou utiliser un log horodaté programmatique. Les cibles fixées sont : médiane ≤ 120 ms et p95 ≤ 150 ms.  

## 5. Procédure d’analyse (offline)  
L’analyse des données suit une méthodologie en plusieurs étapes :  
1. Découper la zone stable de chaque prise (en excluant les 150–250 ms post-attaque).  
2. Lancer l’algorithme de détection sur chaque fichier audio.  
3. Agréger les résultats par fichier : médiane des fréquences et écarts, taux de notes correctes et erreurs d’octave.  
4. Exporter un fichier CSV récapitulatif.  
5. Produire des représentations graphiques : barres de MAE par corde, boxplots des écarts en cents, histogrammes de latence.  

## 6. Script d’évaluation (Python)  

```python
# eval_pitch.py — évaluation automatique des prises
# Entrée : dossier WAV + CSV meta
# Sortie : CSV résultats + résumé par condition

import csv, glob, numpy as np, soundfile as sf
from mypitch import detect_f0_streamlike
from music import hz_to_midi, midi_to_hz, cents_diff

def eval_file(path, note_target, cents_target):
    x, fs = sf.read(path)
    start = int(0.2 * fs)  # ignorer transitoire
    x = x[start:]
    f0_list, cents_list = [], []
    for f0 in detect_f0_streamlike(x, fs):
        if f0 is None:
            continue
        f_ref = target_hz(note_target) * (2 ** (cents_target / 1200))
        cents = cents_diff(f0, f_ref)
        cents_list.append(cents)
    if not cents_list:
        return None
    c = np.array(cents_list)
    return dict(mae=np.mean(np.abs(c)), std=np.std(c),
                p50=np.percentile(c, 50), p95=np.percentile(c, 95))
```

## 7. Rapport des résultats  
Les résultats seront présentés sous forme de tableaux et de figures. Le tableau principal regroupera les MAE par corde et par condition (silence vs bruit, distance micro). Les figures incluront :  
- des barres de MAE par corde (comparaison éventuelle entre ACF et YIN),  
- des boxplots représentant la stabilité sur certaines cordes (E2, A2, E4),  
- des histogrammes de latence.  

Un court paragraphe d’interprétation viendra expliquer les meilleures performances obtenues ainsi que les cas difficiles (notamment la corde grave E2, les conditions bruyantes et la captation à 1 m).  

## 8. Critères Go/No-Go (MVP)  
Un prototype sera considéré comme validé si les critères suivants sont respectés :  
- MAE (set de référence) ≤ 10 cents,  
- latence p95 ≤ 150 ms,  
- erreurs d’octave ≤ 1 %,  
- stabilité σ ≤ 5 cents.  

Dans le cas contraire, plusieurs contremesures seront envisagées :  
- **Latence :** réduction de la taille de trame (4096 → 3072), ajustement du pas de calcul.  
- **Précision :** ajout d’une vérification d’octave, ajustement des seuils d’autocorrélation, recours à YIN.  
- **Robustesse :** augmentation du lissage médian ou resserrement de la bande-passante.  

## 9. Traçabilité et reproductibilité  
Pour garantir la fiabilité des résultats, chaque étape doit être reproductible. Les versions du code et des paramètres (taille de trame, pas, seuils) seront consignées. Les résultats et métadonnées seront exportés dans des fichiers CSV. En cas d’ajout de bruit synthétique, la graine aléatoire sera fixée. Un fichier README précisera l’ensemble de la procédure d’enregistrement, d’évaluation et de génération des figures.  

## 10. Plan d’épreuves rapides  
Un plan d’essais simplifié est prévu pour valider rapidement les grandes lignes du système.  
- **Mini-référence :** 6 cordes × (0, +50, −50) × 1 répétition = 18 prises (~2–3 minutes).  
- **Robustesse flash :** test sur 3 cordes (E2, A2, E4) à 2 distances (30 cm, 1 m) et 2 niveaux de bruit (silence vs voix), soit 12 prises supplémentaires.  

L’analyse repose sur le calcul du MAE et quelques captures écran des résultats.  

Les actions rapides associées sont :  
1. Enregistrer le mini-ref (validation si 18 fichiers WAV et CSV associés sont obtenus).  
2. Lancer l’évaluation automatique (validation si un CSV complet est généré).  
3. Réaliser la robustesse flash (validation si un tableau comparatif est produit).  
4. Préparer une diapositive de synthèse “Validation & Robustesse” contenant la matrice de tests, deux chiffres-clés (MAE global, latence médiane) et un graphe simple.  
