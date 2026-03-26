# Hospital Voluntário - Frontend

Esta é a interface web da plataforma de voluntariado hospitalar (fictício), desenvolvida para proporcionar uma experiência fluida e responsiva tanto para voluntários quanto para administradores. O sistema consome uma API REST para gerenciar vagas, candidaturas e o engajamento da comunidade através de um sistema de pontos.

## Tecnologias Utilizadas

* **Framework:** [Next.js 15](https://nextjs.org/) (App Router).
* **Linguagem:** [TypeScript](https://www.typescriptlang.org/) para maior robustez e tipagem de dados.
* **Estilização:** [Bootstrap 5](https://getbootstrap.com/) via `react-bootstrap` para componentes UI e [SASS](https://sass-lang.com/) para customização.
* **Gerenciamento de Estado:** React Context API para controle global de autenticação.
* **Comunicação API:** [Axios](https://axios-http.com/) e Fetch API.
* **Gerenciamento de Sessão:** `cookies-next` para persistência de tokens JWT.

## Funcionalidades Implementadas

### Sistema de Autenticação e Sessão
* **Contexto Global:** Centralização do estado do usuário e token através do `AuthContext`.
* **Persistência:** Armazenamento seguro do token em cookies, permitindo a recuperação automática da sessão ao recarregar a página.
* **Recuperação de Perfil:** Busca automática dos dados do usuário logado via endpoint `/auth/me`.

### Interface Dinâmica por Nível de Acesso (RBAC)
A navegação se adapta automaticamente conforme o perfil do usuário logado:

* **Administrador:** Possui acesso exclusivo para criar e gerenciar vagas (fechar vagas), visualizar todas as candidaturas do sistema, gerenciar usuários e cadastrar novos administradores.
* **Voluntário:** Acesso à listagem de vagas abertas, acompanhamento das suas candidaturas pessoais e gestão de perfil.
* **Visitante:** Acesso à página inicial com informações sobre o projeto e opções de login ou cadastro.

### Componentes de UI
* **Layout Base:** Estrutura unificada com Navbar responsiva, área principal de conteúdo e rodapé institucional.
* **Landing Page:** Seção informativa sobre os serviços voluntários (apoio emocional, recreação, auxílio administrativo).

## Estrutura do Projeto

* **/components:** Componentes reutilizáveis como a Navbar.
* **/context:** Gerenciamento de autenticação (`AuthContext.tsx`).
* **/app:** Páginas e roteamento do sistema (Layouts e Landing Page).
* **/styles:** Configurações globais de CSS e temas.

## Configuração e Execução

### Pré-requisitos
* Node.js instalado (v18+ recomendado).
* URL da API Backend configurada.

### Instalação
1. Instale as dependências:
   ```bash
   npm install
   ```

2. Crie um arquivo `.env.local` na raiz do projeto:
   ```env
   NEXT_PUBLIC_API_URL="http://localhost:3000"
   ```

### Scripts Disponíveis
* **Desenvolvimento:** `npm run dev` (Inicia o servidor em `http://localhost:3000`).
* **Build de Produção:** `npm run build`.
* **Execução em Produção:** `npm run start`.
