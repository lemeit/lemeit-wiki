# SimProX · Process simulation

![SimProX · Simulación de procesos](../assets/logos/simprox.svg){: width="360" }

SimProX is an educational process simulator with a Spanish-language web interface and DWSIM 10.2.15. Welcome screen documented for **0.54.15**. The application is published and remains under development; it does not reproduce the entire DWSIM desktop editor.

## Links and documentation

- [Sign in](https://sim.lemeit.ar/online).
- [Class access and administration](acceso.en.md).
- [User guide](https://sim.lemeit.ar/ayuda.html), [example library](https://sim.lemeit.ar/ejemplos.html) and [catalogue](https://sim.lemeit.ar/catalogo.html). Portal resources require a valid session.
- [Technical index](https://github.com/lemeit/lemeit-sim/blob/main/docs/README.md), [release history](https://github.com/lemeit/lemeit-sim/blob/main/docs/CHANGELOG.md) and [recorded checks](https://github.com/lemeit/lemeit-sim/blob/main/CHECKS.md).
- [Home page and downloads](https://sim.lemeit.ar/), [version history](https://sim.lemeit.ar/historia.html) and [SimProX Online](https://sim.lemeit.ar/online).
- [Teaching-site presentation](https://profe.lemeit.ar/en/projects/sim/).

## Desktop project files

The editor's **Apariencia** selector offers **Claro original**, **Oscuro original**, **Papel cálido** and **Petróleo**, and remembers the chosen theme. At startup, Desktop shows the animated monogram and an open-flow process diagram before opening the editor automatically.

SimProX Desktop 0.54.30-alpha.3 runs as a Tauri application with a local calculation engine. Use **Archivo → Guardar copia de proyecto (.sim)…** or **Ctrl+S** to choose the file location. The saved copy holds the diagram, chart settings, and the last valid run when available. Desktop opens `.sim` and Online `.json` files. Online also offers the class cloud library.

[Desktop development guide in Spanish](https://github.com/lemeit/lemeit-sim/tree/main/desktop).

Desktop opens its built-in help with **F1**. In Online, **Ayuda → Manual de uso** opens the wiki. The toolbar uses the same group order in both versions and wraps as the window narrows.

## Class access

Sign in at [sim.lemeit.ar/online](https://sim.lemeit.ar/online) with a **username and password** (*usuario* and *clave*) on a single form: the server determines the role. Students use an individual account or the course username and code; no email is needed. The footer shows the class, validity and sign-out. Administrators have a private panel to create, inspect and deactivate access. See [Access and classes](acceso.en.md).

New active class codes remain available to copy from the private list after reloading. Codes created before 0.17.0 still work, but cannot be recovered if they were not retained. The server validates access and roles; selecting an option on the sign-in form does not grant administrator privileges.

**Estado de motores** is a read-only availability monitor for signed-in users, with a card for the cloud backup engine (checked only on demand) and a **Copiar estado** button that copies a plain-text report without keys. **Administración de clases** requires an administrator session. The portal cannot remotely start or restart engines. See the [access guide](acceso.en.md).

## Scope and workflow

The editor supports material/energy streams, mixers, splitters, heaters/coolers, vapour–liquid flash separation, pumps, compressors, expanders, valves, a two-stream heat exchanger, and conversion/equilibrium reactors within documented limits. A **Simple | Advanced** switch toggles between a minimal classroom view and the full editor; in Advanced, each of these units offers alternative specification modes (for example duty, temperature change, pressure ratio, power, Kv, or area and U for the exchanger), described in the Spanish [user guide](manual/diagrama-y-equipos.md#modos-de-especificacion-de-los-equipos-vista-avanzado). Components, composition and thermodynamic models are configured per project.

The example library includes introductory problems and additional recycle cases undergoing validation. Tools cover units, mass/molar bases, CSV/Excel exports and process review. The integrated guide returns to the same project; dialogs close with a button, Escape or an outside click.

General flowsheet calculations are steady-state. Example 20 provides experimental tank dynamics for a supported water circuit. Windows and Debian each produced 121 samples over 600 s at 5 s intervals, with a final level of about 0.333 m. Open the example, select an available engine with dynamic capability and choose **Calcular**. **Gráficas** opens with time and level. It supports two curves with independent styling and a right-hand axis when units differ. Export the series as CSV or the plot as SVG, PNG or JPG. See the [Example 20 notes](https://github.com/lemeit/lemeit-sim/blob/main/docs/ejemplo-20-tanque-dinamico-dwsim.md) and the [plotting guide](https://github.com/lemeit/lemeit-sim/blob/main/docs/graficas-cientificas.md), both in Spanish.

 Initial simple material recycle support is available in the gateway, but convergence and cross-engine validation of examples 17–19 are still incomplete. Examples 21 and 22 use shortcut and rigorous distillation columns. Example 23 compares kinetic CSTR and PFR models; Examples 24 and 25 use them separately (second-order CSTR and first-order PFR). The polymerization reactor was removed from the palette in version 0.68.0 and is planned as a future feature. The flowsheet shows column duties Qc and Qr and reactor conversion X in callouts. The rigorous column adds a top vapour outlet when configured with a partial condenser. Example results are calculated models, not experimental measurements or independent physical validation.

1. Sign in with the class code and check the footer identity.
2. Create a project with compounds/models or explicitly open an example.
3. Add equipment and streams, connect ports and enter conditions.
4. Check availability and calculate. Automatic mode picks the engine; administrators can also pin one.
5. Review calculated streams, balances and the step-by-step process explorer; choose **Guardar en nube** to save work to the class cloud library and open it from **Mis proyectos en la nube** next time. Export tables, charts or a PDF for a report. The project keeps its chart formatting and latest valid DWSIM result. When you reopen it, you can view the same tables and curves without rerunning the engine.

The interface includes categorized menus, dockable panels, on-diagram notes, project metadata, PDF sheets and individual student cloud projects. In automatic mode, engine availability and supported operations are checked before calculation. A failed calculation is never sent again to the other PC engine automatically; only when the chosen engine cannot be reached at all can a calculation be answered by the optional cloud backup engine, which students see only as «Motor de respaldo» (the usual one is «Motor habitual»; administrators see the full detail). The first calculation on the backup may take a few extra seconds. A valid session can prepare and save projects while an engine is unavailable, but cannot obtain new calculation results. Save before signing out or signing in again.

## Architecture and verification

The browser edits the flowsheet. A Cloudflare Worker validates session/role and forwards requests to the private primary or alternative engine gateways; DWSIM runs outside the browser. The computers, gateways and tunnels must be available. Publishing the portal does not start them.

Access/interface checks and local in-memory database walkthroughs are not new engine simulations. Calculation reports retain their date and engine; Example 13 has a documented entre motores comparison in 0.14.0. No simultaneous classroom load test or experimental validation is claimed.

Source lives in `lemeit/lemeit-sim`. Workers Builds publishes according to the project configuration. Check the actually loaded version in **Ayuda → Acerca de** and the successful deployment, rather than inferring it from a merged commit. This wiki does not configure secrets or start private engines.

## Identity and licensing

The application is named **SimProX**. The portal and the `lemeit-sim` repository keep their addresses.

The project uses DWSIM and declares GPL-3.0-or-later; see the repository for attribution and conditions. It is not an official DWSIM product and is separate from [Bestiary · Thermal Beings](https://profe.lemeit.ar/projects/simus/bestiario/).

## Visual identity and welcome screen

The [visual identity gallery](https://sim.lemeit.ar/identidad.html) shows nine samples for light and dark surfaces, including the historical design and the Σ/X monogram. Online and Desktop share the same process flow diagram, surrounded by sketches of kinetics, mass balance, heat transfer, vapor–liquid equilibrium, flash separation, and recycle convergence.
