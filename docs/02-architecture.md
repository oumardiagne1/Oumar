# ÉTAPE 2 - ARCHITECTURE TECHNIQUE

## Décision retenue

L’architecture retenue pour le développement avec des données fictives est :

- Frontend et serveur : Next.js, React, TypeScript strict et App Router.
- Base de données : PostgreSQL hébergé avec Supabase.
- Authentification : Supabase Auth.
- Stockage des fichiers : Supabase Storage avec buckets privés.
- Hébergement de l’application : Vercel.
- Interface : Tailwind CSS et composants réutilisables.
- Validation : schémas Zod côté serveur.
- PDF : génération côté serveur à partir uniquement des données validées.
- Tests : Vitest ou équivalent pour les règles métier, tests d’intégration pour Supabase et Playwright pour les parcours principaux.

Cette décision permet de démarrer rapidement sans administrer directement des serveurs. Elle reste provisoire pour toute donnée réelle : l’hébergement définitif sera choisi avant le pilote avec données réelles, après avis juridique.

## Architecture générale

```mermaid
flowchart LR
    A[Médecin] --> B[Next.js sur Vercel]
    C[Secrétaire] --> B
    D[Infirmier] --> B
    E[Patient] --> B
    F[Pharmacien ou tier autorisé] --> B

    B --> G[Server Actions ou API serveur]
    G --> H[Supabase Auth]
    G --> I[PostgreSQL]
    G --> J[Storage privé]
    G --> K[Service de transcription reporté]
    G --> L[Génération PDF serveur]

    I --> M[Politiques RLS]
    J --> N[Politiques d’objets]
```

Le navigateur ne contient aucune clé administrative Supabase. La clé publique ne donne jamais un droit d’administration. Les clés avec privilèges élevés restent exclusivement côté serveur.

## Server Actions

Les Server Actions sont retenues pour les mutations du MVP, à condition que chacune :

1. Valide les données avec un schéma Zod.
2. Vérifie l’utilisateur authentifié.
3. Vérifie son rôle et son appartenance au cabinet concerné.
4. Vérifie les permissions métier spécifiques.
5. Écrit uniquement dans les tables autorisées.
6. Retourne une erreur neutre sans donnée médicale dans les journaux.
7. Enregistre les événements sensibles dans le journal d’audit.

Une règle visible dans l’interface ne remplace jamais cette vérification. Les opérations sensibles peuvent être maintenues derrière des routes API serveur si elles nécessitent un contrôle ou une orchestration plus explicite.

## Isolation multi-cabinet

Toute donnée métier porte obligatoirement un identifiant `cabinet_id`.

- Une table associe chaque utilisateur aux cabinets auxquels il appartient.
- Les affectations définissent les rôles dans chaque cabinet.
- Chaque mutation vérifie le rôle côté serveur.
- Chaque table métier possède des politiques RLS tenant compte de `cabinet_id`.
- Les sauvegardes, exports et travaux serveur sont filtrés par cabinet.
- Les opérations administratives exceptionnelles sont autorisées, limitées, tracées et protégées contre les accès permanents.

## Isolation du stockage des fichiers

Chaque bucket doit être privé par défaut. Les fichiers ne doivent pas être accessibles par URL publique permanente.

Organisation recommandée :

```text
cabinet/<cabinet_id>/patient/<patient_id>/<document_id>/<nom_fichier>
```

Les exceptions doivent être explicites et limitées :

- Une URL signée temporaire pour un document remis au patient.
- Une durée courte pour les documents sensibles.
- Une vérification du rôle, du patient, du cabinet et du statut « remis » avant création de l’URL.
- L’usage du cabinet comme préfixe obligatoire, pas seulement comme métadonnée.

## Tests anti-fuite sur les fichiers

Les tests ne doivent pas être limités aux tables PostgreSQL. Ils doivent couvrir directement les objets du stockage.

À chaque changement de règle de stockage, exécuter au moins :

1. Deux cabinets fictifs A et B.
2. Un objet appartenant au cabinet A.
3. Une lecture directe depuis une URL publique ou un chemin prévisible sans session : résultat interdit.
4. Une lecture avec l’utilisateur du cabinet B : résultat interdit.
5. Une lecture avec une URL signée créée pour le cabinet B : résultat interdit.
6. Une modification ou suppression avec l’utilisateur du cabinet B : résultat interdit.
7. Une modification avec une secrétaire : résultat interdit si la secrétaire n’a pas ce droit.
8. Une lecture ou génération d’URL par un médecin autorisé du cabinet A : résultat autorisé uniquement pour les documents permis.
9. Une URL temporaire expirée : résultat interdit.
10. Une URL temporaire créée puis les rôles changés : la nouvelle autorisation est vérifiée à chaque accès.
11. Un document confidentiel renforcé : seul le médecin auteur peut y accéder.
12. Un document non remis : aucun accès patient, aucune URL et aucune notification contenant son contenu.
13. Une tentative avec un identifiant prévisible : résultat interdit.
14. Une recherche ou une liste d’objets depuis un autre cabinet : aucun résultat.

Ces tests doivent utiliser des données fictives et vérifier les réponses HTTP, les événements d’audit et l’absence de fuite dans les journaux.

Une URL signée constitue une autorisation limitée dans le temps. Elle ne corrige pas une politique RLS ou une politique d’objet insuffisante.

## Sauvegarde, restauration et réversibilité

L’architecture doit prévoir :

- Sauvegardes chiffrées automatisées de PostgreSQL.
- Point-in-time recovery si cette option reste disponible dans la région choisie.
- Sauvegardes séparées des objets sensibles du stockage.
- Exports de documents lisibles par patient.
- Exports structurés des données métier du cabinet.
- Vérification régulière que les fichiers et les métadonnées peuvent être restaurés ensemble.
- Tests de restauration dans un environnement séparé.
- Documentation du temps maximal de récupération.
- Procédures de restauration qui ne réécrivent pas les données réelles de production pendant les tests.

La stratégie définitive doit être validée avant toute donnée réelle. Les tests de restauration peuvent être exécutés pendant les phases de développement avec des données fictives.

## Les trois environnements

### Développement

- Données fictives exclusivement.
- Authentification locale ou dédiée aux tests.
- Identifiants séparés des recettes et de la production.
- Migration appliquée uniquement avec un outil versionné.
- Journalisation limitée aux événements nécessaires.
- Aucun stockage de données médicales réelles.

### Recette

- Reproduction des règles de production.
- Données fictives uniquement.
- Test des rôles, RLS, Storage, PDF, QR code, caisse, restauration et parcours utilisateurs.
- Validation avant toute migration vers la production.
- Possibilité de retour arrière.

### Production

- Pas de données réelles avant validation juridique, contractuelle, technique et sécuritaire.
- Secrets distincts des deux autres environnements.
- Sauvegardes chiffrées activées.
- Journalisation contrôlée sans donnée médicale.
- Surveillance et procédure d’incident.
- Déploiement depuis la branche validée uniquement.

Les migrations PostgreSQL restent versionnées et doivent être applicables dans les trois environnements dans le même ordre.

## Région de développement

Proposition provisoire : **Supabase eu-west-1**, région AWS Ireland.

Avantages :

- Généralement proche de l’Afrique de l’Ouest comparée aux régions américaines ou asiatiques.
- Bon écosystème de stockage, réseau et services associés.
- Régions européennes compatibles avec une architecture adaptée aux exigences futures.

Inconvénients :

- Latence supérieure à une région réelle située en Afrique de l’Ouest.
- Disponibilité exacte à confirmer dans la console Supabase au moment du projet.
- La localisation européenne doit être validée juridiquement pour les données de santé.
- Il faut mesurer la latence réelle depuis Abidjan.

Option pour l’application : **Vercel fra1 ou une région européenne disponible**, sous réserve des données réellement hébergées et des règles applicables.

La région finale reste non choisie. Aucun environnement réel ne pourra être déclaré conforme sans avis juridique et test de latence depuis le territoire d’usage.

## Gestion hors ligne limitée

Pour limiter les données médicales sur l’appareil :

- Seules les saisies non envoyées peuvent être conservées localement.
- Le contenu local est chiffré.
- L’effacement automatique intervient dès l’envoi réussi.
- L’effacement intervient aussi à la déconnexion.
- Toute donnée locale est automatiquement supprimée après 72 heures maximum.
- Les dossiers, fichiers PDF, ordonnances complètes et historiques ne sont pas téléchargés pour consultation hors ligne.
- L’audio est traité avec la même protection provisoire, limité au minimum nécessaire.
- Toute synchronisation confirme l’authentification, le cabinet, les permissions et l’intégrité des données.
- Aucun audio ou dossier sensible n’est conservé indéfiniment sur l’appareil.

Une procédure dégradée doit rester documentée pour une panne totale : document papier saisie différée, avec date réelle de prescription.

## Détails provisoires ou reportés

- Page QR : MVP anonyme avec limitation des tentatives ; l’option B avec code court est retenue comme préférence. Décision finale en séance 5.
- Hébergement réel : provisoire jusqu’à décision juridique avant toute donnée réelle.
- Transcription : fournisseur, coût, sécurité et localisation reportés aux étapes 10 et 11.
- Sous-traitants étrangers : avis juridique nécessaire avant sélection.
- SMS et WhatsApp : choix et coûts reportés aux étapes 10 et 11.

## Comparaison des choix secondaires

Django/PostgreSQL offre des règles serveur explicites, mais ajoute l’administration d’un serveur et une structure plus lourde pour ce projet.

Firebase simplifie l’authentification, mais son modèle NoSQL est moins naturel pour les versions d’ordonnances, les factures, les journaux et les règles inter-cabinet.

Ils ne sont pas retenus pour le MVP.
