# Guide d’utilisation — DS Visualizer

**DS Visualizer** est un simulateur pédagogique pour le cours **Structures de données en C**. Chaque chapitre reprend le code du cours et l’exécute instruction par instruction : la ligne courante est surlignée, les variables changent, la mémoire et les pointeurs évoluent, et une explication accompagne chaque pas.

Ce guide s’adresse à l’utilisation en classe comme en autonomie. Il ne remplace pas les supports de cours : chaque chapitre peut ouvrir le PDF correspondant.

---

## 1. Lancer l’application

### Version en ligne

Ouvrez l’adresse communiquée avec le livrable dans un navigateur récent. Aucune installation, aucun compte et aucune connexion ne sont nécessaires en dehors du chargement de la page.

### Version hors ligne

Le build produit un fichier unique :

```text
dist/index.html
```

Double-cliquez dessus : l’application fonctionne sans serveur et sans Internet. Pour que les PDF s’ouvrent aussi, gardez les dossiers `cours/` et `exercices/` à côté de `index.html` (ils sont déjà présents dans `dist/`).

> Sur un écran de téléphone, une page d’avis s’affiche et propose l’application **Presa**. Le visualiseur est conçu pour un ordinateur.

---

## 2. Menu principal

Le menu est le point de départ. Il présente :

- **sept cartes de chapitres**, chacune avec son numéro, son titre et une courte description ;
- une bannière **Exercices** avec le nombre de fiches et de questions ;
- un accès à la page **Presa**, l’application Android de télécommande de présentation.

Cliquez sur une carte pour ouvrir un chapitre. Le bouton de thème (soleil / lune) bascule entre l’affichage clair et sombre.

La navigation utilise des adresses de la forme `#/chapitre-1` à `#/chapitre-7`. Les boutons Précédent / Suivant du navigateur fonctionnent, et un lien direct vers un chapitre peut être conservé.

---

## 3. L’interface d’un chapitre

### En-tête

De gauche à droite :

- **← Menu** : revenir au menu principal (ou touche `Échap`) ;
- le numéro et le titre du chapitre ;
- le sélecteur de **profil de données** (par exemple Entiers / Étudiants, ou Pile / File) ;
- **Scénarios** : charger une démonstration guidée ;
- **Cours PDF** : ouvrir le support du chapitre dans un panneau latéral ;
- le bouton de **thème** ;
- le bouton **Mode présentation** ;
- le bouton **Raccourcis**.

Changer de profil réinitialise la structure et le journal.

### Code C

Le panneau **Code C** affiche le code exact du cours. La ligne en cours d’exécution est mise en évidence. Pour les fonctions récursives, un fil d’Ariane rappelle la pile d’appels.

- **Voir les types** affiche les déclarations (`typedef`, structures) au lieu de la fonction courante.
- **Copier** copie le code affiché dans le presse-papiers.

### Visualisation

La zone centrale dessine la structure : cellules, nœuds, flèches, pointeurs, adresses, nœuds libérés. Elle est interactive :

- **molette** : zoom ;
- **glisser** : déplacer la vue ;
- **double-clic** : ajuster la vue au contenu ;
- boutons **Zoom avant**, **Zoom arrière**, **Ajuster**.

### Panneaux du bas

Selon le chapitre, les panneaux suivants sont disponibles :

- **Explication** : ce que fait l’instruction courante, avec les cas particuliers signalés ;
- **Variables** : globales et locales de la fonction active ;
- **Console (printf)** : sortie du programme ;
- **Journal** : opérations terminées ;
- **Pile d’appels** : appels récursifs, argument, ligne et phase (arbres et ABR) ;
- **Invariant d’ordre** : parcours infixe et vérification de la propriété d’un ABR (chapitre 7).

Les séparateurs entre les zones peuvent être déplacés. La touche `D` replie ou déplie les panneaux du bas.

### Dérouler une démonstration

1. Choisissez un **profil** si le chapitre en propose plusieurs.
2. Choisissez une **opération** dans la barre d’opération, renseignez ses paramètres, puis cliquez sur **Exécuter**.
3. Utilisez les contrôles de lecture : **Premier pas**, **Pas précédent**, **Lecture / Pause**, **Pas suivant**, **Dernier pas**.
4. Réglez la **vitesse** avec le curseur ou les flèches `↑` / `↓`.
5. Lisez l’explication, les variables et la console à chaque étape.
6. À la fin, l’opération est ajoutée au journal. Vous pouvez enchaîner avec une autre opération ou réinitialiser.

Le bouton **R** réinitialise la structure et le journal, après confirmation.

### Scénarios guidés

Le bouton **Scénarios** de l’en-tête ouvre une liste de démonstrations prêtes à l’emploi : trace du cours, liste vide, cas particuliers, suppression, etc. Un scénario charge un état de départ puis une suite d’opérations.

Pendant un scénario :

- **Prochaine opération** passe à l’opération suivante ;
- **Rejouer** recommence le scénario ;
- **Quitter le scénario** revient au mode libre.

---

## 4. Raccourcis clavier

