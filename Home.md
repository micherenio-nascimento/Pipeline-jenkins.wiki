# Configuração do Plugin do Prometheus no Jenkins

## Índice

1. [Introdução](#introdução)
2. [Pré-requisitos](#pré-requisitos)
3. [Instalação do Plugin do Prometheus](#instalação-do-plugin-do-prometheus)
4. [Verificando as Métricas no Prometheus](#verificando-as-métricas-no-prometheus)
5. [Configuração do Grafana para Visualização](#configuração-do-grafana-para-visualização)
6. [Conclusão](#conclusão)

## Introdução

Neste guia, você aprenderá a configurar o plugin do Prometheus no Jenkins para coletar métricas e monitorar a performance do Jenkins. O Prometheus é uma ferramenta de monitoramento e alertas que permite coletar e armazenar métricas de forma eficiente.

## Pré-requisitos

- Jenkins instalado e em execução.
- Acesso ao painel do Jenkins com seu usuário.
- Container do Prometheus em execução.

## Instalação do Jenkins

1. Acesse o Jenkins pelo navegador: `http://localhost:8080/jenkins`.
2. Complete a instalação inicial, se ainda não o fez.

## Instalação do Plugin do Prometheus

1. Navegue até "Manage Jenkins"
![step1](./assets/config-plugin-prometheus-step1.gif)
2. E seguida "Manage Plugins".
![step1](./assets/config-plugin-prometheus-step2.gif)
3. Clique em "Available plugins".
![step1](./assets/config-plugin-prometheus-step3.gif)
4. Pesquise por **"Prometheus"** na lista de plugins, escolha "Prometheus metrics" e clique em "install".
![step1](./assets/config-plugin-prometheus-step4.gif)
4. Aguarde a instalação e verifique se o plugin foi instalado corretamente na aba "Installed plugins".
![step1](./assets/config-plugin-prometheus-step5.gif)

## Verificando as Métricas no Prometheus

1. Abra o Prometheus no navegador: `http://localhost:9090`.
2. No campo "status > targets", é possível ver os endpoints de sistemas, serviços ou dispositivos que o Prometheus monitora e coleta métricas.:

![targets](./assets/Prometheus-targets.png)


3. No campo "Graph" pesquise por:
   ```
   {__name__=~"jenkins_.*"}
   ```
4. Clique em **"Execute"** para visualizar as métricas coletadas do Jenkins.
![targets](./assets/Prometheus-graph.png)

## Configuração do Grafana para Visualização

1. Acesse o Grafana em `http://localhost:3000` (credenciais padrão: `admin` / `admin`).
2. Vá para **"Connections" > "Data Sources"** e clique em **"Add Data Source"**.
![configuraçao grafana](./assets/grafana-step1.gif)
3. Escolha **"Prometheus"** como fonte de dados.
![configuraçao grafana](./assets/grafana-step2.gif)
4. Configure a URL para `http://prometheus:9090`.
![configuraçao grafana](./assets/grafana-step3.gif)
5. No final da página Salve e teste a conexão.
![configuraçao grafana](./assets/grafana-step4.gif)
6. Importe um painel de gráficos com as métricas do Jenkins.
![configuraçao grafana](./assets/grafana-step5.gif)
Recomendo: Jenkins performance and health overview for jenkinsci/prometheus-plugin (ID: 9524)
![configuraçao grafana](./assets/grafana-step6.gif)
7. Visualizar na aba **"Dashboards"**
![configuraçao grafana](./assets/grafana-step7.gif)

## Conclusão

Após seguir este guia, você terá configurado o plugin do Prometheus no Jenkins e poderá monitorar a performance do Jenkins por meio do Grafana. Essa configuração permitirá uma melhor visibilidade das métricas do Jenkins e ajudará a identificar possíveis problemas.