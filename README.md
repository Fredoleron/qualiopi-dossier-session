# Qualiopi — dossier de session (Claude skill)

🇫🇷 [Français](#français) · 🇬🇧 [English](#english)

## Français

Une compétence (skill) Claude pour les organismes de formation français : elle réunit, contrôle et range le **dossier de preuves d'une session de formation** attendu en audit Qualiopi et par les financeurs (OPCO, France Travail, Régions).

**Ce qu'elle fait**

- recueille les informations de la session à partir de vos documents (devis, e-mails, notes) ;
- vérifie la complétude du dossier avec une checklist reliée aux indicateurs du Référentiel national qualité ;
- rédige les brouillons manquants : convocation, feuille d'émargement, attestation de fin de formation ;
- détecte les incohérences entre pièces (intitulé, dates, durée, participants, montants) ;
- propose un nommage et une arborescence homogènes.

Chaque pièce est rattachée à son texte (Code du travail, art. L6316-1, L6352-3, L6353-1, L6353-2, L6353-8 ; décret n° 2019-564 du 6 juin 2019).

**Installation**

- *Claude (claude.ai / app)* : Paramètres → Capacités → Compétences → importer le dossier `skills/qualiopi-dossier-session` zippé.
- *Claude Code* : copier `skills/qualiopi-dossier-session` dans `~/.claude/skills/`.

**Exemple d'usage**

> « Prépare le dossier de la session IA générative chez ACME du 12 mars, voici le devis et la liste des participants. »

**Limites** : brouillons à relire ; ne couvre pas les obligations propres aux CFA. Ne remplace ni l'auditeur ni le guide de lecture officiel du RNQ. Vérifiez sur Légifrance que les textes cités sont à jour.

**Contribuer** : issues et pull requests bienvenues, notamment pour ajouter des modèles (programme, convention, questionnaires) ou adapter la compétence aux CFA.

Auteur : Frédéric Lefret — CERF-FORMATION / IT-A Agency.

## English

A Claude skill for French training organizations. It assembles, checks and files the **evidence pack for a training session** required by the Qualiopi quality audit (France's mandatory certification for publicly funded training) and by funders.

It gathers session data from your documents, checks completeness against the national quality framework indicators, drafts missing documents (invitation, attendance sheet, completion certificate), flags inconsistencies across documents, and proposes consistent file naming. Every document is tied to the French legal text it relies on.

Install by uploading the zipped `skills/qualiopi-dossier-session` folder in Claude's Skills settings, or by copying it to `~/.claude/skills/` for Claude Code. The skill works in French, as the documents it produces are French legal documents.

## Licence

MIT — voir [LICENSE](LICENSE).
