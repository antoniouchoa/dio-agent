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
Kotlin avançado e programação assíncrona
Nível: intermediário → avançado
Duração: 2 semanas
Carga horária: 20 horas (10 horas por semana)
Formato: teoria + exercícios + projeto prático
1. Objetivos de aprendizagem
Ao concluir este módulo, você deverá ser capaz de:
1. Utilizar recursos avançados da linguagem Kotlin.
2. Criar abstrações reutilizáveis com Generics e funções de ordem
   superior.
3. Compreender o funcionamento de Coroutines.
4. Gerenciar concorrência com Structured Concurrency.
5. Trabalhar com cancelamento e tratamento de exceções.
6. Construir fluxos reativos utilizando Flow.
7. Integrar Coroutines e Flow com ViewModels Android.
8. Testar operações assíncronas.
O foco não será decorar sintaxe, mas entender o comportamento do código
e justificar as decisões técnicas tomadas.
2. Organização das aulas
Semana 1 --- Kotlin avançado
Carga horária: 10 horas --- cinco aulas de duas horas.
Aula 1 --- Recursos avançados da linguagem (2 horas)
Conteúdo: Data Classes, Sealed Classes, Object, Companion Object,
Extension Functions, Scope Functions (let, run, with, apply,
also), Null Safety e operador Elvis.

Exercícios: - Criar uma hierarquia de resultados usando Sealed
Classes. - Implementar funções de extensão para manipulação de
strings. - Refatorar código utilizando Scope Functions.

Entrega: uma classe ApiResult capaz de representar sucesso, erro e
carregamento.
Aula 2 --- Generics e abstrações (2 horas)
Conteúdo: Generic Types, Type Constraints, Variance (in e out),
Reified Types, Inline Functions e Higher-Order Functions.

Exercícios: - Criar um Repository genérico. - Implementar uma função
genérica de transformação. - Criar uma função inline com parâmetro
reificado.

Entrega: uma abstração reutilizável para operações de consulta.
Aula 3 --- Fundamentos de Coroutines (2 horas)
Conteúdo: Coroutines, diferenças entre Threads e Coroutines,
suspend, launch, async, CoroutineScope, Dispatchers e
withContext.

Exercícios: - Executar operações concorrentes. - Comparar launch e
async. - Trabalhar com diferentes Dispatchers. - Implementar chamadas
assíncronas simuladas.

Entrega: uma rotina que consulta duas fontes de dados e combina seus
resultados.
Aula 4 --- Structured Concurrency (2 horas)
Conteúdo: hierarquia de Jobs, Job e SupervisorJob, cancelamento
cooperativo, timeout, propagação de exceções, coroutineScope e
supervisorScope.

Exercícios: - Simular falha em uma tarefa concorrente. - Identificar
propagação de cancelamento. - Implementar tratamento independente de
falhas. - Trabalhar com withTimeout.

Entrega: um fluxo concorrente resiliente a falhas.
Aula 5 --- Revisão e avaliação (2 horas)
Atividades: resolver desafios de Kotlin, analisar código com
problemas de concorrência, refatorar implementações e fazer um pequeno
teste técnico.

Entrega: exercícios da semana concluídos e código revisado.
Semana 2 --- Coroutines e Flow na prática
Carga horária: 10 horas --- cinco aulas de duas horas.
Aula 6 --- Flow: programação reativa (2 horas)
Conteúdo: Flow, Cold Flow e Hot Flow, flow { }, emit(),
collect(), operadores map, filter, transform, combine, zip e
flatMapLatest.

Exercícios: - Criar um Flow que emite uma sequência de dados. -
Filtrar e transformar resultados. - Combinar dois fluxos de dados. -
Implementar busca com debounce e flatMapLatest.

Entrega: mecanismo de pesquisa reativo.
Aula 7 --- StateFlow e SharedFlow (2 horas)
Conteúdo: diferenças entre StateFlow e SharedFlow,
MutableStateFlow, StateFlow, MutableSharedFlow, SharedFlow,
replay, buffer, emissão e coleta de estados, stateIn e shareIn.

Exercícios: - Criar um gerenciamento de estado. - Emitir eventos de
interface. - Trabalhar com múltiplos coletores. - Simular atualização de
estado de uma tela.

Entrega: gerenciamento de estado de uma tela de tarefas.
Aula 8 --- Coroutines no Android (2 horas)
Conteúdo: viewModelScope, lifecycleScope, integração com
ViewModel, repeatOnLifecycle, consumo de Flow na interface e
tratamento de estados de carregamento e erro.

