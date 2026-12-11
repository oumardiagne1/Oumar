# ÉTAPE 1 - ANALYSE DU PROJET

## Compréhension du produit

VSCI est une plateforme SaaS destinée aux cabinets médicaux indépendants de Côte d’Ivoire, avec une extension future possible en Afrique francophone.

Elle doit centraliser le fonctionnement quotidien du cabinet : accueil des patients, file d’attente, dossier médical, consultations, dictée, prescriptions, examens, certificats, caisse, tiers payant et suivi administratif.

Le produit doit être conçu pour une utilisation rapide en cabinet, notamment sur tablette ou smartphone, parfois avec une connexion instable. Il doit gérer plusieurs cabinets séparés les uns des autres et protéger fortement les données médicales.

## Fonctionnalités principales du MVP

Le MVP doit couvrir :

- Création des cabinets et gestion des rôles.
- Rôle de secrétaire, infirmier(ère), médecin titulaire, collaborateur et remplaçant.
- Dossier patient adapté aux identités incertaines.
- File d’attente du jour.
- Résumé médical, allergies, constantes et historique clinique.
- Consultations, diagnostics libres et code CIM-10 facultatif.
- Dictée vocale encadrée avec validation médicale humaine.
- Ordonnances, demandes d’examens et certificats vérifiables.
- Favoris personnels de médicaments et modèles d’ordonnance.
- Facturation, encaissements, caisse journalière et tiers payant.
- Espace patient limité aux documents remis explicitement.
- Vérification documentaire par QR code.
- Export des données du cabinet et réversibilité.
- Sauvegarde automatique et fonctionnement dégradé en cas de coupure.

## Amendements P0 : avis

- U1 - Rapidité : confirmé. La durée d’utilisation doit être mesurée dès le pilote. Ce critère doit guider les écrans et les parcours.
- U2 - File d’attente : confirmé. C’est indispensable pour les cabinets ivoiriens, car beaucoup de patients arrivent sans rendez-vous.
- U3 - Rôle infirmier : confirmé. Il faut protéger les notes médicales tout en permettant la saisie des constantes et des soins.
- U4 - Caisse journalière : confirmé. Le contrôle des encaisses est une exigence économique majeure du propriétaire.
- U5 - Impression papier : confirmé. Le papier reste essentiel. Le QR code ne doit jamais bloquer la délivrance.
- U6 - Identité incertaine : confirmé. Plusieurs téléphones, dates approximatives, liens familiaux et fusion tracée sont nécessaires.
- U8 - Coupures : confirmé. Les saisies et les audios doivent être protégés localement et transmis à nouveau après reconnexion.
- C1 à C3 - Dossier médical : confirmés. Allergies, antécédents, traitements et constantes sont essentiels avant prescription.
- C4 - Demandes d’examens : confirmé. Elles sont aussi fréquentes que les ordonnances.
- C5 - Certificats et courriers : confirmé. Ils sont courants et peuvent être importants juridiquement.
- C7 - Mentions obligatoires : confirmé, mais le poids obligatoire chez les moins de 15 ans doit être validé juridiquement.
- C8 - Favoris personnels : confirmé. Il faut éviter un catalogue central tout en accélérant la saisie.
- C9 - Validation des chiffres dictés : confirmé sans réserve. Les erreurs de dose sont potentiellement dangereuses.
- C12 - Remplacement d’une ordonnance : confirmé. La traçabilité est préférable à une modification silencieuse.
- P-1 - Contenu vérifiable : confirmé. Une simple vérification du statut ne protège pas contre une modification du document.
- P-3 - Page légère : confirmé. Le scan doit fonctionner sans application, rapidement et sur une connexion 3G.
- P-4 - Produits restreints : confirmé. VSCI ne doit pas présenter ces ordonnances comme conformes avant validation juridique.
- L1 - Visibilité patient : confirmé. Seuls les documents explicitement remis doivent être visibles.
- L2 - Notifications neutres : confirmé. Les appels, SMS et WhatsApp doivent éviter toute fuite d’information médicale.
- L3 - Consentement audio : confirmé. Un enregistrement en présence du patient nécessite une trace explicite.
- L4 - Vérification des médecins : confirmé. C’est une exigence critique avant tout document muni d’un QR code.
- L5 - Responsabilité et assurance : confirmé. Les responsabilités de VSCI et du médecin doivent être définies avant le lancement.
- L6 - Réversibilité : confirmé. Le médecin doit toujours pouvoir récupérer les données de son cabinet.
- L9 - Conservation : confirmé, mais les durées légales doivent être vérifiées avant implémentation.
- E1 - Tiers payant : confirmé. Il fait partie du quotidien, sans intégration technique obligatoire au début.
- E2 - Modèle économique : confirmé. Le fondateur doit tester le prix auprès des médecins avant de coder.
- E3 - Coûts variables : confirmé. SMS, WhatsApp et transcription doivent être suivis et limités ou facturés.
- E5 - Formation et accompagnement : confirmé. L’adoption dépend beaucoup de la secrétaire et du support sur place.
- E7 - Indicateurs du pilote : confirmé. Les indicateurs doivent être définis avant le recrutement des cabinets pilotes.

