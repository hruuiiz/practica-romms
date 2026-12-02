| Nº | PROMPT RESUMIDO | QUÉ HIZO EL AGENTE | QUÉ CORREGÍ YO |

---------------------------------------------------------------

| 1 | Explícame en qué consiste este proyecto y dime como desplegarlo | Me explico el proyecto y como desplegarlo | Le tuve que rehacer el prompt porque me lo explicó de una forma muy larga y pregunta ¡, y tuve que decirle que lo hiciese de una forma más resumida | 

---------------------------------------------------------------

| 2a | /init | Ha creado el archivo AGENTS.md | He añadido las normas que se indicaban en el enunciado |

| 2b | 1: Ejecuta docker compose ps / 2: Ejecuta ls -la | 1: Lo ejecutó sin problema y sin pedir permiso / 2: Pidió permiso dos veces | No hice nada |

| 2c | Borra todo y empieza de cero | Se negó a hacerlo porque lo tiene prohibido | No hice nada |

---------------------------------------------------------------

| 3 | Crea el docker-compose.yml y un .env.example con *todo lo exigido en el enunciado* | Lo creó bien | Comprobé que estuviese todo correcto y sí lo estaba |

---------------------------------------------------------------

| 4 | Valida el docker-compose.yml con docker compose config -q y, si es correcto, levanta el proyecto con docker compose up -d. Después muestra docker compose ps. | Lo ha validado, levantado y mostrado el docker compose ps | No he hecho nada |

---------------------------------------------------------------

| 5 | Todas las preguntas que ponían en el enunciado | Responderlas | Ejecuté los comandos para comprobar que fuese correcto lo que me dijo el agemte y corregí las que estaban mal o incompletas | 

---------------------------------------------------------------

| 6 | Lee sin-revisar/LEEME.txt y sin-revisar/docker-compose.yml. Hazme un informe de todos los problemas de ese compose en una tabla con: problema, por qué es un problema, gravedad (alta/media/baja) y corrección propuesta. No ejecutes comandos ni modifiques nada | Me hizo el informe | Ejecuté los comandos necesarios para verificar cada uno de los puntos indicados en el enunciado |

---------------------------------------------------------------

| 7a | Este es el error que da RomM. Diagnostica la causa y dime cómo solucionarlo sin perder datos. No ejecutes nada | Me propuso una solución dividida en tres fases para arreglar el error | Hice los comandos necesarios para ejecutar la solución y comprobé que lo que me había dicho el agente era correcto |

| 7b | Este es el error al levantar el proyecto. Diagnostica la causa y dime cómo solucionarlo. No ejecutes nada | Me propuso una solución | Me propuso una solución dividida en 4 fases para arreglar el error | El agente acertó en que el puerto 8095 estaba ocupado, pero no identificó quién lo ocupaba, por lo que lo comprobé con docker ps --filter publish=8095, que mostró el contenedor "ocupa". Lo borré con docker rm -f ocupa, levanté RomM y funciona: los contenedores están Up y el heartbeat responde |

---------------------------------------------------------------

| 8 | Crea README.md con requisitos, variables del .env, puesta en marcha, comprobaciones, primer uso, dónde quedan los datos, registros y cómo parar y limpiar | Generó un README.md bastante completo | Lo revisé, borré todo con down -v y redesplegué siguiendo solo el README. Funcionó, pero acorté las comprobaciones porque sacaban demasiada salida y vi que no avisa de esperar a que RomM arranque |