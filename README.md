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

```
Excelente ponto de partida! Como você já está em um nível avançado e tem 15 horas por semana (3h/dia, de segunda a sexta), você consegue acelerar esse módulo de 20 horas e já conectar com a trilha da DIO e sua certificação Android.

Resumo do seu plano
Objetivo: Obter certificação Android.
Perfil: Nível avançado | 15h/semana (3h/dia, seg–sex).
Base na DIO: Na DIO, o caminho alinhado ao seu objetivo é a Carreira Mobile Developer (que reúne a Formação Android Developer em dio.me/#careers), além das Acelerações e Bootcamps de Android/Kotlin que abrem na plataforma para prática e certificação.
Cronograma adaptado (2 semanas — 3h/dia, seg a sex)

Como seu módulo tem 20h previstas e você dispõe de 30h nessas duas semanas, distribuí as aulas mantendo o ritmo prático e deixando espaço para aprofundar no projeto TaskFlow e já engatar na Formação/certificação:

Semana 1 — Kotlin Avançado + Base Reativa (15h)
Segunda (3h): Aula 1 (Recursos avançados + entrega do ApiResult com Sealed Class) + início da Aula 2 (Generics, in/out, reified, inline).
Terça (3h): Conclusão da Aula 2 (Repository genérico) + Aula 3 (Fundamentos de Coroutines: suspend, launch vs async, Dispatchers, withContext + rotina com duas fontes).
Quarta (3h): Aula 4 (Structured Concurrency: Job vs SupervisorJob, cancelamento cooperativo, withTimeout, exceções) + Aula 5 (Revisão, refatoração e teste técnico da semana).
Quinta (3h): Aula 6 (Flow: Cold vs Hot, operadores map, filter, combine, zip, debounce + flatMapLatest para busca reativa).
Sexta (3h): Aula 7 (StateFlow vs SharedFlow, stateIn/shareIn, eventos de interface e gerenciamento de estado).
Semana 2 — Android, Testes e Projeto TaskFlow (15h)
Segunda (3h): Aula 8 (viewModelScope, repeatOnLifecycle, collectAsStateWithLifecycle) + início da Aula 9 (kotlinx-coroutines-test, runTest, StandardTestDispatcher).
Terça (3h): Conclusão da Aula 9 (testes de cancelamento, falhas e tempo) + início da Aula 10 (estruturação do TaskFlow).
Quarta e Quinta (6h): Desenvolvimento do projeto prático TaskFlow (MVVM, Flow, StateFlow, SharedFlow, tratamento correto de CancellationException, UI em Compose ou XML e suíte de testes).
Sexta (3h): Avaliação final do módulo (meta ≥ 80 pontos), revisão de código, documentação das decisões técnicas no README.md (ideal para portfólio e Desafios de Projeto da DIO) e transição para os próximos módulos da Formação Android Developer / estudo direcionado à certificação.
Marcos de progresso
Fim da Quarta (Sem. 1): ApiResult, Repository genérico e fluxo concorrente resiliente concluídos.
Fim da Sexta (Sem. 1): Busca reativa com Flow e gerenciamento de estado com StateFlow/SharedFlow funcionando.
Fim da Terça (Sem. 2): ViewModel integrado ao ciclo de vida e coberto por testes automatizados.
Fim da Sexta (Sem. 2): Projeto TaskFlow publicado no GitHub e avaliação técnica finalizada.

Dica de constância: Quando estiver inscrito na trilha da DIO, configure a ferramenta Meta de Estudo para 3h/dia de segunda a sexta — ela ajuda a acompanhar o progresso e envia lembretes para manter o ritmo.

Referências oficiais de apoio
Documentação oficial do Kotlin
Coroutines no Android (Android Developers)
Testes de Coroutines e Flow (Android Developers)
```

**🔓 Destravar desafio**

```
Estou travado em um Desafio de [Código, Projeto ou Criativo] da DIO.
- O que o desafio pede: [cole o enunciado ou, no Desafio de Projeto, o link do repositório do desafio]
- Onde eu travei: [explique o ponto da dificuldade]
- Meu código ou repositório: [cole o código ou o link, se tiver]
Me ajuda a destravar sem dar a resposta pronta.
```

**💡 Explicar conceito**

```
Me explica o conceito de [ex: API, laço de repetição, herança].
- Meu nível: [nunca vi, já ouvi falar, quero aprofundar]
```

**🧭 Caminho AI Builder**

```
Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: [ex: um produto para o meu negócio, um software, agentes que automatizam processos, ainda não sei]
- Minha experiência com programação: [nenhuma, o básico, trabalho com desenvolvimento]
- Meu objetivo: [ex: mudar de carreira, tirar uma ideia do papel]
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
