# Especificación: nueva web de ogiterapia.com

Estado: **borrador v0.1**, 17 de diciembre de 2026. Las preguntas abiertas están marcadas con **❓** y se recogen al final.

## 1. Objetivo

Sustituir la web actual por una web visual en **ogiterapia.com** que:

1. explique en pocas líneas qué hace ogiterapia (talleres de pan y masa madre) y quién está detrás;
2. muestre los talleres que vienen y los últimos realizados, con fotos;
3. dé acceso a las hojas de mano de cada taller (como la de talleres.ogiterapia.com);
4. permita **reservar plaza y pagar online**.

### Fuera de alcance en la primera versión

- Tienda de productos (masa madre, harinas, libros).
- Área privada de usuario o cuentas.
- Blog.
- Edición de contenidos por el propio Edu sin código: las actualizaciones las hace Claude cuando se le piden.

## 2. Públicos

| Público | Qué busca | Qué debe encontrar en 10 segundos |
|---|---|---|
| Quien descubre ogiterapia (Instagram, boca a boca, Google) | Saber de qué va y si le interesa | Qué es, fotos de talleres, próximo taller con fecha y precio |
| Quien ya quiere apuntarse | Reservar | Botón de reserva, plazas libres, condiciones |
| Asistente a un taller | Repasar lo aprendido | La hoja de mano de su taller, legible en el móvil e imprimible |
| Obradores y espacios colaboradores | Ver cómo se les presenta | Su logo, enlace y los talleres hechos juntos |

## 3. Mapa del sitio

```
/                           Portada
/talleres/                  Próximos talleres + archivo de talleres pasados
/talleres/<taller>/         Ficha de un taller (próximo o pasado)
/talleres/<taller>/hoja/    Hoja de mano del taller (+ PDF)
/sobre/                     Sobre ogiterapia y Edu
/colaboradores/             Obradores y espacios (puede ir como bloque en la portada) ❓
/reserva/ok/                Confirmación tras el pago
/condiciones/               Condiciones de reserva y cancelación
/aviso-legal/ /privacidad/ /cookies/
```

`talleres.ogiterapia.com` redirige a la hoja del taller de pan de diciembre de 2026 en la web nueva, para que no se rompan los enlaces y códigos QR ya repartidos.

## 4. Contenido por página

### 4.1 Portada

1. **Cabecera**: logo de ogiterapia, menú (Talleres, Sobre, Contacto), Instagram y email.
2. **Presentación**: una o dos frases sobre qué es ogiterapia y una foto grande.
3. **Próximo taller**: título, fecha, lugar, precio, plazas libres y botón **Reservar**. Si no hay ninguno programado: «Próximamente» y un enlace a Instagram o al email para enterarse.
4. **Últimos talleres**: rejilla de 3 a 6 talleres pasados, con foto, título y fecha; cada uno lleva a su ficha.
5. **Galería**: mosaico de fotos sacadas de @ogiterapia.
6. **Colaboradores**: logos (por ejemplo, Amasarte Labea).
7. **Pie**: @ogiterapia, edu@ogiterapia.com, enlaces legales.

### 4.2 Ficha de taller

- Título, fechas y horario, lugar (con enlace a mapa), precio, plazas totales y libres, duración.
- Qué se aprende, a quién va dirigido, qué hay que llevar, qué se lleva el asistente.
- Fotos del taller (galería).
- Colaborador, si lo hay.
- **Reservar** (solo si el taller es futuro y quedan plazas). Con el aforo completo: «Completo» y opción de apuntarse a lista de espera por email ❓.
- Enlace a la **hoja de mano** (se puede publicar antes, durante o después del taller ❓).

### 4.3 Hoja de mano

Mismo formato que la actual: legible en el móvil, con índice, imprimible y con PDF descargable. La hoja actual se migra tal cual.

### 4.4 Sobre ogiterapia

Quién es Edu, cómo enseña, por qué «ogiterapia», fotos. Texto a redactar con Edu.

## 5. Reservas y pago online

### Flujo

1. En la ficha, el usuario pulsa **Reservar** y elige el número de plazas.
2. Se abre la página de pago de **Stripe Checkout**: nombre, email, teléfono, aceptación de las condiciones y pago con tarjeta, Apple Pay o Google Pay.
3. Tras pagar, vuelve a `/reserva/ok/` y recibe un email de confirmación (recibo de Stripe y mensaje propio).
4. Edu recibe un aviso de cada reserva y ve la lista de asistentes por taller en el panel de Stripe.

### Requisitos

- **Aforo**: no se puede vender más plazas de las que hay. El contador de plazas libres de la web se actualiza con cada venta.
- **Cancelaciones y devoluciones**: según las condiciones de reserva. Las devoluciones se hacen a mano desde el panel de Stripe.
- **Condiciones de reserva**: hay que aceptarlas antes de pagar. Base posible: el documento «Ogiterapia: Condiciones de reserva de plaza» de Google Drive (2018), revisado y actualizado.
- Sin cuentas de usuario.

### Opción técnica recomendada

Depende del alojamiento (sección 8). Con la opción A: Stripe Checkout creado por una función de Netlify que, antes de cobrar, comprueba las plazas vendidas de ese taller. Si se prefiere no tener nada de servidor, la alternativa más simple es un **Payment Link** de Stripe por taller con límite de pagos, aunque da menos control sobre el aforo cuando se reservan varias plazas a la vez. Se decide en el plan de implementación.

❓ Edu dice que la reserva «ya la hemos mirado anteriormente»: hay que confirmar qué se decidió entonces (plataforma, Bizum, transferencia…).

## 6. Fotos y vídeo desde Instagram

La web no depende de Instagram para funcionar.

