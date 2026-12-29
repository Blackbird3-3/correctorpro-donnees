# Données de CorrectorPro

*English below.*

Ce dépôt contient le dictionnaire et les statistiques de langue de [CorrectorPro](https://correctorpro.com), le correcteur d'orthographe
pour Windows qui fonctionne sans Internet. Vous pouvez les réutiliser librement, y compris dans un produit commercial, en
respectant leurs licences.

Ces fichiers sont ceux livrés avec CorrectorPro et CorrectorPro Dev, version 1.0.3.

| Fichier | Contenu | Licence |
|---|---|---|
| `dico.txt` | Mots français et anglais, formes, fréquences et indications de contexte (texte UTF-8, champs séparés par des tabulations) | [CC BY-SA 4.0](licences/CC-BY-SA-4.0.txt) ; entrées issues de Dicollecte : aussi [MPL 2.0](licences/MPL-2.0.txt) |
| `contexte_fr.bin` | Probabilités de suites de 1 à 3 mots en français (fichier binaire) | [CC BY-SA 4.0](licences/CC-BY-SA-4.0.txt) |
| `contexte_en.bin` | Probabilités de suites de 1 à 3 mots en anglais (fichier binaire, même format) | [CC BY-SA 4.0](licences/CC-BY-SA-4.0.txt) |
| `noms_libres.txt` | Noms de communes, de pays et de villes, un mot par ligne | [CC BY 4.0](licences/CC-BY-4.0.txt) |
| `prenoms_libres.txt` | Prénoms donnés en France depuis 1900 | [Licence Ouverte 2.0](licences/Licence-Ouverte-2.0.txt) |
| `sources/dicollecte/` | Dictionnaire Dicollecte 7.0 d'origine, non modifié | [MPL 2.0](licences/MPL-2.0.txt) |

**Sources, auteurs et licences en détail : [LICENCES.md](LICENCES.md).**

- `dico.txt` est tiré de wordfreq (Robyn Speer), du dictionnaire Dicollecte / Grammalecte (Olivier R. et contributeurs), de SCOWL
  (Kevin Atkinson et contributeurs), de corpus Universal Dependencies, d'Europarl et de Tatoeba. Ces sources ont été filtrées,
  combinées et complétées à la main par Blackbird Software.
- `contexte_fr.bin` (et `contexte_en.bin` pour l'anglais) est tiré de Google Books Ngram, d'Europarl et de Tatoeba, pour les mots de `dico.txt`. Les comptes ont été filtrés et
  convertis en probabilités.
- `noms_libres.txt` : Insee et DGCL (Code officiel géographique 2026, repris par Etalab) et GeoNames.
- `prenoms_libres.txt` : Insee, Fichier des prénoms, édition 2025.

**Pour réutiliser ces fichiers :** citez les sources, indiquez vos modifications et, pour `dico.txt`, `contexte_fr.bin` et `contexte_en.bin`, partagez votre
version sous la même licence. Exemple : « Données de CorrectorPro 1.0.3, Blackbird Software, CC BY-SA 4.0,
https://github.com/Blackbird3-3/correctorpro-donnees ».

Ces données sont fournies sans garantie. Le logiciel CorrectorPro, ses modèles de correction, son nom et son logo ne font pas partie de ce
dépôt et ne sont pas sous licence libre. Contact : contact@correctorpro.com

---

## CorrectorPro data

This repository contains the dictionary and language statistics of [CorrectorPro](https://correctorpro.com/en/), the offline spell checker
for Windows. You are free to reuse them, including in a commercial product, under their licences.

These are the files shipped with CorrectorPro and CorrectorPro Dev, version 1.0.3.

| File | Contents | Licence |
|---|---|---|
| `dico.txt` | French and English words, forms, frequencies and context hints (UTF-8 text, tab-separated) | [CC BY-SA 4.0](licences/CC-BY-SA-4.0.txt); entries from Dicollecte: also [MPL 2.0](licences/MPL-2.0.txt) |
| `contexte_fr.bin` | Probabilities of 1 to 3 word sequences in French (binary file) | [CC BY-SA 4.0](licences/CC-BY-SA-4.0.txt) |
| `contexte_en.bin` | Probabilities of 1 to 3 word sequences in English (binary file, same format) | [CC BY-SA 4.0](licences/CC-BY-SA-4.0.txt) |
| `noms_libres.txt` | Names of French towns, countries and cities, one word per line | [CC BY 4.0](licences/CC-BY-4.0.txt) |
| `prenoms_libres.txt` | First names given in France since 1900 | [Licence Ouverte 2.0](licences/Licence-Ouverte-2.0.txt) |
| `sources/dicollecte/` | Original, unmodified Dicollecte 7.0 dictionary | [MPL 2.0](licences/MPL-2.0.txt) |

Sources, authors and licences are listed in [LICENCES.md](LICENCES.md) (in French). The source data was filtered, combined and completed by
hand by Blackbird Software.

**To reuse these files:** credit the sources, state your changes and, for `dico.txt`, `contexte_fr.bin` and `contexte_en.bin`, share your version under the
same licence. Example: "CorrectorPro data 1.0.3, Blackbird Software, CC BY-SA 4.0,
https://github.com/Blackbird3-3/correctorpro-donnees".

This data comes without any warranty. The CorrectorPro software, its correction models, name and logo are not part of this repository and
are not under an open licence. Contact: contact@correctorpro.com
