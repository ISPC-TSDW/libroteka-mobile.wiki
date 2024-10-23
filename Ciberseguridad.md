# Sprint 1 - Plan de Seguridad
Para desarrollar un plan de seguridad robusto, es esencial partir de un análisis detallado de las vulnerabilidades a las que puede estar expuesta nuestra aplicación móvil y, posteriormente, implementar políticas de seguridad basadas en las mejores prácticas y normas internacionales. A continuación, describimos este plan de manera integral.

## 1. Identificación de Ciberataques Potenciales
De acuerdo con el análisis realizado, nuestra aplicación podría ser vulnerable a varios tipos de ciberataques comunes en aplicaciones móviles. Algunos de estos ataques incluyen:
* Malware, que puede comprometer los dispositivos y redes al instalar software malicioso.
* Phishing, donde los atacantes engañan a los usuarios para que revelen credenciales sensibles.
* Ataques de día cero, los cuales aprovechan vulnerabilidades aún no parcheadas.
* Ransomware, que secuestra datos a través del cifrado y exige un rescate.
* Ataques con contraseñas, en los que se prueban múltiples combinaciones de credenciales para obtener acceso.
* Denegación de servicio (DoS y DDoS), donde el sistema se ve abrumado por un volumen masivo de tráfico.
* Inyección SQL, un método que manipula bases de datos mediante consultas maliciosas.
* Man-in-the-middle (MitM), que intercepta comunicaciones no cifradas para robar o modificar información.

## 2. Prevención de Ciberataques
Una vez identificados los posibles ataques, es fundamental establecer políticas que protejan la aplicación y sus usuarios. Entre las principales medidas preventivas se encuentran el uso de contraseñas complejas, la habilitación de autenticación basada en JWT (JSON Web Tokens), la actualización constante del software y sistemas operativos, el uso de redes privadas virtuales (VPN) para proteger las comunicaciones en redes públicas, y la implementación de firewalls y software antivirus para bloquear malware. Además, se recomienda hacer copias de seguridad periódicas de la información crítica y cifrar tanto los datos en tránsito como en reposo para prevenir ataques como el ransomware o el MitM.

## 3. Plan de Seguridad y Políticas Específicas
### Control de Acceso y Autenticación
Una de las primeras políticas a implementar es el control de acceso. Para ello, se utiliza JWT como el sistema principal de autenticación. JWT permite una autenticación sin necesidad de almacenar sesiones en el servidor, y ofrece un control de acceso seguro al incluir en el token información clave, como el ID del usuario y su rol.

El flujo de autenticación basado en JWT se resume en los siguientes pasos:
1. El usuario proporciona sus credenciales (correo y contraseña) a través de la aplicación móvil.
2. El backend verifica las credenciales con la base de datos.
3. Si son correctas, el servidor genera un token JWT firmado, que es enviado al cliente y almacenado localmente en el dispositivo.
4. El token JWT se envía con cada solicitud futura a los recursos protegidos.
5. El servidor valida el token en cada solicitud y asegura que no haya expirado ni sido manipulado.

Esta medida protege la aplicación contra ataques como el phishing y el robo de contraseñas, además de garantizar una autenticación robusta y eficiente para los usuarios y administradores.

### Actualización de Software y Parches
La gestión de vulnerabilidades es crucial. Dado que muchos ataques aprovechan debilidades en software no actualizado, es necesario implementar un plan de actualización constante. Esto incluye tanto los sistemas operativos como las aplicaciones móviles y sus dependencias. Las actualizaciones deben ser instaladas de manera automática o bajo un esquema regular que garantice la protección continua del sistema.

### Cifrado de Datos y Copias de Seguridad
Toda la información, tanto en tránsito como en reposo, debe estar cifrada utilizando AES-256. Además, se deben realizar copias de seguridad automáticas de los datos de manera regular, asegurando que estas copias también estén protegidas y almacenadas en entornos seguros. Estas acciones mitigan el riesgo de ataques de ransomware y aseguran que la información no se pierda en caso de un ciberataque.

### Detección y Respuesta a Incidentes
Es indispensable contar con un sistema de monitoreo en tiempo real que permita detectar y responder a incidentes de seguridad de manera eficiente. Esto ayuda a identificar ataques de día cero, escalamiento de privilegios y comportamientos sospechosos. El monitoreo continuo y el análisis de registros permiten detectar ataques en curso o incidentes antes de que se conviertan en problemas graves.

### Educación en Ciberseguridad
Es importante educar a los usuarios y empleados en ciberseguridad. El entrenamiento periódico sobre cómo identificar y evitar amenazas como el phishing y otros ataques de ingeniería social es clave para fortalecer la seguridad de la organización.

### Política de Contraseñas
La política de contraseñas es un componente esencial para la seguridad de nuestra aplicación móvil, ya que protege el acceso no autorizado a la información sensible y mitiga riesgos de ataques comunes, como el phishing y los ataques con contraseñas. Algunas de las políticas establecidas incluyen:

