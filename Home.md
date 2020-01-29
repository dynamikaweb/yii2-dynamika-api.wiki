Manual de utilização da API
===================

base para o controller utilizado como restful api em projetos da dynamika, verificar documentação sobre o funcionamento para o consumo de dados.

## Serviços
lista de projetos compatíveis com a API:

* **CRP-SP:** https://crpsp.org/api

### Utilização

**Parametros de Entrada:**
 * `modulo` (obrigatório em view) modulo onde sera feito a consulta
 * `limit` (padrão: 1) limite de registros
 * `files` (padrão: 0) utilizar arquivos
 * `page` (padrão: 1) pagina de registros
 * `size` tamanho das imagens
 * `sort` ordenação dos registros 
 * `id` alias mais simples de  ***Modulo*Search[id]**

**Parametros de Saida:**
 * `name` Tipo da Saida
 * `message` Relatório da consulta
 * `code` 1 se existir algum dado em `data`
 * `status` codigo de estado da requisição (http code)
 * `type` class
 * `data` dados para consumo
 * `count` contagem de registros

<br/><br/>
## Disponibilidade
sempre retorna `"data":true` enquanto à api estiver em funcionado. 

request | `name` | `code` | `status` 
:------ | ------ | ------ | -------
/api | Status | 1 | 200 
```JSON
{"name":"api/status","message":"API está funcionando!","code":1,"status":200,"type":"yii\\web\\Application","data":true}
```
<br/><br/>
## Visualização
retorna os registros, o parametro `modulo` é obrigatório se estiver faltando ou não for autorizado vai ocorrer um erro.

request | `name` | `code` | `status`|
:------ | ------ | ------ | ------- |
/api/view | Bad Request | 0 | 400 |
/api/view?modulo=usuario | Forbiden | 0 | 403 |
/api/view?modulo=noticia | View | 1 | 200 |
/api/view?modulo=noticia&limit=5 | View | 1 | 200 |


```JSON
{"name":"Bad Request","message":"Parâmetros obrigatórios ausentes: modulo","code":0,"status":400,"type":"yii\\web\\BadRequestHttpException"}

{"name":"Forbidden","message":"Não autorizado!","code":0,"status":403,"type":"yii\\web\\HttpException"}

{"name":"Api/View","message":"Concluído com sucesso!","code":1,"status":200,"type":"yii\\web\\Application","data":[{"id":2356, ...}],"count":1}
```

### Ordenação
por padrão os registros ficam em ordem por ID, mas é possivel escolher a ordenação com os atributos do modulo

request | ordem |
:------ | :---- | 
/api/view?modulo=noticia&limit=10 | Ordenação padrão `DESC id` |
/api/view?modulo=noticia&limit=10&sort=titulo | Titulo Crescente `ASC titulo` | 
/api/view?modulo=noticia&limit=10&sort=-titulo | Titulo Decrescente `DESC titulo` | 
/api/view?modulo=noticia&limit=10&sort=-data_publicacao | Data Decrescente `DESC data_publicacao` | 

### Filtros 
para estabelecer filtros dos registros basta adicionar o parametro ***Modulo*Search[*atributo*]**, onde **Modulo** é o nome do modulo iniciando de letra maiscula, e **atributo** é o campo a ser buscado

request | filtro |
:------ | :---- | 
/api/view?modulo=noticia?NoticiaSearch[titulo]=Sexta+Feira | noticias que contem `sexta feira` no titulo |
/api/view?modulo=noticia?NoticiaSearch[old_importado]=1 | apenas noticias antigas importadas |
/api/view?modulo=noticia?NoticiaSearch[id]=555 | existe um alias de apenas `id`
/api/view?modulo=noticia?NoticiaSearch[destaque]=1&NoticiaSearch[fonte_link]=crpsp | dois ou mais filtros


<br/><br/>
## Arquivos

### Registros e Arquivos
pode ser feita uma busca conjunta por arquivos e registros, apenas adicionando o paremtro **files=true** na requisição. 

request |
:------ | 
/api/view?modulo=noticia?files=true |

```JSON
{"name":"Api/View","message":"Concluído com sucesso!","code":1,"status":200,"type":"yii\\web\\Application","data":[{"id":2356, ..., "files":[...]}],"count":1}
```

### Apenas arquivos
**Parametros de Entrada:**
 * `size` (opcional, padrão é `thumb_`) tamanho das imagens (`original_`, `maior_` `media_`, `thumb_`)
 * `id` (obrigatório) registro

request | `name` | `code` | `status` 
:------ | ------ | ------ | -------
/api/files?modulo=noticia&id=555 | Files | 1 | 200 
/api/files?modulo=noticia&id=555&size=original_ | Files | 1 | 200 

```JSON
{"name":"Files","message":"Concluído com sucesso!","code":1,"status":200,"type":"yii\\web\\Application","data":[{"local":"arquivos","url":"https://crpsp.org/uploads/noticia/3820/original_VbWlnRBvaU3o6bgQUxTmW5toLwar3poW.png"}],"count":1}
```
