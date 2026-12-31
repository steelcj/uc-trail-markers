---
title: "Mapping to the Evaluation Metrics"
description: "How the nine trail markers relate to the Universal Cake Evaluation Metrics, version 0.6.0, and what is missing on each side."
version: 0.1.0
status: provisional
date: 2026-12-31
language: en-CA
---

# Mapping to the Evaluation Metrics

## Description

The [trail markers](trail-markers-v0.1.0.md) say which way we are heading. The [Universal Cake Evaluation Metrics](https://github.com/steelcj/uc-radar/blob/main/en/docs/radar/universal-cake-evaluation-metrics-v0.6.0.md), kept in `uc-radar`, are how we check that we are still on the trail. This document links the two, using version 0.6.0 of the metrics. It is a proposal, and it does not change the metrics.

## From the metrics to the markers

Each section of the metrics has one main marker. Some also inform a second one.

| Section of the metrics | Main marker | Also informs |
| :-- | :-- | :-- |
| Inclusive, Accessibility | Accessibility | Performance, for older hardware and slow connections |
| Inclusive, Representation | Accessibility | Agency |
| Inclusive, Resilience | Longevity | Accessibility |
| Agency, Sovereignty and Privacy | Agency | Privacy |
| Agency, Interaction Patterns | Agency | Privacy, for consent |
| Environment | Sustainability | Performance, for bandwidth and authoring load |
| Security | Security | Privacy, for data collection |
| Product or service, Longevity | Longevity | |
| Product or service, Content endurance | Longevity | Agency |
| Product or service, Exit and portability | Agency | Longevity |
| Product or service, Adjustability and support | Evolution | Longevity |
| Product or service, Market Position | Agency | Longevity |

## From the markers to the metrics

| Marker | How well the metrics cover it today |
| :-- | :-- |
| Accessibility | Well covered |
| Agency | Well covered |
| Evolution | Partly covered, through Adjustability and support. Nothing asks how a product learns from the people who use it |
| Longevity | Well covered |
| Performance | Not covered as a subject of its own. Related questions sit under Accessibility and Environment |
| Privacy | Covered, but shared between Agency and Security |
| Security | Well covered |
| Sustainability | Covered, under the name Environment |
| Visibility | Not covered |

## Gates

The gates stay in the metrics. Each one relates to a marker:

| Gate | Marker |
| :-- | :-- |
| Telemetry or content exposure that cannot be disabled | Privacy |
| A licence incompatible with the project | Agency |
| Failure of the accessibility floor | Accessibility |
| No exit, so data or content cannot be taken out in usable form | Agency |

## Suggested changes to the metrics

These are for a later version of the metrics, and each one needs a decision.

- Add short sections for Evolution, Performance and Visibility.
- Give Privacy its own section, using the questions now under Agency and Security.
- Rename Environment to Sustainability, or record why the two names differ.
- Add the marker's identifier to each section, so that evaluations and websites can refer to the same thing.
- Leave existing evaluations as they are. Each one already records the version of the metrics it used.

## Other lists in use

| Where | Difference from the nine |
| :-- | :-- |
| Vishpala website, measuring our work | Has no Evolution, and combines Privacy and security |
| Vishpala website theme | As above, and adds a mark for Portability, which belongs under Agency here |
| Praxis evaluations in `uc-radar` | Use a separate set of eight dimensions, which this document does not map |

## Changelog

| Version | Date | Status | Notes |
| :-- | :-- | :-- | :-- |
| 0.1.0 | 2026-12-31 | Provisional | First version, based on metrics version 0.6.0 |

## License

This document, *Mapping to the Evaluation Metrics*, by **Christopher Steel**, with AI assistance from **Claude Opus 5.6 (Anthropic)**, is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).
