# Laboratorio - Autoload PSR-4 con Composer

**Universidad Tecnológica de Panamá**  
**Desarrollo de Software VII**  
**Estudiante:** Carlos Abadía - 4-823-2233  
**Facilitador:** Irina Fong  

---

## Instalación

Al clonar el proyecto ejecutar:

```bash
composer install
composer dump-autoload
```

---

## Estructura de archivos
autoload-psr4/
├── composer.json
├── index.php
├── .gitignore
└── src/
├── Models/
│   └── User.php
└── Services/
└── UserService.php

---

El Namespace `App\` mapea directamente a la carpeta `src/`.

---

## Prueba de ejecución

```bash
php index.php
```

Resultado: Usuario: Carlos Abadía | Email: carlos.abadia1@utp.ac.pa
Usuario: Irina Fong | Email: irina.fong@utp.ac.pa

---

## Conclusiones Técnicas

**1. Mantenibilidad**  
Con PSR-4 se pueden agregar nuevas clases simplemente creando el archivo
en la carpeta correcta, sin modificar ningún archivo de configuración global.

**2. Eficiencia de Memoria (Lazy Loading)**  
El autoloader solo carga las clases en el momento en que se necesitan,
no todas al inicio. Esto reduce el consumo de memoria del servidor.

**3. Estandarización**  
Seguir PSR-4 permite que cualquier desarrollador entienda la estructura
del proyecto inmediatamente, facilitando el trabajo colaborativo y la
integración con frameworks como Laravel.
