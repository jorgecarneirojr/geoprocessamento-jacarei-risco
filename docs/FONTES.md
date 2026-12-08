# Fontes e dicionário dos dados

## Arquivos consolidados

| Arquivo | Origem | Formato | CRS | Conteúdo |
|---|---|---|---|---|
| `municipios_sp.gpkg` | IBGE — Malha Municipal 2022 | GeoPackage | EPSG:4674 (SIRGAS 2000) | 645 municípios de SP; `CD_MUN`, `NM_MUN`, `SIGLA_UF`, `AREA_KM2`, `ALT_MEDIA` |
| `Loteamentos_2026.gpkg` | Prefeitura de Jacareí | GeoPackage | EPSG:31983 (SIRGAS 2000 / UTM 23S) | 217 polígonos; após limpeza, 204 loteamentos e 12 polígonos de setores |
| `Risco_Escorregamento.gpkg` | Prefeitura de Jacareí (2022) | GeoPackage | EPSG:4674 | 39 setores de risco de escorregamento |
| `Risco_Inundacao.gpkg` | Prefeitura de Jacareí (2022) | GeoPackage | EPSG:4674 | 23 setores de risco de inundação |
| `Lotes_2025.gpkg` | Prefeitura de Jacareí | GeoPackage | EPSG:31983 | 83.695 lotes; após recorte municipal, 83.282. Usado para densidade de lotes e lotes edificados |
| `Macrozoneamento_2025.gpkg` | Prefeitura de Jacareí (LC 126/2025) | GeoPackage | EPSG:31983 | 29 polígonos; `Macrozona`, `Sigla` (MDU, MDI, MDR, MIA), `Localizaç` |

## Origem

- Prefeitura de Jacareí. **Dados geográficos municipais para download**.
  https://www.jacarei.sp.gov.br/dados-geograficos-municipais-formato-shapefile-para-download/
  (os arquivos são hospedados no MEGA; o GeoPackage de loteamentos tem 412 KB,
  o de escorregamento 200 KB e o de inundação 172 KB).
- IBGE. **Malha Municipal 2022**.
  https://geoftp.ibge.gov.br/organizacao_do_territorio/malhas_territoriais/malhas_municipais/municipio_2022/UFs/SP/SP_Municipios_2022.zip

## Dicionário resumido

### Loteamentos (`Loteamentos_2026.gpkg`)

- `LOTEAMENTO`: nome do loteamento.
- `Regiao`: região municipal (Oeste, Central, Leste, Sul, Norte, Noroeste,
  Sudoeste).
- `CodLoteame`: código municipal do loteamento (6 registros sem código).
- `foraLC49`: indicador municipal com valores `SIM` (2 registros), `SETORES`
  (10 registros) e nulo (205 registros). Os registros `SETORES` são polígonos de
  setores, não loteamentos, e foram excluídos da análise. O campo está associado à
  **LC 49/2003 (Plano Diretor de Ordenamento Territorial)**, revisada pela LC
  126/2025. O nome sugere **exceção/não abrangência pela LC 49** (loteamentos
  excepcionados ou não regulados pelo plano), e não simplesmente localização fora
  do perímetro urbano. O confronto com o **Macrozoneamento 2025** mostra que os
  dois `SIM` estão na **Macrozona de Destinação Urbana (MDU)**; os 10 `SETORES`
  distribuem-se por MDU, MDI, MDR e MIA. O dicionário oficial do campo não foi
  localizado; o significado exato deve ser confirmado com a Prefeitura. A LC
  49/2003 define as **ZEIS 3** como a categoria para loteamentos irregulares e
  clandestinos de baixa renda.

### Macrozoneamento (`Macrozoneamento_2025.gpkg`)

- `Macrozona`: nome da macrozona (Destinação Urbana, Industrial, Rural ou Interesse Ambiental).
- `Sigla`: `MDU`, `MDI`, `MDR`, `MIA`.
- `Localizaç`: identificação da área (ex.: `MDU 7`, `MDR 3`).
- `Área (ha)`, `Perímetro`, `Fator k`: atributos de área e perímetro.
- Usado apenas no confronto com `foraLC49` (seção 5.8); não entra na classificação de prioridade.

### Lotes (`Lotes_2025.gpkg`)

