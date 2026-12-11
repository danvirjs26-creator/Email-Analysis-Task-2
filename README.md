# Cybersecurity Internship – Task 2

## Phishing Email Analysis

### Objective

To identify phishing characteristics in a suspicious email sample by analyzing sender information, email headers, authentication results, suspicious URLs and social engineering techniques.

### Tools Used

- Microsoft Message Header Analyzer
- CyberChef
- VirusTotal
- Notepad
- GitHub

### Sample Information

A publicly available phishing email sample impersonating Bradesco Bank and Livelo was selected for analysis.

The email claims that the recipient has 92,990 reward points that will expire immediately and encourages the recipient to redeem them through a suspicious external website.

Sample source: https://github.com/esther-malowa/phishing-email-header-analysis

### Methodology

1. Obtained a public phishing email sample.
2. Examined the sender's email address and return-path.
3. Analyzed email headers using Microsoft Message Header Analyzer.
4. Examined SPF, DKIM, DMARC and composite authentication results.
5. Decoded the Base64 email body using CyberChef.
6. Extracted and examined suspicious URLs.
7. Checked URL reputation using VirusTotal.
8. Identified social engineering techniques and grammatical inconsistencies.
9. Documented findings and preventive measures.

### Email Authentication Results

| Authentication | Result |
|---|---|
| SPF | TempError |
| DKIM | None |
| DMARC | TempError |
| Composite Authentication | Fail |

### Suspicious URL

`hxxps://blog1seguimentmydomaine2bra[.]me/`

Two clickable links pointing to the same suspicious destination were identified.

### VirusTotal Results

- Detection ratio: 0/93
- Analysis date: December 7, 2026
- No malicious detections were reported.
- Zero detections do not guarantee website safety.

### Phishing Indicators Identified

- Suspected bank impersonation.
- Sender and return-path discrepancies.
- Unverified sender authentication.
- Suspicious external destination.
- Urgent reward expiration claims.
- Attractive financial rewards.
- Fear of missing out.
- Grammatical inconsistencies.

### Evidence

The Evidence folder contains supporting screenshots of email header analysis, Base64 decoding and URL reputation analysis.

The Analysis folder contains sanitized technical findings.

### Skills Gained

- Phishing email identification.
- Email header analysis.
- Understanding SPF, DKIM and DMARC.
- Base64 decoding.
- Suspicious URL investigation.
- Threat reputation analysis.
- Social engineering identification.
- Cybersecurity report preparation.

### Conclusion

The email was classified as highly suspected phishing based on the combined evidence collected during the investigation.

Although VirusTotal reported zero detections, the sender discrepancies, authentication issues, suspicious links and social engineering techniques indicate that the email should not be trusted.

