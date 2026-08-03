# CST8919_Lab3 - Azure Policy Lab

Course: CST8919 – DevOps Security and Compliance

## Video Demo

https://youtu.be/dBRnHDyCYfk

## Summary

MapleTech Solutions needed guardrails on Azure deployments. This lab builds three custom Azure Policies, groups them into a MapleTech Secure Foundation initiative, and assigns it to rg-policy-lab in enforce mode. Built with Azure CLI in PowerShell — rule JSON in policy-definitions/, screenshots in screenshots/.

## Policies

| Policy |  What it blocks |
|---|---|
| `Only-CanadaCentral`  | Any resource not in Canada Central (excludes `global`-scoped resources like DNS zones) |
| `Require-ProjectName-Tag` | Any resource missing a `ProjectName` tag |
| `Deny-Public-IP` |  Any `Microsoft.Network/publicIPAddresses` resource |

## Challenges

Lab account's "Owner" role wasn't really Owner. It granted * but subtracted policyDefinitions/write, policySetDefinitions/write, and policyAssignments/write in notActions
