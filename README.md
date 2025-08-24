# SAP CPI Project - S/4HANA to SuccessFactors Integration

## 📌 Overview
This project demonstrates an integration between **SAP S/4HANA** and **SAP SuccessFactors** using **SAP Cloud Platform Integration (CPI)**.  
The iFlow extracts **Employee Job Data (EmpJob)** from S/4HANA and sends it to SuccessFactors using the OData API.

## 🚀 Flow Steps
1. **Sender**: S/4HANA (XML format)
2. **Message Mapping**: Map S/4HANA fields to SuccessFactors EmpJob entity
3. **XML to JSON Converter**
4. **Content Modifier**: Add headers (Content-Type, Accept)
5. **Receiver**: SuccessFactors OData API (HTTPS)

## ⚙️ Technologies
- SAP CPI (Integration Suite)
- SAP S/4HANA
- SAP SuccessFactors
- OData API
- JSON/XML Mapping

## 📂 Files
- `/iflow/EmpJob_S4_to_SF.zip` → The iFlow export
- `/docs/screenshots/iflow_design.png` → iFlow diagram
- `README.md` → Documentation

## 🔑 Note
Sensitive credentials (tokens, API keys, etc.) are not included for security.
