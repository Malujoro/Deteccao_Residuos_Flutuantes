# Detecção de Resíduos Flutuantes em Águas Continentais com Modelos YOLO

Avaliação comparativa de doze modelos da família **YOLO** (gerações YOLOv8, YOLOv9, YOLOv10, YOLO11, YOLO12 e YOLO26, nas escalas *nano*/*tiny* e *small*) aplicados à detecção de resíduos flutuantes em rios e canais urbanos, acompanhada de um estudo de ablação sobre a resolução de entrada (`640×640` vs. `1280×1280` pixels).

Trabalho desenvolvido para a disciplina de **Sistemas de Visão Computacional** (UFPI - Campus Senador Helvídio Nunes Barros).

---

## Base de Dados e Artigo de Referência

Este projeto utiliza a base pública **IWHR_AI_Lable_Floater_V1** (nomeada como *Floater-V1* neste trabalho), composta por **3.000 imagens reais** e **23.692 instâncias anotadas** da classe única `floater` (garrafas plásticas, espumas, vegetação aquática e algas), onde **94,66%** dos objetos ocupam menos de 10% da área da imagem.

- **Artigo original (*Scientific Data*, 2025):** [An annotated Dataset and Benchmark for Detecting Floating Debris in Inland Waters](https://doi.org/10.1038/s41597-025-04594-9)
- **Download da base (Figshare):** [IWHR_AI_Lable_Floater_V1 Dataset](https://doi.org/10.6084/m9.figshare.27376851.v1)

![Exemplo de anotações da base Floater-V1](Imagens/exemplo.png)

---

## Metodologia

O fluxo experimental segue quatro etapas principais, executadas de forma reprodutível no notebook [`codigo.ipynb`](codigo.ipynb):

1. **Particionamento e Conversão:** divisão determinística (`seed = 100`) na proporção **80% treino (2.400) / 10% validação (300) / 10% teste (300)** e conversão das anotações Pascal VOC (`.xml`) para o formato YOLO (`.txt`).
2. **Treinamento (`640×640`):** avaliação padronizada de 12 modelos (YOLOv8 a YOLO26, variantes *nano*/*tiny* e *small*) por até 300 épocas (`patience = 30`, `batch = 32` na GPU NVIDIA L4).
3. **Ablação de Resolução (`1280×1280`):** seleção dos 4 modelos de destaque (`yolov9s`, `yolov8n`, `yolov10n` e `yolov9t`) para re-treinamento em `1280×1280` (`batch = 8`).
4. **Avaliação Quantitativa e Qualitativa:** mensuração de $\text{mAP}_{50}$, $\text{mAP}_{50:95}$, Precisão, *Recall*, latência média de inferência e parâmetros no conjunto de teste, além de comparação visual por $\text{F1}$-score por imagem.

![Fluxo metodológico do projeto](Imagens/Metodologia.png)

---

## Principais Resultados (Conjunto de Teste - NVIDIA L4)

### 1. Desempenho em `640×640` (Top 5 por $\text{mAP}_{50}$)

| Modelo | $\text{mAP}_{50}$ (%) | $\text{mAP}_{50:95}$ (%) | Precisão (%) | *Recall* (%) | Tempo (ms) | Params (M) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **YOLOv9s** | **89,95** | **66,37** | 90,48 | 81,80 | 2,76 | 7,29 |
| **YOLOv8n** | 89,71 | 65,85 | 88,93 | 81,76 | 0,98 | 3,14 |
| **YOLO12n** | 89,68 | 65,56 | 89,92 | 82,09 | 1,52 | 2,58 |
| **YOLOv10n** | 89,57 | 65,62 | 91,23 | 79,39 | **0,92** | 2,74 |
| **YOLOv9t** | 89,55 | 65,75 | 87,21 | **83,37** | 2,12 | **2,11** |

### 2. Impacto da Resolução (`640×640` vs. `1280×1280`)

| Modelo | Entrada | $\text{mAP}_{50}$ (%) | $\text{mAP}_{50:95}$ (%) | Tempo (ms) |
| :--- | :---: | :---: | :---: | :---: |
| **YOLOv10n** | `640×640` → `1280×1280` | 89,57 → **90,53** | 65,62 → 67,01 | 0,92 → 5,71 |
| **YOLOv9s** | `640×640` → `1280×1280` | 89,95 → 90,36 | 66,37 → 66,89 | 2,76 → 13,22 |
| **YOLOv8n** | `640×640` → `1280×1280` | 89,71 → 90,23 | 65,85 → 66,53 | 0,98 → 5,24 |
| **YOLOv9t** | `640×640` → `1280×1280` | 89,55 → 90,22 | 65,75 → **67,19** | 2,12 → 6,21 |

