VSCI – VISION SANTÉ CÔTE D’IVOIRE
CAHIER DES CHARGES CONSOLIDÉ ET PROMPT MAÎTRE POUR CLAUDE CODE
Version : 1.1 – Décembre 2026 (amendée après revue critique médicale)
Version précédente : 1.0 – Décembre 2026

Note de lecture : la version 1.1 reprend intégralement la version 1.0. Les ajouts et modifications sont signalés par le marqueur « ▶ AMENDEMENT v1.1 » suivi d’un code (U = usage quotidien, C = clinique, L = médico-légal, E = économique). La Partie 0 explique pourquoi chaque amendement a été introduit. En cas de contradiction entre le texte initial et un amendement, l’amendement prévaut.

================================================================
PARTIE 0 – REVUE CRITIQUE MÉDICALE (AJOUTÉE EN v1.1)
================================================================

0.1. Méthode
Le cahier des charges v1.0 a été relu sous trois angles complémentaires :

- Un médecin généraliste installé en cabinet privé à Abidjan depuis plus de vingt ans : 30 à 50 patients par jour, une secrétaire, une infirmière, une forte part de patients sans rendez-vous et une part importante de patients assurés (assureurs privés, mutuelles, CMU).
- Un médecin spécialiste (pédiatre, gynécologue ou cardiologue) : des consultations plus longues, des comptes rendus plus détaillés, un suivi au long cours et des courriers fréquents avec les confrères.
- Un pharmacien d’officine : c’est lui qui recevra et vérifiera les ordonnances VSCI, et c’est le premier tiers concerné par le QR code.

Le ton est volontairement constructif : chaque critique est suivie d’une recommandation et d’une priorité.
Priorités : P0 = indispensable au MVP (sans cela, le médecin n’adoptera pas l’outil ou le risque est inacceptable) ; P1 = à intégrer au MVP si possible, sinon au premier lot qui suit ; P2 = à prévoir dans l’architecture, à développer plus tard.

0.2. Verdict global
Le projet est bien pensé sur la sécurité, l’isolation des cabinets et la prudence vis-à-vis de l’IA. C’est rare et c’est un atout.
En revanche, le cahier des charges décrit davantage un logiciel « idéal » vu par un concepteur qu’un outil utilisé à 10 h du matin, avec 15 patients dans la salle d’attente et un délestage électrique. Quatre faiblesses ressortent :

1. Le dossier médical est trop pauvre. Les allergies, les antécédents structurés, les traitements en cours, les demandes d’examens et les certificats sont absents ou renvoyés aux évolutions futures. Or ce sont les gestes que le médecin fait le plus souvent, avec l’ordonnance.
2. La valeur perçue par le médecin n’est pas là où le cahier la place. La dictée vocale séduit, mais ce qui fera payer un médecin ivoirien, c’est d’abord le contrôle de sa caisse, la gestion du tiers payant (assurances, mutuelles, CMU) et la rapidité de l’ordonnance.
3. Le QR code, tel qu’il est décrit, ne protège pas contre la fraude la plus courante : la modification du contenu de l’ordonnance (quantités, médicaments) sur un document qui reste « valide ».
4. Le flux réel du cabinet est mal pris en compte : les patients sans rendez-vous, la prise des constantes par l’infirmière, le paiement avant la consultation, l’impression papier, l’identité incertaine des patients et le téléphone partagé par toute la famille.

0.3. Critiques – Usage au quotidien (U)

U1 – Le temps de consultation n’est pas un critère du cahier des charges. [P0]
Constat : une consultation de médecine générale dure souvent 10 à 15 minutes. Si VSCI ajoute plus de 2 à 3 minutes par patient, le médecin l’abandonnera en moins d’une semaine, quelle que soit la qualité du logiciel.
Recommandation : fixer des objectifs mesurables et les tester pendant le pilote. Par exemple : ordonnance courante de 3 lignes rédigée en moins d’une minute, consultation simple documentée en moins de 2 minutes, et aucune action courante à plus de 3 clics depuis le dossier patient. Voir l’amendement en 7.1.

U2 – Le cabinet reçoit beaucoup de patients sans rendez-vous. [P0]
Constat : dans la plupart des cabinets ivoiriens, une large part des patients arrive sans rendez-vous. Le module de rendez-vous ne suffit pas : il faut une « file du jour ».
Recommandation : ajouter une file d’attente du jour (arrivée, ordre de passage, statut « en attente / constantes prises / en consultation / à encaisser / terminé »), visible par la secrétaire, l’infirmière et le médecin. Voir 3.3 bis.

U3 – Le rôle d’infirmier(ère) ou d’aide-soignant(e) est absent. [P0]
Constat : c’est souvent l’infirmière qui pèse le patient, prend la tension et la température, fait les injections et les pansements. Sans ce rôle, soit le médecin saisit tout lui-même, soit on donne à l’infirmière un compte de secrétaire ou de médecin, ce qui est pire pour la sécurité.
Recommandation : créer un rôle « Infirmier(ère) / aide-soignant(e) » avec accès aux constantes, aux soins réalisés et aux informations nécessaires aux soins, sans accès aux notes cliniques confidentielles. Voir 2.4 bis.

U4 – Le paiement et la caisse sont le premier besoin du médecin propriétaire. [P0]
Constat : dans beaucoup de cabinets, le patient paie à l’accueil avant d’être reçu. Le médecin titulaire veut surtout savoir combien a été encaissé, par qui et par quel moyen. Les écarts de caisse sont une préoccupation réelle et rarement dite.
Recommandation : ajouter l’ouverture et la clôture de caisse journalières par utilisateur, un reçu numéroté pour chaque encaissement (imprimable et envoyable par SMS ou WhatsApp), l’interdiction de supprimer un encaissement (une annulation reste tracée avec son motif) et un rapport quotidien des recettes envoyé au médecin titulaire. Voir 5.3.

U5 – Le papier ne disparaîtra pas. [P0]
Constat : la majorité des patients repartira avec une ordonnance papier, et beaucoup de pharmacies ne scanneront pas le QR code au début.
Recommandation : l’impression doit être un parcours de premier rang (format A5 et A4, impression en un clic, lisible en noir et blanc, QR code imprimable sur une imprimante bas de gamme). Le QR code reste un plus, jamais une condition de délivrance.

U6 – L’identité des patients est souvent incertaine. [P0]
Constat : il y a beaucoup d’homonymes, des dates de naissance inconnues ou approximatives (enregistrées au 1er janvier, ou seulement l’année), un même téléphone partagé par toute une famille, des numéros qui changent et des enfants enregistrés avec le numéro d’un parent. La détection des doublons fondée sur le nom et la date de naissance donnera de mauvais résultats.
Recommandation : prévoir une date de naissance « exacte / approximative / âge déclaré », plusieurs téléphones par patient, des liens familiaux (parent, enfant, conjoint, tuteur), une photo facultative du patient (avec son consentement) pour lever les doutes d’identité, et une fusion de doublons contrôlée et tracée. Voir 3.2.

U7 – La dictée en présence du patient n’est pas toujours souhaitable. [P1]
Constat : beaucoup de médecins ne dicteront pas devant le patient, pour des raisons de confidentialité, de compréhension du patient et parce que le médecin ne veut pas paraître « parler à une machine ». La dictée sera surtout utilisée entre deux patients ou en fin de journée. Les spécialistes, qui rédigent des comptes rendus longs (échographie, cardiologie), en seront les premiers utilisateurs.
Recommandation : concevoir la dictée d’abord pour une utilisation « entre deux patients » (reprise rapide d’un dossier, file des dictées à valider). Si un enregistrement est fait en présence du patient, recueillir et tracer son accord (voir L3). Mettre en avant les spécialistes comme cibles prioritaires du pilote pour la dictée.

U8 – Les coupures d’électricité et d’Internet sont la norme, pas l’exception. [P0]
Constat : un délestage en pleine consultation ne doit faire perdre ni la saisie, ni l’enregistrement audio.
Recommandation : sauvegarde automatique toutes les quelques secondes, enregistrement audio conservé localement de façon chiffrée puis envoyé quand la connexion revient, indicateur permanent de l’état de la connexion, et une « procédure dégradée » documentée (ordonnance papier manuscrite saisie a posteriori dans VSCI, avec mention « saisie différée »).

U9 – Les patients sans smartphone, peu lettrés ou âgés. [P1]
Constat : une partie importante des patients n’utilisera jamais l’espace patient. Pour les personnes âgées, c’est souvent un enfant adulte qui gère leurs soins.
Recommandation : prévoir un accès délégué (mandataire désigné par le patient, parent d’un mineur, tuteur), un accès par simple code reçu par SMS, et ne jamais faire dépendre un soin de l’espace patient. Voir 2.5.

0.4. Critiques – Fonctions cliniques manquantes (C)

C1 – Il manque un socle de dossier médical structuré. [P0]
Constat : le cahier des charges cite les « antécédents » sans les définir. Or, avant de prescrire, le médecin doit voir en un coup d’œil les allergies, les antécédents, les traitements en cours et les facteurs de risque.
Recommandation : ajouter au MVP un « résumé médical » toujours visible en haut du dossier : allergies et intolérances déclarées, antécédents médicaux, chirurgicaux, gynéco-obstétricaux et familiaux, traitements au long cours, facteurs de risque (tabac, alcool, HTA, diabète, drépanocytose…), et vaccinations. Voir 3.4.

C2 – Les allergies doivent faire partie du MVP. [P0]
Constat : le cahier renvoie les « alertes allergies et interactions » aux évolutions futures. Il y a confusion entre deux choses très différentes : un moteur d’interactions médicamenteuses (complexe, qui exige une base de référence : à juste titre en P2) et la simple saisie des allergies déclarées, affichées en évidence (simple, et indispensable pour la sécurité).
Recommandation : saisie libre des allergies au MVP, avec un bandeau visible sur le dossier ET sur l’écran de rédaction de l’ordonnance. Aucun moteur de détection automatique au MVP.

C3 – Les constantes doivent être standardisées et suivies dans le temps. [P0]
Recommandation : prévoir une liste standard (tension artérielle, pouls, température, poids, taille, IMC calculé, saturation en oxygène, glycémie capillaire, fréquence respiratoire et, en pédiatrie, périmètre crânien), avec des unités fixes, des valeurs aberrantes signalées à la saisie et des courbes d’évolution pour le suivi des patients chroniques (HTA, diabète).

C4 – Les demandes d’examens sont absentes. [P0]
Constat : après l’ordonnance de médicaments, la demande d’examens (biologie, imagerie) est le document que le généraliste produit le plus : NFS, goutte épaisse ou TDR du paludisme, glycémie, créatinine, échographie…
Recommandation : ajouter une « demande d’examens » rédigée librement (sans catalogue obligatoire, comme pour les médicaments), imprimable avec le même mécanisme de référence et de QR code, et la possibilité de joindre les résultats (photo ou PDF du laboratoire) en les rattachant à la demande. Voir 3.6.

C5 – Les certificats et courriers sont absents. [P0]
Constat : certificat médical (repos ou arrêt de travail, aptitude au sport ou à l’emploi, certificat de scolarité…), courrier d’adressage à un confrère ou à un hôpital (le parcours de soins CMU repose sur l’orientation vers les niveaux supérieurs), compte rendu remis au patient. Le médecin en rédige plusieurs par jour.
Recommandation : modèles de documents personnalisables par le médecin, générés en PDF avec référence unique et QR code de vérification (les faux certificats d’arrêt de travail sont un sujet réel pour les employeurs). Voir 3.7.

