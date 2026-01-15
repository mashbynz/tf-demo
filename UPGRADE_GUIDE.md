# Azure Provider Upgrade Quick Reference

This guide provides the exact code changes needed to upgrade the azurerm provider.

---

## Option 1: Direct Upgrade to v4.x (Recommended for New Projects)

### Current Code (`main.tf` lines 1-14)

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "<=1.43.0"
    }
  }
  backend "azurerm" {
  }
}

provider "azurerm" {
  # Configuration options
}
```

### Updated Code (v4.x)

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.57.0"
    }
  }

  backend "azurerm" {}
}

provider "azurerm" {
  features {}
}
```

---

## Option 2: Phased Upgrade (Recommended for Production)

### Phase 1: Upgrade to v2.x

```hcl
terraform {
  required_version = ">= 1.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 2.99.0"
    }
  }

  backend "azurerm" {}
}

provider "azurerm" {
  features {}
}
```

### Phase 2: Upgrade to v3.x

```hcl
terraform {
  required_version = ">= 1.3.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.117.0"
    }
  }

  backend "azurerm" {}
}

provider "azurerm" {
  features {}
}
```

### Phase 3: Upgrade to v4.x

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.57.0"
    }
  }

  backend "azurerm" {}
}

provider "azurerm" {
  features {}
}
```

---

## Subnet Resource Updates

The commented-out attributes in `main.tf` (lines 71-72) were deprecated. Here's how to handle them if you need private link policies:

### Old Attributes (Deprecated in v3.0+)
```hcl
# These are deprecated and commented out
# enforce_private_link_endpoint_network_policies = lookup(each.value, "enforce_private_link_endpoint_network_policies", null)
# enforce_private_link_service_network_policies  = lookup(each.value, "enforce_private_link_service_network_policies", null)
```

### New Attributes (v3.0+)
```hcl
# Use these instead if needed
private_endpoint_network_policies_enabled     = lookup(each.value, "private_endpoint_network_policies_enabled", true)
private_link_service_network_policies_enabled = lookup(each.value, "private_link_service_network_policies_enabled", true)
```

**Note:** The logic is inverted:
- Old: `enforce_private_link_endpoint_network_policies = false`
- New: `private_endpoint_network_policies_enabled = true`

---

## Upgrade Commands

### 1. Create Upgrade Branch
```bash
git checkout -b upgrade/azurerm-provider-v4
```

### 2. Backup State (if using local state)
```bash
cp terraform.tfstate terraform.tfstate.backup
```

### 3. Initialize with New Provider
```bash
terraform init -upgrade
```

### 4. Validate Configuration
```bash
terraform validate
```

### 5. Review Planned Changes
```bash
terraform plan
```

### 6. Check for Deprecation Warnings
Look for warnings in the plan output about deprecated attributes or resources.

---

## Testing Checklist

Before applying in production:

- [ ] Run `terraform init -upgrade` successfully
- [ ] Run `terraform validate` without errors
- [ ] Run `terraform plan` and review all changes
- [ ] Verify no unexpected resource replacements
- [ ] Test in non-production environment first
- [ ] Review deprecation warnings
- [ ] Update any deprecated attributes
- [ ] Check that state file is backed up
- [ ] Document any manual changes needed
- [ ] Test rollback procedure

---

## Rollback Procedure

If upgrade fails:

```bash
# 1. Restore previous terraform version configuration
git checkout main -- main.tf

# 2. Reinitialize with old provider
rm -rf .terraform .terraform.lock.hcl
terraform init

# 3. Verify state integrity
terraform plan

# 4. Restore state backup if needed (only if state was corrupted)
cp terraform.tfstate.backup terraform.tfstate
```

---

## Common Issues and Solutions

### Issue 1: "features" block required
**Error:** `Error: Insufficient features blocks`

**Solution:** Add `features {}` block to provider configuration:
```hcl
provider "azurerm" {
  features {}
}
```

### Issue 2: Deprecated resource attributes
**Error:** `Error: Unsupported argument`

**Solution:** Refer to the upgrade guide for specific version to find replacement attributes.

### Issue 3: State file incompatibility
**Error:** `Error: state snapshot was created by Terraform v...`

**Solution:** Ensure Terraform CLI version meets `required_version` constraint.

### Issue 4: Provider authentication changes
**Error:** Authentication-related errors

**Solution:** Review authentication configuration in provider block. Modern versions support better authentication methods.

---

## Version Constraint Explanation

Understanding the `~>` operator:

- `~> 4.57.0` - Allows `>= 4.57.0` and `< 4.58.0` (patch updates only)
- `~> 4.57` - Allows `>= 4.57.0` and `< 5.0.0` (minor updates)
- `>= 4.57.0` - Allows any version `>= 4.57.0` (risky)
- `= 4.57.0` - Exact version only (too restrictive)

**Recommendation:** Use `~> 4.57.0` to allow automatic patch updates while preventing breaking changes.

---

## Additional Resources

- [azurerm v4.0 Upgrade Guide](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/guides/4.0-upgrade-guide)
- [azurerm v3.0 Upgrade Guide](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/guides/3.0-upgrade-guide)
- [azurerm v2.0 Upgrade Guide](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/guides/2.0-upgrade-guide)
- [Terraform Version Constraints](https://developer.hashicorp.com/terraform/language/expressions/version-constraints)

---

**Last Updated:** January 15, 2026
