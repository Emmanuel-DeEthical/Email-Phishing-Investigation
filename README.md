# Phishing Email Investigation Report: Fake Grant Award

Analyst: Emmanuel Afunanya

Date: 27 December 2026

Verdict: authenticated bulk spam with a social-engineering payload. Not a spoof. Confidence: high for the classification, not resolved for the final landing page.

## 1. Summary

An email arrived in a personal Gmail inbox claiming the recipient had been awarded $7,395 in grants and must act within 60 seconds. The sender used a bulk marketing platform and passed all three email authentication checks, because the sending domain belongs to the operator rather than being forged. The link in the body is routed through the same platform's click tracker and the final destination is hidden behind a redirect. Classification: phishing, credential or payment harvesting intent, distributed through rented marketing infrastructure.

## 2. Sample details

From: "Skylar henderson" <help@nogigiddy[.]com>, sent using ActiveCampaign Mailer

To: [redacted]

Subject: Your Response Has Been Received

Received: 30 November 2026, 18:38 Africa/Lagos

Body: false premise of a submitted response, a fixed award figure of $7,395, a 60-second deadline, a generic call-to-action reading "Click Here & Complete Now", signed "Skylar". Gmail displayed a spam-similarity warning banner.

## 3. Header and infrastructure analysis

Message-ID: <833500269[.]21532325[.]1796057176293@service-v2-7c584ccd5b-m2vxq>. The host part is an ActiveCampaign sending service, and the 10-digit number resolves as a Unix timestamp to 16:46 UTC on 30 November 2026, matching the platform's Created field. Created 17:46 local, delivered after 3135 seconds (52 minutes), Gmail receipt stamped 09:38:31 -0800, which is 17:38 UTC. All three clocks agree once timezone is normalised, indicating a queue-based bulk sender rather than an interactive mail client.

SPF: PASS, IP 192.92.97.243 (authorised by nogigiddy.com)

DKIM: PASS, d=nogigiddy.com

DMARC: PASS, aligned

Interpretation: all three checks confirm the message genuinely originated from nogigiddy.com through its own bulk-mailer account. Authentication validates the sender identity and says nothing about legitimacy. The domain is unrelated to any government, education or grant body, so the deception is in the domain itself, not in forgery.

## 4. Link analysis

Anchor text: "Click Here & Complete Now"

Target: hxxps://tasteoftheoldcountry[.]acemlnd[.]com/lt[.]php?x=4Ddyo[.]rEJFmf5pF[.]yNHKwSQUxKAljdLvjecxZHHDI3LP5p3AzQDHVRJx1n2lvdX3wuY4zKV8JnCb6XV50U2Ih1Ru1HMn-RVfjTZo45fIJXbs5HV60NyYUOS-1X-giN~2

acemlnd[.]com is a link-tracking domain controlled by ActiveCampaign, and the /lt.php?x= handler is its click tracker. The subdomain tasteoftheoldcountry is the account slug, the identifier for the marketing account the mail came from, which is unrelated to the claimed sender. The final landing page sits behind the redirect and was not resolved. The address was obtained by copying the link, never by clicking it.

## 5. Social engineering analysis

False premise: the subject asserts a prior response that never happened, which lowers scrutiny by implying an existing relationship. Authority and reward: a specific sum of $7,395 presented as an entitlement. Urgency: a 60-second window, impossible for a genuine grant process. Generic call to action instead of a named portal. Display-name anomaly: lowercase surname in an otherwise formal-looking sender. Bulk-mailer signature exposed in the From field. Gmail's spam-similarity banner as an external reputation signal. This pattern matches documented ActiveCampaign grant-phishing campaigns, in which operators rent or take over legitimate marketing accounts so every message authenticates cleanly.

## 6. Indicators of compromise

Defanged for safe sharing.

| Type | Indicator | Notes |
| --- | --- | --- |
| Sending domain | nogigiddy[.]com | apex domain, unrelated to claimed sender |
| Sending IP | 192[.]92[.]97[.]243 | shared ActiveCampaign egress, do not block alone |
| Sender address | help@nogigiddy[.]com | display name "Skylar henderson" |
| Click tracker | tasteoftheoldcountry[.]acemlnd[.]com | account slug tasteoftheoldcountry |
| Message-ID host | service-v2-7c584ccd5b-m2vxq | bulk-mailer service host |

## 7. MITRE ATT&CK mapping

T1566.002 Phishing: Spearphishing Link

T1585.002 Establish Accounts: Email Accounts

T1656 Impersonation

## 8. Recommendations

Do not interact with the link. Block nogigiddy.com and the acemlnd.com tracker family at the mail gateway. Report the campaign through both abuse routes: ActiveCampaign, naming the account slug tasteoftheoldcountry and the full tracker URL, and the domain registrar GoDaddy at abuse@godaddy[.]com, naming the domain and its privacy proxy. Add a detection for authenticated mail from a privacy-proxied or newly seen domain sent through a bulk platform whose body carries urgency plus a monetary figure. Retain the Gmail "Show original" export as the evidentiary record.

## 9. Detection logic (proposed)

Alert when all of these hold: DMARC passes; the From domain is privacy-proxied and its registration age does not match the organisation it claims; the Message-ID carries a bulk-platform service host; the body contains a monetary figure and a short time window; the link target is a tracking domain rather than a named institution. Rationale: authentication passes cannot be used as a trust signal in this campaign pattern, and the domain here was four years old, so the rule should key on domain ownership opacity, urgency language and tracker-shaped URLs rather than domain age alone.

## 10. Limitations

The landing page was not resolved, so the specific harvesting mechanism (credential page or payment page) is unconfirmed. WHOIS was checked for the sending domain; IP reputation and the landing page were not resolved. No attempt was made to determine whether the ActiveCampaign account was rented or compromised.

## 11. Evidence appendix
| Ref | Evidence | File |
| --- | --- | --- |
| E1 | Gmail "Show original" screenshot: Message-ID, SPF, DKIM, DMARC verdicts | [evidence/E1-headers.png](evidence/E1-headers.png) |
| E2 | Raw header text exported from the same view | [evidence/E2-headers.txt](evidence/E2-headers.txt) |
| E3 | Message body screenshot, anchor text visible | [evidence/E3-body.png](evidence/E3-body.png) |
| E4 | Link destination captured by long press, never opened | [evidence/E4-link.txt](evidence/E4-link.txt) |
| E5 | WHOIS for nogigiddy[.]com: created 2022-04-09, GoDaddy, Domains By Proxy | [evidence/E5-whois.txt](evidence/E5-whois.txt) |

### Visual Proof
![E1 Headers](evidence/E1-headers.png)
![E3 Body](evidence/E3-body.png)

Evidence handling: sample received 30 November 2026 and exported 27 December 2026 from the analyst's own mailbox. The raw .eml is retained privately and not published; its SHA-256 is bc5280028bafbb7cd7adf48b8fdab1b439697582bfd3716fc8cb407b7fec674f, computed 27 December 2026. Published exhibits E1 to E5 have the analyst's own email address redacted. The link target is stored defanged and was never opened, so no redirect was followed.

## 12. References

Fortra, "ActiveCampaign Abuse Fuels AI-Generated SBA Phishing Campaign", 18 September 2025.
Mozo, "Renting Reputation: An Email-Fraud Ecosystem Built on ActiveCampaign", 15 June 2026.
ActiveCampaign Help Center, "About link tracking" and "Domains and domain alignment".
