# AmigaPouetDownloader
Pouet scraper on arexx for classic amigas

## What is it for?
AmigaPouetDownloader it's a little arexx script that allows you to download and organize entries from http://pouet.net website on your Amiga. 

The main goal is to feed the arexx script with a pouet id entry (or a range) and it will go through one by one, detect if it's an Amiga release and if yes download it on your local Amiga file system. 

After downloading, the script will also check what type of content it is (is it a zipfile? a lha archive? an adf?) and will try to uncompress in a specific folder under __pouet:__ assignment. 

For example, let's assume the arexx script finds a demo called "release.lha" which has been released at partyxxx of 2023, in this case the directory
_pouet:party/partyxxx/2023/demos/release_ 
will be created and file _release.lha_ will be copied and uncompressed inside it.

This should help to keep your Amiga hard drive well organized while saving you the hassle to go manually with your Amiga browser on pouet, download file, create directories and uncompress.

## How does it work?
The arexx script just uses wget utility to get data from pouet and to download the release file. 

Unfortunately, from my experience, wget for Amiga struggles to get encrypted data from the internet, especially when TLS is used. 

I tried to automate Ibrowse to perform this job but still Ibrowse requires some user interaction to select the destination directory and since I want a fully automated scraper this is a deal breaker for me. 

Hopefully with Ibrowse newer version I would be able to replace wget with Ibrowse, who knows? 

The solution of the https problem is quite ugly but it works, I created sort of "http proxy" on nodejs, it's not really a proxy but a kind of. 

What it does it gets a regular unencrypted HTTP request which contains the HTTPS url of the file the Amiga wants, then it goes to the internet to get the HTTPS data and responds with and HTTP response back to the Amiga. 

This works fine but you requires a modern machine with nodejs, so... not neat solution but since I have a spare server at home it works for me.

You can find in this repository the docker stuff to get the nodejs up and running and the Amiga arexx script.

