# GR02 — Loteamentos e áreas de risco em Jacareí (SP)

**Atividade Avaliativa 2 — [GR02]**  
**Modalidade:** individual  
**Nome:** Jorge Luis Carneiro Junior  
**Matrícula:** 33202620066  
**Polo:** Guarulhos  
**Curso:** Introdução à Programação para o Geoprocessamento — UFABC  
**Data:** 27/11/2026

## Objetivo

Elaborar uma análise exploratória, com Python, da interseção entre loteamentos e
setores de risco de escorregamento e de inundação no município de Jacareí (SP),
como piloto para a atuação do Ministério Público do Estado de São Paulo (MPSP) no
Vale do Paraíba.

O produto é uma **triagem territorial**: indica prioridades de verificação e
aprofundamento, não substitui vistoria de campo, processo administrativo ou
análise jurídica.

## Estrutura

```
atividade 27-11-2026_GR02/
├── dados/                     # dados usados pelo notebook
│   ├── municipios_sp.gpkg
│   ├── Loteamentos_2026.gpkg
│   ├── Risco_Escorregamento.gpkg
│   ├── Risco_Inundacao.gpkg
│   ├── Lotes_2025.gpkg
│   └── Macrozoneamento_2025.gpkg
├── dados_referencia/          # FONTES.md (originais completos no projeto)
├── saidas/                    # mapas, gráficos, HTML, CSV, GeoPackage e PDFs
│   ├── GR02_relatorio.pdf             # notebook completo (com código)
│   ├── GR02_relatorio_resumido.pdf    # relatório sem código
│   ├── GR02_relatorio.html
│   ├── GR02_relatorio_resumido.html
│   ├── mapa_interativo.html
│   ├── mapa_grade_risco.png
│   ├── grafico_densidade.png
│   └── ...
├── jorgeluis_Atividade2_GR02.ipynb
├── requirements.txt
├── README.md
└── GR02_jacarei_entrega.zip
```

## Como executar

1. Abra `jorgeluis_Atividade2_GR02.ipynb` no Jupyter/Colab.
2. Mantenha a pasta `dados/` ao lado do notebook.
3. Instale as dependências:

```bash
pip install -r requirements.txt
```

4. Execute todas as células, de cima para baixo.
5. Os produtos são gravados em `saidas/`.
6. Para gerar o PDF: no Colab, use **Arquivo > Imprimir > Salvar como PDF**;
   no Jupyter, exporte o notebook executado para PDF/HTML.

No Colab, se necessário:

```python
!pip install -q geopandas folium mapclassify contextily
```

## Dados

- **Loteamentos 2026** — Prefeitura de Jacareí, GeoPackage, EPSG:31983.
- **Risco de escorregamento 2022** — Prefeitura de Jacareí, GeoPackage, EPSG:4674.
- **Risco de inundação 2022** — Prefeitura de Jacareí, GeoPackage, EPSG:4674.
- **Lotes 2025** — Prefeitura de Jacareí, GeoPackage, EPSG:31983.
- **Macrozoneamento 2025** — Prefeitura de Jacareí (LC 126/2025), GeoPackage, EPSG:31983.
- **Malha municipal 2022** — IBGE, GeoPackage, EPSG:4674.

Consulte `dados_referencia/FONTES.md` para origem, campos, limitações e links de
expansão. As bases são públicas; a classificação de loteamentos como irregulares
é ato administrativo/jurídico, não uma inferência automática do trabalho.

## Principais resultados

- **204 loteamentos** analisados após a limpeza (12 polígonos de setores excluídos).
- **83.282 lotes** após o recorte municipal; **74.975** vinculados aos loteamentos e
  **39.025** edificados.
- **47 loteamentos (23,0%)** com interseção com ao menos um setor de risco.
- **19** com risco de escorregamento, **31** com risco de inundação e **3** com ambos.
- **5 loteamentos em prioridade alta** (R4 de escorregamento).
- **27 em prioridade média**, **15 em prioridade baixa** e **157 sem interseção**.
- **2 loteamentos** com `foraLC49 = SIM`: Bandeira Branca II (prioridade baixa,
  0,74 ha em R2) e Residencial Parque Lago Dourado (sem interseção). Nenhum está
  na prioridade alta.
