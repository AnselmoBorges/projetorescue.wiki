# Pontos necessários para essa fase:
* [Instalação do Docker na sua máquina](https://github.com/AnselmoBorges/projetorescue/wiki/Preparando-o-ambiente-para-a-Ingest%C3%A3o#instalando-o-docker)
* [Ter um editor de texto instalado na sua maquina](https://github.com/AnselmoBorges/projetorescue/wiki/Preparando-o-ambiente-para-a-Ingest%C3%A3o#instalando-o-editor-de-texto)
* [Instalação do Airflow no seu Docker](https://github.com/AnselmoBorges/projetorescue/wiki/Preparando-o-ambiente-para-a-Ingest%C3%A3o#instalando-o-airflow)
* [Instalação do Python](https://github.com/AnselmoBorges/projetorescue/wiki/Preparando-o-ambiente-para-a-Ingest%C3%A3o#instalando-o-python)
* Criação de uma conta na Azure (use o trial caso não tenha, é de graça)
* Criação de um Storage Account na Azure
* Seguir certinho os passos desse tutorial ;)

## Instalando o Docker
Baixe o Docker desktop de acordo com seu sistema operacional (se for Windows ele precisa ser PRO)
* Windows - https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe?utm_source=docker&utm_medium=webreferral&utm_campaign=dd-smartbutton&utm_location=module
* MAC/OS - https://desktop.docker.com/mac/main/arm64/Docker.dmg?utm_source=docker&utm_medium=webreferral&utm_campaign=dd-smartbutton&utm_location=module
* Linux - https://docs.docker.com/desktop/linux/install/

Siga a orientação do próprio site para fazer a instalação mas não tem muito segredo e pra saber qual a função do Docker vou deixar um videozinho rápido (12 minutos) pra você sair do zero.

[![O que é o Docker?](https://img.youtube.com/vi/ntbpIfS44Gw/0.jpg)](https://www.youtube.com/watch?v=ntbpIfS44Gw)

## Instalando o Editor de Texto
Nesse projeto vamos usar o `Visual Studio Code`, se você não conhece só baixa ele e instala, vou deixar o link de download ai fácil, caso já conheça e seja desses, "ai prefiro, o outro", para o bom andamento desse tutorial recomendo que você use esse, pois algumas funcionalidades desse projeto dependem diretamente dele.

Segue abaixo o link para Download de acordo com seu Sistema Operacional:
* Windows - https://code.visualstudio.com/docs/?dv=win
* MAC/OS - https://code.visualstudio.com/docs/?dv=osx
* Linux
   * DEB - https://code.visualstudio.com/docs/?dv=linux64_deb
   * RPM - https://code.visualstudio.com/docs/?dv=linux64_rpm

Com o Visual Studio Code instalado recomendo você usar o recurso `clonar repositório` onde você clona o repositório desse projeto pra sua máquina, já trazendo todos os documentos necessários para esse projeto, os dados e a estrutura de pastas que vamos usar, isso vai facilitar muito o processo. Talvez seja necessário a instalação de alguns plugins como Git, Docker e configurar o interpretador Python que vamos usar. Caso tenha alguma dificuldade em como fazer, aguarde o videozinho que vai dar uma facilitada, (se não tiver aqui ainda me cobre).

## Instalando o Airflow
Com o Docker instalado, vamos fazer o Download do `astro cli` que vai nos auxiliar na criação de um Airflow básico pra podermos dar sequência ao nosso projeto.

### Instalando o Astro CLI
O Airflow que vamos usar é suportado por uma empresa chamada Astronomer, ele encapsula o Airflow e usa com as ferramentas deles, tipo essa que vamos instalar o `astro cli`, é bem simples, não precisa se assustar. Segue o link com o processo de instalação para cada Sistema Operacional:
* Windows - https://docs.astronomer.io/astro/cli/install-cli?tab=windows#install-the-astro-cli
* MAC/OS - https://docs.astronomer.io/astro/cli/install-cli?tab=mac#install-the-astro-cli
* Linux - https://docs.astronomer.io/astro/cli/install-cli?tab=linux#install-the-astro-cli

### Subindo o ambiente Airflow no Docker
Usando o `astro cli` vamos iniciar o projeto e rodar um start, ele se carrega de baixar todas as imagens necessárias, se você nunca fez vai ficar besta com a facilidade.

1. Se você clonou o repositório como o indicado no passo de instalação do Editor de texto, basta entrar nesse path `projetorescue\ingestao\airflow`, já existem os arquivos de quando eu criei aqui, mas rodando denovo ele recria pro seu ambiente, se pedir pra sobrescrever, pode autorizar, faça pelo terminal ou CMD no Windows.
```
cd projetorescue/ingestao/airflow
airflow dev init
airflow dev start
```
Esses comandos vão baixar todos os arquivos necessários para criar o container do airflow, baixar as imagens e iniciar o serviço. O Airflow vai subir no endereço abaixo e vai pedir um usuário e uma senha onde o usuário é `admin` e a senha é `admin`.

Se deu tudo certo tente acessar por esse endereço na sua maquina: http://localhost:8080/home

Tem que aparecer uma tela assim:
![Login Airflow](https://github.com/AnselmoBorges/projetorescue/blob/main/imagens/login_airflow.png)

## Instalando o Python
Vamos rodar algumas coisinhas em Python, primeiro de tudo, se você já é programador nem vem zuar meus códigos (sou péssimo em programação mas atinjo meus objetivos, rs). Teremos que instalar o Python, no meu caso estou usando a versão 3.11 do Python (a mais recente no momento), para instalar no seu computador segue os links para cada sistema operacional.
* Windows - https://www.python.org/ftp/python/3.11.1/python-3.11.1-amd64.exe
* Linux - https://www.python.org/ftp/python/3.11.1/Python-3.11.1.tar.xz
* MAC/OS - https://www.python.org/ftp/python/3.11.1/python-3.11.1-macos11.pkg

Não tem muito segredo pra instalar, mas assim que terminar, rode o comando abaixo no seu CMD ou no Terminal de acordo com o sistema operacional que você está usando.

```
python --version
```
Se retornar algo mais ou menos assim, tá tudo certo!
```
Python 3.11.1
```
