
# Deadlock — Banker's Algorithm

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Makefile](https://img.shields.io/badge/Build-Makefile-3776AB?style=flat-square)

Implementação do Algoritmo do Banqueiro em C, desenvolvida durante a graduação em Ciência da Computação na CESAR School.

O programa simula a alocação de recursos entre múltiplos clientes, verificando se cada solicitação mantém o sistema em um estado seguro.

## Funcionamento

O gerenciamento dos recursos utiliza quatro estruturas:

| Estrutura | Descrição |
|---|---|
| Available | Recursos disponíveis no sistema. |
| Maximum | Demanda máxima de cada cliente. |
| Allocation | Recursos alocados para cada cliente. |
| Need | Recursos que cada cliente ainda pode solicitar. |

A demanda restante é calculada por:

`Need = Maximum - Allocation`

Ao receber uma solicitação, o programa verifica a disponibilidade dos recursos e a demanda máxima do cliente. A alocação é realizada temporariamente para verificar se existe uma sequência segura de execução.

Caso o estado resultante seja inseguro, a alocação é desfeita e a solicitação é rejeitada.

As estruturas são alocadas dinamicamente, permitindo trabalhar com diferentes quantidades de clientes e tipos de recursos.

## Estrutura do projeto

```text
Deadlock/
├── banker.c
├── Makefile
├── customer.txt
├── commands.txt
├── evidencias.log
├── aao.pdf
├── .gitignore
└── README.md
```

## Compilação e execução

```bash
git clone https://github.com/arthurdalmeida/Deadlock.git
cd Deadlock
make
./banker 10 5 7
```

Os argumentos representam a quantidade inicial disponível de cada tipo de recurso.

### Arquivos de entrada

O arquivo `customer.txt` contém a demanda máxima de cada cliente:

```text
7,5,3
3,2,2
9,0,2
2,2,2
4,3,3
```

O arquivo `commands.txt` contém as operações executadas pelo programa.

| Comando | Operação |
|---|---|
| RQ | Solicitação de recursos. |
| RL | Liberação de recursos. |
| * | Exibição do estado atual do sistema. |

Exemplo:

```text
RQ 1 1 0 2
RL 1 1 0 1
*
```

Os clientes são identificados por índices a partir de zero.

Os resultados são armazenados no arquivo `result.txt`.

```bash
cat result.txt
```

Para remover o executável:

```bash
make clean
```

## Testes

Os arquivos de exemplo incluídos no repositório permitem testar os seguintes cenários:

| Cenário | Resultado |
|---|---|
| Solicitação segura | Aceita |
| Recursos insuficientes | Rejeitada |
| Solicitação acima da demanda máxima | Rejeitada |
| Solicitação que gera estado inseguro | Rejeitada |
| Liberação válida | Aceita |
| Liberação acima da quantidade alocada | Rejeitada |

Um dos testes realiza uma solicitação de recursos que, apesar de disponíveis, levaria o sistema a um estado inseguro:

```text
AVAILABLE 5 2 1
The customer 0 request 5 2 1 was denied because result in an unsafe state
```

Após a rejeição, os recursos disponíveis e as alocações anteriores são preservados.

## Conceitos aplicados

- Deadlock avoidance
- Algoritmo do Banqueiro
- Gerenciamento de recursos
- Estados seguros e inseguros
- Alocação dinâmica de memória
- Manipulação de arquivos
- Validação de entradas
