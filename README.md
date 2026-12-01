# DevOps Observability – EKS, Istio y Kiali

Proyecto académico de despliegue y observabilidad de microservicios sobre Amazon EKS, utilizando Istio, Prometheus y Kiali.

## 1. Arquitectura

La solución está compuesta por:

- **Amazon EKS:** plano de control de Kubernetes.
- **Managed Node Group:** dos nodos EC2 tipo `t3.medium`.
- **Istio:** service mesh para gestionar y observar la comunicación entre microservicios.
- **Bookinfo:** aplicación de ejemplo compuesta por `productpage`, `details`, `ratings` y distintas versiones de `reviews`.
- **Prometheus:** recopilación de métricas utilizadas por las herramientas de observabilidad.
- **Kiali:** visualización del service mesh, sus servicios, relaciones y métricas de tráfico.
- **Metrics Server:** métricas actuales de CPU y memoria de nodos y pods.

## 2. Versiones y entorno

| Componente | Versión o configuración |
|---|---|
| Región AWS | us-east-1 |
| Kubernetes / EKS | 1.36 |
| Istio | 1.32.0 |
| Instancias EC2 | 2 × t3.medium |
| Volumen por nodo | 30 GB |
| Aplicación | Bookinfo |
| Visualización | Kiali |
| Métricas | Prometheus y Metrics Server |

## 3. Estructura del repositorio


El directorio `eks/` contiene la configuración de ejemplo del clúster. El directorio `istio/` contiene los manifiestos de Bookinfo y su Gateway. El directorio `observability/` contiene los manifiestos de Prometheus y Kiali. Las carpetas `evidencias/` y `docs/` almacenan capturas y documentación complementaria.

## 4. Requisitos previos

- Cuenta AWS con permisos suficientes para utilizar EKS y los recursos asociados.
- AWS CLI configurado con credenciales temporales válidas.
- `eksctl`, `kubectl` e Istio CLI (`istioctl`).
- Roles IAM existentes autorizados para el clúster y sus nodos.
- Acceso a los servicios de AWS en la región seleccionada.

**Importante:** `eks/cluster.yaml` es una plantilla. Antes de desplegar, reemplaza `serviceRoleARN` e `instanceRoleARN` por los ARN de los roles existentes autorizados en tu entorno. No publiques credenciales ni identificadores privados de la cuenta.

## 5. Despliegue de Bookinfo

Una vez creado el clúster e instalada la versión de Istio indicada en la sección 12, se despliega Bookinfo mediante los manifiestos incluidos en `istio/`.

Primero se crea el namespace y se habilita la inyección automática de proxies sidecar:

- `kubectl apply -f istio/namespace.yaml`

Después se despliega la aplicación y su Gateway:

- `kubectl apply -n bookinfo -f istio/bookinfo.yaml`
- `kubectl apply -n bookinfo -f istio/bookinfo-gateway.yaml`

Para verificar los pods:

- `kubectl get pods -n bookinfo`

Los seis pods de Bookinfo deben quedar en estado `2/2 Running`, indicando que cada aplicación tiene su proxy Envoy.

## 6. Observabilidad

Los manifiestos de Prometheus y Kiali están en `observability/`.

Comandos utilizados:

- `kubectl apply -f observability/prometheus.yaml`
- `kubectl apply -f observability/kiali.yaml`

Para consultar los componentes:

- `kubectl get pods -n istio-system`
- `kubectl get svc -n istio-system`

El servicio de Kiali puede exponerse mediante un LoadBalancer. El manifiesto `observability/kiali-service.yaml` utiliza un rango de IP de origen que debe configurarse para restringir el acceso.

## 7. Verificación

Comandos útiles para comprobar el estado del entorno:

- `kubectl get nodes`
- `kubectl get pods -A`
- `kubectl top nodes`
- `kubectl top pods -A`
- `kubectl get gateway,virtualservice,destinationrule -n bookinfo`

La generación de tráfico hacia Bookinfo permite observar las relaciones entre microservicios en Kiali.

## 8. Limitaciones y estado de CloudWatch

Metrics Server permite consultar métricas de utilización de CPU y memoria de nodos y pods. No reemplaza a CloudWatch Container Insights.

La configuración de CloudWatch Container Insights quedó pendiente debido a restricciones de permisos IAM del entorno AWS Academy Learner Lab. Por lo tanto, esta funcionalidad no se considera implementada ni verificada.

## 9. Evidencias

La carpeta `evidencias/` está organizada según los criterios de evaluación:

- `ie1-eks/`: clúster y nodos.
- `ie2-istio/`: instalación de Istio y despliegue de Bookinfo.
- `ie3-kiali/`: topología, tráfico y métricas en Kiali.
- `ie4-cloudwatch/`: comprobaciones y limitaciones de CloudWatch.
- `ie6-cleanup/`: eliminación y verificación de recursos.

