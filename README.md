# Lab 36 — User-Assigned Managed Identity (Common-Sense, Plain-Talk Version)

## Purpose of This Lab

This lab explains, step by step, how a **user-assigned managed identity** is created, attached, and granted access so that a **Virtual Machine (VM)** can write data to an **Azure Storage Account** without using secrets, keys, or passwords.

The goal is not to rush through commands, but to clearly understand:
- What each object is
- Why it exists
- What changes after each step
- What does *not* change

---

## Scenario (Fully Defined, No Missing Names)

We are working with the following concrete objects:

- **Virtual Machine:** `ReportVM01`  
  This VM runs a script that generates reports.

- **Storage Account:** `reports01`  
  This storage account stores report output as blobs.

- **User-Assigned Managed Identity:** `uami-reporting`  
  This identity will be used by the VM to authenticate to Azure.

- **Resource Group:** `RG-App`  
  All resources in this lab live in this resource group.

### Requirement

- The VM must write data to the storage account.
- No secrets, keys, or certificates are allowed.
- Access must be granted using **Azure RBAC**.
- The VM must authenticate using a **user-assigned managed identity**.

---

## Core Concept (Plain Language)

Before any code, lock this in:

- **Identity** answers: *“Who are you?”*
- **Authentication** answers: *“Are you allowed to act as this identity?”*
- **Authorization** answers: *“What are you allowed to do?”*

Azure treats these as **separate responsibilities**.
No single command performs more than one of them.

---

## Step 1 — Create the User-Assigned Managed Identity


New-AzUserAssignedIdentity `
  -ResourceGroupName RG-App `
  -Name uami-reporting `
  -Location eastus
What this does
Creates a managed identity resource named uami-reporting

Automatically creates a service principal in Microsoft Entra ID

That service principal now has:

An object ID (principalId)

No permissions

No access to anything

At this point, the identity exists, but it is unused.

What this does NOT do
Does not allow any VM to use the identity

Does not grant access to storage

Does not assign any permissions

Think of this step as creating a badge, but not giving it to anyone and not authorizing it for any building.

Step 2 — Attach the Identity to the Virtual Machine

Set-AzVM `
  -ResourceGroupName RG-App `
  -Name ReportVM01 `
  -AssignIdentity `
  -UserAssignedIdentityId "/subscriptions/<subid>/resourceGroups/RG-App/providers/Microsoft.ManagedIdentity/userAssignedIdentities/uami-reporting"
What this does
Allows the VM ReportVM01 to authenticate as uami-reporting

Azure will now issue access tokens to the VM for this identity

The VM can now say:

“I am acting as uami-reporting.”

What this does NOT do
Does not grant access to storage

Does not assign any RBAC role

Does not change permissions anywhere

Authentication is now possible, but access is still denied.

Step 3 — Retrieve the Identity’s Object ID (principalId)

$identity = Get-AzUserAssignedIdentity `
  -ResourceGroupName RG-App `
  -Name uami-reporting

$principalId = $identity.PrincipalId

Why this step exists
Azure RBAC does not work with:

VM names

Identity names

Resource names

Azure RBAC only understands Microsoft Entra ID object IDs.

This step retrieves the exact identifier that RBAC uses to evaluate access.

What this does NOT do
Does not authenticate anything

Does not grant access

Does not modify permissions

This step is purely informational, but necessary.

Step 4 — Grant the Identity Access to the Storage Account (RBAC)

New-AzRoleAssignment `
  -ObjectId $principalId `
  -RoleDefinitionName "Storage Blob Data Contributor" `
  -Scope "/subscriptions/<subid>/resourceGroups/RG-App/providers/Microsoft.Storage/storageAccounts/reports01"
What this does
Grants the identity uami-reporting permission to:

Read and write blobs

In the storage account reports01

This permission is enforced by Azure RBAC

This is the only step where access is granted.

What this does NOT do
Does not authenticate the VM

Does not issue tokens

Does not attach identities

Authorization happens here — nowhere else.

What the VM Can Do After All Steps
After all four steps:

ReportVM01 can authenticate as uami-reporting

Azure issues a token to the VM

The token represents:

The identity uami-reporting

With RBAC permissions assigned at the storage account scope

The script on the VM can now write blobs to reports01

No secrets were used.
No keys were stored.
No passwords exist.

Responsibility Summary (Common Sense Table)
Step	             What Changed	     What Did Not
Create identity	     Identity exists	     No access
Attach to VM	     VM can authenticate	  No access
Get principalId	     RBAC target known	     No access
Assign RBAC role	 Access granted	        No authentication change

Final Plain-Language Lock-In
Creating an identity does not grant access

Attaching an identity does not grant access

Only RBAC grants access

RBAC always targets a principalId, not a name