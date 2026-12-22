# Architecture

Two diagrams. The first is what I am building now, in the study blocks. The second is where the lab is heading afterwards. Dashed boxes are not built yet.

## Study lab (building now)

Everything runs on one laptop. The routers and the Kubernetes nodes are VMware VMs, the BGP practice labs run in containers on WSL2, and one lab AWS account holds the cloud side.

```mermaid
flowchart TB
    subgraph laptop["Laptop - Windows host, 64GB RAM"]
        subgraph wsl["WSL2 - Ubuntu, capped at 8GB"]
            admin["Admin shell<br/>Ansible, Terraform, kubectl, Python, bash"]
            clab["containerlab<br/>FRR routers for the BGP labs"]
        end

        subgraph vmw["VMware Workstation Pro"]
            nat["VMware NAT network<br/>internet out"]
            studyvm["study-vm<br/>namespaces, cgroups, runc"]
            zabbix["Zabbix server<br/>one small VM"]

            subgraph site1["Site 1 network - 10.1.0.0/24"]
                edge["s1-edge<br/>FRR router and gateway<br/>AS 65001"]
                nodes["s1-node1, 2, 3<br/>kubeadm cluster, Calico<br/>AS 65011"]
                mon["Prometheus, Grafana,<br/>BGP exporter in the cluster"]
            end
        end
    end

    subgraph aws["Lab AWS account - Terraform, destroyed after each session"]
        vgw["Virtual private gateway"]
        vpc["VPC<br/>test instance, load balancer"]
    end

    admin -- "SSH and kubectl,<br/>routed through the edge" --> edge
    edge -- "internet out" --> nat
    edge <-- "BGP: service routes" --> nodes
    nodes --- mon
    edge <-- "IPsec tunnel + BGP" --> vgw
    vgw --- vpc
    zabbix -. "SNMP and agent checks" .-> edge
    zabbix -. "agent checks" .-> nodes
    mon -. "scrapes" .-> edge
```

What each part is for:

| Part | Used for |
|---|---|
| `study-vm` | Linux under a container: namespaces, cgroups, a runtime |
| `s1-edge` | The cluster's gateway, the BGP router, and the IPsec endpoint to AWS |
| Three nodes | A kubeadm cluster with Calico, upgraded and broken on purpose |
| containerlab on WSL2 | BGP practice that doesn't need a full VM |
| Prometheus, Grafana, exporter | Metrics, dashboards, and alerts for nodes and BGP state |
| Zabbix server | A second monitoring tool, compared with Prometheus on the same fault |
| Lab AWS account | VPC, VPN, a load balancer and autoscaling, all in Terraform |

## Where it is heading

A second site, a simulated provider router, a database with a replica, staging and production, and GitOps. This waits until the study blocks are done.

```mermaid
flowchart TB
    clients(["Test clients"])
    wan["WAN router - FRR<br/>AS 65000, simulated provider"]

    subgraph s1["Site 1 - primary - AS 65001"]
        e1["Edge router - FRR"]
        k1["Cluster, 3 nodes, Calico<br/>website, database, staging,<br/>Argo CD, monitoring"]
    end

    subgraph s2["Site 2 - standby - AS 65002"]
        e2["Edge router - FRR"]
        k2["Cluster, 3 nodes, Calico<br/>website, database replica"]
    end

    aws["AWS<br/>VPC over IPsec and BGP,<br/>S3 for backups"]

    clients --> wan
    wan <-- "eBGP + BFD" --> e1
    wan <-- "eBGP + BFD" --> e2
    e1 <-- "BGP" --> k1
    e2 <-- "BGP" --> k2
    e1 <-- "IPsec + BGP" --> aws
    k1 -. "replication" .-> k2
    k1 -. "backups over HTTPS" .-> aws

    classDef later stroke-dasharray: 5 5
    class wan,s2,e2,k2 later
```
