## Windows

1. Generar el build de producción:
```bash
flutter build windows --release
```

2. Verificar el resultado en:

```bash
build/windows/runner/Release/
```
Comprobar que el .exe funciona y que la carpeta contiene todas las DLLs y
recursos necesarios.

3. Elegir método de distribución:
* Portable: comprimir la carpeta completa y distribuir el ZIP.
* Instalador: usar Inno Setup para crear un instalador -> Paso 4.

4. Crear instalador con Inno Setup:
* Definir como origen la carpeta `build/windows/runner/Release/`.
* Configurar directorio de instalación (por ejemplo Program Files).
* Crear accesos directos y entrada de desinstalación.
* Generar el .exe de instalación y probarlo en un equipo limpio.


## macOS / iOS

1. Configurar el proyecto iOS:
* Abrir `ios/Runner.xcworkspace` en Xcode.
* Establecer el Bundle Identifier correcto.
* Seleccionar el Apple Developer Team.
* Activar Automatic Signing.

2. Generar el build de distribución:
```bash
flutter build ipa --release
```

Alternativamente, usar Product -> Archive desde Xcode.

3. Subir la build: Subir el .ipa generado a App Store Connect (Xcode o Transporter).
4. Distribución:
* TestFlight: habilitar el build y asignarlo a testers.
* App Store: asociar el build a la versión y enviarlo a revisión.
* Entornos corporativos: distribuir mediante Apple Business Manager
o Enterprise Program.


## Linux

1. Generar el build de producción:
```bash
flutter build linux --release
```

Verificar el resultado en: `build/linux/x64/release/bundle/`

2. Probar el binario en un entorno similar al de destino.

3. Distribución:

* Portable: comprimir la carpeta completa y distribuirla.

* Empaquetado: preparar el bundle para el formato requerido (AppImage, deb, rpm, etc.).

4. Validación final:

* Probar en sistemas limpios o contenedores.

* Verificar permisos de ejecución y dependencias.