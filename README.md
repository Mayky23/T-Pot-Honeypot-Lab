# T-Pot Honeypot Lab

![License](https://img.shields.io/badge/license-MIT-green)
![Type](https://img.shields.io/badge/tipo-laboratorio-556B2F)
![Honeypot](https://img.shields.io/badge/T--Pot-honeypot-E20074)
![Version](https://img.shields.io/badge/version-1.1.0-blue)

Laboratorio con **T-Pot**, la plataforma de honeypots de Telekom Security: se instala en una máquina virtual, se ataca desde Kali Linux y se mira qué ha quedado registrado.

📄 **[Leer la investigación (PDF, 27 páginas)](Investigaci%C3%B3n%20sobre%20T-Pot%20.pdf)**

## Qué hay en el documento

| Apartado | Página | Contenido |
|---|---|---|
| Objetivo y qué es T-Pot | 2 | Para qué sirve un honeypot y qué aporta esta plataforma |
| Instalación | 3 | Creación de la máquina en VirtualBox e instalación desde la ISO |
| Configuración web | 12 | Panel de T-Pot: Cockpit, CyberChef, Elasticvue, Kibana y SpiderFoot |
| Ataque desde Kali Linux | 19 | Escaneo con Nmap y fuerza bruta contra SSH con Metasploit |
| Ver el ataque | 24 | Panel de Cowrie en Kibana: intentos, protocolos, palabras usadas e IP de origen |

## Para repetirlo

- VirtualBox con dos máquinas en la misma red: una con T-Pot y otra con Kali Linux.
- La versión actual de T-Pot y sus requisitos están en el [repositorio oficial](https://github.com/telekom-security/tpotce). La instalación puede haber cambiado desde que se escribió este documento (2024).
- Las contraseñas que aparecen en el PDF son de un laboratorio local. Usa otras en el tuyo.

> [!WARNING]
> Un honeypot es un equipo hecho para que lo ataquen. Mantenlo en una red aislada y lanza los ataques solo contra tus propias máquinas.

## Licencia

[MIT](LICENSE) © 2026 Miguel Ángel Roldán de Haro ([Mayky23](https://github.com/Mayky23)). T-Pot es un proyecto de Telekom Security con su propia licencia.
