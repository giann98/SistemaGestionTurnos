# Encapsulamiento

## Aplicación en el sistema

En el diagrama de clases general, los atributos de `Turno` —fecha, hora, estado, matrícula del profesional y documento del paciente— aparecen privados. Esto protege los datos internos y deja la interacción a través de las operaciones públicas definidas por la clase.

## Relación con SOLID y patrones

- **SRP:** la documentación propone que `Turno` represente la información del turno y que las validaciones complejas puedan delegarse a otra clase, como se plantea en [srp.md](../srp.md).
- **Facade:** es otro ejemplo de ocultamiento de detalles del sistema, aunque no es el mecanismo que encapsula los atributos de `Turno`.

## Diagrama de clases del proyecto

La captura del diagrama general muestra los atributos privados de `Turno` con el signo `-` y sus operaciones públicas con `+`.

![Diagrama de clases general, sección Turno](../../diagramas/evidencias/diagrama-clases.png)

## Código Java

El ejemplo completo conserva como privados los datos que aparecen en la clase del diagrama. El estado se cambia mediante una operación del objeto:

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

    void cambiarEstado(String nuevoEstado) {
        if (nuevoEstado == null || nuevoEstado.trim().isEmpty()) {
            throw new IllegalArgumentException("El estado no puede estar vacío");
        }
        estado = nuevoEstado;
    }
}
```

La operación valida y modifica el estado desde la propia clase, en vez de permitir que otras clases asignen directamente sus atributos.
