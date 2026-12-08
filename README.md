# Sensor-humedad

# Sensor-humedad
Encender el Arduino y alimentar el circuito.
La pantalla LCD mostrará:
Temperatura actual (T).
Humedad actual (H).
Límite de temperatura (ST).
Límite de humedad (SH).

Monitoreo automático

Cada 2 segundos el sistema:
Lee la temperatura del sensor DHT22.
Lee la humedad del sensor DHT22.
Actualiza la pantalla LCD.
Compara los valores con los límites configurados.

Control de alarmas

Si la temperatura medida es mayor o igual al límite configurado:
Encender LED de temperatura.
Si la temperatura es menor al límite:
Apagar LED de temperatura.
Si la humedad medida es mayor o igual al límite configurado:
Encender LED de humedad.
Si la humedad es menor al límite:
Apagar LED de humedad.

Menú de configuración

Presionar la tecla A para ingresar al menú principal.

En el menú:

B → Configurar temperatura máxima.
C → Configurar humedad máxima.
D → Restablecer valores predeterminados.
* → Regresar a la pantalla principal.

Configurar temperatura máxima

Presionar B.
Introducir el valor deseado mediante el teclado numérico.
Presionar # para guardar.
El sistema confirma con el mensaje "Guardado".
Regresa automáticamente al monitoreo.

Configurar humedad máxima

Presionar C.
Introducir el valor deseado mediante el teclado numérico.
Presionar # para guardar.
El sistema confirma con el mensaje "Guardado".
Regresa automáticamente al monitoreo.

Restablecer valores

Presionar D desde el menú o la pantalla principal.
Los valores vuelven a:
Temperatura máxima = 30 °C
Humedad máxima = 60 %
La pantalla muestra "Valores Reset".
El sistema vuelve al monitoreo normal.

Fin

El proceso se repite continuamente mientras el sistema permanezca encendido.
Resumen de teclas
Tecla	Función
A	Entrar al menú / Volver
B	Configurar temperatura máxima
C	Configurar humedad máxima
D	Restablecer valores por defecto
#	Guardar valor
*	Cancelar y regresar
0-9	Introducir datos

