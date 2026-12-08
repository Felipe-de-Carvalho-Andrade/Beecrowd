# Soluções Beecrowd

Soluções de desafios do [Beecrowd](https://www.beecrowd.com.br/) (ex-URI Online Judge), guardadas aqui conforme vou resolvendo em vez de ficarem espalhadas em pastas soltas. Cada arquivo resolve um problema do judge de forma independente — não é um projeto único, é um arquivo de prática.

Os arquivos são nomeados pelo número do problema no próprio Beecrowd (ex.: `c/1048.c` resolve o [problema 1048](https://www.beecrowd.com.br/judge/pt/problems/view/1048)), então a pasta de cada linguagem já funciona como índice — não há tabela ou contagem de exercícios aqui, porque isso teria que ser atualizado a cada problema novo resolvido.

---

## Stack

C, C#, Python e Java — nem todas as soluções têm a mesma origem. Parte das soluções em C acompanha a disciplina de Algoritmos e Lógica de Programação do CEFET-MG; C#, Python e Java vieram de estudo por conta própria da sintaxe e das bibliotecas padrão de cada linguagem.

## Estrutura

```
c/<numero>.c
csharp/<numero>.cs
python/<numero>.py
java/Problem<numero>.java
```

Java foge do padrão `<numero>.ext` porque a linguagem não permite nome de classe começando com dígito — por isso o prefixo `Problem` no nome do arquivo e da classe.

## Como rodar

```bash
# C
gcc c/1048.c -o sol && ./sol

# C#
dotnet script csharp/1001.cs      # ou: mcs csharp/1001.cs && mono 1001.exe

# Python
python3 python/1000.py

# Java
javac java/Problem1164.java -d /tmp && java -cp /tmp Problem1164
```

A maioria dos problemas lê a entrada via `stdin` — redirecione um arquivo de entrada ou digite os valores manualmente, conforme o enunciado do problema no judge.

## Autoria

Felipe de Carvalho Andrade.
