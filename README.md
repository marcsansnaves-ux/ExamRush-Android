# Exam Rush – EETAC Edition · Android

App Android del proyecto de DSA (Java + Retrofit). El backend y la web están en el repositorio **ExamRush-Backend**.

## Cómo ejecutarla

1. Arrancar primero el backend (ExamRush-Backend → `Main.java`) en el mismo ordenador.
2. Abrir esta carpeta con Android Studio y esperar a que termine el *Gradle sync* (necesita el Android SDK 35).
3. Elegir un emulador y pulsar ▶.

La app se conecta a `http://10.0.2.2:8080/dsaApp/` (en el emulador, `10.0.2.2` es el ordenador). Para un móvil real, cambiar `BASE_URL` en `app/src/main/java/es/examrush/android/ApiClient.java` por la IP local del ordenador.

## Pantallas

- **Registro** (la contraseña se escribe dos veces) y **Login**
- **Tienda**: comprar y devolver objetos
- **Jugar partida**: versión básica del juego; la puntuación se guarda en el backend
- **Ranking** y **Mi perfil e historial**
