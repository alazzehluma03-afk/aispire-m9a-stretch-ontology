# The Russo-Ukrainian Conflict Ontology

## Domain and Justification
This ontology models the contemporary geopolitical and military conflict between Russia and Ukraine. This domain was selected because it involves complex entities (state actors, asymmetric weapon systems, and specific operations) and rich nomenclatures. It perfectly demonstrates how semantic technology can resolve naming variances (e.g., Soviet/Russian designations vs. NATO reporting names).

## Entity Types & Relationships (Class Diagram)
* **Classes:**
  * `MilitaryActor`: Represents the nations or factions involved.
  * `WeaponSystem`: Base class for military hardware.
  * `MissileSystem` (rdfs:subClassOf `WeaponSystem`): Specialized class for guided projectiles.
  * `MilitaryOperation`: Specific battles or campaigns.
* **Properties:**
  * `involvedIn` (Domain: `MilitaryActor` -> Range: `MilitaryOperation`)
  * `deployedBy` (Domain: `WeaponSystem` -> Range: `MilitaryActor`)
  * `hasFlightRangeKM` (Domain: `MissileSystem` -> Range: xsd:integer)

## Modeling Decisions
* **Non-Obvious Decision:** I explicitly modeled `MissileSystem` as a subclass of `WeaponSystem` instead of treating "missile" as a simple literal property string. This allows systems to reason that an instance like `:IskanderM` is inherently a weapon system, enabling broader sweeping inventory queries while reserving range metrics exclusively for long-range projectiles.
* **SKOS & Subclass Implementation:** * `rdfs:subClassOf`: Applied to `:MissileSystem`. It enables subclass-aware SPARQL queries to fetch all military hardware seamlessly using property paths (`rdf:type/rdfs:subClassOf*`).
  * `skos:prefLabel` + `skos:altLabel`: Applied to instances like `:IskanderM` (`prefLabel: "Iskander-M"`, `altLabel: "SS-26 Stone"`). This handles terminology ambiguity between Russian industrial names and NATO designations, ensuring data integration regardless of the reporting source.
* **OPTIONAL Property Documentation:** The property `:hasFlightRangeKM` is designed as an optional attribute. It is applied to `:IskanderM` and `:StormShadow` because ranges are critical for missiles, but omitted entirely from `:Himars` (which is mobile artillery), verifying correct behavior without crashing rigid schemas.