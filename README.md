# Portfólio — Lucas Silva Lima

> Protótipo de portfólio pessoal desenvolvido para o entregável da Trilha Front-end | Design de Experiência.

![Prévia da página inicial](prints/home.jpg)

## Sobre o projeto

Este repositório reúne o protótipo do meu portfólio pessoal. Ele foi pensado para apresentar minha trajetória como estudante de Engenharia da Computação, minhas habilidades em desenvolvimento e projetos que construí do banco de dados à interface.

Atualmente, tenho 20 anos e curso o 2º período de Engenharia da Computação. Tenho interesse em desenvolver sistemas úteis, unindo lógica de back-end e interfaces claras para as pessoas que vão utilizá-las.

## Protótipo no Figma

[Abrir o protótipo no Figma](https://www.figma.com/make/VBe5GyYEgG6C5Ffc26BoxY/Portfolio-website-design?t=XyJ3eyyPyWi5cNH5-1)

## Estrutura do portfólio

- **Página inicial:** apresentação, resumo profissional, projetos em destaque e seção “Sobre mim”.
- **Projetos:** cards com acesso às páginas individuais de cada projeto.
- **Página individual:** contexto, tecnologias, desafio e funcionalidades de cada solução.
- **Stacks / habilidades:** tecnologias que utilizo e áreas que estou desenvolvendo.

## Projetos apresentados

### Grupo São Paulo — Plataforma de alocação de imóveis

Sistema completo para uma empresa de alocação de imóveis. O projeto inclui painel administrativo e foi desenvolvido com front-end e back-end, buscando tornar a gestão mais organizada e prática.

### Transágua SGOC — Sistema de Gestão Operacional de Campo

Sistema criado para apoiar a operação de campo da Transágua por meio de três linhas de acesso hierárquico: campo, supervisão e gestão. A solução centraliza o acompanhamento das obras, registros diários, equipes, contratos, ocorrências e consumo de combustível.

Principais funcionalidades apresentadas no protótipo:

- dashboard gerencial com visão consolidada;
- controle de RDOs, equipes e contratos ativos;
- acompanhamento de logística e combustível;
- alertas para ocorrências críticas;
- relatórios de produtividade por contrato.

![Página individual do projeto Transágua SGOC](prints/projeto-transagua.jpg)

## Habilidades

| Tecnologia | Aplicação atual |
| --- | --- |
| Python | APIs, automação, lógica de negócio e banco de dados |
| JavaScript | interfaces dinâmicas, DOM e integração com APIs |
| HTML | estruturação semântica de páginas web |
| CSS | layout responsivo, estilização e interfaces |

Também estou aprofundando meus conhecimentos em React, TypeScript, SQL, Git/GitHub e Node.js.

![Página de habilidades](prints/habilidades.jpg)

## Prints das telas

Os prints utilizados na entrega estão na pasta [`prints`](prints/):

- `home.jpg` — página inicial;
- `projeto-transagua.jpg` — página individual do Transágua SGOC;
- `habilidades.jpg` — página de stacks e habilidades.

---

Desenvolvido por **Lucas Silva Lima**.

## Código React e execução

O projeto também inclui a implementação React na pasta `src`. Para executá-lo, instale Node.js e pnpm e rode:

```bash
pnpm install
pnpm dev
```

Abra o endereço informado no terminal. O projeto usa React Router para navegação, Tailwind para componentes de interface, Context para compartilhar o tema e `localStorage` para guardar a preferência. Na página Habilidades, a API pública do GitHub fornece dados do perfil.

## Organização e reflexão

As páginas ficam em `src/pages`, os componentes reutilizáveis em `src/components`, as requisições em `src/services`, o contexto em `src/contexts` e os hooks em `src/hooks`.

Separar páginas, componentes e serviços facilita encontrar e alterar o código. Os componentes podem ser reaproveitados em diferentes páginas, e a comunicação com a API fica concentrada em um lugar, o que torna a manutenção mais simples conforme o projeto cresce.

[Ver o portfólio publicado](https://portifolio-ten-chi-63.vercel.app/)
