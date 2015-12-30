# Initialize and start
```
update-rc.d postgresql enable
echo "spool /root/msf_console.log" > /root/.msf5/msfconsole.rc
```

# build database cache
```
db_rebuild_cache
```

