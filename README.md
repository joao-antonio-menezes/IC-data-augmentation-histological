# Análise de Operações de Aumento de Dados na Classificação de Imagens Histológicas

Repositório contendo os artefatos desenvolvidos na Iniciação Científica realizada na **Universidade Federal de Uberlândia (UFU)**. O projeto investiga como diferentes operações e volumetrias de *data augmentation* impactam o treinamento e a capacidade de generalização de uma Rede Neural Convolucional (ResNet50) na classificação de displasias epiteliais da cavidade oral em quatro graus de severidade (*Healthy*, *Mild*, *Moderate* e *Severe*).

---

## 📁 Estrutura do Repositório

```
├── DataAugmentation.ipynb
├── TrainingModel.py
├── Análise de Operações de Aumento de Dados em Modelos de Classificação de Imagens Histológicas.pdf
├── Modelos/                         # Modelos treinados (.keras, via Git LFS)
└── Resultados/
    ├── Curvas de treinamento/       # Curvas de acurácia e perda (*_curvas.png)
    └── Matrizes de confusão/        # Matrizes de confusão no conjunto de teste (*_cm.png)
```

### Código e artigo

* **`DataAugmentation.ipynb`** *(Notebook Jupyter)*: aplica transformações geométricas e morfológicas (`Horizontal Flip`, `Vertical Flip`, `Rotation`, `Elastic Transformation`, `Grid Distortion` e `Optical Distortion`) sobre o conjunto original de imagens histológicas (`.tif`, $450 \times 250$ pixels). Permite configurar o fator de multiplicação e a probabilidade de aplicação das operações para gerar os novos datasets sintéticos.
* **`TrainingModel.py`** *(Script Python)*: pipeline de treinamento e avaliação do modelo. Realiza o carregamento estratificado (80% treino/validação e 20% teste), pré-processamento, construção da arquitetura baseada em **ResNet50** (com *transfer learning* da ImageNet, *Global Max Pooling* e camadas densas regularizadas), execução do treinamento e exportação automática das curvas de aprendizado, matrizes de confusão e métricas estatísticas.
* **`Análise de Operações de Aumento de Dados em Modelos de Classificação de Imagens Histológicas.pdf`**: artigo científico completo, com a fundamentação teórica, o detalhamento dos experimentos realizados, a comparação quantitativa entre os arranjos de aumento testados e as conclusões do estudo.

### Nomenclatura dos experimentos

Os arquivos de modelos e de resultados seguem o padrão `<FatorAumento>x_<Op1>-<Op2>-<OpN>`, em que o número indica o fator multiplicador aplicado ao dataset original e as siglas indicam as operações utilizadas:

| Sigla | Operação |
|-------|----------|
| `Hf` | *Horizontal Flip* |
| `Vf` | *Vertical Flip* |
| `R`  | *Rotation* |
| `Et` | *Elastic Transformation* |
| `Gd` | *Grid Distortion* |
| `Od` | *Optical Distortion* |

Exemplo: `13x_Hf-Vf-Gd` corresponde ao dataset aumentado 13 vezes com *Horizontal Flip*, *Vertical Flip* e *Grid Distortion*.

Experimentos disponíveis (13 no total):

* **Variação do fator de aumento** (operações `Hf-Vf-R`): `4x`, `7x`, `10x` e `13x`.
* **Variação das operações** (fator `13x`): `Hf-Vf`, `Hf-Vf-R`, `Hf-Vf-Et`, `Hf-Vf-Gd`, `Hf-Vf-R-Et`, `Hf-Vf-R-Gd`, `Hf-Vf-R-Od`, `Hf-Vf-Et-Gd`, `Hf-Vf-Et-Od` e `Et-Gd`.

### `Modelos/`

Pesos e arquiteturas dos modelos treinados e avaliados durante os experimentos (`<experimento>.keras`, ex.: `13x_Hf-Vf-R.keras`). Os arquivos têm entre ~140 MB e ~280 MB cada e são armazenados com **Git LFS**. Para baixá-los ao clonar o repositório:

```bash
git lfs install
git clone https://github.com/joao-antonio-menezes/IC-AnalisedeOperacoesdeAumentodeDadosemModelosdeClassificacaodeImagensHistologicas.git
```

Para carregar um modelo:

```python
from tensorflow import keras
model = keras.models.load_model("Modelos/13x_Hf-Vf-R.keras")
```

### `Resultados/`

Figuras geradas pelo `TrainingModel.py` para cada experimento:

* **`Curvas de treinamento/`** (`<experimento>_curvas.png`): evolução da acurácia e da perda nos conjuntos de treino e validação ao longo das épocas.
* **`Matrizes de confusão/`** (`<experimento>_cm.png`): matriz de confusão do modelo no conjunto de teste para as quatro classes.

---

## 🔄 Passo a Passo para Reprodução dos Experimentos

1. **Preparação do ambiente**: instale as bibliotecas necessárias para manipulação de imagens e treinamento das redes neurais:

   ```bash
   pip install tensorflow keras torch torchvision albumentations opencv-python-headless pillow numpy scikit-learn matplotlib seaborn
   ```

2. **Organização do dataset original**: estruture o diretório raiz das imagens originais separando-as em subpastas correspondentes às quatro classes (`Healthy`, `Mild`, `Moderate` e `Severe`).

3. **Geração dos datasets aumentados**:
   * Abra o notebook `DataAugmentation.ipynb`.
   * Na célula principal (`__main__`), defina o caminho de entrada (`dataset_path`), o diretório de saída (`output_path`), a lista de operações desejadas (`augmentation`) e o fator multiplicador (`aumentos`).
   * Execute todas as células para gerar e salvar as imagens expandidas.

4. **Treinamento e avaliação do modelo**:
   * Abra o arquivo `TrainingModel.py` e localize `lista_de_configuracoes` no bloco principal.
   * Configure `data_title` com o identificador do experimento (ex.: `13x_Hf-Vf-Gd`) e `data_directory` com o caminho da pasta gerada na etapa anterior.
   * Execute o script:

     ```bash
     python TrainingModel.py
     ```

   Ao término da execução, o modelo treinado (`.keras`) é salvo na pasta `Modelos/`, e as curvas de treinamento (`_curvas.png`) e a matriz de confusão (`_cm.png`) são salvas na pasta `Resultados/`. Neste repositório, essas figuras foram organizadas nas subpastas `Curvas de treinamento/` e `Matrizes de confusão/`.

---

## ✒️ Autores

* **João Antônio Menezes Jordão**: Pesquisador / Graduando (UFU)
* **Marcelo Zanchetta do Nascimento**: Orientador (UFU)