* Longitud mínima: Las contraseñas deben tener al menos 12 caracteres.
* Composición: Deben incluir letras mayúsculas, minúsculas, números y caracteres especiales.
* Autenticación con JWT: Requiere un token JWT válido para acceder a los recursos de la aplicación.
* Evitar Contraseñas Predecibles: Se prohíbe el uso de contraseñas comunes o fáciles de adivinar, como "123456", "password" o variaciones similares. Se recomienda el uso de frases complejas o contraseñas generadas aleatoriamente.
* Renovación Periódica: Las contraseñas deben renovarse cada 90 días como máximo. Esta práctica minimiza el riesgo de acceso no autorizado prolongado en caso de compromiso de credenciales.
* Bloqueo de Cuenta: Después de 5 intentos fallidos de inicio de sesión, la cuenta debe bloquearse temporalmente durante 15 minutos. Esto previene ataques de fuerza bruta y ataques de diccionario.
* Cifrado de contraseñas: Todas las contraseñas deben almacenarse de forma cifrada usando algoritmos seguros como bcrypt, con un número de iteraciones que garantice la resistencia ante ataques de fuerza bruta.

## Manejo de Contraseñas en Comunicación:
* Encriptación de Datos en Tránsito: Todas las comunicaciones que incluyan contraseñas, como los procesos de inicio de sesión, recuperación de cuentas o cambio de contraseña, deben estar protegidas por un cifrado SSL/TLS.
* No Envío de Contraseñas en Texto Plano: Bajo ninguna circunstancia se enviarán contraseñas por correo electrónico o cualquier otro canal no seguro en formato de texto plano.

## 4. Autenticación con JWT
El proceso de autenticación con JWT se desarrolla de la siguiente manera:

1. Registro e inicio de sesión:
* * El usuario ingresa sus credenciales en la pantalla de inicio de sesión o registro.
* * El servidor valida las credenciales y, si son correctas, genera un token JWT firmado que contiene información sobre el usuario.
2. Almacenamiento del Token:
* * El token se envía al cliente y se almacena de forma segura (localStorage o Secure Storage).
3. Acceso a recursos protegidos:
* * El cliente envía el token en cada solicitud al servidor en el encabezado Authorization: Bearer [TOKEN].
4. Validación del Token:
* * El servidor backend verifica el token JWT, asegurándose de que no haya expirado ni sido manipulado.
5. Renovación del Token:
* * Se implementa un sistema de refresh tokens para extender la validez del token sin que el usuario tenga que volver a iniciar sesión.

### Ventajas de JWT
* Gestión simplificada: JWT permite una gestión eficiente y segura de la autenticación sin la necesidad de mantener sesiones en el servidor.
* Seguridad avanzada: El uso de JWT asegura la autenticación segura y control de acceso basado en roles.
* Facilidad de integración: JWT es compatible con múltiples frameworks y lenguajes de programación, facilitando su integración en aplicaciones móviles como Libroteka.

### Elección de JWT
Optamos por JWT para la autenticación de Libroteka porque ofrece una solución eficiente y segura que se adapta perfectamente a las necesidades de la aplicación móvil, permitiendo a los usuarios acceder al catálogo de libros, gestionar reservas y perfiles de manera protegida. JWT es ideal para este proyecto debido a su capacidad para manejar la autenticación de forma descentralizada, eliminando la necesidad de mantener sesiones en el servidor, lo que simplifica la infraestructura y mejora la escalabilidad de la aplicación.

Una de las razones clave para elegir JWT es su flexibilidad en el manejo de la autenticación y autorización basada en roles. Con JWT, podemos incluir en el token información sobre el rol del usuario (ya sea administrador o usuario estándar), lo que permite controlar de manera eficiente qué funciones están disponibles para cada tipo de usuario. Esto es crucial en Libroteka, donde tanto los usuarios regulares como los administradores tienen diferentes niveles de acceso y responsabilidades.

Además, JWT proporciona una autenticación robusta, asegurando que cada solicitud al servidor esté protegida por un token firmado y verificable. La capacidad de JWT para integrar mecanismos como el vencimiento de tokens y la renovación de los mismos mediante refresh tokens asegura que los usuarios mantengan sesiones seguras y que se evite el acceso no autorizado en caso de tokens comprometidos o expirados.

La elección de JWT también se fundamenta en su eficiencia y compatibilidad con la escalabilidad que requiere Libroteka. Al no depender de un almacenamiento de sesión en el servidor, JWT reduce la sobrecarga y permite que la aplicación crezca sin problemas conforme aumente la cantidad de usuarios. Esto es crucial, dado que Libroteka planea expandirse a largo plazo, y JWT puede manejar este crecimiento sin requerir cambios significativos en la infraestructura de autenticación.

[Sprint 1 - Plan de Seguridad](https://docs.google.com/document/d/1_t8CiVoMn08aC5iwNPxUQ38LhPrOdFFH-4ZL2U_43M4/edit#heading=h.3qqrm0t8pa6i)



# Sprint 2 - Sistema de Gestión de Riesgos









# [Sprint 2 - Sistema de Gestión de Riesgos](https://docs.google.com/document/d/1qzgFeuAzB5DyfFtyHOheCbKDzm98bVHjZwpID7TLmMU/edit?tab=t.0)