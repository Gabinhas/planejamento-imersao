# Conteúdo Expandido por Etapas

A lógica de progressão é: **entender → personalizar → ver funcionando → apresentar → criar → publicar → fechar**

---

# DIA 1 — I.A para Negócios

---

## ABERTURA *(~20 min)*

**Abertura:** Três perguntas provocativas em sequência para criar o estado certo — tensão, reconhecimento, abertura.
- "Você sente que pode extrair mais da I.A?"
- "Você acha que aprender tudo que precisaria demoraria muito?"
- "Você acredita que existem lacunas no que sabe sobre I.A?"

**Compromisso do facilitador:** preencher todas as lacunas, entregar as ferramentas certas e o mapa claro de como I.A vai alavancar o negócio.

**Apresentação + currículo completo do dia.**

---

## BLOCO 1 — O que é I.A e Quais Existem *(~40 min)*

**O que cobre:**
- O que é I.A — definição simples e acionável
- O que você precisa saber para extrair resultado (sem precisar entender por dentro)
- Visão geral do ecossistema: texto, imagem, áudio, vídeo, agentes
- ChatGPT, Claude, Gemini, Perplexity — o que é cada um e quando usar
- I.A de imagens: Midjourney, DALL-E, Sora, Leonardo
- Outras ferramentas que valem atenção (ElevenLabs, HeyGen, Runway, Whisper)
- Escolhendo a I.A certa: critério prático por caso de uso

**Win:** clareza total sobre o ecossistema — cada participante sabe qual ferramenta usar para cada situação.

---

## BLOCO 2 — Comunicando com I.A *(~50 min)*

**O que cobre:**
- O que é um prompt e por que qualidade do input define qualidade do output
- A estrutura do prompt perfeito: Contexto + Instrução + Formato + Restrições
- Exemplos lado a lado: prompt fraco vs prompt forte
- Os 10 mandamentos do prompt
- Adições extras ao contexto: o que potencializa qualquer resposta
- Janela de contexto: o que é, por que importa e como contornar

**Prática:** cada participante constrói o prompt perfeito para uma tarefa recorrente da própria empresa.

**Win:** prompt profissional criado e testado ao vivo.

---

## BLOCO 3 — Contratos e Utilização Avançada *(~35 min)*

**O que cobre:**
- O que é um contrato com I.A e como ele difere de um prompt
- Anatomia de um bom contrato (5 partes)
- Skills (Claude): tarefas padronizadas que a I.A executa sempre da mesma forma
- Gems (Gemini): versões customizadas do Gemini com personalidade e contexto fixos
- GPTs (ChatGPT): versões customizadas publicáveis e compartilháveis com o time
- Quando usar cada um dependendo do ecossistema escolhido

**Win:** estrutura de contrato criada + 1 skill, Gem ou GPT configurado.

---

## BLOCO 4 — Fine-tuning e Contexto *(~60 min)*

**O que cobre:**
- Fine-tuning vs contexto injetado — diferença prática e quando usar cada um
- O que é um system prompt — o DNA da I.A da empresa
- Leia na internet: como dar uma URL para a I.A ler e aprender a partir do conteúdo
- Tom de voz: como configurar e por que é a variável mais impactante
- Contexto: o que incluir para melhores resultados
- Documentos a inserir: manuais, processos, scripts, FAQs
- Anatomia completa de um system prompt (6 seções)

**Prática:** cada participante monta o system prompt da própria empresa ao vivo.

**Win:** system prompt completo da empresa — funcional, testado, pronto para usar nos próximos blocos.

---

## BLOCO 5 — Criando Apresentações com I.A *(~60 min)*

**O que cobre:**
- Gamma: gerador de apresentações com design automático — demo ao vivo
- GPT com saída em PPTX: gerar arquivo PowerPoint real via Code Interpreter
- NotebookLM: transformar documentos em materiais interativos e podcast automático — demo ao vivo
- Via HTML: apresentações interativas geradas com código
- Avançado com Skills: criar uma skill que gera apresentações no padrão da empresa

**Prática:** cada participante cria uma apresentação real (proposta, relatório ou treinamento) usando Gamma com o system prompt da empresa.

**Win:** apresentação profissional criada em menos de 10 minutos.

---

## BLOCO 6 — Agentes de I.A *(~60 min)*

