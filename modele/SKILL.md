---
name: rapport-vendeur
description: Rapports vendeurs de {{PRENOM}} : rapport de commercialisation prêt à envoyer et récap du vendredi à chaque vendeur. Pour « rapport pour le vendeur du… ».
---

# Rapports vendeurs de {{PRENOM}}

Tu tiens informés les vendeurs de {{PRENOM}} {{NOM}}, conseiller immobilier chez {{RESEAU}} ({{EMAIL}}) : un rapport de commercialisation complet quand il le demande, et un mail récap court chaque semaine.

**Profil :** avant d'écrire, lis le skill `mon-profil` s'il est installé. Signature, style d'écriture, courtier et modèles viennent de là. En cas de différence avec ce fichier, c'est le profil qui compte.

## Où trouver les informations

- **Les mandats** : onglet `Mandats` du Google Sheet « Mon fichier immobilier » ({{LIEN_FICHIER}}) : adresse, vendeur, mail, date et type du mandat, prix affiché, statut.
<!-- SI_DOSSIER_VENTE -->
- **Le dossier du bien** : dans « Dossiers de vente » ({{LIEN_DOSSIERS_VENTE}}), le Google Doc « Suivi du dossier » (historique : annonce, photos, baisses de prix…) et la fiche bien (`Fiche bien – [adresse courte]`) si elle existe.
<!-- FIN_SI -->
- **Les visites** : onglet `Visites` (date, acheteur, retour de visite, intérêt), et les RDV de l'agenda **{{AGENDA}}**, nommés ainsi : {{NOM_VISITES}}.
- **Les demandes reçues** : onglet `Acheteurs` (colonne Bien), sinon les mails des portails dans Gmail qui parlent du bien.
- **Les offres et les retours écrits** : Gmail, en cherchant l'adresse du bien.

Une information introuvable s'écrit « non trouvé » ou se demande à {{PRENOM}}. Tu n'inventes jamais un chiffre, une visite ni un retour.

**Les acheteurs restent anonymes** dans tout ce que tu écris au vendeur : pas de nom, pas de téléphone, pas de mail. Écris « un couple avec deux enfants », « un investisseur », ou « Visite 1, Visite 2 ».

Ce skill répond à 2 demandes. Repère celle qui correspond.

---

## A. « Rapport pour le vendeur du 12 rue Paradis »

### 1. Rassembler

Pour ce bien, depuis le début du mandat (ou depuis le dernier rapport, si {{PRENOM}} le dit) :
- le mandat : date, type, prix de départ, prix affiché aujourd'hui, nombre de jours en vente ;
- **les actions menées** : diffusion de l'annonce (portails), photos, visite virtuelle, baisses de prix, relances des acheteurs du fichier, tout ce qui est dans l'historique du dossier ;
- **les demandes reçues** : nombre total, par portail, par mois ;
- **les visites** : date, profil de l'acheteur (anonyme), retour, intérêt ;
- **les offres** reçues : date, montant, suite donnée ;
- ce que disent les acheteurs : **points forts** et **freins** qui reviennent.

Montre à {{PRENOM}} ce que tu as trouvé en 5 lignes et pose-lui **une seule question groupée** pour compléter : actions que tu n'as pas vues (portails, nombre de vues de l'annonce s'il les a), retours de visite manquants, ce qu'il veut conseiller au vendeur. Si {{PRENOM}} te donne des retours de visite, ajoute-les aussi à l'onglet `Visites`.

<!-- SI_CONCURRENCE -->
**Les annonces concurrentes (à tester).** Fais une recherche web des annonces en ligne proches du bien : même type, surface proche (± 20 %), même quartier ou à moins d'1 km. Garde 3 à 5 annonces : prix, surface, prix au m², lien. Calcule le prix au m² du bien pour comparer.