- O **Parque Santo Antônio** é o caso mais crítico quando se combinam classe de
  risco, área, densidade edificada e população estimada.
- A **análise de sensibilidade** mostra que o núcleo de prioridade alta é robusto
  para Parque Santo Antônio, Jardim Pitoresco e Jardim Esperança; Jardim Vista
  Verde depende da densidade e Jardim São Luiz depende da área mínima.
- O **coroplético em grade de 1 km** mostra a concentração dos loteamentos em
  risco no núcleo urbano central/oeste.
- A **validação** é qualitativa e parcial: SGB/CPRM, IG/SP, PMRR, LC 49/2003
  (ZEIS 3), Macrozoneamento 2025 e o caso rural do MPSP (2024) são confrontados,
  mas não substituem vistoria e processo administrativo.
- O **Macrozoneamento 2025** mostra que os dois `foraLC49 = SIM` estão na MDU;
  os 10 SETORES distribuem-se por MDU, MDI, MDR e MIA.

## Nota sobre `foraLC49` e a LC 49/2003

A LC 49/2003 institui o **Plano Diretor de Ordenamento Territorial** de Jacareí,
revisado pela LC 126/2025. O nome `foraLC49` sugere **exceção/não abrangência pela
LC 49** — loteamentos excepcionados ou não regulados pelo plano —, e **não**
simplesmente localização fora do perímetro urbano. O confronto com o
**Macrozoneamento 2025** mostra que os dois loteamentos com `foraLC49 = SIM`
(Bandeira Branca II e Residencial Parque Lago Dourado) estão na **Macrozona de
Destinação Urbana (MDU)**; isso afasta a hipótese de "fora do perímetro urbano" e
reforça a leitura de exceção à LC 49. O dicionário oficial do campo não foi
localizado; a confirmação exige consulta à Prefeitura.

A própria LC 49/2003 define as **ZEIS 3** como a categoria para loteamentos
irregulares e clandestinos de baixa renda que necessitam de intervenções urbanas e
regularização fundiária. O trabalho usa `foraLC49` como **sinalização urbanística**,
não como prova de irregularidade; a confirmação exige consulta à Prefeitura, aos
processos municipais e, quando aplicável, às ZEIS 3.

## Limitações

- `foraLC49` é um indicador urbanístico (exceção/não abrangência pela LC 49,
  a confirmar), não uma classificação jurídica; os dois `SIM` estão na MDU.
- Os setores de risco são de 2022 e os loteamentos de 2026; há defasagem.
- A base de loteamentos pode não cobrir todas as ocupações irregulares; o caso
  rural do MPSP (2024) não é identificado nominalmente na notícia e não pôde ser
  localizado diretamente na base.
- A população por loteamento é uma estimativa por proporção de área, não um
  cadastro.
- A densidade de lotes usa centroides da base de 2025; lotes fora dos loteamentos
  ou sem centroide no polígono não entram na contagem.
- A escala dos setores de risco não permite conclusões cadastrais.
- O MPSP não publica uma camada georreferenciada de loteamentos irregulares; a
  análise é uma triagem com dados abertos.
- O recorte de Jacareí é um piloto; a comparação regional exige padronização.

## Checklist da rubrica

| Requisito da atividade | Onde está |
|---|---|
| Título, integrantes, polo | Cabeçalho do notebook e seção 9 |
| Justificativa | Seção 2 |
| Objetivos | Seção 3 |
| Método | Seção 4 (dados, CRS, etapas, replicação) |
| Desenvolvimento: carregamento | Seção 5.2 |
| Desenvolvimento: preparação | Seção 5.3 |
| Desenvolvimento: análise e visualização | Seções 5.4 a 5.7 |
| Conclusão e limitações | Seção 7 e 6.10 |
| Referências | Seção 8 |
| Dados utilizados | `dados/` e `dados_referencia/FONTES.md` |
| PDF | `saidas/GR02_relatorio.pdf` e `GR02_relatorio_resumido.pdf` |
| Reprodutibilidade | `requirements.txt`, caminhos relativos, QC com `assert` |
| Mapas interativos explicados | Seção 5.7 |
| Gráficos e mapas com legenda/fonte | Seções 5.5 e 5.6 |