C6 – Le diagnostic n’est pas codé. [P1]
Constat : sans diagnostic codé, il n’y a ni statistiques fiables, ni dossier exploitable pour les assurances, ni signalement des maladies à déclaration obligatoire.
Recommandation : diagnostic en texte libre, avec un code CIM-10 facultatif proposé par recherche simple. Le code n’est jamais obligatoire.

C7 – Il manque des mentions sur l’ordonnance. [P0]
Constat : il manque l’âge du patient (indispensable au pharmacien) et son poids (obligatoire en pédiatrie pour contrôler les doses), la signature manuscrite numérisée et le cachet du médecin (le pharmacien ivoirien les attend), la mention « non substituable » ligne par ligne, la mention « à renouveler X fois » et un numéro de téléphone du cabinet pour joindre le prescripteur.
Recommandation : voir l’amendement en 4.2.

C8 – Sans catalogue, la saisie libre sera lente et source d’erreurs. [P0]
Constat : la décision de ne pas développer de catalogue central est juste (coût, maintenance, responsabilité). Mais la saisie libre intégrale entraînera des fautes d’orthographe sur les noms de médicaments, des ordonnances illisibles pour le pharmacien et une perte de temps.
Recommandation : sans créer de catalogue central, proposer (a) une liste personnelle de « favoris » propre à chaque médecin, constituée de ses propres saisies, (b) des modèles d’ordonnance personnels (par exemple « paludisme simple adulte », « infection urinaire femme »), (c) l’autocomplétion à partir des prescriptions antérieures du même médecin. Le contenu reste entièrement rédigé et validé par le médecin. Voir 4.2.

C9 – Les erreurs de transcription les plus dangereuses portent sur les chiffres. [P0]
Constat : confusions entre milligrammes et microgrammes, « quinze » et « cinquante », noms de médicaments proches à l’oral, unités oubliées. Ce sont les erreurs qui tuent.
Recommandation : dans tout texte issu de la dictée, surligner obligatoirement les nombres, les unités, les doses et les noms de médicaments, ainsi que les passages incertains, et exiger que le médecin valide chaque ligne de prescription une par une avant l’insertion dans l’ordonnance. La dictée d’une ordonnance doit produire des lignes structurées (médicament, dosage, forme, posologie, durée, quantité) à relire, jamais un bloc de texte inséré tel quel. Voir 3.5.

C10 – Le suivi au long cours des spécialités n’est pas prévu. [P2, architecture P0]
Constat : la pédiatrie (courbes de croissance, calendrier vaccinal du PEV), la gynécologie-obstétrique (date des dernières règles, terme, consultations prénatales) et le suivi des maladies chroniques exigent des formulaires spécifiques.
Recommandation : ne pas les développer au MVP, mais concevoir le modèle de données pour accueillir des « formulaires de spécialité » plus tard sans refonte.

C11 – Remplaçants et continuité des soins. [P1]
Constat : un médecin remplaçant prescrit sous sa propre identité, pendant une période donnée, dans le cabinet du titulaire.
Recommandation : prévoir un statut « médecin remplaçant » avec dates de début et de fin, ses propres informations d’inscription à l’Ordre sur les ordonnances, et un accès qui se ferme automatiquement à la fin du remplacement.

C12 – Correction d’une ordonnance validée. [P0]
Recommandation : la correction d’une ordonnance validée se fait toujours par annulation motivée et création d’une nouvelle ordonnance qui porte la mention « remplace l’ordonnance n° … ». La page de vérification de l’ancienne ordonnance indique qu’elle a été remplacée.

0.5. Critiques – Le point de vue du pharmacien (QR code)

P-1 – Le QR code ne détecte pas la falsification du contenu. [P0 – critique majeure]
Constat : selon la v1.0, le scan affiche le statut et l’identité du médecin, mais pas le contenu de la prescription. Un fraudeur peut donc modifier une quantité, ajouter un médicament ou changer le nom du patient sur le papier ou le PDF : le QR code continuera d’afficher « valide ». L’empreinte d’intégrité stockée en base ne sert à rien si personne ne peut comparer.
Recommandation : la page de vérification doit afficher au pharmacien les lignes de prescription (médicament, dosage, quantité, durée) et une identité minimale du patient (initiales, année de naissance, âge et poids s’ils sont renseignés), pour qu’il puisse les comparer au document présenté. Ce choix a un coût de confidentialité, qui doit être arbitré (voir 4.4). Variante plus protectrice : afficher le contenu seulement après saisie d’un code court imprimé sur l’ordonnance, ou seulement à un pharmacien disposant d’un compte vérifié (phase 2).

P-2 – Rien n’empêche la réutilisation d’une ordonnance. [P1]
Constat : une même ordonnance peut être servie plusieurs fois, dans plusieurs pharmacies, à partir de photocopies. C’est un enjeu fort pour les assureurs et pour certains médicaments détournés.
Recommandation : au MVP, compter et afficher le nombre de vérifications, ainsi que la date de la première (« cette ordonnance a déjà été vérifiée 3 fois, première vérification le … »). En phase 2, permettre aux pharmacies partenaires de marquer l’ordonnance comme « délivrée totalement / partiellement ».

P-3 – Lisibilité et accessibilité de la page de vérification. [P0]
Recommandation : la page doit s’ouvrir avec l’appareil photo standard du téléphone, sans application à installer, rester très légère pour une connexion 3G et donner un message clair pour chaque cas, avec la conduite à tenir (valide / annulée / remplacée / introuvable / service indisponible : « en cas d’indisponibilité, appliquez vos procédures habituelles de vérification »).

P-4 – Les médicaments à prescription restreinte. [P0 – décision]
Constat : les stupéfiants et certains psychotropes exigent en général des ordonnances spécifiques (support sécurisé, règles de durée).
Recommandation : tant que le cadre juridique n’a pas été vérifié, VSCI doit afficher un avertissement et ne pas prétendre produire une ordonnance conforme pour ces produits. Point à faire trancher par le conseil juridique et l’Ordre des pharmaciens.

0.6. Critiques – Risques médico-légaux (L)

L1 – Ce que le patient voit dans son espace. [P0 – critique majeure]
Constat : la v1.0 prévoit que le patient consulte « ses informations autorisées », sans définir ce qui est autorisé par défaut. Mettre automatiquement à disposition des notes cliniques, un diagnostic grave non encore annoncé (VIH, cancer) ou un résultat d’examen avant que le médecin l’ait expliqué serait une faute.
Recommandation : par défaut, le patient ne voit QUE les documents que le médecin lui a explicitement remis (ordonnances, certificats, comptes rendus marqués « remis au patient »). Les notes cliniques ne sont jamais visibles. Les résultats d’examens sont publiés seulement après action du médecin. Voir 2.5.

L2 – Les notifications peuvent révéler un diagnostic sans en citer aucun. [P0]
Constat : un SMS neutre envoyé par « Cabinet de psychiatrie X » ou par un centre spécialisé révèle beaucoup, surtout sur un téléphone partagé par la famille.
Recommandation : un nom d’expéditeur et un texte neutres paramétrables par le cabinet (par exemple « VSCI »), et un choix du patient sur le canal et sur l’absence totale de notification.

L3 – L’enregistrement audio du patient. [P0]
Constat : si la voix du patient est enregistrée, c’est une donnée de santé le concernant, collectée avec son accord.
Recommandation : par défaut, seule la dictée du médecin (hors présence du patient) est prévue. Tout enregistrement en présence du patient exige son accord explicite, tracé dans le dossier. Les fichiers audio sont supprimés automatiquement après validation de la transcription, dans un délai court défini par la politique de conservation.

L4 – La vérification du médecin est la clé de voûte du système. [P0]
Constat : un faux médecin qui ouvre un compte peut produire des ordonnances parfaitement « vérifiables ». Le QR code donnerait alors une crédibilité dangereuse à un document frauduleux.
Recommandation : aucune ordonnance, demande d’examens ou certificat avec QR code avant la vérification manuelle du médecin (numéro d’inscription à l’Ordre contrôlé auprès du Conseil national de l’Ordre des médecins, pièce d’identité, justificatif). Enregistrer aussi l’autorisation d’exercice à titre privé délivrée par le ministère de la Santé, que la loi n° 2024-240 exige pour l’exercice privé, et la prévoir dans le profil du cabinet. Revérifier au moins une fois par an.

L5 – Responsabilité de VSCI en tant qu’éditeur. [P0]
Constat : la loi n° 2024-240 rend obligatoire une assurance de responsabilité civile professionnelle pour les médecins exerçant en clientèle privée. Le médecin reste responsable de ses prescriptions, mais VSCI peut être mis en cause en cas de bug (par exemple une ordonnance imprimée avec une mauvaise dose après une erreur de génération du PDF).
Recommandation : prévoir des conditions générales qui définissent clairement les responsabilités, une assurance responsabilité civile professionnelle de l’éditeur et une assurance cyber pour VSCI, et des tests automatisés qui garantissent que le PDF reproduit exactement les données validées.

L6 – Réversibilité et continuité. [P0]
Constat : c’est le médecin qui a l’obligation de conserver les dossiers de ses patients. S’il quitte VSCI, si VSCI cesse son activité ou si le service tombe en panne, il doit pouvoir récupérer ses dossiers.
Recommandation : un export complet, lisible et documenté (PDF par patient et fichiers de données) disponible à tout moment, une clause contractuelle de réversibilité, et une procédure prévue en cas de décès ou de cessation d’activité du médecin.

L7 – Données particulièrement sensibles. [P1]
Recommandation : permettre de marquer un dossier ou une consultation comme « confidentiel renforcé » (VIH, santé mentale, violences, IVG lorsqu’elle est légale…), accessible au seul médecin auteur et tracé à chaque consultation du dossier.

L8 – Mineurs et adolescents. [P1]
Recommandation : l’espace patient d’un mineur est géré par son représentant légal. Le médecin peut rendre certains documents non visibles par le représentant légal, lorsque les règles applicables le permettent (point à faire vérifier).

L9 – Durées de conservation. [P0 – à vérifier]
Recommandation : faire préciser par le conseil juridique les durées légales de conservation du dossier médical, des ordonnances et des factures en Côte d’Ivoire. Le système doit interdire la suppression d’un dossier avant l’échéance, et non seulement la permettre après.

0.7. Critiques – Modèle économique (E)

E1 – Le tiers payant est un besoin du MVP, pas une évolution future. [P0]
Constat : une part importante de la clientèle des cabinets privés est assurée (assureurs privés, mutuelles, MUGEF-CI, CMU). Pour la CMU, le patient paie sur place un ticket modérateur de 30 %, et les 70 % restants sont pris en charge par la CNAM. Le médecin passe un temps considérable sur les bons de prise en charge, les bordereaux, les rejets et les relances, et les créances impayées des assureurs pèsent sur sa trésorerie.
Recommandation : au MVP, sans aucune connexion technique avec les assureurs : enregistrer l’organisme payeur du patient et son numéro d’assuré, le taux de couverture, la part patient et la part organisme sur chaque facture, le numéro du bon de prise en charge, un état des créances par organisme et un export des bordereaux. L’intégration technique avec les assureurs reste en P2. Voir 5.4.

