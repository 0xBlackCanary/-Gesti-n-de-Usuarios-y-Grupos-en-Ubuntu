Manual práctico de administración de cuentas en Ubuntu: dos formas de crear usuarios (adduser y useradd), gestión de grupos y permisos de sudo, bloqueo de cuentas, caducidad de contraseñas y los tres archivos donde el sistema guarda esta información.

🌐 También disponible en formato web: Terminal operativa (https://0xblackcanary.github.io/-Gesti-n-de-Usuarios-y-Grupos-en-Ubuntu/)

Todos los comandos se han probado en una VM de VirtualBox con usuarios de laboratorio, creados deliberadamente con contraseñas débiles para fines didácticos.

📑 Contenido
Crear usuarios en Ubuntu — adduser (interactivo) vs useradd (bajo nivel), gestión de contraseñas con passwd, consulta de caducidad con chage, cambio de sesión con su.
Permisos de administrador y gestión de grupos — usermod -aG, groups, id, groupadd, gpasswd.
Bloquear, cambiar contraseñas o eliminar usuarios — usermod -L/-U, deluser --remove-home.
Los 3 archivos clave — /etc/passwd, /etc/shadow, /etc/group, y cómo consultarlos con cat, tail, grep, cut y awk.
🧠 Conclusión

La gestión adecuada de usuarios y grupos en sistemas Linux es un pilar fundamental tanto para la administración diaria como para el bastionado (hardening) del sistema. Aplicar el principio de mínimo privilegio —asignando permisos de sudo únicamente cuando es estrictamente necesario, bloqueando cuentas inactivas y auditando periódicamente /etc/passwd y /etc/shadow— reduce drásticamente la superficie de ataque frente a escaladas de privilegios.

⚠️ Aviso legal y ético

Este contenido tiene fines exclusivamente divulgativos y educativos, realizado en un entorno de laboratorio propio (VirtualBox). Aplicar estos comandos sobre sistemas ajenos sin autorización expresa puede constituir delito según la legislación aplicable. La autora no se hace responsable del uso indebido de esta información.

[ 0xBlackCanary // NODE_ID: UNKNOWN // STATUS: OFFLINE // 2026 ]
