PRD — Consistent Hashing Lab

1. Contexto do projeto

Este projeto será desenvolvido dentro de um repositório público existente que reúne implementações práticas de Design Patterns, Architectural Patterns e conceitos de System Design.

O objetivo é adicionar um novo laboratório dedicado ao estudo de Sharding e Consistent Hashing, utilizando Java, Spring Boot, PostgreSQL e Docker.

A implementação deverá ser didática, funcional e documentada, permitindo que outros desenvolvedores entendam o problema arquitetural, executem os experimentos localmente e compreendam as decisões técnicas envolvidas.

Importante: este trabalho deve respeitar a estrutura atual do repositório e não poderá remover, renomear ou modificar indevidamente os laboratórios existentes.

2. Objetivo

Desenvolver uma implementação prática de Sharding utilizando Consistent Hashing para distribuir registros entre três instâncias independentes de PostgreSQL.

O laboratório deverá demonstrar:

* Como funciona o Sharding.
* Por que distribuir dados entre diferentes bancos.
* Quando utilizar Sharding.
* Como implementar Consistent Hashing.
* Como funciona o Hash Ring.
* Como utilizar Virtual Nodes.
* Como adicionar e remover nós.
* Como minimizar a redistribuição de dados.
* Como comparar Consistent Hashing com Hash Modulo tradicional.

O projeto deverá permitir executar experimentos e observar os resultados da distribuição de dados.

3. Análise obrigatória do repositório existente

Antes de iniciar a implementação:

1. Inspecionar a estrutura atual do repositório.
2. Identificar a organização dos Design Patterns e Architectural Patterns existentes.
3. Analisar o README.md principal.
4. Identificar os padrões utilizados para documentação e organização dos laboratórios.
5. Seguir as convenções existentes de nomenclatura, estrutura e tecnologias sempre que possível.

Não criar uma nova estrutura geral para o repositório.

O novo laboratório deverá ser integrado à organização existente.

4. Implementação proposta

Criar um novo módulo chamado:

consistent-hashing

O módulo deverá utilizar:

Tecnologia	Finalidade
Java 21	Linguagem principal
Spring Boot	API REST
PostgreSQL	Persistência distribuída
Docker	Containerização
Docker Compose	Execução dos bancos
JUnit 5	Testes automatizados

Caso o repositório já tenha uma versão Java ou convenção de build estabelecida, priorizar a compatibilidade com o padrão existente.

5. Arquitetura

Implementar três instâncias independentes de PostgreSQL.

A aplicação Spring Boot será responsável pelo roteamento das operações.

Arquitetura esperada:

                 CLIENT
                    |
                    v
             SPRING BOOT API
                    |
                    v
                SHARD ROUTER
                    |
                    v
             CONSISTENT HASHING
                    |
                 HASH RING
                    |
          +---------+---------+
          |         |         |
          v         v         v
       SHARD 1   SHARD 2   SHARD 3
       POSTGRES  POSTGRES  POSTGRES

Cada banco deverá possuir seu próprio armazenamento e conexão.

Não implementar replicação nesta primeira versão.

6. Funcionalidades

6.1. Hash Modulo

Implementar uma estratégia de distribuição tradicional:

int shard = Math.floorMod(
    key.hashCode(),
    numberOfShards
);

Essa implementação servirá como referência para demonstrar o problema de redistribuição quando a quantidade de shards muda.

6.2. Consistent Hashing

Implementar o algoritmo utilizando:

* Hash Ring.
* Função de hash determinística.
* Identificação dos nós físicos.
* Associação de chaves aos nós.
* Busca do próximo nó no sentido horário.
* Adição e remoção de nós.

A implementação deverá separar a lógica matemática do acesso ao banco de dados.

6.3. Virtual Nodes

Permitir configurar múltiplas posições virtuais para cada nó físico.

Exemplo:

Postgres 1 -> 100 Virtual Nodes
Postgres 2 -> 100 Virtual Nodes
Postgres 3 -> 100 Virtual Nodes

A quantidade deverá ser configurável.

6.4. Persistência

Criar uma entidade User:

Campo	Tipo
id	UUID
name	VARCHAR
email	VARCHAR
created_at	TIMESTAMP

O identificador será utilizado como chave de distribuição.

A aplicação deverá:

1. Receber o registro.
2. Calcular seu hash.
3. Localizar o shard responsável.
4. Encaminhar a operação ao banco correspondente.
5. Persistir o registro.

6.5. Consulta

Implementar consulta por identificador.

A aplicação deverá calcular novamente o destino utilizando a mesma estratégia de distribuição e consultar diretamente o banco responsável.

Não realizar consultas sequenciais em todos os bancos.

6.6. Adição e remoção de nós

Implementar operações experimentais para adicionar e remover shards.

O laboratório deverá identificar quais chaves passam a pertencer a outros nós.

Importante: atualizar o Hash Ring não significa migrar automaticamente os registros já persistidos.

Implementar uma análise de redistribuição que identifique os registros afetados e apresente a quantidade de dados que precisariam ser migrados.

A migração física poderá ser demonstrada em uma etapa experimental, mas não deverá ser confundida com a simples alteração da topologia.

7. Endpoints REST

Método	Endpoint	Descrição
POST	/api/users	Criar usuário
GET	/api/users/{id}	Consultar usuário
GET	/api/shards	Listar shards
GET	/api/shards/distribution	Distribuição dos registros
GET	/api/shards/ring	Visualização do Hash Ring
POST	/api/shards	Adicionar shard experimental
DELETE	/api/shards/{id}	Remover shard experimental
GET	/api/shards/rebalancing	Analisar redistribuição

