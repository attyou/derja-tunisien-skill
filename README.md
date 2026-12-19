# derja-tunisien (Agent Skill)

Skill pour agents IA permettant d'écrire, traduire, corriger et relire du **tunisien (derja / الدارجة التونسية)** en écriture arabe ou latine : textes d'application (`tn.json`), notifications, UX writing, flyers, sous-titres.

> **English:** An agent skill for writing, translating, correcting, and proofreading **Tunisian Arabic (Derja / الدارجة التونسية)** in Arabic or Latin script—avoiding Modern Standard Arabic (MSA) and non-Tunisian dialects. Designed for UI/UX copy, notifications, flyers, and subtitles.

## Ce que fait le skill

- Rédige en vrai tunisien (futur `باش`, négation `ما … ش` / `موش`, progressif `قاعد`, `توّا`, `برشا`, `فمّة`/`ثمّة`, etc.) au lieu de l'arabe standard (MSA) ou d'autres dialectes (égyptien, levantin, marocain).
- Respecte des conventions orthographiques cohérentes (type CODA*).
- Propose une méthode structurée de relecture de fichiers de traduction (`tn.json`, textes d'app, etc.) en conservant les placeholders (`@count`, `@amount`, `{x}`).
- Donne accès à des notes grammaticales et lexicales détaillées dans `references/`.

## Installation

### Installation globale (recommandée)

Fonctionne avec Antigravity, Claude Code, Cursor, Codex et les autres agents compatibles `npx skills` :

```bash
npx skills add attyou/derja-tunisien-skill -g
```

### Installation dans un projet uniquement

```bash
npx skills add attyou/derja-tunisien-skill
```

### Installation manuelle

Copiez le dossier `skills/derja-tunisien` dans :

- **Global :** `~/.agents/skills/derja-tunisien/` (ou `~/.gemini/config/skills/derja-tunisien/` sur Antigravity)
- **Projet :** `.agents/skills/derja-tunisien/` à la racine du dépôt

## Structure du dépôt

```text
derja-tunisien-skill/
├── .gitignore
├── LICENSE
├── README.md
└── skills/
    └── derja-tunisien/
        ├── SKILL.md
        └── references/
            ├── peace-corps-part1.md
            ├── peace-corps-part2.md
            ├── peace-corps-part3.md
            ├── peace-corps-part4.md
            └── web-research.md
```

## Sources et limites

- Cours **Peace Corps / Tunisie** de Taoufik Ben Amor (1990, parler de Tunis) — domaine public gouvernemental américain.
- Recherche web (Wikipédia *Tunisian Arabic*, conventions **CODA\***).
- **Important :** le manuel date de 1990, la lecture du scan contient quelques incertitudes (marquées `?`), et le parler de Tunis diffère de Sfax, du Sahel, du sud et du nord-ouest. **Toute formulation destinée à des clients doit être relue par un locuteur natif** avant publication ou impression.
- Voir `skills/derja-tunisien/references/web-research.md` pour les détails sur les sources et les points à vérifier.

## Licence

MIT — voir [LICENSE](LICENSE).
