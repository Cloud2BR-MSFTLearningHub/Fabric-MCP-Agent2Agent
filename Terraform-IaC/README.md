# Terraform Deployment of Azure Resources for the Workshop

> This optional sample provisions a Fabric capacity and workspace, an Azure SQL logical server and Basic database, and a storage account and private container. The SQL database is an example data source, not a requirement for using a Fabric data agent. Review the configuration before deploying; the sample does not configure a SQL firewall rule or private endpoint, so connectivity and network exposure depend on your settings.

> **Before you deploy:** This is a workshop sample, not a production-ready template. It pins an older beta Fabric provider and uses a PowerShell local provisioner; confirm provider compatibility, identity support, network controls, and a successful plan in your environment. It has not been validated against the latest provider. It creates billable resources, including the example F64 capacity.

> **Secrets and state:** The sample `terraform.tfvars` contains a placeholder password. Replace it with a strong secret supplied through an approved secret-management process; do not commit real credentials. Terraform state can contain sensitive values even when a variable is marked `sensitive`. Restrict access to state and protect it according to your organization's policy.

> **Tip**
> About Infrastructure via Terraform, Terraform is an infrastructure as code (IaC) tool that allows you to define and provision your infrastructure using a high-level configuration language. This approach enables source control of the infrastructure itself, allowing you to manage not only the solution code but also the connections and configurations. By using Terraform, you can ensure a consistent and reproducible environment for your deployments, automate infrastructure provisioning, and maintain version control over your infrastructure changes. `Also, Microsoft provides other IaC tools such as Bicep and ARM templates. Bicep is a domain-specific language that uses declarative syntax to deploy Azure resources, offering a concise and easy-to-read alternative to JSON-based ARM templates. ARM templates are JSON files that define the infrastructure and configuration for your Azure solution. These tools provide flexibility and options to suit different preferences and requirements for managing Azure resources.`

<p align="center">
    <img width="550" alt="image" src="https://github.com/user-attachments/assets/3860deb8-17d2-48c4-bcd8-2bcd9c940e8c">
</p>

<details markdown="1">
<summary><b>List of References </b> (Click to expand)</summary>

