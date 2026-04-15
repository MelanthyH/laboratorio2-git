# Laboratorio #2 - Git

**Asignatura:** F4101 Lenguajes para aplicaciones comerciales  
**Tema:** Git  
**Entrega:** 15 de abril de 2026

## Archivos del proyecto
- `index.html` - Página principal
- `styles.css` - Estilos
- `login.html` - Formulario básico de inicio de sesión

## Comandos utilizados

```bash
# Inicializar repositorio
git init
git add .
git commit -m "Estructura inicial del proyecto"

# Crear ramas
git checkout -b desarrollo
git checkout -b login

# Agregar gitignore
echo "*.log" > .gitignore
echo ".env" >> .gitignore
echo ".vscode/" >> .gitignore

git add .gitignore
git commit -m "Agrega gitignore"

# Commit del login
git add login.html
git commit -m "Agrega login"

# Subir rama y crear Pull Request
git push origin login
