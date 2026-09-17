# Key Knowledge Graphs and Ontologies

> **Wikidata**: Uses the item Q5 to represent a "human" and links it using property mappings (like owl:equivalentClass or specific instance matching) to schema:Person from the Schema.org vocabulary.

> **Schema.org:** Defines Person as a primary top-level class encompassing living, dead, undead, or fictional human beings.

> **YAGO (Yet Another Great Ontology):** Integrates Wikipedia and Wikidata, utilizing formal logic via [Web Ontology Language (OWL)](https://www.w3.org/TR/owl2-primer/) to assign concrete instances of humans directly to the schema:Person class.

> **Basic Formal Ontology (BFO) / Upper Ontologies:** Treat granular taxonomic distinctions differently, placing a human in biological hierarchies while mapping social agents under a broader person or agent designation.

# Recommended approach for ucm:
A stand-alone ucm:Person class defined equivalently to BFO Human
