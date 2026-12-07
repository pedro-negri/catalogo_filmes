# 🎬 Catálogo de Filmes 2026

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen?style=for-the-badge)

## 1. Sobre o Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado em **Desenvolvimento de Sistemas**, com foco na consolidação dos fundamentos do desenvolvimento Front-End. 

Meu objetivo ao construir este catálogo foi criar uma interface web estruturada, multimídia e acessível utilizando apenas tecnologias nativas da web, simulando um cenário real de exibição de estreias cinematográficas e aplicando boas práticas de arquitetura de código desde a base.

---

## 2. O que o Projeto Faz

A aplicação funciona como uma vitrine informativa para os principais lançamentos do cinema em 2026, organizando os dados de forma clara e estruturada para o usuário:

* **Cabeçalho Institucional:** Apresentação visual do título e propósito da página.
* **Catálogo Principal (Tabela Estruturada):** Exibição organizada de cada filme contendo cartaz oficial, título, sinopse, elenco principal, data de estreia e status/período em cartaz.
* **Experiência Multimídia Integrada:** Incorporação direta de trailers oficiais via YouTube (`<iframe>`) e players de áudio nativos (`<audio>`) com a narração das sinopses.
* **Seção de Destaque (Mega Lançamento):** Área dedicada com identidade visual própria para destacar a principal estreia do ano.

---

## 3. Tecnologias e Tomada de Decisão

* **HTML5**
* **CSS3** (Arquitetura modular dividida em `reset.css`, `design_system.css` e `global.css`)

**Por que escolhi construir com base nativa?**
Para um desenvolvedor em formação, dominar os fundamentos antes de abstraí-los com frameworks ou bibliotecas é essencial. Ao optar por HTML5 e CSS3 puros, garanto **zero dependências externas**, **carregamento instantâneo** e controle total sobre a renderização da página. Além disso, estruturei o CSS utilizando *Custom Properties* (variáveis CSS) em um arquivo de *Design System* separado, facilitando a manutenção e a escalabilidade visual do projeto sem a necessidade de pré-processadores.

---

## 4. Boas Práticas (HTML Semântico e Acessibilidade)

Durante o desenvolvimento, priorizei a qualidade do código pensando tanto em motores de busca (SEO) quanto na inclusão de usuários que utilizam tecnologias assistivas:

* **HTML Semântico:** Utilizei tags estruturais como `<header>`, `<main>`, `<section>` e `<footer>` para definir claramente a hierarquia da página. Para a listagem dos filmes, empreguei tabelas semânticas completas (`<table>`, `<thead>`, `<tbody>`, `<th>` e `<td>`), garantindo que a relação entre os dados (cartaz, sinopse, elenco e datas) seja compreendida corretamente pelos navegadores.
* **Acessibilidade (`aria-label`, `title` e `alt`):** 
  * Apliquei o atributo `aria-label` descritivo em todos os players de `<audio>`, permitindo que usuários de leitores de tela identifiquem exatamente qual sinopse será reproduzida antes de iniciar o áudio.
  * Todos os cartazes possuem textos alternativos (`alt`) contextualizados e os players de vídeo (`<iframe>`) contam com títulos descritivos (`title`).

---

## 5. Como Executar Localmente

Para visualizar e testar este projeto na sua máquina, siga os passos abaixo:

### Passo 1: Clonar o repositório
Abra o terminal e execute o comando:
```bash
git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
```

### Passo 2: Abrir o projeto no VS Code
Acesse a pasta do projeto e abra-o no Visual Studio Code:
```bash
cd NOME-DO-REPOSITORIO
code .
```

### Passo 3: Executar com o Live Server
Para garantir que os arquivos de áudio e estilos carreguem corretamente em um ambiente de servidor local:
1. No VS Code, acesse a aba de **Extensões** (ou pressione `Ctrl + Shift + X`).
2. Pesquise por **Live Server** (desenvolvido por *Ritwick Dey*) e clique em **Install**.
3. Após a instalação, abra o arquivo `index.html`, clique com o botão direito em qualquer lugar do código e selecione **"Open with Live Server"** (ou clique no botão *Go Live* no canto inferior direito do editor).
4. O projeto será aberto automaticamente no seu navegador padrão.

---

## 6. Contato

Fique à vontade para entrar em contato, trocar experiências sobre tecnologia ou avaliar outros projetos do meu portfólio:

* **LinkedIn:** [Seu Nome - LinkedIn](https://www.linkedin.com/in/seu-perfil-aqui)
* **GitHub:** [Seu Usuário - GitHub](https://github.com/seu-usuario-aqui)