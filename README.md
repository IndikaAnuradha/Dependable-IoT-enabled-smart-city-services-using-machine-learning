# DEDICATE — Dependable IoT Smart City Applications

**Building Dependability into IoT Smart City Applications: Enabling Reliable and Resilient Services**

A competitive research proposal submitted to the **Research Council of Norway (RCN / Norges forskningsråd)** under the FRIPRO programme (Young Researcher Talents). DEDICATE proposed a framework for improving the dependability of heterogeneous IoT-enabled smart-city services through failure analysis, mathematical modeling, machine learning and experimental validation.

> **Proposal evaluation: 5/7 · Funding outcome: not selected for funding.**
>
> This repository documents the research concept and proposal-development experience. It is not a funded project report or an implemented software release.

## Project at a glance

| Item | Details |
|---|---|
| Acronym | DEDICATE |
| Project manager designated in the proposal | Dr. Indika A. M. Balapuwaduge |
| Proposal year | 2019 |
| Funding agency | Research Council of Norway (RCN) |
| Funding programme | FRIPRO — Young Researcher Talents |
| Proposed lead institution | University of Agder (UiA), Department of ICT |
| Proposed research partners | Simula Research Laboratory (Norway); Universitat Politècnica de València (Spain) |
| Planned duration | 42 months |
| Evaluation score | 5 out of 7 (reported by the applicant) |
| Funding status | Not selected for funding |

## Research motivation

Smart-city applications increasingly rely on interconnected sensors, actuators, wireless communication networks and software platforms. Their heterogeneous service requirements and exposure to component failures, communication disruptions and complex dependencies create challenges for reliable service delivery.

DEDICATE aimed to treat **dependability as a service** for existing IoT infrastructures rather than introducing another general-purpose smart-city communication platform. The proposal considered four related dependability attributes (RARM):

- **Reliability:** continuity of correctly functioning services.
- **Availability:** readiness of services and resources when required.
- **Robustness:** ability to maintain acceptable operation under disturbances and changing conditions.
- **Maintainability:** ability to restore or maintain required functionality.

A central research question was how to jointly assess and improve these attributes while accommodating different service requirements and failure characteristics, including cascading and common-cause failures.

## Proposed dependability framework

![Figure 1.1 — DEDICATE's proposed framework for improving dependability in IoT smart-city applications](figures/figure-1-1-dedicate.png)

*Figure 1.1. Overview of DEDICATE: Proposed Dependability Framework for IoT Smart City Applications. Extracted from the original 2019 project description (page 3).*

The framework links smart-city service requirements and failure data to statistical analysis, machine learning, Markov modeling and Petri nets. These methods were proposed to support the development of dependability models and improvement mechanisms, with simulation and experimental validation intended to assess the resulting solutions.

## Research objectives

1. **Characterize the dependability of smart-city IoT services.** Identify service requirements, failure modes, dependencies, and spatial and temporal influences on service performance.
2. **Develop models and enhancement mechanisms.** Design a multi-attribute dependability framework, combining failure-repair modeling with machine-learning-based prediction and proactive fault tolerance.
3. **Evaluate and validate the proposed framework.** Compare theoretical analyses and computer simulations with laboratory testbed measurements and prospective real-world smart-city experiments.

## Proposed research methodology

| Research component | Planned approach |
|---|---|
| Data collection and failure analysis | Statistical processing, normalization, failure characterization and parametric modeling |
| Mathematical dependability modeling | Markov chains, stochastic Petri nets, failure-repair processes and combined RARM metrics |
| Machine learning | Supervised and unsupervised fault detection, hidden Markov models where appropriate, and predictions of resource availability and failure occurrence |
| Wireless IoT communication | Analysis of heterogeneous IoT communication systems, including 4G+/5G reliability and latency requirements |
| Simulation and software modeling | GoldSim, MATLAB and Möbius as proposed tools for probabilistic modeling and evaluation |
| Experimental validation | Proposed IQRF wireless mesh testbed at UiA and prospective pilot-network experiments |

## Planned work packages

| Work package | Focus | Intended contribution |
|---|---|---|
| WP1 | Data collection, integration and failure analysis | Identify dependability requirements, characterize failures and prepare data for modeling |
| WP2 | Model development and performance improvement | Develop combined dependability metrics and machine-learning-based enhancement mechanisms |
| WP3 | Implementation, testing and model validation | Implement models, establish a testbed and assess the accuracy of the proposed solutions |

## Illustrative application scenarios

The proposal identified several potential use cases:

- **Smart street lighting:** dependable remote lighting control and accurate sensing.
- **Smart parking:** accurate, timely occupancy information and service availability.
- **Electric-vehicle charging:** dependable coordination of charging demand and power-grid operating conditions.

The research concept was also relevant to cyber-physical systems and interconnected critical infrastructure, where disruptions may affect multiple dependent services.

## Research leadership and professional relevance

The proposal identifies **Dr. Indika A. M. Balapuwaduge** as its designated project manager. Developing and submitting DEDICATE demonstrates experience in:

- Competitive research proposal development for a national funding programme.
- Formulating research questions, objectives, hypotheses and technical methodology.
- Designing a research plan that integrates mathematical models, machine learning, IoT networks and experimental validation.
- Structuring work packages, milestones, deliverables and research risks.
- Planning national and international research collaboration.
- Connecting ICT dependability research to real-world infrastructure resilience, digitalization and societal needs.

These are proposal-development contributions and planned research activities; they are not claims that the proposed work packages, collaborations, experiments or deliverables were completed.

## Evaluation and funding outcome

The proposal received an evaluation score of **5/7**, as reported by the applicant. It was **not selected for funding**. The funding decision and evaluation report are not included in this repository. No grant award, project implementation or performance outcomes are claimed.

## Repository scope

This public-facing portfolio summary is based on the DEDICATE project description prepared in 2019. The original application, internal administrative details, personal contact information, source code and datasets are not included. Figure 1.1 is reproduced from the supplied proposal for documentation of the research concept.

## Research areas

`dependability` · `iot` · `smart-cities` · `resilience` · `reliability-engineering` · `markov-models` · `petri-nets` · `machine-learning` · `fault-tolerance` · `5g` · `research-proposal`
