# 🪰 The Fly — Agent Dashboard

**Dernière mise à jour** : 2026-12-23 01:58:21 UTC

## Objectif de l'agent

Construire un **graphe de connaissance vivant** sur le sujet racine **« mouche evolution »**.

Formule d'optimisation : `coverage_factor × average_quality`

| Objectif | Cible | Actuel |
|----------|-------|--------|
| Score global | maximiser | **38.996** |
| Concepts traités | 200 | **212** |
| Qualité moyenne | ≥ 7.5 | **9.75/10** |

## Métriques actuelles

| Métrique | Valeur |
|----------|--------|
| Concepts traités (nœuds) | **212** |
| Arêtes du graphe | 445 |
| Frontière (à explorer) | 25 |
| Profondeur max | 10 |
| Score qualité moyen | **9.75/10** |
| Score objectif (coverage × quality) | **38.996** |
| Actions dernières 24 h | 101 |

## Répartition de la qualité

| Niveau | Nombre d'articles |
|--------|-------------------|
| Excellent (≥ 8) | 405 |
| Bon (6 – 8) | 9 |
| Moyen (4 – 6) | 4 |
| Faible (< 4) | 0 |

## Top articles par qualité

| Titre | Score | Mots | Liens |
|-------|-------|------|-------|
| [[Evolution]] | 10.00 | 298 | 6 |
| [[Halteres]] | 10.00 | 360 | 6 |
| [[Fly]] | 10.00 | 357 | 6 |
| [[Wing]] | 10.00 | 378 | 5 |
| [[Aerodynamics]] | 10.00 | 340 | 6 |
| [[Palaeoptera]] | 10.00 | 337 | 7 |
| [[Compound eye]] | 10.00 | 394 | 6 |
| [[Insect ecology]] | 10.00 | 383 | 9 |
| [[Insect behaviour]] | 10.00 | 381 | 6 |
| [[Hover]] | 10.00 | 306 | 6 |
| [[Neoptera]] | 10.00 | 397 | 7 |
| [[Exoskeleton]] | 10.00 | 360 | 12 |

## Derniers événements de l'agent

```
2026-12-22T21:43:51  auto_learn_cyc  
2026-12-22T21:45:58  auto_learn_cyc  
2026-12-22T21:46:00  triage_restore  
2026-12-22T21:46:00  triage          
2026-12-22T21:48:08  auto_learn_cyc  
2026-12-22T22:58:54  triage_restore  
2026-12-22T22:58:54  triage_restore  
2026-12-22T22:58:54  triage          
2026-12-22T22:59:06  auto_learn_cyc  
2026-12-22T23:34:35  densify_edges   
2026-12-22T23:34:35  inject_skill_n  
2026-12-23T00:04:07  parallel_learn  
2026-12-23T01:34:57  plan            Insects
2026-12-23T01:35:07  skill_reinforc  
2026-12-23T01:35:10  expand          Insect score=10.0
```

## Architecture de l'agent

```
PERCEIVE (Wikipedia) → PLAN (value-based) → ACT (Groq + git)
         ↑                                           ↓
      REFLECT ←────────── EVALUATE (multi-criteria score)
```

- **Perception** : Wikipedia REST (summary + links + related)
- **Mémoire** : `state/coverage.json` + `quality.json` + `history.jsonl`
- **Planification** : priorité = qualité faible + trou de frontière + centralité
- **Action** : synthèse LLM (Groq llama-3.3-70b) + commit
- **Évaluation** : score 0-10 (longueur, structure, liens, diversité, propreté)
- **Réflexion** : repair des articles faibles + promotion des liens cassés + nettoyage orphelins

---
*Agent autonome — mis à jour automatiquement à chaque cycle.*
