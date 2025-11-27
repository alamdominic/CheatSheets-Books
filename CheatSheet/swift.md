# 🚀 SWIFT CHEAT SHEET

> **Guía rápida y completa de Swift en español** — Todo lo esencial para desarrollar apps iOS, macOS y más

---

## 📝 VARIABLES Y CONSTANTES

```swift
// Constantes (valor no cambia)
let nombre = "Juan"
let edad = 25

// Variables (valor puede cambiar)
var ciudad = "Madrid"
var puntos = 0

// Declaración explícita de tipo
let precio: Double = 19.99
var activo: Bool = true

// Múltiples declaraciones
let x = 0, y = 1, z = 2
var a = "A", b = "B"
```

---

## 🔢 TIPOS DE DATOS BÁSICOS

```swift
// Enteros
let entero: Int = 42
let enteroPositivo: UInt = 100

// Decimales
let decimal: Double = 3.14159
let flotante: Float = 2.5

// Booleanos
let verdadero: Bool = true
let falso: Bool = false

// Cadenas
let texto: String = "Hola Swift"
let multilinea = """
    Primera línea
    Segunda línea
    Tercera línea
    """

// Caracteres
let letra: Character = "A"

// Conversión de tipos
let numeroTexto = "123"
let numero = Int(numeroTexto) // Optional Int
let pi = String(3.14159)
```

---

## 📊 COLECCIONES

### **Arrays** — Listas ordenadas

```swift
// Crear arrays
var numeros = [1, 2, 3, 4, 5]
var frutas: [String] = ["Manzana", "Pera", "Uva"]
var vacio: [Int] = []
var vacio2 = [String]()

// Operaciones
frutas.append("Naranja")           // Agregar al final
frutas.insert("Fresa", at: 0)      // Insertar en posición
frutas.remove(at: 1)                // Eliminar por índice
frutas.removeLast()                 // Eliminar último
let primera = frutas[0]             // Acceder por índice
let cantidad = frutas.count         // Número de elementos
let estaVacio = frutas.isEmpty      // Verificar si está vacío

// Iterar
for fruta in frutas {
    print(fruta)
}

for (index, fruta) in frutas.enumerated() {
    print("\(index): \(fruta)")
}
```

### **Sets** — Colecciones sin orden ni duplicados

```swift
// Crear sets
var colores: Set<String> = ["Rojo", "Verde", "Azul"]
var numeros: Set = [1, 2, 3, 4, 5]

// Operaciones
colores.insert("Amarillo")
colores.remove("Verde")
let contiene = colores.contains("Rojo")  // true

// Operaciones de conjuntos
let a: Set = [1, 2, 3, 4]
let b: Set = [3, 4, 5, 6]

let union = a.union(b)              // [1, 2, 3, 4, 5, 6]
let interseccion = a.intersection(b) // [3, 4]
let diferencia = a.subtracting(b)   // [1, 2]
```

### **Dictionaries** — Pares clave-valor

```swift
// Crear diccionarios
var edades = ["Ana": 25, "Luis": 30, "María": 28]
var paises: [String: String] = ["ES": "España", "MX": "México"]
var vacio: [String: Int] = [:]

// Operaciones
edades["Pedro"] = 35                // Agregar/actualizar
edades.updateValue(26, forKey: "Ana") // Actualizar
edades.removeValue(forKey: "Luis")   // Eliminar
let edad = edades["Ana"]             // Optional Int

// Iterar
for (nombre, edad) in edades {
    print("\(nombre) tiene \(edad) años")
}

for nombre in edades.keys {
    print(nombre)
}
```

---

## 🔀 OPERADORES

```swift
// Aritméticos
let suma = 5 + 3        // 8
let resta = 5 - 3       // 2
let multiplicacion = 5 * 3  // 15
let division = 5 / 3    // 1 (división entera)
let modulo = 5 % 3      // 2 (resto)

// Asignación compuesta
var x = 10
x += 5  // x = x + 5
x -= 3  // x = x - 3
x *= 2  // x = x * 2
x /= 4  // x = x / 4

// Comparación
5 == 5  // true (igual)
5 != 3  // true (diferente)
5 > 3   // true (mayor)
5 < 3   // false (menor)
5 >= 5  // true (mayor o igual)
5 <= 3  // false (menor o igual)

// Lógicos
true && false  // false (AND)
true || false  // true (OR)
!true          // false (NOT)

// Rango
1...5   // 1, 2, 3, 4, 5 (rango cerrado)
1..<5   // 1, 2, 3, 4 (rango medio abierto)

// Nil coalescing
let nombre: String? = nil
let nombreFinal = nombre ?? "Anónimo"  // "Anónimo"
```

