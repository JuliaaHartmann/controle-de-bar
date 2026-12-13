# 🍻 Controle de Bar

Sistema web para gerenciamento de estabelecimentos, reunindo funcionalidades essenciais para organização de mesas, garçons, produtos, contas e pedidos.

A aplicação permite que cada dono de bar administre seu próprio estabelecimento, garantindo o isolamento dos dados entre diferentes bares.

Todas as operações realizadas pelo sistema consideram o estabelecimento ao qual o usuário está vinculado.

<p align="center">
  <img src="https://img.shields.io/badge/C%23-.NET%2010-512BD4?style=flat&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/ASP.NET%20Core-MVC-512BD4?style=flat&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL%20Server-Database-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white" />
  <img src="https://img.shields.io/badge/Entity%20Framework%20Core-ORM-512BD4?style=flat" />
  <img src="https://img.shields.io/badge/Azure-Cloud-0078D4?style=flat&logo=microsoftazure&logoColor=white" />
</p>

<p align="center">
  <a href="https://controle-de-bar-dotsisters-c5a3dng5a2b9gahm.canadacentral-01.azurewebsites.net/">
    <img src="https://img.shields.io/badge/🌐_ACESSAR_APLICAÇÃO_PUBLICADA-4169A1?style=for-the-badge" alt="Acessar aplicação publicada">
  </a>
</p>

<p align="center">
  <img src="./.docs/home.gif" alt="Demonstração da aplicação Controle de Bar" width="850">
</p>

---

## 📌 Sobre o projeto

O Controle de Bar foi desenvolvido como projeto colaborativo no contexto da Academia do Programador, com divisão de responsabilidades por módulos.

A aplicação permite administrar diferentes estabelecimentos em uma mesma plataforma, mantendo os dados de cada bar isolados.

## ⚙️ Funcionalidades

### 🍻 1. Módulo de Bar / Multi-Tenant

**Requisitos funcionais**
- Permitir que um dono de bar realize seu cadastro na plataforma.
- Permitir que o dono de bar acesse e administre seu estabelecimento.
- Permitir que cada bar mantenha seus próprios cadastros de mesas, garçons, produtos e contas.
- Permitir que o dono visualize somente os dados pertencentes ao seu estabelecimento.

**Regras de negócio**
- Cada dono deve possuir seu próprio estabelecimento dentro da plataforma.
- Cada cadastro deve estar vinculado ao respectivo bar.
- Os dados de mesas, garçons, produtos, contas e pedidos devem ser isolados por bar.
- Um dono de bar não pode visualizar, editar ou excluir dados pertencentes a outro estabelecimento.
- Todas as operações devem considerar o bar ao qual o usuário está vinculado.
- O isolamento entre estabelecimentos deve ser aplicado a todos os módulos.

---

### 🪑 2. Módulo de Mesas

**Requisitos funcionais**
- Cadastrar novas mesas.
- Editar mesas cadastradas.
- Excluir mesas cadastradas.
- Visualizar as mesas cadastradas.

**Regras de negócio**

Campos obrigatórios:
- Número da mesa.
- Quantidade de lugares.
- Status da mesa (Livre ou Ocupada).

Validações:
- O número da mesa deve ser único dentro do bar.
- Não pode haver duas mesas com o mesmo número no mesmo estabelecimento.
- A quantidade de lugares deve ser maior que zero.
- Uma mesa cadastrada deve iniciar com o status Livre.
- A mesa deve passar para Ocupada quando estiver vinculada a uma conta em atendimento.
- A mesa deve voltar para Livre quando a conta vinculada for fechada.
- Não permitir excluir uma mesa vinculada a uma conta em aberto.

---

### 🧑‍💼 3. Módulo de Garçons

**Requisitos funcionais**
- Cadastrar novos garçons.
- Editar garçons cadastrados.
- Excluir garçons cadastrados.
- Visualizar os garçons cadastrados.

**Regras de negócio**

Campos obrigatórios:
- Nome (entre 3 e 100 caracteres).
- Telefone (formatos válidos).
- CPF (11 dígitos).

Validações:
- Não permitir excluir um garçom vinculado a uma conta em aberto.

---

### 🍔 4. Módulo de Produtos

**Requisitos funcionais**
- Cadastrar novos produtos.
- Editar produtos cadastrados.
- Excluir produtos cadastrados.
- Visualizar os produtos cadastrados.

**Regras de negócio**

Campos obrigatórios:
- Nome.
- Preço de venda.

Validações:
- O nome do produto é obrigatório.
- O preço de venda deve ser maior que zero.
- Não permitir excluir um produto vinculado a algum pedido.

---

### 🧾 5. Módulo de Contas

