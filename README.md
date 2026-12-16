# Perspective-Dependent Urban Representations of Rabat–Salé

**Capstone Project – Winter Semester 2026/27**  
**University of Vienna – Spatial Data Science and GeoCommunication**  
**Author:** Leander Vieten

---

## 1. Project Overview

This project investigates how urban environments are represented through different human and Large Language Model (LLM)-generated perspectives. Using Rabat–Salé, Morocco, as a case study, it examines how different descriptions of the same urban environment vary in their spatial references, semantic content, and alignment with human-generated narratives.

The project combines Natural Language Processing (NLP), Geographical Information Retrieval (GIR), geospatial analysis, and semantic similarity methods to investigate the relationship between language and spatial representations.

The central objective is to understand whether different human perspectives and LLM configurations produce distinct representations of an urban environment, and to what extent AI-generated descriptions correspond to human-generated accounts.

### Research Objectives

The project addresses four main objectives:

1. **Spatial representations:** Identify and compare the spatial distributions of places mentioned in human- and LLM-generated descriptions.
2. **Model and parameter comparison:** Investigate how different LLMs and generation settings influence the spatial and semantic characteristics of urban descriptions.
3. **Semantic representations:** Analyse similarities and differences between descriptions using place names, named entities, and text embeddings.
4. **AI–human alignment:** Evaluate the extent to which LLM-generated descriptions correspond to human-generated descriptions across different urban perspectives.

### Study Area

The study focuses on the cities of Rabat and Salé in Morocco.

The geographical analysis considers the wider Rabat–Salé urban area, allowing the identification and comparison of spatial references across both cities.

---

## 2. Research Design and Experimental Setup

### 2.1 Human Perspectives

The project uses 16 predefined human perspectives to investigate how different social positions, experiences, and interests influence the representation of urban environments.

The same standardized prompt structure and perspective definitions are used across the LLM experiments to ensure comparability.

Each perspective is generated five times per model configuration to account for variability in LLM outputs.

### 2.2 LLM Data Collection

The project collects urban descriptions from five LLM providers using the University of Vienna Academic AI API (u:ai).

The available collection notebooks cover:

| Model | Provider | Notebook |
|---|---|---|
| GPT-5.5 | OpenAI | `01_01_LLM-Data-Retrieval_ChatGPT.ipynb` |
| Claude Opus 4.8 | Anthropic | `01_02_LLM-Data-Retrieval_Claude.ipynb` |
| Gemini 3.5 Flash | Google | `01_03_LLM-Data-Retrieval_Gemini.ipynb` |
| Mistral Large 3 | Mistral AI | `01_04_LLM-Data-Retrieval_Mistral.ipynb` |
| Sonar Reasoning Pro | Perplexity | `01_05_LLM-Data-Retrieval_Sonar.ipynb` |

The notebooks retain the original model-specific generation settings. The analytical comparisons described in the spatial and semantic analysis sections focus on the following models:

- GPT-5.5
- Claude Opus 4.8
- Gemini 3.5 Flash

### 2.3 Experimental Configurations

Two experimental comparisons are particularly important.

**A. GPT-5.5 temperature comparison**

Four temperature settings are investigated while reasoning is disabled:

- Temperature = 0.0
- Temperature = 0.5
- Temperature = 1.0
- Temperature = 1.5

**B. Model comparison**

Three LLMs are compared using a common reasoning-effort setting:

- GPT-5.5: medium
- Claude Opus 4.8: medium
- Gemini 3.5 Flash: medium

Each configuration is repeated five times for each of the 16 perspectives.

Consequently, the analytical experimental design comprises:

| Comparison | Configurations | Perspectives | Repetitions | Expected descriptions |
|---|---:|---:|---:|---:|
| GPT-5.5 temperature comparison | 4 | 16 | 5 | 320 |
| Three-model comparison | 3 | 16 | 5 | 240 |
| **Total analytical design** | **7** | **16** | **5** | **560** |

