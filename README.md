# 🚚 Sisfrete — Cliente OpenSearch + Interface Streamlit

Aplicação Python que consome a API OpenSearch da Sisfrete, expondo funcionalidades de análise de dados de frete através de um cliente encapsulado e uma interface web interativa.

**Projeto:** Grupo 08 | **Hackathon:** Unimar Tech Summit 2026 | **Linguagem:** Python

---

## Status e demonstração

Projeto desenvolvido em equipe no hackathon Unimar Tech Summit 2026 (1º lugar). O cliente Python e a interface Streamlit são separados do [frontend web](https://github.com/jaojogadez/sisfrete-frontend), que utiliza dados simulados. A integração entre ambos não foi concluída. O acesso aos dados reais depende de autorização e credenciais válidas.

## 📋 O que é

Um **backend/cliente** que:

1. ✅ Autentica e se conecta à API OpenSearch da Sisfrete
2. ✅ Executa queries otimizadas sobre índices de cotações de frete
3. ✅ Processa e enriquece dados em Python
4. ✅ Expõe funcionalidades através de módulos reutilizáveis
5. ✅ Inclui interface web (Streamlit) para visualização

Ideal para:
- Integração com outras aplicações
- Análise de dados de frete em Python
- Prototipar análises sobre dados da Sisfrete
- Consumir a API com tratamento de erros e cache

---

## 🏗️ Arquitetura

```
┌─────────────────────────────┐
│   API OpenSearch Sisfrete   │
│ (quotations-*-2026.09)      │
└──────────┬──────────────────┘
           │
           │ HTTP (auth básica)
           ▼
┌─────────────────────────────┐
│    dados.py                 │  ← Cliente HTTP + queries
│  - ErroAPI, retry 429/5xx   │  ← Agregações OpenSearch
│  - Cache 10 min             │  ← Processamento em Python
│  - Funções de análise       │
└──────────┬──────────────────┘
           │
      ┌────┴────┐
      ▼         ▼
┌──────────┐  ┌─────────────────┐
│graficos  │  │  app.py         │
│(Plotly)  │  │  (Streamlit)    │
└──────────┘  └─────────────────┘
```

---

## 🚀 Início Rápido

### Pré-requisitos
- Python 3.8+
- Credenciais da API OpenSearch Sisfrete

### Instalação

```bash
# Clone o repositório
git clone https://github.com/jaojogadez/sisfrete-backend.git
cd sisfrete-backend

# Ambiente virtual (recomendado)
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Dependências
pip install -r requirements.txt

# Configuração
# Crie um arquivo .env na raiz e configure as variáveis descritas abaixo.
```

### Uso como Cliente

```python
import dados

# Listar lojas disponíveis
lojas = dados.listar_lojas()
print(lojas)

# Resumo do mercado
resumo = dados.resumo_mercado()
print(f"Total de cotações: {resumo['total']}")
print(f"Canais: {resumo['canais']}")

# Análise de uma loja específica
cliente_id = "12345"
cotacoes = dados.cotacoes_atuais(cliente_id)
transportadoras = dados.analisar_transportadoras(cliente_id)
print(transportadoras)
```

### Uso da Interface Web

```bash
streamlit run app.py
# Acesse em http://localhost:8501
```

---

## 📁 Estrutura

```
sisfrete/
├── dados.py                 # Cliente HTTP + lógica de dados
├── app.py                   # Interface Streamlit (opcional)
├── graficos.py              # Visualizações Plotly
├── tema.py                  # Estilos e formatação
├── .streamlit/config.toml   # Config Streamlit
├── requirements.txt         # Dependências
└── README.md               # Este arquivo
```

### Módulos Principais

#### **dados.py** — Cliente da API
Responsabilidades:
- Autenticação e conexão HTTP
- Retry automático em 429/5xx
- Cache de 10 minutos
- Queries otimizadas (agregações no servidor)
- Funções de análise: lojas, cotações, transportadoras, cobertura geográfica

**Classes:**
- `ErroAPI` — Exceção customizada com código de status

**Funções principais:**
- `credenciais_ok()` — Valida .env
- `listar_lojas()` — Índices de setembro
- `resumo_mercado()` — Agregações gerais
- `cotacoes_atuais(cliente_id)` → DataFrame
- `analisar_transportadoras(cliente_id)` → Análise ranking/preço/prazo
- `cobertura_geografica(cliente_id)` → Cidades com/sem opções

#### **app.py** — Interface Streamlit (Demo)
Orquestra a exibição dos dados usando componentes de dados.py.

#### **graficos.py** — Visualizações
Gráficos Plotly com identidade visual Sisfrete.

#### **tema.py** — Estilização
- Injeção de CSS
- Templates HTML
- Formatadores de número (BRL, compacto, pct)

---

## 🔌 API OpenSearch

### Índices
- Pattern: `quotations-{cliente_id}-2026.09`
- Contém: documentos de cotação com transportadora, preço, prazo
- Período: 01 a 30 de setembro de 2026 (UTC-03:00)

### Estrutura de Dados (nf.*)
```json
{
  "@timestamp": "2026-09-15T10:30:00Z",
  "nf.cliente": "12345",           // ID da loja
  "nf.cotacoes": [                 // Array (NÃO-nested)
    {
      "transportadora": "Sedex",
      "total": 45.90,               // Custo do frete
      "p_min": 3,                   // Prazo mín (dias)
      "p_max": 5,                   // Prazo máx (dias)
      "cidades": 2845               // Cobertura
    }
  ]
}
```

### Regras de Negócio
- **Opção válida:** `total > 0` (muitos campos zerados)
- **Prazo:** usar `p_max` (ou `p_min` se zerado)
- **Índice por loja:** cada loja consulta apenas seu próprio índice

---

## ⚙️ Funcionalidades de Dados

### Resumo do Mercado
```python
mercado = dados.resumo_mercado()
# {
#   'total': 1_245_000,
#   'canais': DataFrame com volume por canal,
#   'janelas': DataFrame com evolução semanal
# }
```

### Cotações por Loja
```python
df = dados.cotacoes_atuais("12345")
# DataFrame com todas as cotações da loja
# Colunas: transportadora, total, p_min, p_max, timestamp, ...
```

### Análise de Transportadoras
```python
análise = dados.analisar_transportadoras("12345")
# {
#   'ranking': DataFrame ordenado por preço,
#   'by_state': vencedora por estado,
#   'price_vs_time': correlação preço×prazo
# }
```

### Cobertura Geográfica
```python
cobertura = dados.cobertura_geografica("12345")
# {
#   'com_opcoes': lista de cidades com cotação,
#   'sem_opcoes': lista de cidades vazias (vendas perdidas)
# }
```

---

## 🔐 Autenticação & Segurança

### Configuração de Credenciais
Arquivo `.env` (nunca commite no Git):
```
SISFRETE_USUARIO=seu_usuario
SISFRETE_SENHA=sua_senha
```

### Tratamento de Erros HTTP
A classe `ErroAPI` encapsula respostas com status:
- `401` — Credenciais inválidas
- `403` — Acesso negado
- `404` — Índice não encontrado
- `429` — Rate limit (retry automático)
- `5xx` — Servidor fora (retry automático)

---

## 📊 Otimizações

### Performance
- **Agregações no servidor:** somas, contagens, top-N feitas pelo OpenSearch
- **Cache em memória:** 10 minutos para queries repetidas
- **Retry automático:** 429 e 5xx com backoff exponencial
- **Campos .keyword:** fallback automático se houver erro no mapping

### Processamento em Código
Apenas quando necessário correlacionar campos dentro de `nf.cotacoes` (array não-nested):
- Rank de transportadoras por preço/prazo
- Correlação preço × prazo
- Cidades com/sem opções

---

## 📦 Dependências

```
streamlit>=1.40      # Interface web
requests             # HTTP client
pandas               # DataFrames
plotly               # Gráficos interativos
python-dotenv        # Variáveis de ambiente
```

---

## 🧪 Exemplos de Uso

### Script de Análise Simples
```python
#!/usr/bin/env python
"""Exportar dados de uma loja como CSV."""

import sys
import dados

if not dados.credenciais_ok():
    print("Credenciais não configuradas!")
    sys.exit(1)

# Listar lojas
lojas = dados.listar_lojas()
print(f"Lojas disponíveis: {lojas.shape[0]}")

# Pegar primeira loja
cliente_id = lojas.iloc[0]['id']

# Exportar cotações
df = dados.cotacoes_atuais(cliente_id)
df.to_csv(f'cotacoes_{cliente_id}.csv', index=False)
print(f"Exportado: {df.shape[0]} linhas")
```

### Integração com FastAPI
```python
from fastapi import FastAPI
import dados

app = FastAPI()

@app.get("/api/lojas")
def get_lojas():
    return dados.listar_lojas().to_dict(orient='records')

@app.get("/api/lojas/{cliente_id}/cotacoes")
def get_cotacoes(cliente_id: str):
    return dados.cotacoes_atuais(cliente_id).to_dict(orient='records')
```

---

## 🐛 Troubleshooting

| Erro | Solução |
|------|---------|
| `ErroAPI: Credenciais não configuradas` | Crie `.env` com SISFRETE_USUARIO e SISFRETE_SENHA |
| `ErroAPI: 401 - Usuário ou senha incorretos` | Verifique credenciais no .env |
| `ErroAPI: 429 - A API está sob carga` | Aguarde; retry automático ativará em 2-4 segundos |
| `ErroAPI: 404 - Índice não encontrado` | Verifique se existem dados de setembro/2026 |
| `Sem dados ao rodar app.py` | Cheque logs de credenciais; execute `dados.listar_lojas()` diretamente |

---

## 📚 Referências

- [Opensearch Python Client](https://opensearch-project.github.io/opensearch-py/)
- [Requests Library](https://requests.readthedocs.io/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Streamlit Docs](https://docs.streamlit.io/)

---

## 🤝 Como Contribuir

1. **Novas queries:** Adicione funções em `dados.py`
2. **Novos gráficos:** Estenda `graficos.py` com Plotly
3. **Melhorias na interface:** Edite `app.py` e `tema.py`
4. **Bugs:** Abra uma issue com detalhes

---

## 📝 Notas do Hackathon

- Projeto desenvolvido para **Hackathon Unimar Tech Summit 2026**
- Dados **reais** e **restritos** ao contexto do hackathon
- Índices: apenas `quotations-*-2026.09` (setembro)
- Janelas de tempo: **sempre 7 dias** em cortes fixos
- Não publique credenciais em repositórios públicos

---

**Desenvolvido com ❤️ em Python | Streamlit | OpenSearch**
