# Detalles de implementación

Este documento complementa el README con los procedimientos aplicados durante el despliegue.

## 1. Complementos de Amazon EKS

Después de crear el clúster se instalaron los complementos administrados de EKS:

- `vpc-cni`
- `kube-proxy`
- `coredns`

Se verificaron mediante `aws eks list-addons` y `kubectl get pods -n kube-system`. Los complementos quedaron activos y sus pods en ejecución.

## 2. Recuperación del grupo de nodos

El primer intento de creación del Managed Node Group terminó con un error `NodeCreationFailure`. Se identificó que los nodos no estaban saludables y que el stack de CloudFormation quedó en estado `ROLLBACK_COMPLETE`.

Se eliminaron los recursos del stack fallido y se creó nuevamente el grupo de nodos. Posteriormente, ambos nodos quedaron en estado `Ready` y los complementos de Kubernetes pudieron operar correctamente.

## 3. Instalación de Istio y Bookinfo

Se utilizó Istio 1.32.0 con el perfil `demo`.

Se habilitó la inyección automática de sidecars en el namespace `bookinfo` mediante la etiqueta `istio-injection=enabled`.

Se desplegaron los manifiestos oficiales de Bookinfo y su Gateway. Los seis pods de la aplicación quedaron en estado `2/2 Running`, con sus proxies Envoy.

## 4. Prometheus y Kiali

Se aplicaron los manifiestos de Prometheus y Kiali incluidos en la distribución de Istio 1.32.0.

El servicio de Kiali se modificó a tipo `LoadBalancer` y se restringió el acceso a la IP pública autorizada mediante `loadBalancerSourceRanges`.

La interfaz quedó disponible en el puerto `20001`. También se comprobó el acceso local mediante `kubectl port-forward`.

## 5. Métricas de infraestructura

Se instaló Metrics Server y se consultaron métricas de CPU y memoria mediante:

- `kubectl top nodes`
- `kubectl top pods -A`

Estas métricas no sustituyen CloudWatch Container Insights.

## 6. Limitación de CloudWatch

No se logró implementar CloudWatch Container Insights. La simulación de permisos IAM del rol de los nodos devolvió `implicitDeny` para acciones de publicación de métricas y escritura de logs de CloudWatch.

No se modificaron los roles existentes ni se crearon roles adicionales para intentar superar esa restricción.

## 7. Limpieza

Se eliminó el clúster `devops-observability` mediante `eksctl delete cluster --wait`. El proceso confirmó la eliminación del grupo de nodos `workers` y del plano de control.

Posteriormente, se verificó en la región `us-east-1`:

- No aparecen clústeres EKS.
- No aparecen instancias EC2 asociadas al clúster en estados activos o detenidos.
- No aparecen stacks de CloudFormation relacionados en los estados consultados.
- No aparecen volúmenes EBS con las etiquetas del clúster.
- No aparecen balanceadores de carga ELBv2 ni ELB clásicos.

Las evidencias de las comprobaciones anteriores y posteriores a la limpieza se encuentran en `evidencias/ie6-cleanup/`.
