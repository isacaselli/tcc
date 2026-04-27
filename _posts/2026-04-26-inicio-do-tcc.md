---
title: "Proposta do TCC: Caracterização da Comunidade Git"
date: 2026-04-26 12:00:00 -0300
categories: [Progresso]
tags: [proposta, planejamento, git, truck-factor]
description: Submissão da proposta do TCC — análise de concentração de conhecimento e estratégias de contribuição na comunidade Git.
---

## Título

**Caracterização da Comunidade Git: Análise de Concentração de Conhecimento e Estratégias de Contribuição**

Orientadores: Paulo Meirelles, Lucas Oshiro e Arthur Pilone (IME-USP)

---

## Introdução

O Git consolidou-se como o sistema de controle de versão distribuído mais utilizado no mundo. Foi criado em 2005 por Linus Torvalds para atender às demandas específicas do desenvolvimento do kernel Linux, guiado pelas suas necessidades de gestão técnica e de fluxo de trabalho distribuído, após o rompimento da comunidade com a ferramenta proprietária BitKeeper.

Apesar de seu sucesso global e da vasta comunidade de usuários, o desenvolvimento central do Git apresenta características peculiares. Ao contrário da maioria dos projetos de software livre populares atualmente, ele não é desenvolvido em plataformas como o GitHub: o fluxo de trabalho é centrado em uma *mailing list*, com revisão de patches por e-mail e integração realizada por um pequeno conjunto de mantenedores. Historicamente, observa-se uma forte dependência de poucos mantenedores centrais, notadamente **Junio C. Hamano**, que assumiu a manutenção do projeto pouco após sua criação e continua como mantenedor principal há mais de duas décadas.

Estudar a concentração de conhecimento neste ecossistema (por meio de métricas como Truck, Pony ou Zapata Factor) [Avelino et al., 2016; Zazworka et al., 2010; Orrei et al., 2023] é relevante para compreender a resiliência e a sustentabilidade de projetos de software livre de infraestrutura crítica. A continuidade de um projeto como o Git, do qual depende boa parte da indústria de software contemporânea, está condicionada não apenas à qualidade do seu código, mas também à capacidade da comunidade de renovar seus mantenedores e de diluir o conhecimento técnico entre novos contribuidores.

Vale notar que a comunidade acadêmica brasileira, e o IME-USP em particular, têm uma tradição consolidada de pesquisa e contribuição ao kernel Linux, projeto que compartilha com o Git muitas características: o mesmo criador, um modelo de governança centrado em *mailing list* e fluxos de revisão de patches semelhantes. Em torno do desenvolvimento do kernel, surgiram no IME-USP ferramentas como o `kw` (Kernel Workflow) e o `patch-hub`, que automatizam ou auxiliam diferentes etapas do trabalho de contribuidores e mantenedores. A semelhança entre os projetos do kernel Linux e do Git sugere que parte desse ferramental e dos métodos de pesquisa aplicados ao kernel Linux pode ser adaptada ao contexto do Git, ampliando o impacto deste trabalho para além da análise descritiva.

---

## Fundamentação

A literatura de engenharia de software acumulou, nas últimas duas décadas, um corpo significativo de trabalhos sobre concentração de autoria e suas implicações para a manutenibilidade de projetos. Métricas como o Truck Factor [Avelino et al., 2016; Zazworka et al., 2010] e o Pony Factor [Orrei et al., 2023] buscam quantificar o número mínimo de desenvolvedores cuja saída comprometeria a continuidade do projeto. Em seu doutorado do IME-USP, Arthur Pilone realizou um estudo recente que mostra que essas métricas, quando calculadas apenas em nível de projeto, ocultam nuances importantes da distribuição real de autoria em projetos de software livre de grande porte. Em um artigo submetido a uma conferência internacional (em processo de revisão duplo-cego, não podendo ser citado neste momento), ao analisar 80 projetos relevantes, Arthur Pilone identificou que a maioria dos submódulos é mantida por um único contribuidor, mesmo em projetos que apresentam um Pony Factor agregado considerado saudável.

Esse trabalho fornece tanto a base metodológica quanto o ferramental para a primeira fase deste TCC, que consiste em replicar e aprofundar a análise para o caso específico do Git. Diferentemente da maioria dos projetos analisados no estudo de Arthur Pilone, o Git apresenta um modelo de governança e revisão muito particular, com forte centralização no mantenedor principal e fluxo de patches via *mailing list*: características que tornam o caso especialmente interessante para investigar como o modelo de contribuição se relaciona com a distribuição de autoria ao longo do tempo.

