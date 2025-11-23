# Políticas de Privacidad - Puntaje Dominó Pro

Este directorio contiene las políticas de privacidad de la aplicación Puntaje Dominó Pro.

## Configuración de GitHub Pages

Para publicar estas políticas en GitHub Pages, sigue estos pasos:

### 1. Crear un repositorio en GitHub

1. Ve a [GitHub](https://github.com) y crea un nuevo repositorio (puede ser público o privado)
2. Nombra el repositorio como `puntaje-dominó-pro` o cualquier nombre que prefieras

### 2. Subir los archivos

Una vez que hayas creado el repositorio, ejecuta estos comandos en la terminal:

```bash
# Agregar el repositorio remoto (reemplaza USERNAME y REPO con tus datos)
git remote add origin https://github.com/USERNAME/REPO.git

# Agregar los archivos
git add docs/
git add .gitignore

# Hacer commit
git commit -m "Agregar políticas de privacidad"

# Subir a GitHub
git branch -M main
git push -u origin main
```

### 3. Activar GitHub Pages

1. Ve a la configuración de tu repositorio en GitHub
2. Navega a la sección "Pages" en el menú lateral
3. En "Source", selecciona "Deploy from a branch"
4. Selecciona la rama `main` y la carpeta `/docs`
5. Haz clic en "Save"

### 4. Acceder a las políticas

Una vez configurado, tus políticas estarán disponibles en:
```
https://USERNAME.github.io/REPO/privacy-policy.html
```

O si configuraste un dominio personalizado, en:
```
https://tudominio.com/privacy-policy.html
```

## Notas

- La fecha de última actualización se establece automáticamente mediante JavaScript
- Puedes personalizar el diseño editando el archivo `privacy-policy.html`
- Recuerda actualizar la información de contacto si es necesario

