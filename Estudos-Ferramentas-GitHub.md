# 🚀 Exercícios de Lógica de Programação em JavaScript

Esta página contém uma lista de 10 exercícios práticos de lógica de programação utilizando JavaScript, cobrindo desde conceitos iniciais de variáveis até manipulação de arrays e estruturas de repetição.

---

## 📋 Sumário
1. [Olá, Mundo! Customizado](#1-olá-mundo-customizado)
2. [Calculadora de Idade em Dias](#2-calculadora-de-idade-em-dias)
3. [Conversor de Temperatura](#3-conversor-de-temperatura-celsius-para-fahrenheit)
4. [Verificador de Par ou Ímpar](#4-verificador-de-par-ou-ímpar)
5. [Maioridade Penal](#5-maioridade-penal)
6. [Calculadora de IMC](#6-calculadora-de-imc-índice-de-massa-corporal)
7. [Contador Regressivo](#7-contador-regressivo-estrutura-de-repetição)
8. [A Tabuada](#8-a-tabuada)
9. [Soma de Elementos de um Array](#9-soma-de-elementos-de-um-array)
10. [Localizar o Maior Número](#10-filtrando-a-lista-localizar-o-maior-número)

---

## 1. Olá, Mundo! Customizado

### Descrição
Crie uma variável para armazenar o nome de uma pessoa e exiba no console uma mensagem de boas-vindas customizada.

### Código
const nome = "Aline";
console.log(`Olá, ${nome}, seja bem-vindo ao mundo do JavaScript!`);

### Explicação
const: Declara uma variável de escopo de bloco cujo valor não pode ser alterado através de reatribuição.
Template Strings (``): Permite interpolar expressões e variáveis dentro de strings utilizando a sintaxe ${expressão}, sem a necessidade de usar o operador de concatenação +.

## 2. Calculadora de Idade em Dias
### Descrição
Escreva um programa que receba a idade de uma pessoa em anos e converta para dias (considerando anos padrão de 365 dias).
### Código
const idadeAnos = 25;
const idadeDias = idadeAnos * 365;
console.log(`Você tem aproximadamente ${idadeDias} dias de vida!`);
### Explicação
O programa realiza uma operação aritmética simples utilizando o operador de multiplicação (*).
O JavaScript avalia a expressão matemática da direita e atribui o resultado numérico à constante idadeDias.

## 3. Conversor de Temperatura (Celsius para Fahrenheit)
### Descrição
Crie um algoritmo que transforme uma temperatura em graus Celsius para Fahrenheit utilizando a fórmula matemática oficial.
### Código
const celsius = 30;
const fahrenheit = (celsius * 1.8) + 32;
console.log(`${celsius}°C equivale a ${fahrenheit}°F`);
### Explicação
Aplicação direta de fórmula matemática. Os parênteses foram utilizados para delimitar claramente as operações, embora o operador de multiplicação (*) nativamente já possua precedência sobre o operador de adição (+).

## 4. Verificador de Par ou Ímpar
### Descrição
Receba um número inteiro e exiba no console se ele é classificado como Par ou Ímpar.
### Código
const numero = 7;
if (numero % 2 === 0) {
    console.log(`O número ${numero} é PAR.`);
} else {
    console.log(`O número ${numero} é ÍMPAR.`);
}
### Explicação
Operador Módulo (%): Retorna o resto da divisão inteira. Qualquer número cujo resto da divisão por 2 seja igual a zero (=== 0) é matematicamente par.
Estrutura Condicional (if/else): Controla o fluxo do código desviando a execução para caminhos diferentes baseando-se em uma condição lógica (verdadeira ou falsa).

## 5. Maioridade Penal
### Descrição
Crie um programa que determine se uma pessoa é maior de idade (18 anos ou mais) ou menor de idade.
### Código
const idade = 17;
if (idade >= 18) {
    console.log("Acesso liberado: Maior de idade.");
} else {
    console.log("Acesso negado: Menor de idade.");
}
### Explicação
Operador Relacional (>=): Avalia se o valor da esquerda é "maior ou igual" ao valor da direita, retornando um valor booleano (true ou false) que alimenta a estrutura condicional.

## 6. Calculadora de IMC (Índice de Massa Corporal)
### Descrição
Escreva um código que calcule o IMC de uma pessoa e mostre a classificação (Abaixo do peso, Peso normal, ou Sobrepeso/Obesidade).
### Código
const peso = 70; // em kg
const altura = 1.75; // em metros
const imc = peso / (altura * altura);
console.log(`Seu IMC é: ${imc.toFixed(2)}`);
if (imc < 18.5) {
    console.log("Classificação: Abaixo do peso");
} else if (imc >= 18.5 && imc <= 24.9) {
    console.log("Classificação: Peso normal");
} else {
    console.log("Classificação: Sobrepeso ou Obesidade");
}
### Explicação
toFixed(2): Método utilizado para controlar a formatação de números flutuantes, limitando a exibição a apenas duas casas decimais.
Operador Lógico && (AND): Une duas condições e exige que ambas sejam verdadeiras simultaneamente para que o bloco de código correspondente seja executado.

## 7. Contador Regressivo (Estrutura de Repetição)
### Descrição
Faça uma contagem regressiva de 5 até 1 e, ao final, exiba a mensagem "Decolar! 🚀".
### Código
for (let i = 5; i >= 1; i--) {
    console.log(i);
}
console.log("Decolar! 🚀");
### Explicação
Loop for: É composto por três partes: inicialização (let i = 5), condição de parada (i >= 1) e passo de decremento (i--).
O operador -- subtrai 1 da variável de controle a cada iteração do bloco. O loop encerra assim que i atinge o valor 0.

## 8. A Tabuada
### Descrição
Gere a tabuada de multiplicação de um número (de 1 a 10) utilizando uma estrutura de repetição de incremento.
### Código
const numeroTabuada = 5;
for (let i = 1; i <= 10; i++) {
    const resultado = numeroTabuada * i;
    console.log(`${numeroTabuada} x ${i} = ${resultado}`);
}
### Explicação
A variável de controle i começa em 1 e aumenta de um em um (i++) até atingir o limite de 10.
A cada ciclo do loop, a constante resultado é recalculada dinamicamente com base no valor atual de i.

## 9. Soma de Elementos de um Array
### Descrição
Dado um array predefinido com valores numéricos (preços), realize a soma acumulada de todos os seus elementos.
### Código
const precos = [10, 25, 40, 5];
let somaTotal = 0;
for (let i = 0; i < precos.length; i++) {
    somaTotal += precos[i];
}
console.log(`O valor total da compra é: R$ ${somaTotal}`);
### Explicação
precos.length: Propriedade dinâmica que dita o fim do loop baseado na quantidade de itens do array.
Acesso por Índice (precos[i]): A cada ciclo, o loop usa o valor de i para ler um elemento específico do array (começando da posição 0 até a 3).
Operador Atribuição Aditiva (+=): Acumula o valor lido na variável somaTotal.

## 10. Filtrando a Lista (Localizar o maior número)
### Descrição
Dado um array composto por múltiplos números inteiros desordenados, crie um algoritmo capaz de encontrar o maior valor contido na lista.
### Código
const numeros = [15, 8, 42, 23, 4, 16];
let maiorNumero = numeros[0]; 
for (let i = 1; i < numeros.length; i++) {
    if (numeros[i] > maiorNumero) {
        maiorNumero = numeros[i]; 
    }
}
console.log(`O maior número da lista é o: ${maiorNumero}`);
### Explicação
O algoritmo assume temporariamente que o primeiro elemento do array (numeros[0]) é o maior de todos.
O loop inicia a partir do índice 1 comparando cada posição seguinte com o valor guardado em maiorNumero.
Caso encontre um número maior (numeros[i] > maiorNumero), a variável é atualizada com este novo maior valor.
Documentação criada para fins educacionais e estudo autônomo de lógica em JavaScript.


