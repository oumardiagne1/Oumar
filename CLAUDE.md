# VSCI – Vision Santé Côte d'Ivoire

SaaS de gestion de cabinets médicaux indépendants (Côte d'Ivoire, puis Afrique francophone).
Référence fonctionnelle complète : `docs/VSCI Cahier des charges v1.1.md`.
La Partie 0 et les blocs « ▶ AMENDEMENT v1.1 » font partie des exigences ; en cas de contradiction, l'amendement prévaut.

## Avec qui tu travailles
- Le fondateur ne programme pas. Il travaille sous Windows, dans VS Code et PowerShell.
- Parle-lui en français simple. Explique chaque concept technique en une ou deux phrases.
- Avant toute commande, dis à quoi elle sert. Donne les commandes PowerShell exactes.
- Procède par petites étapes. Attends sa validation pour toute décision importante.
- Termine chaque tâche par un bilan court : fait, testé, décidé, reste à faire, risques.

## Façon de travailler
- Une tâche à la fois. Commence toujours par un plan et attends la validation avant de modifier des fichiers.
- Une branche Git par tâche. Jamais de modification directe de `main`.
- Ordre pour toute fonctionnalité : migration de base de données → règles RLS → tests → logique serveur → interface.
- Avant de dire qu'une tâche est terminée : tests, lint, vérification des types (`tsc --noEmit`) et build doivent passer. Ne jamais inventer un résultat de test.
- Consigne les décisions techniques dans `docs/decisions.md` et les bilans dans `docs/journal.md`.

## Pile technique (à confirmer pendant le cadrage, voir docs/)
- Next.js (App Router), React, TypeScript en mode strict, Tailwind CSS.
- Supabase : PostgreSQL, Auth, Storage, RLS. Migrations versionnées dans `supabase/migrations/`.
- Validation des données avec un schéma côté serveur (ex. Zod). Tests unitaires et d'intégration, tests de bout en bout pour les parcours clés.
- N'ajoute aucune dépendance sans expliquer pourquoi, et vérifie sa licence et sa maintenance.

## Règles non négociables
- Aucune donnée réelle de patient. Uniquement des données fictives, générées par script.
- Isolation des cabinets : chaque table métier porte l'identifiant du cabinet, a des règles RLS et un test qui prouve qu'un autre cabinet ne peut ni lire ni modifier ses données. Ne jamais se contenter de masquer dans l'interface.
- Permissions toujours vérifiées côté serveur.
- Secrets uniquement dans `.env.local` (exclu de Git). Ne jamais lire, afficher ni committer un fichier `.env*`. La clé `service_role` n'est jamais utilisée côté navigateur.
- Aucune donnée médicale dans les journaux techniques, les messages d'erreur ou les URL.
- Rien de destructeur sans accord explicite (suppression de fichiers, réinitialisation de base, `git push --force`, `git reset --hard`) : explique les conséquences et attends « oui ».
- L'IA de transcription ne fait que transcrire. Elle ne complète jamais un symptôme, un diagnostic, un médicament, une dose ou une durée. Nombres, unités et médicaments dictés sont surlignés et validés ligne par ligne par le médecin.
- Le QR code est une vérification documentaire, jamais une signature électronique.
- Pas de catalogue central de médicaments : seulement les favoris et modèles personnels du médecin.
- Le patient ne voit que les documents que le médecin lui a explicitement remis.
- Aucun document muni d'un QR code émis par un médecin non vérifié.
- Un encaissement ne se supprime jamais : il s'annule, avec motif et trace.

## Interface
- Mobile-first, pages légères, utilisable en 3G, sauvegarde automatique des saisies, états de chargement et d'erreur explicites.
- Libellés en français courant, formulaires courts, au plus 3 clics pour une action courante.
- Pas de graphiques décoratifs, de dégradés gratuits ni de glassmorphism.

## Commandes utiles
- `npm run dev` : lancer l'application en local.
- `npm test`, `npm run lint`, `npm run build` : vérifications avant commit.
