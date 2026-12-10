# Documentación de Proyectos Lemeit

Wiki madre de los proyectos de **lemeit.ar**: documentación técnica, guías de uso y bitácora de desarrollo, todo en un mismo lugar. Cada proyecto tiene su propia sección en el menú; esta portada es solo el punto de entrada.

## Proyectos documentados

<div class="grid cards proyectos" markdown>

-   ![SimProX](assets/logos/simprox-monograma.svg){ .proyecto-logo width="32" height="32" } **SimProX · Simulación de procesos**

    ---

    Simulador educativo de procesos en español con motor DWSIM: Online, Desktop, manual y capítulos de simulación.

    [:octicons-arrow-right-24: Documentación](sim/index.md) · [sim.lemeit.ar](https://sim.lemeit.ar/)

-   ![Red Ambiental](assets/logos/red-ambiental.svg){ .proyecto-logo width="32" height="32" } **Red de Monitoreo Ambiental**

    ---

    Tres portales de aire, meteorología y agua en `app.lemeit.ar`, con sensores en escuelas de Saladillo y 25 de Mayo.

    [:octicons-arrow-right-24: Documentación](red-ambiental/index.md) · [aq](https://app.lemeit.ar/aq/) · [emas](https://app.lemeit.ar/emas/) · [wq](https://app.lemeit.ar/wq/)

-   ![Eureka AI](assets/logos/eureka.svg){ .proyecto-logo width="32" height="32" } **Eureka AI**

    ---

    Tutor socrático de ciencias asistido por IA, para secundario y curso de ingreso universitario.

    [:octicons-arrow-right-24: Documentación](eureka-tutor/index.md) · [tutor.lemeit.ar](https://tutor.lemeit.ar)

-   ![TeX](assets/logos/tex.svg){ .proyecto-logo width="32" height="32" } **TeX**

    ---

    Editor de LaTeX en el navegador, con vista previa de PDF, plantillas y proyectos locales.

    [:octicons-arrow-right-24: Documentación](tex/index.md) · [tex.lemeit.ar](https://tex.lemeit.ar/)

-   ![Profe Lamaita](assets/logos/profe-lamaita.svg){ .proyecto-logo width="32" height="32" } **Profe Lamaita**

    ---

    Sitio docente: notas de Física (traducción de Bigler), apuntes de cátedra y mapa de conceptos.

    [:octicons-arrow-right-24: Documentación](profe-lemeit/index.md) · [profe.lemeit.ar](https://profe.lemeit.ar)

-   ![Lemeit](assets/logos/lemeit-encuentro-ilustrado.svg){ .proyecto-logo width="32" height="32" } **Portal Lemeit**

    ---

    La entrada común a los proyectos, la presentación de Eureka y la identidad de Lemeit.

    [:octicons-arrow-right-24: Documentación](portal-lemeit/index.md) · [lemeit.ar](https://lemeit.ar/)

</div>

Nuevos proyectos se suman como tarjetas y secciones a medida que se documentan.

## Sobre esta wiki

- Generada con [MkDocs](https://www.mkdocs.org/) + [Material](https://squidfunk.github.io/mkdocs-material/), el mismo stack que usa la wiki de [DVBA](https://github.com/lemeit/DVBA) (`wiki-src/` → build automático vía GitHub Actions → `site/` → Cloudflare Pages).
- El código fuente de cada página vive en `wiki-src/docs/` del repo [`lemeit/lemeit-wiki`](https://github.com/lemeit/lemeit-wiki), organizado en una carpeta por proyecto.
- Todo el contenido es público: no hay nada que ocultar en la parte técnica ni de desarrollo. La idea es que cualquiera —un colega, un alumno, alguien de la Municipalidad, un futuro yo mismo dentro de un año— pueda entender qué hace cada proyecto, con qué tecnología está armado y cómo se usa, sin tener que pedir explicaciones por privado.
- Se actualiza manualmente después de cada sesión de trabajo relevante en cualquiera de los proyectos — no hay automatización todavía que la genere sola desde los commits.

## Cómo agregar un proyecto nuevo a esta wiki

1. Crear una carpeta nueva en `wiki-src/docs/<nombre-proyecto>/` con al menos un `index.md`.
2. Sumar la sección al `nav:` de `wiki-src/mkdocs.yml`.
3. Agregar la fila correspondiente a la tabla de arriba.
4. Commitear y pushear a `main` — el build y el deploy a `wiki.lemeit.ar` son automáticos.


## Portal de proyectos Lemeit

[lemeit.ar](https://lemeit.ar/) es la entrada común a los proyectos. La [documentación de portadas, presentación de Eureka e identidad](portal-lemeit/index.md) registra fuentes, despliegue, simulaciones y variantes del favicon.
