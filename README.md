# Genumi — Contrôle de physique-chimie

Version personnelle de Genumi avec une base de connaissances ciblée sur les chapitres de thermodynamique et de cinétique chimique.

## Contenu de la base

La base couvre notamment :
- Premier principe : ΔU = W + Q, conventions de signe, travail et transfert thermique.
- Calorimétrie : Q = mcΔT, capacité thermique, bilans et équilibre thermique.
- Transferts thermiques : conduction, convection et rayonnement.
- Cinétique : vitesse moyenne et instantanée, facteurs cinétiques et catalyse.
- Cinétique d'ordre 1 : loi exponentielle, logarithme népérien, linéarisation, constante k, constante de temps τ et temps de demi-réaction.
- Méthodes de calcul, isolation d'inconnues et conversions d'unités.

## Compilation

Le workflow GitHub Actions compile automatiquement les variantes visible et invisible au format NumWorks `.nwa`.

Dans l'onglet **Actions**, ouvrir le workflow **build-nwa**. Les deux fichiers sont disponibles dans les artefacts du lancement réussi.

## Modifier la base

Les entrées sont dans `kb/qa.txt`, au format :

```
question | réponse | mots-clés
```

Après modification, le workflow régénère les fichiers C puis compile les deux applications.

## Projet d'origine

Cette version est une copie personnelle de Genumi. Le dépôt d'origine n'est pas modifié. Consulter `CREDITS.md` et `LICENSE` pour les crédits et conditions de redistribution.
