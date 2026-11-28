# Onboarding de Empleado (Automatizado) – n8n

**Integrantes:**
- Nicolas Valencia Vergara
- Juan Sebastián Ángel Ramirez
- Diego Andrés Rincón Chila
- Juan José Nieto Valencia

Workflow construido en **n8n 2.37.10** (requiere una versión con *Data Tables*).
Los correos se envían a **Mailpit**, un servidor de correo de pruebas que atrapa todos los mensajes y los muestra en una bandeja web, sin enviar nada a internet. No se necesitan cuentas de correo reales ni API keys.

## 1. Levantar Mailpit (Docker)

```bash
docker run -d --name mailpit -p 8025:8025 -p 1025:1025 axllent/mailpit
```

- Puerto **1025**: servidor SMTP al que n8n envía los correos.
- Puerto **8025**: bandeja web → abrir <http://localhost:8025>.

## 2. Crear la credencial SMTP en n8n (antes de importar)

1. En n8n ir a **Overview → pestaña Credentials**.
2. Junto a **Create workflow**, abrir la flecha ▾ y elegir **Create credential** → buscar **SMTP**.
3. Configurar:

   | Campo | Valor |
   |---|---|
   | User / Password | *(vacíos)* |
   | Host | `host.docker.internal` |
   | Port | `1025` |
   | SSL/TLS | desactivado |

4. Renombrar la credencial (clic en el nombre, arriba) exactamente como **`SMTP Mailpit`** y guardar.

> Con ese nombre, n8n asigna la credencial automáticamente a todos los nodos de correo al importar.
> `host.docker.internal` permite que el contenedor de n8n llegue a Mailpit en el equipo anfitrión. Si n8n **no** corre en Docker, usar `localhost`. Si n8n y Mailpit están en la misma red de Docker (por ejemplo, el mismo `docker-compose`), usar `mailpit`.

## 3. Importar el workflow

En n8n: **Create workflow → menú ⋯ (arriba a la derecha) → Import from file** → elegir `onboarding_empleado_n8n.json`.

Verificar que los nodos de correo (ícono de sobre) no muestren alerta de credencial. Si alguno la muestra, abrirlo y seleccionar **SMTP Mailpit**.

## 4. Probar el flujo

1. Clic en **Execute workflow**. Se abre el formulario **Registro de nueva contratación**; llenarlo y enviarlo.
   - Las Data Tables `empleados_onboarding` y `tickets_ti` se crean solas en la primera ejecución.
2. Abrir <http://localhost:8025>. Ahí llega el correo de bienvenida con el usuario, la contraseña temporal y el enlace para el primer inicio de sesión.
3. Seguir los enlaces de cada correo para avanzar el proceso:
   1. Primer inicio de sesión y cambio de contraseña (mínimo 8 caracteres, una mayúscula y un número).
   2. Validación de accesos.
      - Responder **"No"** muestra el camino de error: se genera un ticket, llega un correo a TI y el flujo vuelve a crear las cuentas (llega un nuevo correo de bienvenida).
      - Responder **"Sí"** continúa el proceso.
   3. Firma digital de documentos.
   4. Encuesta de satisfacción.
4. Al terminar llega a Mailpit el correo **"Onboarding completado"** dirigido a RRHH.

> Mientras el flujo espera una respuesta, la ejecución queda en estado *Waiting*. En ejecuciones desde el editor, n8n también puede abrir directamente el formulario que está esperando.

## 5. Qué revisar al final

- **Mailpit:** todos los correos del proceso, en orden (empleado, TI, equipo/mentor y RRHH).
- **Overview → Data tables:**
  - `empleados_onboarding`: expediente del empleado con estado **Completado**, licencias, intentos de acceso, mentor, firma, cursos y calificación de la encuesta.
  - `tickets_ti`: tickets generados cuando los accesos fallaron.
