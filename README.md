# stone-index

Les paquets que **Stone**, le gestionnaire de paquets de
[BRIQUE](https://github.com/Mudiambat13/brique), connaît par leur nom.

[English](#in-english)

```sh
stone search couleurs
stone add couleurs
```

Ces commandes arrivent avec BRIQUE 0.16.0.

## Publier un paquet

Votre paquet est une bibliothèque (`src/lib.bq`) dans un dépôt git public, avec un tag
pour sa version. Dans son dossier :

```sh
stone publish
```

Stone vérifie le paquet, puis donne le fichier à ajouter ici et la page où le proposer.
Le [guide de Stone](https://github.com/Mudiambat13/brique/blob/main/docs/fr/stone.md)
explique chaque étape.

## Ce que contient ce dépôt

Un fichier par paquet, `packages/NOM.toml` :

```toml
name = "exemple"
description = "À quoi il sert, en une ligne"
git = "https://github.com/quelqu-un/exemple"

[versions]
"1.0.0" = { tag = "v1.0.0", commit = "0123456789abcdef0123456789abcdef01234567" }
```

- Le code reste chez son auteur : il n'y a ici que des adresses.
- Une version publiée ne change plus. Le `commit` le garantit : si son tag est déplacé,
  Stone la refuse.
- Pour une version à éviter, ajoutez `withdrawn = "la raison"`. Stone ne la choisit plus,
  et les projets qui l'ont déjà la gardent.
- Un nom appartient au premier qui le publie.

Être dans cette liste ne veut pas dire que le code d'un paquet a été relu. Lisez ce que
vous utilisez.

## In English

The packages that **Stone**, the package manager of
[BRIQUE](https://github.com/Mudiambat13/brique), knows by their name: `stone add NAME`
looks here. These commands come with BRIQUE 0.16.0.

To publish a library, run `stone publish` in its folder. It checks the package, then gives
the file to add here and the page where to propose it. See the
[guide of Stone](https://github.com/Mudiambat13/brique/blob/main/docs/stone.md).

There is one file for each package, with its address, its versions, and the exact commit
of each one. The code stays with its author. Being in this list does not mean that the
code was reviewed.
