## Navegue pelo documento:

* [Arquitetura](https://github.com/InovaCPS/busca-lattes/wiki#arquitetura-teste)

# Arquitetura

Este sistema adota a filosofia de microsserviços. O MPV contém três sistemas independentes:

1. Extrator Lattes: roda entre 22h e 6h todos os dias, baixando um currículo a cada 10 segundos. Isso é suficiente para baixar o currículo de cada professor pelo menos a cada 7 dias. Salva o XML em um repositório (tipo S3 ou disco local). 

2. Indexador: roda uma vez por dia a partir das 6h. Indexa todos os XML do repositório em um index whoosh na ram e sobe os files para outro repositório. 

3. API: mantém o index na RAM e serve consultas via REST. Renova o index da RAM às 0h. 

Vamos testar para ver quanto consome de RAM e processamento. Talvez os 3 serviços possam até residir na mesma máquina.