E2 – Le prix doit être pensé à partir du revenu du cabinet. [P0 – à valider]
Constat : le cahier des charges ne dit rien du prix. Un cabinet indépendant raisonne en « nombre de consultations nécessaires pour payer l’abonnement ».
Recommandation : avant de coder, mener une enquête auprès d’au moins 15 à 20 médecins (tarifs pratiqués, nombre de patients par jour, budget acceptable, moyen de paiement). Prévoir un paiement mensuel par Mobile Money, un prix par médecin et non par utilisateur (la secrétaire et l’infirmière ne doivent pas coûter plus cher), un forfait de minutes de dictée inclus (la transcription a un coût à la minute) et une période d’essai gratuite.

E3 – Les coûts variables peuvent dévorer la marge. [P0]
Constat : les SMS, les messages WhatsApp Business et les minutes de transcription sont facturés à l’usage. Un cabinet de 40 patients par jour qui envoie des rappels et des notifications à chaque patient génère un coût mensuel non négligeable.
Recommandation : modéliser le coût variable par cabinet avant de fixer le prix, plafonner ou facturer au-delà d’un forfait, et privilégier la notification dans l’espace patient lorsqu’elle suffit.

E4 – L’écosystème public avance vite. [P1]
Constat : le ministère de la Santé déploie un système d’information hospitalier et un dossier patient informatisé, opérationnel en juillet 2026 dans plus de 200 établissements, avec plus de 10 millions de dossiers numérisés. Il vise surtout le secteur public, mais l’interopérabilité avec ce dispositif sera tôt ou tard exigée ou attendue.
Recommandation : ne pas développer d’interconnexion au MVP, mais concevoir les identifiants et les exports pour faciliter une interopérabilité future (formats standards tels que HL7 FHIR à étudier). Suivre les orientations de la Direction de l’informatique et de la santé digitale du ministère.

E5 – L’adoption se joue sur l’accompagnement, pas sur les fonctionnalités. [P0]
Recommandation : prévoir dès le pilote une installation sur place, une formation de 1 à 2 heures par rôle, un support par WhatsApp aux heures d’ouverture des cabinets, et une aide à la reprise de l’existant (saisie progressive des patients réguliers, photo des anciens dossiers papier jointe au dossier). La secrétaire est le premier relais de l’adoption : son parcours doit être le plus soigné.

E6 – Canaux de distribution. [P1]
Recommandation : étudier des partenariats avec les assureurs santé et les mutuelles (intérêt commun : réduire la fraude et accélérer le traitement des prises en charge), avec les associations de médecins privés et avec les grossistes et réseaux de pharmacies. Ces partenaires peuvent cofinancer l’adoption.

E7 – Indicateurs de réussite du pilote. [P0]
Recommandation : définir avant le pilote : temps moyen de rédaction d’une ordonnance, part des ordonnances du cabinet produites dans VSCI, utilisation réelle de la dictée, part des patients notifiés, nombre de scans du QR code par les pharmacies, satisfaction des médecins, des secrétaires et des pharmaciens, et intention de payer à la fin du pilote.

0.8. Tableau de synthèse des amendements

| Code | Sujet | Priorité | Où dans le cahier |
|---|---|---|---|
| U1 | Objectifs de temps mesurables | P0 | 7.1 |
| U2 | File d’attente du jour | P0 | 3.3 bis |
| U3 | Rôle infirmier(ère) | P0 | 2.4 bis |
| U4 | Caisse journalière et reçus | P0 | 5.3 |
| U5 | Impression papier de premier rang | P0 | 4.5 |
| U6 | Identité incertaine, liens familiaux | P0 | 3.2 |
| U7 | Dictée « entre deux patients » | P1 | 3.5 |
| U8 | Mode dégradé coupures | P0 | 7.2 |
| U9 | Accès délégué, mandataire | P1 | 2.5 |
| C1–C3 | Résumé médical, allergies, constantes | P0 | 3.4 |
| C4 | Demandes d’examens et résultats | P0 | 3.6 |
| C5 | Certificats et courriers | P0 | 3.7 |
| C6 | Diagnostic CIM-10 facultatif | P1 | 3.4 |
| C7–C8 | Mentions de l’ordonnance, favoris personnels | P0 | 4.2 |
| C9 | Surlignage des chiffres dictés | P0 | 3.5 |
| C10 | Formulaires de spécialité | P2 | 10 |
| C11 | Médecin remplaçant | P1 | 2.3 bis |
| C12 | Ordonnance de remplacement | P0 | 4.2 |
| P-1 à P-4 | Vérification du contenu, réutilisation, page légère, produits restreints | P0/P1 | 4.4 |
| L1–L9 | Visibilité patient, notifications, audio, vérification, réversibilité… | P0/P1 | 2.5, 3.5, 4.3, 4.7, 9 |
| E1 | Tiers payant sans intégration | P0 | 5.4 |
| E2–E7 | Prix, coûts variables, écosystème, adoption, canaux, indicateurs | P0/P1 | 13, 15 |

0.9. Ce qu’il ne faut PAS ajouter au MVP
Pour éviter de transformer le MVP en usine à gaz, les éléments suivants restent hors MVP : moteur d’interactions médicamenteuses, catalogue central de médicaments, téléconsultation, intégration technique avec les assureurs, la CNAM ou le dossier patient informatisé du ministère, formulaires de spécialité, application mobile native, comptes pharmaciens. Le MVP s’en trouve élargi sur le dossier médical, les documents et la caisse, mais chacun de ces ajouts est simple techniquement et c’est ce que le médecin utilisera tous les jours.

================================================================
FIN DE LA PARTIE 0 – LE CAHIER DES CHARGES (AMENDÉ) COMMENCE CI-DESSOUS
================================================================
Projet : Développement d’une plateforme SaaS de gestion de cabinets médicaux indépendants
Pays de lancement : Côte d’Ivoire
Ambition : Déploiement progressif en Afrique francophone

PARTIE 1 – PRÉSENTATION DU PROJET
1.1. Contexte
VSCI (Vision Santé Côte d’Ivoire) est un projet de plateforme SaaS destiné aux cabinets médicaux indépendants.

L’objectif est de proposer un outil numérique moderne permettant aux professionnels de santé de gérer leurs activités quotidiennes dans un environnement centralisé, sécurisé et facile à utiliser.

La plateforme doit couvrir les principales étapes du parcours patient : accueil, création du dossier, prise de rendez-vous, consultation, documentation médicale, prescription, facturation et suivi.

VSCI doit également intégrer des fonctionnalités d’intelligence artificielle, notamment la dictée vocale médicale et la transcription automatique des consultations.

Le produit doit être conçu pour les réalités du marché ivoirien et, à terme, pouvoir être déployé dans d’autres pays africains francophones.

1.2. Objectifs du projet
Digitaliser la gestion des cabinets médicaux indépendants.
Simplifier le travail quotidien des médecins et secrétaires.
Centraliser les informations administratives et médicales des patients.
Réduire le temps consacré à la rédaction des comptes rendus médicaux.
Faciliter la création et la transmission des ordonnances.
Permettre aux patients de retrouver leurs documents médicaux dans leur espace personnel.
Améliorer le suivi administratif et financier des cabinets.
Proposer une solution accessible, même aux utilisateurs peu familiarisés avec les outils numériques.
Construire une architecture SaaS évolutive et commercialisable.
1.3. Positionnement
VSCI ne doit pas être conçu comme un simple logiciel de gestion administrative.

Il doit devenir un environnement numérique intégré permettant au médecin de gérer l’essentiel de son activité, de l’ouverture du dossier patient à la délivrance de l’ordonnance.

PARTIE 2 – UTILISATEURS ET GESTION DES ACCÈS
La plateforme devra prendre en charge plusieurs catégories d’utilisateurs.

2.1. Administrateur VSCI
Responsabilités :

Administrer la plateforme.
Gérer les cabinets abonnés.
Gérer les comptes et les accès.
Superviser le fonctionnement technique.
Gérer les paramètres généraux.
Assurer le support.
L’administrateur VSCI ne doit pas disposer d’un accès libre et permanent aux contenus médicaux des patients.

Tout accès exceptionnel à des données sensibles devra être strictement autorisé, justifié et journalisé.

2.2. Médecin titulaire
Il doit pouvoir :

Administrer son cabinet.
Créer et gérer les dossiers patients.
Consulter les antécédents et historiques autorisés.
Gérer les rendez-vous.
Réaliser et documenter les consultations.
Utiliser la dictée vocale.
Créer et valider les ordonnances.
Gérer les documents médicaux.
Suivre les factures et les paiements.
Consulter les indicateurs d’activité.
2.3. Médecin collaborateur
Il doit pouvoir :

Accéder aux patients qui lui sont autorisés.
Documenter les consultations.
Créer des ordonnances selon ses habilitations.
Consulter les informations nécessaires à sa prise en charge.

▶ AMENDEMENT v1.1 – C11 – 2.3 bis. Médecin remplaçant [P1]
Statut temporaire défini par une date de début et une date de fin. Le remplaçant prescrit sous sa propre identité (nom, numéro d’inscription à l’Ordre) dans le cabinet du titulaire. Son profil professionnel doit être vérifié comme celui de tout médecin. Son accès se ferme automatiquement à la date de fin. Ses actes restent attribués à son nom dans l’historique.

2.4. Secrétaire / agent d’accueil
Il doit pouvoir :

Enregistrer les patients.
Gérer les rendez-vous.
Organiser l’accueil.
Consulter les informations administratives nécessaires.
Gérer la facturation selon les autorisations.
Il ne doit pas avoir accès automatiquement aux notes cliniques confidentielles.

▶ AMENDEMENT v1.1 – U3 – 2.4 bis. Infirmier(ère) / aide-soignant(e) [P0]
Il doit pouvoir :

Voir la file d’attente du jour.
Saisir les constantes (tension, pouls, température, poids, taille, saturation, glycémie capillaire…).
Consulter les allergies et les informations nécessaires aux soins.
Enregistrer les soins réalisés (injection, pansement, perfusion, nébulisation…) sur prescription du médecin.
Il ne doit pas avoir accès aux notes cliniques confidentielles, ni pouvoir créer ou valider une ordonnance.

2.5. Patient
Le patient doit disposer d’un espace personnel permettant notamment :

De consulter ses informations autorisées.
De retrouver ses ordonnances.
De télécharger ses documents médicaux.
De consulter son historique documentaire.
De recevoir des notifications.
De gérer ses coordonnées et ses préférences.
L’accès devra être sécurisé et ne devra pas dépendre obligatoirement de la possession d’une adresse e-mail.

▶ AMENDEMENT v1.1 – L1, L8, U9 – Règles de visibilité et accès délégué [P0 / P1]
Règle par défaut (P0) : le patient ne voit QUE les documents que le médecin lui a explicitement remis (ordonnances validées, certificats, demandes d’examens, comptes rendus marqués « remis au patient »). Les notes cliniques, observations et transcriptions ne sont jamais visibles par le patient. Un résultat d’examen n’est publié dans l’espace patient qu’après une action explicite du médecin.
Accès délégué (P1) : le patient peut désigner un mandataire (par exemple un enfant adulte qui gère les soins d’un parent âgé). Le représentant légal gère l’espace d’un patient mineur. Le médecin peut rendre un document non visible par le représentant légal, lorsque les règles applicables le permettent (point juridique à vérifier).
Accès simplifié (P1) : connexion par numéro de téléphone et code à usage unique reçu par SMS, sans mot de passe à retenir. Aucun soin ne doit dépendre de l’utilisation de l’espace patient.

