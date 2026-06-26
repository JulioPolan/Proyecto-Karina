# MediConnect - Sistema de Gestión Clínica Integral

MediConnect es una plataforma web centralizada diseñada para la red de clínicas de **Innovatech Solutions**. Este sistema permite la administración eficiente de pacientes, médicos, citas y expedientes clínicos digitales mediante una arquitectura desacoplada basada en un monorepo.

---

## 🏗️ Arquitectura del Proyecto

El proyecto está estructurado bajo un modelo de **Monorepo** en GitHub, dividiendo claramente la lógica de negocio en el backend y la interfaz de usuario en el frontend:

```text
mediconnect/
├── apps/
│   ├── api/             # Backend - API RESTful
│   └── frontend/        # Frontend - Angular Application
├── .gitignore
└── README.md