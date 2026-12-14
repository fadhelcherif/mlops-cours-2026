# Benchmark de latence — german-credit, modèle v8

1000 appels par backend, après 10 appels de chauffe · x86_64 · Python 3.12.15

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 3.681 | 4.201 | 4.751 |
| onnx_python | 0.075 | 0.097 | 0.131 |
| onnx_batch_100 | 0.281 | 0.347 | 0.422 |

Accélération ONNX vs scikit-learn (P50, 1 ligne) : x49.3