- [Standard Module Structure](https://developer.hashicorp.com/terraform/language/modules/develop/structure)
- [Microsoft Fabric - Terraform (AzAPI provider) resource definition](https://learn.microsoft.com/en-us/azure/templates/microsoft.fabric/capacities?pivots=deployment-language-terraform)
- [Fabric Terraform Quickstarts](https://github.com/microsoft/fabric-terraform-quickstart/tree/main)

</details>

<details markdown="1">
<summary><b>Table of Content </b> (Click to expand)</summary>

- [Overview](#overview)
- [Finding admin_principal_id Using Azure CLI](#finding-admin_principal_id-using-azure-cli)
- [How to execute it](#how-to-execute-it)

</details>

## Overview

```
.
├── README.md
├── src
├────── main.tf
├────── variables.tf
├────── provider.tf
├────── terraform.tfvars
├────── optional/remote-storage.tf
├────── outputs.tf
```

- main.tf `(Main Terraform configuration file)`: This file contains the core infrastructure code. It defines the resources you want to create, such as virtual machines, networks, and storage. It's the primary file where you describe your infrastructure in a declarative manner.
- variables.tf `(Variable definitions)`: This file is used to define variables that can be used throughout your Terraform configuration. By using variables, you can make your configuration more flexible and reusable. For example, you can define variables for resource names, sizes, and other parameters that might change between environments.
- provider.tf `(Provider configurations)`: Providers are plugins that Terraform uses to interact with cloud providers, SaaS providers, and other APIs. This file specifies which providers (e.g., AWS, Azure, Google Cloud) you are using and any necessary configuration for them, such as authentication details.
- terraform.tfvars `(Variable values)`: This file contains the actual values for the variables defined in `variables.tf`. By separating variable definitions and values, you can easily switch between different sets of values for different environments (e.g., development, staging, production) without changing the main configuration files.
- optional/remote-storage.tf `(Optional remote state configuration)`: This file is in a subdirectory and is not automatically loaded by Terraform when running from `src`. The default configuration uses local state. To use the Azure backend, first provision a separate resource group, storage account, and container, configure access and the backend values, and intentionally add the backend configuration to the root module before `terraform init`. A backend must exist before initialization; it cannot depend on resources created by that same initialization. See [Terraform's Azure backend guidance](https://developer.hashicorp.com/terraform/language/backend/azurerm).
- outputs.tf `(Output values)`: This file defines the output values that Terraform should return after applying the configuration. Outputs are useful for displaying information about the resources created, such as IP addresses, resource IDs, and other important details. They can also be used as inputs for other Terraform configurations or scripts.

## Finding `admin_principal_id` Using Azure CLI

> The sample declares `admin_principal_id`, but the current resources do not use that variable to grant capacity administration. The active identity and `fabric_capacity_admin_upns` in `main.tf` determine the capacity administrators. If supplying the required variable, an object ID can be found in Microsoft Entra ID using the Azure portal or Azure CLI; do not assume setting it grants access.

Get the Object ID of list of Users:

```sh
az ad user list --query "[].{Name:displayName, ObjectId:id, Email:userPrincipalName}" --output table
```

<img width="550" alt="image" src="https://github.com/user-attachments/assets/c3f57b8c-025b-4784-9de6-d943311d9b04" />


Here is an example value for `admin_principal_id` which is Object ID you retrieved.

```hcl
admin_principal_id = "12345678-1234-1234-1234-1234567890ab"
```

## How to execute it 

```mermaid 
graph TD;
    A[az login] --> B(terraform init)
    B --> C{Terraform provisioning stage}
    C -->|Review| D[terraform plan]
    C -->|Order Now| E[terraform apply]
    C -->|Delete Resource if needed| F[terraform destroy]
```
> **Important**
> Review the configuration and prerequisites above, then provide your own values. The example uses an F64 Fabric capacity SKU; select an appropriate supported SKU and budget. After the workshop, consider pausing the capacity or using the reviewed Terraform destroy plan to remove the resources. Pausing capacity does not remove other billable resources.

### 1. Log in to Azure

This command logs you into your Azure account. It opens a browser window where you can enter your Azure credentials. Once logged in, you can manage your Azure resources from the command line.

```sh
cd ./Terraform-IaC/src/
az login
```

<img width="550" alt="Azure CLI sign-in" src="https://github.com/user-attachments/assets/b8dd07b5-074d-4f3a-b7e9-c1bcd3faedda" />

<img width="550" alt="Azure CLI authenticated" src="https://github.com/user-attachments/assets/9c2c3a4d-bd1c-4bbf-bd7d-1270f1df8946" />

### 2. Initialize Terraform

Initialize the working directory containing the Terraform configuration files. This downloads the required provider plugins and sets up the state backend.

```sh
terraform init
```

<img width="550" alt="Terraform initialization" src="https://github.com/user-attachments/assets/726c057a-ed81-4be7-a9ca-cc7c96dfa560" />

### 3. Provision infrastructure

#### Review the plan

Create an execution plan that shows the changes Terraform will make using the values in `terraform.tfvars`.

```sh
terraform plan -var-file terraform.tfvars
```

<img width="550" alt="Terraform plan result" src="https://github.com/user-attachments/assets/1bf9b3cb-cdf7-4e10-8ed4-ec3b696d57db" />

#### Apply the configuration

Apply the changes required to reach the configured state. Terraform prompts for confirmation before making changes and uses the values in `terraform.tfvars`.

```sh
terraform apply -var-file terraform.tfvars
```

<img width="550" alt="Terraform apply confirmation" src="https://github.com/user-attachments/assets/942ce4a8-fce1-473d-a334-a4224c6a8952" />

<img width="550" alt="Terraform apply result" src="https://github.com/user-attachments/assets/7df28bd7-4ea4-49cf-bce1-7373ef6319aa" />

#### Remove the infrastructure

Destroy the infrastructure managed by Terraform when it is no longer needed. Terraform prompts for confirmation and uses the values in `terraform.tfvars`.

```sh
terraform destroy -var-file terraform.tfvars
```

<img width="550" alt="Terraform destroy result" src="https://github.com/user-attachments/assets/f2089d03-3a3d-431d-b462-8148ef519104" />
