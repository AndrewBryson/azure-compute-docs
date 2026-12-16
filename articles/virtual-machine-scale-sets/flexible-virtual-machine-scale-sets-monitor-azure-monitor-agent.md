---
title: Configure Azure Monitor Agent and data collection rules for Flexible Virtual Machine Scale Sets
description: Configure Azure Monitor Agent, data collection rules, and Azure Policy so new Flexible Virtual Machine Scale Set instances are monitored during scale-out.
author: mimckitt
ms.author: mimckitt
ms.topic: how-to
ms.service: azure-virtual-machine-scale-sets
ms.date: 08/20/2026
ms.reviewer: wwilliams
ms.custom: devx-track-azurecli, devx-track-azurepowershell, vmss-flex
# Customer intent: As a cloud administrator, I want new Flexible Virtual Machine Scale Set instances to automatically use my Azure Monitor data collection rule so that guest monitoring remains consistent during scale-out.
---

# Configure Azure Monitor Agent and data collection rules for Flexible Virtual Machine Scale Sets

Azure Monitor Agent (AMA) collects guest operating system data from Azure Virtual Machine Scale Sets. A [data collection rule (DCR)](/azure/azure-monitor/data-collection/data-collection-rule-overview) defines the data to collect and its destination. A data collection rule association (DCRA) connects the DCR to the monitored resource.

Flexible orchestration manages its instances as standard `Microsoft.Compute/virtualMachines` resources. An association created only on the Flexible scale set isn't inherited by those VMs. To maintain guest monitoring during scale-out:

1. Add AMA to the Flexible scale set model.
1. Use Azure Policy to add a managed identity to each VM.
1. Use an operating system-specific Azure Policy definition to deploy a DCRA to each VM.
1. Remediate existing instances that were created before the policy assignments.

This article uses Azure CLI or Azure PowerShell to collect guest performance counters in Azure Monitor Metrics (preview). You can use the same policy and association pattern with DCRs that collect logs or other supported data sources.

## Prerequisites

- An existing Flexible scale set that uses an [AMA-supported operating system](/azure/azure-monitor/agents/azure-monitor-agent-supported-operating-systems).
- Network access from the VMs to the [Azure Monitor Agent endpoints](/azure/azure-monitor/agents/azure-monitor-agent-network-configuration).

The built-in policies in this article apply to all supported VMs of the selected operating system in the assignment scope. Use a dedicated resource group for the Flexible scale set when possible. If the resource group contains unrelated VMs, use a narrower policy strategy, such as a custom policy based on tags.

## Create a data collection rule

Create an operating system-specific DCR. Don't combine equivalent Windows and Linux performance counter names in the same DCR because doing so can cause duplicate collection. For more information, see [Collect performance counters with Azure Monitor Agent](/azure/azure-monitor/vm/data-collection-performance).

Create `dcr.json` by using the definition for your operating system.

### Linux

```json
{
  "location": "eastus",
  "kind": "Linux",
  "properties": {
    "dataSources": {
      "performanceCounters": [
        {
          "name": "processorCounters",
          "streams": [
            "Microsoft-InsightsMetrics"
          ],
          "samplingFrequencyInSeconds": 60,
          "counterSpecifiers": [
            "Processor(*)\\% Processor Time",
            "Processor(*)\\% User Time",
            "Processor(*)\\% Privileged Time"
          ]
        }
      ]
    },
    "destinations": {
      "azureMonitorMetrics": {
        "name": "azureMonitorMetrics-default"
      }
    },
    "dataFlows": [
      {
        "streams": [
          "Microsoft-InsightsMetrics"
        ],
        "destinations": [
          "azureMonitorMetrics-default"
        ]
      }
    ]
  }
}
```

### Windows

```json
{
  "location": "eastus",
  "kind": "Windows",
  "properties": {
    "dataSources": {
      "performanceCounters": [
        {
          "name": "processorCounters",
          "streams": [
            "Microsoft-InsightsMetrics"
          ],
          "samplingFrequencyInSeconds": 60,
          "counterSpecifiers": [
            "\\Processor Information(_Total)\\% Processor Time",
            "\\Processor Information(_Total)\\% User Time",
            "\\Processor Information(_Total)\\% Privileged Time"
          ]
        }
      ]
    },
    "destinations": {
      "azureMonitorMetrics": {
        "name": "azureMonitorMetrics-default"
      }
    },
    "dataFlows": [
      {
        "streams": [
          "Microsoft-InsightsMetrics"
        ],
        "destinations": [
          "azureMonitorMetrics-default"
        ]
      }
    ]
  }
}
```

Create the DCR:

#### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az monitor data-collection rule create \
  --resource-group myResourceGroup \
  --location eastus \
  --name myFlexibleVmssDcr \
  --rule-file dcr.json
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
New-AzDataCollectionRule `
  -Name myFlexibleVmssDcr `
  -ResourceGroupName myResourceGroup `
  -JsonFilePath .\dcr.json
```

---

The following example sends performance counters to Azure Monitor Metrics (preview). To send data to a Log Analytics workspace or collect another data source, see [Collect data from virtual machines with Azure Monitor](/azure/azure-monitor/vm/data-collection).

## Add Azure Monitor Agent to the scale set model

Add AMA to the scale set model. New VMs created from the model receive the extension. The following example uses `AzureMonitorLinuxAgent`. For Windows, replace it with `AzureMonitorWindowsAgent`.

#### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az vmss extension set \
  --resource-group myResourceGroup \
  --vmss-name myFlexibleScaleSet \
  --name AzureMonitorLinuxAgent \
  --publisher Microsoft.Azure.Monitor \
  --version 1.0 \
  --enable-auto-upgrade true
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
$vmss = Get-AzVmss `
  -ResourceGroupName myResourceGroup `
  -VMScaleSetName myFlexibleScaleSet

Add-AzVmssExtension `
  -VirtualMachineScaleSet $vmss `
  -Name AzureMonitorLinuxAgent `
  -Publisher Microsoft.Azure.Monitor `
  -Type AzureMonitorLinuxAgent `
  -TypeHandlerVersion "1.0" `
  -AutoUpgradeMinorVersion $true `
  -EnableAutomaticUpgrade $true

Update-AzVmss `
  -ResourceGroupName myResourceGroup `
  -VMScaleSetName myFlexibleScaleSet `
  -VirtualMachineScaleSet $vmss
```

---

If the scale set uses the Manual upgrade policy, apply the updated model to its existing VMs:

#### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az vmss update-instances \
  --resource-group myResourceGroup \
  --name myFlexibleScaleSet \
  --instance-ids "*"
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
Update-AzVmssInstance `
  -ResourceGroupName myResourceGroup `
  -VMScaleSetName myFlexibleScaleSet `
  -InstanceId "*"
```

---

## Assign the managed identity policy

AMA requires a managed identity to retrieve its configuration. This article uses the following built-in policy:

| Built-in policy | Definition ID |
| --- | --- |
| Add system-assigned managed identity to enable Guest Configuration assignments on virtual machines with no identities | `3cf2ab00-13f1-4d0c-8971-2ac904541a7e` |

Create the policy assignment with a managed identity:

#### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az policy assignment create \
  --name vmss-flex-identity \
  --display-name "Add identity to Flexible VMSS instances" \
  --scope /subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup \
  --policy 3cf2ab00-13f1-4d0c-8971-2ac904541a7e \
  --mi-system-assigned \
  --location eastus
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
New-AzPolicyAssignment `
  -Name vmss-flex-identity `
  -DisplayName "Add identity to Flexible VMSS instances" `
  -Scope "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup" `
  -PolicyDefinition (Get-AzPolicyDefinition -Name 3cf2ab00-13f1-4d0c-8971-2ac904541a7e) `
  -IdentityType SystemAssigned `
  -Location eastus
```

---

Grant the policy assignment identity permission to add system-assigned identities:

#### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az role assignment create \
  --assignee-object-id $(az policy assignment show \
    --name vmss-flex-identity \
    --scope /subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup \
    --query identity.principalId \
    --output tsv) \
  --assignee-principal-type ServicePrincipal \
  --role Contributor \
  --scope /subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
New-AzRoleAssignment `
  -ObjectId (Get-AzPolicyAssignment `
    -Name vmss-flex-identity `
    -Scope "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup").Identity.PrincipalId `
  -RoleDefinitionName Contributor `
  -Scope "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup"
```

---

> [!NOTE]
> A newly created policy assignment identity can take a short time to become available in Microsoft Entra ID. If role assignment creation reports that the principal isn't found, retry the command.

## Assign the DCR association policy

Use the built-in policy that matches the VM operating system:

| Operating system | Built-in policy | Definition ID |
| --- | --- | --- |
| Linux | Configure Linux Machines to be associated with a Data Collection Rule or a Data Collection Endpoint | `2ea82cdd-f2e8-4500-af75-67a2e084ca74` |
| Windows | Configure Windows Machines to be associated with a Data Collection Rule or a Data Collection Endpoint | `eab1f514-22e3-42e3-9a1f-e1dc9199355c` |

Set the policy parameters. The `scopeToSupportedImages` parameter prevents the policy from targeting operating systems that AMA doesn't support.

#### [Azure CLI](#tab/azure-cli)

Create `dcr-policy-parameters.json` with the following content:

```json
{
  "dcrResourceId": {
    "value": "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup/providers/Microsoft.Insights/dataCollectionRules/myFlexibleVmssDcr"
  },
  "effect": {
    "value": "DeployIfNotExists"
  },
  "resourceType": {
    "value": "Microsoft.Insights/dataCollectionRules"
  },
  "scopeToSupportedImages": {
    "value": true
  }
}
```

#### [Azure PowerShell](#tab/azure-powershell)

PowerShell passes these parameters directly in the policy assignment command.

---

Create the policy assignment. The following examples use the Linux policy definition. For Windows, replace `2ea82cdd-f2e8-4500-af75-67a2e084ca74` with `eab1f514-22e3-42e3-9a1f-e1dc9199355c`.

#### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az policy assignment create \
  --name vmss-flex-dcr \
  --display-name "Associate Flexible VMSS instances with a DCR" \
  --scope /subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup \
  --policy 2ea82cdd-f2e8-4500-af75-67a2e084ca74 \
  --params dcr-policy-parameters.json \
  --mi-system-assigned \
  --location eastus
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
New-AzPolicyAssignment `
  -Name vmss-flex-dcr `
  -DisplayName "Associate Flexible VMSS instances with a DCR" `
  -Scope "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup" `
  -PolicyDefinition (Get-AzPolicyDefinition -Name 2ea82cdd-f2e8-4500-af75-67a2e084ca74) `
  -PolicyParameterObject @{
    dcrResourceId = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup/providers/Microsoft.Insights/dataCollectionRules/myFlexibleVmssDcr"
    effect = "DeployIfNotExists"
    resourceType = "Microsoft.Insights/dataCollectionRules"
    scopeToSupportedImages = $true
  } `
  -IdentityType SystemAssigned `
  -Location eastus
```

---

The built-in DCR policy requires Monitoring Contributor and Log Analytics Contributor. Grant both roles to the assignment identity:

#### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az role assignment create \
  --assignee-object-id $(az policy assignment show \
    --name vmss-flex-dcr \
    --scope /subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup \
    --query identity.principalId \
    --output tsv) \
  --assignee-principal-type ServicePrincipal \
  --role "Monitoring Contributor" \
  --scope /subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup

az role assignment create \
  --assignee-object-id $(az policy assignment show \
    --name vmss-flex-dcr \
    --scope /subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup \
    --query identity.principalId \
    --output tsv) \
  --assignee-principal-type ServicePrincipal \
  --role "Log Analytics Contributor" \
  --scope /subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
New-AzRoleAssignment `
  -ObjectId (Get-AzPolicyAssignment `
    -Name vmss-flex-dcr `
    -Scope "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup").Identity.PrincipalId `
  -RoleDefinitionName "Monitoring Contributor" `
  -Scope "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup"

New-AzRoleAssignment `
  -ObjectId (Get-AzPolicyAssignment `
    -Name vmss-flex-dcr `
    -Scope "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup").Identity.PrincipalId `
  -RoleDefinitionName "Log Analytics Contributor" `
  -Scope "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup"
```

---

The policy uses the `DeployIfNotExists` effect with an evaluation delay of `AfterProvisioning`. When scale-out creates a new Flexible VM, Azure Policy evaluates the VM after provisioning and deploys its DCRA if the association doesn't exist.

## Remediate existing instances

Creating the assignments doesn't automatically remediate existing noncompliant VMs. Create remediation tasks for the existing instances. Run identity remediation first:

#### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az policy remediation create \
  --resource-group myResourceGroup \
  --name "vmss-flex-identity-remediation" \
  --policy-assignment vmss-flex-identity \
  --resource-discovery-mode ReEvaluateCompliance
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
Start-AzPolicyRemediation `
  -ResourceGroupName myResourceGroup `
  -Name "vmss-flex-identity-remediation" `
  -PolicyAssignmentId "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup/providers/Microsoft.Authorization/policyAssignments/vmss-flex-identity" `
  -ResourceDiscoveryMode ReEvaluateCompliance
```

---

After identity remediation completes, remediate DCR associations:

#### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az policy remediation create \
  --resource-group myResourceGroup \
  --name "vmss-flex-dcr-remediation" \
  --policy-assignment vmss-flex-dcr \
  --resource-discovery-mode ReEvaluateCompliance
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
Start-AzPolicyRemediation `
  -ResourceGroupName myResourceGroup `
  -Name "vmss-flex-dcr-remediation" `
  -PolicyAssignmentId "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup/providers/Microsoft.Authorization/policyAssignments/vmss-flex-dcr" `
  -ResourceDiscoveryMode ReEvaluateCompliance