---

## 🎯 CONTROL DE FLUJO

### **Condicionales**

```swift
// if-else
let edad = 18
if edad >= 18 {
    print("Mayor de edad")
} else if edad >= 13 {
    print("Adolescente")
} else {
    print("Menor de edad")
}

// Operador ternario
let mensaje = edad >= 18 ? "Adulto" : "Menor"

// Guard (salida temprana)
func verificarEdad(edad: Int) {
    guard edad >= 18 else {
        print("Acceso denegado")
        return
    }
    print("Acceso permitido")
}

// Switch
let dia = "Lunes"
switch dia {
case "Lunes":
    print("Inicio de semana")
case "Viernes":
    print("Fin de semana laboral")
case "Sábado", "Domingo":
    print("Fin de semana")
default:
    print("Día laboral")
}

// Switch con rangos
let puntuacion = 85
switch puntuacion {
case 90...100:
    print("Excelente")
case 70..<90:
    print("Bueno")
case 50..<70:
    print("Aprobado")
default:
    print("Reprobado")
}
```

### **Bucles**

```swift
// For-in
for i in 1...5 {
    print(i)
}

for i in stride(from: 0, to: 10, by: 2) {
    print(i)  // 0, 2, 4, 6, 8
}

// For con array
let nombres = ["Ana", "Luis", "María"]
for nombre in nombres {
    print(nombre)
}

// While
var contador = 0
while contador < 5 {
    print(contador)
    contador += 1
}

// Repeat-while (do-while)
var numero = 0
repeat {
    print(numero)
    numero += 1
} while numero < 5

// Control de bucles
for i in 1...10 {
    if i == 3 {
        continue  // Salta a la siguiente iteración
    }
    if i == 8 {
        break     // Sale del bucle
    }
    print(i)
}
```

---

## 🔧 FUNCIONES

```swift
// Función básica
func saludar() {
    print("¡Hola!")
}
saludar()

// Con parámetros
func saludar(nombre: String) {
    print("¡Hola, \(nombre)!")
}
saludar(nombre: "Ana")

// Con valor de retorno
func sumar(a: Int, b: Int) -> Int {
    return a + b
}
let resultado = sumar(a: 5, b: 3)

// Return implícito (funciones de una línea)
func multiplicar(a: Int, b: Int) -> Int {
    a * b
}

// Múltiples valores de retorno (tuplas)
func obtenerNombreCompleto() -> (nombre: String, apellido: String) {
    return ("Juan", "Pérez")
}
let persona = obtenerNombreCompleto()
print(persona.nombre)

// Parámetros con nombres externos e internos
func saludar(a nombre: String, de ciudad: String) {
    print("Hola \(nombre) de \(ciudad)")
}
saludar(a: "Ana", de: "Madrid")

// Parámetros por defecto
func saludar(nombre: String = "Invitado") {
    print("Hola, \(nombre)")
}
saludar()  // "Hola, Invitado"

// Parámetros variádicos
func sumarTodos(_ numeros: Int...) -> Int {
    numeros.reduce(0, +)
}
let total = sumarTodos(1, 2, 3, 4, 5)

// Parámetros inout (por referencia)
func duplicar(_ numero: inout Int) {
    numero *= 2
}
var valor = 5
duplicar(&valor)  // valor = 10
```

---

## 📦 OPTIONALS

```swift
// Declarar optional
var nombre: String? = "Ana"
var edad: Int? = nil

// Unwrapping seguro con if-let
if let nombreSeguro = nombre {
    print("Hola, \(nombreSeguro)")
} else {
    print("Nombre no disponible")
}

// Guard-let (salida temprana)
func procesarNombre(_ nombre: String?) {
    guard let nombreSeguro = nombre else {
        print("Nombre inválido")
        return
    }
    print("Procesando: \(nombreSeguro)")
}

// Unwrapping múltiple
if let nombre = nombre, let edad = edad {
    print("\(nombre) tiene \(edad) años")
}

// Nil coalescing
let nombreFinal = nombre ?? "Desconocido"

// Optional chaining
struct Persona {
    var direccion: Direccion?
}
struct Direccion {
    var calle: String
}

let persona = Persona()
let calle = persona.direccion?.calle  // nil

// Force unwrapping (⚠️ Usar con cuidado)
let nombre2: String? = "Ana"
print(nombre2!)  // Solo si estás seguro que no es nil

// Implicitly unwrapped optional
var nombre3: String! = "Ana"
print(nombre3)  // No necesita unwrapping
```

---

## 🎨 CLOSURES

