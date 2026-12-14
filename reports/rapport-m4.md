# Rapport Lab 4 — Packaging du modèle de scoring

Modèle packagé : `scoring-model` version 8 (régression logistique, seuil de décision 0,318),
exporté en ONNX (11 kB) depuis le Registry MLflow, servi par une API FastAPI.

## Comparatif des tailles

| Image | Taille (`docker images`) | CVE HIGH + CRITICAL (Trivy) |
|---|---|---|
| `scoring-api:naive` | 2,21 Go | 488 (482 HIGH, 6 CRITICAL) |
| `scoring-api:bentoml` | 1,44 Go | 118 (116 HIGH, 2 CRITICAL) |
| `scoring-api:optimized` | 426 Mo | 56 (56 HIGH, 0 CRITICAL) |

Remarque : Docker Desktop utilise le *containerd image store*, dont `docker images` compte à la
fois les couches compressées et décompressées ; les tailles sont donc gonflées par rapport à
l'énoncé, mais le classement et les rapports entre images restent valables.

## Comparatif des latences

1 000 appels par backend après 10 appels de chauffe (x86_64, Python 3.12) :

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| Pipeline scikit-learn (1 ligne) | 3,681 | 4,201 | 4,751 |
| ONNX Runtime (1 ligne) | 0,075 | 0,097 | 0,131 |
| ONNX Runtime (lot de 100 lignes) | 0,281 | 0,347 | 0,422 |

ONNX est **49 fois plus rapide** que scikit-learn en prédiction unitaire (P50), et un lot de
100 lignes en ONNX reste plus rapide qu'une seule ligne en scikit-learn.

## Interprétation

**Taille.** L'image optimisée est environ 5 fois plus petite que la naïve : base
`python:3.12-slim` au lieu de `python:3.12`, build multi-stage (seul `/deps` est copié dans
l'image finale), liste blanche `.dockerignore` (ni `.git`, ni `data/`, ni `.env`), et aucune
dépendance d'entraînement (ni MLflow, ni scikit-learn) : l'API n'exécute que le graphe ONNX.
Pour passer sous 500 Mo, nous avons aussi installé les dépendances avec `--no-compile` et
supprimé les dossiers `tests/`, `__pycache__` et les fichiers `.pyi` (538 Mo → 426 Mo).
L'image naïve est en plus dangereuse : elle tourne en root et contient le fichier `.env` avec
les identifiants S3 (`docker run … cat .env` les affiche). L'image optimisée tourne avec
l'utilisateur non-root `ml` (UID 10001) et déclare un `HEALTHCHECK`.

**Latence.** Pour une seule ligne, le temps de scikit-learn est dominé par un surcoût fixe
(validation du DataFrame, sélection des colonnes par nom, un appel Python par transformateur).
ONNX Runtime exécute un graphe compilé en C++, sans ce surcoût. Les prédictions restent
identiques (écart maximal 8,7·10⁻⁸ sur les 200 lignes de test, mêmes décisions à 100 %).

**Scans.** Trivy : 9 fois moins de CVE dans l'image optimisée que dans la naïve, et aucune
CRITICAL, car l'image slim embarque beaucoup moins de paquets Debian. ModelScan : le modèle
ONNX ne présente aucun risque (format déclaratif, sans code) ; en revanche un pickle piégé est
détecté (`CRITICAL`, opérateur `os.system`), ce qui montre qu'un pickle d'origine inconnue peut
exécuter du code au chargement. Le format skops de MLflow 3 ne demande qu'un type hors liste de
confiance (`numpy.dtype`, inoffensif).

## Choix recommandé

L'image **`scoring-api:optimized`** (FastAPI + ONNX Runtime) : la plus petite, la plus rapide,
la moins vulnérable, non-root, avec healthcheck, et autonome (le modèle est figé dans l'image,
qui démarre sans MLflow). Elle est taggée `1.0.0`, liée au Registry par ses labels
(`mlflow.model_version`) et poussée sur `localhost:5001`, prête pour KServe au Lab 5.
BentoML est plus rapide à mettre en place, mais l'image est plus lourde, plus vulnérable, sert
le modèle en pickle et renvoie 400 (au lieu de 422) sur une requête invalide.

## Pistes d'amélioration

- Quantization INT8 du modèle ONNX pour réduire encore la taille et la latence.
- Image distroless ou *chiselled* pour supprimer le shell et la plupart des paquets Debian
  (et donc la majorité des 56 CVE restantes).
- Retirer pandas de l'image s'il n'est pas nécessaire au serving.
- Plusieurs workers uvicorn (ou l'autoscaling du Lab 5) pour absorber la charge.
- Signature de l'image (cosign) et scan Trivy bloquant dans la CI (Lab 6).