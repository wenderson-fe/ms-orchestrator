## Microservices Orchestrator
Este repositório é o ponto central para a orquestração do ecossistema **Food** de microsserviços. Ele utiliza **Git Submodules** para gerenciar os serviços de forma independente e **Docker Compose** para automatizar o build e a execução de todo o ambiente.

## Arquitetura do Sistema
O projeto é composto pelos seguintes componentes:
* **Service Discovery (Eureka Server):** Gerencia o registro e a localização das instâncias dos microsserviços.
* **Gateway:** Porta de entrada única que realiza o roteamento das requisições para os serviços internos.
* **Pedido Service:** Microsserviço de domínio responsável pelo gerenciamento de pedidos.
* **Pagamento Service:** Microsserviço de domínio responsável pelo gerenciamento de pagamentos.

## Como executar a aplicação
Clone o repositório com os submódulos:
````text
git clone --recursive https://github.com/wenderson-fe/ms-orchestrator
````
Crie um arquivo .env na raiz do projeto (use o .env.example como base).  

Suba os containers:
````text
docker-compose up --build
````

Para verificar as instâncias cadastradas no Service Discovery acesse:  
http://localhost:8081

## Documentação da API
Com a aplicação rodando, acesse a interface do Swagger para testar os endpoints:  
http://localhost:8080/swagger-ui/index.html

## Repositórios
Para mais informações sobre os serviços, acesse os respectivos repositórios:

- **Service Discovery (Eureka Server)**  
  https://github.com/wenderson-fe/eureka-server

- **API Gateway**  
  https://github.com/wenderson-fe/api-gateway

- **Pedido Service**  
  https://github.com/wenderson-fe/pedido

- **Pagamento Service**  
  https://github.com/wenderson-fe/pagamento
