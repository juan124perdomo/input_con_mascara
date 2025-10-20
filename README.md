# 💳 Input con Máscara para Tarjeta de Crédito

Un sencillo pero funcional formulario de tarjeta de crédito implementado con **HTML, CSS y JavaScript puro**. El proyecto se enfoca en aplicar máscaras de formato en tiempo real a los campos de entrada para mejorar la experiencia del usuario.

 <!-- Reemplaza con un GIF de tu proyecto si lo tienes -->

---

## ✨ Características

*   **Máscara Dinámica:** Los campos se formatean automáticamente mientras el usuario escribe.
*   **Validación de Teclas:** Solo se permiten caracteres numéricos, ignorando cualquier otra entrada.
*   **Manejo de Borrado:** El usuario puede borrar caracteres de forma natural con la tecla `Backspace`.
*   **Sin Dependencias:** Creado desde cero utilizando únicamente Vanilla JavaScript, HTML y CSS.
*   **Formatos Implementados:**
    *   **Número de Tarjeta:** `####-####-####-####`
    *   **Fecha de Vencimiento:** `##/##`
    *   **CVV:** `###`

## 🛠️ Tecnologías Utilizadas

*   **HTML5**
*   **CSS3**
*   **JavaScript (ES6+)**

## 🚀 Cómo Empezar

Como este es un proyecto estático sin dependencias, puedes ejecutarlo directamente en tu navegador.

1.  **Clona el repositorio:**
    ```sh
    git clone https://github.com/tu-usuario/input_con_mascara.git
    ```

2.  **Navega al directorio del proyecto:**
    ```sh
    cd input_con_mascara
    ```

3.  **Abre el archivo `index.html` en tu navegador web favorito.**

¡Y eso es todo! Ya puedes interactuar con el formulario.

## 🧠 Lógica Principal (main.js)

La lógica del enmascaramiento se encuentra en el archivo `main.js` y funciona de la siguiente manera:

1.  Se captura el evento `keydown` en cada `input`.
2.  Se previene la acción por defecto del navegador (`e.preventDefault()`) para tener control total sobre lo que se muestra.
3.  Una función `handleInput` centralizada procesa la tecla presionada.
4.  La función verifica si la tecla es un número válido o la tecla `Backspace`.
5.  El valor del campo se almacena en un array (`cardNumber`, `dateNumber`, `cvvNumber`).
6.  Al añadir un número, la función comprueba la máscara (`maskNumber`, `maskDate`, `maskCVV`) para ver si debe insertar un separador (`-` o `/`) antes del número.
7.  Finalmente, el array se convierte en un string con `join("")` y se asigna como el nuevo valor del `input`.

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Siéntete libre de usarlo y modificarlo.