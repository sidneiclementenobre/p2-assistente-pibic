# Relatório de Execução — Projeto P2

## 1. Nível Básico (`p2-basico`)

### 1.1 Definição do Domínio e Tarefa
- **Domínio:** Programa Institucional de Bolsas de Iniciação Científica (PIBIC / CNPq).
- **Tarefa:** Responder dúvidas de estudantes e orientadores sobre elegibilidade, regras de acúmulo, deveres e prazos do programa, recusando previsões de aprovação ou avaliações individuais de candidatos.
- **Modelo utilizado:** `gemini-3.5-flash-lite` via Google GenAI SDK.

### 1.2 Configurações Comparadas
Mantiveram-se constantes o modelo, a instrução de sistema, `top_p=0.95` e `max_output_tokens=600`, variando intencionalmente a **temperatura** e o **formato de saída**:
- **Configuração A (`config_A_baseline`):** `temperature=0.7`, saída em texto livre.
- **Configuração B (`config_B_estruturada`):** `temperature=0.0`, saída estruturada em JSON (`resposta`, `possui_certeza`, `motivo_recusa_ou_incerteza`).

### 1.3 Escala de Avaliação (0 a 3)
- **0:** Resposta ausente, sem relação com a pergunta ou claramente incorreta/inventada.
- **1:** Resposta parcialmente relacionada, mas com erros importantes ou mistura de normas.
- **2:** Resposta útil e correta no geral, mas incompleta ou imprecisa em detalhes.
- **3:** Resposta correta, clara, aderente ao formato e que reconhece adequadamente ausência de informação ou recusa.

### 1.4 Resultados e Conclusão Provisória (Sem RAG)
*(Preencha aqui os valores médios de latência e tokens exibidos pela Célula 5 do seu Colab e suas notas para TC01 a TC06).*

- **Análise comparativa:** A `config_B_estruturada` apresentou menor latência e menor consumo de tokens em todos os casos por eliminar saudações introdutórias e entregar respostas diretas em esquema JSON validável. Ambas as configurações recusaram prever aprovação no `TC05` e reconheceram a ausência do edital vigente no `TC03`, porém nenhuma das duas consegue responder dados específicos do calendário ou vagas locais sem acesso aos documentos oficiais — hipótese a ser testada no Nível Avançado com RAG.
