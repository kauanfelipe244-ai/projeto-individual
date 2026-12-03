# Catálogo de Livros — Projeto Individual

Aplicação web desenvolvida para o Módulo II do curso Técnico em Informática para Internet (UCs: Codificação para Front-End e Interação com APIs). O sistema permite gerenciar uma coleção pessoal de livros (cadastrar, listar, filtrar, editar e excluir) consumindo uma API REST criada no mockapi.io.

## Link da API (mockapi.io)
- **URL Base:** const API_URL = "https://6b11f0d5346a7b14ea74935d.mockapi.io/livros";

## Tema e campos
**Tema:** Coleção de Livros  
**Nome do Recurso no mockapi.io:** `livros`

| Campo | Tipo (mockapi.io) | Obrigatório | Observações / Opções |
| :--- | :--- | :--- | :--- |
| `id` | Object ID (automático) | Sim | Gerado automaticamente pela API |
| `titulo` | String | Sim | Título da obra |
| `autor` | String | Sim | Nome do autor ou autora |
| `categoria` | String | Sim | Opções fixas: `Ficção`, `Tecnologia`, `Biografia`, `Fantasia`, `Suspense` |
| `paginas` | Number | Sim | Quantidade total de páginas (numérico > 0) |
| `status` | String | Sim | Situação da leitura (`Lido`, `Lendo`, `Quero Ler`) |

## Como abrir o projeto
1. Clone ou baixe este repositório.
2. Abra o arquivo `js/script.js` e verifique se a constante `API_URL` aponta para o endpoint do seu mockapi.io.
3. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (Chrome, Edge, Firefox) ou utilize a extensão *Live Server* do VS Code.
4. A documentação das requisições encontra-se na pasta `docs/colecao-postman.json` e pode ser importada diretamente no Postman.

