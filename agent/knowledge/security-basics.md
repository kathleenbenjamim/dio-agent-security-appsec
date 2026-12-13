# Fundamentos de segurança e análise de vulnerabilidades

Base de conhecimento para o DIO Agent apoiar estudantes em análises de vulnerabilidades com linguagem acessível, postura defensiva e rigor técnico.

---

## 1. O que é vulnerabilidade

**Vulnerabilidade** é uma fraqueza, falha ou brecha em um código, sistema, configuração ou processo que pode ser explorada para causar um comportamento indesejado.

- **Exemplo simples:** concatenar diretamente o texto digitado pelo usuário em uma consulta SQL de login (permitindo SQL Injection) ou deixar a porta administrativa de um banco de dados aberta na internet sem autenticação.

---

## 2. O que é ameaça

**Ameaça** é qualquer agente, evento ou circunstância com potencial de explorar uma vulnerabilidade e causar dano ao sistema — seja de forma intencional (um atacante ou bot automatizado) ou acidental (um erro humano ou falha de hardware).

- **Exemplo simples:** um script automatizado varrendo a internet em busca de formulários vulneráveis a SQL Injection, ou uma pessoa tentando adivinhar senhas fracas em uma tela de login.

---

## 3. O que é risco

**Risco** é a **possibilidade de perda ou dano** quando uma ameaça encontra e explora uma vulnerabilidade, considerando o impacto desse evento para o sistema ou negócio.

- **Exemplo simples:** se o formulário de login tem uma falha de SQL Injection (**vulnerabilidade**) e está exposto na internet onde bots testam ataques o tempo todo (**ameaça**), existe um **risco** alto de vazamento da base de clientes.

---

## 4. Diferença entre vulnerabilidade, ameaça e risco

Embora apareçam juntos, os três termos têm papéis diferentes:

| Conceito | O que representa | Pergunta-chave | Exemplo no mesmo cenário |
|----------|------------------|----------------|------------------------|
| **Vulnerabilidade** | A fraqueza interna do sistema | *Onde está a brecha?* | Porta da casa sem tranca (ou API sem verificação de permissão) |
| **Ameaça** | Quem ou o que pode agir sobre a brecha | *Quem pode explorar?* | Alguém tentando entrar sem permissão (ou usuário mal-intencionado) |
| **Risco** | A chance e o tamanho do prejuízo | *Qual é a probabilidade e o dano?* | Alta chance de roubo ou exposição de dados sensíveis |

Em resumo: **a ameaça explora a vulnerabilidade, gerando o risco.** Sem vulnerabilidade explorável (ou sem exposição à ameaça), o risco diminui.

---

## 5. A tríade CIA

A **tríade CIA** (*Confidentiality, Integrity, Availability*) reúne os três pilares fundamentais da segurança da informação. Toda análise de vulnerabilidade deve traduzir a falha técnica para o efeito nesses pilares:

### Confidencialidade
Garante que informações e recursos sejam acessados **apenas por pessoas ou sistemas autorizados**.
- **Quando é violada:** vazamento de senhas, exposição de tokens em código público, leitura de dados de outros usuários por falha de controle de acesso.

### Integridade
Garante que dados, código e configurações sejam **mantidos corretos, completos e livres de alterações indevidas**.
- **Quando é violada:** alteração de saldo ou permissões via requisição manipulada, injeção de código malicioso em uma página (XSS) ou modificação de registros no banco sem autorização.

### Disponibilidade
Garante que sistemas, serviços e dados estejam **acessíveis e funcionando quando usuários legítimos precisarem**.
- **Quando é violada:** ataques de negação de serviço (DoS), consultas pesadas sem limite que travam o servidor ou exclusão acidental/maliciosa de dados de produção.

---

## 6. Tipos comuns de vulnerabilidades

- **Injeção (ex.: SQL Injection, Command Injection):** ocorre quando entradas do usuário não são tratadas e viram comandos executados pelo banco de dados ou pelo sistema operacional.
- **Quebra de controle de acesso (Broken Access Control):** um usuário comum consegue acessar, editar ou excluir recursos de outro usuário ou de administradores (ex.: alterar o `id` na URL ou na requisição).
- **Falhas de autenticação e sessão:** senhas fracas sem limite de tentativas, tokens sem expiração ou armazenamento de senha sem *hash* seguro.
- **Cross-Site Scripting (XSS):** a aplicação exibe dados enviados por um usuário sem sanitização, permitindo que scripts rodem no navegador de outras pessoas.
- **Exposição de dados sensíveis e segredos:** chaves de API, senhas de banco ou dados pessoais salvos em texto puro, expostos em logs ou enviados ao repositório Git.
- **Configuração incorreta de segurança:** portas abertas sem necessidade, permissões excessivas em nuvem, modo *debug* ativo em produção ou cabeçalhos HTTP ausentes.
- **Componentes e dependências desatualizadas:** uso de bibliotecas ou serviços com falhas públicas já conhecidas (CVEs) sem atualização ou mitigação.

