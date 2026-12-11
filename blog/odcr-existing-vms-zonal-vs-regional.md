# Adding Capacity Reservations to Existing Azure VMs: Zonal vs. Regional

*Naga · December 11, 2026 · Part of the [Azure Databricks GPU + ODCR guide](../README.md)*

You already have VMs running, and now you want On-Demand Capacity Reservation (ODCR) protection for them. Can you just attach a reservation? The answer depends on one thing: **is the VM zonal or regional?**

This post covers both paths, the risks that matter to the business, and a safe sequence to follow.

> **TL;DR**
> - **Zonal VM:** attach the Capacity Reservation Group (CRG) with a single `az vm update`. **No deallocation, no downtime.**
> - **Regional VM:** the VM must be **reallocated** (deallocate, associate, start). That is an outage, and the VM must win capacity again when it starts. If you lack headroom, don't gamble on it. **Build replacement VMs and swap** once the business validates the cutover.
> - **Extra quota in the region?** Then a planned swap (new VMs alongside the old) is the smooth path.

## Why zonal vs. regional matters

A **zonal** VM is pinned to a specific availability zone, so Azure knows exactly which capacity pool it already occupies. A reservation in the same zone and SKU can simply adopt it.

A **regional** VM has no zone pin. Azure places it wherever capacity exists, so the platform can only apply the reservation when the VM is **allocated** with the CRG attached. That is why Microsoft's guidance is that existing regional VMs must be reallocated.[^1]

| | Zonal VM | Regional VM |
|---|---|---|
| Attach CRG to a running VM | ✅ Yes | ❌ No |
| Deallocation needed | **No** | **Yes** |
| Business impact | None expected | Outage during reallocation |
| Risk | Reservation must cover the VM | VM may fail to get capacity when restarted |
| Safer alternative | n/a | Build replacements, then swap |

## Path 1: Zonal VMs (no downtime)

The VM stays running. First make sure the reservation has unused capacity, or start with a zero-size reservation (below), then update the VM.

```bash
# 1. Create the CRG (zones must match the VMs) and a reservation in the VM's zone and SKU
az capacity reservation group create \
  -g <rg> -n <crg-name> -l <region> --zones 1 2 3

az capacity reservation create \
  -g <rg> -c <crg-name> -n <reservation-name> \
  -l <region> --sku <vm-sku> --capacity <count> --zone 1

# 2. Attach the existing running zonal VM. No deallocation.
az vm update -g <rg> -n <vm-name> \
  --capacity-reservation-group /subscriptions/<sub-id>/resourceGroups/<rg>/providers/Microsoft.Compute/capacityReservationGroups/<crg-name>
```

The VM's region, zone and size must match a reservation in the CRG, or it won't consume it.

### Short on capacity? Use the zero-size reservation pattern

If Azure can't allocate fresh capacity for a new reservation, you can still protect running zonal VMs:[^1]

1. Create the reservation with **capacity `0`**. This needs no extra quota or capacity.
2. Associate the running zonal VMs (`az vm update ...` above). The reservation is now *overallocated*.
3. Raise the reservation quantity to cover the VMs. Azure counts the capacity they already occupy.
4. Confirm allocation in the reservation's instance view. Allocated capacity should be at least the number of VMs you need to protect.

> ⚠️ An overallocated reservation serves VM starts on a first-come, first-served basis. Not every associated VM is guaranteed a slot until the quantity covers all of them.

## Path 2: Regional VMs (plan the change)

Microsoft's documented in-place sequence is:[^1]

```bash
# Make sure the reservation has unused capacity first
az vm deallocate -g <rg> -n <vm-name>

az vm update -g <rg> -n <vm-name> \
  --capacity-reservation-group /subscriptions/<sub-id>/resourceGroups/<rg>/providers/Microsoft.Compute/capacityReservationGroups/<crg-name>

az vm start -g <rg> -n <vm-name>
```

