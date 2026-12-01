# BookShop 4

**Livraria virtual · Desenvolvimento Web I · 4º bimestre**  
**Luana Cazarin de Almeida** · Turma M32 · 2026

O BookShop 4 simula a compra de livros, da escolha na vitrine até a entrega. O projeto reúne uma área para clientes e um painel para gerenciar o catálogo, o estoque, os pedidos e as campanhas promocionais.

[Funcionalidades](#o-que-o-sistema-faz) · [Arquitetura](#arquitetura) · [Como executar](#como-executar) · [Banco de dados](#banco-de-dados) · [Testes](#testes)

## O que o sistema faz

| Área | Funcionalidades |
| --- | --- |
| **Cliente** | Vitrine com carrosséis por gênero e filtros de busca, carrinho, checkout com PIX e cartão simulados, acompanhamento de pedidos e perfil com foto e temas. |
| **Gerência** | Gestão de livros, lançamentos, cargos e vínculos de funcionários, cadastro de pedidos presenciais, atualização de status e previsão de entrega e análise de solicitações de cancelamento. |
| **Descontos** | Benefício de 50% na primeira compra elegível e campanhas configuráveis por livro, autor, gênero, editora, preço e período. |

O servidor confere preços e descontos. A confirmação do pedido atualiza o estoque em uma transação PostgreSQL, e o histórico preserva os valores da compra. Pagamentos e reembolsos são simulados.

## Arquitetura

**HTML, CSS e JavaScript** nas interfaces · **Node.js e Express** no servidor · **PostgreSQL** no banco de dados. O acesso usa sessões com cookies assinados e senhas protegidas com bcrypt.

| Parte | Onde encontrar |
| --- | --- |
| Interfaces | [Vitrine](usuarios/frontend/vitrine/index.html), [carrinho](usuarios/frontend/carrinho/carrinho.html), [checkout](usuarios/frontend/finalizar/finalizar.html) e [gerência](gerente/frontend/). |
| Servidor | O [servidor Express](backend/server.js) registra as [rotas](backend/routes/), que encaminham as requisições aos [controllers](backend/controllers/). |
| Compra | A [rota de compras](backend/routes/compraRoutes.js) chama o [controller de compras](backend/controllers/compraController.js), que valida a operação e atualiza pedido, pagamento e estoque. |
| Conexão com o banco | O [módulo de conexão](backend/database.js) lê as variáveis do `.env` e conecta o servidor ao PostgreSQL. |

## Como executar

1. Com **Node.js 22+**, npm e PostgreSQL instalados, execute `npm ci --include=optional` na pasta do projeto.
2. Crie um banco PostgreSQL vazio chamado `BookShop4` e execute o [SQL de instalação](documentacao/instalar_bookshop4.sql) pelo pgAdmin. Ele cria as tabelas e carrega os dados fictícios.
3. Crie um arquivo `.env` na raiz com as configurações abaixo. Preencha a senha do PostgreSQL e gere a chave de sessão com `node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"`.

   ```dotenv
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=BookShop4
   DB_USER=postgres
   DB_PASSWORD=
   SESSION_SECRET=
   ```
4. Execute `npm start` e abra a [vitrine](http://localhost:3000/vitrine/index.html) ou a [página de login](http://localhost:3000/login/login.html).

| Conta de demonstração | Usuário | Senha |
| --- | --- | --- |
| Cliente | `cliente.demo` | `BookShop123!` |
| Gerente | `gerente.demo` | `BookShop123!` |

## Banco de dados

| Arquivo | Para que serve |
| --- | --- |
| [SQL de instalação](documentacao/instalar_bookshop4.sql) | Cria as tabelas e carrega dados fictícios em um banco vazio. |
| [Guia de tabelas e relacionamentos](documentacao/relacoes.md) | Explica o papel das tabelas, as chaves e as cardinalidades, com diagrama. |
| [Modelo para o DrawSQL](documentacao/bookshop4_drawsql_principal.sql) | Estrutura de 15 tabelas para importar no DrawSQL. |

## Testes

- `npm test` executa os [testes automatizados](backend/test/).
- `npm run check` verifica a [sintaxe JavaScript](backend/scripts/checkSyntax.js).
- `node backend/scripts/validarInstalacao.js` [valida a instalação](backend/scripts/validarInstalacao.js) em um banco separado. Requer um usuário PostgreSQL com permissão `CREATEDB`.
