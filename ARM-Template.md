# Azure Resource Manager
 In general anyon premise or cloud based application are made up of components  Such as  a real or virtual machine, a storage account for keeping important configuration/data/files, and virtual network,web app, database, database server,REST API, 3rd party services ,Messaging service. So these are separate components but when get integrate it makes a meaningful interdependent  parts of a single entity. we would definitely would like You want to deploy, manage, and monitor them as a group. for example sometimes new version of code can releases or sometimes say new version of supporting software release we would like them to be deployed together rather than deploying each on as single component which is time taking and may not help in validating  the deployment .Azure Resource Manager enables  us to manage resources in your solution as a group. We  can deploy, update, or delete all the resources for your solution in a single, coordinated operation. We  use a template for deployment and that template can work for different environments such as testing, staging, and production. 

The way to do this by  designing a template by addressing a syntax and semantics through encapsulation of proper values ,grouping them into a group and deploying them.


> How to create a  Template?

A  bare bone ARM template skeleton  looks like below
<pre>
{
    "$schema": "http://schema.management.azure.com/schemas/2015-01-01/deploymentTemplate.json#",
    "contentVersion": "",
    "parameters": {  },
    "variables": {  },
    "resources": [  ],
    "outputs": {  }
}</pre>

<b>$schema</b>	:->Location of the JSON schema file that describes the version of the template language. Allways usr the URL shown in skeleton. This fiels is required<br>
<b>contentVersion</b>	:->Version of the template (such as 1.0.0.0). You can provide any value for this element. this field is orequired.<br>
<b>parameters</b> :->Values that are provided when deployment is executed to customize resource deployment.<br>
<b>variables:</b>-> Values that are used as JSON fragments in the template to simplify template language expressions. its optional<br>
<b>resources</b>:->Resource types that are deployed or updated in a resource group. this is a required field <br>
<b>outputs</b>	:->Values that are returned after deployment. its optional<br>
Below is a syntax of a fully matured ARM template skeleton
<pre> 
{
    "$schema": "http://schema.management.azure.com/schemas/2015-01-01/deploymentTemplate.json#",
    "contentVersion": "",
    "parameters": {  
        "<parameter-name>" : {
            "type" : "<type-of-parameter-value>",
            "defaultValue": "<default-value-of-parameter>",
            "allowedValues": [ "<array-of-allowed-values>" ],
            "minValue": <minimum-value-for-int>,
            "maxValue": <maximum-value-for-int>,
            "minLength": <minimum-length-for-string-or-array>,
            "maxLength": <maximum-length-for-string-or-array-parameters>,
            "metadata": {
                "description": "<description-of-the parameter>" 
            }
        }
    },
    "variables": {
        "<variable-name>": "<variable-value>",
        "<variable-object-name>": {
            <variable-complex-type-value>
        },
        "<variable-object-name>": {
            "copy": [
                {
                    "name": "<name-of-array-property>",
                    "count": <number-of-iterations>,
                    "input": {
                        <properties-to-repeat>
                    }
                }
            ]
        },
        "copy": [
            {
                "name": "<variable-array-name>",
                "count": <number-of-iterations>,
                "input": {
                    <properties-to-repeat>
                }
            }
        ]
    },
    "resources": [
      {
          "condition": "<boolean-value-whether-to-deploy>",
          "apiVersion": "<api-version-of-resource>",
          "type": "<resource-provider-namespace/resource-type-name>",
          "name": "<name-of-the-resource>",
          "location": "<location-of-resource>",
          "tags": {
              "<tag-name1>": "<tag-value1>",
              "<tag-name2>": "<tag-value2>"
          },
          "comments": "<your-reference-notes>",
          "copy": {
              "name": "<name-of-copy-loop>",
              "count": "<number-of-iterations>",
              "mode": "<serial-or-parallel>",
              "batchSize": "<number-to-deploy-serially>"
          },
          "dependsOn": [
              "<array-of-related-resource-names>"
          ],
          "properties": {
              "<settings-for-the-resource>",
              "copy": [
                  {
                      "name": ,
                      "count": ,
                      "input": {}
                  }
              ]
          },
          "resources": [
              "<array-of-child-resources>"
          ]
      }
    ],
    "outputs": {
        "<outputName>" : {
            "type" : "<type-of-output-value>",
            "value": "<output-value-expression>"
        }
    }
}
</pre>
