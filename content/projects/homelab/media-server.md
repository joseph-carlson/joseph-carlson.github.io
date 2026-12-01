---
date: 2026-08-23
draft: false
title: 'Media Server (Jellyfin, Navidrome, & DNS Rewrites)'
hidden: false
tags: 
  - all
  - homelab
---

Streaming platforms leave a lot to be desired in the year 2026. Why pay Netflix when I can spend hundreds of dollars on hardware, hours of my time acquiring and ripping physical media, self-host a streaming service, then access that service over my VPN? This article is a little more hands off because I didn't take screenshots throughout the process, and quite frankly I can't be bothered to run through this setup again for those screenshots. Whether it's creating a VM, installing docker compose, or following the setup wizards for your media servers of choice, those are the easy parts. Rather than bore you with those details, I'll outline my design implentation for this setup along with some tips and tricks along the way.

## 1. Create Windows VM and Install Apps

If you're on Windows, I advise creating a Windows ISO which automatically bypasses the Windows 11 hardware requirements with Rufus. Otherwise, you can edit the registry and make the required changes for your system immediately after you boot to the installer. 
- Shift+F10
- CMD > Regedit
- Navigate to HKEY_LOCAL_MACHINE\SYSTEM\Setup
- Right Click > New Key > Name the key LabConfig
- Within LabConfig > Create the following DWORD (32 bit) values and set to 1
  - BypassTPMCheck
  - BypassSecureBootCheck
  - BypassCPUCheck
  - BypassRAMCheck
  - BypassCPUCheck

Now you may wonder, why install Windows? Linux is much more lightweight and stable. Well, some apps just aren't available for Linux, and sometimes those apps are the golden standard I want to stick by. Rest assured, the Windows VM will only be on while actively ripping media or editing the metadata. 