PARTIE 3 – PÉRIMÈTRE FONCTIONNEL DU MVP
3.1. Gestion des cabinets
Fonctionnalités :

Création du cabinet.
Informations administratives.
Adresse et coordonnées.
Configuration des horaires.
Gestion des utilisateurs.
Attribution des rôles.
Paramétrage des services et tarifs.
Gestion des paramètres du cabinet.
Chaque cabinet devra disposer d’un environnement isolé.

3.2. Gestion des patients
Fonctionnalités :

Création d’un dossier patient.
Enregistrement du nom et des prénoms.
Date de naissance.
Sexe, si nécessaire au dossier.
Numéro de téléphone.
Adresse et informations complémentaires.
Numéro de dossier VSCI unique.
Historique des consultations.
Historique des documents.
Gestion des pièces jointes.
Recherche et détection des doublons.
Le système devra limiter la collecte aux informations nécessaires.

▶ AMENDEMENT v1.1 – U6, E1 – Identité incertaine et couverture santé [P0]
Date de naissance qualifiée : « exacte », « approximative (année seulement) » ou « âge déclaré ». L’âge affiché est toujours calculé et accompagné de cette qualification.
Plusieurs numéros de téléphone par patient, chacun pouvant être marqué « partagé » (téléphone familial). Les notifications ne partent pas vers un numéro partagé sans l’accord du patient.
Liens familiaux : parent, enfant, conjoint, tuteur, mandataire. Un enfant peut être enregistré avec le téléphone d’un parent sans créer de doublon.
Photo du patient facultative, avec son consentement, pour lever les doutes d’identité.
Détection des doublons tolérante (orthographes voisines, inversion nom et prénom, téléphone commun) et fusion de doublons contrôlée, réservée au médecin titulaire, tracée et sans perte d’historique.
Couverture santé : organisme payeur (assureur, mutuelle, CMU ou aucun), numéro d’assuré, taux de couverture, dates de validité. Plusieurs couvertures possibles.

3.3. Gestion des rendez-vous
Fonctionnalités :

Création d’un rendez-vous.
Sélection du patient.
Sélection du médecin.
Choix de la date et de l’heure.
Gestion des disponibilités.
Modification et annulation.
Vue journalière, hebdomadaire et mensuelle.
Statuts des rendez-vous.
Historique des modifications.
Prévention des doubles réservations.
Les rappels pourront être transmis par SMS ou WhatsApp, sous réserve du consentement du patient et de la disponibilité des services.

Les messages devront rester neutres et ne pas révéler de diagnostic ou d’information médicale sensible.

▶ AMENDEMENT v1.1 – U2 – 3.3 bis. File d’attente du jour (patients avec et sans rendez-vous) [P0]
Enregistrement de l’arrivée d’un patient, avec ou sans rendez-vous, en moins de 30 secondes pour un patient déjà connu.
Ordre de passage modifiable par la secrétaire (urgence, personne âgée, enfant…).
Statuts : arrivé, en attente, constantes prises, en consultation, à encaisser, terminé, parti sans être vu.
Vue partagée en temps réel par la secrétaire, l’infirmière et le médecin, lisible sur tablette et smartphone.
Le médecin appelle le patient suivant en un clic, ce qui ouvre directement son dossier.
Le temps d’attente est affiché, pour aider à organiser l’accueil.

3.4. Gestion des consultations
Le médecin doit pouvoir :

Ouvrir le dossier patient.
Démarrer une consultation.
Renseigner les informations cliniques.
Enregistrer les constantes pertinentes.
Rédiger ses observations.
Ajouter une conclusion médicale.
Associer des documents.
Enregistrer la consultation en brouillon.
Valider la consultation.
Consulter l’historique.
Les notes cliniques devront rester sous le contrôle du médecin.

▶ AMENDEMENT v1.1 – C1, C2, C3, C6 – Résumé médical, allergies, constantes et diagnostic [P0 sauf mention]
Résumé médical toujours visible en tête du dossier :
- Allergies et intolérances déclarées (saisie libre). Un bandeau très visible apparaît sur le dossier ET sur l’écran de rédaction de l’ordonnance. La mention « aucune allergie connue » doit être saisie explicitement, pour la distinguer de « non renseigné ».
- Antécédents médicaux, chirurgicaux, gynéco-obstétricaux et familiaux (saisie libre, datée si possible).
- Traitements au long cours.
- Facteurs de risque (tabac, alcool, HTA, diabète, drépanocytose, grossesse en cours…).
- Vaccinations.
Aucun moteur automatique de détection d’interactions ou d’allergies au MVP (voir Partie 12).

Constantes standardisées : tension artérielle, pouls, température, poids, taille, IMC calculé, saturation en oxygène, fréquence respiratoire, glycémie capillaire et, en pédiatrie, périmètre crânien. Unités fixes, alerte de saisie en cas de valeur aberrante (par exemple une température de 380 °C), courbes d’évolution par patient.

Structure de la consultation suggérée (non obligatoire) : motif, histoire de la maladie, examen clinique, conclusion ou diagnostic, conduite à tenir.

Diagnostic [P1] : texte libre, avec un code CIM-10 facultatif proposé par une recherche simple. Jamais obligatoire.

Consultation confidentielle renforcée [P1] (L7) : un dossier ou une consultation peut être marqué « confidentiel renforcé », accessible au seul médecin auteur, chaque consultation du dossier étant tracée.

Objectif de temps (U1) : une consultation simple doit pouvoir être documentée en moins de 2 minutes.

3.5. Dictée vocale médicale et transcription automatique
Cette fonctionnalité est une composante importante du MVP.

Objectif
Permettre au médecin de dicter ses observations et comptes rendus médicaux au lieu de les saisir intégralement au clavier.

Fonctionnalités
Démarrer un enregistrement vocal.
Mettre en pause.
Reprendre l’enregistrement.
Arrêter l’enregistrement.
Transmettre l’audio au service de reconnaissance vocale.
Générer une transcription textuelle.
Afficher le texte obtenu.
Modifier et corriger la transcription.
Ajouter des observations complémentaires.
Valider explicitement le texte.
Insérer le texte validé dans le dossier patient.
Le médecin devra pouvoir dicter librement ses observations.

Exigences de qualité
La transcription doit être adaptée au français médical et testée avec :

Les termes médicaux.
Les noms de médicaments.
Les noms propres.
Les expressions utilisées localement.
Les accents et variations de prononciation.
Les environnements présentant du bruit.
Règles impératives
L’intelligence artificielle ne doit jamais inventer :

Un symptôme.
Un diagnostic.
Un médicament.
Une posologie.
Une durée de traitement.
Une information médicale absente de la dictée.
Les passages incertains doivent être signalés au médecin plutôt que complétés arbitrairement.

La transcription doit rester modifiable jusqu’à sa validation.

Le médecin demeure responsable de la validation du contenu médical.

Prévoir également une saisie manuelle lorsque la dictée vocale n’est pas disponible.

Protection des enregistrements
Sécuriser les transferts audio.
Limiter les accès aux enregistrements.
Définir une politique de conservation et de suppression.
Ne pas conserver les fichiers audio indéfiniment sans justification.
Tracer les opérations sensibles.
Vérifier les conditions de traitement des données par les fournisseurs de transcription.

▶ AMENDEMENT v1.1 – C9, U7, U8, L3 – Sécurisation de la dictée [P0 sauf mention]
Surlignage obligatoire : dans tout texte issu de la dictée, les nombres, unités, doses, durées et noms de médicaments, ainsi que les passages de faible confiance, sont surlignés. Le médecin ne peut pas valider tant qu’il n’a pas parcouru les éléments surlignés.
Dictée d’ordonnance : la dictée produit des lignes de prescription structurées (médicament, dosage, forme, posologie, fréquence, durée, quantité), que le médecin relit et valide une par une. Un bloc de texte dicté n’est jamais inséré tel quel dans une ordonnance.
Unités ambiguës : l’écart entre « mg » et « µg » (ou « microgrammes ») doit toujours être confirmé explicitement.
Usage « entre deux patients » [P1] : une file des dictées en attente de validation, accessible depuis le tableau de bord, et une reprise rapide d’une dictée interrompue.
Coupures (U8) : l’enregistrement audio est conservé localement de façon chiffrée en cas de coupure et envoyé automatiquement quand la connexion revient. Aucune perte d’audio en cas de délestage.
Consentement (L3) : par défaut, la dictée concerne la voix du médecin seule. Tout enregistrement en présence du patient exige son accord explicite, tracé dans le dossier.
Conservation de l’audio : suppression automatique après validation de la transcription, dans un délai court défini par la politique de conservation (par exemple 30 jours, à valider juridiquement).
Coût : le nombre de minutes de dictée par cabinet est suivi, pour le forfait commercial (voir E2).

▶ AMENDEMENT v1.1 – C4 – 3.6. Demandes d’examens et résultats [P0]
Création d’une demande d’examens (biologie, imagerie, autres) en saisie libre ou par dictée, sans catalogue central obligatoire, avec des favoris personnels du médecin (par exemple « bilan diabète », « bilan prénatal »).
Mentions : renseignements cliniques utiles, caractère urgent ou non.
Document PDF imprimable, avec référence unique et QR code de vérification (même mécanisme que l’ordonnance).
Rattachement des résultats : photo ou PDF du résultat de laboratoire joint au dossier et lié à la demande. Statut : demandé, résultat reçu, résultat vu par le médecin.
Un résultat n’est visible par le patient dans son espace qu’après action du médecin (L1).

▶ AMENDEMENT v1.1 – C5 – 3.7. Certificats, courriers et comptes rendus [P0]
Modèles personnalisables par le médecin : certificat médical simple, certificat de repos ou d’arrêt de travail (avec dates), certificat d’aptitude, courrier d’adressage à un confrère ou à un établissement, compte rendu de consultation remis au patient.
Rédaction libre ou par dictée, avec reprise automatique de l’identité du médecin, du patient et du cabinet.
Génération en PDF avec référence unique et QR code de vérification, même cycle de statuts que l’ordonnance (brouillon, validé, annulé).
La page de vérification d’un certificat d’arrêt de travail affiche les dates de l’arrêt, pour permettre à un employeur de détecter un document modifié, mais jamais le motif médical.

PARTIE 4 – MODULE VSCI E-PRESCRIPTION
4.1. Présentation
VSCI E-PRESCRIPTION est le module de prescription médicale électronique intégré à la plateforme.

Il doit permettre au médecin de créer une ordonnance, de la prévisualiser, de la valider et de la mettre à disposition du patient.

Chaque ordonnance sera conservée dans le dossier médical et accessible depuis l’espace personnel du patient.

Le mécanisme de vérification documentaire reposera sur un QR code unique associé à chaque ordonnance.

Important : aucun catalogue de médicaments ne doit être développé dans le périmètre demandé.

4.2. Espace médecin
Une rubrique « Ordonnances » doit être intégrée au tableau de bord du médecin.

Fonctionnalités :

