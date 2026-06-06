# Notas de Estudo — Podcast: Governança Codificada

---

## 1. O papel da IA no ciclo de desenvolvimento

**Ponto de entrada — a provocação:**
Começar com o paradoxo dos dados. Não com opinião, com números.

- **90% dos desenvolvedores** já usam ferramentas de IA no trabalho (DORA 2025, ~5.000 profissionais entrevistados)
- Mesmo relatório: adoção pesada de IA tem relação **negativa** com estabilidade de entrega
  - 98% mais pull requests
  - 91% mais tempo de revisão
  - 9% mais bugs
  - Métricas DORA de entrega: **sem melhora**
- Estudo METR (randomizado, controlado): desenvolvedores experientes usando IA levaram **19% mais tempo** para completar tarefas — e acreditavam estar **20% mais rápidos**

**A virada:**
Isso não é argumento contra IA. É argumento contra IA **sem governança**.

> Velocidade sem estrutura não produz software melhor. Produz mais do que já estava acontecendo, mais rápido.

Em organizações com boas práticas, IA acelera bons resultados. Em organizações sem elas, acelera os problemas.

**Conclusão do DORA para citar:**
> "O sucesso da IA em engenharia de software depende menos da sofisticação das ferramentas e mais da força dos sistemas organizacionais ao redor delas."

---

## 2. O que é Governança Codificada?

**Definição direta:**
Governança Codificada é quando os padrões de engenharia — arquitetura, segurança, qualidade, boas práticas — deixam de viver em wikis e documentos que ninguém lê sob pressão de prazo, e passam a existir como contexto estruturado, versionado e entregue automaticamente para os agentes de IA em cada invocação.

**A diferença que importa:**
- **Documentação como código** (conceito já conhecido): docs vivem no repositório, versionados, revisados em pull request
- **Governança codificada**: vai além — a documentação é estruturada especificamente para consumo por agentes. Não só para humanos lerem, mas para máquinas raciocinar dentro dela

**O repositório como fonte única da verdade:**
Todos os artefatos do ciclo de desenvolvimento vivem no repositório:
- Definição do problema e requisitos de produto
- Documentação de arquitetura
- Architecture Decision Records (ADRs)
- Documentos de design técnico
- Planos de teste e evidências

> O repositório não é um armazenamento de código com documentação anexada. É a fonte única de verdade para toda a entrega.

**Contexto codificado (codified context):**
Andrej Karpathy nomeou essa disciplina em 2025: *context engineering* — "a arte de preencher a janela de contexto com exatamente a informação certa para o próximo passo." Não é engenharia de prompt. É a decisão arquitetural de qual conhecimento um agente recebe, quando, e em que forma.

---

## 3. Quando as boas práticas deixam de ser recomendação e viram regra

**O mecanismo central:**
A mudança acontece quando o padrão não está mais em um documento para ser consultado — ele é o contexto dentro do qual o agente raciocina.

**A arquitetura de contexto em três camadas:**

- **Camada 1 — A Constituição (memória quente):** documento compacto carregado em toda sessão. Identidade do sistema, padrões centrais, mapa de onde encontrar conhecimento mais profundo. É o contrato operacional do projeto.
- **Camada 2 — Skills especializadas:** agentes com domínio específico, cada um carregando exatamente o que precisa para sua tarefa. Nada mais, nada menos.
- **Camada 3 — Base de conhecimento (memória fria):** documentação de arquitetura, ADRs, histórico de decisões — carregados sob demanda, por skill, por invocação.

**O que muda na prática:**
Quando a skill de análise de impacto carrega o mapa de componentes da arquitetura, ela não consegue propor uma mudança que ignore as restrições descritas ali. O padrão não é sugerido. Ele é aplicado.

> A governança codificada nos documentos de arquitetura e ADRs deixa de ser consultiva. É aplicada no momento da invocação.

**Exemplo concreto — o ADR como pré-condição:**
Na fase de design técnico, a skill recusa execução sem um ADR aprovado upstream. Não é uma regra em uma wiki. É uma pré-condição do sistema.

---

## 4. Ferramentas e práticas para implementar Governança Codificada

**O setor está convergindo — frameworks independentes chegando à mesma conclusão:**

- **BMAD** (Build More Architect Dreams): 12+ agentes especializados em papéis que espelham um time real — PM, Arquiteto, Dev, QA, Scrum Master. Cada agente com contexto restrito, produzindo artefatos governados antes de passar para o próximo. Mais de 46.000 estrelas no GitHub.

- **AWS AI-DLC** (AI-Driven Development Life Cycle): três fases — Inception, Construction, Operations — com supervisão humana em cada gate de decisão. AI propõe; humanos validam; AI executa. Usa *steering files* que viajam com o repositório.

- **OpenSpec**: especificações como código vivo — artefatos versionados e persistentes que acompanham o codebase e servem como camada primária de contexto para agentes.

- **AI-SDD** (Spec-Driven Development): a especificação é a constituição — tudo o mais deriva dela. O gargalo de spec é a razão pela qual investimentos em IA não se traduzem em melhoras de entrega.

- **GSD**: lançado em dezembro de 2025, atingiu 61.000 estrelas GitHub em menos de cinco meses — o sinal de adoção mais rápido no espaço de desenvolvimento orientado a spec.

**Os três primitivos do sistema:**
- **Skills**: ferramentas de IA especializadas com contrato de entrada e saída versionados. Têm changelogs, suites de avaliação, revisão de segurança e processo de depreciação.
- **Agents**: especialistas autônomos que orquestram múltiplas skills em sequência.
- **Pipelines**: orquestradores que sequenciam agentes para cobertura de fases end-to-end.

**Por onde começar (guia prático do artigo):**
1. Codifique um pedaço de contexto — um tech radar, um template de ADR, uma seção da documentação de arquitetura. Estruture para consumo por agente.
2. Construa uma skill em torno de uma fase. Comece upstream: definição do problema ou requisitos.
3. Deixe o harness entregar o contexto. Conecte a skill para carregar esse contexto na invocação. Observe o comportamento correto virar o padrão.

---

## 5. Governança sem burocracia: é possível?

**A tensão real:**
Quando se fala em governança, a reação natural é: "mais processo, menos velocidade." Essa objeção precisa ser enfrentada diretamente.

**A inversão do argumento:**
O objetivo da Governança Codificada é exatamente o oposto da burocracia. Burocracia é quando o processo existe separado da ferramenta — o desenvolvedor precisa parar, consultar o documento, preencher um formulário, pedir aprovação. Na governança codificada, o processo *é* a ferramenta.

> O caminho correto vira o caminho mais fácil. Não porque os engenheiros são forçados a seguir um processo. Porque o processo é a ferramenta.

**O harness elimina cerimônia:**
O desenvolvedor não configura contexto por tarefa. O harness viaja com o repositório. Os padrões são entregues automaticamente, na invocação certa, na fase certa.

**Quem paga o custo da burocracia hoje:**
O custo existe de qualquer forma — está escondido no engenheiro sênior que precisa revisar código para garantir que os padrões foram seguidos, na reunião de arquitetura que existe porque as decisões não ficaram registradas, na regressão que chegou à produção porque o padrão de segurança era uma recomendação em uma wiki.

A governança codificada não adiciona custo. Ela torna o custo já existente visível e o distribui de forma mais eficiente.

**A escala é o argumento definitivo:**
Um engenheiro novo no time não precisa ter participado da revisão de arquitetura de três anos atrás. Não precisa extrair contexto correto da memória de um sênior. Ele invoca o pipeline, e o harness entrega o contexto certo em cada fase. A governança escala com o repositório, não com as pessoas.

---

## 6. Quem define as regras?

**Por que essa pergunta importa:**
Qualquer sistema de governança tem uma questão de autoridade por trás. Se as regras são aplicadas automaticamente, quem as escreve? Quem pode mudá-las? Quem garante que estão certas?

**A resposta estrutural:**
As regras emergem dos mesmos artefatos que o time já produz: ADRs, documentação de arquitetura, tech radar, políticas de qualidade. Não existe uma entidade separada criando as regras — o time as codifica como consequência natural do processo de decisão.

**O ADR como exemplo:**
Quando uma decisão arquitetural significativa é tomada, ela vira um ADR versionado no repositório. Esse ADR é submetido a revisão como qualquer pull request. O time valida. A decisão é aprovada. A partir daí, ela vira contexto carregado automaticamente pelas skills relevantes. A autoridade é do time, o mecanismo é o repositório.

**Quem tem autoridade para mudar:**
A mesma pessoa que pode propor uma mudança em qualquer outro artefato do repositório — qualquer membro do time, via pull request, com revisão. A diferença é que mudar uma regra de governança tem visibilidade total: ela está versionada, o histórico de decisões é auditável, e o impacto é rastreável.

**O risco de concentração:**
Se apenas uma pessoa define as regras, você trocou a dependência de uma wiki não lida pela dependência de uma pessoa. Boas implementações distribuem a autoria e exigem revisão. A governança saudável é coletiva — e o repositório é o mecanismo que torna isso possível.

**Uma distinção importante:**
Quem define o *que* é a regra (o time, via processo de decisão) é diferente de quem garante que a regra é *aplicada* (o harness, automaticamente). Separar essas responsabilidades é o que torna o sistema sustentável.

---

## 7. Os riscos de automatizar demais

**A crítica legítima:**
Se o sistema aplica regras automaticamente, o que acontece quando a regra está errada? Ou quando o contexto mudou e a regra não foi atualizada? A automação pode amplificar erros com a mesma eficiência com que amplifica acertos.

**O artigo adverte sobre IA sem governança — o inverso também é real:**
Governança sem manutenção vira dívida técnica de um tipo diferente. ADRs desatualizados, documentação de arquitetura que não reflete o sistema atual, políticas de qualidade que nunca foram revisadas — quando esses artefatos são carregados como contexto, eles entregam certeza falsa.

**Os riscos concretos:**

- **Regras obsoletas aplicadas como atuais:** uma decisão arquitetural de dois anos atrás, registrada em um ADR, pode estar desatualizada. Se a skill a carrega sem sinalizar a idade, o agente raciocina dentro de um contexto incorreto.
- **Falsa sensação de cobertura:** um sistema que gera artefatos de qualidade (planos de teste, evidence reports, PRR) pode criar a impressão de que a qualidade foi verificada quando apenas o processo foi executado.
- **Aumento de velocidade na direção errada:** se a arquitetura está mal especificada e o pipeline é eficiente, você chega mais rápido ao lugar errado.

**O contrapeso do sistema:**
A Governança Codificada bem implementada tem mecanismos de detecção de drift: skills têm suites de avaliação que monitoram consistência de output à medida que os modelos evoluem, ADRs têm status (Proposed, Accepted, Deprecated, Superseded), e a trace analysis conecta resultados de execução de volta à arquitetura.

**A posição defensável:**
O risco de automatizar demais existe. Mas o risco de não automatizar — governança como recomendação não aplicada, padrões que dependem da memória de um sênior, qualidade auditada em vez de construída — é o risco que os dados já demonstraram. A escolha não é entre risco e segurança. É entre riscos conhecidos e gerenciáveis versus riscos ocultos e sistêmicos.

---

## 8. O futuro do desenvolvimento em ambientes AI-Native

**A convergência já é real:**
BMAD, AWS AI-DLC, OpenSpec, AI-SDD e GSD chegaram independentemente à mesma conclusão. O espaço não está emergindo — está chegando.

**O que cada framework aponta mas não formaliza completamente:**
Governança como infraestrutura. Assets de IA versionados, testáveis, com gestão de ciclo de vida — sustentados por contexto codificado que torna o conhecimento institucional disponível para cada agente em cada invocação.

**A tese de escala — o caso concreto:**
Um engenheiro novo recebe uma feature request. Ele não precisou ter participado da revisão de arquitetura de três anos atrás. Ele não precisa extrair contexto correto da memória de um sênior. Ele invoca o pipeline. Em cada fase, o harness entrega a camada de contexto certa. As skills aplicam os padrões codificados nos documentos de governança do time. O trabalho do engenheiro é julgamento e aprovação — não cerimônia.

No final da fase de design técnico, o rastro de artefatos está completo: PDR, PRD, Impact Assessment, ADR, TDD. Um engenheiro sênior revisando esse output não aprende nada inesperado. Esse é o ponto.

**O que muda para as equipes:**
- A governança viaja com o repositório, não com o sênior, não com o arquiteto
- Novos membros chegam ao mesmo nível de contexto mais rápido
- Decisões técnicas são auditáveis, não tribais
- Qualidade é construída, não auditada depois

**O que não muda:**
O julgamento humano. A aprovação em gates de decisão. A responsabilidade sobre o que entra em produção. A Governança Codificada não substitui engenheiros — ela elimina o trabalho de baixo valor que impede engenheiros de focar no trabalho que só humanos podem fazer.

**A direção:**
O objetivo não é desenvolvimento assistido por IA. É engenharia AI-native — onde governança não é overhead, mas infraestrutura. Onde o caminho correto não é defendido por engenheiros heróicos segurando a linha sob pressão de prazo, mas pelas ferramentas que todo engenheiro usa todos os dias.

---

*Baseado no artigo: "Codified Governance: Building Software the Correct Way with AI-Native SDLC" — junho 2026*
*Fontes: DORA 2025 · METR (arxiv 2507.09089) · AWS AI-DLC · BMAD · OpenSpec · Codified Context (arxiv 2602.20478)*
