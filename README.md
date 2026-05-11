# Sistema Integral de Gestion de Restaurante (SIGR)

Aplicacion web para gestionar pedidos, reservas, menu digital,
control de caja y reportes en un restaurante.

## Tecnologias

| Componente | Tecnologia |
|---|---|
| Frontend | React.js v18.2.0 + Material-UI |
| Backend | Node.js + Express.js v14 |
| Base de Datos | PostgreSQL v13 |
| Contenedores | Docker + Docker Compose |
| Pruebas | Jest v27 |

## Requisitos previos

- Node.js v14 o superior
- PostgreSQL v13 o superior
- Docker (opcional)

## Instalacion rapida

```bash
git clone https://github.com/Sakman37/sigr
cd sigr
npm install
cp .env.example .env     # editar variables segun tu entorno
npm run migrate
npm run dev
```

## Despliegue con Docker

```bash
docker build -t sigr:v1.0.0 .
docker-compose up -d
```

## Modulos del sistema

- **Autenticacion**: roles cliente, mesero y administrador (JWT)
- **Menu Digital**: CRUD de platos y categorias
- **Pedidos**: seguimiento en tiempo real con estados
- **Reservas**: control de disponibilidad por fecha y hora
- **Cierre de Caja**: ingresos, egresos y comprobante diario
- **Reportes**: ventas, ocupacion y desempeno

## Linea Base

Version: 1.0.0-baseline â€” commit 93b4f1
