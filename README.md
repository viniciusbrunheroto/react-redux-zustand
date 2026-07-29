🎥 Plataforma de Vídeos - Comparação Redux Toolkit vs Zustand

Este projeto foi desenvolvido com o objetivo de comparar duas abordagens de gerenciamento de estado em aplicações React: Redux Toolkit + React Redux e Zustand.

A aplicação simula uma plataforma de cursos, exibindo módulos e vídeos organizados em uma interface simples e intuitiva. Inicialmente, o gerenciamento de estado foi implementado utilizando Redux Toolkit e posteriormente migrado para Zustand para avaliar diferenças de complexidade, experiência de desenvolvimento e organização do código.

🚀 Tecnologias Utilizadas
React
Vite
TypeScript
Redux Toolkit
React Redux
Redux Thunk (Async Thunk)
Zustand
Radix UI
React Player
JSON Server
Vitest

📋 Funcionalidades
Exibição de vídeo através do React Player.
Sidebar contendo módulos de conteúdo.
Módulos expansíveis e recolhíveis utilizando componentes do Radix UI.
Listagem de vídeos pertencentes a cada módulo.
Seleção de vídeo para reprodução.
Simulação de requisições HTTP utilizando JSON Server.
Carregamento assíncrono dos dados.
Testes unitários com Vitest.


🏗️ Arquitetura do Projeto

A aplicação consome dados de uma API simulada através do JSON Server, responsável por fornecer os módulos e vídeos.

O fluxo principal consiste em:

Buscar módulos e aulas da API.
Armazenar os dados no estado global.
Renderizar a sidebar com os módulos disponíveis.
Permitir a expansão dos módulos para visualizar seus vídeos.
Atualizar o player ao selecionar um vídeo.


🔄 Implementação com Redux Toolkit

Na primeira etapa do projeto, foi utilizado:

Redux Toolkit para configuração simplificada da store.
React Redux para integração com os componentes React.
Async Thunks para gerenciamento de chamadas assíncronas.
Slice para organização das regras de estado.
Vantagens observadas
Estrutura padronizada.
Excelente suporte para aplicações grandes.
Ferramentas robustas de depuração.
Fluxo previsível de atualização de estado.
Pontos de atenção
Maior quantidade de código boilerplate.
Necessidade de configuração adicional para cenários simples.


⚡ Implementação com Zustand

Na segunda etapa, o gerenciamento de estado foi refeito utilizando Zustand.

Vantagens observadas
API simples e intuitiva.
Menos código para implementação.
Curva de aprendizado reduzida.
Excelente para aplicações pequenas e médias.
Pontos de atenção
Menor padronização em comparação ao Redux.
Menos recursos nativos para depuração complexa.


🧪 Testes

Os testes unitários foram desenvolvidos utilizando Vitest, cobrindo os principais comportamentos da aplicação e garantindo a integridade das funcionalidades.

Para executar os testes:

npm run test


▶️ Executando o Projeto
Instalar dependências
npm install
Iniciar o JSON Server
npm run server
Executar a aplicação
npm run dev

A aplicação estará disponível em:

http://localhost:5173

🎯 Objetivo do Projeto

O principal objetivo deste projeto é servir como estudo prático e comparativo entre Redux Toolkit e Zustand, demonstrando como cada biblioteca lida com gerenciamento de estado, requisições assíncronas e compartilhamento de dados entre componentes em uma aplicação React moderna.

📚 Aprendizados

Durante o desenvolvimento foi possível explorar:

Gerenciamento de estado global com Redux Toolkit.
Uso de Async Thunks para chamadas assíncronas.
Migração de Redux para Zustand.
Consumo de APIs simuladas.
Organização de componentes React com TypeScript.
Testes unitários utilizando Vitest.
Uso de componentes acessíveis com Radix UI.
Integração de players de vídeo com React Player.
