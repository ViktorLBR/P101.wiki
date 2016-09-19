Cette page traite des différents concepts d'armes.

## Stats

### Dégâts
Les dégâts avec le modèle 1 de vie pourraient avoir les stats suivantes:
 * Les dégâts bruts
 * La réduction de dégâts et de perforation avec la distance, ou la distance²
 * La perforation (de combien la réduction de dégâts de l'armure est réduite)

### Précision/Modèle 1
Dans ce modèle, le viseur de l'arme serait synchronisés avec la vue : 
 * Le recul + recul horizontal, avec l'accélération angulaire
 * La variation de recul (+horizontal), définit les intervalles de variation des valeurs de recul vertical et horizontal
 * Le contrôle, se regénère chaque seconde à un taux fixe. 
 * La prise en main, définit le pourcentage de recul contrôle à chaque tick pour réduire le recul

Chaque tick : 
Vitesse angulaire (x,y) = Vitesse angulaire + nb tirs x recul - contrôle x prise en main
Contrôle = Contrôle - nb tirs x prise en main + regénération contrôle

## Fusils d'assauts

### FAMAS
 * 1000 BPM, 35 dégâts
 * Recul moyen

### AK-74
 * 600 BPM, 45 dégâts
 * Recul fort

## Pistolets

### Desert Eagle
 * 100 BPM, 60 dégâts
 * recul fort

### G-18
 * 300 BPM, 30 dégâts
 * recul léger

### Revolver .22
 * 200 BPM, 27 dégâts
 * recul fort

### Magnum .44
 * 200 BPM, 75 dégâts
 * recul très fort

## Pompes & LMG

## Fusils de précision

## Mitraillettes