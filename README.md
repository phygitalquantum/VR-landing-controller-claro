# 🚗 Quantum Phygital App

**Sistema de Gestión Phygital para Test Drives Virtuales**  
*Quantum Motors - Sucursal La Paz, Bolivia*

---

## 📋 Descripción del Proyecto

Plataforma web profesional diseñada para asesores de ventas de Quantum Motors en La Paz. Integra la experiencia de simulación de conducción con gestión de clientes y CRM, creando un ecosistema phygital (físico + digital) que transforma la experiencia de compra de vehículos eléctricos.

### 🎯 Objetivo Principal

Facilitar a los asesores de ventas la gestión de test drives virtuales mediante un simulador basado en **Assetto Corsa**, permitiendo a los clientes experimentar las capacidades del **Quantum E4** y **Kaiyi** en las condiciones reales de La Paz, especialmente en pendientes extremas de hasta **25°**.

---

## ✨ Características Principales

### 📱 **Módulo de Check-In**
- ✅ Escaneo de códigos QR (Boarding Pass digital)
- ✅ Entrada manual de códigos de reserva
- ✅ Visualización de reservas del día en tiempo real
- ✅ Estados de reserva: Confirmado, Pendiente, En Espera
- ✅ Información detallada de cada cliente

### 🎮 **Control del Simulador**
- 🟢 Indicador de estado en tiempo real (Disponible, En Sesión, Pausado)
- 🚗 Selector de vehículos: **Quantum E4** y **Kaiyi**
- 🗺️ Escenarios de conducción:
  - **Ruta Sopocachi**: Pendientes extremas de 25° (Av. Kantutani)
  - **Ruta Urbana**: Tráfico típico de La Paz
- ⏱️ Temporizador de sesión activo
- 📊 **Telemetría en Vivo**:
  - Torque entregado (%)
  - Inclinación actual (°)
  - Velocidad (km/h)
  - Nivel de batería virtual (%)
- 🎛️ Controles: Iniciar, Pausar, Finalizar simulación

### 👤 **Perfil del Cliente & CRM**
- 📋 Perfil detallado con información clave
- ⚠️ Identificación de preocupaciones principales (ej: "Subidas empinadas")
- 📝 Campo de notas del asesor
- 📊 Estadísticas del día (Test Drives, Simulaciones, Ventas)
- 🚀 **Acciones Rápidas**:
  - 💬 Enviar WhatsApp
  - 📅 Agendar cita
  - 💰 Enviar cotización
  - 📊 Ver historial del cliente
- 💾 Integración con sistema CRM

---

## 🎨 Diseño y Experiencia de Usuario

### Paleta de Colores Corporativa (Modo Claro)
```css
--quantum-green: #00C853       /* Verde principal Quantum */
--quantum-dark-green: #00A844  /* Verde oscuro para contraste */
--quantum-light-green: #81C784 /* Verde claro para hover */
--quantum-pale-green: #E8F5E9  /* Verde pálido para fondos */
--quantum-bg: #FFFFFF          /* Fondo blanco brillante */
```

### Tipografía
- **Display/Logo**: Orbitron (futurista, tecnológica)
- **Cuerpo/UI**: Montserrat (legible, profesional)

### Características de Diseño
- ✅ Modo claro con fondo blanco brillante
- ✅ Tarjetas blancas con bordes verdes vibrantes
- ✅ Texto verde oscuro para máxima legibilidad
- ✅ Gradientes verdes en botones y elementos destacados
- ✅ Sombras sutiles con tinte verde
- ✅ Animaciones fluidas y micro-interacciones
- ✅ Sistema de notificaciones en tiempo real
- ✅ Diseño completamente responsive (Desktop, Tablet, Mobile)
- ✅ Contraste optimizado para uso diurno

---

## 🌐 Demo en Vivo