- **Recomendado**: para cada taller, Edu elige las publicaciones de @ogiterapia que quiere mostrar (basta con pasar los enlaces o las fotos originales). Las imágenes se optimizan y se guardan en la propia web. Es rápido, fiable y no se rompe si Instagram cambia.
- **Opcional, más adelante**: un bloque con «últimas publicaciones» automático. Requiere que @ogiterapia sea una cuenta profesional (de empresa o de creador) conectada a una página de Facebook y un token de la API de Instagram que hay que renovar.

## 7. Diseño visual

- **Muy visual**: fotos grandes y protagonistas, poco texto en portada.
- Se parte de la identidad actual (sistema de diseño «OGI terapia» y hoja de mano): granate `#4a1815`, cian `#56c7d7`, grafito `#393536`, papel `#e9e9e9`; tipografías Bricolage Grotesque (títulos) y Literata (texto).
- Primero el móvil (la mayoría llegará desde Instagram) y que funcione bien en ordenador.
- Modo oscuro, como la hoja actual.
- Accesibilidad WCAG 2.1 AA: contraste, texto alternativo en todas las fotos, navegable con teclado.

## 8. Requisitos técnicos

- **Web estática** generada a partir de archivos de contenido: un archivo por taller con sus datos (fechas, precio, plazas, fotos, hoja). Añadir un taller = añadir un archivo. Generador propuesto: **Astro**.
- **Situación actual**: ogiterapia.com (dominio, web y probablemente el correo edu@ogiterapia.com) está en **IONOS**. talleres.ogiterapia.com está en **Netlify**.
- **Alojamiento**: hay dos opciones ❓:
  - **A. Web en Netlify, dominio y correo en IONOS (recomendada).** En el panel DNS de IONOS se cambian solo los registros de la web (`@` y `www`) para que apunten a Netlify; los de correo (MX, SPF, DKIM) no se tocan. Hay despliegue automático desde GitHub, funciones para Stripe y todo queda junto a talleres.ogiterapia.com. Se puede dar de baja el hosting web de IONOS si no se usa para otra cosa (mantener el dominio y el correo).
  - **B. Todo en IONOS.** Se sube la web estática por SFTP. No hay funciones de Netlify: el pago tendría que ir con Payment Links de Stripe o con código PHP en IONOS, y el despliegue no es automático.
- **Repositorio**: ❓ uno nuevo para la web (recomendado) o reutilizar `pitorro/talleres-ogiterapia`.
- **Dominio**: con la opción A, ogiterapia.com y www apuntan a Netlify **sin tocar los registros de correo**, para que edu@ogiterapia.com siga funcionando. Antes del cambio se guarda una copia de la web actual de IONOS y de toda la zona DNS. ❓ ¿Qué hay ahora publicado en ogiterapia.com y hay algo que conservar?
- **Rendimiento**: imágenes en formatos modernos y tamaños adaptados; la portada carga en menos de 2,5 s en un móvil con 4G.
- **SEO**: indexable (la actual tiene `noindex`), títulos y descripciones por página, datos estructurados `Event` en cada taller y tarjetas para compartir en redes (Open Graph).
- **Analítica**: sin cookies, por ejemplo Netlify Analytics o Plausible ❓, para no necesitar banner de cookies.

## 9. Legal (España)

- Aviso legal, política de privacidad (RGPD) y, si hay cookies no técnicas, política de cookies.
- Condiciones de reserva y cancelación visibles antes del pago. Hay que comprobar con una fuente fiable la excepción al derecho de desistimiento para servicios de ocio con fecha concreta.
- Datos del titular para la facturación: autónomo o empresa, NIF. ❓

## 10. Criterios de aceptación (v1)

1. La portada de ogiterapia.com muestra presentación, próximo taller, últimos talleres con fotos y galería, y se ve bien en móvil y en ordenador.
2. Hay al menos una ficha de taller pasado (pan con masa madre, diciembre de 2026) con fotos y su hoja de mano.
3. Se puede reservar y pagar un taller de prueba en modo de pruebas de Stripe; la plaza se descuenta y llegan los emails a cliente y a Edu.
4. Con el aforo completo, la web no deja reservar.
5. `talleres.ogiterapia.com` redirige a la hoja migrada.
6. El correo de edu@ogiterapia.com sigue funcionando tras el cambio de dominio.
7. Las páginas legales están publicadas.
8. Revisión de accesibilidad sin fallos graves.

## 11. Preguntas abiertas

1. ❓ **Reserva**: ¿qué se decidió cuando lo mirasteis (plataforma, métodos de pago)?
2. ❓ **Alojamiento**: ¿opción A (web en Netlify, dominio y correo en IONOS) u opción B (todo en IONOS)? ¿Qué hay ahora en ogiterapia.com que haya que conservar? ¿El correo edu@ogiterapia.com es de IONOS?
3. ❓ **Repositorio**: ¿uno nuevo, por ejemplo `pitorro/ogiterapia-web`?
4. ❓ **Talleres pasados**: ¿cuáles mostrar? Para cada uno, título, fecha, lugar y fotos o publicaciones de Instagram.
5. ❓ **Hojas de mano**: ¿son públicas o solo para asistentes (enlace no listado)?
6. ❓ **Lista de espera** cuando un taller está completo: ¿sí o no?
7. ❓ **Idiomas**: ¿solo castellano o también euskera?
8. ❓ **Facturación**: ¿autónomo o empresa? ¿Hace falta factura con datos fiscales?
9. ❓ **Colaboradores**: ¿página propia o bloque en la portada? ¿Qué colaboradores?
10. ❓ **Textos**: la presentación y el «Sobre» ¿los redacta Edu o hago una propuesta?
