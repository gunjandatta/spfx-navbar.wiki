# Create SPFx Project

## Create the Project Folder

Create the project folder, and navigate to it in your console. Below is the command to create the project.

```
yo @microsoft/sharepoint
```

Enter the following options:

* Solution Name: **spfx-navbar**
* Target Baseline: **SharePoint Online only (latest)**
* Location of Files: **Use the current folder**
* Type of Solution: **Extension**
* Extension Type: **Application Customizer**
* Extension Description: 

## Install Libraries

We will only need to install the libraries under the "dependencies" property of the package.json file, of the previous solution. Add them to the SPFx project.

```
npm i --save gd-sprest-bs
```

### [[Next Step|Step 2]]