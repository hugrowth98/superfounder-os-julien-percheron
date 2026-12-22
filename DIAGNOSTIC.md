---
type: livrable
status: draft
date: 2026-12-22
maj: 2026-12-22
tags: [diagnostic]
---

# Diagnostic : Marimba vue de l'extérieur

Julien, voici ce que j'ai lu, ce que j'en pense, et par où je commencerais. Tout vient de sources publiques : marimba.fr, votre profil et vos posts LinkedIn de septembre à décembre 2026.

## Ce que j'ai compris de Marimba

- Une agence créative parisienne de neuf personnes, fondée par trois anciens journalistes : stratégie de marque, films et contenus, social media.
- Vos clients ont un sujet difficile à expliquer : Sanofi, Sofinnova Partners, Orange sur la norme ISO 14001, le Forum de Paris sur la Paix.
- Vous produisez en hybride, et vous le dites : le teaser du Forum diffusé sur CNN contient deux plans générés.
- Vous écrivez vos propres outils, comme le logiciel d'ingest qui a envoyé 30 000 photos sur le Drive en deux jours.

## Ce qui est solide

1. Une preuve récente et chiffrée. Forum de Paris sur la Paix, 9e édition : 3500 participants, 98 pays, 30 talents, 30 897 photos, 12 heures de vidéo en 2 jours (post de la page Marimba du 13 novembre 2026). Peu d'agences de cette taille peuvent citer ça.
2. Une origine qui se vérifie. "Nous ne venons pas du marketing. Nous venons de l'éditorial." Votre parcours (CELSA, France 5, LCP, TF1) le confirme, et vos références sont celles d'une équipe qui sait lire un sujet technique.
3. Une position sur l'IA qui tient en une phrase et que vos films illustrent : "garder la main, et le cerveau, sur les idées" (post du 18 novembre 2026).

## Les trous que je vois

1. Les fiches projet ne donnent presque aucun résultat. Sur les onze que j'ai lues en entier, une seule a un chiffre d'audience (Valhor, plus de 5 millions de vues). Au passage, deux fiches ont gardé une adresse de modèle : Monin est à `/projects/un-super-projet-avec-un-long-titre` et la série Orange à `/projects/evolve-and-egg`.
2. Vos deux meilleures preuves ne sont pas des offres. Le site affiche trois métiers. La couverture d'événement en rédaction et la production hybride n'y ont ni nom ni page, alors que votre titre LinkedIn dit "AI Creative Lead". Et le positionnement change selon l'endroit : "change-making brands", "innovative brands", "complex and technical issues".
3. Vos posts ne vendent pas. Sept posts en trois mois, cinq sur l'IA, aucun cas client avec son résultat, aucun appel à vous écrire. Le bilan chiffré du Forum publié par la page Marimba fait 41 réactions, vos posts entre 5 et 25.

## Par quoi je commencerais

La campagne 1 du GTM Brain, en cinq lignes :

1. Cible : la direction de la communication de 40 à 60 événements internationaux tenus en France en 2027 (forums, sommets, salons).
2. Signal : la date de la prochaine édition, lue sur le site de l'organisateur.
3. Message : "pendant vos deux jours, qui sort les images au fil de l'eau ?", avec les chiffres du Forum.
4. Séquence : invitation LinkedIn, message, email à J+3, appel à J+5. Vous appelez vous-même.
5. Volume : 25 contacts par semaine, tenable à côté de la production.

Le premier post à écrire : "30 897 photos en deux jours. Voici qui faisait quoi." Les coulisses de la rédaction du Forum, poste par poste. Il sert de preuve aux messages de la campagne (`05_Departements/Marketing/Content-Brain/04_Idees/Idee_Redaction-ephemere-forum.md`).

Un choix à confirmer : j'ai placé les institutions et organisateurs d'événements en Tier 1, devant les groupes de santé. Si vos plus gros contrats viennent des groupes, inversez les deux.

## Ce que cet OS a peut-être de plus que votre système

Je ne sais pas ce que contient le vôtre. Voici ce que contient celui-ci, à comparer :

1. Un GTM Brain relié aux campagnes. Chaque campagne pointe vers son tier d'ICP, son signal, sa douleur et ses templates, et chaque lancement est une fiche `Vague_` dont les chiffres vivent dans le frontmatter. Le script `gtm_brain.py` en tire le classement des templates et le tableau de bord, et écrit les rétroliens de chaque fiche.
2. Un Content Brain où une idée de post cite les fiches dont elle part. Vos sept posts y sont en sources, découpés en 15 fiches (enseignements, méthodes, preuves, histoires) rangées sous trois piliers. `reconstruire.py` refait les pages de piliers à partir du frontmatter.
3. Un passage hebdomadaire. `/gtm-gardener` relève les outils branchés chaque lundi, met à jour les vagues et dépose ses propositions dans `Resultats/A-valider.md`. Rien ne change dans l'ICP, l'offre ou le positionnement sans votre accord.

## Où tout est rangé

- La stratégie go-to-market : [GTM-Brain.md](05_Departements/Go-to-Market/GTM-Brain/GTM-Brain.md)
- La campagne 1 : [Evenements-internationaux-2027.md](05_Departements/Go-to-Market/GTM-Brain/Campagnes/Evenements-internationaux-2027/Evenements-internationaux-2027.md)
- Les trois premiers messages : [Premiers-messages_2026-12-22.md](05_Departements/Go-to-Market/Messages/Premiers-messages_2026-12-22.md)
- Le contenu : [Content-Brain.md](05_Departements/Marketing/Content-Brain/Content-Brain.md) et [Strategie-contenu.md](05_Departements/Marketing/Content-Brain/01_Strategie/Strategie-contenu.md)
- Votre second cerveau : `01_About-Me/` et `02_Contexte/`

Chaque ligne marquée `[à valider]` attend une réponse que vous seul avez : prix, objectifs, outils en place. Tapez `Installe mon second cerveau` et Claude vous les posera une par une.
