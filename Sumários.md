
- [Aula 01 - Apresentação](#aula-01---apresenta%C3%A7%C3%A3o)
- [Aula 02 - Enquadramento da UC de PI. Linguagem JavaScript e plataforma Node.js](#aula-02---enquadramento-da-uc-de-pi-linguagem-javascript-e-plataforma-nodejs)
- [Aula 03 - Linguagem JavaScript: Variáveis e *scope*, tipos primitivos, objetos e arrays](#aula-03---linguagem-javascript-vari%C3%A1veis-e-scope-tipos-primitivos-objetos-e-arrays)
- [Aula 04 - Linguagem JavaScript: Funções](#aula-04---linguagem-javascript-fun%C3%A7%C3%B5es)
- [Aula 05 - Linguagem JavaScript: Funções (continuação)](#aula-05---linguagem-javascript-fun%C3%A7%C3%B5es-continua%C3%A7%C3%A3o)
- [Aula 06 - JavaScript: funções em prototype de Array e `this` em *arrow functions*](#aula-06---javascript-fun%C3%A7%C3%B5es-em-prototype-de-array-e-this-em-arrow-functions)
- [Aula 07 - Node.js: Introdução](#aula-07---nodejs-introdu%C3%A7%C3%A3o)
- [Aula 08 - Node.js: Objeto `process`. Criação de módulos](#aula-08---nodejs-objeto-process-cria%C3%A7%C3%A3o-de-m%C3%B3dulos)
- [Aula 09 - Node.js: Networking](#aula-09---nodejs-networking)
- [Aula 10 - Node.js: Networking - part 2](#aula-10---nodejs-networking---part-2)
- [Aula 11 - URI. HTTP (Introdução)](#aula-11---uri-http-introdu%C3%A7%C3%A3o)
- [Aula 12 - HTTP: resposta HTTP; métodos e sua semântica](#aula-12---http-resposta-http-m%C3%A9todos-e-sua-sem%C3%A2ntica)
- [Aula 13 - Aula prática](#aula-13---aula-pr%C3%A1tica)
- [Aula 14 - NPM. Utilização do módulo `request`](#aula-14---npm-utiliza%C3%A7%C3%A3o-do-m%C3%B3dulo-request)
- [Aula 15 - ElasticSearch](#aula-15---elasticsearch)
- [Aula 16 - Aula prática](#aula-16---aula-pr%C3%A1tica)
- [Aula 17 - Aula prática](#aula-17---aula-pr%C3%A1tica)
- [Aula 18 - Módulo Express](#aula-18---m%C3%B3dulo-express)
- [Aula 19 - Módulo Express: Middlewares, Routing](#aula-19---m%C3%B3dulo-express-middlewares-routing)
- [Aula 20 - Promises. Testes com Mocha e Chai](#aula-20---promises-testes-com-mocha-e-chai)
- [Aula 21 - `Promise.all()`. Node scripts](#aula-21---promiseall-node-scripts)
- [Aula 22 - Aplicação B4. Async/await. Cookies HTTP](#aula-22---aplica%C3%A7%C3%A3o-b4-asyncawait-cookies-http)
- [Aula 23 - Módulos `request-promise` e `fetch`](#aula-23---m%C3%B3dulos-request-promise-e-fetch)
- [Aula 24 - Linguagem HTML](#aula-24---linguagem-html)
- [Aula 25 - Linguagem CSS](#aula-25---linguagem-css)

---

# Aula 01 - Apresentação

_20-02-2019 (20:00/23h00 - G.2.06)_

**Sumário**

- Apresentação da disciplina de Programação na Internet -- PI
- Regras de avaliação
- Bibliografia
- Documentação suplementar: [nodeschool.io](https://nodeschool.io/) e [github.com/maxogden/art-of-node](https://github.com/maxogden/art-of-node)

---

# Aula 02 - Enquadramento da UC de PI. Linguagem JavaScript e plataforma Node.js

_22-02-2019 (18:30/20h00 - G.0.13)_

- World Wide Web (WWW)
  - História
  - Arquitetura
    - Cliente (*browser*)
    - Servidor de hipertexto
    - Protocolo de interação entre cliente e servidor (*Hypertext Transfer Protocol*)

- Arquitetura Cliente <=> Servidor
- Distinção entre tecnologias Web de cliente (browser) e servidor.
  - Cliente: HTML, CSS, JavaScript
  - Servidor: **Node.js**, PHP, Java, .NET, C/C++, etc.
- Evolução histórica de PI e crescendo da importância do Javascript. 
- Evolução da tecnologia de servidor até ao **Node.Js**.
  
---
**Recursos**

- World Wide Web - [Proposta original](https://www.w3.org/History/1989/proposal.html) de *Tim Berners-Lee*
- [Node.js](https://nodejs.org/)
- [npm](https://www.npmjs.com/)
- [nodeschool.io](https://nodeschool.io/)
- [TPC 01](TPC#tpc-01)

---

# Aula 03 - Linguagem JavaScript: Variáveis e *scope*, tipos primitivos, objetos e arrays

_27-02-2019 (20:00/23h00 - G.2.06)_

- V8 JavaScript Engine projeto open-source de uma máquina virtual da Google, parte integrante do Browser Chrome, lançado em 2008.
- **V8** como um **Ambiente Virtual de Execução** com as mesmas características de outros ambientes como JVM, ou CLR.
- Os componentes são distribuídos em código fonte JavaScript, podendo o JavaScript ter também uma perspetiva de linguagem intermédia como target de compiladores de linguagens como o Scala, Clojure, entre outras.
- O ambiente Node.js concilia a **máquina virtual V8 + modelo de distribuição e reutilização de componentes** -- **NPM** package manager

- Standard de uma linguagem de script. **ECMA – 262**

- Evolução histórica do Javascript desde o seu aparecimento em 1995 com o objetivo inicial de uma linguagem de scripting para o browser, até à versão EcmaScript 6

- Ambiente de desenvolvimento:
  - Editor e.g. Visual Code, Notepad++, InteliJ, etc.
  - Modo use strict
  - **ESLint** -- Javascript linter
  
- Análise das características da linguagem de programação Javascript como: dinâmica, funcional, untyped, e interpretada.

- Scopes:
  - `let` e `const` – variáveis que **NÃO** podem ser usadas fora do bloco em que foram declaradas. _Temporal Dead Zone_
  - `var` - scope da função onde é declarada. Recomendação de **NÃO** usar.   
- Sistema de tipos EcmaScript edição 6: `Object` e **Primitivos** (todos os outros que não são `Object`)
- Tipos Primitivos: `Undefined`, `Null`, `Boolean`, `Number`, `String`.
- operador `typeof` e `instanceof`
- Objetos
  - Um **objeto** em JavaScript é um contentor de pares nome-valor!
  - **Objeto Literal**: `{ prop1: valor1, prop: valor2, …}`
  - **propriedades** são membros de um objeto que armazenam valores.
  - Uma propriedade que armazena uma função é um **método**
  - Introspeção sobre objetos em Javascript  (comparação com Reflexão via .Net ou Java):
    - Enumeração sobre nomes das propriedades  de um objeto – `for(var key in objRef)`
    - Aceder a uma **propriedade** com nome dado por uma expressão: `obj[exp]`
    - Chamar um método com nome dado por uma expressão: `obj[exp]()`
- Arrays
  - Arrays literais: [“elem1”, , “elem2”] -- a posição 1 fica com o elemento undefined
  - Crescem automaticamente, como List do Java ou .Net
  - Não são tipificados, logo são heterogéneos.
  - Os elementos são obtidos por uma chave numérica, ou em string, tal como para as outras propriedades
  - A principal diferença para os objetos é que têm uma propriedade length.
  
---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/5eee7052f90301360e13dcd04d47f072120f5535)
- [V8 wiki](https://github.com/v8/v8/wiki)
- [ECMA-262](https://www.ecma-international.org/publications/files/ECMA-ST/Ecma-262.pdf) - Especificação/norma da linguagem JavaScript (aka. ECMAScript)
- [Data Structures: Chapter 4: Objects and Arrays](https://eloquentjavascript.net/04_data.html)

---

# Aula 04 - Linguagem JavaScript: Funções

_01-03-2019 (18:30/20h00 - G.0.13)_

- As funções são declaradas como literais que criam um valor função. 3 formas:
  - função sem nome - definição de função - e.g. `function () {}` (função anónima)
  - função com nome - declaração de função - e.g. `function foo()` {}
  - _arrow function_ e.g. `() => {}` (função anónima)
- Uma função tem uma propriedade `name` que guarda o nome declarado na função.
- Funções anónimas têm a propriedade `name` igual a _string_ vazia (`""`).
- O nome da variável que refere uma função != da propriedade name dessa função
- O número de argumentos, não tem que coincidir com o número de parâmetros
- *Scope* (visibilidade) de uma função e de um bloco.
- *Closure* de uma função:
  - Criado um novo por cada invocação da função
  - Pode ter um tempo de vida superior à execução dessa chamada à função, se ficarem acessíveis funções criadas nessa chamada

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/3a964768712ae075095a082890419d7a2fbf0d7d)
- [Eloquent Java Script - Capítulo 3](https://eloquentjavascript.net/03_functions.html)

---

# Aula 05 - Linguagem JavaScript: Funções (continuação)

_06-03-2019 (20:00/23h00 - G.2.06)_

- Todas as funções recebem dois parâmetros implícitos: `this` e `arguments`
- `arguments` é uma coleção com o mesmo comportamento de _array_ mas sem os seus métodos

- 4 formas de chamar uma função:
  1. Como uma função -- this igual a undefined
  2. Como um método -- this igual ao target e.g. `target.methodName()`
  3. Como construtor -- this igual ao objeto criado e.g. `new funcName()`
  4. com apply() ou call()

- Função Construtora - Chamada realizada com o operador prefixo `new`
  - O operador `new` altera o significado do `this` que refere o objecto criado;
  - O construtor retorna implicitamente o novo objecto (`this`) a não ser que haja retorno explícito;
  - Função Construtora --- tem uma propriedade explícita `prototype`;
  - Utilização de `Function::call()` para chamar um construtor "base"

- _Prototypes_
  - Objeto ––– `constructor` –––> função Construtora (código) ––– `prototype` –––> objeto Protótipo.
  - O protótipo tem a semântica do padrão de desenho Prototype
  - O protótipo serve de “modelo” à criação de novos objectos
  - Cada objecto tem uma propriedade implícita que refere o seu protótipo.
  - Exemplos de actualização do `prototype` e reflexo nos objectos com esse `prototype`
  - __proto__ -- !!!!Não standard!!!!!!
  - `Object.create(prototipo)` -- cria um novo objecto cujo protótipo é o parâmetro recebido
  - `Object.setPrototypeOf()`
  - `Object.getPrototypeOf()`
  - _Properties Lookup_ (**o objecto tem precedência sobre o protótipo**)
    - Primeiro procura no objecto uma propriedade com o nome igual
    - Caso não encontre, então procura no prototype uma propriedade com esse nome
prototype chain
  - Sobreposição de propriedades e comportamento do _prototype chain_
- Modo `strict`

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/451ef8689e9ddb05632da8c2bd0c1b5c8bd5fec8)
- [Eloquent Java Script - Capítulo 6](https://eloquentjavascript.net/06_object.html)
- [strict mode](http://devdocs.io/javascript/strict_mode)

---

# Aula 06 - JavaScript: funções em prototype de Array e `this` em *arrow functions* 

_08-03-2019 (18:30/20h00 - G.0.13)_

- A maioria das funções par manipulação de _arrays_ estão no seu prototype. Exemplos de utilização: `filter`, `foreach`, `push`, `pop`, `map`

- Nas _arrow functions_ comportamento relativo ao `this` altera-se: **o `this` de uma _arrow function_ é sempre o `this` que existia no momento da definição**. Sendo assim o `this` não muda dependendo da forma como a função é chamada

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/50fd155fe3c1b2daaefa9587574a5d5fd70f2e11)
- [Eloquent Java Script]
  - [Capítulo 4](https://eloquentjavascript.net/04_data.html)
  - [Capítulo 6](https://eloquentjavascript.net/06_object.html)

---

# Aula 07 - Node.js: Introdução

_13-03-2019 (20:00/23h00 - G.2.06)_

- Node.js:  Google's **V8 JavaScript engine** + **event loop** + **low-level I/O API**;
- **Event Loop** para executar **operações** (na forma de **callbacks**) quando um **evento** ocorre.
- _Felix Geisendörfer_: “everything runs in parallel except your code.”
- Vários **callbacks** podem responder a um mesmo evento, **mas só um** é executado em cada instante – **sequencialmente**.
- Os **callbacks NÃO são interrompidos por outros callbacks**, nem correm em paralelo com outros callbacks.
- Do ponto de vista da linguagem JavaScript o Node.js oferece um ambiente _single-threaded_.
- Todas as operações de I/O do Node.js podem ser executadas em paralelo e.g. ler ficheiros; pedidos HTTP,….
- As operações de I/O usam técnicas **non-blocking**.

---

Distinção entre os modelos:

- single-threaded com IO bloqueante
- _multi-threaded_
- single-threaded com IO não-bloqueante assíncrono

Distinção entre modelo de chamada **síncrono** versus **assíncrono**.

- Esquematização num diagrama de sequência que evidencia a diferença entre o modelo de chamada síncrono vs assíncrono.
- Exemplo de bloqueio da thread principal Node.js
  
---

- Módulos em Node.js
  - `require(‘nome’)` -- incorpora um módulo Node na forma de um objecto.
  - **módulo** -- biblioteca Javascript que disponibiliza funcionalidades.
  - `fs = require('fs')` -- módulo _file system_

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/76e97f926fcaa201183ffd799037605c898a2eae)
- [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  - Capítulo 1 - How Node.js Applications Work
  - Capítulo 2
    - Programming for the Node.js Event Loop
    - Reading and Writing Files Asynchronously
- [Node.js documentation](https://nodejs.org/en/docs/)
- [Módulo `fs`](https://nodejs.org/dist/latest-v11.x/docs/api/fs.html)
  
---

# Aula 08 - Node.js: Objeto `process`. Criação de módulos

_15-03-2019 (18:30/20h00 - G.0.13)_

- `process.argv` - _arguments vector_ -- argumentos da linha de comando.
- **template strings** -- suporte para _expression interpolation_ `=>` `${expression}`
- **Idiomatic Node.js callback convention** -- `(err, data) => void`:
  - Sucesso: `err` é `null` ou `undefined`
  - Falha: `err` tem um objecto `Error`

- Definição de um módulo en Node.js
  - É exportado o que estiver em `module.exports`
  - Esta propriedade é iniciada com um objeto vazio.
  - Podem ser acrescentadas propriedades a esse objeto: Exº `module.exports.prop1 = ...`
  - O objeto pode ser substituído por um novo: Exº `module.exports = ...`
  - É comum módulos retornarem um objeto função: Exº `module.exports = function() { }`

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/b778ab3258b706c14b59b69e8ab1a8fef5b855d8)
- [Objeto `Process`](https://nodejs.org/dist/latest-v11.x/docs/api/process.html#process_process)
- [Módulos em node.js](https://nodejs.org/dist/latest-v11.x/docs/api/modules.html)
  
---

# Aula 09 - Node.js: Networking

_20-03-2019 (20:00/23h00 - G.2.06)_

- Serviços de Rede: 1) **ligam** _endpoints_ e 2) **transmitem** dados entre os endpoints.
- Serviços Socket TCP, servidor - cliente:
  - servidor - _bind_ num porto com número.
  - clientes - _connect_ ao porto do servidor.
  
- _Networking_, modulo `require(‘net’)`
- `server = require(‘net’).createServer(socket => void )`
- `server.listen(port)` -- vincula o port especificado
- `Socket` é do tipo `EventEmitter` e permite escutar nos eventos. e.g. `socket.on('close', () => void)`
- Ex: servidor envia ao cliente notificações de:
  - início de escuta sobre o ficheiro
  - alterações sobre o ficheiro
- Implementação do servidor e teste a partir de uma consola com **telnet**

- Definição dos handlers dos eventos
  - do servidor: `listen`, `connection` e `error`
  - do socket: `error` e `close`

- Módulo `events`
  - Classe de objetos `Event Emitter`

---

**Recursos**

- Código da aula
  - [Commit 1](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/05198b438dc33d7f0146f147228162ebf21f5cbd)
  - [Commit 2](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/15ec4f215261108ae949f63fc09bab0a3feaa4cc)
- [Módulo `net`](https://nodejs.org/dist/latest-v11.x/docs/api/net.html)
- [Event Emitter](https://nodejs.org/dist/latest-v11.x/docs/api/events.html#events_class_eventemitter)
- [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  - Capítulo 3 - Listening for Socket Connections

---

# Aula 10 - Node.js: Networking - part 2

_22-03-2019 (18:30/20h00 - G.0.13)_

- `JSON.stringfy` e `JSON.parse`
- Implementação de um protocolo baseado em JSON: *Line Delimited Json* - **LDJ**
  - Sintaxe (formato e delimitação) das mensagens
  - Semântica (significado) de cada mensagem e do seu conteúdo
- Implementação do serviço de monitorização de ficheiros usando o LDJ

---

**Recursos**

- Código da aula
  - [Commit 1](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/d8b47cfe7d230d8b75c3fad4a87ccb0f890320a1)
  - [Commit 2](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/657995ed155a2a3c99c849404f873eef863dc393)
  - [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  - Capítulo 3 - Implementing a Messaging Protocol
- [TPC 4](tpc#tpc-04)

---

# Aula 11 - URI. HTTP (Introdução)

_27-03-2019 (20:00/23h00 - G.2.06)_

- _World Wide Web_
  - Perspetiva Histórica
  - Princípios da _World Wide Web_
    - Identificação - URI
    - Interação - HTTP
    - Formatos - HTML, Json, Texto, etc.

- URI (Uniform Resource Identifier) - Identificador único de um recurso
  - URN (Uniform Resource Name) - Identifica o recurso por nome
  - URL ( Uniform Resource Locator) - Identifica o recurso indicando a forma de acesso e a sua localização 

- URL
  - Sintaxe:

  ``` url

  URL = scheme:[//[userinfo@]host[:port]]path[?query][#fragment]

  ```
  
---

- HTTP (_Hypertext Transfer Protocol_)
  - Características do HTTP:
    - nível aplicacional
    - **_stateless_**
    - pedido-resposta
    - o protocolo subjacente deve suportar entrega fiável – e.g. TCP.
  - Sintaxe de um pedido HTTP:
    `<Request Line>\r\n`
    `[<HeaderFields>\r\n]+`
  
    - `Request Line: <RequestMethod> <Uri> <HttpVersion>`
      - RequestMethod: 'GET´| ´POST` | `PUT` | `DELETE`, ...
      - Uri: Uri absoluto para o recurso ou apenas a componente da _path_ e seguintes
      - HTTP/1.1
    - HeaderFields: Pares `<Name>: <Value>`
      - Headers pedido: _Host_, _Accept_, Cookie, etc
      - Headers resposta: _Server_, _Set-Cookie_, _Cache-Control_
      - Headers entidade (podem ser usados nos pedidos e respostas): _Content-Type_, _Content-Length_, _Content_Encoding_

- Sintaxe de uma resposta HTTP:
  - `Response Line: <HttpVersion> <StatusCode> <StatusMessage>`
  - `[<HeaderFields>\r\n]+`

- Pedidos e resposta HTTP via _telnet_:
  
``` http
    > set crlf
    > open www.example.com 80
    > PRES ENTER
    > GET / HTTP/1.1
    > Host: www.example.com
    > duas vezes CRLF

    HTTP/1.1 303 See Other
    Content-Type: text/html; charset=UTF-8
    Location: https://www.isel.pt/
    Server: Microsoft-IIS/8.5
    Date: Fri, 29 Mar 2019 19:01:20 GMT
    Connection: close
    Content-Length: 143

    <head><title>Document Moved</title></head>
    <body><h1>Object Moved</h1>This document may be found <a HREF="https://www.isel.pt/">here</    a></body>
```

- Demonstração de pedidos e resposta HTTP via _curl_ e _browser_;
- Parâmetros em _query-string_
- **URIs**, **recursos** e sua **representação**. 
- Exemplo do mesmo *recurso* com duas representações XML ou json:
  - [api.worldweatheronline.com/past-weather.ashx?format=xml](http://api.worldweatheronline.com/premium/v1/past-weather.ashx?q=37.017,-7.933&date=2018-04-01&enddate=2018-04-30&tp=24&format=xml&key=2b47b86dfc2a4212b9f95738181610)
  - [api.worldweatheronline.com/past-weather.ashx?format=json](http://api.worldweatheronline.com/premium/v1/past-weather.ashx?q=37.017,-7.933&date=2018-04-01&enddate=2018-04-30&tp=24&format=json&key=2b47b86dfc2a4212b9f95738181610)

---

** Recursos **

- [Information Management: A Proposal](https://www.w3.org/History/1989/proposal.html)
- [Architecture of the World Wide Web, Volume One](https://www.w3.org/TR/webarch/)
- [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier)
- [URL](https://en.wikipedia.org/wiki/URL)
- [URI Schemes @ IANA](https://www.iana.org/assignments/uri-schemes/uri-schemes.xhtml)

---

# Aula 12 - HTTP: resposta HTTP; métodos e sua semântica

_29-03-2019 (18:30/20h00 - G.0.13)_

- Gamas de códigos de estado HTTP: 100, 200, 300, 400 e 500.
- HTTP status code `200 ok` e `201 Created`.

- Classificação dos métodos HTTP e conteúdo do *body*:

|Método   | Seguro   | Idempotente  | Body     |
|---------|----------|--------------|----------|
| GET     |    v     |   v          |          |
| PUT     |          |   v          |    v     |
| DELETE  |          |   v          |          |
| POST    |          |              |    v     |

- Semântica do métodos HTTP (RESTFull API - baseada em HTTP + recursos identificados por URI)
  - GET - Obtenção de uma representação do recurso identificado pelo Uri do pedido
  - PUT - Criação ou atualização (total) de um recurso identificado pelo Uri do pedido
    - Permite criar o recurso quando o seu URI é conhecido antes de este existir
  - DELETE - Remoção de um recurso identificado pelo Uri do pedido
  - POST - Adição de um recurso como subordinado do recurso identificado pelo Uri do pedido
    - Forma de criar um recurso quando o URI deste não é conhecido antes de este existir

---

**Recursos**

- [Métodos HTTP](https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html#sec9)
- [HTTP Status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)

---

# Aula 13 - Aula prática

_03-04-2019 (20:00/23h00 - LS2)_

- Aula prática de apoio à realização do 1º trabalho prático.

---

# Aula 14 - NPM. Utilização do módulo `request`

_05-04-2019 (18:30/20h00 - G.0.13)_

- Node Package Manager (`npm`)
  - É constituído por 3 componentes:
    - [website](https://npmjs.com/)
    - [Command Line Interface (CLI)](https://docs.npmjs.com/cli/npm)
    - [Registry](https://docs.npmjs.com/misc/registry)
  - npm CLI
    - `npm init` - Cria um ficheiro package.json 
    - `npm install mocha --save-dev --save-exact` - instala o módulo `mocha` como dependência de desenvolvimento e grava a versão exata.

- Utilização do módulo `Request` para realização de pedidos HTTP
  - Simplificação da utilização do módulo `http`

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/dccbc3a20fdf44436f0578b61cf7afa8080a24ce)
- [`npm` documentation](https://docs.npmjs.com/)
- [Modulo Request](https://www.npmjs.com/package/request)

---

# Aula 15 - ElasticSearch

_10-04-2019 (20:00/23h00 - G.2.06)_

- ElasticSearch - _schema-free_ + RESTful + NoSQL
- ElasticSearch - Armazena e indexa documentos JSON via HTTP
- _run_: `> elasticsearch`
- RESTFull API
- Elastic - Recursos = Documentos JSON
- Documentos JSON URI = `elastic host``/``indice``/``type`
   - `curl http://localhost:9200/_cat` -- informação do cluster
   - `curl http://localhost:9200/_cat/indices` -- listar índices
   - `curl http://localhost:9200/_all` -- detalhes de todos os índice
   - `curl http://localhost:9200/notes` -- detalhes de um índice, e.g. `books`
   - `curl http://localhost:9200/books/_search` -- listar documentos de um índice, e.g. `books`
   - `curl http://localhost:9200/books/book/pg1001` -- detalhes de um documento com `_id` = `pg1001` e `type` = `book`
- Manipular: 
  - `curl -X PUT http://localhost:9200/books` -- Criar um índice, e.g. `books`
  - `curl -X DELETE http://localhost:9200/books/book/n001` -- Apagar o documento com `_id` = `n001`
   - `curl -X POST` versus `PUT` para criar um documento com o conteúdo do ficheiro `The-Art-of-War.json`.

```curl
> curl -X PUT --data "@book1.json" -H "Content-Type: application/json" http://localhost:9200/books/book/b01
> curl -X POST --data "@book2.json" -H "Content-Type: application/json" http://localhost:9200/books/book
```

- Postman
  - Criação de coleções de pedidos
  - Definição de variáveis em _environments_

---
**Recursos**

- [REST](https://en.wikipedia.org/wiki/Representational_state_transfer)
- ElasticSearch
  - [Principais Conceitos](https://www.elastic.co/guide/en/elasticsearch/reference/current/_basic_concepts.html)
  - [API Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs.html)
- Postman
  - [Postman site](https://www.getpostman.com/)
  - [Coleção ElasticSearch](docs/ElasticSearch.postman_collection.json) - Formato para importação no Postman
  - [Environment ElasticSearch](docs/ElasticSearch-Localhost.postman_environment.json) - Formato para importação no Postman

---

# Aula 16 - Aula prática

_12-04-2019 (18:30/20h00 - LS2)_

- Aula prática de apoio à realização do 1º trabalho prático.

---

# Aula 17 - Aula prática

_17-04-2019 (20:00/23h00 - LS2)_

- Aula prática de apoio à realização do 1º trabalho prático.

---

# Aula 18 - Módulo Express

_26-04-2019 (18:30/20h00 - G.2.06)_

- Módulo Express:
  - Módulo que disponibiliza uma *framework web* robusta e extensível
  - _Middlewares_
    - São funções que têm acesso ao objeto `Request` (`req`) e `Response` (`res`) e a função `next`, no cíclo de atendimento de um pedido HTTP.
    - função com o descritor `(req, resp, next) => void`
    - Podem realizar as seguintes tarefas:
      - Executar código
      - Alterar os objetos `Request` e `Response`
      - Terminar o pedido (enviando a resposta)
      - Invocar o _middleware_ seguinte
- Implementação de um middleware que mede e mostra na consola o tempo que demora o processamento de cada pedido HTTP, utilizando duas estratégias:
  - Substituição do método `send` do objeto `Response`
    - Solução não é completa uma vex que o pedido pode ser terminado com a invocação de vários métodos do objeto `Response`
  - Registo no evento `finish` do objeto `Response`

---
**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/5013722f24389a0723b914cbef0308ceb36e5dfb)
  - [Módulo Express](http://expressjs.com/)
  - [_Middlewares_](http://expressjs.com/en/guide/writing-middleware.html)
  - [Routing_](http://expressjs.com/en/guide/routing.html)
- [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  - Capítulo 7 - Developing RESTful Web Services
    - Advantages of Express
    - Serving APIs with Express
  
---

# Aula 19 - Módulo Express: Middlewares, Routing

_03-05-2019 (18:30/20h00 - G.2.06)_

- _Built-in middlewares_
  - `express.static` - serve conteúdos estático 
  - `express.json` - _parsing_ de _payloads_ JSON
  - `express.urlencoded` - _parsing_ de _URL-encoded payloads_
- _Routing_
  - Determina como a aplicação responde a um pedido para um _endpoint_
  - Registo de rotas/_endpoints_
    - Método HTTP
    - _path_
    - _handler_ - função que é invocada quando há um pedido para a rota registada
- Passagem de parâmetros/dados por:
  - _route parameters_
  - query-string
  - corpo do pedido
- Acesso ao corpo do pedido HTTP `req.body`
  - É necessário um _middleware_ para cada `content-type`
  - Utilização do _middleware built-in_ `express.json()`

- Implementação da aplicação de gestão de livros utilizando o módulo express.

---
**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/60bc08a66f5d80ba4ccfcfaf503e14ef819790be)
- [Módulo Express](http://expressjs.com/)
  - [_Middlewares_](http://expressjs.com/en/guide/writing-middleware.html)
  - [Routing_](http://expressjs.com/en/guide/routing.html)
- [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  - Capítulo 7 - Developing RESTful Web Services
    - Advantages of Express
    - Serving APIs with Express

---

# Aula 20 - Promises. Testes com Mocha e Chai

_08-05-2019 (20:00/23h00 - G.2.06)_

- Express _Built-in middlewares_: Exemplos de utilização
  - `express.static` - serve conteúdos estático 
  - `express.json` - _parsing_ de _payloads_ JSON
  - `express.urlencoded` - _parsing_ de _URL-encoded payloads_

---

- Execução de uma função termina com: conclusão (_sucesso_) `^` exceção (_falha_);
- Modelos assíncronos: 
  1. _callback_ `(err, data) => {...}` -- `err` e `data` traduzem os 2 casos de _sucesso_ ou _falha_.
  2. `EventEmitters` usam dois eventos distintos `.on('error')` e `.on('data')`.
  3. `Promise` é um objecto que encapsula os dois possíveis resultados: _sucesso_ ou _falha_
  4. `async` / `await` -- semelhante ao idioma síncrono.

- Uma `Promise` pode:
  - ser concluída com sucesso (`resolved`) ou falha (`rejected`)
  - adicionar um callback a cada caso através de `.then()` ou `.catch()`
  - ter um dos 3 estados: `pending`, `resolved`, ou  `rejected`
- Exemplo `processBook`
  - Modo síncrono
  - Modo assíncrono com callback
  - Modo assíncrono com `Promise`

---

- **Mocha**
  - _Framework_ de testes para JavaScript, que pode ser executa em Node.js ou no _browser_
  - Os ficheiros com testes são designados de **_spec files_**
  - Um conjunto de testes (_suite_) é definido pela função `describe`
  - Cada teste é definido pela função `it`
  - Execução dos testes: `./node_modules/.bin/mocha` - Executa todas as _specs_ na pasta `test`

- **Chai**
  - Biblioteca de asserções que suporta 2 estilos de testes:
    - Behavior Driven Design (BDD): Expect/Should
    - Test Driven Design (TDD): Assert

---

**Recursos**

- Código da aula
  - [Commit 1](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/a7a3b7418dbb9bd4f4609440fe1e3f87ab146a52)
  - [Commit 2](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/76b9ca194acc1574d695140c0aac291d9246cae2)
  - [Commit 3](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/d0ff256f1024c99c86a7e4583b9df41645823123)
- [Promise](https://devdocs.io/javascript-promise/)
- [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  - Capítulo 7
    - Simplifying Code Flows with Promises
  - Capítulo 5 - Behavior-Driven Development with Mocha and Chai
- [Mocha](https://mochajs.org/)
- [Chai](https://www.chaijs.com/api/)

---

# Aula 21 - `Promise.all()`. Node scripts

_10-05-2019 (18:30/20h00 - G.2.06)_

- Promises (continuação).
  - `Promise.all()` substituição do `parallel()`

- npm Scripts
  - Scripts pre-definidos: `install`, `run`, `start`, `test`, etc.
    - Todos têm as versões `pre` (corre antes) e `post`
    - Para executar: `npm <predefined script name>`
  - Scripts arbitrários (definidos pelo programador)
    - Para executar: `npm run <custom script name>`
- Alterações ao `package.json` da aplicação `books`:
  - Correr a aplicação: `npm start`
  - Correr os testes: `npm test`
  - Correr os testes continuamente (*continuous testing*): `npm run test:watch`

- Transformar a API do serviço `books-service` de _callback_ para `Promise`
- Testes a `books-service` com mock das dependências

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/a6182a2dc6ff3a58df7e69db4d7465932f18ed85)
- [npm-scripts](https://docs.npmjs.com/misc/scripts)

---

# Aula 22 - Aplicação B4. Async/await. Cookies HTTP

_15-05-2019 (20:00/23h00 - G.2.06)_

- Aplicação Better Book Bundle Builder (b4) - Node.js 8 the right way (2nd Edition)] - Capítulo 7
  - Com callbacks
  - Com promises
  - Através da construção async/await da linguagem JavaScript

---

- `async` / `await` -- construção da linguagem que permite ter uma chamada assíncrona, escrita num idioma semelhante ao síncrono.
  - O código que fica a seguir a um `await` é executado na continuação da Promise
  - `await`só pode ser chamado em funções `async`

---

- Utilização do Middleware morgan para logging  

---

- Introdução à manutenção de estado no cliente (browser) através de _Cookies_ HTTP
  - Mecanismo do protocolo HTTP para que as aplicações possam manter estado do cliente, armazenando informação no cliente na forma de pares nome=valor.
  > It remembers statefull information for the stateless HTTP protocol.
  - Criação do _Cookie_: _Header_ `Set-Cookie` na resposta HTTP
  - Envio de Cookies: _Header_ `Cookie` no pedido HTTP
  - Parametrização de _cookies_ com: `expires`, `domain` e `path`

- Utilização de _cookies_ com o módulo Express  
  - Módulo node.js `cookie-parser`
  - Exemplos de utilização:
    - Leitura: req.cookies
    - Escrita: resp.cookie(nome, valor)

- Aplicação de gestão de b4 "lembra-se" das pesquisas realizadas.

---
**Recursos**

- Código da aula
  - [Commit 1](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/95ecf8fcc447f5114ae31da4aed78a089ab161a5)
  - [Commit 2](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/5c12eb7b2010003cf37c070cc3f3ec102044e96d)
  - [Commit 3](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/904451b051a22f57e99c7d4bca71ee4a0d41d8e1)
  - [Commit 4](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/ed59903de7354f5abf53fba85705bec3c4f928e3)
- [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  - Capítulo 7
- [cookie-parser module](https://www.npmjs.com/package/cookie-parser)

---

# Aula 23 - Módulos `request-promise` e `fetch`

_17-05-2019 (18:30/20h00 - G.2.06)_

- Alteração do módulo que realiza pedidos HTTP ao ElasticSearch (`es-data`)
  1. Utilizando o módulo `request-promise`
  2. Utilizando d módulo `node-fetch`.

---
**Recursos**

- Código da aula
  - [Commit 1](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/369105d488e3584f6d98f9322ac43f8bec2910b1)
  - [Commit 2](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/0cd8b77a9e56da80144e0fdeaedc53a2951aa72c)
  - [Commit 3](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/bae3c13942eb938d53defe846676203432b4278d)

- [Módulo `request-promise`](https://github.com/request/request-promise#readme)
- [Módulo `node-fetch`](https://www.npmjs.com/package/node-fetch)

---

# Aula 24 - Linguagem HTML

_22-05-2019 (20:00/23h00 - G.2.06)_

- _Hypertext Markup Language (HTML)_
  - Define a estrutura e significado (semântica) dos documentos
  - Elementos, marcas (_Tags_) e Atributos
  - Nós de texto
  - Estrutura obrigatória de um Documento HTML:
    - `<!DOCTYPE html>`
    - `<html>`
    - `<body>`
    - `<head>`
    - `<meta charset="utf-8">`
  - _self-closing elements_: `<img>`, `<br>`, `<hr>`, etc
  - Elementos para definição da estrutura e organização semântica: `<header>`, `<section>` `<article>`, `<aside>`, `<footer>`, `<nav>` etc.
  - Elementos sem qualquer significado semântico. Apenas servem como contentores para aplicar estilo : `<div>` e `<span>`
  - Criação de _hyperlinks_: 
  
  ```html 
  <a href="http://shayhowe.com">Shay</a>
  ```

  - _Links_ absolutos e relativos

  ``` html
    <!-- Relative Url -->
    <a href="about.html">About</a>

    <!-- Absolute Url -->
    <a href="http://www.google.com/">Google</a>

  ```
  
---
**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/46aa0234853b1f761829e1e7fade4e03b7b033fd)

- [Learn to Code HTML & CSS](https://learn.shayhowe.com/html-css/)
  - Capítulos 1 e 2.

---

# Aula 25 - Linguagem CSS

_24-05-2019 (18:30/20h00 - G.2.06)_

- _Cascading Style Sheets (CSS)_
  - Linguagem de apresentação para definir a aparência do conteúdo
  - CSS: _Selector_, _Properties_ e _Values_
  - Sintaxe: `selector{propriedade:valor; ...}`
  - Seletores simples:
    - Tipo (elemento): `p`
    - Classe: `.someClass`
    - Id: `#someId`
    - Atributos: `[attr] [attr=value] [attr~=value] [attr|=value] [attr^=value] [attr$=value] [attr*=value]`
  - Seletores Combinados
    - Descendentes: `p span`
    - Filhos: `p > span`
  - Pseudo-classes
    - `selector:pseudo-class`: `tr:nth-child(odd)` e `tr:nth-child(even)`

---
**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1819v-LI51N/commit/a5d988770d8e9d83320ab3289c06f2a49665c32d)

- [Learn to Code HTML & CSS](https://learn.shayhowe.com/html-css/)
  - Capítulos 3 e 4˛
- [CSS Selectors](https://devdocs.io/css/css_selectors)

---