| Touche | Action |
|---|---|
| `←` / `→` | Pas précédent / pas suivant |
| `Espace` | Lecture / pause |
| `Home` / `End` | Premier / dernier pas |
| `↑` / `↓` | Accélérer / ralentir |
| `+` / `-` | Zoom avant / arrière |
| `0` / `F` | Ajuster la vue |
| `Maj+F` | Plein écran de la simulation |
| `D` | Afficher / masquer les panneaux |
| `P` | Mode présentation |
| `R` | Réinitialiser la structure |
| `Échap` | Revenir au menu |

Les raccourcis sont ignorés lorsque le curseur est dans un champ de saisie. Lorsqu’un PDF est ouvert, `Échap` ferme d’abord le panneau.

À la souris : molette pour zoomer, glisser pour déplacer, double-clic pour ajuster.

---

## 5. Présentation et PDF

### Mode présentation

La touche `P` ou le bouton dédié allège l’interface : le journal est masqué et le code est agrandi pour rester lisible en projection. Appuyez à nouveau sur `P` pour revenir à l’interface complète.

`Maj+F` passe la zone de simulation en plein écran ; `Échap` en sort.

### Panneau PDF

Le bouton **Cours PDF** ouvre le support du chapitre dans un panneau à droite. Le panneau peut être redimensionné en faisant glisser son bord gauche ; un double-clic rétablit sa largeur.

Si le PDF ne s’affiche pas (notamment avec certains navigateurs en `file://`), utilisez **Ouvrir dans un nouvel onglet**.

---

## 6. Exercices

Le menu **Exercices** regroupe les fiches de TP, découpées en questions courtes. Chaque question propose :

- un énoncé avec des extraits de code C ;
- des **indices** à ouvrir seulement après avoir cherché ;
- une **solution proposée** masquée par défaut, avec les points à retenir ;
- parfois une **simulation pas à pas** de la logique ;
- un lien **Simuler dans le visualiseur** vers le chapitre correspondant ;
- le **sujet PDF** de la fiche.

Les fiches disponibles sont :

| Fiche | Chapitre | Questions |
|---|---|---|
| Pile de copies et file du guichet | 1 | 4 |
| Test de l’équilibre des parenthèses | 1 | 1 |
| Maximum d’une file | 1 | 1 |
| TP 2 — Gestion des étudiants par liste simplement chaînée | 2 | 10 |
| TP 3 — Somme de deux grands nombres | 3 | 5 |

Soit **5 fiches et 21 questions**. La progression (question courante et solutions consultées) est conservée dans le navigateur, sous la clé `ldc-exercices-v1`. Elle n’est pas synchronisée entre appareils.

Navigation dans une fiche : **Précédent / Suivant**, flèches `←` / `→`, ou clic sur un numéro de question. `Échap` revient à la liste.

---

## 7. Les chapitres

| Chapitre | Structure | Profils | Points clés |
|---|---|---|---|
| 1 | Piles et files statiques | Pile, File 1 · ordinaire, File 2 · décalage, File 3 · circulaire | Tableaux de taille fixe `MAX = 5`, LIFO/FIFO, indices `av` / `ar`, carte mémoire |
| 2 | Listes simplement chaînées | Linéaire, Circulaire | Un seul lien `suivant`, parcours, insertion, suppression, recherche, destruction |
| 3 | Piles et files dynamiques | Pile, File | Nœuds alloués par `malloc`, sans `MAX`, cas `fin = NULL` |
| 4 | Listes doublement chaînées | Entiers, Étudiants | Liens `precedent` / `suivant`, parcours dans les deux sens |
| 5 | Listes doublement chaînées circulaires | Entiers, Étudiants | Le dernier nœud reboucle sur le premier, insertions en O(1) via `debut->precedent` |
| 6 | Arbres binaires | Entiers | Parcours préfixe, infixe et postfixe, destruction en postordre, pile d’appels |
| 7 | Arbres binaires de recherche (ABR) | Entiers, Étudiants | Recherche dirigée, insertion avec réaffectation, suppression en trois cas, invariant d’ordre |

Chaque chapitre propose des scénarios guidés et le PDF du cours correspondant. Le chapitre 5 s’ouvre volontairement sur une liste vide ; le scénario du cours charge l’anneau `9 ⇄ 2 ⇄ 5`.

---

## 8. Limites et dépannage

- **Ce n’est pas un compilateur C.** L’application ne compile pas de code saisi librement : elle exécute des traces préparées à partir des algorithmes du cours, avec des paramètres choisis dans l’interface.
- **PDF vide** : utilisez **Ouvrir dans un nouvel onglet**. Certains navigateurs bloquent les PDF intégrés depuis `file://` ; la version en ligne n’a pas ce problème.
- **Raccourcis sans effet** : vérifiez que le curseur n’est pas dans un champ et qu’aucun panneau PDF n’est ouvert.
- **Chapitre 5 vide au départ** : c’est normal ; chargez le scénario du cours ou insérez des valeurs.
- **Progression des exercices** : elle reste dans le navigateur courant. Vider les données du site la supprime.
- **Téléphone** : le visualiseur est prévu pour un ordinateur ; sur petit écran, la page d’avis propose Presa.

---

## 9. Crédits

- **Réalisation** : El Mahdi Cherkane, Omar Moussaid, Hamza Agour.
- **Cours** : Pr. M. OUTANOUTE, EST Béni Mellal.
- **Contact** : `stdprojectestbm@gmail.com`.
- **Presa** : application Android de télécommande de présentation, accessible depuis le menu.
