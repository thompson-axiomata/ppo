## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> Plant Phenology Ontology · Independent study guide

[Explore Plant Phenology Ontology in WebVOWL](https://webvowl.thompsonaxiomata.com/#ppo-official) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/ppo/) · [Publisher resource](https://obofoundry.org/ontology/ppo.html)

2026-05-06 · PPO developers. Release OWL, including its merged imports. [Publisher download](https://raw.githubusercontent.com/PlantPhenoOntology/ppo/a30510cc40bf486a6dc92f435e752608e0d81e84/ppo.owl)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="Plant Phenology Ontology (PPO) architecture: top level, reused ontologies, domain"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/ppo/"><img src="https://raw.githubusercontent.com/thompson-axiomata/ppo/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of Plant Phenology Ontology, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/ppo/) · 376 classes, 15 properties |
| **Persistent IRI** | <http://purl.obolibrary.org/obo/ppo.owl> ([OBO PURL](https://obofoundry.org/id-policy)) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/ppo> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/ppo/> |
| **License** | [CC BY 3.0](https://obofoundry.org/ontology/ppo.html) |

Compare flowering or leaf-out observations across data sources that record plant life stages differently.

```mermaid
flowchart LR
    A["Oak tree"] -->|"observed with"| B["Open flowers"]
    B -->|"reported by"| C["Observer"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [PlantPhenoOntology/ppo](https://github.com/PlantPhenoOntology/ppo) at [`a30510cc40`](https://github.com/PlantPhenoOntology/ppo/commit/a30510cc40bf486a6dc92f435e752608e0d81e84). The diagram, documentation and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/ppo/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=ppo">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=ppo">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=ppo">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=ppo">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=ppo">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=ppo">Book a call</a></p>

---


![Build Status](https://github.com/PlantPhenoOntology/ppo-odk/workflows/CI/badge.svg)
# Plant Phenology Ontology

Description: An ontology that defines plant phenological classes and is used to run the plantphenology.org data portal. Reuses terms from PO and PATO where possible.

More information can be found at http://obofoundry.org/ontology/ppo

## Versions

### Stable release versions

The latest version of the ontology can always be found at:

http://purl.obolibrary.org/obo/ppo.owl

(note this will not show up until the request has been approved by obofoundry.org)

### Editors' version

Editors of this ontology should use the edit version, [src/ontology/ppo-edit.owl](src/ontology/ppo-edit.owl - owl)

## Contact

Please use this GitHub repository's [Issue tracker](https://github.com/PlantPhenoOntology/ppo-odk/issues) to request new terms/classes or report errors or specific concerns related to the ontology.

## Acknowledgements

This ontology repository was created using the [Ontology Development Kit (ODK)](https://github.com/INCATools/ontology-development-kit).