This works, but treat it as **an outage with a capacity risk**:

- The VM is **off** from deallocation until it restarts.
- A deallocated VM **releases its hardware**. If the reservation can't cover it and the region is tight, the restart can fail.
- Reallocation can place the VM on different hardware, so check anything that depends on the host (temporary disk contents, dynamic public IPs, VM-bound licensing).

If those risks are unacceptable, or the workload is business-critical, use the replace-and-swap approach below.

### Replace and swap (recommended when the business can't absorb an outage)

Use this when the region has **additional quota** and capacity for a second set of VMs.

1. **Check quota first.** You need enough regional vCPU quota for the old and new VMs at the same time.
2. **Create the CRG and a reservation** sized for the new VMs, in the zone and SKU you want.
3. **Deploy new VMs with the CRG attached from day one** (`az vm create --capacity-reservation-group ...`). Prefer **zonal** this time, so future changes need no reallocation.
4. **Validate with the business.** Run smoke tests, check data sync and dependencies, and agree a cutover window.
5. **Swap traffic or workloads** to the new VMs (load balancer, DNS, application config).
6. **Keep the old VMs for a rollback period**, then decommission them and release their quota.

If there is **no additional quota** in the region, request an increase first. Otherwise a regional change means downtime on the existing VMs, so schedule it with the business.

## Decision guide

| Situation | Recommended action |
|---|---|
| Zonal VMs, reservation has capacity | `az vm update` with the CRG. No downtime. |
| Zonal VMs, can't allocate new capacity | Zero-size reservation, associate, then raise quantity |
| Regional VMs, spare quota and capacity | Replace and swap with new zonal VMs, validated with the business |
| Regional VMs, no spare quota | Request quota, or schedule an outage with a rollback plan |
| Databricks clusters | Not an in-place change. Set `capacity_reservation_group` on new or edited clusters and pools (see below). |

## What about Azure Databricks?

Databricks worker VMs are launched and managed by Databricks, so you don't attach a CRG to those VMs directly. Instead, set `azure_attributes.capacity_reservation_group` on the cluster or instance pool. The workspace must be **VNet-injected**, the compute must be **on-demand**, and the reservation must match the node SKU. See [Section 3 of the guide](../README.md#3-odcr-and-databricks-attaching-a-capacity-reservation-group) and the [Terraform example](../examples/databricks-single-node-gpu-odcr-terraform-example.md).[^2][^3]

## Before you start: checklist

- [ ] Is each VM **zonal or regional**? (`az vm show -g <rg> -n <vm> --query zones`. An empty result means regional.)
- [ ] Do the CRG, reservation, and VM match on **region, zone and SKU**?
- [ ] Is there enough **quota** (not only capacity) for the change?
- [ ] Have you checked **policy** assignments that might deny the target SKU?
- [ ] Is the reservation **allocated** at least as high as the VMs you need to protect?
- [ ] For regional VMs, is there an **approved outage window or swap plan** with a rollback?

## References

[^1]: Microsoft Learn, "Associate a VM to a capacity reservation group" (existing zonal and regional VMs, zero-size reservation). <https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-associate-vm>
[^2]: Microsoft Learn, "Compute configuration reference — Azure capacity reservation group", Azure Databricks. <https://learn.microsoft.com/en-us/azure/databricks/compute/configure#azure-capacity-reservation-group>
[^3]: Rafia Aqil and Microsoft Cloud Architects, "Learn What to Do When You Hit Capacity in Azure Databricks!", Microsoft Community Hub, Sep 2026. <https://techcommunity.microsoft.com/blog/analyticsonazure/learn-what-to-do-when-you-hit-capacity-in-azure-databricks/4550550>

Additional reading: [Demystifying On-Demand Capacity Reservations](https://techcommunity.microsoft.com/blog/azureinfrastructureblog/demystifying-on-demand-capacity-reservations/4504806) · [Capacity reservation overview](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-overview)
