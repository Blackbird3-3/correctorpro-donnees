# Données de CorrectorPro : sources et licences

Le fichier `dico.txt` est une base de données dérivée des sources ci-dessous. Il est distribué sous
licence **Creative Commons Attribution - Partage dans les mêmes conditions 4.0 International (CC BY-SA 4.0)**,
https://creativecommons.org/licenses/by-sa/4.0/deed.fr . Vous pouvez le copier, le modifier et le
redistribuer, y compris commercialement, à condition de citer ces sources et de partager vos
modifications sous la même licence. Cette licence concerne `dico.txt`, `contexte_fr.bin` et `contexte_en.bin` (voir Google Books Ngram),
pas le logiciel CorrectorPro.

`dico.txt`, `contexte_fr.bin`, `contexte_en.bin` et les listes de noms se téléchargent librement, avec les fichiers d'origine de Dicollecte et
les textes complets des licences : https://github.com/Blackbird3-3/correctorpro-donnees . Publié par Blackbird Software.

Les données d'origine ont été modifiées : filtrées, combinées, converties et complétées à la main. Elles sont fournies sans
garantie, et leurs auteurs ne cautionnent pas CorrectorPro.

## wordfreq

Fréquences des mots français et anglais. Robyn Speer, wordfreq 3.1.1, https://github.com/rspeer/wordfreq ,
doi:10.5281/zenodo.7199437. Données sous licence CC BY-SA 4.0.