### Without the PC: bebboget
The script can also download straight from the Amiga with [bebboget](https://aminet.net/package/comm/net/bebboget), a small command line tool that does HTTPS (up to TLS 1.3) by itself and only needs a bsdsocket.library.

No PC needed, but the encryption is heavy for our old CPUs: expect about 5 kB/s on a 68000 and 30-50 kB/s on a 68020. If a proxy is configured too, the script retries any download bebboget fails with wget through the proxy.

The floppy and the *amiga/c* directory carry a modified bebboget 1.11 that also handles servers asking for a TLS 1.3 HelloRetryRequest or NIST curve key exchange, such as files.scene.org, and servers with an ECDSA certificate that only speak TLS 1.2, such as the mirrors files.scene.org redirects downloads to. The Aminet release cannot download from either. Its source is at https://github.com/Ozzyboshi/bebboget/tree/ecdhe-ecdsa; licenses for it and for wget are in *amiga/licenses*.

The download method is chosen with the *pouetfetcher* environment variable: *wget* (the default) or *bebboget*. The installer asks for it and preselects bebboget on 68020 or better.

## Requirements
- A x86/x64 PC connected to the internet with Docker+Docker composer installed (tested with Ubuntu), not needed if you use bebboget
- A classic amiga with 1 meg of ram, hard drive and a connection to the internet + tcp/ip stack.

The PC and the Amiga must be able to talk at IP level, in particular the Amiga must be able to reach the PC at the port specified inside the docker-compose.yml (default is port 9999).

WARNING!!!! If possible don't use a public in cloud machine, it would be better to secure the PC in a private network since there are no security mechanism to prevent unauthorized download access.

These are my setups where this script has been succesfully tested:
- A500 plus + Indivision ACA500Plus - wb3.1 - 1MB of Chip - Plipbox + Roadshow
- A600 with Vampire V2 + CoffinOS + PCMCIA network card + Roadshow
- A600 with Pistorm 600 + CaffeineOS + Plipbox + MiamiDX
- A500 plus + A590 (dynaport.device from RobDevSmith)

## Installation
### PC side
```
$ git clone https://github.com/Ozzyboshi/AmigaPouetDownloader
Cloning into 'AmigaPouetDownloader'...
remote: Enumerating objects: 29, done.
remote: Counting objects: 100% (29/29), done.
remote: Compressing objects: 100% (19/19), done.
remote: Total 29 (delta 9), reused 24 (delta 6), pack-reused 0
Unpacking objects: 100% (29/29), done.
Checking connectivity... fatto.

$ cd AmigaPouetDownloader/
$ docker-compose build
Building proxy
Step 1/7 : FROM node:16
 ---> bfb7b2a05614
Step 2/7 : WORKDIR /usr/src/app
 ---> Using cache
 ---> 2f556a748124
Step 3/7 : COPY package*.json ./
 ---> c8f3405eb1dd
Step 4/7 : RUN npm install
 ---> Running in 0dca63830f8e
Removing intermediate container 0dca63830f8e
 ---> 106e5ded99df
Step 5/7 : COPY . .
 ---> 11d5dd62b034
Step 6/7 : EXPOSE 9999
 ---> Running in bb1b68c3031a
Removing intermediate container bb1b68c3031a
 ---> ab65dcab4924
Step 7/7 : CMD [ "node", "server.js" ]
 ---> Running in 09c0d6421c6d
Removing intermediate container 09c0d6421c6d
 ---> 81764a4e092b

Successfully built 81764a4e092b
Successfully tagged ozzyboshi/pouetdownloader:latest

$ docker-compose up -d
OR
$ docker run -d -p 9999 ozzyboshi/pouetdownloader
c9dbaebfab063efe25b74d2ae6b70bd3a0a321dc74207b5318cc17f36ec1cbfd


```

### Amiga side
Installation on the amiga is a little bit longer but it's a one time process, let's go through all necessary
- copy the file pouet.rexx in this repository under directory "amiga" into rexx: of your real Amiga.
- Open s:startup-sequence and add the following string
 ```
 Assign >NIL: POUET: RAM:
 Assign >NIL: POUETTMP: RAM:
 ```
 This is the root directory where the downloader will store data from pouet, of course change RAM: with the path you want to use.
 I suggest to use ramdisk only if you have at least 8mb of fast ram
 Also add the following line to the s:user-startup.sequence
 ```
 SetEnv pouetproxy x.x.x.x:9999
 ```
Where x.x.x.x is the ipv4 adress of your PC running the proxy and 9999 is the port.

If you want to use bebboget instead of wget, also add
 ```
 SetEnv pouetfetcher bebboget
 ```
and copy *bebboget* (68020+) or *bebboget00* (68000) from *amiga/c* in this repository to *c:bebboget*. With bebboget the pouetproxy line is optional and only used as a fallback.

The number of tries and the network timeout in seconds, passed to wget and bebboget as *-t* and *-T*, default to 20 and 90. To change them add for example
 ```
 SetEnv pouettries 5
 SetEnv pouettimeout 60
 ```
where 0 means no limit. The installer asks for both.

Make sure *wget* is installed and in *c:*, this tool is preinstalled if you are using CoffinOS or Caffeine but they dont come out of the box if you are using old Workbenches like OS3.1. 

The *wget* utility is usually included with the plipbox network boot disk, I think Roadshow also provides his own version. 

If you dont have them, aminet is a good place where to find it but keep in mind to use a version compatible with your processor (old stock 68000 or 68020+).

Also install :
 - lha (https://aminet.net/package/util/arc/lha)
 - unzip (http://aminet.net/package/util/arc/UnZip)
 - xdms (http://aminet.net/package/util/arc/xDMS)
 - adf_extract (see amiga/c directory on this repo, it must be copied into c: or in path)
 - parse_prod (see amiga/c directory on this repo, it must be copied into c: or in path)
 - pouet_party (see amiga/c directory on this repo, it must be copied into c: or in path)
 - pouet_lastid (see amiga/c directory on this repo, it must be copied into c: or in path)

### Usage
Open your CLI (or SHELL) and type:
```
rx pouet [<id|party>] [id2] [partyyear]
```
If you dont provide any argument, the script will try to detect the last downloaded release and it will resume from there. This feature in order to work needs the file pouet:pouetlastid.txt previously created with the last pouet id inside.
Id is the id you find in the pouet url of your release, for example, if you want to download this release:
```
https://www.pouet.net/prod.php?which=93426
```

you have to type

```
rx pouet 93426
```

If you add another id, pouet downloader will try to download all releases from id1 until id2.
Non Amiga related releases will be discarded.

if you want to download everything related to a specific party, for example, revision 2016:
```
rx pouet party 1550 2026
```
