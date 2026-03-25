# Série LinkedIn — Os 5 assets de IA que você precisa conhecer

---

## Post 1/4 — A introdução

Se você, assim como eu, ficou surpreso com a rápida ascensão e adesão às IAs no mundo corporativo, e está se sentindo com dificuldade pra dar os primeiros passos — pega esse resumo.

Nos últimos meses mergulhei no uso de agentes de IA integrados ao meu fluxo de trabalho real (não em demos, em produção mesmo), e percebi que a maioria das pessoas não sabe que existem 5 tipos de "peças" que você pode montar pra fazer uma IA trabalhar de verdade pra você.

Não estou falando de pedir pra um chatbot reescrever seu e-mail. Estou falando de um sistema que lê seus dados, segue os padrões da sua empresa, executa queries, gera apresentações e se conecta com Jira, Slack, Google Docs — tudo numa conversa.

Os 5 assets são: Rules, Skills, MCPs, Subagents e Plugins.

Cada um tem um papel específico. Nenhum funciona sozinho no seu potencial máximo. E entender a diferença entre eles é o que separa quem "usa IA" de quem realmente integrou IA no fluxo de trabalho.

Nos próximos 3 posts vou explicar cada um de forma direta. Sem hype, sem buzzword vazia — só o que cada peça faz e por que importa.

---

## Post 2/4 — Rules e Skills (a camada de conhecimento)

Continuando a série sobre os 5 assets de IA para fluxos de trabalho reais:

**Rules** são a memória persistente do agente. São arquivos de texto simples que definem contexto, padrões e convenções que o agente deve seguir em toda interação.

Exemplo prático: eu criei uma rule que ensina ao agente que meu projeto sincroniza notebooks com o Databricks via um CLI específico. Toda vez que peço algo envolvendo notebooks, ele já sabe o fluxo correto — sem eu precisar explicar de novo.

Rules calibram comportamento. Não dão poderes novos.

**Skills** são o próximo nível. São playbooks estruturados que ensinam o agente a executar workflows complexos, passo a passo.

A diferença é sutil mas importante:
→ Rule diz: "neste projeto, usamos o padrão X"
→ Skill diz: "quando pedirem para fazer Y, siga estes 7 passos, use estas ferramentas, valide o resultado assim"

Eu tenho skills que transformam análises de dados em apresentações executivas, que revisam código Scala contra padrões internos, que rodam queries ad-hoc com as boas práticas do time.

Pense em Rules como o manual do funcionário e Skills como os procedimentos operacionais. Um diz o que fazer, o outro diz como fazer.

O mais importante: os dois são arquivos de texto que você escreve. Não precisa de código, não precisa de API. É markdown puro que vira inteligência contextual.

---

## Post 3/4 — MCPs e Subagents (a camada de ação)

Rules e Skills ensinam o agente a pensar. Mas pra ele agir no mundo real, precisa de mãos. É aqui que entram MCPs e Subagents.

**MCP (Model Context Protocol)** é um protocolo aberto que conecta o agente a sistemas externos. Cada MCP server expõe ferramentas que o agente pode chamar — como APIs plugáveis.

Na prática: eu conecto MCPs que permitem ao agente rodar SQL no Databricks, ler e executar notebooks remotamente, criar issues no Jira, buscar documentos internos no Glean, consultar dashboards no Amplitude, interagir com Slack, Google Docs, Miro.

Sem MCPs, o agente só enxerga seu filesystem local e terminal. Com MCPs, ele opera em todo o seu ecossistema de ferramentas.

O ponto-chave: MCPs são padronizados. Qualquer ferramenta que implemente o protocolo se torna acessível ao agente. Isso muda completamente a escala do que é possível fazer.

**Subagents** resolvem outro problema: paralelismo e especialização. O agente principal pode delegar tarefas para agentes especializados que trabalham simultaneamente — um explorando o codebase, outro executando comandos, outro pesquisando documentação interna.

Pense no agente principal como um gerente que distribui trabalho pra uma equipe de especialistas. Cada subagent tem seu próprio contexto e foco, sem poluir a conversa principal.

É a diferença entre pedir tudo pra uma pessoa sequencialmente ou ter um time trabalhando em paralelo.

---

## Post 4/4 — Plugins e a visão integrada

Último post da série. Se você leu até aqui, já entende as 4 peças fundamentais: Rules (contexto), Skills (workflows), MCPs (ferramentas externas) e Subagents (paralelismo).

**Plugins** são a quinta peça — e a mais prática. São pacotes prontos que combinam Rules + Skills + MCPs em bundles temáticos.

Em vez de configurar cada peça separadamente, um plugin de Databricks já vem com skills para queries ad-hoc, MCPs para executar notebooks remotamente, e rules para boas práticas. Um plugin de Atlassian traz skills para triagem de bugs, criação de backlogs a partir de specs, e MCPs para Jira e Confluence.

É como instalar um "kit completo" de capacidades para um domínio específico.

O que realmente importa entender:

Nenhum desses assets é revolucionário sozinho. Uma Rule isolada é só um arquivo de texto. Um MCP sozinho é só uma API. A mágica acontece na composição.

Quando você pede ao agente para "transformar minha análise de dados num deck executivo", o que acontece por trás é:

1. Rules injetam contexto do projeto
2. Uma Skill carrega o framework de storytelling
3. MCPs leem os dados do Databricks e criam slides no Google
4. Subagents trabalham em paralelo na exploração e geração

Tudo isso numa conversa. Sem trocar de ferramenta, sem copiar e colar entre sistemas.

Meu conselho pra quem está começando: não tente montar tudo de uma vez. Comece com uma Rule simples pro seu projeto. Depois conecte um MCP. Depois escreva uma Skill. Cada peça que você adiciona multiplica o valor das anteriores.

A curva de aprendizado existe, mas o retorno é exponencial.

---

*Hashtags sugeridas: #IA #InteligenciaArtificial #Produtividade #DataEngineering #AI #Cursor #MCP #Agentes #FluxoDeTrabalho*
