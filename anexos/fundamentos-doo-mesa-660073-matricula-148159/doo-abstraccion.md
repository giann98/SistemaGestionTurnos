# Abstracción

## Aplicación en el sistema

La abstracción permite expresar las operaciones esenciales del sistema sin exponer los detalles de cómo se realizan. En el diagrama Facade, `Paciente` y `Administrador` acceden a `GestorTurnosFacade`; este ofrece operaciones de gestión y delega en `ServicioTurnos` y `ServicioNotificaciones`.

## Relación con SOLID y patrones

- **Facade:** centraliza la lógica de acceso, simplifica el uso del subsistema y reduce el acoplamiento, tal como señala el diagrama.
- **SRP:** la separación entre la fachada y los servicios permite distinguir la coordinación de las operaciones de turnos y las notificaciones. El diagrama por sí solo no demuestra que todas las clases cumplan por completo SRP.

## Diagrama de clases del anexo Facade

La imagen siguiente es la captura para el anexo Facade. Se observan los actores que usan la fachada y los dos servicios a los que delega.

![Diagrama de clases del patrón Facade](../../diagramas/evidencias/facade.png)

La misma imagen está enlazada desde [PatronDeDisenoEstructural.md](../PatronDeDisenoEstructural.md).

## Código Java

El ejemplo completo usa los nombres y las operaciones de la captura. Es una implementación ilustrativa preparada para este anexo, no código fuente preexistente del proyecto.

```java
import java.util.Objects;

final class GestorTurnosFacade {
    private final ServicioTurnos servicioTurnos;
    private final ServicioNotificaciones servicioNotificaciones;

    GestorTurnosFacade(
            ServicioTurnos servicioTurnos,
            ServicioNotificaciones servicioNotificaciones) {
        this.servicioTurnos = Objects.requireNonNull(servicioTurnos);
        this.servicioNotificaciones = Objects.requireNonNull(servicioNotificaciones);
    }

    void gestionarSolicitudTurno() {
        servicioTurnos.solicitarTurno();
        servicioNotificaciones.notificar();
    }

    void gestionarCancelacionTurno() {
        servicioTurnos.cancelarTurno();
        servicioNotificaciones.notificar();
    }

    void gestionarModificacionTurno() {
        servicioTurnos.modificarTurno();
        servicioNotificaciones.notificar();
    }

    void gestionarConfirmacionTurno() {
        servicioTurnos.confirmarTurno();
        servicioNotificaciones.notificar();
    }
}

final class ServicioTurnos {
    void solicitarTurno() {
        System.out.println("Solicitud de turno gestionada");
    }

    void cancelarTurno() {
        System.out.println("Cancelación de turno gestionada");
    }

    void modificarTurno() {
        System.out.println("Modificación de turno gestionada");
    }

    void confirmarTurno() {
        System.out.println("Confirmación de turno gestionada");
    }
}

final class ServicioNotificaciones {
    void notificar() {
        System.out.println("Notificación gestionada");
    }
}
```

El método presenta una operación de alto nivel al cliente y delega los detalles a los servicios, evitando que `Paciente` o `Administrador` deban coordinarlos directamente.
