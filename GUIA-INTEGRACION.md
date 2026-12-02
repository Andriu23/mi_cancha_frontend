# Mi Cancha — integración local
1. Iniciar MySQL y crear la base `proyecto_mi_cancha` si no existe. Revisar `src/main/resources/application-dev.properties` (DB_USER, DB_PASSWORD, DB_URL). No borrar tablas existentes. Hacer copia de seguridad antes de actualizar.
2. Abrir backend como proyecto Gradle con JDK 21. Ejecutar `gradlew.bat bootRun` en Windows o MicanchaApplication en IntelliJ. Puerto 8080.
3. Abrir frontend en VS Code y ejecutar Live Server en puerto 5500. API: http://localhost:8080/mi-cancha/api.
4. Administrador de desarrollo original: admin@admin.com / 123admin (si no se cambió previamente). No usar estas credenciales en producción.
5. Las 14 canchas originales se insertan al arrancar si no existen. Sus direcciones originales solo identifican ciudad y país. La eliminación es lógica para conservar el historial.
6. Registrar cliente, iniciar sesión, seleccionar cancha y horario futuro, agregar detalle, completar formulario y confirmar. Se guarda una cabecera y todos sus detalles en una transacción. El borrador previo a confirmar queda en el navegador. No se importan reservas locales antiguas ni canchas locales adicionales automáticamente.
7. Verificar en MySQL:
```sql
USE proyecto_mi_cancha;
SELECT id,nombre,ciudad,estado FROM canchas;
SELECT * FROM reservas;
SELECT * FROM detalle_reservas;
SELECT r.id AS reserva, r.usuario_id, c.nombre, d.fecha_reserva, d.hora_inicio, d.cantidad_horas, d.total, d.moneda, d.estado FROM reservas r JOIN detalle_reservas d ON d.reserva_id=r.id JOIN canchas c ON c.id=d.cancha_id;
```
La selección de método de pago no realiza cobros. Verificación: sintaxis JavaScript; compilación Java y prueba MySQL pendientes porque el entorno no pudo descargar Gradle.
