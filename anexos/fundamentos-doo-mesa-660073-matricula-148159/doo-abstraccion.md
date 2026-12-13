# Abstracción

La abstracción consiste en destacar las operaciones relevantes para quien utiliza un objeto y dejar en segundo plano los detalles de su realización. Permite interactuar con el sistema mediante responsabilidades comprensibles sin conocer toda su organización interna.

El patrón **Facade**, documentado en el [anexo correspondiente](../PatronDeDisenoEstructural.md), ofrece una entrada simplificada a varios servicios. Se relaciona con **SRP** al distinguir la coordinación de la fachada de las responsabilidades de los servicios; el diagrama por sí solo no demuestra que todas las clases cumplan por completo ese principio.

## Ejemplo en el proyecto

[![Fragmento del diagrama de clases del patrón Facade](../../diagramas/evidencias/facade-solicitud.png)](../../diagramas/evidencias/facade-solicitud.png)

Para el caso de uso **Solicitar Turno**, se seleccionaron `Paciente`, `GestorTurnosFacade`, `ServicioTurnos` y `ServicioNotificaciones`. El paciente utiliza la operación de gestión que ofrece la fachada sin tener que coordinar directamente los dos servicios. La fachada delega la gestión del turno y la notificación a cada servicio. Así oculta al cliente qué colaboradores intervienen y en qué orden se coordinan; la validación y la persistencia forman parte del subsistema descrito en la documentación, pero no se detallan en este fragmento.

El fragmento está extraído del diagrama Facade y oculta `Administrador` y la nota explicativa para concentrarse en la solicitud del paciente. La imagen se puede abrir haciendo clic sobre ella.

## Ejemplo de Código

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

En un flujo ilustrativo de **Solicitar Turno**:

1. El paciente invoca `gestionarSolicitudTurno()` en la fachada.
2. La fachada delega la solicitud a `ServicioTurnos`.
3. La fachada llama a `ServicioNotificaciones` para gestionar el aviso.
4. Según el caso de uso, el resultado esperado del sistema completo es un turno registrado y notificado.

La abstracción está en la operación de alto nivel que ve el cliente: no necesita conocer la secuencia ni invocar los servicios por separado. El código solo imprime mensajes para ilustrar la coordinación; **no valida disponibilidad, registra turnos ni envía notificaciones reales**, por lo que no demuestra por sí solo el resultado esperado del sistema completo.
