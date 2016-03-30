### What kind of grammar does libcypher-parser use?

libcypher-parser uses a [Parsing Expression Grammar (PEG)](https://en.wikipedia.org/wiki/Parsing_expression_grammar), which is also the same grammar that Neo4j uses in its Cypher implementation (indeed, the author of libcypher-parser, @cleishm, also [wrote the Neo4j implementation](https://github.com/neo4j/neo4j/commit/964e4051031c61373c79896c09881c372e812a69)).

PEG's are a relatively new approach to describing language grammars, that offer some advantages for machine-interpreted languages, such as software programming languages, such as ease of description, easier error handling and performance.

libcypher-parser uses a [PEG implementation called leg](http://piumarta.com/software/peg/), which generates C code. You can see the entire grammar here: https://github.com/cleishm/libcypher-parser/blob/master/src/lib/parser.leg
