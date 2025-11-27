# 🚀 GIT CHEAT SHEET

> **Guía rápida y completa de Git en español** — Todo lo que necesitas para trabajar eficientemente con Git

---

## 🎯 CONFIGURACIÓN INICIAL

Configura tu identidad y preferencias antes de comenzar:

```bash
# Configurar nombre de usuario
git config --global user.name "Tu Nombre"

# Configurar email
git config --global user.email "tu@email.com"

# Configurar editor predeterminado
git config --global core.editor "code --wait"

# Ver toda la configuración
git config --list
```

---

## 📦 INICIALIZAR Y CLONAR REPOSITORIOS

```bash
# Iniciar un nuevo repositorio local
git init

# Clonar un repositorio remoto
git clone URL

# Clonar en una carpeta específica
git clone URL nombre-carpeta
```

---

## 🔍 ESTADO Y CAMBIOS

Revisa el estado actual de tu repositorio:

```bash
# Ver estado de archivos
git status

# Ver cambios sin agregar (working directory)
git diff

# Ver cambios agregados (staging area)
git diff --staged

# Ver cambios en un archivo específico
git diff archivo.txt
```

---

## ➕ AGREGAR Y CONFIRMAR CAMBIOS

```bash
# Agregar un archivo específico
git add archivo.txt

# Agregar todos los cambios
git add .

# Agregar todos los archivos de un tipo
git add *.js

# Confirmar cambios con mensaje
git commit -m "Descripción del cambio"

# Agregar y commitear en un solo paso (solo archivos rastreados)
git commit -am "mensaje"

# Modificar el último commit
git commit --amend -m "Nuevo mensaje"
```

---

## 🌿 RAMAS (BRANCHES)

Las ramas te permiten trabajar en diferentes versiones de tu proyecto:

```bash
# Listar ramas locales
git branch

# Listar ramas remotas
git branch -r

# Listar todas las ramas
git branch -a

# Crear nueva rama
git branch nombre-rama

# Cambiar a una rama existente
git checkout nombre-rama

# Cambiar de rama (comando moderno)
git switch nombre-rama

# Crear y cambiar a nueva rama
git checkout -b nueva-rama
git switch -c nueva-rama

# Renombrar rama actual
git branch -m nuevo-nombre

# Borrar rama local
git branch -d nombre-rama

# Forzar borrado de rama
git branch -D nombre-rama
```

---

## 🔄 SINCRONIZAR CON REMOTO

```bash
# Ver repositorios remotos
git remote -v

# Agregar repositorio remoto
git remote add origin URL

# Descargar cambios (sin fusionar)
git fetch

# Descargar y fusionar cambios
git pull

# Descargar de una rama específica
git pull origin main

# Subir cambios al remoto
git push

# Subir rama específica
git push origin nombre-rama

# Subir y establecer upstream
git push -u origin nombre-rama

# Subir todos los tags
git push --tags
```

---

## 🔀 FUSIONAR CAMBIOS: MERGE Y REBASE

### **Merge** — Une el historial de dos ramas

```bash
# Fusionar rama en la rama actual
git checkout main
git merge nombre-rama

# Merge sin fast-forward (crea commit de merge)
git merge --no-ff nombre-rama
```

### **Rebase** — Reescribe el historial linealmente

```bash
# Rebase de la rama actual sobre otra
git checkout feature
git rebase main

# Continuar después de resolver conflictos
git rebase --continue

# Cancelar rebase
git rebase --abort
```

> **💡 Tip:** Usa `merge` para branches públicas y `rebase` para limpiar tu historial local antes de pushear.

---

## ⚠️ RESOLVER CONFLICTOS

Cuando Git no puede fusionar automáticamente:

```bash
# Ver archivos en conflicto
git status

# Después de editar y resolver manualmente:
git add archivo-resuelto

# Continuar con el merge
git merge --continue

# O si era un rebase:
git rebase --continue

# Abortar el merge/rebase
git merge --abort
git rebase --abort
```

---

## 🔙 DESHACER CAMBIOS

### **Descartar cambios locales** (⚠️ No recuperables)

```bash
# Descartar cambios en un archivo
git restore archivo.txt

# Descartar todos los cambios no confirmados
git restore .

# Quitar archivo del staging (mantiene cambios)
git restore --staged archivo.txt

# Volver al último commit (BORRA TODOS LOS CAMBIOS)
git reset --hard HEAD
```

