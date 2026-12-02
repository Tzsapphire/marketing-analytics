Marketing Analytics Engineering with dbt & Snowflake

An end-to-end analytics engineering project that transforms generated advertising and email marketing data into tested, 
documented, analytics-ready models using dbt and Snowflake.

The project demonstrates how raw marketing data can be modelled into reusable datasets that support 
campaign performance analysis, channel comparison, engagement analysis and downstream BI reporting.

Questions this model enables:

Which campaigns generate the most conversions?
Which channels produce the strongest engagement?
Are high-spend campaigns actually generating proportionate results?
Which campaigns have high CTR but weak conversion rates?
How does email performance compare across campaigns?
Which campaigns are improving or declining over time?
Where should the marketing team increase or reduce spend?
Which combinations of channel, campaign and date contribute most to performance?

# Marketing Analytics Engineering with dbt & Snowflake

An end-to-end analytics engineering project that transforms generated marketing, email campaign, 
and subscriber data into tested, documented, analytics-ready models using **dbt** and **Snowflake**.

The project demonstrates how raw marketing data can be structured into reusable fact and dimension 
models that support campaign performance analysis, channel comparison, email engagement analysis, 
and downstream BI or ad-hoc analytics.

## Business Problem

Marketing teams often work with data spread across campaign platforms, email systems, and audience sources. 
Raw data alone makes it difficult to consistently answer questions such as:

* Which campaigns generate the strongest return on spend?
* Which marketing channels perform best?
* How does campaign performance change over time?
* Which email campaigns attract engagement but fail to convert?
* Where are users dropping off in the email funnel?
* Which acquisition sources generate the most active subscribers?

This project creates a reusable analytics layer designed to answer those questions consistently.

## Architecture

```text
Generated Marketing Data
          │
          ▼
      PostgreSQL
          │
       Airbyte
          │
          ▼
      Snowflake
          │
          ▼
         dbt
          │
    ┌─────┼─────────┐
    ▼     ▼         ▼
 Staging  Intermediate  Marts
                         │
                         ▼
                Analytics / BI
```

## Data Modelling Approach

The project follows a layered dbt modelling approach:

### Staging

One staging model is created for each source table.

The staging layer is responsible for:

* standardising column names and data types;
* trimming and normalising text fields;
* handling null numeric values;
* standardising categorical fields;
* validating primary and foreign-key relationships.

Business aggregations and multi-table joins are intentionally kept out of this layer.

### Intermediate

Intermediate models centralise reusable joins and entity preparation.

For example, campaign records are enriched with information from the channel reference table so 
downstream models do not need to repeatedly resolve the same relationship.

### Marts

The marts layer exposes analytics-ready fact and dimension models for downstream analysis.

| Model                            | Grain                                   | Purpose                                                        |
| -------------------------------- | --------------------------------------- | -------------------------------------------------------------- |
| `dim_campaigns`                  | One row per campaign                    | Campaign attributes, audience, channel, dates and budget       |
| `dim_channels`                   | One row per marketing channel           | Channel metadata used for segmentation                         |
| `dim_email_lists`                | One row per email list                  | Email audience list metadata                                   |
| `dim_subscribers`                | One row per subscriber                  | Subscriber and acquisition attributes                          |
| `fct_campaign_performance`       | One row per campaign per reporting date | Campaign spend, revenue, engagement and conversion performance |
| `fct_email_campaign_performance` | One row per email campaign              | Email delivery, engagement, conversion and revenue performance |

:::dimdate tagged as never refresh
::: add snpshots to specific models


## Key Metrics

The marts provide reusable marketing metrics including:

### Campaign Performance

* Click-through rate
* Conversion rate
* Return on ad spend (ROAS)
* Cost per click
* Cost per conversion
* Cost per lead

### Email Performance

* Delivery rate
* Open rate
* Click-through rate
* Click-to-open rate
* Conversion rate
* Bounce rate
* Unsubscribe rate
* Revenue per delivered email

These metrics are calculated within the analytics layer so downstream users can rely on consistent definitions.

## Example Business Analysis

The `analyses/` directory demonstrates how analysts can consume the marts to answer stakeholder questions.

