# Cuadre

**Conciliación bancaria de recaudos, de punta a punta.**

**Demo en línea:** https://cuadre-8g4o.onrender.com (plan gratuito de Render: la primera carga puede tardar unos segundos).

![Captura de la aplicación](docs/captura.webp)

Cuadre automatiza el trabajo diario de un área de Tesorería que vende productos (recargas y paquetes) a través de varios bancos y cooperativas: cruza las ventas contra los créditos bancarios y las retenciones, muestra qué cuadra y qué no, y lleva el cierre del mes hasta la liquidación de comisiones con aprobaciones por rol.

Lo que antes era una hoja de cálculo manual con decenas de miles de filas se convierte en un tablero donde, en una mirada, se ve qué días cuadraron y dónde hay una diferencia.

## Funcionalidades

- **Carga de archivos por fuente**: reporte de ventas, extracto bancario, retenciones y mayor contable (Excel o CSV), con validación de columnas, detección de duplicados, huella del archivo y una pantalla de "qué se cargó".
- **Motor de conciliación diaria**: calcula lo esperado por día y producto (base, IVA y retenciones), asigna los créditos del banco y resuelve los casos reales del oficio: fines de semana, feriados y pagos de ajuste, con tolerancia configurable.
- **Bandeja de excepciones**: cada diferencia queda registrada con su historial de comentarios hasta resolverse.
- **Tablero mensual**: calendario por banco con el estado de cada día.
- **Cierre del mes con aprobaciones por etapa**: conciliación aprobada, archivo de compensación contable, liquidación de comisiones en PDF, validación de la factura del banco y formulario de pago.
- **Parametrización por banco**: comisión, tasas, tolerancia, cuentas y calendario de feriados editable.

## Seguridad

- Login propio con roles (analista, jefa de Tesorería, gerente, administrador) y permisos por acción.
- Límite de intentos de acceso y contraseñas con hash seguro.
- Auditoría que solo permite agregar registros: cada valor se puede rastrear hasta su archivo de origen y hasta quién lo aprobó.
- Exportaciones a Excel protegidas contra inyección de fórmulas.
- Datos sensibles minimizados (teléfonos guardados enmascarados).
- Análisis de vulnerabilidades de dependencias en cada push.

## Arquitectura

| Capa | Tecnología |
|---|---|
| Backend | Go + Gin, migraciones versionadas |
| Frontend | Next.js 15, React, TanStack Query, Tailwind CSS v4 |
| Base de datos | PostgreSQL 16 |
| Infraestructura | Docker Compose, proxy TLS con Nginx, scripts de respaldo y restauración |
| Calidad | Pruebas en Go, ESLint, GitHub Actions (pruebas, análisis y auditoría de dependencias) |

```
frontend (Next.js)  ──/api──▶  backend (Go + Gin)  ──▶  PostgreSQL
                                 ├─ cargas        lectura y validación de archivos
                                 ├─ conciliacion  motor de reglas y excepciones
                                 ├─ cierre        aprobaciones, PDF y Excel
                                 ├─ bancos        parametrización y feriados
                                 └─ auth / audit  roles, sesiones y auditoría
```

El motor de conciliación es puro: recibe ventas, créditos y retenciones y devuelve el resultado sin tocar la base de datos, lo que permite probar cada regla de negocio de forma aislada.

## Cómo levantarlo en local

Requiere Docker, Go 1.26 y Node 22.

```bash
cp .env.example .env            # cambia DB_PASSWORD y la misma clave dentro de DATABASE_URL
docker compose up -d db         # PostgreSQL
set -a && . ./.env && set +a    # exporta las variables
cd backend && go run ./cmd/api  # aplica las migraciones al arrancar
cd frontend && npm install && npm run build && npm start
```

La aplicación queda en `http://127.0.0.1:3010`. O todo en contenedores: `docker compose --profile app up -d --build`.

### Usuarios

```bash
cd backend
go run ./cmd/seed    # crea el administrador "admin"; la clave se muestra una sola vez
CUADRE_ADMIN_PASSWORD='una-clave-de-12+' go run ./cmd/seed -usuario ana -nombre "Ana" -rol analista
```

### Datos de demostración

```bash
cd backend && go run ./cmd/muestras -dir ../data/muestras
```

Genera un mes completo de la Cooperativa Andina (ficticia) con unas 66 mil ventas, su extracto bancario, retenciones con una faltante y una con diferencia para ver la bandeja de excepciones, y un mayor contable. Antes de cargar el extracto, configura en Bancos el texto `COOP ANDINA`.

### Pruebas

```bash
cd backend && go test ./...
```

## Documentación

- [Despliegue en servidor](docs/despliegue.md): proxy TLS, permisos mínimos en la base de datos y respaldos.
- [Sistema visual](docs/diseno/sistema-visual.md): decisiones de diseño de la interfaz.

## Autor

Desarrollado por **Jaider Valencia**, desarrollador full stack especializado en pasarelas de pago y conciliación. ¿Necesitas algo parecido para tu negocio? Escríbeme por [GitHub](https://github.com/Dragnell27).
