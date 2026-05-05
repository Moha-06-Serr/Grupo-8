# GymStreak

GymStreak es una aplicación web en un solo archivo HTML pensada para llevar una racha de entrenamientos, registrar check-ins en el gimnasio y desbloquear recompensas por constancia.

## Qué hace

- Registro e inicio de sesión de usuarios en local.
- Seguimiento de racha de días, nivel y puntos.
- Check-in en el gimnasio mediante geolocalización.
- Validación de distancia al gimnasio configurado usando un mapa de Leaflet.
- Lista de amigos y ranking por racha.
- Sorteos por hitos de entrenamiento.
- Ajustes para guardar el gimnasio, ver datos de cuenta y borrar la información local.
- Modo debug para simular acciones durante las pruebas.

## Tecnologías usadas

- HTML5
- CSS3
- JavaScript puro
- Leaflet para el mapa
- Google Fonts para la tipografía

## Requisitos

- Navegador moderno con soporte para localStorage, geolocalización y crypto.getRandomValues.
- Conexión a internet la primera vez para cargar las fuentes y las librerías externas.

## Cómo abrirlo

1. Abre el archivo [index.html](index.html) en tu navegador.
2. Crea una cuenta o inicia sesión.
3. Ve a Ajustes para configurar tu gimnasio.
4. Usa la pantalla de Inicio para fichar cuando estés dentro del radio permitido.

## Datos guardados

La aplicación guarda toda la información en el navegador mediante localStorage. Eso significa que:

- Los usuarios se guardan solo en ese navegador y en ese dispositivo.
- Si borras los datos del sitio, se pierde el progreso.
- El botón de borrar datos elimina la cuenta actual y todo su historial local.

## Estructura principal

- Inicio: estado de la racha, nivel y puntos.
- Amigos: alta de amigos y clasificación.
- Sorteos: recompensas desbloqueadas por hitos.
- Ajustes: configuración del gimnasio y datos de cuenta.

## Nota sobre seguridad

El proyecto usa una ofuscación básica para la contraseña y no incluye backend. Es suficiente para una demo local, pero no debe usarse tal cual en producción.
