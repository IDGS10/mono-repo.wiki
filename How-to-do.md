# How to do 

1. **Antes de empezar a trabajar:**
   ```bash
   git checkout main        # Ir a la rama principal
   git pull                 # Actualizar tu rama principal
   git checkout -b feature/tu-nombre-descriptivo  # Crear tu rama de trabajo
   ```

2. **Mientras trabajas:**
   ```bash
   # Cada cierto tiempo o al finalizar una característica:
   git add .               # Añadir cambios
   git commit -m "tipo: descripción corta de cambios"  # Guardar cambios
   ```

3. **Si necesitas pausar tu trabajo:**
   ```bash
   git stash save "Descripción de lo que estabas haciendo"  # Guardar temporalmente
   ```

4. **Antes de enviar tus cambios:**
   ```bash
   git checkout main        # Volver a la rama principal
   git pull                 # Actualizar
   git checkout feature/tu-nombre-descriptivo  # Volver a tu rama
   git merge main           # Incorporar los cambios nuevos
   # Resolver conflictos si aparecen
   git push -u origin feature/tu-nombre-descriptivo  # Subir cambios
   ```

5. **Para solicitar revisión:**
   - Crea un Pull Request en GitHub
   - Espera a que 2 compañeros lo revisen
   - Realiza los cambios que te sugieran

---

## 📋 PASO A PASO DETALLADO PARA DESARROLLADORES

### 🔍 1. Comenzar un nuevo trabajo

#### Paso 1: Actualiza tu repositorio local
```bash
# SIEMPRE comienza con la rama principal actualizada
git checkout main
git pull
```

#### Paso 2: Crea una rama para tu tarea
```bash
# La nomenclatura debe seguir este formato:
# - feature/breve-descripcion (para nuevas funcionalidades)
# - fix/breve-descripcion (para correcciones)
# - hotfix/breve-descripcion (para arreglos urgentes)
# - refactor/breve-descripcion (para mejoras de código existente)

# Ejemplos:
git checkout -b feature/login-google
git checkout -b fix/error-404-perfil
git checkout -b hotfix/fallo-seguridad
```

⚠️ **IMPORTANTE**: El nombre de la rama debe ser en inglés o español (según lo acordado por el equipo), usar guiones para separar palabras, y ser descriptivo pero breve.

#### Paso 3: Trabaja en tu código
Realiza los cambios necesarios en tu código. No olvides probar tu código localmente antes de hacer commit.

#### Paso 4: Guarda tus cambios
```bash
# Ver qué archivos has modificado
git status

# Añadir todos los cambios
git add .

# O añadir archivos específicos (recomendado)
git add archivo1.js archivo2.js

# Hacer commit con un mensaje descriptivo
git commit -m "feat: implementado botón de login con Google"
```

⚠️ **FORMATO DE MENSAJE DE COMMIT**:
- `feat`: nueva funcionalidad
- `fix`: corrección de error
- `docs`: cambios en documentación
- `style`: cambios de formato, espacios, etc.
- `refactor`: mejora de código sin cambiar funcionalidad
- `test`: añadir o corregir pruebas
- `chore`: tareas de mantenimiento
- `initial`: para cosas iniciales como primer template etc ..

### 🔄 2. Mantener tu rama actualizada

#### Paso 1: Guardar tu trabajo actual si no está listo
```bash
# Si tus cambios no están listos para commit, guárdalos temporalmente
git stash save "WIP: Descripción de lo que estabas haciendo"
```

#### Paso 2: Actualizar con los cambios más recientes
```bash
# Actualizar la rama principal
git checkout main
git pull

# Volver a tu rama
git checkout feature/tu-nombre-descriptivo

# Incorporar cambios de la rama principal
git merge main
```

#### Paso 3: Recuperar tu trabajo guardado (si usaste stash)
```bash
# Ver lista de stashes
git stash list

# Recuperar el último stash
git stash pop

# O recuperar un stash específico
git stash apply stash@{0}
```

### 📤 3. Compartir tus cambios

#### Paso 1: Asegúrate de que tu código esté listo
- Ejecuta todas las pruebas localmente
- Asegúrate de que no haya errores de compilación
- Verifica que cumple con las guías de estilo

#### Paso 2: Envía tus cambios al repositorio remoto
```bash
# La primera vez que subes la rama
git push -u origin feature/tu-nombre-descriptivo

# Las siguientes veces
git push
```

