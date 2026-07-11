# BTP

BTP - starting point to SAP Business Solutions

Provides, administrative tools to organize accounts, security, services. Everything to configure environment.

https://www.youtube.com/watch?v=CFLW2hrsbUc

# BTP Trial

1. Create an SAP account at sap.com (the "Log On / Register" link). If you've ever had an SAP user (a P/S/C/D/I number) you can reuse it. - **You have to verify telephone number first!**
1. Go for: https://cockpit.hanatrial.ondemand.com/trial
1. Create trial account
1. In the cockpit, open your trial subaccount, then go to Instances and Subscriptions and create a new SAP HANA Cloud instance using SAP HANA Cloud Central.

# ABAP environment

<img width="1663" alt="image" src="https://github.com/user-attachments/assets/ba70a76e-bf9e-4f5d-9aa0-4d3c49d81be5" />

# SAP BAS - Business application studio

## Basic application creation

Create new project from template

<img width="1174" alt="image" src="https://github.com/user-attachments/assets/a2495648-8892-49ab-ad42-92d181fb8793" />

Create FIORI generator

<img width="2346" alt="image" src="https://github.com/user-attachments/assets/2dbe58b0-f8e5-43a5-90c4-daaf089b389b" />

Press basic version

<img width="1822" alt="image" src="https://github.com/user-attachments/assets/19a84477-6fde-4411-a205-a86903cd1d37" />

Select NONE data source

<img width="2540" alt="image" src="https://github.com/user-attachments/assets/c8986dc3-1db1-4fdf-9758-5de70f3f9ff8" />


<img width="1724" alt="image" src="https://github.com/user-attachments/assets/bd26ad71-a8b3-42ef-bac2-f57d94050ba7" />


## Editing the applicatoin

Edit views

<img width="1236" alt="image" src="https://github.com/user-attachments/assets/7bd9cd2d-fec1-457a-8478-dd11cfaac2ab" />

<img width="1754" alt="image" src="https://github.com/user-attachments/assets/27a911f8-f8a5-4cd4-844c-f8a8a70a31aa" />

# i18n properties

<img width="1748"  alt="image" src="https://github.com/user-attachments/assets/429cdef6-093b-460e-a067-3deccfe5857b" />

<img width="1470" alt="image" src="https://github.com/user-attachments/assets/27aa2a5c-ab70-45d0-96f7-f3ea57aa5eac" />

# Visual Studio Code development

```
npm i -g @sap/cds-dk 
```

VS code extensions

```
code --install-extension sapse.vscode-cds         # for .cds models
code --install-extension mechatroner.rainbow-csv  # for .csv files
code --install-extension qwtel.sqlite-viewer      # for .sqlite files
code --install-extension humao.rest-client        # for REST requests
code --install-extension dbaeumer.vscode-eslint   # for linting
```

If you have problem to find CDS on mac you have to add NMP global package

```
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Install VS code for Template Wizard

<img width="500" alt="image" src="https://github.com/user-attachments/assets/06d45848-2b7b-4165-9d2a-d4cde78c9a53" />



