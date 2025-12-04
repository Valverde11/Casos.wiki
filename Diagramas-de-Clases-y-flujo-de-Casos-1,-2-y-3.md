## Diagrama de Clases y Flujo Caso 1 

```mermaid
classDiagram
    %% Modelo (models.py)
    class Attack {
        +String name
        +int min_power
        +int max_power
        +String special
        +roll() int
        +execute(attacker: Player, defender: Player, log: Callable) void
    }

    class MartialArt {
        +String name
        +List~Attack~ attacks
        +String description
        +perform_hits(attacker: Player, defender: Player, hits: int, log: Callable) void
    }

    class Player {
        +String name
        +int life
        +List~MartialArt~ arts
        +List~String~ battle_log
        +assign_random_arts(pool: List~MartialArt~, k: int) void
        +is_alive() bool
        +add_log(text: String) void
    }

    %% GUI (gui.py) - Versión modificada con imágenes
    class AnimatedGUI {
        +Canvas canvas
        -String assets_dir
        -List~MartialArt~ pool
        -Player p1
        -Player p2
        -int current_turn
        -bool is_animating
        -Dict images_cache
        -ImageTk p1_photo
        -ImageTk p2_photo
        -int p1_sprite
        -int p2_sprite
        
        +__init__(root: tk.Tk) void
        +load_image(art_name: String, flip: bool) ImageTk
        +update_player_image(player_id: int, art_name: String) void
        +show_p1_attacks() void
        +show_p2_attacks() void
        +reassign(player: Player, player_id: int) void
        +request_attack(player_id: int) void
        +animate_attack(attacker, defender, art: MartialArt, hits: int, atk_sprite, def_sprite) void
        +show_hit_effects(attacker, defender, art: MartialArt, hits: int, atk_sprite, def_sprite) void
        +apply_hits_and_update(attacker, defender, art: MartialArt, hits: int) void
        +retreat(attacker, defender, atk_sprite, def_sprite) void
        +update_health_bars(animated: bool) void
        +update_turn_label() void
        +auto_turn() void
        +_log(text: String) void
        +save_log() void
    }

    %% Relaciones de composición
    MartialArt "1" *-- "1..*" Attack : contiene
    Player "1" *-- "0..*" MartialArt : tiene asignadas
    
    %% Relaciones de uso
    AnimatedGUI --> Player : gestiona
    AnimatedGUI --> MartialArt : muestra
    
    %% Dependencias de librerías externas
    Attack ..> random : usa
    Attack ..> Callable : usa como callback
    AnimatedGUI ..> tkinter : usa para GUI
    AnimatedGUI ..> PIL.Image : usa para imágenes
    AnimatedGUI ..> PIL.ImageTk : usa para imágenes en tkinter
    AnimatedGUI ..> PIL.ImageOps : usa para voltear imágenes
```

```mermaid
graph TD
    %% Flujo de datos principales
    subgraph "Inicialización"
        A[main.py ejecuta run] --> B[AnimatedGUI se instancia]
        B --> C[Carga pool de artes marciales]
        B --> D[Crea jugadores P1 y P2]
        B --> E[Asigna artes aleatorias]
        B --> F[Carga imágenes desde assets/]
        F --> G[Jugador 1: imágenes normales]
        F --> H[Jugador 2: imágenes volteadas]
    end
    
    subgraph "Ciclo de juego"
        I[Usuario selecciona arte marcial] --> J[Actualiza imagen del jugador]
        J --> K[Usuario hace ataque]
        K --> L{Valida turno}
        L -->|Válido| M[Inicia animación de ataque]
        L -->|No válido| N[Muestra advertencia]
        
        M --> O[Mueve sprite hacia adelante]
        O --> P[Muestra efectos de golpe]
        P --> Q[Aplica daño real]
        Q --> R[Actualiza barras de vida]
        R --> S[Mueve sprite de regreso]
        S --> T[Cambia turno]
        T --> U{¿Alguien murió?}
        U -->|Sí| V[Muestra fin del juego]
        U -->|No| W[Espera siguiente acción]
    end
    
    %% Relaciones con componentes
    B --> X[Canvas con sprites de imágenes]
    B --> Y[Health bars animadas]
    B --> Z[Panel de controles y bitácora]
    
    %% Estilos
    classDef init fill:#e1f5fe,stroke:#01579b
    classDef game fill:#f3e5f5,stroke:#4a148c
    classDef comp fill:#e8f5e8,stroke:#1b5e20
    
    class A,B,C,D,E,F,G,H init
    class I,J,K,L,M,N,O,P,Q,R,S,T,U,V,W game
    class X,Y,Z comp
```

