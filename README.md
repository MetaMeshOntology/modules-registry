# Meta Mesh Ontology – Modules Registry

The Modules Registry serves as the central directory of all domain-specific ontology modules within the Meta Mesh Ontology (MMO).
It provides a curated overview, version tracking, and metadata registry for every MMO-integrated module, ensuring transparency, discoverability, and interoperability across the ontology ecosystem.

## 🔍 Purpose and Scope

The registry’s purpose is to maintain a unified index of all modular extensions that contribute to the MMO framework.
Each module represents a domain-specific semantic layer (e.g., clinical, environmental, social, cognitive, or infrastructural) that extends the Core Domain Framework (CDF) and links back to the foundational classes of the Basic Formal Ontology (BFO)
.

The registry ensures that all modules:

- Follow a consistent naming and definition convention  
- Are version-controlled and license-aligned  
- Contain metadata, provenance, and FAIR-compliant documentation  
- Are cross-linked via metam:isPartOfModule and metam:isRefinementOf relations  

## 🧩 Architecture and Integration

The Modules Registry functions as the integration backbone of the MMO modular system.
Each module contributes to a semantic network of interoperable ontologies.
Modules are developed independently but validated and registered through the central registry to ensure structural and logical coherence.

The registry currently includes:

| Module | Focus Domain | Status | Link |
|:--------|:--------------|:--------|:------|
| [ACESO](https://github.com/MetaMeshOntology/aceso-module) | Healing processes and recovery trajectories | ✅ Stable | `v1.0.0` |
| [AWARE](https://github.com/MetaMeshOntology/aware-module) | Awareness, cognition, mental state dynamics | ✅ Stable | `v1.0.0` |
| [GO](https://github.com/MetaMeshOntology/go-module) | Gene Ontology integration and molecular processes | ✅ Stable | `v1.0.0` |
| [HiTOP](https://github.com/MetaMeshOntology/hitop-module) | Dimensional psychopathology | ✅ Stable | `v1.0.0` |
| [ICD-10](https://github.com/MetaMeshOntology/icd10-module) | Diagnostic classification | ✅ Stable | `v1.0.0` |
| [ISO 37120](https://github.com/MetaMeshOntology/iso37120-module) | Urban sustainability and quality-of-life indicators | ✅ Stable | `v1.0.0` |
| [LOINC](https://github.com/MetaMeshOntology/loinc-module) | Laboratory and observation codes | ✅ Stable | `v1.0.0` |
| [SNOMED CT](https://github.com/MetaMeshOntology/snomed-module) | Clinical findings and procedures | ✅ Stable | `v1.0.0` |
| [SOHO](https://github.com/MetaMeshOntology/soho-module) | Social determinants of health | ✅ Stable | `v1.0.0` |
| [UMLS](https://github.com/MetaMeshOntology/umls-module) | Terminology mapping and semantic alignment | ✅ Stable | `v1.0.0` |


## 🧠 Ontological Principles

Each registered module:

- Inherits from CDF intermediary classes  
- Implements BFO-compliant upper ontology alignment  
- Applies the Two-Part Definition Rule (genus + differentia)  
- Is documented with rdfs:comment, metam:isPartOfModule, and rdfs:isDefinedBy  
- Is validated against the MMO architectural constraints  
- This ensures semantic coherence, traceability, and modular extensibility across all domains  

## 🧪 Validation and FAIR Compliance

All registered modules are:

✅ RDF/XML (OWL) syntax-validated  
✅ FAIR-compliant (Findable, Accessible, Interoperable, Reusable)  
✅ Licensed under Creative Commons Attribution 4.0 (CC BY 4.0)  
✅ Mapped through persistent URIs (PURLs) for long-term access  

Registry validation ensures that each ontology module is logically consistent and interoperable within the broader MMO network.

## 📖 Citation

If you refer to the registry in your work, please cite:

Meta Mesh Ontology – Modules Registry
Version 1.0.0 (2025-10-25)
MetaMeshOntology GitHub
[https://github.com/MetaMeshOntology/modules-registry](https://github.com/MetaMeshOntology/modules-registry)

For background on the MMO framework and evaluation, also cite:

Blitz R, Richter M, Kerber A, Leenings R, Thun S, Opel N.
Meta Mesh Ontology for Cross-Domain Mental Health Knowledge Integration:
Development and Evaluation Study.
JMIR Ment Health. 2026;13:e96311.
https://doi.org/10.2196/96311

For reproducibility, also identify the artifact release or Git commit used in your work.

## 🛠 Contributing

Contributions are welcome! Please open issues or submit pull requests via GitHub. All changes should conform to the naming conventions, definition rules, and modular structure of the MMO system.


## 📬 Contact

To get involved or reach out to the maintainers, join our [Slack Workspace](https://metameshontology.slack.com).  
Maintained by the [Meta Mesh Ontology Team](https://github.com/MetaMeshOntology).

---

## 📄 License

Shield: [![CC BY 4.0][cc-by-shield]][cc-by]  
This work is licensed under a  
[Creative Commons Attribution 4.0 International License][cc-by].  

[![CC BY 4.0][cc-by-image]][cc-by]

[cc-by]: http://creativecommons.org/licenses/by/4.0/  
[cc-by-image]: https://i.creativecommons.org/l/by/4.0/88x31.png  
[cc-by-shield]: https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg

