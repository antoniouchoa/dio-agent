# 🤖 DIO Agent

> Seu mentor com Inteligência Artificial para aprender mais e melhor na [DIO](https://dio.me).

O **DIO Agent** é um agente de IA que acompanha você na sua jornada de estudos. Ele conhece as experiências da DIO (Bootcamps, Formações, Cursos, Desafios e muito mais) e ajuda você a estudar, praticar e planejar a sua carreira.

Você não precisa saber programar nem instalar nada complicado. Em **3 passos**, o seu mentor está pronto para usar.

---

## ✨ Três palavras para começar

- 🧠 **Agente de IA:** um chatbot responde perguntas. Um *agente* vai além: lê, planeja e executa passos para ajudar você a alcançar um objetivo. É a diferença entre alguém que explica o caminho e alguém que caminha junto com você.
- 🖥️ **Harness:** é o programa onde o agente roda. O agente é o mentor, e o harness é a sala onde vocês se encontram. O mesmo mentor atende em salas diferentes, por isso o DIO Agent funciona em vários harnesses.
- 🧩 **Skill:** é uma habilidade do agente, descrita em um guia passo a passo. Você não precisa chamar a skill: o agente percebe o que você precisa e usa a certa sozinho.

Esses e outros termos estão no [Glossário](docs/glossary.md).

---

## 🚀 Comece em 3 passos

### 1️⃣ Instale um harness

Recomendamos o **Google Antigravity**, que tem limites de uso generosos para quem está começando. Mas qualquer harness da lista funciona: escolha um e siga a instalação da documentação oficial dele.

| Harness | Documentação oficial |
|---------|----------------------|
| Google Antigravity (recomendado) | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

### 2️⃣ Baixe o DIO Agent e abra no harness

Baixe este repositório do jeito mais simples para você:

- **Com Git:** no terminal, rode `git clone https://github.com/digitalinnovationone/dio-agent.git`
- **Sem Git:** no topo desta página, clique no botão verde **Code**, depois em **Download ZIP**, e extraia a pasta.

Depois, abra no harness a pasta do projeto, a que tem o arquivo `AGENTS.md` (pelo Git, ela se chama `dio-agent`; pelo .zip, `dio-agent-main`). O harness lê esse arquivo sozinho, e o agente já sabe quem é: o seu mentor de estudos da DIO.

### 3️⃣ Converse

Fale naturalmente, com as suas palavras. Nas primeiras vezes, vale usar um dos [modelos de prompt](#-modelos-de-prompt) abaixo: quanto mais contexto você dá, melhor o agente ajuda.

---

## 🧩 As skills do agente

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo | "Quero concluir este Bootcamp em 2 meses, me ajuda?" |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Conduz você até a solução de um desafio, sem dar a resposta pronta | "Travei nesse desafio, me ajuda?" |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos de forma simples, com analogias e exemplos | "Não entendi o que é uma API." |
| [Pesquisa na web](skills/web-search/SKILL.md) | Responde dúvidas atuais (versões, lançamentos, mercado) com fontes citadas | "Qual a versão estável do Node hoje?" |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Dá feedback sobre o seu portfólio e GitHub antes de buscar vagas | "O que falta no meu GitHub para uma vaga júnior?" |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Ajuda você a escolher o próximo passo na Carreira AI Builder | "Qual Formação AI Builder combina comigo?" |

A pesquisa na web usa a busca do seu harness. Se ele não tiver busca própria, veja [como conectar o You.com](docs/youcom-mcp.md), que tem uma opção gratuita.

---

## 📝 Modelos de prompt

Copie, preencha o que está entre colchetes e envie. Não precisa de formato perfeito: o agente pede mais detalhes se precisar.

**🗺️ Plano de estudos**

Quero montar um plano de estudos.
- Meu objetivo: obter certificação android
- O que quero fazer na DIO: Aceleração ou Carreira
- O que já tenho:
- Meu nível hoje: avançado
- Tempo disponível:  3 hora por dia, de segunda a sexta

```
1. Estrutura Diária (3 horas / dia — Seg a Sex)

Como seu nível já é avançado, o foco sai da sintaxe básica e vai para comportamento interno, decisões técnicas, casos de borda (cancelamento/exceções) e testabilidade:

Bloco	Tempo	Foco
1. Teoria direcionada	30 min	Ir direto aos internals e trade-offs (ex.: Job vs SupervisorJob, Cold vs Hot Flow).
2. Prática e desafio	60 min	Resolver os exercícios da aula e o desafio técnico com foco em código limpo.
3. Revisão e refatoração	30 min	Anotar decisões técnicas e revisar legibilidade/null safety (padrão de code review da DIO).
4. Bloco Estratégico (Extra)	60 min	Sem. 1: Tópicos de Certificação Android + arquitetura.
Sem. 2: Construção robusta do projeto TaskFlow + testes.
2. Cronograma das 2 Semanas (30h totais)
Semana 1 — Kotlin Avançado & Structured Concurrency (15h)
Segunda (Aula 1 — Recursos avançados): Sealed Classes, Data Classes, Scope Functions, Null Safety.
Entrega: ApiResult (Loading, Success, Error).
+1h Extra: Estruturar o repositório do TaskFlow no GitHub (commits semânticos + README base) e revisar diretrizes de certificação Android.
Terça (Aula 2 — Generics e abstrações): Variância (in/out), reified, inline, Higher-Order Functions.
Entrega: Repository genérico e funções de transformação reutilizáveis.
+1h Extra: Praticar questões de Kotlin/Arquitetura voltadas à certificação.
Quarta (Aula 3 — Fundamentos de Coroutines): Threads vs Coroutines, suspend, launch vs async, Dispatchers, withContext.
Entrega: Rotina concorrente combinando duas fontes de dados.
+1h Extra: Revisar ciclo de vida de componentes Android e main-safety.
Quinta (Aula 4 — Structured Concurrency): Hierarquia de Job, SupervisorJob, cancelamento cooperativo, withTimeout, coroutineScope vs supervisorScope.
Entrega: Fluxo concorrente resiliente a falhas (garantindo relançamento de CancellationException).
+1h Extra: Desenhar a arquitetura MVVM + camadas (data, domain, presentation) do TaskFlow.
Sexta (Aula 5 — Revisão e avaliação): Caça a bugs de concorrência, refatoração dos exercícios da semana e simulado técnico curto.
Semana 2 — Flow, Android & Projeto TaskFlow (15h)
Segunda (Aula 6 — Flow): Cold vs Hot Flow, operadores (map, filter, transform, combine, zip, flatMapLatest, debounce).
Entrega: Mecanismo de pesquisa reativo.
+1h Extra: Implementar camadas domain e data (repositório simulado com falhas e delay) no TaskFlow.
Terça (Aula 7 — StateFlow e SharedFlow): Diferenças, replay, buffer, stateIn, shareIn.
Entrega: Gerenciamento de estado e eventos únicos de UI.
+1h Extra: Implementar TaskViewModel e TaskUiState no TaskFlow usando fluxos derivados (combine de busca + filtro + lista).
Quarta (Aula 8 — Coroutines no Android): viewModelScope, lifecycleScope, repeatOnLifecycle, collectAsStateWithLifecycle.
Entrega: ViewModel integrado à UI respeitando o ciclo de vida.
+1h Extra: Construir a tela do TaskFlow (preferencialmente em Jetpack Compose, que tem peso forte em certificações e vagas atuais).
Quinta (Aula 9 — Testes de Coroutines e Flow): kotlinx-coroutines-test, runTest, StandardTestDispatcher, advanceUntilIdle, testes de cancelamento e erro.
Entrega: Testes automatizados do ViewModel.
+1h Extra: Finalizar a suíte de testes unitários do TaskFlow cobrindo sucesso, erro, busca com debounce e cancelamento.
Sexta (Aula 10 — Projeto e avaliação final): Revisão geral de arquitetura, execução de todos os testes e documentação das decisões técnicas no README do TaskFlow.
3. Como conectar isso à DIO e à Certificação Android
Para DIO (Aceleração / Carreira):
Trate o TaskFlow como projeto de portfólio, não só exercício: inclua no README por que usou StateFlow para estado vs SharedFlow para eventos, por que relançar CancellationException e como testou os Dispatchers. Isso se destaca muito em desafios técnicos e entrevistas de Aceleração.
Para a Certificação Android (após essas 2 semanas):
Este módulo cobre o núcleo de Kotlin + Assincronismo + ViewModel/State + Testes.
Na sequência (Semanas 3+), vale direcionar suas 3h/dia para os pilares complementares mais cobrados em certificação: Jetpack Compose avançado e Navegação, Persistência local (Room + DataStore), Background Work (WorkManager), Injeção de Dependência (Hilt) e Testes de UI.


```

**🔓 Destravar desafio**

```
Estou travado em um Desafio de Código da DIO.
- O que o desafio pede:


Descrição
Uma nova feature para um sistema bancário foi analisada pela equipe de desenvolvimento e será uma das tarefas a serem trabalhadas durante a sprint, como desenvolvedor da empresa você recebeu os requisitos para a nova implementação que consiste em uma solução algorítmica que permita aos clientes realizarem saques em caixas eletrônicos. No entanto, existem algumas regras a serem seguidas para garantir que um saque possa ser realizado com sucesso.

Regras do saque:

- Cada cliente digitará o valor do seu saldoTotal de sua conta bancária e o valorSaque.
- Um saque só pode ser realizado se o saldoDisponível na conta for igual ou superior ao valor solicitado.
- Se o saldo for suficiente, o valor solicitado deve ser subtraído do saldo disponível, indicando que o saque foi realizado.
- Se o saldo for insuficiente, o saque não deve ser realizado e uma mensagem adequada deve ser exibida.

Entrada
A entrada consiste em dois valores inteiros que representam o total do saldo da conta e o valor do saque.

Saída
Se o saque for realizado com sucesso, exibir a mensagem "Saque realizado com sucesso! Novo saldo: {saldo}", onde {saldo} é o novo saldo disponível na conta.

Se o saque não for possível devido a saldo insuficiente, exibir a mensagem "Saldo insuficiente. Saque nao realizado!"

Exemplos
A tabela abaixo apresenta exemplos com alguns dados de entrada e suas respectivas saídas esperadas. Certifique-se de testar seu programa com esses exemplos e com outros casos possíveis.


- Onde eu travei: não entende o que fazer sobre a informação se o saldo for suficiente
- Meu código ou repositório: 
Me ajuda a destravar sem dar a resposta pronta.


1. O conceito por trás da regra

Quando o enunciado fala "se o saldo for suficiente", ele está descrevendo uma estrutura condicional (if / else).

Como saber se o saldo é suficiente? O próprio enunciado dá a regra:

"o saldoDisponível na conta for igual ou superior ao valor solicitado"

Ou seja, você precisa comparar se o saldo é maior ou igual (>=) ao valor do saque.

2. O que fazer dentro de cada caminho

Depois de fazer essa comparação, o seu algoritmo se divide em dois cenários:

Quando a condição for verdadeira (saldo suficiente):
Você subtrai o valor do saque do saldo total para descobrir o novo saldo.
Você exibe a mensagem de sucesso colocando esse novo saldo calculado no lugar de {saldo}.
Quando a condição for falsa (saldo insuficiente):
Você não altera o saldo.
Você exibe a mensagem de saldo insuficiente.

(Dica extra de atenção: nos desafios da DIO, a saída precisa bater exatamente caractere por caractere com o esperado — repare se os testes do seu desafio usam ponto ou exclamação na mensagem de sucesso.)
```


**💡 Explicar conceito**

```
Me explica o conceito de StateFlow no contexto android.
- Meu nível: quero aprofundar

```
O que é o StateFlow na prática?
Em resumo, o StateFlow é um detentor de estado observável e "quente" (hot stream) da biblioteca de Coroutines do Kotlin.

Ele sempre guarda um único valor atual (o estado mais recente) e notifica qualquer observador sempre que esse valor muda. Diferente de um Flow comum (que é cold e recomeça do zero para cada novo coletor), o StateFlow já está ativo na memória: quem começa a coletar recebe imediatamente o último estado armazenado.

Uma analogia rápida
Pense em um placar eletrônico de um estádio:

Ele sempre está mostrando algum valor (mesmo antes do jogo começar, mostra 0 x 0 — por isso o StateFlow exige um valor inicial).
Se alguém entra no estádio no meio do segundo tempo e olha para o placar, vê o placar atual na hora (não precisa assistir aos gols anteriores).
Se o juiz confirmar que o placar continua 2 x 1, o painel não pisca nem avisa ninguém de novo — ele só atualiza quando o valor realmente muda.
Como isso aparece no código Android
No Android, o padrão mais comum é manter o estado mutável encapsulado dentro do ViewModel e expor apenas uma versão somente leitura para a UI:

kotlin


data class PerfilUiState(
    val carregando: Boolean = false,
    val nomeUsuario: String = ""
)
class PerfilViewModel : ViewModel() {
    // Privado e mutável: só o ViewModel altera o estado
    private val _uiState = MutableStateFlow(PerfilUiState())
    // Público e imutável: a UI só observa
    val uiState: StateFlow<PerfilUiState> = _uiState.asStateFlow()
    fun atualizarNome(novoNome: String) {
        // Use .update { } para garantir atualização atômica (thread-safe)
        _uiState.update { estadoAtual ->
            estadoAtual.copy(nomeUsuario = novoNome)
        }
    }
}
Na camada de UI, você precisa respeitar o ciclo de vida para não desperdiçar recursos em segundo plano:

No Jetpack Compose: use val state by viewModel.uiState.collectAsStateWithLifecycle() (ele pausa a coleta automaticamente quando a tela sai de foco).
Em Views / Fragments (XML): colete dentro de viewLifecycleOwner.lifecycleScope.launch { repeatOnLifecycle(Lifecycle.State.STARTED) { ... } }.
3 enganos comuns de quem está aprofundando
Alterar _uiState.value = _uiState.value.copy(...) direto: se duas coroutines tentarem atualizar o estado ao mesmo tempo, uma pode sobrescrever a mudança da outra (race condition). O .update { ... } resolve isso porque faz a leitura e a escrita de forma atômica.
Esquecer que o StateFlow faz conflação por equals(): se você emitir um objeto idêntico ao anterior (ou mutar uma lista/objeto por referência em vez de criar uma nova instância com .copy()), os coletores não serão notificados.
Usar StateFlow para eventos únicos (como abrir uma tela ou mostrar um Toast): como ele sempre reentrega o último valor para novos coletores, ao girar a tela o Toast ou a navegação pode disparar de novo. Para eventos pontuais, o ideal costuma ser Channel ou modelar o evento dentro do próprio estado e limpá-lo após o consumo.
Se quiser praticar esse fluxo em projetos reais, vale buscar na plataforma da DIO por Cursos ou Formações de desenvolvimento Android com Kotlin, Coroutines e Jetpack Compose — e aplicar esse padrão nos Desafios de Projeto para fixar bem.
```

**🧭 Caminho AI Builder**

```
Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: app de estudos
- Minha experiência com programação: avançada com desenvolvimento mobile com kotlin.
- Meu objetivo: mudar de carreira.

Caminho recomendado: Desenvolvimento de SaaS com IA e Claude Code (ou, como complemento/alternativa técnica depois, a Formação Avançada em Orquestração de Agentes de IA).
Por que combina com você:
Foco no seu projeto (app de estudos): como você quer construir um produto de software completo, essa Formação foca em tirar uma aplicação real do papel a partir de uma especificação, usando agentes de código para acelerar o desenvolvimento.
Aproveita sua bagagem avançada em Kotlin: mesmo que a trilha use outra stack, sua experiência com arquitetura, tipagem estática, estado e ciclo de produto em mobile vai tornar a curva de aprendizado muito natural.
Alinhado à mudança de carreira: você pratica o fluxo moderno de engenharia assistida por IA e publica um produto real, o que gera um projeto concreto de portfólio para essa nova fase. (Obs.: se a sua ideia para o app de estudos for focada principalmente em coordenar vários agentes especializados nos bastidores, a Formação Avançada em Orquestração de Agentes de IA — com LangChain, LangGraph e MCP — também entra bem no seu radar, e você pode fazê-la na sequência.)
O que você vai construir: Um SaaS publicado com TypeScript, Next.js e Supabase, conduzindo um time de agentes de código a partir de uma especificação.
Antes de começar: Como você já domina programação e Kotlin, sua lógica e experiência de desenvolvimento já dão conta do recado; ter familiaridade básica com JavaScript/TypeScript ou conceitos web (HTTP, APIs, banco de dados) ajuda a deixar o ritmo ainda mais fluido.
Próximo passo: A decisão final é sua! Se quiser seguir com essa Formação (ou com a de Orquestração de Agentes), posso montar um plano de estudos adaptado ao seu tempo disponível.


```

---

## 🔄 Mantenha o DIO Agent atualizado

O DIO Agent evolui com o tempo. Se você usou Git, rode `git pull` no terminal, dentro da pasta (ou peça para o próprio agente rodar). Se baixou o .zip, baixe de novo.

---

## 🗂️ Estrutura do repositório

```
dio-agent/
├── README.md                Este guia
├── AGENTS.md                Definição do agente (lida pelo harness)
├── CLAUDE.md                Atalho para o Claude Code
├── agent/
│   ├── persona.md           A personalidade e o tom do agente
│   └── knowledge/           O que o agente sabe sobre a DIO
├── skills/                  Uma pasta por skill, cada uma com o seu SKILL.md
└── docs/
    ├── glossary.md          Glossário de termos
    └── youcom-mcp.md        Como conectar a busca do You.com
```

---

## 🤝 Contribua

Tem uma ideia de skill? Veja [como criar uma skill](skills/README.md) e abra um pull request.

---

## 💬 Sobre este projeto

O DIO Agent foi criado para acompanhar você nos Bootcamps e Formações da DIO. A ideia é simples: aprender na era da IA fica mais fácil quando você tem um mentor disponível a qualquer hora.

Bons estudos, e vem com a gente. 🚀