```text
analyses/
├── campaign_efficiency.sql
├── channel_performance.sql
├── campaign_trends.sql
├── email_engagement.sql
└── subscriber_analysis.sql
```

Examples include:

**Campaign efficiency**
Which campaigns generate the highest return for every unit of marketing spend?

**Channel performance**
Which marketing channels generate the strongest revenue, engagement and conversion performance?

**Campaign trends**
Is overall marketing performance improving or declining over time?

**Email engagement**
Which email campaigns achieve strong open rates but struggle to convert?

**Subscriber acquisition**
Which subscription sources generate the largest share of active subscribers?

## Data Quality

dbt tests are used to validate important assumptions in the analytics layer, including:

* primary-key uniqueness;
* required non-null values;
* referential integrity between facts and dimensions;
* relationships between campaigns, email lists and subscriber records.

This helps prevent invalid records from silently propagating into downstream analysis.

## Project Structure

```text
.
├── analyses/
│   ├── campaign_efficiency.sql
│   ├── campaign_trends.sql
│   ├── channel_performance.sql
│   ├── email_engagement.sql
│   └── subscriber_analysis.sql
│
├── macros/
│   └── generate_custom_schema.sql
│
├── models/
│   ├── staging/
│   │   ├── _sources.yml
│   │   ├── _staging_models.yml
│   │   ├── stg_campaigns.sql
│   │   ├── stg_campaign_performance.sql
│   │   ├── stg_channels.sql
│   │   ├── stg_email_campaigns.sql
│   │   ├── stg_email_lists.sql
│   │   └── stg_subscribers.sql
│   │
│   ├── intermediate/
│   │   ├── _intermediate_models.yml
│   │   ├── int_campaigns_enriched.sql
│   │   └── int_email_campaigns_enriched.sql
│   │
│   └── marts/
│       ├── _marts_models.yml
│       ├── dim_campaigns.sql
│       ├── dim_channels.sql
│       ├── dim_email_lists.sql
│       ├── dim_subscribers.sql
│       ├── fct_campaign_performance.sql
│       └── fct_email_campaign_performance.sql
│
├── dbt_project.yml
├── packages.yml
└── README.md
```

## Tech Stack

* **dbt** — transformation, modelling, testing and documentation
* **Snowflake** — cloud data warehouse
* **PostgreSQL** — source database
* **Airbyte** — source-to-warehouse ingestion
* **SQL** — transformation and analytical querying

## Running the Project

Install dbt packages:

```bash
dbt deps
```

Validate the project:

```bash
dbt debug
```

Build models and run tests:

```bash
dbt build
```

Generate dbt documentation:

```bash
dbt docs generate
dbt docs serve
```

## Future Improvements

Possible extensions include:

* building a BI dashboard on top of the marts;
* adding orchestration and scheduled dbt runs;
* introducing CI checks for pull requests;
* adding source freshness monitoring;
* evaluating incremental materialisations if data volume increases.

## What This Project Demonstrates

This project demonstrates practical experience with:

* analytics engineering;
* dimensional modelling;
* dbt project organisation;
* data quality testing;
* reusable metric design;
* translating raw data into business-facing analytical datasets;
* writing downstream SQL for stakeholder questions.


Generated Data
     │
     ▼
 PostgreSQL
     │
  Airbyte
     │
     ▼
 Snowflake
     │
     ▼
    dbt
 ┌───┼──────────┐
 ▼   ▼          ▼
Staging  Intermediate  Marts
                    │
                    ▼
             Analytics / BI



dim_channels
     │
     ▼
dim_campaigns ───────────────┐
     │                       │
     ▼                       ▼
fct_campaign_performance   fct_email_campaign_performance
                              │
                              ▼
                       dim_email_lists
                              │
                              ▼
                       dim_subscribers




### Using the starter project

Try running the following commands:
- dbt run
- dbt test


### Resources:
- Learn more about dbt [in the docs](https://docs.getdbt.com/docs/introduction)
- Check out [Discourse](https://discourse.getdbt.com/) for commonly asked questions and answers
- Join the [chat](https://community.getdbt.com/) on Slack for live discussions and support
- Find [dbt events](https://events.getdbt.com) near you
- Check out [the blog](https://blog.getdbt.com/) for the latest news on dbt's development and best practices
