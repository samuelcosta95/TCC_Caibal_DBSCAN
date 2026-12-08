# Desempenho do Algoritmo DBSCAN na Rotulação Automática de Clusters com o Modelo CAIBAL

*Performance of the DBSCAN Algorithm on Automatic Cluster Labeling with the CAIBAL Model*

Repositório com os códigos e experimentos desenvolvidos para o artigo/TCC no **Instituto Federal do Piauí (IFPI) – Campus Parnaíba**.

---

## Sobre o Projeto

A interpretabilidade dos grupos formados em tarefas de agrupamento (*clustering*) é um dos principais desafios da aprendizagem de máquina não supervisionada. O modelo **CAIBAL** (*Cluster-Attribute Interdependency Based Automatic Labeler*) aborda esse problema gerando rótulos automáticos (tuplas de atributo e faixa de valores) a partir da interdependência entre clusters e atributos.

Este trabalho investiga o impacto da substituição do algoritmo **K-Means** pelo algoritmo baseado em densidade **DBSCAN** na arquitetura do CAIBAL. Para viabilizar essa integração, aplicou-se a normalização **Min-Max Scaler** (`[0, 1]`) no pré-processamento e avaliaram-se três estratégias para lidar com os pontos de ruído (classe `-1`) gerados pelo DBSCAN durante a discretização pelo algoritmo **CAIM**:

1. **Método 1 (Normal):** mantém os ruídos como um cluster isolado durante o cálculo de discretização.
2. **Método 2 (Sem Ruído):** remove previamente todas as instâncias classificadas como ruído antes da discretização.
3. **Método 3 (Fusão):** incorpora cada instância de ruído ao cluster geométrico mais próximo.

---

## Bases de Dados e Parametrização do DBSCAN

Os experimentos foram conduzidos com bases de referência do [UCI Machine Learning Repository](https://archive.ics.uci.edu/), todas normalizadas via Min-Max Scaler:

| Base de Dados | Instâncias | Atributos | Classes | Distribuição | Parâmetros DBSCAN ($\epsilon$ / `MinPts`) |
| :--- | :---: | :---: | :---: | :--- | :---: |
| **Iris** | 150 | 4 | 3 | Balanceada | $\epsilon = 0.12$ / `MinPts = 5` |
| **Seeds** | 210 | 7 | 3 | Balanceada | $\epsilon = 0.21$ / `MinPts = 10` |
| **Glass** | 214 | 9 | 6 | Desbalanceada | $\epsilon = 0.136$ / `MinPts = 5` *(K=6)* |
| **Wine** | 178 | 13 | 3 | Desbalanceada | $\epsilon = 0.47$ / `MinPts = 14` |

---

## Principais Resultados

Comparativo de **acurácia média (%)** entre o modelo CAIBAL original (K-Means) e as três estratégias propostas com DBSCAN:

| Base de Dados | CAIBAL Original (K-Means) | Método 1 (Normal) | Método 2 (Sem Ruído) | Método 3 (Fusão) |
| :--- | :---: | :---: | :---: | :---: |
| **Iris** | 96,49% | 90,46% | **98,41%** | 97,33% |
| **Seeds** | 97,19% | **98,11%** | 97,86% | 95,88% |
| **Glass** | 97,93% *(2,16 atr./cluster)* | 98,38% *(1,00 atr./cluster)* | **99,38%** *(1,00 atr./cluster)* | 91,79% *(1,00 atr./cluster)* |
| **Wine** | **100,00%** | 99,37% | 98,55% | 94,88% |

### Destaques
* **Simplicidade descritiva (Base Glass):** na base fortemente desbalanceada *Glass*, o CAIBAL original exigiu rótulos compostos (média de **2,16 atributos/cluster**) para atingir 97,93%. Com o DBSCAN (Método 2), o modelo atingiu **99,38% de acurácia** utilizando estritamente **1 atributo por cluster**.
* **Reconstituição de classes (Base Iris):** o Método 3 redistribuiu os pontos de ruído restaurando exatamente o balanceamento original de **50 elementos por classe**, com **97,33%** de acurácia média.
* **Isolamento de ruído:** a remoção prévia de instâncias ruidosas (Método 2) evitou o alargamento excessivo dos intervalos numéricos no discretizador CAIM, gerando fronteiras mais precisas.

---

## Como Executar

### Pelo Google Colab
1. Abra o notebook desejado na pasta `notebooks/` e clique em **Open in Colab** (ou faça o upload do arquivo `.ipynb` no [Google Colab](https://colab.research.google.com/)).
2. Execute as células sequencialmente.

### Localmente
```bash
git clone [https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git](https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git)
cd NOME_DO_REPOSITORIO

python -m venv venv
# Windows: venv\Scripts\activate
# Linux/macOS: source venv/bin/activate

pip install -r requirements.txt
jupyter notebook
