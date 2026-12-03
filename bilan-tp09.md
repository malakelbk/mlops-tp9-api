# TP09 - Bilan

## Mesures (etapes 6 et 7)
| Mesure                          | req/s | mediane    | p95        |
|---------------------------------|-------|------------|------------|
| Modele charge une seule fois    | 16    | 62.0 ms    | 72.7 ms    |
| Modele recharge a chaque appel  | 5     | 200.7 ms   | 274.5 ms   |
| 1 processus, 20 clients         | 17    | 1139.9 ms  | 1634.5 ms  |
| 2 processus, 20 clients         | 30    | 656.2 ms   | 1054.2 ms  |

## Securite (etapes 9 a 16)
| Pratique             | Attaque            | Brouillon                               | Version securisee                          |
|----------------------|--------------------|-----------------------------------------|--------------------------------------------|
| 1 HTTPS              | espion             | cle "admin" et dossier lus en clair     | octets chiffres illisibles, reponse 200    |
| 2 Cle d'API          | dictionnaire       | cle trouvee en 11 essais ("admin")      | 14 essais, tous 401                        |
| 3 Secrets            | docker history     | k3y-ex3mple-2026 visible (history, env) | aucune cle dans l'image                    |
| 4 Validation         | entrees piegees    | 200 sur donnees absurdes, 500 sinon     | 422 sur les 6 pieges                       |
| 5 Limite de debit    | 100 requetes       | 100 x 200                               | 60 x 200, 40 x 429                         |
| 6 Erreurs discretes  | montant = abc      | 500, trace de 5636 caracteres           | 422 (151 caracteres) ; brouillon corrige : 21 caracteres |
| 7 Sans privileges    | touch dans models/ | root, modele_pirate.pkl cree            | app, Permission denied                     |
| 8 Journal            | lecture des logs   | cle et donnees client ecrites en clair  | id, version, proba, duree ; 401/422/429 visibles |