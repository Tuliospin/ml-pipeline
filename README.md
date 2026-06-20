# ml-pipeline

Pipeline de **Machine Learning** com Python — ingestão de dados, pré-processamento, treinamento de modelos, avaliação e deploy com **MLflow** e **FastAPI**.

---

## Stack Tecnológica

- [Python 3.11+](https://www.python.org/)
- [Scikit-learn](https://scikit-learn.org/)
- [Pandas](https://pandas.pydata.org/)
- [NumPy](https://numpy.org/)
- [MLflow](https://mlflow.org/) (experiment tracking)
- [FastAPI](https://fastapi.tiangolo.com/) (servir modelos)
- [Matplotlib / Seaborn](https://seaborn.pydata.org/) (visualização)
- [Docker](https://www.docker.com/)

---

## Estrutura de Pastas

```
ml-pipeline/
├── data/
│   ├── raw/           # Dados brutos
│   └── processed/     # Dados processados
├── notebooks/         # Jupyter notebooks de exploração
├── src/
│   ├── ingestion/     # Ingestão de dados
│   ├── preprocessing/ # Pré-processamento
│   ├── models/        # Definição e treinamento
│   ├── evaluation/    # Métricas e avaliação
│   └── serving/       # API FastAPI para inferência
├── tests/
├── mlflow/            # Configuração do MLflow
├── requirements.txt
├── docker-compose.yml
└── params.yaml        # Hiperparâmetros
```

---

## Pré-requisitos

- Python 3.11+
- Docker e Docker Compose (recomendado)

---

## Instalação Local

### 1. Clone o repositório

```bash
git clone https://github.com/Tuliospin/ml-pipeline.git
cd ml-pipeline
```

### 2. Crie o ambiente virtual

```bash
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
.venv\Scripts\activate      # Windows
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

### 4. Inicie o MLflow UI

```bash
mlflow ui --port 5000
```

Acesse: [http://localhost:5000](http://localhost:5000)

### 5. Execute o pipeline completo

```bash
python src/ingestion/run.py
python src/preprocessing/run.py
python src/models/train.py
python src/evaluation/evaluate.py
```

### 6. Servir o modelo via API

```bash
uvicorn src.serving.main:app --reload --port 8001
```

---

## Execução com Docker

```bash
docker compose up --build
```

---

## Modelos Disponíveis

- Regressão Linear / Ridge / Lasso
- Random Forest / Gradient Boosting
- Redes Neurais (scikit-learn MLP)

---

## Licença

MIT License © 2026 Túlio Silva