## 10. Limpieza de recursos


La limpieza del entorno se completó mediante `eksctl delete cluster --wait`. Se confirmó la eliminación del clúster EKS, el grupo de nodos y el plano de control.

Se verificó en AWS que no quedaran clústeres EKS, instancias EC2 asociadas, stacks de CloudFormation relacionados, volúmenes EBS etiquetados con el clúster ni balanceadores de carga ELBv2 o ELB clásicos en `us-east-1`.

Las evidencias del estado anterior y posterior a la limpieza están disponibles en `evidencias/ie6-cleanup/`.

## 11. Preparación de Amazon EKS

La configuración de ejemplo se encuentra en `eks/cluster.yaml`. Después de reemplazar los ARN de los roles IAM por los roles existentes autorizados, se puede validar y crear el clúster con:

- `eksctl create cluster --config-file eks/cluster.yaml --dry-run`
- `eksctl create cluster --config-file eks/cluster.yaml`

Para configurar el acceso al clúster:

- `aws eks update-kubeconfig --region us-east-1 --name devops-observability`

Durante este despliegue se instalaron y verificaron los complementos de EKS:

- `vpc-cni`
- `kube-proxy`
- `coredns`

Si el clúster ya existe pero el grupo de nodos administrado no se creó correctamente, se puede crear por separado:

- `eksctl create nodegroup --config-file eks/cluster.yaml --timeout 45m`

Después se verifica el estado de los nodos con `kubectl get nodes -o wide`.

También se instaló Metrics Server para consultar métricas de CPU y memoria mediante `kubectl top`.

## 12. Instalación de Istio

Se utilizó Istio 1.32.0. Después de descargar la versión compatible y configurar `istioctl` en el PATH, se verificó el clúster y se instaló el perfil demo:

- `istioctl x precheck`
- `istioctl install --set profile=demo --skip-confirmation`

La instalación se verificó consultando los pods del namespace `istio-system`.


## 13. Instalación de Prometheus y Kiali

Se utilizaron los manifiestos oficiales incluidos en la distribución de Istio 1.32.0, cuyas copias se encuentran en el repositorio:

- `observability/prometheus.yaml`
- `observability/kiali.yaml`

Para instalarlos:

- `kubectl apply -f observability/prometheus.yaml`
- `kubectl apply -f observability/kiali.yaml`

Kiali utiliza Prometheus como fuente de métricas para visualizar el tráfico y las relaciones entre servicios.

Para exponer la interfaz de Kiali se configuró un Service de tipo `LoadBalancer`:

- Puerto de acceso: `20001`.
- Restricción de origen: IP pública autorizada mediante `loadBalancerSourceRanges`.
- El manifiesto `observability/kiali-service.yaml` es una plantilla y requiere reemplazar el marcador por la IP pública autorizada antes de aplicarlo.

La interfaz también puede consultarse localmente mediante:

- `kubectl port-forward svc/kiali -n istio-system 20001:20001`

Para verificar los componentes:

- `kubectl get pods -n istio-system`
- `kubectl get svc -n istio-system`


## 14. Declaración de uso de inteligencia artificial

Durante el desarrollo de este proyecto utilicé ChatGPT (OpenAI, GPT-6) como apoyo para resolver dudas técnicas, entender algunos comandos, revisar errores y mejorar la documentación.

Las instrucciones y sugerencias se revisaron antes de aplicarlas, y los comandos se ejecutaron y comprobaron directamente en AWS Academy. La implementación, las decisiones tomadas y las conclusiones del trabajo corresponden al estudiante.

## 15. Conclusión

Este proyecto permitió aprender a implementar y monitorear una arquitectura de microservicios en AWS con Kubernetes y herramientas como Istio, Prometheus y Kiali que antes no conocía.

Un aprendizaje importante fue entender que la implementación no termina solo con desplegar los servicios y comprobar que funcionen. También es necesario observar cómo se comunican, revisar el tráfico y detectar posibles problemas en la infraestructura.

Durante el desarrollo surgieron dificultades con la configuración de los servicios y los permisos disponibles en AWS Academy. También se comprendió que las limitaciones de permisos pueden afectar directamente las herramientas que se pueden implementar. En particular, no se pudo completar la configuración de CloudWatch Container Insights, por lo que esa parte quedó pendiente.

En general, este proyecto reforzó conocimientos sobre AWS, Kubernetes, redes, observabilidad y administración de recursos en la nube. También ayudó a comprender la importancia de documentar los procedimientos y verificar la eliminación de los recursos usados para evitar costos innecesarios.

