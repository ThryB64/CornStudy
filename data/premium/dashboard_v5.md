# 📊 Dashboard indicateur premium v5 — 2026-12-01
_Généré 2026-12-01 08:40:21 UTC · RESEARCH_ONLY_NOT_TRADING_

## Signal
- **SHORT_PREMIUM_STRONG** · basis 107.52 €/t · z 1.858 (official_rolling)
- Baseline vs confirmé : **BASELINE z>1 ACTIVE · CONFIRMÉ z≥1.2** · qualité **STRONG_SIGNAL** · score composite **2/5** (V176, qualifie sans remplacer la baseline)
- Machine d'état : **ADVERSE_LIKE** · nature **PRIME_PHYSICALLY_JUSTIFIED** · cycle **ADVERSE_LIKE**
- Objectif **z->0.5** · horizon ~47 j

## Signal actif (V124/V179)
- Entrée 2026-11-11 (z 1.05) · 20 j · statut **ADVERSE_LIKE**
- Compression réalisée **-10.28 €/t** · MFE 0.0 · MAE 11.55 · distance z→0.5 : 1.358

## Contexte marché
- Courbe EMA : NARROWING (spread front-next 5.75 €/t, BACKWARDATION)
- MATIF blé/maïs : 0.883 · substitution DATA_BLOCKED
- CBOT_SUPPORT MEDIUM · ADVERSE_RISK LOW · PHYSICAL_TENSION HIGH
- Météo US LOW · Météo EU MEDIUM

## Officiel / proxy & jalons
- Jours officiels **133** · prochain jalon **180** (bilan forward) · z rolling officiel True
- Validation V178 (40 j) : **PROXY_RESEARCH_ONLY** · paires proxy↔officiel 61
- Re-runs data-gated (V177) : {'V166_OFFICIAL': 'ACCUMULATING 133/150', 'V168_MATIF': 'ACCUMULATING 132/150', 'V155_SUMMER': 'TRIGGERED 266/150'}

## Santé du système
- Cohérence LIVE_SIGNAL_CONSISTENT · fraîcheur CONTEXT_COHERENT · scope_clean True
- Diagnostics bloqués : aucun
- Warnings : ['prime adossée à une tension physique (backwardation) -> compression plus lente', 'santé du signal ADVERSE_LIKE (signature lente/adverse)']

Source unique : data/premium/premium_daily_head.json · baseline z>1 FIGÉE. RESEARCH_ONLY_NOT_TRADING.