```swift
// Sintaxis básica
let saludar = { () -> Void in
    print("Hola")
}
saludar()

// Con parámetros y retorno
let sumar = { (a: Int, b: Int) -> Int in
    return a + b
}
let resultado = sumar(5, 3)

// Closure como parámetro
func ejecutar(operacion: () -> Void) {
    operacion()
}
ejecutar {
    print("Ejecutando...")
}

// Map, filter, reduce
let numeros = [1, 2, 3, 4, 5]

let dobles = numeros.map { $0 * 2 }
// [2, 4, 6, 8, 10]

let pares = numeros.filter { $0 % 2 == 0 }
// [2, 4]

let suma = numeros.reduce(0) { $0 + $1 }
// 15

// Sintaxis abreviada
let cuadrados = numeros.map { $0 * $0 }

// Trailing closure
numeros.forEach { numero in
    print(numero)
}

// Captura de valores
func crearIncrementador(incremento: Int) -> () -> Int {
    var total = 0
    let incrementar = {
        total += incremento
        return total
    }
    return incrementar
}
let incrementar = crearIncrementador(incremento: 5)
print(incrementar())  // 5
print(incrementar())  // 10
```

---

## 🏗️ ESTRUCTURAS Y CLASES

### **Structs** (tipos por valor)

```swift
struct Persona {
    // Propiedades
    var nombre: String
    var edad: Int

    // Propiedad computada
    var esAdulto: Bool {
        return edad >= 18
    }

    // Método
    func presentarse() {
        print("Hola, soy \(nombre)")
    }

    // Método mutating (modifica struct)
    mutating func cumplirAnios() {
        edad += 1
    }

    // Inicializador personalizado
    init(nombre: String, edad: Int) {
        self.nombre = nombre
        self.edad = edad
    }
}

// Uso
var persona = Persona(nombre: "Ana", edad: 25)
persona.presentarse()
persona.cumplirAnios()
```

### **Classes** (tipos por referencia)

```swift
class Vehiculo {
    var marca: String
    var modelo: String

    // Inicializador
    init(marca: String, modelo: String) {
        self.marca = marca
        self.modelo = modelo
    }

    // Desinicializador
    deinit {
        print("Vehiculo destruido")
    }

    // Método
    func describir() {
        print("\(marca) \(modelo)")
    }
}

// Herencia
class Coche: Vehiculo {
    var numeroPuertas: Int

    init(marca: String, modelo: String, puertas: Int) {
        self.numeroPuertas = puertas
        super.init(marca: marca, modelo: modelo)
    }

    // Override
    override func describir() {
        super.describir()
        print("con \(numeroPuertas) puertas")
    }
}

// Uso
let coche = Coche(marca: "Tesla", modelo: "Model 3", puertas: 4)
coche.describir()
```

### **Diferencias clave:**

```swift
// Struct (valor)
var persona1 = Persona(nombre: "Ana", edad: 25)
var persona2 = persona1
persona2.edad = 30
print(persona1.edad)  // 25 (copia independiente)

// Class (referencia)
var vehiculo1 = Vehiculo(marca: "Toyota", modelo: "Corolla")
var vehiculo2 = vehiculo1
vehiculo2.marca = "Honda"
print(vehiculo1.marca)  // "Honda" (misma referencia)
```

---

## 🎭 PROPIEDADES

```swift
struct Rectangulo {
    // Propiedades almacenadas
    var ancho: Double
    var alto: Double

    // Propiedad computada (calculada)
    var area: Double {
        return ancho * alto
    }

    // Propiedad con getter y setter
    var perimetro: Double {
        get {
            return 2 * (ancho + alto)
        }
        set {
            let lado = newValue / 4
            ancho = lado
            alto = lado
        }
    }

    // Property observers
    var color: String = "Blanco" {
        willSet {
            print("Cambiando color a \(newValue)")
        }
        didSet {
            print("Color anterior: \(oldValue)")
        }
    }

    // Propiedad estática
    static var numeroRectangulos = 0

    // Lazy property (se inicializa cuando se usa)
    lazy var descripcion: String = {
        return "Rectángulo de \(ancho)x\(alto)"
    }()
}
```

---

## 🎯 ENUMERACIONES

