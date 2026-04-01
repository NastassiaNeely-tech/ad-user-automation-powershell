# AWS Lab: Creating Active Directory Users with PowerShell

## 📌 Overview
This lab demonstrates how to automate user creation in Active Directory using a PowerShell script on a Windows EC2 domain controller. This approach improves efficiency and scalability compared to manual user creation.

---

## 🎯 Objective
- Create a PowerShell script to automate user creation
- Execute the script in an elevated PowerShell session
- Verify user creation in Active Directory
- Demonstrate repeatable automation by modifying the script

---

## 🎥 Video Walkthrough
[Click here to watch the Loom walkthrough] https://www.loom.com/share/2b5602a9448541e092039a6a9e9ed5fa

---

## 🛠️ Technologies Used
- AWS EC2 (Windows Server Domain Controller)
- Active Directory
- Windows PowerShell

---

## 🧠 Key Skills Demonstrated
- PowerShell scripting for automation
- Active Directory user provisioning
- File system navigation in Windows Server
- Script execution and validation
- Automation of administrative tasks

---

## 📸 Key Visual Highlights

### 1. Creating Scripts Folder in C Drive
<img width="1855" height="995" alt="Screenshot 2026-04-01 130657" src="https://github.com/user-attachments/assets/7c431a1e-c67b-4dd9-8baa-7c9dd779cd0e" />


### 2. PowerShell Script Content

```powershell
# Variables
$firstname = "Jane"
$lastname = "Doe"
$username = "jdoe"
$password = "P@ssword1234!"
$domainName = "ADlab.local"

# Convert password to secure string
$securePassword = ConvertTo-SecureString $password -AsPlainText -Force

# Create new Active Directory user
New-ADUser -Name "$firstname $lastname" `
           -GivenName $firstname `
           -Surname $lastname `
           -SamAccountName $username `
           -UserPrincipalName "$username@$domainName" `
           -AccountPassword $securePassword `
           -Enabled $true

# Confirmation message
Write-Host "User '$username' was created successfully."
```

---

### 3. Creating PowerShell Script File
<img width="1901" height="998" alt="Screenshot 2026-04-01 130758" src="https://github.com/user-attachments/assets/414a9537-617f-4dad-a643-c708c8fc8aa2" />

### 4. Running PowerShell as Administrator
<img width="1895" height="984" alt="Screenshot 2026-04-01 131004" src="https://github.com/user-attachments/assets/da2fe5dc-1c47-46af-9e0c-8a0132733314" />

### 5. Script Execution Success Message
<img width="1898" height="994" alt="Screenshot 2026-04-01 131059" src="https://github.com/user-attachments/assets/b34b67a2-4579-47cd-be53-59e07b13f70d" />

### 6. User Verified in Active Directory
<img width="1890" height="985" alt="Screenshot 2026-04-01 131143" src="https://github.com/user-attachments/assets/c0959d26-a34b-4498-accf-2feef2fcffe4" />

### 7. Editing Script to Create a Different User
<img width="1909" height="1000" alt="Screenshot 2026-04-01 131230" src="https://github.com/user-attachments/assets/40d10edd-30f8-42d1-ba57-6470bbe7eff1" />

### 8. Additional User Verified in Active Directory
<img width="1899" height="980" alt="Screenshot 2026-04-01 131317" src="https://github.com/user-attachments/assets/eb0feb2e-9194-440c-9c09-60c12faf6bf9" />




---

## 🔄 Full Step-by-Step Process

### 1. Navigate to C Drive
- Click the **folder icon** (File Explorer)
- Click **This PC**
- Open the **C: Drive**

### 2. Create Scripts Folder
- Right-click → **New Folder**
- Name it: **scripts** (for example)
- Open the folder
- Right-click → **New → Text Document**
- Name it: **create AD user** (for example)

### 3. Create PowerShell Script
- Open the text document
- Paste the PowerShell script (provided separately)
- Click **File → Save As**
- Change file extension to: **.ps1**
- Save the file

> 💡 Tip: When reusing the script, update:
> - First Name  
> - Last Name  
> - Username  

### 4. Verify Domain Name
- Confirm the domain in the script: in this lab it is called **ADLab.local** 

### 5. Open Active Directory
- Launch **Active Directory Users and Computers**

### 6. Open PowerShell as Administrator
- Search for **PowerShell**
- Right-click → **Run as Administrator**

### 7. Execute Script
- Copy the script contents
- Paste into PowerShell
- Click **Paste anyway**
- Press **Enter**
- Confirm message:  
  **"User (name) was created successfully"**

### 8. Verify User in Active Directory
- Return to Active Directory
- Refresh or reopen if needed
- Confirm the new user appears

---

## 🔁 Optional: Create Additional Users

### 9. Modify Script
- Update:
  - First Name  
  - Last Name  
  - Username  

### 10. Copy Updated Script
- Copy the edited script

### 11. Execute Again
- Paste into PowerShell
- Press **Enter**
- Confirm success message

### 12. Verify New User
- Check Active Directory
- Confirm additional user appears

---

## 🔐 Security Considerations
- Avoid hardcoding sensitive credentials in scripts  
- Use secure password handling methods in production  
- Limit script execution permissions  
- Follow least privilege principles  
- Audit script usage and changes  

---

## 🚀 Outcome
Successfully automated Active Directory user creation using PowerShell, demonstrating scripting, automation, and scalable identity management practices.
