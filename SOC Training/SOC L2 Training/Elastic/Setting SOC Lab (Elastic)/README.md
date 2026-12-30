# 🔎 Elastic Lab – Elastic Stack & SIEM

## 🎯 What I Learned

- Understood the core components of the Elastic Stack, including Elasticsearch, Kibana, Fleet Server, and Elastic Agent.
- Learned how to deploy and configure Elasticsearch and Kibana.
- Set up Fleet Server and enrolled an Elastic Agent to collect host logs.
- Integrated Apache logs and explored parsed access events in Kibana.
- Created custom ingest pipelines using Grok and Date processors.
- Onboarded custom VPN logs using Filestream.
- Built dashboards and visualizations to analyze VPN activity and security events.

## 🛠️ Tasks Completed

1. **Deploy Elasticsearch and Kibana** – Installed and configured Elasticsearch and Kibana, adjusted settings, started services, and completed the initial Kibana setup.

2. **Deploy Fleet Server and Elastic Agent** – Configured Fleet Server, enrolled an Elastic Agent, and verified incoming host logs through Kibana Discover.

3. **Integrate Apache Logs** – Enabled the Apache integration and explored parsed access logs to understand web server activity.

4. **Manage Custom Logs** – Generated VPN logs, created a custom ingest pipeline using Grok and Date processors, and onboarded the logs through Filestream.

5. **Create Dashboards** – Saved VPN searches and created visualizations to analyze and monitor VPN activity.

## 💡 Key Takeaways

This lab gave me practical experience with the Elastic Stack and helped me understand how logs are collected, processed, searched, and visualized using Elasticsearch and Kibana.

I also gained hands-on experience with custom log ingestion, parsing, and dashboard creation, which are useful skills for SIEM operations and SOC monitoring.

## 📸 Screenshots

Refer to the Screenshots in the Repo for Further Proof

### Installing & Starting ElasticSearch

![Installation](./InstallingElasticSearch.png)

Starting

![Starting](./StartingElasticsearch.png)

### Installing & Starting Kibana

![Installing](./InstallingKibana.png)

Starting

![Starting](./StartingKibana.png)

### Fleet Server Installation

![Fleet](./FleetInstallationComplete.png)

### Verifying User Creation

![UserAdded](./CheckingUseradd.png)

### Creating an Ingest Pipeline for Custom Log Processing

![PipelineAddition](./BuildingPiplineForCustomLogs.png)

Processors

![Processors](./AddingProcessorsInPipeline.png)

### Creating Kibana Visualizations

![Visualization](./CreatedVisualization.png)

---

> QXV0aG9yOiBodHRwczovL2dpdGh1Yi5jb20vSEctNzU=
