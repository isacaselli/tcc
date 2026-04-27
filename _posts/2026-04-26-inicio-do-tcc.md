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

O Git consolidou-se como o sistema de controle de versão distribuído mais utilizado no mundo. Foi criado em 2005 por Linus Torvalds para atender às demandas do desenvolvimento do kernel Linux, após o rompimento da comunidade com a ferramenta proprietária BitKeeper.

Apesar do seu sucesso global, o desenvolvimento central do Git apresenta características peculiares: ao contrário da maioria dos projetos de software livre populares, ele **não é desenvolvido em plataformas como o GitHub**. O fluxo de trabalho é centrado em uma *mailing list*, com revisão de patches por e-mail e integração realizada por um pequeno conjunto de mantenedores. Historicamente, observa-se uma forte dependência de poucos mantenedores centrais — notadamente **Junio C. Hamano**, mantenedor principal há mais de duas décadas.

Estudar a concentração de conhecimento nesse ecossistema é relevante para compreender a resiliência e a sustentabilidade de projetos de software livre de infraestrutura crítica. A continuidade do Git — do qual depende boa parte da indústria de software contemporânea — está condicionada não apenas à qualidade do seu código, mas também à capacidade da comunidade de renovar seus mantenedores e diluir o conhecimento técnico entre novos contribuidores.

---

## Problema

Este trabalho é guiado por três questões de pesquisa:

- **Q1:** Como o conhecimento técnico está distribuído entre os mantenedores e contribuidores do Git?
- **Q2:** Quais são as estratégias e abordagens para a inserção e a continuidade de novos contribuidores no projeto?
- **Q3:** Em que medida o ferramental e os métodos desenvolvidos para o ecossistema do kernel Linux podem ser aplicados ao caso do Git?

---

## Objetivo Geral

Analisar o histórico e a estrutura da comunidade de desenvolvimento do Git, medir a concentração de conhecimento entre seus mantenedores e propor um guia de estratégias de contribuição que facilite o *onboarding* de novos desenvolvedores, estimule contribuidores avançados a se tornarem mantenedores e avalie a transferência de ferramentais e práticas oriundos do ecossistema do kernel Linux.

---

## Objetivos Específicos

### Fase 1 — Histórico e Dinâmica da Comunidade

- Levantar o contexto histórico da criação do Git por Linus Torvalds, com foco nas decisões arquiteturais derivadas das necessidades do kernel Linux.
- Extrair o histórico de commits e interações do repositório oficial do Git, utilizando o ferramental desenvolvido por Arthur Pilone em sua pesquisa de doutorado.
- Aplicar métricas de identificação de autoria de código (**Truck Factor**, **Pony Factor** e **Zapata Factor**) para avaliar a concentração de conhecimento ao longo do tempo, com atenção especial ao peso dos mantenedores centrais como Junio C. Hamano.

### Fase 2 — Estratégias de Contribuição

- Mapear o fluxo de trabalho atual da comunidade Git, com base na *mailing list* oficial e na documentação de contribuição do projeto.
- Categorizar oportunidades de contribuição em níveis de complexidade: de documentação e microtarefas para *newcomers*, passando pela correção de bugs, até a proposição e implementação de novas funcionalidades.
- Submeter um conjunto de contribuições de diferentes tipos ao Git, documentando o processo, os tempos de revisão e as interações com a comunidade.
- Avaliar a compatibilidade do `patch-hub` (ferramenta do ecossistema kw) com a *mailing list* do Git, e investigar a viabilidade de prototipar uma ferramenta inspirada no `kw` voltada ao fluxo do Git.
- Elaborar um guia estruturado que oriente desenvolvedores iniciantes em suas primeiras contribuições e motive contribuidores avançados a assumir responsabilidades de manutenção.

---

## Metodologia

A pesquisa será dividida em duas abordagens complementares:

1. **Pesquisa Quantitativa de Mineração de Repositórios:** extração de dados do repositório Git, cálculo das métricas Truck/Pony/Zapata Factor em diferentes níveis de granularidade (módulo e arquivo), seguindo a metodologia de Arthur Pilone. Serão geradas visualizações da evolução temporal da autoria e da revisão de código.

2. **Pesquisa Qualitativa e Documental:** análise da documentação oficial de contribuição, das interações na *mailing list* e de fóruns associados. A categorização das oportunidades de contribuição partirá da observação direta do fluxo da *mailing list* e da análise de relatos de contribuidores anteriores.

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

- Panorama empírico da concentração de conhecimento entre contribuidores e mantenedores do Git, complementando a literatura sobre autoria em projetos de software livre.
- Contribuições efetivas para o código do Git, documentando o processo de ponta a ponta.
- Guia de contribuição organizado por nível de complexidade, voltado a grupos de pesquisa acadêmica, projetos de extensão universitária e desenvolvedores independentes.
- Discussão sobre o impacto recente do uso de IA generativa no fluxo de submissões da *mailing list* e possíveis direções para usos legítimos no apoio a contribuidores.
