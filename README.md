# Portfólio & Currículo · Felipe Robert

Portfólio e currículo interativo de **Felipe Robert Oliveira de Souza**, Técnico em Eletrônica no Centro de Transformação Digital (CTD) da Digiboard Eletrônica da Amazônia, com foco em **transformação digital, dados, desenvolvimento de software e visão computacional** aplicados à indústria.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Felipe%20Robert-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/felipe-robert-oliveira-de-souza-2b5265231/)
[![GitHub](https://img.shields.io/badge/GitHub-Snak3yes-181717?logo=github&logoColor=white)](https://github.com/Snak3yes)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

---

## Sobre o projeto

Este repositório reúne duas páginas estáticas, sem dependências nem etapa de build:

| Página | Descrição |
|---|---|
| [`index.html`](index.html) | Página inicial do portfólio: apresentação, áreas de atuação, resumo do currículo e contato. |
| [`curriculo/Apresentação Currículo - Felipe Robert.html`](curriculo/Apresenta%C3%A7%C3%A3o%20Curr%C3%ADculo%20-%20Felipe%20Robert.html) | Currículo interativo completo: experiência em linha do tempo, projetos com detalhes expansíveis, formação e competências. |

## Destaques do currículo

- **Transformação digital na manufatura:** software de máquinas de inspeção visual e automação (Python, PyQt6, OpenCV, CLP Delta).
- **Dados e integração:** análise de dados de produção a partir de logs, rastreabilidade (SFCS) e integração via API REST; SQL e Power BI.
- **Projetos no CTD:** Inspetora de Periféricos, DigiVision (AOI), Tensiômetro de stencil, Adesivadora 1.0 e 2.0, entre outros.
- **Trajetória:** 8 anos na indústria eletrônica, com passagem por Produção, Engenharia de Teste e CTD.
- **Formação:** Análise e Desenvolvimento de Sistemas (Uninter, em andamento), 6 períodos de Engenharia de Computação e Técnico em Eletrônica.

## Funcionalidades do currículo interativo

- **Arquivo único e portátil:** HTML, CSS, JavaScript e fontes embutidos; abre offline em qualquer navegador.
- **Tema claro e escuro:** segue automaticamente a preferência do sistema.
- **Responsivo:** layout adaptado para celular, tablet e desktop.
- **Pronto para impressão:** botão *Imprimir / salvar PDF*, com estilo próprio para A4 e todos os projetos expandidos.
- **Conteúdo fácil de manter:** experiências e projetos ficam em listas JavaScript (`JOBS` e `PROJ`) no fim do arquivo; os anos de experiência são calculados automaticamente.
- **Acessibilidade:** HTML semântico, foco visível no teclado e respeito a `prefers-reduced-motion`.

## Como visualizar

Não é preciso instalar nada:

```bash
git clone https://github.com/Snak3yes/Portifolio.git
cd Portifolio
```

Depois, abra `index.html` ou o arquivo dentro de `curriculo/` diretamente no navegador.

Para servir localmente (opcional):

```bash
python -m http.server 8000
# acesse http://localhost:8000
```

## Estrutura

```text
Portifolio/
├── index.html                                         # Página inicial do portfólio
├── curriculo/
│   └── Apresentação Currículo - Felipe Robert.html    # Currículo interativo (arquivo único)
├── .gitattributes
└── README.md
```

## Como atualizar o currículo

1. Abra `curriculo/Apresentação Currículo - Felipe Robert.html` em um editor de texto.
2. Edite as listas `JOBS` (experiência) e `PROJ` (projetos) no bloco `<script>` do fim do arquivo. Campos vazios (`""`) não aparecem na página.
3. Textos fixos, como Sobre, Formação e Competências, ficam no HTML, nas seções de mesmo nome.

## Contato

- **E-mail:** [Felipe-robert@hotmail.com](mailto:Felipe-robert@hotmail.com)
- **LinkedIn:** [felipe-robert-oliveira-de-souza](https://www.linkedin.com/in/felipe-robert-oliveira-de-souza-2b5265231/)
- **GitHub:** [@Snak3yes](https://github.com/Snak3yes)
- **Localização:** Manaus – AM, Brasil

---

<sub>© Felipe Robert Oliveira de Souza. Conteúdo pessoal; os projetos citados pertencem às respectivas empresas.</sub>
