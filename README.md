# AWS Student Community Day 2026-01 - Kubernetes 101

Workshop para desplegar un cluster EKS en AWS y una aplicación demo (emojivoto) con Ingress ALB.

---

## Pre-requisitos

Antes de empezar, asegúrate de tener instalado y configurado:

| Herramienta | Descripción |
|-------------|-------------|
| **AWS CLI** | Configurado con un perfil (`aws configure`) |
| **eksctl** | CLI para crear clusters EKS |
| **kubectl** | CLI de Kubernetes |
| **Helm** | Gestor de paquetes para Kubernetes |

> ⚠️ **Importante:** Usa un usuario IAM, no la cuenta root. Crea un perfil con `aws configure --profile TU_PERFIL`.

- [Instalar kubectl](https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html)
- [Instalar eksctl](https://eksctl.io/installation/)
- [Instalar Helm](https://helm.sh/docs/intro/install/)

---

## Paso 1: Crear el cluster EKS

Reemplaza `{nombre_perfil}` por el nombre de tu perfil de AWS CLI.

```bash
eksctl create cluster \
  --name k8s-101-cluster \
  --region us-east-1 \
  --version 1.35 \
  --nodegroup-name public-ng \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 3 \
  --managed \
  --with-oidc \
  --asg-access \
  --external-dns-access \
  --full-ecr-access \
  --appmesh-access \
  --alb-ingress-access \
  --profile {nombre_perfil}
```

> ⏱️ Este paso tarda aproximadamente 15–20 minutos.

---

## Paso 2: Configurar el Load Balancer Controller

### 2.1 Crear la política IAM

Opción A: usar la política incluida en el repo:

```bash
aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://policy/iam_policy.json \
  --profile {nombre_perfil}
```

Opción B: descargarla desde el repositorio oficial:

```bash
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.14.1/docs/install/iam_policy.json
aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json \
  --profile {nombre_perfil}
```

### 2.2 Crear el Service Account para el controller

```bash
eksctl create iamserviceaccount \
  --cluster k8s-101-cluster \
  --namespace kube-system \
  --name aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn arn:aws:iam::$(aws sts get-caller-identity --query Account --output text --profile {nombre_perfil}):policy/AWSLoadBalancerControllerIAMPolicy \
  --profile {nombre_perfil} \
  --approve
```

### 2.3 Instalar el Load Balancer Controller con Helm

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update

helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=k8s-101-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

> Verifica que los pods estén corriendo: `kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller`

---

## Paso 3: Desplegar la aplicación emojivoto

Desde el directorio del proyecto, aplica los manifiestos en este orden:

```bash
# Backend: Emoji y Voting
kubectl apply -f backend-emoji-svc.yaml
kubectl apply -f backend-voting-svc.yaml

# Servicios de backend
kubectl apply -f backend-svcs.yaml

# Frontend
kubectl apply -f frontend.yaml
```

### Verificar el despliegue

```bash
kubectl get pods
kubectl get svc
```

Todos los pods deben estar en estado `Running`.

---

## Paso 4: Configurar el Ingress

Edita `ingress.yaml` o `ingress-ns.yaml` y cambia el host a tu propio subdominio (ej: `tudemo.tudominio.com`). Si usas el mismo certificado ACM, ajusta el `certificate-arn` si aplica.

```bash
kubectl apply -f ingress.yaml
```

Para ver el estado del ALB:

```bash
kubectl get ingress
```

El campo `ADDRESS` mostrará la URL del Load Balancer una vez que esté creado (puede tardar 1–2 minutos).

---

## Resumen de comandos rápidos

| Acción | Comando |
|--------|---------|
| Ver pods | `kubectl get pods` |
| Ver servicios | `kubectl get svc` |
| Ver ingress | `kubectl get ingress` |
| Logs del Load Balancer Controller | `kubectl logs -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller -f` |
| Eliminar la app | `kubectl delete -f .` (desde el directorio del proyecto) |

---

## Limpieza (eliminar el cluster)

```bash
eksctl delete cluster --name k8s-101-cluster --profile {nombre_perfil}
```

> ⚠️ Esto elimina todos los recursos del cluster. Asegúrate de no tener nada importante antes de ejecutarlo.