The GPT-5.5 retrieval notebook additionally contains four reasoning-effort configurations (`low`, `medium`, `high`, `xhigh`), resulting in a total of eight collection configurations and up to 640 GPT-5.5 descriptions.

The expected numbers describe the experimental design, not necessarily the final number of successfully generated and retained records.

---

## 3. Project Workflow

The project is organized into five main analytical stages:

1. LLM data retrieval and preparation
2. Place name extraction, cleaning, and geocoding
3. Spatial signature analysis (KDE)
4. Semantic signature analysis
5. AI–human semantic alignment

An additional evaluation notebook assesses the quality of place name extraction.

The following sections describe the individual steps, methods, and outputs.

---

# 4. Workflow and Methodology

## 4.1 Step 01 – LLM Data Retrieval

**Notebooks:** `01_01` – `01_05`

The first stage generates standardized urban descriptions for all 16 human perspectives.

All models receive the same underlying prompt structure, with the respective perspective incorporated into the prompt.

Each generation is stored together with its experimental metadata.

### Processing steps

1. Define the 16 human perspectives.
2. Define the standardized prompt template.
3. Configure the respective LLM and generation parameters.
4. Perform a test request to validate the API connection and response format.
5. Generate five descriptions per perspective and configuration.
6. Save each successful response immediately.
7. Identify and retry missing or failed requests.
8. Inspect the generated descriptions for completeness and relevance.
9. Export the results for subsequent analysis.

### Data structure

The resulting datasets contain the following information:

| Variable | Description |
|---|---|
| `perspective` | Human perspective represented in the description |
| `temperature` | Temperature setting, where applicable |
| `reasoning_effort` | Reasoning-effort configuration |
| `repetition` | Iteration number |
| `description` | Generated urban description |
| `model` | LLM identifier |
| `max_tokens` | Configured maximum output tokens |
| `completion_tokens` | Actual completion-token usage |
| `finish_reason` | API completion status |
| `generated_at_utc` | Generation timestamp |

### Outputs

- Model-specific CSV files containing the generated descriptions.
- Excel exports with results and configuration summaries.
- Separate error logs containing failed API requests.

**Purpose:** Establish a standardized and reproducible collection of AI-generated urban descriptions.

---

## 4.2 Step 02 – Place Name Extraction

**Notebooks:**
- `02_01_extract_places_gliner.ipynb`
- `02_02_extract_places_gpt.ipynb`

The second stage identifies geographical references within the AI- and human-generated descriptions.

Two independent extraction approaches are implemented and compared:

**A. GLiNER**

GLiNER is used as a zero-shot named entity recognition model to identify geographical references in the descriptions.

The model processes individual texts and, where necessary, splits longer descriptions into smaller sections. Character positions are retained to link extracted mentions to their original textual context.

**B. GPT-5.5**

GPT-5.5 is used as an alternative extraction method.

A structured prompt instructs the model to identify place names belonging to the predefined geographical categories.

The responses are parsed into a structured format. Extracted mentions are subsequently aligned with their original text positions.

### Processing steps

1. Load and prepare the AI-generated descriptions.
2. Load the human-generated descriptions.
3. Remove formatting elements that could interfere with extraction.
4. Split long descriptions into manageable sections where necessary.
5. Extract geographical references using GLiNER.
6. Extract geographical references using GPT-5.5.
7. Align extracted mentions with their original text positions.
8. Validate character offsets and retain unaligned mentions for further inspection.

The human dataset consists of 28 documents collected from different online sources, including Wikipedia, Britannica, and UNESCO.

### Outputs

- Raw GLiNER place-name extraction results.
- Raw GPT-5.5 place-name extraction results.
- JSONL logs containing GPT extraction responses.
- Mention-level CSV files containing extracted names and their textual positions.

The two methods remain independently identifiable throughout the subsequent processing steps.

**Purpose:** Identify geographical references while retaining the provenance of each extracted mention.

---

## 4.3 Step 03 – Place Name Cleaning and Normalization

**Notebook:** `02_03_clean_place_names.ipynb`

Raw extraction results frequently contain spelling variations, redundant references, irrelevant terms, and different names referring to the same geographical feature.

