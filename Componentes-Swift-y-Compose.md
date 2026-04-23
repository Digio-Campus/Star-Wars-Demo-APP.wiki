# Comparativa de componentes: SwiftUI (iOS) vs Jetpack Compose (Android)

Este documento compara los principales componentes y conceptos de los dos frameworks modernos de UI declarativa: **SwiftUI** para el ecosistema Apple y **Jetpack Compose** para Android. La información se ha estructurado a partir de los recursos de referencia [Explore SwiftUI](https://exploreswiftui.com) y [Composables](https://composables.com).

## 1. ¿Qué ofrecen estos sitios?

- **[Explore SwiftUI](https://exploreswiftui.com)**: Galería visual de componentes SwiftUI con código listo para copiar. Incluye novedades de WWDC25, iOS 26 y otros sistemas Apple. Ideal para aprender rápidamente con ejemplos visuales.
- **[Composables](https://composables.com)**: Buscador y directorio centralizado de componentes para Jetpack Compose, con soporte para Material 3, Material Design y bibliotecas oficiales. Útil para encontrar implementaciones concretas de forma eficiente.

## 2. Comparativa técnica de componentes

### 2.1 Layouts básicos

| Funcionalidad | SwiftUI | Jetpack Compose |
|---------------|---------|-----------------|
| Disposición vertical | `VStack` | `Column` |
| Disposición horizontal | `HStack` | `Row` |
| Capas superpuestas | `ZStack` | `Box` |
| Scroll | `ScrollView` | `ScrollableColumn` / `LazyColumn` |
| Listas eficientes | `LazyVStack`, `List` | `LazyColumn` |

### 2.2 Componentes comunes

| Funcionalidad | SwiftUI | Jetpack Compose |
|---------------|---------|-----------------|
| Botón | `Button` | `Button` |
| Texto estático | `Text` | `Text` |
| Imagen | `Image` | `Image` |
| Campo de texto | `TextField` | `TextField` |

### 2.3 Componentes avanzados y patrones

| Funcionalidad | SwiftUI | Jetpack Compose |
|---------------|---------|-----------------|
| Navegación | `NavigationStack`, `NavigationSplitView` | `NavHost`, `NavController` |
| Diálogos | `Alert`, `ConfirmationDialog` | `AlertDialog`, `BasicAlertDialog` |
| Progreso | `ProgressView` | `CircularProgressIndicator`, `LinearProgressIndicator` |
| Pestañas | `TabView` | `TabRow`, `NavigationBar` (con `HorizontalPager`) |
| Gestos | `.onTapGesture`, `.gesture` | `.clickable`, `.pointerInput` |

### 2.4 Modificadores (encadenables)

| Acción | SwiftUI | Jetpack Compose |
|--------|---------|-----------------|
| Relleno (padding) | `.padding()` | `.padding()` |
| Fondo | `.background()` | `.background()` |
| Tamaño / marco | `.frame()` | `.size()`, `.fillMaxSize()` |
| Bordes redondeados | `.clipShape()` | `.clip()` |

## 3. Diferencias arquitectónicas clave

| Concepto | SwiftUI | Jetpack Compose |
|----------|---------|-----------------|
| Definición de componente | `struct` que conforma `View` | Función anotada con `@Composable` |
| Manejo de estado local | `@State`, `@Binding` | `remember`, `mutableStateOf` |
| Flujo de datos | Bidireccional (`@Binding`) | Unidireccional (recomendado) |
| Integración con ciclo de vida | Propio sistema de estado | Se integra con `ViewModel` y `Lifecycle` de Android |

## 4. Cuándo usar cada recurso

- **Usa Explore SwiftUI si**:
  - Quieres ver ejemplos visuales de componentes iOS recientes.
  - Necesitas código rápido para watchOS, visionOS o macOS.
  - Te interesa lo último de WWDC.

- **Usa Composables si**:
  - Buscas un componente concreto de Material Design.
  - Desarrollas para Android, iOS, desktop o web con Compose Multiplatform.
  - Prefieres un buscador centralizado en lugar de una galería visual.

## 5. Conclusión

Ambos frameworks son muy similares en conceptos (layouts en columna/fila, modificadores, reactividad), pero difieren en la sintaxis y en la integración con sus respectivos ecosistemas. Tener a mano los dos sitios te permitirá acelerar el desarrollo multiplataforma si dominas ambos entornos.

---
