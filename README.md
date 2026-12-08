<div align="center">

<img src="assets/mapa_localizacao.png" alt="Mapa de localização — Loteamentos e áreas de risco em Jacareí (SP)" width="100%">

# 🗺️ Loteamentos × Áreas de Risco — Jacareí (SP)

**Estudo de caso de geoprocessamento aplicado a política pública**

Triagem territorial com Python, GeoPandas e dados abertos para priorizar a verificação de loteamentos em setores de risco de escorregamento e inundação.

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![GeoPandas](https://img.shields.io/badge/GeoPandas-1.2-139C5A?logo=geopandas&logoColor=white)](https://geopandas.org/)
[![QGIS](https://img.shields.io/badge/QGIS-Python-589632?logo=qgis&logoColor=white)](https://qgis.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](notebooks/jorgeluis_Atividade2_GR02.ipynb)
[![UFABC](https://img.shields.io/badge/UFABC-Geoprocessamento-1f6feb)](https://www.ufabc.edu.br/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[📓 Notebook](notebooks/jorgeluis_Atividade2_GR02.ipynb) · [📄 Relatório (PDF)](outputs/GR02_relatorio_resumido.pdf) · [🗺️ Mapa interativo](outputs/mapa_interativo.html) · [📊 Dados](data/) · [📚 Fontes](docs/FONTES.md)

</div>

---

## 🎯 O problema

O **Ministério Público de São Paulo (MPSP)** atua na defesa da ordem urbanística e da vida em áreas de risco no Vale do Paraíba. Mas **não existe uma camada georreferenciada pública de loteamentos irregulares** — o órgão não sabe, de forma sistemática, *quais* loteamentos cruzam setores de risco e *onde* priorizar a fiscalização.

Este estudo de caso responde a uma pergunta simples e acionável:

> **Quais loteamentos de Jacareí (SP) intersectam setores de risco de escorregamento ou inundação, e qual a prioridade de verificação?**

O produto é uma **triagem territorial** — indica prioridades de verificação e aprofundamento, **não substitui** vistoria de campo, processo administrativo ou análise jurídica.

---

## 📈 Resultados em números

<div align="center">

| Indicador | Valor | % |
|:--|--:|--:|
| Loteamentos analisados | **204** | 100% |
| Com interseção com risco | **47** | 23,0% |
| Com risco de escorregamento | **19** | 9,3% |
| Com risco de inundação | **31** | 15,2% |
| Com ambos os riscos | **3** | 1,5% |
| 🔴 Prioridade **alta** | **5** | 2,5% |
| 🟠 Prioridade **média** | **27** | 13,2% |
| 🟡 Prioridade **baixa** | **15** | 7,4% |
| Sem interseção | **157** | 77,0% |

</div>

**Base processada:** 83.282 lotes (74.975 vinculados a loteamentos, 39.025 edificados), 39 setores de escorregamento e 23 de inundação.

### 🔴 Os 5 loteamentos de prioridade alta

| Loteamento | Região | Risco | Área em risco | Lotes | Edificados | Densidade (edif./ha) |
|:--|:--|:--|--:|--:|--:|--:|
| **Parque Santo Antônio** | Sul | R4 escorregamento | 3,57 ha | 1.751 | 1.527 | 26,7 |
| **Jardim Pitoresco** | Leste | R4 esc. + R2 inu. | 0,75 ha | 367 | 270 | 21,4 |
| **Jardim Vista Verde** | Oeste | R4 escorregamento | 6,52 ha | 144 | 62 | 5,7 |
| **Jardim Esperança** | Oeste | R4 escorregamento | 0,37 ha | 269 | 199 | 20,9 |
| **Jardim São Luiz** | Oeste | R4 esc. + R2 inu. | 0,03 ha | 319 | 259 | 24,8 |

> **Parque Santo Antônio** é o caso mais crítico quando se combinam classe de risco, área, densidade edificada e população estimada.

---

## 🖼️ Galeria

<div align="center">

### Localização dos loteamentos e setores de risco
<img src="assets/mapa_localizacao.png" width="90%">

### Coroplético em grade de 1 km — concentração de risco
<img src="assets/mapa_grade_risco.png" width="90%">

### Risco de inundação
<img src="assets/mapa_inundacao.png" width="49%">
<img src="assets/mapa_escorregamento.png" width="49%">

### Densidade edificada e Top 10
<img src="assets/grafico_densidade.png" width="49%">
<img src="assets/grafico_top10_inundacao.png" width="49%">

</div>

---

## 🧠 Metodologia

```mermaid
flowchart LR
    A[IBGE<br/>Malha municipal 2022] --> D[Consolidação<br/>GeoPackage]
    B[Prefeitura de Jacareí<br/>Loteamentos 2026] --> D
    C[Prefeitura de Jacareí<br/>Risco 2022] --> D
    D --> E[Limpeza e QC<br/>make_valid · CRS]
    E --> F[Interseção espacial<br/>sjoin · overlay · clip]
    F --> G[Classificação de<br/>prioridade R1–R4]
    G --> H[Análise de<br/>sensibilidade]
    H --> I[Mapas, gráficos<br/>e relatório]
```

**Etapas:**

1. **Aquisição** — bases públicas da Prefeitura de Jacareí e do IBGE (ver [`docs/FONTES.md`](docs/FONTES.md)).
2. **Preparação** — reprojeção para EPSG:31983 (UTM 23S), correção de 4 geometrias inválidas com `make_valid`, exclusão de 12 polígonos de setores que estavam na base de loteamentos.
3. **Vinculação de lotes** — `sjoin` por centroide (`predicate="within"`).
4. **Interseção de risco** — `overlay`/`clip` entre loteamentos e setores de risco.
5. **Classificação** — regra de prioridade (R4 escorregamento ou R3 inundação → alta).
6. **Sensibilidade** — 5 cenários alternativos para testar a robustez do núcleo de prioridade alta.
7. **Comunicação** — mapas estáticos, mapa interativo (Folium), gráficos e relatório em PDF.

**Stack:** Python 3.11+ · GeoPandas · Shapely · Folium · Matplotlib · PyProj · Fiona · QGIS (API Python) · Jupyter.

---

## 🔬 Robustez (análise de sensibilidade)

| Cenário | Alta | Média | Baixa | Sem interseção |
|:--|--:|--:|--:|--:|
| **Atual** (R4 esc. ou R3 inu.) | 5 | 27 | 15 | 157 |
| Conservador (só R4 esc.) | 5 | 5 | 37 | 157 |
| Ampliado (R3 esc. ou R3 inu.) | 10 | 22 | 15 | 157 |
| Área mínima 0,1 ha | 4 | 28 | 15 | 157 |
| Densidade mínima 10 edif./ha | 4 | 28 | 15 | 157 |

O núcleo de prioridade alta é **robusto** para Parque Santo Antônio, Jardim Pitoresco e Jardim Esperança. Jardim Vista Verde depende da densidade e Jardim São Luiz depende da área mínima.

---

## 📁 Estrutura do repositório

```
geoprocessamento-jacarei-risco/
├── README.md                      ← este arquivo
├── LICENSE                        ← MIT
├── requirements.txt               ← dependências reproduzíveis
├── .gitignore
├── notebooks/
│   └── jorgeluis_Atividade2_GR02.ipynb   ← análise completa (código + narrativa)
├── data/                          ← bases GeoPackage usadas
│   ├── municipios_sp.gpkg
│   ├── Loteamentos_2026.gpkg
│   ├── Risco_Escorregamento.gpkg
│   ├── Risco_Inundacao.gpkg
│   ├── Lotes_2025.gpkg
│   └── Macrozoneamento_2025.gpkg
├── outputs/                       ← resultados
│   ├── GR02_relatorio_resumido.pdf
│   ├── mapa_interativo.html
│   ├── loteamentos_avaliados.gpkg
│   └── *.csv                      ← indicadores, prioridades, sensibilidade
├── assets/                        ← mapas e gráficos (PNG)
└── docs/
    ├── RELATORIO_TECNICO.md       ← relatório técnico completo
    └── FONTES.md                  ← origem, dicionário e limitações dos dados
```

---

## 🚀 Como reproduzir

```bash
# 1. Clone
git clone https://github.com/jorgecarneirojr/geoprocessamento-jacarei-risco.git
cd geoprocessamento-jacarei-risco

# 2. Ambiente
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# 3. Execute o notebook
jupyter notebook notebooks/jorgeluis_Atividade2_GR02.ipynb
```

Os produtos são gravados em `outputs/` e `assets/`. O notebook usa **caminhos relativos** e validações com `assert` para garantir reprodutibilidade.

---

## ⚠️ Limitações (honestidade metodológica)

- Os setores de risco são de **2022**; os loteamentos, de **2026** — há defasagem.
- `foraLC49` é um **indicador urbanístico** (exceção/não abrangência pela LC 49/2003), **não** uma prova jurídica de irregularidade.
- A base de loteamentos pode não cobrir todas as ocupações irregulares.
- A população por loteamento é **estimada** por proporção de área, não um cadastro.
- A escala dos setores de risco **não permite conclusões cadastrais**.
- O recorte de Jacareí é um **piloto**; a comparação regional exige padronização.

Detalhes completos em [`docs/RELATORIO_TECNICO.md`](docs/RELATORIO_TECNICO.md) e [`docs/FONTES.md`](docs/FONTES.md).

---

## 🎓 Contexto acadêmico

Trabalho desenvolvido na disciplina **Introdução à Programação para o Geoprocessamento** (UFABC), curso de Especialização em Geoprocessamento — Atividade Avaliativa 2 (GR02), 27/11/2026.

**Autor:** Jorge Luis Carneiro Junior · matrícula 33202620066 · polo Guarulhos.

---

<div align="center">

**Feito com Python, dados abertos e vontade de resolver problema real.**

[GitHub](https://github.com/jorgecarneirojr) · [LinkedIn](https://www.linkedin.com/in/carneirojunior) · [Parquet Sistemas](https://parquetsistemas.com.br)

</div>
