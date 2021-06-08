Python script for downloading the files from Seattle Open Data to Azure file share.

Paid Parking Data is available for the city of Seattle from 2012 to the Present. Except for the year 2020 (pandemic) all other years had file size of about 42 GB. Downloading the files was not straightforward as each file has a unique code associated with it. To fully automate the ingestion process, the code was extracted via an python automation script using Selenium and Headless Chrome browser.

To make the script work, we need a chrome driver that matches the user's chrome browser version. The script was triggered on Azure VM and saved to Azure file share. The download process for a single 42 GB file took about 3 hours i.e. 8 * 3 =24 hours to download files for the year 2012-2019 and 1.5 hours to download file for the year 2020

The script also downloads the Seattle Blockface data.