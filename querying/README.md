# Querying the COMON Knowledge Base

The COMON KB consists of **3 separate datasets**, each hosted on its own SPARQL endpoint. Because all three are built on the same COMON ontology vocabulary, they are fully interoperable — the same query runs against any of them and results can be seamlessly integrated.

| Dataset | SPARQL Endpoint | Contents |
|---------|----------------|----------|
| COMON | `http://semanticannotations.ijs.si:3030/COMON/sparql` | All metadata (3 problems, 15 algorithms, 47 experiments) and the experiment data of 41 experiments (13 algorithms, 14 implementations) across 3 problem instances |
| COMON_DMulti-MADS-PB | `http://semanticannotations.ijs.si:3030/COMON_DMulti-MADS-PB/sparql` | Experiment data for DMulti-MADS-PB on 3 problem instances (3 experiments) |
| COMON_MO-CMA-ES | `http://semanticannotations.ijs.si:3030/COMON_MO-CMA-ES/sparql` | Experiment data for MO-CMA-ES on 3 problem instances (3 experiments) |

> When querying experiment data, send the same query to each endpoint and merge the results. The COMON REST API does this automatically.


## REST API

The COMON KB is accessible through a REST API via simple HTTP GET requests. While the approach above offers full flexibility to express any custom query over the SPARQL endpoints, the REST API provides a set of predefined, structured endpoints designed for users who are not proficient in SPARQL — no knowledge of RDF or query languages is required.

