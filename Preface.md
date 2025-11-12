# Oracle EBS 12.2.15 Installation on Windows (2025 Edition)

## Preface
Having an **exclusive** EBS instance environment for development and testing is definitely the most important assets for all Oracle EBS consultants.  Without worrying of messing up the settings or making conflicting codes, or accidentally bringing down the entire instance by a silly mouse click, we just have the worst case of complete restoring the whole instance from backup and trying everything again. But you can do it in anytime, not bothering anyone except yourself.

The majority of Oracle EBS installation is on Linux, and I believe you can find a walkthrough of such installation from Google pretty easily. However, EBS *does* support Windows installation since 11i, but only a few company really uses it on Windows for production use. As a result, you really can't find a good, up-to-date document about setting up the EBS in Windows from scratch.

Ironically, I've been using Oracle EBS on Windows platform since 11i (around 2021, 11.15.1 under NT), then upgraded to 12.1, and finally now 12.2, for my personally use. Almost 25 years of journey and battle, I'm still seeing new issues from time to time, and need quite an effect to tame this beast.

Oracle EBS 12.2.0 released on 2013, and now 2025 upgraded to 12.2.15. It's almost time to come to the end since Oracle is pushing hard to everyone migrating to Fusion/cloud. I can expect that my memory of installing Oracle EBS will fade out very soon. So before losing any importance pieces, I make up my mine to put down a **complete & working** walkthrough of installing EBS 12.2.15 in Windows.

> [!NOTE]
- The procedure shown in this document is probably not the best, but at least I can confirm that it works. I go through these steps multiple times and make sure all details are listed.
- The whole installation takes time; it could take a couple days to reach the final destination. So, be patient and resilent. 
- Read the [FAQ](FAQ.md) for more about this installation.

> [!TIP]
- As multiple versions of Windows Server and Visual Studio are needed, you're better get those ISO files and know how to **do** the registration.