- `Uso`: categoria de uso do lote; `5 Edificado` é a classe usada para contar
  lotes edificados; `1 Nenhum`, `4 Outros`, `3 Agrícola`, `2 Estacionamento` e
  `NÃO ATRIBUÍDO` completam a base.
- `Área do Te`, `Área Total`, `Area`: atributos de área do lote (usar com cautela;
  a área geométrica foi calculada em EPSG:31983).
- `nr_inscric`: inscrição municipal.
- Na atividade, os lotes foram vinculados aos loteamentos pelo **centroide**
  (`sjoin` com `predicate="within"`); 74.975 dos 83.282 lotes recortados ficaram
  dentro de um loteamento e 39.025 são edificados. Lotes fora dos polígonos não
  entram na contagem.

### Risco de escorregamento (`Risco_Escorregamento.gpkg`)

- `risc_clas`: classe de risco `R1 - Muito Baixo e Baixo`, `R2 - Médio`,
  `R3 - Alto`, `R4 - Muito Alto`.
- `vuln_clas`: vulnerabilidade `V1` a `V3`.
- `n_moradia`: número de moradias no setor.
- `nu_morador`: número de moradores no setor.
- `area_m2`: área do setor em m².
- Também traz `declividad`, `estag_ocup`, `cob_superf`, `pedologia`,
  `geomorfo4`, `setor_ris` e outras variáveis de campo.

### Risco de inundação (`Risco_Inundacao.gpkg`)

- `risc_val`: classe de risco `R1 - Risco Baixo`, `R2 - Risco Médio`,
  `R3 - Risco Alto`. **A coluna `risc_clas` contém o código do setor, não a
  classe**; use `risc_val`.
- `vuln_clas`: vulnerabilidade `V1` a `V4`.
- `n_moradias`: número de moradias no setor.
- `pess_risco`: população em risco no setor.
- `area_m2`: área do setor em m².
- Também traz `estag_ocup`, `compo_solo`, `cob_*`, `md_*`, `setor_ris` etc.

## Limitações e cuidados

- Os setores de risco são de **2022**; os loteamentos, de **2026**.
- A base de loteamentos pode não cobrir todas as ocupações irregulares.
- `foraLC49` é um indicador municipal, não uma prova jurídica de irregularidade.
- A população por loteamento é estimada por proporção de área do setor; não é
  um cadastro individual.
- Os 12 polígonos de setores (`foraLC49 = SETORES` ou nome `SETOR NN`) foram
  excluídos para não contaminar as estatísticas de loteamentos.
- 4 geometrias inválidas de loteamentos foram corrigidas com `make_valid`.

## Fontes para expandir a análise

