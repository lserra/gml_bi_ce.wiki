# Sobre o Eda Tool

Para gerar insights de negócios através dos dados, é preciso que esses dados sejam de qualidade. E, para garantir a qualidade dos dados, é possível usar a Análise Exploratória de Dados (EDA). Através dela é possível identificar erros e detectar desvios.

Esta é uma aplicação open-source e segue as regras de [licenciamento GNU](https://github.com/lserra/gml_bi_ce/blob/main/LICENSE).

# Como funciona?

Primeiramente, você precisa [baixar](https://www.getmoreleads.com.br/download/) o banco de dados.

Este banco de dados contém 6M de empresas e o tamanho é de aproximadamente 500MB.

O Eda Tool, é uma ferramenta muito simples, intuitiva e fácil de usar, excelente para visuzalizar e explorar os dados com alguns poucos cliques do mouse, e ainda gerar insights de negócios valiosos.

### Conhecendo a ferramenta

A ferramenta está dividida em _menu principal_, _menu suspenso_ e a _grade de visualização e exploração de dados_. A barra de menu principal fica localizado no topo da página acima do nome das colunas e geralmente fica oculta. Para ativá-la, basta passar o mouse sobre o nome das colunas. Como na imagem abaixo:

![img.png](https://github.com/lserra/gml_bi_ce/blob/main/docs/images/img_4.png)

E, logo abaixo do menu principal, temos a grade de visualização e exploração dos dados.

Na barra de menu principal que encontramos no topo da página, os seguintes grupos de funcionalidades estão disponíveis: `Actions`, `Visualize`, `Highlight` e `Settings`.

* Actions: neste grupo, encontramos funcionalidades de manipulação de dados, como por exemplo: mostrar/ocultar colunas (show/hide columns), aplicar filtro customizado (custom filter), limpar coluna (clean column), etc.
* Visualize: neste grupo, encontramos funcionalidades de visualização de dados, como por exemplo: gráfico de linha, gráfico de barra, gráfico de pizza, mapa de calor, etc.
* Highlight: neste grupo, encontramos funcionalidades de destaque e sinalização que facilitam a análise de dados, como por exemplo: destacar Dtypes (Highlight Dtypes), esta é uma maneira rápida de verificar e ver se seus dados foram categorizados corretamente. Ao selecionar esta opção no ribbon menu, ele atribuirá uma cor de fundo específica a cada coluna de um tipo de dados específico.
* Settings: neste grupo, encontramos funcionalidades de configuração da ferramenta.

Uma outra possibilidade de obter estas mesmas funcionalidades, é através do `ribbon` menu:

![image](https://github.com/lserra/gml_bi_ce/assets/7805756/ce36ced7-e895-47d0-ac9f-83147fb82e7c)

Como funciona este ribbon menu? 

Para ativar o menu suspenso do ribbon menu, basta clicar no botão que aparece no centro em forma de triângulo ou seta.

O que é cada informação que aparece no ribbon menu? 

* no centro temos o que chamamos de menu suspenso,
* no canto inferior esquerdo temos a contagem total de linhas e
* no canto superior direito temos a contagem total de colunas

E, lembrando que, passando o mouse na parte superior do navegador (sobre o nome das colunas), exibirá os itens do menu principal que são semelhantes aos do ribbon menu que acabamos de conhecer. Para sair ou ocultar o menu suspenso do ribbon menu, basta clicar em qualquer lugar da grade de visualização e exploração dos dados.

Abaixo encontramos todas as funcionalidades disponíveis no ribbon menu.

![image](https://github.com/lserra/gml_bi_ce/assets/7805756/51a9bb65-ad37-4f62-ab91-b69e6f7192e5)

# Operações básicas

### Redimensionar colunas

Há duas maneiras de redimensionar as colunas: 

* Arrastando a borda direita da célula do cabeçalho da coluna e
* Alterando o valor da propriedade "Maximum Column Width" em `Settings` do menu principal.

### Copiar e Colar valores

![image](https://github.com/lserra/gml_bi_ce/assets/7805756/4bc1bb90-38b1-4bf5-a081-0ca9028d5bc4)

1. Para fazer a seleção das células, pressione a tecla Shift e clique em uma célula em seguida mantendo pressionada a tecla Shift, clique em outra célula. Isso acionará uma janela pop-up (ver imagem abaixo).

![image](https://github.com/lserra/gml_bi_ce/assets/7805756/d48235aa-74a5-4f4b-a871-a41c86bf9402)

2. Quando este popup aparecer, escolha se deseja incluir cabeçalhos em sua cópia clicando na caixa de seleção "Include Headers"

3. Para confirmar a operação clique no botão `Yes`

4. Então, vá para sua pasta de trabalho do Excel e execute o comando `Ctrl + V`, ou com o botão direito do mouse, escolha a opção "Colar" 

**NOTA:** Você também pode colar estes valores em um editor de texto padrão, e os dados serão delimitados por tabulações automaticamente.

### Exportar dados

Para exportar/baixar os dados para um formato de arquivo CSV e salvá-los em seu próprio computador, basta selecionar a opção "Export CSV" no ribbon menu.

### Alterar tema

Para mudar a aparência da ferramenta para o modo claro ou escuro, basta selecionar a opção "Theme Light" (modo claro) ou "Theme Dark" (modo escuro), no ribbon menu.

### Recarregar dados

Para recarregar os dados sem ter que sair e entrar na aplicação novamente, basta selecionar a opção "Reload Data", no ribbon menu.

### Finalizar aplicação

Para finalizar a aplicação, basta selecionar a opção "Shutdown", no ribbon menu.

# Outras funcionalidades

Segue uma visão geral das outras funcionalidades disponíveis na ferramenta, para realizar operações com os dados. 

1. **Describe**: visualize todas as colunas e seus tipos de dados, bem como detalhes individuais de cada coluna.
2. **Outlier Detection**: ao visualizar colunas inteiras e flutuantes no pop-up "Descrever", você verá no canto inferior direito uma alternância para Únicos e valores discrepantes.
3. **Summarize Data**: esta é uma funcionalidade muito poderosa que permite criar novos dados a partir dos dados carregados atualmente. As operações atualmente disponíveis são:

    * **Agregação**: consolide dados executando diferentes agregações em colunas por um índice específico.
    * **Pivot**: este é um wrapper simples em torno de `pandas.Dataframe.pivot` e `pandas.pivot_table`.
    * **Transpor**: transponha seus dados em um índice (mas, tenha cuidado, pois os dataframes podem ficar muito amplos se o seu índice tiver muitos valores exclusivos).

4. **Correlations**: apresenta uma matriz de correlação Pearson de todas as colunas numéricas em relação a todas as outras colunas numéricas.
5. **Missing Analysis**: é posível através de gráficos analisar a presença de dados ausentes (missing data) em seu conjunto de dados.
6. **Duplicates**: remover colunas/valores duplicados, bem como extrair dados duplicados em instâncias separadas.
7. **Charts**: criar gráficos personalizados com base em seus dados, como por exeplo: line, bar, stacked, pie, heat map, etc.

Estas são algumas das funcionalidades existentes e que estão disponíveis na ferramenta, para ajudar você na busca contínua de melhoraria da qualidade dos dados e também a impulsionar as suas análises e obter ótimos insights.

**IMPORTANTE:** Interessado em levar as suas habilidades de Análise e Exploração de Dados (EDA) para o próximo nível? 

Aprenda EDA em 100 páginas. Um tutorial rápido e prático. Projetado para iniciantes e especialistas, o livro digital (e-book) _The EDA Guide_ é uma referência abrangente que tem tudo o que você precisa para começar e dominar esta técnica para garantir a qualidade dos dados e gerar insights de negócios através dos dados. Então, faça o [download](https://www.getmoreleads.com.br/download/ebook) do livro digital (e-book).

# Limitações

- Os dados disponibilizados é uma parte do banco de dados completo.
- O banco de dados completo contém mais de 30 milhões de empresas.
- Para usar este banco de dados completo, você precisa escolher um [Plano](https://www.getmoreleads.com.br/plan/) e utilizar a nossa Solução Cloud.
- Ou você pode [fazer contato](mailto:service@getmoreleads.com.br), para saber mais sobre listas segmentadas que estejam mais adequado às suas necessidades.
- Esta versão do aplicativo não foi criada ou testada para rodar no Windows, apenas em Linux e Mac.
- Para rodar no Windows recomendamos o uso do Docker. ([Para saber mais sobre o Docker](https://docs.docker.com/get-docker/))

# Como usar o Eda Tool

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

```text
=========================== [ GML BI TOOLS ] =====================================
==================================================================================
[             W E L C O M E   T O   G M L   B I   T O O L S                      ]
==================================================================================

SETTINGS:
> Working dir: /gml_bi_ce
> Please, inform the BI tool: [ dash OR eda ]
eda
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
Ran 4 tests in 4.529s

OK
```

4-Depois dos testes da aplicação, na secão `STARTING APPLICATION`, um prompt surge
solicitando que entre com a informação da `UF`. Pois é, com este parâmetro de entrada
que a aplicação irá carregar os dados para análise e exploração:

```text
==================================================================================
[                          STARTING APPLICATION . . .                            ]
==================================================================================

> Enter UF:
RJ

2023-06-15 02:09:30,786 - INFO     - D-Tale started at: http://localhost:40000
```

5-Quando a aplicação finalizar a seleção e o carregamento dos dados, um link para
acessar a aplicação será fornecido.

6-Copie o endereço que aparece no seu terminal e cole no seu navegador (browser) de
internet.

**NOTA**: para acessar e usar esta ferramenta, não é necessário o uso de credenciais.

![img.png](https://github.com/lserra/gml_bi_ce/blob/main/docs/images/img_4.png)
