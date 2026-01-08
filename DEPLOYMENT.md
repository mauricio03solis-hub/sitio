# Despliegue en Render (Guía rápida)

Sigue estos pasos para desplegar la aplicación en Render usando PostgreSQL (recomendado):

1. Subir el repositorio a GitHub/GitLab/Bitbucket y conectar en Render.
2. Crear un nuevo **Web Service** en Render apuntando al repositorio y rama deseada.
3. En **Build Command** deja el valor por defecto (Render detecta Python y ejecuta `pip install -r requirements.txt`).
4. En **Start Command** coloca:

   ```
   gunicorn app:app
   ```

5. Crear una base de datos administrada (Postgres) en Render o usar un servicio externo y copiar la variable `DATABASE_URL` al panel de Environment Variables del servicio Web.

6. Añadir también estas variables de entorno en Render:
   - `SECRET_KEY` (valor secreto para Flask)
   - `ADMIN_USER` y `ADMIN_PASS` (credenciales del administrador)

7. Importante: Render usa un sistema de ficheros efímero. No confíes en SQLite en producción; usa Postgres y la variable `DATABASE_URL`.

8. Inicializar la base de datos (crear la tabla `egresados`): al inicio la app intentará ejecutar `init_db()` automáticamente cuando Gunicorn importe la app, pero si prefieres hacerlo manual:

   - Conecta por shell al servicio y ejecuta:
     ```bash
     python -c "from database.db import init_db; init_db()"
     ```

9. Verifica en los logs que la aplicación arrancó correctamente y que no aparecen errores de conexión.

10. (Opcional) Para migraciones futuras considera usar `Flask-Migrate` / `Alembic` para versionar cambios de esquema.

¡Listo! Con esto la app debería funcionar en Render utilizando Postgres y `gunicorn`.
