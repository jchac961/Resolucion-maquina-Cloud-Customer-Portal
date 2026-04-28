# Resolucion-maquina-Cloud-Customer-Portal
Maquina de la pagina www.whoami-labs.com

Lo primero es iniciar la maquina vulnerable

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 203947" src="https://github.com/user-attachments/assets/8f14d4ae-4b68-4061-9408-52e6f3a344aa" />

# Reconocimiento

Una vez tenemos la maquina vunerable iniciada procedi a realizar un escaneo de puertos utilizando la herramienta **nmap** 

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 204414" src="https://github.com/user-attachments/assets/94f163f2-607e-4bc0-8808-38bcca3de4b3" />

En vista de que solamente teniamos el puerto #3000 abierto investigue un poco y me percate de que este corria un servicio http asi que procedi a abrir un navegador para buscar su contenido

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 204649" src="https://github.com/user-attachments/assets/d6495ede-ffae-4fcd-b785-e7257bce216b" />

Luego de esto hice un fuzzing utilizando la herramienta **Feroxbuster** a ver si encontrabba algo mas y en efecto dentro de ellos encontre uno llamado **robots.txt**

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 205040" src="https://github.com/user-attachments/assets/70226d7e-574c-4614-afe5-70f128d4b828" />

Verifique su contenido a ver que tenia

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 205147" src="https://github.com/user-attachments/assets/66738d08-307f-447d-a789-6b9d3a25dde8" />

Segui buscando dentro de la web a ver que mas encontraba, ahi encontre una caja de texto la cual cuando ingresaba cualquier palabra me solicitaba que escribiera un email

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 210313" src="https://github.com/user-attachments/assets/29c858c8-92c6-4ae6-8b4d-7f00225caf22" />

Ingrese un email de prueba para ver el comportamiento ya utilizando el burpsuite

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 210752" src="https://github.com/user-attachments/assets/afb467e7-07a9-4ab6-aba1-2bc978f57bb3" />

Ya haciendo estas pruebas inspeccione el codigo y encontre que podia cambiar el tipo de entrada de **email** a **text**

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 210839" src="https://github.com/user-attachments/assets/b2b39e60-2532-4a01-90dd-9a8d9bc9b6e3" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 210913" src="https://github.com/user-attachments/assets/323a2196-2516-4e6c-8c08-2e9f681a30cf" />

Ingrese una palabra cualquiera para verificar el comportamiento y como puedes ver en la siguiente imagen envia un mensaje donde dice "Hemos recibido tu solicitud, Procesando internamiente" la cual nos indica que los mas probable es que nos permita ingresar codigo

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 211258" src="https://github.com/user-attachments/assets/39418c3b-c4ea-4f76-9273-c97543c738ce" />

# Explotacion

Luego decidi enviar un comando que me permitiera obtener una reverse shell, y puse mi kali en escucha

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 211456" src="https://github.com/user-attachments/assets/c6db11bc-60bd-46d8-ba45-d0a48b42bbe8" />

Ya teniendomi kali en escucha procedi a enviar el comando, obviamente cambie el tipo de entrada a "text"

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 211652" src="https://github.com/user-attachments/assets/19372921-9f3d-44eb-bab1-c273618039ab" />

# Escalada de privilegios

Y obtuve sesión como root, por lo que no fue necesario escalar privilegios

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 211710" src="https://github.com/user-attachments/assets/78e6bd1e-bcde-4ba8-917f-815985dbbae6" />

Encontre una flag pero era de usuario

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 211727" src="https://github.com/user-attachments/assets/093a3511-0aca-4b7e-a339-c082b1227529" />

# Resultados

Segui en la busqueda de la flag de root, primero encontre una erronea, asi que segui buscando y luego ya encontre la que realmente si era

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 212018" src="https://github.com/user-attachments/assets/93627f02-d205-4545-819c-936be578d438" />

# *POWNED*

<img width="1920" height="1140" alt="Captura de pantalla 2026-04-27 212033" src="https://github.com/user-attachments/assets/b4b41d7a-4546-4ea8-b885-7cca9b2cc210" />

