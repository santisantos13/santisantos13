<div align="center">

<img src="assets/banner.svg" alt="Santhiago Figueiredo, desenvolvedor em formação, disponível para estágio" width="100%" />

<a href="https://santisantos13.github.io/portfolio/"><img src="https://img.shields.io/badge/Portf%C3%B3lio-9AA6FF?style=for-the-badge&logoColor=12141C&labelColor=12141C" alt="Portfólio" /></a>
<a href="https://www.linkedin.com/in/santsantos/"><img src="https://img.shields.io/badge/LinkedIn-9AA6FF?style=for-the-badge&logo=linkedin&logoColor=12141C&labelColor=12141C" alt="LinkedIn" /></a>
<a href="mailto:santiagosantos2021@gmail.com"><img src="https://img.shields.io/badge/E--mail-9AA6FF?style=for-the-badge&logo=gmail&logoColor=12141C&labelColor=12141C" alt="E-mail" /></a>
<a href="https://santisantos13.github.io/portfolio/historia.html"><img src="https://img.shields.io/badge/Minha%20hist%C3%B3ria-9AA6FF?style=for-the-badge&labelColor=12141C" alt="Minha história" /></a>

</div>

> [!NOTE]
> 🟢 **Buscando estágio em desenvolvimento web ou de software** em Contagem, Betim, Belo Horizonte ou remoto.

Estudante de Análise e Desenvolvimento de Sistemas, com foco em desenvolvimento web e construção de produtos digitais.

---

## Projetos

<img src="https://santisantos13.github.io/portfolio/assets/images/projetos/combinado-painel.webp" alt="Painel do Combinado! no computador: agenda do dia com o próximo cliente em destaque e calendário do mês" width="100%" />

`01` &nbsp; 🟢 No ar · em aquisição de clientes

### [Combinado!](https://combinado.dev.br)

**SaaS de agendamento online para negócios de hora marcada**

Barbearias, salões e estúdios ainda marcam muitos horários por mensagem e ligação. O Combinado! dá a cada negócio um link próprio: o cliente agenda em 4 passos, sem criar conta, e o dono acompanha tudo por um painel que funciona como app no celular. Vendido por assinatura.

- Agendamento em 4 passos, mostrando só horários livres
- Cancelamento pelo link da confirmação, até 2 horas antes
- Painel com agenda do dia, próximo cliente e agendamento manual
- Bloqueios, folgas, pausa de almoço e intervalo entre atendimentos
- Histórico do cliente e marcação de realizado ou faltou
- App instalável com notificação de novo agendamento

<details>
<summary><strong>Como foi construído</strong></summary>

**Regras no banco, não só na tela.** A validação do agendamento (grade de horários, limite de 60 dias, limite por telefone e freio contra robôs) fica em uma função no PostgreSQL. Assim, quem tenta chamar a API direto não consegue pular as regras.

**Segurança em duas camadas.** Políticas de acesso por linha (RLS) e permissões de tabela. Visitantes só conseguem agendar pela função; cada painel só vê os dados da própria loja.

**Cancelamento por token.** Cada agendamento recebe um código aleatório (UUID). Só quem tem o link consegue cancelar, e a tabela nunca fica exposta ao público.

**Avisos em tempo real.** Supabase Realtime atualiza o painel aberto, e uma Edge Function envia notificação push para o celular, mesmo com o app fechado.

Desenvolvido com bastante apoio de IA generativa. Minha parte foi definir o produto e as regras de negócio, organizar o banco no Supabase e testar e revisar cada etapa.

</details>

