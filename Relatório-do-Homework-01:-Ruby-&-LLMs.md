# Estudo Dirigido: O Uso de LLMs no Aprendizado e Desenvolvimento em Ruby

Este relatório documenta o processo de resolução do Homework 01, analisando os algoritmos implementados, propostas estruturais alternativas e o impacto do uso de Modelos de Linguagem de Larga Escala (LLMs) como ferramenta de apoio ao desenvolvimento na linguagem Ruby.

## 1. Resolução e Explicação das Estruturas (Partes 1 a 6)

A resolução das seis partes exigiu a aplicação de conceitos idiomáticos do Ruby, evitando laços de repetição tradicionais (`for`) e priorizando iteradores e expressões regulares.

- **Parte 1 (Strings):** Para a manipulação de texto, utilizou-se o método `gsub` em conjunto com a expressão regular `\W` para remover caracteres não-palavras, facilitando a verificação de palíndromos. Na contagem, `scan(/\b\w+\b/)` extraiu os termos, e um iterador `each` populou um Hash inicializado com valor zero.
- **Parte 2 (Pedra-Papel-Tesoura):** A lógica baseou-se em tratamento de exceções customizadas (`raise`) para validar entradas. O torneio foi resolvido de forma estritamente recursiva, permitindo que a função chamasse a si mesma até esgotar as chaves aninhadas da matriz.
- **Parte 3 (Anagramas):** O método `group_by` do módulo `Enumerable` foi a estrutura central. A lógica agrupou as palavras ordenando seus caracteres alfabeticamente (`chars.sort`), unindo anagramas sob a mesma chave.
- **Parte 4 (OOP Básica):** A herança de classes foi estabelecida estendendo `Dessert` para `JellyBean`. O uso do método `super` permitiu reaproveitar a lógica da classe pai na inicialização e na verificação condicional do sabor.
- **Parte 5 (Metaprogramação):** A estrutura `class_eval` injetou código dinamicamente em tempo de execução para criar métodos de acesso (`getter` e `setter`), armazenando o histórico de valores em variáveis de instância (`@`) dentro de um Array.
- **Parte 6 (Open Classes e Duck Typing):** Classes base da linguagem (`Numeric`, `String`) foram reabertas para receber novos métodos. O `method_missing` foi implementado em `Numeric` para interceptar chamadas a propriedades de moedas inexistentes nativamente, convertendo os valores dinamicamente.

## 2. Implementações Alternativas

A sintaxe flexível do Ruby permite resolver os mesmos problemas sob diferentes paradigmas.

### Paradigma Funcional vs. Imperativo (Coleções)

A contagem de palavras original usou um bloco imperativo (`words.each { |w| counts[w] += 1 }`), que depende da mutação de um Hash externo.

- **Alternativa Funcional:** Utilizar `string.scan(/\b\w+\b/).tally`.
- **Vantagem:** Código mais conciso, sem efeitos colaterais e livre de estado mutável.
- **Desvantagem:** Abstrai completamente a lógica por trás de um método nativo, o que pode dificultar o entendimento inicial do algoritmo por desenvolvedores iniciantes.

### Mixins vs. Open Classes

A Parte 6 injetou o método `palindrome?` diretamente na classe genérica `String`.

- **Alternativa:** Criar um `module PalindromeChecker` genérico e usar a palavra-chave `include` (Mixin) apenas nas classes estritamente necessárias do projeto.
- **Vantagem:** Evita o "Monkey Patching", protegendo o comportamento padrão das classes nativas e evitando conflitos com bibliotecas de terceiros (gems).
- **Desvantagem:** Exige maior verbosidade no código para importar o módulo em múltiplos arquivos.

### Com e Sem o uso de Yield

Na resolução de produtos cartesianos iteráveis, a abordagem varia drasticamente o consumo de memória.

- **Com Yield (Lazy Evaluation):** O método processa e devolve um par por vez, repassando o controle temporário ao bloco iterador. Vantagem: eficiência máxima de memória, ideal para grandes conjuntos de dados.
- **Sem Yield (Retorno em Memória):** O algoritmo gera todos os pares iterados e os salva em uma única matriz (Array). Desvantagem: risco de estouro de memória caso as coleções originais sejam muito grandes.

## 3. Análise de Tempo, Esforço e Avaliação da Ferramenta

O suporte do LLM alterou a dinâmica de estudo, deslocando o foco da pesquisa exaustiva de sintaxe para a compreensão arquitetural dos problemas.

O tempo gasto analisando documentações de expressões regulares e métodos da API do Ruby foi drasticamente reduzido. O esforço cognitivo exigido para depurar erros de metaprogramação tornou-se mais leve, pois o LLM ofereceu detalhamento passo a passo sobre como o Ruby avalia o escopo das classes em tempo de execução.

A experiência demonstrou que a inteligência artificial, quando orientada com bons prompts, atua como um sistema de *pair programming*. Em vez de ser um mero gerador de respostas, a ferramenta forneceu clareza sobre recursos idiomáticos obscuros para iniciantes, como retornos implícitos e variáveis de instância dinâmicas, consolidando o aprendizado de forma pragmática e iterativa.

