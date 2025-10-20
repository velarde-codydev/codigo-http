# Los códigos HTTP 

Entender los status codes no solo te salva horas de debugging, también te ayuda a comunicarte mejor con tu equipo y tus APIs.
Porque no es lo mismo un 404 (Not Found) que un 403 (Forbidden), ni un 500 (Internal Server Error) que un 502 (Bad Gateway).
Y aunque todos recordamos el 200 OK 🙃, estos son los códigos que más vas a ver en tu día a día:

---

🟢 Éxito (2xx) Cuando todo sale bien:

 ✅ 200 OK – Todo funcionó como esperabas.
 
 ✅ 201 Created – Se creó algo nuevo (ideal tras un POST).
 
 ✅ 202 Accepted – La solicitud fue recibida, pero aún está en proceso.
 
 ✅ 204 No Content – Operación exitosa, pero no hay nada que devolver.

---

 🔁 Redirecciones (3xx) El recurso se movió… o algo cambió:

 🔄 301 Moved Permanently – El recurso cambió de dirección de forma definitiva.
 
 🔄 302 Found – Cambio temporal.
 
 🔄 304 Not Modified – No cambió nada desde la última vez que lo pediste. Usa caché.

---
 
❌ Errores del cliente (4xx) Tu app o navegador hizo algo mal.

 🚫 400 Bad Request – Algo está mal en la estructura de la solicitud.
 
 🔐 401 Unauthorized – Necesitas autenticarte.
 
 ⛔ 403 Forbidden – Aunque estés autenticado, no tienes permiso.
 
 🔍 404 Not Found – El recurso no existe.
 
 🚷 405 Method Not Allowed – Estás usando un método HTTP no permitido.
 
 ⏱️ 408 Request Timeout – Tardaste mucho en enviar tu solicitud.

---
 
🔥 Errores del servidor (5xx) Aquí el problema es del otro lado:

 💥 500 Internal Server Error – Algo falló, y no se sabe bien qué.
 
 🧱 501 Not Implemented – El servidor no entiende ese método aún.
 
 🔌 502 Bad Gateway – El servidor intermedio recibió algo incorrecto.
 
 🚧 503 Service Unavailable – Está saturado o en mantenimiento.
 
 ⏳ 504 Gateway Timeout – El servidor no obtuvo respuesta a tiempo.

![Image](https://github.com/user-attachments/assets/fb586a5e-a97b-43f5-9133-d441d96a2892)