### **Revertir commits**

```bash
# Deshacer el último commit (mantiene cambios)
git reset --soft HEAD~1

# Deshacer último commit (descarta cambios)
git reset --hard HEAD~1

# Crear nuevo commit que revierte otro
git revert commit-hash
```

---

## 📚 HISTORIAL Y LOGS

```bash
# Ver historial completo
git log

# Historial compacto y visual
git log --oneline --graph --all

# Ver últimos N commits
git log -n 5

# Ver cambios de un archivo específico
git log -p archivo.txt

# Ver quién modificó cada línea
git blame archivo.txt

# Buscar en el historial
git log --grep="texto"
```

---

## 💾 STASH — Guardar cambios temporalmente

```bash
# Guardar cambios sin commit
git stash

# Guardar con mensaje descriptivo
git stash save "Descripción"

# Listar stashes guardados
git stash list

# Aplicar el último stash
git stash apply

# Aplicar y eliminar el último stash
git stash pop

# Aplicar un stash específico
git stash apply stash@{2}

# Eliminar un stash
git stash drop stash@{0}

# Eliminar todos los stashes
git stash clear
```

---

## 🏷️ TAGS — Etiquetar versiones

```bash
# Crear tag ligero
git tag v1.0.0

# Crear tag anotado (recomendado)
git tag -a v1.0.0 -m "Versión 1.0.0"

# Listar todos los tags
git tag

# Ver información de un tag
git show v1.0.0

# Subir un tag al remoto
git push origin v1.0.0

# Subir todos los tags
git push --tags

# Eliminar tag local
git tag -d v1.0.0

# Eliminar tag remoto
git push origin --delete v1.0.0
```

---

## 🔧 COMANDOS ÚTILES ADICIONALES

```bash
# Ver cambios en un commit específico
git show commit-hash

# Buscar texto en todos los archivos
git grep "texto"

# Limpiar archivos no rastreados
git clean -fd

# Ver ramas fusionadas
git branch --merged

# Ver ramas no fusionadas
git branch --no-merged

# Crear alias personalizados
git config --global alias.st status
git config --global alias.co checkout
```

---

## 🎨 COMANDOS ESPECIALES

```bash
# Rebase interactivo (editar últimos N commits)
git rebase -i HEAD~3

# Cherry-pick: aplicar un commit específico
git cherry-pick commit-hash

# Crear rama desde un commit específico
git checkout -b nueva-rama commit-hash

# Ver el árbol de commits visual
git log --graph --oneline --decorate --all
```

---

## 📖 FLUJO DE TRABAJO RECOMENDADO

1. **Actualizar rama principal**

   ```bash
   git checkout main
   git pull origin main
   ```

2. **Crear rama para nueva feature**

   ```bash
   git checkout -b feature/nueva-funcionalidad
   ```

3. **Hacer cambios y commits**

   ```bash
   git add .
   git commit -m "Agregar nueva funcionalidad"
   ```

4. **Subir rama al remoto**

   ```bash
   git push -u origin feature/nueva-funcionalidad
   ```

5. **Crear Pull Request en GitHub/GitLab**

6. **Después de aprobar, fusionar y limpiar**
   ```bash
   git checkout main
   git pull origin main
   git branch -d feature/nueva-funcionalidad
   ```

---

## 🆘 AYUDA Y RECURSOS

```bash
# Ver ayuda de cualquier comando
git help comando
git comando --help

# Ver versión de Git
git --version
```

### 📚 Recursos adicionales

- [Documentación oficial de Git](https://git-scm.com/doc)
- [GitHub Learning Lab](https://lab.github.com/)
- [Visualizar comandos Git](https://git-school.github.io/visualizing-git/)

---

## 💡 CONSEJOS FINALES

✅ **Hacer commits frecuentes** con mensajes descriptivos  
✅ **Usar ramas** para cada nueva feature  
✅ **Pull antes de push** para evitar conflictos  
✅ **No hacer push a `--force`** en ramas compartidas  
✅ **Revisar cambios** con `git diff` antes de commit

---

**¿Te fue útil esta guía?** ⭐ Compártela con tu equipo

> Última actualización: 2025
