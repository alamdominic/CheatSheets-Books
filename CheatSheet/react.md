# ⚛️ REACT CHEAT SHEET

> **Guía rápida y completa de React en español** — Todo lo esencial para desarrollar aplicaciones web modernas

---

## 🚀 CONFIGURACIÓN INICIAL

```bash
# Crear nueva app con Vite (recomendado)
npm create vite@latest mi-app -- --template react
cd mi-app
npm install
npm run dev

# Crear nueva app con Create React App
npx create-react-app mi-app
cd mi-app
npm start

# Crear app con TypeScript
npm create vite@latest mi-app -- --template react-ts
```

---

## 📦 COMPONENTES

### **Componentes Funcionales** (recomendado)

```jsx
// Componente básico
function Saludo() {
  return <h1>¡Hola, React!</h1>;
}

// Con props
function Saludo({ nombre, edad }) {
  return (
    <div>
      <h1>Hola, {nombre}</h1>
      <p>Tienes {edad} años</p>
    </div>
  );
}

// Con props y destructuring
function Tarjeta({ titulo, contenido, imagen }) {
  return (
    <div className="tarjeta">
      <img src={imagen} alt={titulo} />
      <h2>{titulo}</h2>
      <p>{contenido}</p>
    </div>
  );
}

// Props con valores por defecto
function Boton({ texto = "Clic aquí", tipo = "button" }) {
  return <button type={tipo}>{texto}</button>;
}

// Children prop
function Contenedor({ children }) {
  return <div className="contenedor">{children}</div>;
}

// Uso:
<Contenedor>
  <h1>Título</h1>
  <p>Contenido</p>
</Contenedor>;
```

### **Arrow Functions** (sintaxis moderna)

```jsx
// Componente simple
const Saludo = () => {
  return <h1>¡Hola!</h1>;
};

// Return implícito
const Saludo = () => <h1>¡Hola!</h1>;

// Con props
const Tarjeta = ({ titulo, descripcion }) => (
  <div>
    <h2>{titulo}</h2>
    <p>{descripcion}</p>
  </div>
);

// Export directo
export const MiComponente = () => {
  return <div>Componente</div>;
};
```

---

## 🎣 HOOKS FUNDAMENTALES

### **useState** — Estado del componente

```jsx
import { useState } from "react";

function Contador() {
  // Declarar estado
  const [cuenta, setCuenta] = useState(0);

  // Incrementar
  const incrementar = () => {
    setCuenta(cuenta + 1);
  };

  // Decrementar
  const decrementar = () => {
    setCuenta(cuenta - 1);
  };

  // Reset
  const reset = () => {
    setCuenta(0);
  };

  return (
    <div>
      <h2>Cuenta: {cuenta}</h2>
      <button onClick={incrementar}>+</button>
      <button onClick={decrementar}>-</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}

// Estado con objetos
function Formulario() {
  const [datos, setDatos] = useState({
    nombre: "",
    email: "",
    edad: 0,
  });

  const handleChange = (e) => {
    setDatos({
      ...datos,
      [e.target.name]: e.target.value,
    });
  };

  return (
    <form>
      <input name="nombre" value={datos.nombre} onChange={handleChange} />
      <input name="email" value={datos.email} onChange={handleChange} />
    </form>
  );
}

// Estado con arrays
function Lista() {
  const [items, setItems] = useState([]);

  const agregarItem = (nuevoItem) => {
    setItems([...items, nuevoItem]);
  };

  const eliminarItem = (index) => {
    setItems(items.filter((_, i) => i !== index));
  };

  return (
    <ul>
      {items.map((item, index) => (
        <li key={index}>
          {item}
          <button onClick={() => eliminarItem(index)}>X</button>
        </li>
      ))}
    </ul>
  );
}

// Actualización basada en estado previo
const incrementar = () => {
  setCuenta((prevCuenta) => prevCuenta + 1);
};
```

### **useEffect** — Efectos secundarios

