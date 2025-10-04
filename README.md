<img src = "https://raw.githubusercontent.com/ALucek/GraphRAG-Breakdown/bf302b676ea1dce29b8319b5dd8f28509bedce1d/media/graph_start.png"         alt="Example Graph" width = 600>
<img src = "https://raw.githubusercontent.com/ALucek/GraphRAG-Breakdown/bf302b676ea1dce29b8319b5dd8f28509bedce1d/media/table_comp.png" alt="Table to Graph" width = 600>

## 3 Main Components of Knowledge Graphs

**Entity**

<img src="https://raw.githubusercontent.com/ALucek/GraphRAG-Breakdown/bf302b676ea1dce29b8319b5dd8f28509bedce1d/media/entities.png" width=500>

An Entity is a distinct object, person, place, event, or concept that has been extracted from a chunk of text through LLM analysis. Entities form the nodes of the knowledge graph. During the creation of the knowledge graph, when duplicate entities are found they are merged while preserving their various descriptions, creating a comprehensive representation of each unique entity.

**Relationship**

<img src="https://raw.githubusercontent.com/ALucek/GraphRAG-Breakdown/bf302b676ea1dce29b8319b5dd8f28509bedce1d/media/relationship.png" width=400>

A Relationship defines a connection between two entities in the knowledge graph. These connections are extracted directly from text units through LLM analysis, alongside entities. Each relationship includes a source entity, target entity, and descriptive information about their connection. When duplicate relationships are found between the same entities, they are merged by combining their descriptions to create a more complete understanding of the connection.

**Community**

<img src="https://raw.githubusercontent.com/ALucek/GraphRAG-Breakdown/bf302b676ea1dce29b8319b5dd8f28509bedce1d/media/communities.png" width=200>

A Community is a cluster of related entities and relationships identified through hierarchical community detection, generally using the [Leiden Algorithm](https://en.wikipedia.org/wiki/Leiden_algorithm). Communities create a structured way to understand different levels of granularity within the knowledge graph, from broad overviews at the top level to detailed local clusters at lower levels. This hierarchical structure helps in organizing and navigating complex knowledge graphs.
