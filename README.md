# Azure Databricks GPU Compute

### Reference Guide & Step-by-Step: On-Demand Capacity Reservation (ODCR) Options

> **⚠️ Important: ODCR for Azure Databricks classic clusters. How the backend VMs behave**
>
> Databricks launches the cluster's VMs for you, so the supported path is to set `capacity_reservation_group` on the cluster or pool (Clusters/Instance Pools API or SDK) and **restart**. The Azure rules for the backend VMs still decide how disruptive a change is:
>
> - **Zonal VMs:** can be attached to a Capacity Reservation Group with the CLI (`az vm update --capacity-reservation-group ...`) **without deallocation**.
> - **Regional VMs:** must be reallocated (deallocate, associate, start) or re-created. That means an outage and a risk of not getting capacity back, which can disrupt business tasks if the region has **no spare quota**.
> - **If additional quota is available**, bring new capacity up alongside the old (for example a new cluster with the CRG) and **swap smoothly after validating with the business**.
>
> 📖 Read the full walkthrough: **[Using ODCR with Azure Databricks Classic Clusters: Steps, Backend VM Behavior and a Safe Cutover](blog/odcr-databricks-classic-clusters.md)**

---

## Overview

This guide covers Azure Databricks GPU compute options, supported GPU families, and practical ODCR usage in Azure.

---

## 1. Supported GPU Instance Families

Azure Databricks supports the following GPU instance families. Choose based on training vs. inference needs, memory requirements, and region availability.

📖 Reference: [GPU-enabled compute — Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/compute/gpu)

| Family | GPU | Example SKUs |
|---|---|---|
| NCads_H100_v5 | NVIDIA H100 NVL | NC40ads_H100_v5, NC80adis_H100_v5 |
| NC_A100_v4 | NVIDIA A100 PCIe | NC24ads_A100_v4, NC48ads_A100_v4, NC96ads_A100_v4 |
| NDasrA100_v4 | NVIDIA A100 40GB | ND96asr_v4 |
| NDisrH100_v5 | NVIDIA H100 80GB | ND96isr_H100_v5 |
| NVadsA10_v5 | NVIDIA A10 | NV36ads_A10_v5, NV72ads_A10_v5 |
| NCasT4_v3 | NVIDIA T4 | NC4as_T4_v3, NC8as_T4_v3, NC16as_T4_v3, NC64as_T4_v3 |
| NC_v3 *(deprecating 2025)* | NVIDIA V100 | NC6s_v3, NC12s_v3, NC24s_v3 |

---

## 2. Step-by-Step: Creating a GPU-Enabled Cluster

1. Open Databricks workspace and go to **Compute > Create Compute**.
2. Select **Machine Learning** runtime.
3. Disable **Photon Acceleration** (not supported on GPU instances).
4. Choose a GPU worker type from Section 1.
5. Optional: enable **Single node** for lightweight testing.
6. Click **Create Compute**.

> **Using the Clusters API instead of UI?**
> If `kind = CLASSIC_PREVIEW`, set `"use_ml_runtime": true`. Otherwise set `"spark_version"` to a GPU runtime such as `15.4.x-gpu-ml-scala2.12`.