![HTML](https://img.shields.io/badge/HTML-1E2233?style=flat-square&logo=html5&logoColor=9AA6FF) ![CSS](https://img.shields.io/badge/CSS-1E2233?style=flat-square&logo=css3&logoColor=9AA6FF) ![JavaScript](https://img.shields.io/badge/JavaScript-1E2233?style=flat-square&logo=javascript&logoColor=9AA6FF) ![Supabase](https://img.shields.io/badge/Supabase-1E2233?style=flat-square&logo=supabase&logoColor=9AA6FF) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1E2233?style=flat-square&logo=postgresql&logoColor=9AA6FF)

**[Ver o Combinado! no ar →](https://combinado.dev.br)**

<br>

<table>
<tr>
<td width="50%" valign="top">

<img src="https://santisantos13.github.io/portfolio/assets/images/projetos/ligo-escolha.webp" alt="Tela inicial da LIGO!, onde a pessoa escolhe entre oferecer serviços ou contratar um serviço" width="100%" />

`02` &nbsp; 🟡 Em desenvolvimento · demo com dados fictícios

### LIGO!

**Marketplace que conecta contratantes e prestadores de serviço**

Quem precisa de um serviço descreve o que busca; quem oferece mostra o que sabe fazer. Começa pela área de tecnologia (sites, design, vídeo e conteúdo). Hoje é um front-end navegável: os formulários simulam o envio e ainda não existe servidor nem banco de dados.

- Escolha de perfil: contratar ou oferecer serviços
- Busca por texto, várias categorias e cidade, com resultados na hora
- Filtros guardados na URL, então o botão voltar funciona
- Formulário para publicar uma solicitação de serviço
- Telas de cadastro, login e recuperação de senha (só interface)

<details>
<summary><strong>Como foi construído</strong></summary>

**Dados separados da tela.** Categorias, cidades e anúncios de exemplo ficam em um único arquivo (`dados.js`). Os outros scripts leem dele, então trocar o conteúdo não exige mexer na interface.

**Estado na URL.** A busca usa `URLSearchParams` e a History API: cada filtro vira parte do endereço, que pode ser compartilhado e respeita o botão voltar.

**CSS por assunto.** Um arquivo por parte da página (cabeçalho, anúncios, formulários), sem frameworks e sem etapa de build.

Próximos passos planejados (ainda não implementados): back-end com Node.js e Express, banco PostgreSQL e login de verdade.

</details>

`HTML` `CSS` `JavaScript`

</td>
<td width="50%" valign="top">

<img src="https://santisantos13.github.io/portfolio/assets/images/projetos/lembrei.webp" alt="Lembrei! com tarefas em post-its coloridos nas colunas A definir, Em andamento e Concluídas" width="100%" />

`03` &nbsp; 🟡 Em desenvolvimento

### [Lembrei!](https://github.com/santisantos13/gerenciador-tarefas)

Gerenciador de tarefas estilo kanban, com cara de post-its. Criar, editar, mover entre colunas, definir prioridade e prazo, buscar e filtrar. Tudo fica salvo no navegador.

<details>
<summary><strong>Como foi construído</strong></summary>

"Os dados mandam, a tela só reflete": a lista de tarefas é a fonte da verdade, cada ação salva no `localStorage` e redesenha as colunas. Usa módulos ES, delegação de eventos e o elemento nativo `<dialog>` para o modal.

</details>

`HTML` `CSS` `JavaScript` &nbsp;·&nbsp; [Demo →](https://santisantos13.github.io/gerenciador-tarefas/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="https://santisantos13.github.io/portfolio/assets/images/projetos/gestor-vendas.webp" alt="Gestão do Cachorro-Quente: resumo mensal com faturamento, gastos, lucro e gastos por categoria" width="100%" />

`04` &nbsp; 🔵 Demo publicada

### [Gestor de compras e vendas](https://github.com/santisantos13/cachorro-quente-web)

Controle financeiro de um negócio de cachorro-quente: dias de venda, receitas e gastos por categoria, lucro e resumos diário, semanal e mensal. Exporta CSV e faz backup em JSON.

<details>
<summary><strong>Como foi construído</strong></summary>

Valores guardados em centavos (inteiros) para evitar erros de ponto flutuante. Os dados são validados ao ler e ao restaurar um backup, o texto digitado é escapado antes de ir para o HTML e as datas são montadas por partes para evitar problemas de fuso horário.

</details>

`HTML` `CSS` `JavaScript` &nbsp;·&nbsp; [Demo →](https://santisantos13.github.io/cachorro-quente-web/)

</td>
<td width="50%" valign="top">

`05` &nbsp; 🟣 Trabalho acadêmico em grupo

### Sistema de laboratório

Sistema em Java, no terminal, para laboratórios de enfermagem: agendamento de aulas práticas, solicitação de kits, checklists e controle de estoque, com perfis de professor, equipe, coordenação e aluno.

<details>
<summary><strong>Como foi construído</strong></summary>

Modelado com UML e casos de uso, e organizado em camadas (`model`, `repository`, `service`). Implementa regras de negócio como antecedência mínima de 7 dias, bloqueio de horário duplicado, capacidade da sala e alerta de estoque mínimo.

Feito em equipe de 5 pessoas; atuei no desenvolvimento e na documentação.

</details>

`Java` `UML`

</td>
</tr>
</table>

### Outros projetos

| Projeto | O que faz | Tecnologias |
|---|---|---|
| [Automação de relatório financeiro](https://github.com/santisantos13/automacao-planilhas) | Lê uma planilha com uma aba por mês, trata dados inconsistentes e exporta um relatório consolidado | `Python · pandas · openpyxl` |
| [Gerenciador de estoque](https://github.com/santisantos13/python-stock-manager) | Aplicação de terminal com CRUD de produtos e validação das entradas | `Python` |
| [NexPlay](https://github.com/santisantos13/sistema-cadastro) | Home, login e cadastro de uma loja fictícia de games, só front-end | `HTML · CSS · JavaScript` |
| [exercicios-python](https://github.com/santisantos13/exercicios-python) | Prática de Python organizada por tema, incluindo CRUD com SQLite3 | `Python · SQLite` |

---

## Sobre mim

Trabalhei com logística em uma multinacional do setor de alimentos e, nesse período, tive certeza do que queria: trabalhar com tecnologia. Hoje estudo Análise e Desenvolvimento de Sistemas e aprendo construindo projetos próprios.

Gosto de transformar um problema concreto em um produto que alguém usa. Foi assim com a planilha dos meus ganhos como motorista, que virou automação em Python, e com o Combinado!, que hoje está no ar.

Não consigo ficar parado: estou sempre estudando algo novo, aplicando no que construo e explicando o que aprendi. Uso IA generativa como apoio, e testo e reviso cada parte do que publico.

[Ler minha história completa →](https://santisantos13.github.io/portfolio/historia.html)

---

## Trajetória

<table>
<tr>
<td width="50%" valign="top">

**FORMAÇÃO**

- `Em andamento · previsão 2028` — **Técnico em Análise e Desenvolvimento de Sistemas** · Proz Educação
- `2016 – 2018` — **Técnico em Informática** · Cedaspy, Contagem
- `Concluído em 2021` — **Ensino Médio**

</td>
<td width="50%" valign="top">

**EXPERIÊNCIA**

- `jul/2025 – atual` — **Motorista de aplicativo** · Uber e 99 · autônomo. Atendimento ao público e controle de ganhos, gastos e quilometragem, que deu origem ao projeto de automação em Python.
- `jun/2024 – jun/2025` — **Operador de Empilhadeira** · Grupo Arcor. Movimentação de cargas com atenção aos procedimentos de segurança.
- `mar/2023 – jun/2024` — **Auxiliar de Logística** · Grupo Arcor. Apoio às rotinas logísticas, com organização e cumprimento de processos e prazos.

</td>
</tr>
</table>

---

## Tecnologias

**Nos projetos**

![JavaScript](https://img.shields.io/badge/JavaScript-1E2233?style=flat-square&logo=javascript&logoColor=9AA6FF) ![HTML](https://img.shields.io/badge/HTML-1E2233?style=flat-square&logo=html5&logoColor=9AA6FF) ![CSS](https://img.shields.io/badge/CSS-1E2233?style=flat-square&logo=css3&logoColor=9AA6FF) ![Python](https://img.shields.io/badge/Python-1E2233?style=flat-square&logo=python&logoColor=9AA6FF) ![Java](https://img.shields.io/badge/Java-1E2233?style=flat-square&logo=openjdk&logoColor=9AA6FF) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1E2233?style=flat-square&logo=postgresql&logoColor=9AA6FF) ![Supabase](https://img.shields.io/badge/Supabase-1E2233?style=flat-square&logo=supabase&logoColor=9AA6FF) ![SQLite](https://img.shields.io/badge/SQLite-1E2233?style=flat-square&logo=sqlite&logoColor=9AA6FF) ![Git](https://img.shields.io/badge/Git-1E2233?style=flat-square&logo=git&logoColor=9AA6FF) ![GitHub](https://img.shields.io/badge/GitHub-1E2233?style=flat-square&logo=github&logoColor=9AA6FF)

**Em estudo**

![Node.js](https://img.shields.io/badge/Node.js-1E2233?style=flat-square&logo=nodedotjs&logoColor=9AA6FF) ![Express](https://img.shields.io/badge/Express-1E2233?style=flat-square&logo=express&logoColor=9AA6FF)

---

## Vamos conversar sobre uma oportunidade de estágio?

Fale comigo por [e-mail](mailto:santiagosantos2021@gmail.com) ou [LinkedIn](https://www.linkedin.com/in/santsantos/). O portfólio completo está em [santisantos13.github.io/portfolio](https://santisantos13.github.io/portfolio/).
