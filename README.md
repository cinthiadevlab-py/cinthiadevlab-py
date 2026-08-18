<div align="center">

# Cinthia Morales
### Biomedicina | Bioinformática | Genética | R & Python | IA
Graduanda em Biomedicina · foco em Genética · apaixonada por código

![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![RStudio](https://img.shields.io/badge/RStudio-75AADB?style=flat-square&logo=rstudioide&logoColor=white)
![tidyverse](https://img.shields.io/badge/tidyverse-1A162D?style=flat-square&logo=tidyverse&logoColor=white)

</div>

---

## Apresentação

Sou graduanda em Biomedicina e venho direcionando minha formação para a **Genética** e a **Bioinformática** — a área onde a biologia encontra os dados na saúde. Me apaixonei por programação nesse caminho e hoje desenvolvo meu primeiro projeto em **R**, buscando direcionar dados genômicos para a interpretação clínica. Meu objetivo é seguir desenvolvendo novos projetos na área e ampliar meu domínio de **Python**.

De forma autoral e autodidata, desenvolvo um projeto de bioinformática clínica voltado à interpretação de variantes germinativas do gene *MLH1*, relacionado à Síndrome de Lynch, guiado pelas diretrizes ACMG/AMP (Richards et al., 2015) e pelos critérios do painel ClinGen/InSiGHT MMR — sempre com reprodutibilidade e rastreabilidade como princípios.

## Áreas de Interesse

- Síndrome de Lynch e sistema *mismatch repair* (MMR)
- Interpretação de variantes genéticas e classificação segundo ACMG/AMP
- Bioinformática clínica e translacional
- Genética e genômica clínica
- Análise de dados biológicos
- Inteligência Artificial aplicada à saúde, como apoio à análise e à documentação

## Competências em Desenvolvimento

**Linguagens**
- R — linguagem principal do projeto
- Python — em desenvolvimento

**Ferramentas**
- Git · GitHub · RStudio · VS Code

**Bibliotecas (R)**
- tidyverse · ggplot2

**Bioinformática**
- Análise de variantes genéticas e classificação ACMG/AMP
- Análise exploratória, visualização científica e pesquisa reproduzível

**Dados e diretrizes de referência**
- Dados: ClinVar · gnomAD
- Diretrizes: ACMG/AMP (Richards et al., 2015) · painel ClinGen/InSiGHT MMR

## Rigor Técnico e Governança de Dados

A confiabilidade do pipeline é tratada como requisito, não como detalhe. Para prevenir o **erro silencioso** — um dos riscos mais críticos em bioinformática —, o projeto adota:

- **Asserções de integridade (`stopifnot`)**, que interrompem a execução caso qualquer premissa dos dados seja violada, funcionando como *vacinas* contra corrupção silenciosa.
- **Provas de regressão byte a byte (MD5)**, que verificam se os dados processados permanecem fiéis aos arquivos originais, assegurando reprodutibilidade entre execuções.

Os insumos originais são mantidos imutáveis; toda transformação gera artefatos derivados versionados e conferidos.

## Projeto em Destaque

**[lynch-mlh1](https://github.com/cinthiadevlab-py/lynch-mlh1)**
*Pipeline reproduzível em R para interpretação de variantes germinativas do gene MLH1 segundo as diretrizes ACMG/AMP.*

O projeto está estruturado em **7 fases**. Atualmente encontra-se na **Fase 5**.

| Fase | Etapa | Situação |
|:---:|:---|:---|
| 1 | Aquisição e curadoria dos dados (ClinVar, gnomAD) | Concluída |
| 2 | Processamento e harmonização (controle de qualidade) | Concluída |
| 3 | Triagem por frequência populacional | Concluída |
| 4 | Anotação de consequência molecular | Concluída |
| 5 | **Classificação clínica e orquestração (ACMG/AMP)** | **Em andamento** |
| 6 | Validação e relatório científico reprodutível | Planejada |
| 7 | Documentação e comunicação científica | Planejada |

**Fase 5 — em detalhe**

Sub-etapas de preparação já concluídas: triagem de frequência, anotação funcional e preparação do critério PVS1 (validação das fases de leitura dos 19 éxons, separando *in-frame* de *out-of-frame*). Em andamento: o motor de classificação segundo os critérios ACMG/AMP.

**Ferramentas in silico — fidelidade às fontes.** Para predição de efeito, o projeto adota os preditores recomendados pelo VCEP InSiGHT/ClinGen para os genes MMR: **HCI-PRIORS** (probabilidade a priori combinada MAPP + PolyPhen-2) para variantes *missense* e **SpliceAI** (*masked score*) para *splicing*. Preditores genéricos como o AlphaMissense foram deliberadamente descartados por não integrarem as especificações gene-específicas do painel.

**Regra gene-específica de PTC.** O estudo das especificações do MLH1 (CSpec InSiGHT/ClinGen) evidenciou que o critério PVS1 para variantes truncantes segue um limite por coordenada de proteína (**códon ≤ 753**), e não a regra genérica dos ~50 nucleotídeos (NMD) — essa aplicável a outros contextos, como o PMS2. Essa distinção evita um erro comum de classificação e reflete a análise dos apêndices técnicos da especificação.

## Formação

Bacharelado em Biomedicina — conclusão prevista para julho de 2027.

## Referências

RICHARDS, S. et al. Standards and guidelines for the interpretation of sequence variants: a joint consensus recommendation of the American College of Medical Genetics and Genomics and the Association for Molecular Pathology. **Genetics in Medicine**, v. 17, n. 5, p. 405-424, 2015. DOI: 10.1038/gim.2015.30.

CLINGEN INSIGHT HEREDITARY COLORECTAL CANCER/POLYPOSIS VCEP. *Especificações de critérios ACMG/AMP para o gene MLH1* (CSpec, GN115). Criteria Specification Registry, Clinical Genome Resource (ClinGen). Disponível em: https://cspec.genome.network/cspec/ui/svi/doc/GN115.

## Contato

- E-mail: cinthia.devlab@gmail.com
- LinkedIn: https://www.linkedin.com/in/cinthia-morales-bioinfo
- GitHub: https://github.com/cinthiadevlab-py
- Localização: Brasil