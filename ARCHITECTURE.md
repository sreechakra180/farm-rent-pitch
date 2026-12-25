# Architecture: Farm Rent

## Overview

Farm machines are expensive, and many stand unused for most of the year. A marketplace where farmers rent machines from each other.

## Diagram

```mermaid
flowchart LR
  n0["Owner<br/><small>Has an unused machine</small>"]
  n1["Marketplace<br/><small>Search and booking</small>"]
  n2["Farmer<br/><small>Needs it for a day</small>"]
  n0 --> n1
  n1 --> n2
```

## Components

| Component | Location | Responsibility |
|---|---|---|
| Slides | `FARM RENT.pptx` | Pitch deck |
| PDF | `FARM RENT.pdf` | Same slides |

## Data flow

1. List a machine
2. Search nearby
3. Book and pay
4. Leave a review

## Key design decisions

- Farmers rent to farmers, without a middle company

## Limitations and current status

**Status:** Completed as a pitch - nothing built

- No code in this folder
- The slides use two names, Farm Rent and FarmNet
- The deck also has photos of the team, which are not shown here
- The slides give no numbers or sources for the problem, and they do not say who pays for damage
