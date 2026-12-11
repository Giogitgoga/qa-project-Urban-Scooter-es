# 📋 Documentación QA — Urban Scooter (API Testing)

## 1. Alcance de la Colección (`Urban Scooter test`)
Auditoría funcional y de manejo de errores sobre la API REST de **Urban Scooter**, cubriendo el ciclo de vida completo de mensajeros (*couriers*), búsqueda de estaciones y gestión de pedidos mediante **Postman** (`Collection Format v2.1`).

## 2. Matriz de Peticiones Probadas (Endpoints y Escenarios)
| # | Escenario en Colección | Objetivo de Validación |
| :---: | :--- | :--- |
| 01 | Comprobación del estado del servidor | Verificar disponibilidad y respuesta activa del servicio |
| 02 | Búsqueda de estaciones de metro por nombre | Validar consulta filtrada y estructura de respuesta JSON |
| 03 | Creación de repartidor / mensajero exitoso | Verificar registro válido de mensajero y código de éxito |
| 04 | Inicio de sesión exitoso de mensajero | Validar autenticación y obtención de ID/token del mensajero |
| 05 | Inicio de sesión con credenciales inválidas | Comprobar rechazo controlado ante usuario o contraseña erróneos |
| 06 | Creación exitosa de un pedido (`POST`) | Validar creación de orden con datos completos y retorno de `track` |
| 07 | Obtener un pedido por su número de seguimiento | Verificar consulta del detalle del pedido mediante parámetro `t` |
| 08 | Aceptar el pedido por el mensajero | Validar cambio de estado al vincular un pedido con un mensajero |
| 09 | Obtener el número de pedidos del mensajero | Comprobar conteo actualizado de órdenes asignadas |
| 10 | Eliminar un mensajero existente | Verificar baja correcta del recurso en el sistema |
| 11 | Eliminación de ID de mensajero inexistente | Validar manejo de error controlado ante identificador inexistente |

## 3. Evidencia Técnica
La colección exportada (`Urban_Scooter_test.postman_collection.json`) incluye las peticiones parametrizadas con variable de entorno para facilitar su importación y ejecución directa en Postman.
