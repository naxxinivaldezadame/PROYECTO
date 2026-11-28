# PROYECTO

## Artículo y exposición (Obras públicas)

**Referencia (APA 7):**
Hurtado Avilés, G., González Casiano, U., Maldonado Mejía, M. T., & Zagal Flores, R. E. (2026). *From synthetic seeds to federal records: An extended dimensional data warehouse for municipal public works with a measured lakehouse layer* [Manuscript]. GitHub. https://github.com/gabrielhuav/PublicMunicipalWorks_IJCOPI/blob/main/paper/ijcopi/Paper37_IJCOPI_v1_extendida.docx

### Mejora 1: hacer más rápida la lista de obras
- **Limitación:** `/api/public/obras` tarda 566 ms porque envía todas las obras en una sola respuesta. Con 10 usuarios a la vez atiende solo 3.4 peticiones por segundo.
- **Qué cambiaríamos:** enviar las obras por páginas (por ejemplo, 50 por página) y guardar en caché las respuestas más pedidas.
- **Cómo lo comprobaríamos:** repetir `scripts/medir_rendimiento.py` con la misma configuración. Funciona si baja el tiempo medio y sube el número de peticiones por segundo.

### Mejora 2: hacer que la sesión del ciudadano expire
- **Limitación:** el token de sesión del ciudadano está firmado con HMAC, pero nunca expira.
- **Qué cambiaríamos:** guardar una fecha de vencimiento dentro del token y rechazarlo cuando pase (por ejemplo, después de 1 hora).
- **Cómo lo comprobaríamos:** hacer una prueba con un token vencido, que debe ser rechazado, y otra con un token vigente, que debe seguir funcionando.

### Presentación
[Ver presentación](docs/presentacion.pdf)

### Aportaciones por integrante

| Integrante | Aportación |
|---|---|
| Tu nombre | Lectura del manuscrito, resumen, mejoras y presentación |
| Nombre 2 | ... |
