# Access and classes

Covers features through SimProX 0.56.11 (reviewed on 4 December 2026). Menu and button names below match the Spanish interface.

## Signing in

Open [sign-in](https://sim.lemeit.ar/acceso.html) and enter a **username and password** (*usuario* and *clave*). There is a single form: the server determines the role from the credential. No email is needed.

- **Students** either have an individual account (username and password given by the teacher or the administration) or sign in with the **course username and code** and then identify themselves with an alias and a personal password to save projects in the cloud.
- **Teachers** have an individual account and see **Mis clases** in the editor footer.
- **General administration** uses the `admin` username and the portal's private password.

The footer shows role, course, remaining time (students only) and **Salir** (sign out). A student session lasts up to four hours or until the course expires or is deactivated, whichever comes first; other sessions last up to eight hours. While the course is valid, signing in again renews the session. Save your project before leaving (on your computer or with **Guardar en nube**). An access-ended notice does not close or erase the project, but the server rejects calculations from an invalid session.

## Teachers: Mis clases

From **Mis clases** a teacher manages the courses assigned by the administration: view the roster, add students (the password is shown only once), build **work groups** of one or more members with **Editar integrantes**, and read individual projects, which keep their owner. For individual work, assign one student per group. Belonging to a group does not change the personal credential.

## Administration

From the editor footer, **Administración** opens the panel with two sections.

1. **Cursos:** enter the *visible name*, the *access username* and the validity (2, 4, 8 or 24 hours, or 7 days), then press **Crear código**. Validity starts at creation. Share only the username and the code with the course.
2. **Cursos registrados:** copy the code, edit the access, renew it or deactivate it. Renewing does not delete the course projects; deactivating invalidates its sessions and asks for confirmation. If the access username changes, tell the course.
3. **Docentes:** create the account (name or alias, username and initial course), copy the password that appears only once, and assign or remove courses. Deactivating an account ends its access.

New codes are stored encrypted and only the administration can read them. Codes created before 0.17.0 still work but are listed as **Anterior · no recuperable** (not recoverable): create a new access if one is lost.

## Switching access and checking engines

Sign-in warns when a session is already open and offers **Cambiar de usuario** (switch user). The private panel requires server-side permissions even if its address is known.

**Herramientas → Estado de motores** opens a read-only view of the main and alternate engines. The selected engine's monitor also opens from the footer. These views do not run simulations or start/restart services. Dialogs close with their button, Escape or a click outside.

Simultaneous calculations from a class wait their turn: when many requests arrive together, some get a limit notice and can retry.

Under **Administración → Estado de motores y recuperación** you can copy diagnostic, start-up and recovery commands for Windows or Debian. Run them on the corresponding computer. See the [technical recovery manual](https://github.com/lemeit/lemeit-sim/blob/main/docs/operacion-local.md).

## Technical documentation

- [Administration guide](https://github.com/lemeit/lemeit-sim/blob/main/docs/administracion-clases.md).
- [Roles, sessions and security](https://github.com/lemeit/lemeit-sim/blob/main/docs/acceso-clases-admin.md).
- [Roles, subjects and teams](https://github.com/lemeit/lemeit-sim/blob/main/docs/roles-docentes.md).
- [Publication and migrations](https://github.com/lemeit/lemeit-sim/blob/main/docs/despliegue-automatico.md).

Do not publish passwords, origin keys, session secrets or real course codes in the wiki or on GitHub.
