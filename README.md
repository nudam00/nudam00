# Hi, I'm Patryk

I'm a software engineer building backend services, data platforms, and cloud
infrastructure, mainly with Python.

## PL Job Search

[PL Job Search](https://github.com/nudam00/pl-job-search) is a public Python
tool that collects offers from Polish job boards and scores them against a PDF
CV using OpenAI models.

## Specula Sol

Specula Sol is my private R&D project: an end-to-end data, ML, and automated
trading system for Solana markets. It is designed to turn market and on-chain
events into reproducible research datasets and use the resulting predictions in
a trading application.

The architecture spans four components:

- **Infrastructure:** Google Cloud infrastructure managed with Terraform and
  delivered through automated CI/CD workflows.
- **Data platform:** Prefect pipelines process raw events through Bronze,
  Silver, and Gold Delta Lake layers using Polars and Pandera, with explicit
  data contracts, quality checks, and immutable release manifests.
- **ML pipeline:** designed to take immutable Gold releases through auditable
  labeling, point-in-time-correct feature preparation, training, evaluation,
  and versioned prediction artifacts.
- **Trading application:** designed to collect live observations, evaluate
  signals, and execute configured decisions.

The repositories are private because they contain research and operational
details.

## Background

At GSK, I build internal Python and Go services on Google Cloud, including APIs
for scientific workloads and data-oriented applications. My work also covers
migration tooling, legacy-system modernization, CI/CD, observability, and
technical ownership of an application used by hundreds of users.
