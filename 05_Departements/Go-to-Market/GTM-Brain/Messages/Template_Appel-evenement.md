---
type: 'template'
canal: 'appel'
etape: 'E4'
icp: '[[ICP_Tier-1_Evenements-50-1000]]'
douleur: '[[Douleur_Images-trop-tard]]'
signal: '[[Signal_Edition-datee]]'
statut: 'en-test'
version: 'V1'
utilise_dans: []
hub: '[[Templates]]'
source: '05_Departements/Go-to-Market/Messages/Premiers-messages_2026-12-22.md'
maj: '2026-12-22'
---

# Appel · événement daté

## Le message

```
Bonjour {{prenom}}, Julien Percheron, de l'agence Marimba. Je vous ai écrit mardi au sujet de {{evenement}}.

Je vous appelle pour une question : pendant vos deux jours, qui s'occupe de sortir les photos et les vidéos au fil de l'eau ?

(écouter)

En novembre, nous avons fait ce travail pour le Forum de Paris sur la Paix avec une rédaction de 30 personnes. Je peux vous montrer l'organisation en 20 minutes, en visio. Mardi ou jeudi prochain ?
```

## Pourquoi il est testé

Recommandation : l'appel est l'étape qui obtient le rendez-vous, parce qu'un directeur de la communication reçoit des dizaines de messages d'agences et très peu d'appels d'un fondateur qui cite son événement.

## Les variantes

V1 seulement. La V2 s'écrira après les 25 premiers envois.

## Les réponses reçues et quoi répondre

### Messagerie
Laisser 15 secondes : prénom, Marimba, "au sujet de la couverture de {{evenement}}", rappeler deux jours plus tard.

### "Rappelez-moi après l'événement"
Noter la date, envoyer le film du Forum par email le jour même.

## Historique

Aucune vague lancée.

## Liens

<!-- gtm:liens -->
- **Campagnes** : [[Evenements-internationaux-2027]]
- **Douleurs** : [[Douleur_Images-trop-tard]]
- **ICP (tiers)** : [[ICP_Tier-1_Evenements-50-1000]]
- **Signaux** : [[Signal_Edition-datee]]
- **Templates** : [[Template_Email-evenement]]
<!-- gtm:liens-fin -->