A documentação oficial do projeto, em particular o tutorial *Hacking Git* [git.github.io/Hacking-Git], o documento *Submitting Patches* [git-scm.com/docs/SubmittingPatches] e o conjunto de arquivos em *Documentation* [github.com/git/git], descreve as convenções da comunidade e o fluxo esperado de envio e revisão de patches. Além disso, livros como *Pro Git* [Chacon & Straub, 2014] e *Version Control with Git* [Loeliger & McCullough, 2022] fornecem o contexto técnico necessário para compreender as escolhas arquiteturais do projeto, especialmente os aspectos relacionados ao modelo de objetos internos do Git.

Outra frente de trabalho desta proposta de TCC é o ferramental de apoio a contribuidores e mantenedores em projetos com fluxos baseados em *mailing list*, como o Git. No IME-USP, esse ecossistema inclui o `kw` (Tadokoro et al., 2025), um *Developer Automation Workflow System* (DAWS) que unifica tarefas como compilação, deploy e verificação de estilo no desenvolvimento para o kernel Linux, e o `patch-hub`, subprojeto do `kw` que facilita a revisão de séries de patches arquivadas em lore.kernel.org. Como essas ferramentas operam sobre artefatos (patches, mailing lists, scripts de estilo) com equivalentes diretos no Git, é razoável investigar seu reaproveitamento.

---

## Problema

Inicialmente, estamos guiando este trabalho baseado nas seguintes questões:

- **Q1:** Como o conhecimento técnico está distribuído entre os mantenedores e contribuidores do sistema de controle de versão Git?
- **Q2:** Quais são as estratégias e abordagens para a inserção e a continuidade de novos contribuidores no projeto?
- **Q3:** Em que medida o ferramental e os métodos desenvolvidos para o ecossistema do kernel Linux podem ser aplicados ao caso do Git?

---

## Objetivo Geral

Analisar o histórico e a estrutura da comunidade de desenvolvimento do Git, medir a concentração de conhecimento entre seus mantenedores e propor um guia de estratégias de contribuição que facilite o *onboarding* de novos desenvolvedores, estimule contribuidores avançados a se tornarem mantenedores e avalie a transferência de ferramentais e práticas oriundos do ecossistema do kernel Linux.

---

## Objetivos Específicos

### Fase 1 — Histórico e Dinâmica da Comunidade

- Levantar o contexto histórico da criação do Git por Linus Torvalds, com foco nas decisões arquiteturais e de gestão técnica derivadas das necessidades do kernel do Linux. Esse levantamento será conduzido em diálogo com pesquisadores do grupo de sistemas de software do IME-USP, envolvidos com o kernel Linux e o Git, em particular, com David Tadokoro e Lucas Oshiro.
- Extrair o histórico de commits e de interações do repositório oficial do Git, utilizando o ferramental desenvolvido por Arthur Pilone em sua pesquisa de doutorado.
- Aplicar métricas de identificação de autoria de código (**Truck Factor**, **Pony Factor** e **Zapata Factor**) para avaliar a concentração de conhecimento ao longo do tempo, replicando a metodologia dos estudos de Arthur Pilone e aprofundando a análise no caso específico do Git, com atenção especial ao peso dos mantenedores centrais, como Junio C. Hamano.

### Fase 2 — Estratégias de Contribuição

- Mapear o fluxo de trabalho atual da comunidade Git, com base na *mailing list* oficial e na documentação de contribuição do projeto.
- Categorizar as oportunidades de contribuição em níveis de complexidade, partindo de tarefas de documentação e microtarefas para *newcomers*, passando pela correção de bugs, até a proposição e implementação de funcionalidades mais substanciais: como a adição de um novo subcomando, à semelhança do trabalho realizado por Lucas Oshiro durante o GSoC 2025.
- Submeter um conjunto de contribuições de diferentes tipos ao Git, documentando o processo, os tempos de revisão e as interações com a comunidade.
- Avaliar quais ferramentas e estudos do ecossistema do kernel Linux são aplicáveis ao contexto do Git. Em particular, investigar a compatibilidade do `patch-hub` (que opera sobre arquivos de *mailing list* e seria, em princípio, transferível para a lista do Git), e a viabilidade de prototipar uma ferramenta inspirada no `kw`, mas voltada ao fluxo do Git, automatizando tarefas como configuração do ambiente de envio de patches, verificação de estilo de código, identificação de revisores e acompanhamento de séries de patches.
- Elaborar um guia estruturado que oriente desenvolvedores iniciantes em suas primeiras contribuições ao projeto e motive contribuidores avançados a assumir responsabilidades de manutenção.

---

## Metodologia

A pesquisa será dividida em duas abordagens complementares:

1. **Pesquisa Quantitativa de Mineração de Repositórios:** Para a **Fase 1**, será realizado um estudo empírico com a extração de dados a partir do repositório do Git. Serão utilizados scripts e ferramentas de análise para o cálculo das métricas de Truck/Pony/Zapata Factor em diferentes níveis de granularidade (módulo e arquivo) seguindo a metodologia do trabalho supracitado de Arthur Pilone. Pretende-se gerar visualizações que ilustrem a evolução temporal da autoria e da revisão de código, com atenção particular às partes de maior conhecimento.

