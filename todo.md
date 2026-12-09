# ✅ todo.md — FAB Copilot, état vivant
> Tâches réellement ouvertes après nettoyage FAB-CLOSE-001. Historique antérieur : `sauvegarde.md`.

## Release v0.4.0
- [x] Intégrer FAB-IMMUTABLE-001, FAB-ANDROID-SIGN-001, FAB-CLOSE-001, FAB-APK-TEMP-001 et FAB-REL-001.
- [x] Remplacer la dépendance à un tag manuel par `release-version.txt` + création du tag dans GitHub Actions.
- [x] Archiver les anciennes missions/tâches/incidents dans `sauvegarde.md` et nettoyer les vues actives.
- [x] Merger sur `main` et obtenir une validation de fin de chaîne matérialisée par `verified-v0.4.0`.
- [x] Vérifier la Release `v0.4.0`, le ZIP et son SHA-256 : le workflow a re-téléchargé les assets, validé le checksum et créé `verified-v0.4.0`.
- [ ] Faire confirmer par Fab la réimportation/activation de la skill v0.4.0 dans ChatGPT.

## Validation future utile
- [ ] Lors d'un prochain projet consommateur, vérifier l'application réelle de FAB-MEM-004, FAB-APK-TEMP-001 et du registre IMMUTABLE sans perte d'information.

## FAB-OMEGA-001 — expérimentation Six Oméga
- [x] Définir méthode, carte et point d'entrée de la skill sur branche expérimentale.
- [x] Vérifier par relecture GitHub les cartes et points d'entrée Djipie et JPilot (SO-FAB-003).
- [x] Ajouter CAAP et réaliser un premier exercice rétrospectif de distinction d'opérations (SO-FAB-002).
- [ ] Vérifier l'application réelle de CAAP à la prochaine mission significative.
- [ ] Comparer avec/sans Six Oméga sur scénarios identiques : cap, acquis, preuves, réouverture motivée, contexte/temps et liberté d'exploration ; conserver les traces.
- [ ] Après bilan et décision de Fab, intégrer à la version distribuée si validé. La release v0.4.0 reste la référence de production.
