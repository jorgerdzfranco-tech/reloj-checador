[checador_marver_oficina1.html](https://github.com/user-attachments/files/25885776/checador_marver_oficina1.html)
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Reloj Checador Marver</title>

<style>

body{
font-family:Arial;
background:#eef2f7;
text-align:center;
padding:20px;
}

.logo{
width:240px;
margin-bottom:10px;
}

.panel{
background:white;
padding:20px;
border-radius:12px;
max-width:1000px;
margin:auto;
box-shadow:0 0 10px rgba(0,0,0,0.2);
}

button{
padding:12px;
margin:8px;
border:none;
border-radius:8px;
background:#1c7c64;
color:white;
cursor:pointer;
}

button:hover{
background:#145c4a;
}

input,select{
padding:10px;
margin:10px;
width:80%;
}

.fotoGrande{
width:120px;
height:120px;
border-radius:50%;
object-fit:cover;
margin:10px;
}

.foto{
width:50px;
height:50px;
border-radius:50%;
object-fit:cover;
}

video{
width:260px;
border-radius:10px;
}

.eliminar{
background:#c0392b;
}

.editar{
background:#e67e22;
}

.hora{
font-size:28px;
font-weight:bold;
margin:10px;
}

table{
width:100%;
margin-top:20px;
border-collapse:collapse;
}

th,td{
border-bottom:1px solid #ccc;
padding:8px;
}

</style>

</head>

<body>

<img src="logo-marver-2.png" class="logo">

<h1>MARVER EVENTOS</h1>

<div class="hora" id="reloj"></div>

<div class="panel">

<select id="empleado" onchange="mostrarFoto()"></select>

<br>

<img id="fotoEmpleado" class="fotoGrande">

<br>

<button onclick="entrada()">Checar Entrada</button>
<button onclick="salida()">Checar Salida</button>

<p id="mensaje"></p>

</div>

<br>

<button onclick="admin()">Panel Administrador</button>

<div id="panelAdmin" style="display:none" class="panel">

<h3>GPS</h3>

<button onclick="activarGPS()">Activar GPS</button>
<button onclick="desactivarGPS()">Desactivar GPS</button>

<h3>Registrar empleado</h3>

<input id="nombre" placeholder="Nombre">

<br>

<input type="file" id="fotoArchivo">

<br>

<video id="camera" autoplay></video>

<br>

<button onclick="tomarFoto()">📷 Tomar foto</button>

<br>

<button onclick="agregar()">Agregar empleado</button>

<h3>Lista empleados</h3>

<div id="listaEmpleados"></div>

<h3>Historial</h3>

<button onclick="exportar()">Exportar Excel</button>

<button class="eliminar" onclick="borrarHistorial()">Borrar historial</button>

<table>

<thead>
<tr>
<th>Foto</th>
<th>Empleado</th>
<th>Entrada</th>
<th>Salida</th>
<th>Horas</th>
<th>GPS</th>
</tr>
</thead>

<tbody id="tabla"></tbody>

</table>

</div>

<script>

let empleados=JSON.parse(localStorage.getItem("empleados")||"[]")
let registros=JSON.parse(localStorage.getItem("registros")||"[]")

let gpsActivo=JSON.parse(localStorage.getItem("gpsActivo")||"true")

let ubicacion=""
let fotoCamara=""

navigator.mediaDevices.getUserMedia({video:true})
.then(stream=>{
document.getElementById("camera").srcObject=stream
})

if(gpsActivo){

navigator.geolocation.getCurrentPosition(pos=>{
ubicacion=pos.coords.latitude+","+pos.coords.longitude
})

}

function reloj(){

let ahora=new Date()

document.getElementById("reloj").innerText=ahora.toLocaleTimeString()

}

setInterval(reloj,1000)

function tomarFoto(){

let video=document.getElementById("camera")

let canvas=document.createElement("canvas")

canvas.width=video.videoWidth
canvas.height=video.videoHeight

let ctx=canvas.getContext("2d")

ctx.drawImage(video,0,0)

fotoCamara=canvas.toDataURL("image/png")

alert("Foto capturada")

}

function guardar(){

localStorage.setItem("empleados",JSON.stringify(empleados))
localStorage.setItem("registros",JSON.stringify(registros))

}

function agregar(){

let nombre=document.getElementById("nombre").value
let archivo=document.getElementById("fotoArchivo").files[0]

if(fotoCamara){

guardarEmpleado(nombre,fotoCamara)
fotoCamara=""
return

}

if(archivo){

let reader=new FileReader()

reader.onload=function(){

guardarEmpleado(nombre,reader.result)

}

reader.readAsDataURL(archivo)

}

}

function guardarEmpleado(nombre,foto){

let id=Date.now()

empleados.push({

id,
nombre,
foto

})

guardar()

render()

}

function mostrarFoto(){

let id=document.getElementById("empleado").value

let emp=empleados.find(e=>e.id==id)

document.getElementById("fotoEmpleado").src=emp?.foto||""

}

function capturaAutomatica(emp){

if(emp.foto)return

let video=document.getElementById("camera")

let canvas=document.createElement("canvas")

canvas.width=video.videoWidth
canvas.height=video.videoHeight

let ctx=canvas.getContext("2d")

ctx.drawImage(video,0,0)

emp.foto=canvas.toDataURL("image/png")

guardar()

}

function entrada(){

let id=document.getElementById("empleado").value

let emp=empleados.find(e=>e.id==id)

capturaAutomatica(emp)

let ahora=new Date()

let limite=new Date()

limite.setHours(9)
limite.setMinutes(20)

let mensaje=""

if(ahora<=limite){

mensaje="✅ Excelente puntualidad"

}else{

mensaje="<b style='color:red'>Recuerda que el horario de entrada es a las 9:00 A.M</b>"

}

let gps=""

if(gpsActivo){

gps=ubicacion

if(emp.nombre=="Jorge Eduardo Rodriguez Franco" ||
emp.nombre=="Edith del Carmen Aguila Hernandez"){

gps="No registrada"

}

}

registros.push({

emp:id,
entrada:ahora,
salida:null,
ubicacion:gps

})

document.getElementById("mensaje").innerHTML=mensaje

guardar()

render()

}

function salida(){

let id=document.getElementById("empleado").value

let r=[...registros].reverse().find(x=>x.emp==id && !x.salida)

if(r)r.salida=new Date()

guardar()

render()

}

function activarGPS(){

gpsActivo=true

localStorage.setItem("gpsActivo",true)

}

function desactivarGPS(){

gpsActivo=false

localStorage.setItem("gpsActivo",false)

}

function borrarHistorial(){

registros=[]

guardar()

render()

}

function eliminarEmpleado(id){

empleados=empleados.filter(e=>e.id!=id)

guardar()

render()

}

function editarEmpleado(id){

let nuevo=prompt("Nuevo nombre")

let emp=empleados.find(e=>e.id==id)

emp.nombre=nuevo

guardar()

render()

}

function horas(e,s){

if(!e||!s)return ""

let h=(new Date(s)-new Date(e))/3600000

return h.toFixed(2)

}

function exportar(){

let csv="Empleado,Entrada,Salida,Horas,GPS\n"

registros.forEach(r=>{

let emp=empleados.find(e=>e.id==r.emp)

csv+=`${emp?.nombre},${r.entrada},${r.salida},${horas(r.entrada,r.salida)},${r.ubicacion}\n`

})

let blob=new Blob([csv])

let a=document.createElement("a")

a.href=URL.createObjectURL(blob)

a.download="reporte_marver.csv"

a.click()

}

function render(){

let sel=document.getElementById("empleado")

sel.innerHTML=empleados.map(e=>`<option value="${e.id}">${e.nombre}</option>`).join("")

mostrarFoto()

let tabla=document.getElementById("tabla")

tabla.innerHTML=registros.map(r=>{

let emp=empleados.find(e=>e.id==r.emp)

return `<tr>
<td><img src="${emp?.foto}" class="foto"></td>
<td>${emp?.nombre}</td>
<td>${new Date(r.entrada).toLocaleString()}</td>
<td>${r.salida?new Date(r.salida).toLocaleString():""}</td>
<td>${horas(r.entrada,r.salida)}</td>
<td>${r.ubicacion}</td>
</tr>`

}).join("")

let lista=document.getElementById("listaEmpleados")

lista.innerHTML=empleados.map(e=>`

<div>

<img src="${e.foto}" class="foto">

${e.nombre}

<button class="editar" onclick="editarEmpleado(${e.id})">Editar</button>

<button class="eliminar" onclick="eliminarEmpleado(${e.id})">Eliminar</button>

</div>

`).join("")

}

function admin(){

let pass=prompt("Contraseña administrador")

if(pass=="Marver.001"){

document.getElementById("panelAdmin").style.display="block"

}

}

render()

</script>

</body>
</html>
