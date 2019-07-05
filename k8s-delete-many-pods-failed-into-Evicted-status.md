    kubectl --all-namespaces delete $(kubectl --all-namespaces get pod  --field-selector=status.phase=Failed -o name)
