# 🪰 The Fly — Agent Dashboard

**Dernière mise à jour** : 2026-12-08 17:45:45 UTC

## Objectif de l'agent

Construire un **graphe de connaissance vivant** sur le sujet racine **« mouche evolution »**.

Formule d'optimisation : `coverage_factor × average_quality`

| Objectif | Cible | Actuel |
|----------|-------|--------|
| Score global | maximiser | **37.432** |
| Concepts traités | 200 | **192** |
| Qualité moyenne | ≥ 7.5 | **9.75/10** |

## Métriques actuelles

| Métrique | Valeur |
|----------|--------|
| Concepts traités (nœuds) | **192** |
| Arêtes du graphe | 306 |
| Frontière (à explorer) | 24 |
| Profondeur max | 10 |
| Score qualité moyen | **9.75/10** |
| Score objectif (coverage × quality) | **37.432** |
| Actions dernières 24 h | 52 |

## Répartition de la qualité

| Niveau | Nombre d'articles |
|--------|-------------------|
| Excellent (≥ 8) | 389 |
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
2026-12-08T10:11:31  branch          Insectes Sociaux
2026-12-08T12:37:13  parallel_learn  
2026-12-08T15:15:25  skill_reinforc  
2026-12-08T15:15:25  skill_learn_ar  What Would a Graph Look Like in This Layout? A Machine Learning Approach to Large Graph Visualization
2026-12-08T15:16:10  skill_reinforc  
2026-12-08T15:16:10  skill_learn_ar  Persistent pods of the tree Acacia caven: a natural refuge for diverse insects including Bruchid beetles and the parasitoids Trichogrammatidae, Pteromalidae and Eulophidae
2026-12-08T15:16:54  skill_reinforc  
2026-12-08T15:16:54  skill_learn_ar  Persistent pods of the tree Acacia caven: a natural refuge for diverse insects including Bruchid beetles and the parasitoids Trichogrammatidae, Pteromalidae and Eulophidae
2026-12-08T15:17:37  skill_reinforc  
2026-12-08T15:17:37  skill_learn_ar  Noise-induced stability of insect swarms
2026-12-08T15:18:20  skill_reinforc  
2026-12-08T15:18:20  skill_learn_ar  What Would a Graph Look Like in This Layout? A Machine Learning Approach to Large Graph Visualization
2026-12-08T15:19:02  skill_reinforc  
2026-12-08T15:19:44  skill_reinforc  
2026-12-08T15:19:44  skill_learn_ar  Navigating the State of Cognitive Flow: Context-Aware AI Interventions for Effective Reasoning Support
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
