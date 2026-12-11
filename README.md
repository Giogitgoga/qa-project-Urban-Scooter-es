# 🛵 QA Project: Urban Scooter (API Testing en Postman)

Proyecto de pruebas de API para **Urban Scooter** (aplicación para pedir medio de transporte alternativo en scooter), enfocado en la validación de endpoints, flujos de mensajeros/pedidos y respuestas del servidor mediante **Postman**.

## 🎯 Alcance de las Pruebas
* Verificación de peticiones HTTP (`GET`, `POST`, `PUT`, `DELETE`) en **Postman**.
* Validación de códigos de estado HTTP, flujo completo de pedidos y estructura de datos (`JSON`).
* Revisión de escenarios positivos, autenticación, campos obligatorios y respuestas controladas ante datos inválidos o inexistentes.

## 📂 Contenido del Repositorio
* `Urban_Scooter_test.postman_collection.json` — Colección exportada desde Postman con las 12 peticiones de prueba y variable de entorno.
* `docs/documentacion_qa.md` — Matriz de escenarios probados, objetivos de validación y hallazgos.

## ▶️ Cómo usar la colección en Postman
1. Descarga o clona este repositorio.
2. Abre **Postman** y haz clic en **Import** (Importar).
3. Selecciona el archivo `Urban_Scooter_test.postman_collection.json` y configura la URL base del servidor en las variables de la colección.