```

---

For more information, see [Remediate noncompliant resources with Azure Policy](/azure/governance/policy/how-to/remediate-resources).

## Verify every VM

List the standard VM resources that belong to the Flexible scale set:

#### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az vm list \
  --resource-group myResourceGroup \
  --query "[?virtualMachineScaleSet.id=='/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup/providers/Microsoft.Compute/virtualMachineScaleSets/myFlexibleScaleSet'].{name:name,id:id,identity:identity.type}" \
  --output table
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
Get-AzVM -ResourceGroupName myResourceGroup |
  Where-Object {
    $_.VirtualMachineScaleSet.Id -eq "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup/providers/Microsoft.Compute/virtualMachineScaleSets/myFlexibleScaleSet"
  } |
  Select-Object Name, Id, Identity
```

---

For each VM returned, verify AMA and the DCRA. Replace `myFlexibleVm` with the VM name.

#### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az vm extension list \
  --resource-group myResourceGroup \
  --vm-name myFlexibleVm \
  --query "[?publisher=='Microsoft.Azure.Monitor'].{name:name,state:provisioningState}"

az monitor data-collection rule association list \
  --resource /subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup/providers/Microsoft.Compute/virtualMachines/myFlexibleVm \
  --query "[].{name:name,dcr:dataCollectionRuleId}"
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
Get-AzVMExtension `
  -ResourceGroupName myResourceGroup `
  -VMName myFlexibleVm |
  Where-Object Publisher -eq "Microsoft.Azure.Monitor"

Get-AzDataCollectionRuleAssociation `
  -ResourceUri "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup/providers/Microsoft.Compute/virtualMachines/myFlexibleVm"
```

---

Each VM should have:

- A system-assigned managed identity.
- An AMA extension with a provisioning state of `Succeeded`.
- A DCRA whose `dataCollectionRuleId` matches `/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup/providers/Microsoft.Insights/dataCollectionRules/myFlexibleVmssDcr`.

## Validate monitoring during scale-out

Optionally, add one VM to validate the policy path. Scaling out can incur additional charges.

#### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az vmss scale \
  --resource-group myResourceGroup \
  --name myFlexibleScaleSet \
  --new-capacity 4
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
Update-AzVmss `
  -ResourceGroupName myResourceGroup `
  -VMScaleSetName myFlexibleScaleSet `
  -SkuCapacity 4
```

---

Replace `4` with a capacity greater than the current capacity. After the VM finishes provisioning, rerun the verification commands. The identity policy is evaluated during resource creation. The DCR policy is evaluated after provisioning, so the per-VM DCRA can appear a few minutes after the VM.

Allow several more minutes for AMA to retrieve the DCR, collect the first sample, and send it to Azure Monitor.

- In the Azure portal, open the new VM resource and select **Metrics**.
- For Windows, select **Virtual Machine Guest** (`Azure.VM.Windows.GuestMetrics`).
- For Linux, select `azure.vm.linux.guestmetrics`.

For Log Analytics destinations, query the destination table instead. For example, AMA sends performance counters to the `Perf` table when the DCR uses the `Microsoft-Perf` stream.

## Troubleshoot the configuration

| Symptom | Resolution |
| --- | --- |
| VMs don't have a DCRA, but the Flexible scale set does | A scale set-level DCRA isn't inherited by Flexible VMs. Verify the DCR policy assignment and remediate existing VMs. |
| New VMs remain noncompliant | Verify the assignment scope, operating system policy, `scopeToSupportedImages` behavior, and policy assignment identity role assignments. |
| Existing VMs remain noncompliant | Create remediation tasks. Creating a policy assignment doesn't automatically remediate existing resources. |
| Existing VMs don't have AMA after the scale set model is updated | If the upgrade policy is Manual, apply the current model with `az vmss update-instances` or `Update-AzVmssInstance`. |
| AMA is provisioned but no guest data appears | Verify managed identity, the per-VM DCRA, DCR data sources and destinations, supported operating system, and outbound network connectivity. |
| Policy compliance hasn't refreshed | Trigger a policy compliance scan and allow time for evaluation. Verify the actual DCRA resources while compliance state refreshes. |

For agent diagnostics, see [Troubleshoot Azure Monitor Agent on Linux VMs and scale sets](/azure/azure-monitor/agents/azure-monitor-agent-troubleshoot-linux-vm) or [Troubleshoot Azure Monitor Agent on Windows VMs and scale sets](/azure/azure-monitor/agents/azure-monitor-agent-troubleshoot-windows-vm).

## Related content

- [Manage data collection rule associations in Azure Monitor](/azure/azure-monitor/data-collection/data-collection-rule-associations)
- [Install and manage Azure Monitor Agent](/azure/azure-monitor/agents/azure-monitor-agent-manage)
- [Collect data from virtual machines with Azure Monitor](/azure/azure-monitor/vm/data-collection)
- [Azure Policy built-in definitions for Azure Monitor](/azure/azure-monitor/fundamentals/policy-reference)