Full API documentation: [https://kostovskaana.github.io/COMON/querying/index.html](https://kostovskaana.github.io/COMON/querying/index.html)


## How to run SPARQL queries directly

1. Go to [YASGUI](https://yasgui.triply.cc/)
2. Set the endpoint URL (the field at the top of the query tab) to one of the URLs below — see which endpoint to use further down
3. Paste and run a query from the examples below

Endpoint URLs to use in YASGUI:

| Dataset | Endpoint URL |
|---------|-------------------------------|
| COMON | `https://proxy.sparnatural.eu/sparql-proxy/sparql?endpoint=http%3A%2F%2Fsemanticannotations.ijs.si%3A3030%2FCOMON%2Fsparql` |
| COMON_DMulti-MADS-PB | `https://proxy.sparnatural.eu/sparql-proxy/sparql?endpoint=http%3A%2F%2Fsemanticannotations.ijs.si%3A3030%2FCOMON_DMulti-MADS-PB%2Fsparql` |
| COMON_MO-CMA-ES | `https://proxy.sparnatural.eu/sparql-proxy/sparql?endpoint=http%3A%2F%2Fsemanticannotations.ijs.si%3A3030%2FCOMON_MO-CMA-ES%2Fsparql` |

**Which endpoint to use:**
- For all metadata queries (problems, algorithms, experiments, provenance) — use the **COMON** endpoint, as it contains the complete metadata.
- For experiment execution data — run the same query against **all three endpoints** separately and integrate the results, since execution data is split across three datasets.

---

## Example queries

### List all CMO problems

```sparql
PREFIX rdfs:    <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX COMON:   <http://w3id.org/COMON/>

SELECT ?problem ?label
WHERE {
  ?problem rdf:type COMON:COMON_000018 ;
           rdfs:label ?label .
}
ORDER BY ?label
```

---

### List all CMO algorithms

Returns each algorithm instance along with its specific algorithm class.

```sparql
PREFIX rdfs:  <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX owl:   <http://www.w3.org/2002/07/owl#>
PREFIX COMON: <http://w3id.org/COMON/>

SELECT ?algorithm ?label ?algorithm_class
WHERE {
  ?subClass rdfs:subClassOf* COMON:COMON_000001 .

  ?algorithm rdf:type ?subClass ;
             rdfs:label ?label .

  FILTER(isIRI(?algorithm))
  OPTIONAL { ?subClass rdfs:label ?algorithm_class . }
}
ORDER BY ?label
```

---

### List all CMO experiments

```sparql
PREFIX rdfs:  <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX owl:   <http://www.w3.org/2002/07/owl#>
PREFIX COMON: <http://w3id.org/COMON/>

SELECT ?experiment ?label
WHERE {
  ?experiment rdf:type COMON:COMON_000002 ;
              rdfs:label ?label .
}
ORDER BY ?label
```

---

### Get all details for a specific problem

Replace `"COBI2-2_problem"` with the label of the problem you want to query (e.g. `"CRE31_problem"`, `"MW1_problem"`).

```sparql
PREFIX rdfs:   <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf:    <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX owl:    <http://www.w3.org/2002/07/owl#>
PREFIX COMON:  <http://w3id.org/COMON/>
PREFIX OBO:    <http://purl.obolibrary.org/obo/>
PREFIX OPTION: <http://w3id.org/ontoopt/>
PREFIX dc:     <http://purl.org/dc/elements/1.1/>
PREFIX dcat:   <http://www.w3.org/ns/dcat#>

SELECT ?identifier
       ?numObjectives ?numConstraints ?dimensionality
       ?gradientAvailability ?numFidelityLevels ?noise
       ?paretoFront ?nadir ?ideal
       (GROUP_CONCAT(DISTINCT ?keyword; SEPARATOR="; ") AS ?keywords)
       (GROUP_CONCAT(DISTINCT CONCAT(?variableLabel, " (", ?variableTypeLabel, ")"); SEPARATOR="; ") AS ?variables)
       ?familyLabel ?suiteLabel
WHERE {
  ?problem rdfs:label "COBI2-2_problem" .

  OPTIONAL { ?problem dc:identifier                ?identifier           . }
  OPTIONAL { ?problem dcat:keyword                 ?keyword              . }
  OPTIONAL { ?problem OPTION:number_of_objectives  ?numObjectives        . }
  OPTIONAL { ?problem OPTION:number_of_constraints ?numConstraints       . }
  OPTIONAL { ?problem OPTION:has_dimensionality    ?dimensionality       . }
  OPTIONAL { ?problem COMON:COMON_000032           ?gradientAvailability . }
  OPTIONAL { ?problem COMON:COMON_000033           ?numFidelityLevels    . }
  OPTIONAL { ?problem COMON:COMON_000034           ?noise                . }
  OPTIONAL { ?problem COMON:COMON_000035           ?paretoFront          . }
  OPTIONAL { ?problem COMON:COMON_000037           ?nadir                . }
  OPTIONAL { ?problem COMON:COMON_000038           ?ideal                . }

  OPTIONAL {
    ?problem OBO:BFO_0000051 ?variable .
    ?variable rdf:type ?variableClass .
    ?variableClass rdfs:subClassOf* COMON:COMON_000039 .
    FILTER(?variableClass != COMON:COMON_000039)
    ?variable rdfs:label ?variableLabel .
    ?variableClass rdfs:label ?variableTypeLabel .
  }

  OPTIONAL { ?problem COMON:COMON_000044 ?family . ?family rdfs:label ?familyLabel . }
  OPTIONAL { ?problem COMON:COMON_000052 ?suite  . ?suite  rdfs:label ?suiteLabel  . }
}
GROUP BY ?identifier ?numObjectives ?numConstraints ?dimensionality
         ?gradientAvailability ?numFidelityLevels ?noise
         ?paretoFront ?nadir ?ideal ?familyLabel ?suiteLabel
```

---

### Get objective details for a specific problem

Returns label, normalization bounds, and weight for each objective of the problem. Replace `"COBI2-2_problem"` with the label of the problem you want to query (e.g. `"CRE31_problem"`, `"MW1_problem"`).

```sparql
PREFIX rdfs:   <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf:    <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX owl:    <http://www.w3.org/2002/07/owl#>
PREFIX COMON:  <http://w3id.org/COMON/>
PREFIX OBO:    <http://purl.obolibrary.org/obo/>
PREFIX OPTION: <http://w3id.org/ontoopt/>
PREFIX dc:     <http://purl.org/dc/elements/1.1/>
PREFIX dcat:   <http://www.w3.org/ns/dcat#>

SELECT ?objectiveLabel ?normalization_min ?normalization_max ?weight
WHERE {
  ?problem rdfs:label "COBI2-2_problem" .
  ?problem OBO:BFO_0000051 ?objective .
  ?objective rdf:type COMON:COMON_000026 .
  ?objective rdfs:label ?objectiveLabel .

  OPTIONAL { ?objective COMON:COMON_000028 ?normalization_min    . }  
  OPTIONAL { ?objective COMON:COMON_000029 ?normalization_max    . }  
  OPTIONAL { ?objective COMON:COMON_000030 ?weight . } 
}
ORDER BY ?objectiveLabel
```

---

### Get constraint details for a specific problem

Returns label, normalization bound, weight, and form (equality/inequality) for each constraint. Replace `"COBI2-2_problem"` with the label of the problem you want to query (e.g. `"CRE31_problem"`, `"MW1_problem"`).

```sparql
PREFIX rdfs:   <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf:    <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX owl:    <http://www.w3.org/2002/07/owl#>
PREFIX COMON:  <http://w3id.org/COMON/>
PREFIX OBO:    <http://purl.obolibrary.org/obo/>
PREFIX OPTION: <http://w3id.org/ontoopt/>
PREFIX dc:     <http://purl.org/dc/elements/1.1/>
PREFIX dcat:   <http://www.w3.org/ns/dcat#>

SELECT ?constraintLabel ?normalization_max ?weight ?form
WHERE {
  ?problem rdfs:label "COBI2-2_problem" .
  ?problem OBO:BFO_0000051 ?constraint .
  ?constraint rdf:type COMON:COMON_000027 .
  ?constraint rdfs:label ?constraintLabel .

  OPTIONAL { ?constraint COMON:COMON_000029 ?normalization_max    . }  
  OPTIONAL { ?constraint COMON:COMON_000030 ?weight . }  

  OPTIONAL {
    ?constraint COMON:COMON_000054 ?formInd .
    ?formInd rdfs:label ?form .                          # equality / inequality
  }
}
ORDER BY ?constraintLabel
```

---

### List all performance indicators for a specific problem

Returns one row per indicator with its inputs and their values. Indicator classes can have a short and a long `rdfs:label` (e.g. `HV` / `Hypervolume`); the query returns the shortest as `?shortLabel` and the longer one as `?longLabel` (or the short one again if the class has only one label). Replace `"COBI2-2_problem"` with the label of the problem you want to query (e.g. `"CRE31_problem"`, `"MW1_problem"`).

```sparql
PREFIX rdfs:   <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf:    <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX owl:    <http://www.w3.org/2002/07/owl#>
PREFIX COMON:  <http://w3id.org/COMON/>
PREFIX OBO:    <http://purl.obolibrary.org/obo/>
PREFIX OPTION: <http://w3id.org/ontoopt/>

SELECT ?indicator
       ?shortLabel
       ?longLabel
       (GROUP_CONCAT(DISTINCT CONCAT(?inputTypeLabel, ": ", STR(?inputValue)); SEPARATOR=" | ") AS ?description)
WHERE {
  ?problem rdfs:label "COBI2-2_problem" .

  ?indicator OBO:IAO_0000136 ?problem .

  ?indicator rdf:type ?indicatorClass .
  FILTER(?indicatorClass != owl:NamedIndividual)

  # Short label: the shortest rdfs:label of the indicator class (e.g. "HV")
  ?indicatorClass rdfs:label ?shortLabel .
  FILTER NOT EXISTS {
    ?indicatorClass rdfs:label ?shorterLabel .
    FILTER(STRLEN(?shorterLabel) < STRLEN(?shortLabel))
  }
  # Long label: a longer rdfs:label (e.g. "Hypervolume"), or the short one if there is none
  OPTIONAL {
    ?indicatorClass rdfs:label ?longerLabel .
    FILTER(STRLEN(?longerLabel) > STRLEN(?shortLabel))
  }
  BIND(COALESCE(?longerLabel, ?shortLabel) AS ?longLabel)

  OPTIONAL { ?indicator rdfs:label ?indicatorLabel . }

  OPTIONAL {
    ?indicator OBO:OBI_0000293 ?input .
    ?input rdf:type ?inputClass .
    ?inputClass rdfs:label ?inputTypeLabel .
    FILTER(?inputClass != owl:NamedIndividual)
    OPTIONAL { ?input OPTION:has_value ?inputValue . }
  }
}
GROUP BY ?indicator ?indicatorLabel ?shortLabel ?longLabel
ORDER BY ?shortLabel
```

---

### Get details for a specific algorithm

Returns the algorithm type, implementation platform, programming language, algorithm family, and related algorithms. Replace `"BiCo algorithm"` with the label of the algorithm you want.

```sparql
PREFIX rdfs:   <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf:    <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX owl:    <http://www.w3.org/2002/07/owl#>
PREFIX COMON:  <http://w3id.org/COMON/>
PREFIX OBO:    <http://purl.obolibrary.org/obo/>

SELECT ?algorithmLabel
       ?algorithmType
       ?platformLabel
       ?programmingLanguageLabel
       ?familyLabel
       ?relatedAlgorithmLabel
WHERE {
  # Anchor: algorithm by label
  ?algorithm rdfs:label "BiCo algorithm" .

  # Algorithm type (walk up subclass hierarchy to get the label)
  ?algorithm rdf:type ?algorithmClass .
  ?algorithmClass rdfs:subClassOf* COMON:COMON_000001 .   # subclass of CMO algorithm
  FILTER(?algorithmClass != COMON:COMON_000001)
  ?algorithmClass rdfs:label ?algorithmType .

  OPTIONAL { ?algorithm rdfs:label ?algorithmLabel . }

  # Implementation (has-specified-output OBI_0000297)
  OPTIONAL {
    ?algorithm OBO:OBI_0000297 ?implementation .
    ?implementation rdfs:label ?implementationLabel .

    # Platform that is-about this implementation (IAO_0000136)
    OPTIONAL {
      ?platform OBO:IAO_0000136 ?implementation .
      ?platform rdfs:label ?platformLabel .

      # Programming language used by the platform
      OPTIONAL {
        ?platform COMON:COMON_000068 ?language .
        ?language rdfs:label ?programmingLanguageLabel .
      }
    }
  }

  # Algorithm family (isMemberOfAlgorithmFamily)
  OPTIONAL {
    ?algorithm COMON:COMON_000066 ?family .
    ?family rdfs:label ?familyLabel .
  }

  # Related algorithm (isRelatedToAlgorithm)
  OPTIONAL {
    ?algorithm COMON:COMON_000067 ?relatedAlgorithm .
    ?relatedAlgorithm rdfs:label ?relatedAlgorithmLabel .
  }
}
```

---

### Get provenance information for a specific experiment dataset

Replace `"BiCO_COBI2-2_gen-pop_PlatEMO_experiment"` with the label of the experiment you want.

```sparql
PREFIX rdfs:    <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX COMON:   <http://w3id.org/COMON/>
PREFIX OBO:     <http://purl.obolibrary.org/obo/>
PREFIX dcat:    <http://www.w3.org/ns/dcat#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX adms:    <http://www.w3.org/ns/adms#>
PREFIX foaf:    <http://xmlns.com/foaf/0.1/>
PREFIX vcard:   <http://www.w3.org/2006/vcard/ns#>

SELECT ?dataset ?version 
       (GROUP_CONCAT(DISTINCT ?keyword;     SEPARATOR="; ") AS ?keywords)
       (GROUP_CONCAT(DISTINCT ?creatorName; SEPARATOR="; ") AS ?creators)
       (GROUP_CONCAT(DISTINCT ?contactName; SEPARATOR="; ") AS ?contacts)
       ?versionNotes
WHERE {
  ?experiment rdfs:label "BiCO_COBI2-2_gen-pop_PlatEMO_experiment" .

  ?execution OBO:OBI_0000308 ?implementation .
  ?experiment OBO:OBI_0000297 ?implementation .
  ?execution OBO:OBI_0000299 ?dataset .

  OPTIONAL { ?dataset dcat:version      ?version      . }
  OPTIONAL { ?dataset dcat:keyword      ?keyword      . }
  OPTIONAL { ?dataset adms:versionNotes ?versionNotes . }

  OPTIONAL {
    ?dataset dcterms:creator ?creator .
    ?creator foaf:name ?creatorName .
  }
  OPTIONAL {
    ?dataset dcat:contactPoint ?contact .
    ?contact vcard:fn ?contactName .
  }
}
GROUP BY ?dataset ?version ?versionNotes
```

---

### Query experiment execution data

Retrieves per-run, per-iteration, per-evaluation performance indicator values. Adjust the `FILTER` values and indicator type to narrow the results.

Experiment data comes in two shapes, because not every algorithm has a notion of iteration (generation):

- **With iterations** (generation-based algorithms, e.g. GDE3, NSGA-II, MO-CMA-ES): algorithm execution (run) → `has part` → algorithm generation execution (COMON_000011, numbered with COMON_000031) → `has part` → solution set evaluation.
- **Without iterations** (evaluation-based algorithms, e.g. DMulti-MADS-PB, ILS, random search): algorithm execution (run) → `has part` → solution set evaluation.

The query covers both with a `UNION`; rows from experiments without iterations have no `?iterationId`. To filter by iteration, uncomment the iteration filter. Rows without an iteration then drop out.

- The evaluation number (`?evalId`) is the `dc:identifier` of the solution set evaluation.
- Valid indicator types: `"HV"`, `"IGDPlus"`, `"CV"`, `"ICMOP"`
- Experiment data is distributed across all three endpoints — send the same query to each (switch the endpoint URL in YASGUI to each of the three URLs above) and merge the results.
- Filter by run (`?runId`) to keep the query fast; without filters, the `ORDER BY` over all data can take several minutes.

**Log mode and log level.** Each experiment execution has a log mode (`hasLogMode`, COMON_000089) and a log level (`hasLogLevel`, COMON_000081):

- Log mode: which solution set the performance indicators were computed on: `archive` (all solutions evaluated so far) or `population` (the current population). Values from the two modes are not directly comparable.
- Log level: how often values were recorded: `final` (once, at the end of the run), `generation` (after every generation), or `evaluation` (after every solution evaluation).

The query returns both as `?logMode` and `?logLevel`; uncomment the two filters to select a mode and/or level.

Log mode and log level are experiment metadata, so they are stored only in the **COMON** dataset. The two data-only datasets do not contain them, and a single SPARQL query cannot see another dataset (federated `SERVICE` queries are not enabled on this server). When querying across all three endpoints:

| Endpoint | Log mode / level | What to do |
|---|---|---|
| **COMON** | stored per execution | use the filters as shown |
| **COMON_DMulti-MADS-PB** | always archive / evaluation | leave the filters commented out; include this endpoint only if you want archive / evaluation |
| **COMON_MO-CMA-ES** | always archive / generation | leave the filters commented out; include this endpoint only if you want archive / generation |

The REST API (`/comon_experiment_data?logMode=…&logLevel=…`) handles this automatically: it looks the values up in COMON, queries all three datasets, and returns `logMode` and `logLevel` on every row.

To list the log mode and log level of every experiment execution (COMON endpoint):

```sparql
PREFIX rdfs:  <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX COMON: <http://w3id.org/COMON/>

SELECT ?experimentExecution ?logMode ?logLevel
WHERE {
  ?experimentExecution rdf:type COMON:COMON_000014 .
  OPTIONAL { ?experimentExecution COMON:COMON_000089 ?mode .  ?mode  rdfs:label ?logMode . }    # archive / population
  OPTIONAL { ?experimentExecution COMON:COMON_000081 ?level . ?level rdfs:label ?logLevel . }   # final / generation / evaluation
}
ORDER BY ?logMode ?logLevel ?experimentExecution
```

Experiment data:

```sparql
PREFIX rdfs:   <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf:    <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX COMON:  <http://w3id.org/COMON/>
PREFIX OBO:    <http://purl.obolibrary.org/obo/>
PREFIX OPTION: <http://w3id.org/ontoopt/>
PREFIX dc:     <http://purl.org/dc/elements/1.1/>
PREFIX xsd:    <http://www.w3.org/2001/XMLSchema#>

SELECT ?experimentExecution
       ?logMode
       ?logLevel
       ?runId
       ?iterationId
       ?evalId
       ?indicator
       ?indicatorValue
WHERE {
  # ── Anchor: experiment execution and run ─────────────────────────────────
  ?experimentExecution OBO:BFO_0000051     ?algorithmExecution .
  ?algorithmExecution  rdf:type            COMON:COMON_000006 .
  ?algorithmExecution  dc:identifier       ?runId .
  FILTER(xsd:integer(?runId) = 1)                                #  filter by run

  # ── Log mode and log level of the experiment execution (COMON endpoint only) ──
  OPTIONAL { ?experimentExecution COMON:COMON_000089 ?mode .  ?mode  rdfs:label ?logMode . }
  OPTIONAL { ?experimentExecution COMON:COMON_000081 ?level . ?level rdfs:label ?logLevel . }
  # FILTER(?logMode = "archive")                                 #  filter by log mode: "archive", "population"
  # FILTER(?logLevel = "generation")                             #  filter by log level: "final", "generation", "evaluation"

  # ── Solution evaluation: with or without an iteration ────────────────────
  {
    # algorithms with iterations: run -> iteration -> solution evaluation
    ?algorithmExecution  OBO:BFO_0000051     ?iterationExecution .
    ?iterationExecution  rdf:type            COMON:COMON_000011 .
    ?iterationExecution  COMON:COMON_000031  ?iterationId .
    # FILTER(xsd:integer(?iterationId) = 1)                      #  filter by iteration
    ?iterationExecution  OBO:BFO_0000051     ?solutionEvaluation .
  }
  UNION
  {
    # algorithms without iterations: run -> solution evaluation
    ?algorithmExecution  OBO:BFO_0000051     ?solutionEvaluation .
  }
  ?solutionEvaluation  rdf:type            COMON:COMON_000012 .
  ?solutionEvaluation  dc:identifier       ?evalId .
  FILTER(xsd:integer(?evalId) = 100)                             #  filter by eval

  # ── Performance indicator execution ──────────────────────────────────────
  ?solutionEvaluation  OBO:BFO_0000051     ?piExecution .
  ?piExecution         rdf:type            COMON:COMON_000007 .
  ?piExecution         rdfs:label          ?piExecutionLabel .
  FILTER(STRENDS(?piExecutionLabel, "_HV-performance-indicator-execution"))   #  filter by indicator type: "IGDPlus", "HV", "CV", "ICMOP"

  BIND(REPLACE(?piExecutionLabel, "^.*_eval-[0-9.]+_(.+)-performance-indicator-execution$", "$1") AS ?indicator)

  # ── Datum value ──────────────────────────────────────────────────────────
  ?piExecution OBO:OBI_0000299  ?datum .
  ?datum       OPTION:has_value ?indicatorValue .
  FILTER(?indicatorValue >= 0.01)                                #  filter by value
}
ORDER BY ?experimentExecution ?runId ?iterationId ?evalId
LIMIT 100
```

---