**O que cobre:**
- O que são agentes: I.A que age, não só responde
- Dois tipos: agentes navegadores e agentes de computador
- **Agentes navegadores:** Atlas, Claude no Chrome, Comet
- **Agentes de computador:** Manus, Lovable, AIStudio, Claude Code, Codex
- Comparativo: quando usar cada um

**Resultado esperado:** os participantes entendem o que cada ferramenta faz e onde se encaixa no dia a dia. Claude Code é apresentado aqui como visão geral — o aprofundamento e a prática são no Dia 2.

**Encerramento do Dia 1:** "Você parou de ver I.A como uma ferramenta de resposta. Amanhã você usa ela para construir."

---

# DIA 2 — Criação e Publicação

---

## ETAPA 6 — Claude Code: "Criando ferramentas sem desenvolvedor" *(120 min)*

**Problema que abre:** Você tem uma ideia de ferramenta, planilha inteligente ou automação. Peça para uma agência: R$5.000 e 30 dias. Com Claude Code: hoje, de graça.

**Conteúdo:**
- O que é Claude Code — desmistificação total
- Você não precisa saber programar — só descrever
- O que você pode criar: dashboards, sistemas de proposta, automações, formulários, integrações, mini-SaaS
- O que é MCP (Model Context Protocol) — o cabo USB da IA com ferramentas externas
- Exemplos práticos de MCP: Notion, Google Sheets, Supabase
- Como instalar e ativar um MCP
- O que é GitHub — o Google Drive do código
- O fluxo completo: Claude Code → GitHub → Vercel
- O prompt base para criar qualquer ferramenta
- A mentalidade de iteração: versão 1 funciona, versão 2 tem design, versão 3 tem banco
- Como o Claude Code lê documentação e se integra a qualquer ferramenta
- Prática guiada: cada um cria uma ferramenta real para um problema mapeado no Dia 1

**Win entregável:** 1 ferramenta funcional criada e salva no GitHub — resolve um problema real da empresa

**Ponte:** "Você criou a ferramenta. Agora vamos publicar na internet para que qualquer pessoa do time acesse."

---

## ETAPA 7 — Vercel e Supabase: "A infraestrutura sem mistério" *(60 min)*

**Problema que abre:** Você criou algo mas está só no seu computador. Não adianta se o time não consegue acessar.

**Conteúdo:**

### Vercel — publicar na internet em 3 cliques
- O que é: transforma código em site/ferramenta acessível por qualquer pessoa
- Como conecta ao GitHub: cada melhoria sobe automaticamente
- Prática: conectar Vercel ao GitHub e publicar — cada um tem uma URL funcionando

### Supabase — o banco de dados sem servidor
- O que é: onde os dados da sua ferramenta ficam salvos
- Analogia: "A planilha da sua ferramenta — mas que aguenta milhões de linhas e fica online"
- Como Claude Code conecta automaticamente ao Supabase
- Prática: criar projeto e conectar à ferramenta publicada

**Win entregável:** Link público funcionando — ferramenta online, com banco de dados, acessível pelo time

**Ponte:** "Você tem uma ferramenta publicada. Agora vamos montar o plano de como isso entra na sua empresa."

---

## ETAPA 8 — Fechamento: "Sua empresa com IA nos próximos 30 dias" *(45 min)*

**Conteúdo:**
- Revisão dos artefatos criados nos dois dias
- Os 4 erros mais comuns pós-imersão
- A regra das 3 semanas: 1 coisa no ar por semana
- Montagem do plano de 30 dias: ação + responsável + métrica de sucesso
- Comprometimento público: cada um fala 1 coisa que vai ao ar essa semana
- Próximos passos: comunidade, suporte, próxima imersão

**Win entregável:** Plano de 30 dias escrito — com ação, responsável e métrica de sucesso para cada semana

---

## Mapa de Artefatos — o que cada participante sai com

| # | Artefato | Criado na Etapa | Dia |
|---|----------|----------------|-----|
| 1 | Diagnóstico de custo das tarefas automatizáveis | 0 | 1 |
| 2 | Prompt profissional + contrato + skill | 1 | 1 |
| 3 | System prompt completo da empresa | 2 | 1 |
| 4 | Apresentação profissional criada com Gamma | 5 | 1 |
| 5 | Ferramenta funcional criada com Claude Code | 6 | 2 |
| 6 | Ferramenta publicada com banco de dados online | 7 | 2 |
| 7 | Plano de 30 dias de implementação | 8 | 2 |
