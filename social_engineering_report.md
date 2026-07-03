# Research Report: Social Engineering Attacks

## Table of Contents
1. Introduction
2. Phishing
3. Pretexting
4. Baiting
5. Other Notable Techniques (brief)
6. Case Studies
7. Preventive Recommendations
8. Conclusion
9. References

---

## 1. Introduction
Social engineering is the psychological manipulation of people into performing actions or divulging confidential information. Unlike technical exploits, social engineering targets human trust, urgency, authority, and curiosity — making it one of the most effective and cost-efficient attack vectors used today. This report examines three core techniques — phishing, pretexting, and baiting — along with real-world case studies and recommended defenses.

---

## 2. Phishing

### Description
Phishing uses deceptive emails, messages, or websites that impersonate legitimate organizations to trick victims into revealing credentials, financial data, or installing malware. Variants include:
- **Spear phishing** — highly targeted phishing aimed at a specific individual or organization
- **Whaling** — phishing targeted at senior executives
- **Smishing / Vishing** — phishing via SMS or voice calls

### Impact
- Credential theft leading to account takeover
- Malware/ransomware delivery
- Financial fraud and data breaches

---

## 3. Pretexting

### Description
Pretexting involves an attacker fabricating a believable scenario ("pretext") to gain a victim's trust and extract information — for example, impersonating IT support, a vendor, or a law enforcement officer to convince the target to share credentials or grant access.

### Impact
- Unauthorized access to systems or physical premises
- Disclosure of sensitive internal information
- Often used as a precursor to further attacks (e.g., installing malware after gaining trust)

---

## 4. Baiting

### Description
Baiting lures victims with the promise of something enticing — a free download, a prize, or a USB drive left in a public area labeled "Confidential" or "Payroll" — to get them to take an action that compromises security, such as plugging in an infected device or entering credentials on a fake site.

### Impact
- Malware infection via infected physical media or downloads
- Credential harvesting through fake reward/login pages

---

## 5. Other Notable Techniques (brief)
- **Tailgating/Piggybacking** — following an authorized person through a secure door without credentials
- **Quid pro quo** — offering a service (e.g., "free IT support") in exchange for information or access

---

## 6. Case Studies

### Case Study 1: Twitter 2020 High-Profile Account Takeover
Attackers used a combination of phone-based social engineering (vishing) to trick Twitter employees into providing access to internal administrative tools, resulting in the compromise of high-profile verified accounts used to promote a cryptocurrency scam. The incident highlighted how even well-resourced organizations remain vulnerable to targeted human manipulation rather than purely technical exploits.

### Case Study 2: Business Email Compromise (BEC) at a Multinational
Numerous organizations have lost millions of dollars after finance staff received pretexting emails impersonating a senior executive requesting an urgent, confidential wire transfer — a pattern the FBI has repeatedly flagged as one of the costliest categories of cybercrime.

### Case Study 3: RSA SecurID Breach (2011)
A small group of employees received a spear-phishing email with the subject "2011 Recruitment Plan" containing a malicious Excel attachment. When opened, it exploited a Flash vulnerability to install a backdoor, eventually enabling attackers to steal information related to RSA's SecurID two-factor authentication tokens — illustrating how a single successful phishing email can cascade into a major enterprise breach.

---

## 7. Preventive Recommendations
- Conduct regular, simulated phishing exercises and security awareness training
- Enforce multi-factor authentication (MFA) so stolen credentials alone are insufficient for access
- Establish and train staff on clear verification procedures for sensitive requests (e.g., call-back verification for wire transfers)
- Implement email authentication protocols (SPF, DKIM, DMARC) to reduce spoofed sender emails
- Restrict use of unknown USB devices via endpoint device control policies
- Enforce physical security controls (badge access, visitor escorts) to reduce tailgating risk
- Establish a clear, easy process for employees to report suspicious messages or requests

---

## 8. Conclusion
Social engineering remains effective because it targets human psychology rather than technical vulnerabilities, making it resistant to purely technical defenses. Organizations must combine continuous security awareness training, verification procedures, and technical safeguards like MFA and email authentication to meaningfully reduce their exposure to phishing, pretexting, baiting, and related attacks.

---

## 9. References
- Verizon Data Breach Investigations Report (DBIR), annual editions
- FBI Internet Crime Complaint Center (IC3) Reports
- CISA — Social Engineering Awareness resources
- Public post-incident reporting on the 2020 Twitter and 2011 RSA breaches
