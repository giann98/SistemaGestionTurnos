# Polimorfismo

El polimorfismo permite enviar una misma operación a objetos de distintos tipos que cumplen un contrato común; cada objeto responde según su implementación. Así, quien envía el mensaje no necesita elegir mediante condiciones el comportamiento de cada clase concreta.

En **Observer**, los observadores reciben avisos de cambios sin que el sujeto necesite conocer su clase concreta. Esto favorece **OCP**: se puede agregar otro notificador que respete el contrato sin modificar el recorrido de notificaciones. El [anexo Observer](../PatronDeDisenoDeComportamiento.md) llama `ObservadorNotificacion` a la interfaz en el texto; en el diagrama su nombre es `Notificador`, que es el usado aquí.

## Ejemplo en el proyecto

[![Fragmento del diagrama de clases del patrón Observer](../../diagramas/evidencias/observer-notificadores.png)](../../diagramas/evidencias/observer-notificadores.png)

Se seleccionan `ServicioNotificaciones`, `Notificador`, `NotificadorMail` y `NotificadorSMS` por el requisito de avisar a pacientes y profesionales cuando cambia el estado de un turno. El recorte muestra las clases que intervienen en el envío polimórfico; `Turno` aparece como parámetro de las operaciones, aunque su clase no se muestra en este fragmento. En el diseño Observer, `Turno` comunica el cambio al servicio; este mantiene una colección de `Notificador` y envía a todos `actualizar(Turno)`. Las líneas discontinuas con triángulo indican que los dos notificadores concretos implementan la interfaz: ante el mismo mensaje cada uno representa un canal distinto. La imagen se puede abrir haciendo clic sobre ella.

## Ejemplo de Código

El ejemplo Java es ilustrativo y sigue los nombres del diagrama; las salidas por consola representan los canales, no envían mensajes reales:

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

interface Notificador {
    void actualizar(Turno turno);
}

final class NotificadorMail implements Notificador {
    @Override
    public void actualizar(Turno turno) {
        System.out.println("Notificación por mail. Estado: " + turno.getEstado());
    }
}

final class NotificadorSMS implements Notificador {
    @Override
    public void actualizar(Turno turno) {
        System.out.println("Notificación por SMS. Estado: " + turno.getEstado());
    }
}

final class ServicioNotificaciones {
    private final List<Notificador> notificadores = new ArrayList<>();

    void agregar(Notificador notificador) {
        if (notificador == null) {
            throw new IllegalArgumentException("El notificador no puede ser nulo");
        }
        notificadores.add(notificador);
    }

    void eliminar(Notificador notificador) {
        notificadores.remove(notificador);
    }

    void notificarTodos(Turno turno) {
        for (Notificador notificador : notificadores) {
            notificador.actualizar(turno);
        }
    }
}

final class Turno {
    private String estado;
    private final ServicioNotificaciones servicioNotificaciones;

    Turno(ServicioNotificaciones servicioNotificaciones) {
        this.servicioNotificaciones = Objects.requireNonNull(servicioNotificaciones);
        this.estado = "Pendiente";
    }

    String getEstado() {
        return estado;
    }

    void cambiarEstado(String nuevoEstado) {
        if (nuevoEstado == null || nuevoEstado.trim().isEmpty()) {
            throw new IllegalArgumentException("El estado no puede estar vacío");
        }
        estado = nuevoEstado;
        notificarObservadores();
    }

    void agregarObservador(Notificador observador) {
        servicioNotificaciones.agregar(observador);
    }

    void notificarObservadores() {
        servicioNotificaciones.notificarTodos(this);
    }
}

class Ejemplo {
    public static void main(String[] args) {
        ServicioNotificaciones servicio = new ServicioNotificaciones();
        Turno turno = new Turno(servicio);
        turno.agregarObservador(new NotificadorMail());
        turno.agregarObservador(new NotificadorSMS());

        turno.cambiarEstado("Confirmado");
    }
}
```

En este escenario la colección contiene un `NotificadorMail` y un `NotificadorSMS`. Al cambiar el estado a `Confirmado`, `Turno` pide al servicio notificar a todos. Para cada elemento el servicio invoca el mismo mensaje `actualizar(turno)`: el objeto de mail muestra «Notificación por mail. Estado: Confirmado» y el de SMS muestra «Notificación por SMS. Estado: Confirmado».

El ejemplo ilustra cómo se elegirían canales para cumplir el requisito de avisar a pacientes y profesionales; no modela destinatarios ni entrega real de mensajes. Un nuevo canal que implemente `Notificador` podría registrarse en la misma colección sin modificar `notificarTodos`.
