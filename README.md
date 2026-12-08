# Calculadora de consumo de energía (Edenorte — tarifa BTS)

Versión web de la calculadora, con los mismos ajustes que la APK:

- **5 pestañas:** Calcular, Ritmo, Medidor, Histórico, Ajustes (se recuerda la última).
- **Lectura actual sincronizada** en todos los campos y pestañas; al escribirla, la fecha de lectura se pone en hoy.
- **Corte de proyección:** el día de facturación a las **7:00 a.m.** la proyección se detiene y muestra el **consumo promediado** del ciclo.
- **Aviso un día antes** de la fecha de facturación (9:00 a.m. del día anterior).
- Formato es-DO, moneda RD$, tarifa BTS por rangos.

## Usar en iPhone

1. Abre la página en Safari.
2. Toca el botón **Compartir** → **Añadir a la pantalla de inicio**.
3. Ábrela desde el ícono: corre a pantalla completa (sin barra de Safari).

Los datos se guardan localmente en el dispositivo (localStorage).

### Avisos / notificaciones

- En la pantalla de inicio (PWA) el navegador puede mostrar notificaciones; la página registra un
  service worker para eso. En Safari también necesitas permitir las notificaciones cuando lo pida.
- Como una página web no puede programar alarmas en segundo plano, el aviso se muestra **mientras la
  app esté abierta** a la hora programada. Para avisos garantizados incluso con la app cerrada, usa
  la APK (permisos de alarma exacta).

## Desarrollo

Los cambios se editan en `index.html` (todo el JS/CSS/HTML está ahí). Las pruebas con jsdom viven en
el proyecto de la APK (`test.js`), que se puede apuntar a este archivo:

```bash
node test.js "C:/Users/Axelr/Downloads/CALC/CalculadoraWeb/index.html"
```
