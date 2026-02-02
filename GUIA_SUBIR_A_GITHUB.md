# ?? Script para Subir el Proyecto a GitHub

## ?? Prerequisitos

Antes de ejecutar este script, asegúrate de tener:
- ? Git instalado en tu PC
- ? Cuenta de GitHub (rubendelrincon)
- ? Repositorio creado: https://github.com/rubendelrincon/Actividad-amelia-RA9.git

---

## ?? Opción 1: Script Automático (PowerShell)

Ejecuta este script en PowerShell desde la carpeta del proyecto:

```powershell
# SubirAGitHub.ps1
# Script para subir el proyecto a GitHub

Write-Host "========================================" -ForegroundColor Cyan
Write-Host "Subiendo Proyecto a GitHub" -ForegroundColor Cyan
Write-Host "========================================" -ForegroundColor Cyan
Write-Host ""

# Configuración
$repoUrl = "https://github.com/rubendelrincon/Actividad-amelia-RA9.git"
$projectPath = "C:\Users\CampusFP\Desktop\Actividad Evaluable RA9 Amelia - Ruben"

# Cambiar al directorio del proyecto
Set-Location $projectPath

Write-Host "?? Directorio actual: $projectPath" -ForegroundColor Yellow
Write-Host ""

# Verificar si Git está instalado
Write-Host "?? Verificando Git..." -ForegroundColor Yellow
try {
    $gitVersion = git --version
    Write-Host "? Git encontrado: $gitVersion" -ForegroundColor Green
    Write-Host ""
} catch {
    Write-Host "? Error: Git no está instalado" -ForegroundColor Red
    Write-Host "   Descarga Git desde: https://git-scm.com/download/win" -ForegroundColor Yellow
    exit
}

# Inicializar Git si no existe
if (-not (Test-Path ".git")) {
    Write-Host "?? Inicializando repositorio Git..." -ForegroundColor Yellow
    git init
    Write-Host "? Repositorio inicializado" -ForegroundColor Green
    Write-Host ""
} else {
    Write-Host "? Repositorio Git ya existe" -ForegroundColor Green
    Write-Host ""
}

# Agregar todos los archivos
Write-Host "?? Agregando archivos al staging..." -ForegroundColor Yellow
git add .
Write-Host "? Archivos agregados" -ForegroundColor Green
Write-Host ""

# Crear commit
Write-Host "?? Creando commit..." -ForegroundColor Yellow
$commitMessage = "Proyecto completo - Actividad Evaluable RA9 Amelia - $(Get-Date -Format 'yyyy-MM-dd HH:mm')"
git commit -m "$commitMessage"
Write-Host "? Commit creado: $commitMessage" -ForegroundColor Green
Write-Host ""

# Configurar rama principal
Write-Host "?? Configurando rama principal..." -ForegroundColor Yellow
git branch -M main
Write-Host "? Rama 'main' configurada" -ForegroundColor Green
Write-Host ""

# Agregar remote si no existe
Write-Host "?? Configurando repositorio remoto..." -ForegroundColor Yellow
$remoteExists = git remote | Select-String "origin"
if (-not $remoteExists) {
    git remote add origin $repoUrl
    Write-Host "? Remote 'origin' agregado: $repoUrl" -ForegroundColor Green
} else {
    Write-Host "? Remote 'origin' ya existe" -ForegroundColor Green
}
Write-Host ""

# Push al repositorio
Write-Host "?? Subiendo archivos a GitHub..." -ForegroundColor Yellow
Write-Host ""
Write-Host "??  IMPORTANTE: Se abrirá una ventana para iniciar sesión en GitHub" -ForegroundColor Yellow
Write-Host "   1. Ingresa tu usuario y contraseña de GitHub" -ForegroundColor White
Write-Host "   2. O autoriza con el navegador si es necesario" -ForegroundColor White
Write-Host ""
Read-Host "Presiona ENTER para continuar"

try {
    git push -u origin main
    Write-Host ""
    Write-Host "========================================" -ForegroundColor Green
    Write-Host "? ¡PROYECTO SUBIDO EXITOSAMENTE!" -ForegroundColor Green
    Write-Host "========================================" -ForegroundColor Green
    Write-Host ""
    Write-Host "?? Ver en GitHub: $repoUrl" -ForegroundColor Cyan
    Write-Host ""
} catch {
    Write-Host ""
    Write-Host "? Error al subir archivos" -ForegroundColor Red
    Write-Host ""
    Write-Host "Posibles soluciones:" -ForegroundColor Yellow
    Write-Host "1. Verifica tus credenciales de GitHub" -ForegroundColor White
    Write-Host "2. Asegúrate de tener permisos en el repositorio" -ForegroundColor White
    Write-Host "3. Intenta con: git push -u origin main --force" -ForegroundColor White
    Write-Host ""
}

Write-Host "Presiona cualquier tecla para cerrar..." -ForegroundColor Gray
$null = $Host.UI.RawUI.ReadKey("NoEcho,IncludeKeyDown")
```