```swift
// Enum básico
enum Direccion {
    case norte
    case sur
    case este
    case oeste
}

var rumbo = Direccion.norte
rumbo = .sur  // Sintaxis abreviada

// Enum con valores asociados
enum CodigoBarras {
    case upc(Int, Int, Int, Int)
    case qrCode(String)
}

var producto = CodigoBarras.upc(8, 85909, 51226, 3)
producto = .qrCode("ABCDEFGH")

// Enum con raw values
enum Planeta: Int {
    case mercurio = 1
    case venus
    case tierra
    case marte
}

let tierra = Planeta.tierra
print(tierra.rawValue)  // 3

// Enum con métodos
enum Operacion {
    case suma
    case resta
    case multiplicacion
    case division

    func calcular(a: Double, b: Double) -> Double {
        switch self {
        case .suma:
            return a + b
        case .resta:
            return a - b
        case .multiplicacion:
            return a * b
        case .division:
            return a / b
        }
    }
}

let resultado = Operacion.suma.calcular(a: 5, b: 3)
```

---

## 🔌 PROTOCOLOS

```swift
// Definir protocolo
protocol Volador {
    var velocidadMaxima: Double { get }
    func volar()
}

// Protocolo con propiedades mutables
protocol Identificable {
    var id: String { get set }
}

// Implementar protocolo
struct Avion: Volador {
    var velocidadMaxima: Double

    func volar() {
        print("El avión vuela a \(velocidadMaxima) km/h")
    }
}

// Herencia de protocolos
protocol Animal {
    func hacerSonido()
}

protocol Mascota: Animal {
    var nombre: String { get }
}

// Extensiones con protocolos
extension Volador {
    func despegar() {
        print("Despegando...")
    }
}

// Protocol como tipo
func hacerVolar(_ objeto: Volador) {
    objeto.volar()
}
```

---

## 🔄 EXTENSIONES

```swift
// Extender tipos existentes
extension String {
    func repetir(_ veces: Int) -> String {
        return String(repeating: self, count: veces)
    }

    var longitud: Int {
        return self.count
    }
}

let texto = "Hola"
print(texto.repetir(3))  // "HolaHolaHola"
print(texto.longitud)     // 4

// Extender con inicializadores
extension Double {
    init(celsius: Double) {
        self = celsius * 9/5 + 32
    }
}

let temperatura = Double(celsius: 25)

// Extender protocolos
extension Collection {
    func imprimirTodos() {
        for elemento in self {
            print(elemento)
        }
    }
}

[1, 2, 3].imprimirTodos()
```

---

## ⚠️ MANEJO DE ERRORES

```swift
// Definir errores
enum ErrorDivision: Error {
    case divisionPorCero
    case numeroNegativo
}

// Función que lanza errores
func dividir(_ a: Int, _ b: Int) throws -> Int {
    guard b != 0 else {
        throw ErrorDivision.divisionPorCero
    }
    guard a >= 0 && b >= 0 else {
        throw ErrorDivision.numeroNegativo
    }
    return a / b
}

// Do-catch
do {
    let resultado = try dividir(10, 2)
    print(resultado)
} catch ErrorDivision.divisionPorCero {
    print("Error: No se puede dividir por cero")
} catch ErrorDivision.numeroNegativo {
    print("Error: Números negativos no permitidos")
} catch {
    print("Error desconocido: \(error)")
}

// Try? (retorna optional)
let resultado = try? dividir(10, 2)  // Optional<Int>

// Try! (force unwrap, crashea si falla)
let resultado2 = try! dividir(10, 2)

// Defer (se ejecuta al salir del scope)
func procesarArchivo() {
    print("Abriendo archivo")
    defer {
        print("Cerrando archivo")
    }
    print("Procesando...")
}
```

---

## 🔗 GENERICS

```swift
// Función genérica
func intercambiar<T>(_ a: inout T, _ b: inout T) {
    let temp = a
    a = b
    b = temp
}

var x = 5, y = 10
intercambiar(&x, &y)

// Tipo genérico
struct Pila<Element> {
    private var elementos: [Element] = []

    mutating func push(_ elemento: Element) {
        elementos.append(elemento)
    }

    mutating func pop() -> Element? {
        return elementos.popLast()
    }

    func peek() -> Element? {
        return elementos.last
    }
}

var pilaEnteros = Pila<Int>()
pilaEnteros.push(1)
pilaEnteros.push(2)

// Restricciones de tipo
func encontrarIndice<T: Equatable>(de valor: T, en array: [T]) -> Int? {
    for (indice, elemento) in array.enumerated() {
        if elemento == valor {
            return indice
        }
    }
    return nil
}
```

---

## 🎪 ASYNC/AWAIT (Concurrencia)

