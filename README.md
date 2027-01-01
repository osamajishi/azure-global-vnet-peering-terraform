# Configuring Global Virtual Network Peering with Terraform

## Objective

Provision virtual networks in East US and West Europe with Terraform and establish bidirectional global VNet peering between them.

## Resources Created

- Virtual network `vnet-eastus` in East US with address space `10.0.0.0/16`
- Subnet `subnet-eastus` with address prefix `10.0.1.0/24`
- Virtual network `vnet-westeurope` in West Europe with address space `10.1.0.0/16`
- Subnet `subnet-westeurope` with address prefix `10.1.1.0/24`
- Peering `vnet1-to-vnet2` from East US to West Europe
- Peering `vnet2-to-vnet1` from West Europe to East US

## Implementation

### 1. Upload the configuration and initialize Terraform

Uploaded `main.tf` to Azure Cloud Shell and ran `terraform init` to prepare the provider and working directory.

![Upload and init Terraform](images/01-upload-and-init-terraform.png)

### 2. Validate the configuration

Ran `terraform validate`, which returned `Success! The configuration is valid.`

![Validate Terraform](images/02-validate-terraform.png)

### 3. Generate the execution plan

Ran `terraform plan` to review the virtual networks, subnets, and peering resources scheduled for creation.

![Terraform plan](images/03-terraform-plan.png)

### 4. Apply the deployment

Ran `terraform apply` to provision the cross-region virtual networks, subnets, and peering links.

![Terraform apply](images/04-terraform-apply.png)

### 5. Review the deployed resources

Reviewed the resource group to confirm `vnet-eastus` in East US and `vnet-westeurope` in West Europe.

![Resource group resources](images/05-resource-group-resources.png)

## Validation

Queried the virtual networks with `az network vnet list`, confirming both address spaces and regions. The peering query showed `vnet1-to-vnet2` in the Connected state with sync level FullyInSync and virtual network access allowed.

![Verify virtual networks](images/06-verify-virtual-networks.png)

![Verify global peering](images/07-verify-global-peering.png)

## Key Learnings

- Declarative multi-region network provisioning with Terraform
- Terraform init, validate, plan, and apply workflow in Cloud Shell
- Global VNet peering across Azure regions
- Verifying peering state and sync level with Azure CLI
