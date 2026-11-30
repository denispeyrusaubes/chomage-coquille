# chomage : dépôt de l'équipe applicative

Tout ce qui concerne l'application est ici, et l'équipe y écrit librement. Le socle (namespace, SecretStore,
ServiceAccount, flux sortants) est fourni par la plateforme et ne se modifie pas depuis ce dépôt.

## Structure

```
releases/
└── <nom-de-la-release>/
    ├── helm-chart.yaml     chart à déployer : name, repository (oci://...), version
    ├── values.yaml         configuration
    └── values-image.yaml   image (repository, tag)
```

Chaque dossier de `releases/` donne une Application Argo CD nommée `chomage-<nom-de-la-release>`. Un dossier
ajouté crée l'Application, un dossier supprimé la retire (les ressources déployées restent). Un dépôt sans dossier
ne déploie rien.

## Le chart

Le chart, son registre et sa version se désignent dans `helm-chart.yaml`. Le registre doit être l'un de ceux que la
plateforme autorise pour chomage ; sinon l'Application est refusée (`InvalidSpecError`). Un chart peut aussi vivre
dans ce dépôt, mais il ne peut pas rendre d'objet du socle (Secret, SecretStore, NetworkPolicy, ResourceQuota,
RoleBinding) ni de ressource de portée cluster.

## Secrets

Les ExternalSecret référencent le SecretStore `vault` du namespace `chomage`, fourni par la plateforme. Ne
pas créer de SecretStore ici.

## Exemple de `helm-chart.yaml`

Voir `exemple/helm-chart.yaml` (hors de `releases/`, donc sans effet).
