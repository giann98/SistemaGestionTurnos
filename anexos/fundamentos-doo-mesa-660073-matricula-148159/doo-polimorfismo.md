# Polimorfismo

## Aplicación en el sistema

El polimorfismo permite enviar el mismo mensaje a distintos objetos y que cada uno responda según su implementación. En el diagrama Observer, `ServicioNotificaciones` guarda objetos del tipo `Notificador` y llama a `actualizar(Turno)`. `NotificadorMail` y `NotificadorSMS` implementan esa operación de manera distinta.

## Relación con SOLID y patrones

- **OCP:** se pueden agregar nuevos tipos de `Notificador` sin modificar la operación que recorre la colección y notifica a todos.
- **Observer:** `Turno` informa el cambio a `ServicioNotificaciones`, que distribuye el aviso a los notificadores registrados.

## Diagrama de clases del anexo Observer

La imagen siguiente muestra la relación entre `Turno`, `ServicioNotificaciones`, la interfaz `Notificador` y sus implementaciones concretas.

![Diagrama de clases del patrón Observer](../../diagramas/evidencias/observer.png)

La misma captura también está incluida en [PatronDeDisenoDeComportamiento.md](../PatronDeDisenoDeComportamiento.md).

## Código Java

El ejemplo Java completo sigue los nombres del diagrama. `ServicioNotificaciones` recorre la lista de la interfaz común:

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
```

Cada notificador implementa `actualizar` acorde a su canal. `ServicioNotificaciones` depende del tipo común `Notificador`, no de una clase concreta.
