# Mis retos — cómo ponerla en línea

App web instalable (PWA): retos personales y retos con amigos con código de invitación. Usa Firebase (Auth + Firestore) y se publica en GitHub Pages.

## 1. Firebase
1. En https://console.firebase.google.com crea un proyecto (ej. `mis-retos`).
2. **Authentication › Sign-in method**: activa **Google** y **Correo electrónico/contraseña**.
3. **Firestore Database › Crear base de datos** (modo producción, región `us-central` o la más cercana).
4. **Firestore › Reglas**: pega todo el contenido de `firestore.rules` y publica.
5. **Configuración del proyecto › Tus apps › Web (</>)**: registra la app y copia el objeto `firebaseConfig`.
6. En `index.html`, busca `FIREBASE_CONFIG` (al inicio del script) y pega ahí tus datos.

## 2. GitHub Pages
1. Crea un repo (ej. `mis-retos`) y sube todos los archivos de esta carpeta.
2. **Settings › Pages**: Branch `main`, carpeta `/ (root)`.
3. La app queda en `https://TU_USUARIO.github.io/mis-retos/`.
4. En Firebase: **Authentication › Settings › Dominios autorizados** agrega `TU_USUARIO.github.io` (si no, el botón de Google marca error).

## 3. Instalar en el celular
Abre el enlace en Chrome › menú ⋮ › **Agregar a pantalla principal**. En iPhone: Safari › Compartir › **Agregar a inicio**.

## Cómo se usa
- **Nuevo reto**: plantillas Gimnasio L–V (1 falta por semana, no 2 seguidas, reposición en fin de semana), Diario (sin refresco) o A mi manera.
- **👥 Reto con amigos**: al crearlo te da un código de 6 letras y un botón para mandarlo por WhatsApp. Tus amigos abren el enlace, entran con Google o correo y tocan **Unirme**. Cada quien marca sus días y todos ven las rachas 🔥 de todos.
- El creador del reto puede editar las reglas o borrarlo; los demás pueden salirse.
- Funciona sin internet: guarda las marcas y las sincroniza al reconectarse.

## Estructura en Firestore
- `users/{uid}/retos/{id}` — retos personales (privados).
- `grupos/{CÓDIGO}` — reto con amigos: reglas, `owner`, `members`.
- `grupos/{CÓDIGO}/marcas/{uid}` — marcas y nombre de cada participante.

Al subir una versión nueva, cambia `mis-retos-v1` en `sw.js` (por ej. a `v2`) para que los celulares tomen la actualización.
