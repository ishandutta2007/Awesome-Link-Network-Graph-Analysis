# Awesome-Link-Network-Graph-Analysis

## Top Link & Network Graph Analysis Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Link Analysis, Knowledge & Property Graph Databases, OSINT Entity Resolution, Visual Network Exploration & Graph Analytics*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Link & Network Graph Analysis**. These systems uncover hidden relationships, multi-hop pathways, fraud rings, supply-chain dependencies, and threat actor networks across massive connected datasets—combining graph databases (Cypher, Gremlin, GQL), interactive force-directed and timeline link visualizations, entity resolution, centrality/community detection algorithms, and GraphRAG.



**Examples** include Palantir Network Graph Analysis (Gotham / Foundry), Neo4j Aura, Linkurious, Cambridge Intelligence (KeyLines / ReGraph), Maltego, TigerGraph, Graphistry, GraphAware Hume, Sayari, and Quantexa (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open-source property graph databases (Neo4j Community, Memgraph, FalkorDB, Apache AGE, Kùzu, JanusGraph, NebulaGraph), visual link analysis and OSINT workbenches (Gephi, Cytoscape, OpenCTI, SpiderFoot), web graph visualization libraries (Sigma.js, Cytoscape.js, Cosmograph, G6), and Python graph algorithm suites (NetworkX, igraph, NetworKit) — ideal for fraud investigators, threat intelligence analysts, data scientists, and graph engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Network Graph Analysis (Gotham / Foundry)](https://palantir.com)** | Enterprise investigative and operational link-analysis platform fusing disparate intelligence, financial, and supply-chain datasets into interactive multi-hop entity graphs. | Enterprise contracts (multi-million dollar deployments; Foundry compute-seconds metered by vCPU/RAM/GPU). | No self-serve free tier; structured enterprise "Trial Software Licenses" / pilots available by scoped evaluation. | ~$490B–$500B market cap ($4.48B FY2025 revenue) |
| **[Quantexa](https://quantexa.com)** | Contextual Decision Intelligence platform combining dynamic entity resolution with network graph generation for anti-money laundering (AML) and credit risk. | Enterprise sales-led licensing (UK G-Cloud / public contracts range from tens of thousands to multi-million GBP/year). | No self-serve free trial; custom demos and Proof-of-Concept (PoC) engagements via sales. | $2.6B valuation (>$100M ARR) |
| **[Neo4j Aura (AuraDB & AuraDS)](https://neo4j.com)** | Fully managed cloud graph database and graph data science platform featuring Cypher querying, Neo4j Bloom visual exploration, and 65+ distributed graph algorithms. | AuraDB Professional starts at **$0.09/GB/hr** (~$65/month for 1 GB); Business Critical from **$0.20/GB/hr** (2 GB min). | **AuraDB Free (forever):** up to 200,000 nodes & 400,000 relationships, 1 instance, auto-pauses after 3 days of no writes (deleted after 30 days). | ~$2.34B valuation (>$200M ARR) |
| **[Sayari](https://sayari.com)** | Commercial risk intelligence and corporate ownership graph platform mapping global beneficial ownership, trade flows, and sanctions exposure across jurisdictions. | Annual SaaS subscription quoted per seat, data depth, and API usage. | No self-serve free trial or free tier; custom product demos with real-world compliance walkthroughs. | ~$1.2B valuation ($235M Series D) |
| **[TigerGraph Cloud](https://tigergraph.com)** | Distributed parallel native graph database and analytics platform built for real-time deep-link traversal, fraud detection, and entity resolution at petabyte scale. | TigerGraph Savanna pay-as-you-go starts at **~$1.00/hr** (`TG-00`: 2 vCPU, 16 GB RAM) + **$0.025/GB/mo** storage. | **Free Community / Cloud Tier:** up to 300 GB Graph + Vector storage, 1 free cluster, auto-pauses after 1 hr inactivity (terminates after 7 days). | $611M valuation (est. $30M–$35M ARR) |
| **[Linkurious Enterprise](https://linkurious.com)** | Graph visualization and investigation platform enabling fraud, AML, and cyber analysts to query, expand, and detect suspicious network patterns over Neo4j and graph stores. | Starts around **€490/user/month** (seat-based SaaS / Enterprise tiers). | **30-day free trial** on Linkurious Enterprise Cloud (cancel anytime before trial ends). | $17M–$100M+ est. valuation (acquired by Nuix Dec 2025; est. $3.7M–$5.1M ARR) |
| **[Maltego](https://maltego.com)** | All-in-one OSINT and graphical link analysis workbench aggregating hundreds of threat intelligence, corporate registry, and cyber investigation transforms. | Entry/Standard from **~€3,000/year**; Professional plans **€7,500–$9,900+/user/year**. | **Basic / Basic+ Free Tier:** €0/mo, 200–1,000 Maltego credits/month, capped at 24 results per Transform run. | Est. $18.5M–$25M+ ARR (private, valuation undisclosed) |
| **[Cambridge Intelligence (KeyLines & ReGraph)](https://cambridge-intelligence.com)** | Commercial JavaScript and React graph visualization SDKs engineered for high-density link analysis, social network exploration, and geospatial-temporal timelines. | Annual commercial SDK subscription (1–3 year terms, quoted per internal vs. OEM deployment). | **21-day free trial license** (SDKs, playground, engineering support) + optional 3-month PoC licenses. | Est. $15M–$18.1M annual revenue (bootstrapped) |
| **[GraphAware Hume](https://graphaware.com)** | Graph-powered intelligence and insights engine uniting NLP entity extraction, knowledge graph orchestration, and collaborative link-analysis investigations. | Yearly licenses start around **£150,000 GBP/year** (plus underlying Neo4j license). | No self-serve free trial; live demos and sales-led PoC engagements available. | Est. $4.4M–$4.9M annual revenue (private) |
| **[Graphistry](https://graphistry.com)** | GPU-accelerated visual graph intelligence platform rendering millions of nodes and edges in the browser with automated UMAP clustering and AI investigation workflows. | Cloud Marketplaces (AWS/Azure) start around **~$1.47/hr** software fee + GPU instance fees; Hub Pro & BYOL tiers. | **Graphistry Hub Public (forever free):** shared GPU cloud with usage limits, no hardware isolation, no hosted Jupyter GPU notebooks, public/unlisted sharing. | Est. $2M–$2.5M annual revenue ($2.3M funding) |



## Open-Source GitHub Projects



- **[Gephi (`gephi/gephi`)](https://github.com)**  

  GPL-3.0 industry-standard open-source desktop network analysis and link visualization platform supporting ForceAtlas2 layouts, modularity clustering, and dynamic temporal graphs.



- **[Cytoscape (`cytoscape/cytoscape`)](https://github.com)**  

  LGPL-2.1 open-source software platform for visualizing complex molecular, social, and enterprise interaction networks with hundreds of community analysis plugins.



- **[Cytoscape.js (`cytoscape/cytoscape.js`)](https://github.com)**  

  MIT-licensed pure JavaScript graph theory and interactive network visualization library powering browser-based link analysis apps and custom investigative portals.



- **[Sigma.js (`jacomyal/sigma.js`)](https://github.com)**  

  MIT-licensed WebGL-accelerated JavaScript library built for rendering and exploring large interactive network graphs with tens of thousands of nodes smoothly in the browser.



- **[AntV G6 (`antvis/G6`)](https://github.com)**  

  MIT-licensed high-performance graph visualization engine in TypeScript offering Canvas/WebGL rendering, combo grouping, and rich investigative link-analysis interactions.



- **[OpenCTI (`OpenCTI-Platform/opencti`)](https://github.com)**  

  Apache-2.0 open-source cyber threat intelligence platform structuring STIX 2.1 entities and observables into interactive knowledge graphs with visual link-analysis workbenches.



- **[Neo4j Community Edition (`neo4j/neo4j`)](https://github.com)**  

  GPL-3.0 open-source native property graph database featuring the Cypher query language, ACID transactions, vector indexing, and Neo4j Browser graph visualization.



- **[Memgraph (`memgraph/memgraph`)](https://github.com)**  

  BSL-1.1 / open-source high-performance in-memory C++ graph database compatible with Cypher and Neo4j drivers, built for real-time streaming graph analytics with MAGE algorithms.



- **[FalkorDB (`FalkorDB/FalkorDB`)](https://github.com)**  

  SSPLv1 open-source ultra-fast property graph database powered by sparse adjacency matrices (GraphBLAS) and linear algebra for low-latency multi-hop traversal and GraphRAG.



- **[Apache AGE (`apache/age`)](https://github.com)**  

  Apache-2.0 PostgreSQL extension adding openCypher property graph storage, hybrid SQL+Cypher querying, and `age-viewer` visual link exploration directly inside Postgres.



- **[Kùzu (`kuzudb/kuzu`)](https://github.com)**  

  MIT-licensed embeddable, columnar property graph database ("DuckDB for graphs") optimized for fast analytical Cypher queries, vector search, and zero-copy Arrow integration.



- **[JanusGraph (`JanusGraph/janusgraph`)](https://github.com)**  

  Linux Foundation Apache-2.0 scalable distributed graph database supporting Apache Gremlin traversal over Cassandra, ScyllaDB, HBase, and Elasticsearch backends.



- **[NebulaGraph (`vesoft-inc/nebula`)](https://github.com)**  

  Apache-2.0 distributed, linearly scalable open-source graph database engineered for ultra-low-latency multi-hop queries across billions of vertices and trillions of edges.



- **[NetworkX (`networkx/networkx`)](https://github.com)**  

  BSD-3-Clause foundational Python library for creating, manipulating, and analyzing complex network structures, shortest paths, centrality, and community detection.



- **[NetworKit (`networkit/networkit`)](https://github.com)**  

  MIT-licensed high-performance C++/Python toolkit featuring parallelized algorithms for analyzing massive complex networks with millions of nodes and edges.



- **[SpiderFoot (`smicallef/spiderfoot`)](https://github.com)**  

  MIT-licensed open-source OSINT automation tool integrating 200+ intelligence modules with interactive node-link graph visualization for entity and attack-surface mapping.



- **[Senzing / Zingg (`zinggAI/zingg`)](https://github.com)**  

  AGPL-3.0 open-source scalable entity resolution engine built on Apache Spark deduplicating and linking fuzzy customer, corporate, and watchlist records into unified graph nodes.



### Additional Strong Open-Source Options



- **[Cosmograph (`cosmograph-org/cosmograph`)](https://github.com)** for GPU-accelerated WebGL force-directed graph visualization capable of rendering millions of links in the browser.

- **[Graph-tool (`tiagopeixoto/graph-tool`)](https://skewed.de)** and **[python-igraph (`igraph/python-igraph`)](https://github.com)** for C++ core graph algorithms with fast Python bindings.

- **[Tulip (`Tulip-Dev/tulip`)](https://github.com)** for an LGPL-3.0 information visualization framework dedicated to interactive analysis of huge relational networks.

- **[BloodHound Community Edition (`SpecterOps/BloodHound`)](https://github.com)** for an Apache-2.0 attack-path link analysis platform mapping hidden privilege-escalation graphs across Active Directory and Azure.

- **[OpenSanctions (`opensanctions/opensanctions`)](https://github.com)** for open-source FollowTheMoney (FtM) entity graph datasets and tooling covering global PEPs, sanctions, and corporate ownership.



**Frameworks for building custom systems**: Combine **Neo4j Community / Memgraph / Apache AGE** (for Cypher graph storage) with **Zingg** (for fuzzy entity resolution), **NetworkX / NetworKit** (for centrality & fraud-ring algorithms), and **Sigma.js / Cytoscape.js / Gephi** (for interactive link visualization) for a complete, self-hosted investigative graph platform.



## How to Contribute



1. Fork the repo.
