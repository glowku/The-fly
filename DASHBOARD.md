# 🪰 The Fly — Agent Dashboard

**Dernière mise à jour** : 2026-11-30 20:52:49 UTC

## Objectif de l'agent

Construire un **graphe de connaissance vivant** sur le sujet racine **« mouche evolution »**.

Formule d'optimisation : `coverage_factor × average_quality`

| Objectif | Cible | Actuel |
|----------|-------|--------|
| Score global | maximiser | **32.927** |
| Concepts traités | 200 | **169** |
| Qualité moyenne | ≥ 7.5 | **9.74/10** |

## Métriques actuelles

| Métrique | Valeur |
|----------|--------|
| Concepts traités (nœuds) | **169** |
| Arêtes du graphe | 256 |
| Frontière (à explorer) | 17 |
| Profondeur max | 10 |
| Score qualité moyen | **9.74/10** |
| Score objectif (coverage × quality) | **32.927** |
| Actions dernières 24 h | 103 |

## Répartition de la qualité

| Niveau | Nombre d'articles |
|--------|-------------------|
| Excellent (≥ 8) | 360 |
| Bon (6 – 8) | 8 |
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
2026-11-30T16:03:21  skill_reinforc  
2026-11-30T16:03:26  auto_learn_exp  Flight plan score=10.0
2026-11-30T16:03:26  auto_learn_cyc  
2026-11-30T16:03:28  triage_restore  
2026-11-30T16:03:28  triage          
2026-11-30T16:05:37  auto_learn_cyc  
2026-11-30T16:07:47  skill_reinforc  
2026-11-30T16:07:49  auto_learn_exp  Flight level score=10.0
2026-11-30T16:07:49  auto_learn_cyc  
2026-11-30T16:07:51  triage_restore  
2026-11-30T16:07:51  triage          
2026-11-30T16:10:03  skill_reinforc  
2026-11-30T16:10:06  auto_learn_exp  Flight planning score=10.0
2026-11-30T16:10:06  auto_learn_cyc  
2026-11-30T17:51:49  parallel_learn  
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
