# Projeto Korp

Serviço HTTP desenvolvido em Go, containerizado com Docker, disponibilizado através de NGINX, monitorado com Prometheus e Grafana e provisionado automaticamente com Ansible.

## Objetivo

O projeto foi desenvolvido como parte do desafio técnico da Korp.

A solução contempla:

- Desenvolvimento de um serviço HTTP em Golang;
- Containerização utilizando Docker;
- Comunicação entre containers através de uma rede Docker;
- Utilização do NGINX como proxy reverso;
- Monitoramento utilizando Prometheus;
- Visualização das métricas através do Grafana;
- Automação do ambiente utilizando Ansible;
- Validação automatizada do funcionamento da aplicação.

---

# Arquitetura

A arquitetura do projeto é composta pelos seguintes componentes:

```text
                         Cliente
                            |
                            | HTTP :80
                            v
                    +---------------+
                    |     NGINX     |
                    | Reverse Proxy |
                    +-------+-------+
                            |
                            | HTTP :8080
                            v
              +----------------------------+
              | http-server-projeto-korp   |
              |          Go                |
              +-------------+--------------+
                            |
                            | /metrics
                            v
                    +---------------+
                    |  Prometheus   |
                    |     :9090     |
                    +-------+-------+
                            |
                            | métricas
                            v
                    +---------------+
                    |    Grafana    |
                    |     :3000     |
                    +---------------+


Tecnologias utilizadas
Go 1.25
Docker
Docker Compose
NGINX
Prometheus
Grafana
Ansible
Debian Linux


http-server-projeto-korp/
│
├── ansible/
│   ├── inventory.ini
│   ├── playbook.yml
│   └── roles/
│       ├── application/
│       ├── docker/
│       ├── monitoring/
│       ├── network/
│       └── validation/
│
├── cmd/
│   └── server/
│       └── main.go
│
├── internal/
│   ├── handlers/
│   │   └── handlers.go
│   └── metrics/
│       └── metrics.go
│
├── nginx/
│   └── conf.d/
│       └── http-server-projeto-korp.conf
│
├── prometheus/
│   └── prometheus.yml
│
├── ansible.cfg
├── docker-compose.yml
├── Dockerfile
├── go.mod
└── go.sum



1. Serviço HTTP

A aplicação foi desenvolvida em Golang e executa internamente na porta:

8080

O serviço possui os seguintes endpoints:

Endpoint	Descrição
/projeto-korp	Retorna os dados do Projeto Korp
/health	Verifica a saúde da aplicação
/metrics	Disponibiliza métricas para o Prometheus
Endpoint /projeto-korp

Requisição:

curl http://localhost/projeto-korp

Resposta esperada:

{
  "nome": "Projeto Korp",
  "horario": "2026-08-16T01:04:02Z"
}

O campo horario é gerado dinamicamente a cada requisição utilizando o horário atual em UTC.

Endpoint /health

Requisição:

curl http://localhost/health

Resposta:

healthy
Endpoint /metrics

Requisição:

curl http://localhost/metrics

O endpoint disponibiliza métricas no formato compatível com Prometheus.



2. Docker

A aplicação utiliza um Dockerfile com multi-stage build.

A primeira etapa utiliza a imagem do Go para realizar a compilação da aplicação.

A segunda etapa utiliza uma imagem debian:bookworm-slim para executar somente o binário compilado.

Essa abordagem permite separar o ambiente de compilação do ambiente de execução.

A aplicação não publica diretamente a porta 8080 no host.

A comunicação com a aplicação é realizada internamente através da rede Docker e do NGINX.



3. Docker Compose

O ambiente utiliza Docker Compose para executar os componentes da aplicação e da infraestrutura de monitoramento.

Os serviços são:

Serviço	Função	Porta
http-server-projeto-korp	Aplicação Go	8080 interna
nginx	Proxy reverso	80
prometheus	Coleta de métricas	9090
grafana	Visualização das métricas	3000

A aplicação Go utiliza expose para disponibilizar a porta 8080 apenas para comunicação entre containers.

Todos os serviços estão conectados à rede korp-network.



4. NGINX

O NGINX atua como proxy reverso da aplicação.

As requisições recebidas na porta:

localhost:80

são encaminhadas para:

http-server-projeto-korp:8080

Fluxo da requisição:

Cliente
   |
   | localhost:80
   v
 NGINX
   |
   | http-server-projeto-korp:8080
   v
Aplicação Go

A configuração do proxy está localizada em:

nginx/conf.d/http-server-projeto-korp.conf



5. Monitoramento e Observabilidade

A aplicação utiliza a biblioteca prometheus/client_golang para disponibilizar métricas.

O endpoint:

/metrics

expõe as métricas no formato esperado pelo Prometheus.

Métrica personalizada

Foi implementada a métrica:

http_requests_total

Essa métrica contabiliza as requisições HTTP recebidas pela aplicação.

Ela possui as seguintes labels:

method
path
status

Exemplo:

http_requests_total{
    method="GET",
    path="/projeto-korp",
    status="OK"
}

Além da métrica personalizada, o endpoint /metrics também disponibiliza métricas relacionadas ao runtime do Go e ao cliente Prometheus.



6. Prometheus

O Prometheus é responsável por realizar a coleta das métricas da aplicação.

A configuração está localizada em:

prometheus/prometheus.yml

O intervalo de scraping configurado é:

15 segundos

O target da aplicação é:

http-server-projeto-korp:8080

Como o Prometheus e a aplicação estão conectados à mesma rede Docker, o serviço pode ser acessado utilizando o nome do serviço.



7. Grafana

O Grafana é utilizado para visualizar as métricas coletadas pelo Prometheus.

O projeto possui um dashboard configurado para acompanhar o comportamento da aplicação.

O Grafana utiliza um volume Docker para persistência dos dados:

grafana-data

A interface pode ser acessada através de:

http://localhost:3000
Dashboard

O dashboard permite acompanhar métricas relacionadas à disponibilidade, requisições e comportamento da aplicação.

Uma captura do dashboard pode ser adicionada posteriormente nesta seção para facilitar a visualização do resultado no GitHub.



8. Automação com Ansible

A configuração do ambiente foi automatizada utilizando Ansible.

O playbook principal está localizado em:

ansible/playbook.yml

A automação foi organizada utilizando roles:

roles/
├── docker/
├── network/
├── application/
├── monitoring/
└── validation/



9. Provisionamento automatizado

O ambiente pode ser provisionado através de um único comando Ansible:

ansible-playbook ansible/playbook.yml --ask-become-pass

O playbook executa as etapas necessárias para preparar, executar e validar o ambiente.

Entre as etapas executadas estão:

Instalação do Docker;
Configuração do Docker;
Criação da rede korp-network;
Validação da configuração do NGINX;
Build da aplicação;
Execução do Docker Compose;
Validação da configuração do Prometheus;
Validação do endpoint /projeto-korp;
Validação do endpoint /metrics.



10. Execução manual

Também é possível executar o ambiente utilizando diretamente o Docker Compose.

Na raiz do projeto:

docker compose up -d --build

Verificar os containers:

docker compose ps

Testar a aplicação:

curl http://localhost/projeto-korp

Testar o endpoint de métricas:

curl http://localhost/metrics



11. Interfaces
Aplicação
http://localhost/projeto-korp
Prometheus
http://localhost:9090
Grafana
http://localhost:3000
12. Validação

O ambiente foi validado através do playbook Ansible.

A execução final apresentou:

ok=21
changed=1
failed=0
