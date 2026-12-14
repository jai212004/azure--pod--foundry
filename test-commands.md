# Test commands (Azure Cloud Shell)

1. `kubectl get nodes`
   Lists the cluster's machines. Result: 1 node, `Ready`.

2. `kubectl run testpod --image=curlimages/curl -it --rm -- sh`
   Starts a small pod with curl and opens a shell inside it. `-it` connects the keyboard, `--rm` deletes the pod on exit.

3. `nslookup foundry-jai-practice.cognitiveservices.azure.com` (inside the pod)
   Result: resolves through `foundry-jai-practice.privatelink.cognitiveservices.azure.com` to `10.224.0.5`.

4. `curl -i https://foundry-jai-practice.cognitiveservices.azure.com`
   Result: `200` from inside and outside. The bare address answers everyone, so it cannot show the difference.

5. `curl -i "https://foundry-jai-practice.cognitiveservices.azure.com/openai/models?api-version=2024-10-21"`
   No key. Result: `401` even from outside, because the key is checked before the network.

6. `KEY=$(az cognitiveservices account keys list -n foundry-jai-practice -g rg-azure-practice --query key1 -o tsv)`
   Saves the key in a shell variable without printing it. Check with `echo ${#KEY}` (prints only the length).

7. `curl -i -H "api-key: $KEY" "https://foundry-jai-practice.cognitiveservices.azure.com/openai/models?api-version=2024-10-21"`
   - From Cloud Shell: `403` "Public access is disabled. Please configure private endpoint."
   - From a pod started with `kubectl run testpod --image=curlimages/curl -it --rm --env="KEY=$KEY" -- sh`: `200` and the model list.

The key is never written to a file or committed.