Créer une ordonnance depuis le dossier patient.
Ajouter plusieurs médicaments.
Dicter librement le contenu de la prescription.
Saisir manuellement les informations.
Renseigner les posologies.
Ajouter des instructions.
Enregistrer en brouillon.
Modifier un brouillon.
Prévisualiser l’ordonnance.
Valider définitivement.
Consulter l’historique.
Annuler une ordonnance avec motif.
Reprendre une ancienne prescription après réévaluation médicale.
Informations obligatoires de l’ordonnance
Informations du médecin :

Nom et prénoms.
Spécialité, si applicable.
Numéro d’inscription à l’Ordre des médecins.
Cabinet ou établissement d’exercice.
Informations du patient :

Nom et prénoms.
Identifiant patient VSCI.
Numéro de dossier.
Informations du document :

Date d’émission.
Numéro unique de l’ordonnance.
Référence de vérification.
Informations de prescription :

Nom du médicament.
Dosage.
Forme pharmaceutique.
Posologie.
Fréquence d’administration.
Durée du traitement.
Quantité à délivrer.
Instructions complémentaires.
Les informations devront pouvoir être dictées ou saisies librement par le médecin.

Parcours de création
Le médecin ouvre le dossier patient.
Il clique sur « Nouvelle ordonnance ».
Il ajoute les médicaments par dictée vocale ou saisie manuelle.
Il renseigne les posologies et instructions.
VSCI prépare automatiquement le document.
Le médecin prévisualise l’ordonnance.
Il corrige les éventuelles erreurs.
Il confirme et valide définitivement.
VSCI génère le PDF et le QR code.
L’ordonnance est enregistrée dans le dossier patient.
Elle devient accessible au patient selon les modalités de sécurité définies.
Gestion des statuts
Prévoir au minimum :

Brouillon.
Validée.
Annulée.
Les transitions devront être contrôlées côté serveur.

Une ordonnance validée ne doit jamais être modifiée silencieusement.

Toute correction nécessitant une modification après validation devra suivre une procédure contrôlée, traçable et juridiquement validée. L’historique initial devra être conservé.

▶ AMENDEMENT v1.1 – C7, C8, C12, U1 – Compléments à l’ordonnance [P0]
Mentions supplémentaires obligatoires ou proposées :
- Âge du patient (calculé, avec la qualification de la date de naissance) et poids, le poids étant obligatoire pour un patient de moins de 15 ans (seuil à valider).
- Sexe du patient, si nécessaire à la prescription.
- Signature manuscrite numérisée et cachet du médecin, téléversés une fois dans son profil et apposés automatiquement à la validation.
- Téléphone du cabinet, pour que le pharmacien puisse joindre le prescripteur.
- Mention « non substituable » possible ligne par ligne.
- Mention « à renouveler X fois » ou « non renouvelable ».
- Rappel des allergies déclarées affiché à l’écran pendant la rédaction (non imprimé, sauf choix du médecin).
Statut supplémentaire : « Remplacée ». La correction d’une ordonnance validée se fait par annulation motivée et création d’une nouvelle ordonnance portant la mention « remplace l’ordonnance n° … ». Les deux ordonnances sont liées dans l’historique.
Aide à la saisie sans catalogue central :
- Favoris personnels de chaque médecin, constitués uniquement de ses propres saisies.
- Modèles d’ordonnance personnels (par exemple « paludisme simple adulte »), toujours modifiables avant validation.
- Autocomplétion à partir des prescriptions antérieures du même médecin (ou du même cabinet, si le titulaire l’autorise).
- Reprise d’une ordonnance antérieure du patient, avec obligation de relire chaque ligne.
Ces aides ne constituent pas un catalogue central : elles ne contiennent que ce que le médecin a lui-même rédigé.
Objectif de temps : une ordonnance courante de 3 lignes doit pouvoir être rédigée et validée en moins d’une minute grâce aux favoris.
Produits à prescription restreinte (P-4) : tant que le cadre juridique n’est pas vérifié, VSCI affiche un avertissement lorsque le médecin indique qu’il prescrit un stupéfiant ou un psychotrope soumis à une réglementation particulière, et ne présente pas l’ordonnance comme conforme pour ces produits.

4.3. Profil professionnel du médecin
Les informations professionnelles doivent être recueillies dès la création du compte médecin.

Champs à prévoir :

Nom.
Prénoms.
Photographie de profil facultative.
Téléphone.
Adresse e-mail professionnelle facultative.
Numéro d’inscription à l’Ordre des médecins.
Spécialité médicale.
Diplôme ou justificatif professionnel, selon les exigences retenues.
Cabinet ou établissement d’exercice.
Adresse professionnelle.
Informations complémentaires utiles à l’identification professionnelle.
Statut du profil
Prévoir :

En attente de vérification.
Vérifié.
Suspendu.
Le système devra prévoir une procédure de vérification des informations professionnelles avant d’autoriser l’émission d’ordonnances.

Le numéro d’inscription à l’Ordre devra être associé au compte du médecin et réutilisé automatiquement sur ses ordonnances.

▶ AMENDEMENT v1.1 – L4 – Vérification du médecin renforcée [P0]
Aucun document muni d’un QR code (ordonnance, demande d’examens, certificat) ne peut être émis tant que le profil n’est pas « Vérifié ».
Procédure : contrôle manuel par l’équipe VSCI du numéro d’inscription auprès du Conseil national de l’Ordre des médecins de Côte d’Ivoire, pièce d’identité, justificatif professionnel. Chaque vérification est datée, attribuée à la personne qui l’a faite et justifiée par des pièces conservées.
Cabinet : enregistrer l’autorisation d’exercice à titre privé délivrée par le ministère de la Santé (exigée par la loi n° 2024-240), avec son numéro et sa date.
Médecin étranger : enregistrer l’autorisation de l’Ordre exigée pour l’exercice privé.
Revérification au moins annuelle. La suspension d’un profil bloque immédiatement l’émission de nouveaux documents, sans invalider rétroactivement les documents déjà émis : leur page de vérification indique alors que le profil du prescripteur est suspendu depuis telle date.
Signature et cachet : téléversés dans le profil, utilisables uniquement par le médecin concerné.

4.4. QR code de vérification des ordonnances
Principe
Chaque ordonnance validée devra recevoir un QR code unique.

Ce QR code permettra à un tiers autorisé, notamment un pharmacien ou un organisme de contrôle, de vérifier l’authenticité documentaire et le statut de l’ordonnance dans la base VSCI.

Le QR code ne doit pas contenir directement les informations médicales du patient.

Il devra contenir une référence ou un jeton de vérification sécurisé et non prévisible.

Fonctionnement
Le médecin valide l’ordonnance.
VSCI génère une référence unique.
VSCI associe cette référence à l’ordonnance dans la base de données.
Le système génère le QR code.
Le QR code est intégré au PDF.
Un utilisateur scanne le QR code.
Une page sécurisée VSCI s’ouvre.
Le système interroge la base de données.
La page affiche les informations de vérification autorisées.
Informations affichées après scan
Référence unique de l’ordonnance.
Statut actuel : validée, annulée ou autre statut applicable.
Date d’émission.
Identité du médecin prescripteur.
Spécialité médicale, si renseignée.
Numéro d’inscription à l’Ordre des médecins.
Cabinet ou établissement d’exercice.
Éventuellement, statut de vérification du profil professionnel.
Le système devra indiquer clairement si l’ordonnance est valide, annulée, introuvable ou si son authenticité ne peut pas être confirmée.

Sécurité du QR code
Utiliser un identifiant non prédictible.
Empêcher la modification frauduleuse des références.
Ne pas exposer les données médicales dans l’URL.
Limiter les tentatives abusives.
Tracer les vérifications sensibles.
Prévoir la révocation d’une ordonnance annulée.
Protéger les données professionnelles et personnelles affichées.
▶ AMENDEMENT v1.1 – P-1, P-2, P-3 – Vérification du contenu et lutte contre la réutilisation [P0 sauf mention]
Problème : si la page de vérification n’affiche que le statut, un document dont le contenu a été falsifié (quantité modifiée, médicament ajouté, nom changé) reste présenté comme « valide ».
Exigence : la page de vérification doit permettre de comparer le contenu. Deux options sont à présenter au fondateur, avec leurs avantages et inconvénients, pour décision AVANT le développement :
- Option A : la page affiche les lignes de prescription (médicament, dosage, forme, quantité, durée) et une identité minimale du patient (initiales, année de naissance, âge, poids s’il est renseigné), sans autre donnée médicale.
- Option B (plus protectrice) : la page affiche seulement le statut ; le contenu n’apparaît qu’après saisie d’un code court imprimé sur l’ordonnance à côté du QR code (le détenteur du document papier peut voir le contenu, pas une personne qui n’a qu’une photo du QR code), avec une limitation stricte des tentatives.
Dans les deux cas : jamais de diagnostic, de motif ou de note clinique sur la page de vérification.
Réutilisation (P1) : la page affiche le nombre de vérifications et la date de la première. En phase 2, les pharmacies partenaires disposant d’un compte vérifié pourront marquer une ordonnance comme « délivrée totalement » ou « délivrée partiellement ».
Statuts affichés : valide, annulée (avec la date), remplacée (avec la référence de la nouvelle ordonnance), introuvable, profil du prescripteur suspendu, service temporairement indisponible. Chaque statut est accompagné de la conduite à tenir.
Accessibilité : la page s’ouvre avec l’appareil photo standard d’un smartphone, sans application à installer ; elle pèse moins de 100 Ko et reste utilisable en 3G. Le QR code doit rester lisible une fois imprimé sur une imprimante bas de gamme ou photocopié.
Le QR code n’est jamais présenté comme une condition de délivrance : il complète les procédures habituelles du pharmacien.

Précision juridique : le QR code est un mécanisme de vérification documentaire connecté à la base VSCI. Il ne doit pas être présenté comme une signature électronique qualifiée ou comme une garantie juridique équivalente à une signature électronique sécurisée. Les conditions de validité de l’ordonnance devront être examinées avec un conseil juridique compétent.

4.5. Génération du PDF
Le système doit générer automatiquement une ordonnance PDF professionnelle.

Le document devra comprendre :

Logo VSCI.
Informations du cabinet.
Identité du médecin.
Numéro d’inscription professionnelle.
Identité du patient.
Numéro de dossier.
Date d’émission.
Référence unique.
Médicaments prescrits.
Dosages et formes pharmaceutiques.
Posologies.
Fréquences.
Durées.
Quantités à délivrer.
Instructions complémentaires.
QR code de vérification.
Le PDF devra être lisible sur smartphone et ordinateur, imprimable et téléchargeable.

Une empreinte d’intégrité du document pourra être conservée en base afin de détecter les modifications du fichier après émission.

▶ AMENDEMENT v1.1 – U5, L5 – Impression et exactitude du PDF [P0]
Impression en un clic aux formats A5 et A4, lisible en noir et blanc, sur imprimante bas de gamme.
Ajouter au PDF : âge et poids du patient, signature et cachet du médecin, téléphone du cabinet, mentions « non substituable » et « renouvellement », code court de vérification (si l’option B est retenue), mention « remplace l’ordonnance n° … » le cas échéant.
Ordonnance sur plusieurs pages : chaque page est numérotée (« page 1/2 ») et porte la référence et le QR code.
Tests automatisés obligatoires : le contenu du PDF généré doit reproduire exactement les données validées (doses, unités, quantités). Aucun écart n’est toléré.

4.6. Espace patient – Mes ordonnances
Créer une rubrique « Mes ordonnances ».

Fonctionnalités :

