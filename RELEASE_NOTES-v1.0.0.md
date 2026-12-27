## IAprende 1.0.0 para Windows

Primera versión oficial de **IAprende**, la aplicación para docentes que quieren
aprender a usar la inteligencia artificial con criterio en su clase.

### Novedades

- Ocho unidades y 35 lecciones interactivas, desde los fundamentos de la IA
  hasta un proyecto final para tu aula.
- Ejercicios de opción múltiple, ordenar pasos, relacionar columnas y escribir
  tus propios prompts.
- Laboratorio de prompts, glosario de términos, banco de prompts y ayuda
  integrada.
- Racha diaria, niveles, insignias, sellos y mascotas que acompañan tu avance.
- Certificado «IAprende para Docentes» al completar las 8 unidades y aprobar
  sus cuestionarios con 80% o más.
- Funciona sin conexión: tu nombre, avatar y progreso se guardan únicamente en
  tu equipo.

### Requisitos

- Windows 10 u 11 de 64 bits.
- 4 GB de memoria RAM.
- 400 MB de espacio libre en disco.
- Pantalla de 1280 × 720 o superior.
- Conexión a internet solo para descargar la aplicación.
- Instalación por usuario, con opción de elegir la carpeta de instalación.
- No requiere cuenta ni clave de licencia.

### Descarga e instalación

1. Descarga `IAprende-Setup.exe` (99 MB) desde este release.
2. Abre el archivo descargado y acepta el contrato de licencia de uso.
3. Elige la carpeta de instalación o conserva la predeterminada y completa la
   instalación.
4. Abre **IAprende** desde el acceso directo del Escritorio o del Menú Inicio.

### Verificación

SHA-256 de `IAprende-Setup.exe`:

```text
9403081392CE6F827857ADD16B8E3230396C272D2B641CF1D05B9E2DB71F95B2
```

Puedes comprobarlo en PowerShell con:

```powershell
Get-FileHash .\IAprende-Setup.exe -Algorithm SHA256
```

### Aviso de seguridad

El instalador no está firmado digitalmente, por lo que Windows SmartScreen puede
mostrar una advertencia la primera vez. Selecciona **Más información → Ejecutar
de todos modos** solo si descargaste el archivo desde este repositorio oficial y
el hash SHA-256 coincide.

### Licencia

Software propietario. Todos los derechos reservados. Consulta `LICENSE` y
`THIRD_PARTY_NOTICES.txt`.

Hecho por **JMdev — Jorge Meraz** © 2026.
