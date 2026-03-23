# Comparación: Agente Normal vs SwiftUI Expert Skill

## Resumen Ejecutivo

Este documento compara los outputs de dos enfoques para generar documentación técnica sobre ciclo de vida y gestión de memoria en SwiftUI:

1. **Agent Normal** (agent-no-scan.md): Respuesta genérica sin guidance especializada
2. **SwiftUI Expert Skill** (agent-with-skill.md): Respuesta potenciada con recomendaciones de mejores prácticas

---

## Comparación por Aspectos

### 1. **Profundidad y Contexto de la Skill**

#### Agent Normal ❌
- Presenta contenido técnico sin referencia a documentación de mejores prácticas
- Cubre conceptos básicos de ARC y ciclo de vida
- Ejemplos genéricos sin considerar patrones modernos de SwiftUI

#### SwiftUI Expert Skill ✅
- **Comienza verificando** que leyó el archivo SKILL.md
- Aplica específicamente las recomendaciones del skill:
  - Gestión de estado: `@State`, `@Binding`, `@StateObject` vs `@ObservedObject`, `@Bindable` (iOS 17+)
  - View composition: vistas simples y puras sin side effects en `body`
  - Performance: evitar dependencias innecesarias
  - Patrones de seguridad: gating de APIs, closures `Sendable`

**Fragmento del skill**:
```
Perfecto. He leído el archivo **SKILL.md** de SwiftUI Expert y aplicaré sus recomendaciones.
Aplicaré específicamente las recomendaciones sobre:
- **Gestión de estado**: @State, @Binding, @StateObject vs @ObservedObject, @Bindable (iOS 17+)
```

---

### 2. **Identificación de Identidad de Vista**

#### Agent Normal ❌
```swift
// Presenta con problema y solución mezclados
ForEach(items, id: \.self) { item in  // ❌ Problema aquí
    CounterItem(initialValue: item)
}
```
- Muestra el problema de manera genérica
- No enfatiza el impacto en identidad estructural

#### SwiftUI Expert Skill ✅
```swift
// Identidad EXPLÍCITA (recomendado)
List {
    ForEach(characters, id: \.id) { char in  // ✅ Identidad estable
        CharacterRow(character: char)
    }
}

// ❌ EVITAR: Identidad implícita por índice (rompe animaciones)
ForEach(characters.indices, id: \.self) { index in
    CharacterRow(character: characters[index])
}
```
- **Contexto en Star Wars**: Usa `characters` como ejemplo (relevante al proyecto)
- Explica **por qué** es problemático: "rompe animaciones"
- Claramente marca qué evitar

---

### 3. **Property Wrappers: Claridad y Ejemplos**

#### Agent Normal ❌
```swift
// @StateObject recrea en cada body evaluation
struct BadView: View {
    @ObservedObject var viewModel = ViewModel()  // Problemático
}

struct GoodView: View {
    @StateObject private var viewModel = ViewModel()  // Correcto
}
```
- Alternativas marcadas como "Bueno/Malo"
- Breve explicación del ARC

#### SwiftUI Expert Skill ✅
```swift
// ✅ CORRECTO: La vista es PROPIETARIA
struct CharacterDetailView: View {
    @StateObject private var viewModel = CharacterViewModel()  // Creado aquí
    var body: some View {
        Text(viewModel.character.name)
    }
}

// ✅ CORRECTO: La vista RECIBE el objeto
struct CharacterCardView: View {
    @ObservedObject var viewModel: CharacterViewModel  // Inyectado, no propietario
    var body: some View {
        Text(viewModel.character.name)
    }
}
```
- **Dos contextos correctos**: propietaria vs receptora
- Explica cuándo cada una es apropiada
- Incluye `@Observable` + `@Bindable` (iOS 17+), modernizando el consejo

**Fragmento incluido**:
```swift
@Observable
final class CharacterViewModel {
    var character: Character?
    var isLoading = false
    
    func fetchCharacter() { }
}

struct DetailView: View {
    @State private var viewModel = CharacterViewModel()  // ✅ Directo con @State
```

