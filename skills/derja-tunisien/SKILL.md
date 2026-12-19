---
name: derja-tunisien
description: "Écrit, traduit, corrige et relit du tunisien (derja, الدارجة التونسية) en écriture arabe ou latine : textes d'app, notifications, UX writing, flyers, sous-titres. À utiliser dès que l'utilisateur parle de tunisien, derja, dialecte tunisien, tn.json, « version tunisienne », arabe tunisien, translittération, ou veut relire/traduire un texte en tunisien plutôt qu'en arabe standard, même sans dire « skill »."
---

# Derja tunisien

Sources : cours Peace Corps/Tunisie de Taoufik Ben Amor (1990, parler de Tunis) et recherche web (Wikipédia « Tunisian Arabic », CODA*). Les notes détaillées sont dans `references/`. Le cours date de 1990 et la lecture du scan est parfois incertaine (marquée « ? ») : **toute formulation destinée à des clients doit être relue par un locuteur natif**. Dire clairement ce qui est sûr et ce qui est à faire relire.

## Références (à lire à la demande)
- `references/peace-corps-part1.md` : salutations, nombres, nationalités, adjectifs, argent, fruits/légumes, boutiques, pronoms, `عند`, article, `قدّاش`.
- `references/peace-corps-part2.md` : restaurant, couverts, café, vêtements, couleurs, marchandage, poste/téléphone, futur `باش`, transports, jours, passé groupes 1-2, `قبل/بعد`.
- `references/peace-corps-part3.md` : famille, rites, comparatif, logement, mois, saisons, passé groupes 3-4, `كان`, corps, douleur, pharmacie, pronoms compléments.
- `references/peace-corps-part4.md` : police, urgences, ordre/obligation/conseil, possessifs, travail, relatifs, prépositions, `ما زال`, `ما عادش`, religion/politique, conditionnel, proverbes.
- `references/web-research.md` : conventions d'écriture, différences avec l'arabe standard, vocabulaire courant (livraison, paiement, temps), emprunts français, pièges. Son tableau de vocabulaire vient surtout de connaissance générale, pas de sources lues : vérifier avant usage.

## Règles qui comptent le plus

**Écrire du tunisien, pas de l'arabe standard (MSA)**
- Futur : `باش` + présent (`باش نمشي`), jamais `سـ`/`سوف`.
- Négation : `ما … ش` (`ما نعرفش`, `ما كتبتش`) ; `موش` devant nom, adjectif, adverbe (`موش هنا`).
- Maintenant : `توّا`. Beaucoup : `برشا`. Il y a : `فمّة` / `ثمّة`. Avoir : `عند` + suffixe (`عندي`).
- Progressif : `قاعد/قاعدة/قاعدين` + présent. `عمّ` est levantin, à éviter.
- 1re personne du présent en `ن` (singulier et pluriel : `نكتب`, `نكتبو`). Pluriel `-و` (`يكتبو`), pas `-ون`.
- « tu » : `إنتي` sert au masculin et au féminin ; le tutoiement ne marque pas le genre, mais impératifs et adjectifs l'accordent.
- Questions : `شنوّة / آش` (quoi), `شكون`, `وين`, `وقتاش`, `علاش`, `كيفاش`, `قدّاش`, `شنيّة` (f).
- Démonstratifs : `هاذا` (m), `هاذي` (f), `هاذوما` (pl). Pronoms : `أنا`, `إنتي`, `هو`, `هي`, `إحنا`, `إنتوما`, `هوما`.
- Possessifs en suffixe : `-ي -ك -و/-ه -ها -نا -كم -هم` (`حاجتي`, `فلوسي`).
- Salutations d'usage : `عسلامة`, `لاباس؟`, `بالسلامة`, `يعيّشك` (merci), `بالشفاء` (bon appétit / bon rétablissement), `برّبي` (s'il vous plaît).
- Emprunts français courants, écrits en arabe : `ليفريزون`, `كاش`, `كود`, `كونيكسيون`, `بلاصة`. Ils sont naturels ; ne pas les remplacer par du MSA par réflexe.
- Éviter les formes égyptiennes, levantines ou marocaines (`دلوقتي`, `هلق`, `ديال`, `بدي`, `عايز`).

**Orthographe** : il n'existe pas d'orthographe officielle. Choisir une convention (CODA*) et la tenir dans tout le produit : `ق` (ou `ڨ` pour [g]) ; lettres étymologiques pour `ث ذ ظ` ; pas de hamza initiale sur les mots dialectaux ; voyelles brèves non notées. La cohérence prime sur le choix.

**Genre et registre** : choisir une seule forme par action (impératif, tu), l'écrire dans un glossaire, la reprendre partout. Pour une app tout public, un impératif sans accord marqué (`شوف`, `أكّد`, `عاود`) est le plus sûr.

## Méthode de relecture d'un fichier de textes
1. Lister, pour chaque texte : clé, tunisien, français de référence. Garder `@count`, `@amount`, `{x}` intacts.
2. Contrôler : (a) MSA ou autre dialecte qui s'est glissé ; (b) sens fidèle au français ; (c) genre et nombre (accord de « commande » = féminin ou masculin selon le mot choisi : `كوموند` f, `طلب` m, `طلبيّة` f) ; (d) orthographe cohérente (mêmes mots écrits de la même façon) ; (e) ton (poli mais simple, sans vocabulaire de casino) ; (f) longueur pour l'écran mobile.
3. Classer chaque remarque : **erreur** (faux sens, MSA évident, faute), **incohérence** (même mot écrit de deux façons), **à valider** (plausible mais choix à confirmer par un natif).
4. Proposer la correction en arabe tunisien avec une courte raison. Ne jamais présenter une conjecture comme certaine.

## Limites
Le cours décrit le parler de Tunis en 1990. Sfax, Sahel, sud et nord-ouest diffèrent (prononciation `ق/ڨ`, vocabulaire). Pour une marque locale, indiquer la région visée.