**Requisitos funcionais**
- Abrir novas contas.
- Editar informações de uma conta em aberto.
- Visualizar as contas cadastradas.
- Consultar os detalhes de uma conta.
- Fechar uma conta.
- Visualizar os pedidos vinculados a uma conta.
- Calcular automaticamente o valor total da conta.

**Regras de negócio**

Campos obrigatórios:
- Nome do cliente.
- Mesa.
- Garçom.
- Data de abertura.
- Situação (Aberta ou Fechada).

Validações:
- Toda conta deve estar vinculada a uma mesa.
- Toda conta deve possuir um garçom responsável pelo atendimento.
- Uma nova conta deve iniciar com a situação Aberta.
- A data de abertura deve ser registrada no momento da abertura da conta.
- Ao abrir uma conta, a mesa vinculada deve passar para Ocupada.
- Ao fechar uma conta, a mesa vinculada deve voltar para Livre.
- Uma conta fechada não pode receber novos pedidos ou sofrer alterações que modifiquem seu atendimento.
- O valor total deve ser calculado automaticamente a partir dos pedidos vinculados.

---

### 🍽️ 6. Módulo de Pedidos

**Requisitos funcionais**
- Adicionar pedidos a uma conta em aberto.
- Visualizar os pedidos de uma conta.
- Alterar a quantidade de um produto solicitado.
- Remover produtos de uma conta em aberto.
- Calcular o valor de cada pedido com base no preço do produto e na quantidade solicitada.
- Atualizar automaticamente o valor total da conta conforme os pedidos forem adicionados, alterados ou removidos.

**Regras de negócio**

Campos obrigatórios:
- Conta.
- Produto.
- Quantidade.

Validações:
- Todo pedido deve estar vinculado a uma conta.
- Todo pedido deve estar vinculado a um produto.
- A quantidade solicitada deve ser maior que zero.
- Só é permitido adicionar pedidos a contas Abertas.
- Não é permitido adicionar, alterar ou remover pedidos de uma conta Fechada.
- O valor do pedido deve ser calculado automaticamente utilizando o preço de venda do produto e sua quantidade.
- O valor total da conta deve considerar todos os pedidos vinculados a ela.

---

## 🔐 Isolamento de dados

O sistema utiliza uma arquitetura **Multi-Tenant**, na qual cada dono de bar possui seu próprio estabelecimento e os dados são isolados entre os diferentes bares.

Cada cadastro deve estar vinculado ao respectivo estabelecimento, incluindo:

- Mesas.
- Garçons.
- Produtos.
- Contas.
- Pedidos.

Um dono de bar não pode visualizar, editar ou excluir dados pertencentes a outro estabelecimento.

O isolamento é aplicado aos módulos da aplicação, respeitando o estabelecimento ao qual o usuário autenticado está vinculado.

---

## 📋 Resumo dos módulos

| Módulo | Principais funcionalidades |
|---|---|
| 🍻 Bar / Multi-Tenant | Cadastro e administração do estabelecimento e isolamento de dados |
| 🪑 Mesas | Cadastro, edição, exclusão e visualização |
| 🧑‍💼 Garçons | Cadastro, edição, exclusão e visualização |
| 🍔 Produtos | Cadastro, edição, exclusão e visualização |
| 🧾 Contas | Abertura, edição, consulta, fechamento e cálculo automático |
| 🍽️ Pedidos | Adição, alteração, remoção e cálculo automático |

---

## 🛠️ Tecnologias utilizadas

| Categoria | Tecnologias |
|---|---|
| Linguagem | C# |
| Framework | .NET 10, ASP.NET Core MVC |
| Persistência | Entity Framework Core |
| Banco de dados | SQL Server |
| Testes | MSTest, Moq e Playwright |
| Automação | GitHub Actions |
| Hospedagem | Microsoft Azure |

---

## ▶️ Como utilizar

### Requisitos

- .NET 10.0 SDK.
- SQL Server.

### Execução

1. Clone o repositório ou baixe o código-fonte.

```bash
git clone https://github.com/JuliaaHartmann/controle-de-bar.git
```

2. Abra o terminal e navegue até a pasta raiz do projeto.

3. Restaure as dependências:

```bash
dotnet restore
```

4. Configure a conexão com o banco de dados.

5. Execute o projeto:

```bash
dotnet run --project ControleDeBar.WebApp
```

---

## 👩‍💻 Colaboradores

- Júlia Hartmann — [@JuliaaHartmann](https://github.com/JuliaaHartmann)
- Natália Bortoli Vieira — [@nataliavieirab](https://github.com/nataliavieirab)

**Projeto revisado pela [Academia do Programador](https://academiadoprogramador.com.br).**