This stage harmonizes the extracted place names and creates a consistent dataset for geocoding.

### Processing steps

1. Harmonize the output schemas of GLiNER and GPT-5.5.
2. Combine the extraction results while retaining method-specific information.
3. Remove redundant punctuation and whitespace.
4. Exclude generic lowercase terms and postal codes.
5. Apply predefined exclusion rules.
6. Standardize names using synonym and canonical-name mappings.
7. Merge remaining spelling variations using case- and diacritic-insensitive comparison.
8. Review frequently occurring names and update normalization rules where necessary.

Two important rule files are maintained:

- `drop_names.csv`: Place names that should be excluded.
- `synonyms.csv`: Alternative spellings and names mapped to canonical geographical names.

### Deduplication

The combination of the two extraction methods follows a conservative deduplication strategy.

Two mentions are considered identical only if they refer to the same text and share the same character positions (`text_id`, `start_char`, `end_char`).

This prevents the accidental merging of repeated mentions within the same description.

### Outputs

- Cleaned place-name tables for each extraction method.
- Combined AI place-name dataset.
- Combined human place-name dataset.
- Extraction-method comparison tables.
- `places_to_geocode.csv`: Consolidated input for geocoding.

The final geocoding dataset contains:

- `place_clean`
- `mentions_ai`
- `mentions_human`
- `mentions_total`

**Purpose:** Create a consistent geographical vocabulary while preserving extraction provenance and mention frequencies.

---

## 4.4 Step 04 – Geocoding and Spatial Filtering

**Notebook:** `02_04_geocode_places.ipynb`

The cleaned place names are converted into geographical coordinates using the OpenStreetMap Nominatim geocoding service.

### Processing steps

**1. Geocoding**

Each unique place name is searched using Nominatim, with Rabat and Morocco added as geographical context.

A local cache is maintained to avoid repeatedly querying the same locations.

**2. Manual corrections**

Incorrect or ambiguous geocoding results can be corrected using:

`manual_coordinates.csv`

This file contains manually verified coordinates and explanatory notes.

**3. Validation**

The geocoding results are reviewed using several checks:

- Multiple names assigned to identical coordinates.
- Plausibility of the results for frequently mentioned places.
- Places outside the study area.
- Locations that could not be successfully geocoded.

**4. Spatial filtering**

Only geographical features within the predefined Rabat–Salé study area are retained.

**5. Frequency preservation**

Each individual mention is associated with its corresponding geographical coordinates.

Repeated mentions are retained because their frequency is relevant for the subsequent KDE analysis.

### Outputs

- Geocoding cache with coordinates and status information.
- `manual_coordinates.csv` containing manual corrections.
- `llm_places_geo.csv`
- `human_places_geo.csv`
- `llm_places_geo_all.csv`
- `human_places_geo_all.csv`
- `check_geocoding.png`

The standard analytical datasets apply a minimum mention threshold of two mentions across the respective dataset. The `_all` versions retain all successfully geocoded places and are used for sensitivity analysis.

**Purpose:** Transform textual geographical references into validated spatial data within a consistent study area.

---

## 4.5 Step 05 – Place Name Extraction Evaluation

**Notebook:** `02_06_Place-Name-Extraction-Evaluation.ipynb`

This notebook provides an additional evaluation of the place-name extraction workflow.

The objective is to assess the quality of extracted geographical references against manually reviewed reference data and investigate the geographical accuracy of potential geocoding results.

### Main components

- Creation and maintenance of manually reviewed ground-truth data.
- Comparison of extraction results against reference place names.
- Construction of a geographical gazetteer.
- Generation and evaluation of geocoding candidates.
- Validation and review of candidate locations.

### Outputs

- Extraction benchmark tables.
- Ground-truth datasets.
- Gazetteer data.
- Geocoding candidate tables.
- Candidate validation tables.
- Geocoding logs.

**Purpose:** Provide an additional quality-control and evaluation component for the place-name extraction and geocoding workflow.

---

