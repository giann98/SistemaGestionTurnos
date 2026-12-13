# Herencia

La herencia expresa una relación de generalización y especialización: una subclase es un tipo de su clase base y puede reutilizar sus atributos y operaciones, además de incorporar características propias. No toda relación entre clases es herencia: implementar una interfaz, como hacen los notificadores del patrón Observer, es una relación de realización y no una herencia entre clases.

El principio de sustitución de Liskov (**LSP**) establece que una subclase debe poder utilizarse donde se espera su clase base sin incumplir el comportamiento esperado. La herencia puede relacionarse con patrones que usan especializaciones, pero no es necesaria para todos: en el Observer documentado aquí se usa una interfaz, no una jerarquía de clases.

## Ejemplo en el proyecto

**Limitación del diseño actual:** el [diagrama de clases del proyecto](../../diagramas/evidencias/diagrama-clases.png) no muestra una relación de herencia entre clases. En consecuencia, no es posible presentar una captura de herencia existente ni afirmar que el proyecto ya la implementa. La clase `TurnoVirtual` se menciona como una posibilidad futura en el [anexo LSP](../lsp.md), pero no está incorporada en el diagrama original.

Para ilustrar cómo podría aplicarse la herencia, el siguiente fragmento es una **propuesta**, no una captura del diseño vigente:

[![UML propuesto: TurnoVirtual hereda de Turno](../../diagramas/evidencias/herencia-propuesta.svg)](../../diagramas/evidencias/herencia-propuesta.svg)

La imagen del UML propuesto se puede abrir haciendo clic sobre ella.

Si en el futuro se incorporara la atención virtual, `TurnoVirtual` podría representar un turno que agrega un enlace de reunión. Mantendría los datos y comportamientos comunes de `Turno`, evitando duplicarlos, y el enlace sería su característica especializada. Esa necesidad es hipotética: el caso de uso actual [Solicitar Turno](../introduccion.md) no exige una modalidad virtual.

## Ejemplo de Código

El siguiente código es una ilustración de la propuesta; no proviene de una implementación existente. `confirmarTurno()` se utiliza aquí en `Turno` para explicar la herencia, aunque en el diagrama general esa operación figura en `ServicioTurnos`.

```java
class Turno {
    private String estado = "Pendiente";

    public void confirmarTurno() {
        if (!"Pendiente".equals(estado)) {
            throw new IllegalStateException("El turno no está pendiente");
        }
        estado = "Confirmado";
    }

    public String getEstado() {
        return estado;
    }
}

final class TurnoVirtual extends Turno {
    private final String enlaceReunion;

    public TurnoVirtual(String enlaceReunion) {
        if (enlaceReunion == null || enlaceReunion.trim().isEmpty()) {
            throw new IllegalArgumentException("El enlace de reunión es obligatorio");
        }
        this.enlaceReunion = enlaceReunion;
    }

    public String getEnlaceReunion() {
        return enlaceReunion;
    }
}

class Ejemplo {
    static void confirmar(Turno turno) {
        turno.confirmarTurno();
        System.out.println(turno.getEstado());
    }

    public static void main(String[] args) {
        confirmar(new Turno());
        confirmar(new TurnoVirtual("https://ejemplo.org/reunion"));
    }
}
```

En el escenario propuesto, `confirmar` recibe un `Turno` y también admite un `TurnoVirtual`. Ambos comienzan pendientes, utilizan la misma operación heredada y muestran `Confirmado`; el enlace solo añade información propia de la modalidad virtual. Con esa precondición se ilustra una sustitución compatible con LSP sin exigir una condición adicional a quien llama a `confirmar`.

Este caso no prueba LSP para el sistema real: para incorporarlo al proyecto habría que definir el requisito de atención virtual, actualizar el diagrama y verificar que todas las operaciones y reglas de `Turno` se cumplan también para la subclase.