wordfreq contient des données tirées de : Google Books Ngrams (http://books.google.com/ngrams) et Google Books Syntactic
Ngrams ; Wikipédia (https://www.wikipedia.org) ; ParaCrawl (https://paracrawl.eu) ; le Leeds Internet Corpus
(University of Leeds, Centre for Translation Studies, http://corpus.leeds.ac.uk/list.html) ; OPUS OpenSubtitles 2018, données d'origine
du projet OpenSubtitles (http://www.opensubtitles.org) ; les listes SUBTLEX (SUBTLEX-US, SUBTLEX-UK…)
de Marc Brysbaert et al., données librement disponibles (http://crr.ugent.be/programs-data/subtitle-frequencies) ;
et des comptes de mots relevés sur Twitter par l'auteur de wordfreq (aucun message n'est repris).

## Dicollecte / Grammalecte

Dictionnaire orthographique français « classique » 7.0, © 2007-2018 Olivier R. et les contributeurs de Dicollecte,
https://grammalecte.net/ . Licence Mozilla Public License 2.0 (https://mozilla.org/MPL/2.0/).
Les entrées de `dico.txt` qui en sont tirées restent aussi disponibles sous MPL 2.0. Le dictionnaire d'origine, sous sa forme
source (`fr.dic` et `fr.aff`, non modifiés), est dans le dossier `sources/dicollecte` de
https://github.com/Blackbird3-3/correctorpro-donnees .

## SCOWL

Listes de mots anglais SCOWL 2020.12.07, http://wordlist.aspell.net/ .

Copyright 2000-2018 by Kevin Atkinson

Permission to use, copy, modify, distribute and sell these word lists, the associated scripts,
the output created from the scripts, and its documentation for any purpose is hereby granted
without fee, provided that the above copyright notice appears in all copies and that both that
copyright notice and this permission notice appear in supporting documentation. Kevin Atkinson
makes no representations about the suitability of this array for any purpose. It is provided
"as is" without express or implied warranty.

SCOWL inclut des listes d'Alan Beale (12Dicts), de Moby Words (Grady Ward, domaine public) et d'autres contributeurs, dont
WordNet 1.6 (Copyright 1997 by Princeton University), VarCon (Kevin Atkinson, Benjamin Titze), Ispell (Copyright 1993, Geoff
Kuenning) et UKACD (Copyright (c) J Ross Beresford 1993-1999. All Rights Reserved.). Leurs avis complets sont dans le fichier
`scowl.txt`, livré dans le dossier `Licences` de l'application et dans le dossier `licences` du dépôt des données.

## Universal Dependencies

Corpus annotés du français, version 2.19 (https://universaldependencies.org) :

- UD_French-GSD (Google, Université Paris Cité et contributeurs), CC BY-SA 4.0 ;
- UD_French-ParisStories (Kahane et al.), CC BY-SA 4.0 ;
- UD_French-Rhapsodie (Lacheret et al.), CC BY-SA 4.0 ;
- UD_French-PUD (Google, Zeman et al.), CC BY-SA 3.0.

Corpus annoté de l'anglais, version 2.19 : UD_English-EWT (Universal Dependencies English Web Treebank,
annotations © 2013-2021 The Board of Trustees of The Leland Stanford Junior University), CC BY-SA 4.0.
Parties « train » et « dev » seulement ; sert à calculer les poids des choix de contexte anglais (table C).

## Europarl

Corpus parallèle Europarl v10, parties française et anglaise, Philipp Koehn, « Europarl: A Parallel Corpus for
Statistical Machine Translation », MT Summit 2005, https://www.statmt.org/europarl/ . Textes des débats du
Parlement européen ; « pas de restriction de droit d'auteur connue ». Sert à calculer les poids des choix de
contexte (table C de `dico.txt`) et les statistiques de `contexte_fr.bin` et `contexte_en.bin`, et à entraîner les modèles de correction ; aucune phrase n'est
copiée dans ces fichiers.

## Tatoeba

Phrases françaises et anglaises de Tatoeba, https://tatoeba.org , contributeurs de Tatoeba, licence Creative Commons
Attribution 2.0 France (CC BY 2.0 FR), https://creativecommons.org/licenses/by/2.0/fr/ . Sert à
calculer les poids des choix de contexte (table C de `dico.txt`) et les statistiques de `contexte_fr.bin` et `contexte_en.bin`, et à entraîner les modèles de
correction ; aucune phrase n'est copiée dans ces fichiers.

## Google Books Ngram (fichiers `contexte_fr.bin` et `contexte_en.bin`)

Les fichiers `contexte_fr.bin` et `contexte_en.bin` (statistiques de suites de 1 à 3 mots) sont tirés en partie (mots seuls et paires de mots) du Google Books Ngram Corpus,
version 3 (export du 17 février 2020, parties française et anglaise, années 1990 à 2019), https://books.google.com/ngrams ,
publié par Google sous licence **Creative Commons Attribution 3.0 Unported**
(https://creativecommons.org/licenses/by/3.0/) : Jean-Baptiste Michel et al., « Quantitative Analysis of Culture
Using Millions of Digitized Books », Science 331 (2011), et Yuri Lin et al., « Syntactic Annotations for the
Google Books Ngram Corpus », ACL 2012. Les comptes ont été filtrés (mots du dictionnaire), élagués et convertis
en probabilités ; ils sont mélangés avec des comptes tirés d'Europarl v10 et de Tatoeba (voir ces sections).
Chaque fichier contient aussi la liste de ses mots, reprise de `dico.txt` : ils sont donc distribués, comme lui, sous licence
**CC BY-SA 4.0** (https://creativecommons.org/licenses/by-sa/4.0/deed.fr), en citant ces sources.

## Noms de lieux (fichier `noms_libres.txt`)

Liste de noms propres que le moteur ne corrige pas en tête de phrase :

- noms des communes, départements et régions de France : Code officiel géographique de l'INSEE et données de la DGCL,
  millésime 2026, repris par Etalab dans le paquet `@etalab/decoupage-administratif` 6.1.0 (https://github.com/datagouv/decoupage-administratif),
  **Licence Ouverte / Open Licence 2.0** (https://www.etalab.gouv.fr/licence-ouverte-open-licence) ;
- noms des pays, des continents et des villes de plus de 15 000 habitants : **GeoNames** (https://www.geonames.org),
  licence **Creative Commons Attribution 4.0** (https://creativecommons.org/licenses/by/4.0/), via le paquet Python
  `geonamescache` 3.0.2 (MIT).

Seuls les noms sont gardés, découpés en mots (aucune coordonnée, population ni code). `noms_libres.txt` est distribué sous
licence CC BY 4.0, en citant ces sources.

## Prénoms (fichier `prenoms_libres.txt`)

Prénoms donnés en France depuis 1900 (au moins 100 naissances), tirés du **Fichier des prénoms** de l'INSEE, édition
2025 (https://www.insee.fr/fr/statistiques/8595130), sous **Licence Ouverte / Open Licence 2.0**
(https://www.etalab.gouv.fr/licence-ouverte-open-licence). Source : Insee, Fichier des prénoms. Seuls les prénoms sont
gardés (aucun compte ni année). `prenoms_libres.txt` est distribué sous la même licence, en citant cette source.
