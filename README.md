# React Hooks Básicos

Este documento resume los **hooks más importantes** de React, su propósito y ejemplos prácticos para componentes funcionales.

---

## 1. `useState`

- **Para qué sirve:** Manejar **estado local** dentro de un componente funcional.
- **Sintaxis:**

```jsx
import React, { useState } from 'react';

function Contador() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Contador: {count}</p>
      <button onClick={() => setCount(count + 1)}>Incrementar</button>
    </div>
  );
}
```
## 2. 'useEffect' 

Para qué sirve: Ejecutar efectos secundarios, como llamadas a API, suscripciones o manipulaciones del DOM.

Sintaxis:
```jsx
import React, { useEffect, useState } from 'react';

function Reloj() {
  const [hora, setHora] = useState(new Date().toLocaleTimeString());

  useEffect(() => {
    const timer = setInterval(() => {
      setHora(new Date().toLocaleTimeString());
    }, 1000);

    // Cleanup
    return () => clearInterval(timer);
  }, []); // [] => se ejecuta solo al montar

  return <p>Hora: {hora}</p>;
}
```
3. useContext

Para qué sirve: Acceder a un contexto global sin pasar props manualmente.

Sintaxis:
```jsx
import React, { createContext, useContext } from 'react';

const TemaContext = createContext('claro');

function Boton() {
  const tema = useContext(TemaContext);
  return <button className={tema}>Botón con tema</button>;
}

function App() {
  return (
    <TemaContext.Provider value="oscuro">
      <Boton />
    </TemaContext.Provider>
  );
}
```
4. useRef

Para qué sirve: Guardar una referencia mutable a un elemento del DOM o un valor persistente sin que cause re-render.

Sintaxis:

```jsx
import React, { useRef } from 'react';

function InputFoco() {
  const inputRef = useRef(null);

  const enfocar = () => {
    inputRef.current.focus();
  };

  return (
    <div>
      <input ref={inputRef} placeholder="Escribe algo" />
      <button onClick={enfocar}>Enfocar input</button>
    </div>
  );
}
```
## Notas importantes

Los hooks solo funcionan en componentes funcionales.

No se pueden usar dentro de clases, loops ni condicionales.

Pueden combinarse y anidarse para crear hooks personalizados que reutilicen lógica.

Resumen rápido:

Hook	Para qué sirve
useState	Estado local
useEffect	Efectos secundarios / ciclo de vida
useContext	Acceder a contextos globales
useRef	Referencias mutables / persistentes
