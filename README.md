# Lista de Compras

Aplicação web desenvolvida com **Angular** durante um curso da [Alura](https://www.alura.com.br/), com foco no estudo dos **ciclos de vida dos componentes (Lifecycle Hooks)**.

O projeto permite gerenciar uma lista de compras, praticando conceitos fundamentais do Angular, como inicialização de componentes, detecção de mudanças, comunicação entre componentes e destruição de instâncias.

## Funcionalidades

- Adicionar itens à lista de compras.
- Editar itens existentes.
- Excluir itens individualmente.
- Limpar toda a lista.
- Armazenar os dados no navegador utilizando `localStorage`.
- Registrar a data e o horário de criação de cada item.

## Conceitos estudados

O principal objetivo do projeto é compreender o funcionamento dos ciclos de vida dos componentes no Angular, colocando em prática os seguintes hooks:

| Lifecycle Hook | Aplicação no projeto |
|---|---|
| `ngOnInit` | Inicializa a lista de compras carregando os dados armazenados no serviço. |
| `ngOnChanges` | Identifica alterações nas propriedades de entrada (`@Input`), permitindo carregar os dados de um item selecionado para edição. |
| `ngDoCheck` | Acompanha os ciclos de detecção de mudanças e atualiza os dados armazenados no `localStorage`. |
| `ngOnDestroy` | Identifica quando um componente de item é destruído, registrando o evento no console. |

Além dos Lifecycle Hooks, o projeto também trabalha com:

- Comunicação entre componentes utilizando `@Input`, `@Output` e `EventEmitter`.
- Serviços e injeção de dependências.
- Data Binding e Two-Way Data Binding (`[(ngModel)]`).
- Diretivas estruturais (`*ngIf` e `*ngFor`).
- Persistência de dados com `localStorage`.

## Tecnologias utilizadas

- Angular 15
- TypeScript
- HTML5
- CSS3
- Font Awesome

## Executando o projeto

**1. Clone o repositório:**

```bash
git clone https://github.com/pedrocassol/lista-de-compras.git
```

**2. Entre na pasta do projeto:**

```bash
cd lista-de-compras
```

**3. Instale as dependências:**

```bash
npm install
```

**4. Inicie o servidor de desenvolvimento:**

```bash
npm start
```

**5. Acesse a aplicação:**

```text
http://localhost:4200/
```

## Objetivo de aprendizagem

Este projeto faz parte da minha jornada de estudos em desenvolvimento Front-End com Angular, servindo como exercício prático para compreender melhor o ciclo de vida dos componentes e como o framework gerencia suas inicializações, atualizações e destruições.
