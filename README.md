# Clínica Integrada — Front-end

Interface web de uma clínica universitária. A aplicação reúne a agenda de atendimentos, a lista de espera, os cadastros de pacientes e a gestão de triagens e consultas. O [back-end da Clínica Integrada](https://github.com/caio-arthur/api-clinica-integrada) é mantido em um repositório separado.

## Tecnologias

- **React 18 e Vite 6** para a interface e o servidor de desenvolvimento.
- **React Router 6** para navegação e rotas protegidas.
- **Axios** para comunicação com a API ASP.NET Core.

## Como executar localmente

Use Node.js 22 e npm. Primeiro, suba o [back-end](https://github.com/caio-arthur/api-clinica-integrada#como-executar-localmente) com o banco de dados e confirme o endereço da API. Depois, clone o front-end e instale as dependências do lockfile.

```bash
git clone https://github.com/luisf-franca/clinicaintegrada.git
cd clinicaintegrada
npm ci
```

Crie um arquivo `.env.local` na raiz para configurar o endereço da API sem alterar o `.env` versionado. Para a API local na porta 8080, use:

```dotenv
VITE_API_BASE_URL=http://localhost:8080/api
```

Mantenha o sufixo `/api` e ajuste o endereço e a porta ao seu ambiente. Reinicie o Vite após mudar a variável. A URL é usada pelo cliente no navegador.

```bash
npm run dev
```

Abra o endereço mostrado no terminal, normalmente [http://localhost:5173](http://localhost:5173), e entre com um usuário cadastrado na API local. Para uma demonstração, use dados fictícios.

## Fluxos da interface

| Rota | O que explorar |
| --- | --- |
| `/login` | Entrada no sistema |
| `/` | Painel inicial com resumo do dia |
| `/agendamento` | Agenda, calendário e formulário de agendamento |
| `/listaespera` e `/pacientes` | Acompanhamento da lista de espera e cadastro de pacientes |
| `/consulta` | Fluxos de triagem e consulta |
| `/profissionais`, `/equipe` e `/sala` | Cadastros de apoio ao atendimento |

A rota `/relatorio` apresenta uma tela reservada para relatórios, identificada na interface como “Em breve”.

## Organização do código

| Caminho | Responsabilidade |
| --- | --- |
| [src/main.jsx](src/main.jsx) e [src/router.jsx](src/router.jsx) | Inicialização da aplicação, providers e definição das rotas |
| [src/pages](src/pages) | Telas acessadas pelas rotas |
| [src/components](src/components) | Componentes da interface, como calendário, formulários e barra lateral |
| [src/contexts](src/contexts) | Sessão de autenticação e configuração do cliente Axios |
| [src/functions](src/functions) | Funções de integração com a API e utilitários por módulo |
| [src/hooks](src/hooks), [src/services](src/services) e [src/styles](src/styles) | Hooks reutilizáveis, utilitários de autenticação e estilos |

## Scripts

| Comando | Função |
| --- | --- |
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run lint` | Verifica o código com ESLint |
| `npm run build` | Gera os arquivos estáticos em `dist/` |
| `npm run preview` | Serve localmente o build já gerado |
