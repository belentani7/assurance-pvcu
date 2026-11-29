# Contribuir a assurance-pvcu

Para reproducir un fallo, indica qué versión usaste, qué resultado esperabas y qué ocurrió. Usa datos ficticios en los ejemplos y registros. Para comunicar una vulnerabilidad, sigue [SECURITY.md](SECURITY.md).

Trabaja en una rama y ejecuta `make check` desde la raíz. Este comando comprueba la estructura del proyecto y ejecuta las pruebas de Python. Si cambias el comportamiento de la API, incluye un caso de prueba en `tests/` que reproduzca el problema.

Al abrir la solicitud de cambios, describe el comportamiento anterior, la corrección y las comprobaciones que ejecutaste.
