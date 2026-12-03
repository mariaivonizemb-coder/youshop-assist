# YouShop Assist

Assistente de IA para creators, desenvolvido com **n8n**, **Google Sheets** e **Google Gemini**.

O projeto consulta indicadores de uma creator, responde dúvidas com recomendações práticas e registra cada atendimento em uma planilha.

## O que faz

- Recebe a mensagem da creator pelo chat do n8n.
- Extrai o ID da creator e a dúvida enviada.
- Consulta os indicadores cadastrados no Google Sheets.
- Usa o Google Gemini (modelo `gemini-3.1-flash-lite`) para analisar o cenário e elaborar uma resposta.
- Classifica o atendimento em uma categoria: `Desempenho`, `Estratégia`, `Financeiro` ou `Suporte`.
- Gera um identificador sequencial para o atendimento.
- Registra pergunta, resposta, categoria, status e data na aba de atendimentos.
- Retorna a resposta no chat.

## Tecnologias

- **n8n** — orquestração e automação do fluxo.
- **Google Gemini** — geração de respostas e análise contextual.
- **Google Sheets** — consulta dos indicadores e registro dos atendimentos.
- **JavaScript** — tratamento da mensagem e geração do ID sequencial.

## Arquitetura resumida

1. **Chat Trigger** recebe a mensagem.
2. **Edit Fields** separa o ID da creator e a dúvida. O formato esperado é `C004 | sua pergunta`.
3. **Google Sheets** consulta a aba `creators` usando o ID.
4. **AI Agent + Google Gemini** interpreta a pergunta com base nos indicadores e nas regras do prompt.
5. **Google Sheets + Code** obtêm os atendimentos existentes e calculam o próximo ID.
6. **Merge** reúne a resposta gerada e o novo identificador.
7. **Append row** grava o atendimento na aba `atendimentos`.
8. **Chat** envia a resposta à creator.

## Estrutura esperada da planilha

Crie uma planilha com duas abas:

### `creators`

Colunas esperadas:
- `ID`
- `Creator`
- `Cliques`
- `Vendas`
- `Comissão`
- `Taxa de Conversão`

A taxa de conversão deve estar armazenada como proporção decimal (por exemplo, `0.0033` para aproximadamente `0,33%`).

### `atendimentos`

Colunas esperadas:
- `ID atendimento`
- `ID creator`
- `Dúvida`
- `Categoria`
- `Status`
- `Resposta da IA`
- `Data do atendimento`

## Como importar e configurar

1. No n8n, escolha **Import from File** e selecione `workflow/YouShop-Assist.json`.
2. Abra os nós do Google Sheets e selecione sua própria credencial Google.
3. Em cada nó Google Sheets, substitua `REPLACE_WITH_YOUR_GOOGLE_SHEET_ID` pelo ID da sua planilha e selecione a aba correspondente.
4. Conecte sua credencial do Google Gemini no nó **Google Gemini Chat Model**.
5. Confira os nomes das abas e colunas conforme a estrutura acima.
6. Execute testes com IDs existentes na sua planilha antes de ativar o workflow.

## Formato de mensagem

O chat espera o ID da creator seguido de `|` e da pergunta.

Exemplo:

`C004 | Como posso melhorar minha taxa de conversão?`

## Cuidados e limitações

- Este repositório contém um **template de workflow**. Credenciais e identificadores privados da instância original foram removidos.
- É necessário configurar suas próprias credenciais e planilha para executar o fluxo.
- As recomendações dependem dos dados disponíveis na planilha; dados de demonstração não representam resultados reais de uma operação comercial.
- O assistente não altera pagamentos, comissões ou dados financeiros.
- Questões financeiras, fraudes e situações sensíveis devem ser direcionadas ao atendimento humano.
- O modelo pode gerar respostas imprecisas; valide as informações antes de usar em produção.
- O workflow foi exportado do n8n e sanitizado para publicação. Revise as configurações após importar.

## Autoria

Projeto desenvolvido por **Maria Ivonize** como projeto de portfólio, com foco em automação de processos, integração de ferramentas, IA generativa e tratamento de dados.
