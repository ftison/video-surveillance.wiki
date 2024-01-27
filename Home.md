Welcome to the video-surveillance wiki!

Ce projet utilise les caméras de la marque REOLINK. Elles sont trop bavardes avec le domaine "reolink.com"

- Bloquer toutes les remontées d'informations vers les serveurs du fabricant
- Héberger soi-même l'enregistrement des caméras de surveillance
- Gérer en autonomie les notifications sur smartphone

```mermaid
flowchart LR
    C1 --> |blocked| p2p
    C2 --> |blocked| p2p
    linkStyle 0,1 stroke:red,color:red,stroke-dasharray:3;
    subgraph Home
        subgraph Raspberry Pi
            subgraph Docker
                ftp-server[FTP server]
                pi-hole[PI-hole]
                ntp-server[NTP Server]
                notify[Notify : watch new files]
                ntfy[NTFY]
            end
        end
        subgraph NAS
            video-surveillance-folder[Video surveillance folder] 
        end
        C1[Cam 1]
        C2[Cam 2]
        ftp-server --> |NFS\nvideo+image| video-surveillance-folder
        video-surveillance-folder --> |NFS\nimage| notify --> |image| ntfy
        ntp-server --> |time| C1
        ntp-server --> |time| C2
        C1 --> |video| ftp-server
        C2 --> |video| ftp-server
        pi-hole --> |block *.reolink.com| C1
        pi-hole --> |block *.reolink.com| C2
    end
        subgraph Reolink
            p2p[p2p.reolink.com]
            style p2p color:red
        end
        subgraph Smart Phone
            ntfy-android[NTFY Android]
        end
        ntp-europe[europe.pool.ntp.org]
    ntfy --> |image| ntfy-android 
    ntp-europe --> |time| ntp-server

```