```jsx
import { useState, useEffect } from "react";

// Ejecutar al montar el componente
useEffect(() => {
  console.log("Componente montado");
}, []); // Array vacío = solo al montar

// Ejecutar al actualizar una dependencia
useEffect(() => {
  console.log("Cuenta cambió:", cuenta);
}, [cuenta]); // Se ejecuta cuando 'cuenta' cambia

// Ejecutar en cada render
useEffect(() => {
  console.log("Componente renderizado");
}); // Sin array de dependencias

// Cleanup (limpieza)
useEffect(() => {
  const timer = setInterval(() => {
    console.log("Tick");
  }, 1000);

  // Función de limpieza
  return () => {
    clearInterval(timer);
  };
}, []);

// Ejemplo: Fetch de datos
function Usuarios() {
  const [usuarios, setUsuarios] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch("https://api.example.com/usuarios")
      .then((res) => res.json())
      .then((data) => {
        setUsuarios(data);
        setLoading(false);
      })
      .catch((err) => {
        setError(err.message);
        setLoading(false);
      });
  }, []);

  if (loading) return <p>Cargando...</p>;
  if (error) return <p>Error: {error}</p>;

  return (
    <ul>
      {usuarios.map((user) => (
        <li key={user.id}>{user.nombre}</li>
      ))}
    </ul>
  );
}
```

### **useContext** — Compartir datos globalmente

```jsx
import { createContext, useContext, useState } from "react";

// Crear contexto
const TemaContext = createContext();

// Provider
function TemaProvider({ children }) {
  const [tema, setTema] = useState("claro");

  const toggleTema = () => {
    setTema(tema === "claro" ? "oscuro" : "claro");
  };

  return (
    <TemaContext.Provider value={{ tema, toggleTema }}>
      {children}
    </TemaContext.Provider>
  );
}

// Hook personalizado para usar el contexto
function useTema() {
  const context = useContext(TemaContext);
  if (!context) {
    throw new Error("useTema debe usarse dentro de TemaProvider");
  }
  return context;
}

// Componente consumidor
function Boton() {
  const { tema, toggleTema } = useTema();

  return (
    <button
      onClick={toggleTema}
      style={{
        background: tema === "claro" ? "#fff" : "#333",
        color: tema === "claro" ? "#000" : "#fff",
      }}
    >
      Cambiar a {tema === "claro" ? "oscuro" : "claro"}
    </button>
  );
}

// App principal
function App() {
  return (
    <TemaProvider>
      <Boton />
    </TemaProvider>
  );
}
```

### **useRef** — Referencias a elementos DOM

```jsx
import { useRef, useEffect } from "react";

function InputFoco() {
  const inputRef = useRef(null);

  useEffect(() => {
    // Enfocar input al montar
    inputRef.current.focus();
  }, []);

  return <input ref={inputRef} type="text" />;
}

// Guardar valor sin causar re-render
function Temporizador() {
  const [contador, setContador] = useState(0);
  const intervalRef = useRef(null);

  const iniciar = () => {
    intervalRef.current = setInterval(() => {
      setContador((c) => c + 1);
    }, 1000);
  };

  const detener = () => {
    clearInterval(intervalRef.current);
  };

  return (
    <div>
      <p>Segundos: {contador}</p>
      <button onClick={iniciar}>Iniciar</button>
      <button onClick={detener}>Detener</button>
    </div>
  );
}
```

### **useReducer** — Estado complejo

