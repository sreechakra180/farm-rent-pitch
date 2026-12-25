# Farm Rent

A marketplace where farmers rent machines from each other.

<!-- demo:start -->
[![Watch the demo of Farm Rent](./demo-thumbnail.jpg)](https://drive.google.com/file/d/1Au1nYrsDq9pzzNQeVH_s6ZHoJf04lDvx/view)

**[Watch the video on Google Drive](https://drive.google.com/file/d/1Au1nYrsDq9pzzNQeVH_s6ZHoJf04lDvx/view)** (2:52, AI voice) · [Architecture](./ARCHITECTURE.md) · [Narration script](./DEMO_SCRIPT.md)

**Status:** Completed as a pitch - nothing built
<!-- demo:end -->

## The problem

Farm machines are expensive, and many stand unused for most of the year.

## What it does

- Find machines nearby
- Rent out your own tools
- Booking, payment and reviews
- First screen design

## How it works

```mermaid
flowchart LR
    n00["Owner<br/>Has an unused machine"]
    n10["Marketplace<br/>Search and booking"]
    n20["Farmer<br/>Needs it for a day"]
    n00 --> n10
    n10 --> n20
```

## Components

| Part | Where | What it does |
|---|---|---|
| PDF | `FARM RENT.pdf` | Same slides |

## Design decisions

- Farmers rent to farmers, without a middle company

## Built with

Pitch deck, app mock-up

## Known limits

- No code in this folder
- The slides use two names, Farm Rent and FarmNet
- The deck also has photos of the team, which are not shown here

## Not in this repository

- The slide with the team's photos and names. The other four slides are in `FARM RENT.pdf`
