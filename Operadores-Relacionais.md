Operadores relacionais : são operadores que relaciona uma com a outra ( > , < , >= , <= ,!= , == , ==== )

```javascript

// Operadores relacionais

console.log (" "+x+" é maior que "+y+" ? ´");

// Maior que (>)
// Retorna verdadeiro caso o operando da esquerda seja maior que o da direita.

if(x > y){

    console.log ("Verdadeiro");
}
else{
    console.log ("falso");
}

console.log (" "+x+" é menor que "+y+" ? ´");

// Lógica : Menor que (<)
// Retorna verdadeiro caso o operando da esquerda seja menor que o da direita

if(x < y){

    console.log ("Verdadeiro");
}

else{

    console.log ("falso");
}

console.log (" "+x+" é menor ou igual que "+y+" ? ´");

// Lógica : Menor que ou igual (<=)
// Retorna verdadeiro caso o operando da esquerda seja menor ou igual ao da direita.

if(x <= y){

    console.log ("Verdadeiro");

}

else{

    console.log ("falso");
}

console.log (" "+x+" é maior e igual que "+y+" ? ´");

// Lógica : maior e igua que (>=)
// Retorna verdadeiro caso o operando da esquerda seja maior ou igual ao da direita.

if(x >= y){

    console.log ("Verdadeiro");
}
else{
    console.log ("falso");
}

console.log (" "+x+" não é igual do que "+y+" ? ´");

// Lógica : Não igual (!=)
// Retorna verdadeiro caso os operandos não sejam iguais

if(x != y){
    console.log ("Verdadeiro");
}
else{
    console.log ("falso");
}

// Lógica = Igual (==)
// Retorna verdadeiro caso os operandos sejam iguais.

if( 3 == x ){
    console.log ("Verdadeiro");
}
else{
    console.log ("falso");
}

console.log (" 3 não é do mesmo tipo do que "+y+" ? ´");

// Lógica : Estritamente igual (===)
// Retorna verdadeiro caso os operandos sejam iguais e do mesmo tipo .

if( 3 === x ){

    console.log ("Verdadeiro");
}
else{
    console.log ("falso");
}

console.log (" 3 não é igual ou não é do mesmo tipo que  "+y+" ? ´");

// Estritamente não igual (!==)
// Retorna verdadeiro caso os operandos não sejam iguais e/ou não sejam do mesmo tipo.

if( 3 !== x ){

    console.log ("Verdadeiro");
}
else{
    console.log ("falso");
}



```