---

## ?? Opción 2: Comandos Manuales

Abre **PowerShell** o **CMD** y ejecuta estos comandos uno por uno:

### Paso 1: Navegar al proyecto
```powershell
cd "C:\Users\CampusFP\Desktop\Actividad Evaluable RA9 Amelia - Ruben"
```

### Paso 2: Inicializar Git
```powershell
git init
```

### Paso 3: Agregar todos los archivos
```powershell
git add .
```

### Paso 4: Crear commit inicial
```powershell
git commit -m "Proyecto completo - Actividad Evaluable RA9 Amelia"
```

### Paso 5: Configurar rama principal
```powershell
git branch -M main
```

### Paso 6: Conectar con GitHub
```powershell
git remote add origin https://github.com/rubendelrincon/Actividad-amelia-RA9.git
```

### Paso 7: Subir archivos
```powershell
git push -u origin main
```

**Nota**: Te pedirá autenticación con GitHub.

---

## ?? Autenticación con GitHub

### Método 1: Personal Access Token (Recomendado)

1. Ve a GitHub ? Settings ? Developer settings ? Personal access tokens
2. Click en "Generate new token (classic)"
3. Selecciona estos permisos:
   - ? `repo` (todos)
   - ? `workflow`
4. Copia el token generado
5. Cuando Git te pida contraseña, usa el **token** en lugar de tu contraseña

### Método 2: GitHub CLI

```powershell
# Instalar GitHub CLI (si no lo tienes)
winget install --id GitHub.cli

# Autenticarte
gh auth login

# Subir el proyecto
gh repo push
```

---

## ?? Crear archivo .gitignore

Antes de subir, es buena idea crear un `.gitignore` para excluir archivos innecesarios:

```gitignore
# Visual Studio
.vs/
bin/
obj/
*.user
*.suo
*.userosscache
*.sln.docstates

# Build results
[Dd]ebug/
[Rr]elease/
x64/
x86/
build/
bld/
[Bb]in/
[Oo]bj/

# NuGet Packages
*.nupkg
**/packages/*
!**/packages/build/

# Logs
*.log
logs/

# Archivos temporales
*.tmp
*.temp
~$*

# User-specific files
*.suo
*.user
.vs/
```

Guarda esto como `.gitignore` en la raíz del proyecto antes del paso 3.

---

## ?? Verificar que se subió correctamente

1. Abre tu navegador
2. Ve a: https://github.com/rubendelrincon/Actividad-amelia-RA9
3. Deberías ver todos tus archivos listados

---

## ? Solución de Problemas

### Error: "Permission denied"
```powershell
# Solución: Usa HTTPS en lugar de SSH
git remote set-url origin https://github.com/rubendelrincon/Actividad-amelia-RA9.git
git push -u origin main
```

### Error: "Repository not found"
```powershell
# Verifica que el repositorio exista en GitHub
# URL correcta: https://github.com/rubendelrincon/Actividad-amelia-RA9
```

### Error: "Updates were rejected"
```powershell
# Forzar push (solo si estás seguro)
git push -u origin main --force
```

### Error: "Authentication failed"
```powershell
# Genera y usa un Personal Access Token
# O usa GitHub CLI: gh auth login
```

---

## ?? Comandos Útiles

### Ver estado del repositorio
```powershell
git status
```

### Ver historial de commits
```powershell
git log --oneline
```

### Ver archivos en staging
```powershell
git diff --cached
```

### Deshacer último commit (sin perder cambios)
```powershell
git reset --soft HEAD~1
```

---

## ?? Pasos Rápidos (Resumen)

1. Abre PowerShell en la carpeta del proyecto
2. Ejecuta:
```powershell
git init
git add .
git commit -m "Proyecto completo RA9"
git branch -M main
git remote add origin https://github.com/rubendelrincon/Actividad-amelia-RA9.git
git push -u origin main
```
3. Ingresa tus credenciales cuando lo pida
4. ¡Listo! ??

---

## ?? Verificación Final

Después de subir, verifica que estos archivos estén en GitHub:

? Carpeta `Actividad Evaluable RA9 Amelia/`
? Archivos de documentación (*.md)
? Scripts de PowerShell (*.ps1)
? Archivos de configuración (appsettings.json)
? Vistas (*.cshtml)
? Controladores (*.cs)
? README.md

---

**¿Necesitas ayuda con algún paso específico? ¡Dime y te guío!** ??
