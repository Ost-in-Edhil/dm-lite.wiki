# Embedding models

**What this page is for.** This page has moved. Everything about the embedding model (the default, footprint, offline use, multilingual and custom models, build-time choices) is now part of [Embeddings and recall](Embeddings-and-recall), together with what a model change costs and the measured numbers.
**Who reads it.** Anyone who followed an old link.

Quick answers:

- Default model: `BAAI/bge-small-en-v1.5` on candle, 384 numbers per vector, about 130 MB on disk. [Details](Embeddings-and-recall#the-default-model).
- Footprint table: [Footprint and requirements](Embeddings-and-recall#footprint-and-requirements).
- Offline or air-gapped: [Offline and air-gapped use](Embeddings-and-recall#offline-and-air-gapped-use).
- Multilingual (for example English plus Malay): [Other models](Embeddings-and-recall#other-models). After a change, run `dmem reindex_embeddings` ([cost](Embeddings-and-recall#what-a-model-change-costs)). The command name has an underscore.

Next: [Embeddings and recall](Embeddings-and-recall).
