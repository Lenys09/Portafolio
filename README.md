# JUPÁ Space Manager

Aplicación institucional de reservación de espacios con **HTML, CSS, JavaScript nativo y Supabase**. No usa React, TypeScript, Vite, Node, npm ni compilación.

## Inicio rápido

1. En la raíz, copia `supabase-config.example.js` con el nombre `supabase-config.js` y coloca el Project URL y Publishable/anon key.
2. Configura Supabase según [docs/SUPABASE.md](docs/SUPABASE.md) y ejecuta la migración SQL.
3. Inicia un servidor estático local (por ejemplo, la extensión Live Server de VS Code) y abre la URL local que muestre. No uses `file://`.

## Módulos

Panel de operaciones, semana de disponibilidad, solicitudes y aprobaciones, espacios, inventario, eventos, reportes CSV y administración de roles. Las restricciones críticas y la prevención de doble reserva viven en PostgreSQL/RLS; la interfaz no sustituye esas validaciones.

## Datos no inventados

La base contiene solo Laboratorio 1, Laboratorio 2, Biblioteca y Comedor. Las capacidades desconocidas permanecen pendientes hasta que coordinación confirme equipos y sillas. No hay cuentas, horarios ni reservas de ejemplo.

## Diagnóstico de la reconstrucción

El proyecto previo estaba montado sobre React, TypeScript y Vite. Se reemplazó el frontend por archivos estáticos para cumplir el requisito de HTML/CSS/JS. Se conserva la migración de Supabase como base de datos y reglas de negocio; antes de uso real deben validarse SQL en el proyecto institucional, poblar inventario/horarios oficiales y ejecutar pruebas con cuentas de distintos roles.
