# Efficient Image Poisoning as Defense

**Disrupting Profile Matching on Online Social Networks while Preserving Human Comprehension** — a course project for Data Privacy at Bilkent University (MSc Computer Engineering).

## What this project does

People upload photos of themselves to social networks every day. Those same photos can be scraped, fed to a face-recognition model, and used to match a user's identity across platforms — a privacy harm the user never consented to. Defenses like Fawkes and LowKey try to defeat such matching by adding adversarial perturbations to the image before upload, but they tend to either visibly degrade the photo or rely on perturbations that are large enough that humans notice.

This project investigates **image poisoning as a lightweight defense**: small, targeted perturbations applied at upload time that disrupt feature embeddings used for cross-platform profile matching, while keeping the image visually faithful for the humans who see it on the user's feed. The contribution is a study of the **trade-off between poisoning strength, matcher disruption, and human-perceived quality**, with the goal of finding a regime where the matching pipeline degrades faster than human comprehension does.

## Files

| File | What it is |
|---|---|
| `Final Report_Data Privacy.pdf` | Full ACM-formatted report (problem framing, threat model, method, evaluation) |

## Topic keywords

Face recognition · Privacy protection · Facial obfuscation · Adversarial perturbations · Online social networks

## Course

CS 519 — Data Privacy, Bilkent University.

## Authors

Noor Muhammad, Kousar Kousar.
