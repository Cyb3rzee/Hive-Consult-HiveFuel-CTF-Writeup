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
