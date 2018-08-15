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

A implementação de todo o fluxo ETL descrito foi feita no ambiente da ferramenta [Dataiku DSS](https://www.dataiku.com/dss/features/connectivity/) para a , que pode ser melhor visualizado na imagem a seguir:

<a href="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/fluxoETL_default.png">
<p align="center">
  <img width="700" src="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/fluxoETL_default.png">
</p></a>

Detalhes de código/dados da implementação do fluxo ETL são apresentados a seguir.

---
### Fase __Extract__:

- Acessando o servidor [FTP do Datasus](ftp://ftp.datasus.gov.br/dissemin/publicos/SIM/CID10/DORES/) e baixando os arquivos com extensão .rbc contendo os dados do SIM para cada estado e para cada ano disponível/desejado;

<a href="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/fluxoETL_default.png">
<p align="center">
  <img width="600" src="https://github.com/RebeccaSalles/ETL-Dataiku-DSS/blob/master/SIM/fluxoETL_ftp_conn.png">
</p></a>

  - Código R:
