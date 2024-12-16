# Replicación de Artículos y Códigos de Barras

Esta página documenta el sistema de replicación de artículos y sus códigos de barras asociados entre diferentes negocios en la plataforma.

## Descripción General

El sistema permite replicar artículos y sus códigos de barras desde un negocio central hacia múltiples negocios destino de forma automática y consistente.

## Arquitectura

### Componentes Principales

- **ArticuloBarraClient**: Interface para operaciones CRUD de códigos de barras
- **ArticuloBarraService**: Lógica de negocio para gestión de códigos de barras
- **ArticulosService**: Orquestador de la replicación

### Diagrama de Flujo
```mermaid
graph TD
    A[Inicio Replicación] --> B[Obtener Negocios Destino]
    B --> C[Por cada Negocio]
    C --> D{¿Existe Artículo?}
    D -->|No| E[Replicar Artículo]
    D -->|Sí| F[Sincronizar Códigos]
    E --> F
    F --> G[Eliminar Obsoletos]
    F --> H[Agregar Nuevos]
```

## API Endpoints

### Códigos de Barras

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/core/articulobarra/articulo/{articuloId}` | Obtiene todos los códigos de un artículo |
| GET | `/api/core/articulobarra/{codigobarras}` | Busca un código específico |
| DELETE | `/api/core/articulobarra/{codigoBarras}` | Elimina un código |
| POST | `/api/core/articulobarra` | Agrega un nuevo código |

## Proceso de Replicación

### 1. Inicio
- Se identifica el artículo a replicar
- Se obtienen los negocios destino (aquellos con `copyArticulo = 1`)

### 2. Replicación de Artículo
- Verifica existencia del artículo en negocio destino
- Si no existe, replica el artículo con sus cuentas asociadas

### 3. Sincronización de Códigos
- Obtiene códigos actuales en destino
- Elimina códigos obsoletos
- Agrega nuevos códigos
- Mantiene códigos existentes válidos

## Manejo de Errores

### Tipos de Errores
- `ArticuloBarraException`: Para errores relacionados con códigos de barras
- `ResponseStatusException`: Para errores HTTP

### Códigos HTTP
- 200: Operación exitosa
- 201: Recurso creado
- 404: Recurso no encontrado
- 400: Solicitud inválida

## Logging

El sistema implementa logging detallado para debugging:
```java
log.debug("Starting article replication for articleId: {}", articuloId);
log.debug("Replicating to business {} at {}", negocio.getNombre(), baseUrl);
log.debug("Added bar code: {}", barra.getCodigoBarras());
```

## Configuración

### Ejemplo de Cliente Feign
```java
Feign.builder()
    .encoder(new SpringEncoder(() -> converters))
    .decoder(new SpringDecoder(() -> converters))
    .contract(new SpringMvcContract())
    .logger(new Logger.ErrorLogger())
    .requestInterceptor(template -> {
        template.header("X-Service-Name", "core-service");
    })
    .target(ArticuloBarraClient.class, baseUrl + "/api/core/articulobarra");
```

## Consideraciones de Uso

### Mejores Prácticas
1. Verificar conectividad con negocios destino antes de replicar
2. Mantener consistencia en los datos de artículos
3. Monitorear logs para detectar fallos en replicación

### Limitaciones
- La replicación es unidireccional (central → sucursales)
- Requiere conexión activa con los negocios destino

## Mantenimiento

### Tareas Regulares
- Monitoreo de logs
- Verificación de consistencia de datos
- Limpieza de códigos obsoletos

## Referencias
- [Documentación de Spring Cloud OpenFeign](https://docs.spring.io/spring-cloud-openfeign/docs/current/reference/html/)
- [Spring Boot Documentation](https://docs.spring.io/spring-boot/docs/current/reference/html/)