| Tema | Fonte | Link |
|---|---|---|
| Suscetibilidade regional | SGB/CPRM — SP | https://www.sgb.gov.br/sao-paulo-cartas-de-suscetibilidade |
| Ficha de Jacareí | SGB/RIGeo | https://rigeo.sgb.gov.br/handle/doc/19433 |
| Ficha de São José dos Campos | SGB/RIGeo | https://rigeo.sgb.gov.br/handle/doc/15214 |
| Ficha de Taubaté | SGB/RIGeo | https://rigeo.sgb.gov.br/handle/doc/19263 |
| Ficha de Pindamonhangaba | SGB/RIGeo | https://rigeo.sgb.gov.br/handle/doc/19264 |
| Ficha de Guaratinguetá | SGB/RIGeo | https://rigeo.sgb.gov.br/handle/doc/15176 |
| Ficha de Lorena | SGB/RIGeo | https://rigeo.sgb.gov.br/handle/doc/21280 |
| Geoportal de desastres | SGB | https://geoportal.sgb.gov.br/desastres/ |
| PMRR | SGB | https://www.sgb.gov.br/planos-municipais-de-redu%C3%A7%C3%A3o-de-riscos-pmrr- |
| PMRR na bacia do Paraíba | CBH-PS | https://comiteps.sp.gov.br/pmrrs/ |
| Mapeamento de risco SP | Instituto Geológico | https://www.infraestruturameioambiente.sp.gov.br/institutogeologico/2017/01/mapeamento-de-areas-de-risco-de-municipios/ |
| Instrumentos CEDEC | Defesa Civil SP | http://www.defesacivil.sp.gov.br/instrumentos-de-identificacao-de-riscos/ |
| Loteamentos aprovados SJC | GeoSanja | https://geo.sjc.sp.gov.br/ |
| Portal de dados geográficos SJC | Prefeitura de SJC | https://www.sjc.sp.gov.br/carta-de-servicos/transparencia/municipio/dados/portal-de-dados-geograficos/ |
| Planejamento Taubaté | Prefeitura de Taubaté | https://taubate.sp.gov.br/planejamento/ |
| Mapa interativo Guaratinguetá | Prefeitura de Guaratinguetá | https://guaratingueta.sp.gov.br/mapa-interativo-guara/ |
| Regularização fundiária | ITESP | https://www.itesp.sp.gov.br/fitesp/ |
| Visualizador ITESP | ITESP | https://portal.itesp.sp.gov.br/mapa_site/ |
| Programa Cidade Legal | SDUH | https://www.habitacao.sp.gov.br/habitacao/institucional/a-secretaria/cidade_legal |
| Plano Diretor de Jacareí (LC 49/2003) | Prefeitura de Jacareí | https://www.jacarei.sp.gov.br/wp-content/uploads/2021/02/PLANO-DIRETOR-LEI-COMP.-49.pdf |
| Macrozoneamento 2025 (LC 126/2025) | Prefeitura de Jacareí | https://www.jacarei.sp.gov.br/dados-geograficos-municipais-formato-shapefile-para-download/ |
| Revisão do Plano Diretor (LC 126/2025) | Leis.org | https://leis.org/prefeitura/sp/jacarei/lei/lei-complementar/2025/126/lei-complementar-n-126-2025-institui-o-plano-diretor-de-ordenamento-territorial-do-municipio-de-jacarei-elaborado-em-processo-democratico-a-partir-da-revisao-da-lei-complementar-municipal-n-49-de-12-de-dezembro-de-2003-nos-termos-do-estatuto-da-cidade-lei-federal-n-10257-de-10-de-julho-de-2001-e-da-outras |
| Malha municipal SP | IBGE | https://geoftp.ibge.gov.br/organizacao_do_territorio/malhas_territoriais/malhas_municipais/municipio_2022/UFs/SP/SP_Municipios_2022.zip |
| Setores censitários SP | IBGE | https://geoftp.ibge.gov.br/organizacao_do_territorio/malhas_territoriais/malhas_de_setores_censitarios__divisoes_intramunicipais/censo_2022/setores/gpkg/UF/SP/SP_setores_CD2022.gpkg |
| Setores com atributos | IBGE | https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Agregados_por_Setores_Censitarios/malha_com_atributos/setores/gpkg/UF/SP/SP_setores_CD2022.gpkg |
| CNEFE de Jacareí | IBGE | https://ftp.ibge.gov.br/Cadastro_Nacional_de_Enderecos_para_Fins_Estatisticos/Censo_Demografico_2022/Arquivos_CNEFE/GeoJSON/Municipio_20240910/qg_810_endereco_Munic3524402.json.zip |
| Meio físico e ambiental | DataGeo SP | https://datageo.ambiente.sp.gov.br/ |
| Uso e cobertura | MapBiomas | https://mapbiomas.org/ |
| Caso MPSP Jacareí | MPSP | https://www.mpsp.mp.br/w/promotoria-de-justica-instaura-procedimento-para-monitorar-loteamento-irregular-em-jacarei |
| Danos ambientais em Jacareí | MPSP | https://mpsp.mp.br/w/responsaveis-por-loteamento-em-jacarei-que-degradou-area-de-preservacao-deverao-reparar-danos-ambientais |
| Artigo sobre SJC | Revista Risco USP | https://www.revistas.usp.br/risco/article/view/169571 |

## Sugestão de citação

PREFEITURA DE JACAREÍ. **Dados geográficos municipais: loteamentos e riscos
(2022–2026)**. Jacareí, 2026. IBGE. **Malha Municipal 2022**. Rio de Janeiro,
2022. SGB/CPRM. **Carta de suscetibilidade a movimentos gravitacionais de massa
e inundações: Jacareí, SP**. 2017.