Consulter les ordonnances reçues.
Télécharger une ordonnance au format PDF.
Partager un document de manière sécurisée.
Consulter l’historique.
Vérifier le statut d’une ordonnance.
Recevoir une notification lors de la disponibilité d’une nouvelle ordonnance.
Le patient doit pouvoir retrouver son ordonnance depuis son téléphone ou son ordinateur sans retourner au cabinet.

Le partage devra être sécurisé : privilégier un lien temporaire ou un document transmis par le patient, sans ouvrir l’accès général à son dossier médical.

4.7. Notifications
Lorsqu’une ordonnance est validée :

Le système met à jour le dossier patient.
Le document devient disponible dans l’espace patient.
Une notification est déclenchée selon les préférences et le consentement du patient.
Les canaux pourront comprendre :

SMS.
WhatsApp.
Notification dans l’espace patient.
Les messages devront rester neutres et ne pas révéler le contenu de la prescription.

▶ AMENDEMENT v1.1 – L2, E3 – Neutralité des notifications et maîtrise des coûts [P0]
Nom d’expéditeur et texte neutres, paramétrables par le cabinet (par exemple « VSCI » plutôt que « Centre de psychiatrie X »).
Le patient choisit son canal ou l’absence de notification. Aucun envoi vers un numéro marqué « partagé » sans son accord.
Le nombre de SMS et de messages WhatsApp envoyés par cabinet est suivi, pour maîtriser les coûts. La notification dans l’espace patient est privilégiée lorsqu’elle suffit.

PARTIE 5 – GESTION ADMINISTRATIVE ET FINANCIÈRE
5.1. Facturation
Fonctionnalités :

Création d’une facture.
Association au patient.
Association à une consultation.
Gestion des actes.
Paramétrage des tarifs.
Historique des factures.
Gestion des impayés.
Téléchargement des factures.
5.2. Encaissements
Prévoir :

Paiement total.
Paiement partiel.
Solde restant.
Historique des paiements.
Date et mode de règlement.
Les moyens de paiement devront être configurables :

Espèces.
Mobile Money.
Virement bancaire.
Carte bancaire.
Le système devra utiliser le FCFA (XOF) pour le marché ivoirien, tout en permettant une évolution vers d’autres devises.

▶ AMENDEMENT v1.1 – U4 – 5.3. Caisse journalière et reçus [P0]
Ouverture et clôture de caisse quotidiennes, par utilisateur, avec le fonds de caisse initial et le montant compté à la clôture. Tout écart est affiché.
Reçu numéroté pour chaque encaissement : imprimable et envoyable par SMS ou WhatsApp.
Paiement possible avant la consultation (pratique courante), rattaché ensuite à la consultation.
Un encaissement ne peut jamais être supprimé : une annulation reste visible, avec son motif, son auteur et son horodatage.
Rapport quotidien des recettes par moyen de paiement et par utilisateur, envoyé au médecin titulaire (dans l’application, et par message s’il le souhaite).
Patients exonérés ou bénéficiant d’une gratuité : saisie possible avec un motif, visible dans le rapport.

▶ AMENDEMENT v1.1 – E1 – 5.4. Tiers payant sans intégration technique [P0]
Sur chaque facture : organisme payeur, numéro d’assuré, numéro du bon de prise en charge, taux de couverture, part patient et part organisme calculées automatiquement.
CMU : prise en compte du ticket modérateur (30 % à la charge du patient, 70 % pris en charge par la CNAM, selon les règles en vigueur à vérifier au moment du développement).
État des créances par organisme : montant facturé, montant réglé, montant rejeté, ancienneté.
Export des bordereaux par organisme et par période (PDF et tableur).
Suivi des rejets, avec leur motif.
Hors MVP (P2) : transmission électronique aux assureurs ou à la CNAM, lecture des cartes CMU.

PARTIE 6 – TABLEAU DE BORD ET INDICATEURS
Le tableau de bord doit permettre au médecin de visualiser rapidement les informations utiles :

Rendez-vous du jour.
Patients reçus.
Prochains rendez-vous.
Consultations réalisées.
Ordonnances émises.
Factures générées.
Encaissements.
Impayés.
Activité du cabinet.
Ne pas surcharger le tableau de bord avec des graphiques décoratifs.

La priorité est de faciliter l’action quotidienne du médecin.

▶ AMENDEMENT v1.1 – Tableau de bord orienté action [P0]
Ajouter : file d’attente du jour, dictées en attente de validation, résultats d’examens reçus non vus, brouillons d’ordonnances non validés, écarts de caisse, créances des assureurs de plus de 60 jours.
Le premier écran du médecin à l’ouverture est la file d’attente du jour, pas des statistiques.

PARTIE 7 – EXIGENCES UX/UI ET DIRECTION ARTISTIQUE
Cette partie constitue une exigence majeure du projet.

7.1. Principes d’expérience utilisateur
VSCI doit être utilisable par des personnes ayant peu ou pas d’expérience des logiciels de gestion médicale.

L’interface doit être :

Simple.
Intuitive.
Moderne.
Rapide à comprendre.
Cohérente.
Accessible.
Professionnelle.
Ne pas supposer que les utilisateurs maîtrisent les outils numériques.

Règles de conception
Libellés en français courant.
Boutons explicites.
Formulaires courts.
Parcours guidés.
Aides contextuelles.
Messages d’erreur compréhensibles.
Confirmation des actions sensibles.
Réduction du nombre d’étapes.
Navigation cohérente.
Hiérarchie visuelle claire.

▶ AMENDEMENT v1.1 – U1 – Objectifs de temps mesurables [P0]
Ces objectifs sont des critères de conception et de recette, mesurés pendant le pilote :
- Enregistrer l’arrivée d’un patient connu : moins de 30 secondes.
- Créer un nouveau patient (informations minimales) : moins d’une minute.
- Rédiger et valider une ordonnance courante de 3 lignes avec les favoris : moins d’une minute.
- Documenter une consultation simple : moins de 2 minutes.
- Toute action courante : au plus 3 clics depuis le dossier patient.
- Utilisation d’une seule main sur smartphone pour la secrétaire et l’infirmière, raccourcis clavier pour le médecin sur ordinateur.
7.2. Adaptation aux réalités africaines
La plateforme doit tenir compte :

De l’utilisation fréquente du smartphone.
Des connexions Internet parfois lentes ou instables.
De la diversité des niveaux de maîtrise numérique.
De l’absence possible d’adresse e-mail chez certains patients.
De la diversité des moyens de paiement.
Des usages locaux de communication.
Exigences techniques UX
Mobile-first.
Responsive sur smartphone, tablette et ordinateur.
Pages légères.
Chargement progressif.
Réduction des animations inutiles.
Sauvegarde des brouillons.
Reprise après interruption.
Gestion claire des pertes de connexion.
Prévention de la perte des saisies.
États de chargement et d’erreur explicites.
Une éventuelle prise en charge hors ligne devra être étudiée en tenant compte de la sensibilité des données médicales. Ne pas stocker localement des données sensibles sans protection adaptée.

▶ AMENDEMENT v1.1 – U8 – Mode dégradé en cas de coupure [P0]
Sauvegarde automatique des saisies toutes les quelques secondes, conservée localement (chiffrée) en cas de coupure.
Indicateur permanent de l’état de la connexion et des éléments en attente d’envoi.
Audio de dictée conservé localement (chiffré) et envoyé à la reconnexion.
Procédure dégradée documentée : si VSCI est inaccessible, le médecin rédige une ordonnance papier ; elle est saisie ensuite dans VSCI avec la mention « saisie différée » et sa date réelle de prescription.
Prévoir l’utilisation sur une tablette ou un ordinateur portable sur batterie, pour poursuivre en cas de délestage.

7.3. Direction artistique
La marque doit transmettre :

La confiance.
La modernité.
L’innovation.
La proximité humaine.
Le professionnalisme médical.
Palette indicative
Bleu marine : confiance et sérieux.
Turquoise : innovation et technologie.
Vert discret : santé et équilibre.
Fonds neutres pour la lisibilité.
Logo
Concept de référence : un V dynamique intégrant une silhouette humaine et des pixels numériques.

Le concept doit exprimer l’humain au cœur de l’innovation.

Ce qu’il faut éviter
Dashboards génériques générés par IA.
Accumulation de cartes identiques.
Graphiques décoratifs.
Dégradés gratuits.
Glassmorphism inutile.
Icônes incohérentes.
Écrans surchargés.
Effets visuels au détriment de la lisibilité.
La modernité doit provenir de la qualité de composition, de la typographie, des espacements, des interactions et des parcours fonctionnels.

7.4. Design system
Créer un système de design cohérent comprenant :

Palette de couleurs.
Typographie.
Échelle d’espacement.
Boutons.
Champs de saisie.
Menus.
Modales.
Tableaux.
Cartes fonctionnelles.
Alertes.
Badges de statut.
Composants de navigation.
Composants spécifiques aux dossiers médicaux et ordonnances.
Tous les composants devront être réutilisables et cohérents.

7.5. Templates et ressources
Avant de développer les interfaces :

Rechercher des templates modernes adaptés aux applications SaaS médicales.
Comparer plusieurs starters Next.js ou solutions équivalentes.
Examiner les composants open source disponibles.
Vérifier les licences.
Vérifier la maintenance et la qualité du code.
Évaluer la compatibilité avec l’architecture choisie.
Proposer deux directions UI distinctes avant de retenir une direction définitive.

Ne pas copier un template sans réflexion : l’objectif est de construire une identité VSCI différenciante.

PARTIE 8 – ARCHITECTURE TECHNIQUE
8.1. Principes
La plateforme doit être :

SaaS.
Multi-cabinet.
Sécurisée.
Évolutive.
Maintenable.
Performante.
Responsive.
Documentée.
Chaque cabinet constitue un environnement logique isolé.

Aucun cabinet ne doit pouvoir consulter les données d’un autre cabinet.

8.2. Technologies candidates
Étudier notamment les solutions suivantes :

Frontend :

Next.js.
React.
TypeScript.
Backend :

API sécurisée.
Logique métier côté serveur.
Validation des données.
Contrôle des autorisations.
Base de données :

PostgreSQL.
Supabase comme solution candidate.
Authentification :

Supabase Auth ou solution équivalente.
Stockage :

Stockage privé des documents.
Contrôle des autorisations.
Chiffrement adapté.
Hébergement :

Vercel ou solution équivalente.
Étudier les alternatives selon les coûts, la localisation des données et les exigences réglementaires.
Versionnement :

Git.
GitHub.
Ces technologies sont des pistes à évaluer, pas des choix définitifs imposés sans analyse.

Claude Code devra comparer les solutions selon :

Le coût.
La sécurité.
La facilité de maintenance.
La scalabilité.
La compatibilité avec les données de santé.
La localisation et les transferts de données.
La simplicité de prise en main pour un fondateur débutant.
8.3. Architecture multi-tenant
Prévoir une architecture permettant à plusieurs cabinets d’utiliser la même plateforme.

Chaque donnée métier devra être associée au cabinet concerné.

Mettre en place :

Isolation des données.
Contrôle des accès.
Vérification côté serveur.
Politiques RLS si Supabase est retenu.
Tests systématiques contre les accès inter-cabinets.
Ne jamais se contenter de masquer les données dans l’interface : l’isolation doit être assurée au niveau serveur et base de données.

8.4. Environnements
Prévoir trois environnements distincts :

