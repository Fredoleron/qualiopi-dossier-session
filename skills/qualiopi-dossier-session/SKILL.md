---
name: qualiopi-dossier-session
description: Constitue le dossier de preuves complet d'une session de formation (devis, convention, programme, convocation, émargement, évaluations, attestation) pour un organisme de formation français certifié ou en voie de certification Qualiopi. Utiliser dès qu'une session est vendue, planifiée ou terminée, ou qu'on parle de convention, convocation, feuille d'émargement, attestation de fin de formation ou dossier OPCO.
---

# Dossier de preuves d'une session de formation (Qualiopi)

Cette compétence aide un organisme de formation (OF) français à réunir, pour **une session donnée**, toutes les pièces qu'un auditeur Qualiopi ou un financeur (OPCO, France Travail, Région) peut demander, puis à les nommer et les ranger de façon homogène.

Elle ne remplace ni l'auditeur, ni le guide de lecture officiel du Référentiel national qualité (RNQ). Elle produit des **brouillons à relire** par une personne de l'organisme.

## Cadre juridique de référence

Chaque pièce produite doit pouvoir être rattachée à un texte. Les références à citer sont :

- **Obligation de certification** pour bénéficier de fonds publics ou mutualisés : Code du travail, art. L6316-1.
- **Référentiel national qualité** (7 critères, 32 indicateurs) : décret n° 2019-564 du 6 juin 2019, codifié aux art. R6316-1 et suivants du Code du travail.
- **Modalités d'audit** : arrêté du 6 juin 2019 relatif aux modalités d'audit associées au référentiel national qualité (dans sa version en vigueur).
- **Convention de formation** entre l'acheteur et l'OF : Code du travail, art. L6353-1 et L6353-2.
- **Attestation de fin de formation** (objectifs, nature, durée de l'action, résultats de l'évaluation des acquis) : Code du travail, art. L6353-1, alinéa 2.
- **Information du stagiaire avant l'inscription** (programme, formateurs, horaires, modalités d'évaluation, contact, règlement intérieur) : Code du travail, art. L6353-8.
- **Règlement intérieur** de l'OF : Code du travail, art. L6352-3 et suivants.

Avant de livrer, rappeler à l'utilisateur de vérifier que ces textes n'ont pas été modifiés depuis la date de rédaction de la compétence (consulter Légifrance).

## Étape 1 — Recueillir les informations de la session

Demander, ou extraire des documents fournis (devis, e-mails, notes de cadrage) :

1. Organisme de formation : raison sociale, adresse, numéro de déclaration d'activité, SIRET, contact.
2. Client / commanditaire : raison sociale, interlocuteur, adresse.
3. Intitulé de la formation, objectifs opérationnels et évaluables, programme.
4. Dates, horaires, lieu (ou modalité à distance), durée totale en heures.
5. Liste des participants (nom, prénom, fonction) et besoins d'adaptation éventuels, y compris liés à un handicap.
6. Formateur(s) intervenant(s).
7. Tarif et financeur (OPCO, entreprise, autre).
8. Modalités d'évaluation des acquis prévues.

Ne jamais inventer une donnée manquante : la signaler par `[À COMPLÉTER : …]` dans le document.

## Étape 2 — Vérifier la complétude avec la checklist

Utiliser `templates/checklist-session.md`. Pour chaque pièce, indiquer : présente / à produire / non applicable (avec la raison).

| Moment | Pièce | Indicateurs RNQ concernés |
|---|---|---|
| Avant | Analyse du besoin (fiche de cadrage) | 4 |
| Avant | Programme avec objectifs, prérequis, durée, modalités, évaluation, accessibilité | 1, 5, 6 |
| Avant | Devis ou proposition | — |
| Avant | Convention de formation signée (art. L6353-1 et L6353-2) | 9 |
| Avant | Convocation des participants (dates, lieu, horaires, contact, règlement intérieur) | 9 |
| Avant | Positionnement à l'entrée si prévu | 8 |
| Pendant | Feuilles d'émargement par demi-journée, signées par participants et formateur | 11 (preuve de réalisation), exigence des financeurs |
| Pendant | Supports pédagogiques remis | 19 |
| Après | Évaluation des acquis (quiz, mise en situation, grille) | 11 |
| Après | Questionnaire de satisfaction à chaud | 30 |
| Après | Attestation de fin de formation par participant (art. L6353-1 al. 2) | 11 |
| Après | Facture | — |
| Après | Questionnaire à froid si prévu | 30 |
| Après | Traitement des réclamations ou aléas éventuels | 31, 32 |

Les numéros d'indicateurs renvoient au RNQ. Leur interprétation exacte relève du guide de lecture officiel du ministère du Travail ; signaler à l'utilisateur toute pièce dont le rattachement est incertain plutôt que de l'affirmer.

## Étape 3 — Produire les brouillons manquants

Partir des modèles du dossier `templates/` :

- `convocation.md`
- `emargement.md`
- `attestation-fin-formation.md`

Règles de rédaction :

- Reprendre **mot pour mot** l'intitulé, les objectifs et la durée du programme : un écart entre programme, convention, convocation et attestation est l'une des non-conformités les plus fréquentes.
- L'attestation mentionne les résultats de l'évaluation des acquis **réellement obtenus**. Si les résultats ne sont pas fournis, laisser le champ à compléter.
- Ne pas mentionner « certifiant » ni un code RNCP/RS si la formation n'est pas inscrite à un répertoire.
- Aucune signature, aucun cachet ne doit être simulé.

## Étape 4 — Contrôler la cohérence

Avant de livrer, comparer toutes les pièces entre elles :

- intitulé, dates, horaires, durée totale, lieu ;
- liste des participants (orthographe des noms identique partout) ;
- nombre de demi-journées d'émargement = durée de la session ;
- montant du devis = montant de la convention = montant de la facture.

Lister chaque incohérence trouvée avec la pièce et le passage concernés.

## Étape 5 — Nommer et ranger

Convention de nommage proposée (à adapter à l'organisme) :

```
AAAA-MM-JJ_CLIENT_INTITULE-COURT_TYPE-PIECE.ext
```

Exemple : `2026-03-12_ACME_IA-GENERATIVE_Attestation-Dupont.pdf`

Arborescence proposée :

```
Sessions/
└── 2026-03-12_ACME_IA-GENERATIVE/
    ├── 01_Avant/
    ├── 02_Pendant/
    └── 03_Apres/
```

## Livrable attendu

1. Le tableau de complétude (étape 2).
2. Les brouillons des pièces manquantes (étape 3).
3. La liste des incohérences (étape 4), ou la mention « aucune incohérence détectée ».
4. La liste des informations restant à compléter.

## Limites

- La compétence ne vérifie pas la validité d'une signature ni l'authenticité d'un document.
- Elle ne couvre pas les obligations propres aux CFA (indicateurs 13 à 15, 20, 26, 28, 29) ni à la VAE ou au bilan de compétences.
- Les données personnelles des participants sont traitées selon le RGPD (règlement (UE) 2016/679) : ne conserver dans le dossier que ce qui est nécessaire à la preuve de la formation.