## Diagrama de Clases y Flujo Caso 2
```mermaid
classDiagram
    %% Interfaz base del patrón Iterator
    class Iterator {
        <<abstract>>
        +has_next()* bool
        +next()* any
    }

    %% Iterador para arreglos/tuplas
    class ArrayIterator {
        -arr: tuple|list
        -index: int
        +__init__(arr: tuple|list) void
        +has_next() bool
        +next() any
    }

    %% Iterador para matrices (listas de listas)
    class MatrixIterator {
        -matrix: list[list]
        -row: int
        -col: int
        +__init__(matrix: list[list]) void
        +has_next() bool
        +next() any
    }

    %% Nodo de árbol binario
    class TreeNode {
        +value: any
        +left: TreeNode
        +right: TreeNode
        +__init__(value: any, left: TreeNode, right: TreeNode) void
    }

    %% Iterador para árbol binario (recorrido in-order)
    class BinaryTreeIterator {
        -stack: list[TreeNode]
        +__init__(root: TreeNode) void
        -_push_left(node: TreeNode) void
        +has_next() bool
        +next() any
    }

    %% Relaciones de herencia
    Iterator <|-- ArrayIterator
    Iterator <|-- MatrixIterator
    Iterator <|-- BinaryTreeIterator

    %% Relaciones de composición/uso
    BinaryTreeIterator --> TreeNode : itera sobre
    BinaryTreeIterator ..> list : usa como stack

    %% Notas de implementación
    note for ArrayIterator "Itera sobre tuplas o listas\nen orden secuencial"
    note for MatrixIterator "Itera sobre matrices\nen orden fila-columna"
    note for BinaryTreeIterator "Implementa recorrido in-order\nusando un stack explícito"
```


```mermaid
graph TD
    %% Flujo principal de ejecución
    subgraph "main.py - Ejecución principal"
        A[Importa clases de iterators] --> B[Test ArrayIterator]
        A --> C[Test MatrixIterator]
        A --> D[Test BinaryTreeIterator]
        
        B --> E[Array: 1, 2, 3, 4]
        C --> F[Matrix: [[1,2,3],[4,5],[6,7,8]]]
        D --> G[Árbol binario con valores]
        
        E --> H[Output: 1, 2, 3, 4]
        F --> I[Output: 1, 2, 3, 4, 5, 6, 7, 8]
        G --> J[Output: 2, 3, 4, 5, 8, 9]
    end
    
    subgraph "ArrayIterator - Flujo"
        K[Crea ArrayIterator] --> L[Inicializa índice en 0]
        L --> M{has_next?}
        M -->|Sí| N[next() devuelve elemento]
        N --> O[Incrementa índice]
        O --> M
        M -->|No| P[Fin iteración]
    end
    
    subgraph "MatrixIterator - Flujo"
        Q[Crea MatrixIterator] --> R[Inicializa fila=0, col=0]
        R --> S{has_next?}
        S -->|Sí| T[next() devuelve elemento]
        T --> U[Incrementa columna]
        U --> V{¿col == len(fila)?}
        V -->|Sí| W[Incrementa fila, col=0]
        V -->|No| X[Mantiene posición]
        W --> S
        X --> S
        S -->|No| Y[Fin iteración]
    end
    
    subgraph "BinaryTreeIterator - Flujo"
        Z[Crea BinaryTreeIterator] --> AA[_push_left desde raíz]
        AA --> BB{has_next? (¿stack vacío?)}
        BB -->|Sí| CC[next() pop del stack]
        CC --> DD[Visita nodo actual]
        DD --> EE{¿tiene hijo derecho?}
        EE -->|Sí| FF[_push_left desde hijo derecho]
        EE -->|No| GG[Continúa]
        FF --> BB
        GG --> BB
        BB -->|No| HH[Fin recorrido]
    end
    
    %% Estilos para diferentes componentes
    classDef main fill:#e3f2fd,stroke:#1565c0
    classDef array fill:#f3e5f5,stroke:#7b1fa2
    classDef matrix fill:#e8f5e8,stroke:#2e7d32
    classDef tree fill:#fff3e0,stroke:#ef6c00
    
    class A,B,C,D,E,F,G,H,I,J main
    class K,L,M,N,O,P array
    class Q,R,S,T,U,V,W,X,Y matrix
    class Z,AA,BB,CC,DD,EE,FF,GG,HH tree
```

