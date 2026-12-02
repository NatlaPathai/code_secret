# Évolution vérifiée : choisir un emplacement, puis une couleur

## Objectif et origine

Le retour sur J1 confirme le fonctionnement du jeu et demande surtout de rendre visible une évolution réelle avec le même geste avant et après. Cette fiche complète la démarche décrite dans le README : remplacer les listes déroulantes pour rendre la composition plus visuelle et ergonomique. Elle documente une amélioration existante ; elle ne prétend pas corriger un défaut du moteur.

## Versions comparées

| Étape | Version et source exacte | Interaction |
| --- | --- | --- |
| Avant | [0.2.1 — dd4f98c](https://github.com/NatlaPathai/code_secret/tree/dd4f98cbe60be8c2675df081e6d9376a22d702e1) | Une liste déroulante par position |
| Après | [0.3.0 — 0a22456](https://github.com/NatlaPathai/code_secret/tree/0a22456a1893f714c5bfcd5934bd2ec43d02b600) | Cliquer sur une position, puis sur une couleur |

Comparaison rejouée par Codex le **2 décembre 2026**, sur ordinateur dans son navigateur intégré. Les quatre fichiers index.html, styles.css, app.js et engine.js ont été repris sans modification à chacun de ces commits et servis localement. Une page de contrôle séparée a imposé le même secret par l’API, puis vérifié le résultat après les actions dans le jeu. Le bandeau au-dessus des captures appartient à cette page de contrôle, pas aux versions historiques du jeu.

## Même tâche, attendu écrit avant exécution

Secret imposé : **rouge–rouge–bleu–vert**. Composer **rouge–bleu–rouge–vert**, puis valider une seule fois.

Attendu dans les deux versions : état playing, un essai, une ligne d’historique, 2 bien placées et 2 mal placées. Le compteur affiché doit indiquer 1 / 10 essais.

| Contrôle | Avant : obtenu | Après : obtenu |
| --- | --- | --- |
| Composition à l’écran | Quatre listes réglées sur rouge, bleu, rouge, vert ; indicateur 4/4 | Quatre emplacements rouge, bleu, rouge, vert ; indicateur 4/4 |
| Compteur et historique après validation | 1 / 10 essais ; une ligne | 1 / 10 essais ; une ligne |
| Indices visibles et API | 2 bien placées, 2 mal placées | 2 bien placées, 2 mal placées |
| État retourné | playing ; attempts: 1 ; lastGuess conforme ; lastResult: 2/2 | playing ; attempts: 1 ; lastGuess conforme ; lastResult: 2/2 |

Les deux exécutions ont réussi. Le calcul et l’enregistrement de la proposition restent identiques.

### Avant : listes déroulantes

![Version 0.2.1 après le même essai, avec les quatre listes déroulantes](images/selection-avant.jpg)

### Après : emplacement puis couleur

![Version 0.3.0 après le même essai, avec les emplacements et les six boutons de couleur](images/selection-apres.jpg)

## Bénéfice observé et limites

Dans la version 0.3.0, les six couleurs sélectionnables restent visibles ensemble sous forme de boutons avec pastille et nom. L’emplacement actif a une bordure et un message explicite ; il reste sélectionné après le choix. Dans la version 0.2.1, chaque liste fermée affiche sa valeur et doit être ouverte pour accéder à ses options. La capture après sélection rend cette différence visible.

Ce constat soutient la motivation visuelle exprimée par l’auteur. Aucun temps de réalisation ni taux d’erreur utilisateur n’a été mesuré : cette comparaison ne prouve pas un gain de vitesse ni une réduction du nombre de clics. Elle porte sur un scénario déterministe sur ordinateur, pas sur un nouvel essai sur téléphone. Le réagencement ultérieur des règles et du plateau appartient à la version 0.4.0 et n’est pas isolé dans cette comparaison.

## Reproduire la comparaison

1. Récupérer séparément les quatre fichiers de chaque commit indiqué et servir chaque dossier avec un serveur HTTP local.
2. Ouvrir chaque jeu avec ?test=1. Dans la console de cette page, exécuter :

```js
await window.codeSecretTest.startGame({
  secret: ["rouge", "rouge", "bleu", "vert"]
});
```

3. Dans la version 0.2.1, choisir rouge, bleu, rouge et vert dans les listes des positions 1 à 4. Dans la version 0.3.0, cliquer sur chaque emplacement puis sur la couleur correspondante.
4. Valider une fois, comparer les indices et le compteur, puis lire window.codeSecretTest.getState() dans la console. Retrouver les valeurs attendues ci-dessus.

## Vérification de la version actuelle

Le **2 décembre 2026**, la [page publique de vérification](https://natlapathai.github.io/code_secret/tests/browser.html) du jeu **0.4.0**, API **0.2**, a de nouveau affiché **76 vérifications réussies et 0 échec** dans le navigateur intégré de Codex. Elle contrôle notamment la composition par boutons, les refus, les résultats du contrat, les fins de partie et la concordance entre l’écran et l’API. La révision publiée contrôlée était [e2413fe](https://github.com/NatlaPathai/code_secret/commit/e2413fec82127324d572f998e1e0530fd8772832).

Cette mise à jour concerne la documentation et les preuves : les fichiers du jeu, son numéro de version et le tag jalon-1 sont conservés. Le renforcement ancien d’une assertion reste une amélioration du dispositif de test, sans preuve rétrospective d’un défaut du jeu.
