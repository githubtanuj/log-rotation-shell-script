Log rotation shell script 


🟢 1️⃣ Log Rotation Cleanup – Sample Logic (Shell)
🎯 Goal

Delete or compress old logs so disk doesn’t get full.

📌 Script Logic (Pseudo-Shell)
# Define log directory
LOG_DIR=/var/log/myapp

# Find log files older than 7 days
find $LOG_DIR -type f -name "*.log" -mtime +7 -exec gzip {} \;

# Remove compressed logs older than 30 days
find $LOG_DIR -type f -name "*.gz" -mtime +30 -delete
























🧠 How to explain in interview:

“I scan the log directory, compress logs older than 7 days, and delete very old logs to free disk space. This runs via cron.”
