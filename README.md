# Micro Ferme pour Home Assistant

Integration locale pour suivre la production et l'autonomie d'une micro-ferme:
poulailler, potager, reserve d'eau, stock de nourriture et batterie.

## Fonctionnalites

- Suivi des oeufs produits aujourd'hui.
- Suivi du poids de recolte du jour.
- Suivi des stocks de nourriture et d'eau.
- Calcul de l'autonomie nourriture, eau et autonomie minimale.
- Suivi batterie et humidite du sol.
- Alertes Home Assistant pour nourriture basse, eau basse, batterie basse et sol sec.
- Boutons pour ajouter rapidement un oeuf et remettre la production du jour a zero.

## Installation manuelle

1. Copier `custom_components/micro_farm` dans le dossier `custom_components` de Home Assistant.
2. Redemarrer Home Assistant.
3. Aller dans `Parametres > Appareils et services > Ajouter une integration`.
4. Chercher `Micro Ferme`.

## Installation avec HACS

1. Ouvrir HACS dans Home Assistant.
2. Aller dans `Integrations`.
3. Ouvrir le menu puis `Depots personnalises`.
4. Ajouter `https://github.com/vico34/micro-farm`.
5. Choisir la categorie `Integration`.
6. Installer `Micro Ferme`, puis redemarrer Home Assistant.

## Configuration

Les seuils configurables servent aux calculs d'autonomie et aux alertes:

- consommation quotidienne de nourriture;
- consommation quotidienne d'eau;
- seuil nourriture basse en jours;
- seuil eau basse en jours;
- seuil batterie basse;
- seuil humidite de sol sec.

Les valeurs de production et de stock sont conservees par Home Assistant et peuvent
etre modifiees depuis le tableau de bord, une automatisation ou les boutons fournis.
