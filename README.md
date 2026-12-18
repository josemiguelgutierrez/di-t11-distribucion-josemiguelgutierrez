# Distribución de GymFit Manager

**Alumno:** José Miguel Gutiérrez López  
**Usuario de GitHub:** josemiguelgutierrez  
**Módulo:** Desarrollo de Interfaces · 2.º DAM

## Descargas

| Archivo | Enlace |
|---|---|
| Instalador para Windows | [GymFit_Setup.exe](https://github.com/josemiguelgutierrez/di-t11-distribucion-josemiguelgutierrez/releases/download/v1.0/GymFit_Setup.exe) |
| JAR firmado | [distribucion/gymfit.jar](distribucion/gymfit.jar) |

## 1. JAR ejecutable

He creado el JAR desde IntelliJ en **Project Structure**, luego seleccione **Artifacts** después seleccionando el icono del más, elegimos la opción de **JAR**, y seleccionamos **From modules with dependencies**.

- He puesto como clase principal **Launcher**, porque si pongo **HelloApplication** sale el error *"JavaFX runtime components are missing"*, porque que hereda de **Application**.
- He marcado *"extract to the target JAR"* para que las librerías de JavaFX vayan dentro del JAR y no haya que instalarlas aparte.

Se abre con:
```
java -jar gymfit.jar
```

## 2. Firma digital

He firmado el JAR con **jarsigner** para que se sepa quién lo ha hecho y que nadie lo ha cambiado después.

Primero he creado un **keystore**, que es un archivo con contraseña donde se guardan las claves. La clave privada sirve para firmar y el certificado sirve para comprobar la firma. Dentro del keystore, la clave tiene un nombre que se llama **alias**, y el mío es **gymfit**. Lo he creado con este comando:
```
keytool -genkeypair -alias gymfit -keyalg DSA -keysize 2048 -validity 365 -keystore gymfit.jks
```

Después he firmado el JAR usando ese keystore y ese alias:
```
jarsigner -keystore gymfit.jks gymfit.jar gymfit
```

Al firmar, dentro del JAR, en la carpeta que se llama **META-INF/**, se crean dos ficheros:
- **Fichero .SF:** tiene el resumen (hash) de cada archivo del JAR.
- **Fichero .DSA:** es la firma, es decir, el **.SF** firmado con mi clave privada y mi certificado. Se llama **.DSA** porque la clave es del tipo DSA.

Por último he comprobado que la firma está bien, y sale **jar verified.** Lo he comprabo con el siguiente comando:
```
jarsigner -verify -verbose -certs gymfit.jar
```

El keystore y la contraseña no están en el repositorio.

## 3. Asistente de instalación

Capturas del asistente de instalación hecho con Inno Setup:

![Licencia](capturas/distribucion/asistente_licencia.png)

![Carpeta de instalación](capturas/distribucion/asistente_carpeta.png)

![Accesos directos](capturas/distribucion/asistente_acceso.png)

![Progreso](capturas/distribucion/asistente_instalando.png)

![Final](capturas/distribucion/asistente_terminado.png)

## 4. Paquete para Linux (DEB)

En Linux los programas se instalan con paquetes **.deb**. Como yo tengo Windows, explico cómo se haría con **checkinstall**:

1. Instalar Java 21 y checkinstall: `sudo apt install openjdk-21-jre checkinstall`
2. Crear el JAR en Linux, porque el de Windows lleva JavaFX para Windows.
3. Hacer un script `instalar.sh` que copie `gymfit.jar` a `/opt/gymfit/`.
4. Ejecutar checkinstall, que crea el paquete a partir de lo que copia el script: `sudo checkinstall --pkgname=gymfit --pkgversion=1.0 ./instalar.sh`
5. Así se obtiene el paquete `gymfit_1.0-1_amd64.deb`.

| Comando | Qué hace |
|---|---|
| `sudo dpkg -i gymfit_1.0-1_amd64.deb` | Instala el paquete. |
| `sudo apt-get remove gymfit` | Desinstala el programa, pero deja su configuración. |
| `sudo apt-get purge gymfit` | Desinstala el programa y borra también su configuración. |
| `sudo apt-get clean` | Borra los paquetes descargados que guarda el sistema, para liberar espacio. |

## 5. Prueba en un equipo limpio

He probado el instalador en una máquina virtual con Windows 10, en la que solo he instalado Java 21. He descargado el instalador desde la Release de GitHub.

![Instalación](capturas/distribucion/prueba_instalacion.png)

![GymFit funcionando](capturas/distribucion/prueba_ejecucion.png)

![Desinstalación](capturas/distribucion/prueba_desinstalacion.png)

## Uso de IA

He usado Claude como guía para saber cómo hacer los procesos en las aplicaciones nuevas que no había usado antes, como Launch4j, Inno Setup, keytool y jarsigner.
