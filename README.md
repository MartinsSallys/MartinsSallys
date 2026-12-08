<a name="topo"></a>

# Sallys Martins

`BACKEND · DADOS · INFRA` · **Disponível para vagas**

[Trabalhos](#trabalhos) · [Playground](#playground) · [Estudos](#estudos) · [Sobre & contato](#sobre) · [Currículo ↗](https://martinssallys.github.io/Portfolio/curriculo/)

[![Back-end, dados e sistemas. Capa com o cubo azul do portfólio.](assets/portfolio-cover.svg)](https://martinssallys.github.io/Portfolio/)

Construo **APIs, motores de processamento e pipelines de dados** com Python e SQL.

[Ver trabalhos ↓](#trabalhos) · [Girar o cubo no site ↗](https://martinssallys.github.io/Portfolio/)

**Índice do cubo** · [**01** JAS Easy Path](#jas) · [**02** FUNDEC-RS](#fundec) · [**03** Postais da Parnaíba](#postais) · [**04** BeckGlobal](#beck) · [Stack e trajetória ↓](#sobre)

---

`Python` ✳ `FastAPI` ✳ `PostgreSQL` ✳ `Docker` ✳ `Linux` ✳ `pandas` ✳ `OR-Tools`

<a name="trabalhos"></a>

## Trabalhos selecionados

![Quatro projetos, capturas e notas de engenharia.](assets/portfolio/trabalhos.svg)

[**01** JAS Easy Path](#jas) · [**02** FUNDEC-RS](#fundec) · [**03** Postais da Parnaíba](#postais) · [**04** BeckGlobal](#beck)

<a name="jas"></a>

### 01 / JAS Easy Path

`LOGÍSTICA · HACK BRASIL · EM DESENVOLVIMENTO`

**A rota do dia em _um clique_.**  
O lojista cadastra as entregas e recebe a ordem das paradas calculada pelo motor em Python.

[![Mapa da rota otimizada e painel de entregas do JAS Easy Path](assets/portfolio/jas.webp)](https://martinssallys.github.io/Portfolio/#jas-easy-path)

**Meu papel:** Motor de roteirização e integração com a API  
**Stack:** Python · OR-Tools · FastAPI · React  
`CVRP` otimização com restrições · `3 telas` painel, rota e app do entregador

[Ver código ↗](https://github.com/MartinsSallys/JAS-Easy-Path) · [Abrir projeto no portfólio ↗](https://martinssallys.github.io/Portfolio/#jas-easy-path)

<details>
<summary>Explorar a engenharia do projeto</summary>

O motor organiza as paradas considerando capacidade e janelas de tempo. A API integra o cálculo ao fluxo de entregas. Os testes verificam a sequência da rota, as restrições e o retorno ao depósito.

</details>

---

<a name="fundec"></a>

### 02 / FUNDEC-RS

`DADOS PÚBLICOS · HACKATHON · 2º LUGAR NACIONAL`

**Para onde foi o dinheiro da _reconstrução_ do RS?**  
Um painel no Qlik mostra como os recursos chegaram aos municípios gaúchos após as enchentes de 2024.

[![Painéis Qlik de distribuição geográfica e evolução dos repasses do FUNDEC-RS](assets/portfolio/fundec.webp)](https://martinssallys.github.io/Portfolio/#fundec-rs)

**Meu papel:** ETL e modelo analítico  
**Stack:** Python · pandas · SQLite · Qlik  
`658` repasses · `334` municípios · `23` testes

[Ver código ↗](https://github.com/Nalan27/Hackaton-Excelsior-) · [Abrir projeto no portfólio ↗](https://martinssallys.github.io/Portfolio/#fundec-rs)

<details>
<summary>Explorar a engenharia do projeto</summary>

Usei Python e pandas no pipeline de extração, transformação e carga. O modelo estrela em SQLite permitiu à equipe explorar a distribuição, a cobertura e a evolução mensal dos repasses no Qlik.

</details>

---

<a name="postais"></a>

### 03 / Postais da Parnaíba

`FULL STACK · CLIENTE REAL · MVP`

**Postais da _Parnaíba_**  
Um acervo digital reúne fotografias e crônicas de Parnaíba. O historiador publica e atualiza o conteúdo sem precisar mexer no código.

[![Página inicial do acervo Postais da Parnaíba e versão do site para celular](assets/portfolio/postais.webp)](https://martinssallys.github.io/Portfolio/#postais-parnaiba)

**Meu papel:** Backend, frontend e entrega do painel administrativo  
**Stack:** FastAPI · SQLAlchemy · PostgreSQL · Alembic  
`JWT` autenticação · `CRUD` painel administrativo

[Ver código ↗](https://github.com/MartinsSallys/Postais-da-Parnaiba) · [Abrir projeto no portfólio ↗](https://martinssallys.github.io/Portfolio/#postais-parnaiba)

<details>
<summary>Explorar a engenharia do projeto</summary>

O painel usa uma API REST com autenticação JWT. As migrações ficam no Alembic, e o conteúdo do acervo é persistido em PostgreSQL.

</details>

---

<a name="beck"></a>

### 04 / BeckGlobal

`BACKEND · PROTÓTIPO`

**Uma API _antes_ do domínio.**  
Uma base reutilizável para começar APIs em FastAPI sem reimplementar autenticação, migrações e configuração do banco.

[![Ilustração do estágio de código e documentação OpenAPI do BeckGlobal](assets/portfolio/beck.svg)](https://martinssallys.github.io/Portfolio/#beckglobal)

**Meu papel:** Arquitetura e implementação  
**Stack:** FastAPI · Pydantic · SQLAlchemy · PostgreSQL · Docker  
`6` endpoints · `bcrypt` senhas · `Docker` ambiente

[Ver código ↗](https://github.com/MartinsSallys/BeckGlobal) · [Abrir projeto no portfólio ↗](https://martinssallys.github.io/Portfolio/#beckglobal)

<details>
<summary>Explorar a engenharia do projeto</summary>

O protótipo reúne validação com Pydantic, persistência com SQLAlchemy, migrações Alembic e um ambiente PostgreSQL local em Docker Compose. A documentação OpenAPI ajuda a inspecionar o contrato da API.

</details>

---

<a name="playground"></a>

## Backend Playground

[![Console do Backend Playground: envie um GET, explore o JSON.](assets/portfolio/playground.svg)](https://martinssallys.github.io/Portfolio/#api)

Escolha uma resposta para abrir o JSON publicado com o site. Para enviar a requisição pelo console e ver o resultado na tela, [abra o Playground ↗](https://martinssallys.github.io/Portfolio/#api).

| Método | Respostas do portfólio |
| :--- | :--- |
| `GET` | [Projetos ↗](https://martinssallys.github.io/Portfolio/api/v1/projects.json) |
| `GET` | [Perfil ↗](https://martinssallys.github.io/Portfolio/api/v1/profile.json) |
| `GET` | [Stack ↗](https://martinssallys.github.io/Portfolio/api/v1/skills.json) |

---

<a name="estudos"></a>

## Estudos & experimentos

![Estudos e experimentos: escopo pequeno, limites documentados.](assets/portfolio/estudos.svg)

| | Estudo |
| :--- | :--- |
| `E.01` | **[sysmgr-cli ↗](https://github.com/MartinsSallys/sysmgr-cli)** · CLI em Python que lê tempo de atividade e memória diretamente de `/proc`. |
| `E.02` | **[backendGLobal ↗](https://github.com/MartinsSallys/backendGLobal)** · CRUD em memória para praticar contratos HTTP com FastAPI e sete testes. |
| `E.03` | **[MagicScan ↗](https://github.com/MartinsSallys/MagicScan)** · Prova de conceito de scanner offline, interrompida e documentada. |

---

<a name="sobre"></a>

## Sobre & contato

![Sallys Martins. Gosto de entender como as partes se conectam e de deixar essas decisões visíveis no código.](assets/portfolio/sobre.webp)

**O que faço:** APIs, pipelines de dados e infraestrutura em Linux. Documento as decisões e os limites dos projetos para facilitar a revisão do código.  
**Formação:** Análise e Desenvolvimento de Sistemas · UniCesumar · 2026–2028 (previsão).  
**Backend & dados:** Python · FastAPI · Pydantic · SQLAlchemy · Alembic · SQL · PostgreSQL · pandas · Qlik.  
**Infra & fluxo:** Linux · Docker Compose · Nginx · pytest · Git · Poetry.

Busco oportunidades júnior e de estágio em backend, engenharia de software e automação, com preferência por remoto.

**Vamos conversar?** [LinkedIn ↗](https://www.linkedin.com/in/sallysmartinsdev/) · [Currículo ↗](https://martinssallys.github.io/Portfolio/curriculo/) · [Portfólio ↗](https://martinssallys.github.io/Portfolio/)

---

<sub>Sallys Martins · <a href="#topo">Voltar ao topo ↑</a></sub>
