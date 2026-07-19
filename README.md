# Production-Ready Infrastructure with Terraform, Kubernetes, and Helm

Este repositorio contiene el diseño completo de una arquitectura moderna, segura e inmutable nativa de la nube para el despliegue de microservicios distribuidos.

## Elementos Tecnológicos Implementados
* **Infraestructura como Código:** Despliegue inicial de servidores en AWS con Terraform.
* **Empaquetado Seguro:** Dockerfiles Multi-stage optimizados que corren bajo usuarios sin privilegios (`non-root`).
* **Orquestación Completa:** Helm Charts modulares en Kubernetes con límites de recursos y Probes de salud activos.
* **Seguridad Perimetral:** Ingress Nginx configurado con políticas de Rate Limiting y CORS.
* **Automatización TLS:** Integración con cert-manager para renovación automática de certificados SSL de Let's Encrypt.
* **Defensa CI/CD:** Pipeline en GitHub Actions con escaneo de vulnerabilidades estáticas usando Trivy.

## Despliegue Rápido
1. Inicializa cert-manager en tu clúster:
   ```bash
   helm install cert-manager jetstack/cert-manager --namespace cert-manager --create-namespace --set crds.enabled=true
   kubectl apply -f k8s-global/cluster-issuer.yaml