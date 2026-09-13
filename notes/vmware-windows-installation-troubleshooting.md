# VMware Windows installation troubleshooting

Date: September 12, 2026

## Environment

- Virtual machine running in VMware.
- Exact VMware product/version and Windows version were not specified.

## Symptoms

1. Initial boot displayed: “An operating system wasn't found.”
2. The VM later reached Windows Setup but displayed: “Windows cannot find the Microsoft Software License Terms. Make sure the installation sources are valid and restart the installation.”

## Troubleshooting discussed

### Operating system not found

With the VM powered off, check that the intended virtual hard disk is attached and the boot order is appropriate. For a new VM without an installed operating system, attach a Windows installation ISO and boot from it.

### License terms error

Increasing allocated RAM to 4 GB, where host resources permit, was suggested. The user subsequently reported that the error persisted in VMware; the actual RAM setting was not confirmed.

The next suggested steps were:

1. Power off the VM completely.
2. Open **Edit virtual machine settings**.
3. If a **Floppy** device is present, clear **Connect at power on** to prevent the Easy Install virtual floppy from loading.
4. Select **CD/DVD**, choose **Use ISO image file**, and verify that it points to the intended Windows installation ISO.
5. Ensure **Connect at power on** is enabled for the installation CD/DVD.
6. Start the VM and retry Windows Setup.

## Reported outcome

After the VMware settings guidance, the user reported: **“It has loaded.”** This confirms progress beyond the reported blocker, but the exact setting changed and full Windows installation completion were not confirmed. The root cause remains unverified.

## Next steps discussed

- Continue Windows Setup.
- During subsequent installation restarts, if prompted to press a key to boot from CD/DVD, leave the prompt alone so installation can continue from the virtual hard disk.
- Once Windows reaches the desktop, install compatible VMware Tools using the VMware application's installation option, where available.

## References

These are community troubleshooting reports, not a confirmed diagnosis of this VM.

- [Microsoft Q&A: Hyper-V cannot install Windows 10 — memory-related reports](https://learn.microsoft.com/en-us/answers/questions/54075/hyper-v-cannot-install-windows-10)
- [VMware community: Installation issue of Windows Server 2016 on Workstation 12.5 — virtual floppy workaround](https://community.broadcom.com/vmware-cloud-foundation/communities/community-home/digestviewer/viewthread?CommunityKey=fb707ac3-9412-4fad-b7af-018f5da56d9f&GroupId=7171&MessageKey=a9103cd4-910a-4df5-a4ab-4a9e53d6fa6b)
