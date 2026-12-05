# 📱 ARTEMIS Mobile

Cópia do ARTEMIS (Lunar Landing Site Navigator) adaptada para celular, com o mesmo núcleo científico e a mesma estrutura de arquivos.

Projeto principal: [ARTEMIS](https://github.com/luisrenaato/ARTEMIS)

![JavaScript](https://img.shields.io/badge/JavaScript--F7DF1E?style=flat&logo=javascript&logoColor=black) ![Three.js](https://img.shields.io/badge/Three.js--000000?style=flat&logo=threedotjs&logoColor=white) ![versão](https://img.shields.io/badge/versão-mobile-blue?style=flat)

## 📋 Sobre

Este repositório é a versão mobile do [ARTEMIS](https://github.com/luisrenaato/ARTEMIS), a ferramenta 3D para explorar um terreno lunar sintético e avaliar locais de pouso pela visibilidade do Sol e da Terra. O código é o mesmo do projeto principal, com ajustes de interface para telas de celular.

Para entender o projeto em detalhes — como o terreno é gerado, como o horizonte é calculado e o que é real ou demonstração — veja o README do repositório principal.


---

## 🗂️ Estrutura do repositório

| Caminho | O que é |
|---|---|
| `index.html` | Marcação da interface |
| `css/style.css` | Estilos |
| `js/core.js` | Núcleo científico: DEM sintético, horizonte, visibilidade e métricas |
| `js/procedural.js` | Lua e textura do terreno gerados por código |
| `js/app.js` | Cena 3D, câmera, linha do tempo e painéis |
| `tests/core.test.js` | Testes do núcleo científico |


---

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| JavaScript (puro) | Núcleo científico, geração procedural e interface |
| Three.js (via CDN) | Cena 3D do terreno e do globo lunar |
| HTML5 e CSS3 | Interface e estilos, adaptados para telas de celular |
| Node.js | Execução dos testes do núcleo |


---

## 🚀 Como executar

1. Clone o repositório.
2. Abra o `index.html` no navegador do celular ou do computador (é preciso internet para carregar o Three.js via cdnjs).
3. Testes do núcleo: `npm test`.


---

## 📌 Status

Cópia de adaptação mobile do Incremento 1 do ARTEMIS. A evolução do projeto acontece no repositório principal.
