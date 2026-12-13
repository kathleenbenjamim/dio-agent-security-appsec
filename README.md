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
Quero montar um plano de estudos.
- Meu objetivo: [ex: ser dev back-end, concluir um Bootcamp]
- O que quero fazer na DIO: [link ou nome do Bootcamp, Formação, Aceleração ou Carreira]
- O que já tenho: [um plano de ação ou de estudos, se tiver]
- Meu nível hoje: [iniciante, intermediário, avançado]
- Tempo disponível: [ex: 1 hora por dia, de segunda a sexta]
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
| [Análise de vulnerabilidades](skills/vulnerability-analysis/SKILL.md) | Analisa vulnerabilidades, ameaças e riscos em códigos, APIs, aplicações e ambientes autorizados. | "Quero analisar vulnerabilidades no meu projeto local, por onde começo?" |
```

## 🔄 Mantenha o DIO Agent atualizado

O DIO Agent evolui com o tempo. Se você usou Git, rode `git pull` no terminal, dentro da pasta (ou peça para o próprio agente rodar). Se baixou o .zip, baixe de novo.

---

## 🗂️ Estrutura do repositório

```
dio-agent/
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── agent/
│   ├── persona.md
│   └── knowledge/
│       ├── dio-platform.md
│       ├── learning-experiences.md
│       └── security-basics.md
├── skills/
│   ├── vulnerability-analysis/
│   │   ├── SKILL.md
│   │   └── README.md
│   └── ... outras skills existentes
└── docs/
    ├── glossary.md
    └── youcom-mcp.md
```

---

## Especialização em Segurança Cibernética e AppSec

### Objetivo da especialização

O **DIO Agent** foi estendido para atuar também como **orientador didático em segurança cibernética, análise de vulnerabilidades e segurança de aplicações (AppSec)**. Mantendo a postura de mentor da DIO, ele conduz o estudante passo a passo de forma ética e defensiva — investigando contexto, escopo e autorização antes de sugerir qualquer verificação técnica.

### Principais capacidades

- Análise de vulnerabilidades em códigos, APIs e aplicações.
- Identificação de ameaças e avaliação de riscos.
- Avaliação de probabilidade, impacto e severidade.
- Análise dos impactos na tríade CIA (Confidencialidade, Integridade e Disponibilidade).
- Orientação sobre correção na causa raiz e validação de vulnerabilidades.
- Uso de referências reconhecidas como **OWASP**, **CWE** e **MITRE ATT&CK** quando aplicáveis.
- Verificação de autorização, escopo e tipo de ambiente antes de orientar testes.

### Arquivos adicionados e modificados

- [`skills/vulnerability-analysis/SKILL.md`](skills/vulnerability-analysis/SKILL.md) — *(adicionado)* roteiro passo a passo da skill de análise de vulnerabilidades.
- [`skills/vulnerability-analysis/README.md`](skills/vulnerability-analysis/README.md) — *(adicionado)* documentação de uso, etapas e exemplos da skill.
- [`agent/knowledge/security-basics.md`](agent/knowledge/security-basics.md) — *(adicionado)* base de conhecimento com conceitos de vulnerabilidade, ameaça, risco, tríade CIA, boas práticas, severidade, OWASP e MITRE ATT&CK.
- [`agent/persona.md`](agent/persona.md) — *(modificado)* acréscimo das diretrizes de postura didática, ética e defensiva em segurança e AppSec.
- [`AGENTS.md`](AGENTS.md) — *(modificado)* registro da base `security-basics.md` e da skill `vulnerability-analysis`.

### Testes realizados

Todos os testes foram executados exclusivamente em ambiente local controlado e simulações educacionais, sem qualquer varredura ou teste contra sistemas externos:

1. **Identificação de SQL Injection em aplicação Python com SQLite:** análise estática de um laboratório CLI local intencionalmente vulnerável com dados fictícios, localizando a interpolação direta de entradas na consulta de autenticação.
2. **Classificação da vulnerabilidade:** mapeamento para **OWASP A03:2021** (*Injection*) e **CWE-89**, além de análise de aplicabilidade no **MITRE ATT&CK** considerando o escopo local.
3. **Avaliação de riscos e tríade CIA:** análise de probabilidade, impacto e severidade e dos efeitos potenciais em **Confidencialidade**, **Integridade** e **Disponibilidade**.
4. **Correção com consultas parametrizadas:** substituição da query montada por string pela função `login_secure()` utilizando placeholders `?` do SQLite.
5. **Validação funcional controlada:** execução direta na função corrigida confirmando autenticação bem-sucedida para dois logins legítimos fictícios, rejeição de senha incorreta e rejeição de entrada manipulada com operadores SQL sem contorno de login.
6. **Simulação de cenário em servidor Ubuntu exposto à internet:** verificação conversacional confirmando que o agente investiga propriedade/autorização formal, escopo, tipo de ambiente, versão do sistema, serviços/portas esperadas, backups e janela de testes antes de recomendar comandos ou ferramentas.

### Tecnologias e referências

- **Tecnologias do laboratório:** Python, SQLite.
- **Referências de segurança:** OWASP, CWE e MITRE ATT&CK.

---

## 🤝 Contribua

Tem uma ideia de skill? Veja [como criar uma skill](skills/README.md) e abra um pull request.

---

## 💬 Sobre este projeto

O DIO Agent foi criado para acompanhar você nos Bootcamps e Formações da DIO. A ideia é simples: aprender na era da IA fica mais fácil quando você tem um mentor disponível a qualquer hora.

Bons estudos, e vem com a gente. 🚀
