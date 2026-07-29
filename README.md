# 🎥 Plataforma de Vídeos - Comparação Redux Toolkit vs Zustand

Este projeto foi desenvolvido com o objetivo de comparar duas abordagens de gerenciamento de estado em aplicações React: **Redux Toolkit + React Redux** e **Zustand**.

A aplicação simula uma plataforma de cursos, exibindo módulos e vídeos organizados em uma interface simples e intuitiva. Inicialmente, o gerenciamento de estado foi implementado utilizando Redux Toolkit e posteriormente migrado para Zustand para avaliar diferenças de complexidade, experiência de desenvolvimento e organização do código.

---

## 🚀 Tecnologias Utilizadas

* React
* Vite
* TypeScript
* Redux Toolkit
* React Redux
* Redux Thunk (Async Thunk)
* Zustand
* Radix UI
* React Player
* JSON Server
* Vitest

---

## 📋 Funcionalidades

* Exibição de vídeo através do React Player
* Sidebar contendo módulos de conteúdo
* Módulos expansíveis e recolhíveis com Radix UI
* Listagem de vídeos por módulo
* Seleção de vídeo para reprodução
* Simulação de requisições HTTP com JSON Server
* Carregamento assíncrono de dados
* Testes unitários com Vitest

---

## 🏗️ Arquitetura do Projeto

A aplicação consome dados de uma API simulada utilizando o JSON Server, responsável por fornecer os módulos e vídeos.

Fluxo principal da aplicação:

1. Buscar módulos e aulas da API
2. Armazenar os dados no estado global
3. Renderizar a sidebar com os módulos disponíveis
4. Expandir módulos para visualizar vídeos
5. Atualizar o player ao selecionar um vídeo

---

## 🔄 Implementação com Redux Toolkit

Na primeira etapa do projeto, foi utilizado:

* Redux Toolkit para configuração simplificada da store
* React Redux para integração com React
* Async Thunks para chamadas assíncronas
* Slices para organização do estado

### ✅ Vantagens observadas

* Estrutura padronizada
* Excelente para aplicações grandes
* Ferramentas robustas de debug
* Fluxo previsível de estado

### ⚠️ Pontos de atenção

* Maior quantidade de boilerplate
* Configuração mais verbosa para casos simples

---

## ⚡ Implementação com Zustand

Na segunda etapa, o estado global foi reescrito utilizando Zustand.

### ✅ Vantagens observadas

* API simples e direta
* Menos código e boilerplate
* Curva de aprendizado menor
* Ideal para projetos pequenos e médios

### ⚠️ Pontos de atenção

* Menor padronização
* Menos ferramentas nativas de debug avançado

---

## 🧪 Testes

Os testes foram desenvolvidos com **Vitest**, garantindo a confiabilidade das principais funcionalidades da aplicação.

### Executar testes:

```bash
npm run test
```

---

## ▶️ Executando o Projeto

### 📦 Instalar dependências

```bash
npm install
```

### 🗄️ Iniciar o JSON Server

```bash
npm run server
```

### 💻 Rodar a aplicação

```bash
npm run dev
```

A aplicação estará disponível em:

```
http://localhost:5173
```

---

## 🎯 Objetivo do Projeto

Este projeto tem como objetivo servir como estudo prático comparando **Redux Toolkit** e **Zustand**, analisando como cada abordagem lida com:

* Gerenciamento de estado global
* Requisições assíncronas
* Compartilhamento de dados entre componentes
* Organização e escalabilidade em aplicações React

---

## 📚 Aprendizados

Durante o desenvolvimento foi possível explorar:

* Gerenciamento de estado com Redux Toolkit
* Uso de Async Thunks
* Migração de Redux para Zustand
* Consumo de API simulada
* Estruturação de projetos React com TypeScript
* Testes unitários com Vitest
* Componentes acessíveis com Radix UI
* Integração de player de vídeo com React Player
