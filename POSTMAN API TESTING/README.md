# QA Functional Testing – AirportGap API

## Descripción del Proyecto

Proyecto de pruebas funcionales realizadas sobre la API pública AirportGap utilizando Postman.

El objetivo fue validar el correcto funcionamiento de los endpoints principales, incluyendo consultas públicas, cálculo de distancias y endpoints protegidos con autenticación mediante token.

---

##  Herramientas utilizadas

- Postman (ejecución de pruebas API)
- Excel / Google Sheets (documentación de casos de prueba)
- GitHub (control de versiones y portafolio)

---

##  Alcance de pruebas

Se diseñaron y ejecutaron 9 casos de prueba funcionales, cubriendo:

- ✔ Consultas GET públicas
- ✔ Validación por código IATA
- ✔ Manejo de errores (404, 422)
- ✔ Cálculo de distancia entre aeropuertos
- ✔ Generación de token de autenticación
- ✔ Acceso a endpoints protegidos
- ✔ Validación de autorización (401)
- ✔ Creación de recursos (201 Created)

---

## Tipos de pruebas realizadas

- Pruebas positivas
- Pruebas negativas
- Validación de códigos de estado HTTP
- Validación de estructura de respuesta JSON
- Pruebas de autenticación con Bearer Token

---

## 📊 Casos ejecutados

| TC_ID | Endpoint | Método | Tipo | Resultado |
|-------|----------|--------|------|------------|
| TC01 | /airports | GET | Positiva | Pass |
| TC02 | /airports/{id} | GET | Positiva | Pass |
| TC03 | /airports/{id} | GET | Negativa | Pass |
| TC04 | /airports/distance | POST | Positiva | Pass |
| TC05 | /airports/distance | POST | Negativa | Pass |
| TC06 | /tokens | POST | Positiva | Pass |
| TC07 | /favorites | GET | Negativa | Pass |
| TC08 | /favorites | GET | Positiva | Pass |
| TC09 | /favorites | POST | Positiva | Pass |


