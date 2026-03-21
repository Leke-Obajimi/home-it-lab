# Home IT Lab

This repository documents my home IT lab built on VirtualBox and Windows Server.

## What this lab covers
- VirtualBox setup and VM configuration
- Windows Server administration basics
- Active Directory and user account management
- Network troubleshooting practice

## Purpose
Built as part of a Technical Operations Apprenticeship at Adela Ventures LLC.
Every configuration, screenshot, and troubleshooting step is documented here.

## Status
Active — VM operational as of March 2026

## Troubleshooting log
- Resolved black screen display issue by switching graphics 
  controller to VBoxSVGA
- Bypassed Windows 11 TPM, Secure Boot, RAM, and disk 
  requirements via LabConfig registry entries during installation
- Resolved disk size error by resizing virtual disk from 50GB to 55GB

## What I learned
- How to edit the Windows registry during installation
- How VirtualBox display controllers affect VM boot behavior
- How Windows 11 hardware requirements work and how to 
  bypass them in a lab environment
