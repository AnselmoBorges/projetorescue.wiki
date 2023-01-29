# Pontos necessários para essa fase:
* Instalação do Docker na sua máquina
* Criação de uma conta na Azure (use o tempo free caso não tenha, é de graça)
* Criação de um Storage Account na Azure
* Instalação do Airflow no seu Docker
* Ter um editor de texto instalado na sua maquina, preferencialmente o Visual Studio
* Seguir certinho os passos desse tutorial ;)

## Instalando o Docker
Baixe o Docker desktop de acordo com seu sistema operacional (se for Windows ele precisa ser PRO)
* Windows - https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe?utm_source=docker&utm_medium=webreferral&utm_campaign=dd-smartbutton&utm_location=module
* MAC/OS - https://desktop.docker.com/mac/main/arm64/Docker.dmg?utm_source=docker&utm_medium=webreferral&utm_campaign=dd-smartbutton&utm_location=module
* Linux - https://docs.docker.com/desktop/linux/install/

Siga a orientação do próprio site para fazer a instalação mas não tem muito segredo e pra saber qual a função do Docker vou deixar um videozinho rápido (12 minutos) pra você sair do zero.

[![O que é o Docker?](https://img.youtube.com/vi/ntbpIfS44Gw/0.jpg)](https://www.youtube.com/watch?v=ntbpIfS44Gw)

## Instalando o Airflow
Com o Docker instalado, vamos fazer o Download do `astro cli` que vai nos auxiliar na criação de um Airflow básico pra podermos dar sequência ao nosso projeto.