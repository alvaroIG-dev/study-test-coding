# Compose UI Test

**Tipo:** Framework — UI testing (Jetpack Compose)
**Lenguaje:** Kotlin (Android)
**Referencia oficial:** [developer.android.com — Compose testing](https://developer.android.com/jetpack/compose/testing)

## Qué es

APIs oficiales para probar interfaces Jetpack Compose. Permiten encontrar nodos de la UI, realizar acciones e inspeccionar el estado de los componentes de forma aislada o en dispositivo.

## Características

- `createComposeRule()` y `createAndroidComposeRule()`.
- Búsqueda de nodos con `onNodeWithText`, `onNodeWithTag`.
- Acciones (`performClick`, `performTextInput`) y aserciones (`assertIsDisplayed`).
- Tests de *semantics* (accesibilidad).
- Soporte de sincronización con el reloj de Compose.

## Ejemplo básico

```kotlin
import androidx.compose.ui.test.*
import androidx.compose.ui.test.junit4.createComposeRule
import org.junit.Rule
import org.junit.Test

class ContadorTest {
    @get:Rule
    val compose = createComposeRule()

    @Test
    fun clickIncrementa() {
        compose.setContent { Contador() }
        compose.onNodeWithText("Incrementar").performClick()
        compose.onNodeWithText("1").assertIsDisplayed()
    }
}
```

## Enlaces

- Documentación: https://developer.android.com/jetpack/compose/testing