```jsx
import { useReducer } from "react";

// Reducer
function contadorReducer(state, action) {
  switch (action.type) {
    case "incrementar":
      return { cuenta: state.cuenta + 1 };
    case "decrementar":
      return { cuenta: state.cuenta - 1 };
    case "reset":
      return { cuenta: 0 };
    default:
      return state;
  }
}

function Contador() {
  const [state, dispatch] = useReducer(contadorReducer, { cuenta: 0 });

  return (
    <div>
      <p>Cuenta: {state.cuenta}</p>
      <button onClick={() => dispatch({ type: "incrementar" })}>+</button>
      <button onClick={() => dispatch({ type: "decrementar" })}>-</button>
      <button onClick={() => dispatch({ type: "reset" })}>Reset</button>
    </div>
  );
}

// Ejemplo más complejo: Todo list
const todoReducer = (state, action) => {
  switch (action.type) {
    case "agregar":
      return [
        ...state,
        { id: Date.now(), texto: action.texto, completado: false },
      ];
    case "toggle":
      return state.map((todo) =>
        todo.id === action.id ? { ...todo, completado: !todo.completado } : todo
      );
    case "eliminar":
      return state.filter((todo) => todo.id !== action.id);
    default:
      return state;
  }
};
```

### **useMemo** — Memorizar valores calculados

```jsx
import { useMemo, useState } from "react";

function ListaFiltrada() {
  const [filtro, setFiltro] = useState("");
  const [items] = useState(
    Array.from({ length: 10000 }, (_, i) => `Item ${i}`)
  );

  // Solo recalcula cuando cambia 'filtro' o 'items'
  const itemsFiltrados = useMemo(() => {
    console.log("Filtrando...");
    return items.filter((item) =>
      item.toLowerCase().includes(filtro.toLowerCase())
    );
  }, [filtro, items]);

  return (
    <div>
      <input
        value={filtro}
        onChange={(e) => setFiltro(e.target.value)}
        placeholder="Buscar..."
      />
      <ul>
        {itemsFiltrados.map((item, i) => (
          <li key={i}>{item}</li>
        ))}
      </ul>
    </div>
  );
}
```

### **useCallback** — Memorizar funciones

```jsx
import { useCallback, useState } from "react";

function Lista({ onAgregar }) {
  console.log("Lista renderizada");
  return <button onClick={() => onAgregar("Nuevo item")}>Agregar</button>;
}

// Evita re-renders innecesarios con React.memo
const ListaMemo = React.memo(Lista);

function App() {
  const [items, setItems] = useState([]);
  const [contador, setContador] = useState(0);

  // Sin useCallback, se crea una nueva función en cada render
  const agregarItem = useCallback((texto) => {
    setItems((prev) => [...prev, texto]);
  }, []); // Solo se crea una vez

  return (
    <div>
      <button onClick={() => setContador(contador + 1)}>
        Contador: {contador}
      </button>
      <ListaMemo onAgregar={agregarItem} />
    </div>
  );
}
```

---

## 🎨 JSX Y RENDERIZADO

```jsx
// Expresiones JavaScript en JSX
const nombre = "Ana";
const elemento = <h1>Hola, {nombre}</h1>;

// Expresiones complejas
const elemento = <h1>{usuario.nombre + " " + usuario.apellido}</h1>;

// Condicional ternario
const saludo = (
  <div>
    {esUsuario ? <h1>Bienvenido</h1> : <h1>Por favor inicia sesión</h1>}
  </div>
);

// AND lógico (&&)
const notificacion = <div>{hayMensajes && <p>Tienes mensajes nuevos</p>}</div>;

// Renderizado condicional con if
function Saludo({ esUsuario }) {
  if (esUsuario) {
    return <h1>Bienvenido de vuelta</h1>;
  }
  return <h1>Por favor regístrate</h1>;
}

// Listas y keys
function ListaNumeros({ numeros }) {
  return (
    <ul>
      {numeros.map((numero) => (
        <li key={numero.toString()}>{numero}</li>
      ))}
    </ul>
  );
}

// Fragmentos
import { Fragment } from "react";

function Tabla() {
  return (
    <>
      <tr>
        <td>Celda 1</td>
      </tr>
      <tr>
        <td>Celda 2</td>
      </tr>
    </>
  );

  // O con Fragment explícito
  return (
    <Fragment>
      <tr>
        <td>Celda 1</td>
      </tr>
      <tr>
        <td>Celda 2</td>
      </tr>
    </Fragment>
  );
}

// Atributos
const elemento = (
  <img
    src={usuario.avatarUrl}
    alt={usuario.nombre}
    className="avatar"
    style={{ width: 100, height: 100 }}
  />
);

// Estilos inline
const divStyle = {
  color: "blue",
  backgroundColor: "lightgray",
  padding: "10px",
  borderRadius: "5px",
};

const elemento = <div style={divStyle}>Estilizado</div>;
```