- [Exact Audio Copy](https://www.exactaudiocopy.de/download/): Secure Mode Enabled with AccurateRip ensures bit-perfect copies of CD tracks. I personally rip to FLAC (free lossless audio codec) for archival quality.
- [Mp3tag](https://www.mp3tag.de/en/download.html): Editing metadata of ripped music.
  - [Ben Dodson iTunes Artwork Finder](https://bendodson.com/projects/itunes-artwork-finder/): Great resource for quickly finding album cover art.
- [MakeMKV](https://www.makemkv.com/download/): The only app I'm aware of that can rip BluRay discs bypassing the AACS encryption.
- [Handbrake](https://handbrake.fr/downloads.php): While it's available on Linux, I have it installed here so I can transcode the MKV files to MP4. 


## 2. Configure Storage & Disc Drives

Next you realize, this VM must have access to both a disc drive and media folders. Passing through the disc drive as a USB device is the easiest method in my experience, as things get more complicated when you try to pass through a SATA controller to VMs, especially when the SATA controller also manages storage. Assuming the disc drive is passed through via USB and there are SATA connections avaialble on your server for storage, you can create a ZFS pool or configure the RAID array in the BIOS. Alternatively, you could use mdadm to create a software RAID5 array which can be partitioned and formatted as NTFS then passed through to the VM. Ultimately, there are many ways to accomplish this and there's not necessarily a right or wrong way (as long as it works).


{{< code lang="bash" >}}
# install requisite packages
apt install mdadm ntfs-3g parted
# create the RAID5 array with the devices 
# you can find the available devices with the lsblk command
mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sda /dev/sdb /dev/sdc
# wipes any existing filesystem
wipefs -a /dev/md0
# partition the RAID array 
parted /dev/md0
mklabel gpt
mkprimary ntfs 0% 100%
quit
# create the NTFS file system
mkfs.ntfs -f /dev/md0p1

# pass through to guest OS
# 110 is the host ID
# sata0 is the interface
# /dev/md0 is the device
qm set 110 -sata0 /dev/md0
{{< /code >}}

Remeber, if you opt for RAID, redundancy is not a backup. Best practice is to follow the 3-2-1 rule. 3 copies of your data across two different mediums with one offsite copy. This will help ensure data is not lost in the event of a drive failure or environmental disaster.

Now because my media server is on my laptop, I'll be passing through an old 1 TB SSD as a USB device to the VM. This is simple to do through the Proxmox UI within the Hardware tab of the VM. In Windows, ensure the drive is assigned a letter and that's all there is to it. In linux, it's best practice to find the UUID of the device and add it to the /etc/fstab file to ensure it's mounted to the correct place when the docker containers start.

{{< code lang="bash" >}}
# create the mount point
mkdir -p /mnt/media

# find the UUID of your drive
lsblk

# edit the /etc/fstab to mount the drive on start
nano /etc/fstab
{{< /code >}}

{{< code lang="" >}}
# add the line below to the bottom of the fstab file
UUID=YOUR_UUID /mnt/media exfat defaults,uid=1000,gid=1000,nofail 0 2
{{< /code >}}

Lastly, reboot your VM and ensure the drive has been mounted at the correct place


Note: DO NOT pass through the same USB data drive to more than one VM. This risks corrupting data because both operating systems have their own cache and make their own assumptions about disk state. If more than one VM requires access, one VM should serve a network share to the other.

### 2. b. Configure Network Share with Samba

{{< code lang="bash" >}}
# install samba
apt install samba

# edit the configuration file
nano /etc/samba/smb.conf

{{< /code >}}

{{< code lang="conf" >}}
# add to end of configuration of /etc/samba/smb.conf
[Media]
  path = /mnt/media
  browseable = yes
  read only = no
  guest ok = no
  valid users = username
  force user = username
{{< /code >}}

{{< code lang="bash" >}}
# add the user and configure password
smbpasswd -a username
# enable user access
smbpasswd -e username

# restart the samba service
systemctl restart smbd
# configure samba to start at system boot
systemctl enable smbd
{{< /code >}}


{{< code lang="cmd" >}}
# map network share from Windows VM
net use Z: \\192.168.42.11\Media password /User:username /persistent:yes
{{< /code >}}

## 3. Install and Configure Media Server(s)

While I can host the media server on Windows, and I did that extact for months, I eventually migrated to docker containers hosted in a Debian VM. 

Before installing Jellyfin or Navidrome, we need to install Docker Compose. Follow the setup instructions from the Docker official website because they may change by the time your're reading this. 

[Docker Compose Linux Install Page](https://docs.docker.com/compose/install/linux/)

Once installed, I have opted for the below file structure to organize the containers

- Below will be the location of the docker compose files
  - \home\joseph\docker-compose\jellyfin\docker-compose.yml
  - \home\joseph\docker-compose\navidrome\docker-compose.yml
- Below will be the location where each container will store it's data
  - \home\joseph\data\jellyfin
  - \home\joseph\data\navidrome

{{< code lang="yml" >}}
services:
  jellyfin:
    image: jellyfin/jellyfin
    container_name: jellyfin
    # Optional - specify the uid and gid you would like Jellyfin to use instead of root
    user: 1000:1000
    ports:
      - 8096:8096/tcp
      - 7359:7359/udp
    volumes:
      - /home/joseph/data/jellyfin/config:/config
      - /home/joseph/data/jellyfin/cache:/cache
      - type: bind
        source: /mnt/media/Movies
        target: /media/Movies
        read_only: true
      - type: bind
        source: /mnt/media/Shows
        target: /media/Shows
        read_only: true
      - type: bind
        source: /mnt/media/Music
        target: /media/Music
        read_only: true
      # Optional - extra fonts to be used during transcoding with subtitle burn-in
      - type: bind
        source: /path/to/fonts
        target: /usr/local/share/fonts/custom
        read_only: true
    restart: 'unless-stopped'
    # Optional - alternative address used for autodiscovery
    #environment:
      #- JELLYFIN_PublishedServerUrl=http://example.com
    # Optional - may be necessary for docker healthcheck to pass if running in host network mode
    extra_hosts:
      - 'host.docker.internal:host-gateway'
{{< /code >}}

{{< code lang="yml" >}}
services:
  navidrome:
    image: deluan/navidrome:latest
    user: 1000:1000 # must own the data folder and be able to read music folder(s). See Permissions below
    ports:
      - "4533:4533"
    restart: unless-stopped
    #environment:
      # Optional: put your config options customization here. Examples:
      # ND_LOGLEVEL: debug
    volumes:
      - "/home/joseph/data/navidrome:/data"
      - "/mnt/media/Music:/music:ro"
{{< /code >}}


{{< code lang="bash" >}}
# navigate to the directory container the docker compose file
cd /home/joseph/docker-compose/jellyfin

# start the docker container
docker compose up -d

# stop the container if needed
docker compose down
{{< /code >}}

Once the containers have started, navigate to their respective web addresses and follow the setup processes.

Jellyfin > http://192.168.42.11:8096

Navidrome > http://192.168.42.11:4533

Once complete, they can be accessed through the browser or through your streaming client of choice. I have found the Jellyfin app on iOS for movies and shows, and the Arpeggi app on iOS for music to be the best mobile experiences. If you're on Android, I have heard nothing but good things about Symfonium for music. While I'm chosing not to run Plex because it doesn't allow for local-only logon, Plex can be run side-by-side with Jellyfin and or Navidrome serving the exact same libraries.


## 4. Bonus: Configure Reverse Proxy for Easy Access

First thing first, to make this work, I need to add DNS rewrites to my AdGuard-Home server.

jellyfin.home.arpa > 192.168.42.5

navidrome.home.arpa > 192.168.42.5

This will redirect those two DNS lookups to the soon-to-be static IP of the container hosting Nginx.

Next, that container has to exist. So create an alpine linux container in Proxmox then follow the below commands to install and configure nginx.


{{< code lang="bash" >}}
# install nginx
apk add nginx

# set to auto-start
rc-update add nginx default
rc-service nginx start

# create the configuration for jellyfin and navidrome
nano /etc/nginx/http.d/jellyfin.conf
nano /etc/nginx/http.d/navidrome.conf
{{< /code >}}


{{< code lang="conf">}}
# configuration file for Jellyfin service redirection

server {
    listen 80;
    server_name jellyfin.home.arpa;

    location / {
        proxy_pass http://192.168.42.11:8096;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

    }
}
{{< /code >}}

{{< code lang="conf">}}
# configuration file for Navidrome service redirection

server {
    listen 80;
    server_name navidrome.home.arpa;

    location / {
        proxy_pass http://192.168.42.11:4533;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

    }
}
{{< /code >}}

{{< code lang="bash" >}}
# restart nginx for new configurations to take effect
rc-service nginx reload
{{< /code >}}


To test this service, we can perform a name resolution lookup.

{{< code lang="cmd" >}}
nslookup jellyfin.home.arpa
{{< /code >}}

This name lookup should return a result something like this.

{{< code lang="txt" >}}
Server:  adguard-home.home.arpa
Address:  192.168.42.4

Non-authoritative answer:
Name:    jellyfin.home.arpa
Address:  192.168.42.5
{{< /code >}}

Traffic Flow:
- Client queries primary DNS (AdGuard Home)
- AdGuard Home forwards traffic requesting jellyfin.home.arpa and navidrome.home.arpa to Nginx reverse proxy
- Nginx receives those requests and redirects to their respective IPs and ports