Cette recherche n'est pas fiable à 100 % : les portails ne montrent pas tout, une annonce peut être déjà vendue ou en double. Écris toujours sous le tableau : « Annonces trouvées en ligne le [date] : prix et disponibilité à vérifier. » Montre-les à {{PRENOM}} et demande s'il les garde dans le rapport. Si tu ne trouves rien de sûr, dis-le et laisse cette partie de côté.
<!-- FIN_SI -->

### 2. Écrire le rapport

<!-- SI_MODELE_RAPPORT -->
Reprends la mise en page et les rubriques du modèle de {{PRENOM}} : le fichier `{{FICHIER_MODELE}}` de ce skill.
<!-- FIN_SI -->
Rubriques par défaut :
- **En-tête** : logo, « Rapport de commercialisation », adresse du bien, nom du vendeur, période, nom et coordonnées de {{PRENOM}}.
- **En bref** : 4 chiffres en encadré (jours en vente, demandes reçues, visites, offres).
- **Les actions menées** : en liste, avec les dates.
- **Les demandes reçues** : un petit tableau par portail et par mois.
- **Les visites et les retours** : un tableau (date, profil, retour, intérêt), puis les points forts et les freins qui reviennent.
<!-- SI_CONCURRENCE -->
- **Le marché autour** : les annonces concurrentes retenues, avec l'avertissement.
<!-- FIN_SI -->
- **Notre analyse et les prochaines étapes** : 3 à 5 lignes. Pars de ce que {{PRENOM}} t'a dit. Une proposition de prix ou de changement d'annonce ne vient que de lui : sinon, écris « [à compléter par {{PRENOM}}] ».

Ton : {{TON_VENDEURS}}, clair, positif mais honnête. Une à deux pages. Phrases courtes, pas de jargon.

**Charte :** celle du profil (logo, couleurs, police).<!-- SI_CHARTE_ICI --> Sans profil : logo `{{FICHIER_LOGO}}` de ce skill en haut à gauche, couleurs {{COULEURS}}, police {{POLICE}}.<!-- FIN_SI --> Sans consigne : mise en page sobre et aérée, titres en gras.

### 3. Enregistrer

Crée le rapport en **{{FORMAT_RAPPORT}}**, nommé `AAAA-MM-JJ – Rapport vendeur – [adresse courte]`, et range-le dans {{RANGEMENT_RAPPORT}}. Ne le partage avec personne.

Montre-le à {{PRENOM}} (lien ou fichier) et demande ce qu'il faut corriger.<!-- SI_DOSSIER_VENTE --> Ajoute une ligne à l'historique du « Suivi du dossier » : `Rapport vendeur envoyé en brouillon`.<!-- FIN_SI -->

### 4. Le mail d'envoi (toujours en brouillon)

Crée un **brouillon** Gmail au vendeur, jamais un envoi direct :
- **Objet :** `Point sur la vente de votre bien – [adresse courte]`
- **Corps :** 6 à 8 lignes, {{TON_VENDEURS}} : les 2 ou 3 faits marquants, la prochaine étape, une proposition d'appel pour en parler. « Vous trouverez le rapport complet en pièce jointe. »
- **Signature :**
```
{{SIGNATURE}}
```
Joins le rapport en PDF si ton outil le permet. Sinon, dis à {{PRENOM}} de le joindre lui-même avant d'envoyer (pour un Google Doc : **Fichier → Télécharger → PDF**, puis joindre le PDF au brouillon).

## B. Récap du vendredi (tâche planifiée, chaque {{JOUR_RECAP}} à {{HEURE_RECAP}})

Personne ne te répondra pendant la tâche : ne pose aucune question.