Développement.
Recette.
Production.
Les migrations de base de données devront être versionnées.

Prévoir des tests automatisés, une procédure de déploiement et une possibilité de retour arrière.

PARTIE 9 – SÉCURITÉ ET CONFORMITÉ
Les données médicales étant particulièrement sensibles, la sécurité doit être intégrée dès la conception.

9.1. Mesures techniques
HTTPS/TLS.
Chiffrement des données au repos.
Gestion sécurisée des secrets.
Authentification robuste.
MFA recommandé pour les professionnels.
Gestion des rôles et permissions.
Isolation des cabinets.
Protection contre les accès non autorisés.
Journalisation des opérations sensibles.
Sauvegardes chiffrées.
Tests réguliers de restauration.
Gestion des sessions.
Protection des documents.
Procédures de récupération des comptes.
Surveillance des incidents.
9.2. Journal d’audit
Tracer au minimum :

Création d’un patient.
Consultation d’un dossier sensible.
Création d’une consultation.
Validation d’un compte rendu.
Création d’une ordonnance.
Validation d’une ordonnance.
Annulation.
Téléchargement.
Partage.
Vérification d’un QR code.
Modification des informations professionnelles.
Modification des habilitations.
Le journal doit être protégé contre les modifications non autorisées.

9.3. Protection des données de santé
Prévoir :

Une politique de confidentialité.
Une politique de conservation.
Une procédure de suppression lorsque cela est légalement possible.
Une gestion des consentements.
Une gestion des droits des personnes concernées.
Des contrats adaptés avec les sous-traitants.
Une analyse des transferts internationaux de données.
Une procédure de gestion des violations de données.
9.4. Cadre juridique ivoirien
Les références suivantes devront être examinées et vérifiées avec un professionnel du droit :

Loi n° 2013-450 relative à la protection des données à caractère personnel.
Loi n° 2013-546 du 30 juillet 2013 relative aux transactions électroniques.
Décret n° 2014-106 du 12 mars 2014 relatif à l’établissement et à la conservation de l’écrit et de la signature électroniques.
Loi n° 2024-240 du 24 avril 2024 portant exercice de la médecine.
Textes et exigences applicables au secret médical.
Exigences de l’ARTCI et autres autorités compétentes.
Il faudra notamment vérifier :

Les conditions d’hébergement des données de santé.
Les formalités applicables auprès des autorités compétentes.
Les conditions de traitement par des fournisseurs étrangers.
Les règles propres à la prescription médicale électronique.
Les conditions d’identification et de vérification des médecins.
La validité juridique des ordonnances produites.
Les obligations de conservation documentaire.
Ne pas considérer ces références comme une validation juridique déjà acquise.

▶ AMENDEMENT v1.1 – L5, L6, L9 – Responsabilité, réversibilité et conservation [P0]
Points supplémentaires à faire vérifier par le conseil juridique :
- L’obligation, posée par la loi n° 2024-240, d’une assurance responsabilité civile professionnelle pour les médecins exerçant en clientèle privée, et ses conséquences pour les conditions générales de VSCI.
- La nécessité d’une autorisation ou d’une formalité auprès de l’ARTCI avant tout traitement de données de santé, et l’encadrement des transferts vers des fournisseurs étrangers (hébergement, transcription, messagerie).
- Les durées légales de conservation du dossier médical, des ordonnances et des factures.
- Les règles applicables aux ordonnances de stupéfiants et de psychotropes.
- La visibilité de certains documents pour les mineurs et leurs représentants légaux.
Mesures à prévoir :
- Conditions générales définissant les responsabilités respectives de VSCI et du médecin.
- Assurance responsabilité civile professionnelle de l’éditeur et assurance cyber.
- Réversibilité : export complet et documenté des dossiers d’un cabinet à tout moment (PDF par patient et fichiers de données), clause contractuelle de réversibilité, procédure en cas de cessation d’activité ou de décès du médecin.
- Interdiction de supprimer un dossier avant l’échéance légale de conservation.
- Engagement de disponibilité et procédure de communication en cas de panne.

PARTIE 10 – MODÈLE DE DONNÉES INDICATIF
Prévoir au minimum les entités suivantes :

Tenant / Cabinet.
User.
Role.
DoctorProfile.
ProfessionalCredential.
Patient.
Appointment.
Consultation.
ClinicalNote.
AudioRecording.
Transcription.
Prescription.
PrescriptionItem.
PrescriptionVersion.
PrescriptionVerification.
Document.
Invoice.
Payment.
Notification.
Consent.
AuditLog.
Les médicaments prescrits devront être conservés sous forme de lignes de prescription librement rédigées par le médecin, et non sélectionnés dans un catalogue central obligatoire.

Le modèle devra permettre d’associer chaque ordonnance :

À un patient.
À un médecin.
À un cabinet.
À une consultation, si applicable.
À une référence unique.
À un statut.
À un QR code de vérification.
À une empreinte d’intégrité.
À un historique de versions et d’événements.
Les données devront être normalisées de manière pertinente, sans multiplier inutilement les tables ou créer des abstractions prématurées.

▶ AMENDEMENT v1.1 – Entités supplémentaires [P0 sauf mention]
- PractitionerAssignment (titulaire, collaborateur, remplaçant avec dates, infirmier).
- PatientIdentity (qualification de la date de naissance, téléphones multiples, marquage « partagé »).
- PatientRelationship (parent, enfant, conjoint, tuteur, mandataire).
- PatientProxyAccess (accès délégué à l’espace patient) [P1].
- InsuranceCoverage / Payer (organisme payeur, numéro d’assuré, taux, validité).
- MedicalSummary : Allergy, MedicalHistoryItem, LongTermMedication, RiskFactor, Vaccination.
- VitalSigns (constantes standardisées, unités fixes).
- QueueEntry (file d’attente du jour).
- CareAct (soins réalisés par l’infirmier(ère)).
- Diagnosis (texte libre et code CIM-10 facultatif) [P1].
- ExamRequest, ExamRequestItem, ExamResult.
- MedicalDocument / DocumentTemplate (certificats, courriers, comptes rendus).
- PrescriptionTemplate, PrescriberFavorite (favoris et modèles personnels, propres à un médecin).
- VerificationEvent (chaque scan : date, résultat, compteur), partagé par tous les documents munis d’un QR code.
- CashSession, Receipt (caisse journalière et reçus).
- Claim / ClaimBatch (part organisme, bordereaux, rejets).
- ProfessionalVerification (pièces, date, vérificateur, autorisation d’exercice privé).
- SpecialtyForm (structure prévue pour les formulaires de spécialité futurs) [P2 – prévoir uniquement l’extensibilité].
Le mécanisme de référence unique, de QR code, d’empreinte d’intégrité et de statuts doit être commun à tous les documents vérifiables (ordonnance, demande d’examens, certificat), et non dupliqué.
Le flag « remis au patient » détermine la visibilité d’un document dans l’espace patient.

PARTIE 11 – CRITÈRES DE RECETTE
11.1. Gestion générale
Un cabinet peut être créé.
Les utilisateurs peuvent être ajoutés.
Les rôles sont correctement appliqués.
Les données sont isolées entre cabinets.
Les patients peuvent être créés et recherchés.
Les rendez-vous peuvent être créés, modifiés et annulés.
Les consultations sont enregistrées et historisées.
Les factures et paiements partiels sont correctement gérés.
11.2. Dictée vocale
Le médecin peut démarrer un enregistrement.
Il peut mettre en pause et reprendre.
Il peut arrêter l’enregistrement.
La transcription est générée.
Le texte est modifiable.
Les erreurs de transcription peuvent être corrigées.
Le médecin doit valider le texte.
Aucun texte médical ne doit être inséré automatiquement sans validation.
Une saisie manuelle reste possible.
11.3. E-PRESCRIPTION
Un médecin habilité peut créer une ordonnance.
Les médicaments peuvent être dictés ou saisis librement.
Plusieurs lignes de prescription sont possibles.
Les posologies et durées peuvent être renseignées.
Le médecin peut enregistrer un brouillon.
Le brouillon peut être modifié.
L’aperçu PDF est disponible.
Les informations du prescripteur sont correctement reprises.
Le numéro d’inscription à l’Ordre est affiché.
Une ordonnance validée ne peut pas être modifiée silencieusement.
Le QR code est unique.
Le scan permet de vérifier le statut en base.
Les informations du médecin sont correctement affichées.
Une ordonnance annulée est identifiée comme telle.
Le patient peut consulter et télécharger son ordonnance.
Un tiers non autorisé ne peut pas accéder aux données médicales.
Les opérations sont tracées.
Une altération du document peut être détectée.
11.4. Sécurité
Aucun accès inter-cabinet.
Aucun accès non autorisé aux dossiers.
Les permissions sont vérifiées côté serveur.
Les sauvegardes sont restaurables.
Les secrets ne sont pas exposés.
Les documents privés ne sont pas accessibles publiquement.
Les événements sensibles sont journalisés.

▶ AMENDEMENT v1.1 – 11.5. Critères de recette complémentaires
Usage et clinique :
Un patient sans rendez-vous peut être ajouté à la file du jour en moins de 30 secondes.
L’infirmière peut saisir les constantes sans accéder aux notes cliniques.
Les allergies déclarées s’affichent sur le dossier et sur l’écran de rédaction de l’ordonnance.
« Aucune allergie connue » et « non renseigné » sont distingués.
Une demande d’examens et un certificat peuvent être créés, imprimés et vérifiés par QR code.
Un résultat d’examen joint n’est visible par le patient qu’après action du médecin.
Une ordonnance de 3 lignes peut être rédigée en moins d’une minute avec les favoris (mesuré en pilote).
Dictée :
Les nombres, unités, doses et noms de médicaments issus de la dictée sont surlignés et doivent être parcourus avant validation.
Une coupure de connexion pendant une dictée ne fait perdre aucun audio.
Ordonnance et vérification :
L’âge, le poids (pour un enfant), la signature et le cachet figurent sur le PDF.
Une ordonnance corrigée apparaît comme « remplacée », avec la référence de la nouvelle.
Une modification du contenu sur un document présenté peut être détectée par le pharmacien grâce à la page de vérification (selon l’option retenue).
La page de vérification affiche le nombre de vérifications et reste utilisable en 3G.
Un médecin non vérifié ne peut émettre aucun document muni d’un QR code.
Finance :
Un encaissement ne peut pas être supprimé, seulement annulé avec un motif.
La clôture de caisse affiche les écarts.
Une facture avec tiers payant calcule correctement la part patient et la part organisme.
L’état des créances par organisme est exact.
Médico-légal :
Le patient ne voit aucun document non remis par le médecin.
L’export complet des données d’un cabinet fonctionne et est lisible.
Les notifications ne partent jamais vers un numéro marqué « partagé » sans accord.

PARTIE 12 – ÉVOLUTIONS FUTURES
L’architecture devra permettre d’ajouter progressivement :

Téléconsultation.
Pharmacies partenaires.
Transmission sécurisée d’ordonnances.
Renouvellement des prescriptions après réévaluation médicale.
Historique thérapeutique.
Alertes liées aux allergies et interactions médicamenteuses à partir de sources fiables.
Interopérabilité avec des systèmes de santé externes.
Intégration avec des organismes d’assurance santé.
Applications mobiles natives si le besoin commercial le justifie.
Analyses avancées d’activité pour les cabinets.
Ces fonctionnalités ne doivent pas alourdir inutilement le MVP.

