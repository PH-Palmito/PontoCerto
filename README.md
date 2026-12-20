# PontoCerto

**Aplicativo mobile para registro e gerenciamento de jornada de trabalho.**

O PontoCerto é uma aplicação desenvolvida para simplificar o controle de ponto de funcionários, permitindo registrar horários de entrada, saída e intervalos, acompanhar jornadas e organizar informações relacionadas à rotina de trabalho.

O projeto busca oferecer uma alternativa prática aos controles manuais, combinando uma interface mobile intuitiva, armazenamento local e sincronização de dados com Firebase.

## Funcionalidades

- **Registro de jornada:** controle dos horários de entrada, saída para intervalo, retorno do intervalo e saída final.
- **Gestão de funcionários:** cadastro e organização dos colaboradores.
- **Controle de acesso:** diferenciação entre usuários e administradores.
- **Histórico de registros:** consulta às marcações de ponto realizadas.
- **Relatórios:** geração de documentos em PDF e exportação de dados em CSV.
- **Configuração de jornada:** gerenciamento de parâmetros relacionados ao controle de ponto e intervalos.
- **Organização por empresa:** estrutura de dados associada ao contexto da empresa e dos seus funcionários.
- **Persistência local:** armazenamento dos dados no dispositivo para acesso e gerenciamento.
- **Sincronização e backup:** integração com Firebase para autenticação e persistência remota dos dados.

## Tecnologias utilizadas

### Front-end e mobile

| Tecnologia | Aplicação |
|---|---|
| React Native | Desenvolvimento da interface mobile |
| Expo SDK 54 | Ambiente de desenvolvimento e execução |
| TypeScript | Tipagem estática e organização do código |
| Expo Router | Navegação baseada em arquivos |
| React Navigation | Estrutura de navegação |
| AsyncStorage | Persistência local de dados |

### Backend e serviços

| Tecnologia | Aplicação |
|---|---|
| Firebase | Serviços de backend e integração com a aplicação |
| Firebase Authentication | Autenticação de usuários |
| Cloud Firestore | Persistência e sincronização de dados |

### Bibliotecas complementares

- Expo Camera
- Expo Location
- Expo Notifications
- Expo File System
- Expo Print
- Expo Sharing
- React Native NetInfo

## Arquitetura

O PontoCerto utiliza uma arquitetura mobile com persistência local e integração com serviços Firebase.

```mermaid
flowchart TD
    A[Aplicativo React Native] --> B[Expo Router]
    B --> C[Interface e regras da aplicação]
    C --> D[AsyncStorage]
    C --> E[Firebase Authentication]
    C --> F[Cloud Firestore]
    C --> G[Relatórios PDF e CSV]
```

Essa estrutura permite combinar acesso local aos dados com serviços remotos de autenticação e persistência, mantendo a aplicação organizada em módulos.

## Como executar o projeto

### Pré-requisitos

- Node.js
- npm
- Git
- Android Studio ou dispositivo Android
- Expo CLI / Expo

### 1. Clonar o repositório

```bash
git clone https://github.com/PH-Palmito/PontoCerto.git
```

Entre na pasta do projeto:

```bash
cd PontoCerto
```

### 2. Instalar as dependências

```bash
npm install
```

### 3. Configurar o Firebase

Configure um projeto Firebase e habilite os serviços utilizados pela aplicação.

Verifique as configurações de conexão do Firebase no código antes de executar o aplicativo.

### 4. Iniciar o ambiente de desenvolvimento

```bash
npx expo start
```

Após iniciar o servidor, utilize as opções disponíveis no Expo para executar a aplicação em um dispositivo ou emulador compatível.

### Comandos disponíveis

| Comando | Descrição |
|---|---|
| `npm start` | Inicia o Expo |
| `npm run android` | Executa o projeto no Android |
| `npm run ios` | Executa o projeto no iOS |
| `npm run web` | Inicia a versão web |
| `npm run lint` | Executa a verificação de código |

## Objetivo do projeto

Desenvolver uma solução mobile para facilitar o registro e acompanhamento da jornada de trabalho, reduzindo a dependência de controles manuais e centralizando informações importantes sobre os horários dos colaboradores.

O projeto também explora conceitos de desenvolvimento mobile, persistência de dados, autenticação, integração com serviços cloud e geração de relatórios.

## Status

Projeto em desenvolvimento.
