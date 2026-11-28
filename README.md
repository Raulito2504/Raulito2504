<div align="center">

<img src="./assets/hero.svg" width="100%" alt="Terminal: Raúl Antonio Arias Rafael, Full Stack Developer en Cancún. Stack React, Next.js, TypeScript, Node.js, Express y PostgreSQL. Carbuster en producción.">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Raúl_Arias-0D1117?style=flat-square&logo=linkedin&logoColor=0A66C2)](https://www.linkedin.com/in/raul-antonio-arias-rafael-91752229a)
[![Email](https://img.shields.io/badge/Email-raulariasrafael%40gmail.com-0D1117?style=flat-square&logo=gmail&logoColor=white)](mailto:raulariasrafael@gmail.com)
[![Carbuster](https://img.shields.io/badge/En_producción-rentadecarrosencancun.mx-0D1117?style=flat-square&logo=googlechrome&logoColor=3FB950)](https://rentadecarrosencancun.mx)
![Ubicación](https://img.shields.io/badge/Cancún,_México-0D1117?style=flat-square&logo=googlemaps&logoColor=white)

</div>

## Sobre mí

Desarrollador Full Stack. Diseñé, construí y desplegué **yo solo** un sistema integral de renta de autos que hoy opera en producción para un cliente real. Me interesa la arquitectura en capas, la seguridad de APIs y escribir código que otra persona pueda mantener.

Estudio **Ingeniería en Desarrollo y Gestión de Software** en la UT Cancún (egreso: mayo 2027) y busco un rol **Full Stack o Backend**.

---

## Caso de estudio: Carbuster

<img src="./assets/metrics.svg" width="100%" alt="~200 endpoints REST, 29 tablas en PostgreSQL, 22 módulos del panel administrativo, sitio público bilingüe ES/EN.">

Sistema de gestión para una empresa de renta de autos en Cancún: reservas en línea, contratos con firma digital, tarifas por temporada, flota y métricas del negocio. Empezó como mis estadías profesionales (mayo 2025) y el cliente me contrató para concluirlo (abril 2026). El código es propiedad del cliente, por eso el repositorio es privado.

### Arquitectura

```mermaid
flowchart LR
    W["Sitio público<br/>Next.js · ES/EN"]
    A["Panel administrativo<br/>React + TypeScript"]

    subgraph API["API REST · Node.js + Express"]
        direction TB
        R["Rutas"] --> M["Middlewares<br/>JWT · RBAC · validación · rate limit"]
        M --> C["Controladores"] --> S["Servicios"] --> RP["Repositorios + mappers"]
    end

    W -- "HTTPS + Cloudflare Turnstile" --> API
    A -- "JWT en cookie httpOnly" --> API
    RP --> DB[("PostgreSQL<br/>Railway")]
    S --> CL["Cloudinary<br/>imágenes y PDFs"]
    S --> BR["Brevo<br/>correo transaccional"]
    S --> PD["Puppeteer + Handlebars<br/>contratos PDF"]
```

### Decisiones técnicas

| Problema | Solución |
|---|---|
| Separar reglas de negocio del acceso a datos | Arquitectura en capas con patrón **Repository** y **Data Mapper** |
| Proteger una API pública y un panel interno | JWT en cookies httpOnly, **RBAC** de 3 roles, rate limiting por ruta, Helmet y Cloudflare Turnstile; corrección de un **IDOR** |
| Contratos con validez y trazabilidad | Firma táctil con **hash SHA-256**, guardado en Cloudinary con compensación (**Saga**) si la subida falla |
| Entregar el contrato al cliente sin pasos manuales | PDF generado con Puppeteer + Handlebars y envío automático con Brevo |
| Estado del servidor en el panel | TanStack Query con invalidación de caché después de cada mutación |

**Despliegue:** API y PostgreSQL en Railway, frontends en Netlify y dominio propio con SSL.

---

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=react,nextjs,ts,js,tailwind,vite" alt="React, Next.js, TypeScript, JavaScript, Tailwind CSS, Vite"><br>
  <img src="https://skillicons.dev/icons?i=nodejs,express,nestjs,postgres,mysql,py" alt="Node.js, Express, NestJS, PostgreSQL, MySQL, Python"><br>
  <img src="https://skillicons.dev/icons?i=git,github,netlify,cloudflare,vscode" alt="Git, GitHub, Netlify, Cloudflare, VS Code">
</p>

---

## Otros proyectos

| Proyecto | Qué es | Stack |
|---|---|---|
| [**FitBack API**](https://github.com/Raulito2504/FitBack) | API REST para app de fitness: JWT (registro, login, refresh), validación con Joi, arquitectura modular | Node.js · Express · PostgreSQL |
| [**TimeBoxing**](https://github.com/Raulito2504/TimeBoxingARaf) | App de gestión de tiempo con backend y frontend separados | NestJS · React |
| [**Pokédex Compose**](https://github.com/Raulito2504/PokedexComposeAntonio91) | App Android con UI declarativa | Kotlin · Jetpack Compose |

---

## Formación

- **Ingeniería en Desarrollo y Gestión de Software**, UT Cancún · 2025 – 2027 (en curso)
- **TSU en Tecnologías de la Información, área Desarrollo de Software Multiplataforma**, UT Cancún · 2023 – 2025
- **Cisco Networking Academy:** Data Analytics Essentials (2026), JavaScript Essentials 2 (2024), CCNAv7: Switching, Routing, and Wireless Essentials (2024)

<div align="center">
<br>

¿Tienes un proyecto o una vacante? **[raulariasrafael@gmail.com](mailto:raulariasrafael@gmail.com)**

</div>
