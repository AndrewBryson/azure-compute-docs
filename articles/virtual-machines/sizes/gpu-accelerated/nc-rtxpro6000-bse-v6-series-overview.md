--- 
title: NC_RTXPRO6000BSE_v6 Size Series Overview
description: Overview and FAQs for NC_RTXPRO6000BSE_v6-series sizes 
author: yangnicole-ml 
ms.service: azure-virtual-machines 
ms.subservice: sizes 
ms.topic: concept-article 
ms.custom: references_regions
ms.date: 06/03/2026 
ms.author: abelw 
ms.reviewer: yangnicole 
--- 

# NC RTX PRO 6000 Blackwell v6 sizes series overview

The NCv6-series is a single virtual machine (VM) family for single-node compute, virtual desktop infrastructure (VDI), and gaming workloads. Below we outline general information and onboarding for the NCv6-series. 

## VM Software Driver Installation 

**Linux** 

For information on installing NVIDIA GPU drivers on N-series VMs (including NCv6-series) running Linux - refer to [the documentation](/azure/virtual-machines/linux/n-series-driver-setup#install-grid-drivers-on-ncv6-rtx-pro-6000-bse-vms).   

**Windows** 

For information on installing NVIDIA GPU drivers on N-series VMs (including NCv6-series) running Windows  – refer to [the documentation](/azure/virtual-machines/windows/n-series-driver-setup#nvidia-gridvgpu-drivers). 



## Supported Operating Systems (OS) and Versions 
| OS Family | Versions | 
| --- | --- | 
| Windows | •	Windows 11 26H2 (including all supported Windows 11 releases up to 26H2. Windows Enterprise multi-session not supported). | 
| Windows Server | •	Windows Server 2025 <br> •	Windows Server 2022| 
| Ubuntu | •	Ubuntu 26.04 LTS <br> •	Ubuntu 24.04 LTS <br> •	Ubuntu 22.04 LTS <br> •	Ubuntu 20.04 LTS| 
| Red Hat Enterprise Linux (RHEL) | •	RHEL 10.2 <br> •	RHEL 9.8| 
| SUSE Linux Enterprise Server |• SUSE Linux Enterprise Server 16.0 | 

## HPC Image
If you would like to create an NCv6-series VM using an [HPC image](/azure/virtual-machines/azure-hpc-vm-images), please use the following commands and replace the vmname, username, resourcegroup, and VM size inputs as necessary: 
   ```
vmname="myVM"
username="azureuser"
resourcegroup="myresourcegroup"
az vm create \
    --resource-group $resourcegroup \
    --name $vmname \
    --image azure-hpc:ubuntu-hpc-test:2404-rtx:latest \
    --size Standard_NC144lds_xl_RTXPRO6000BSE_v6 \
    --public-ip-sku Standard \
    --admin-username $username \
    --generate-ssh-keys
   ```

