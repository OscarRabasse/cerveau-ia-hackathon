# Cerveau IA — Hackathon

Maquette animée réalisée pendant le hackathon Mollie × OpenAI du 28 novembre 2026.

**Voir la démo :** https://oscarrabasse.github.io/cerveau-ia-hackathon/

## L'idée

Un « cerveau IA » pour les PME non techniques : une base de contexte sur l'entreprise (identité, offres, équipe, clients, concurrents, ton, règles) à laquelle on branche ensuite n'importe quel agent IA. Il le comprend immédiatement, sans qu'on lui réexplique tout.

## Ce que montre l'animation

1. **Accueil** : l'utilisateur colle simplement l'adresse de son site.
2. **Choix des sources** : l'outil retient les sources utiles selon le type d'entreprise (16 pour un cabinet de conseil B2B).
3. **Scan** : quatre fenêtres lisent en parallèle le site web, LinkedIn, les registres officiels et le web. Chaque information trouvée part dans le bon dossier du cerveau, avec un niveau de confiance (sûr, probable, à vérifier).
4. **Recoupement** : l'outil signale les contradictions entre sources.
5. **Synthèse** : un résumé épuré, puis l'entretien vocal pour compléter ce qu'aucune source publique ne dit.

Boutons « Vitesse » (×1, ×2, ×4) et « Rejouer » pour la présentation.

## Données

L'exemple utilise le cabinet Adapt1 (adapt1solution.com). Les textes affichés viennent de sources publiques consultées le 28 novembre 2026 : site officiel (Firecrawl), page LinkedIn (Monid), Annuaire des Entreprises, Pappers, BODACC, recherche Google, offres d'emploi, DNS publics, Google Maps et Wayback Machine. L'animation rejoue cette collecte ; elle n'interroge rien en direct.

## Fichiers

- [Catalogue des 29 agents](AGENTS-CATALOGUE.md) — missions, données d’entrée et livrables, classés par priorité.
- [Mascottes des agents 01 à 20](assets/mascottes/) — PNG sur fond transparent, ajoutés le 2026-11-28.
- `index.html` : l'animation, en un seul fichier, sans dépendance à installer.
- `donnees/` : les données publiques collectées (réponses brutes LinkedIn, Google Maps, Annuaire des Entreprises, et un récapitulatif des autres sources).