2. **Pesquisa Qualitativa e Documental:** Para a **Fase 2**, será realizada uma análise da documentação oficial de contribuição do Git, das interações na *mailing list* e de fóruns de discussão associados ao projeto. A categorização das oportunidades de contribuição partirá tanto da observação direta do fluxo da *mailing list* quanto da análise dos relatos de contribuidores anteriores, incluindo o material disponibilizado por Tavares (2019) sobre seus primeiros passos no projeto. Com base nesse mapeamento, será estruturado um guia de contribuição organizado por nível de complexidade, do básico ao avançado.

---

## Cronograma (8 meses)

| Atividade | M1 | M2 | M3 | M4 | M5 | M6 | M7 | M8 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Revisão da literatura e estudo do ferramental | X | X | | | | | | |
| Levantamento histórico e contextualização | X | X | | | | | | |
| Extração de dados e cálculo das métricas | | X | X | X | | | | |
| Análise dos resultados da Fase 1 | | | | X | X | | | |
| Mapeamento do fluxo de contribuição (Fase 2) | | | | | X | X | | |
| Submissão de contribuições ao Git (Fase 2) | | | | | X | X | X | |
| Elaboração do guia de contribuição (Fase 2) | | | | | | X | X | |
| Redação da monografia | | | | X | X | X | X | X |
| Revisão final e correções | | | | | | | | X |

---

## Resultados Esperados

Espera-se que este trabalho forneça um panorama empírico da concentração de conhecimento entre contribuidores e mantenedores do Git, complementando a literatura existente sobre a concentração de autoria em projetos de software livre por meio da análise de um caso particular de grande relevância prática. Para a Fase 2, espera-se produzir contribuições efetivas para o código do Git e, simultaneamente, mapear as rotas de contribuição em um artefato a ser utilizado por grupos de pesquisa acadêmica, por projetos de extensão universitária ou por desenvolvedores independentes interessados em colaborar com o projeto. Como subproduto, pretende-se discutir o impacto recente do uso de modelos de IA generativa no fluxo de submissões da *mailing list* e identificar possíveis direções para usos legítimos da IA no apoio a contribuidores (sempre dentro dos limites estabelecidos pela política do projeto sobre conteúdo gerado por IA, sem colidir com ela).

---

## Referências

Avelino, G., Passos, L., Hora, A., & Valente, M. T. (2016). A novel approach for estimating Truck Factors. *24th International Conference on Program Comprehension (ICPC)*.

Chacon, S., & Straub, B. (2014). *Pro Git* (2ª ed.). Apress. Disponível em: <https://git-scm.com/book/en/v2>

FLUSP. *FLOSS at USP — Documentation and Tutorials*. Disponível em: <https://flusp.ime.usp.br>

Git Project. *Documentation*. Disponível em: <https://github.com/git/git/tree/master/Documentation>

Git Project. *Hacking Git*. Disponível em: <https://git.github.io/Hacking-Git>

Git Project. *SubmittingPatches*. Disponível em: <https://git-scm.com/docs/SubmittingPatches>

Kworkflow Project. *kw — Kernel Workflow*. Disponível em: <https://kworkflow.org>

Kworkflow Project. *patch-hub*. Disponível em: <https://github.com/kworkflow/patch-hub>

Loeliger, J., & McCullough, M. (2022). *Version Control with Git* (3ª ed.). O'Reilly Media.

Orrei, V., Raglianti, M., Nagy, C., & Lanza, M. (2023). Contribution-based firing of developers? *31st Joint European Software Engineering Conference and Symposium on the Foundations of Software Engineering (ESEC/FSE)*.

Raymond, E. S. (1999). The Cathedral and the Bazaar. *Knowledge, Technology & Policy*, 12(3), 23–49.

Tadokoro, D. et al. (2025). Kworkflow: A Linux kernel Developer Automation Workflow System. *Simpósio Brasileiro de Engenharia de Software (SBES)*.

Tavares, M. B. (2019). *Improving Parallelism in git-grep*. Trabalho de Conclusão de Curso, IME-USP. Disponível em: <https://bccdev.ime.usp.br/tccs/2019/mtb>

Tavares, M. B. (2022). *Parallelizing Git Checkout: a case study of I/O parallelism on desktop applications*. Dissertação de Mestrado, IME-USP. Disponível em: <https://www.teses.usp.br/teses/disponiveis/45/45134/tde-31082022-210254/pt-br.html>

Tavares, M. B. *First steps contributing to Git*. Disponível em: <https://matheustavares.dev/posts/first-steps-contributing-to-git>

Zazworka, N., Stapel, K., Knauss, E., Shull, F., Basili, V. R., & Schneider, K. (2010). Are developers complying with the process: an XP study. *4th International Symposium on Empirical Software Engineering and Measurement (ESEM)*.
