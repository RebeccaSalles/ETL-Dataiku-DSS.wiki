## Fluxo ETL: SIM


A documentação a seguir apresenta o processo [ETL (extract, transform, load)](https://pt.wikipedia.org/wiki/Extract,_transform,_load) aplicado aos dados do SIM para indexação na [Plataforma de Ciência de Dados aplicada à Saúde](https://bigdata.icict.fiocruz.br/). O processo ETL aplicado consiste basicamente em:

__Extract__:
  - Acessar o servidor [FTP do Datasus](ftp://ftp.datasus.gov.br/dissemin/publicos/SIM/CID10/DORES/) e baixar os arquivos com extensão .rbc contendo os dados do SIM para cada estado e para cada ano disponível/desejado;
  - Converter os arquivos baixados para a extensão .rbf;
  - Converter os arquivos da extensão .rbf para .csv;
  - Juntar os arquivos em um único conjunto de dados para posterior tratamento.

__Transform__:
  - Tratar o conjunto de dados adquirido de maneira a:
    - Eliminar valores inválidos;
    - Decodificar e enriquecer os dados de acordo com [dicionário de dados do SIM](https://bigdata.icict.fiocruz.br/sites/bigdata.icict.fiocruz.br/files//SIM-DicionarioVariaveis.pdf).
    - Enriquecer os dados relacionados a município.
    - Enriquecer os dados relacionados a UF.
    - Enriquecer os dados relacionados a CID 10.

__Load__:
  - Indexar dados tratados do SIM em banco de dados Elasticsearch localizado em infraestrutura do [LNCC](http://www.lncc.br).
  - Coletar log de indexação.

A implementação de todo o fluxo ETL descrito foi feita no ambiente da ferramenta [Dataiku DSS](https://www.dataiku.com/dss/features/connectivity/). Uma visão geral do fluxo ETL é apresentada no diagrama a seguir:

<a href="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/fluxoETL_default.png">
<p align="center">
  <img width="700" src="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/fluxoETL_default.png">
</p></a>

Detalhes de código/dados da implementação do fluxo ETL são apresentados a seguir.

---
### Fase __Extract__:

#### 1: Acessando o servidor [FTP do Datasus](ftp://ftp.datasus.gov.br/dissemin/publicos/SIM/CID10/DORES/) e baixando os arquivos com extensão .rbc contendo os dados do SIM para cada estado e para cada ano disponível/desejado;

<a href="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/fluxoETL_ftp_conn.png">
<p align="center">
  <img width="600" src="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/fluxoETL_ftp_conn.png">
</p></a>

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
library(dataiku)
library(dplyr)

#Caminho para função "download.dbc.sim"
path.script = "https://github.com/RebeccaSalles/ETL-Dataiku-DSS/SIM/download.dbc.sim.r"

#Caminho FTP Datasus
ftp_path = "ftp://ftp.datasus.gov.br/dissemin/publicos/SIM/CID10/DORES/"

#Local para salvamento dos arquivos .dbc
path.data = "path_dbc_files"

#filtros (opcional)
#exemplos
estados = c("RJ")
anos = 2000:2014

#Carrega função "download.dbc.sim"
if(!exists("download.dbc.sim.r", mode="function")) source(path.script)

# Computa retorno da receita: nome dos arquivos .dbc baixados
datasus_files_list <- download.dbc.sim(ftp_path = ftp_path,
                                       dest_files_path = path.data,
                                       estados = estados,
                                       anos = anos)

# Retornando resultados para dataset Dataiku
dkuWriteDataset(datasus_files_list,"datasus_files_list",schema = TRUE)
```
#####  Retorno (exemplo):

<a href="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/preview_datasus.png">
<p align="center">
  <img width="400" src="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/preview_datasus.png">
</p></a>