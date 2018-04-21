### Tabla de contenidos

* Acerca de
* Proyecto
* Guías
* Acerca de

## fbcmd4j es un cliente de Facebook en línea de comando desarrollado por Dany chew.

Utiliza la librería Facebook4J para realizar la conexión con el API de Facebook y Apache Log4j 2 para crear logs sobre los eventos de la aplicación.

Proyecto

![Diagrama de clases](https://camo.githubusercontent.com/fffd021df249d83c61d6599baeeff665f1cbbf91/68747470733a2f2f6c68332e676f6f676c6575736572636f6e74656e742e636f6d2f6874536239504b6745326d7150387341367572304a35314f4251594843446950567a77526b675231646e534975756f4a45656e394a4b51346c704e50595f31576579676b76684e51644e5557565677695962534f7644716a51364f77476475345237566d6c347559374e2d736f444c42734257595f6c78544d574a526c514c33485563434741)

_Clases_
**org.fbcmd4j.Main**
Clase principal la cual muestra el menú para la interacción con el usuario.

_Variables_

Logger logger Instancia de la clase de Log4j2.

String CONFIG_DIR Nombre de la carpeta de configuración.

String CONFIG_FILE Nombre del archivo de configuración.
_Métodos_

void main(String[] args) Método principal que se encarga de la interacción con el usuario.

void askToSaveFile(String fileName, ResponseList<Post> posts, Scanner scan) 
Método que pregunta al usuario si desea guardar los posts obtenidos así como la cantidad a guardar.

**org.fbcmd4j.utils.Utils**
Clase encargada de llevar a cabo la conexión con el API de Facebook.

_Variables_

Logger logger Instancia de la clase de Log4j2.
_Métodos_

Properties loadConfigFile(String folderName, String fileName )

Método que carga o inicializa las propiedades del archivo fbcmd4j.properties.

void configTokens(String folderName, String fileName, Properties props, Scanner scanner) 
Método encargado de obtener el 'acces_token' para permitir la conexión con Facebook.

void saveProperties(String folderName, String fileName, Properties props) 
Genera el archivo de configuración.
Facebook configFacebook(Properties props) 
Método que se encarga de inicializar la conexión con Facebook utilizando las propiedades dentro del archivo de configuración.

void printPost(Post p) Imprime la información de un Post.

void postStatus(String msg, Facebook fb) Publica un estado por parte del usuario en Facebook.

void postLink(String link, Facebook fb) Publica un link por parte del usuario en Facebook.

String savePostsToFile(String fileName, List<Post> posts) 
Guarda la información de los Posts dentro de un archivo de texto.

**## Guías**
**Clonar el repositorio**

git clone https://github.com/DavidServn/fbcmd4j.git
**Importar a Eclipse**

Dar clic en File -> Import -> Existing Projects into Workspace.

Seleccionar la carpeta raíz donde se clonó el proyecto.
Configuración de las propiedades
Dentro del archivo fbcmd4j.properties se puede modificar la configuración de la conexión al API de Facebook

**oauth.appId** Id de la aplicación, generado por Facebook.
**oauth.appSecret** Clave secreta de la aplicación, generado por Facebook.
**oauth.permissions** Permisos que necesita la aplicación para acceder a cierta información de Facebook.
**oauth.accessToken** Token de acceso del usuario.

**## Exportar .jar**

Dar clic derecho al proyecto en Eclipse.
Seleccionar Export -> Runnable JAR file.
Ejecutar .jar

Abrir la carpeta bin.
Abrir la terminal (utilizar privilegios de administrador en Windows).
Navegar a la carpeta fbcmd4j/bin donde se encuentra el archivo fbcmd4j.jar.
**Ejecutar** el comando java -jar fbcmd4j.jar.