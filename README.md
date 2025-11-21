# RAG Python Project

Questo progetto implementa un sistema **RAG (Retrieval-Augmented Generation)** utilizzando:

* Qwen 2.5 3B Instruct come modello LLM
* SentenceTransformer (MiniLM-L6-v2) per la generazione degli embeddings
* FAISS per la ricerca vettoriale
* Un database JSON come archivio dei documenti

## 🚀 Come funziona

1. Carica il modello LLM da HuggingFace
2. Legge `database.json` contenente una lista di documenti
3. Genera gli embeddings con SentenceTransformer
4. Indicizza gli embeddings dentro FAISS
5. Usa la funzione `rag_query()` per:

   * Embeddare la query
   * Recuperare i documenti più simili
   * Costruire il prompt
   * Generare una risposta basata sul contesto

## 📁 Struttura del file `database.json`

```json
[
  {
    "titolo": "Titolo del documento",
    "testo": "Il testo del documento..."
  }
]
```

## ▶️ Esempio di utilizzo

```python
query = "Dammi un riassunto del capitolo secondo"
risposta = rag_query(query)
print(risposta)
```

## 📦 Dipendenze principali

* torch
* faiss
* sentence-transformers
* transformers
* numpy

## 🔧 Modifica del modello

Puoi cambiare il modello HuggingFace modificando:

```python
MODEL = "Qwen/Qwen2.5-3B-Instruct"
```

## ❗ Nota

L'ambiente virtuale usato nel progetto è `.ibmvenv`, escluso da Git tramite `.gitignore`.

## 📜 Licenza

Utilizzabile liberamente nel tuo progetto.
