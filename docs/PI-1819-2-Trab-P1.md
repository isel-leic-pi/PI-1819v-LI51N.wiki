<div style="text-align: center">
Instituto Superior de Engenharia de Lisboa

<div style="font-size: 80%">Licenciatura em Engenharia Informática e de Computadores</div>

Programação na Internet

Semestre de Verão de 2018/2019 – **1ª Parte do Trabalho prático**
</div>

---

# Introdução

A avaliação da componente prática da disciplina de Programação na Internet será realizada com base na aplicação YAMA (Yet Another Music Application), a ser desenvolvida ao longo do semestre. A aplicação fornece acesso, através de uma interface web (hipermédia), a algumas das funcionalidades disponibilizadas pela API [Last.fm](https://www.last.fm/api/intro), nomeadamente a dos seguintes *endpoints*:

- [https://www.last.fm/api/show/artist.search](https://www.last.fm/api/show/artist.search) -- pesquisa artistas com um dado nome.
- [https://www.last.fm/api/show/artist.getTopAlbums](https://www.last.fm/api/show/artist.getTopAlbums) -- obter os albums de um artista identificado pelo seu mbid.
- [https://www.last.fm/api/show/album.getInfo](https://www.last.fm/api/show/album.getInfo) -- obter as músicas (tracks) de um álbum identificado pelo seu mbid.

O desenvolvimento será realizado de forma incremental, envolvendo necessariamente vários ciclos de *refactoring* do código produzido e, por isso, é fundamental que faça uso de técnicas Object-Oriented e de boas práticas de programação em geral, de modo a reduzir o esforço associado a cada ciclo.

O desenvolvimento da aplicação YAMA é faseado em três enunciados (Parte 1, Parte 2 e Parte 3). Em cada enunciado é definida a data **limite de entrega** da solução, um requisito **não negociável**. A entrega é realizada através da criação da tag **ParteX** no repositório GitHub do grupo, onde X corresponde ao número da parte a entregar.

Para cada funcionalidade da aplicação disponibilizado pela API, deve ser definido o tipo de pedido HTTP, o respetivo Uri, o formato e conteúdo do pedido (caso existe) e o formato e conteúdo resposta. Esta documentação deve constar no wiki do repositório na forma de documentação da API (podem-se basear na documentação da API Last.fm). No repositório deve ainda constar um ficheiro com o resultado da exportação da coleção Postman com os pedidos que validam a API.

Resumo dos artefactos a submeter na entrega:

* Diretoria node.js com a aplicação YAMA
* Wiki com a documentação da API da aplicação YAMA
* Projeto Postman de validação da API da aplicação YAMA

**Data limite de entrega da 1ª parte: 24/04/2019-23h59**.

# Requisitos Funcionais

Desenvolver uma aplicação Web que disponibiliza uma Web API que segue os princípios REST, com respostas em formato Json e  que suporta as seguintes funcionalidades:

* Pesquisa de artistas
* Obter os álbuns de um artista
* Obter os detalhes de um álbum, onde consta, também as músicas que o constituem
* Gerir *playlists* (listas de músicas favoritas):
  * Criar, atribuindo-lhe um nome e descrição
  * Editar, alterando o seu nome e descrição
  * Listar
  * Obter os detalhes, onde consta: o nome, descrição, total de tempo das músicas que o constituem e os detalhes de cada música (nome e duração).
  * Adicionar uma música
  * Remover uma música


# Requisitos Não Funcionais

A aplicação devem ser desenvolvida com a tecnologia Node.js. Para o atendimento de pedidos HTTP deve ser usado o módulo [http](https://nodejs.org/api/http.html). Pare realização de pedidos, pode ser usado o módulo http ou em alternativa o módulo [request](https://www.npmjs.com/package/request).

Os dados que são próprios da aplicação devem ser guardados no índice yama da base de dados ElasticSearch.

Qualquer um dos módulos base do Node.js pode ser usado. Além destes, nesta 1ª parte do trabalho, apenas podem ser usados os seguintes módulos:

* `request` – Realização de pedidos HTTP
* `debug` – Mensagens de debug
* `mocha` – Testes unitários
  
Qualquer outro módulo que pretenda usar, deve ser previamente debatido e autorizado pelo respetivo docente.

Todos os pedidos PUT e POST devem de enviar os seus dados no corpo do pedido (_body_) e não na _query string_. [Aqui](https://nodejs.org/en/docs/guides/anatomy-of-an-http-transaction/#request-body) pode ver como lidar com os dados do corpo do pedido HTTP usando o módulo `http`.

A aplicação servidora deve ser constituída por <u>pelo menos</u> 5 módulos Node:

* <code>yama-server.js</code> - ficheiro que constitui o ponto de entrada na aplicação servidora
* <code>yama-web-api.js</code> -  implementação dos rotas HTTP que constituem a API REST da aplicação Web
* <code>yama-services.js</code> - implementação da lógica de cada uma das funcionalidades da aplicação
* <code>lastfm-data.js</code> - acesso à API LastFm.
* <code>yama-db.js</code> - acesso à BD ElasticSearch.

As dependência entre estes módulos é a seguinte:

<pre>
yama-server.js -> yama-web-api.js -> yama-services.js -> lastfm-data.js
                                                      -> yama-db.js
</pre>

A metodologia de desenvolvimento da aplicação servidora deve ser a seguinte e por esta ordem:

1. Desenhar e documentar as rotas da API (tipo de pedido HTTP + URL+exemplo de conteúdo da resposta) e documentar no wiki do repositório do grupo
2. Criar uma coleção no Postman (exº yama) para testar as rotas da API
3. Implementar o módulo de entrada da aplicação servidora: <code>yama-server.js</code>. Para este módulo não é necessário criar testes unitários, uma vez que este não deve implementar qualquer lógica que não seja receber alguns argumentos da linha de comando (configuração), registar rotas e iniciar o servidor web. Este módulo pode ir sendo construído à medida que vão sendo implementadas cada uma das rotas em yama-web-api.js.
4. No módulo <code>yama-web-api.js</code> implementar as rotas da API, uma a uma.
   * Para cada rota implementada, utilizar os testes do Postman para verificar o correto funcionamento dessa rota.
   * Apenas passar à implementação da próxima rota quando a anterior estiver completamente implementada e testada.
   * Para cada rota criar um pedido na coleção do Postman que a valida.
   * Nesta fase da implementação do módulo <code>yama-web-api.js</code> **usar dados locais (*mock* do <code>yama-service.js</code>)**, ou seja, os testes deve ser realizados sem acesso à API do Last.Fm nem ao ElasticSearch.
  
5. Implementar os serviços da aplicação no módulo yama-services.js.
   * Seguir uma abordagem semelhante à utilizada em yama-web-api.js no desenvolvimento das funcionalidades deste módulo e respetivos testes unitários.
   * À semelhança do módulo yama-services.js os testes unitários devem ser executados sem acesso à API do Last.Fm nem ao ElasticSearch (**mocks de lastfm-data.js e yama-db.js**).
6. Implementar os módulos de acesso a dados:
   * <code>lastfm-data.js</code> - acesso à API Last.Fm.
   * <code>yama-db.js</code> - acesso à BD ElasticSearch.