# Décisions techniques VSCI

Ce registre reprend les décisions prises pendant le cadrage. Il distingue une décision définitive, une décision provisoire et une décision reportée.

## Définitives

| Décision | Statut | Justification | Prochaine action |
|---|---|---|---|
| Utiliser Next.js avec React, TypeScript strict et App Router | Définitive pour le développement | Framework adapté à une application web responsive, aux mutations serveur et au référencement limité requis par VSCI | Créer le socle technique après validation finale de l’architecture |
| Utiliser Supabase avec PostgreSQL | Définitive pour le développement | PostgreSQL convient aux données relationnelles et à l’audit ; Supabase fournit Auth, RLS, Storage et migrations | Configurer trois environnements séparés |
| Utiliser Vercel | Définitive pour le développement | Hébergement simple à administrer pour une application Next.js | Ne pas considérer Vercel comme hébergement final des données réelles avant avis juridique |
| Utiliser des données fictives | Définitive | Aucun patient réel ne doit être utilisé avant les validations juridique, contractuelle et technique | Fournir des jeux de données fictifs uniquement |
| Les mutations utilisent des Server Actions | Définitive | Elles simplifient les actions React tout en conservant la logique côté serveur | Ajouter Zod, permissions, RLS et tests à chaque mutation |
| Chaque mutation valide les données côté serveur | Définitive | Les vérifications navigateur ne suffisent pas | Utiliser des schémas Zod et des validations métier explicites |
| Chaque mutation vérifie les permissions côté serveur | Définitive | Les rôles et appartenance aux cabinets doivent être contrôlés par le serveur | Appliquer les rôles au niveau API, base de données et stockage |
| Chaque table métier porte cabinet_id | Définitive | Cette règle permet l’isolation logique des cabinets | Tester chaque nouvelle table avec deux cabinets fictifs |
| Les secrets restent hors du dépôt | Définitive | Les clés ne doivent pas être publiques ou enregistrées dans les fichiers suivis | Maintenir .gitignore et utiliser des variables séparées par environnement |
| Aucun encaissement n’est supprimé | Définitive | Un encaissement est annulé, motivé et tracé | Implémenter la création d’un événement d’annulation |
| Le patient ne voit que les documents remis | Définitive | Les notes et résultats ne sont accessibles que selon l’action explicite du médecin | Tester chaque document remis et non remis |
| Aucun QR code avant vérification du médecin | Définitive | Un faux médecin ne doit pas produire de documents vérifiables | Bloquer l’émission au niveau serveur |
| Aucun catalogue central de médicaments | Définitive | Les favoris, modèles et prescriptions restent propres aux médecins | Limiter les données d’aide à l’usage personnel ou au cabinet autorisé |
| Les tests anti-fuite couvrent aussi Storage | Définitive | Une politique RLS seule ne protège pas nécessairement les objets du stockage | Ajouter les tests directs d’objets à la recette |

## Provisoires

| Décision | Statut | Justification | Décision finale attendue |
|---|---|---|---|
| Hébergement de toute donnée réelle | Provisoire | L’hébergement doit être analysé juridiquement avant toute donnée réelle | Avant le pilote avec données réelles |
| Région Supabase eu-west-1, Ireland | Provisoire | Première région européenne proposée comme solution proche pour les tests | Mesurer la latence depuis Abidjan et confirmer la disponibilité dans Supabase |
| Région Vercel européenne | Provisoire | Une région proche limite la latence de l’application | Choisir après mesure réelle et validation des données |
| Page de vérification anonyme | Provisoire | L’accès doit fonctionner simplement pour un pharmacien avec le QR code | Décision finale en séance 5 |
| Préférence pour l’option B du QR code | Provisoire | Le code court limite l’exposition de l’ordonnance à une personne disposant du document papier | Valider la limite des tentatives et la facilité d’usage en séance 5 |
| Limitation des tentatives sur la page QR | Provisoire | Elle protège contre les recherches abusives | Définir les seuils, délais et conduite à tenir |
| Conservation hors ligne limitée à 72 heures | Provisoire | Les saisies non envoyées peuvent être conservées brièvement en cas de coupure | Valider l’implémentation de chiffrement local et les tests de suppression |
| Effacement local à l’envoi, à la déconnexion ou après 72 heures | Provisoire | Cette règle limite le risque sur un appareil partagé | Implémenter les deux déclencheurs et vérifier leur opération |
| Chiffrement local des saisies non envoyées | Provisoire | Les données locales sont considérées comme sensibles | Choisir une méthode compatible avec le navigateur et avec les contraintes du navigateur |
| Durée de conservation des brouillons locaux | Provisoire | 72 heures maximum est préférable pour l’appareil | Documenter dans les paramètres de confidentialité |
| Sauvegardes PostgreSQL et fichiers | Provisoires techniquement | Elles sont nécessaires dès les tests de restauration | Choisir les options exactes selon l’hébergement définitif |

## Reportées

| Décision | Statut | Justification | Étape prévue |
|---|---|---|---|
| Fournisseur de transcription | Reportée | Le coût, la qualité, la sécurité et le traitement des données doivent être comparés | Étapes 10 et 11 |
| Sous-traitants étrangers | Reportée | Les transferts internationaux nécessitent un avis juridique | Étape 11 |
| Hébergement définitif des données de santé | Reportée | Le conseil juridique doit préciser l’hébergement autorisé | Avant toute donnée réelle |
| Fournisseur SMS | Reportée | Le prix et la neutralité des notifications doivent être validés | Étapes 10 et 11 |
| Fournisseur WhatsApp Business | Reportée | Les coûts, conditions et consentements nécessitent une validation | Étapes 10 et 11 |
| Localisation juridique des données | Reportée | Elle dépend du cadre ivoirien et des fournisseurs retenus | Étape 11 |
| Durées exactes de conservation des dossiers | Reportée | Elles doivent être confirmées par le conseil juridique | Étape 11 |
| Réglementation des produits restreints | Reportée | L’ordonnance conforme dépend des textes applicables | Étape 11 |
| Comptes pharmaciens vérifiés | Reportée | Cette évolution concerne une phase après le MVP | Phase post-MVP |
| Intégration technique des assureurs | Reportée | Le MVP utilise les bordereaux sans échange technique | Phase post-MVP |

## Règles transversales

- Ne jamais utiliser de données médicales réelles dans les environnements de développement.
- Ne jamais publier de clés, secrets ou données patient dans Git ou dans les journaux.
- Ne jamais considérer une URL temporaire comme une politique d’autorisation complète.
- Ne jamais déclarer une fonctionnalité terminée sans tests de sécurité, lint, typage et build.
- Ne jamais modifier directement la branche main pour une tâche.
