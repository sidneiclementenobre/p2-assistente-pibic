# P2 — Assistente Informativo PIBIC/CNPq com RAG

Projeto desenvolvido para avaliar configurações de geração de um LLM (`gemini-3.5-flash-lite`) e o impacto da técnica de Retrieval-Augmented Generation (RAG) na resposta a dúvidas sobre normas, editais e obrigações do Programa Institucional de Bolsas de Iniciação Científica (PIBIC).

## Estrutura do Repositório
- `P2_Assistente_PIBIC_RAG.ipynb`: Notebook principal desenvolvido e executado no Google Colab.
- `resultados/`: Arquivos `.json` e `.csv` contendo os registros de execução, latência, consumo de tokens e respostas obtidas em cada etapa.
- `RELATORIO_EXECUCAO.md`: Documentação técnica completa, análise comparativa incremental (Básico, Intermediário e Avançado) e recomendação final.

## Como Reproduzir
1. Abra o arquivo `P2_Assistente_PIBIC_RAG.ipynb` no Google Colab.
2. No painel lateral esquerdo do Colab, acesse **Secrets (ícone de chave)** e adicione uma variável chamada `GEMINI_API_KEY` com a sua chave da API do Google AI Studio.
3. Ative o acesso do notebook ao segredo e execute as células sequencialmente.