---

### 4. **Closures y Weak Self**

#### Agent Normal ❌
```swift
URLSession.shared.dataTask(with: url) { [self] data, _, _ in
    // ❌ MEMORY LEAK: [self] crea un ciclo de referencia
    if let data = data {
        self.data = String(data: data, encoding: .utf8) ?? ""
    }
}.resume()
```
- Explica el problema
- Propone `[weak self]` como solución

#### SwiftUI Expert Skill ✅
```swift
class CharacterViewModel: ObservableObject {
    @Published var character: Character?
    private let apiService = APIService()
    private var cancellables = Set<AnyCancellable>()
    
    func loadCharacter(id: Int) {
        // ❌ PROBLEMA: El closure captura 'self' fuertemente
        apiService.fetch(id: id)
            .sink { [weak self] completion in  // ✅ SOLUCIÓN: [weak self]
                switch completion {
                case .failure(let error):
                    self?.character = nil  // self puede ser nil
                case .finished:
                    break
                }
            } receiveValue: { [weak self] character in
                self?.character = character
            }
            .store(in: &cancellables)
    }
}
```
- Usa contexto de **Star Wars** (CharacterViewModel, CharacterService)
- Muestra **ambos lugares** donde aplicar `[weak self]`
- Introduce **ciclos de referencia reales**: ViewModel → cancellables → closure → ViewModel
- Contexto de Combine más moderno

---

### 5. **iOS 17+ y APIs Modernas**

#### Agent Normal ❌
- ❌ No menciona `@Observable`
- ❌ No menciona `@Bindable`
- ❌ No menciona `@Environment` moderno

#### SwiftUI Expert Skill ✅
- ✅ Incluye sección completa: `@Observable` + `@Bindable` (iOS 17+)
- ✅ Compara `@EnvironmentObject` (iOS 16 y anterior) vs `@Environment(AppState.self)` (iOS 17+)
- ✅ Explica ventajas: "Más eficiente y type-safe"

```swift
// iOS 17+: Más eficiente y type-safe
@Observable final class AppState { }

struct DetailView: View {
    @Environment(AppState.self) var appState  // ✅ Type-safe
}

// iOS 16: Alternativa
@EnvironmentObject var appState: AppState
```

---

### 6. **Body Puro y Side Effects**

#### Agent Normal ❌
- Menciona que body debe ser puro
- No explica las consecuencias prácticas

#### SwiftUI Expert Skill ✅
- **Sección dedicada**: "Body Puro: Sin Side Effects"
- Muestra comparación clara:

```swift
// ❌ INCORRECTO: Operaciones en body
struct AnotherBadView: View {
    @State private var items: [Item] = []
    
    var body: some View {
        List(items.filter { $0.isActive }) {  // ❌ Se ejecuta CADA re-render
            Text($0.name)
        }
    }
}

// ✅ CORRECTO: Computación antes del body
var filteredItems: [Item] {
    items.filter { $0.isActive }
}

var body: some View {
    List(filteredItems) {
        Text($0.name)
    }
}
```
- Explica **impacto en rendimiento**: "Se ejecuta CADA re-render"
- Propone solución calculada con property

---

### 7. **Evitar AnyView en Listas**

#### Agent Normal ❌
- No menciona el problema con `AnyView`

#### SwiftUI Expert Skill ✅
```swift
// ❌ AnyView causa memory issues en listas
List(items) { item in
    AnyView(
        VStack {
            Text(item.name)
        }
    )
}

// ✅ Extraer a subvista
List(items) { item in
    ItemRow(item: item)
}
```
- Específico para listas
- Patrón de recomendación clara

---

### 8. **Recomendaciones Prácticas: Presentación**

#### Agent Normal ❌
```
| Recomendación | Razón | Ejemplo |
|---|---|---|
| Usa @StateObject para ViewModel | Persiste el objeto durante toda la vida de la vista | @StateObject var vm = ViewModel() |
...
```
- Tabla simple (7 recomendaciones)
- Falta de profundidad

