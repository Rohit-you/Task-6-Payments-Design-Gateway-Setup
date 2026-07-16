# Task 6 - Payments Design & Gateway Setup

Phase 2, Week 3 - PlaceMux

## What this is

Before the payment system goes live, this notebook records a baseline of how well matching is working right now - before money changes anything. Once payments are wired in, it's possible that matching behavior could shift (companies paying more might expect priority, low quality jobs might try to buy visibility, etc). This baseline is the reference point to compare against later.

## Why a baseline first

If match quality drops after payments are introduced, there needs to be something concrete to compare against. Just saying "it feels a bit off now" isn't useful. This notebook captures the real numbers - average match score, how many pairs are a full match, how many are a zero match, precision, and recall - so any future change can be measured against something real.

## What's inside

- Sample student and job data (same setup used in earlier tasks)
- A match score function comparing student skills against job thresholds
- All student-job pairs scored (20 students x 5 jobs = 100 pairs)
- A baseline metrics summary: average score, median score, percent full match, percent zero match, precision, recall
- The baseline saved to a CSV file so it can be reused for comparison after payments go live
- A one-job walkthrough showing the spread of match scores for a single posting

## How to run it

Open the notebook and run every cell top to bottom. The data is generated inside the notebook, nothing external is needed.

## Requirements

- pandas
- numpy

## Where it stands

The quality baseline is calculated on all 100 real sample pairs, not a toy example, and saved to disk so it persists beyond this one run. This is the number every future matching change gets checked against.
