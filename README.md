# From Transactions to Concepts

Companion code for *From Transactions to Concepts: Distilling LLM Rationales into Semantic Features for Transaction Modeling* by Mikhail Chaichuk, Elena Tutubalina, Andrey Savchenko, and Alexander Panchenko.

The pipeline turns a client's transaction history into a row of interpretable features. An LLM reads a transaction profile and training-set statistics, predicts a label, and explains its prediction. A second pass extracts short behavioral claims. Similar training claims form a concept, represented by an example claim from its cluster. A downstream classifier can use the concepts on their own or alongside conventional transaction features.
