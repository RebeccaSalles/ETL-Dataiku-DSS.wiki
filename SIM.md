## Fluxo ETL: SIM


A documentação a seguir apresenta o processo [ETL (extract, transform, load)](https://pt.wikipedia.org/wiki/Extract,_transform,_load) aplicado aos dados do SIM para indexação na [Plataforma de Ciência de Dados aplicada à Saúde (PCDaS)](https://bigdata.icict.fiocruz.br/). O processo ETL aplicado consiste basicamente em:

__Extract__:
  - Acessar o servidor [FTP do Datasus](ftp://ftp.datasus.gov.br/dissemin/publicos/SIM/CID10/DORES/) e baixar os arquivos com extensão .dbc contendo os microdados anônimos do SIM para cada estado e para cada ano disponível/desejado;
  - Converter os arquivos baixados para a extensão .dbf;
  - Ler e unir os arquivos em um único conjunto de dados para posterior tratamento.

__Transform__:
  - Tratar o conjunto de dados adquirido de maneira a:
    - Eliminar valores inválidos;
    - Decodificar e enriquecer os dados de acordo com [dicionário de dados do SIM](https://bigdata.icict.fiocruz.br/sites/bigdata.icict.fiocruz.br/files//SIM-DicionarioVariaveis.pdf);
    - Enriquecer os dados relacionados a município;
    - Enriquecer os dados relacionados a UF;
    - Enriquecer os dados relacionados a CID 10;
    - Enriquecer os dados relacionados a idade.

__Load__:
  - Indexar dados tratados do SIM em banco de dados NoSQL [Elasticsearch](https://www.elastic.co/) localizado em infraestrutura do [PCDaS](https://bigdata.icict.fiocruz.br/) no [LNCC](http://www.lncc.br);
  - Coletar log de indexação.

A implementação de todo o fluxo ETL descrito foi feita no ambiente da ferramenta [Dataiku Data Science Studio (DSS)](https://www.dataiku.com/dss/features/connectivity/). Uma visão geral do fluxo ETL é apresentada no diagrama a seguir:

<a href="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/fluxoETL_default.png">
<p align="center">
  <img width="700" src="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/fluxoETL_default.png">
</p></a>

Detalhes de código/dados da implementação do fluxo ETL são apresentados a seguir.

---
### Fase __Extract__:

<a href="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/fluxoETL_default_extract.png">
<p align="center">
  <img width="450" src="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/fluxoETL_default_extract.png">
</p></a>

#### 1: Acessando o servidor [FTP do Datasus](ftp://ftp.datasus.gov.br/dissemin/publicos/SIM/CID10/DORES/) e baixando os arquivos com extensão .dbc contendo os dados do SIM para cada estado e para cada ano disponível/desejado;

#####  Código R:

######   Função para fazer download de arquivos .dbc do SIM a partir do FTP do Datasus:
```r
download.dbc.sim <- function(ftp_path = "ftp://ftp.datasus.gov.br/dissemin/publicos/SIM/CID10/DORES/",
                         dest_files_path = getwd(),
                         estados = NULL, anos = NULL){
  require(RCurl)
  require(tidyverse)
  
  url <- ftp_path
  #userpwd <- "yourUser:yourPass"
  #recupera o nome dos arquivos em ftp_path
  filenames <- getURL(url, userpwd = NULL,
                      ftp.use.epsv = FALSE,dirlistonly = TRUE)
  filenames <- unlist(strsplit(filenames,"\n"))
  filenames <- data.frame(filename=filenames)
  filenames <- data.frame(lapply(filenames, as.character), stringsAsFactors=FALSE)
  
  #filtra os estados desejados se estes forem especificados
  if(!is.null(estados)){
    filenames <- filenames %>%
      filter(str_detect(filename, paste(estados,sep="",collapse = '|')))
  }
  #filtra os anos desejados se estes forem especificados
  if(!is.null(anos)){
    filenames <- filenames %>%
      filter(str_detect(filename, paste(anos,sep="",collapse = '|')))
  }
  
  #faz download dos arquivos selecionados e salva os arquivos em dest_files_path
  for (filename in filenames$filename) {
    download.file(paste(url, filename, sep = ""), paste(dest_files_path, "/", filename, sep = ""))
  }
  
  #retorna um data.frame com os nomes e caminho dos arquivos
  return(data.frame(file_name=filenames$filename,file_path=dest_files_path))
}
```
######   Código para fazer download de arquivos .dbc do SIM a partir do FTP do Datasus:
```r
#============[INTERAÇÂO DATAIKU]============
library(dataiku)
library(dplyr)
#===========================================

#Caminho para função "download.dbc.sim"
path.script = "https://github.com/RebeccaSalles/ETL-Dataiku-DSS/SIM/download.dbc.sim.r"

#Caminho FTP Datasus
ftp_path = "ftp://ftp.datasus.gov.br/dissemin/publicos/SIM/CID10/DORES/"

#============[EDITAR]============
#Local para salvamento dos arquivos .dbc
path.data = "path_dbc_files"
#================================

#============[OPCIONAL]============
#filtros de estado e/ou anos
estados = c("RJ") #exemplo
anos = 2000:2014 #exemplo
#==================================

#Carrega função "download.dbc.sim"
if(!exists("download.dbc.sim.r", mode="function")) source(path.script)

# Computa retorno da receita: nome dos arquivos .dbc baixados
datasus_files_list <- download.dbc.sim(ftp_path = ftp_path,
                                       dest_files_path = path.data,
                                       estados = estados,
                                       anos = anos)

#============[INTERAÇÂO DATAIKU]============ -> Alternativa: salvar data.frame em arquivo .csv 
# Retornando resultados para dataset Dataiku
dkuWriteDataset(datasus_files_list,"datasus",schema = TRUE)
#===========================================
```
#####  Retorno (exemplo):

<a href="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/preview_datasus.png">
<p align="center">
  <img width="400" src="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/preview_datasus.png">
</p></a>

#### 2: Convertendo os arquivos baixados para a extensão .dbf e então lendo e unindo os arquivos em um único conjunto de dados no Dataiku DSS para posterior tratamento.

#####  Código R:

######   Função para converter, ler e unir os arquivos de dados do SIM:
```r
load.dbc.sim <- function(files){
  require(read.dbc)
  
  do_from_DBC = data.frame()
  
  for(f in files){
    bind_rows( do_from_DBC, read.dbc(f) ) -> do_from_DBC
  }
  
  return(do_from_DBC)
}
```
######   Código para converter, ler e unir arquivos de dados do SIM e escrever conjunto de dados resultantes no Dataiku DSS:
```r
#============[INTERAÇÂO DATAIKU]============
library(dataiku)
library(dplyr)
#===========================================

#Instala o pacote "read.dbc"
#install.packages("read.dbc") 

#Caminho para função "load.dbc.sim"
path.script = "https://github.com/RebeccaSalles/ETL-Dataiku-DSS/SIM/load.dbc.sim.r"

#Carrega função "load.dbc.sim"
if(!exists("load.dbc.sim", mode="function")) source(path.script)

#============[INTERAÇÂO DATAIKU]============  -> Alternativa: leitura de data.frame a partir de arquivo .csv
#Acessa lista de arquivos baixados para posterior conversão e leitura 
datasus_files_list <- dkuReadDataset("datasus")
#===========================================

#Concatena caminhos e nomes dos arquivos
datasus_files_list <- paste(datasus_files_list$file_path,datasus_files_list$file_name,sep="")

# Computa retorno da receita: dados do SIM advindos de todos os arquivos .dbc baixados
do_from_DBC <- load.dbc.sim(datasus_files_list)

#============[INTERAÇÂO DATAIKU]============ -> Alternativa: salvar data.frame em arquivo .csv
# Retornando resultados para dataset Dataiku
dkuWriteDataset(do_from_DBC, "DORES",schema = TRUE)
#===========================================
```
#####  Retorno (exemplo):

<a href="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/preview_DORES.png">
<p align="center">
  <img width="1000" src="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/preview_DORES.png">
</p></a>

---
### Fase __Transform__:

<a href="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/fluxoETL_default_transform.png">
<p align="center">
  <img width="300" src="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/fluxoETL_default_transform.png">
</p></a>

A transformação/preparação dos dados foi feita utilizando-se funcionalidades (processors) disponíveis no ambiente da ferramenta [Dataiku Data Science Studio (DSS)](https://www.dataiku.com/dss/features/connectivity/).

#### 1: Eliminando valores inválidos:

#### 2: Decodificando e enriquecendo os dados:

#### 3: Enriquecendo os dados relacionados a município:
[Dados - Município](ftp://ftp.datasus.gov.br/dissemin/publicos/SIM/CID10/TABELAS/CADMUN.xls)

#### 4: Enriquecendo os dados relacionados a UF:
[Dados - UF](ftp://ftp.datasus.gov.br/dissemin/publicos/SIM/CID10/TABELAS/TABUF.DBF)

#### 5: Enriquecendo os dados relacionados a CID 10:
[Dados - CID10 - Capítulos](ftp://ftp.datasus.gov.br/dissemin/publicos/SIM/CID10/TABELAS/CADMUN.xls)
[Dados - CID10 - Grupos](ftp://ftp.datasus.gov.br/dissemin/publicos/SIM/CID10/TABELAS/CADMUN.xls)
[Dados - CID10 - Categorias](ftp://ftp.datasus.gov.br/dissemin/publicos/SIM/CID10/TABELAS/CADMUN.xls)
[Dados - CID10 - Subcategorias](ftp://ftp.datasus.gov.br/dissemin/publicos/SIM/CID10/TABELAS/CADMUN.xls)

#### 6: Enriquecendo os dados relacionados a idade:

#### Retorno (exemplo):

<a href="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/preview_DORES_preparados.png">
<p align="center">
  <img width="1000" src="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/preview_DORES_preparados.png">
</p></a>

---
### Fase __Load__:

<a href="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/fluxoETL_default_load.png">
<p align="center">
  <img width="400" src="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/fluxoETL_default_load.png">
</p></a>

#### 1: Indexando dados tratados do SIM em banco de dados NoSQL [Elasticsearch](https://www.elastic.co/);

Uma vez finalizada a trasformação/preparação dos dados, estes são indexados em um servidor de banco de dados NoSQL [Elasticsearch](https://www.elastic.co/) localizado em infraestrutura do [PCDaS](https://bigdata.icict.fiocruz.br/) no [LNCC](http://www.lncc.br).

#####  Código Python:

######   O código utilizado para indexação está disponível em formato Jupyter Notebook: [Notebook Python](https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/SIM_Elasticsearch.ipynb)

#####  Retorno - log de indexação (exemplo):

<a href="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/preview_bulk_elasticsearch.png">
<p align="center">
  <img width="400" src="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/preview_bulk_elasticsearch.png">
</p></a>

---
###  Dicionário de variáveis - SIM:

###### O dicionário de variáveis do conjunto de dados resultante de todo o tratamento realizado está disponível na [PCDaS](https://bigdata.icict.fiocruz.br/): 

[Dicionário de variáveis - SIM](https://bigdata.icict.fiocruz.br/sites/bigdata.icict.fiocruz.br/files//SIM-DicionarioVariaveis.pdf)

---
### Dashboards Kibana:

Os dados SIM indexados no [Elasticsearch](https://www.elastic.co/) possibilitam o desenvovimento de dashboards [Kibana](https://www.elastic.co/products/kibana) para a visualização simples, rápida e dinâmica de grandes quantidades de dados. Os dashboards desenvolvidos estão disponíveis para visualização no [PCDaS](https://bigdata.icict.fiocruz.br/)):

[Galeria Visual - SIM](https://bigdata.icict.fiocruz.br/galeria-visual-sim)