```swift
// Función asíncrona
func descargarDatos() async -> Data {
    // Simular descarga
    return Data()
}

// Llamar función async
Task {
    let datos = await descargarDatos()
    print("Datos descargados")
}

// Múltiples operaciones async
func procesarTodo() async {
    async let datos1 = descargarDatos()
    async let datos2 = descargarDatos()

    let resultados = await [datos1, datos2]
}

// Async throws
func descargarArchivo(url: String) async throws -> Data {
    // Código de descarga
    throw URLError(.badURL)
}

Task {
    do {
        let datos = try await descargarArchivo(url: "...")
    } catch {
        print("Error: \(error)")
    }
}

// Actor (thread-safe)
actor BancoCuenta {
    private var balance: Double = 0

    func depositar(_ cantidad: Double) {
        balance += cantidad
    }

    func retirar(_ cantidad: Double) -> Bool {
        if balance >= cantidad {
            balance -= cantidad
            return true
        }
        return false
    }

    func obtenerBalance() -> Double {
        return balance
    }
}
```

---

## 📱 SWIFTUI BÁSICO

```swift
import SwiftUI

// Vista simple
struct ContentView: View {
    var body: some View {
        Text("¡Hola, Swift!")
            .font(.largeTitle)
            .foregroundColor(.blue)
    }
}

// Vista con estado
struct Contador: View {
    @State private var cuenta = 0

    var body: some View {
        VStack {
            Text("Cuenta: \(cuenta)")
                .font(.title)

            Button("Incrementar") {
                cuenta += 1
            }
            .buttonStyle(.borderedProminent)
        }
    }
}

// Lista
struct ListaView: View {
    let nombres = ["Ana", "Luis", "María", "Pedro"]

    var body: some View {
        List(nombres, id: \.self) { nombre in
            Text(nombre)
        }
    }
}

// Navegación
struct NavegacionView: View {
    var body: some View {
        NavigationView {
            VStack {
                NavigationLink("Ir a Detalle") {
                    Text("Vista de Detalle")
                }
            }
            .navigationTitle("Inicio")
        }
    }
}
```

---

## 💡 CONSEJOS Y MEJORES PRÁCTICAS

### ✅ **Nomenclatura**

```swift
// camelCase para variables, funciones, propiedades
let miVariable = 10
func calcularTotal() {}

// PascalCase para tipos (clases, structs, enums, protocolos)
struct MiEstructura {}
class MiClase {}
enum MiEnum {}
protocol MiProtocolo {}

// MAYÚSCULAS para constantes estáticas
static let PI = 3.14159
```

### ✅ **Preferir structs sobre clases**

```swift
// Usa struct por defecto (más rápido, thread-safe)
struct Punto {
    var x: Double
    var y: Double
}

// Usa class solo cuando necesites:
// - Herencia
// - Referencias compartidas
// - Deinicialización
```

### ✅ **Usar guard para validación temprana**

```swift
func procesar(usuario: String?) {
    guard let usuario = usuario else {
        return
    }
    // Código con usuario seguro
}
```

### ✅ **Evitar force unwrapping**

```swift
// ❌ Malo
let valor = opcional!

// ✅ Bueno
if let valor = opcional {
    // Usar valor
}

// ✅ O usar nil coalescing
let valor = opcional ?? valorPorDefecto
```

---

## 🚀 CARACTERÍSTICAS MODERNAS

```swift
// Property wrappers
@propertyWrapper
struct Capitalizado {
    private var valor: String = ""

    var wrappedValue: String {
        get { valor }
        set { valor = newValue.capitalized }
    }
}

struct Persona {
    @Capitalizado var nombre: String
}

// Result builders
@resultBuilder
struct HTMLBuilder {
    static func buildBlock(_ components: String...) -> String {
        components.joined()
    }
}

// Async sequences
func generarNumeros() async -> AsyncStream<Int> {
    AsyncStream { continuation in
        Task {
            for i in 1...10 {
                continuation.yield(i)
            }
            continuation.finish()
        }
    }
}

// Pattern matching
let punto = (x: 5, y: 10)
switch punto {
case (0, 0):
    print("Origen")
case (let x, 0):
    print("En eje X: \(x)")
case (0, let y):
    print("En eje Y: \(y)")
case (let x, let y) where x == y:
    print("En diagonal")
default:
    print("Punto: (\(punto.x), \(punto.y))")
}
```

---

## 📚 RECURSOS ADICIONALES

- 📖 [Documentación oficial de Swift](https://swift.org/documentation/)
- 🍎 [Swift by Apple](https://developer.apple.com/swift/)
- 📱 [SwiftUI Tutorials](https://developer.apple.com/tutorials/swiftui)
- 🎓 [Swift Playgrounds](https://www.apple.com/swift/playgrounds/)

---

**¿Te fue útil esta guía?** ⭐ Compártela con otros desarrolladores iOS

> Última actualización: 2025 | Compatible con Swift 5.9+
