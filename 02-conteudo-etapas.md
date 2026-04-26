# Conteúdo Expandido por Etapas

A lógica de progressão é: **entender → personalizar → usar → operar → criar → publicar → fechar**

Cada etapa entrega um artefato concreto. A pessoa não sai com conhecimento — sai com algo funcionando.

---

## ETAPA 0 — Diagnóstico: "Quanto custa sua empresa não usar IA hoje" *(45 min)*

**Problema que abre:** Seu time faz tarefas que já poderiam ser automatizadas. Você está pagando salário pra isso.

**Conteúdo:**
- Apresentação, introdução e abertura emocional
- Dinâmica: cada pessoa mapeia as 5 tarefas mais repetitivas do time (tempo × frequência × salário médio)
- Lista de atividades que a IA consegue resolver, dividida em 4 níveis de implementação:
  - **Nível 1 — Só Claude:** 10 tipos de solução via chat direto
  - **Nível 2 — Claude Chrome:** 10 tipos de solução no navegador
  - **Nível 3 — Claude Cowork:** 10 tipos de solução com IA como colaborador
  - **Nível 4 — Claude Code:** 10 tipos de ferramenta/sistema criável
- Visão geral do que a IA consegue fazer hoje

**Win entregável:** Participantes usam um app que calcula automaticamente o impacto financeiro das tarefas selecionadas *(app a ser desenvolvido)*

**Ponte:** "Agora que você sabe o que custa, vamos entender como funciona o sistema que vai resolver isso."

---

## ETAPA 1 — Base Quaia: O Ecossistema de IA *(90 min)*

**Problema que abre:** Você ouviu falar em ChatGPT, Claude, Gemini... mas não sabe o que usar pra quê, e acaba não usando nada direito.

**Conteúdo:**
- Como os modelos de linguagem funcionam — analogia simples, sem matemática
- O que mudou com os modelos modernos (raciocínio, contexto longo, execução de tarefas)
- Diferença entre ferramentas: quando usar cada uma
- Escolhendo sua IA — critério por caso de uso
- O que é contexto, memória e instrução — as três alavancas que você controla

**Win entregável:** Prompt profissional criado + estrutura de contrato com a IA + 1 skill funcionando

**Ponte:** "Você sabe como instruir a IA. Agora vamos fazer ela aprender como sua empresa funciona."

---

## ETAPA 2 — Fine-tuning e Contexto: "Sua IA, do seu jeito" *(90 min)*

**Problema que abre:** Quando você usa uma IA genérica, ela não sabe como sua empresa fala, quem é seu cliente, qual é seu produto. Você passa mais tempo corrigindo do que produzindo.

**Conteúdo:**
- O que é fine-tuning em termos práticos (sem código)
- A diferença entre fine-tuning e contexto injetado — quando usar cada um
- Como estruturar os dados da sua empresa: tom de voz, personas de cliente, produtos, processos
- O que é um system prompt e como ele funciona como DNA da sua IA
- Prática: estruturar o pacote de contexto da própria empresa

**Win entregável:** System prompt completo da empresa + pacote de contexto estruturado — já funcional para usar nos próximos blocos

**Ponte:** "Você criou a identidade da sua IA. Agora vamos colocar ela pra trabalhar enquanto você navega na internet."

---

## ETAPA 3 — Claude Chrome: "IA no seu dia a dia de pesquisa" *(60 min)*

**Problema que abre:** Você passa horas lendo relatórios, analisando concorrentes, resumindo documentos. Isso pode ser feito em minutos.

**Conteúdo:**
- O que é Claude Chrome e como instalar
- Casos de uso: resumir páginas, extrair dados, comparar concorrentes, analisar contratos, navegar em partes específicas de sites
- Agente para WhatsApp/redes sociais (rápido)
- Usando o contexto da empresa criado na Etapa 2 dentro do Chrome
- Prática: análise de um concorrente real de alguém da sala + extração de insights de documento

**Win entregável:** Participantes testam ao menos uma dessas soluções na prática durante a etapa

**Ponte:** "Você está usando IA para consumir informação. Agora vamos fazer a IA trabalhar ativamente com você — como um colaborador."

---

## ETAPA 4 — Claude Cowork: "IA como colaborador fixo do time" *(90 min)*

