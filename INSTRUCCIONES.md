# 🚀 Instrucciones del Portafolio

Guía para mantener el portafolio y la demo en Azure. El portafolio es el `README.md` del repositorio
[joss30sg/Joss30sg](https://github.com/joss30sg/Joss30sg), que GitHub muestra arriba de tu perfil
(https://github.com/joss30sg) porque el repositorio se llama igual que tu usuario.

| Dato | Valor |
|---|---|
| Carpeta local | `d:\Documentos\GitHub-Portfolio-joss30sg` |
| Remoto | `origin` → https://github.com/joss30sg/Joss30sg.git |
| Rama | `main` (los cambios se suben directamente) |

> 🔒 **El repositorio es público.** Nunca escribas aquí ni en el README contraseñas, tokens, el
> `APP_JWT_SECRET`, claves de Azure ni el contenido de tu `.env`. Usa siempre valores de ejemplo como
> `<elige una contraseña>`.

---

## 1. 🗺️ Cómo Está Organizado el README

| Sección | Qué contiene |
|---|---|
| **Sobre Mí** | Presentación corta y enfoque |
| **Tecnologías** | Badges agrupados por área (.NET, Java, bases de datos, frontend, DevOps) |
| **Demos en Vivo** | Tabla con la demo (Azure y Render) y el repositorio de cada proyecto: es el único lugar con los enlaces de Render |
| **Proyecto Destacado** | Tarjeta de Productos de Aseguradoras: botones, resumen y 3 formas de probarlo (A, B, C) en secciones desplegables |
| **Otros Proyectos** | Tabla con los demás repositorios, su número de pruebas y el estado de su CI |
| **Prácticas Comprobables** | Resumen de pruebas, CI, arquitectura, seguridad y despliegue, con dónde verificarlo |
| **GitHub Stats** | Estadísticas, lenguajes, racha y gráfico de actividad |
| **Cómo Trabajo** | Especialidades, filosofía y próximos pasos |
| **Contacto** | LinkedIn (el correo no se publica) y el historial de cambios (desplegable) |

---

## 2. 📝 Cómo Actualizar el Portafolio

```bash
cd d:\Documentos\GitHub-Portfolio-joss30sg
git pull origin main

code README.md          # editar con VS Code

git add README.md
git commit -m "docs: describir el cambio"
git push origin main
```

Los cambios se ven en tu perfil en cuanto termina el push.

**Antes de cada push**, revisa que no se cuele ningún secreto:

```bash
git diff | grep -i -E "password=|secret=|token|ghp_|eyJ"
```

Solo deben aparecer valores de ejemplo (`<...>`) o textos de la guía.

---

## 3. ➕ Cómo Agregar un Proyecto

**Proyecto normal:** agrega una fila en **"📂 Otros Proyectos"**:

```markdown
| **🔧 Nombre** | Qué hace, en una línea | Tecnologías | Nº de pruebas | [![CI](https://github.com/joss30sg/repositorio/actions/workflows/ci.yml/badge.svg)](https://github.com/joss30sg/repositorio/actions/workflows/ci.yml) | [📂 Repositorio](https://github.com/joss30sg/repositorio) |
```

**Proyecto con demo en vivo:** copia la tarjeta de **"⭐ Proyecto Destacado"** y cambia el título, los
botones (Demo, Código, Documentación, Imagen), los badges de CI
(`https://github.com/joss30sg/<repo>/actions/workflows/<workflow>.yml/badge.svg`), la tabla de resumen y
las guías desplegables.

Un proyecto va en la tarjeta **o** en la tabla, nunca en las dos.

**Después de agregarlo:**

- Agrega una fila al inicio de **"📅 Últimas actualizaciones"** (dentro de Contacto).
- Si usa una tecnología nueva, agrega su badge en la fila que corresponda de **"🛠️ Tecnologías"**
  (badges en https://shields.io, logos en https://simpleicons.org).
- Actualiza **"Última actualización"** al final del README.

---

## 4. ☁️ Usar tu `.env` con la App de Azure

La demo (`product-service` en Azure Container Apps) debe usar los mismos valores que tu `.env` local, así
entras en Swagger con el mismo usuario y contraseña en local y en Azure. Las contraseñas se guardan en
Azure como **secretos** de la Container App, no como texto visible.

Las 7 variables del `.env`:

| Variable | En Azure se guarda como |
|---|---|
| `APP_JWT_SECRET` | secreto `jwt-secret` |
| `APP_ADMIN_PASSWORD` | secreto `admin-password` |
| `APP_VIEWER_PASSWORD` | secreto `viewer-password` |
| `DB_PASSWORD` | secreto `db-password` |
| `APP_ADMIN_USER`, `APP_VIEWER_USER`, `DB_USERNAME` | variables de entorno normales |

Además la app necesita `SPRING_PROFILES_ACTIVE=docker` y `APP_DOCS_ENABLED=true` (sin esta última, Swagger
queda apagado en el perfil docker).

### 4.1 Iniciar sesión en Azure

```powershell
az login
```

Si aparece el error `AADSTS530035 ... blocked by security defaults`, tu cuenta exige verificación en dos
pasos: ejecuta `az login` sin parámetros y completa el inicio de sesión en el navegador.

Para ver el nombre del grupo de recursos de tu app:

```powershell
az containerapp list --query "[].{app:name, grupo:resourceGroup}" -o table
```

### 4.2 Cargar tu `.env` en PowerShell

Desde la carpeta donde está tu `.env` (la raíz del proyecto):

```powershell
Get-Content .env | Where-Object { $_ -match '^\s*[A-Za-z_][A-Za-z0-9_]*=' } | ForEach-Object {
    $name, $value = $_ -split '=', 2
    Set-Item -Path "env:$($name.Trim())" -Value $value.Trim()
}
```

Las variables solo quedan en esa ventana de PowerShell; al cerrarla desaparecen.

### 4.3 Actualizar la app existente con tu `.env`

```powershell
$rg = "<tu-grupo-de-recursos>"

az containerapp secret set --name product-service --resource-group $rg --secrets `
    "jwt-secret=$env:APP_JWT_SECRET" `
    "admin-password=$env:APP_ADMIN_PASSWORD" `
    "viewer-password=$env:APP_VIEWER_PASSWORD" `
    "db-password=$env:DB_PASSWORD"

az containerapp update --name product-service --resource-group $rg --set-env-vars `
    "SPRING_PROFILES_ACTIVE=docker" "APP_DOCS_ENABLED=true" `
    "APP_ADMIN_USER=$env:APP_ADMIN_USER" "APP_VIEWER_USER=$env:APP_VIEWER_USER" "DB_USERNAME=$env:DB_USERNAME" `
    "APP_JWT_SECRET=secretref:jwt-secret" "APP_ADMIN_PASSWORD=secretref:admin-password" `
    "APP_VIEWER_PASSWORD=secretref:viewer-password" "DB_PASSWORD=secretref:db-password"
```

`az containerapp update` crea una revisión nueva y reinicia la app con los valores nuevos.

### 4.4 Comprobar

```powershell
az containerapp show --name product-service --resource-group $rg `
    --query "properties.template.containers[0].env[].{nombre:name, secreto:secretRef}" -o table
```

Debe mostrar las contraseñas como `secretref` (sin el valor). Luego abre la demo, pulsa **Authorize** y entra
con el usuario y la contraseña de tu `.env`:
https://product-service.bravesmoke-0e1e50b8.eastus.azurecontainerapps.io/swagger-ui/index.html
(la primera carga puede tardar 30–45 s).

### 4.5 Si cambias tu `.env`

Repite los pasos 4.2 y 4.3. Si cambias `APP_JWT_SECRET`, los tokens anteriores dejan de valer y hay que
volver a pulsar **Authorize**.

> Quien visite el portafolio no usa tus credenciales: la guía del README le explica cómo crear **su propio**
> `.env` y probar en su máquina (opción B) o en su propia cuenta de Azure (opción C).

---

## 5. 📊 Si las Estadísticas No se Actualizan

Las tarjetas usan dos servicios gratuitos:
[github-profile-summary-cards](https://github.com/vn7n24fzkq/github-profile-summary-cards) (resumen,
estadísticas y lenguajes) y [streak-stats](https://streak-stats.demolab.com) (racha). Se guardan en caché
unas horas, así que los números pueden tardar en cambiar.

Para forzar que la racha se renueve, cambia el valor del parámetro `v=` de su URL (por ejemplo, la fecha
actual en segundos) y haz push.

**Si una imagen aparece rota**, abre su URL en el navegador. Si responde `Payment required`,
`DEPLOYMENT_DISABLED` o `503`, el servicio dejó de funcionar (pasó en diciembre 2026 con
`github-readme-stats-sigma-five` y `github-readme-activity-graph`): reemplázalo por otro que funcione.

---

## 6. 📌 Cómo Fijar Proyectos en tu Perfil

1. Ve a https://github.com/joss30sg
2. Haz clic en **"Customize your pins"**
3. Selecciona hasta 6 repositorios (por ejemplo, `Crud-con-Java-17-Productos` primero)
4. Guarda: aparecerán debajo del portafolio

---

## 7. 🔗 Links Importantes

- Tu perfil: https://github.com/joss30sg
- Repositorio del portafolio: https://github.com/joss30sg/Joss30sg
- Productos de Aseguradoras: https://github.com/joss30sg/Crud-con-Java-17-Productos
- Demo (Swagger en Azure): https://product-service.bravesmoke-0e1e50b8.eastus.azurecontainerapps.io/swagger-ui/index.html
- Imagen Docker: ghcr.io/joss30sg/crud-con-java-17-productos:1.0.0
- Carrito de Compras: https://github.com/joss30sg/APiCarritoDeCompras
- Gestión de Inventarios: https://github.com/joss30sg/GestionInventarios
- Demo Gestión de Inventarios (Render): https://inventarios-web.onrender.com/login · API (Swagger): https://inventarios-api-a4pa.onrender.com/index.html
- CRUD de Pedidos: https://github.com/joss30sg/Crud-de-Pedidos
- API Gestión Tareas: https://github.com/joss30sg/ApiGestionTarea
- CRUD Inventario: https://github.com/joss30sg/Crud-Inventario
- LinkedIn: https://www.linkedin.com/in/joseph-sagastegui-g
