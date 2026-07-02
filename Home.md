Welcome to the SurugaSeikiHex wiki!

```
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25
}
```

```mermaid
flowchart TD

    A([Inicio])

    A --> B[Inicializar variables y parámetros]
    B --> C[Crear objetos<br/>System, Alignment, Axis, PowerMeter]
    C --> D[Conectar con Suruga]
    D --> E[Definir posiciones de las guías]

    E --> F{¿USE_SAVED_ORIGIN<br/>y existe origin.txt?}

    F -- Sí --> G[Cargar origen]
    F -- No --> H[Leer posición actual]

    H --> I{¿SAVE_ORIGIN?}

    I -- Sí --> J[Guardar origin.txt]
    I -- No --> K

    J --> K
    G --> K

    K[Mostrar coordenadas del origen]
      --> L[Crear carpeta data y archivo TXT]
      --> M[Escribir encabezado]

    M --> N{¿Quedan repeticiones?}

    N -- No --> Z([Fin])

    N -- Sí --> O[Crear fila con fecha]

    O --> P{¿Quedan guías de onda?}

    P -- No --> Q[Guardar fila en TXT]
    Q --> R[Regresar a WG0]
    R --> N

    P -- Sí --> S[Calcular posición absoluta]
    S --> T[Mover ejes X1 y X2]
    T --> U[Esperar 1 s]

    U --> V[Configurar Flat izquierda]
    V --> W[Ejecutar alineamiento]
    W --> X[Esperar finalización]

    X --> Y[Esperar 1 s]

    Y --> AA[Configurar Flat derecha]
    AA --> AB[Ejecutar alineamiento]
    AB --> AC[Esperar finalización]

    AC --> AD[Esperar 1 s]

    AD --> AE[Medir potencia]
    AE --> AF[Agregar potencia a la fila]

    AF --> P
```