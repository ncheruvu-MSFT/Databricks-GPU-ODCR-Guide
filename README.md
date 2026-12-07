# Azure Databricks GPU Compute

### Reference Guide & Step-by-Step: On-Demand Capacity Reservation (ODCR) Options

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

## 3. ODCR and Databricks: Important Caveat

> **⚠️ Key Limitation**
> Azure Databricks managed clusters do **not** expose a supported Capacity Reservation Group setting in cluster configuration/API. You cannot deterministically pin a managed Databricks cluster to a specific CRG the way you can with standalone VM/VMSS.

Practical implications:

- Use ODCR as regional/zonal capacity planning, not as guaranteed per-cluster pinning in managed Databricks.
- Prioritize quota + SKU availability + policy readiness for GPU families in target regions.
- If hard pinning to a specific CRG is mandatory, use Azure IaaS design patterns (VM/VMSS), not standard managed Databricks compute.

📖 References:
- [On-demand Capacity Reservation — overview](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-overview)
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
> **Databricks note:** VM/VMSS CRG association commands apply to Azure IaaS resources, not serverless/managed Databricks cluster pinning.

📖 References:
- [Create a Capacity Reservation Group](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-create)
- [Associate a VM with a Capacity Reservation Group](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-associate-vm)

---

## 6. Validated CLI Findings from This Environment

- CRG + reservation + VM association flow was validated successfully with a test VM (`Standard_F1as_v7`) in Central US.
- NC-series CR-capable SKUs were discoverable, but test deployment was blocked by:
  - zero NC family quota in tested region/family
  - management-group deny policy for VM SKU governance

Use this as a reminder to validate **quota + policy** before ODCR execution for GPU SKUs.

---

## 7. Recommended Next Steps

- Confirm target region(s) and GPU SKU(s) for workload.
- Run SKU availability + quota checks in each target region.
- Check policy constraints on target SKU families.
- Proceed with compute creation if quota/policy are clear.
- If blocked, request quota increase and engage governance/support as needed.

---

## References

| Topic | Link |
|---|---|
| GPU-enabled compute — Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/compute/gpu |
| Databricks Clusters API — create | https://docs.databricks.com/api/workspace/clusters/create |
| On-demand Capacity Reservation — overview | https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-overview |
| Create a Capacity Reservation Group | https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-create |
| Associate a VM with a Capacity Reservation Group | https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-associate-vm |
| Associate a VM Scale Set with a Capacity Reservation Group | https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-associate-virtual-machine-scale-set |
| Azure subscription and service limits, quotas, and constraints | https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits |
| Quickstart: Request a quota increase in the Azure portal | https://learn.microsoft.com/en-us/azure/quotas/quickstart-increase-quota-portal |

---

*Source: Microsoft Learn Azure Databricks GPU and Azure VM capacity reservation documentation, plus CLI validation in this subscription.*
