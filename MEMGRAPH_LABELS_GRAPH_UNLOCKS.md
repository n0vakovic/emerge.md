# Memgraph Label Skills — Graph Unlocks at L4

Context graph evaluation for [memgraph/experimental PR #31](https://github.com/memgraph/experimental/pull/31).

| Skill | L4 Unlock | What It Feels Like | Graph Algorithm | Cypher Sketch |
|---|---|---|---|---|
| priority labels | Corrections generalize to similar issues | "Replication + external reporter → S1" learned from 4 overrides, applied to 200 future issues | Label propagation | `MATCH (d)-[:OVERRIDDEN_BY]->(d2), (d)-[:DECIDED_ON]->(i)-[:SIMILAR_TO]->(i2) SET i2.suggested_severity = d2.value` |
| priority labels | Effort calibrates from resolution data | "Issues like this took 2 devs, 3 weeks — Effort-High confirmed" | Similarity / kNN | `MATCH (i)-[:RESOLVED_BY]->(pr) WITH i, pr.days_to_merge AS actual MATCH (i)-[:SIMILAR_TO]->(i2 {status:'open'}) RETURN i2.number, avg(actual)` |
| priority labels | Identifies weakest dimensions | "Frequency overridden 40% of the time — your least reliable dimension" | Centrality on override graph | `MATCH (d:Decision {type:'frequency'})-[:OVERRIDDEN_BY]->() RETURN d.type, count(*) ORDER BY count(*) DESC` |
| capability labels | Capability clusters from co-occurrence | "replication + HA always together. bolt + security 43% of the time" | Community detection | `CALL community.detect() YIELD node, community WHERE node:Label RETURN community, collect(node.name)` |
| capability labels | Taxonomy drift detected automatically | "speed-or-performance unused 6 weeks — stability absorbed its cases" | Temporal patterns + node activity | `MATCH (l:Label {name:'speed or performance'})<-[:DECIDED_ON]-(d) WITH max(d.timestamp) AS last WHERE duration.between(last, datetime()) > duration('P6W') RETURN l.name` |
| source labels | Infers source when project missing | "This person filed 7 customer issues. No project here, but likely customer" | Link prediction | `MATCH (p:Person)-[:FILED]->(i)-[:HAS]->(l:Label {type:'source'}) WITH p, l.value AS src, count(*) AS c RETURN p.name, collect(src)[0]` |
| source labels | New projects auto-mapped | "'AI Research Partnerships' — first 2 issues both community. Auto-adding" | Label propagation | `MATCH (proj)<-[:BELONGS_TO]-(i)-[:HAS]->(l {type:'source'}) WITH proj, l.value, count(*) AS c WHERE c >= 2 MERGE (proj)-[:IMPLIES]->(l)` |
| orchestrator | Cross-dimension coherence checks | "S1 + Monthly only 3% of historical cases — flagging contradictory" | Path finding + frequency | `MATCH (i)-[:HAS]->(s {value:'S1'}), (i)-[:HAS]->(f {value:'Monthly'}) RETURN count(i) AS combo_count` |
| orchestrator | Cross-skill pattern mining | "Customer issues cluster around bolt + HA capabilities" | Community detection across label types | `MATCH (i)-[:HAS]->(l1 {type:'source', value:'customer'}), (i)-[:HAS]->(l2 {type:'capability'}) RETURN l2.name, count(*)` |
| orchestrator | Priority grounded in resolution outcomes | "S1/Most/Weekly/High cluster: median 2.3 weeks to resolve" | Multi-hop aggregation | `MATCH (i)-[:HAS]->(l), (i)-[:RESOLVED_BY]->(pr) WITH i, collect(l.value) AS labels, pr.days_to_merge AS res RETURN labels, avg(res)` |

---

*Generated from emerge.md evaluation frameworks applied to memgraph/experimental PR #31 (2026-01-29)*
