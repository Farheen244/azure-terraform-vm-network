# Azure Terraform VM and Network

Terraform configuration that provisions an Azure resource group, virtual network (VNet), subnet, network security group (NSG) with an SSH rule, public IP, network interface and an Ubuntu Linux virtual machine.

## Files
- `main.tf` - provider, resource group, VNet, subnet, NSG, public IP, NIC and VM resources.
- `variables.tf` - configurable inputs such as location, VM size and admin credentials.

## Prerequisites
- Terraform >= 1.5.0
- Azure CLI, signed in with `az login`
- An Azure subscription

## Usage
```bash
terraform init
terraform plan -var="admin_password=<strong-password>"
terraform apply -var="admin_password=<strong-password>"
```

The public IP address of the VM is shown as the `vm_public_ip` output.

## Clean up
```bash
terraform destroy
```
