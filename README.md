# **Actividad de exploracion de Git y GitHub**

# ¿Que es Git? 
Git es un sistema de control de versiones, es una herramienta que nos ayuda a manejar el ciclo de vida de nuestro software, nos ayuda a guardar y administrar nuestro software en una nube como GitHub con un repositorio y a administrar y guardar cambios que le hagamos al software ademas de ser una herramienta escencial para un equipo de trabajo, permitiendo clonar el repositorio, tener ramas del proyecto, y que cada integrante del equipo tenga la misma version del software para agregar cambios y luego integrarlos a la rama principal.
---
# Comandos de Git

1. **git init** : Este comando es para crear el repositorio en una carpeta 
2. **git add .** : Este comando agraga todos los archivos al area de preparacion antes de agregarlos al repositorio.
3. **git commit -m "Mensaje"** : Guarda los cambios hechos en el proyectos con un mensaje que describa estos cambios.
4. **git status** : Muestra el estado de los archivos del proyecto, si fueros modificados,eliminados,creados,etc...
5. **git log** : Muestra el historial de ols commits hechos.
6. **git branch** : Nos ayuda a verificar las ramas existentes del proyecto y crear una nueva rama.
7. **git merge** : Combina una rama con otra ya sea la principal o no.
8. **git push** : Es para guardar los cambios en el repositorio remoto como GitHub.
9. **git pull** : Es para descargar el repositorio remoto.
---
# Crear un repositorio con Git y GitHub.

## 1. Verificamos si tienes configurado Git con git config --list
![img1](img1.png)
## Debes tener configurado tu nombre de usuario global y email, si no usa: 
## git config --global user.name "Tu Nombre"
## git config --global user.email "tuemail@email.com"

---

## 2. Abre la carpeta de tu pc que tiene o va a tener tu proyecto, luego usamos ``git init`` para crear el repositorio.
![img2](img2.png)

---

## 3. Luego agregamos los archivos del proyecto(si hay) al area de preparacion con ``git add .``
![img3](img3.png)
---
## 4. Ahora guardamos los cambios con ``git commit -m "mensaje del commit"``, recuerda que el mensaje del commit debe decir de forma clara que se realizo en el proyecto.
![img4](img4.png)
---
## 5. Ahora debemos crear el repositorio remoto con GitHub, para esto entra a github.com e inicia sesion
![img5](img5.png)
## Usamos el boton New para crear el repositorio remoto
![img6](img6.png)
## Le ponemos el nombre al repositorio y una descripcion(opcional)
![img7](img7.png)
## Por ultimo le damos en create repository
![img8](img8.png)

---

## 6. Ahora debemos conectar el repositorio local con el remoto, para esto usamos: ``git remote add origin https://github.com/tu-usuario/mi-proyecto.git`` el enlace de tu proyecto lo encuentras tras crear el repositorio remoto en github
![img9](img9.png)
## Luego creamos la rama principal del repositorio con ``git branch -M main``
![img10](img10.png)
## Por ultimos subimos los commits con ``git push -u origin main``
![img11](img11.png)

## 7. Para agregar nuevos cambios solo dedemos repetir los pasos 3, 4 y 6.
## Usamos ``git add .`` para agregar los cambios a la zona de preparacion
![img3](img3.png)
## Luego usamos un commit para guardar con ``git commit -m "mensaje del segundo commit"``
![img12](img12.png)
## Y por ultimo usamos ``git push -u origin main`` para agregarlos cambios al repositorio remoto
![img13](img13.png)