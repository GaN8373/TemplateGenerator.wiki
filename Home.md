Welcome to the TemplateGenerator wiki!

# Generator GUI
![image](https://github.com/user-attachments/assets/e8d5c820-c1d6-456f-9198-13787ec313a3)

TeplateGroup: Template files local path dir

TypeMapping: dbtype to lang type

Path: out file path

namespace: inject to template string; lock: change path can update namespace, but can lock the namespace, make it not update.

GenerateTemplate: select generate template; from TemplateGroup
# Quick Start
### 1. export DefaultCSharp type mapping then change to you use lang
![image](https://github.com/user-attachments/assets/c3483a7d-4e71-428c-8c79-402c53829369)

detail: https://github.com/GaN8373/TemplateGenerator/wiki/TypeMapper

### 2. import you lang type mapper, remember to change the mapper name.
![image](https://github.com/user-attachments/assets/dfb3fcbb-1d1b-4e91-8cdb-a20960fed093)
### 3. use intellij.database tool, right click in table or schema
![image](https://github.com/user-attachments/assets/2e09ded5-9f47-456f-b794-8f5f1cbf80da)
### 4. select table and other config
![image](https://github.com/user-attachments/assets/c067b10e-2574-40e8-862f-11d531ab46fd)
### 5. click ok! you can find generate file in gui [Path]
# Examples
https://github.com/GaN8373/TemplateGenerator/tree/master/Templates