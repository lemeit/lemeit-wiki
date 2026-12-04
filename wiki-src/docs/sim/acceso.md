# Acceso y clases

Funciones documentadas hasta SimProX 0.56.11 (revisión del 04/12/2026).

## Ingreso

Abrir [el ingreso](https://sim.lemeit.ar/acceso.html) e ingresar **usuario y clave**. Hay un solo formulario: el servidor determina el rol según la credencial. No se necesita correo.

- **Alumnado:** puede tener una cuenta individual (usuario y clave que entrega el docente o la administración) o entrar con el **usuario y el código del curso** y luego identificarse con un alias y una clave personal para guardar proyectos en la nube.
- **Docentes:** cuenta individual. Ven **Mis clases** en el pie del editor.
- **Administración general:** usuario `admin` y contraseña privada del portal.

El pie muestra rol, curso, tiempo restante (solo para alumnado) y **Salir**. La sesión de alumno dura hasta cuatro horas o hasta que venza o se desactive el curso, lo que ocurra primero; las demás sesiones duran hasta ocho horas. Si el curso sigue vigente, volver a ingresar renueva la sesión. Antes de salir, guardá el proyecto (en el equipo o con **Guardar en nube**). El aviso de acceso finalizado no cierra ni borra el proyecto, pero el servidor ya no permite calcular con una sesión inválida.

## Docentes: Mis clases

Desde **Mis clases** el docente gestiona los cursos que la administración le asignó: consulta el padrón, da de alta alumnos (la clave se muestra una sola vez), arma **grupos de trabajo** de uno o más integrantes con **Editar integrantes** y consulta los proyectos individuales, que conservan a su propietario. Para trabajo individual se asigna un alumno por grupo. Pertenecer a un grupo no cambia la credencial personal.

## Administración

Desde el pie del editor, **Administración** abre el panel con dos secciones.

1. **Cursos:** escribir el *nombre visible*, el *usuario de acceso* y la vigencia (2, 4, 8 o 24 horas, o 7 días) y pulsar **Crear código**. La vigencia empieza al crearlo. Compartir con el curso solo el usuario y el código.
2. **Cursos registrados:** permite copiar el código, editar el acceso, renovarlo o desactivarlo. Renovar no borra los proyectos del curso; desactivar invalida sus sesiones y pide confirmación. Si se cambia el usuario de acceso, hay que avisar al curso.
3. **Docentes:** crear la cuenta (nombre o alias, usuario y curso inicial), copiar la clave que aparece una sola vez y asignar o quitar cursos. Desactivar una cuenta termina su acceso.

Los códigos nuevos se conservan cifrados y solo la administración puede consultarlos. Los anteriores a 0.17.0 siguen funcionando, pero se muestran como **Anterior · no recuperable**: crear un acceso nuevo si se perdió.

## Cambiar de acceso y consultar motores

El ingreso avisa si ya hay una sesión abierta y permite **Cambiar de usuario**. El panel privado exige permisos en el servidor aunque se conozca su dirección.

**Herramientas → Estado de motores** abre una consulta de solo lectura del motor principal y el alternativo. El monitor del motor elegido también se abre desde el pie. Estas vistas no ejecutan simulaciones ni permiten encender o reiniciar servicios. Los diálogos se cierran por botón, Escape o clic fuera.

Los cálculos simultáneos de una clase esperan turno: si hay muchos pedidos juntos, algunos reciben un aviso de límite y pueden reintentar.

En **Administración → Estado de motores y recuperación** se pueden copiar los comandos de diagnóstico, arranque y recuperación para Windows o Debian. Ejecutarlos en el equipo correspondiente. Ver [manual técnico de recuperación](https://github.com/lemeit/lemeit-sim/blob/main/docs/operacion-local.md).

## Documentación técnica

- [Guía de administración](https://github.com/lemeit/lemeit-sim/blob/main/docs/administracion-clases.md).
- [Roles, sesiones y seguridad](https://github.com/lemeit/lemeit-sim/blob/main/docs/acceso-clases-admin.md).
- [Roles, materias y equipos](https://github.com/lemeit/lemeit-sim/blob/main/docs/roles-docentes.md).
- [Publicación y migraciones](https://github.com/lemeit/lemeit-sim/blob/main/docs/despliegue-automatico.md).

No publicar contraseñas, claves de origen, secretos de sesión ni códigos reales de cursos en la wiki o en GitHub.
