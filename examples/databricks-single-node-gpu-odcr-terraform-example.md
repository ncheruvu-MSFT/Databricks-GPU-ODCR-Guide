# Azure Databricks Single-Node GPU with ODCR (Terraform Example)

[← Back to the Azure Databricks GPU + ODCR guide](../README.md) · See also: [Adding ODCR to existing VMs: zonal vs. regional](../blog/odcr-existing-vms-zonal-vs-regional.md)

> **Illustrative Terraform template, not deployment-ready.** This README demonstrates CAF-aligned naming, a configurable Azure region, and the essential On-Demand Capacity Reservation (ODCR) binding. All other cluster settings are intentionally left as TODOs.

## Overview

- Use `var.azure_region` rather than hardcoding `eus2`.
- Map Azure region names to short naming tokens.
- Generate consistent cluster and policy names from workload, environment, region, and instance.
- Configure a single-node Databricks cluster (`num_workers = 0`) with `ON_DEMAND_AZURE`.
- Optionally lock the cluster policy to an existing Azure Capacity Reservation Group (CRG).

## Example naming

| Resource | Example name |
| --- | --- |
| Databricks workspace | `dbw-rpa-prod-eus2-001` |
| Databricks cluster | `dbx-rpa-prod-eus2-001` |
| Cluster policy | `dbxpol-rpa-prod-eus2-001` |
| Capacity Reservation Group | `crg-rpa-prod-eus2-001` |
| Azure resource group | `rg-rpa-prod-eus2-001` |

These are **illustrative CAF-aligned conventions**. In particular, `dbx` and `dbxpol` are custom prefixes, not mandatory CAF prefixes. Confirm names against your organization's standards.

## 1. Variables (`variables.tf`)

```hcl
variable "azure_region" {
  description = "Azure region containing the Databricks workspace and reservation group"
  type        = string
  default     = "eastus2"
}

variable "environment" {
  description = "Deployment environment, e.g. dev, test, prod"
  type        = string
}

variable "workload" {
  description = "Workload identifier"
  type        = string
}

variable "instance" {
  description = "Instance identifier"
  type        = string
}

variable "capacity_reservation_group_id" {
  description = "Optional resource ID of an existing Azure Capacity Reservation Group"
  type        = string
  default     = null
}
```

## 2. Region mapping and CAF-aligned names (`locals.tf`)

```hcl
locals {
  region_map = {
    eastus         = "eus"
    eastus2        = "eus2"
    westus2        = "wus2"
    westus3        = "wus3"
    centralus      = "cus"
    southcentralus = "scus"
  }

  # TODO: Extend mapping to all supported deployment regions.
  region_short = lookup(local.region_map, var.azure_region, var.azure_region)

  cluster_name = lower(
    "dbx-${var.workload}-${var.environment}-${local.region_short}-${var.instance}"
  )

  policy_name = lower(
    "dbxpol-${var.workload}-${var.environment}-${local.region_short}-${var.instance}"
  )

  # TODO: Define standard resource tags.
}
```

## 3. Minimal ODCR policy example (`main.tf`)

```hcl
resource "databricks_cluster_policy" "gpu_single_node" {
  name = local.policy_name

  definition = jsonencode(merge(
    {
      "num_workers" = {
        type   = "fixed"
        value  = 0
        hidden = true
      }

      "azure_attributes.availability" = {
        type  = "fixed"
        value = "ON_DEMAND_AZURE"
      }
    },

    # Only enforce the reservation group when supplied.
    var.capacity_reservation_group_id != null ? {
      "azure_attributes.capacity_reservation_group" = {
        type  = "fixed"
        value = var.capacity_reservation_group_id
      }
    } : {}
  ))

  # TODO: GPU node restrictions, DBU limits, security, Spark settings,
  #       auto-termination, logging, and tags.
}
```

## 4. Single-node GPU cluster sketch (`main.tf`)

```hcl
resource "databricks_cluster" "gpu_single_node" {
  cluster_name = local.cluster_name
  policy_id    = databricks_cluster_policy.gpu_single_node.id
  num_workers  = 0

  # TODO: Set spark_version, node_type_id, driver_node_type_id.
  # TODO: Set required single-node Spark configuration.

  azure_attributes {
    availability = "ON_DEMAND_AZURE"

    # ODCR: Existing Azure Capacity Reservation Group.
    # TODO: Confirm optional/null handling with the provider version.
    capacity_reservation_group = var.capacity_reservation_group_id
  }

  # TODO: Security mode and single-user identity.
  # TODO: Spark config, environment variables, initialization scripts.
  # TODO: Cluster logs, auto-termination, CAF tags, and pinning.
}
```

## 5. Example values (`terraform.tfvars`)

```hcl
azure_region = "eastus2"
environment  = "prod"
workload     = "rpa"
instance     = "001"

capacity_reservation_group_id = "/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Compute/capacityReservationGroups/<crg-name>"
```

Expected names for these values:

- Cluster: `dbx-rpa-prod-eus2-001`
- Policy: `dbxpol-rpa-prod-eus2-001`

## Region examples

| `azure_region` | Region token | Cluster name |
| --- | --- | --- |
| `eastus` | `eus` | `dbx-rpa-prod-eus-001` |
| `eastus2` | `eus2` | `dbx-rpa-prod-eus2-001` |
| `westus2` | `wus2` | `dbx-rpa-prod-wus2-001` |
| `westus3` | `wus3` | `dbx-rpa-prod-wus3-001` |
| `centralus` | `cus` | `dbx-rpa-prod-cus-001` |

## Important considerations

1. **Region variable and deployment:** `azure_region` in this sketch controls naming. A Databricks cluster uses its existing workspace's Azure region; changing the variable does not move the workspace.
2. **ODCR location:** The Capacity Reservation Group must be in the compatible region and support the selected VM size and required capacity.
3. **Optional ODCR:** When the reservation ID is `null`, the policy omits its reservation-group constraint. The cluster attribute also needs validation for the provider version and intended optional behavior.
4. **Single-node runtime:** `num_workers = 0` alone does not complete every Databricks single-node configuration requirement. Add the appropriate Spark settings and compatible runtime/node types.
5. **Provider validation:** Verify the exact Databricks Terraform provider schema and Azure Databricks ODCR support before using this in production.
6. **TODO scope:** Spark, GPU sizing, security, logging, tags, and policy restrictions are intentionally not implemented.

## Next steps

- [ ] Confirm the organization's CAF naming prefixes and supported Azure regions.
- [ ] Validate workspace region against `var.azure_region`.
- [ ] Confirm the CRG exists and has matching VM capacity.
- [ ] Complete required Databricks cluster settings and single-node Spark configuration.
- [ ] Validate the cluster policy definition and provider compatibility.
- [ ] Run `terraform fmt`, `terraform validate`, and `terraform plan` after completing TODOs.
