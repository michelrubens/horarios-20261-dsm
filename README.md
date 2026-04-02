# Horários da Faculdade - Exemplo de Layout CSS Estático

Este projeto é um exemplo de uma página web estática desenvolvida para exibir os horários de aulas de uma faculdade. O principal objetivo é demonstrar a aplicação de diversas técnicas de layout e estilização CSS para criar uma interface responsiva e visualmente agradável.

## Estrutura HTML Semântica

A página utiliza elementos HTML semânticos para garantir uma estrutura clara e acessível, melhorando a SEO e a usabilidade para tecnologias assistivas:

- `<main>`: Contém o conteúdo principal da página, encapsulando todas as seções relevantes.
- `<section>`: Usado para agrupar blocos de conteúdo relacionados, como o cabeçalho, a navegação de semestres e as tabelas de horários individuais.
- `<h1>`: Título principal da página, indicando o propósito do conteúdo.
- `<img>`: Para exibir o logotipo da instituição, com um `alt` text descritivo para acessibilidade.
- `<a>`: Links de navegação, especialmente para os botões de semestre, que permitem a rolagem suave para as seções correspondentes.
- `<table>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>`: Estrutura completa e semântica para exibir os horários em formato de tabela, com cabeçalhos de coluna e linha bem definidos para clareza dos dados.

## Estilização CSS Avançada

O arquivo `main.css` (referenciado no `index.html`) emprega uma série de recursos CSS para estilizar a página, embora o conteúdo do CSS não esteja presente no contexto fornecido, a estrutura HTML sugere a aplicação dos seguintes conceitos:

- **Variáveis CSS (`:root`)**: É uma prática comum utilizar variáveis CSS definidas no seletor `:root` para gerenciar cores, tamanhos de fonte, espaçamentos e outros valores repetitivos de forma centralizada. Isso facilita a manutenção, a consistência visual e a criação de temas.
- **Gradientes**: A classe `background` em várias seções sugere a aplicação de gradientes (lineares ou radiais) para criar fundos atraentes e transições de cores suaves, adicionando profundidade e interesse visual.
- **Sombras (`box-shadow`)**: O uso de sombras é provável para dar profundidade e destaque a elementos como botões e seções (ex: `.semestre-container`, `.semestre-table`), melhorando a percepção visual de camadas e a separação dos componentes.
- **Tipografia Personalizada**: A página provavelmente importa e aplica fontes personalizadas (via `@import` ou `@font-face`) para aprimorar a legibilidade e a estética geral do texto, alinhando-se à identidade visual da instituição.
- **Bordas Arredondadas (`border-radius`)**: A aplicação de `border-radius` é esperada para suavizar os cantos de elementos como botões (`.semestre-button`) e contêineres, conferindo um visual mais moderno e amigável.
- **Efeitos de Hover**: A presença de botões interativos (`.semestre-button`) sugere a implementação de efeitos visuais ao passar o mouse (hover) sobre eles. Isso pode incluir mudanças de cor, aumento de escala ou sombras, fornecendo feedback ao usuário e melhorando a experiência de navegação.
- **Navegação Interna por Âncoras**: Os botões de semestre utilizam links de âncora (`href="#semestre-X"`) para permitir uma navegação suave e eficiente entre as diferentes tabelas de horários dentro da mesma página, sem recarregar o conteúdo. Isso é complementado por IDs correspondentes nas seções (`id="semestre-1"`).

Este projeto serve como um bom ponto de partida para entender como combinar HTML semântico com CSS moderno para construir interfaces de usuário eficazes e visualmente ricas.
