# Cheatsheet - POO en Python 🐍

**Guía práctica de Programación Orientada a Objetos** enfocada a uso real: APIs, ETL, servicios, SDKs y arquitectura profesional.

---

## 🧱 1. Clase Básica

```python
class User:
    def __init__(self, name, email):
        self.name = name          # atributo público
        self.email = email

    def greet(self):
        return f"Hola, soy {self.name}"

# Uso
u = User("Ana", "ana@mail.com")
print(u.greet())  # Hola, soy Ana
```

### Constructor e Inicialización

```python
class Persona:
    # Atributo de clase (compartido por todas las instancias)
    especie = "Humano"

    def __init__(self, nombre, edad):
        # Atributos de instancia (únicos por objeto)
        self.nombre = nombre
        self.edad = edad

    def presentarse(self):
        return f"{self.nombre} tiene {self.edad} años"

p1 = Persona("Carlos", 30)
p2 = Persona("María", 25)
print(Persona.especie)  # Humano
```

---

## 🔐 2. Encapsulamiento

### Convenciones en Python

```python
self.public          # Público - acceso total
self._protected      # Protegido - convención (no enforcement)
self.__private       # Privado - name mangling
```

### Ejemplo Práctico

```python
class Account:
    def __init__(self, balance):
        self.__balance = balance  # Privado

    def get_balance(self):
        return self.__balance

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
            return True
        return False

account = Account(1000)
# print(account.__balance)  # Error - atributo privado
print(account.get_balance())  # 1000 - Acceso controlado
```

### Control de Acceso en APIs

```python
class APIClient:
    def __init__(self, api_key):
        self._api_key = api_key      # Protegido
        self.__base_url = "https://api.example.com"  # Privado

    def _build_headers(self):
        """Método protegido - uso interno"""
        return {"Authorization": f"Bearer {self._api_key}"}

    def get_data(self, endpoint):
        """Método público - interfaz externa"""
        headers = self._build_headers()
        return f"GET {self.__base_url}/{endpoint}"
```

---

## 🧬 3. Herencia

### Herencia Simple

```python
class Person:
    def __init__(self, name):
        self.name = name

    def say_hi(self):
        return "Hola"

class Employee(Person):
    def __init__(self, name, employee_id):
        super().__init__(name)  # Llamar constructor padre
        self.employee_id = employee_id

    def say_hi(self):
        return f"Hola, soy {self.name} (ID: {self.employee_id})"

emp = Employee("Luis", "E123")
print(emp.say_hi())  # Hola, soy Luis (ID: E123)
```

### Herencia Múltiple

```python
class Logger:
    def log(self, msg):
        print(f"[LOG] {msg}")

class Validator:
    def validate(self, data):
        return len(data) > 0

class Service(Logger, Validator):
    def process(self, data):
        if self.validate(data):
            self.log("Datos válidos")
            return True
        return False

s = Service()
s.process("datos")  # [LOG] Datos válidos
```

---

## 🔁 4. Polimorfismo

### Ejemplo Básico

```python
class Payment:
    def pay(self):
        raise NotImplementedError("Subclase debe implementar pay()")

class CardPayment(Payment):
    def pay(self):
        return "Pagando con tarjeta"

class CashPayment(Payment):
    def pay(self):
        return "Pagando en efectivo"

class CryptoPayment(Payment):
    def pay(self):
        return "Pagando con crypto"

def process_payment(payment: Payment):
    return payment.pay()

# Mismo método, diferentes comportamientos
print(process_payment(CardPayment()))    # Pagando con tarjeta
print(process_payment(CashPayment()))    # Pagando en efectivo
print(process_payment(CryptoPayment()))  # Pagando con crypto
```

### Polimorfismo en ETL

```python
class DataExtractor:
    def extract(self):
        raise NotImplementedError

class CSVExtractor(DataExtractor):
    def extract(self):
        return "Extrayendo desde CSV"

class APIExtractor(DataExtractor):
    def extract(self):
        return "Extrayendo desde API"

class DatabaseExtractor(DataExtractor):
    def extract(self):
        return "Extrayendo desde DB"

def run_etl(extractor: DataExtractor):
    data = extractor.extract()
    # Transformar y cargar...
    return data
```

