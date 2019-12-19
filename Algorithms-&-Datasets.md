The idea behind choosing these algorithms.

Instances, thesauri, ontologies, external knowledge, schema information, structural similarities of graph formed by attributes. 

Algorithms:
 - [X] CUPID
 - [X] COMA++
 - [X] Clustering (having issues with histograms)
 - [X] Seeping Semantics
 - [X] Metanome (PK-FK Funcitonal dependencies mining)
 - [ ] Similarity Flooding
 - [ ] Similarity Distances
 - [ ] Sherlock (optional)

Cases to benchmark: 

|               | Exact | Approximate |
|---------------|-------|-------------|
| **Joinable**  | yes   |     yes     |
| **Unionable** | yes   |     yes     |


Evaluation Metrics:
 - [ ] Precision@10/100/1000
 - [ ] Recall@10/100/1000
 - [ ] NDCG (?)

Datasets:
 - [X] TPC-H (KP has split all views and tables that are described in the clustering paper). All are unionable cases. Need to split vertically.  - TOP PRIORITY
 - [ ] TPC-DI (?)
 - [ ] OpenData (Miller?)
 - [ ] MusicBrainz (?)
 - [ ] ING (?)

WiP split tables unti multiple tables. 