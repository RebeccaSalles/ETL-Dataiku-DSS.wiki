### Fluxo ETL: SIM

A documentação a seguir apresenta o processo [ETL (extract, transform, load)](https://pt.wikipedia.org/wiki/Extract,_transform,_load) aplicado aos dados do SIM para indexação na [Plataforma de Ciência de Dados aplicada à Saúde](https://bigdata.icict.fiocruz.br/). O processo ETL aplicado consiste em:

__Extract__:
  - Acessar o servidor [FTP do Datasus](ftp://ftp.datasus.gov.br/dissemin/publicos/SIM/CID10/DORES/) e baixar os arquivos com extensão .rbc contendo os dados do SIM para cada estado e para cada ano disponível/desejado;
  - Converter os arquivos baixados para a extensão .rbf;
  - Converter os arquivos da extensão .rbf para .csv;
  - Juntar os arquivos em um único conjunto de dados para posterior tratamento.

__Transform__:
  - Tratar o conjunto de dados adquirido de maneira a:
    - Eliminar valores inválidos;
    - Decodificar e enriquecer os dados de acordo com [dicionário de dados do SIM]().
    - Enriquecer os dados relacionados a município.
    - Enriquecer os dados relacionados a UF.
    - Enriquecer os dados relacionados a CID 10.

__Load__:
  - Indexar dados tratados do SIM em banco de dados Elasticsearch localizado em infraestrutura do [LNCC](http://www.lncc.br).
  - Coletar log de indexação.

Foi utilizada a ferramenta Dataiku DSS para a aplicação de todo o fluxo ETL descrito. O fluxo ETL aplicado pode ser melhor visualizado na imagem a seguir:

![GitHub Logo](RebeccaSalles/ETL-Dataiku-DSS/SIM/fluxoETL_default.png)

