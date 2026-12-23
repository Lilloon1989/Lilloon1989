# Loading and Using Mimikatz

**Course:** Ethical Hacking  
**Activity:** Module 1 - Activity 3  
**Portfolio category:** Credential security and Windows defense

## Lab objective

The coursework activity focused on learning what Mimikatz is and how it is used in security testing to demonstrate risks involving credentials stored in or accessible from Windows memory.

## Tools and concepts

- **Mimikatz:** A security tool associated with examining Windows credential material, including password hashes and Kerberos tickets.
- **Metasploit Framework (MSF):** A security testing framework used by professionals to assess weaknesses in authorized environments.
- **Defensive concepts:** Credential exposure, least privilege, endpoint protection, and memory protections.

## Security significance

Credential material exposed on an endpoint can allow an attacker to impersonate users or move to other systems. Understanding this risk helps defenders evaluate endpoint hardening, privileged-account practices, and monitoring for suspicious access to credential stores.

## Defensive takeaways

- Limit administrative privileges and use separate privileged accounts.
- Keep operating systems and endpoint security controls current.
- Apply credential-protection features supported by the environment.
- Investigate unusual access to sensitive authentication processes and credential stores.
- Treat credential exposure as a potential incident requiring containment and investigation.

## Reflection

This lab introduced how attackers may attempt to obtain authentication material from Windows systems. It reinforced the importance of protecting credentials, strengthening memory defenses, and maintaining secure Windows configurations.

## Evidence and scope

The academic portfolio lists a screenshot attachment for this activity. This GitHub write-up summarizes the lab description and reflection; it does not reproduce credential-dumping commands or claim a production-system assessment.

**Use only in an isolated lab or on systems where you have explicit authorization.**
