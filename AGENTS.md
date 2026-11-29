# Repository Agent Guidelines — Fenrir Unified

## Workspace Architecture & Scope
`fenrir-unified` es un monorepo que alberga la infraestructura de Fenrir:
- **`apps/fenrir-bridge`**: Aplicación web principal (React 19, TypeScript, Vite, Cloudflare Pages, Pages Functions, D1). Dominios de producción: `myfenrir.com`, `www.myfenrir.com`.
- **`apps/community-bridge`**: Puente y autenticación comunitaria (conectado a Lovable; prohibido force-push o rebase de ramas publicadas).
- **`apps/fenrir-cinema`**: Servicio de streaming y visualización.
- **`apps/moderation-service`**: Servicio de moderación de contenido.
- **`apps/myfenrir-emails`**: Templates y canal transaccional de correo.

Salvo indicación explícita, el trabajo habitual de features y fixes ocurre en `apps/fenrir-bridge`.

---

## Directrices para `apps/fenrir-bridge`

### Comandos de Verificación
Ejecutar desde `apps/fenrir-bridge`:
```bash
npm install
npm run dev              # Dev server local
npm run typecheck        # Chequeo estricto de tipos TypeScript
npm run test:auth-redirect # Validación de redirecciones OAuth
npm run build            # Verificación de compilación antes de cambios a deploy
npm run verify:prod      # Smoke check de producción
```

### Rutas de Autenticación (`fenrir-auth-worker`)
- Identidad viva en `https://myfenrir.com/auth/*`.
- URLs de inicio: `/auth/google`, `/auth/microsoft`, `/auth/apple`.
- Callbacks de proveedores OAuth: `/auth/{provider}/callback`.
- **Regla estricta:** NO registrar la ruta SPA `/auth/callback` en consolas de proveedores (el Worker interpreta el último segmento como nombre de proveedor y arroja `unknown_provider`).
- Las rutas `auth.myfenrir.com` y `/api/auth/callback/:provider` están **retiradas**.
- `/api/frisky-auth/callback/*` permanece congelado (PR #3).

### Configuración y Secretos
- Variables públicas: `apps/fenrir-bridge/wrangler.jsonc`.
- **Cero secretos en git:** Inyectar credenciales exclusivamente como variables de entorno en Cloudflare Pages/Workers.

---

## Estándares de Telegram Bot OS (FENRIR BOT OS)
Aplica a cualquier bot o servicio Telegram dentro del monorepo:
1. **Botones Inline con Emojis:** Todo botón debe incluir un emoji representativo de la acción (📝, ⚙️, ✅, 🗑️, 📋). Prohibido usar círculos de color genéricos (🔵, 🟢, 🔴).
2. **Paleta Visual:** Seguir el estándar Telegram Dark (`#0b141c` fondos, `#2b7bd4` primario, `#2e7d32` éxito, `#ff5252` peligro).
3. **Enrutamiento de Webhooks:** Comandos del sistema (`/setup`, `/plans`, `/status`) deben interceptarse al inicio del handler para servir respuestas estáticas y modulares; nunca deben caer al fallback del modelo de lenguaje.

---

## Guardarraíles Operativos (JetBrains + Ship)
1. **División de Cómputo:**
   - **Ship:** Ejecución pesada, terminales, builds, pruebas y Junie CLI (`junie --acp true` o ACP bridge).
   - **Mac:** Interfaz de revisión visual, navegación de código y aprobación de diffs.
2. **Modo de Operación:**
   - Planificar en `Ask mode`, ejecutar en `Code mode` y mantener `Brave mode` apagado.
3. **Allowlist de Comandos:**
   - Permitidos sin confirmación: comandos de lectura, análisis estático e inspección de pruebas (`npm run typecheck`, `npm test`, `git status`, `git diff`).
   - Requieren confirmación humana explícita: `git push`, deploys, migraciones D1 y comandos destructivos de shell.