---

## 📋 FORMULARIOS

```jsx
import { useState } from "react";

// Formulario controlado
function FormularioControlado() {
  const [nombre, setNombre] = useState("");
  const [email, setEmail] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log("Datos:", { nombre, email });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        value={nombre}
        onChange={(e) => setNombre(e.target.value)}
        placeholder="Nombre"
      />
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Email"
      />
      <button type="submit">Enviar</button>
    </form>
  );
}

// Formulario con múltiples campos
function FormularioCompleto() {
  const [formData, setFormData] = useState({
    nombre: "",
    email: "",
    mensaje: "",
    pais: "mx",
    acepto: false,
  });

  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;
    setFormData((prev) => ({
      ...prev,
      [name]: type === "checkbox" ? checked : value,
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log(formData);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="nombre"
        value={formData.nombre}
        onChange={handleChange}
        placeholder="Nombre"
      />

      <input
        name="email"
        type="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="Email"
      />

      <textarea
        name="mensaje"
        value={formData.mensaje}
        onChange={handleChange}
        placeholder="Mensaje"
      />

      <select name="pais" value={formData.pais} onChange={handleChange}>
        <option value="mx">México</option>
        <option value="es">España</option>
        <option value="ar">Argentina</option>
      </select>

      <label>
        <input
          name="acepto"
          type="checkbox"
          checked={formData.acepto}
          onChange={handleChange}
        />
        Acepto términos y condiciones
      </label>

      <button type="submit" disabled={!formData.acepto}>
        Enviar
      </button>
    </form>
  );
}

// Validación de formulario
function FormularioValidado() {
  const [email, setEmail] = useState("");
  const [errores, setErrores] = useState({});

  const validar = () => {
    const nuevosErrores = {};

    if (!email) {
      nuevosErrores.email = "El email es requerido";
    } else if (!/\S+@\S+\.\S+/.test(email)) {
      nuevosErrores.email = "Email inválido";
    }

    return nuevosErrores;
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const nuevosErrores = validar();

    if (Object.keys(nuevosErrores).length === 0) {
      console.log("Formulario válido");
    } else {
      setErrores(nuevosErrores);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      {errores.email && <span className="error">{errores.email}</span>}
      <button type="submit">Enviar</button>
    </form>
  );
}
```

---

## 🎯 EVENTOS

```jsx
// Click
<button onClick={() => console.log('Click!')}>Clic</button>

// Con parámetros
<button onClick={() => handleClick(id)}>Clic</button>

// Evento completo
const handleClick = (e) => {
  e.preventDefault();
  console.log(e.target);
};

// Change
<input onChange={(e) => setValor(e.target.value)} />

// Submit
<form onSubmit={handleSubmit}>

// Keyboard
<input
  onKeyDown={(e) => {
    if (e.key === 'Enter') {
      console.log('Enter presionado');
    }
  }}
/>

// Mouse
<div
  onMouseEnter={() => setHover(true)}
  onMouseLeave={() => setHover(false)}
>
  {hover ? 'Hovering' : 'Normal'}
</div>

// Focus
<input
  onFocus={() => console.log('Focus')}
  onBlur={() => console.log('Blur')}
/>

// Prevenir comportamiento por defecto
const handleSubmit = (e) => {
  e.preventDefault();
  // Tu código
};

// Stop propagation
const handleClick = (e) => {
  e.stopPropagation();
  // Tu código
};
```

---

## 🔄 CICLO DE VIDA CON HOOKS