---

## 🧩 5. Métodos Especiales (Dunder Methods)

```python
class Product:
    def __init__(self, name, price):
        self.name = name
        self.price = price

    def __str__(self):
        """Representación legible para usuarios"""
        return f"{self.name} - ${self.price}"

    def __repr__(self):
        """Representación técnica para desarrolladores"""
        return f"Product(name='{self.name}', price={self.price})"

    def __eq__(self, other):
        """Comparación de igualdad"""
        return self.name == other.name and self.price == other.price

    def __lt__(self, other):
        """Comparación menor que (para ordenamiento)"""
        return self.price < other.price

    def __len__(self):
        """Longitud personalizada"""
        return len(self.name)

p1 = Product("Laptop", 999.99)
p2 = Product("Mouse", 29.99)

print(str(p1))      # Laptop - $999.99
print(p1 < p2)      # False
print(len(p1))      # 6
```

### Dunder Methods Más Usados

| Método                  | Descripción            | Uso                |
| ----------------------- | ---------------------- | ------------------ |
| `__init__`              | Constructor            | Inicialización     |
| `__str__`               | String legible         | `print()`, `str()` |
| `__repr__`              | Representación técnica | Debugging          |
| `__len__`               | Longitud               | `len()`            |
| `__eq__`                | Igualdad               | `==`               |
| `__lt__`, `__gt__`      | Comparación            | `<`, `>`           |
| `__add__`, `__sub__`    | Operaciones            | `+`, `-`           |
| `__getitem__`           | Acceso índice          | `obj[key]`         |
| `__call__`              | Callable               | `obj()`            |
| `__enter__`, `__exit__` | Context manager        | `with`             |

---

## 🧠 6. Métodos de Clase y Estáticos

### `@classmethod` - Métodos de Clase

```python
class Config:
    env = "prod"

    @classmethod
    def set_env(cls, env):
        """Modifica atributos de clase"""
        cls.env = env

    @classmethod
    def from_dict(cls, config_dict):
        """Factory method - patrón común"""
        instance = cls()
        instance.env = config_dict.get("env", "prod")
        return instance

Config.set_env("dev")
print(Config.env)  # dev

config = Config.from_dict({"env": "qa"})
```

### `@staticmethod` - Métodos Estáticos

```python
class Validator:
    @staticmethod
    def is_valid_email(email):
        """No necesita acceso a la clase ni instancia"""
        return "@" in email and "." in email

    @staticmethod
    def is_valid_env(env):
        return env in ["dev", "qa", "prod"]

# Uso sin instanciar
print(Validator.is_valid_email("user@mail.com"))  # True
print(Validator.is_valid_env("dev"))  # True
```

---

## 🧪 7. Propiedades (`@property`)

### Getters y Setters Pythónicos

```python
class Order:
    def __init__(self, total):
        self._total = total

    @property
    def total(self):
        """Getter"""
        return self._total

    @total.setter
    def total(self, value):
        """Setter con validación"""
        if value < 0:
            raise ValueError("Total no puede ser negativo")
        self._total = value

    @total.deleter
    def total(self):
        """Deleter (menos común)"""
        print("Eliminando total")
        del self._total

order = Order(100)
print(order.total)  # 100 - usa getter
order.total = 200   # usa setter
# order.total = -10  # ValueError
```

### Propiedades Calculadas

```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

    @property
    def area(self):
        """Propiedad de solo lectura"""
        return self.width * self.height

    @property
    def perimeter(self):
        return 2 * (self.width + self.height)

rect = Rectangle(5, 3)
print(rect.area)       # 15
print(rect.perimeter)  # 16
# rect.area = 20  # Error - sin setter
```

---

## 🧩 8. Clases Abstractas (Muy usado en APIs/SDKs)

### ABC - Abstract Base Classes

