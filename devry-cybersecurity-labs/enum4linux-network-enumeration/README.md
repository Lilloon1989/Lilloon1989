# Enumerating Network Data Using enum4linux

**Course:** Ethical Hacking  
**Activity:** Module 4 - Activity 1  
**Portfolio category:** Network security and enumeration

## Lab objective

This coursework activity explored network enumeration from a Linux environment using enum4linux. The portfolio description identifies areas of focus including Windows user information, shared folders, and password-policy information.

## Tool

- **enum4linux:** A Linux-based enumeration utility used in authorized security assessments to gather information exposed by Windows systems and SMB services.

## Security significance

Information exposed through network services can help an attacker understand an environment and identify potential paths for further investigation. Defenders should review what information is accessible to unauthenticated or low-privileged users.

## Defensive takeaways

- Review SMB configuration and restrict unnecessary network-share access.
- Apply least-privilege permissions to shared folders.
- Limit anonymous or guest access where it is not required.
- Review password and account policies.
- Monitor and investigate unexpected enumeration activity.

## Reflection

This lab highlighted how network enumeration can reveal information about users and shared folders. It reinforced the importance of securing network shares and limiting information disclosed to unauthorized users.

## Evidence and scope

The academic portfolio lists a screenshot attachment for this activity. It does not provide specific hostnames, command output, discovered accounts, or share names, so those details are intentionally not invented.

**Perform enumeration only in an authorized lab or assessment environment.**
