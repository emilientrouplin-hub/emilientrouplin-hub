<p align="center">
  <img src="assets/banniere.svg" width="100%" alt="Emilien Trouplin — robots de trading macro contrôlés par des agents IA">
</p>

<p align="center">
<img alt="K5 : +0,40 R" src="https://img.shields.io/badge/K5-%2B0%2C40%20R-2ea44f?style=for-the-badge"> <img alt="Suivi : 61 jours" src="https://img.shields.io/badge/Suivi-61%20jours-1f6feb?style=for-the-badge"> <img alt="Stratégies en fantôme : 182" src="https://img.shields.io/badge/Stratégies%20en%20fantôme-182-b08800?style=for-the-badge">
</p>

<p align="center"><sub>Mis à jour le 26 décembre 2026 · chiffres en R uniquement (1 R = le risque pris sur un trade)</sub></p>

---

## Le système en un coup d'œil

```mermaid
flowchart LR
    A["Données<br/>prix, macro, news"] --> B["Télex<br/>agents IA"]
    B --> C["Fantômes<br/>tests sans argent"]
    C --> D["Comité<br/>des robots"]
    D --> E["Réel"]
```

> **Pourquoi c'est pertinent :** aucune idée ne touche de l'argent réel sans avoir prouvé, en fantôme, qu'elle tient la route.

---

## Télex : transformer l'actualité en signaux

```mermaid
flowchart TD
    N["News et macro"] --> P["Piliers chiffrés<br/>chaque thème reçoit un score"]
    P --> C["Conviction de 0 à 3"]
    C --> R["Contraintes<br/>règle V5 : le risque passe avant le signal"]
    R --> S["Signaux envoyés aux robots"]
```

Le Télex lit l'actualité économique, la traduit en scores par grand thème, puis en une conviction
de 0 (rien à faire) à 3 (forte). Avant d'atteindre un robot, chaque signal passe par des contraintes
de risque : un signal fort mais dangereux est bloqué.

> **Pourquoi c'est pertinent :** la décision devient mesurable et répétable, au lieu de dépendre de mon humeur du jour.

---

## Le comité des robots

**Une équipe d'agents IA qui contrôle mon système comme le comité de risque d'un hedge fund.**
Chaque rôle a une seule mission, et rien ne change sans mon « oui ».

```mermaid
flowchart TD
    ERU["Érudit<br/>apporte la recherche"] --> OPT
    FIN["Expert finance<br/>regard libre, technique, court terme"] --> OPT
    OPT["Optimisateur<br/>propose les corrections"] --> AUDIT["Auditeur<br/>vérifie les chiffres"]
    AUDIT --> JUGE["Juge<br/>tranche"]
    JUGE --> COM["Communicant<br/>me rend compte"]
    COM --> MOI(["Moi : « oui »"])
```

**Le parcours d'une idée**

```mermaid
flowchart LR
    I["Proposition"] --> F["Fantôme"] --> A["Audit"] --> D["Décision"] --> R["Réel"]
```

**Un cas réel : une erreur de calcul**

| Étape | Ce qui s'est passé |
|---|---|
| Repéré | La courbe notée par un robot ne collait pas au journal des trades. |
| Cause | Pour les positions de taille augmentée, le latent était multiplié, mais pas le R de clôture. |
| Corrigé | Toutes les courbes sont désormais recalculées à partir du journal, avec un test automatique. |

> **Pourquoi c'est pertinent :** une erreur de mesure fait prendre de mauvaises décisions même avec une bonne stratégie. Le comité la repère avant qu'elle ne coûte.

---

## Projets

<p align="center"><img src="assets/k5.svg" width="600" alt="K5, en production : courbe en R avec latent et coûts, pire jour et baisse max"></p>

> **Pourquoi c'est pertinent :** la courbe montre le pire moment de chaque journée, pas seulement le résultat final.

<p align="center"><img src="assets/index.svg" width="600" alt="IndeX, en construction : état des variantes en fantôme"></p>

> **Pourquoi c'est pertinent :** la même méthode est testée sur un nouveau marché, à blanc, avant tout engagement.

<p align="center"><img src="assets/sharex.svg" width="600" alt="ShareX, en construction : classement des chefs en R"></p>

> **Pourquoi c'est pertinent :** plusieurs « chefs » sont mis en concurrence sur les mêmes données ; seuls les meilleurs iront plus loin.

---

## Ce que j'ai appris

<p align="center">
  <img src="assets/appris-1.svg" width="600" alt="Le latent">
  <img src="assets/appris-2.svg" width="600" alt="Les données en retard">
  <img src="assets/appris-3.svg" width="600" alt="Entrer en retard">
  <img src="assets/appris-4.svg" width="600" alt="Les vrais coûts">
</p>

> **Pourquoi c'est pertinent :** chaque leçon vient d'un vrai incident et a changé une règle du système.

---

## En exploration : un outil pour le café

Un outil de diagnostic de la santé des sols pour les producteurs de café d'Afrique de l'Est.

```mermaid
flowchart LR
    D["Diagnostic<br/>état du sol"] --> A["Analyse"] --> O["Ordonnance<br/>quoi faire, parcelle par parcelle"]
```

> **Pourquoi c'est pertinent :** la même démarche (mesurer, diagnostiquer, prescrire) sert hors des marchés, là où elle peut changer un revenu.

---

<p align="center"><sub>Les autres dépôts sont privés. Aucun montant, aucun numéro de compte, aucun paramètre de robot n'est publié ici.</sub></p>
