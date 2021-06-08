After the VM downloads the Seattle Paid Parking(2012-Present) and Blockface datasets to file share, follow the below steps to move the data from file share to Azure data lake raw/historical, raw/delta and raw/blockface directory

Provision an Azure Data Factory service
Create Linked Services and Datasets for the File share and Azure Container
Create a pipeline with Copy Data activity to move the files from File Share to Azure Container