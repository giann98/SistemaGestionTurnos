# Encapsulamiento

El encapsulamiento consiste en restringir el acceso directo al estado de un objeto y ofrecer operaciones para interactuar con él. Esto ayuda a mantener sus datos bajo control y evita que otros objetos dependan de su representación interna.

Se relaciona con **SRP** porque `Turno` conserva la responsabilidad sobre sus propios datos, mientras que las validaciones complejas podrían separarse, como propone [SRP](../srp.md). En **Facade** también se ocultan detalles, pero a nivel de subsistema: el encapsulamiento de los atributos pertenece a cada clase y no ocurre automáticamente por usar la fachada.

## Ejemplo en el proyecto

[![Captura de la clase Turno del diagrama general](../../diagramas/evidencias/turno-original.png)](../../diagramas/evidencias/turno-original.png)

La imagen es una captura de la clase `Turno` del diagrama original y se puede abrir haciendo clic sobre ella. Como el extremo derecho de algunas operaciones queda fuera de la captura, su definición completa es `validarTurnos(fecha, hora, matriculaProf): Boolean` y `modificarTurno(tipo: String): Boolean`.

Se selecciona `Turno` porque reúne los datos esenciales de una reserva: **fecha y hora** identifican cuándo se atiende; **estado** representa la situación del turno; **matrícula del profesional y documento del paciente** identifican a los participantes. El signo `-` indica que los atributos son privados: otra clase no debería asignar directamente, por ejemplo, `turno.estado` o `turno.documentoPaciente`. Las operaciones públicas marcadas con `+`, como `validarTurnos`, `otorgarTurno` y `modificarTurno`, ofrecen el contrato del diagrama general. Sus implementaciones concretas no están especificadas en ese diagrama.

El diagrama de [Observer](../../diagramas/evidencias/observer.png) representa además la operación pública `cambiarEstado`. El ejemplo siguiente la utiliza para mostrar cómo el propio objeto puede controlar una modificación de estado; no se afirma que aparezca con ese nombre en el diagrama general.

## Ejemplo de Código

El siguiente código es ilustrativo; el repositorio no contiene una implementación previa:

```java
import java.time.LocalDate;

final class Turno {
    private LocalDate fecha;
    private String hora;
    private String estado;
    private int matriculaProf;
    private int documentoPaciente;

    Turno(
            LocalDate fecha,
            String hora,
            String estado,
            int matriculaProf,
            int documentoPaciente) {
        this.fecha = fecha;
        this.hora = hora;
        this.estado = estado;
        this.matriculaProf = matriculaProf;
        this.documentoPaciente = documentoPaciente;
    }

    public void cambiarEstado(String nuevoEstado) {
        if (nuevoEstado == null || nuevoEstado.trim().isEmpty()) {
            throw new IllegalArgumentException("El estado no puede estar vacío");
        }
        estado = nuevoEstado;
    }
}
```

La operación impide que una llamada a `cambiarEstado` deje el estado en `null` o vacío; ante esos valores produce un error y no realiza la asignación. Es una validación ilustrativa de entrada, **no una regla de transición documentada**. El diseño no define una lista completa de estados ni transiciones permitidas; por eso el ejemplo no afirma que estén restringidos a valores específicos y tampoco valida el estado inicial del constructor.

`Turno` concentra la modificación de su propio estado para evitar asignaciones externas sin control. La disponibilidad del profesional o la persistencia son responsabilidades distintas y no quedan resueltas por esta validación.