👉 **[Ver Aplicación en Vivo](https://tu-usuario.github.io/quantum-phygital-app/)**

*(Reemplaza `tu-usuario` con tu nombre de usuario de GitHub)*

---

## 🛠️ Tecnologías Utilizadas

| Tecnología | Uso |
|-----------|-----|
| **HTML5** | Estructura semántica y accesible |
| **CSS3** | Diseño avanzado con gradientes, animaciones y flexbox/grid |
| **JavaScript** | Lógica de la aplicación, temporizadores, telemetría simulada |
| **Google Fonts** | Tipografías Montserrat y Orbitron |

### Características Técnicas
- ✅ Sin dependencias externas (JavaScript Vanilla)
- ✅ Código limpio y bien documentado
- ✅ Performance optimizado
- ✅ Compatible con navegadores modernos
- ✅ Arquitectura modular y escalable
- ✅ Archivo único HTML (fácil despliegue)

---

## 📦 Instalación y Uso

### Opción 1: Clonar el Repositorio

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/quantum-phygital-app.git

# Navegar al directorio
cd quantum-phygital-app

# Abrir index.html en tu navegador
# O usar un servidor local:
python -m http.server 8000
# Luego visita: http://localhost:8000
```

### Opción 2: Descargar ZIP

1. Click en el botón verde **"Code"** → **"Download ZIP"**
2. Extrae el archivo
3. Abre `index.html` en tu navegador

### Opción 3: GitHub Pages (Recomendado)

El sitio está desplegado automáticamente en GitHub Pages. Solo visita la URL de demo arriba.

---

## 📖 Protocolo de Uso (SOP)

### Fase 1: Agendamiento (Pre-visita)
1. Cliente accede a `prueba.quantum.com.bo`
2. Selecciona modelo (E4/Kaiyi) y tipo de ruta
3. Reserva horario disponible
4. Recibe Boarding Pass (código QR) por WhatsApp

### Fase 2: Recepción en Tienda
1. Cliente llega a sucursal
2. Asesor escanea QR del cliente
3. Sistema carga perfil automáticamente
4. Se determina disponibilidad de vehículo real

### Fase 3: Experiencia Virtual
1. Protocolo de higiene (limpieza de equipos)
2. Cliente se sienta en asiento real de Quantum
3. Asesor configura escenario desde la tablet
4. Sesión de 3-5 minutos de conducción virtual
5. Venta activa: mostrar telemetría en pantalla externa

### Fase 4: Cierre
1. Finalizar sesión
2. Anclaje de venta (vincular experiencia virtual con real)
3. Guardar datos en CRM
4. Seguimiento post-visita

---

## 🎯 Casos de Uso

### Para Asesores de Ventas
- ✅ Gestionar múltiples clientes simultáneamente
- ✅ Registrar notas y observaciones en tiempo real
- ✅ Acceso rápido a información del cliente
- ✅ Monitorear telemetría durante la simulación
- ✅ Generar reportes de actividad diaria

### Para Gerentes de Sucursal
- ✅ Visualizar métricas del día (test drives, simulaciones, ventas)
- ✅ Monitorear ocupación del simulador
- ✅ Analizar patrones de preocupaciones de clientes
- ✅ Optimizar flujo de atención

### Para Clientes
- ✅ Experimentar el vehículo en condiciones reales de La Paz
- ✅ Verificar capacidades en pendientes extremas
- ✅ Comparar modelos E4 vs Kaiyi
- ✅ Tomar decisiones informadas de compra

---

## 🚀 Roadmap y Futuras Mejoras

### v2.0 (Próximamente)
- [ ] Integración real con API de CRM (Salesforce/HubSpot)
- [ ] Base de datos para persistencia de sesiones
- [ ] Generación automática de reportes PDF
- [ ] Dashboard analytics para gerencia
- [ ] Multi-idioma (Español/Inglés/Aymara/Quechua)

### v3.0 (Futuro)
- [ ] App móvil nativa (iOS/Android)
- [ ] Integración con sistema de reservas online
- [ ] IA para recomendaciones personalizadas
- [ ] Gamificación y rankings de asesores
- [ ] Integración con WhatsApp Business API

---

## 👥 Equipo y Contribuciones

### Autor Principal
**Quantum Motors - Equipo de Innovación Digital**  
Sucursal La Paz, Bolivia

### Contribuciones
Las contribuciones son bienvenidas. Por favor:
1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. Commit tus cambios (`git commit -m 'Agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo [LICENSE](LICENSE) para más detalles.

---

## 📞 Contacto y Soporte

### Sucursal La Paz
- 📍 **Dirección**: Av. Principal, La Paz, Bolivia
- 📞 **Teléfono**: +591 2 XXX-XXXX
- 📧 **Email**: ventas@quantummotors.com.bo
- 🌐 **Web**: www.quantummotors.com.bo

### Soporte Técnico
- 💻 **GitHub Issues**: [Reportar un problema](https://github.com/tu-usuario/quantum-phygital-app/issues)
- 📧 **Email**: soporte@quantummotors.com.bo

---

## 🙏 Agradecimientos

- **Assetto Corsa** por proporcionar el motor de simulación base
- **Anthropic Claude** por asistencia en el desarrollo
- **Equipo de Quantum Motors** por la visión phygital innovadora
- **Comunidad Open Source** por las herramientas y recursos

---

## 🌟 ¿Te Gusta el Proyecto?

Si este proyecto te resulta útil, considera:
- ⭐ Darle una estrella en GitHub
- 🔄 Compartirlo con otros concesionarios
- 💬 Dejar tus comentarios y sugerencias
- 🤝 Contribuir con mejoras

---

<div align="center">

**💚 Desarrollado con tecnología de punta para transformar la experiencia de ventas automotrices**

[![GitHub](https://img.shields.io/badge/GitHub-quantum--phygital--app-green?style=for-the-badge&logo=github)](https://github.com/tu-usuario/quantum-phygital-app)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/es/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/es/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/es/docs/Web/JavaScript)

---

**Quantum Motors** • *Movilidad Eléctrica del Futuro*

</div>