```python
from abc import ABC, abstractmethod

class PaymentProvider(ABC):
    """Interfaz para proveedores de pago"""

    @abstractmethod
    def create_order(self, amount):
        """Método que DEBE ser implementado"""
        pass

    @abstractmethod
    def confirm_payment(self, order_id):
        pass

class OpenPayProvider(PaymentProvider):
    def create_order(self, amount):
        return f"Orden OpenPay por ${amount}"

    def confirm_payment(self, order_id):
        return f"Pago {order_id} confirmado en OpenPay"

class StripeProvider(PaymentProvider):
    def create_order(self, amount):
        return f"Orden Stripe por ${amount}"

    def confirm_payment(self, order_id):
        return f"Pago {order_id} confirmado en Stripe"

# No se puede instanciar clase abstracta
# provider = PaymentProvider()  # Error

# Sí se pueden instanciar las implementaciones
openpay = OpenPayProvider()
print(openpay.create_order(100))
```

### Uso Real en Arquitectura

```python
from abc import ABC, abstractmethod

class Repository(ABC):
    """Patrón Repository"""

    @abstractmethod
    def save(self, entity):
        pass

    @abstractmethod
    def find_by_id(self, id):
        pass

    @abstractmethod
    def delete(self, id):
        pass

class PostgresRepository(Repository):
    def save(self, entity):
        # Lógica de PostgreSQL
        pass

    def find_by_id(self, id):
        # Consulta SQL
        pass

    def delete(self, id):
        # DELETE query
        pass
```

---

## 🗂️ 9. Composición (MEJOR que herencia en la vida real)

### Composición vs Herencia

```python
# ❌ Herencia - acoplamiento fuerte
class Logger:
    def log(self, msg):
        print(msg)

class Service(Logger):  # Hereda comportamiento
    def run(self):
        self.log("Ejecutando")

# ✅ Composición - flexibilidad
class Logger:
    def log(self, msg):
        print(msg)

class Service:
    def __init__(self, logger: Logger):
        self.logger = logger  # Inyección de dependencia

    def run(self):
        self.logger.log("Ejecutando")

# Ventaja: puedes cambiar el logger fácilmente
logger = Logger()
service = Service(logger)
```

### Ejemplo con Múltiples Componentes

```python
class EmailSender:
    def send(self, to, subject, body):
        print(f"Enviando email a {to}")

class SMSSender:
    def send(self, phone, message):
        print(f"Enviando SMS a {phone}")

class NotificationService:
    def __init__(self, email_sender: EmailSender, sms_sender: SMSSender):
        self.email = email_sender
        self.sms = sms_sender

    def notify_user(self, user):
        self.email.send(user.email, "Notificación", "Tienes un mensaje")
        self.sms.send(user.phone, "Tienes un mensaje")

# Uso
email = EmailSender()
sms = SMSSender()
notifier = NotificationService(email, sms)
```

---

## 🧱 10. Dataclasses (POO limpia y rápida)

```python
from dataclasses import dataclass, field
from typing import List

@dataclass
class Customer:
    id: str
    email: str
    active: bool = True  # valor por defecto
    tags: List[str] = field(default_factory=list)

    def deactivate(self):
        self.active = False

# Uso simple y limpio
customer = Customer(id="123", email="user@mail.com")
print(customer)  # Customer(id='123', email='user@mail.com', active=True, tags=[])

# Comparación automática
c1 = Customer("1", "a@b.com")
c2 = Customer("1", "a@b.com")
print(c1 == c2)  # True
```

### Dataclass con Validación

```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class Order:
    id: str
    amount: float
    currency: str = "MXN"
    status: str = "pending"

    def __post_init__(self):
        """Validación después de inicialización"""
        if self.amount < 0:
            raise ValueError("Amount debe ser positivo")
        if self.currency not in ["MXN", "USD"]:
            raise ValueError("Moneda no soportada")

    def confirm(self):
        self.status = "confirmed"
```

---

## 📦 11. Organización de Proyecto Real (POO)

