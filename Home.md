# Projeto Fehidro 

Este projeto tem como objetivo digitalizar o processo de avaliações de propostas do Comite da Bacia Hidrográfica da Baixada Santista. 

Nosso projeto foi subdivido em dois grupos, e o nosso grupo ficou responsável pelos cadastros em sistema de propostas, perfis de usuários, PDCs, SubPDCs e Critérios que serão utilizados para avaliação realizada pelo outro grupo. 

# Padrões de Projeto **Singleton** e **Factory**
![](https://github.com/leotiso/fehidro/blob/master/imagesFehidro/arquitetura-fehidro.png?raw=true)

O padrão **Factory** está exemplificado na classe DAO Factory, utilizado como base da estrutura das demais classes, evitando reuso de códigos similares.

O padrão **Singleton** está sendo utilizado para o gerenciamento de entidades, realizado pela ferramenta ORM Hibernate. Pois uma vez que possui inúmeras operações no banco, será necessário gerenciar todas as entidades, controlar a memória sobre o número de instâncias.

