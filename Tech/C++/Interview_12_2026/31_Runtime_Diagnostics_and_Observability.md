---
title: "Runtime Diagnostics and Observability"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# Runtime Diagnostics and Observability

[[00_CV_Interview_Extension_Map|Extension index]] · [[21_Embedded_Linux_Diagnostics]] · [[16_FreeRTOS_and_Real_Time]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. What is runtime diagnostics?

**Spoken answer**

Runtime diagnostics means collecting information while software runs to understand its behavior and detect problems. It includes logs, metrics, traces and error reports. I use the right amount of information so diagnostics do not create unnecessary overhead.

> [!note]- Technical notes and follow-up
> Choose timestamps, context IDs, severity, bounded storage, retention and sensitive-data handling. Define what decision each signal supports.

## 2. What is the difference between logs, metrics and traces?

**Spoken answer**

Logs describe individual events. Metrics provide numerical measurements over time. Traces show how work flows through a system and how long its parts take. Together they help explain both what happened and why.

> [!note]- Technical notes and follow-up
> OpenTelemetry signal overview: https://opentelemetry.io/docs/concepts/signals/. Correlate trace IDs and logs if supported; avoid unbounded cardinality and excessive data collection.

## 3. What is SEGGER SystemView?

**Spoken answer**

SystemView is a tracing and visualization tool that can show runtime events on an embedded target. It helps analyze task scheduling, interrupts and timing. I use timing evidence to understand behavior that normal logs may not explain.

> [!note]- Technical notes and follow-up
> Prepare your real recorded events, task priorities and observed timing issue. Instrumentation consumes resources and may affect timing.

## 4. What is Perfetto?

**Spoken answer**

Perfetto is a tracing and performance analysis system that can visualize events on a timeline. It helps investigate execution duration, scheduling and relationships between activities. It is useful when timing matters across components.

> [!note]- Technical notes and follow-up
> Prepare which trace format, tracks, events and export path Sagittarius actually uses. Reference: https://perfetto.dev/docs/. Do not claim system-level tracing if you only export application events.

## 5. What is OpenTelemetry?

**Spoken answer**

OpenTelemetry provides common tools and formats for collecting and exporting telemetry such as traces, metrics and logs. It helps applications produce consistent diagnostic data. It is not itself a complete monitoring backend.

> [!note]- Technical notes and follow-up
> Review SDK, spans, context propagation, exporters and sampling as applicable. Confirm which signals your integration actually supports.

## 6. How would you investigate a performance bottleneck?

**Spoken answer**

I first define the problem using measurements, such as response time or missed deadlines. I collect traces or profiles to locate the slow part. Then I make a targeted change and compare the results under the same conditions.

> [!note]- Technical notes and follow-up
> Use baseline, workload, percentiles where useful and reproducible before/after comparisons. Avoid claiming improvements without evidence.

## Active recall

- [ ] What is runtime diagnostics?
- [ ] What is the difference between logs, metrics and traces?
- [ ] What is SEGGER SystemView?
- [ ] What is Perfetto?
- [ ] What is OpenTelemetry?
- [ ] How would you investigate a performance bottleneck?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
