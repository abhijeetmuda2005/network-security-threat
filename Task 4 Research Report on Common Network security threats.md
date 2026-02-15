# Task 4: Research Report on Common Network Security Threats.



Threats to network security like denial-of-service (DoS) attacks, man-in-the-middle (MITM) attacks, and spoofing events remain widespread, taking advantage of protocol weaknesses and human mistakes to cause service outages or information leaks. This broader report provides detailed descriptions, clarifying mechanisms, effects, real-life examples in the last few years, and mitigation strategies, thus building on the previous summary.



DoS and Distributed DoS (DDoS) Attacks.  

\*\*Mechanism: DoS attack floods a target with legitimate but illicit requests, which can be sent by a single source, causing the depletion of resources, i.e., bandwidth or CPU. Conversely, an DDoS attack magnifies this impact with distributed botnets (networks of compromised Internet of Things (IoT) devices or servers) that flood the Internet with terabits per second of traffic by using methods such as SYN floods (half-open TCP connections), UDP floods (spoofed packets sent to random ports), or amplification attacks, in which small queries are disproportionately returned with large responses, such as using DNS or NTP reflection protocols.  



\*\*Effects: Affected systems suffer service disruptions, potentially costing an organisation between $5,000 and 100,000 per minute; an example is e-commerce websites losing their sales, and banks losing transactions. Newer implications involve supply-chain losses and lost customer confidence. In most critical areas, including healthcare, blackouts slow down emergency services.  



\*\*Real-World: In 2020, an Amazon Web Services (AWS) DDoS attack reached its highest point of 2.3Tbps, using CLDAP amplification and was later addressed through scrubbing centres. In much more recent times, in 2024, a 5.6Tbps attack against a European bank used Memcached amplification, highlighting the vulnerabilities of IoT infrastructures.  



\*\*Mitigation Strategies:\*\*  

Some infrastructure steps, like the use of anycast networks and content delivery networks (CDNs) like Cloudflare and Akamai to absorb traffic, are used together with DDoS mitigation services that include anomaly detection using artificial intelligence. Controls in network design: rate limiting, SYN cookies, and blackholing of suspicious IP addresses should be used, and capacity should be over-provisioned by a factor of two to five. To identify the problem early, continuous monitoring tools such as NetFlow or security information and event management (SIEM) solutions would help, but BGP Flow Spec rules can be used to control upstream filtering.



Man-in-the-Middle (MITM) Attacks.  

\*\*Mechanism: The attackers place themselves in communication channels, where they transmit or alter data without detection. Examples of common vectors include ARP poisoning (MAC address manipulation in local area networks), DNS cache poisoning, rogue Wi-Fi access points (evil twins), or HTTPS downgrade attacks instigated by the use of SSL stripping. Sophisticated threat agents can use BGP hijacking to steal internet-scale traffic.  



Impacts: MITM can be used to steal credentials, hijack a session, inject ransomware, or otherwise modify a transaction, e.g. wire-transfer manipulation. Losses that can be traced to MITM cases are worth more than 1 billion dollars per year, and the loss of privacy impacts millions of people with the collection of personally identifiable information (PII).  



\*\*Real-World Attacks: The Equifax breach of 2017 had MITM-like unencrypted transmission interception, disclosing 147 1/2 million records. In 2025, key crypto-wallets were stolen in conference public Wi-Fi attacks that caused the drains of more than $10m.  



\*\*Mitigation Strategies:\*\*  

Encryption protocols must implement HTTP Strict Transport Security (HSTS), mutual TLS, and certificate transparency and end-to-end communication standards, like Signal, are welcomed. Virtual private networks (e.g., Wire Guard) on top of public networks and Wi-Fi (protected with WPA3 and Protected Management Frames (PMF)) are some network controls. Detection practices and mechanisms include HTTP public key pinning (HPKP), browser warning mechanisms, multi-factor authentication using hardware keys, and user training on certificate validation processes.



\*\*Spoofing Attacks\*\*  

\*\*Mechanism: Spoofing attacks are based on the alteration of sources to impersonate the legitimate entity. IP spoofing shrouds the sources of DoS attacks by creating the sender addresses. On ARP spoofing spreads forged responses to corrupt switch tables, thus diverting traffic. DNS spoofing inserts fake entries into resolvers, and this causes cache poisoning in order to make phishing redirections. Other variants include email sender spoofing without Domain Keys Identified Mail (DKIM) and Sender Policy Framework (SPF).  



Impacts: The attacks can be used to support lateral movement in compromised environments, enhance DoS attacks, or even deliver malware. Just a case of DNS spoofing can redirect enterprise traffic, allowing mass data exfiltration or ransomware to propagate.  



\*\*Real-life case studies: Global services have been disrupted by a 2018 DNS hijack by Google/Cloudflare, done through BGP spoofing. In 2023, Iran-linked actors engaged in ARP spoofing in corporate LANs to install destructive wipers.  



\*\*Mitigation Strategies:\*\*  

Protocol hardening includes the use of DNS Security Extensions (DNSSEC) to sign authenticated record extensions, Router Access (RA) Guard and IP Source Guard on switches and routers. The Dynamic ARP Inspection (DAI) and port security (how many MAC addresses per port) are found in access-control measures. Continuous monitoring implements intrusion-detection-system (IDS) signatures to identify suspicious traffic and uses endpoint agents to verify the integrity of traffic.



The details of the advanced preventive framework are as follows.  

Layered defence strategy recommends the implementation of a zero-trust architecture, which means that each packet and user undergoes authentication; micro-segmentation through software-defined networking (SDN) and endpoint detection and response (EDR) systems strengthen defence boundaries. Security orchestration, automation, and response (SOAR) platforms can improve the response time to new threats.  



\*\*New Trends: Quantum-safe cryptographic constructions withstand the possible future exploitation of MITM, whereas behavioural analytics through machine-learning are used to notice covert spoofing patterns. Red team exercises are regular exercises that mimic attack situations to confirm defensive posture.  



\*\*Best Practice Checklist:\*\*  

1\. Install operating system and firmware patches on a weekly basis.  

2\. Carry out penetration tests on a yearly basis to identify vulnerabilities.  

3\. Follow established threat- Intelligence feeds, such as AlienVault OTX.  

4\. Back up off-site, air-gapped to reduce the effects of ransomware.  



Compliance with this framework is estimated to minimise risk in industries by 80-90 per cent as per the prevailing standards.

