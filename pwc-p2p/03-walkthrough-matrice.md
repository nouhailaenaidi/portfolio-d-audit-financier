# Walkthrough et matrice risques-contrôles

## Compréhension du processus

```mermaid
flowchart TD
  A[Besoin d'achat] --> B{Seuil d'autorisation atteint ?}
  B -- Non --> H[Achat selon la politique]
  B -- Oui --> C[Saisie dans le portail]
  C --> D{Champs obligatoires complets ?}
  D -- Non --> C
  D -- Oui --> E[Transmission au supérieur désigné]
  E --> F{Décision du superviseur}
  F -- Refus --> G[Notification et archivage du refus]
  F -- Accord --> I[Notification et archivage de l'accord]
  I --> H
```

Schéma de synthèse du processus attendu, reconstitué à partir du walkthrough. Il ne représente pas un blocage informatique effectif de l'achat : cette absence de blocage est précisément une faiblesse relevée.

## Matrice analytique

| Risque | Contrôle décrit | Constat / preuve | Test complémentaire proposé |
|---|---|---|---|
| Politique obsolète ou mal connue | Revue annuelle, approbation par la direction financière et formation | Décrit lors du walkthrough | Obtenir approbation, historique de diffusion et attestations |
| Demande incomplète | Validation automatique des champs obligatoires | Décrit et illustré dans la documentation du portail | Rejouer une demande incomplète et vérifier le rejet |
| Approbateur non habilité | Routage par organigramme ; mise à jour RH/IT | Exception 1 constatée | Rapprocher historiques RH et droits dans le portail, tester les changements en cours d'année |
| Achat avant accord | Politique et formation ; approbation préalable attendue | Exception 2 constatée ; absence de blocage identifié | Comparer dates d'engagement et d'approbation, examiner les exceptions |
| Perte ou modification de justificatifs | Archivage automatique et verrouillage des décisions | Déclaré par le contact du cas | Contrôler accès, rétention et impossibilité de modification |
| Fournisseur non approprié | Revue du fournisseur dans la demande | Pas de liste formelle de fournisseurs approuvés selon le walkthrough | Examiner les contrôles de référencement et les conflits d'intérêts |

## Suivi

Demander aux équipes RH, IT et audit interne les preuves de mise à jour de l'organigramme, les journaux de maintenance et de tests du portail, et les résultats des revues internes. La compréhension du processus et les déclarations du contact ne suffisent pas à conclure à l'efficacité opérationnelle de tous les contrôles.

La matrice ci-dessus est une synthèse reconstruite à partir de la documentation complétée ; le fichier Excel de matrice fourni ne contenait pas de descriptions complétées.
