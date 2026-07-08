# Brief de construcción — Lumière Beauty Clinic

Documento para pegar en Claude Code y comenzar a construir el sitio web.

---

## 1. Marca

- **Nombre:** Lumière Beauty Clinic
- **Rubro:** Clínica de estética y bienestar (Guatemala)
- **Tono / voz:** Elegante, sereno, cálido y profesional. En español.
- **Tipografías (Google Fonts):**
  - Títulos: Cormorant Garamond (400/500/600, con itálicas)
  - Texto: Jost (300/400/500)
- **Paleta de color:**
  | Uso | Color |
  |---|---|
  | Fondo (marfil) | `#F6F2EA` |
  | Tarjeta | `#FFFDF8` |
  | Tinta / texto principal | `#22201B` |
  | Texto suave | `#6E685C` |
  | Línea / bordes | `#E8E1D4` |
  | Dorado (acento) | `#C79A3C` |
  | Dorado profundo | `#9E7521` |

---

## 2. Estructura / secciones

1. **Inicio (Hero)** — titular "Realza tu belleza natural" + botón "Agenda tu valoración"
2. **Servicios** — lista de tratamientos con precio de entrada
3. **Clínica (Sobre)** — texto de marca + estadísticas (+8 años, +2k clientas, 100% planes a medida)
4. **Productos** — skincare coreano (K-beauty), 4 pasos
5. **Testimonios** — reseñas de clientas
6. **Precios / Paquetes** — 3 planes
7. **Contacto** — formulario de cita + datos
8. **Sucursales** — 3 sedes con enlace a Google Maps
9. **Footer** — logo, redes, copyright
10. **Botón flotante de WhatsApp** (fijo)

---

## 3. Contenido real

### Servicios
- **Faciales clínicos profesionales** — Limpieza profunda, hidratación y protocolos para manchas, acné y firmeza con tecnología de grado médico. *Desde Q450*
- **Depilación láser** — Piel suave y libre de vello con equipos de última generación. Sesiones cómodas y resultados duraderos. *Desde Q300*
- **Reducción de medidas** — Tratamientos corporales no invasivos para moldear la silueta, reducir grasa localizada y tonificar. *Desde Q600*

### Paquetes
- **Facial Signature** — Q1,200 · 3 sesiones (valoración personalizada, limpieza profunda, tratamiento a medida, seguimiento incluido)
- **Ritual Lumière** (favorito) — Q2,400 · Rostro + cuerpo · 5 sesiones (facial clínico, depilación láser, sesión corporal, producto de regalo, prioridad de agenda)
- **Silueta** — Q1,800 · 4 sesiones (diagnóstico corporal, reducción de medidas, tonificación, plan de mantenimiento)

### Productos (K-Beauty, ritual coreano)
- Paso 01 · Limpieza — **Gel limpiador de té verde** — Q180
- Paso 02 · Esencia — **Esencia de fermentos** — Q320
- Paso 03 · Tratamiento — **Serum de ácido hialurónico** — Q380
- Paso 04 · Protección — **Protector solar SPF 50+** — Q260

### Sucursales
- **Quetzaltenango** — Torre Pradera Xela — 4to Nivel, Torre Pradera Xela. Lun–Sáb 8:00–18:00
  - Maps: https://www.google.com/maps/search/?api=1&query=14.8509436,-91.5354877
- **Huehuetenango** — Paseo Lucía — 2do Nivel, Paseo Lucía, zona 5. A un costado del IGSS. Lun–Sáb 8:00–18:00
  - Maps: https://maps.app.goo.gl/eBMYYAfW6CaNsFmg9
- **Guatemala** — Distrito Vilaflor — 4to Nivel, Clínica 434, Distrito Vilaflor, Km 16.5 CAES. Lun–Sáb 8:00–18:00
  - Maps: https://www.google.com/maps/search/?api=1&query=14.54263084,-90.45266216

### Contacto
- WhatsApp: **+502 4830 6017** → `https://wa.me/50248306017`
- Horario: Lunes a Sábado, 8:00 a 18:00
- Sedes: Xela · Huehuetenango · Guatemala

---

## 4. Requisitos técnicos

- **Stack sugerido:** HTML + CSS (o Next.js + React si se quiere administrable). *Definir.*
- **Formulario de cita:** campos Nombre, Teléfono, Tratamiento de interés. Debe enviar a WhatsApp (mensaje prellenado) o a un correo.
- **Botón flotante de WhatsApp** en todas las páginas.
- **Responsive** (móvil primero).
- **SEO básico:** títulos, meta descripción, Open Graph, texto alternativo en imágenes.
- **Google Maps** embebido o enlazado por sucursal.
- **Rendimiento:** carga rápida, imágenes optimizadas (WebP).
- **Analítica:** Google Analytics / Meta Pixel (opcional).

---

## 5. Imágenes a proveer (pendientes)

El diseño actual está sin fotos para mantenerlo sobrio. Cuando estén disponibles, incorporar:
- Retrato editorial para el hero
- Fotos de cabina / tratamientos (facial, láser, corporal)
- Fotos del equipo / especialistas
- Fotos de producto (4 pasos K-beauty)
- Ambiente / recepción para galería (opcional)
