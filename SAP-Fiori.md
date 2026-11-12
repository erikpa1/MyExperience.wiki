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

<img width="1663" alt="image" src="assets/sap-fiori-01.png" />

# SAP BAS - Business application studio

## Basic application creation

Create new project from template

<img width="1174" alt="image" src="assets/sap-fiori-02.png" />

Create FIORI generator

<img width="2346" alt="image" src="assets/sap-fiori-03.png" />

Press basic version

<img width="1822" alt="image" src="assets/sap-fiori-04.png" />

Select NONE data source

<img width="2540" alt="image" src="assets/sap-fiori-05.png" />


<img width="1724" alt="image" src="assets/sap-fiori-06.png" />


## Editing the applicatoin

Edit views

<img width="1236" alt="image" src="assets/sap-fiori-07.png" />

<img width="1754" alt="image" src="assets/sap-fiori-08.png" />

# i18n properties

<img width="1748"  alt="image" src="assets/sap-fiori-09.png" />

<img width="1470" alt="image" src="assets/sap-fiori-10.png" />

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

<img width="500" alt="image" src="assets/sap-fiori-11.png" />



