
# Cadre du projet

## 1. Objectif général
L’objectif principal de ce projet est de concevoir un accordeur de guitare numérique capable d’analyser en temps réel le signal audio capté par un microphone. 
Le système devra déterminer la fréquence fondamentale (f₀) de la note jouée, puis l’associer à la note musicale la plus proche selon le diapason standard (A4 = 440 Hz). 
Enfin, il devra indiquer à l’utilisateur si la corde jouée est trop basse, juste ou trop haute, en fonction de l’écart mesuré en cents.  

En résumé, ce projet vise à transformer un signal acoustique — une onde sonore brute — en une information musicale exploitable, c’est-à-dire une note accompagnée de son écart de justesse.  

## 2. Contexte et motivation
L’accordage est une étape fondamentale pour tout guitariste, qu’il soit débutant ou confirmé. 
Bien que de nombreux accordeurs physiques soient disponibles sur le marché, l’intérêt de ce projet réside dans la mise en œuvre pratique des notions théoriques abordées en cours, notamment celles liées au traitement du signal audio : échantillonnage, fenêtrage, transformée de Fourier rapide (FFT), autocorrélation ou encore filtrage.  
Ce projet offre également l’opportunité de concevoir un système complet, allant de l’acquisition du signal à l’affichage du résultat final. 
Enfin, il permet d’expérimenter les compromis inhérents aux systèmes temps réel, notamment entre précision, latence et robustesse face au bruit.  

## 3. Objectifs techniques spécifiques
Sur le plan technique, le projet se décompose en plusieurs étapes. L’acquisition du son s’effectue à l’aide d’un micro mono (48 kHz) avec une latence minimale. 
Le signal brut est ensuite prétraité par un filtrage passe-bande (70–1500 Hz) et un filtrage notch à 50 Hz, combinés à une fenêtre de type Hann pour lisser les bords.  
La détection de la fréquence fondamentale (f₀) repose sur un algorithme robuste, tel que l’autocorrélation avec interpolation parabolique ou la méthode YIN. 
Une fois la fréquence identifiée, celle-ci est associée à la note musicale la plus proche parmi les six cordes standards de la guitare (E, A, D, G, B, E). 
Le système calcule ensuite l’écart en cents par rapport à la note de référence et affiche à l’utilisateur une indication claire : “trop bas”, “juste” ou “trop haut”.  
Enfin, une phase d’évaluation permettra de mesurer la précision moyenne du système (erreur absolue moyenne en cents) ainsi que sa latence totale.  

## 4. Limites du projet (MVP)
Afin d’assurer la faisabilité du projet dans le temps imparti, certaines limites ont été volontairement fixées :  
- **Instrument unique :** le système sera conçu pour une guitare acoustique standard à six cordes, ce qui restreint la plage fréquentielle (≈ 70–1200 Hz) et simplifie la détection.  
- **Mono :** un seul microphone sera utilisé, ce qui exclut la détection polyphonique ou la séparation de sources.  
- **Temps réel basique :** le traitement s’effectuera par trames successives sans parallélisation.  
- **Interface minimale :** le retour utilisateur sera limité à un affichage texte ou une simple jauge indicative.  
- **Environnement contrôlé :** les tests seront menés dans un lieu calme, la sensibilité au bruit ambiant restant modérée.  

## 5. Contraintes techniques et utilisateur
Le fonctionnement du système repose sur un ensemble de contraintes à la fois techniques et pratiques :  
- **Utilisateur :** il doit jouer une seule corde à la fois, dans un environnement modérément silencieux.  
- **Système :** la latence perçue ne devra pas dépasser 150 ms, avec une précision inférieure à ±5 cents autour de la note cible.  
- **Acquisition :** le dispositif utilisera un micro intégré ou externe (USB), avec un échantillonnage à 44,1 kHz ou 48 kHz sur 16 bits.  
- **Fenêtrage :** la taille des trames sera de 4096 échantillons (≈ 85 ms à 48 kHz) avec un pas de 1024 échantillons.  
- **Logiciel :** le développement sera effectué en Python 3 à l’aide des bibliothèques NumPy, SciPy et SoundDevice.  
- **Évaluation :** la performance sera jugée en comparant les fréquences détectées aux valeurs théoriques attendues pour chaque corde.  

## 6. Résultats attendus
Le prototype final devra atteindre une précision d’au moins 95 % sur les six cordes dans un environnement calme. 
La latence entre le son joué et l’affichage devra rester inférieure à 150 ms. 
L’erreur moyenne ne devra pas dépasser 10 cents sur les tests de validation, et l’affichage devra être stable, sans “saut” de note d’une trame à l’autre.  

## 7. Stratégie de validation et robustesse
La validation du système s’articulera autour de trois axes :  
1. **Précision de détection (f₀) :** calcul de l’erreur moyenne absolue (MAE) en cents entre la fréquence détectée et la fréquence réelle pour chaque corde.  
2. **Latence globale :** mesure du délai entre le début du signal audio et l’affichage du résultat.  
3. **Robustesse :** tests dans différentes conditions (niveaux de bruit, distances de captation, différents instruments) afin d’évaluer la stabilité et la fiabilité du système.  

Les résultats seront synthétisés dans un tableau comparatif présentant la précision moyenne, la latence et la stabilité de détection.  

## 8. Risques identifiés et mesures prévues
Plusieurs risques techniques ont été anticipés dès la conception :  
- **Bruit ambiant fort :** risque de fausses détections ou d’instabilité. Solution : appliquer un filtrage bande-passante, un notch à 50 Hz et un lissage médian.  
- **Présence d’harmoniques fortes :** risque d’erreur d’octave (×2 ou ÷2). Solution : vérifier l’énergie du premier pic d’autocorrélation et effectuer une correction post-traitement.  
- **Latence trop élevée :** problème de réactivité. Solution : réduire la taille de la trame ou ajuster le tampon de traitement.  
- **Micro de mauvaise qualité :** signal trop faible ou bruité. Solution : amplification logicielle ou utilisation d’un micro externe.  
- **Variation de diapason :** désaccord entre la norme et la fréquence de référence. Solution : permettre le réglage du diapason (A4 paramétrable, 440 Hz par défaut).  

## 9. Livrables finaux
Le projet donnera lieu à plusieurs livrables.  
Un **poster A1** présentera une synthèse visuelle du système et de ses résultats.  
Le **code source**, accompagné d’un **README explicatif**, sera fourni dans une archive propre, commentée et exécutable localement.  
Une **démonstration en temps réel** sera réalisée sur guitare ou à partir d’un enregistrement audio.  
Enfin, une **présentation orale** d’environ dix minutes, suivie d’une session de questions-réponses, viendra conclure le projet.  
