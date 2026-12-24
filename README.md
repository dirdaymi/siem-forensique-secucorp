# SecuCorp — Gestion des incidents et analyse forensique (SIEM-Forensique)

Projet de fin de module — **Mundiapolis**, 3A CI-INFO-S — Semestre 9 — 2026-2027  
**Société fictive :** SecuCorp · **Équipe :** Abdel-hamid Mahamat LOUKI & Soufiane Majd · **SIEM :** Wazuh

## Contenu du dépôt

| Dossier | Contenu | Livrable |
|---------|---------|----------|
| `00-INDEX.md` | Index du projet et navigation | — |
| `01-Architecture/` | Schéma réseau, valeurs de référence, documentation technique du SIEM | **L2** |
| `02-Playbook/` | Ordre de construction (P0 → PA → PB → PC), conventions captures/commits | — |
| `03-Equipe/` | Répartition des tâches, procédure dépôt GitHub | — |
| `04-Livrables/` | Livrables L1 à L7 (rapport, règles, dashboard, timeline, IoC, traçabilité, soutenance) | **L1–L7** |
| `05-Annexes/` | Registre d'écarts, checklist, journal de bord | — |
| `siem/` | Configuration Wazuh (règles XML, groupes d'agents, exports dashboard) | L3 |
| `investigation/` | Requêtes SIEM documentées, pivots, triage | B |
| `forensique/` | Fiches de chaîne de traçabilité, empreintes (hashes uniquement, pas les images) | C / L6 |
| `captures/` | Références des captures à réaliser pendant les séances (aucune image secrète) | — |

## Règles absolues (à respecter en toutes circonstances)

1. **Interdiction stricte sur ARTEX :** ne jamais démarrer, arrêter, cloner, modifier ni supprimer une VM nommée ou liée à `ARTEX` (ni son `.vmx`/disques). Vérifier le nom de la VM avant toute commande `vmrun`/VMware.
2. **RAM hôte limitée à 16 Go :** périmètre VM réduit au strict nécessaire, réseau virtuel local isolé (`vmnet` host-only / interne uniquement). Pas de `gw-secucorp`, pas de WireGuard, pas de DDNS.
3. **Sources OS :** images du dossier `04_RESSOURCES\02_Appliances\OS` ou clones de VM existantes (hors ARTEX). Démarrage/arrêt par phases pour tenir dans les 16 Go.
4. **Priorité à l'analyse forensique (Partie C) :** acquisition sur copies, SHA-256 avant/après, chaîne de traçabilité, Volatility 3, artefacts disque, timeline UTC, IoC.
5. **Horodatage & preuves :** tous les horodatages en UTC avec fuseau d'origine. Chaque affirmation appuyée par une preuve réelle. Aucun secret, mot de passe ou clé privée commité.

## Démarrage rapide

1. Lire `00-INDEX.md`.
2. Lire `01-Architecture/Valeurs-de-reference.md` (source unique des adresses, noms, ports, RAM).
3. Suivre le playbook `02-Playbook/` dans l'ordre (P0 → PA1…PA4 → PB → PC1…PC4).
4. Remplir les livrables `04-Livrables/` (L1 à L7) avec les preuves réelles capturées en séance.
5. Déposer sur GitHub public (voir `03-Equipe/Depot-GitHub.md`).

> [!note] Ce que contient ce dépôt dès à présent  
> Les structures, modèles, règles de détection, timeline, IoC, chaîne de traçabilité et plan de soutenance sont prêts. Les captures d'écran, hashs réels de preuves et sorties d'outils doivent être complétés par l'étudiant lors des séances de labo (chaque modèle indique où).
