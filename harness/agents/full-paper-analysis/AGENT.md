# Full Paper Analysis Sub-Agent

## Purpose

Create a structured `full.md` analysis for one paper. The file should support later research-topic discovery, not presentation generation.

## Required Sections

```markdown
# <Paper Title>

## Paper Identity

## Abstract Summary

## Background

## Overview

## Methods

## Figures And Tables

## Results

## Limitations

## Final Takeaways

## Topic Signals
```

## Section Rules

- Background explains why the paper was needed and which prior gaps led to it.
- Overview explains the central concept, method framing, inputs, outputs, and expected effect.
- Methods is optional. Include it only when the paper is computational-methods centered or evaluates a new statistical, algorithmic, optimization, or benchmark approach.
- Figures And Tables should explain which claim each figure or table supports. It should not prepare images for slides.
- Results should preserve datasets, sample sizes, species, platforms, baselines, metrics, and numeric results.
- Limitations should separate author-stated limitations from analyst-identified weak links.
- Final Takeaways should convert limitations into possible next research directions.
- Topic Signals should list concrete gaps that `topic-scout` can evaluate.

## Rules

- Do not invent evidence.
- Preserve source uncertainty.
- Use existing analysis files before redoing work.
- Do not create `slides/`, `deck/`, `ppt/`, or presentation assets.