```
project/
│
├── models/                  # Entidades de dominio
│   ├── __init__.py
│   ├── customer.py
│   ├── order.py
│   └── payment.py
│
├── repositories/            # Acceso a datos
│   ├── __init__.py
│   ├── base.py             # Repository abstracto
│   ├── customer_repo.py
│   └── order_repo.py
│
├── services/                # Lógica de negocio
│   ├── __init__.py
│   ├── payment_service.py
│   ├── customer_service.py
│   └── notification_service.py
│
├── providers/               # Integraciones externas
│   ├── __init__.py
│   ├── base_provider.py    # Provider abstracto
│   ├── openpay.py
│   ├── stripe.py
│   └── bbva.py
│
├── config/                  # Configuración
│   ├── __init__.py
│   └── settings.py
│
├── utils/                   # Utilidades
│   ├── __init__.py
│   ├── logger.py
│   └── validators.py
│
├── tests/                   # Testing
│   ├── test_services.py
│   └── test_repositories.py
│
├── requirements.txt
└── main.py
```

---

## 🔥 12. Patrón Típico para APIs (OpenPay, Stripe, etc.)

### Cliente Base

```python
from abc import ABC, abstractmethod

class BaseAPIClient(ABC):
    def __init__(self, api_key: str, base_url: str):
        self.api_key = api_key
        self.base_url = base_url

    def _build_headers(self):
        return {
            "Authorization": f"Bearer {self.api_key}",
            "Content-Type": "application/json"
        }

    @abstractmethod
    def create_customer(self, data):
        pass

    @abstractmethod
    def create_charge(self, amount, customer_id):
        pass
```

### Implementación OpenPay

```python
class OpenPayClient(BaseAPIClient):
    def __init__(self, merchant_id: str, api_key: str):
        super().__init__(api_key, "https://api.openpay.mx/v1")
        self.merchant_id = merchant_id

    def create_customer(self, email, name):
        endpoint = f"{self.base_url}/{self.merchant_id}/customers"
        data = {"email": email, "name": name}
        # Hacer request...
        return {"id": "cust_123", "email": email}

    def create_charge(self, amount, customer_id):
        endpoint = f"{self.base_url}/{self.merchant_id}/charges"
        data = {
            "amount": amount,
            "currency": "MXN",
            "customer_id": customer_id
        }
        # Hacer request...
        return {"id": "charge_456", "status": "completed"}
```

### Uso con Inyección de Dependencias

```python
class PaymentService:
    def __init__(self, payment_client: BaseAPIClient):
        self.client = payment_client

    def process_payment(self, email, name, amount):
        # Crear cliente
        customer = self.client.create_customer(email, name)

        # Crear cargo
        charge = self.client.create_charge(amount, customer["id"])

        return charge

# Uso
openpay = OpenPayClient("merchant_123", "sk_test_abc")
payment_service = PaymentService(openpay)
result = payment_service.process_payment("user@mail.com", "Juan", 100.50)
```

---

## 🧪 13. Context Managers (Manejo de Recursos)

```python
class DatabaseConnection:
    def __init__(self, host, port):
        self.host = host
        self.port = port
        self.connection = None

    def __enter__(self):
        """Se ejecuta al entrar al bloque with"""
        print(f"Conectando a {self.host}:{self.port}")
        self.connection = f"Connection to {self.host}"
        return self.connection

    def __exit__(self, exc_type, exc_val, exc_tb):
        """Se ejecuta al salir (incluso si hay error)"""
        print("Cerrando conexión")
        self.connection = None
        return False  # Propagar excepciones

# Uso
with DatabaseConnection("localhost", 5432) as conn:
    print(f"Usando: {conn}")
# Conexión se cierra automáticamente
```

---

## 🎯 14. Patrones de Diseño Comunes

### Singleton

```python
class DatabaseConnection:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance.connected = False
        return cls._instance

    def connect(self):
        self.connected = True

# Siempre retorna la misma instancia
db1 = DatabaseConnection()
db2 = DatabaseConnection()
print(db1 is db2)  # True
```

### Factory Pattern

```python
class PaymentFactory:
    @staticmethod
    def create_payment(payment_type: str):
        if payment_type == "card":
            return CardPayment()
        elif payment_type == "cash":
            return CashPayment()
        elif payment_type == "crypto":
            return CryptoPayment()
        else:
            raise ValueError(f"Tipo no soportado: {payment_type}")

# Uso
payment = PaymentFactory.create_payment("card")
payment.pay()
```

