# Desafío de Redes: programabilidad basada en modelos

Proyecto del curso CE-5301 Redes de Computadores, Instituto Tecnológico de Costa Rica (2026). Tiene dos partes: una investigación sobre programabilidad de redes basada en modelos y un caso de uso que automatiza la configuración y el monitoreo de interfaces de un router Cisco Catalyst 8000V.

> Respaldo de [ChrisRC7/Proyecto-de-Redes-de-Computadores](https://github.com/ChrisRC7/Proyecto-de-Redes-de-Computadores) con su historial completo y todas sus ramas.

## Caso de uso (`caso-de-uso/`)

| Archivo | Qué hace |
|---|---|
| `configurar_interfaces.py` | Configura muchas interfaces de una vez por RESTCONF con el modelo YANG `ietf-interfaces`: crear (PUT), modificar, apagar y encender (PATCH), borrar (DELETE) y listar (GET). Guarda en CSV el código HTTP y el tiempo de respuesta de cada operación. |
| `monitorear_interfaces.py` | Consulta el estado operativo de las interfaces y envía una alerta a una sala de Webex cuando una de las vigiladas está caída |
| `crear_sala_webex.py` | Crea la sala de alertas con el token del bot |
| `netconf_ejemplo.py` | Sesión NETCONF por SSH (puerto 830) con `ncclient`: capacidades y `<get-config>` con filtro subtree |
| `postman/` | Colección y entorno de Postman para RESTCONF |
| `demo/` | Prueba de conectividad y guion de la demostración |

La configuración va en `.env` (hay un ejemplo en `.env.example`) y las dependencias en `requirements.txt`. Más detalle en `caso-de-uso/README.md`.

## Informe (`informe/`)

`construir_informe.py` genera el informe en Word con python-docx a partir de su contenido y de los CSV reales del caso de uso. Los requisitos del enunciado están en `REQUERIMIENTOS.md` y el avance en `TODO.md`.

## Equipo

Randall-BL, ChrisRC7 y JavsRecTc02. Randall escribió estas partes del informe:
- bloque A: programabilidad basada en modelos, DevOps, SNMP y RFC 3535;
- bloque B: YANG, estructura de los modelos y pyang;
- el borrador del bloque D: RESTCONF, Postman, Python y herramientas de automatización;
- la portada, las referencias, su conclusión y la revisión final.
