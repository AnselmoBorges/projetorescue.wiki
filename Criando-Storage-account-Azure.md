## Criando o Storage Account:
Na Azure quando vamos criar qualquer recurso lá sempre é necessário criar um `Resource Group` é uma maneira lógica de agrupar todos os serviços que uso de acordo com o projeto ou finalidade, fica fácil até pra cobrar de uma determinada área de sua empresa por exemplo. Na Azure é um pouco diferente de outras clouds o conceito de armazenamento, tenho até um post no Medium falando disso, caso tenha interesse segue o [Link aqui](https://medium.com/rescuepoint/azure-4-awsers-armazenamento-66d10f2b80eb) de uma comparação com AWS caso você já conheça.

No nosso caso vamos criar:
* Um storage Account dentro do resource group `projetorescue` com as seguintes configurações
   * nome `storagerescue`
   * ativar sistema de hierarquia que possibilita o uso de ADLS Gen2 (no artigo do Medium explica eu acho)
   * ativar o acesso público, como não vamos ter nada de importante lá tá de boa.
   * ativar a redundância somente Local, é o mais barato e o tiering pode ser Hot, como nosso volume é baixo nem pega nada.
   * vamos criar um container de dados de nome `dados`.

Todos os dados de entrada na Azure são gratuito, se eu mandar 1 Terabyte de dados pra lá o custo é zero, a tarifação é feita em cima da consulta desse dado, quando formos mais a diante explico novamente.

Segue um videozinho explicando esse procedimento (se não tiver aqui ainda me cobre!)