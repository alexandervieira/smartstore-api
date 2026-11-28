<p align="center">
  <img src="images/infnet.png" width="150" >
</p>

<h3 align="center">INSTITUTO INFNET</h3>

<p align="center">
  <strong>GRADUAÇÃO ENGENHARIA DE COMPUTAÇÃO</strong>
  <br>
  <strong>SISTEMAS EMBARCADOS</strong>
  <br>
  <strong>2022</strong>
</p>

<p align="right">
  <strong>ALEXANDER VIEIRA DA SILVA</strong>
</p>

## Índice

- [Índice](#índice)
- [Começo rápido](#começo-rápido)
- [Cenário atual](#cenário-atual)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Erros e solicitações de recursos](#erros-e-solicitações-de-recursos)
- [Contribuição](#contribuição)
- [Criador](#criador)
- [Agradecimentos](#agradecimentos)
- [Direitos e licença](#direitos-e-licença)

## Começo rápido

**Projeto acadêmico**

SmartStore.API — API REST de back-end para loja virtual simples, com arquitetura de 3 camadas e padrão Repositório. Trabalho acadêmico de conclusão de curso desenvolvido em ASP.NET Core Web API.

**Stack utilizada**

- .NET Core 2.1
- C#
- ASP.NET Core Web API (REST)
- Entity Framework Core 2.1 (Code First)
- MySQL (Pomelo.EntityFrameworkCore.MySql)
- Microsoft.AspNetCore.SignalR (notificações em tempo real)
- Swashbuckle.AspNetCore (Swagger)
- Padrão Repositório + Injeção de Dependência
- Front-End: Angular 9 (SPA) — projeto SmartStoreSPA (separado)
- Integração com sistema digital embarcado (ESP32 Master/Slave + RFID)

## Cenário atual

Projeto acadêmico de loja virtual (e-commerce) com back-end em ASP.NET Core Web API. Expõe endpoints REST para usuários, produtos e pedidos, persiste dados no MySQL via Entity Framework Core, envia notificações em tempo real por SignalR e disponibiliza documentação interativa via Swagger. Integra-se com o sistema de checkout embarcado (SmartStore.IoT) para recepção de carrinhos e tags RFID. Arquitetura dividida em camadas Domínio, Infraestrutura e Apresentação (Web API), seguindo o padrão Repositório.

## Estrutura do repositório

Veja como navegar entre pastas aqui:

```text
smartstore-api/
   ├── SmartStore.Domain/          (entidades, value objects, interfaces de repositório, enumerações)
   ├── SmartStore.Infra/           (DbContext, repositórios, configurações EF, migrations MySQL)
   ├── SmartStore.WebApi/          (controllers REST, SignalR Hub, modelos de view, wwwroot)
   │    ├── Controllers/
   │    │    ├── UsuarioController.cs
   │    │    ├── ProdutoController.cs
   │    │    ├── PedidoController.cs
   │    │    └── NotificacaoController.cs
   │    ├── Services/
   │    │    └── NotificationHub.cs
   │    ├── Models/
   │    │    ├── ProdutoViewModel.cs
   │    │    └── PedidoViewModel.cs
   │    ├── wwwroot/arquivos/      (imagens de produtos)
   │    ├── Startup.cs
   │    └── appsettings.json
   ├── SmartStoreSPA.sln           (solution Visual Studio)
   └── images/                     (logo Infnet)
```

## Erros e solicitações de recursos

Tem um bug ou uma solicitação de recurso? Abra um novo problema no repositório.

## Contribuição

Este é um projeto acadêmico individual. Contribuições externas não são esperadas.

## Criador

**Criador**

- Alexander Vieira da Silva

## Agradecimentos

Obrigado por consultar, divulgar ou contribuir.

## Direitos e licença

Código e documentação com copyright 2022 do autor.

Licenciado sob a MIT License. Veja o arquivo `LICENSE` para mais detalhes.