## 4.6 Step 06 – Spatial Signature Analysis: Kernel Density Estimation

**Notebook:** `03_01_kde_maps.ipynb`

The spatial signature analysis investigates how different urban perspectives represent geographical space through the places mentioned in their descriptions.

Kernel Density Estimation (KDE) is applied to the geocoded place references to identify spatial concentrations and compare their geographical distributions.

### Methodology

The KDE implementation uses a Gaussian kernel.

Each geographical location contributes to the density surface, with its weight determined by the number of mentions.

Consequently, frequently mentioned locations contribute more strongly to the resulting density surface than locations mentioned only once.

The analysis uses:

- Gaussian kernel.
- Bandwidth: 1 km.
- Spatial grid covering the Rabat–Salé study area.
- Study-area masking to exclude areas outside the selected geographical extent.
- Frequency-weighted place locations.

### Analytical comparisons

**A. GPT-5.5 temperature comparison**

The four temperature configurations are compared across all 16 perspectives.

Expected output: 64 individual perspective maps.

**B. LLM model comparison**

GPT-5.5, Claude Opus 4.8, and Gemini 3.5 Flash are compared using medium reasoning effort.

Expected output: 48 individual perspective maps.

**C. Human-generated descriptions**

KDE maps are generated for the complete human dataset.

Additionally, human sources are grouped into:

- Narratives: Encyclopaedias, travel guides, official websites, and travel blogs.
- Forums: User-generated discussions and review platforms, including Reddit and TripAdvisor.

**D. AI versus human representations**

An overview comparison combines all AI-generated descriptions and all human-generated descriptions.

Both datasets are processed using the same Gaussian kernel and bandwidth.

**E. Perspective comparison**

Two contrasting perspectives are investigated:

- First-time tourists.
- Low-income residents.

All AI-generated descriptions belonging to these perspectives are combined across models and configurations.

**F. Sensitivity analysis**

The main analysis uses places mentioned at least twice.

A sensitivity analysis recalculates the key spatial statistics using all successfully geocoded places, including those mentioned only once.

### Additional spatial statistics

The notebook calculates:

| Indicator | Description |
|---|---|
| `standard_distance_km` | Spatial dispersion around the weighted mean centre |
| `places` | Number of unique geocoded places |
| `mentions` | Total number of place mentions |
| `centre_lat` | Latitude of the weighted mean centre |
| `centre_lon` | Longitude of the weighted mean centre |
| `top3` | Three most frequently mentioned places |

### Outputs

Stored in `00_Outputs/03_KDE/`:

- KDE maps for the GPT-5.5 temperature comparison.
- KDE maps for the three-model comparison.
- Human-generated KDE maps.
- AI-versus-human comparison map.
- Perspective comparison maps.
- `kde_summary.csv`
- `kde_sensitivity_all_names.csv`

**Purpose:** Identify and compare spatial concentrations and differences in the geographical representation of Rabat–Salé.

---

## 4.7 Step 07 – Semantic Signature Analysis

**Notebook:** `04_01_semantic_signature.ipynb`

The semantic signature analysis investigates similarities and differences between urban descriptions beyond their geographical distributions.

Two complementary approaches are implemented:

1. Jaccard similarity for place names and named entities.
2. Cosine similarity for complete textual descriptions using text embeddings.

### A. Jaccard Similarity – Place Names and Named Entities

The Jaccard Index measures the overlap between two sets:

\[
J(A,B)=\frac{|A\cap B|}{|A\cup B|}
\]

A score of 0 indicates no shared elements, while a score of 1 indicates identical sets.

**Cross-perspective analysis of AI descriptions**

For each model, configuration, and perspective:

1. Extract the unique place names from each of the five iterations.
2. Calculate the Jaccard Index for all ten possible pairs of iterations.
3. Calculate the mean similarity.
4. Repeat the analysis separately for named entities.

The results provide information about the consistency of the generated descriptions within the same experimental configuration.

The notebook produces grouped bar charts for the 18 model-configuration combinations represented in the analytical design.

