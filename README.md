# Frete Estratégico — Grupo 08

Dashboard do Hackathon Unimar Tech Summit 2026, com a identidade visual da Sisfrete.
Usa **somente** os índices de setembro de 2026 (`quotations-*-2026.09`) e janelas fixas de **7 dias** (cortes a partir de 01/09).

## O que o dashboard mostra

1. **A rede em setembro** — volume por canal, evolução em janelas de 7 dias e top 15 cidades.
2. **Uma loja em detalhe** — cotações, canais, cobertura (cidades em que nenhuma transportadora devolveu opção de frete = venda possivelmente perdida).
3. **Transportadoras: preço, prazo e região** — quem é mais barata/rápida, preço × prazo, vencedora por estado e custo de trocar a opção mais barata pela mais rápida.
4. **O que os dados revelam** — conclusões geradas a partir dos números da tela.

Só aparecem informações úteis para quem opera a loja (nada de contagem de índices/documentos ou nomes de campos técnicos).

## Como executar

```bash
pip install -r requirements.txt
cp .env.example .env      # Windows: copy .env.example .env
# edite o .env com o usuário e a senha do grupo
streamlit run app.py
```

## Organização do código

| Arquivo | Papel |
|---|---|
| `app.py` | Monta a página (seções, seletores, textos dinâmicos) |
| `dados.py` | Cliente da API OpenSearch, consultas e análise de transportadoras |
| `graficos.py` | Gráficos Plotly no estilo da marca |
| `tema.py` | CSS/HTML (cabeçalho, hero, cartões, rodapé) e formatação pt-BR |
| `.streamlit/config.toml` | Tema escuro verde da Sisfrete |

## Decisões técnicas

- **`nf.cliente`, não `nf.clientes`**: o campo correto é `nf.cliente` (ID da loja). O ID também está no nome do índice (`quotations-<id>-2026.09`), então a análise de uma loja consulta só o índice dela — mais rápido e sem misturar clientes.
- **`nf.cotacoes` não é `nested`**: por isso preço, prazo e transportadora **não** são agregados no servidor. Buscamos as cotações mais recentes da loja e cruzamos os campos em código, sempre dentro do mesmo objeto da cotação (`total`, `p_min`/`p_max`, `transportadora`).
- **Opção válida** = `total > 0` (muitos campos vêm zerados). **Prazo** = `p_max` (ou `p_min` se zerado).
- **Janelas de 7 dias**: calculadas em código a partir de um histograma diário em `-03:00`, começando em 01/09. Janela incompleta aparece como "em andamento".
- **Uso responsável da API**: uma consulta agregada por bloco, repetição automática em 429/5xx e cache de 10 minutos.

## Segurança

Não publique o `.env`, não coloque as credenciais no GitHub e não compartilhe a senha fora do grupo. Os dados são reais e só podem ser usados no hackathon.
