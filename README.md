# Active_Directory_Commands
most useful AD commands for Tier1 support level I have applied.
# Check IP Address
ipconfig
# Network connection issues - cannot connect
ipconfig /release
ipconfig /renew
# website connection issue
ipconfig /flushdns
# DNS Information
ipconfig /displaydns
# Test connection
ping google.com
ping <IP address>
# Trace route - connection issue
tracert google.com
# Check open ports - active connections
netstat -a
# Deeper network issue
netsh winshock reset
