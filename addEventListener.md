```javascript 

titulo.addEventListener("click",mostraMensagem); //quando clicar no titulo vai disparar a função mostraMensagem

function mostraMensagem(){
    console.log("Olá eu fui clicado!");
}

// ou função anõnima

titulo.addEventListener("click",function(){
event.preventDefault();//previni o compartamento padrão de carregar a página do botão
console.log("botão clicado");
});

```