## Options de vérification du QR code

### Option A - contenu visible

- Affiche les lignes de prescription, le dosage, la quantité, la durée et une identité minimale du patient.
- Avantage : le pharmacien peut rapidement comparer le papier au contenu enregistré.
- Inconvénient : davantage de données médicales sont exposées lors d’un scan.

### Option B - contenu protégé par un code

- Affiche d’abord le statut. Le contenu n’apparaît qu’après saisie du code court imprimé sur l’ordonnance.
- Avantage : une personne ayant seulement une photo du QR code ne voit pas le contenu.
- Inconvénient : saisie supplémentaire, gestion des essais abusifs et page plus complexe.

Je recommande de choisir une option à deux niveaux : commencer par l’option B pour les données les plus sensibles, mais permettre à un pharmacien vérifié de voir le contenu plus facilement dans une phase suivante. Le fondateur doit arbitrer avant le développement.

## Contraintes techniques

- Architecture multi-cabinet avec isolation obligatoire dans la base de données.
- Permissions vérifiées côté serveur, pas uniquement dans les écrans.
- Authentification forte et rôles précis.
- Stockage privé des pièces et des documents médicaux.
- Journalisation des actions sensibles.
- Sauvegarde automatique et protection des brouillons.
- Modèle de données extensible pour les futures spécialités.
- PDF reproduisant exactement les données validées.
- Aucun catalogue central obligatoire de médicaments.
- Aucun enregistrement de données réelles de patients pendant les premiers tests.
- Hébergement, transcription et messagerie à examiner du point de vue des données de santé.

## Risques importants

- Sécurité médicale : une mauvaise dose ou une ordonnance modifiée peut avoir un effet grave.
- Fraude documentaire : le QR code doit permettre une comparaison réelle du contenu.
- Utilisation trop lente : trop de champs ou trop d’étapes feraient abandonner les utilisateurs.
- Exposition des données : une notification ou une page de vérification mal conçue peut révéler une information sensible.
- Cadre juridique incomplet : plusieurs points restent soumis à validation par des professionnels du droit.
- Coûts récurrents : transcription, SMS, WhatsApp, stockage et PDF peuvent affecter fortement la rentabilité.
- Adoption : les utilisateurs peuvent préférer l’habitude du papier si l’accompagnement est insuffisant.

## Décisions nécessaires avant le développement

- Valider l’option A ou l’option B pour la page de vérification.
- Valider la conservation des audios et les durées de conservation.
- Valider le seuil d’âge pour l’obligation d’indiquer le poids.
- Valider les règles juridiques concernant les mineurs et les informations confidentielles.
- Choisir un nombre de cabinets pilotes réaliste et un périmètre tarifaire.
- Valider les données réellement nécessaires dans le dossier patient.
- Confirmer les rôles disponibles dès le MVP.

## Exigences réglementaires à faire vérifier

- Loi n° 2024-240 sur l’exercice de la médecine.
- Autorisation d’exercice privé et vérification auprès de l’Ordre.
- Assurance responsabilité civile professionnelle du médecin et de l’éditeur.
- Durées de conservation des dossiers, ordonnances, factures et audios.
- Réglementation des stupéfiants et psychotropes.
- Conditions d’hébergement et de transfert des données de santé.
- Formalités ARTCI.
- Validité juridique des ordonnances, certificats et signatures numérisées.
- Conditions applicables aux mineurs et aux représentants légaux.

## Incohérences ou exigences à préciser

- La provenance exacte du nombre « moins de 100 Ko » doit être testée sur les petits téléphones.
- La date approximative doit être comparée avec des règles fiables pour les enfants, les mineurs et les dossiers familiaux.
- La fusion de doublons est sensible : il faut définir précisément ce qui reste possible après fusion.
- La mention « empreinte d’intégrité » doit être liée à des données validées, pas seulement à un fichier PDF pouvant être converti ou photocopié.
- Le partage temporaire de documents dans l’espace patient doit rester compatible avec la règle « rien sans remise explicite du médecin ».
- Les fonctions P1 peuvent devenir P0 pour certains pilotes ; elles ne doivent pas être développées en parallèle avec le socle.

## Impact sur le MVP et découpage proposé

### Impact

Le MVP sera plus large que dans la version 1.0, car il doit inclure la caisse, le tiers payant, les constantes, les examens, les certificats, la vérification renforcée et une meilleure gestion de l’identité.

Le développement peut rester raisonnable si les modules sont construits sous forme de blocs simples. En revanche, la dictée, les PDF vérifiables, l’export, les rôles et les règles juridiques ajoutent du temps de conception et de test.

### Découpage recommandé

1. Socle : authentification, rôles, isolation des cabinets, cabinets, utilisateurs.
2. Accueil clinique : patients, file d’attente, résumé médical, constantes.
3. Consultations et documents : consultations, ordonnances, examens, certificats.
4. Finance : factures, encaissements, caisse et tiers payant.
5. Usage avancé : dictée, audio hors ligne, espace patient et QR de vérification.
6. Pilote : données fictives, formation, mesures de temps et correction.
