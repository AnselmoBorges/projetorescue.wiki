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

### Instalando o Astro CLI
O Airflow que vamos usar é suportado por uma empresa chamada Astronomer, ele encapsula o Airflow e usa com as ferramentas deles, tipo essa que vamos instalar o `astro cli`, é bem simples, não precisa se assustar. Segue o link com o processo de instalação para cada Sistema Operacional:
* Windows - https://docs.astronomer.io/astro/cli/install-cli?tab=windows#install-the-astro-cli
* MAC/OS - https://docs.astronomer.io/astro/cli/install-cli?tab=mac#install-the-astro-cli
* Linux - https://docs.astronomer.io/astro/cli/install-cli?tab=linux#install-the-astro-cli

### Subindo o ambiente Airflow no Docker
Usando o `astro cli` vamos iniciar o projeto e rodar um start, ele se carrega de baixar todas as imagens necessárias, se você nunca fez vai ficar besta com a facilidade.

1. Crie uma pasta pra você usar o seu Airflow, pode dar o nome que quiser, vamos usar o terminal para rodar os comandos no Linux ou MAC/OS e o CMD no Windows.
```
## Comandos tanto no Windows como no Linux criando a pasta e entrando nela:
mkdir pasta
cd pasta
```