```jsx
import { useEffect } from "react";

function Componente() {
  // componentDidMount
  useEffect(() => {
    console.log("Componente montado");
  }, []);

  // componentDidUpdate (cuando cambia 'valor')
  useEffect(() => {
    console.log("Valor cambió");
  }, [valor]);

  // componentWillUnmount
  useEffect(() => {
    return () => {
      console.log("Componente desmontado");
    };
  }, []);

  // Combinado
  useEffect(() => {
    console.log("Montado o actualizado");

    return () => {
      console.log("Limpieza");
    };
  }, [dependencia]);

  return <div>Componente</div>;
}
```

---

## 🎪 CUSTOM HOOKS

```jsx
// Hook para localStorage
function useLocalStorage(key, initialValue) {
  const [valor, setValor] = useState(() => {
    const item = window.localStorage.getItem(key);
    return item ? JSON.parse(item) : initialValue;
  });

  const setValue = (value) => {
    setValor(value);
    window.localStorage.setItem(key, JSON.stringify(value));
  };

  return [valor, setValue];
}

// Uso
function App() {
  const [nombre, setNombre] = useLocalStorage("nombre", "");

  return <input value={nombre} onChange={(e) => setNombre(e.target.value)} />;
}

// Hook para fetch
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch(url)
      .then((res) => res.json())
      .then((data) => {
        setData(data);
        setLoading(false);
      })
      .catch((err) => {
        setError(err);
        setLoading(false);
      });
  }, [url]);

  return { data, loading, error };
}

// Uso
function Usuarios() {
  const { data, loading, error } = useFetch("/api/usuarios");

  if (loading) return <p>Cargando...</p>;
  if (error) return <p>Error: {error.message}</p>;

  return (
    <ul>
      {data.map((user) => (
        <li key={user.id}>{user.nombre}</li>
      ))}
    </ul>
  );
}

// Hook para toggle
function useToggle(initialValue = false) {
  const [valor, setValor] = useState(initialValue);

  const toggle = () => setValor((v) => !v);

  return [valor, toggle];
}

// Uso
function App() {
  const [visible, toggleVisible] = useToggle(false);

  return (
    <div>
      <button onClick={toggleVisible}>Toggle</button>
      {visible && <p>Contenido visible</p>}
    </div>
  );
}

// Hook para tamaño de ventana
function useWindowSize() {
  const [size, setSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight,
  });

  useEffect(() => {
    const handleResize = () => {
      setSize({
        width: window.innerWidth,
        height: window.innerHeight,
      });
    };

    window.addEventListener("resize", handleResize);
    return () => window.removeEventListener("resize", handleResize);
  }, []);

  return size;
}
```

---

## 🚦 REACT ROUTER

```jsx
import {
  BrowserRouter,
  Routes,
  Route,
  Link,
  useNavigate,
  useParams,
} from "react-router-dom";

// Configuración básica
function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Inicio</Link>
        <Link to="/about">Acerca</Link>
        <Link to="/usuarios">Usuarios</Link>
      </nav>

      <Routes>
        <Route path="/" element={<Inicio />} />
        <Route path="/about" element={<Acerca />} />
        <Route path="/usuarios" element={<Usuarios />} />
        <Route path="/usuarios/:id" element={<Usuario />} />
        <Route path="*" element={<NoEncontrado />} />
      </Routes>
    </BrowserRouter>
  );
}

// Navegación programática
function Boton() {
  const navigate = useNavigate();

  const irAInicio = () => {
    navigate("/");
  };

  return <button onClick={irAInicio}>Ir a Inicio</button>;
}

// Parámetros de URL
function Usuario() {
  const { id } = useParams();

  return <h1>Usuario ID: {id}</h1>;
}

// Query params
import { useSearchParams } from "react-router-dom";

function Busqueda() {
  const [searchParams, setSearchParams] = useSearchParams();
  const query = searchParams.get("q");

  return (
    <div>
      <p>Búsqueda: {query}</p>
      <button onClick={() => setSearchParams({ q: "nuevo" })}>
        Cambiar búsqueda
      </button>
    </div>
  );
}

// Rutas protegidas
function RutaProtegida({ children }) {
  const autenticado = useAuth();

  if (!autenticado) {
    return <Navigate to="/login" replace />;
  }

  return children;
}

// Uso
<Route
  path="/dashboard"
  element={
    <RutaProtegida>
      <Dashboard />
    </RutaProtegida>
  }
/>;
```

