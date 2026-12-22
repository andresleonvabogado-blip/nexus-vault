# Nexus Vault 1.2.0 Preview

Abre Nexus-Vault.html en Chrome o Edge modernos. Archivo único autocontenido, sin servidor, sin conexión ni instalación, CSP con hashes y sin conexiones. Si el navegador no admite Web Crypto en file://, usa Vault de la [suite portable](https://github.com/andresleonvabogado-blip/nexus-work-suite/releases/tag/v1.2.0-preview). AES-256-GCM, PBKDF2-SHA256 600000 iteraciones, salt y nonce aleatorios, nombre protegido, máximo 32 MiB. No se guardan secretos ni se borra el original. Verifica recuperación con una copia ficticia, contraseña larga y única, conserva respaldo. No auditado externamente y no protege de malware/extensiones; probar antes de usar con documentos sensibles. Referencias [Cryptomator](https://github.com/cryptomator/cryptomator) y [MDN](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/deriveKey) (sin copia de código). Prueba Node: node test_vault.cjs. Prueba en Chromium aprobada.

## Revisión 1.2

El botón Limpiar y el vencimiento a los dos minutos retiran el enlace al resultado. Se preserva el formato NXVAULT v1. Los archivos descargados siguen en el disco.
