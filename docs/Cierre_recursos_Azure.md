# Retirada de los recursos de Azure del curso

Fecha de verificación: **27/12/2026 11:51 UTC-6**.

El autor solicitó retirar los recursos de las soluciones del curso una vez finalizadas las actividades. Se verificó el respaldo del código y la documentación en GitHub antes de la eliminación.

Se eliminaron primero los despliegues **gpt-4.1-mini** y **text-embedding-ada-002**. Después se retiraron los dos grupos que contenían exclusivamente los recursos del curso:

| Grupo | Recursos retirados |
| --- | --- |
| rg-rinosoft-piloto | Aplicación Rinosoft en Azure Functions, plan Flex Consumption, almacenamiento e identidad administrada. |
| rg-perales.j93-ia-4411 | Recurso y proyecto de Microsoft Foundry, incluidos los modelos previamente retirados. |

La consulta final a Azure confirmó que los dos grupos ya no existían y que no quedaban recursos ni grupos de recursos activos en la suscripción revisada. El enlace histórico de la aplicación dejó de estar operativo.

El repositorio conserva el código, las instrucciones de desarrollo, la documentación, las pruebas y las capturas. También está disponible el [PDF con evidencia de los seis apartados](Evidencias_funcionamiento_Rinosoft_AI901.pdf). Las capturas se tomaron durante el funcionamiento del prototipo y constituyen evidencia histórica; no representan un servicio actualmente activo.

El autor conserva adicionalmente un respaldo local completo con el paquete de despliegue y la configuración de los modelos y las dos versiones del agente, sin credenciales. Para volver a publicar la solución deben recrearse y configurarse los servicios y permisos de Azure.
