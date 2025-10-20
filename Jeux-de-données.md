##  Objectif de la session d’enregistrement

Le but de cette session était de constituer un **jeu de données expérimental** permettant de valider et de calibrer l’algorithme de détection de fréquence fondamentale (f₀) du projet.  
Chaque corde de la guitare a été enregistrée dans **trois conditions d’accordage** :

-  **Accord bas** (accordé à la fréquence inférieure à la référence)  
-  **Accord juste** (accordée à la fréquence de référence)  
-  **Accord haut** (accordé à la fréquence supérieure à la référence)

Ces données serviront à mesurer :  
- la **précision** du calcul de f₀ (erreur moyenne en cents),  
- la **robustesse** face à la variation d’accordage,  
- la **stabilité temporelle** du résultat.

---

## 🎙️ Matériel et conditions d’enregistrement

| Élément | Détails |
|----------|----------|
|  **Instrument** | Guitare acoustique classique (6 cordes, E2 → E4) |
|  **Micro utilisé** | Micro **M 70 PRO X** (beyerdinmic), positionné à ~30 cm de la rosace |
|  **Logiciel** | Audacity (.aup3 + export WAV) |
|  **Paramètres** | Mono, 48 kHz, 16 bits |
|  **Environnement** | Pièce calme, bruit ambiant faible (<40 dB), aucune réverbération ajoutée |
|  **Post-traitement** | Aucun effet ajouté ; réduction de bruit légère et normalisation à −1 dBFS |

---

## 🎼 Table de fréquences de référence (accord standard EADGBE)

| Corde | Nom | Fréquence de référence |
|--------|------|------------------------|
| 1️⃣ | E (Mi grave) | 82.4 Hz |
| 2️⃣ | A (La) | 110.0 Hz |
| 3️⃣ | D (Ré) | 146.8 Hz |
| 4️⃣ | G (Sol) | 196.0 Hz |
| 5️⃣ | B (Si) | 246.9 Hz |
| 6️⃣ | E (Mi aigu) | 329.6 Hz |

---

##  Fichiers enregistrés

| Nom du fichier | Type d’accord | Description |
|----------------|----------------|--------------|
| `accord basse.wav` | Désaccordé vers le bas | Toutes les cordes légèrement détendues (~−50 cents). |
| `bonne accord.wav` | Accord juste | Accordage standard EADGBE conforme au tableau de référence. |
| `accord haute.wav` | Désaccordé vers le haut | Cordes tendues (~+50 cents). |

---

## 🧪 Utilisation dans le projet

Ces fichiers serviront à :  
1. **Valider la précision** de la détection de fréquence fondamentale sur chaque corde.  
2. **Mesurer l’écart en cents** entre les trois niveaux d’accordage.  
3. **Tester la robustesse** du système face aux variations d’accord et aux bruits naturels de la prise de son.
