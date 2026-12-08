# 🪰 The Fly — Agent Dashboard

**Dernière mise à jour** : 2026-12-08 04:50:00 UTC

## Objectif de l'agent

Construire un **graphe de connaissance vivant** sur le sujet racine **« mouche evolution »**.

Formule d'optimisation : `coverage_factor × average_quality`

| Objectif | Cible | Actuel |
|----------|-------|--------|
| Score global | maximiser | **36.817** |
| Concepts traités | 200 | **189** |
| Qualité moyenne | ≥ 7.5 | **9.74/10** |

## Métriques actuelles

| Métrique | Valeur |
|----------|--------|
| Concepts traités (nœuds) | **189** |
| Arêtes du graphe | 304 |
| Frontière (à explorer) | 24 |
| Profondeur max | 10 |
| Score qualité moyen | **9.74/10** |
| Score objectif (coverage × quality) | **36.817** |
| Actions dernières 24 h | 48 |

## Répartition de la qualité

| Niveau | Nombre d'articles |
|--------|-------------------|
| Excellent (≥ 8) | 386 |
| Bon (6 – 8) | 10 |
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
2026-12-07T16:07:11  triage_restore  
2026-12-07T16:07:11  triage          
2026-12-07T16:09:20  auto_learn_cyc  
2026-12-07T23:39:15  plan            Defense in insects
2026-12-07T23:39:15  skill_reinforc  
2026-12-07T23:39:15  branch          Defense in insects
2026-12-08T00:59:24  parallel_learn  
2026-12-08T02:37:42  densify_edges   
2026-12-08T02:37:42  inject_skill_n  
2026-12-08T04:18:35  triage_restore  
2026-12-08T04:18:35  triage_restore  
2026-12-08T04:18:35  triage          
2026-12-08T04:18:36  skill_reinforc  
2026-12-08T04:18:36  skill_learn_ar  A quantitative analysis of leading edge vortices in flapping wing aerodynamics
2026-12-08T04:18:43  auto_learn_cyc  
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
