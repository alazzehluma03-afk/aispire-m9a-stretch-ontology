### (i) Subclass-Aware Query (Uses rdfs:subClassOf*)
PREFIX : <http://example.org/conflict#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?weapon ?label
WHERE {
    ?weapon rdf:type/rdfs:subClassOf* :WeaponSystem .
    OPTIONAL { ?weapon rdfs:label ?label }
}

---

### (ii) SKOS-Disambiguated Query (Matches via skos:prefLabel OR skos:altLabel)
PREFIX : <http://example.org/conflict#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT ?weapon ?prefName
WHERE {
    ?weapon skos:prefLabel ?prefName .
    { ?weapon skos:prefLabel "Iskander-M" }
    UNION
    { ?weapon skos:altLabel "SS-26 Stone" }
}

---

### (iii) Domain-Specific Query
PREFIX : <http://example.org/conflict#>

SELECT ?operation ?weapon
WHERE {
    :Russia :involvedIn ?operation .
    ?weapon :deployedBy :Russia .
}