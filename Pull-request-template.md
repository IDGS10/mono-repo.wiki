---
# Establecer Convenciones de Nomenclatura

## Ramas: Utiliza un formato descriptivo, por ejemplo:
* feature/nombre-de-la-funcionalidad
* bugfix/descripcion-del-bug
* refactor/nombre-del-refactor

## Pull Requests: El título debe ser conciso y elocuente. Puedes incluir el tipo de cambio y una breve descripción:
* feat: Implementar autenticación de usuarios
* fix: Corregir error de paginación en listado
* docs: Actualizar README con instrucciones de instalación
---

## 🚀 Descripción del Cambio

Por favor, describe detalladamente los cambios introducidos en esta Pull Request. ¿Qué problema resuelve o qué nueva funcionalidad implementa? Sé lo más específico posible.

**Ejemplo:**
Esta PR implementa la funcionalidad de registro de usuarios, permitiendo a los nuevos usuarios crear una cuenta con email y contraseña. Se corrige un error en la paginación del listado de productos que mostraba resultados duplicados.

---

## ✅ Lista de Verificación

Marca las casillas que apliquen antes de solicitar la revisión:

- [ ] He revisado mi propio código y he eliminado cualquier código comentado o de depuración innecesario.
- [ ] Mi código sigue las guías de estilo del proyecto (linter, formateador, etc.).
- [ ] He añadido/actualizado la documentación si los cambios lo requieren.
- [ ] He añadido pruebas que cubren mis cambios (unitarias, de integración, etc.).
- [ ] Todas las pruebas existentes (y las nuevas) pasan correctamente.
- [ ] Los commits de esta PR son atómicos y el historial es limpio y legible.
- [ ] Los cambios han sido probados en un entorno de desarrollo.

---

## 📝 Cambios Realizados

Enumera de forma concisa los cambios principales que se han realizado en esta PR. Puedes usar bullet points.

* [Cambio 1]
* [Cambio 2]
* [Cambio 3]

---

## 🧪 ¿Cómo Probar estos Cambios?

Proporciona instrucciones claras y concisas para que los revisores puedan probar tus cambios. Esto es crucial para acelerar el proceso de revisión.

**Ejemplo:**
1.  Clona esta rama: `git checkout feature/registro-usuarios`
2.  Instala las dependencias: `npm install`
3.  Inicia el servidor de desarrollo: `npm run dev`
4.  Navega a `http://localhost:3000/registro`.
5.  Intenta registrar un nuevo usuario con los siguientes datos: `email: test@example.com`, `password: password123`.
6.  Verifica que el usuario se crea correctamente en la base de datos y que se redirige a la página de inicio.

---

## 📸 Capturas de Pantalla / GIFs (Opcional)

Si los cambios son visuales, adjunta capturas de pantalla o GIFs que demuestren la nueva funcionalidad o corrección.

---

## 🔗 Issues Relacionados

Si esta PR cierra o está relacionada con algún issue existente, por favor enlázalo aquí.

**Ejemplo:**
Cierra #123
Relacionado con #456

---

## 🙋‍♀️ Preguntas Adicionales para los Revisores (Opcional)

Si tienes alguna duda o necesitas feedback específico sobre alguna parte de tu código.

**Ejemplo:**
¿Qué opinan sobre la implementación del manejo de errores en el formulario de registro?
¿Creen que el componente `UserCard` podría ser más genérico?

---