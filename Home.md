# Configuração do Plugin do Prometheus no Jenkins

## Índice

1. [Introdução](#introdução)
2. [Pré-requisitos](#pré-requisitos)
3. [Instalação do Jenkins](#instalação-do-jenkins)
4. [Instalação do Plugin do Prometheus](#instalação-do-plugin-do-prometheus)
5. [Configuração do Plugin](#configuração-do-plugin)
6. [Verificando as Métricas no Prometheus](#verificando-as-métricas-no-prometheus)
7. [Configuração do Grafana para Visualização](#configuração-do-grafana-para-visualização)
8. [Conclusão](#conclusão)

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

