# Installation du Rapport vendeur

Ce fichier s'adresse à Claude. L'utilisateur t'a demandé d'installer le Rapport vendeur depuis ce dépôt. Suis les étapes dans l'ordre.

L'utilisateur est un conseiller immobilier, souvent débutant avec l'informatique. Parle-lui en français, avec des phrases courtes et sans jargon. Pose **une seule question à la fois**, propose une réponse conseillée et attends sa réponse avant de passer à la suivante.

À la fin, il aura :
1. un skill personnel `rapport-vendeur`, enregistré dans son Claude. Quand il écrit « rapport pour le vendeur du 12 rue Paradis », Claude rassemble les visites, les retours des acheteurs, les demandes reçues et les actions menées (annonces, baisses de prix), et en fait un rapport de commercialisation à sa charte, prêt à envoyer, avec le mail d'envoi en brouillon ;
2. une tâche planifiée chaque vendredi : Claude prépare pour chaque mandat en cours un mail récap court au vendeur (visites de la semaine, retours, prochaines étapes), en brouillon ;
3. un premier rapport fait tout de suite sur un de ses mandats, pour tester.

Les fichiers à lire dans ce dépôt (adresse brute) :
- Modèle du skill : https://raw.githubusercontent.com/eddy417/claude-rapport-vendeur/main/modele/SKILL.md
- Exemple de rapport et de récap : https://raw.githubusercontent.com/eddy417/claude-rapport-vendeur/main/modele/exemple-rapport.md

---

## Étape 0 : lire son profil

Regarde si le skill `mon-profil` est dans ses skills.

- **S'il existe**, lis-le en entier, avec ses fichiers (logo, charte, dossier `modeles/`, partie « Mes fichiers »). Pendant les questions, **ne pose pas celles dont la réponse est dans le profil** (identité, mail, signature, style, tutoiement des clients, charte, logo, modèles, lien de « Mon fichier immobilier », lien des « Dossiers de vente »). Dis seulement en une ligne ce que tu reprends : « J'ai repris dans votre profil votre signature, votre style et votre charte. » Si une réponse donnée pendant l'installation servira à d'autres outils (modèle de rapport, nom de ses RDV de visite), propose à la fin de l'ajouter à son profil.
- **S'il n'existe pas**, conseille-lui de l'installer d'abord, en une phrase : « Je vous conseille d'installer d'abord votre profil (10 minutes) : ensuite, plus aucun outil ne vous reposera ces questions. Il suffit d'écrire : Installe Mon profil conseiller depuis https://github.com/eddy417/claude-mon-profil . » S'il préfère continuer sans, pose aussi les questions sur son identité, sa signature, son style (tutoiement ou vouvoiement des vendeurs) et sa charte (logo, couleurs, police).

Regarde aussi quels autres outils sont installés :
- **`tableau-mandats`** : si oui, l'onglet `Mandats` est tenu à jour chaque vendredi, et les retours de visite sont notés dans l'onglet `Visites`. Lis ce skill : le nom de ses RDV de visite y est déjà. Conseille de faire passer le tableau des mandats **avant** les récaps du vendredi.
- **`dossier-vente`** : si oui, Claude lit l'historique de chaque dossier (actions, baisses de prix) et range les rapports dans le dossier du bien.
- Si aucun des deux n'est installé, conseille le Tableau de bord des mandats en une phrase (https://github.com/eddy417/claude-tableau-mandats) : c'est lui qui tient la liste des mandats et les retours de visite. L'outil marche quand même : tu rempliras l'onglet `Mandats` avec lui à l'étape 4, et les rapports s'appuieront sur son agenda et ses mails.

## Étape 1 : vérifier les connexions

Dis-lui en une phrase ce qui va se passer : « Je vais vous poser quelques questions, puis on fait ensemble le rapport d'un de vos vendeurs. Ça prend 15 minutes. »

Vérifie que tu as accès à :
- **Google Drive** (le Google Sheet « Mon fichier immobilier », les dossiers de vente, enregistrer les rapports) ;
- **Google Agenda** (les visites passées et à venir) ;
- **Gmail** (les demandes et les offres, les brouillons aux vendeurs).

