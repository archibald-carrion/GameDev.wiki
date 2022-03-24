# <center> <ins>Guía de instalación - SFML</ins></center>



<ins> **Obtenga:** </ins>

* Visual Studio Code (NO la Community Edition o versión profesional, aunque si logran hacer que funcione, excelente).
* MinGW, incluyendo a gcc y g++ (si su compilador funciona con Make, excelente también).
* Make o extensiones que permitan el manejo de Makefiles (OPCIONAL, pero útil para construir y correr sin mucho enredo).

<ins>**Visite:**</ins>

* Video base:  [Simple SFML Setup in directory (MinGW, VS Code)](https://www.youtube.com/watch?v=Ljhpsdz8Ouo)
* Página de SFML: https://www.sfml-dev.org/
* Página de Visual Studio Code: https://code.visualstudio.com/

<ins>**Revise:**</ins>
* Su instalación de Visual Studio Code, y su compatibilidad con extensiones.
* Su instalación de MinGW, su instalación de g++, y la dirección absoluta de su archivo de instalación
  * Abra la consola de comandos de Windows (el atajo es Tecla Windows + R, y luego entrando ‘ cmd ‘)   
![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen1.JPG)
  * Introduzca el comando ‘ gcc –version ‘ para conocer si tiene el compilador de C de MinGW instalado en el sistema.
![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen2.JPG)

  * Adicionalmente, introduzca el comando  ‘g++ –version ’ para averiguar si tiene el compilador de C++ de MinGW (g++) instalado en el sistema.


---

* La instalación apropiada de Makefile como extensión de Visual Studio Code.
  * Navegue a su pestaña de extensiones de Visual Studio Code, y revise que Makefile esté instalado y habilitado para su proyecto. Yo utilizo CMake y CMake tools, y me ha funcionado hasta ahora.

![imagen3.JPG](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen3.JPG)
![imagen](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen4.JPG)
![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen5.JPG)
![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen6.JPG)


<ins>**Pasos:**</ins>

1. Descargue SFML de la página oficial: [https://www.sfml-dev.org/download/sfml/2.5.1/](https://www.sfml-dev.org/download/sfml/2.5.1/) . Cuando se le presenten distintas opciones, seleccione &#39; GCC 7.3.0 MinGW (DW2) - 32-bit &#39;.  
 
![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen7.JPG) ![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen8.JPG)![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen9.JPG)


2. Escoja un directorio donde alojar un proyecto de prueba.

   2. Tras terminar la instalación, podrá utilizar ese proyecto como referencia si desea volver a instalar SFML o evitar el proceso cada vez que hace un proyecto nuevo, pero no es necesario conservarlo después de la instalación


3. Abra Visual Studio Code en ese directorio.

   1. Inspeccione el folder usando el navegador de archivos de Windows, y luego ingrese &#39; cmd &#39; en la barra de dirección para abrir la consola de comandos de Windows en esa carpeta. 

  ![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen10.JPG)

  
   2. Si hace lo anterior, salte al paso e. Si no, puede ingresar de forma alternativa a la carpeta con los siguientes pasos.
   
   3. Alternativamente, puede realizarlo al abrir la consola de comandos de Windows (el atajo es Tecla Windows + R, y luego entrando &#39; cmd &#39;).
 ![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen1.JPG)


   4. Si su directorio está en la carpeta C:\ , utilice el comando &#39; cd &#39; seguido de la dirección absoluta de su carpeta para ingresar en ella. Sino, añada /d antes de su dirección para indicar que está cambiando de carpeta.   ![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen11.JPG)


   5. Una vez que la consola haya ingresado a la carpeta, ingrese el comando &#39; code . &#39; para abrir Visual Studio Code en esa carpeta. 
![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen12.JPG)


4. Introduzca el contenido de las librerías de SFML dentro de la carpeta del proyecto de prueba.
   1. Cree una nueva carpeta dentro de la original del proyecto (la que decidió como alojamiento en el segundo paso), y llámela &#39; src &#39;.
   2. Navegue dentro de su carpeta descomprimida, la que contiene el contenido descargado de la página oficial de SFML (la del primer paso), y copie las carpetas con nombre &#39; include &#39; y &#39; lib &#39; dentro de la recién creada &#39; src &#39;. ![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen14.JPG)  ![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen15.JPG)


   3. Copie desde la carpeta descomprimida el contenido de la carpeta &#39; bin &#39; (es decir, el conjunto de los archivos de extensión &#39; .dll &#39; que contiene), y peguelos en la carpeta del proyecto de prueba. 



5. Configure su proyecto y carpeta en Visual Studio para incluir las librerías y enlazarlas
   1. Abra la pestaña de Configuración o Ajustes en el entorno de Visual Studio Code. Puede seleccionarla mediante la barra de búsqueda: el atajo de teclado para búsqueda es &#39; Control + Shift + P &#39;, y ahí introduzca &#39; settings &#39;.
   2. Una vez que aparezcan resultados, seleccione &#39; Open Workplace Settings (JSON) &#39; o su equivalente en el idioma de su instalación. 
![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen16.JPG)



   3. Tras abrir el archivo de configuración en el editor, ingrese el texto de configuración siguiente:



    ```
    {
      "C\_Cpp.default.compilerPath": "C:\\Program Files (x86)\\mingw-w64\\i686-8.1.0-win32-dwarf-rt\_v6-rev0\\mingw32\\bin\\g++.exe", 

      "C\_Cpp.default.includePath&quot": [
        "${workspaceFolder}/**"
      ]
    }
    ```


   4. Solo reemplace el texto entre doble comillas (&quot;&quot;) a la derecha de &#39; C\_Cpp.default.compilerPath &#39; (tras los dos puntos, en color naranja) con la dirección absoluta de su instalación de g++. Recuerde incluir el nombre del archivo con su extensión &#39; .exe &#39; (&#39; g++.exe &#39;).
 ![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen17.JPG) 



6. Cree el punto de entrada para su programa e introduzca código de prueba
   1. En su carpeta de proyecto, cree un archivo llamado &#39; main.cpp &#39;. Ingrese el código de ejemplo encontrado en este tutorial presentado por la misma página de SFML: [https://www.sfml-dev.org/tutorials/2.5/start-linux.php](https://www.sfml-dev.org/tutorials/2.5/start-linux.php) . Si configuró apropiadamente el entorno, no le aparecerá ningún error o corrección subrayada en su código. ![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen18.JPG)
  

   2. Si le aparece un error relacionado a la instrucción &#39; #include \&lt;SFML/Graphics.hpp\&gt; &#39;, eso significa que la configuración del proyecto en la carpeta de prueba del paso 5 salió mal.
 ![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen19.JPG)



7. Configure una Makefile para compilar y enlazar en un solo comando
   1. Cree un archivo llamado &#39; Makefile &#39; dentro de su carpeta de proyecto utilizando la bandeja de archivos de Visual Studio Code.
   2. Revise si el ícono del archivo cambia automáticamente al de una Makefile. Si presenta un ícono de archivo en blanco (semejante al de los archivos de extensión &#39; dll &#39; que ya deberían existir en su carpeta), Visual Studio Code no reconoce su instalación de Makefile y deberá corregir eso. 
![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen20.JPG)


   3. Una vez creado el archivo &#39; Makefile &#39;, introduzca los siguientes comandos. Considere que Makefile requiere la identación tabulada correctamente, por lo que deberá copiar este texto a la perfección:

      ```
      all: compile link

      compile:

      g++ -Isrc/include -c main.cpp

      link:

      g++ main.o -o main -Lsrc/lib -lsfml-graphics -lsfml-window -lsfml-system

      ```
   4. Tras completar la configuración de su Makefile, abra la línea de comandos / terminal de Visual Studio Code en su proyecto, y ejecute el comando &#39; make &#39; tras introducirlo en la terminal. Si el comando tiene éxito, deberán aparecer ejecutados los dos comandos configurados dentro de la makefile.
![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen21.JPG)


   5. Si la terminal no reconoce el comando &#39; make &#39;, y aun así Visual Studio Code reconoce su instalación de Make, entonces es posible que su terminal de Visual Studio Code no posea los permisos apropiados, por lo que deberá configurar su terminal apropiadamente.


8. Para futuros proyectos…
   1. Si su instalación de las librerías en la carpeta de su proyecto piloto fue exitosa, podrá duplicar la carpeta para comenzar un proyecto nuevo sin la necesidad de repetir el proceso de instalación. ![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen22.JPG)


   2. Cada vez que desee crear un proyecto de SFML deberá crear una carpeta con los archivos de instalación de la librería (la carpeta &#39; src &#39; y sus subcarpetas &#39; lib &#39; e &#39; include &#39;) y de configuración de Visual Studio Code (la carpeta de &#39; .vscode &#39; y el archivo de &#39; settings.json &#39; dentro de aquella).
 ![](https://github.com/JirlOP/GameDev/blob/main/Imagenes/imagen23.JPG)



   3. La Makefile puede modificarse con distintos comandos y estrategias para facilitar la compilación y enlazamiento de código. Su propósito principal es evitar escribir muchos comandos y evitar compilación innecesaria.

    ## Esta es mi configuración personal, por ejemplo

    ```
    targetFile=game.exe

    codeCompiler=g++

    sourceFiles=$(wildcard\*.cpp)

    objectFiles=$(sourceFiles:.cpp=.o)

    compilerFlags=-Isrc/include

    linkerFlags=-Lsrc/lib -lsfml-graphics -lsfml-window -lsfml-system

    all: compile link

    compile: $(objectFiles)

    %.o: %.cpp

    $(codeCompiler)$(compilerFlags) -c $^

    link: $(targetFile)

    $(targetFile): $(objectFiles)

    $(codeCompiler)$(objectFiles) -o $(targetFile)$(linkerFlags)

    clean:

    del -f $(objectFiles)$(targetFile)

    print-% :

    @echo $\* = $($\*)

    .PHONY: all

    .PHONY: compile

    .PHONY: link

    .PHONY: clean

    .PHONY: print-%

    ```
   4. Esta instalación fue realizada a partir de enlazamiento estático. Esto significa que cada copia del programa debe venir acompañada de los archivos de la librería de SFML utilizados para crearlo. Esto justifica el punto a y b.

<ins>**Consideraciones**</ins>

1. Si va a seguir el video suplemental, en vez de modificar la configuración global, modifique la configuración local de su proyecto.
   1. Esto significa que deberá ignorar las instrucciones de configuración entre los minutos 1:36 - 2:16 y optar por modificar el archivo de configuración JSON del Workspace en vez del global. O sea, siga el paso 5.
   2. Esto le permitirá dejar su Visual Studio Code intacto fuera de los proyectos de la carpeta configurada, y la configuración será portable entre carpetas de su máquina.
   3. Cuando se comparta el código, será necesario tomar en cuenta la instalación de las extensiones de CMake y CMake Tools, la instalación de las herramientas MinGW (gcc y g++), y la dirección absoluta del compilador del proyecto (que fue configurada al archivo de g++.exe de su máquina).
   4. Es necesario explorar soluciones a posibles choques de configuraciones entre máquinas y entornos de desarrollo (Visual Studio Code, Code::Blocks, entre otros). Quizás sea útil usar direcciones relativas / dinámicas en vez de absolutas para el compilador, pero no estoy seguro cómo ponerlas.
   5. Hace mucho que no instalo MinGW en mi máquina, así que no tengo claro cómo instalarlo desde cero. Parece relativamente simple, aquí hay un video guía, pero no estoy seguro si funciona: [How to install MingGW w64 on windows 10 64bit | 2021](https://youtu.be/9PAglZlRolo)
2. No está claro cómo vincular el código local con el repositorio de GitHub. No tengo idea acerca de las posibles integraciones nativas o extensiones a Visual Studio Code que permitan subir material al repositorio.
3. Esta guía está pensada con Visual Studio Code en mente, y desconozco los pasos o particularidades específicas de intentar instalar SFML en otro entorno de desarrollo (como Code::Blocks). Sin embargo, el proceso debería ser semejante, pues deben:
   1. Configurar una carpeta de trabajo, y copiar los archivos de la librería de SFML a ésta.
   2. Configurar el entorno para utilizar el compilador de g++ (provisto por MinGW) para compilar código con éste.
   3. Configurar el entorno para establecer la ruta de dependencias de archivos de la librería estáticamente enlazada (para que la directiva de &#39; #include &#39; reconozca dónde encontrar los encabezados de definiciones que inyecta a nuestro código)
   4. Configurar el entorno para enlazar correctamente el código fuente nuestro con los archivos precompilados de la librería, de forma estática.
   5. Incluir soporte y apropiada configuración de Make para utilizar Makefiles en el proyecto.



Fin :)

