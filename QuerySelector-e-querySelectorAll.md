```javascript 

var paciente = document.querySelector("#primeiro-paciente"); // seleciona o id primeiro-paciente

var pacientes = document.querySelectorAll(".paciente"); // seleciona todas as classes paciente

for(var i =0;i < pacientes.length;i++){ 
    var paciente = pacientes[i]; 
    var tdPeso = paciente.querySelector(".info-peso"); // seleciona a classe info-peso dentro de paciente
    var tdAltura = paciente.querySelector(".info-altura"); // seleciona a classe info-altura dentro de paciente

    var altura = tdAltura.textContent; // pega o texto ou valor 

    var peso = tdPeso.textContent;  // pega o texto ou valor 


    var tdImc = paciente.querySelector(".info-imc");

    var pesoEhValido = true;
    var alturaEhValida = true;

//validação
if(peso <= 0 || peso >= 1000){
    console.log("Peso inválido");
    pesoEhValido =false;
    tdImc.textContent ="Peso Inválido";
 
    paciente.classList.add("paciente-invalido");

}
if(altura <= 0 || altura >= 3.00 ){
    console.log("Altura inválida");
    alturaEhValida = false;
    tdImc.textContent ="Peso Inválido";
    paciente.style.backgroundColor = "lightcoral";
    
}
if(alturaEhValida && pesoEhValido){
    var imc = peso / (altura*altura);
    tdImc.textContent = imc.toFixed(2);
}
         
        
  
}

```