Exercícios: - Implementar um ViewModel. - Expor um StateFlow para a
interface. - Consumir dados utilizando collectAsStateWithLifecycle. -
Garantir que a coleta respeite o ciclo de vida.

Entrega: ViewModel integrado a uma tela Android.
Aula 9 --- Testes de Coroutines e Flow (2 horas)
Conteúdo: kotlinx-coroutines-test, runTest, TestDispatcher,
StandardTestDispatcher, advanceUntilIdle, testes de StateFlow e
Flow, testes de cancelamento e erros.

Exercícios: - Testar uma função suspend. - Testar emissão de
estados. - Simular falhas. - Validar cancelamento. - Controlar o tempo
em testes.

Entrega: testes automatizados para o ViewModel e suas operações
assíncronas.
Aula 10 --- Projeto e avaliação final (2 horas)
Atividades: integrar Kotlin avançado, Coroutines e Flow; revisar
arquitetura e organização; executar testes; resolver problemas de
concorrência; documentar decisões técnicas.

Entrega: projeto funcional e avaliação técnica.
3. Projeto prático --- TaskFlow
Gerenciamento reativo de tarefas
O objetivo é criar uma pequena aplicação que demonstre o domínio de
Kotlin e programação assíncrona.

Requisitos funcionais: 1. Listar tarefas. 2. Pesquisar tarefas por
nome. 3. Filtrar tarefas por status. 4. Atualizar o status de uma
tarefa. 5. Simular carregamento de dados de uma API. 6. Tratar erros de
comunicação. 7. Atualizar a interface automaticamente.

Requisitos técnicos:

  Recurso          Tecnologia
  Linguagem        Kotlin
Arquitetura      MVVM
Concorrência     Coroutines
Fluxo de dados   Flow
Estado da tela   StateFlow
Eventos          SharedFlow, quando apropriado
Testes           JUnit + Coroutines Test
Interface        XML ou Jetpack Compose
Estrutura inicial sugerida
taskflow/
├── data/
│   ├── model/Task.kt
│   └── repository/TaskRepositoryImpl.kt
├── domain/
│   ├── model/Task.kt
│   └── repository/TaskRepository.kt
├── presentation/
│   ├── viewmodel/TaskViewModel.kt
│   └── state/TaskUiState.kt
└── MainActivity.kt
Exemplo de estado da tela
data class TaskUiState(
    val tasks: List<Task> = emptyList(),
    val isLoading: Boolean = false,
    val error: String? = null
)
Exemplo inicial de ViewModel
class TaskViewModel(
    private val repository: TaskRepository
) : ViewModel() {

    private val _uiState =
        MutableStateFlow(TaskUiState())

    val uiState: StateFlow<TaskUiState> =
        _uiState.asStateFlow()

    fun loadTasks() {
        viewModelScope.launch {
            _uiState.update {
                it.copy(isLoading = true, error = null)
            }

            try {
                val tasks = repository.getTasks()

                _uiState.update {
                    it.copy(tasks = tasks, isLoading = false)
                }
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                _uiState.update {
                    it.copy(
                        isLoading = false,
                        error = e.message ?: "Erro inesperado"
                    )
                }
            }
        }
    }
}
Esse exemplo é um ponto de partida, não a implementação final. O módulo
deverá evoluí-lo para uma solução mais robusta, com estados derivados de
Flow, separação de responsabilidades e testes. CancellationException
deve ser relançada, e não tratada como erro comum, para preservar o
cancelamento cooperativo das Coroutines.
4. Critérios de avaliação
  Critério                      Pontuação
  Kotlin avançado                      15
Generics e abstrações                10
Coroutines e concorrência            25
Flow e StateFlow                     20
Integração Android                   10
Testes automatizados                 10
Projeto prático                      10
Total                       100

Meta de aprovação: 80 pontos, com todos os requisitos críticos de
concorrência e cancelamento atendidos.
Rubrica de avaliação
  Nível                               Resultado esperado
  Excelente                           Implementa e justifica decisões
técnicas.

  Bom                                 Implementa corretamente, com
pequenas dificuldades.

  Em desenvolvimento                  Conhece os conceitos, mas tem
dificuldades na aplicação.
Insuficiente                        Não consegue explicar ou
implementar o conceito.
Além da nota, haverá revisão de código considerando legibilidade,
tratamento de erros, separação de responsabilidades e testabilidade.
5. Distribuição das 10 horas semanais
Divida cada semana em cinco sessões de duas horas.

  Atividade                Tempo por sessão
  Estudo teórico                 40 minutos
