<div align="center">

# 🛡️ CHMOD Calculator

**Calculateur pédagogique pour convertir les permissions Linux entre notation symbolique et octale, et préparer une commande `chmod`.**

![type](https://img.shields.io/badge/type-Site%20web-blue)
![Hébergement](https://img.shields.io/badge/hébergement-Netlify-brightgreen)

[Ouvrir le site](https://chmod-calculator.netlify.app/) · [Code source](https://github.com/noaribote/chmod-calculator)

![aperçu](public/image.png)

</div>

---

## Sommaire

- [Pourquoi ce projet ?](#pourquoi-ce-projet-)
- [Fonctionnalités](#fonctionnalités)
- [Stack technique](#stack-technique)
- [Démarrage rapide](#démarrage-rapide)
- [Utilisation](#utilisation)
- [Comprendre les permissions CHMOD](#comprendre-les-permissions-chmod)
- [Structure du projet](#structure-du-projet)
- [Publication](#publication)
- [Auteur et Licence](#auteur-et-licence)

## Pourquoi ce projet ?

CHMOD Calculator est un site à titre pédagogique, utile aux utilisateurs de Linux, notamment aux étudiants et aux professionnels. Il aide à aborder sans appréhension la commande `chmod [permissions] [cible]`.

Le site est également déployé à titre démonstratif de ce qu’il est possible de réaliser avec les bases du web.

## Fonctionnalités

- Convertir une permission entre notation octale et symbolique.
- Modifier les permissions du propriétaire, du groupe et des autres à l’aide de cases à cocher.
- Afficher la commande `chmod` correspondante et la copier en cliquant dessus.
- Consulter un terminal de démonstration interactif.
- Ouvrir le calculateur et le terminal dans une interface de bureau simulée.

## Stack technique

| Partie | Technologies et rôle |
| --- | --- |
| Système de permissions | Linux et commande `chmod`; le projet explique les permissions symboliques `rwx` et leur conversion en notation octale pour le propriétaire, le groupe et les autres. |
| Structure et interface | HTML et CSS |
| Calculs et interactions | JavaScript natif avec modules ES |
| Effet d’arrière-plan | Particles.js, bibliothèque incluse dans `lib/` |
| Icônes | Font Awesome et CoreUI Icons, chargés depuis des CDN |
| Publication | Netlify; le projet peut aussi être ouvert directement dans un navigateur |
| Référencement (SEO) | Métadonnées `author` et `description`, titre de page, `robots.txt` et `sitemap.xml` pour les robots d’indexation. |

## Démarrage rapide

### Prérequis

- Un navigateur web récent.
- Une connexion Internet pour charger les icônes depuis les CDN.

### Lancer le projet (~1 minute)

1. Ouvrez le dossier extrait de l’archive contenant le projet.
2. Cliquez sur `index.html`.

Le projet ne nécessite ni installation de dépendances ni compilation pour être consulté localement.

## Utilisation

La fenêtre du calculateur présente les champs **Numeric** et **Symbolic**. Saisissez une permission octale de trois chiffres (par exemple `755`) ou une permission symbolique de neuf caractères (par exemple `rwxr-xr-x`) : l’autre représentation, les cases à cocher et la commande `chmod` sont mises à jour. Vous pouvez aussi régler les permissions avec les cases du propriétaire, du groupe et des autres. Cliquez sur la commande affichée pour la copier.

L’icône de terminal ouvre un terminal de démonstration. L’icône du globe ouvre le dépôt GitHub du projet.

## Comprendre les permissions CHMOD

Les listes de permissions Linux sont représentées par des suites de caractères comme `-r-x------` ou `drw-rw-r--`. Elles suivent le motif `-rwxrwxrwx` ou `drwxrwxrwx` :

- `d` indique que le document est un dossier.
- `-` indique l’absence de permission.
- `r` correspond à la permission de **lire** le document (read).
- `w` correspond à la permission de **modifier** le document (write).
- `x` correspond à la permission d’**exécuter** le document (execute).

La suite `rwxrwxrwx` est divisée en trois groupes `rwx` : le premier désigne les permissions du **propriétaire**, le deuxième celles du **groupe** et le troisième celles des **autres**.

Chaque lettre a une valeur : `r` vaut **4**, `w` vaut **2** et `x` vaut **1**. Ces valeurs forment les chiffres octaux de 0 à 7. Dans la représentation binaire complète, une permission telle que `drwxrwxrwx` correspond à `1111111111`. Pour le calcul CHMOD, la première position `d` (ou `-`) décrit le type de document et est gérée automatiquement par Linux; on ne garde donc que les neuf bits de permissions.

Par exemple, `-rw-r-----` correspond aux neuf bits `110100000`. Pour `0110100100` (en ignorant le premier caractère de type), les bits actifs portent les valeurs **4**, **2**, **4** et **4**. On les additionne par groupe :

- Propriétaire : **4 + 2 = 6**
- Groupe : **4**
- Autres : **4**

On concatène les résultats pour obtenir **644**, utilisable dans la commande `chmod 644 [document cible]`.

### Exemple : `code.js`

Nous voulons que `code.js` soit lisible et modifiable par tous, mais que son exécution ne soit possible que par son propriétaire.

1. La permission voulue est `-rwx-rw-rw-`.
2. Le binaire correspondant, avec le caractère de type, est `01110110110`.
3. En divisant les groupes, les valeurs associées à chaque bit `1` sont **0 421 42 42**.
4. On additionne les valeurs par groupe :
   - Propriétaire : **4 + 2 + 1 = 7**
   - Groupe : **4 + 2 = 6**
   - Autres : **4 + 2 = 6**
5. On concatène : **7 + 6 + 6 = 766**.
6. La commande est `chmod 766 code.js`.

## Structure du projet

```text
.
├── assets/
│   ├── css/
│   │   ├── src/                       # Règles responsive et animations
│   │   ├── main.css                   # Styles de l’interface principale
│   │   ├── nav.css                    # Styles de navigation
│   │   ├── style.css                  # Feuille de styles principale et imports
│   │   └── terminal.css               # Styles du terminal de démonstration
│   ├── images/                        # Arrière-plan et icônes Linux
│   └── scripts/
│       ├── functions/functions.js     # Conversions symbolique/octale et cases
│       ├── calculator.js              # Calculateur et copie de commande
│       ├── nav_buttons.js             # Ouverture et fermeture des fenêtres
│       └── terminal.js                # Terminal de démonstration
├── lib/                               # Bibliothèque Particles.js incluse
├── exemples readme/                   # Exemples de structure de README
├── .htaccess                          # Règles Apache, HTTPS et réécriture d’URL
├── favicon.ico
├── favicon.png
├── index.html                         # Point d’entrée du site
├── robots.txt
├── sitemap.xml
└── README.md
```

## Publication

Le site est déployé sur Netlify : [chmod-calculator.netlify.app](https://chmod-calculator.netlify.app/). Le fichier `.htaccess` contient également des règles destinées à Apache : redirection HTTP vers HTTPS, réécriture d’URL sans extension HTML et filtrage de certains paramètres de requête.

## Auteur et Licence

**RIBOTE--MORAL Noa** : [Portfolio](https://noaribote.fr) · [LinkedIn](https://www.linkedin.com/in/ribote-noa)

Le projet est distribué sous licence MIT. Consultez le fichier [LICENSE](LICENSE) pour en connaître les conditions.
