# 🚀 Guía Completa: Cómo Subir tu Proyecto a GitHub

Esta guía te llevará paso a paso para publicar tu aplicación Phygital en GitHub y tenerla online en **menos de 10 minutos**.

---

## 📋 **Contenido**

1. [Crear Cuenta en GitHub](#paso-1-crear-cuenta-en-github)
2. [Crear Repositorio](#paso-2-crear-repositorio)
3. [Subir Archivos](#paso-3-subir-archivos)
4. [Activar GitHub Pages](#paso-4-activar-github-pages)
5. [Verificar tu Sitio](#paso-5-verificar-tu-sitio)
6. [Actualizar en el Futuro](#paso-6-actualizar-en-el-futuro)
7. [Solución de Problemas](#solucion-de-problemas)

---

## **Paso 1: Crear Cuenta en GitHub**

Si ya tienes cuenta, salta al [Paso 2](#paso-2-crear-repositorio).

### Registro:
1. Ve a **https://github.com**
2. Click en **"Sign up"** (Registrarse)
3. Completa el formulario:
   - **Email**: Tu correo electrónico
   - **Password**: Contraseña segura
   - **Username**: Elige un nombre de usuario único
4. Verifica tu email
5. Completa la configuración inicial

✅ **¡Listo!** Ya tienes tu cuenta de GitHub.

---

## **Paso 2: Crear Repositorio**

Un repositorio es como una carpeta donde guardarás tu proyecto.

### Pasos:
1. **Inicia sesión** en GitHub
2. Click en el botón **"+"** (esquina superior derecha)
3. Selecciona **"New repository"**

### Configuración del Repositorio:

```
📝 Repository name:        quantum-phygital-app
📄 Description:           Sistema Phygital de Ventas - Quantum Motors La Paz
🌍 Visibility:            ✅ Public (para GitHub Pages gratuito)
📋 Initialize:            ✅ Add a README file
🚫 .gitignore:            None (ya lo tenemos)
📜 License:               MIT License
```

4. Click en **"Create repository"** (botón verde)

✅ **¡Repositorio creado!** Ahora vamos a subir los archivos.

---

## **Paso 3: Subir Archivos**

Tienes 4 archivos para subir:
- ✅ `index.html` (la aplicación)
- ✅ `LICENSE` (licencia MIT)
- ✅ `.gitignore` (configuración de Git)
- ✅ `README.md` (ya está creado, lo actualizaremos)

### Método 1: Drag & Drop (Más Fácil) ⭐ RECOMENDADO

1. En tu repositorio, click en **"Add file"** → **"Upload files"**

2. **Arrastra los 3 archivos** a la ventana:
   - `index.html`
   - `LICENSE`
   - `.gitignore`

3. O click en **"choose your files"** y selecciónalos

4. Espera a que se carguen (verás una barra de progreso)

5. En el cuadro de texto inferior escribe:
   ```
   Agregar aplicación Phygital inicial
   ```

6. Click en **"Commit changes"** (botón verde)

### Método 2: Crear Archivos Uno por Uno

Si prefieres copiar y pegar el código:

#### Para `index.html`:
1. Click en **"Add file"** → **"Create new file"**
2. Nombre del archivo: `index.html`
3. Copia y pega todo el contenido del archivo HTML
4. Scroll hasta abajo
5. Commit message: `Agregar index.html`
6. Click en **"Commit new file"**

#### Para `LICENSE`:
1. Click en **"Add file"** → **"Create new file"**
2. Nombre: `LICENSE`
3. Copia y pega el contenido de la licencia
4. Commit y guarda

#### Para `.gitignore`:
1. Click en **"Add file"** → **"Create new file"**
2. Nombre: `.gitignore` (importante el punto al inicio)
3. Copia y pega el contenido
4. Commit y guarda

✅ **¡Archivos subidos!** Ahora vamos a activar GitHub Pages.

---

## **Paso 4: Activar GitHub Pages**

GitHub Pages es un servicio gratuito que convierte tu repositorio en un sitio web.

### Pasos:

1. En tu repositorio, click en **"Settings"** (pestaña superior)

2. En el menú lateral izquierdo, busca y click en **"Pages"**

3. En la sección **"Build and deployment"**:
   - **Source**: Deploy from a branch
   - **Branch**: Selecciona **"main"** (o "master")
   - **Folder**: Selecciona **"/ (root)"**

4. Click en **"Save"**

### ⏱️ Espera 1-3 minutos

GitHub está construyendo tu sitio. Puedes ver el progreso en la pestaña **"Actions"**.

---

## **Paso 5: Verificar tu Sitio**

### Obtener la URL:

1. Vuelve a **Settings → Pages**
2. Refresca la página
3. Verás un mensaje verde:
   ```
   ✅ Your site is live at https://TU-USUARIO.github.io/quantum-phygital-app/
   ```

### Actualizar el README:

1. En tu repositorio, click en **"README.md"**
2. Click en el ícono del lápiz ✏️ (Edit)
3. Busca esta línea:
   ```markdown
   👉 **[Ver Aplicación en Vivo](https://tu-usuario.github.io/quantum-phygital-app/)**
   ```
4. Reemplaza `tu-usuario` con tu nombre de usuario real
5. Scroll hasta abajo
6. Commit message: `Actualizar URL de demo en README`
7. Click en **"Commit changes"**

### 🎉 ¡Prueba tu sitio!

Copia la URL y ábrela en una nueva pestaña. Deberías ver tu aplicación funcionando.

---

## **Paso 6: Actualizar en el Futuro**

Cuando quieras hacer cambios a tu aplicación:

### Método Fácil (Desde GitHub):

1. Ve a tu repositorio
2. Click en el archivo que quieres editar (ej: `index.html`)
3. Click en el ícono del lápiz ✏️
4. Haz tus cambios
5. Scroll hasta abajo
6. Escribe un mensaje descriptivo:
   ```
   Actualizar colores del botón
   ```
7. Click en **"Commit changes"**

**⏱️ GitHub Pages se actualizará automáticamente en 1-2 minutos.**

### Método Profesional (Git en Terminal):

Si ya tienes Git instalado:

```bash
# 1. Clonar el repositorio (solo la primera vez)
git clone https://github.com/TU-USUARIO/quantum-phygital-app.git
cd quantum-phygital-app

# 2. Hacer cambios en los archivos

# 3. Ver qué cambió
git status

# 4. Agregar cambios
git add .

# 5. Hacer commit
git commit -m "Descripción de los cambios"

# 6. Subir a GitHub
git push
```

---

## **Solución de Problemas**

### ❌ Error 404 - "Page not found"

**Causas comunes:**
- GitHub Pages aún está construyendo el sitio → Espera 2-3 minutos más
- El archivo no se llama `index.html` → Debe ser exactamente ese nombre
- GitHub Pages no está activado → Revisa Settings → Pages

**Solución:**
1. Ve a la pestaña **"Actions"** en tu repositorio
2. Verifica que el último workflow esté en verde ✅
3. Si está en rojo ❌, click para ver el error
4. Si todo está verde, espera 2 minutos más

### ❌ El diseño se ve raro o no funciona

**Causas comunes:**
- El archivo HTML está incompleto
- Hay errores de sintaxis

**Solución:**
1. Abre la consola del navegador (F12)
2. Ve a la pestaña "Console"
3. Busca errores en rojo
4. Verifica que copiaste todo el código HTML completo

### ❌ No encuentro "Settings → Pages"

**Causas comunes:**
- El repositorio es privado y no tienes GitHub Pro
- No eres el dueño del repositorio

**Solución:**
1. Verifica que el repositorio sea **Public**
2. Si es privado, ve a Settings → General → Change visibility → Make public

### ❌ Los cambios no se reflejan en el sitio

**Causa común:**
- Cache del navegador

**Solución:**
1. Limpia la caché: `Ctrl + Shift + R` (Windows/Linux) o `Cmd + Shift + R` (Mac)
2. O abre en modo incógnito
3. O espera 2-3 minutos más

### 🆘 Necesito ayuda adicional

1. **GitHub Community**: https://github.community/
2. **Documentación oficial**: https://docs.github.com/es/pages
3. **Stack Overflow**: https://stackoverflow.com (etiqueta: github-pages)

---

## **✅ Checklist Final**

Marca cada paso completado:

- [ ] Cuenta de GitHub creada
- [ ] Repositorio `quantum-phygital-app` creado
- [ ] Archivo `index.html` subido
- [ ] Archivo `LICENSE` subido
- [ ] Archivo `.gitignore` subido
- [ ] README.md actualizado con la URL correcta
- [ ] GitHub Pages activado (Settings → Pages)
- [ ] Sitio verificado y funcionando
- [ ] URL compartida con el equipo

---

## **🎯 Tu URL Final**

Tu aplicación estará disponible en:

```
https://TU-USUARIO.github.io/quantum-phygital-app/
```

**Reemplaza `TU-USUARIO` con tu nombre de usuario de GitHub.**

---

## **📚 Recursos Adicionales**

### Tutoriales:
- 📖 [Guía oficial de GitHub Pages](https://docs.github.com/es/pages)
- 🎥 [Video tutorial de GitHub](https://www.youtube.com/results?search_query=github+pages+tutorial+español)
- 📘 [Git y GitHub para principiantes](https://guides.github.com/activities/hello-world/)

### Herramientas:
- 🔧 [GitHub Desktop](https://desktop.github.com/) - Cliente visual de Git
- 🌐 [Netlify](https://www.netlify.com/) - Alternativa a GitHub Pages
- 📝 [VS Code](https://code.visualstudio.com/) - Editor de código recomendado

---

## **💡 Consejos Profesionales**

1. **Commits frecuentes**: Haz commit cada vez que completes una funcionalidad
2. **Mensajes descriptivos**: `"Agregar botón de WhatsApp"` es mejor que `"cambios"`
3. **Branches para features**: Para cambios grandes, crea una rama nueva
4. **Backup regular**: GitHub es tu backup automático
5. **Colaboración**: Invita a tu equipo como colaboradores

---

## **🎉 ¡Felicitaciones!**

Tu aplicación Phygital de Quantum Motors ya está en línea y accesible desde cualquier parte del mundo.

### Próximos pasos:

1. ⭐ Da una estrella a tu repositorio
2. 📱 Comparte el link con tu equipo
3. 📊 Personaliza según necesidades
4. 🚀 ¡Empieza a usarla con clientes!

---

<div align="center">

**💚 ¡Tu aplicación está lista para revolucionar las ventas!**

*¿Tienes preguntas? Abre un [Issue](https://github.com/tu-usuario/quantum-phygital-app/issues) en GitHub*

</div>