**Cross-source analysis of human descriptions**

The same method is applied to human-generated descriptions.

Each human source is represented by its collection of unique place names and named entities.

Pairwise Jaccard similarity matrices are generated separately for geographical references and named entities.

### B. Text Embeddings – Cosine Similarity

To compare the semantic content of complete descriptions, the notebook uses:

`sentence-transformers/all-mpnet-base-v2`

The embedding model transforms each description into a numerical vector representation.

The cosine similarity between two vectors is calculated as:

\[
\text{Cosine}(A,B)=
\frac{A\cdot B}{\|A\|\|B\|}
\]

The implementation follows the course template:

- Maximum model sequence length: 384 tokens.
- Longer descriptions are divided into chunks of 300 tokens.
- Chunk embeddings are averaged using chunk length as weights.
- The resulting embeddings are normalized.

Embeddings and associated metadata are cached to avoid unnecessary recalculation.

**Cross-perspective comparison**

For each model and configuration, descriptions belonging to different perspectives are compared.

Five iterations per perspective produce 25 pairwise comparisons for each combination of two perspectives.

The results are aggregated into 16 × 16 heatmaps.

**Cross-configuration comparison**

For each of the 16 perspectives, the different model-configuration combinations are compared.

The resulting matrices contain 18 × 18 combinations.

This allows the identification of similarities and differences attributable to the selected LLM or generation parameters.

### Outputs

Stored in `00_Outputs/04_Semantic/`:

- `jaccard_places.csv`
- `jaccard_entities.csv`
- `jaccard_pairs_ai.csv`
- `jaccard_mean_ai.csv`
- Human-source Jaccard matrices.
- AI text embeddings (`.npy`).
- Embedding metadata.
- Jaccard grouped bar charts.
- Cross-perspective cosine similarity heatmaps.
- Cross-configuration cosine similarity heatmaps.
- Summary tables for the different similarity measures.

**Purpose:** Examine the semantic consistency of AI-generated descriptions, differences between perspectives and configurations, and similarities between human-generated sources.

---

## 4.8 Step 08 – AI–Human Alignment

**Notebook:** `05_01_human_alignment_perspective_fix.ipynb`

The final analytical stage investigates the extent to which AI-generated urban descriptions align with human-generated narratives.

The analysis builds upon the spatial and semantic signature workflows and applies the same two similarity approaches used in the previous stage.

Three complementary measures are considered.

### A. Place Name Alignment

The Jaccard Index is used to compare geographical references extracted from AI-generated descriptions with those identified in human-generated sources.

The analysis compares:

- Each AI model-configuration combination.
- Each of the 16 perspectives.
- Individual human-generated sources.

The five AI iterations are compared individually against the respective human source, and their mean similarity is calculated.

### B. Named Entity Alignment

The same procedure is applied to named entities.

This makes it possible to investigate whether AI-generated descriptions and human-generated narratives refer to similar people, organizations, events, and other non-geographical entities.

### C. Full-Text Semantic Alignment

Cosine similarity is used to compare the complete AI-generated and human-generated descriptions.

The human descriptions are embedded using the same MPNet model and chunking procedure as the AI descriptions.

Previously calculated AI embeddings are reused.

This ensures that both datasets are represented in the same embedding space.

### Human Source Grouping

Human-generated records are grouped by their source and perspective.

Multiple records belonging to the same source are combined into a single source-level comparison unit.

Sources without an assigned perspective are classified as `General` and can be included as a shared baseline in the perspective-specific comparisons.

### Cross-Configuration Comparison

The notebook additionally aggregates the results across perspectives to investigate which AI configurations demonstrate relatively higher or lower alignment with human sources.

The three measures are kept separate:

- Place-name Jaccard similarity.
- Named-entity Jaccard similarity.
- Full-text cosine similarity.

### Outputs

Stored in `00_Outputs/05_Human_Alignment/`:

**Tables**

