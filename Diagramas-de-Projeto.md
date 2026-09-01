 📚 Wiki do Projeto: Diagramas de Projeto

Bem-vindo à Wiki oficial do **Diagramas de Projeto**! Esta documentação técnica detalha os conceitos, a arquitetura de software, o modelo de dados e a experiência do usuário (UX) do aplicativo.

---

## 📄 Índice da Wiki

1. [Visão Geral & Motivação](#1-visão-geral--motivação)
2. [Arquitetura de Dados & Estado](#2-arquitetura-de-dados--estado)
3. [Módulos do Sistema & Interface](#3-módulos-do-sistema--interface)
4. [Engenharia Visual: Drag-and-Drop & SVG](#4-engenharia-visual-drag-and-drop--svg)
5. [Guia de Estilo & Interface (UI/UX)](#5-guia-de-estilo--interface-uiux)

---

## 1. Visão Geral & Motivação

O **Diagramas de Projeto** foi concebido a partir da necessidade de organizar pensamentos, requisitos e ideias de projetos de forma não linear e progressiva.

### O Problema
Ao planejar novos projetos, ferramentas convencionais de anotação em texto sequencial acabam engessando a criatividade. Ferramentas pesadas de design/diagramação (como Milanote ou Canva) muitas vezes oferecem recursos excessivos quando o objetivo principal é apenas estruturar etapas no estilo **Kanban** e criar fluxos visuais rápidos com **Post-its**.

### A Solução
Uma aplicação leve, focada em performance, baseada em dois conceitos principais:
* **Projetos**: Quadros de nível superior com metadados (Título, Descrição e Prazo de entrega).
* **Subblocos & Ligações**: Post-its flutuantes dentro do projeto que podem ser livremente conectados para formar grafos visuais de etapas, dependências ou ideias.

---

## 2. Arquitetura de Dados & Estado

A aplicação é orientada a estado no lado do cliente (Client-side state management). O estado global fica centralizado no objeto `estado`:

```javascript
const estado = {
    projetos: [
        {
            id: "1710000000000",
            titulo: "Meu Novo App",
            descricao: "Esboço inicial de requisitos",
            termino: "2026-12-31",
            blocos: [
                {
                    id: "1710000005000",
                    titulo: "Modelagem do Banco",
                    conteudo: "Definir tabelas de usuários e postagens",
                    x: 40,
                    y: 30
                }
            ],
            conexoes: [
                {
                    id: "1710000010000",
                    de: "painel", // Pode ser 'painel' ou o ID de um bloco
                    para: "1710000005000"
                }
            ]
        }
    ],
    projetoAtualId: null
};
```

### Relacionamento de Entidades (1:N e N:N)
* Um **Projeto** possui `1:N` **Subblocos** (blocos).
* Um **Projeto** possui `1:N` **Conexões** (`conexoes`), onde cada conexão representa uma aresta orientada ou bidirecional entre dois nós (o painel principal do projeto ou subblocos).

---

## 3. Módulos do Sistema & Interface

O aplicativo é dividido logicamente em **duas telas principais** e uma **janela suspensa**:

### A. Tela de Projetos (`#telaProjetos`)
* Exibe a grade (`#grade`) com os cartões de todos os projetos cadastrados.
* Permite criar novos projetos ou editar/excluir projetos existentes em tempo real.
* Apresenta contagem de subblocos e prazo formatado (`DD/MM/AAAA`).

### B. Tela do Canvas (`#telaCanvas`)
* **Painel Principal (`#painelProjeto`)**: Exibe o cartão mestre com os detalhes do projeto selecionado e serve como ponto fixo de ancoragem inicial.
* **Área Canvas (`#areaCanvas`)**: Container relativo onde os subblocos flutuam.
* **Camada SVG (`#svgConexoes`)**: Camada transparente sobreposta onde as conexões do projeto são desenhadas como curvas de Bézier.

### C. Modal de Subbloco (`#sobreposicaoBloco`)
* Uma sobreposição limpa para criação e edição com foco automático (`autofocus`) e validação de nome obrigatório.

---

## 4. Engenharia Visual: Drag-and-Drop & SVG

### Sistema de Arraste (Pointer Events)
Para garantir suporte fluido tanto para mouse quanto para telas de toque (*touchscreen*), a movimentação dos subblocos utiliza a API de **Pointer Events**:
1. `setPointerCapture(e.pointerId)` trava os eventos no bloco durante o movimento.
2. Cálculo de posições limite em relação às dimensões da área do canvas para impedir que blocos saiam da tela.
3. Repintura instantânea das linhas no evento `pointermove`.

### Conexões Curvas com Bézier (`<svg>`)
As conexões não são linhas retas rígidas, mas sim curvas suaves calculadas matematicamente via SVG `<path d="M ... C ...">`:
* Cálculo do ponto médio `meio = (p1.x + p2.x) / 2`.
* Criação de caminho em curva Bézier cúbica: `M {x1} {y1} C {meio} {y1}, {meio} {y2}, {x2} {y2}`.
* **Intersuperfície de clique invisível**: Cada linha renderizada possui uma segunda linha invisível mais larga (`stroke-width: 14`) que facilita a interação do usuário para clicar e excluir a conexão.

---

## 5. Guia de Estilo & Interface (UI/UX)

* **Tipografia Primária**: `Space Grotesk` (Titulares, Botões e Destaques).
* **Tipografia Secundária**: `IBM Plex Mono` (Códigos, Prazos e Metadados).
* **Paleta de Cores**:
  * Fundo principal: Escuro/Sóbrio com visual de IDE/Terminal.
  * Acentos de ligação (SVG): Verde Água Teal (`#2bb3a3`) com opacidade suave.
  * Interface minimalista com feedback tátil e mensagens explicativas em estados vazios.
