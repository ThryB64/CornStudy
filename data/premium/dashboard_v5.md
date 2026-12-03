# 📊 Dashboard indicateur premium v5 — 2026-12-02
_Généré 2026-12-03 05:26:24 UTC · RESEARCH_ONLY_NOT_TRADING_

## Signal
- **SHORT_PREMIUM_MODERATE** · basis 101.8 €/t · z 1.315 (official_rolling)
- Baseline vs confirmé : **BASELINE z>1 ACTIVE · CONFIRMÉ z≥1.2** · qualité **CONFIRMED_SIGNAL** · score composite **1/5** (V176, qualifie sans remplacer la baseline)
- Machine d'état : **ADVERSE_LIKE** · nature **PRIME_PHYSICALLY_JUSTIFIED** · cycle **ADVERSE_LIKE**
- Objectif **z->0.5** · horizon ~47 j

## Signal actif (V124/V179)
- Entrée 2026-11-11 (z 1.05) · 21 j · statut **ADVERSE_LIKE**
- Compression réalisée **-4.56 €/t** · MFE 0.0 · MAE 11.55 · distance z→0.5 : 0.815

## Contexte marché
- Courbe EMA : NARROWING (spread front-next 5.75 €/t, BACKWARDATION)
- MATIF blé/maïs : 0.891 · substitution DATA_BLOCKED
- CBOT_SUPPORT HIGH · ADVERSE_RISK MEDIUM · PHYSICAL_TENSION HIGH
- Météo US LOW · Météo EU MEDIUM

## Officiel / proxy & jalons
- Jours officiels **134** · prochain jalon **180** (bilan forward) · z rolling officiel True
- Validation V178 (40 j) : **PROXY_RESEARCH_ONLY** · paires proxy↔officiel 61
- Re-runs data-gated (V177) : {'V166_OFFICIAL': 'ACCUMULATING 134/150', 'V168_MATIF': 'ACCUMULATING 133/150', 'V155_SUMMER': 'TRIGGERED 268/150'}

## Santé du système
- Cohérence LIVE_SIGNAL_CONSISTENT · fraîcheur CONTEXT_COHERENT · scope_clean True
- Diagnostics bloqués : aucun
- Warnings : ['prime adossée à une tension physique (backwardation) -> compression plus lente', 'santé du signal ADVERSE_LIKE (signature lente/adverse)']

Source unique : data/premium/premium_daily_head.json · baseline z>1 FIGÉE. RESEARCH_ONLY_NOT_TRADING.