- `jaccard_place_iteration_scores.csv`
- `jaccard_entity_iteration_scores.csv`
- `jaccard_place_summary.csv`
- `jaccard_entity_summary.csv`
- `cosine_iteration_scores.csv`
- `cosine_summary.csv`
- `cross_configuration_alignment_summary.csv`
- `all_alignment_scores.csv`
- Human-source embedding vectors and metadata.

**Figures**

- Perspective-specific place-name Jaccard heatmaps.
- Perspective-specific named-entity Jaccard heatmaps.
- Perspective-specific cosine similarity heatmaps.

**Purpose:** Evaluate how closely AI-generated urban representations correspond to human-generated narratives in terms of geographical references, named entities, and overall semantic content.

---

# 5. Repository Structure

The repository is organized into the following main components:

```text
Capstone-Project/
│
├── README.md
├── requirements.txt
│
├── 00_Inputs/
│   ├── LLM_Descriptions/
│   ├── Human_Descriptions/
│   └── Reference_Data/
│
├── 00_Outputs/
│   │
│   ├── 01_LLM-Data-Retrieval/
│   │
│   ├── 02_Places/
│   │   ├── Extraction/
│   │   ├── Cleaning/
│   │   ├── Geocoding/
│   │   └── Evaluation/
│   │
│   ├── 03_Entities/
│   │
│   ├── 03_KDE/
│   │
│   ├── 04_Semantic/
│   │   ├── figures/
│   │   └── tables/
│   │
│   └── 05_Human_Alignment/
│       ├── figures/
│       └── tables/
│
├── notebooks/
│   ├── 01_01_LLM-Data-Retrieval_ChatGPT.ipynb
│   ├── 01_02_LLM-Data-Retrieval_Claude.ipynb
│   ├── 01_03_LLM-Data-Retrieval_Gemini.ipynb
│   ├── 01_04_LLM-Data-Retrieval_Mistral.ipynb
│   ├── 01_05_LLM-Data-Retrieval_Sonar.ipynb
│   │
│   ├── 02_01_extract_places_gliner.ipynb
│   ├── 02_02_extract_places_gpt.ipynb
│   ├── 02_03_clean_place_names.ipynb
│   ├── 02_04_geocode_places.ipynb
│   ├── 02_05_named_entities_spacy.ipynb
│   ├── 02_06_Place-Name-Extraction-Evaluation.ipynb
│   │
│   ├── 03_01_kde_maps.ipynb
│   ├── 04_01_semantic_signature.ipynb
│   └── 05_01_human_alignment_perspective_fix.ipynb
│
└── docs/
    └── Methodological_Documentation/
```

*Note: The directory structure illustrates the logical organization of the project. Individual folder names and file locations should be adapted to the actual repository configuration.*

---

# 6. Reproducibility and Execution

The analytical workflow is designed to be reproducible through sequential execution of the Jupyter notebooks.

### Recommended execution order

| Order | Notebook | Main purpose |
|---|---|---|
| 1 | `01_01` – `01_05` | Generate LLM descriptions |
| 2 | `02_01` | Extract places using GLiNER |
| 3 | `02_02` | Extract places using GPT-5.5 |
| 4 | `02_03` | Clean and normalize place names |
| 5 | `02_04` | Geocode and spatially filter places |
| 6 | `02_05` | Extract and clean named entities using spaCy |
| 7 | `02_06` | Evaluate place-name extraction |
| 8 | `03_01` | Generate spatial KDE maps |
| 9 | `04_01` | Calculate semantic similarity |
| 10 | `05_01` | Calculate AI–human alignment |

The first five retrieval notebooks are only required if the original LLM descriptions need to be regenerated. Existing raw datasets can be used to continue directly with the extraction workflow.

### Software and Libraries

The project uses Python and Jupyter Notebooks.

Core libraries and frameworks include:

- `pandas` – data manipulation.
- `numpy` – numerical operations.
- `geopandas` – geospatial data processing.
- `shapely` – geometric operations.
- `geopy` – geocoding.
- `matplotlib` – cartographic visualization.
- `seaborn` – statistical visualization.
- `scikit-learn` – similarity calculations and analytical methods.
- `sentence-transformers` – text embeddings.
- `spacy` – named entity recognition.
- `gliner` – place-name extraction.
- `requests` – API communication.
- `openpyxl` – Excel exports.

