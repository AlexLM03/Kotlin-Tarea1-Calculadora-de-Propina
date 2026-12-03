# Tarea 1 · Calculadora de propina (Tip Time)

**Curso:** Kotlin / Android
**Alumno:** AlexLM03
**App:** Tip Time (`com.example.tiptime`)
**Codelab:** [Calculate a tip](https://developer.android.com/codelabs/basic-android-kotlin-compose-calculate-tip?hl=es-419)

## ¿Qué hace la app?

Calcula la propina de una cuenta a partir de dos datos que escribe el usuario:

1. El **monto de la cuenta** (bill amount).
2. El **porcentaje de propina** que quiere dejar.

La app muestra en pantalla el **monto de la propina** y el **total a pagar**. Además incluye un
interruptor (**Round up tip?**) que redondea la propina hacia arriba al siguiente peso entero.

## ¿Qué se practicó?

- Crear una interfaz con **Jetpack Compose** usando `Column`, `Row`, `Spacer` y `Modifier`.
- Manejo de **estado** con `remember` y `mutableStateOf`, y el delegado `by`.
- Componente reutilizable `EditNumberField` basado en `TextField`, con teclado numérico
  (`KeyboardOptions`), icono inicial y etiqueta.
- Lectura segura de texto a número con `toDoubleOrNull()` y valor por defecto.
- Función pura `calculateTip(amount, tipPercent, roundUp)` separada de la UI.
- Formato de moneda con `NumberFormat.getCurrencyInstance()` y redondeo con `ceil()`.
- Interruptor `Switch` con icono y descripción de accesibilidad.
- Buenas prácticas de accesibilidad y `stringResource` para todos los textos.

## Cómo ejecutar

1. Abre la carpeta del proyecto en **Android Studio**.
2. Espera a que Gradle sincronice (la primera vez descarga dependencias).
3. Ejecuta el módulo `app` en un emulador o dispositivo con Android 6.0 (API 23) o superior.

También puedes compilar por consola:

```bash
./gradlew assembleDebug
```

El APK queda en `app/build/outputs/apk/debug/app-debug.apk`.

## Estructura principal

```
app/src/main/java/com/example/tiptime/
├── MainActivity.kt      # UI completa: campos, switch y resultado
└── ui/theme/            # Colores, tipografía y tema Material 3
app/src/main/res/values/strings.xml   # Todos los textos de la app
```

## Captura del flujo

1. El usuario escribe `100` en el monto y `15` en el porcentaje.
2. La app calcula `$15.00` de propina y `$115.00` de total.
3. Si activa *Round up*, la propina se redondea al siguiente entero.
