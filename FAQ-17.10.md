# Downloading T-Pot

Go to the [T-Pot 17.10 release page](https://github.com/dtag-dev-sec/tpotce/releases/tag/17.10) and scroll all the way down to the bottom where you will find the **Download Section**.

# Reconfigure ews.cfg

### 1. Extract `ews.cfg` from running container:
```
docker exec -it ewsposter ash
cd /opt/ewsposter/
cp ews.cfg /data/ews/conf/
exit
```
 
### 2. Stop T-Pot service
```
systemctl stop tpot
```
 
### 3. Adjust `tpot.yml`:
```
vi /opt/tpot/etc/tpot.yml

[...]
# Ewsposter service
  ewsposter:
    container_name: ewsposter
    restart: always
    networks:
     - ewsposter_local
    env_file:
     - /opt/tpot/etc/compose/elk_environment
    image: "dtagdevsec/ewsposter:1710"
    volumes:
     - /data:/data
     - /data/ews/conf/ews.ip:/opt/ewsposter/ews.ip
     - /data/ews/conf/ews.cfg:/opt/ewsposter/ews.cfg
[...]
```
 
### 4. Modify `ews.cfg` according to your own taste or as instructed and set correct permissions:
```
vi /data/ews/conf/ews.cfg
chmod 760 /data/ews/conf/ews.cfg
chown tpot:tpot /data/ews/conf/ews.cfg
```

### 5. Start T-Pot service
```
systemctl start tpot
```
