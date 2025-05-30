# Sobre o Dashtool

Ferramenta de análise de dados, que permite filtrar e segmentar as empresas de acordo com as suas necessidades, para obter mais leads e como consequência aumentar as vendas e também a receita.

Um outro ponto positivo, é a possíbilidade de integrar os dados segmentados com as nossas outras ferramentas: 
- CRM, para obter um melhor entendimento e aproveitamento do relacionamento com o seu Cliente
- Reputation, para monitorar e acompanhar a imagem e a reputação da empresa e da marca junto ao mercado, consumidor e órgãos reguladores
- Feedback, para coletar comentários e medir a satisfação dos seus clientes e consumidores em torno do seu produto/serviço

Esta é uma aplicação open-source e segue as regras de [licenciamento GNU](https://github.com/lserra/gml_bi_ce/blob/main/LICENSE).

# Como funciona?

Primeiramente, você precisa [baixar](http://www.leadsgeneration.com.br/) o banco de dados.

Este banco de dados contém 6M de empresas e o tamanho é de aproximadamente 500MB.

O **Dashtool**, é uma ferramenta muito simples e fácil de usar, excelente para obter
informações rápidas e gerar leads. 

A ferramenta apresenta as seguintes seções: about the data, filter by, data indicators, data aggregate, data distribution, data preview, data protection.

- Seção `About the data` esconde uma mensagem sobre os dados. Então, para saber mais sobre os dados, basta clicar sobre a caixa e o texto irá aparecer. Para ocultar ou esconder o texto novamente, basta clicar novamente sobre a caixa. 

- Seção `Filter by` é o ponto de partida da aplicação. Para aplicar um filtro, basta selecionar o valor de `UF`, `Município` e `Tamanho da Empresa`. A medida que os valores são selecionados, todas as outras informações são atualizadas automaticamente.

- Seção `Data Indicators` é apresentado os indicadores de quantidade de empresas encontradas. O primeiro indicador `empresas` representa o total de empresas. O segundo indicador `empresas individual` representa a quantidade de empresas do tipo empresa individual. O terceiro indicador `empresas soc anônima` representa a quantidade de empresas do tipo sociedade anônima. O quarto indicador `empresas soc limitada` representa a quantidade de empresas do tipo sociedade limitada. A ideia destes indicadores é apresentar em números absolutos o potencial de leads, segmentado por UF, Município e Porte (Tamanho da Empresa).

As seções descritas acima podem ser visualizadas na figura abaixo:

![img.png](https://github.com/lserra/gml_bi_ce/blob/main/docs/images/img_1.png)

- Seção `Data Aggregate` é apresentado os dados consolidados (Top 5) por bairro e atividade econômica (Cnae Fiscal). A ideia desta seção é identificar: a) quais são os principais bairros, b) quais são as principais atividades econômicas.

- Seção `Data Distribution` é apresentado gráficos que facilitam a análise e a interpreteção dos dados. A ideia desta seção é entender como as empresas encontradas estão distribuídas em termos de estrutura e opção pelo mei: a) qual a proporção de empresas que possui 1 ou mais filiais, b) qual a proporção de empresas que são optantes pelo MEI. Duas importantes análises para medir e avaliar o potencial e a qualidade do funil dos seus leads.

As seções descritas acima podem ser visualizadas na figura abaixo:

![img_1.png](https://github.com/lserra/gml_bi_ce/blob/main/docs/images/img_2.png)

- Seção `Data Preview` é apresentado uma lista de empresas com todas as colunas existentes no banco de dados. Esta lista, é um preview das 10 primeiras empresas encontradas. [Para saber mais sobre a descrição dos dados disponíveis](https://github.com/lserra/gml_bi_ce/blob/main/data/input/README.md). Além disso, você pode exportar/baixar os dados para um formato de arquivo CSV e salvá-los em seu próprio computador. Para isso, basta clicar no botão `Export all data`.

- Seção `Data Protection` esconde uma mensagem sobre a lei de proteção dos dados (LGPD). Então, para saber mais sobre a Lei Geral de Proteção do Dados, basta clicar sobre a caixa e o texto (abaixo) irá aparecer. Para ocultar ou esconder o texto novamente, basta clicar novamente sobre a caixa. 


>> Os dados apresentados, são dados **NÃO SENSÍVEIS** e de **ORIGEM PÚBLICA**, e não 
requerem autorização prévia para exibição conforme
[Decreto nº 8.777/2016](http://www.planalto.gov.br/CCIVIL_03/_Ato2015-2018/2016/Decreto/D8777.htm),
que institui a **Política de Dados Abertos** e pela 
[Lei nº 12.527/2011](http://www.planalto.gov.br/ccivil_03/_ato2011-2014/2011/lei/l12527.htm),
que regulamenta a **Garantia de acesso a Informações** previsto na Constituição Federal.
Apesar da legalidade, respeitamos aqueles que expressam ativamente seu desejo em ocultar 
seus dados. Para isso utilize o link para 
[Solicitar Privacidade](https://docs.google.com/forms/d/e/1FAIpQLSdZHasbzkF4elevb2V7XuM8q3FPrwYqdkQwpUs_sHBHKpOP7w/viewform).


As seções descritas acima podem ser visualizadas na figura abaixo:

![img_2.png](https://github.com/lserra/gml_bi_ce/blob/main/docs/images/img_3.png)

# Limitações

- Os dados disponibilizados é uma parte do banco de dados completo.
- O banco de dados completo contém mais de 30 milhões de empresas.
- Para usar este banco de dados completo, você precisa escolher
  um [Plano](http://www.leadsgeneration.com.br/) e utilizar a nossa Solução Cloud.
- Ou você pode [fazer contato](mailto:comercial@getmoreleads.com.br), para saber mais
  sobre listas segmentadas que estejam mais adequado às suas necessidades.
- Esta versão do aplicativo não foi criada ou testada para rodar no Windows, apenas em
  Linux e Mac.
- Para rodar no Windows recomendamos o uso do Docker. ([Para saber mais sobre o Docker](https://docs.docker.com/get-docker/))

# Como usar o Dashtool

1-Após clonar o repositório e baixar o banco de dados, você precisa mover este banco de
dados para o seguinte caminho: `../gml_bi_ce/data/output`

2-Usando a janela do terminal, execute os comandos abaixo, para criar um _docker image_:

```shell
$ cd gml_bi_ce
$ bash build_local_image.sh
>>> Initializing Docker-App image for gml_cnpj/bi_ce . . .
[+] Building 156.3s (13/13) FINISHED                                                                                                                                              
 => [internal] load build definition from dockerfile-bi                                                                                                                      0.1s
 => => transferring dockerfile: 671B                                                                                                                                         0.0s
 => [internal] load .dockerignore                                                                                                                                            0.1s
 => => transferring context: 264B                                                                                                                                            0.0s
 => [internal] load metadata for docker.io/library/python:3.9-buster                                                                                                         3.8s
 => [auth] library/python:pull token for registry-1.docker.io                                                                                                                0.0s
 => [1/7] FROM docker.io/library/python:3.9-buster@sha256:f350d5f7d979b56ea473b6c8520c506d4a1b5befb9abbc53e8b9cd79da1a920b                                                   4.7s
 => => resolve docker.io/library/python:3.9-buster@sha256:f350d5f7d979b56ea473b6c8520c506d4a1b5befb9abbc53e8b9cd79da1a920b                                                   0.0s
 => => sha256:22ec6efe74fe398590a377b89564306a65219da61ff69bb9f0a0eb0d5e4e9728 18.00MB / 18.00MB                                                                             2.6s
 => => sha256:f350d5f7d979b56ea473b6c8520c506d4a1b5befb9abbc53e8b9cd79da1a920b 988B / 988B                                                                                   0.0s
 => => sha256:aa07d07889c780f24b3a07f34e555d96f1e5dcbf271b80f3a40f6f2e46f6a3ba 2.01kB / 2.01kB                                                                               0.0s
 => => sha256:1459e87f643f74ca6e5cc61c5014c315ebccb18ff187aae790dfdb5b683251d3 7.51kB / 7.51kB                                                                               0.0s
 => => sha256:0d632624a7af80e1aebbec1b8f842a1b4e5371c8abca7c1f5595414909e2f077 244B / 244B                                                                                   0.4s
 => => sha256:9d2b86380a872b28824680589b267370fb9032d49dc81550553ce0b65a28a2b7 2.85MB / 2.85MB                                                                               1.2s
 => => extracting sha256:22ec6efe74fe398590a377b89564306a65219da61ff69bb9f0a0eb0d5e4e9728                                                                                    1.5s
 => => extracting sha256:0d632624a7af80e1aebbec1b8f842a1b4e5371c8abca7c1f5595414909e2f077                                                                                    0.0s
 => => extracting sha256:9d2b86380a872b28824680589b267370fb9032d49dc81550553ce0b65a28a2b7                                                                                    0.3s
 => [internal] load build context                                                                                                                                            0.0s
 => => transferring context: 12.76kB                                                                                                                                         0.0s
 => [2/7] WORKDIR /gml_bi_ce                                                                                                                                                 0.1s
 => [3/7] COPY ../.. .                                                                                                                                                       4.3s
 => [4/7] RUN apt-get update && apt-get install -y     build-essential     curl     software-properties-common     && rm -rf /var/lib/apt/lists/*                           18.1s
 => [5/7] RUN pip install --upgrade pip                                                                                                                                      5.8s 
 => [6/7] RUN pip install --no-cache-dir --trusted-host pypi.python.org -r requirements.txt                                                                                107.6s 
 => [7/7] RUN chmod a+x *.sh && chmod a+x *.py                                                                                                                               0.4s 
 => exporting to image                                                                                                                                                      11.2s 
 => => exporting layers                                                                                                                                                     11.2s 
 => => writing image sha256:3152e6dd86cdd97d5952bff88efb2f33439e573fc2bbced381f9e9aee3ec2c38                                                                                 0.0s 
 => => naming to docker.io/gml_cnpj/bi_ce:1.0         
```

**NOTA**: certifique-se de que o Docker está instalado no seu computador e que ele está
ativo. Se você observar o retorno da mensagem de erro abaixo, provavelmente você não
possui o Docker instalado, ou ele não está ativo.

```text
ERROR: Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker
daemon running?
```

3-Em seguida, execute o comando abaixo, para ativar o _docker container_:

```shell
$ bash start_local_container.sh
=========================== [ GML BI TOOLS ] =====================================
==================================================================================
[             W E L C O M E   T O   G M L   B I   T O O L S                      ]
==================================================================================

SETTINGS:
> Working dir: /gml_bi_ce
> Please, inform the BI tool: [ dash OR eda ]
dash
```

4-Neste momento é possível escolher qual ferramenta usar. Se você deseja usar a
ferramenta para obter informação rápida e gerar leads, então digite `dash`.

```text
==================================================================================
[                         CHECKING APPLICATION . . .                             ]
==================================================================================

===> [OK] - '/data' directory found!
===> [OK] - '/logs' directory found!
===> [OK] - '/src' directory found!
===> [OK] - SCRIPT: put_bt_empresas_in_dw.py found
===> [OK] - SCRIPT: dw_operations.py found
===> [OK] - SCRIPT: logger_app.py found
===> [OK] - SCRIPT: wat.py found
===> [OK] - SCRIPT: config.py found
===> [OK] - SCRIPT: dash_tool.py found
===> [OK] - SCRIPT: eda_tool.py found
===> [OK] - SCRIPT: login.py found
===> [OK] - SCRIPT: test_gml_bi.py found

==================================================================================
[                           TESTING APPLICATION . . .                            ]
==================================================================================

....
----------------------------------------------------------------------
Ran 4 tests in 9.899s

OK

==================================================================================
[                          STARTING APPLICATION . . .                            ]
==================================================================================


Collecting usage statistics. To deactivate, set browser.gatherUsageStats to False.


  You can now view your Streamlit app in your browser.

  URL: http://0.0.0.0:8501
```

5-Copie o endereço que aparece no seu terminal e cole no seu navegador (browser) de
internet. Também é possível acessar a aplicação usando o seguinte endereço:
`http://localhost:8501`

6-Para entrar na aplicação, use as seguintes credenciais (user/password):
`admin`/`admin`.

![img.png](https://github.com/lserra/gml_bi_ce/blob/main/docs/images/img_7.png)
