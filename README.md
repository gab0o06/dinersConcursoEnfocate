<div align="center">
  <img src="./assets/images/LogoEcoClub.svg" alt="EcoClub Logo" width="160" />
  <h1>🌱 EcoClub × Diners Club (BLU)</h1>
  <p><strong>Convierte acciones sostenibles cotidianas en EcoPoints canjeables dentro de BLU.</strong></p>
  <p>Prototipo funcional para el concurso <strong>Diners Club Ecuador</strong> · iOS, Android y Web</p>

  <p>
    <img src="https://img.shields.io/badge/Expo-SDK%2057-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo SDK 57" />
    <img src="https://img.shields.io/badge/React%20Native-0.86-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React Native 0.86" />
    <img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Zustand-State-443E38?style=for-the-badge" alt="Zustand" />
    <img src="https://img.shields.io/badge/pnpm-Package%20Manager-F69220?style=for-the-badge&logo=pnpm&logoColor=white" alt="pnpm" />
  </p>
</div>

---

## 🌍 ¿Qué es EcoClub?

**EcoClub** es un módulo integrado dentro de **BLU** (la app móvil de Diners Club Ecuador) diseñado para profesionales de 24 a 40 años en Quito con tarjeta Diners activa. El sistema mide automáticamente la huella de carbono estimada de los consumos con tarjeta y recompensa los hábitos sostenibles con **EcoPoints** canjeables.

> **💡 Modelo Financiero Autosostenible:** El costo para el banco es 100 % variable. El valor que un usuario puede canjear nunca supera un porcentaje controlado de la comisión de intercambio (_interchange fee_) que ese mismo usuario generó.

### Arquitectura de Experiencia en 3 Capas

| Capa       | Nombre                | Qué hace                                                                                                    | ¿Requiere acción del usuario?    |
| :--------- | :-------------------- | :---------------------------------------------------------------------------------------------------------- | :------------------------------- |
| **Capa 0** | **Medición Pasiva**   | Calcula el score de CO₂ a partir del código MCC de cada transacción y acumula puntos retroactivos.          | ❌ No _(Anzuelo de adquisición)_ |
| **Capa 1** | **Retos Activos**     | Suma puntos mediante **Km Verdes** (Strava), **ReciVeci** (reciclaje) y **Metro Diners** (recargas).        | ✅ Sí, voluntario                |
| **Capa 2** | **Canje y Comunidad** | Permite redimir puntos en BLU, participar en temporadas y usar cupones en el directorio de **Eco-Aliados**. | ✅ Sí, tras registrarse          |

---

## 📱 Pantallas y Demo Visual

> **Nota:** El pitch interactivo se publica automáticamente en `/pitch.html` en cada despliegue web (fuente: `mejoras/pitchFinal.html`).

### 🎥 Flujo Principal (Demo)

![Demo Interactivo EcoClub](./assets/demo.gif)

### 🖼️ Vistas de la Aplicación

<div align="center">

|                           Home BLU (Capa 0)                            |                                 Dashboard EcoClub                                  |                           Reto Km Verdes (Strava)                            |
| :--------------------------------------------------------------------: | :--------------------------------------------------------------------------------: | :--------------------------------------------------------------------------: |
| <img src="./assets/screenshots/home.png" width="240" alt="Home BLU" /> | <img src="./assets/screenshots/ecoclub.png" width="240" alt="Dashboard EcoClub" /> | <img src="./assets/screenshots/km-verdes.png" width="240" alt="Km Verdes" /> |

|                         Pago con EcoPoints en BLU                          |                             Catálogo de Recompensas                              |                            Directorio Eco-Aliados B2B                            |
| :------------------------------------------------------------------------: | :------------------------------------------------------------------------------: | :------------------------------------------------------------------------------: |
| <img src="./assets/screenshots/pago-blu.png" width="240" alt="Pago BLU" /> | <img src="./assets/screenshots/recompensas.png" width="240" alt="Recompensas" /> | <img src="./assets/screenshots/eco-aliados.png" width="240" alt="Eco-Aliados" /> |

</div>

---

## ✨ Características Principales

- **🔍 Capa 0 «Descubierto»:** Cálculo pasivo de huella de CO₂ y puntos retroactivos desde el historial de consumos Diners, con activación en un clic.
- **🏆 Retos Sostenibles Integrados:**
  - **🚴 Km Verdes:** Conexión real con **Strava OAuth** que otorga `5 pts/km` (meta mensual de `35 km`).
  - **♻️ ReciVeci:** Registro de entregas de reciclaje con `20 pts/kg` (meta mensual de `50 kg`).
  - **🚇 Metro Diners:** Bonificación de `50 pts` por recarga de transporte, hasta `10 recargas` bonificadas al mes.
