# 🐾 Pet API — Backend para clínica veterinaria

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white) ![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?logo=sequelize&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

API REST para gestionar una **clínica veterinaria**: dueños, mascotas, veterinarios, citas, tratamientos, historial clínico y exámenes con imágenes.

## ✨ Características

- **Autenticación con JWT** y contraseñas cifradas con **bcrypt**.
- **Autorización por roles** (`ADMIN`, `VET`, usuario) mediante middlewares.
- CRUD de mascotas y veterinarios.
- **Agenda de citas** entre veterinario y mascota.
- **Tratamientos, historial clínico y exámenes** con imágenes adjuntas.
- Subida de archivos con **Multer** + **Firebase Storage**.
- Envío de correos con **Nodemailer**.
- Seguridad: **Helmet**, **HPP**, **xss-clean**, **CORS** y **rate limiting**.
- Migraciones y relaciones con **Sequelize CLI**.

## 📡 Endpoints principales (`/api/v1`)

| Método | Ruta | Descripción |
| :-- | :-- | :-- |
| POST | `/users/login` | Iniciar sesión |
| PUT | `/users/password` | Cambiar contraseña |
| GET / POST | `/pets` | Listar / registrar mascotas |
| PUT / DELETE | `/pet/:id` | Actualizar / eliminar mascota |
| POST | `/vets` | Registrar veterinario |
| PUT | `/vet/:id` | Actualizar veterinario |
| POST | `/appointment/vet/:vet_id/pet/:pet_id` | Agendar cita |
| GET | `/appointments/:vet_id` | Citas de un veterinario |
| PUT | `/appointment/:id` | Actualizar cita |
| POST | `/treatment` | Registrar tratamiento |

## 🗄️ Modelo de datos

`users` · `pets` · `vet` · `appointment` · `treatment` · `clinic_history` · `ch_images` · `exams` · `exams_images`

## 🚀 Cómo ejecutarlo

Requisitos: **Node 18+**, **PostgreSQL** y un proyecto de **Firebase** (Storage).

```bash
cp .env.template .env        # completa las variables
npm install
npx sequelize-cli db:migrate
npm run start:dev
```

---

## 👤 Autor

**Angel Herrera Zermeño** — Desarrollador de software
[GitHub @AngelHerreraZe](https://github.com/AngelHerreraZe)
