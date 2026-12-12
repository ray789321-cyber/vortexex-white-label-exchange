<div align="center">

# VortexEx — Exchange Cripto White-Label Llave en Mano y Motor Dinámico de Mercado

**Espejo de Mercado Tier-1 + Motor Dinámico Propio + Arquitectura Open-UI — despliega una plataforma Spot y Futuros Perpetuos en 10 idiomas en tu propio VPS Linux en 5 minutos.**

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Español](README.es.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

[![Sandbox Gratuito](https://img.shields.io/badge/FREE_SANDBOX-Probar_Demo_Interactiva-00c896?style=for-the-badge)](https://demo.vortexex.cymru)
[![Sitio Oficial](https://img.shields.io/badge/DESPLEGAR-vortexex.cymru-0ea5e9?style=for-the-badge)](https://vortexex.cymru)
[![Agencias](https://img.shields.io/badge/MAYORISTAS-Telegram_%40ANTolllo-26A5E4?style=for-the-badge)](https://t.me/ANTolllo)

</div>

---

## Sandbox Interactivo en Línea Gratuito (`$0` — Sin Registro)

Prueba el terminal de trading en pantalla dividida y el simulador de mercado para tokens propios directamente en tu navegador (solo sandbox en navegador; no existe paquete descargable de `$0`):

- **Sandbox Pantalla Dividida (`$0`)**: [https://demo.vortexex.cymru](https://demo.vortexex.cymru)
- **Portal Oficial y Entrega Automatizada**: [https://vortexex.cymru](https://vortexex.cymru)
- **Mesa Mayorista para Agencias y Revendedores**: [https://t.me/ANTolllo](https://t.me/ANTolllo)

> **Qué puedes probar en vivo ahora mismo:**
> - Emitir un token personalizado con tu ticker y precio inicial en un clic con relleno histórico instantáneo de velas
> - Inspeccionar gráficos de velas en tiempo real y libro de órdenes de 15 niveles sincronizados con fuentes de mercado Tier-1
> - Probar programación de tendencias multietapa, mechas de milisegundos y Balance Automático de Liquidez Long/Short en Futuros

---

## Arquitectura Competitiva Principal

### 1. Espejo de Mercado Tier-1 + Motor Dinámico de Mercado Propio
Permite a operadores SMB y agencias ofrecer gráficos de velas y profundidad de libro de nivel Tier-1 en **más de 70 pares Spot y Futuros Perpetuos** sin inmovilizar millones en depósitos de liquidez. Combina fuentes de liquidez de grandes mercados con el **Motor Dinámico de Mercado** propietario de VortexEx con **Balance Automático de Liquidez Long/Short en Futuros**, listado de tokens en 1 clic, vista previa de trayectoria de 48 horas y orquestación multietapa.

### 2. Arquitectura Open-UI + Núcleo Cerrado Reforzado
- **Frontend 100% Código Abierto (Open-UI)**: HTML/CSS/JS limpio y editable en las tres interfaces (`frontend`, `frontend_admin`, `frontend_portal_admin`) con **10 idiomas nativos idiomáticos** (`EN`, `ZH-TW`, `ZH-CN`, `JA`, `KO`, `RU`, `VI`, `ES`, `PT`, `TH`). Personaliza marca, estilos y textos libremente sin dependencia de terceros.
- **Núcleo Binario Cerrado Reforzado**: Servicios compilados de ejecución, riesgo y motor de mercado protegidos con verificación criptográfica de licencias Ed25519 y **ventana de gracia sin conexión de 7 días**.

### 3. Aislamiento Comercial de 4 Roles
Diseñado para equipos comerciales reales y operadores externos sin exponer tesorería ni controles críticos:

| Rol | Identificador | Permisos y Aislamiento Estricto |
| :--- | :--- | :--- |
| **Súper Administrador Propietario** | `SUPER_ROOT` | Control total sobre el motor de liquidez, saldos, pools de wallets/`xpub`, parámetros de riesgo, parada de emergencia y cuentas de operadores. |
| **Promotor / Afiliado** | `affiliate` | Enlaces de referido, niveles de comisión, analítica de red y consulta de resultados vía Telegram. |
| **Operador Externo del Sitio** | `SITE_OPERATOR` | **CMS de Portal Visual de 5 Pestañas Guiado por Capturas** (logo, banners, avisos, enlaces, SEO) + **cola aislada de revisión KYC**. Estrictamente **cero acceso** a saldos, wallets o parada del sistema. |
| **Trader** | `user` | Trading Spot y Futuros Perpetuos, depósitos/retiros multirred, analítica de cartera y cambio instantáneo entre 10 idiomas. |

### 4. Derivación de Depósitos `xpub` Solo Lectura (Cero Claves Privadas en VPS)
Admite **derivación automática HD `xpub` solo lectura (Watch-Only)** para generar direcciones únicas de depósito con **cero claves privadas almacenadas en el VPS**, totalmente compatible con pools de wallets manuales.

### 5. Despliegue Docker Autoservicio en 5 Minutos
Despliega en cualquier VPS Ubuntu 22.04 / 24.04 limpio en ~5 minutos mediante instalador Docker automatizado — compatible con **Nodo Único** o **Topología Aislada Dual-Node con WireGuard** (`DLC-C`).

---

## Comparativa Frente a Scripts PHP Heredados

| Característica | Scripts PHP / Laravel Antiguos | VortexEx Commercial Turnkey |
| :--- | :--- | :--- |
| **Tiempo de despliegue** | 2–5 días depurando PHP/Nginx | **~5 minutos** con instalador Docker autoservicio |
| **Mercado y liquidez** | Scrapers inestables y gráficos en blanco | **Espejo de mercado Tier-1** + **Motor Dinámico** con Balance Long/Short en Futuros |
| **Personalización UI** | Plantillas acopladas y difíciles | **100% Open-UI** (3 frontends abiertos) + **Portal CMS visual de 5 pestañas** |
| **Aislamiento de roles** | Un solo login compartido | **Aislamiento comercial de 4 roles** (`SUPER_ROOT`, `affiliate`, `SITE_OPERATOR`, `user`) |
| **Seguridad de depósitos** | Claves privadas expuestas en el servidor | **Derivación HD `xpub` Watch-Only** (cero claves privadas en VPS) + pools manuales |
| **Idiomas** | 1 idioma o traducción automática | **10 idiomas nativos idiomáticos** en trading, admins y bots |
| **Experiencia móvil** | Bloqueos de App Store | Interfaz móvil adaptativa + **DLC-E** PWA pantalla completa y WebClip iOS sin firma |
| **Soberanía de datos** | Dependencia SaaS externa | **100% autoalojado en tu VPS Linux** (1 nodo o 2 nodos WireGuard) |

---

## Plataforma Modular V1 (Base + 6 DLCs Empresariales)

- **V1 Base (`base_exchange`)**: 70+ pares principales con espejo Tier-1, instalador Docker en 5 min, aislamiento de 4 roles, Portal CMS visual de 5 pestañas guiado por capturas, depósitos `xpub` / pool manual, 10 idiomas y **alertas unidireccionales de depósito/retiro en Telegram**.
- **DLC-A — Motor Dinámico de Mercado (`dynamic_engine`)**: Listado de tokens propios en 1 clic, relleno histórico, vista previa de 48h, ondas multietapa, mechas de milisegundos y **Balance Automático de Liquidez Long/Short en Futuros** (también disponible independiente REST + WebSocket).
- **DLC-B — Hub de Retransmisión Kline de Alta Velocidad (`kline_hub`)**: Caché y retransmisión de velas en servidor para eliminar cortes regionales.
- **DLC-C — Aislamiento Dual-Node WireGuard (`dual_wg`)**: Nodo proxy perimetral y nodo núcleo aislados mediante túnel WireGuard cifrado sin puertos públicos de negocio en el núcleo.
- **DLC-D — Bots Interactivos Telegram Ops & Afiliados (`tg_suite`)**: Comandos operativos bidireccionales, control de riesgo de emergencia y consultas para afiliados.
- **DLC-E — PWA Pantalla Completa + iOS WebClip Sin Firma (`pwa_webclip`)**: Instalación en pantalla de inicio con tu marca y generador dinámico Apple `.mobileconfig` sin revisión de App Store.
- **DLC-F — Puerto de Motor de Matching de Alta Frecuencia (`high_freq_matching`)**: Puerto estandarizado de baja latencia para conectar motores externos personalizados.

---

## Precios Comerciales Transparentes (Suscripción Mensual y Compra V1 Vitalicia)

Todos los planes son **licencias de software 100% autoservicio llave en mano** con entrega automática en [https://vortexex.cymru](https://vortexex.cymru).

### Sandbox Gratuito, Promo de Lanzamiento y 3 Niveles de Suscripción Mensual

| Plan | Precio | Módulos y Alcance Incluidos | Actualizaciones y Beneficios V2 |
| :--- | :--- | :--- | :--- |
| **Sandbox en Línea Gratuito** | **`$0`** | Demo interactiva en navegador en [demo.vortexex.cymru](https://demo.vortexex.cymru) *(sin paquete descargable de `$0`)* | Evaluación en vivo |
| **Promo Estacional / Lanzamiento** *(Cuando esté activa)* | **`$99` (1er Mes)** | Alcance del plan Standard (`V1 Base` + alertas TG 1 vía + `DLC-A` + `DLC-B`). Límite **1x por host/dominio**; **100% acreditable a compra vitalicia**. | Actualizaciones L1 de seguridad y estabilidad |
| **Standard Mensual** | **`$399 / mes`** | **V1 Base** nodo único + alertas Telegram unidireccionales + **DLC-A** (Motor Dinámico y Balance de Liquidez) + **DLC-B** (Hub Kline de Alta Velocidad) | Actualizaciones **L1** de seguridad y estabilidad |
| **Pro Mensual** | **`$699 / mes`** | Todo Standard + **DLC-D** (Bots Interactivos Telegram Ops y Afiliados) + **DLC-E** (PWA Pantalla Completa + iOS WebClip) | Actualizaciones **L2** de crecimiento + **50% dto. en V2 DLCs** |
| **Flagship VIP Mensual** | **`$999 / mes`** | **Los 7 Módulos V1** (añade **DLC-C** Aislamiento WireGuard Dual-Node + **DLC-F** Puerto de Matching de Alta Frecuencia) | **L3 VIP Season Pass**: todos los **V2 DLCs futuros desbloqueados automáticamente** durante la suscripción activa + soporte prioritario en documentación |

### Compra Vitalicia V1 (`$2,800` Base / `$8,100` V1 All-In)

Licencia permanente autoalojada con **1 reasignación gratuita de servidor cada 180 días** (reasignación anticipada instantánea: **`$200`**):

| Módulo / Paquete V1 | Precio Vitalicio | Notas |
| :--- | :--- | :--- |
| **V1 Base Exchange (`base_exchange`)** | **`$2,800`** | Exchange núcleo, Open-UI, 4 roles, `xpub`, alertas TG 1 vía |
| **DLC-A (`dynamic_engine`)** | **`$1,500`** *(o **`$800`** independiente)* | Complemento integrado (`$1,500`) o motor REST+WS independiente (`$800`) |
| **DLC-B (`kline_hub`)** | **`$600`** | Hub de Retransmisión Kline de Alta Velocidad |
| **DLC-C (`dual_wg`)** | **`$900`** | Aislamiento Dual-Node WireGuard |
| **DLC-D (`tg_suite`)** | **`$500`** | Bots Interactivos Telegram Ops & Afiliados |
| **DLC-E (`pwa_webclip`)** | **`$600`** | PWA Pantalla Completa + iOS WebClip Sin Firma |
| **DLC-F (`high_freq_matching`)** | **`$1,200`** | Puerto de Motor de Matching de Alta Frecuencia |
| **Paquete Vitalicio V1 All-In** | **`$8,100`** | Los 7 Módulos V1 desbloqueados permanentemente |

### Hoja de Ruta V2 DLC (Próximamente)
- **Staking / Earn DLC** — Bóvedas de rendimiento flexibles y a plazo fijo
- **Options DLC** — Módulo de opciones de ciclo corto y estándar
- **New Chain Scanners** — Escáneres automáticos ampliados para nuevas redes
- *Política de acceso*: **Desbloqueo automático** para suscriptores activos de **`$999/mes` Flagship VIP**; **50% de descuento** para **`$699/mes` Pro**; complementos opcionales a la carta para propietarios de **V1 Lifetime Buyout**.

---

## Despliegue Autoservicio en 5 Minutos y Garantía OPSEC

1. Selecciona tu plan en [https://vortexex.cymru](https://vortexex.cymru) y completa la liquidación automática en 6 redes (TRC20 / ERC20 / BEP20 / Solana / Polygon / Arbitrum).
2. Recibe al instante tu clave `LIC-XXXXX`, enlace de descarga firmado por 24 horas (verificado con SHA-256) y comando Docker de 3 líneas para Ubuntu 22.04 / 24.04 VPS.
3. **Software 100% Autoservicio**: Cero puertas traseras, nunca solicitamos acceso SSH, contraseñas de base de datos ni claves privadas. Rutas de administración aleatorias (`/admin` y `/console` devuelven `404`) y ventana de gracia sin conexión Ed25519 de 7 días.

**Agencias y revendedores**: Personaliza el frontend 100% Open-UI bajo tu propia marca con licencias mayoristas y canales rápidos de reasignación en [@ANTolllo](https://t.me/ANTolllo).

<details>
<summary>Temas relacionados</summary>

`exchange cripto marca blanca` · `crear tu propio exchange` · `plataforma de trading docker` · `balance de liquidez futuros` · `depósitos xpub sin clave privada` · `exchange open-ui`

</details>
