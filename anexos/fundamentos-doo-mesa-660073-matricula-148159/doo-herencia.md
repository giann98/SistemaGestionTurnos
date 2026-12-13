# Herencia

## Aplicación en el sistema

En la captura del diagrama de clases general no aparece una relación de herencia. Sin embargo, [lsp.md](../lsp.md) sí propone `TurnoVirtual` como una posible subclase de `Turno`. Por eso, este ejemplo muestra esa extensión como una propuesta del diseño, no como una relación ya incorporada al diagrama original.

## Relación con SOLID y patrones

- **LSP:** una modalidad especializada debe poder usarse allí donde se espera un `Turno`, conservando el comportamiento esperado, por ejemplo, al confirmar el turno.
- La relación de generalización/especialización corresponde al concepto de herencia presentado en la unidad de diagramas de clases.

## UML de la extensión propuesta

```mermaid
classDiagram
    class Turno {
        -estado: String
        +confirmarTurno()
    }
    class TurnoVirtual {
    }
    Turno <|-- TurnoVirtual
```

La generalización `Turno` → `TurnoVirtual` es la propuesta descrita en [lsp.md](../lsp.md); no se añadió a la captura original. Esta última está disponible en [fundamentos-doo.md](fundamentos-doo.md).

## Código Java

El ejemplo completo combina la clase base y la extensión propuesta:

```java
class Turno {
    private String estado = "Pendiente";

    void confirmarTurno() {
        if (!"Pendiente".equals(estado)) {
            throw new IllegalStateException("El turno no está pendiente");
        }
        estado = "Confirmado";
    }

    String getEstado() {
        return estado;
    }
}

final class TurnoVirtual extends Turno {
}
```

`TurnoVirtual` hereda de `Turno` y puede usarse donde se espera un `Turno`. La operación `confirmarTurno` se hereda sin cambiar su comportamiento, en línea con el ejemplo de LSP documentado.