- **🎖️ Sistema de Niveles Dinámico:** Progresión por racha de actividad: **Descubierto → Activado → Constante → Verde → Guardián** (`45 / 90 / 180` días activos), con reglas de degradación gradual.
- **⚙️ Motor Financiero y Reglas de Negocio:** Topes de canje dinámicos por nivel (`40 % – 55 %`), multiplicador **Top-of-Wallet (`×1.5`)** al superar `$200` de gasto mensual, clasificación por bandas (`A / B / C`) y caducidad **FIFO a 90 días**.
- **💳 Pago Directo en BLU:** Redención de EcoPoints como descuento directo en el estado de cuenta (`100 pts = $0.50`, mínimo `200 pts`).
- **🎁 Recompensas y Millas:** Catálogo de beneficios sostenibles, conversión a **Millas Diners** (`300 pts = 1 milla`) y bono predial.
- **🤝 Eco-Aliados B2B:** Directorio con búsqueda, filtros por categoría, planes comerciales (_Premium_, _Destacado_, _Básico_), cálculo de distancia y generación de cupón QR simulado.
- **☀️ Temporadas Temáticas:** Banner activo de **«Verano Verde 2026»** con multiplicadores especiales por categoría MCC.
- **📊 Historial y Trazabilidad:** Desglose de puntos por lotes activos, origen de transacción y días restantes antes de expiración FIFO.
- **🧭 Modo Presentación y Tour:** Tour interactivo guiado y marco móvil en vista _desktop_ optimizado para demostraciones y defensas del proyecto.

> Todos los parámetros financieros, topes y multiplicadores están centralizados en `src/config/ecoclub.config.ts`.

---

## 🛠️ Stack Tecnológico

