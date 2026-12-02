# 📱 Lista de Privacidad Móvil y OPSEC (2026 — ES)

> Guía práctica en formato checklist para reducir el rastreo en **Android, iPhone y GrapheneOS** sin alarmismo.  
> Autor: **[Radosław Zwolan](https://radoslawzwolan.com/about-us)** — autor de **[¿Te espía tu teléfono? Cómo las grandes corporaciones y los gobiernos rastrean cada uno de tus pasos](https://radoslawzwolan.com/b/6ChIN)**.

🌐 Otros idiomas: [🇬🇧 English](../README.md) | [🇵🇱 Polski](checklist-pl.md) | [🇳🇱 Nederlands](checklist-nl.md)

---

## 🔍 1. Audita tu móvil ahora mismo (5 minutos)

- [ ] **Desinstala apps que no usas** — una app que no está instalada no puede enviar datos.
- [ ] **Android:** Revisa `Ajustes → Seguridad y privacidad → Privacidad → Panel de privacidad`.
- [ ] **iPhone:** Activa `Privacidad y seguridad → Informe de privacidad de las apps` y ejecuta `Comprobación de seguridad`.

📖 *Guía paso a paso:* [Cómo saber si tu teléfono te espía y detener el rastreo en segundo plano (2026)](https://radoslawzwolan.com/blog/blog-es/como-saber-si-tu-telefono-te-espia-detener-rastreo-segundo-plano)

---

## 🤖 2. Android estándar (15 minutos)

- [ ] **Administrador de permisos:** Cambia *Ubicación* a `Solo mientras se usa` o `No permitir` y desactiva **Ubicación precisa** donde no hace falta.
- [ ] **Eliminar ID de publicidad (AAID):** `Privacidad → Anuncios → Eliminar ID de publicidad`.
- [ ] **Escaneo oculto de Wi-Fi y Bluetooth:** `Ubicación → Servicios de ubicación` → desactiva **Búsqueda de Wi-Fi** y **Búsqueda de Bluetooth**.
- [ ] **DNS privado:** `Redes e internet → DNS privado` → escribe `dns.quad9.net`.
- [ ] **Desactivar 2G:** `Redes e internet → Tarjetas SIM → Permitir 2G` → **DESACTIVAR** (protege frente a antenas falsas / IMSI-catchers).
- [ ] **Cuenta de Google y Gemini:** Revisa `myactivity.google.com`, desactiva la **Cronología** en Google Maps y el historial en Gemini.

---

## 🍎 3. iPhone / iOS (15 minutos)

- [ ] **Bloquear rastreo entre apps:** `Privacidad y seguridad → Rastreo` → desactiva **Permitir que las apps soliciten rastrearte**.
- [ ] **Ubicaciones importantes:** `Localización → Servicios del sistema → Ubicaciones importantes` → borrar historial y desactivar.
- [ ] **Publicidad y analíticas de Apple:** Desactiva **Anuncios personalizados** y todas las opciones en `Análisis y mejoras`.
- [ ] **Protección en caso de robo del dispositivo:** Activa en `Face ID y código`.
- [ ] **Protección avanzada de datos en iCloud:** Activa el cifrado de extremo a extremo para copias y fotos.

---

## 🛡️ 4. GrapheneOS en 2026 — inicio rápido

- [ ] **Hardware compatible:** Verifica `grapheneos.org/faq#supported-devices` (finales de 2026 recomendados: **Pixel 8/8a, 9/9a, 10/10a/10 Pro**; revisa el estado de MTE del Pixel 11 y evita modelos bloqueados por operadoras de EE. UU.).
- [ ] **Perfiles y apps bancarias:** Mantén el perfil principal sin Google y usa **Google Play en sandbox** únicamente en un perfil dedicado (p. ej. `Banco`). Consulta la lista comunitaria en `PrivSec.dev`.
- [ ] **Permisos por app:** Corta el permiso de **Red** en apps offline, revoca **Sensores** y usa **Storage Scopes** y **Contact Scopes**.

📖 *Análisis completo:* [GrapheneOS en 2026: ¿vale la pena instalarlo y funcionan las apps bancarias?](https://radoslawzwolan.com/blog/blog-es/grapheneos-2026-vale-la-pena-apps-bancarias-guia)

---

## 📚 El manual completo (41 casos reales + GrapheneOS de la A a la Z)

👉 **[Ver la edición en español de *¿Te espía tu teléfono?* (EPUB sin DRM)](https://radoslawzwolan.com/b/6ChIN)** | **[Leer Blog ES](https://radoslawzwolan.com/blog/blog-es)**