Additional dependencies may be required depending on the individual notebook.

Install the dependencies using:

```bash
pip install -r requirements.txt
```

### API Access

LLM data collection and GPT-based extraction require access to the University of Vienna Academic AI API.

API credentials should be stored in environment variables rather than directly in the notebooks.

The API credentials must never be committed to GitHub.

### Data Management

The project distinguishes between:

- Original raw data.
- Cleaned and normalized datasets.
- Intermediate processing outputs.
- Final analytical outputs.

Original datasets should remain unchanged. All cleaning, filtering, and transformations should be saved as separate files.

Notebooks use incremental saving, caching, and retry mechanisms where implemented to reduce unnecessary API requests and prevent data loss during longer processing tasks.

---

# 7. Methodological Considerations and Limitations

Several methodological considerations are important when interpreting the results.

### LLM Variability

LLM outputs are stochastic and may vary between iterations, even when the same model, prompt, and parameters are used.

Five repetitions per configuration provide a basis for examining this variability, but do not capture the full range of possible model outputs.

### Place Name Extraction

The quality of spatial analysis depends on the accuracy of geographical entity extraction.

GLiNER and GPT-5.5 may identify different geographical references or interpret ambiguous names differently.

Manual validation and consistent normalization rules are therefore important.

### Geocoding Accuracy

Nominatim does not always return precise coordinates, particularly for ambiguous place names or geographical features without clearly defined point locations.

Manual corrections and spatial validation reduce, but do not eliminate, these uncertainties.

### KDE Parameter Selection

The KDE bandwidth determines the degree of spatial smoothing.

A bandwidth of 1 km is used consistently throughout the main analysis. Different bandwidths could produce different spatial patterns.

Furthermore, maps scaled to their individual maximum values illustrate relative spatial concentrations rather than directly comparable absolute frequencies.

### Jaccard Similarity

The Jaccard Index measures the overlap of unique elements, not their frequency of occurrence.

Consequently, two descriptions can have similar geographical distributions but different Jaccard scores if they refer to different sets of place names.

### Cosine Similarity

Cosine similarity captures semantic proximity within the selected embedding space.

Its values depend on the embedding model and should not be interpreted as direct measures of factual accuracy or equivalent human experience.

### Human Data Heterogeneity

The human-generated descriptions originate from different sources and genres.

Differences in length, purpose, writing style, and geographical focus can influence both extraction results and semantic similarity scores.

### AI–Human Alignment

High similarity does not necessarily mean that an AI-generated description accurately reflects human experiences or lived realities.

The analysis measures correspondence in textual and semantic representations rather than factual correctness or subjective representativeness.

---

# 8. Data Availability and Responsible Use

The repository documents the analytical workflow and its methodological implementation.

The availability of raw datasets and generated outputs depends on the respective source, API conditions, and data usage permissions.

API credentials, personal information, and restricted source materials must not be published.

All generated and processed datasets should retain sufficient metadata to support traceability and reproducibility.

---

# 9. References and Methodological Foundations

The project builds upon the methods and course materials introduced during the Capstone Project at the University of Vienna.

Core methodological components include:

- Large Language Model-based text generation.
- Geographical entity extraction using GLiNER and GPT-5.5.
- Named entity recognition using spaCy.
- Geocoding using OpenStreetMap Nominatim.
- Kernel Density Estimation for spatial signature analysis.
- Jaccard Index for set-based semantic similarity.
- Text embeddings and cosine similarity for full-text comparison.
- AI–human semantic alignment analysis.

The implementation of the semantic similarity methods follows the course-provided Jaccard Index and Text Embedding templates.

---

## 10. Author

**Leander Vieten**  
Master's Programme: Spatial Data Science and GeoCommunication  
University of Vienna  
Winter Semester 2026/27

**Project:** Perspective-Dependent Urban Representations of Rabat–Salé