- **Framework Principal:** [Expo SDK 57](https://expo.dev/) + [React Native 0.86](https://reactnative.dev/) + [React 19](https://react.dev/)
- **Lenguaje:** [TypeScript](https://www.typescriptlang.org/)
- **Enrutamiento:** [Expo Router](https://docs.expo.dev/router/introduction/) (_Typed Routes_)
- **Gestión de Estado:** [Zustand](https://zustand-demo.pmnd.rs/) (`useEcoStore.ts`)
- **Animaciones y UI:** React Native Reanimated + componentes modulares personalizados
- **Almacenamiento Seguro:** `expo-secure-store` (iOS/Android) y `localStorage` (Web)
- **Gestor de Paquetes y Testing:** `pnpm` + `node:test` nativo

---

## 📂 Estructura del Proyecto

```text
ecoclub/
├── assets/
│   ├── images/            # Logos (LogoEcoClub.svg) e íconos de la app
│   └── screenshots/       # Capturas de pantalla y demo.gif para documentación
├── mejoras/               # Documentación del pitch (pitchFinal.html)
├── scripts/
│   └── test-engine.mjs    # Suite de pruebas unitarias del motor financiero
└── src/
    ├── app/
    │   └── (tabs)/        # Navegación principal: home, wallet, menu
    │       └── ecoclub/   # Módulos: index, km-verdes, reciveci, metro,
    │                      #          recompensas, pago-blu, eco-aliados
    ├── components/        # Tarjetas, carrusel de retos, banner de temporada, tour guiado
    ├── config/            # ecoclub.config.ts (reglas de negocio) y tourSteps.ts
    ├── data/mock/         # Datos simulados de usuario, temporadas y Eco-Aliados
    ├── hooks/             # useEcoClub.ts
    ├── lib/               # Lógica de niveles, temporadas, cálculo CO₂ y storage
    ├── services/          # ecoPointsEngine.ts (motor FIFO/topes) y mccScoring.ts
    └── store/             # useEcoStore.ts (estado global con Zustand)
```

---

## 🚀 Requisitos Previos e Instalación

### Requisitos

- **Node.js** `v20+`
- **pnpm** instalado globalmente (`npm install -g pnpm`)

### Pasos de Instalación

1. **Clonar el repositorio e instalar dependencias:**

   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd ecoclub
   pnpm install
   ```

2. **Configurar variables de entorno (opcional, solo para Km Verdes):**

   ```bash
   cp .env.example .env
   ```

3. **Iniciar el servidor de desarrollo:**

   ```bash
   pnpm start
   ```

   La versión web estará disponible en `http://localhost:8081`.

### 📜 Scripts Disponibles

| Comando                       | Descripción                                                                            |
| :---------------------------- | :------------------------------------------------------------------------------------- |
| `pnpm start` / `pnpm web`     | Inicia el servidor de desarrollo de Expo en modo web (`localhost:8081`).               |
| `pnpm tunnel`                 | Genera una URL pública con código QR para probar directamente en dispositivos físicos. |
| `pnpm android` / `pnpm ios`   | Compila y ejecuta el proyecto en emulador o dispositivo nativo local.                  |
| `pnpm build:web`              | Exporta la aplicación web estática hacia la carpeta `dist/`.                           |
| `pnpm serve` / `pnpm preview` | Sirve la compilación estática `dist/` localmente en `http://localhost:3000`.           |
| `pnpm test`                   | Ejecuta las 7 pruebas del motor financiero con `node:test`.                            |
| `pnpm lint` / `pnpm format`   | Ejecuta validación de código con ESLint y formateo con Prettier.                       |

---

## 🔐 Variables de Entorno

La única integración externa del proyecto es **Strava OAuth** (utilizada en `km-verdes.tsx`). El proyecto no depende de Firebase, Resend ni bases de datos externas. Sin estas variables, toda la aplicación funciona normalmente, exceptuando la vinculación real con Strava.

```env
EXPO_PUBLIC_STRAVA_CLIENT_ID=tu_client_id_de_strava
EXPO_PUBLIC_STRAVA_CLIENT_SECRET=tu_client_secret_de_strava
```

- Los tokens `access_token` y `refresh_token` se gestionan dinámicamente tras el flujo OAuth y se persisten en `expo-secure-store` (o `localStorage` en web), por lo que **no** deben definirse en `.env`.

> **⚠️ Nota de Seguridad (Arquitectura MVP):** Al usar el prefijo `EXPO_PUBLIC_*`, las credenciales se empaquetan en el bundle del cliente. Esta es una decisión deliberada para el alcance del prototipo/concurso. En un entorno productivo, el intercambio del `code` OAuth por el `access_token` debe delegarse a un **backend proxy** y las credenciales de build deben gestionarse mediante `eas secret`.

---

## 🧪 Pruebas y Despliegue

### Pruebas Unitarias

```bash
pnpm test
```

Ejecuta **7 pruebas automatizadas** mediante `node:test` que validan:

1. Scoring de huella de CO₂ por código MCC.
2. Topes máximos de canje por nivel de usuario.
3. Clasificación por bandas de consumo (`A`, `B`, `C`).
4. Activación del multiplicador _Top-of-Wallet_ (`×1.5`).
5. Bonificación adicional por bajo carbono.
6. Transición y degradación de niveles.
7. Descuento y expiración de lotes bajo lógica **FIFO (90 días)**.

### Despliegue Web y Móvil

- **Web (Vercel / Netlify):** El repositorio incluye `vercel.json` y `netlify.toml` preconfigurados para exportar la app a `dist/` y publicar el pitch interactivo en `dist/pitch.html`.
- **Móvil (EAS Build):** Los perfiles de compilación (`development`, `preview`, `production`) están definidos en `eas.json`.

---

## 🗺️ Hoja de Ruta (Mejoras Futuras 📈)

Próximas iteraciones planteadas para la evolución del prototipo:

- [ ] **Notificaciones Push Inteligentes (`expo-notifications`):** Alertas semanales al acercarse al umbral _Top-of-Wallet_ y sugerencias de autorecarga de Metro (máximo 1 notificación semanal, configurables y silenciables).
- [ ] **Ranking Grupal de Temporada:** Tablas de clasificación (_leaderboards_) colaborativas por empresas, familias, equipos o universidades.
- [ ] **Backend Proxy para Strava OAuth:** Mover el intercambio de tokens al servidor para eliminar `EXPO_PUBLIC_STRAVA_CLIENT_SECRET` del cliente y migrar los secretos de `eas.json` a EAS Secrets.
- [ ] **Calibración con Datos Reales:** Ajustar las tasas de comisión por MCC y factores de emisión con métricas reales de Diners Club Ecuador.
- [ ] **Sincronización de Constantes en Tests:** Importar directamente `src/config/ecoclub.config.ts` en `scripts/test-engine.mjs` para evitar duplicación de constantes.

---

## 📄 Licencia

Consulta el archivo [`LICENSE`](./LICENSE) para más detalles.
