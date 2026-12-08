# SisControle

Sistema web de gestão comercial para uma rede varejista fictícia. Reúne operações de vendas, estoque, compras e despesas em uma aplicação que permite acompanhar diferentes filiais.

Projeto acadêmico de Análise e Desenvolvimento de Sistemas.

## Funcionalidades

- Cadastro de produtos, categorias, clientes, fornecedores, funcionários e filiais.
- Controle de estoque por filial e movimentações de mercadorias.
- Registro de vendas com verificações de disponibilidade e validade dos produtos.
- Ordens de compra, despesas operacionais e relatórios.

## Interface

![Tela de clientes](clientes.PNG)

## Arquitetura

A solução separa as entidades e contratos do domínio, os serviços de aplicação, a persistência e a interface web.

```mermaid
flowchart TD
    Web["Web — Blazor e MudBlazor"] --> Application["Application — serviços"]
    Web --> Infrastructure["Infrastructure — EF Core"]
    Application --> Domain["Domain — entidades e contratos"]
    Infrastructure --> Domain
    Infrastructure --> SQL[(SQL Server)]
```

Os serviços de aplicação concentram regras como a verificação de estoque antes da venda e o bloqueio de produtos vencidos. A infraestrutura implementa os contratos de persistência e mantém as migrations do banco.

## Tecnologias

C#, .NET 10, ASP.NET Core, Blazor (Interactive Server), MudBlazor, Entity Framework Core, SQL Server e Docker.

## Execução local

Requisitos: SDK .NET 10 e uma instância SQL Server. O repositório inclui Docker Compose para o banco e a aplicação.

Na raiz do repositório:

```bash
docker compose up -d db
dotnet restore SisControle.slnx
dotnet run --project SisControle.Web
```

Antes de iniciar a aplicação, configure a connection string `ConnectionStrings:DefaultConnection` para apontar para o banco local, por exemplo mediante a variável de ambiente `ConnectionStrings__DefaultConnection`. Utilize credenciais exclusivas de desenvolvimento.

A aplicação aplica migrations e popula dados iniciais na inicialização. Consulte a URL exibida no terminal.

Revise os parâmetros de conexão e o healthcheck do banco no Compose antes de executar a aplicação em contêiner.

## Estado do projeto

Projeto acadêmico demonstrativo. As configurações de segurança e a consistência transacional das operações de venda e estoque precisam de validação adicional antes de qualquer uso em produção.
