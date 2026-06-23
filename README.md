
# preparacion_certamen_4

## 1,- Creamos el proyecto en git
- abrimos Git, creamos un nuevo repositorio
- Abrimos la carpeta donde creamos el repositorio y ejecutamos el VisualStudio

## 2,- creamos el proyecto para Vue.js
el "." significa aquí mismo, darle yes/y cuando pregunte
npm create vite@latest . -- --template vue  // comando para ejecutar 
-ignore files and continue  // para q no elimine archivos
-install with npm and start now 


## 3,- instalamos la dependencias:
- npm install

## 4,- Ejecutamos el proyecto
corre
- npm run dev

## removemos los archivos innecesarios, los cuales son:
- rm src/components/HelloWorld.vue
- rm src/assets/vue.svg

## 6,- Creamos los servicios
- src/services/videojuegosService.js

## 7,- Modidicamos el main.css a style.css 

## 8,- creamos dos componentes
- components/JuegoCard.vue
- components/JuegoForm.vue