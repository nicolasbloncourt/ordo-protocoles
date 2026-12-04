# Ordonnance post-op — fichier du groupe Anesthésie Saint Jean

`groupe.json` contient les réglages communs du groupe pour l'extension « Ordonnance post-op » :
protocoles antalgiques, mots de détection des interventions dans Expert Santé, en-têtes des praticiens.

**Aucune donnée patient** n'est stockée ici.

- Chaque poste relit ce fichier à l'ouverture de l'extension et garde une copie pour les coupures d'internet.
- Un fichier invalide est refusé : les postes gardent la version précédente.
- Pour publier une modification : changer `version` (ex. 1.7 → 1.8), `date`, `auteur`, `note`, puis enregistrer (commit).
- Historique et retour en arrière : onglet « History » de `groupe.json`.

Une mise à jour de l'extension ne modifie jamais ce fichier.
