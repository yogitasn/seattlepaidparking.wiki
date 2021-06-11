* Provision a 2019-Datacenter Windows Azure VM. Access via RDP and setup Python, VSCode on the machine to execute the ingestion script
   * [[Reference](https://docs.microsoft.com/en-us/azure/storage/files/storage-files-quick-create-use-windows)] Instructions to Create and manage Azure Files share with Windows virtual machines

* Script to mount Azure file share is already handled and accessed in the ingestion script via Azure Key Vault.

Please follow below steps to secrets in Azure key vault
1. Click on connect on fileshare and note username and password
2. Register a application in Azure Active Directory
3. Add secrets fileshareusername and filesharepassword under Azure Key vault and set it to username and password in step 1