8. Experimentos obrigatórios

Criar experimentos reproduzíveis para comparar as estratégias.

Experimento 1 — Distribuição inicial

* Criar três shards.
* Inserir 100.000 usuários.
* Medir quantos registros foram direcionados para cada banco.
* Avaliar o balanceamento.

Experimento 2 — Hash Modulo

* Distribuir os mesmos registros entre três shards.
* Adicionar um quarto shard.
* Calcular quantos registros mudaram de destino.

Experimento 3 — Consistent Hashing

* Distribuir os mesmos registros entre três shards.
* Adicionar um quarto shard.
* Calcular quantos registros mudaram de destino.
* Comparar com o Hash Modulo.

Experimento 4 — Virtual Nodes

* Executar Consistent Hashing sem Virtual Nodes.
* Executar novamente com Virtual Nodes.
* Comparar a distribuição dos registros.
* Avaliar a diferença de balanceamento.

Experimento 5 — Remoção de shard

* Remover um nó.
* Identificar os registros afetados.
* Comparar a redistribuição com a estratégia tradicional.

Os resultados deverão ser apresentados em logs ou relatórios.

9. Documentação específica do laboratório

Criar um README.md dentro da pasta consistent-hashing.

O documento deverá explicar:

1. Introdução ao Sharding.
2. Problema que o Consistent Hashing resolve.
3. Diferença entre Hash Modulo e Consistent Hashing.
4. Funcionamento do Hash Ring.
5. Funcionamento dos Virtual Nodes.
6. Arquitetura da implementação.
7. Tecnologias utilizadas.
8. Como executar localmente.
9. Como executar os experimentos.
10. Resultados esperados.
11. Limitações da implementação.
12. Alternativas tecnológicas para aprofundamento.

Outras tecnologias para estudo

Documentar também outras abordagens e tecnologias relacionadas:

Tecnologia	Conceito
PostgreSQL + Docker	Sharding implementado pela aplicação
PostgreSQL + Citus	Distribuição de dados em PostgreSQL
MongoDB Sharded Cluster	Sharding nativo
Amazon DynamoDB	Partition Keys e particionamento gerenciado
Apache Cassandra	Particionamento e Consistent Hashing

Deixar claro que essas tecnologias possuem implementações e abstrações diferentes. Nem todas exigem que a aplicação implemente diretamente um Hash Ring.

10. Atualização obrigatória do README.md principal

Esta etapa é obrigatória e faz parte da entrega.

Após implementar o laboratório, atualizar o README.md principal do repositório existente.

O README principal já apresenta e explica os padrões disponíveis. O novo laboratório deverá ser incluído seguindo o mesmo estilo, estrutura e organização utilizados pelos demais.

Requisitos:

* Adicionar Consistent Hashing à categoria adequada.
* Apresentar uma breve descrição do problema arquitetural que resolve.
* Explicar sua relação com Sharding.
* Informar as principais tecnologias utilizadas.
* Adicionar um link relativo para o README específico do laboratório.
* Preservar todas as seções, descrições e links existentes.
* Não reescrever ou simplificar a documentação dos demais padrões.
* Não remover conteúdos existentes.
* Manter a identidade e o propósito educacional do repositório.

A atualização deverá refletir o novo laboratório no índice geral de padrões e estudos.

11. Qualidade e testes

Implementar testes unitários para:

* Cálculo do hash.
* Inserção de nós no Hash Ring.
* Remoção de nós.
* Associação de chaves aos nós.
* Funcionamento dos Virtual Nodes.
* Determinismo da distribuição.

Implementar testes de integração para:

* Conexão com os três bancos.
* Persistência em diferentes shards.
* Consulta pelo identificador.
* Distribuição dos registros.

Garantir que a lógica de Consistent Hashing seja independente da infraestrutura PostgreSQL.

12. Fora do escopo

Não implementar nesta primeira versão:

* Replicação.
* Failover automático.
* Alta disponibilidade.
* Transações distribuídas.
* Kubernetes.
* Deploy em produção.
* Gerenciamento automático de migração em tempo real.
* Multi-region.

Esses conceitos poderão ser explorados em laboratórios futuros.

13. Critérios de aceite

* [ ]	Novo módulo criado na estrutura existente.
* [ ]	Três instâncias PostgreSQL funcionando via Docker Compose.
* [ ]	API Spring Boot funcional.
* [ ]	Hash Modulo implementado.
* [ ]	Consistent Hashing implementado.
* [ ]	Hash Ring funcional.
* [ ]	Virtual Nodes implementados.
* [ ]	Cadastro e consulta direcionados ao shard correto.
* [ ]	Adição e remoção experimental de nós.
* [ ]	Análise de redistribuição implementada.
* [ ]	Comparação entre as estratégias.
* [ ]	Testes automatizados.
* [ ]	README específico criado.
* [ ]	README.md principal atualizado e preservado.
* [ ]	Instruções de execução documentadas.

14. Resultado esperado

Um laboratório público, funcional e reproduzível que demonstre como implementar Sharding utilizando Consistent Hashing.

O desenvolvedor deverá conseguir subir a infraestrutura localmente, inserir registros, observar sua distribuição entre diferentes instâncias PostgreSQL, adicionar novos nós e comparar o impacto das diferentes estratégias de particionamento.

O laboratório deverá priorizar clareza didática, qualidade de código, testes e documentação técnica.

Princípio do projeto: não apenas demonstrar como funciona o algoritmo, mas explicar qual problema ele resolve e por que essa decisão arquitetural existe.