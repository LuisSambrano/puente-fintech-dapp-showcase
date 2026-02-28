<div align="center">
  <img src="./apps/web/public/images/logo.png" alt="Puente" width="200" />

# Puente Fintech DApp: Sistema P2P de Remesas

[🇺🇸 English](README.md) | [🇵🇹 Português](README.pt.md)

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js" alt="Next.js" />
  <img src="https://img.shields.io/badge/TypeScript-Strict-blue?style=for-the-badge&logo=typescript" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Celo-Blockchain-FCFF52?style=for-the-badge&logo=celo&logoColor=black" alt="Celo" />
  <img src="https://img.shields.io/badge/Supabase-Database-green?style=for-the-badge&logo=supabase" alt="Supabase" />
</p>

</div>

## 🏛️ Resumen del Proyecto

Este repositorio contiene el código fuente de Puente, una aplicación descentralizada (DApp) de remesas de red a red (P2P) construida sobre la **Celo L2 Blockchain**. El sistema aprovecha las **stablecoins cUSD**, **Privy Embedded Wallets** para la autenticación sin custodia (non-custodial), y **Celo SocialConnect** para el mapeo de números de teléfono a direcciones criptográficas, reduciendo significativamente la fricción asociada con las interfaces web3 tradicionales.

---

## ⚙️ Características Técnicas Principales

### 1. Integración Blockchain (Celo L2)

La aplicación utiliza la red Celo para habilitar transacciones de alta velocidad (finalidad de 5 segundos) con costos de gas casi nulos. Interactúa nativamente con el contrato ERC-20 de cUSD para realizar transferencias de valor transfronterizas.

### 2. Mapeo de Identidad (SocialConnect)

Integra el estándar ODIS (Open Data Identity Standard) de Celo, permitiendo la resolución de números telefónicos E.164 estándar hacia direcciones de billetera hexadecimales. Este mapeo ofuscado es gestionado de forma segura mediante una Edge Function en Supabase que actúa como "Issuer" (Emisor).

### 3. Autenticación Sin Custodia (Non-Custodial)

Emplea a Privy para instanciar billeteras embebidas sin custodia enlazadas a métodos de autenticación estandarizados (Email, OTP). Esto aísla la complejidad criptográfica del usuario final mientras mantiene su control soberano absoluto sobre los fondos.

---

## 🏗️ Visión General de la Arquitectura

```text
puente-fintech-dapp/
├── apps/web/                 # Frontend en Next.js 15
│   ├── src/app/              # Páginas del App Router y Rutas API
│   ├── src/components/       # Componentes UI Modulares
│   └── src/lib/              # Contexto global blockchain, hooks y utilidades
├── supabase/                 # Infraestructura Backend
│   ├── functions/            # Edge Functions (ej., socialconnect-issuer)
│   └── migrations/           # Definiciones de esquema de Base de Datos
```

**Stack Tecnológico Enterprise:**

- **Blockchain:** Celo L2, Smart Contracts en cUSD, SocialConnect/ODIS
- **Framework Frontend:** Next.js 15
- **Proveedor de Autenticación & Billeteras:** Privy
- **Infraestructura Backend:** Supabase (PostgreSQL, Edge Functions)
- **Motor:** TypeScript (Modo Estricto)

---

## 🔑 Configuración del Servicio SocialConnect

Para habilitar la resolución de Teléfono-a-Dirección, configura el servicio Issuer que corre en Supabase Edge Functions:

1. **Genera una Billetera Emisora:**
   ```bash
   npx tsx scripts/generate-wallet.ts
   ```
2. **Ajusta las Variables de Entorno de la Edge Function:**
   ```bash
   pnpm exec supabase secrets set \
     TWILIO_ACCOUNT_SID=tu_sid \
     TWILIO_AUTH_TOKEN=tu_token \
     TWILIO_FROM_NUMBER=tu_numero \
     ISSUER_PRIVATE_KEY=tu_llave_generada
   ```
3. **Despliega la Función Emisora:**
   ```bash
   pnpm exec supabase functions deploy socialconnect-issuer --no-verify-jwt
   ```

---

## ⚡ Instalación y Desarrollo

Asegúrate de tener instalados `Node.js 18+` y `pnpm`.

1. **Clonar el repositorio:**

   ```bash
   git clone https://github.com/LuisSambrano/puente-fintech-dapp.git
   cd puente-fintech-dapp
   ```

2. **Instalar dependencias:**

   ```bash
   pnpm install
   ```

3. **Configurar Variables de Entorno:**
   Crea un archivo `.env.local` dentro del directorio `apps/web/`:

   ```bash
   cp apps/web/.env.example apps/web/.env.local
   ```

4. **Ejecutar el servidor local de desarrollo:**
   ```bash
   pnpm dev
   ```

---

## 🎨 Estándares de Código

Este repositorio hace cumplir estrictos estándares de ingeniería:

1. `pnpm run lint` debe dar cero errores y advertencias antes del commit.
2. `tsc --noEmit` debe aprobar sin errores de tipos.
3. No se permiten tipos `any`; emplea tipado estricto o `unknown` con funciones comprobadoras Type Guards.
4. Conventional Commits obligatorios para el control de la versión.

---

## 📄 Licencia y Contribución

Este proyecto opera bajo los términos de [Business Source License 1.1](./LICENSE). Puede ser inspeccionado para fines educativos. Cualquier explotación o derivado comercial requiere un licenciamiento explícito por separado. Ver políticas de [Seguridad](./SECURITY.md) y [Código de Conducta](./CODE_OF_CONDUCT.md).
