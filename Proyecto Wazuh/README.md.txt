# Proyecto Wazuh - MITRE ATT&CK T1078 Valid Accounts 
## Descripción Este proyecto implementa un caso de uso de detección en Wazuh para identificar inicios de sesión exitosos asociados al uso de cuentas válidas en Windows. ## Actor investigado Scattered Spider.
## Técnica MITRE ATT&CK T1078 - Valid Accounts. 
## Caso de uso Detección de inicio de sesión exitoso fuera de horario laboral utilizando una cuenta válida.
 ## Arquitectura- Servidor Wazuh en VMware: 192.168.100.32- Agente Windows 11: WIN-CLIENTE01- IP del agente: 192.168.100.19- Usuario de prueba: diego.orbe
 ## Regla personalizada- Rule ID: 100100- Nivel: 10- Técnica MITRE: T1078 
## Resultado Wazuh generó una alerta personalizada con rule.id 100100 al detectar un inicio de sesión exitoso en Windows. 
## Carpetas- rules/: regla Wazuh- scripts/: comandos usados en Windows- docs/: documentación del caso de uso- evidencias/: capturas del laboratorio