# Hive-Consult-HiveFuel-CTF-Writeup
This is the walkthrough of the vulnerable Hivefuel web application by HIVE Consult. This repository contain the comprehensive solutions to the following 11 vulnerabilities discovered in the web application.

[V1]  Mass Assignment             
[V2]  IDOR — Transaction History  
[V3]  JWT Forgery (weak secret)    
[V4]  Blind SQL Injection          
[V5]  SSRF — Price Feed URL        
[V6]  Price Tampering (BOPLA)      
[V7]  Race Condition               
[V8]  XXE — Delivery Manifest      
[V9]  LFI — Report Template        
[V10] Insecure File Upload → RCE   
[V11] Broken Access Control        
[V12] Chain: SSRF→JWT→Upload→RCE   

# Overview
HiveFuel is a fictional nationwide fuel distribution and gas station management platform used by HIVE Energy Ltd. It manages fuel inventory, pump transactions, delivery scheduling, staff payroll, and customer loyalty accounts across multiple stations. It was created by HIVE Consult and Nana Sei Anyemedu for security training and testing for cybersecurity enthusiast and security professionals.

<img width="1347" height="633" alt="2026-08-05_22-19" src="https://github.com/user-attachments/assets/97eb8ce4-8e03-480e-b389-8d0067016b81" />

# Lab Setup
To setup our environment to be able to run the lab locally, we have to clone the repository as usual, go to the directory and run the command docker-compose up --build to start the docker

<img width="1346" height="569" alt="2026-07-01_1" src="https://github.com/user-attachments/assets/4bca9eb5-8e6e-4f43-b4c8-89ad3789403c" />

To confirm our docker is up and run and the URL we are browsing to, run the command docker ps

<img width="1267" height="73" alt="2026-07-01_2" src="https://github.com/user-attachments/assets/da605404-5748-4432-ba97-90cb0f80912e" />

From the image above, we can see that we are browsing to localhost using the port 9005. Copy and paste the URL in the browser to start testing.

# IDOR — Transaction History (v2)
IDOR (Insecure Direct Object Reference) is a vulnerability where an application lets a user access someone else’s data by changing an identifier, without properly checking permission.

# Exploitation
I created an account and login.  

<img width="945" height="285" alt="2026-07-01_4" src="https://github.com/user-attachments/assets/7d1685c7-000c-46d7-b03a-751c8005c39d" />

From the dashboard I could see a transaction lookup field so I put a number and changed it to 1 which I was able to see another customer's transactions details plus credit card data

<img width="949" height="484" alt="2026-07-01_3" src="https://github.com/user-attachments/assets/f73ea07f-c059-4deb-a088-0ff9f150d2d7" />

# Remediation
1. Make sure the logged-in user owns the resource they are requesting.
2. Don't trust IDs from the user. Verify that the ID belongs to the current user.
3. Use access-control checks on the server, not just in the frontend.
4. Return only data the user is allowed to see.
5. Use unpredictable IDs such as UUIDs as an extra layer, but don't rely on them alone

# Price Tampering (BOPLA) (v6)
BOPLA (Broken Object Property Level Authorization) is a vulnerability where an application lets a user view or change object properties they should not have access to.

# Exploitation
To test this vulnerability, I manipulated the diesel price by adding a negative sign. When I sent the request, the total price reduced.

<img width="948" height="302" alt="2026-07-01_5" src="https://github.com/user-attachments/assets/3563dfb2-64e8-4e1b-8580-e39f6630cbe4" />

# Remediation
1. Don't trust prices sent by the client.
2. Get the actual price from the server/database.
3. Calculate the total on the server, not in the browser.
4. Ignore or reject unauthorized fields such as price, role, balance, or isAdmin.
5. Use an allowlist of fields users are permitted to modify.
6. Validate important values again on the server before saving the transaction.

# SSRF (v5)
SSRF (Server-Side Request Forgery) is a vulnerability where an attacker tricks a server into sending requests to a location the attacker should not be able to access.

# Exploitation
