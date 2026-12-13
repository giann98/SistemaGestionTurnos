# Changelog

## Nueva versión — Corrección RC3 (Encapsulamiento)

- Se reemplazó la captura recortada de `Turno` por un diagrama UML parcial donde todos sus atributos y operaciones se ven completos y legibles.

## Corrección del anexo final - sin publicar

Cambios realizados a partir de la revisión del anexo de fundamentos:

- **RC1 — Herencia:** se aclaró que el diseño actual no muestra herencia entre clases. Se añadió una imagen UML enlazada de `TurnoVirtual` como propuesta futura, no como diseño existente. **Sigue pendiente la validación del docente**, ya que no se incorporó un ejemplo de herencia vigente.
- **RC2 — Herencia y LSP:** se explicó la posible utilidad del enlace de reunión, el comportamiento heredado y un escenario ilustrativo de sustitución. La atención virtual y su caso de uso se identificaron como hipotéticos.
- **RC3 — Encapsulamiento:** se reemplazó el diagrama general por una captura enlazada de la clase `Turno` y se transcribieron las firmas que quedaban cortadas.
- **RC4 — Encapsulamiento:** se justificó la selección de los atributos privados, las operaciones públicas y la responsabilidad de controlar el acceso al estado de `Turno`.
- **RC5 — Encapsulamiento:** se explicó que `cambiarEstado` impide asignar valores nulos o vacíos mediante esa operación; se aclaró que el diseño no define una lista completa de estados ni transiciones.
- **RC6 — Abstracción:** se vinculó el fragmento Facade con el caso de uso Solicitar Turno y se explicó qué coordinación y dependencias oculta la fachada.
- **RC7 — Abstracción:** se describió paso a paso la interacción entre paciente, fachada y servicios, distinguiendo el resultado esperado del sistema de las salidas ilustrativas del código.
- **RC8 — Polimorfismo:** se incorporó un escenario con notificadores de mail y SMS que reciben la misma operación; se relacionó con el requisito de avisar a pacientes y profesionales.
- **RC9 — Índice:** se retiraron del índice las imágenes del diagrama general y de Singleton.
- **RC10 — Índice de anexos:** se actualizó el nombre del enlace con el formato solicitado, la mesa y el nombre del estudiante.
- **RC11 — Índice de fundamentos:** se corrigió el título y se dejó una introducción breve con los cuatro enlaces.
- **RC12 — Abstracción:** se reorganizó la página con las secciones «Ejemplo en el proyecto» y «Ejemplo de Código».
- **RC13 — Encapsulamiento:** se reorganizó la página con las secciones «Ejemplo en el proyecto» y «Ejemplo de Código».
- **RC14 — Herencia:** se reorganizó la página con las secciones «Ejemplo en el proyecto» y «Ejemplo de Código».
- **RC15 — Polimorfismo:** se reorganizó la página con las secciones «Ejemplo en el proyecto» y «Ejemplo de Código».

## Sin versión

- Se reorganizó la documentación de anexos dentro de `anexos/`.
- Se agregaron los fundamentos DOO por mesa y matrícula, con sus evidencias y ejemplos Java dentro de los archivos Markdown.
- Se agregaron plantillas de pull request para funcionalidades y releases.
- Se centralizaron los documentos y las imágenes de diagramas, junto con los escenarios de casos de uso, dentro de `diagramas/`.
