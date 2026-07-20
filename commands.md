# Deployment Commands

## 1. Create resource group
az group create --name rg-portfolio-web --location southeastasia

## 2. Create VM
az vm create \
  --resource-group rg-portfolio-web \
  --name vm-web-server \
  --image Ubuntu2404 \
  --size Standard_B2ats_v2 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --public-ip-sku Standard

## 3. Open port 80
az vm open-port --resource-group rg-portfolio-web --name vm-web-server --port 80

## 4. Verify NSG rules
az network nsg rule list --resource-group rg-portfolio-web --nsg-name vm-web-serverNSG --output table

## 5. SSH into VM
ssh azureuser@<public-ip>

## 6. Install nginx (on VM)
sudo apt update
sudo apt install nginx -y
systemctl status nginx

## 7. Deploy custom page (from local)
scp ~/azure-web-portfolio/index.html azureuser@<public-ip>:/home/azureuser/

## 8. Move into nginx root (on VM)
sudo cp ~/index.html /var/www/html/index.html

## 9. Cleanup
az group delete --name rg-portfolio-web --yes --no-wait
