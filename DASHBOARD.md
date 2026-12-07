# 🪰 The Fly — Agent Dashboard

**Dernière mise à jour** : 2026-12-07 14:45:21 UTC

## Objectif de l'agent

Construire un **graphe de connaissance vivant** sur le sujet racine **« mouche evolution »**.

Formule d'optimisation : `coverage_factor × average_quality`

| Objectif | Cible | Actuel |
|----------|-------|--------|
| Score global | maximiser | **36.62** |
| Concepts traités | 200 | **188** |
| Qualité moyenne | ≥ 7.5 | **9.74/10** |

## Métriques actuelles

| Métrique | Valeur |
|----------|--------|
| Concepts traités (nœuds) | **188** |
| Arêtes du graphe | 302 |
| Frontière (à explorer) | 23 |
| Profondeur max | 10 |
| Score qualité moyen | **9.74/10** |
| Score objectif (coverage × quality) | **36.62** |
| Actions dernières 24 h | 94 |

## Répartition de la qualité

| Niveau | Nombre d'articles |
|--------|-------------------|
| Excellent (≥ 8) | 385 |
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
2026-12-07T03:52:13  triage          
2026-12-07T03:53:17  skill_reinforc  
2026-12-07T03:53:17  skill_learn_ar  Navigating the State of Cognitive Flow: Context-Aware AI Interventions for Effective Reasoning Support
2026-12-07T03:54:27  auto_learn_cyc  
2026-12-07T08:59:10  densify_edges   
2026-12-07T08:59:10  inject_skill_n  
2026-12-07T09:32:19  plan            The Prime Focus Spectrograph Galaxy Evolution Survey
2026-12-07T09:32:23  skip            The Prime Focus Spectrograph Galaxy Evolution Survey
2026-12-07T10:46:57  parallel_learn  
2026-12-07T13:08:32  triage_restore  
2026-12-07T13:08:32  triage_restore  
2026-12-07T13:08:32  triage          
2026-12-07T13:08:35  skill_reinforc  
2026-12-07T13:08:35  skill_learn_ar  Persistent pods of the tree Acacia caven: a natural refuge for diverse insects including Bruchid beetles and the parasitoids Trichogrammatidae, Pteromalidae and Eulophidae
2026-12-07T13:08:49  auto_learn_cyc  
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
