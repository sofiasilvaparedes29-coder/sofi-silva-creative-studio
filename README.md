# Mi sitio: paquete de inicio

Astro 7 + Tailwind CSS 4 + Motion 14, con estilo brutalista, tipografías locales y un agente (Cline) que ya sabe cómo trabajar en este proyecto.
Las instrucciones están en los PDF de la clase: **Manual de entorno** y **Ejercicio de la clase**.

## Arrancar

```bash
npm install
npm run dev
```

Abre http://localhost:4321 en Chrome. Si ves **"Plantilla lista"** con el fondo hueso y las tarjetas aparecen al bajar, el entorno funciona.

## Comandos

| Comando | Qué hace |
| --- | --- |
| `npm run dev` | Sitio en vivo en http://localhost:4321 |
| `npm run verificar` | Formatea, revisa tipos y compila (Cline lo usa al terminar cada tarea) |
| `npm run build` | Genera la versión final en `dist/` |

## Dónde va cada cosa

```
src/
├─ pages/index.astro        página: solo ordena secciones
├─ components/              una sección = un componente
│  └─ ui/                   piezas reutilizables (Boton, Seccion)
├─ assets/                  tus fotos (aquí va mi-foto.jpg)
└─ styles/global.css        colores, tipografías y sombras (tokens)
```

Las reglas que sigue Cline están en `.clinerules/`. No las borres.