#### Paso 3: Crea un Pull Request
1. Ve a GitHub
2. Navega a tu repositorio
3. Haz clic en "Pull Requests" > "New Pull Request"
4. Selecciona tu rama como "compare" y la rama principal como "base"
5. Llena la plantilla de PR con la siguiente información:
   - Título claro (ejemplo: "Implementa login con Google")
   - Descripción detallada de los cambios
   - Referencias a issues (#123)
   - Lista de pruebas realizadas
   - Capturas de pantalla (si aplica)
6. Haz clic en "Create Pull Request"

#### Paso 4: Seguimiento del Pull Request
1. Espera a que 2 compañeros lo revisen
2. Si te piden cambios:
   ```bash
   # Realiza los cambios solicitados
   git add .
   git commit -m "fix: ajustes según revisión"
   git push
   ```
3. Una vez aprobado, el PR será fusionado por el líder del equipo o por ti mismo si tienes permiso

### 🛠️ 4. Solucionar Conflictos

#### Paso 1: Identifica los conflictos
Cuando Git te muestre un mensaje de conflicto, abre los archivos marcados con `<<<<<<<`, `=======`, y `>>>>>>>`.

#### Paso 2: Resuelve los conflictos
1. Edita los archivos para mantener el código correcto
2. Elimina los marcadores de conflicto (`<<<<<<<`, `=======`, `>>>>>>>`)
3. Guarda los archivos

#### Paso 3: Completa la fusión
```bash
# Añade los archivos resueltos
git add .

# Completa la fusión
git commit -m "merge: resueltos conflictos con main"

# Sube los cambios
git push
```

### 🆘 5. Situaciones Comunes y Soluciones

#### ⚠️ "Olvidé hacer stash y necesito cambiar de rama"
```bash
# Guarda rápido tus cambios
git stash save "Cambios sin terminar"

# Ahora puedes cambiar de rama
git checkout otra-rama
```

#### ⚠️ "Hice commit en la rama equivocada"
```bash
# Si acabas de hacer el commit:
git reset HEAD~1 --soft  # Mantiene tus cambios en el área de preparación
git stash save "Cambios para mover a otra rama"
git checkout rama-correcta
git stash pop
git add .
git commit -m "mensaje correcto"
```

#### ⚠️ "Necesito deshacer mi último commit"
```bash
# Para deshacer el commit pero mantener los cambios
git reset HEAD~1 --soft

# Para eliminar completamente los cambios (¡CUIDADO!)
git reset HEAD~1 --hard
```

#### ⚠️ "Quiero ver qué he cambiado antes de hacer commit"
```bash
# Ver todos los cambios
git diff

# Ver cambios preparados para commit
git diff --staged
```

### 📝 6. Reglas Importantes

1. **NUNCA** hagas push directamente a `main` o `develop`
2. **SIEMPRE** crea una rama para cada tarea
3. **SIEMPRE** actualiza tu rama antes de crear un Pull Request
4. **SIEMPRE** espera al menos 2 revisiones antes de fusionar
5. **SIEMPRE** elimina tu rama después de que se fusione
6. **NUNCA** fusiones tu propio PR sin revisión (excepto emergencias)
7. **SIEMPRE** prueba tus cambios localmente antes de subirlos

---

## 🔄 FLUJO DE TRABAJO VISUAL

```
main           o---o---o---o---o---o---o
                \           /       \
feature/login   o---o---o---o        \
                                      \
feature/perfil                         o---o---o
```

1. Crea una rama desde `main`
2. Realiza cambios, haz commits frecuentes
3. Actualiza con `main` antes de terminar
4. Crea un Pull Request a `main`
5. Después de aprobación, se fusiona a `main`
6. Elimina la rama feature

---

## ❓ PREGUNTAS FRECUENTES

**P: ¿Cuándo debo crear una nueva rama?**
R: Para cada tarea o issue nuevo. Una rama = una funcionalidad o corrección.

**P: ¿Qué hago si olvidé actualizar mi rama antes de hacer cambios?**
R: Guarda tus cambios con stash, actualiza tu rama, y luego aplica el stash.

**P: ¿Puedo hacer commit directamente a main en una emergencia?**
R: No. Incluso en emergencias, crea una rama `hotfix/` para la solución.

**P: ¿Con qué frecuencia debo hacer commit?**
R: Idealmente después de cada unidad lógica de trabajo (una característica pequeña, una corrección).

**P: ¿Cómo escribo un buen mensaje de commit?**
R: Formato: `tipo: breve descripción en presente`. Ejemplo: `feat: añadir validación de email`

---

## 📚 RECURSOS ÚTILES

- [Learn Git Branching](https://learngitbranching.js.org/) - Tutorial interactivo
- [Oh Shit, Git!?!](https://ohshitgit.com/) - Soluciones a problemas comunes
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf) - Hoja de referencia rápida

---

**Recuerda**: Si tienes dudas, pregunta a tus compañeros. Es mejor preguntar que arreglar problemas después.