## Diagrama de Clases y Flujo Caso 3

```mermaid
classDiagram
    %% Componente base del patrón Decorator
    class Sandwich {
        <<abstract>>
        +description()* String
        +price()* float
    }

    %% Componente concreto - Sándwich base
    class BaseSandwich {
        -protein: String
        -size_cm: int
        -_price: float
        +__init__(protein: str, size_cm: int) void
        +description() String
        +price() float
    }

    %% Decorador base
    class SandwichDecorator {
        <<abstract>>
        -sandwich: Sandwich
        -size_cm: int
        +__init__(sandwich: Sandwich) void
        +description() String
        +price() float
    }

    %% Decoradores concretos
    class Aguacate {
        +description() String
        +price() float
    }

    class DobleProteina {
        +description() String
        +price() float
    }

    class Hongos {
        +description() String
        +price() float
    }

    class Refresco {
        +description() String
        +price() float
    }

    class Sopa {
        +description() String
        +price() float
    }

    class Postre {
        +description() String
        +price() float
    }

    %% GUI - Interfaz de usuario
    class RestaurantGUI {
        -root: tk.Tk
        -order: list[tuple]
        -protein_var: tk.StringVar
        -size_var: tk.IntVar
        -ad_vars: dict[str, tk.IntVar]
        -text: tk.Text
        -total_var: tk.StringVar
        
        +__init__(root: tk.Tk) void
        +add_sandwich() void
        +update_text() void
        +show_order() void
        +clear_order() void
        +save_log() void
    }

    %% Relaciones de herencia
    Sandwich <|-- BaseSandwich
    Sandwich <|-- SandwichDecorator
    SandwichDecorator <|-- Aguacate
    SandwichDecorator <|-- DobleProteina
    SandwichDecorator <|-- Hongos
    SandwichDecorator <|-- Refresco
    SandwichDecorator <|-- Sopa
    SandwichDecorator <|-- Postre

    %% Relaciones de composición/agregación
    RestaurantGUI --> BaseSandwich : crea
    RestaurantGUI --> SandwichDecorator : aplica
    SandwichDecorator o-- Sandwich : envuelve

    %% Diccionario global de adicionales
    note for RestaurantGUI "ADICIONALES = {\n  'Aguacate': Aguacate,\n  'Doble Proteína': DobleProteina,\n  'Hongos': Hongos,\n  'Refresco': Refresco,\n  'Sopa': Sopa,\n  'Postre': Postre\n}"
```


```mermaid
graph TD
    %% Flujo principal de creación de sándwich
    subgraph "Creación del sándwich base"
        A[Selección de proteína] --> B[Selección de tamaño]
        B --> C[Creación de BaseSandwich]
        C --> D{Precio base según<br>proteína y tamaño}
    end
    
    subgraph "Aplicación de decoradores"
        D --> E[Inicia decoración]
        E --> F{¿Hay adicionales?}
        F -->|Sí| G[Toma primer adicional]
        F -->|No| H[Sándwich final]
        
        G --> I[Envuelve sándwich actual<br>con decorador]
        I --> J{¿Más adicionales?}
        J -->|Sí| G
        J -->|No| H
    end
    
    subgraph "Ejemplo de decoración"
        K[Base: Pavo 15cm] --> L[Aguacate]
        L --> M[DobleProteina]
        M --> N[Refresco]
        N --> O[Sándwich decorado final]
    end
    
    subgraph "Interfaz de usuario"
        P[Usuario selecciona<br>proteína y tamaño] --> Q[Usuario elige adicionales<br>con cantidades]
        Q --> R[Agregar Sándwich]
        R --> S[Decoración aplicada]
        S --> T[Actualiza orden]
        T --> U[Muestra en pantalla]
    end
    
    subgraph "Cálculo de precios"
        V[Base: $12.00] --> W[+ Aguacate: $1.50]
        W --> X[+ DobleProteina: $4.50]
        X --> Y[+ Refresco: $1.00]
        Y --> Z[Total: $19.00]
    end
    
    %% Estilos
    classDef base fill:#e1f5fe,stroke:#01579b
    classDef decor fill:#f3e5f5,stroke:#7b1fa2
    classDef ui fill:#e8f5e8,stroke:#1b5e20
    classDef price fill:#fff3e0,stroke:#ef6c00
    
    class A,B,C,D base
    class E,F,G,H,I,J,K,L,M,N,O decor
    class P,Q,R,S,T,U ui
    class V,W,X,Y,Z price
```
