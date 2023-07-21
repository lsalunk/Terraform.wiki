*****Challenge#1****
We can create 3tier environment by following below steps-
* 1. Create a VM on Azure portal into Resource group by providing network,disk,image type,sizing etc and download the template. It will download Parameter and template file which can be used into PowerShell automation.
2.Search for Deploy custom template option into Azure portal and browse the template file which you downloaded in previous step you can edit the parameters like network details, sizing as required for your second VM.

Same way we can created Azure SQL server and download its template and reuse for multiple SQL and DB creations

 * Infra creation using Terraform  
1. we can create into Git repo 
    main.tf                   // The primary entrypoint for terraform resources.
├── vars.tf                   // It contain the declarations for variables.
├── output.tf                 // It contain the declarations for outputs.
├── terraform.tfvars          // The file to pass the terraform variables values.

once above files are as per infra requirement run below terraform commands for execution

Step 0 terraform init

Step 1 terraform plan

Step 2 terraform validate

Step 3 terraform apply

*****Challenge#2****
Invoke-RestMethod -Headers @{"Metadata"="true"} -Method GET -NoProxy -Uri "http://169.254.169.254/metadata/instance?api-version=2021-02-01" | ConvertTo-Json -Depth 64

where 169.254.169.254 is only accessible from the VM 

*****Challenge#3****
> 
$object = '{"a":{"b"{"c":"d"}}}'
$key = "a/b/c"

function gey-keyvalue{
    Param($inputobject, $key)
    $jsonobject =$inputobject | Out-String | ConvertFrom-Json
    foreach($k in $key.Split("/")){
    $jsonobject = $jsonobject.$key
    }

    return $jsonobject
}

get-keyvalue -inputobject $object -key $key

$object = '{"x":{"y":{"z":"a"}}}'
$key = 'x/y/z'