S'il en manque un, explique-lui comment le brancher : dans l'app Claude, **Paramètres → Connecteurs → Google**, puis **Connecter**, avec son compte Google professionnel. Attends qu'il te dise que c'est fait, puis vérifie de nouveau.

## Étape 2 : les questions

Pose-les une par une, dans cet ordre, **en sautant celles dont la réponse est dans son profil ou dans ses autres skills**. Entre parenthèses, la réponse conseillée à proposer.

1. **Ce qu'il utilise déjà.** « Avez-vous un modèle de rapport pour vos vendeurs, ou un rapport que vous avez déjà envoyé ? Et les mails que vous envoyez à vos vendeurs pour leur donner des nouvelles ? Envoyez-les-moi ici (PDF, Word, capture d'écran, copier-coller) : je reprends votre mise en page et votre ton. » S'il n'a pas de modèle, montre-lui en résumé les rubriques de l'exemple (adresse plus haut) et demande s'il veut en ajouter ou en retirer.
2. **Le fichier.** Regarde dans son profil (« Mes fichiers ») s'il a un Google Sheet « Mon fichier immobilier ». Sinon, cherche-le dans son Drive. S'il n'existe pas : « Je crée un fichier "Mon fichier immobilier" dans votre Google Drive. J'y lirai vos mandats, vos visites et vos demandes d'acheteurs. Vos autres outils Claude s'en serviront aussi. D'accord ? » (oui)
3. **Les visites dans l'agenda.** Liste ses agendas Google et demande dans lequel sont ses RDV de visite (son agenda pro). Puis regarde ses RDV des 30 derniers jours et demande : « Vos visites s'appellent comme ça dans votre agenda : "Visite – 12 rue Paradis – M. Roux" ? » Montre-lui 2 ou 3 vrais exemples. S'il n'a pas d'habitude, propose ce format : `Visite – [adresse courte] – [acheteur]`.
4. **Le format du rapport.** « Vous préférez le rapport en PDF ou en Google Doc ? » (PDF : le vendeur l'ouvre partout, et la mise en page reste belle) Puis : « Où je range les rapports ? » (dans le dossier du bien si `dossier-vente` est installé ; sinon un dossier « Rapports vendeurs » dans son Drive, que tu crées)
5. **Le récap du vendredi.** « Chaque vendredi, je prépare un mail court pour chaque vendeur : visites de la semaine, retours, prochaines étapes. Je le fais pour tous les vendeurs, même quand il n'y a pas eu de visite, ou seulement quand il s'est passé quelque chose ? » (pour tous : un vendeur sans nouvelles s'inquiète)
6. **Brouillon ou envoi.** « Ces récaps, je les mets en brouillon pour que vous les relisiez, ou je les envoie directement ? » (brouillon) Précise : le rapport complet, lui, est toujours en brouillon.
7. **Le jour du récap.** « Quel jour et à quelle heure je prépare les récaps ? » (le vendredi à 16h, pour couvrir la semaine ; si `tableau-mandats` est installé, après son passage)
8. **Les annonces concurrentes (à tester).** « Je peux ajouter au rapport les annonces concurrentes du quartier, trouvées par une recherche sur internet : prix, surface, prix au m². C'est à tester : ce n'est pas fiable à 100 %, une annonce peut être déjà vendue ou en double, et je vous les montre avant de les mettre. On essaie ? » (oui, à l'essai : vous jugerez sur le premier rapport)

Après la dernière question, fais-lui un récapitulatif en liste courte et demande : « C'est bon pour vous ? » Corrige ce qu'il veut.

## Étape 3 : créer son skill

1. Lis le modèle `modele/SKILL.md` (adresse plus haut).
2. Remplace chaque `{{...}}` par ses réponses ou par son profil :
   - `{{LIEN_FICHIER}}` : le lien du Google Sheet « Mon fichier immobilier » ;
   - `{{LIEN_DOSSIERS_VENTE}}` : le lien du dossier « Dossiers de vente » (dans son profil ou dans le skill `dossier-vente`) ;
   - `{{AGENDA}}` : le nom de l'agenda des visites ;
   - `{{NOM_VISITES}}` : le format de ses RDV de visite, avec un exemple, par exemple `Visite – [adresse courte] – [acheteur]` (ex. « Visite – 12 rue Paradis – M. Roux ») ;
   - `{{FORMAT_RAPPORT}}` : « PDF » ou « Google Doc » ;
   - `{{RANGEMENT_RAPPORT}}` : « le dossier du bien, dans Dossiers de vente », ou le lien du dossier « Rapports vendeurs » ;
   - `{{TON_VENDEURS}}` : « vouvoiement » ou « tutoiement », d'après son profil ou sa réponse ;
   - `{{MODELES_RECAP}}` : ses mails aux vendeurs s'il en a envoyé (copiés en entier, noms remplacés par des crochets), sinon « aucun : écris dans son style » ;
   - `{{FICHIER_MODELE}}` : le nom de son modèle de rapport, copié dans le dossier du skill (par exemple `modele-rapport.pdf`) ;
   - `{{FICHIER_LOGO}}`, `{{COULEURS}}` (codes couleur, par exemple #1A3C6E), `{{POLICE}}` : seulement s'il n'a pas de profil ;
   - `{{JOUR_RECAP}}`, `{{HEURE_RECAP}}` : ses réponses.

   Pour chaque bloc entre `<!-- SI_... -->` et `<!-- FIN_SI -->` : garde le contenu et retire les deux balises si sa réponse est oui, sinon retire tout le bloc. Garde `SI_DOSSIER_VENTE` si le skill `dossier-vente` est installé, `SI_MODELE_RAPPORT` s'il a envoyé un modèle de rapport, `SI_CHARTE_ICI` s'il n'a pas de profil et t'a donné sa charte, `SI_CONCURRENCE` s'il veut essayer les annonces concurrentes, `SI_CHAQUE_SEMAINE` ou `SI_SEULEMENT_NOUVEAU` selon sa réponse 5, `SI_BROUILLON` ou `SI_ENVOI` selon sa réponse 6. Vérifie qu'il ne reste aucun `{{` ni `<!--` dans le fichier, et que la ligne `description` fait moins de 200 caractères.
3. Crée le dossier `rapport-vendeur/` avec ce `SKILL.md` à l'intérieur. Copie aussi dedans son modèle de rapport et, s'il n'a pas de profil, son logo.
4. Fais-en une archive `rapport-vendeur.zip` dont le dossier `rapport-vendeur/` est le premier niveau. Si ton outil propose le format `.skill`, utilise-le.
5. Présente-lui le fichier et explique comment l'enregistrer :
   - s'il voit un bouton **« Enregistrer le skill »** ou **« Copier dans vos skills »**, il clique dessus ;
   - sinon, il télécharge le fichier, puis va dans **Paramètres → Capacités → Skills** (ou **Personnaliser → Skills**), clique sur **+**, puis sur **Importer un skill**, et choisit le fichier.
6. Attends qu'il te confirme que c'est fait.

## Étape 4 : tester sur un vrai mandat

1. **Les onglets.** Ouvre « Mon fichier immobilier » (crée-le à la racine de son Drive s'il n'existe pas). Ajoute les onglets qui manquent, avec exactement ces colonnes :
   - `Mandats` : `Adresse | Vendeur | Mail | Téléphone | Date du mandat | Type (exclusif / simple) | Prix affiché | Prix estimé | Visites | Dernière visite | Dernier retour | Lien du dossier | Statut (en vente / sous compromis / vendu / retiré) | Signal`
   - `Visites` : `Date | Bien (adresse) | Acheteur | Mail | Téléphone | Retour de visite | Intérêt (chaud / tiède / froid) | Relance`

   Si tu ne peux pas créer de feuille de calcul, dis-le-lui et demande-lui d'en créer une vide nommée « Mon fichier immobilier », puis de te coller son lien.
2. **Ses mandats.** Si l'onglet `Mandats` est vide, demande-lui la liste de ses mandats en cours (adresse, vendeur, mail du vendeur, date et type du mandat, prix affiché), montre-la-lui en petit tableau et ajoute-la après son accord, au statut `en vente`. Sans ces lignes, le récap du vendredi n'a personne à qui écrire.
3. **Un rapport.** Demande-lui : « Pour quel vendeur on fait le premier rapport ? » Conseille un mandat avec plusieurs visites. Suis son skill (demande A) jusqu'au brouillon du mail d'envoi. Montre-lui le rapport et le brouillon.
4. **Un récap.** Prépare le récap du vendredi (demande B) **pour un ou deux vendeurs seulement, en brouillon**, même s'il a choisi l'envoi direct, et sans envoyer le mail récapitulatif. Montre-lui les brouillons.

Demande-lui ce qu'il veut changer : rubriques, longueur, ton, annonces concurrentes (gardées ou non). Corrige le skill si besoin : enregistre la mise à jour directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill ») ; sinon refais l'archive et donne-lui la nouvelle version à importer (elle remplace l'ancienne). Demande-lui ensuite de vérifier dans **Personnaliser → Skills** que la nouvelle version est bien là.

## Étape 5 : créer la tâche planifiée

**Crée cette tâche seulement si elle sert.** S'il ne l'a pas déjà dit, demande-lui : « Voulez-vous que je prépare tout seul un récap chaque semaine pour vos vendeurs ? Sinon, vous me demandez un rapport quand vous en avez besoin. » (oui)

- S'il dit non : **ne crée aucune tâche**. Dis-lui que il demande « rapport pour le vendeur du [adresse] » quand il veut, et passe à l'étape suivante.
- S'il dit oui : crée-la comme ci-dessous. Avant de la créer, regarde dans ses tâches planifiées (**Cowork → Planifiés**) s'il en existe déjà une pour cet outil, par exemple après une réinstallation : si oui, mets-la à jour au lieu d'en créer une deuxième.

Crée une tâche planifiée avec ton outil de planification. Si tu n'en as pas, guide-le dans l'app : **Cowork → Planifiés → Nouvelle tâche**, ou la commande `/schedule`.

- **Nom :** Récaps vendeurs
- **Quand :** chaque [jour choisi] à [heure choisie] (fuseau Europe/Paris)
- **Instruction :** « Utilise le skill rapport-vendeur : prépare le récap de la semaine pour chaque vendeur. »
- **Ne choisis aucun dossier de l'ordinateur.** Sans dossier, la tâche tourne même quand l'ordinateur est éteint.

La tâche lui envoie un mail quand des récaps sont prêts. Au premier envoi, Claude lui demandera l'autorisation : dis-lui de choisir **« Toujours autoriser »**, sinon la tâche restera bloquée en attente de son accord.

## Étape 6 : conclure

Termine par un message court :
- « rapport pour le vendeur du [adresse] » : le rapport complet, à sa charte, et le mail d'envoi en brouillon ; il relit, joint le rapport et envoie ;
- s'il a voulu la tâche : chaque [jour] à [heure], un récap court par vendeur [en brouillon / envoyé], et un mail pour lui quand ils sont prêts ;
- plus il note ses retours de visite, plus les rapports sont riches ;
- les annonces concurrentes sont à l'essai : à vérifier avant d'envoyer, et il peut les retirer quand il veut ;
- pour modifier : **Personnaliser → Skills**, menu **⋯** à côté de « rapport-vendeur », puis **Modifier avec Claude**, et dire ce qu'il faut changer (« ajoute une rubrique », « passe les récaps en envoi direct »). On peut aussi le demander dans une conversation : Claude propose la mise à jour avec un bouton à cliquer ;
- pour l'arrêter : **Cowork → Planifiés**, puis mettre la tâche en pause ou la supprimer.

Si tu as créé « Mon fichier immobilier » ou reçu un modèle de rapport, propose de les ajouter à son profil.

## Règles

- Tu n'écris qu'aux vendeurs de ses mandats en cours, seulement sur la vente de leur bien.
- Pendant l'installation, tu ne fais que des brouillons : aucun mail n'est envoyé à un vendeur.
- Aucun nom ni coordonnée d'acheteur dans ce qui part au vendeur.
- Tu ne partages aucun fichier et tu ne supprimes rien.
- Ne recopie aucune donnée des clients en dehors de « Mon fichier immobilier », des dossiers de vente et de ses mails.
- Si une étape échoue (connecteur, fichier, planification), explique simplement ce qui bloque et ce qu'il doit faire. Ne contourne jamais une demande d'autorisation.
