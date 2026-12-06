# Cycle de Rankine OTEC à l'ammoniac : simulation DWSIM et comparaison avec Python

Projet réalisé par **Wissal ACHEHAB**.

Ce projet étudie un cycle de Rankine OTEC (énergie thermique des mers) qui utilise l'ammoniac comme fluide de travail, avec de l'eau de surface (25 °C) comme source chaude et de l'eau profonde (5 °C) comme source froide.

Le cycle est simulé de deux façons, puis les résultats sont comparés :

- avec **DWSIM** (modèle thermodynamique Peng-Robinson) ;
- avec **Python** (bibliothèque CoolProp, équation d'état de référence de l'ammoniac).

Le projet s'appuie sur la simulation « Rankine Power Plant Cycle Utilizing Ammonia with Surface and Deep-Water Heat Exchange » (projet DWSIM Flowsheeting, FOSSEE).

## Schéma du cycle

`1 → Turbine X-1 → 2 → Condenseur HX-3 → 3 → Pompe PUMP-1 → 4 → Évaporateur HX-2 → 1A → Recycle R-1 → 1`

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `rankine_otec_app.py` | Application web interactive (Streamlit) avec paramètres modifiables et comparaison DWSIM / Python |
| `rankine_otec_ammoniac.py` | Version simple en ligne de commande (résultats dans le terminal, diagramme T-s) |
| `Rapport_DWSIM_vs_Python.docx` | Rapport complet du projet |
| `requirements.txt` | Bibliothèques Python nécessaires |

## Installation et lancement

```bash
pip install -r requirements.txt
streamlit run rankine_otec_app.py
```

Une page s'ouvre dans le navigateur. Les paramètres se modifient dans le panneau de gauche : fluide, débits, températures, rendements, pertes de charge, eaux de surface et profonde, pompage.

La version en ligne de commande se lance avec :

```bash
python rankine_otec_ammoniac.py
```

## Résultats principaux

Conditions : ammoniac 1000 g/s, évaporation à 20 °C, condensation à 10 °C, rendements de turbine et de pompe de 75 %.

| Grandeur | DWSIM | Python | Écart |
|---|---|---|---|
| Pression haute P1 (atm) | 8,4344 | 8,4583 | +0,28 % |
| Pression basse P2 (atm) | 6,0513 | 6,0675 | +0,27 % |
| Température du flux 4 (°C) | 10,077 | 10,081 | +0,04 % |
| Fraction vapeur du flux 2 | 0,9847 | 0,9812 | −0,36 % |
| Travail de la turbine (kW) | 32,19 | 31,25 | −2,9 % |
| Travail de la pompe (kW) | 0,516 | 0,517 | +0,1 % |

Le rendement du cycle est d'environ **2,5 %** (Carnot : 6,7 %).

Les écarts viennent surtout du modèle thermodynamique : Peng-Robinson dans DWSIM, équation d'état de référence dans CoolProp.

## Remarque sur le débit d'eau profonde

Le débit de l'article (35 356 g/s) est incohérent avec le bilan thermique. Un débit d'environ 140 000 g/s donne la température de sortie attendue (7,04 °C). C'est la valeur utilisée dans le code Python.

## Outils

DWSIM · Python · CoolProp · Streamlit