Exercícios de código           50 minutos
Revisão e anotações            20 minutos
Desafio técnico                10 minutos
Total                 120 minutos

Na segunda semana, o tempo de desafio técnico poderá ser incorporado ao
projeto prático.
6. Materiais de referência
- Kotlin Documentation ---
  linguagem Kotlin.
- Kotlin
  Coroutines
  --- programação assíncrona.
- Kotlin Flow --- programação
  reativa.
- Coroutines on
  Android ---
  integração com Android.
- StateFlow e
  SharedFlow
  --- gerenciamento de estados.
- Testing
  Coroutines
  --- testes automatizados.
7. Primeiro desafio técnico --- Aula 1
Implementação de um sistema de resultados de API
Crie uma estrutura Kotlin utilizando Sealed Class para representar:
1. Loading: operação em andamento.
2. Success: operação concluída com sucesso, contendo os dados.
3. Error: operação concluída com falha, contendo uma mensagem.
Requisitos: - Utilize Generics para permitir diferentes tipos de
dados. - Implemente uma função que receba esse resultado e identifique
sua situação. - Utilize when para tratar todos os estados. - Evite
utilização desnecessária de !!. - Explique por que escolheu Sealed
Class em vez de uma interface comum.
Exemplo de comportamento esperado
ApiResult.Loading

ApiResult.Success(
    data = listOf("Android", "Kotlin")
)

ApiResult.Error(
    message = "Falha na comunicação"
)
Critérios de correção do desafio
  Critério                              Pontuação
  Modelagem com Sealed Class                   30
Utilização correta de Generics               20
Tratamento dos estados com when            20
Segurança de tipos e null safety             15
Justificativa técnica                        15
Total                               100

Meta: 80 pontos.
8. Como será conduzida a preparação
1. Estudar o conteúdo da aula.
2. Resolver os exercícios propostos.
3. Enviar o código para revisão.
4. Receber apontamentos sobre problemas e melhorias.
5. Refatorar a implementação.
6. Aplicar o conhecimento no projeto TaskFlow.
7. Realizar a avaliação do módulo.
A primeira correção será usada como diagnóstico prático para ajustar a
dificuldade das próximas aulas.
Checklist de conclusão
Semana 1
- [ ] Aula 1 --- Recursos avançados da linguagem.
- [ ] Aula 2 --- Generics e abstrações.
- [ ] Aula 3 --- Fundamentos de Coroutines.
- [ ] Aula 4 --- Structured Concurrency.
- [ ] Aula 5 --- Revisão e avaliação.
Semana 2
- [ ] Aula 6 --- Flow.
- [ ] Aula 7 --- StateFlow e SharedFlow.
- [ ] Aula 8 --- Coroutines no Android.
- [ ] Aula 9 --- Testes de Coroutines e Flow.
- [ ] Aula 10 --- Projeto e avaliação final.
Entregas finais
- [ ] Sistema genérico de resultados de API.
- [ ] Exercícios de Kotlin avançado.
- [ ] Implementação de operações concorrentes.
- [ ] Fluxos reativos com Flow.
- [ ] ViewModel integrado com StateFlow.
- [ ] Testes automatizados.
- [ ] Projeto TaskFlow funcional.
- [ ] Revisão técnica e avaliação final.
Resultado esperado: concluir o módulo dominando os principais
recursos avançados de Kotlin, compreendendo concorrência estruturada e
programação reativa, e aplicando esses conhecimentos em uma
implementação Android testável e organizada.
```

**🔓 Destravar desafio**

```
Estou travado em um Desafio de [Código, Projeto ou Criativo] da DIO.
- O que o desafio pede: [cole o enunciado ou, no Desafio de Projeto, o link do repositório do desafio]
- Onde eu travei: [explique o ponto da dificuldade]
- Meu código ou repositório: [cole o código ou o link, se tiver]
Me ajuda a destravar sem dar a resposta pronta.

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

Para a gente seguir no seu ritmo: você já usa StateFlow com Jetpack Compose ou com XML/Views, ou quer aprofundar em algum ponto específico como stateIn e a diferença para o SharedFlow?
```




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

Para a gente seguir no seu ritmo: você já usa StateFlow com Jetpack Compose ou com XML/Views, ou quer aprofundar em algum ponto específico como stateIn e a diferença para o SharedFlow?

```

**🧭 Caminho AI Builder**

```
Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: [ex: um produto para o meu negócio, um software, agentes que automatizam processos, ainda não sei]
- Minha experiência com programação: [nenhuma, o básico, trabalho com desenvolvimento]
- Meu objetivo: [ex: mudar de carreira, tirar uma ideia do papel]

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
