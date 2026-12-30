# knowledge_base_scripts/

Contains Jupyter notebooks for ontology inference, metadata validation and conversion, and experiment data annotation.

## Files

| File | Description |
|------|-------------|
| `generate_inferred_ontology_versions.ipynb` | Runs OWL RL reasoning over `COMON.owl` and serialises the materialised ontology to `COMON-inferred.owl` |
| `convert_jsonld_to_rdf.ipynb` | Validates JSON-LD metadata files against SHACL shapes and converts conforming files to RDF/XML (`.owl`) |
| `experiment_data_annotation.ipynb` | Converts raw experiment CSV files into RDF graphs using COMON vocabulary and writes the output as RDF/XML |

---

## `generate_inferred_ontology_versions.ipynb`

Loads `COMON.owl` with rdflib, applies OWL RL reasoning via `owlrl.DeductiveClosure`, and writes the result to `ontology/COMON-inferred.owl`.

**Dependencies:** `rdflib`, `owlrl`

---

## `convert_jsonld_to_rdf.ipynb`

Processes three categories of metadata — problems, algorithms, and experiments — stored as JSON-LD files under `data/raw_data/metadata/`. For each file it:

1. Validates the graph against the corresponding SHACL shapes file in `shapes/`.
2. For experiment metadata only, runs an additional cross-check against the algorithm metadata: if an experiment logs populations (`population` log mode) and uses a population-based algorithm (any subclass of `COMON_000060` in `COMON.owl`), it must declare `populationSize`.
3. Skips the file and prints validation errors if either check fails.
4. Parses the JSON-LD and serialises it to RDF/XML (`<name>.owl`, with the `-LD` suffix dropped) in the matching subfolder under `data/annotations/RDFannotations/`.

| Metadata category | Input folder | SHACL shapes file | Output folder |
|-------------------|-------------|-------------------|---------------|
| Problem | `metadata/problem_metadata/` | `COMON_problem_shapes.ttl` | `RDFannotations/problem_metadata/` |
| Algorithm | `metadata/algorithm_metadata/` | `COMON_algorithm_shapes.ttl` | `RDFannotations/algorithm_metadata/` |
| Experiment | `metadata/experiment_metadata/` | `COMON_experiment_shapes.ttl` | `RDFannotations/experiment_metadata/` |

**Dependencies:** `rdflib`, `pyshacl`

---

## `experiment_data_annotation.ipynb`

Reads raw experiment result CSV files from `data/raw_data/experiment_data/` and converts each one into an RDF graph conforming to the COMON ontology. 

Each CSV is matched to its experiment metadata file `<csv_basename>-LD.json` in `data/raw_data/metadata/experiment_metadata/` (exact match first, then case-insensitive). URIs for the experiment execution, algorithm implementation and performance indicator implementations are reused from that file. Individual URIs are generated deterministically using MD5 hashes of their labels.

Expected CSV header: `eval,gen,hv,igd+,icmop,cv,run`. For each row:

- one **CMO algorithm execution** per run (`has part` of the experiment execution, `realizes` the algorithm implementation);
- if `gen` is present, one **CMO algorithm generation execution** per run and generation, with the **CMO solution set evaluation** as its part;
- if `gen` is empty (evaluation-based logging), no generation execution is created and the solution set evaluation is linked directly to the algorithm execution (`CMO algorithm execution has part CMO solution set evaluation`);
- one **performance indicator execution** and **datum** for each non-empty indicator value (HV, IGD+, ICMOP, CV), realizing the corresponding implementation.

Large graphs are split into multiple parts at a configurable triple threshold (default 5 000 000) before serialisation.

Output files are written as RDF/XML to `data/annotations/RDFannotations/experiment_data/`, named `experiment_data_<metadata_name>_part<n>.rdf`, where `<metadata_name>` is the matched metadata file name without `-LD.json`.

**Dependencies:** `rdflib`
