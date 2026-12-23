<div align="center">

<img src="docs/media/logo.webp" alt="The Nexus Battles VI" width="420" />

# 🏆 Nexus Battles VI — Tournament

**Torneos de ocho equipos con doble eliminación: perder una vez no te deja fuera.**

<img src="https://img.shields.io/badge/NestJS-11-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS 11" />
<img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5.9" />
<img src="https://img.shields.io/badge/PostgreSQL-datos-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL datos" />
<img src="https://img.shields.io/badge/Pruebas-44%20archivos-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Pruebas 44 archivos" />
<img src="https://img.shields.io/badge/Licencia-MIT-F2C14E?style=for-the-badge" alt="Licencia MIT" />

<img src="docs/media/demo.gif" alt="Inscripción del equipo Centinelas del Nexus y llaves de ganadores y perdedores" width="800" />

[🎯 Qué hace](#-qué-hace) · [🧱 Arquitectura](#-arquitectura) · [🪜 Llaves](#-las-llaves) · [🔧 Cómo se hizo](#-cómo-se-hizo) · [🚀 Pruébalo](#-pruébalo-en-tu-equipo) · [🇺🇸 English](#-english)

</div>

---

## 🎯 Qué hace

Tournament organiza la competencia: inscribe equipos, cobra la entrada, arma las llaves, pide las batallas a Combat y reparte los premios.

|                       |                                                                     |
| --------------------- | ------------------------------------------------------------------- |
| 👥 **Modalidades**    | Individual, dúo o trío: 8, 16 o 24 jugadores                        |
| ✅ **Consentimiento** | Cada integrante acepta participar; nadie queda inscrito sin saberlo |
| 🎟️ **Entrada**        | Gratis, con créditos o con pago simulado                            |
| 🗂️ **Llaves**         | Doble eliminación con 14 combates                                   |
| ⏱️ **Inactividad**    | Tras 30 minutos sin actividad se cierra y devuelve las entradas     |
| 📺 **Transmisión**    | Vista en vivo y enlaces externos                                    |
| 🥇 **Premios**        | Créditos y épicas para los campeones                                |

<table>
<tr>
<td align="center" width="50%"><img src="docs/media/llaves.webp" alt="Llaves del torneo" /><br /><sub>Llaves de ganadores y perdedores</sub></td>
<td align="center" width="50%"><img src="docs/media/batalla.webp" alt="Batalla 3 contra 3 en la arena" /><br /><sub>Cada cruce se juega en Combat</sub></td>
</tr>
</table>

<sub>Las pantallas son de [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web), grabadas con datos de prueba.</sub>

## 🧱 Arquitectura

Clean + Hexagonal: el dominio no conoce NestJS ni la base de datos, y ESLint lo comprueba en cada PR.

```mermaid
flowchart LR
  web["🎮 Web"] -->|"HTTP + token"| entrada
  subgraph srv["🏆 Tournament"]
    direction LR
    entrada["Adaptadores<br/>de entrada"] --> casos["Casos de uso"] --> dominio["Dominio<br/>equipo, llave, premio"]
    casos --> salida["Adaptadores<br/>de salida"]
  end
  salida --> base[("PostgreSQL")]
  salida -->|"integrantes activos"| acc["🔐 Account"]
  salida -->|"entradas y premios"| wal["💰 Wallet"]
  salida -->|"salas y resultados"| comb["⚔️ Combat"]
  salida -->|"héroes y épicas"| inv["🎒 Player-Inventory"]
```

- El **octavo cupo lo gana un solo equipo**, aunque dos confirmen a la vez. El que pierde la carrera no paga.
- Un jugador **no puede estar en dos equipos** del mismo torneo.
- La llave publicada **no cambia**.
- Un premio se entrega una sola vez, aunque se reintente.

## 🪜 Las llaves

Son 14 combates: del E1 al E13 y la final. Quien pierde en la llave de ganadores baja a la de perdedores; quien pierde ahí, sale.

```mermaid
flowchart LR
  a["8 equipos"] --> g["Llave de<br/>ganadores"]
  g -->|"pierde"| p["Llave de<br/>perdedores"]
  g -->|"gana"| f["🏆 Final"]
  p -->|"gana"| f
  p -->|"pierde"| x["Eliminado"]
```

La final se juega **una sola vez**: no hay segunda final si gana quien viene de la llave de perdedores.

## 🔧 Cómo se hizo

Nació en el tercer sprint como trabajo conjunto de **Team Beta** y **Team Gama**. En dos semanas pasó de un andamiaje vacío a jugar torneos completos con batallas reales.

**Lo que se complicó**

- **Ganar y no avanzar.** Una batalla terminaba, pero el ganador no pasaba a la siguiente ronda: la base comparaba el resumen de Tournament con el resultado completo de Combat, y nunca eran iguales.
- **Un torneo de prueba bloqueó el calendario.** Una regla exigía 91 días entre torneos y no existía forma de cancelar uno. Un solo torneo de prueba impedía crear otro hasta enero. La regla se eliminó y se añadió el cierre.
- **Torneos que nunca terminaban.** Si un equipo desaparecía, la competencia quedaba congelada con el dinero dentro. Ahora se cierra sola y devuelve cada entrada a quien la pagó.

## 🚀 Pruébalo en tu equipo

Necesitas **Node.js 24**. Por defecto guarda en memoria, así que no hace falta Docker ni base de datos:

```bash
git clone https://github.com/Dabji/Nexus-Battle-Tournament.git
cd Nexus-Battle-Tournament
npm ci
npm run build
npm start
```

|                             |                                            |
| --------------------------- | ------------------------------------------ |
| Documentación de la API     | <http://localhost:3010/api/docs>           |
| Estado del servicio         | <http://localhost:3010/api/health/ready>   |
| Torneos (vacíos al empezar) | <http://localhost:3010/api/v1/tournaments> |

Puedes explorar la API y crear torneos. Para jugarlos necesita [Account](https://github.com/Dabji/Nexus-Battle-Account) y [Combat](https://github.com/Dabji/Nexus-Battle-Combat).

<details>
<summary><b>🧪 Pruebas</b></summary>

```bash
npm run test:unit
npm run test:integration
npm run test:coverage   # falla por debajo del 80 %
npm run test:db         # PostgreSQL real con Testcontainers; requiere Docker
```

</details>

<details>
<summary><b>📁 Estructura</b></summary>

```text
src/
├── domain/          Inscripción, llaves y premios, sin dependencias
├── application/     Casos de uso y puertos
├── adapters/        HTTP, PostgreSQL y clientes de otros servicios
└── infrastructure/  Configuración, migraciones, salud y arranque
```

</details>

## 📖 Documentación

- [Guía técnica](docs/guia-tecnica.md): contratos, configuración y detalle de cada historia
- [Arquitectura](docs/architecture.md) · [Torneos v2](docs/torneos-v2.md) · [Torneos v3](docs/torneos-v3-implementation.md)
- [Cierre y devoluciones](docs/tournament-recovery.md) · [Transmisión](docs/hu-79-81-broadcast.md) · [Verificación](docs/hu-85-verificacion.md)
- [🎓 Aprende con este repositorio](LEARN.md) · [Cómo contribuir](CONTRIBUTING.md) · [Seguridad](SECURITY.md) · [Cambios](CHANGELOG.md)

## 🧩 Parte de Nexus Battles VI

|     | Repositorio                                                                | Qué hace                                   | Datos / tecnología |
| --- | -------------------------------------------------------------------------- | ------------------------------------------ | ------------------ |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | La aplicación: todo lo que ve el jugador   | React              |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Registro, sesión, roles y sanciones        | PostgreSQL         |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Héroes, equipamiento, cofres e inventario  | MongoDB            |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Productos, habilidades y su administración | MongoDB            |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Carrito, pedidos y pago simulado           | PostgreSQL         |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Batallas por turnos, chat e IA de combate  | MongoDB            |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Misiones, dificultades y recompensas       | PostgreSQL         |
| 🏆  | **Tournament** ← estás aquí                                                | Torneos de doble eliminación               | PostgreSQL         |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Subastas, pujas y puja automática          | PostgreSQL         |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Créditos, reservas y apuestas              | PostgreSQL         |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comentarios, reseñas y moderación          | PostgreSQL         |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | Avisos en la campana y correos             | MongoDB            |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | Asistente propio en Python, sin LLM        | PostgreSQL         |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS con Terraform, ADR y despliegue        | Terraform          |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, historias de usuario y Scrum      | GitHub Projects    |

## 👥 Quiénes lo construyeron

<table>
<tr>
<td align="center" width="140"><a href="https://github.com/Dabji"><img src="https://github.com/Dabji.png?size=120" width="64" alt="Dabji" /><br /><sub><b>Dabji</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/mateo181230-cmyk"><img src="https://github.com/mateo181230-cmyk.png?size=120" width="64" alt="mateo181230-cmyk" /><br /><sub><b>mateo181230-cmyk</b></sub></a><br /><sub>Team Beta</sub></td>
<td align="center" width="140"><a href="https://github.com/xocamacho"><img src="https://github.com/xocamacho.png?size=120" width="64" alt="xocamacho" /><br /><sub><b>xocamacho</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/guishe2207"><img src="https://github.com/guishe2207.png?size=120" width="64" alt="guishe2207" /><br /><sub><b>guishe2207</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/josemora090525"><img src="https://github.com/josemora090525.png?size=120" width="64" alt="josemora090525" /><br /><sub><b>josemora090525</b></sub></a><br /><sub>Team Alfa</sub></td>
</tr>
</table>

<sub>Según el historial de este repositorio. El equipo completo, de 18 personas, está en [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web#-equipo).</sub>

## 📄 Licencia

Código bajo [licencia MIT](LICENSE). Proyecto académico de la Universidad Pontificia Bolivariana (UPB). El arte y la marca que aparecen en las capturas se rigen por el [inventario de recursos de Web](https://github.com/Dabji/Nexus-Battle-Web/blob/main/docs/assets/inventario-activos.md).

---

<div align="center">

## 🇺🇸 English

</div>

**Tournament** runs double-elimination competitions in Nexus Battles VI: eight teams of one, two or three players, 14 matches and a single final.

- **Consent first:** every teammate accepts before the team is registered.
- **Race-proof seats:** the eighth slot goes to one team only, and the losing one is never charged.
- **An immutable bracket** once published.
- **No stuck tournaments:** after 30 idle minutes it closes and refunds the entries.
- **Clean + Hexagonal**, 44 test files and an 80% coverage floor.

**Run it:** `npm ci && npm run build && npm start` with Node.js 24. It stores data in memory by default; API docs at <http://localhost:3010/api/docs>.

<details>
<summary><b>All 15 repositories</b></summary>

|     | Repository                                                                 | What it does                            | Data / tech     |
| --- | -------------------------------------------------------------------------- | --------------------------------------- | --------------- |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | The app: everything the player sees     | React           |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Sign-up, sessions, roles and sanctions  | PostgreSQL      |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Heroes, gear, chests and inventory      | MongoDB         |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Products, skills and their back office  | MongoDB         |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Cart, orders and simulated checkout     | PostgreSQL      |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Turn-based battles, chat and combat AI  | MongoDB         |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Missions, difficulties and rewards      | PostgreSQL      |
| 🏆  | **Tournament** ← you are here                                              | Double-elimination tournaments          | PostgreSQL      |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Auctions, bids and auto-bid             | PostgreSQL      |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Credits, holds and stakes               | PostgreSQL      |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comments, reviews and moderation        | PostgreSQL      |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | In-app alerts and emails                | MongoDB         |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | In-house Python assistant, no LLM       | PostgreSQL      |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS with Terraform, ADRs and deployment | Terraform       |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, user stories and Scrum         | GitHub Projects |

</details>

Code under the [MIT License](LICENSE). Academic project of the Universidad Pontificia Bolivariana (UPB).
