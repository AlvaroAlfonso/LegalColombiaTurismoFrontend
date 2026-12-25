# Legal Colombia Turismo

Interfaz de una plataforma que conecta turistas con prestadores de servicios turísticos en Colombia y muestra la documentación legal de cada uno.

![Página de inicio de Legal Colombia Turismo](docs/inicio.webp)

## Qué incluye

- Registro e inicio de sesión para turistas y prestadores.
- Un panel distinto para turista, prestador y empresa. Cada ruta comprueba el rol antes de abrirse.
- Servicios, empleados, reseñas y perfil público del prestador.
- Formularios validados con esquemas antes de enviar los datos.

## Cómo está hecho

React 19, Vite, React Router, React Hook Form, Zod y Axios.

```
frontend/src/
  api/          Cliente HTTP y llamadas a la API
  components/   Tarjetas, formularios y rutas protegidas
  context/      Sesión del usuario
  pages/        Pantallas
  schemas/      Reglas de validación con Zod
```

Un solo cliente de Axios agrega el token a cada petición. Si la sesión vence, borra los datos locales y devuelve al inicio de sesión.

## Ejecutar en local

```bash
cd frontend
npm ci
npm run dev
```

Para iniciar sesión necesitas la API de Django. Copia `.env.example` como `.env` e indica su dirección en `VITE_API_BASE_URL`. Sin ella solo funcionan las páginas informativas.

## Equipo

Proyecto de tres personas, según el historial del repositorio:

- **[AlvaroAlfonso](https://github.com/AlvaroAlfonso):** estructura inicial, páginas de acceso, registro y prestadores, formularios y esquemas de validación.
- **[Java2112](https://github.com/Java2112):** páginas para turistas y detalle de los servicios.
- **Steven Serna:** conexión con la API, sesión y rutas protegidas.
