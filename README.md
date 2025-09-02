# Reto Técnico: AWS Cloud Specialist

---

## Arquitectura Multi-región con Alta Disponibilidad en AWS

### Contexto del Proyecto
Una empresa **ACME** requiere implementar una plataforma de procesamiento de transacciones financieras que debe operar con alta disponibilidad **across múltiples regiones de AWS**.  
El sistema debe manejar cargas variables y garantizar continuidad del servicio ante fallos regionales.

### Objetivo Principal
Diseñar e implementar una **arquitectura multi-región resiliente** utilizando **Amazon EKS** con capacidades de failover automático y balanceo de carga global.

---

## Requerimientos Técnicos Específicos

### 1. Infraestructura Core
- **Regiones requeridas:** 2  
- **Componentes de red:**
  - VPC con subnets públicas y privadas en cada región
  - Conectividad inter-regional
  - NATs internet desde subnets privadas
  - Security Groups con reglas específicas para cada tier

- **Clusters EKS:**
  - Un cluster EKS por región
  - Configuración de node groups
  - Implementación de cluster autoscaler
  - Configuración de RBAC apropiado

### 2. Aplicación y Servicios
- Microservicio de ejemplo: Desplegar una aplicación web simple (puede ser solo un **nginx**) que exponga.

### 3. Balanceo y Failover
- Implementación según consideres necesario.

### 4. Automatización
- **Pipeline de despliegue:**
  - Despliegue automático a ambas regiones.

---

## Entregables Requeridos

### 1. Documentación Técnica durante la presentación
- **Arquitectura:**
  - Diagrama de arquitectura detallado usando draw.io o similar.

### 2. Código y Configuración
- **Infraestructura como Código:**
  - Implementación usando **Terraform** (preferido) o **CDK**.
- **Configuración de Kubernetes:**
  - Manifests YAML para la aplicación.

### 3. Demostración Práctica
- **Simulación de Failover:**
  - Script para simular falla en región primaria.
  - Evidencia de que el tráfico se redirige automáticamente.

---

¡Muchos éxitos!
