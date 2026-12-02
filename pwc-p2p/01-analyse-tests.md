# Cycle achats-fournisseurs — analyse des tests de contrôle

Simulation PwC Audit (Forage), ABC Company (cas fictif).

## 1. Objectif et périmètre

Évaluer le fonctionnement des contrôles d'autorisation des achats et identifier d'éventuelles faiblesses de conception. Exercice du 1er juillet 2024 au 30 juin 2025. La feuille de travail indique cinq achats sélectionnés aléatoirement dans le journal de trésorerie. La population complète et la méthode de tirage détaillée ne sont pas disponibles.

## 2. Critères et démarche

La politique achats exige une autorisation préalable du supérieur direct pour les achats à partir de 5 000 USD (associates et senior associates) et 10 000 USD (managers et niveaux supérieurs).

Pour chaque achat : déterminer si une approbation est requise ; rechercher la trace de l'accord dans le portail ; comparer l'approbateur au supérieur prévu dans l'organigramme ; comparer les dates de demande, d'autorisation et de facture. La date de facture sert d'indicateur de la date d'achat dans le cas pédagogique ; en mission réelle, la date d'engagement serait à confirmer par le bon de commande ou une autre preuve appropriée.

## 3. Résultats

| Attribut | Conformes | Exceptions | Non applicable |
|---|---:|---:|---:|
| Trace de l'autorisation | 4 | 0 | 1 |
| Approbateur habilité | 3 | 1 | 1 |
| Autorisation antérieure à l'achat | 3 | 1 | 1 |

Deux opérations sur quatre soumises à approbation présentent une exception (50 % de cet échantillon, non extrapolable à la population). Voir la [feuille détaillée](02-feuille-tests.csv).

### Exception 1 — Worldwide Computers (10 500 USD)

Demande le 2 septembre 2024, approbation le 4 septembre, facture le 6 septembre. L'approbation existe et précède l'achat, mais ne provient pas du supérieur direct prévu. Le walkthrough attribue cette divergence à une réaffectation de personnel non répercutée à temps dans le portail. Cette explication reste à corroborer par les historiques RH et IT.

**Risque :** dépenses approuvées par une personne non habilitée. **Recommandation proposée :** synchroniser les changements d'affectation RH avec le portail et contrôler les droits d'approbation après chaque changement.

### Exception 2 — Brownstone Restaurant (12 500 USD)

Facture le 10 novembre 2024, demande le 17 novembre, approbation le 18 novembre. L'autorisation est postérieure de huit jours à la facture. Le walkthrough mentionne l'urgence de la réservation comme explication ; elle ne dispense pas de respecter la politique.

**Risque :** engagement de dépenses sans autorisation préalable. **Recommandation proposée :** contrôle bloquant avant engagement, avec procédure d'exception documentée et autorisée.

## 4. Conclusion et suite à donner

Les deux exceptions signalent des faiblesses dans le dispositif d'autorisation. Elles ne prouvent pas une fraude, une perte de 23 000 USD ou une anomalie significative dans les comptes. Il convient de corroborer les explications, examiner les changements de droits et d'affectation, étendre les tests selon le risque et ajuster la nature et l'étendue des procédures substantives si nécessaire. Aucune opinion d'audit n'est émise.

## Sources de travail (non redistribuées)

Politique achats ABC, factures des cinq fournisseurs, captures du portail, feuille personnelle de tests, feuille de résultats de référence et documentation du walkthrough. Certaines cellules de dates de la feuille personnelle ne concordaient pas avec les pièces : les dates de la feuille synthétique ont été vérifiées dans les factures et le portail.
