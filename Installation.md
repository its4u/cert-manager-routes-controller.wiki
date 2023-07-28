# Installation and upgrade

## Kill two birds with one stone

1. Make sure that the chart repositpory is installed and up-to-date
```
helm repo add its4u-cm https://its4u.github.io/cert-manager-routes-controller
helm repo update
```

2. Kill these birds!

- In the default `cert-manager` namespace:

```
helm upgrade --install cert-manager-routes-controller its4u-cm/cert-manager-routes-controller
```

- In a custom `<CUSTOM_NS_NAME>` namespace:

```
helm upgrade --install cert-manager-routes-controller its4u-cm/cert-manager-routes-controller \
    --set cert_manager_namespace=<CUSTOM_NS_NAME>
```


## Helm install

1. Add the chart repository

```
helm repo add its4u-cm https://its4u.github.io/cert-manager-routes-controller
```

2. Install the controller

- In the default `cert-manager` namespace:

```
helm install cert-manager-routes-controller its4u-cm/cert-manager-routes-controller
```

- In a custom `<CUSTOM_NS_NAME>` namespace:

```
helm install cert-manager-routes-controller its4u-cm/cert-manager-routes-controller \
    --set cert_manager_namespace=<CUSTOM_NS_NAME>
```

----

## Helm upgrade 

1. Update your charts repositories

```
helm repo update
```

2. Upgrade the controller

- In the default `cert-manager` namespace:

```
helm upgrade cert-manager-routes-controller its4u-cm/cert-manager-routes-controller
```

- In a custom `<CUSTOM_NS_NAME>` namespace:

```
helm upgrade cert-manager-routes-controller its4u-cm/cert-manager-routes-controller \
    --set cert_manager_namespace=<CUSTOM_NS_NAME>
```
