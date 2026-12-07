# Algoritmo_turma
Pseudocódigo corrigido

Algoritmo "CalculaMediaTurma"

Var
   quantidade, contador: Inteiro
   nota, soma, media: Real

Inicio
   soma <- 0

   Escreva("Quantos alunos há na turma? ")
   Leia(quantidade)

   Para contador de 1 ate quantidade faca
      Escreva("Digite a nota do aluno ", contador, ": ")
      Leia(nota)
      soma <- soma + nota
   FimPara

   media <- soma / quantidade

   Escreva("A média da turma é: ", media)

Fimalgoritmo