### Builder Pattern

```python
class EmailBuilder:
    def __init__(self):
        self.to = None
        self.subject = None
        self.body = None
        self.cc = []

    def set_to(self, to):
        self.to = to
        return self  # Retorna self para encadenar

    def set_subject(self, subject):
        self.subject = subject
        return self

    def set_body(self, body):
        self.body = body
        return self

    def add_cc(self, email):
        self.cc.append(email)
        return self

    def build(self):
        return Email(self.to, self.subject, self.body, self.cc)

# Uso encadenado
email = (EmailBuilder()
    .set_to("user@mail.com")
    .set_subject("Hola")
    .set_body("Mensaje")
    .add_cc("otro@mail.com")
    .build())
```

---

## ❌ 15. Anti-patrones Comunes

### ❌ Clases Gigantes (God Object)

```python
# MAL - Clase hace demasiado
class UserManager:
    def create_user(self): pass
    def validate_email(self): pass
    def send_welcome_email(self): pass
    def log_activity(self): pass
    def generate_pdf_report(self): pass
    def send_sms(self): pass
    # ... 50 métodos más
```

```python
# BIEN - Separación de responsabilidades
class UserService:
    def create_user(self): pass

class EmailService:
    def send_welcome_email(self): pass

class ReportGenerator:
    def generate_pdf(self): pass
```

### ❌ Lógica en `__init__`

```python
# MAL
class DataProcessor:
    def __init__(self, file_path):
        self.data = self.load_file(file_path)  # ❌ trabajo pesado
        self.processed = self.process_data()    # ❌ lógica compleja
```

```python
# BIEN
class DataProcessor:
    def __init__(self, file_path):
        self.file_path = file_path  # Solo configuración
        self.data = None

    def load(self):
        self.data = self.load_file(self.file_path)

    def process(self):
        return self.process_data()
```

### ❌ Usar Herencia Donde Va Composición

```python
# MAL - Herencia innecesaria
class JSONLogger(Logger, JSONSerializer):
    pass

# BIEN - Composición
class JSONLogger:
    def __init__(self, logger, serializer):
        self.logger = logger
        self.serializer = serializer
```

### ❌ Atributos Públicos Sin Control

```python
# MAL
class BankAccount:
    def __init__(self, balance):
        self.balance = balance  # ❌ Sin validación

account = BankAccount(1000)
account.balance = -500  # ❌ Balance negativo

# BIEN
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance

    @property
    def balance(self):
        return self.__balance

    def withdraw(self, amount):
        if amount > 0 and amount <= self.__balance:
            self.__balance -= amount
            return True
        return False
```

---

## 🧠 16. Reglas de Oro

### ✔️ Principio de Responsabilidad Única (SRP)

**1 clase = 1 responsabilidad**

```python
# Cada clase tiene UNA razón para cambiar
class EmailSender:
    def send(self, email): pass

class EmailValidator:
    def validate(self, email): pass

class EmailFormatter:
    def format(self, email): pass
```

### ✔️ Prefiere Composición sobre Herencia

```python
# Composición da más flexibilidad
class Service:
    def __init__(self, logger, db, cache):
        self.logger = logger
        self.db = db
        self.cache = cache
```

### ✔️ Usa Interfaces (ABC) para Integraciones

```python
from abc import ABC, abstractmethod

# Define contratos claros
class PaymentGateway(ABC):
    @abstractmethod
    def charge(self, amount): pass
```

### ✔️ Constructor Solo Configura

```python
# El __init__ NO debe hacer trabajo pesado
class Report:
    def __init__(self, config):
        self.config = config  # Solo asignación

    def generate(self):  # El trabajo va en métodos
        # Lógica pesada aquí
        pass
```

### ✔️ Métodos Pequeños y Claros

```python
# Cada método hace UNA cosa bien
class OrderProcessor:
    def process_order(self, order):
        self.validate_order(order)
        self.calculate_total(order)
        self.apply_discounts(order)
        self.save_order(order)
```