📖 Reference: [Databricks Clusters API — create](https://docs.databricks.com/api/workspace/clusters/create)

---

## 3. ODCR and Databricks: Attaching a Capacity Reservation Group

> **✅ Supported, with constraints**
> Classic Azure Databricks compute **can** launch against an Azure Capacity Reservation Group (CRG) by setting `azure_attributes.capacity_reservation_group` to the CRG resource ID. The field is available **only through the Clusters/Instance Pools API and the Databricks SDKs**. It is **not** in the compute UI.[^1][^2]

Requirements and limitations:[^1][^2]

- **VNet-injected workspace only.** Workspaces on the default Databricks-managed VNet cannot use a CRG.
- **On-demand only.** Set `"availability": "ON_DEMAND_AZURE"`. Spot and serverless are not eligible.
- **Same region** as the workspace, and a **matching VM size** (driver and workers) to the reservation.
- **Sufficient subscription quota** for the SKU and core count. Quota and capacity are separate checks.
- **RBAC:** grant the `databricks-login-prod` Enterprise Application these actions on the CRG:
  - `Microsoft.Compute/capacityReservationGroups/read`
  - `Microsoft.Compute/capacityReservationGroups/deploy/action`
  - `Microsoft.Compute/capacityReservationGroups/capacityReservations/read`
  - `Microsoft.Compute/capacityReservationGroups/capacityReservations/deploy/action`

Example cluster fragment (use your reserved SKU for `node_type_id`; this example uses an NC-series GPU SKU):

```json
{
  "node_type_id": "Standard_NC24ads_A100_v4",
  "azure_attributes": {
    "availability": "ON_DEMAND_AZURE",
    "capacity_reservation_group": "/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Compute/capacityReservationGroups/<crg-name>"
  }
}
```

For instance pools, set the same `capacity_reservation_group` field in the pool's `azure_attributes`. **Omitting it when editing a pool silently clears it.**[^1]

📦 **Infrastructure-as-code:** see the [Terraform example for a single-node GPU cluster with ODCR](examples/databricks-single-node-gpu-odcr-terraform-example.md) (illustrative, not deployment-ready).

Practical implications:

- **Verify the cluster actually draws on the reservation.** Creating a reservation proves Azure set capacity aside, not that Databricks is using it. Start a cluster and confirm the reservation's allocated instances rose by the expected node count. If it stays at zero, the usual causes are a VM size mismatch, availability not set to `ON_DEMAND_AZURE`, a Databricks-managed VNet, or missing RBAC actions.[^1]
- **Idle reservations bill at the full VM rate.** Auto-termination stops DBU and VM charges for the cluster, but the reserved capacity keeps billing.[^1]
- Prioritize quota + SKU availability + policy readiness for GPU families in target regions.
- Use ODCR for capacity assurance and Reserved Instances / Savings Plans for pricing. They solve different problems.[^1]
- If the workspace cannot use VNet injection, or you need spot or serverless, a CRG is not an option. Use the Azure IaaS pattern (VM/VMSS) when you need a CRG-pinned deployment outside Databricks.

> **Correction note:** An earlier revision of this guide stated that managed Databricks clusters expose no CRG setting. That was incorrect. The Azure Databricks compute configuration reference and the Azure Databricks capacity guidance cited below document `capacity_reservation_group`.

[^1]: Rafia Aqil and Microsoft Cloud Architects, "Learn What to Do When You Hit Capacity in Azure Databricks!", *Analytics on Azure Blog*, Microsoft Community Hub, published Sep 1, 2026, updated Sep 18, 2026. <https://techcommunity.microsoft.com/blog/analyticsonazure/learn-what-to-do-when-you-hit-capacity-in-azure-databricks/4550550>
[^2]: Microsoft Learn, "Compute configuration reference — Azure capacity reservation group", Azure Databricks. <https://learn.microsoft.com/en-us/azure/databricks/compute/configure#azure-capacity-reservation-group>

📖 References:
- [Learn What to Do When You Hit Capacity in Azure Databricks! — Microsoft Community Hub](https://techcommunity.microsoft.com/blog/analyticsonazure/learn-what-to-do-when-you-hit-capacity-in-azure-databricks/4550550)
- [Azure capacity reservation group — Azure Databricks compute configuration](https://learn.microsoft.com/en-us/azure/databricks/compute/configure#azure-capacity-reservation-group)
- [On-demand Capacity Reservation — overview](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-overview)
- [Demystifying On-Demand Capacity Reservations](https://techcommunity.microsoft.com/blog/azureinfrastructureblog/demystifying-on-demand-capacity-reservations/4504806)
- [Associate a VM with a Capacity Reservation Group](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-associate-vm)
- [Associate a VM Scale Set with a Capacity Reservation Group](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-associate-virtual-machine-scale-set)
- [Databricks Cluster Create API reference](https://docs.databricks.com/api/workspace/clusters/create)

---

## 4. Step-by-Step: Checking Regional SKU Availability, Quota, and Policy Risk

1. Authenticate:
   ```bash
   az login
   ```
2. Check SKU availability in the target region:
   ```bash
   az vm list-skus --location eastus --size Standard_NC24ads --output table
   ```
3. Check current NC quota usage:
   ```bash
   az vm list-usage --location eastus \
     --query "[?contains(localName,'NC')]" -o table
   ```
4. If limits are low/zero, request quota increase in Azure Portal (**Help + Support > New support request > Service and subscription limits**).
5. Confirm there is no denying policy for the target SKU in your management-group/subscription policy assignments.

📖 References:
- [Azure subscription and service limits, quotas, and constraints](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits)
- [Quickstart: Request a quota increase in the Azure portal](https://learn.microsoft.com/en-us/azure/quotas/quickstart-increase-quota-portal)

---

## 5. Step-by-Step: Creating and Using ODCR (Azure VM Path)

Example uses `Standard_NC24ads_A100_v4` in East US.

1. Create (or reuse) a resource group:
   ```bash
   az group create -n rg-gpu-reservations -l eastus
   ```
2. Create a Capacity Reservation Group (single or multi-zone):
   ```bash
   az capacity reservation group create \
     -n crg-a100-eastus -g rg-gpu-reservations -l eastus \
     --zones 1 2 3
   ```
3. Create reservation capacity per zone (reservation itself is single-zone):
   ```bash
   az capacity reservation create \
     -n cr-a100-z1 -g rg-gpu-reservations \
     --capacity-reservation-group crg-a100-eastus \
     --sku Standard_NC24ads_A100_v4 --capacity 2 --zone 1
   ```
4. Create a VM and associate CRG at creation time:
   ```bash
   az vm create \
     -g rg-gpu-reservations -n vm-a100-test-01 \
     --image Ubuntu2204 --size Standard_NC24ads_A100_v4 --zone 1 \
     --admin-username azureuser --generate-ssh-keys \
     --capacity-reservation-group crg-a100-eastus \
     --tags Purpose=ODCR-Test Owner=TeamX \
     --v-cpus-per-core 1
   ```
5. Associate an **existing VM** to CRG:
   ```bash
   az vm update \
     -g <existing-vm-rg> -n <existing-vm-name> \
     --capacity-reservation-group crg-a100-eastus
   ```
6. Add/update metadata tags on an existing VM:
   ```bash
   az resource tag \
     --resource-group <existing-vm-rg> \
     --name <existing-vm-name> \
     --resource-type "Microsoft.Compute/virtualMachines" \
     --tags Purpose=ODCR-Test Owner=TeamX Environment=Test
   ```
7. Set/update threads-per-core on an existing VM:
   ```bash
   az vm update \
     -g <existing-vm-rg> -n <existing-vm-name> \
     --v-cpus-per-core 1
   ```

> **Threads-per-core note:** `--v-cpus-per-core 1` disables hyper-threading on supported SKUs. Default is typically 2 threads per physical core.
>
> **Compatibility note:** VM region, zone, and size must match a valid reservation in the target CRG.
>
> **Databricks note:** The VM/VMSS CRG association commands in this section apply to Azure IaaS resources. To use a CRG with classic Databricks compute, set `capacity_reservation_group` through the Clusters/Instance Pools API instead (see [Section 3](#3-odcr-and-databricks-attaching-a-capacity-reservation-group)). Serverless compute cannot use a CRG.

📖 References:
- [Create a Capacity Reservation Group](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-create)
- [Associate a VM with a Capacity Reservation Group](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-associate-vm)

---

## 6. ODCR Behavior Examples for Existing VMs

The following examples are for supported Azure VM and VM Scale Set scenarios. For Databricks classic compute, attach the CRG as described in [Section 3](#3-odcr-and-databricks-attaching-a-capacity-reservation-group); the reservation behavior below (quota vs. capacity, overallocation) applies to both.

### Quota, Reserved Instances, and capacity are different

| Condition | Expected behavior |
|---|---|
| You have enough GPU quota, but Azure has no matching physical capacity | The VM or reservation creation can still fail with an allocation failure. Quota is permission to use cores; it is not reserved hardware. |
| You have a Reserved Instance or Savings Plan | The purchase can provide a discount, but it does not guarantee a hypervisor slot or improve VM startup capacity. |
| A matching ODCR is successfully created and associated | The matching VM has access to the reserved capacity represented by that reservation. |
| A VM is already running, but the reservation has zero allocated instances | Associating the VM can establish the CRG relationship, but the VM is not yet protected until the reservation has enough allocated capacity. |

### Prefer bringing VMs online before reserving during capacity pressure

When matching capacity is constrained, a reservation-first approach can fail because Azure must find unused capacity while creating the reservation. For existing VMs that are already running, the Microsoft Community Hub guidance describes a lower-risk sequence:

1. **Create the CRG and reservation with capacity `0`.**
   - This creates the reservation metadata without asking Azure to allocate new hardware.
2. **Associate the running VM with the CRG.**
   - A running zonal VM normally receives the association immediately without disruption.
   - A running regional VM must be stopped and restarted for the association to take effect.
3. **Increase the reservation capacity to cover the running VM.**
   - Azure can use the existing VM allocation instead of first finding an unused slot.
4. **Verify that allocated reservation capacity is not lower than the number of associated VMs that must be protected.**
   - Overallocated CRGs serve matching VM starts on a first-come, first-served basis; not every associated VM is guaranteed a slot.

Example:

1. Create a reservation for four `Standard_NC16as_T4_v3` instances with capacity `0`.
2. Associate four matching zonal VMs that are already running.
3. Increase the reservation capacity from `0` to `4`.
4. Confirm that all four VMs match the reservation's region, zone, and SKU and that no VM must rely on a lower reservation capacity.

> **Behavioral caveat:** A regional VM must be restarted for a newly applied ODCR association to become active. A zonal VM receives the update immediately, although infrastructure-as-code provider behavior can differ; validate the planned stop/start behavior in your deployment tool before applying the change.

### ODCR retry behavior

If a reservation request fails because capacity is unavailable:

1. Confirm quota and policy are not the blocker.
2. Retry outside peak business hours for the target region.
3. Try another supported zone, GPU SKU, or region.
4. Consider bounded automation that retries at intervals, because availability can change over time.
5. Use Azure Support for diagnosis when the failure is not clearly attributable to capacity, quota, or policy.

> A support request provides visibility and troubleshooting, but support cannot create physical capacity where none exists.

📖 Reference: [Demystifying On-Demand Capacity Reservations](https://techcommunity.microsoft.com/blog/azureinfrastructureblog/demystifying-on-demand-capacity-reservations/4504806)

---

## 7. Validated CLI Findings from This Environment

- CRG + reservation + VM association flow was validated successfully with a test VM (`Standard_F1as_v7`) in Central US.
- NC-series CR-capable SKUs were discoverable, but test deployment was blocked by:
  - zero NC family quota in tested region/family
  - management-group deny policy for VM SKU governance

Use this as a reminder to validate **quota + policy** before ODCR execution for GPU SKUs.

---

## 8. Recommended Next Steps

- Confirm target region(s) and GPU SKU(s) for workload.
- Run SKU availability + quota checks in each target region.
- Check policy constraints on target SKU families.
- Confirm the workspace is VNet-injected if you plan to attach a CRG to Databricks compute.
- Proceed with compute creation if quota/policy are clear, then verify the cluster draws on the reservation.
- If blocked, request quota increase and engage governance/support as needed.

---

## References

| Topic | Link |
|---|---|
| Using ODCR with Azure Databricks classic clusters: steps, backend VM behavior, safe cutover (this repo) | [blog/odcr-databricks-classic-clusters.md](blog/odcr-databricks-classic-clusters.md) |
| Terraform example: single-node GPU cluster with ODCR (this repo) | [examples/databricks-single-node-gpu-odcr-terraform-example.md](examples/databricks-single-node-gpu-odcr-terraform-example.md) |
| GPU-enabled compute — Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/compute/gpu |
| Databricks Clusters API — create | https://docs.databricks.com/api/workspace/clusters/create |
| Learn What to Do When You Hit Capacity in Azure Databricks! (Microsoft Community Hub, Sep 2026) | https://techcommunity.microsoft.com/blog/analyticsonazure/learn-what-to-do-when-you-hit-capacity-in-azure-databricks/4550550 |
| Compute configuration reference — Azure capacity reservation group | https://learn.microsoft.com/en-us/azure/databricks/compute/configure#azure-capacity-reservation-group |
| On-demand Capacity Reservation — overview | https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-overview |
| Demystifying On-Demand Capacity Reservations | https://techcommunity.microsoft.com/blog/azureinfrastructureblog/demystifying-on-demand-capacity-reservations/4504806 |
| Create a Capacity Reservation Group | https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-create |
| Associate a VM with a Capacity Reservation Group | https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-associate-vm |
| Associate a VM Scale Set with a Capacity Reservation Group | https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-associate-virtual-machine-scale-set |
| Azure subscription and service limits, quotas, and constraints | https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits |
| Quickstart: Request a quota increase in the Azure portal | https://learn.microsoft.com/en-us/azure/quotas/quickstart-increase-quota-portal |

---

*Sources: Microsoft Learn Azure Databricks and Azure VM capacity reservation documentation, the Microsoft Community Hub "Learn What to Do When You Hit Capacity in Azure Databricks!" blog (Sep 2026), plus CLI validation in this subscription.*
