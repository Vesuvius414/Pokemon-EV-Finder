# Pokémon EV Intelligence Platform

A computational data science platform for Pokémon Champions EV inference, candidate-space analysis, and optimization.

## Overview

The Pokémon EV Intelligence Platform investigates how competitive Pokémon EV allocations can be inferred from observed in-game statistics and battle information.

The existing EV Spread Predictor serves as the foundation. The platform combines computational enumeration, mathematical analysis, statistical methods, and optimization to investigate the relationship between EV distributions and resulting Pokémon stat profiles.

## Core Features

- Legal EV distribution enumeration.
- Pokémon Champions stat calculation.
- EV spread candidate filtering.
- Candidate-space and identifiability analysis.
- Mathematical optimization of EV allocations.
- Future competitive build analysis and interactive dashboards.

## Game Assumptions

- Level 50 Pokémon.
- IVs do not contribute to stat calculations.
- Exactly 66 EVs distributed across six stats.
- Maximum of 32 EVs per stat.
- Nature is initially known through Open Team Sheet.

## Technology Stack

- Python: computational inference and data processing.
- SQL / PostgreSQL: relational data management.
- MATLAB: numerical analysis and optimization.
- R: statistical analysis.
- Tableau: interactive visualization.

## Repository Structure

```text
data/       Reference and processed datasets
notebooks/  Exploratory analysis and development
src/        Reusable Python modules
sql/        Database schemas and queries
matlab/     Numerical analysis and optimization
r/          Statistical analysis
tableau/    Dashboard development
```

## Current Implementation

- Pokémon Champions reference statistics.
- Nature-adjusted stat calculator.
- Legal EV distribution enumerator.
- Initial candidate-space analysis.

The legal EV distribution space contains 10,008,272 possible allocations.

## Project Limitations

Stat-compatible candidates are not necessarily the actual hidden EV allocation. Candidate filtering establishes mathematical compatibility with available observations, not certainty about the opponent's original build.

Competitive plausibility and confirmed EV spreads are treated as separate concepts.

## Future Development

- Generalized inference engine.
- Battle observation and damage-based constraints.
- EV equivalence classes and identifiability analysis.
- Integer optimization.
- PostgreSQL integration.
- Statistical and competitive analysis.
- Tableau dashboards.
