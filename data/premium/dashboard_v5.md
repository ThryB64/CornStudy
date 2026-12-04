# 📊 Dashboard indicateur premium v5 — 2026-12-04
_Généré 2026-12-04 06:14:01 UTC · RESEARCH_ONLY_NOT_TRADING_

## Signal
- **SHORT_PREMIUM_MODERATE** · basis 100.48 €/t · z 1.18 (official_rolling)
- Baseline vs confirmé : **BASELINE z>1 ACTIVE · non confirmé (<1.2)** · qualité **BASELINE_SIGNAL** · score composite **1/5** (V176, qualifie sans remplacer la baseline)
- Machine d'état : **ADVERSE_LIKE** · nature **PRIME_PHYSICALLY_JUSTIFIED** · cycle **ADVERSE_LIKE**
- Objectif **z->0.5** · horizon ~47 j

## Signal actif (V124/V179)
- Entrée 2026-11-11 (z 1.05) · 23 j · statut **ADVERSE_LIKE**
- Compression réalisée **-3.24 €/t** · MFE 0.0 · MAE 11.55 · distance z→0.5 : 0.68

## Contexte marché
- Courbe EMA : NARROWING (spread front-next 5.5 €/t, BACKWARDATION)
- MATIF blé/maïs : 0.887 · substitution DATA_BLOCKED
- CBOT_SUPPORT MEDIUM · ADVERSE_RISK MEDIUM · PHYSICAL_TENSION HIGH
- Météo US LOW · Météo EU MEDIUM

## Officiel / proxy & jalons
- Jours officiels **136** · prochain jalon **180** (bilan forward) · z rolling officiel True
- Validation V178 (40 j) : **PROXY_RESEARCH_ONLY** · paires proxy↔officiel 61
- Re-runs data-gated (V177) : {'V166_OFFICIAL': 'ACCUMULATING 136/150', 'V168_MATIF': 'ACCUMULATING 135/150', 'V155_SUMMER': 'TRIGGERED 269/150'}

## Santé du système
- Cohérence LIVE_SIGNAL_CONSISTENT · fraîcheur CONTEXT_COHERENT · scope_clean True
- Diagnostics bloqués : aucun
- Warnings : ['prime adossée à une tension physique (backwardation) -> compression plus lente', 'santé du signal ADVERSE_LIKE (signature lente/adverse)']

Source unique : data/premium/premium_daily_head.json · baseline z>1 FIGÉE. RESEARCH_ONLY_NOT_TRADING.
