# Documentación: Proyecto Integrador IA
ada usuario proporciona su propia API key de Google, que se almacena únicamente en el navegador y nunca se guarda en la base de datos.

---

## 📋 Características Principales

### 1. **Autenticación de Usuarios**
- Sistema de registro e inicio de sesión
- Gestión segura de sesiones
- Interfaz dedicada en `login.html` y `register.html`

### 2. **Dashboard**
- Panel principal donde los usuarios pegan su API key de Gemini
- La clave se almacena en `localStorage` del navegador (nunca en PostgreSQL)
- Interfaz intuitiva en `dashboard.html`

### 3. **Generación de Proyectos**
- Generación automática de proyectos de práctica
- Utiliza la API de Gemini para crear desafíos personalizados

### 4. **Evaluación de Entregas**
- Los usuarios pueden cargar hasta 10 archivos de código
- Límite por archivo: 1 MB
- Límite total: 3 MB
- Gemini evalúa todos los archivos como una solución integrada

### 5. **Persistencia de Datos**
- Solo se guardan en PostgreSQL los proyectos que el usuario **acepta**
- Las propuestas generadas no se persisten

---

## 🏗️ Arquitectura

### Stack Tecnológico

```
Frontend:
  - HTML5
  - CSS (Estilos personalizados)
  - JavaScript (Vanilla JS)
  - Servidor: Python HTTP (puerto 5500)

Backend:
  - Python 3.11+
  - Framework: FastAPI/Uvicorn
  - API REST
  - Servidor: http://127.0.0.1:8000

Base de Datos:
  - PostgreSQL
  - Esquema: proyecto_integrador

Integración External:
  - Google Gemini API (evaluación de código)
```

### Estructura de Carpetas

```
proyecto-integrador-V1/
├── backend/                    # Aplicación backend
│   ├── app/                   # Código principal
│   ├── requirements.txt       # Dependencias de Python
│   ├── run.py                 # Script de ejecución
│   └── .env.example           # Template de variables de entorno
│
├── frontend/                  # Aplicación frontend
│   ├── html/
│   │   ├── index.html         # Página de inicio
│   │   ├── register.html      # Registro de usuarios
│   │   ├── login.html         # Inicio de sesión
│   │   └── dashboard.html     # Panel principal (gestión API key)
│   ├── css/                   # Estilos
│   └── js/                    # Lógica JavaScript
│
├── database/                  # Configuración de BD
│   └── schema.sql             # Esquema de PostgreSQL
│
├── README.md                  # Documentación
└── image.png                  # Imagen del proyecto
```

---

## 🚀 Instalación y Configuración

