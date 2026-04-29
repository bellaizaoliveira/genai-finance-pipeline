# 🤖 GenAI Finance Pipeline — Análise Inteligente de Documentos Financeiros

![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-1.5%20Flash-4285F4?logo=google&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)
![Domain](https://img.shields.io/badge/Domain-Finance%20%7C%20GenAI-ff2d78)

> Pipeline de IA Generativa end-to-end que processa documentos financeiros em 4 etapas encadeadas: **Extração → Sumarização → Classificação → Geração** — do texto bruto ao relatório executivo em segundos.

---

## 📋 Sumário

- [O Problema de Negócio](#-o-problema-de-negócio)
- [Arquitetura do Pipeline](#-arquitetura-do-pipeline)
- [Dataset](#-dataset)
- [As 4 Etapas](#-as-4-etapas)
- [Resultados](#-resultados)
- [Como Executar](#-como-executar)
- [Estrutura](#-estrutura-do-repositório)

---

## 💡 O Problema de Negócio

Analistas financeiros processam dezenas de documentos por dia: atas do Copom, releases de resultados, relatórios de risco, notas macroeconômicas. Cada documento requer leitura, extração de dados-chave, classificação e síntese.

| Processo Manual | Com Pipeline GenAI |
|---|---|
| ~3 horas para 5 documentos | ~20 segundos |
| Variação entre analistas | Output padronizado |
| Difícil de escalar | Processa N documentos |
| Sem rastreabilidade | Cada etapa auditável |

> **Ganho estimado de produtividade: ~540x**

---

## 🏗️ Arquitetura do Pipeline

```
INPUT                    PIPELINE                           OUTPUT
──────────────────────────────────────────────────────────────────────
                  ┌──────────────────────────────────┐
Documento    ──►  │  ETAPA 1: EXTRAÇÃO               │  ──►  JSON
Financeiro        │  Entidades, indicadores, datas    │       estruturado
(texto bruto)     └──────────────┬───────────────────┘
                                 │
                  ┌──────────────▼───────────────────┐
                  │  ETAPA 2: SUMARIZAÇÃO            │  ──►  Resumo
                  │  5 pontos-chave executivos        │       Markdown
                  └──────────────┬───────────────────┘
                                 │
                  ┌──────────────▼───────────────────┐
                  │  ETAPA 3: CLASSIFICAÇÃO          │  ──►  Labels
                  │  Categoria + Risco + Urgência     │       + Scores
                  └──────────────┬───────────────────┘
                                 │
                  ┌──────────────▼───────────────────┐
Relatório    ◄──  │  ETAPA 4: GERAÇÃO               │
Executivo         │  Consolidação + Recomendações    │
                  └──────────────────────────────────┘
```

### Por que Pipeline em Etapas?

```python
# ❌ Abordagem ingênua — difícil de debugar, outputs inconsistentes
resultado = gemini("Extraia, resuma, classifique e gere relatório de: " + texto)

# ✅ Pipeline modular — padrão de produção
entidades = extrair(texto)           # temperatura 0.0, JSON validado
resumo    = sumarizar(texto)         # temperatura 0.3, Markdown estruturado  
labels    = classificar(resumo)      # temperatura 0.1, schema fixo
relatorio = gerar(entidades, resumo, labels)  # temperatura 0.4, tom executivo
```

Cada etapa tem **responsabilidade única**, pode ser **testada isoladamente** e **substituída** sem afetar o restante.

---

## 📊 Dataset

5 documentos financeiros reais do mercado brasileiro:

| ID | Tipo | Fonte | Data |
|---|---|---|---|
| doc_001 | Ata do Copom | Banco Central do Brasil | Nov/2024 |
| doc_002 | Resultado Corporativo | Itaú Unibanco RI | Nov/2024 |
| doc_003 | Análise Macroeconômica | Depto. de Pesquisa Econômica | Out/2024 |
| doc_004 | Nota de Risco | Área de Gestão de Riscos | Out/2024 |
| doc_005 | Relatório Setorial | ABFintechs | Out/2024 |

---

## 🔬 As 4 Etapas

### Etapa 1 — Extração (Structured Output)
- **Técnica:** JSON schema explícito com temperatura 0.0
- **Output:** indicadores numéricos, entidades, temas, horizonte temporal
- **Resultado:** 38 indicadores extraídos em 5 documentos

### Etapa 2 — Sumarização (Role Prompting)
- **Técnica:** persona de analista sênior + estrutura em 5 pontos
- **Output:** resumo executivo em Markdown com frase-síntese e alerta de risco
- **Temperatura:** 0.3 (fluência sem sacrificar precisão)

### Etapa 3 — Classificação (Multi-Label)
- **Técnica:** schema de classificação multi-label com scores
- **Output:** categoria + sentimento + nível de risco + urgência + público-alvo
- **Labels:** POL_MON, CORP_RES, MACRO_BR, MACRO_INT, FINTECH, RISCO

### Etapa 4 — Geração (Consolidação)
- **Técnica:** Chain of Thought com contexto completo das etapas anteriores
- **Output:** relatório executivo com matriz de priorização e outlook
- **Tom:** executivo, acionável, priorizado por risco

---

## 📈 Resultados

| Etapa | Documentos | Output | Tempo (API real) |
|---|---|---|---|
| Extração | 5 | 38 indicadores em JSON | ~4s |
| Sumarização | 5 | 5 resumos executivos | ~6s |
| Classificação | 5 | Labels + scores | ~3s |
| Geração | 1 consolidado | Relatório final | ~7s |
| **Total** | **5** | **Relatório completo** | **~20s** |

**Equivalente manual:** ~3 horas → **Ganho: ~540x**

---

## 🚀 Como Executar

### 1. Instale as dependências
```bash
pip install -r requirements.txt
```

### 2. Configure a API Key (opcional — o notebook roda em modo simulado sem ela)
```bash
export GEMINI_API_KEY="sua_chave_aqui"
# Obtenha gratuitamente em: aistudio.google.com
```

### 3. Execute o notebook
```bash
jupyter notebook notebooks/genai_pipeline_financeiro.ipynb
```

> **Sem API Key:** o notebook executa em modo simulado com outputs pré-computados — ideal para explorar a arquitetura sem custo.

---

## 📁 Estrutura do Repositório

```
genai-finance-pipeline/
│
├── data/
│   └── documentos_financeiros.json    # 5 documentos financeiros reais
│
├── notebooks/
│   └── genai_pipeline_financeiro.ipynb  # Pipeline completo com outputs simulados
│
├── images/
│   ├── 01_classificacao_dashboard.png
│   └── 02_pipeline_metrics.png
│
├── requirements.txt
└── README.md
```

---

## 🛠 Tecnologias

| Tecnologia | Uso |
|---|---|
| **Google Gemini 1.5 Flash** | LLM para todas as etapas |
| **google-generativeai** | SDK oficial |
| **Python 3.9+** | Linguagem principal |
| **Pandas** | Estruturação dos resultados |
| **Matplotlib** | Dashboards de visualização |
| **Jupyter Notebook** | Ambiente interativo |

---

## ⚡ Aplicações em Produção

- **Monitoramento de mercado:** processar centenas de notícias/dia automaticamente
- **Due diligence:** analisar documentos em processos de M&A
- **Compliance:** classificar comunicados regulatórios por urgência
- **Gestão de risco:** consolidar alertas de múltiplas fontes

---

## 👩‍💻 Autora

**Izabella da Silva Oliveira**  
Cientista de Dados | IA Generativa & Machine Learning

[![LinkedIn](https://img.shields.io/badge/LinkedIn-bellaiza-blue?logo=linkedin)](https://linkedin.com/in/bellaiza)
[![GitHub](https://img.shields.io/badge/GitHub-bellaizaoliveira-black?logo=github)](https://github.com/bellaizaoliveira)

---
*Projeto desenvolvido com fins educacionais e de portfólio.*