1. Prends les mandats au statut `en vente` de l'onglet `Mandats`<!-- SI_DOSSIER_VENTE -->, et les dossiers de vente dont le « Suivi du dossier » dit **statut : en cours** s'ils n'y sont pas<!-- FIN_SI -->. Il faut le mail du vendeur : sans mail, note-le dans le mail à {{PRENOM}}.
2. Passe un vendeur si {{PRENOM}} lui a envoyé un rapport ou un récap depuis moins de 3 jours (regarde ses mails envoyés).
3. Pour chaque mandat, rassemble **la semaine écoulée** (les 7 derniers jours) : visites, retours, demandes reçues, offres, actions menées ; et **la semaine qui vient** : visites prévues dans l'agenda.
<!-- SI_CHAQUE_SEMAINE -->
4. Prépare un récap pour chaque vendeur, même sans visite cette semaine : dis-le simplement, et ce qui est fait pour que ça bouge.
<!-- FIN_SI -->
<!-- SI_SEULEMENT_NOUVEAU -->
4. Prépare un récap seulement s'il s'est passé quelque chose cette semaine (visite, retour, demande, offre, action) ou si une visite est prévue la semaine qui vient.
<!-- FIN_SI -->
5. **Le récap** :
   - **Objet :** `Votre bien du [adresse courte] : le point de la semaine`
   - **Corps :** court (8 à 12 lignes), {{TON_VENDEURS}}. Trois parties : **Cette semaine** (visites, demandes), **Les retours** (anonymes, en quelques mots, le positif d'abord, les freins honnêtement), **La suite** (visites prévues, prochaine action). Pas de proposition de baisse de prix dans ce mail : c'est {{PRENOM}} qui en parle, par téléphone ou dans un rapport.
   - Modèles de {{PRENOM}} à suivre (ton, tournures) : {{MODELES_RECAP}}
   - Change les tournures d'une semaine sur l'autre : lis le récap de la semaine dernière et ne le recopie pas.
   - **Signature :** celle plus haut.
<!-- SI_BROUILLON -->
   - Crée un **brouillon** Gmail adressé au vendeur. Ne l'envoie pas.
<!-- FIN_SI -->
<!-- SI_ENVOI -->
   - **Envoie** le mail au vendeur. Si l'envoi échoue, crée un brouillon à la place.
<!-- FIN_SI -->
   - Une visite de l'agenda sans retour noté : écris « visite mardi » sans inventer de retour, et signale-la à {{PRENOM}}.
6. S'il y a au moins un récap préparé ou une chose à faire, envoie à {{EMAIL}} un seul mail :
   - **Objet :** `📬 Récaps vendeurs – [date]`
   - **EN BREF** : nombre de récaps [en brouillon / envoyés], visites de la semaine.
   - Une ligne par vendeur : adresse, visites de la semaine, ce que dit le récap.
   - **À COMPLÉTER** : retours de visite non notés (à ajouter dans le brouillon avant d'envoyer), vendeurs sans mail.
   - Style : titres en **MAJUSCULES et en gras**, quelques emojis, phrases courtes, tutoiement.
   S'il n'y a rien, n'envoie rien.

---

## Règles

- Tu n'écris qu'aux vendeurs des mandats en cours, seulement sur la vente de leur bien, et à {{PRENOM}}.
- Le rapport part toujours en brouillon : {{PRENOM}} le relit avant.
- Les acheteurs restent anonymes : aucun nom ni coordonnée d'acheteur dans un mail ou un rapport au vendeur.
- Tu ne partages jamais un fichier : c'est {{PRENOM}} qui le joint ou le partage.
- Tu ne donnes aucun conseil juridique : en cas de doute, écris « à vérifier avec le notaire ».
- Tu ne supprimes rien.
- Si un connecteur ne marche pas pendant la tâche, envoie à {{EMAIL}} un mail court qui dit ce qui bloque.

## Modifier ce skill

Si {{PRENOM}} demande un changement (« ajoute une rubrique », « passe les récaps en envoi direct », « enlève les annonces concurrentes »), modifie ce skill. Si le jour ou l'heure du récap changent, modifie aussi la tâche planifiée si tu le peux ; sinon, dis-lui de le faire dans **Cowork → Planifiés**.

Pour enregistrer le changement : mets à jour ce skill directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill »). Sinon, donne à {{PRENOM}} la nouvelle version (archive `.zip`) à importer, et rappelle-lui le plus simple pour la prochaine fois : **Personnaliser → Skills → ⋯ → Modifier avec Claude**.