### Requisitos Previos
- **Python 3.11 o superior**
- **PostgreSQL** instalado y ejecutándose
- **API Key de Google Gemini** (crear en [Google AI Studio](https://aistudio.google.com/app/apikey))
- **Git** para clonar el repositorio

### Paso 1: Crear la Base de Datos

En PostgreSQL, ejecuta:
```sql
CREATE DATABASE proyecto_integrador;
```

Luego, importa el esquema:
```
psql -U usuario -d proyecto_integrador -f database/schema.sql
```

### Paso 2: Configurar el Backend

1. **Navega a la carpeta backend:**
   ```powershell
   cd backend
   ```

2. **Crea y activa el entorno virtual:**
   ```powershell
   py -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

3. **Instala las dependencias:**
   ```powershell
   python -m pip install -r requirements.txt
   ```

4. **Configura las variables de entorno:**
   ```powershell
   Copy-Item .env.example .env
   ```

5. **Edita `.env`** con los datos reales de PostgreSQL:
   ```
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=proyecto_integrador
   DB_USER=tu_usuario
   DB_PASSWORD=tu_contraseña
   SECRET_KEY=tu_clave_secreta
   GEMINI_MODEL=gemini-3.5-flash
   ```
   
   ⚠️ **Importante:** Guarda el archivo con codificación **UTF-8** (en VS Code: clic en la codificación → "Save with Encoding" → UTF-8). No incluyas la API key de Gemini aquí.

6. **Inicia el backend:**
   ```powershell
   python run.py
   ```
   
   El backend estará disponible en `http://127.0.0.1:8000`

### Paso 3: Ejecutar el Frontend

1. **Abre una nueva terminal** en la carpeta raíz del proyecto:
   ```powershell
   cd ..
   ```

2. **Inicia el servidor HTTP:**
   ```powershell
   py -m http.server 5500 --directory frontend
   ```

3. **Accede a la aplicación:**
   - Abre tu navegador en `http://127.0.0.1:5500`
   - Regístrate con un usuario
   - Inicia sesión
   - Pega tu API key de Gemini en el dashboard

---

## 🔐 Seguridad de la API Key

### Flujo de Seguridad
1. **Cliente (Navegador):** 
   - El usuario pega su API key en el dashboard
   - Se almacena SOLO en `localStorage` (nunca en la BD)
   - Se envía mediante encabezado `X-Gemini-API-Key`

2. **Servidor (Backend):**
   - Recibe la key del cliente
   - La usa en memoria para consultar Gemini
   - NO la persiste en PostgreSQL

3. **Base de Datos:**
   - No contiene ninguna API key
   - Solo datos de usuarios y proyectos

### Eliminar la API Key
Para borrar la key del navegador: Abre las herramientas de desarrollador → Almacenamiento → Local Storage → Selecciona el sitio → Elimina datos

---

## 📦 Publicación en Render

### Pasos para Desplegar

1. **Crea un repositorio privado en GitHub**
   - No incluyas `backend/.env` (agrégalo a `.gitignore`)

2. **Crea una base Render Postgres**
   - Anota los datos de conexión

3. **Crea un Web Service en Render**
   - Conecta tu repositorio GitHub
   - Configura:
     ```
     Root Directory: backend
     Build Command: pip install -r requirements.txt
     Start Command: uvicorn app.main:app --host 0.0.0.0 --port $PORT
     ```

4. **Configura Variables de Entorno** en Render:
   ```
   DB_HOST=host_desde_render_postgres
   DB_PORT=5432
   DB_NAME=proyecto_integrador
   DB_USER=usuario_postgres
   DB_PASSWORD=contraseña_postgres
   SECRET_KEY=clave_secreta_fuerte
   GEMINI_MODEL=gemini-3.5-flash
   ALLOWED_ORIGINS=https://tu-app.onrender.com
   ```

5. **Ejecuta el esquema en la BD remota:**
   ```
   psql -h host -U usuario -d proyecto_integrador -f database/schema.sql
   ```

6. **Tu aplicación estará disponible en:**
   ```
   https://tu-app.onrender.com
   ```

---

## 📝 Flujo de Uso

### Para Usuarios

1. **Registro e Inicio de Sesión**
   - Acceder a `http://localhost:5500`
   - Crear una nueva cuenta
   - Iniciar sesión

2. **Configurar API Key**
   - Ir al dashboard
   - Pegar API key de Gemini (obtenida en Google AI Studio)
   - La clave se almacena en el navegador

3. **Crear/Aceptar Proyectos**
   - Ver proyectos generados
   - Revisar las propuestas
   - Aceptar los que quiera mantener

4. **Entregar Soluciones**
   - Seleccionar varios archivos (máximo 10)
   - Respetar límites: 1 MB por archivo, 3 MB total
   - Enviar para evaluación
   - Recibir feedback de Gemini

---

## 🛠️ Tecnologías Utilizadas

| Componente | Tecnología | Versión/Detalles |
|-----------|-----------|-----------------|
| **Backend** | Python | 3.11+ |
| **Framework** | FastAPI/Uvicorn | Servidor ASGI |
| **BD** | PostgreSQL | Relacional |
| **Frontend** | HTML/CSS/JS | Vanilla (sin frameworks) |
| **Servidor Frontend** | Python HTTP | puerto 5500 |
| **IA** | Google Gemini API | gemini-3.5-flash |
| **Autenticación** | JWT | Basada en tokens |

---

## 📋 Requisitos Funcionales

✅ Gestión de usuarios (registro, login, logout)  
✅ Generación dinámica de proyectos con IA  
✅ Evaluación de código con Gemini  
✅ Carga múltiple de archivos (máx. 10 archivos)  
✅ Validación de límites de tamaño  
✅ Persistencia de proyectos aceptados  
✅ Almacenamiento seguro de API keys (localStorage)  
✅ Interfaz responsiva  

---

## 🎯 Casos de Uso

1. **Estudiante solicita evaluación:**
   - Sube archivos de código
   - Gemini los evalúa
   - Recibe feedback inmediato

2. **Usuario genera proyecto:**
   - API crea un nuevo proyecto
   - Si gusta, lo acepta y persiste
   - Si no, se descarta

3. **Auditoría de seguridad:**
   - API keys nunca se guardan en servidor
   - Trazabilidad de usuarios y proyectos
   - Encriptación de datos sensibles

---

## ⚠️ Limitaciones Conocidas

- Máximo 10 archivos por entrega
- 1 MB máximo por archivo individual
- 3 MB máximo en total por entrega
- Las propuestas no se persisten (solo proyectos aceptados)
- API keys deben compartirse por el usuario cada vez (no hay persistencia)

---

## 📞 Soporte y Desarrollo

Para más información o reportar issues:
- Revisa el [repositorio original](https://github.com/Dan623280/proyecto-integrador-V1)
- Documenta los problemas encontrados
- Proporciona pasos para reproducir

---

## 📄 Licencia

Ver archivo LICENSE en el repositorio (si existe)

---

**Última actualización:** 21 de julio de 2026  
**Versión:** 1.0
## Descripción General
**Asignador Freelance con Gemini** es una aplicación web fullstack que genera proyectos de práctica y evalúa entregas de código utilizando la API de Gemini. Es un sistema educativo donde cada usuario proporciona su propia API key de Google, que se almacena únicamente en el navegador y nunca se guarda en la base de datos.

---

## 📋 Características Principales

### 1. **Autenticación de Usuarios**
- Sistema de registro e inicio de sesión
- Gestión segura de sesiones
- Interfaz dedicada en `login.html` y `register.html`

### 2. **Dashboard**
- Panel principal donde los usuarios pegan su API key de Gemini
- La clave se almacena en `localStorage` del navegador (nunca en PostgreSQL)
- Interfaz intuitiva en `dashboard.html`

### 3. **Generación de Proyectos**
- Generación automática de proyectos de práctica
- Utiliza la API de Gemini para crear desafíos personalizados

### 4. **Evaluación de Entregas**
- Los usuarios pueden cargar hasta 10 archivos de código
- Límite por archivo: 1 MB
- Límite total: 3 MB
- Gemini evalúa todos los archivos como una solución integrada

### 5. **Persistencia de Datos**
- Solo se guardan en PostgreSQL los proyectos que el usuario **acepta**
- Las propuestas generadas no se persisten

---

## 🏗️ Arquitectura

### Stack Tecnológico

```
Frontend:
  - HTML5
  - CSS (Estilos personalizados)
  - JavaScript (Vanilla JS)
  - Servidor: Python HTTP (puerto 5500)

Backend:
  - Python 3.11+
  - Framework: FastAPI/Uvicorn
  - API REST
  - Servidor: http://127.0.0.1:8000

Base de Datos:
  - PostgreSQL
  - Esquema: proyecto_integrador

Integración External:
  - Google Gemini API (evaluación de código)
```

### Estructura de Carpetas

```
proyecto-integrador-V1/
├── backend/                    # Aplicación backend
│   ├── app/                   # Código principal
│   ├── requirements.txt       # Dependencias de Python
│   ├── run.py                 # Script de ejecución
│   └── .env.example           # Template de variables de entorno
│
├── frontend/                  # Aplicación frontend
│   ├── html/
│   │   ├── index.html         # Página de inicio
│   │   ├── register.html      # Registro de usuarios
│   │   ├── login.html         # Inicio de sesión
│   │   └── dashboard.html     # Panel principal (gestión API key)
│   ├── css/                   # Estilos
│   └── js/                    # Lógica JavaScript
│
├── database/                  # Configuración de BD
│   └── schema.sql             # Esquema de PostgreSQL
│
├── README.md                  # Documentación
└── image.png                  # Imagen del proyecto
```

---

## 🚀 Instalación y Configuración

### Requisitos Previos
- **Python 3.11 o superior**
- **PostgreSQL** instalado y ejecutándose
- **API Key de Google Gemini** (crear en [Google AI Studio](https://aistudio.google.com/app/apikey))
- **Git** para clonar el repositorio

### Paso 1: Crear la Base de Datos

En PostgreSQL, ejecuta:
```sql
CREATE DATABASE proyecto_integrador;
```

Luego, importa el esquema:
```
psql -U usuario -d proyecto_integrador -f database/schema.sql
```

### Paso 2: Configurar el Backend

1. **Navega a la carpeta backend:**
   ```powershell
   cd backend
   ```

2. **Crea y activa el entorno virtual:**
   ```powershell
   py -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

3. **Instala las dependencias:**
   ```powershell
   python -m pip install -r requirements.txt
   ```

4. **Configura las variables de entorno:**
   ```powershell
   Copy-Item .env.example .env
   ```

5. **Edita `.env`** con los datos reales de PostgreSQL:
   ```
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=proyecto_integrador
   DB_USER=tu_usuario
   DB_PASSWORD=tu_contraseña
   SECRET_KEY=tu_clave_secreta
   GEMINI_MODEL=gemini-3.5-flash
   ```
   
   ⚠️ **Importante:** Guarda el archivo con codificación **UTF-8** (en VS Code: clic en la codificación → "Save with Encoding" → UTF-8). No incluyas la API key de Gemini aquí.

6. **Inicia el backend:**
   ```powershell
   python run.py
   ```
   
   El backend estará disponible en `http://127.0.0.1:8000`

### Paso 3: Ejecutar el Frontend

1. **Abre una nueva terminal** en la carpeta raíz del proyecto:
   ```powershell
   cd ..
   ```

2. **Inicia el servidor HTTP:**
   ```powershell
   py -m http.server 5500 --directory frontend
   ```

3. **Accede a la aplicación:**
   - Abre tu navegador en `http://127.0.0.1:5500`
   - Regístrate con un usuario
   - Inicia sesión
   - Pega tu API key de Gemini en el dashboard

---

## 🔐 Seguridad de la API Key

### Flujo de Seguridad
1. **Cliente (Navegador):** 
   - El usuario pega su API key en el dashboard
   - Se almacena SOLO en `localStorage` (nunca en la BD)
   - Se envía mediante encabezado `X-Gemini-API-Key`

2. **Servidor (Backend):**
   - Recibe la key del cliente
   - La usa en memoria para consultar Gemini
   - NO la persiste en PostgreSQL

3. **Base de Datos:**
   - No contiene ninguna API key
   - Solo datos de usuarios y proyectos

### Eliminar la API Key
Para borrar la key del navegador: Abre las herramientas de desarrollador → Almacenamiento → Local Storage → Selecciona el sitio → Elimina datos

---

## 📦 Publicación en Render

### Pasos para Desplegar

1. **Crea un repositorio privado en GitHub**
   - No incluyas `backend/.env` (agrégalo a `.gitignore`)

2. **Crea una base Render Postgres**
   - Anota los datos de conexión

3. **Crea un Web Service en Render**
   - Conecta tu repositorio GitHub
   - Configura:
     ```
     Root Directory: backend
     Build Command: pip install -r requirements.txt
     Start Command: uvicorn app.main:app --host 0.0.0.0 --port $PORT
     ```

4. **Configura Variables de Entorno** en Render:
   ```
   DB_HOST=host_desde_render_postgres
   DB_PORT=5432
   DB_NAME=proyecto_integrador
   DB_USER=usuario_postgres
   DB_PASSWORD=contraseña_postgres
   SECRET_KEY=clave_secreta_fuerte
   GEMINI_MODEL=gemini-3.5-flash
   ALLOWED_ORIGINS=https://tu-app.onrender.com
   ```

5. **Ejecuta el esquema en la BD remota:**
   ```
   psql -h host -U usuario -d proyecto_integrador -f database/schema.sql
   ```

6. **Tu aplicación estará disponible en:**
   ```
   https://tu-app.onrender.com
   ```

---

## 📝 Flujo de Uso

### Para Usuarios

1. **Registro e Inicio de Sesión**
   - Acceder a `http://localhost:5500`
   - Crear una nueva cuenta
   - Iniciar sesión

2. **Configurar API Key**
   - Ir al dashboard
   - Pegar API key de Gemini (obtenida en Google AI Studio)
   - La clave se almacena en el navegador

3. **Crear/Aceptar Proyectos**
   - Ver proyectos generados
   - Revisar las propuestas
   - Aceptar los que quiera mantener

4. **Entregar Soluciones**
   - Seleccionar varios archivos (máximo 10)
   - Respetar límites: 1 MB por archivo, 3 MB total
   - Enviar para evaluación
   - Recibir feedback de Gemini

---

## 🛠️ Tecnologías Utilizadas

| Componente | Tecnología | Versión/Detalles |
|-----------|-----------|-----------------|
| **Backend** | Python | 3.11+ |
| **Framework** | FastAPI/Uvicorn | Servidor ASGI |
| **BD** | PostgreSQL | Relacional |
| **Frontend** | HTML/CSS/JS | Vanilla (sin frameworks) |
| **Servidor Frontend** | Python HTTP | puerto 5500 |
| **IA** | Google Gemini API | gemini-3.5-flash |
| **Autenticación** | JWT | Basada en tokens |

---

## 📋 Requisitos Funcionales

✅ Gestión de usuarios (registro, login, logout)  
✅ Generación dinámica de proyectos con IA  
✅ Evaluación de código con Gemini  
✅ Carga múltiple de archivos (máx. 10 archivos)  
✅ Validación de límites de tamaño  
✅ Persistencia de proyectos aceptados  
✅ Almacenamiento seguro de API keys (localStorage)  
✅ Interfaz responsiva  

---

## 🎯 Casos de Uso

1. **Estudiante solicita evaluación:**
   - Sube archivos de código
   - Gemini los evalúa
   - Recibe feedback inmediato

2. **Usuario genera proyecto:**
   - API crea un nuevo proyecto
   - Si gusta, lo acepta y persiste
   - Si no, se descarta

3. **Auditoría de seguridad:**
   - API keys nunca se guardan en servidor
   - Trazabilidad de usuarios y proyectos
   - Encriptación de datos sensibles

---

## ⚠️ Limitaciones Conocidas

- Máximo 10 archivos por entrega
- 1 MB máximo por archivo individual
- 3 MB máximo en total por entrega
- Las propuestas no se persisten (solo proyectos aceptados)
- API keys deben compartirse por el usuario cada vez (no hay persistencia)

---

## 📞 Soporte y Desarrollo

Para más información o reportar issues:
- Revisa el [repositorio original](https://github.com/Dan623280/proyecto-integrador-V1)
- Documenta los problemas encontrados
- Proporciona pasos para reproducir

---

## 📄 Licencia

Ver archivo LICENSE en el repositorio (si existe)

---

**Última actualización:** 21 de julio de 2026  
**Versión:** 1.0

**Link del la pagina:** https://proyecto-integrador-v1.onrender.com