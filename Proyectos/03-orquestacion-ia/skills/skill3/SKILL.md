---
name: rag-patterns
description: Chunking, embedding, retrieval, reranking, hybrid search y estrategias de aumento de contexto
---

# Skill: Patrones RAG

## Visión General

Esta skill cubre las mejores prácticas para implementar Retrieval Augmented Generation (RAG) en el sistema. Incluye estrategias de chunking, selección de modelos de embedding, técnicas de retrieval (vectorial, BM25, híbrido), reranking y optimización del pipeline completo.

## Contenido

### 1. Estrategias de Chunking

Diferentes estrategias según el tipo de documento:

```python
class ChunkingStrategy(ABC):
    @abstractmethod
    def chunk(self, document: str, metadata: dict) -> list[DocumentChunk]: ...

class SemanticChunker(ChunkingStrategy):  # chunking por fronteras semánticas
class RecursiveCharacterChunker(ChunkingStrategy):  # chunking recursivo por separadores
class CodeChunker(ChunkingStrategy):  # chunking por función/clase
class HierarchicalChunker(ChunkingStrategy):  # chunking jerárquico (resumen + fragmentos)
```

### 2. Modelos de Embedding

Selección y comparación de modelos:

| Modelo | Dimensión | Uso recomendado | Costo relativo |
|--------|-----------|-----------------|----------------|
| text-embedding-3-small | 1536 | Propósito general, eficiente | 1x |
| text-embedding-3-large | 3072 | Alta precisión | 5x |
| intfloat/e5-mistral-7b-instruct | 4096 | Consultas complejas | 10x |
| BAAI/bge-small-en-v1.5 | 384 | Latencia crítica | 0.5x |

### 3. Hybrid Search

Combinar BM25 (búsqueda por términos) con búsqueda vectorial:

```python
class HybridSearch:
    def __init__(self, vector_weight: float = 0.5, bm25_weight: float = 0.5):
        self.weights = {"vector": vector_weight, "bm25": bm25_weight}

    async def search(self, query: str, top_k: int = 10) -> list[SearchResult]:
        vector_results = await self.vector_search(query, top_k * 2)
        bm25_results = await self.bm25_search(query, top_k * 2)
        return self.fusion_and_rerank(vector_results, bm25_results, top_k)
```

### 4. Reranking con Cross-Encoders

Aplicar cross-encoders para refinar resultados:

```python
class Reranker:
    def __init__(self, model_name: str = "CohereRerank", threshold: float = 0.5):
        ...

    async def rerank(self, query: str, candidates: list[SearchResult], top_k: int = 5) -> list[SearchResult]:
        scores = await self.compute_relevance(query, candidates)
        filtered = [r for r, s in zip(candidates, scores) if s > self.threshold]
        return sorted(filtered, key=lambda x: scores[candidates.index(x)], reverse=True)[:top_k]
```

### 5. RAG Fusion y Multi-Query

Generar múltiples consultas desde una original para mejorar recall. Fusionar resultados con Reciprocal Rank Fusion (RRF):

```python
class RAGFusion:
    async def search(self, query: str) -> list[SearchResult]:
        queries = await self.generate_query_variations(query)  # LLM genera variaciones
        all_results = await asyncio.gather(*[self.hybrid_search(q) for q in queries])
        return self.reciprocal_rank_fusion(all_results)
```

### 6. Contextual Retrieval

Aumentar chunks con contexto del documento padre. Implementar "contextual embedding" que incluye metadata (título, sección, posición) en el vector.

### 7. Evaluación de RAG

Métricas: hit rate, MRR (Mean Reciprocal Rank), NDCG (Normalized Discounted Cumulative Gain), faithfulness (qué tan fiel es la respuesta al contexto recuperado), answer relevance.
