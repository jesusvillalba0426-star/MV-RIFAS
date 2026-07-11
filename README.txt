MV RIFAS – LISTO PARA NETLIFY

Configuración inicial:
- Números 0001–0500
- Precio $20 MXN
- WhatsApp +52 871 385 9285
- Firebase ya integrado

ANTES DE USAR:

1. En Firebase > Authentication:
   - Habilita Correo/contraseña.
   - Habilita Anónimo.
   - Crea tu usuario administrador.

2. Copia el UID del usuario administrador.

3. En Firestore crea:
   Colección: admins
   Documento: pega el UID
   Campo: active
   Tipo: boolean
   Valor: true

4. En Firestore > Reglas:
   Copia todo el contenido de firestore.rules y publícalo.

5. Publica estos archivos en GitHub/Netlify.

6. Entra a /admin.html, inicia sesión y pulsa:
   CREAR DATOS INICIALES

7. Desde el panel podrás:
   - Cambiar título, descripción, premio, fecha e imagen.
   - Marcar números disponibles, apartados o vendidos.
   - Confirmar pagos y liberar apartados.

IMPORTANTE:
No dejes Firestore en modo de prueba. La clave web de Firebase no es una contraseña; la seguridad depende de Authentication y las reglas.