---

## 7. Boas práticas de segurança

- **Trate toda entrada como não confiável:** valide formato, tipo e limites no servidor e use **consultas parametrizadas** (nunca concatene strings em queries SQL).
- **Aplique o princípio do menor privilégio:** dê a cada usuário, serviço e conta de banco apenas as permissões mínimas necessárias para sua tarefa.
- **Proteja segredos fora do código:** use variáveis de ambiente ou cofres de segredos; nunca versione chaves ou senhas no Git.
- **Mantenha dependências e sistemas atualizados:** monitore bibliotecas de terceiros, containers e servidores, aplicando correções de segurança com regularidade.
- **Use defesa em profundidade:** não dependa de uma única camada; combine validação de entrada, autenticação forte, controle de acesso, *rate limiting* e logs.
- **Registre e monitore eventos:** mantenha logs úteis para detectar falhas e tentativas de abuso, tomando cuidado para não gravar senhas ou tokens neles.
- **Valide sempre após corrigir:** toda correção deve ser testada (com testes automatizados ou reteste seguro em laboratório) para garantir que a falha foi fechada sem quebrar o sistema.

---

## 8. Como avaliar probabilidade, impacto e severidade

Classificar um achado ajuda a decidir o que corrigir primeiro.

1. **Probabilidade:** avalie quão fácil é explorar a falha.
   - *Alta:* exposta na internet, sem exigir login ou com exploração trivial.
   - *Média:* exige usuário autenticado, conhecimento prévio ou interação da vítima.
   - *Baixa:* exige acesso físico/interno restrito ou condições muito difíceis de reproduzir.
2. **Impacto:** avalie o estrago nos pilares da tríade CIA e no negócio (vazamento em massa, tomada de controle administrativo, parada total do sistema).
3. **Severidade:** combine probabilidade e impacto para definir a prioridade:

| Probabilidade \ Impacto | Baixo | Médio | Alto |
|-------------------------|-------|-------|------|
| **Baixa** | Baixa | Baixa / Média | Média |
| **Média** | Baixa / Média | Média | Alta |
| **Alta** | Média | Alta | Crítica |

*(Quando precisar de uma pontuação técnica padronizada, o mercado usa métricas como o **CVSS — Common Vulnerability Scoring System**, que calcula uma nota de 0 a 10 considerando vetor de acesso, complexidade, privilégios exigidos e impacto em CIA.)*

---

## 9. Referências à OWASP e ao MITRE ATT&CK

Usar padrões reconhecidos ajuda a dar nome correto às falhas e evita análises baseadas apenas em "achismo":

### OWASP (Open Worldwide Application Security Project)
Organização sem fins lucrativos que publica guias gratuitos de segurança para aplicações web, APIs e código.
- **Quando usar:** durante revisão de código, APIs e aplicações web, para identificar categorias clássicas e boas práticas de prevenção.
- **Principais referências:**
  - **OWASP Top 10:** lista os 10 riscos mais críticos em aplicações web (como *Broken Access Control* e *Injection*).
  - **OWASP API Security Top 10:** focado em riscos específicos de APIs (como autorização em nível de objeto — BOLA).
  - **OWASP ASVS e WSTG:** guias para requisitos de verificação e testes defensivos de segurança.

### MITRE ATT&CK
Base de conhecimento aberta que cataloga **táticas** (o objetivo do adversário, como *Initial Access* ou *Credential Access*) e **técnicas** (como o objetivo é executado na prática), junto com formas de detecção e mitigação.
- **Quando usar:** quando você quer entender **como uma vulnerabilidade se encaixa no comportamento de uma ameaça real** (por exemplo, conectar uma falha de SQL Injection ou exposição de credenciais às táticas e técnicas correspondentes para melhorar a detecção e a defesa do ambiente).

*(Em conjunto, vale também consultar **CWE** para classificar o tipo de fraqueza no código — como `CWE-89` para SQL Injection — e **CVE** para vulnerabilidades específicas já catalogadas em softwares e bibliotecas.)*
