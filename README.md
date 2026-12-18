# Miniguia de estudos: Mecanismos da Inteligência Artificial

Do aprendizado de máquina à prática profissional. Guia montado com o NotebookLM (hoje Gemini Notebook).

## Fontes

Material da disciplina COM170 da Univesp:

- [Apostila, quinzena 1, módulo 2](https://assets.univesp.br/apostilas/COM170/COM170_apostila_quinzena1_M2.pdf)
- [E-book, quinzena 1, módulo 2](https://assets.univesp.br/disciplinas/COM170/pdf/quinzena-1/m2-e-book.pdf)

## Resumo

Na programação convencional, uma pessoa escreve as regras. No aprendizado de máquina, o sistema tira os padrões a partir de exemplos.

### Três formas de aprender

| Tipo | Como aprende |
|---|---|
| Supervisionado | Com exemplos que pessoas já rotularam com a resposta certa |
| Não supervisionado | Com dados sem rótulo, procurando grupos e padrões sozinho |
| Por reforço | Por tentativa e erro, com recompensas e penalidades |

### Três gerações da IA

- **Simbólica:** regras explícitas do tipo "se... então", que dá para ler.
- **Conexionista:** redes neurais que guardam o conhecimento em pesos numéricos. É difícil explicar cada decisão.
- **Generativa:** modelos que produzem texto e outros conteúdos a partir de padrões aprendidos.

### Cuidados

- O modelo de linguagem gera o texto mais provável, não consulta um banco de dados. Por isso pode inventar referências.
- Dados históricos com preconceito podem gerar decisões com preconceito.
- Sempre confira as fontes citadas por uma IA.

## Glossário

- **Dado rotulado:** exemplo que já vem com a resposta certa.
- **Token:** pedaço de texto que o modelo lê e gera.
- **Embedding:** representação do significado em números.
- **Backpropagation:** ajuste dos pesos da rede de acordo com o erro.
- **Caixa-preta:** sistema cujas decisões são difíceis de explicar.
- **Alucinação:** resposta convincente, mas inventada.
- **Trabalho fantasma:** trabalho humano pouco visível, como rotular dados.

## Prompts para revisar

```
Com base só nas fontes, explique a diferença entre aprendizado supervisionado, não supervisionado e por reforço, com um exemplo de cada.
```

```
Crie 5 questões de múltipla escolha sobre as três gerações da IA e só mostre o gabarito depois que eu responder.
```

```
Explique o que é alucinação em modelos de linguagem como se eu estivesse começando agora, e cite o trecho da fonte.
```
