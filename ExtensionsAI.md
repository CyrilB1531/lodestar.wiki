# ExtensionsAI

## Start here

- [Lodestar.Extensions.AI](ExtensionsAI-Lodestar.Extensions.AI)
- [Performance — Lodestar.Extensions.AI](ExtensionsAI-performance)

## Namespaces

- [Embedding generation — `Lodestar.Extensions.AI`](ExtensionsAI-generation) — One type, [`OnnxEmbeddingGenerator`](ExtensionsAI-onnxembeddinggenerator): it presents the ONNX embedding path as `Microsoft.Extensions.AI`'s `IEmbeddingGenerator<string, Embedding<float>>`, so a consumer written against that abstraction — a Semantic Kernel pipeline, a `Microsoft.Extensions.AI` chain, anything that takes the interface — can hold Lodestar embeddings without knowing Lodestar.