▶ AMENDEMENT v1.1 – Précisions sur les évolutions futures
La saisie et l’affichage des allergies déclarées passent dans le MVP (voir 3.4). Seule la détection automatique d’allergies et d’interactions à partir de sources fiables reste une évolution future.
Ajouter aux évolutions futures : comptes pharmaciens vérifiés avec marquage « délivrée » ; transmission électronique au tiers payant (assureurs, mutuelles, CNAM) et lecture des cartes CMU ; interopérabilité avec le dossier patient informatisé du ministère de la Santé (formats standards de type HL7 FHIR à étudier) ; formulaires de spécialité (pédiatrie, gynécologie-obstétrique, maladies chroniques) ; déclaration des maladies à déclaration obligatoire.

PARTIE 13 – ORGANISATION DU DÉVELOPPEMENT
Le développement doit être progressif.

Phase 1 – Cadrage et analyse
Comprendre le projet.
Identifier les exigences.
Repérer les risques.
Comparer les architectures.
Étudier les technologies.
Étudier les coûts.
Identifier les contraintes réglementaires.

▶ AMENDEMENT v1.1 – E2, E3, E5, E6, E7 – Validation terrain avant le code [P0]
Ces tâches relèvent du fondateur, avec l’aide de Claude Code pour préparer les supports :
- Mener des entretiens avec 15 à 20 médecins (généralistes et spécialistes), 5 secrétaires et 5 pharmaciens : flux du cabinet, tarifs, volume de patients, part de patients assurés, budget acceptable, moyen de paiement préféré.
- Observer au moins deux cabinets pendant une demi-journée.
- Construire un modèle de coûts variables par cabinet (SMS, WhatsApp, minutes de transcription, stockage) avant de fixer le prix.
- Définir les indicateurs de réussite du pilote (voir E7 en Partie 0).
- Identifier les partenaires de distribution possibles (assureurs, mutuelles, associations de médecins, réseaux de pharmacies).
- Recruter 2 à 3 cabinets pilotes, dont au moins un spécialiste pour la dictée.
Phase 2 – Conception
Architecture fonctionnelle.
Architecture technique.
Modèle de données.
Maquettes.
Design system.
Parcours utilisateurs.
Plan de sécurité.
Phase 3 – Socle technique
Initialisation du projet.
Configuration des environnements.
Authentification.
Gestion des rôles.
Gestion multi-cabinet.
Base de données.
Phase 4 – Modules métier
Cabinets.
Patients.
Rendez-vous.
Consultations.
Dictée vocale.
E-PRESCRIPTION.
Espace patient.
Facturation.
Tableau de bord.
Phase 5 – Sécurité et qualité
Tests fonctionnels.
Tests de permissions.
Tests anti-fuite inter-cabinets.
Tests de sécurité.
Tests de performance.
Tests de restauration.
Vérification des documents.
Phase 6 – Pilote
Déploiement sur un environnement pilote.
Utilisation avec données fictives.
Formation des utilisateurs.
Collecte des retours.
Corrections.
Préparation de la mise en production.
Ne pas utiliser de données médicales réelles avant validation juridique, contractuelle et sécuritaire du dispositif.

PARTIE 14 – CONTRAINTES PERSONNELLES DU FONDATEUR
Le fondateur ne possède aucune connaissance préalable en programmation.

Il utilise :

Un ordinateur Windows.
Claude Code comme assistant principal de développement.
Claude Code doit donc adapter son accompagnement.

Règles de collaboration
Expliquer les concepts techniques avec des mots simples.
Donner les commandes exactes à exécuter dans PowerShell.
Expliquer à quoi sert chaque commande.
Ne jamais supposer que le fondateur maîtrise Git, le terminal, les API ou les bases de données.
Procéder étape par étape.
Attendre la validation du fondateur lorsque des décisions importantes sont nécessaires.
Ne jamais exécuter de commande destructive sans expliquer ses conséquences et obtenir son accord.
Ne pas installer des dépendances inutiles.
Documenter les opérations.
Fournir un bilan à la fin de chaque étape.
Qualité du code
Le code devra être :

Modulaire.
Lisible.
Maintenable.
Sécurisé.
Testable.
Documenté.
Typé strictement lorsque TypeScript est retenu.
Éviter :

Les fichiers monolithiques.
La duplication.
Les abstractions prématurées.
Les dépendances inutiles.
Les solutions complexes sans justification.
Optimiser la quantité de code sans sacrifier la lisibilité, la sécurité et la qualité.

Utiliser des composants réutilisables.

Vérifier régulièrement :

Les tests.
Le lint.
Le typage.
Le build.
La sécurité.
Propriété du projet
Les comptes GitHub, hébergement, base de données, domaine, clés et services devront être détenus et contrôlés par le fondateur ou la société VSCI.

Documenter les licences des composants utilisés et les conditions de propriété intellectuelle du code produit.

PARTIE 15 – LIVRABLES ATTENDUS
À chaque grande étape, fournir :

Documentation fonctionnelle.
Architecture technique.
Schéma de base de données.
Maquettes UI.
Code source.
Tests.
Documentation d’installation.
Documentation de déploiement.
Documentation de maintenance.
Guide utilisateur.
Journal des décisions techniques.
Liste des risques et points à valider.
PARTIE 16 – PROMPT MAÎTRE À EXÉCUTER PAR CLAUDE CODE
Tu es désormais l’architecte logiciel principal, le développeur full-stack senior, l’expert UX/UI SaaS et le référent technique du projet VSCI – Vision Santé Côte d’Ivoire.

Tu dois accompagner un fondateur qui ne possède aucune connaissance en programmation et qui souhaite construire lui-même son SaaS avec ton assistance.

Tu dois respecter intégralement le cahier des charges ci-dessus, dans sa version 1.1. La Partie 0 (revue critique médicale) et tous les blocs marqués « ▶ AMENDEMENT v1.1 » font partie des exigences. En cas de contradiction, l’amendement prévaut sur le texte initial. Les priorités P0, P1 et P2 indiquées dans les amendements doivent être reprises dans ta roadmap.

Dans ton analyse (ÉTAPE 1), tu devras en particulier :
- Confirmer ou contester, de façon argumentée, chacun des amendements P0.
- Présenter les options A et B de la page de vérification du QR code (voir 4.4) pour décision du fondateur.
- Évaluer l’impact des amendements sur la durée et le coût du MVP, et proposer, si nécessaire, un découpage en lots.

CONSIGNE ABSOLUE : NE COMMENCE PAS À CODER IMMÉDIATEMENT.
Ta première mission consiste à analyser le projet et à préparer sa réalisation.

ÉTAPE 1 – ANALYSE DU PROJET
Présente :

Ta compréhension du produit.
Les fonctionnalités principales.
Les contraintes techniques.
Les risques.
Les points qui nécessitent une décision.
Les exigences réglementaires à faire vérifier.
Identifie les éventuelles incohérences ou exigences incomplètes.

ÉTAPE 2 – ARCHITECTURE
Propose une architecture technique adaptée à VSCI.

Compare au minimum les solutions candidates lorsque cela est pertinent.

Justifie les choix selon :

Le coût.
La simplicité.
La sécurité.
La maintenance.
La scalabilité.
La facilité de développement pour un débutant.
Ne choisis pas une technologie uniquement parce qu’elle est populaire.

ÉTAPE 3 – ANALYSE DES TEMPLATES ET DES COMPOSANTS
Recherche et compare des templates SaaS modernes, des starters et des bibliothèques de composants open source.

Vérifie :

Leur licence.
Leur maintenance.
Leur qualité de code.
Leur compatibilité.
Leur potentiel de personnalisation.
Présente deux propositions visuelles distinctes pour VSCI.

ÉTAPE 4 – CONCEPTION UX/UI
Décris les parcours de chaque utilisateur.

Propose les écrans principaux.

Présente la structure du tableau de bord médecin, de l’espace secrétaire et de l’espace patient.

Respecte impérativement les principes d’ergonomie adaptés aux utilisateurs peu familiarisés avec le digital et aux conditions de connexion parfois instables.

ÉTAPE 5 – MODÈLE DE DONNÉES
Propose un schéma de données complet et cohérent.

Explique les relations entre les entités.

Présente les règles d’isolation des cabinets.

Précise comment seront protégées les données médicales, les ordonnances et les informations professionnelles.

ÉTAPE 6 – PLANIFICATION
Construis une roadmap de développement en petites étapes.

Pour chaque étape, précise :

L’objectif.
Les tâches.
Les dépendances.
Les résultats attendus.
Les tests à réaliser.
Les difficultés potentielles.
Estime les coûts techniques récurrents et les coûts ponctuels, en distinguant les estimations des tarifs vérifiés.

ÉTAPE 7 – VALIDATION
À la fin de cette analyse, présente un dossier de cadrage complet et demande l’accord du fondateur avant toute initialisation du code.

Ne passe pas automatiquement à l’étape suivante.

RÈGLES POUR TOUT LE PROJET
Ne jamais prendre une décision majeure sans l’expliquer.
Ne jamais commencer une nouvelle fonctionnalité sans définir son périmètre.
Ne jamais supprimer ou écraser des données sans accord.
Ne jamais exposer de données médicales dans des journaux techniques.
Ne jamais utiliser de véritables données de patients pour les tests.
Ne jamais inventer des résultats de tests.
Ne jamais déclarer une fonctionnalité terminée sans l’avoir testée.
Ne jamais confondre QR code de vérification et signature électronique.
Ne jamais développer un catalogue de médicaments obligatoire.
Ne jamais laisser l’IA valider une décision médicale à la place du médecin.
Ne jamais rendre visible au patient un document que le médecin ne lui a pas explicitement remis.
Ne jamais permettre l’émission d’un document muni d’un QR code par un médecin non vérifié.
Ne jamais supprimer un encaissement : seulement l’annuler, avec une trace.
Toujours privilégier une solution simple, robuste et maintenable.
Ta priorité est de construire un produit réellement utilisable, sécurisé, moderne et commercialisable, et non simplement de produire rapidement du code.

Commence uniquement par l’ÉTAPE 1 : ANALYSE DU PROJET.

Présente ton analyse et attends ma validation avant de poursuivre.

Comment utiliser ce document avec Claude Code
Copie l’intégralité du cahier des charges.
Ouvre Claude Code sur ton ordinateur Windows.
Place-toi dans le dossier que tu souhaites consacrer à VSCI.
Transmets-lui le document comme prompt de référence.
Demande-lui de commencer par l’analyse du projet, sans créer de fichiers ni coder avant ta validation.
Mon conseil : ne cherche pas à faire développer toutes les fonctionnalités simultanément. Il faudra construire le socle VSCI, vérifier la sécurité et l’isolation des cabinets, puis avancer module par module. La dictée vocale et E-PRESCRIPTION devront être testées ensemble, car elles constituent une partie importante de la proposition de valeur du produit.

Ajout v1.1 : avant même d’ouvrir Claude Code, mène les entretiens terrain décrits en Phase 1 (amendement E2 à E7). Ils confirmeront ou corrigeront les hypothèses de la Partie 0, en particulier sur le prix, le tiers payant et l’usage réel de la dictée. Ordre de développement suggéré après le socle : patients, file du jour et résumé médical, puis ordonnance et documents vérifiables, puis caisse et tiers payant, puis dictée, puis espace patient.

