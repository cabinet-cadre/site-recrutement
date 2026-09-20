# Site de recrutement

Page unique de recrutement de commerciaux pour l'opération de vente en
rénovation énergétique (solaire, pompe à chaleur, climatisation), à Meyzieu,
dans l'est lyonnais.

## Comment c'est fait

Un seul fichier, `index.html`, qui contient tout : le HTML, le CSS et le peu
de JavaScript nécessaire. Aucune dépendance extérieure, aucune police et
aucun script appelés depuis un autre serveur. La page s'affiche à l'identique
partout et se charge instantanément.

## Mise en ligne

Hébergement GitHub Pages, sur la branche `main`, dossier racine.
Adresse publique : https://recrutement.cabinet-cadre.fr

Le fichier `CNAME` porte le nom de domaine. Ne pas le supprimer : GitHub s'en
sert pour savoir quel domaine servir, et le retirer couperait le site.
Le fichier `.nojekyll` demande à GitHub de publier la page telle quelle.

Toute modification poussée sur `main` est en ligne en une minute environ.

## Règles à respecter pour toute évolution

- Textes en français, ponctuation française normale, jamais de tiret cadratin.
- Aucun montant de rémunération affiché, ni tarif par rendez-vous, ni grille de
  commissions en euros. Uniquement une progression visuelle, avec la mention
  « le détail est présenté en entretien ».
- Les commerciaux sont indépendants : on parle de commissions et de bonus,
  jamais de salaire.
- Palette : encre `#141a20`, crème `#fbf8f1` et `#f3eee4`, laiton `#b0813c`
  et `#c9a05a`. Typographie système. Logo, monogramme « C » en carré ouvert
  à droite, trait épais.

## Éditeur

LBC LE BON COURANT, SASU, exerçant sous le nom commercial Cabinet CADRE.
SIREN 987 889 235, R.C.S. Bourg-en-Bresse.
Les mentions légales complètes sont dans `mentions-legales.html`, lié depuis le
pied de page. Toute évolution de l'entité doit y être reportée.

## Référencement

Le site déclare `robots.txt`, `sitemap.xml`, une adresse canonique, des balises
de partage Open Graph et trois blocs de données structurées : l'organisation et
les deux offres d'emploi, au format `JobPosting`, pour Google for Jobs.

**À tenir à jour dans `index.html`, en bas du `<head>` :** les champs
`datePosted` et `validThrough` de chaque offre. Une offre expirée ou fermée doit
être retirée du balisage, faute de quoi Google sanctionne le site. La date de
validité actuelle court jusqu'au 31 mars 2027.

L'image de partage `og-image.png` et l'icône `apple-touch-icon.png` sont
générées à partir des gabarits du dossier. Les régénérer si l'identité change.

## Points restant à suivre

- La marque est **Cabinet CADRE**, déposée. Un concurrent lyonnais utilise le
  nom « CADRE » seul : employer la marque sous sa forme complète et constante,
  « Cabinet CADRE », et non « CADRE » isolé, est ce qui protège le mieux.
- L'adresse `recrutement@cabinet-cadre.fr` doit rester active et relevée : les
  candidatures n'arrivent que par là, il n'y a aucun formulaire sur le site.
