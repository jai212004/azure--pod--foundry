# azure--pod--foundry

A pod in an AKS cluster (India South Central) calls an Azure AI Foundry Whisper model (UAE North) over a **private endpoint**. Foundry's public access is disabled, so it can only be reached from inside the cluster's network.

<img width="1425" height="907" alt="aks-foundry-private-link" src="https://github.com/user-attachments/assets/3a2195d8-131b-4531-b67b-f35b22405de4" />

# for step by step commands :- 
[test-commands](test-commands.md)

## Resources

| Resource | Name | Region | Purpose |
|---|---|---|---|
| Resource group | rg-azure-practice | India South Central | Holds everything for this exercise |
| AKS cluster | aks-azure-practice | India South Central | Free tier, 1 node (Standard_A2_v2), Azure CNI Overlay |
| Virtual network | aks-vnet-13191904 (10.224.0.0/16), subnet aks-subnet | India South Central | Created by AKS; the node and the private endpoint sit here |
| Private endpoint | pe-foundry-practice | India South Central | Private IPs 10.224.0.5 / .6 / .7 that lead into Foundry |
| Private DNS zones | privatelink.cognitiveservices.azure.com, privatelink.openai.azure.com, privatelink.services.ai.azure.com | Global | Inside the VNet, map Foundry's names to the private IPs |
| Azure AI Foundry | foundry-jai-practice | UAE North | Whisper deployment (Standard, 3 RPM); public network access **Disabled** |

## How it works

1. A pod calls Foundry by its normal name, `foundry-jai-practice.cognitiveservices.azure.com`.
2. Inside the VNet, the private DNS zone answers with `10.224.0.5`, the private endpoint's IP.
3. The request goes through the private endpoint to Foundry over Microsoft's network, not the public internet.
4. From outside the VNet, the name resolves to Foundry's public address, which refuses the request because public access is disabled.

The app code does not change: it uses the same Foundry URL either way.

## Test

Same key, same request, from two places:

| From | Result |
|---|---|
| Cloud Shell (outside the VNet) | `403` "Public access is disabled. Please configure private endpoint." |
| A pod in AKS (inside the VNet) | `200` and the list of models |


## What I learned

- A private endpoint must be in the same region as its VNet, but can lead to a resource in another region.
- Creating the endpoint builds the private road; disabling public access is what locks the public one.
- Private DNS zones make the normal name resolve to a private IP, but only inside the VNet.
- Foundry checks the key first (no key = `401`), then the network (wrong place = `403`).
- Azure for Students limits regions and model quota; Whisper was the model with quota in UAE North.

## Cost notes

The AKS node is billed while it runs: stop the cluster when not in use. The private endpoint has a small hourly charge: delete it when done. Deleting the resource group removes everything.
