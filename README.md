# Nuestro adviento

Calendario de adviento digital para dos: cada uno escribe 12 acciones (para hacer o comprar), se mezclan en 24 puertas y se abre una por día del 1 al 24 de diciembre. Los datos se guardan en Firebase Firestore.

## Puesta en marcha
1. En Firebase, activa **Firestore Database** y pega `firestore.rules` en la pestaña **Reglas**.
2. Registra una app web y pega su `firebaseConfig` en el bloque `FIREBASE_CONFIG` al inicio del script de `index.html`.
3. Despliega este repositorio en Vercel (sitio estático, sin build).
4. Abre la web: el enlace con `#código` es tu calendario. Compártelo solo con tu pareja.
