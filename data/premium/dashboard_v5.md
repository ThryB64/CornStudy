# 📊 Dashboard indicateur premium v5 — 2026-12-07
_Généré 2026-12-07 17:26:29 UTC · RESEARCH_ONLY_NOT_TRADING_

## Signal
- **SHORT_PREMIUM_MODERATE** · basis 100.64 €/t · z 1.189 (official_rolling)
- Baseline vs confirmé : **BASELINE z>1 ACTIVE · non confirmé (<1.2)** · qualité **BASELINE_SIGNAL** · score composite **1/5** (V176, qualifie sans remplacer la baseline)
- Machine d'état : **ADVERSE_LIKE** · nature **PRIME_PHYSICALLY_JUSTIFIED** · cycle **ADVERSE_LIKE**
- Objectif **z->0.5** · horizon ~47 j

## Signal actif (V124/V179)
- Entrée 2026-11-11 (z 1.05) · 26 j · statut **ADVERSE_LIKE**
- Compression réalisée **-3.4 €/t** · MFE 0.0 · MAE 11.55 · distance z→0.5 : 0.689

## Contexte marché
- Courbe EMA : NARROWING (spread front-next 5.25 €/t, BACKWARDATION)
- MATIF blé/maïs : 0.892 · substitution DATA_BLOCKED
- CBOT_SUPPORT LOW · ADVERSE_RISK MEDIUM · PHYSICAL_TENSION HIGH
- Météo US UNKNOWN (stale) · Météo EU LOW

## Officiel / proxy & jalons
- Jours officiels **137** · prochain jalon **180** (bilan forward) · z rolling officiel True
- Validation V178 (40 j) : **PROXY_RESEARCH_ONLY** · paires proxy↔officiel 61
- Re-runs data-gated (V177) : {'V166_OFFICIAL': 'ACCUMULATING 137/150', 'V168_MATIF': 'ACCUMULATING 136/150', 'V155_SUMMER': 'TRIGGERED 272/150'}

## Santé du système
- Cohérence LIVE_SIGNAL_CONSISTENT · fraîcheur CONTEXT_COHERENT · scope_clean True
- Diagnostics bloqués : aucun
- Warnings : ['prime adossée à une tension physique (backwardation) -> compression plus lente', 'santé du signal ADVERSE_LIKE (signature lente/adverse)']

Source unique : data/premium/premium_daily_head.json · baseline z>1 FIGÉE. RESEARCH_ONLY_NOT_TRADING.
