# homelab-gitops

Dépôt GitOps (Argo CD + Traefik) du homelab.

## Mealie — `https://mealie.jmz01.org`

```
bootstrap/root-app.yaml   # app-of-apps Argo CD (à appliquer une fois)
apps/mealie.yaml          # Application Argo CD
workloads/mealie/         # Deployment, PVC 5 Gi (SQLite), Service, IngressRoute Traefik
```

### Avant de synchroniser

1. **DNS Cloudflare** (zone `jmz01.org` → DNS → Records → Add record) :
   `CNAME` `mealie` → `homeassistant.jmz01.org`, même statut de proxy
   (nuage orange ou gris) que l'enregistrement `homeassistant`.
   Si l'accès passe par un **Cloudflare Tunnel**, ajouter plutôt un
   *Public hostname* `mealie.jmz01.org` → `https://<traefik>:443` dans le tunnel.
2. **Cert resolver Traefik** : l'IngressRoute utilise `certResolver: letsencrypt` ;
   adapter si ton resolver porte un autre nom.
3. **StorageClass** : le PVC utilise la classe par défaut du cluster.

### Déploiement

```sh
kubectl apply -n argocd -f bootstrap/root-app.yaml
```

Argo CD suit la branche `main`.

### Premier accès

`changeme@example.com` / `MyPassword` — à changer immédiatement
(l'inscription publique est désactivée).