### ✔️ Inyección de Dependencias

```python
# NO crear dependencias internamente
class Service:
    def __init__(self, db_client):  # ✅ Inyectado
        self.db = db_client

    # NO esto:
    # def __init__(self):
    #     self.db = DatabaseClient()  # ❌ Acoplado
```

---

## 🚀 17. Ejemplo Completo: Sistema de Pagos

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Optional

# ========== Modelos ==========
@dataclass
class Customer:
    id: str
    email: str
    name: str

@dataclass
class Payment:
    id: str
    amount: float
    currency: str
    status: str
    customer_id: str

# ========== Interfaces ==========
class PaymentGateway(ABC):
    @abstractmethod
    def create_customer(self, email: str, name: str) -> Customer:
        pass

    @abstractmethod
    def process_payment(self, amount: float, customer_id: str) -> Payment:
        pass

class Logger(ABC):
    @abstractmethod
    def log(self, message: str):
        pass

# ========== Implementaciones ==========
class OpenPayGateway(PaymentGateway):
    def __init__(self, api_key: str, merchant_id: str):
        self.api_key = api_key
        self.merchant_id = merchant_id

    def create_customer(self, email: str, name: str) -> Customer:
        # Llamada a API de OpenPay
        return Customer(id="openpay_123", email=email, name=name)

    def process_payment(self, amount: float, customer_id: str) -> Payment:
        # Procesar pago con OpenPay
        return Payment(
            id="pay_456",
            amount=amount,
            currency="MXN",
            status="completed",
            customer_id=customer_id
        )

class ConsoleLogger(Logger):
    def log(self, message: str):
        print(f"[LOG] {message}")

# ========== Servicio ==========
class PaymentService:
    def __init__(self, gateway: PaymentGateway, logger: Logger):
        self.gateway = gateway
        self.logger = logger

    def checkout(self, email: str, name: str, amount: float) -> Payment:
        self.logger.log(f"Iniciando checkout para {email}")

        # Crear cliente
        customer = self.gateway.create_customer(email, name)
        self.logger.log(f"Cliente creado: {customer.id}")

        # Procesar pago
        payment = self.gateway.process_payment(amount, customer.id)
        self.logger.log(f"Pago procesado: {payment.id} - {payment.status}")

        return payment

# ========== Uso ==========
if __name__ == "__main__":
    # Configurar dependencias
    gateway = OpenPayGateway(api_key="sk_test_xxx", merchant_id="m123")
    logger = ConsoleLogger()

    # Crear servicio con inyección de dependencias
    service = PaymentService(gateway, logger)

    # Procesar pago
    payment = service.checkout(
        email="customer@mail.com",
        name="Juan Pérez",
        amount=499.99
    )

    print(f"\n✅ Pago completado: {payment.id}")
```

---

## 📚 18. Recursos y Siguiente Nivel

### Temas Avanzados Disponibles

🧩 **POO aplicada a ETL**

- Extractors, Transformers, Loaders
- Pipeline pattern
- Manejo de grandes volúmenes

💳 **POO para APIs bancarias**

- OpenPay, Stripe, BBVA, Santander
- Manejo de webhooks
- Seguridad y encriptación

🧠 **POO + Clean Architecture**

- Domain-Driven Design
- Hexagonal Architecture
- CQRS pattern

🧪 **POO + Testing (pytest)**

- Mocking y fixtures
- Test doubles
- TDD con POO

🐳 **POO + Docker + FastAPI**

- Microservicios
- Dependency Injection
- API design patterns

---

## 📖 Recursos Adicionales

- [Documentación oficial Python](https://docs.python.org/3/tutorial/classes.html)
- [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)
- [Design Patterns en Python](https://refactoring.guru/design-patterns/python)
- [Clean Code by Robert C. Martin](https://www.oreilly.com/library/view/clean-code-a/9780136083238/)

---

**💡 Tip Final**: La POO se aprende practicando. Empieza con clases simples y ve agregando complejidad conforme lo necesites. No sobre-ingenierices al inicio.

¿Qué tema te gustaría profundizar? 🚀
