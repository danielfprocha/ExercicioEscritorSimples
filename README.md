# Exercício Escritor Simples

Exercício de **leitura e escrita de arquivos de texto em Java**. O projeto tem dois blocos: o primeiro grava e lê uma frase simples em um arquivo, e o segundo grava e lê uma lista de objetos `Cliente` em um arquivo no formato `nome;idade`. Ao final, o arquivo `ReflexaoFinal.md` reúne as respostas a perguntas de reflexão sobre o que foi praticado.

## Programas

| Arquivo | O que faz |
| --- | --- |
| `EscritorSimples.java` | Grava a frase "A prática leva à perfeição!" no arquivo `frase.txt` com `FileWriter` |
| `LeitorSimples.java` | Lê o arquivo `frase.txt` linha a linha com `BufferedReader` e exibe o conteúdo |
| `Cliente.java` | Classe com `nome` e `idade`; o método `toString()` devolve o cliente no formato `nome;idade` |
| `GravadorDeClientes.java` | Cria uma lista (`ArrayList`) com três clientes e grava cada um em uma linha de `clientes.txt` |
| `LeitorDeClientes.java` | Lê `clientes.txt`, separa cada linha pelo `;`, recria os objetos `Cliente` e os exibe |

### Arquivos de dados

- `frase.txt`: contém a frase gravada por `EscritorSimples`
- `clientes.txt`: contém os clientes gravados por `GravadorDeClientes`

```
Alice;30
Bob;25
Carlos;40
```

### Saídas esperadas

```
# EscritorSimples
Frase escrita com sucesso!

# LeitorSimples
Frase lida: A prática leva à perfeição!

# GravadorDeClientes
Clientes gravados com sucesso!

# LeitorDeClientes
Clientes lidos:
Alice - 30 anos
Bob - 25 anos
Carlos - 40 anos
```

## Reflexão final

O arquivo [`ReflexaoFinal.md`](ReflexaoFinal.md) responde a três perguntas:

1. O que acontece ao tentar ler um arquivo que não existe?
2. Como melhorar o código com `try-with-resources`?
3. Como salvar e ler arquivos com outros formatos, como JSON ou CSV?

## Conceitos praticados

- Escrita de arquivos com `FileWriter`
- Leitura de arquivos com `FileReader` e `BufferedReader`
- Tratamento de exceções com `try`/`catch` (`IOException`)
- Serialização de objetos em texto (`toString()`) e reconstrução a partir dele (`split` e `Integer.parseInt`)
- Uso de `ArrayList` com objetos
- Arquivo de texto com campos separados por ponto e vírgula, como em um CSV simples

## Tecnologias

- **Java** (sem dependências externas)
- Desenvolvido no **VS Code**

## Estrutura do projeto

```
ExercicioEscritorSimples/
├── src/
│   ├── Cliente.java
│   ├── EscritorSimples.java
│   ├── LeitorSimples.java
│   ├── GravadorDeClientes.java
│   └── LeitorDeClientes.java
├── bin/                 # arquivos compilados
├── clientes.txt
├── frase.txt
├── ReflexaoFinal.md
├── LICENSE
└── README.md
```
