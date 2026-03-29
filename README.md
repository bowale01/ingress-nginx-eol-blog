# ingress-nginx is Retired: What It Means and Where to Go Next

**Author:** Adeleke Adebowale  
**Published:** March 2026  
**Tags:** Kubernetes, ingress-nginx, Gateway API, Traefik, Cilium, Envoy, DevOps, Cloud Native

---

## What Just Happened

In November 2025, the Kubernetes project officially announced that the **ingress-nginx controller** — one of the most widely deployed Kubernetes ingress controllers in the world — is being retired. Best-effort maintenance continued until March 2026. After that: no new releases, no bug fixes, no security patches. The repository will be archived as read-only.

This is not about NGINX the web server. NGINX itself is fine. This is specifically about `ingress-nginx` — the Kubernetes ingress controller maintained by the Kubernetes SIG Network team that uses NGINX under the hood to route traffic into your cluster.

If you are running Kubernetes and you have never thought about which ingress controller you use, there is a good chance it is ingress-nginx. And if it is, you need a plan.

---

## Why Is It Being Retired?

The Kubernetes SIG Network team was honest about the reason: the project had dropped to only 1-2 active maintainers working in their spare time. That is not enough to maintain a production-grade, security-critical piece of infrastructure that runs in thousands of clusters.

Rather than let it limp along with inadequate maintenance, the team made the responsible call to retire it cleanly and direct the community toward better-maintained alternatives.

There is also a deeper architectural reason. The Kubernetes `Ingress` API itself is limited. It was designed for basic HTTP routing and has always relied on controller-specific annotations to do anything beyond the basics. Those annotations differ between controllers, making configurations non-portable. The Kubernetes community has been building a proper replacement — the **Gateway API** — for years, and the retirement of ingress-nginx is partly a push to accelerate that migration.

---

## What Is the Impact?

If you are still running ingress-nginx after March 2026:

- **No security patches.** Any CVEs discovered after the EOL date will not be fixed upstream. You either maintain your own fork or accept the exposure.
- **No bug fixes.** Issues that affect your routing, TLS handling, or performance will not be addressed.
- **No Kubernetes compatibility updates.** As Kubernetes releases new versions, ingress-nginx will not be updated to maintain compatibility. Eventually it will break.

Existing deployments will continue to function — nothing stops working on day one. But the clock is ticking, and running unpatched, unmaintained infrastructure in production is a risk that compounds over time.

---

## Understanding the Kubernetes Ingress API vs Gateway API

Before looking at alternatives, it helps to understand what is actually changing at the API level.

### The Old Way: Ingress API

The `Ingress` resource has been in Kubernetes since the early days. It is simple but limited:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  annotations:
    # Controller-specific annotations — not portable
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/rate-limit: "100"
spec:
  tls:
    - hosts: [myapp.example.com]
      secretName: myapp-tls
  rules:
    - host: myapp.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: myapp-svc
                port:
                  number: 80
```

The problem: those `nginx.ingress.kubernetes.io/` annotations only work with ingress-nginx. Switch to a different controller and you rewrite all your annotations. The Ingress API was never designed to be portable across implementations.

### The New Way: Gateway API

The Kubernetes Gateway API is the official successor. It is more expressive, role-oriented, and portable across implementations:

```yaml
# GatewayClass — defines the controller implementation
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: traefik
spec:
  controllerName: traefik.io/gateway-controller

---
# Gateway — defines the listener (replaces the Ingress controller config)
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: main-gateway
  namespace: default
spec:
  gatewayClassName: traefik
  listeners:
    - name: https
      port: 443
      protocol: HTTPS
      tls:
        mode: Terminate
        certificateRefs:
          - name: myapp-tls

---
# HTTPRoute — defines the routing rules (replaces Ingress rules)
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: myapp-route
spec:
  parentRefs:
    - name: main-gateway
  hostnames:
    - myapp.example.com
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: myapp-svc
          port: 80
```

The Gateway API separates concerns cleanly:
- **GatewayClass** — which controller handles this (set by cluster admins)
- **Gateway** — what ports and protocols to listen on (set by platform teams)
- **HTTPRoute** — where to send traffic (set by application teams)

This role-based separation is a significant improvement over the single Ingress resource that tried to do everything.

---

## Your Migration Options

### Option 1: Kubernetes Gateway API with Traefik

Traefik has first-class Gateway API support and is one of the most popular ingress-nginx replacements. If you are already using Traefik's IngressRoute CRD, migrating to the Gateway API is straightforward.

```bash
# Install Traefik with Gateway API support
helm repo add traefik https://traefik.github.io/charts
helm install traefik traefik/traefik \
  --set experimental.kubernetesGateway.enabled=true
```

Traefik handles automatic SSL via Let's Encrypt, has a built-in dashboard, exposes Prometheus metrics, and supports the full Gateway API spec. It is the most feature-complete drop-in replacement for ingress-nginx.

**Best for:** Teams that want a familiar experience with better maintainability and Gateway API support.

### Option 2: Cilium Gateway API

Cilium is a eBPF-based networking solution that has added Gateway API support. If you are already using Cilium for your cluster networking (CNI), you can use it as your ingress controller too — eliminating a separate component entirely.

```yaml
# Cilium GatewayClass
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: cilium
spec:
  controllerName: io.cilium/gateway-controller
