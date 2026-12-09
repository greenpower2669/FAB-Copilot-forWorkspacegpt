# Six Oméga — carte des cycles FAB-Copilot
Méthode : [référence](skills/fab-copilot/references/six-omega.md). Les résultats des projets restent dans leurs dépôts. Index léger ; les cycles détaillés peuvent être archivés avec provenance et liens.

| ID | Parent | Cap / critère | Référence et hypothèse | Observation / preuve | État / décision / réouverture |
| --- | --- | --- | --- | --- | --- |
| SO-FAB-001 | — | Stabiliser le cap et la continuité tout en préservant l'initiative | FAB-Copilot v0.4.0 ; hypothèse : recentrage proportionné + carte des cycles | Demande explicite de Fab, 09/12/2026 ; méthode documentée sur la branche expérimentale | Prototype documentaire ; évaluer sur des tâches identiques, mesurer coût et régressions |
| SO-FAB-002 | SO-FAB-001 | Distinguer projection pure, restitution et criblage | Scénario de régression PrimeMax relaté par Fab, 09/12/2026 ; exemple de test, non audit des mesures historiques | Le contrat proposé exige des opérations distinctes, des données identiques pour comparer et une preuve d'exécution avant qualification | Test de scénario à réaliser ; les résultats du projet restent à vérifier dans PrimeMax |
 
États possibles : hypothèse, en cours, avancée, stable, régression, mixte, inconclusif, abandonné, suspendu, intégré. Les statuts et motifs sont datés ; une réouverture crée un cycle relié au parent. Les observations sans preuve indépendante restent explicitement non vérifiées.

## SO-FAB-002 — premier exercice sur scénario, 09/12/2026
- C: restituer les premiers depuis l'archive | A: représentation affine deux rails, format historique à préserver | A: scénario proposé mesure seulement la projection sur index synthétiques | P: le périmètre annoncé ne comprend pas la lecture/reconstruction de l'archive → correction : étiqueter cette mesure « projection seule », puis comparer la restitution intégrale sur une archive identifiée, avec traces et conditions identiques.
- Qualification : le format CAAP rend l'écart explicite dans cet exercice rétrospectif ; aucun nouveau benchmark PrimeMax exécuté et aucune efficacité comparative démontrée.
- Réouverture : la projection seule reste une expérience utile si l'objectif est d'isoler son coût.

## SO-FAB-003 — vérification de diffusion documentaire
- C: rattacher les trois mémoires à la méthode | A: dépôts et points d'entrée existants | A: relecture GitHub des deux cartes et points d'entrée | P: Djipie et JPilot contiennent chacun un lien vers la branche expérimentale et leur carte locale ; commits confirmés Djipie `1dd5cc9e9b0d5789f9c2c8d3b5f54d428c670d53`, JPilot `258b932193676edcc263eb98eee5e54671a2e6a685717d104de5bc0d5b52a74a`.
- Qualification : intégration documentaire vérifiée ; comportement réel des agents à évaluer.
