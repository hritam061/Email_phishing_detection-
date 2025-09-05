# 📧 Phishing Email Detection using Splunk  

This project demonstrates how to detect phishing emails using **Splunk SIEM** by analyzing email gateway logs.  
It simulates a **Security Operations Center (SOC)** workflow with log ingestion, queries, dashboards, alerts, and automated reporting.  

---

## 🚀 Project Overview  
- Detect phishing attempts using suspicious **subject keywords** (e.g., `password`, `urgent`, `click`, `win an iPhone`, `reward`).  
- Flag malicious **attachments** (`.exe`, `.js`, `.docm`).  
- Build a **Splunk Dashboard** with real-time visualizations.  
- Configure **Alerts** to trigger when phishing activity is detected.  
- Automate a **Daily Suspicious Email Report**.  

---

## 📂 Dataset  
- File: `large_sample_email_logs.csv`  
- Records: 100 (mix of phishing and safe emails).  
- Fields: `_time`, `sender`, `recipient`, `subject`, `attachment`, `src_ip`, `message_id`, `headers`.  

---

## 🔎 SPL Queries  

### Suspicious Subjects by Sender  
```spl
index=email_logs subject="*password*" OR subject="*urgent*" OR subject="*click*"
| stats count by sender, subject, recipient
