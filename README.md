<<<<<<< HEAD
# NediNexAI: Graph Attention Network for Predicting Drug-Drug Interactions in  Cardiovascular Polypharmacy
=======
# MediNexAI: Graph Attention Network for Predicting Drug-Drug Interactions in  Cardiovascular Polypharmacy
>>>>>>> 52911f292991cd26f1200558bd5d3176cde7fb12


**Architecture**: Graph Attention Network v2 (Multi-head, multiple layers)  
**Mission**: Safeguarding cardiac patients by predicting adverse drug-drug interactions (DDIs) before they happen.

As per the World Heart Report 2025, Cardiovascular disease (CVD) remains the leading cause of death globally, with a projected 20.5 million deaths in 2025, rising to 35.6 million by 2050. And the cardiovascular treatment experiences some of the highest rates of adverse drug reactions (ADRs) primarily due to **polypharmacy** the fact that heart patients typically require multiple simultaneous medications and according to recent _pharmacological studies_ indicating that over **_53%_** of these ADRs are potentially avoidable. ML models trained on massive amounts of therapeutically relevant data may help physicians make more informed clinical decisions before prescribing drugs.

Existing DDI prediction systems rely on manually curated databases covering limited drugs and require manual mapping of new drugs, and memorise interactions instead of learning molecular patterns. I present **AushadhiNet-GATv2** , a graph neural network architecture that learns molecular-level interaction patterns from chemical structures

## What it does
MediNexAI is a graph neural network model that predicts drug-pair interactions with probability scores and classifies interaction types (potential adverse drug reactions) across 86 mechanisms. The system alerts physicians and patients before prescribing or taking medications, preventing harmful drug combinations.

I integrate it with streamlit application with manual drugs entry  automated OCR-powered image scanning and patient profiling for production-level use and serving end users.

### Key features:
- **High Accuracy**: 90% accuracy and 97.94% recall on 19,000 DDI pair
- **Prescription Scanner**: OCR-powered image scanning with fuzzy drug name matching
- **Risk Profiling**: Patient-specific cardiovascular risk stratification validated on 70,000 CVD patient records
- **Real-time Inference**: <100ms prediction latency, deployable on consumer hardware
- **Multi-drug Analysis**: Checks all pairwise combinations for upto 4 concurrent medications
- **Extensible Architecture**: Supports fine-tuning on additional datasets (new drugs, rare interactions, institution-specific data) for continuous accuracy improvement

##  Dataset Usage
### Drug Interaction Data (Training)
- `dataset/drugdata/ddis.csv` - 191,808 drug interaction pairs
- `dataset/drugdata/drug_smiles.csv` - 1,706 molecular structures
- `dataset/drugdata/drug_names.csv` - Side effect profiles
- `dataset/drugdata/ddi_type_mapping.json`

### CVD Patient Data (Validation)
- `dataset/cardio_base.csv` - 70,000 patient records
- Used for risk profiling validation
- Statistics displayed in app sidebar
<<<<<<< HEAD
- Proves meaningful dataset integration
=======
- Proves meaningful dataset integration
>>>>>>> 52911f292991cd26f1200558bd5d3176cde7fb12