```

Cilium's eBPF-based approach means lower overhead and better observability compared to traditional proxy-based controllers.

**Best for:** Teams already running Cilium as their CNI who want to consolidate components.

### Option 3: Envoy Gateway

Envoy Gateway is a Kubernetes-native implementation of the Gateway API built on top of Envoy Proxy. It is backed by the CNCF and has strong community support.

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm \
  --version v1.0.0 \
  -n envoy-gateway-system \
  --create-namespace
```

Envoy is the same proxy that powers Istio and many service meshes, so if you are heading toward a service mesh architecture, Envoy Gateway is a natural stepping stone.

**Best for:** Teams planning to adopt a service mesh, or those who want CNCF-backed infrastructure.

### Option 4: Traefik IngressRoute (Non-Gateway API)

If you are not ready to migrate to the Gateway API yet, Traefik's own `IngressRoute` CRD is a stable, well-maintained alternative that works today without requiring the Gateway API migration:

```yaml
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: myapp-route
spec:
  entryPoints:
    - websecure
  routes:
    - match: Host(`myapp.example.com`)
      kind: Rule
      services:
        - name: myapp-svc
          port: 80
  tls:
    certResolver: letsencrypt
```

This is the fastest migration path — swap ingress-nginx for Traefik and convert your Ingress resources to IngressRoute. You can migrate to the Gateway API later at your own pace.

**Best for:** Teams that need to move quickly and want a proven, low-risk migration.

---

## Migration Comparison

| Controller | Gateway API | Auto SSL | eBPF | Dashboard | Best For |
|---|---|---|---|---|---|
| Traefik | Yes | Yes (built-in) | No | Yes | Most teams, easiest migration |
| Cilium | Yes | Via cert-manager | Yes | Yes | Teams already on Cilium CNI |
| Envoy Gateway | Yes | Via cert-manager | No | Limited | Service mesh path, CNCF alignment |
| HAProxy | Partial | Via cert-manager | No | Yes | High-performance, TCP/UDP routing |

---

## Step-by-Step: Migrating from ingress-nginx to Traefik

### Step 1: Install Traefik alongside ingress-nginx

Do not remove ingress-nginx first. Run both controllers in parallel during migration.

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update

helm install traefik traefik/traefik \
  --namespace traefik \
  --create-namespace \
  --set ingressClass.enabled=true \
  --set ingressClass.isDefaultClass=false
```

Setting `isDefaultClass=false` means existing Ingress resources still use ingress-nginx. You migrate services one at a time.

### Step 2: Migrate one service at a time

For each service, create a Traefik IngressRoute and test it before removing the old Ingress:

```yaml
# Old ingress-nginx Ingress
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  annotations:
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  rules:
    - host: myapp.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: myapp-svc
                port:
                  number: 80

---
# New Traefik IngressRoute
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: myapp-route
spec:
  entryPoints:
    - websecure
  routes:
    - match: Host(`myapp.example.com`)
      kind: Rule
      services:
        - name: myapp-svc
          port: 80
  tls:
    certResolver: letsencrypt
```

### Step 3: Update DNS and validate

Point a test subdomain at the Traefik load balancer, validate routing and SSL, then cut over the main domain.

### Step 4: Remove ingress-nginx

Once all services are migrated and validated:

```bash
helm uninstall ingress-nginx -n ingress-nginx
kubectl delete namespace ingress-nginx
```

---

## What About cert-manager?

If you are using cert-manager with ingress-nginx for SSL, you have two options:

1. **Keep cert-manager** — it works with all Gateway API implementations. Just update your Certificate and Issuer resources to reference the new ingress class or gateway.
2. **Drop cert-manager** — if you switch to Traefik, it handles SSL natively via its built-in ACME client. No cert-manager needed.

---

## Key Takeaways

- The ingress-nginx *controller* is retired as of March 2026 — not NGINX the web server
- After EOL: no security patches, no bug fixes, no Kubernetes compatibility updates
- The Kubernetes Gateway API is the official long-term replacement for the Ingress API
- Traefik is the most practical migration path for most teams — Gateway API support, built-in SSL, active maintenance
- Cilium is the best choice if you are already using it as your CNI
- You can run ingress-nginx and a new controller in parallel during migration — no big bang cutover required

---

## Conclusion

The retirement of ingress-nginx is a forcing function the Kubernetes community needed. The Ingress API was always a stopgap — annotation-heavy, non-portable, and limited in what it could express. The Gateway API is a proper replacement, and the ecosystem around it has matured significantly.

If you are still running ingress-nginx, the time to migrate is now — not because your cluster will break tomorrow, but because every month you wait is another month of unpatched security exposure on a critical piece of your infrastructure.

The good news: the migration is well-documented, the alternatives are mature, and you can do it incrementally without any downtime.

---

## Resources

- [Official ingress-nginx Retirement Announcement](https://www.kubernetes.dev/blog/2025/11/12/ingress-nginx-retirement/)
- [Kubernetes Gateway API Documentation](https://gateway-api.sigs.k8s.io/)
- [Traefik Gateway API Guide](https://doc.traefik.io/traefik/routing/providers/kubernetes-gateway/)
- [Cilium Gateway API](https://docs.cilium.io/en/stable/network/servicemesh/gateway-api/gateway-api/)
- [Envoy Gateway](https://gateway.envoyproxy.io/)
- [Kubernetes Ingress to Gateway API Migration Guide](https://gateway-api.sigs.k8s.io/guides/migrating-from-ingress/)
