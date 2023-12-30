## For

```javascript 

for (var i =0; i<11;i++){

console.log(i);

}


for(var i = 0;i<10;i++){
    console.log(i);
}


for(var i =0, j=10;i<10;i++,j--){
    console.log(i*j);
}


for(var p in 0){
    console.log(p);
}
```



## While

```javascript 

    var c = 1;
    while(c <= 6){
      console.log("Tudo bem ?");
      c++; // c = c + 1
    }

```
## Do While

```javascript 

    var i = 1;
    do{
      console.log("Tudo bem ?");
      i++; // i = i + 1
    }
    while(i<=6);

```
## forEach
```javascript

var erros = [];

var ul = document.querySelector("#mensagens-erro");
erros.forEach(function(erro){
    var li = document.createElement("li");
    li.textContent = erro;
    ul.appendChild(li);
})

```