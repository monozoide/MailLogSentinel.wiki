# Introduction

**MailLogSentinel** is a lightweight Python tool to:
- Monitor SASL authentication logs (`Postfix/Dovecot`)
- Extract and store authentication attempt data
- Generate daily summary reports

Key goals:
1. Easy integration (`cron `/ `systemd`)  
2. Efficient incremental processing  
3. Handle log rotation (`mail.log.1`, `mail.log.2.gz`)
