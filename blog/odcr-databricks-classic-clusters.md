# Using ODCR with Azure Databricks Classic Clusters: Steps, Backend VM Behavior and a Safe Cutover

*Naga · December 11, 2026 · Part of the [Azure Databricks GPU + ODCR guide](../README.md)*

You need guaranteed capacity for an Azure Databricks **classic** cluster (GPU or otherwise), and you want to use an Azure On-Demand Capacity Reservation (ODCR). This post walks through the Databricks steps, explains what happens to the **backend Azure VMs**, and gives you a cutover plan that won't surprise the business.

> **⚠️ Important: how existing VMs behave behind the scenes**
>
> Databricks launches the cluster's VMs for you. They are the *backend* of the classic cluster, and you don't retrofit them yourself. It still helps to know the Azure rules, because they decide how disruptive a change can be:
>
> - **Zonal VMs** can be attached to a Capacity Reservation Group (CRG) with the Azure CLI **without deallocation**.
> - **Regional VMs** must be **reallocated** (deallocate, associate, start), or re-created. That is an outage, and the VM must win capacity again, which can disrupt business tasks if the region has no additional quota.
> - **If additional quota is available**, bring the new capacity up alongside the old and **swap smoothly after validating with the business**.
>
> **For Databricks, the supported path is to set `capacity_reservation_group` on the cluster or pool, then restart.** The restart replaces the backend VMs with ones launched against the reservation. Plan it like a re-creation, not an in-place tweak.

## TL;DR

1. Create a CRG and reservation in the **same region** as the workspace, for the **exact VM SKU** the cluster uses.
2. Grant the `databricks-login-prod` Enterprise Application four RBAC actions on the CRG.
3. Set `azure_attributes.capacity_reservation_group` (with `ON_DEMAND_AZURE`) through the **Clusters/Instance Pools API or SDK**. It isn't in the compute UI.
4. **Restart** the cluster so new nodes launch against the reservation.
5. **Verify** the reservation's allocated instances rose. Don't assume.

## Prerequisites

| Requirement | Why |
|---|---|
| **VNet-injected workspace** | Workspaces on the default Databricks-managed VNet can't use a CRG |
| **On-demand availability** (`ON_DEMAND_AZURE`) | Spot and serverless aren't eligible |
| **Same region** as the workspace | A CRG is regional |
| **Matching VM SKU** (driver and workers) | Otherwise the cluster won't draw from the reservation |
| **Enough subscription quota** | Quota and capacity are separate checks, and reserved capacity counts against your vCPU quota |

## Step 1: Create the CRG and reservation

```bash
az group create -l eastus -g myResourceGroup

az capacity reservation group create \
  -n myCapacityReservationGroup -l eastus -g myResourceGroup --zones 1 2 3

az capacity reservation create \
  -c myCapacityReservationGroup -n myCapacityReservation \
  -l eastus -g myResourceGroup --sku Standard_NC24ads_A100_v4 --capacity 2 --zone 1
```

Use the SKU your cluster uses. Reserve enough instances for the driver plus the workers you need.

**Zonal or regional backend?** The VMs Databricks launches live in the workspace's managed resource group. Look at them, and match your CRG and reservation to what you see:

```bash
az vm list -g <databricks-managed-resource-group> \
  --query "[].{name:name, size:hardwareProfile.vmSize, zones:zones}" -o table
```

An empty `zones` value means the VM is regional. The Clusters API doesn't document an Azure zone setting you can use to steer placement, so confirm the zone strategy with your Databricks or Microsoft account team before you commit to a large reservation. A small test reservation is a cheap way to confirm it (see Step 5).

## Step 2: Grant RBAC to Databricks

On the CRG resource, go to **Access control (IAM)** and add these actions for the **`databricks-login-prod`** Enterprise Application:

- `Microsoft.Compute/capacityReservationGroups/read`
- `Microsoft.Compute/capacityReservationGroups/deploy/action`
- `Microsoft.Compute/capacityReservationGroups/capacityReservations/read`
- `Microsoft.Compute/capacityReservationGroups/capacityReservations/deploy/action`

## Step 3: Attach the CRG to the cluster

Use the Clusters API, the Databricks CLI or the SDK. The portal UI doesn't expose this field.

```json
{
  "cluster_name": "gpu-odcr-cluster",
  "spark_version": "15.4.x-gpu-ml-scala2.12",
  "node_type_id": "Standard_NC24ads_A100_v4",
  "num_workers": 1,
  "azure_attributes": {
    "availability": "ON_DEMAND_AZURE",
    "capacity_reservation_group": "/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Compute/capacityReservationGroups/<crg-name>"
  }
}
```

For an **existing** cluster, edit it with the full cluster specification plus the new `azure_attributes` block:

```bash
databricks clusters edit --json '{
  "cluster_id": "<existing-cluster-id>",
  "spark_version": "15.4.x-gpu-ml-scala2.12",
  "node_type_id": "Standard_NC24ads_A100_v4",
  "num_workers": 1,
  "azure_attributes": {
    "availability": "ON_DEMAND_AZURE",
    "capacity_reservation_group": "/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Compute/capacityReservationGroups/<crg-name>"
  }
}'
```

> Editing a running cluster's attributes requires a **restart**, which can disrupt users and jobs on it. Libraries and attached notebooks stay in place after the edit.[^2]

Want this enforced for everyone? Fix the attribute in a **cluster policy** so teams only launch against approved reservations. The [Terraform example](../examples/databricks-single-node-gpu-odcr-terraform-example.md) shows the pattern for a single-node GPU cluster.

## Step 4: Instance pools

Set the same `capacity_reservation_group` in the pool's `azure_attributes` through the Instance Pools API or SDK.

> ⚠️ If you **omit** the field when editing a pool, Databricks **clears** any CRG already configured on it. Always send the field on every pool edit.[^1][^3]

## Step 5: Verify the cluster is using the reservation

Creating the reservation proves Azure set capacity aside. It does **not** prove Databricks is drawing on it.

1. Start the cluster.
2. In the reservation's instance view, check that **allocated instances** rose by the expected node count.
3. If it stays at zero, the usual causes are:
   - VM size mismatch between the cluster and the reservation
   - Availability not set to `ON_DEMAND_AZURE`
   - A workspace on the Databricks-managed VNet
   - Missing RBAC actions on the CRG

## Choosing a cutover approach

Because the backend VMs are replaced when the cluster restarts, treat the change as a replacement of compute.

| Situation | Approach |
|---|---|
| Dev or test cluster, or an off-hours window | **Edit and restart** the existing cluster |
| Production cluster, no spare quota | **Edit and restart in an approved maintenance window**, with the reservation sized first and a rollback plan (restore the old cluster config) |
| Production cluster, additional quota available | **Blue/green:** clone to a new cluster with the CRG, validate with the business, then move jobs and users over and retire the old cluster |
| Instance pools | Update the pool with the CRG, and confirm new clusters allocate against the reservation |

**Blue/green in practice:**

1. Confirm quota covers the old and new compute at the same time, including the reservation.
2. Create the reservation, grant RBAC, and create the new cluster with the CRG.
3. Validate with the business: run representative jobs, check libraries and init scripts, and confirm the reservation's allocated count.
4. Repoint jobs, schedules and users to the new cluster in the agreed window.
5. Keep the old cluster for a rollback period, then terminate it and release the capacity.

## Cost and housekeeping

- **Idle reservations bill at the full VM rate.** Auto-termination stops the cluster's own charges, but the reserved capacity keeps billing.[^1]
- A reservation can sit behind a pool without being billed twice. If you already pay for minimum idle pool nodes in a constrained region, a reservation at comparable spend turns best-effort capacity into SLA-backed capacity.[^1]
- ODCR is about **capacity**. Reserved Instances and Savings Plans are about **price**. You can combine them.
- If the workload supports it, **serverless** removes the VM SKU dependency entirely.

## Checklist

- [ ] Workspace is **VNet-injected**
- [ ] CRG and reservation are in the workspace's **region**, for the **exact SKU**
- [ ] Reservation quantity covers the **driver plus workers**
- [ ] `databricks-login-prod` has the **four RBAC actions**
- [ ] Cluster or pool sets `ON_DEMAND_AZURE` and `capacity_reservation_group`
- [ ] Pool edits **include** the CRG field
- [ ] Cutover approach agreed with the business (restart window or blue/green)
- [ ] **Allocated instances verified** after the first start

## References

[^1]: Rafia Aqil and Microsoft Cloud Architects, "Learn What to Do When You Hit Capacity in Azure Databricks!", Microsoft Community Hub, Sep 2026. <https://techcommunity.microsoft.com/blog/analyticsonazure/learn-what-to-do-when-you-hit-capacity-in-azure-databricks/4550550>
[^2]: Microsoft Learn, "Manage compute: Edit a compute", Azure Databricks. <https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage>
[^3]: Microsoft Learn, "Compute configuration reference: Azure capacity reservation group" and "Pools", Azure Databricks. <https://learn.microsoft.com/en-us/azure/databricks/compute/configure#azure-capacity-reservation-group> · <https://learn.microsoft.com/en-us/azure/databricks/compute/pools>

Background on the Azure VM rules (zonal vs. regional): [Associate a VM to a capacity reservation group](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-associate-vm) · [Demystifying On-Demand Capacity Reservations](https://techcommunity.microsoft.com/blog/azureinfrastructureblog/demystifying-on-demand-capacity-reservations/4504806)
