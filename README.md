# 📦 Sistema de Gestão de Pedidos com Mensageria (Azure)

Este projeto foi desenvolvido como parte de um **teste técnico**, com o objetivo de demonstrar a construção de uma aplicação completa utilizando **frontend, backend, mensageria e cloud**, seguindo uma **arquitetura desacoplada e orientada a eventos**.

A aplicação permite criar, visualizar e acompanhar pedidos, utilizando **Azure Service Bus** para comunicação assíncrona entre os serviços.

---

## 🧠 Visão Geral da Arquitetura

### Tecnologias Utilizadas

- **Frontend:** React + TypeScript  
- **Backend:** ASP.NET Core Web API  
- **Mensageria:** Azure Service Bus  
- **Banco de Dados:** SQL Server  
- **Cloud:** Microsoft Azure  

---

### Fluxo da Aplicação
---
Frontend
↓
API (publica evento)
↓
Azure Service Bus
↓
API (consome evento)
↓
Banco de Dados


A mensageria garante **desacoplamento, escalabilidade e confiabilidade** no processamento dos pedidos.

---

## ✨ Funcionalidades

- Criar pedidos
- Listar pedidos
- Dashboard com indicadores
- Publicação de eventos no Azure Service Bus
- Consumo assíncrono de mensagens
- Persistência dos dados no banco de dados
.
---

## 📁 Estrutura do Projeto

```bash
├── backend/
│   ├── Controllers/
│   ├── Services/
│   ├── DTOs/
│   ├── Infrastructure/
│   ├── Application/
│   └── Program.cs
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── types/
│   └── package.json
│
└── README.md
```
.
---
☁️ Infraestrutura Azure
Recursos Necessários

Azure Service Bus (Queue ou Topic)

Namespace configurado

Banco de Dados SQL Server
---

Strings de conexão configuradas por variáveis de ambiente


🔐 Variáveis de Ambiente
Backend (appsettings.json ou variáveis do sistema)
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=SEU_SERVIDOR;Database=SEU_BANCO;User Id=USUARIO;Password=SENHA;"
  },
  "AzureServiceBus": {
    "ConnectionString": "Endpoint=sb://...",
    "QueueName": "orders-queue"
  }
}
.
---

Frontend (.env)
```bash
VITE_API_BASE_URL=http://localhost:5000/api
```
.
---

🚀 Como Rodar o Projeto Localmente
1️⃣ Clonar o Repositório

```bash 
git clone <url-do-repositorio>
cd nome-do-projeto

```
.
---

2️⃣ Backend (API)

Acesse a pasta do backend:
```bash 
cd backend
```
.
---
Restaurar dependências:
```bash 
dotnet restore
```
.
---
Aplicar migrations (caso existam):
```bash 

dotnet ef database update
```
.
---
Executar a API:
```bash
dotnet run
```
.
---
A API estará disponível em:
```bash
http://localhost:5000
```
.
---
3️⃣ Frontend

Acesse a pasta do frontend:
```bash
cd frontend
```
.
---
Instalar dependências:
```bash
npm install
```
.
---
Executar o projeto:
```bash
npm run dev
```
.
---
O frontend estará disponível em:
```bash
http://localhost:5173
```
.
---
📡 Mensageria (Ponto-Chave do Projeto)

A mensageria foi implementada e validada com sucesso.

- Fluxo de Mensagens

- Um pedido é criado no frontend

- A API publica um evento no Azure Service Bus

- A mensagem chega corretamente no ambiente estruturado da Azure

- A API consome a mensagem

- Os dados são processados e persistidos no banco

- Esse fluxo garante arquitetura orientada a eventos e desacoplamento entre os serviços.
---
🧪 Testes e Validações

- Criação de pedidos via frontend

- Verificação de mensagens no Azure Service Bus

- Consumo correto das mensagens pela API

- Persistência dos dados no banco

- Atualização automática da interface.
---
🧹 Comandos Úteis
Limpar dados da tabela de pedidos (exemplo)

```bash
DELETE FROM Orders;
```
⚠️ Este comando remove apenas os dados, não a estrutura do banco.
---
Parar a execução dos serviços
```bash
Ctrl + C
```
.
---
📌 Considerações Finais

Este projeto demonstra:

- Uso prático de mensageria com Azure Service Bus

- Arquitetura desacoplada e orientada a eventos

- Integração real entre frontend, backend e cloud

- Organização de código e boas práticas

- A mensageria funciona de ponta a ponta, com mensagens chegando corretamente na Azure e sendo processadas pela API.
---




























