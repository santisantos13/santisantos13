<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=101123&height=220&section=header&text=Santhiago%20Figueiredo&fontSize=46&fontColor=FFD000&fontAlignY=36&desc=Desenvolvedor%20em%20forma%C3%A7%C3%A3o%20%C2%B7%20Dispon%C3%ADvel%20para%20est%C3%A1gio%20em%20desenvolvimento&descSize=17&descColor=8F94A6&descAlignY=58&animation=fadeIn" alt="Santhiago Figueiredo — Desenvolvedor em formação" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1600&color=FFD000&background=101123&center=true&vCenter=true&width=680&height=48&lines=Ol%C3%A1%2C+sou+Santhiago.;Crio+aplica%C3%A7%C3%B5es+web+que+resolvem+problemas+reais.;Estudante+de+An%C3%A1lise+e+Desenvolvimento+de+Sistemas.;HTML%2C+CSS+e+JavaScript+como+base." alt="Olá, sou Santhiago. Crio aplicações web que resolvem problemas reais.">

📍 Contagem, MG &nbsp;·&nbsp; 🔎 Buscando estágio em desenvolvimento web ou de software — Contagem, Betim, Belo Horizonte ou remoto

<a href="https://santisantos13.github.io/portfolio/"><img src="https://img.shields.io/badge/Portf%C3%B3lio-FFD000?style=for-the-badge&logo=googlechrome&logoColor=101123" alt="Portfólio"></a>
<a href="https://www.linkedin.com/in/santsantos/"><img src="https://img.shields.io/badge/LinkedIn-1B1D3A?style=for-the-badge&logo=linkedin&logoColor=FFD000" alt="LinkedIn"></a>
<a href="mailto:santiagosantos2021@gmail.com"><img src="https://img.shields.io/badge/E--mail-1B1D3A?style=for-the-badge&logo=gmail&logoColor=FFD000" alt="E-mail"></a>
<a href="https://santisantos13.github.io/portfolio/historia.html"><img src="https://img.shields.io/badge/Minha%20hist%C3%B3ria-1B1D3A?style=for-the-badge&logo=bookstack&logoColor=FFD000" alt="Minha história"></a>

</div>

## 👋 Olá, sou Santhiago

Desenvolvedor em formação, interessado em criar aplicações web que resolvem problemas reais. Estudante de Análise e Desenvolvimento de Sistemas, com foco em desenvolvimento web e construção de produtos digitais.

Trabalhei com logística em uma multinacional do setor de alimentos e, nesse período, tive certeza do que queria: trabalhar com tecnologia. Hoje aprendo construindo projetos próprios — gosto de transformar um problema concreto em um produto que alguém usa. Foi assim com a planilha dos meus ganhos como motorista, que virou automação em Python, e com o Combinado!, que hoje está no ar.

Uso IA generativa como apoio, e testo e reviso cada parte do que publico.

## 🛠️ Tecnologias

<p>
  <img src="https://img.shields.io/badge/-JavaScript-1B1D3A?style=for-the-badge&logo=javascript&logoColor=FFD000" alt="JavaScript">
  <img src="https://img.shields.io/badge/-HTML5-1B1D3A?style=for-the-badge&logo=html5&logoColor=FFD000" alt="HTML5">
  <img src="https://img.shields.io/badge/-CSS3-1B1D3A?style=for-the-badge&logo=css3&logoColor=FFD000" alt="CSS3">
  <img src="https://img.shields.io/badge/-Python-1B1D3A?style=for-the-badge&logo=python&logoColor=FFD000" alt="Python">
  <img src="https://img.shields.io/badge/-Java-1B1D3A?style=for-the-badge&logo=openjdk&logoColor=FFD000" alt="Java">
  <img src="https://img.shields.io/badge/-PostgreSQL-1B1D3A?style=for-the-badge&logo=postgresql&logoColor=FFD000" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/-Supabase-1B1D3A?style=for-the-badge&logo=supabase&logoColor=FFD000" alt="Supabase">
  <img src="https://img.shields.io/badge/-SQLite-1B1D3A?style=for-the-badge&logo=sqlite&logoColor=FFD000" alt="SQLite">
  <img src="https://img.shields.io/badge/-Git-1B1D3A?style=for-the-badge&logo=git&logoColor=FFD000" alt="Git">
  <img src="https://img.shields.io/badge/-GitHub-1B1D3A?style=for-the-badge&logo=github&logoColor=FFD000" alt="GitHub">
</p>

## 🚀 Projetos em destaque

### 01 · [Combinado!](https://combinado.dev.br) — `No ar · em aquisição de clientes`

**SaaS de agendamento online para negócios de hora marcada.** Barbearias, salões e estúdios ainda marcam muitos horários por mensagem e ligação. O Combinado! dá a cada negócio um link próprio: o cliente agenda em 4 passos, sem criar conta, e o dono acompanha tudo por um painel que funciona como app no celular. Vendido por assinatura.