![Comparação qualitativa entre 640x640 e 1280x1280](Imagens/casos.png)

Os resultados completos de todos os 16 experimentos e os tempos de execução estão disponíveis nos arquivos CSV em [`experimentos/`](experimentos/comparativo_resultados_test.csv) e [`experimentos_1280/`](experimentos_1280/comparativo_resultados_test.csv).

---

## Estrutura do Repositório

```text
.
├── codigo.ipynb                 # Notebook completo (preparo da base, treinos, avaliação e análise qualitativa)
├── requirements.txt             # Dependências Python do projeto
├── Imagens/                     # Figuras utilizadas no artigo e neste README
├── experimentos/                # CSVs comparativos e métricas por modelo (640x640)
└── experimentos_1280/           # CSVs comparativos e métricas da ablação (1280x1280)
```

---

## Como Executar no Google Colab

1. **Baixe os arquivos da base:** acesse o [repositório no Figshare](https://doi.org/10.6084/m9.figshare.27376851.v1) e baixe os pacotes `IWHR_AI_Lable_Floater_V1-package1.zip` e `IWHR_AI_Lable_Floater_V1-package2.zip` para uma pasta no seu Google Drive.
2. **Abra o notebook no Colab:** faça upload do [`codigo.ipynb`](codigo.ipynb) para o Google Colab e selecione um ambiente com GPU (**Ambiente de execução → Alterar tipo de ambiente de execução → GPU**, ex.: T4 ou L4).
3. **Ajuste os caminhos globais (obrigatório):** na seção **Configurações Globais** do notebook, altere `DRIVE_PROJECT_DIR` para o caminho exato da sua pasta no Google Drive:
   ```python
   DRIVE_PROJECT_DIR = Path('/content/drive/MyDrive/CAMINHO/PARA/SUA/PASTA')
   ```
4. **Configure ou desative notificações (opcional):** caso não utilize o serviço *ntfy.sh* para acompanhar os treinos, defina `NTFY_TOPIC = None` na mesma célula (ou informe um tópico próprio).
5. **Execute as células em ordem:**
   - **Instalações, Imports e Montagem do Drive:** instala o `ultralytics` e monta o Drive.
   - **Extração, Particionamento e Conversão:** descompacta os zips para o disco local do Colab (`/content/floater_workspace`), gera o split `80/10/10` (`seed = 100`), converte XML → YOLO e salva um cache pronto (`yolo_dataset_ready.zip`) no Drive para acelerar execuções futuras.
   - **Treinamento (`640×640` e `1280×1280`):** treina os modelos configurados e salva pesos e gráficos no Drive (modelos já concluídos com `best.pt` são pulados automaticamente). *Dica:* para treinar apenas um modelo sem rodar os 16 experimentos completos, reduza a lista `MODELS_TO_RUN` na seção de parâmetros (ex.: `["yolov10n.pt"]`).
   - **Resultados e Análise Qualitativa:** avalia todos os modelos no split `test`, exporta os CSVs consolidados e gera a figura comparativa `casos.png`.

### Execução Local (Opcional)

```bash
pip install -r requirements.txt
```

Para execução local, substitua a etapa de montagem do Google Drive (`drive.mount`) pelo caminho local onde os arquivos `.zip` da base foram armazenados.

---

## Autores

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/alefCauan">
        <img src="https://avatars.githubusercontent.com/u/149737667?v=4" width="115px;" alt="Alef Cauan"/><br>
        <sub><b>Alef Cauan</b></sub>
      </a><br><br>
      <a href="mailto:alef.rodrigues@ufpi.edu.br"><img src="https://img.shields.io/badge/-Email-D14836?style=flat-square&logo=gmail&logoColor=white" /></a>
    </td>
    <td align="center">
      <a href="https://github.com/Malujoro">
        <img src="https://avatars.githubusercontent.com/u/45736178?v=4" width="115px;" alt="Mateus da Rocha"/><br>
        <sub><b>Mateus da Rocha</b></sub>
      </a><br><br>
      <a href="mailto:mateus.sousa@ufpi.edu.br"><img src="https://img.shields.io/badge/-Email-D14836?style=flat-square&logo=gmail&logoColor=white" /></a>
    </td>
  </tr>
</table>