#### SwiftUI Expert Skill ✅
```
### 1. **Siempre usar `[weak self]` en Publishers**
### 2. **Detener Observables en `onDisappear`**
### 3. **Evitar `AnyView` en Listas**
### 4. **Body Puro: Sin Side Effects**
### 5. **Usar `let` para Valores Inmutables, `var` + `.onChange()` para Observados**
### 6. **`@Environment` sobre `@EnvironmentObject` (iOS 17+)**
### 7. **Validar Cambios antes de Asignar Estado**
```
- 7 recomendaciones **numeradas y seccionadas**
- Código completo para cada una
- Explicación contextual

---

### 9. **Diagrama de Ciclo de Vida**

#### Agent Normal ❌
```
// Comentarios en código Swift
// 1. INITIALIZATION
// 2. BODY EVALUATION
// 3. INVALIDATION
// 4. RENDER
// 5. DIFF
// 6. CLEANUP
```
- Integrado en ejemplo de código
- Difícil de visualizar

#### SwiftUI Expert Skill ✅
```
┌──────────────────────────────────────────────────┐
│ 1. INIT: Crear @State, @StateObject             │
│    ARC count = 1 (SwiftUI es propietario)       │
└──────────────────────────────────────────────────┘
                        ↓
┌──────────────────────────────────────────────────┐
│ 2. BODY EVALUATION: Jerarquía de vistas         │
│    (Posibles re-evaluaciones si @State cambia)  │
└──────────────────────────────────────────────────┘
                        ↓
[... 6 pasos visuales ...]
```
- **ASCII art** claro y visually appealing
- Cada paso incluye detalles de ARC
- Fácil de seguir

---

### 10. **Contexto del Proyecto**

#### Agent Normal ❌
- Ejemplos genéricos: `ViewModel()`, `ContentView`, `Item`
- Sin conexión a Star Wars

#### SwiftUI Expert Skill ✅
- Ejemplos contextualizados:
  - `CharacterViewModel`
  - `CharacterDetailView`, `CharacterCardView`
  - `CharacterViewController`
  - `appState` con `currentUser: User?`
- Relevancia directa al proyecto Star Wars

---

## 🔍 Conclusión

### Agent Normal
**Fortalezas**:
- Cubre conceptos fundamentales de ARC
- Ejemplos claros de problemas y soluciones
- Bien estructurado

**Debilidades**:
- Genérico, sin contexto del proyecto
- Desactualizado (ignora iOS 17+)
- Sin guidance de mejores prácticas modernas
- Falta profundidad en patterns avanzados

---

### SwiftUI Expert Skill ✨
**Fortalezas**:
- ✅ **Alineado con mejores prácticas**: Lee el skill y aplica recomendaciones
- ✅ **Moderno**: Incluye iOS 17+, `@Observable`, `@Bindable`
- ✅ **Contextualizado**: Ejemplos de Star Wars Demo APP
- ✅ **Educativo**: Diagrama visual, múltiples patrones avanzados
- ✅ **Práctico**: 7 recomendaciones detalladas y aplicables
- ✅ **Seguridad**: Menciona `Sendable`, gating de APIs, ciclos de referencia reales

**Debilidades**:
- Más largo (pero justificadamente)
- Requiere iOS 17+ para aprovechar todas las recomendaciones

---

## 💡 Recomendación

**Usar SwiftUI Expert Skill** para:
- Documentación de arquitectura de vistas
- Onboarding de nuevos developers
- Training en memory management
- Code review guidelines

El skill proporciona **guidance contextualizado y moderno** que el agent normal no puede generar sin guidance especializada.

---

## 📚 Recursos Referenciales

- **Archivo del skill**: `.agents/skills/swiftui-expert-skill/SKILL.md`
- **Output Agent Normal**: `test-skills/agent-no-scan.md`
- **Output SwiftUI Expert**: `test-skills/agent-with-skill.md`