- Agendamento em 4 passos, mostrando só horários livres
- Cancelamento pelo link da confirmação, até 2 horas antes
- Painel com agenda do dia, próximo cliente e agendamento manual
- Bloqueios, folgas, pausa de almoço e intervalo entre atendimentos
- App instalável com notificação de novo agendamento

> **Como foi construído:** as regras do agendamento ficam numa função no PostgreSQL, não só na tela; segurança em duas camadas com RLS e permissões de tabela; cancelamento por token (UUID); avisos em tempo real com Supabase Realtime e Edge Function de push. Desenvolvido com bastante apoio de IA generativa — minha parte foi definir o produto e as regras de negócio, organizar o banco no Supabase e testar e revisar cada etapa.

`HTML` `CSS` `JavaScript` `Supabase` `PostgreSQL`

### 02 · LIGO! — `Em desenvolvimento · demo com dados fictícios`

**Marketplace que conecta contratantes e prestadores de serviço.** Quem precisa de um serviço descreve o que busca; quem oferece mostra o que sabe fazer. Começa pela área de tecnologia (sites, design, vídeo e conteúdo). Hoje é um front-end navegável: os formulários simulam o envio e ainda não existe servidor nem banco de dados.

- Busca por texto, categorias e cidade, com resultados na hora
- Filtros guardados na URL, então o botão voltar funciona
- Formulário para publicar uma solicitação de serviço

> **Como foi construído:** dados separados da tela num único arquivo, estado na URL com `URLSearchParams` e History API, CSS por assunto, sem frameworks e sem etapa de build. Próximos passos planejados: back-end com Node.js e Express, banco PostgreSQL e login de verdade.

`HTML` `CSS` `JavaScript`

### 03 · [Lembrei!](https://github.com/santisantos13/gerenciador-tarefas) — `Em desenvolvimento`

Gerenciador de tarefas estilo kanban, com cara de post-its. Criar, editar, mover entre colunas, definir prioridade e prazo, buscar e filtrar. Tudo fica salvo no navegador, com módulos ES, delegação de eventos e o elemento nativo `<dialog>`.

`HTML` `CSS` `JavaScript` · [🌐 Demo](https://santisantos13.github.io/gerenciador-tarefas/)

### 04 · [Gestor de compras e vendas](https://github.com/santisantos13/cachorro-quente-web) — `Demo publicada`

Controle financeiro de um negócio de cachorro-quente: dias de venda, receitas e gastos por categoria, lucro e resumos diário, semanal e mensal. Exporta CSV e faz backup em JSON. Valores guardados em centavos para evitar erros de ponto flutuante.

`HTML` `CSS` `JavaScript` · [🌐 Demo](https://santisantos13.github.io/cachorro-quente-web/)

### 05 · Sistema de laboratório — `Trabalho acadêmico em grupo`

Sistema em Java, no terminal, para laboratórios de enfermagem: agendamento de aulas práticas, solicitação de kits, checklists e controle de estoque, com perfis de professor, equipe, coordenação e aluno. Modelado com UML e casos de uso, organizado em camadas (`model`, `repository`, `service`). Feito em equipe de 5 pessoas; atuei no desenvolvimento e na documentação.

`Java` `UML`

### Outros projetos

| Projeto | O que faz | Tecnologias |
|---|---|---|
| [📊 Automação de relatório financeiro](https://github.com/santisantos13/automacao-planilhas) | Lê uma planilha com uma aba por mês, trata dados inconsistentes e exporta um relatório consolidado | Python · pandas · openpyxl |
| [📦 Gerenciador de estoque](https://github.com/santisantos13/python-stock-manager) | Aplicação de terminal com CRUD de produtos e validação das entradas | Python |
| [🎮 NexPlay](https://github.com/santisantos13/sistema-cadastro) | Home, login e cadastro de uma loja fictícia de games, só front-end | HTML · CSS · JavaScript |
| [🐍 exercicios-python](https://github.com/santisantos13/exercicios-python) | Prática de Python organizada por tema, incluindo CRUD com SQLite3 | Python · SQLite |

## 🎓 Formação

| Período | Formação | Instituição |
|---|---|---|
| Em andamento · previsão 2028 | Técnico em Análise e Desenvolvimento de Sistemas | Proz Educação |
| 2016 – 2018 | Técnico em Informática | Cedaspy, Contagem |
| Concluído em 2021 | Ensino Médio | — |

## 💼 Experiência

| Período | Cargo | Onde |
|---|---|---|
| jul/2025 – atual | Motorista de aplicativo | Uber e 99 · autônomo |
| jun/2024 – jun/2025 | Operador de Empilhadeira | Grupo Arcor |
| mar/2023 – jun/2024 | Auxiliar de Logística | Grupo Arcor |

<div align="center">

### Vamos conversar sobre uma oportunidade de estágio?

Fale comigo por [e-mail](mailto:santiagosantos2021@gmail.com) ou [LinkedIn](https://www.linkedin.com/in/santsantos/). O portfólio completo está em [santisantos13.github.io/portfolio](https://santisantos13.github.io/portfolio/).

<img src="https://capsule-render.vercel.app/api?type=waving&color=101123&height=90&section=footer" alt="" width="100%" />

</div>