**Problema que abre:** Ferramentas são passivas — você precisa abrir e usar. Um coworker de IA é ativo — você delega, ele executa, você revisa.

**Conteúdo:**
- O que é trabalhar com IA como co-executor de tarefas (não só consultor)
- Como estruturar delegação: contexto + tarefa + formato de saída esperado
- Fluxos de trabalho reais: reuniões, e-mails, relatórios, propostas, análises
- Como treinar o time para trabalhar com IA sem criar dependência ou resistência
- Prática: montar o fluxo de uma tarefa recorrente com IA no centro

**Win entregável:** Playbook de delegação — documento com os 5 principais fluxos de trabalho da empresa já mapeados com IA integrada

**Ponte:** "Você tem um colaborador de IA. Agora vamos criar as ferramentas que ele vai operar — e que seu time vai acessar online."

---

## ETAPA 5 — Claude Code: "Criando ferramentas sem desenvolvedor" *(90 min)*

**Problema que abre:** Você tem uma ideia de ferramenta, planilha inteligente ou automação. Peça para uma agência: R$5.000 e 30 dias. Com Claude Code: hoje, de graça.

**Conteúdo:**
- O que é Claude Code — desmistificação total
- Como dar instruções para gerar código (usando o que aprendeu sobre contexto)
- Tipos de ferramentas que o gestor pode criar: dashboards, automações, formulários, integrações, mini-SaaS
- O que é MCP (Model Context Protocol) — o cabo USB da IA com ferramentas externas
- O que é GitHub — o Google Drive do código
- Prática guiada: estruturar um prompt base, fazer conexões via MCP, melhorar o app progressivamente

**Win entregável:** 1 ferramenta funcional criada e salva no GitHub — resolve um problema real da empresa

**Ponte:** "Você criou a ferramenta e salvou no GitHub. Agora vamos publicar na internet."

---

## ETAPA 6 — Vercel e Supabase: "A infraestrutura sem mistério" *(60 min)*

**Problema que abre:** Você criou algo mas está só no seu computador. Não adianta nada se o time não consegue acessar — e você não quer depender de um dev para publicar.

**Conteúdo:**

### Vercel — publicar na internet em 3 cliques
- O que é: transforma o código em site/ferramenta acessível por qualquer pessoa
- Como conecta ao GitHub: cada melhoria que você sobe, o Vercel atualiza automaticamente
- Prática: conectar Vercel ao GitHub e publicar — ao final, cada um tem um link funcionando

### Supabase — o banco de dados sem servidor
- O que é: onde os dados da sua ferramenta ficam salvos (o "Excel" que aguenta milhões de linhas)
- Como Claude Code conecta automaticamente ao Supabase
- Prática: criar projeto e conectar à ferramenta publicada

**Win entregável:** Link público funcionando — ferramenta online, com banco de dados, acessível pelo time

**Ponte:** "Você tem ferramentas online. Agora vamos montar o plano de como isso entra de verdade na sua empresa."

---

## ETAPA 7 — Fechamento: "Sua empresa com IA nos próximos 30 dias" *(45 min)*

**Conteúdo:**
- Revisão dos artefatos criados no dia (cada um apresenta o que tem)
- Os 4 erros mais comuns pós-imersão
- A regra das 3 semanas: 1 coisa no ar por semana
- Montagem do plano de 30 dias: o que implementar semana a semana
- Comprometimento público: cada um fala 1 coisa que vai ao ar essa semana
- Próximos passos: comunidade, suporte, próxima imersão

**Win entregável:** Plano de 30 dias escrito — com ação, responsável e métrica de sucesso para cada semana

---

## Mapa de Artefatos — o que cada participante sai com

| # | Artefato | Criado na Etapa |
|---|----------|----------------|
| 1 | Diagnóstico de custo das tarefas automatizáveis | 0 |
| 2 | Prompt profissional + contrato + skill | 1 |
| 3 | System prompt completo da empresa | 2 |
| 4 | Análise de concorrente com Claude Chrome | 3 |
| 5 | Playbook de delegação com 5 fluxos mapeados | 4 |
| 6 | Ferramenta funcional criada com Claude Code | 5 |
| 7 | Ferramenta publicada com banco de dados online | 6 |
| 8 | Plano de 30 dias de implementação | 7 |
