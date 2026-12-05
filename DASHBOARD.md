# 🪰 The Fly — Agent Dashboard

**Dernière mise à jour** : 2026-12-05 21:44:30 UTC

## Objectif de l'agent

Construire un **graphe de connaissance vivant** sur le sujet racine **« mouche evolution »**.

Formule d'optimisation : `coverage_factor × average_quality`

| Objectif | Cible | Actuel |
|----------|-------|--------|
| Score global | maximiser | **34.257** |
| Concepts traités | 200 | **176** |
| Qualité moyenne | ≥ 7.5 | **9.73/10** |

## Métriques actuelles

| Métrique | Valeur |
|----------|--------|
| Concepts traités (nœuds) | **176** |
| Arêtes du graphe | 278 |
| Frontière (à explorer) | 23 |
| Profondeur max | 10 |
| Score qualité moyen | **9.73/10** |
| Score objectif (coverage × quality) | **34.257** |
| Actions dernières 24 h | 110 |

## Répartition de la qualité

| Niveau | Nombre d'articles |
|--------|-------------------|
| Excellent (≥ 8) | 368 |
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
2026-12-05T20:48:38  triage          
2026-12-05T20:48:44  skill_reinforc  
2026-12-05T20:48:44  skill_learn_ar  Fixation probability of rare nonmutator and evolution of mutation rates
2026-12-05T20:49:52  auto_learn_cyc  
2026-12-05T20:52:02  auto_learn_cyc  
2026-12-05T20:52:04  triage_restore  
2026-12-05T20:52:05  triage          
2026-12-05T20:54:13  auto_learn_cyc  
2026-12-05T20:55:21  skill_reinforc  
2026-12-05T20:56:28  auto_learn_cyc  
2026-12-05T20:56:31  triage_restore  
2026-12-05T20:56:31  triage          
2026-12-05T20:57:34  skill_reinforc  
2026-12-05T20:57:34  skill_learn_ar  The natural stability of autonomous morphology
2026-12-05T20:58:58  auto_learn_cyc  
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
