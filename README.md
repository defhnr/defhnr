<h1 align="center">Carlos Henrique</h1>

<p align="center">
  <strong>Suporte técnico, redes e automação</strong><br>
  Estudante de Engenharia de Software
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/henriquecirilo/">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="#projetos-em-destaque">Projetos em destaque</a>
</p>

Atuo em suporte técnico, com atividades de monitoramento, diagnóstico de conectividade e redes FTTH. Neste espaço, reúno projetos que partem de problemas da operação e exploram como o código pode apoiar o atendimento e a análise de rede.

## Minha atuação

| Área | Experiência e prática |
|---|---|
| **Suporte técnico** | Investigação de problemas, orientação ao usuário e documentação de procedimentos. |
| **Redes e NOC** | Monitoramento, diagnóstico de conectividade e acompanhamento de equipamentos e redes FTTH. |
| **Automação** | Projetos com Python, JavaScript, APIs HTTP e integração por MCP. |
| **Desenvolvimento** | Organização de requisitos, Git/GitHub, testes e documentação, com apoio de ferramentas de IA. |

## Projetos em destaque

### [Auto-Viabilidade — FTTH Lab](https://github.com/defhnr/Auto-Viabilidade)

[![Capa do Auto-Viabilidade: mapa e percurso de fibra](https://raw.githubusercontent.com/defhnr/Auto-Viabilidade/main/docs/cover.svg)](https://github.com/defhnr/Auto-Viabilidade)

Uma CTO pode estar perto em linha reta e exigir um caminho muito maior pelas ruas. O projeto explora essa diferença para comparar percursos, verificar portas livres e gerar uma ficha de viabilidade.

**O que o projeto demonstra:**

- Modelagem das ruas como grafo e cálculo de caminhos com Dijkstra.
- Seleção de CTOs por percurso estimado e disponibilidade confirmada.
- Nova conferência da porta antes da cópia da ficha.
- Interface em HTML, CSS e JavaScript, com servidor MCP opcional em Python.
- Testes automatizados, integração contínua e documentação do problema e da solução.

A edição pública usa dados fictícios e funciona sem credenciais ou acesso a sistemas da empresa.

**[Explorar o projeto](https://github.com/defhnr/Auto-Viabilidade)** · **[Ler o estudo de caso](https://github.com/defhnr/Auto-Viabilidade/blob/main/docs/CASE_STUDY.md)**

### [UPChat Analytics — Laboratório de atendimentos](https://github.com/defhnr/UPChat-Analytics)

[![Capa do UPChat Analytics: conversas e gráficos](https://raw.githubusercontent.com/defhnr/UPChat-Analytics/main/docs/cover.svg)](https://github.com/defhnr/UPChat-Analytics)

Transformar conversas em indicadores exige separar bots, atendimentos humanos e negociações sem confirmação. Este laboratório apresenta motivos de contato, canais e resultados comerciais com regras que podem ser conferidas.

**O que o projeto demonstra:**

- Validação de registros, deduplicação e separação de versões conflitantes.
- Classificação da primeira demanda explícita do cliente, com sinalização para revisão.
- Filtros combinados por mês, canal e cidade, com gráficos e exportação CSV.
- Processamento de JSON no navegador, testes automatizados e integração contínua.

A demonstração usa dados inteiramente fictícios. O código público não se conecta à API operacional do UPChat.

**[Abrir o painel](https://defhnr.github.io/UPChat-Analytics/)** · **[Código e estudo de caso](https://github.com/defhnr/UPChat-Analytics)**

### [Huawei MA5800-X7 — Virtual Lab](https://github.com/defhnr/huawei-x7-lab)

[![Capa do Huawei X7 Lab: OLT e terminal de estudo](https://raw.githubusercontent.com/defhnr/huawei-x7-lab/main/docs/cover.svg)](https://github.com/defhnr/huawei-x7-lab)

Laboratório local em Python para praticar configuração GPON/FTTH pela CLI simulada da MA5800-X7, começando com um cenário sem clientes provisionados.

**O que o projeto demonstra:**

- CLI com modos, ajuda contextual e comandos de provisionamento GPON.
- Acesso SSH local com AsyncSSH e persistência em SQLite.
- Bancada virtual com falhas, diagnóstico, checkpoints e restauração.
- Testes de CLI, persistência e sessão SSH incluídos no projeto.

**Em desenvolvimento:** a CLI é parcial e pode divergir do equipamento e das aulas. Não gera tráfego GPON, OMCI ou PPPoE real e não possui vínculo oficial com Huawei ou FiberSchool.

**[Código e guia de uso](https://github.com/defhnr/huawei-x7-lab)** · **[Limitações conhecidas](https://github.com/defhnr/huawei-x7-lab#testes-e-limitações)**

## Formação e estudos

- Graduação em **Engenharia de Software** em andamento.
- Estudos de redes orientados ao **CCNA**.
- Prática em APIs, automação e desenvolvimento a partir de situações de suporte.

<details>
<summary><strong>English overview</strong></summary>

I'm Carlos Henrique, a technical support professional and Software Engineering student. My work includes network monitoring, connectivity troubleshooting and FTTH operations.

This portfolio features projects connecting support workflows, networking and automation with Python, JavaScript and APIs. The FTTH lab demonstrates street routing and free-port checks. The support analytics lab explores rule-based classification, duplicate auditing and commercial indicators. Both public editions use synthetic data and include automated tests. The Huawei CLI lab adds a local Python simulator with SSH and SQLite; it is in development and does not generate real GPON traffic.

</details>