---

## 🎨 ESTILOS

```jsx
// CSS Modules
import styles from "./Componente.module.css";

function Componente() {
  return <div className={styles.contenedor}>Contenido</div>;
}

// Styled Components
import styled from "styled-components";

const Boton = styled.button`
  background: blue;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 5px;

  &:hover {
    background: darkblue;
  }
`;

// Con props
const Boton = styled.button`
  background: ${(props) => (props.primary ? "blue" : "gray")};
`;

<Boton primary>Primario</Boton>;

// Tailwind CSS
function Card() {
  return (
    <div className="bg-white rounded-lg shadow-md p-6 hover:shadow-lg">
      <h2 className="text-2xl font-bold mb-4">Título</h2>
      <p className="text-gray-600">Contenido</p>
    </div>
  );
}

// Classnames dinámicos
import classNames from "classnames";

const clases = classNames({
  boton: true,
  "boton-primario": isPrimario,
  "boton-grande": isGrande,
});

<button className={clases}>Clic</button>;
```

---

## 📡 PETICIONES HTTP

```jsx
// Fetch básico
useEffect(() => {
  fetch("https://api.example.com/datos")
    .then((res) => res.json())
    .then((data) => setDatos(data))
    .catch((err) => console.error(err));
}, []);

// Async/Await
useEffect(() => {
  const obtenerDatos = async () => {
    try {
      const response = await fetch("https://api.example.com/datos");
      const data = await response.json();
      setDatos(data);
    } catch (error) {
      console.error(error);
    }
  };

  obtenerDatos();
}, []);

// Axios
import axios from "axios";

useEffect(() => {
  axios
    .get("https://api.example.com/datos")
    .then((res) => setDatos(res.data))
    .catch((err) => console.error(err));
}, []);

// POST request
const enviarDatos = async (datos) => {
  try {
    const response = await fetch("https://api.example.com/datos", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify(datos),
    });
    const data = await response.json();
    return data;
  } catch (error) {
    console.error(error);
  }
};

// React Query (TanStack Query)
import { useQuery, useMutation } from "@tanstack/react-query";

function Usuarios() {
  const { data, isLoading, error } = useQuery({
    queryKey: ["usuarios"],
    queryFn: () => fetch("/api/usuarios").then((res) => res.json()),
  });

  if (isLoading) return <p>Cargando...</p>;
  if (error) return <p>Error: {error.message}</p>;

  return (
    <ul>
      {data.map((user) => (
        <li key={user.id}>{user.nombre}</li>
      ))}
    </ul>
  );
}

// Mutation
const mutation = useMutation({
  mutationFn: (nuevoUsuario) => {
    return fetch("/api/usuarios", {
      method: "POST",
      body: JSON.stringify(nuevoUsuario),
    });
  },
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ["usuarios"] });
  },
});
```

---

## 🔒 OPTIMIZACIÓN Y RENDIMIENTO

```jsx
// React.memo (evita re-renders innecesarios)
const Componente = React.memo(function Componente({ valor }) {
  return <div>{valor}</div>;
});

// Lazy loading
import { lazy, Suspense } from 'react';

const ComponentePesado = lazy(() => import('./ComponentePesado'));

function App() {
  return (
    <Suspense fallback={<div>Cargando...</div>}>
      <ComponentePesado />
    </Suspense>
  );
}

// Code splitting por ruta
const Inicio = lazy(() => import('./pages/Inicio'));
const Acerca = lazy(() => import('./pages/Acerca'));

// useMemo para cálculos costosos
const valor
```
