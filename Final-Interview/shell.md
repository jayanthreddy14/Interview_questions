1.disk_monitor

#!/bin/bash

# Set disk usage threshold
THRESHOLD=80

# Get disk usage percentage of root filesystem
USAGE=$(df -P / | awk 'NR==2 {gsub(/%/, "", $5); print $5}')

# Check whether disk usage exceeds threshold
if [ "$USAGE" -ge "$THRESHOLD" ]; then

    # Display alert message
    echo "ALERT: Disk usage is ${USAGE}%"

    # Send alert email if mail is configured
    echo "Disk usage on $(hostname) is ${USAGE}%" |
        mail -s "Disk Usage Alert" admin@example.com

else

    # Display normal status
    echo "Disk usage is normal: ${USAGE}%"

fi

-----------------------------------------------
2. service monitor


#!/bin/bash

# Service name to monitor
SERVICE="nginx"

# Check whether service is active
if systemctl is-active --quiet "$SERVICE"; then

    # Service is running
    echo "$SERVICE is running"

else

    # Service is not running
    echo "ALERT: $SERVICE is stopped"

    # Restart the service
    sudo systemctl restart "$SERVICE"

    # Verify service status after restart
    if systemctl is-active --quiet "$SERVICE"; then

        echo "$SERVICE restarted successfully"

    else

        echo "ERROR: Failed to restart $SERVICE"
        exit 1

    fi

fi


--------------------------------------------------
3. CPU Monitoring Script

#!/bin/bash

# Set CPU threshold
THRESHOLD=80

# Get CPU usage
CPU=$(top -bn1 | grep "Cpu(s)" | awk '{print int(100-$8)}')

# Check CPU usage
if [ "$CPU" -ge "$THRESHOLD" ]; then
    echo "ALERT: CPU usage is ${CPU}%"
else
    echo "CPU usage is normal: ${CPU}%"
fi


--------------------------------------------

4.Application Health Check Script

#!/bin/bash

# Application URL
URL="http://localhost:8080/actuator/health"

# Get HTTP status
STATUS=$(curl -s -o /dev/null -w "%{http_code}" "$URL")

# Check application status
if [ "$STATUS" = "200" ]; then
    echo "Application is healthy"
else
    echo "Application is unhealthy"
    exit 1
fi

--------------------------------------

5. Database Backup Script

#!/bin/bash

# Database details
DB_NAME="myappdb"
DB_USER="backupuser"

# Backup location
BACKUP_DIR="/backup/mysql"

# Create backup directory
mkdir -p "$BACKUP_DIR" || exit 1

# Generate backup filename
DATE=$(date +%Y%m%d)
BACKUP_FILE="$BACKUP_DIR/${DB_NAME}_${DATE}.sql"

# Take database backup
if mysqldump -u "$DB_USER" "$DB_NAME" > "$BACKUP_FILE"; then
    echo "Backup successful"
else
    echo "Backup failed"
    rm -f "$BACKUP_FILE"
    exit 1
fi

--------------------------------

6. log clean script (7 days)

#!/bin/bash

# Define log directory
LOG_DIR="/var/log/myapp"

# Define retention period
DAYS=7

# Check if directory exists
if [ ! -d "$LOG_DIR" ]; then
    echo "Log directory does not exist"
    exit 1
fi

# Delete log files older than 7 days
find "$LOG_DIR" -type f -name "*.log" -mtime +$((DAYS - 1)) -print -delete

# Check cleanup status
if [ $? -eq 0 ]; then
    echo "Log cleanup completed successfully"
else
    echo "Log cleanup failed"
    exit 1
fi