# Post 8 (verified 28 Dec 2026)
CHANGED vs post-8.md: the outage was 13-14 Dec (17:20 UTC to 11:55 UTC, ~11h to 99.9% restored), so it is 2 weeks old on 28 Dec -> "mid-December". "diagnostics showed healthy" is Mashable's wording; Microsoft's PIR says the platform takes the server offline when the Host Agent stops, until it can be verified healthy. Primary source is now the Microsoft PIR (Azure status history, tracking ID YG6T-SK8). IndiGo 260 flights comes only from GeekWire via Mashable - kept, attributed.

## EN
A security scan caused a cloud outage.

In mid-December Azure Storage had failures in many regions. Microsoft's incident review says an internal, authorized security scan triggered a latent defect in the Host Agent on each server. By design, the platform then took those servers offline to protect data until they could be verified healthy. Customer data was not at risk, Microsoft says. Mashable, citing GeekWire, reports IndiGo cancelled more than 260 flights.

My junior takeaway for NOC work: a safety mechanism can itself be the failure, and a scan is a change too. Runbooks should cover "the protection is the problem".

Have you ever had a protection feature cause the incident?

#Azure #Outage #Cloud #Microsoft #SRE #Incident

## RO
O scanare de securitate a provocat un outage în cloud.

La mijlocul lui decembrie, Azure Storage a avut probleme în multe regiuni. Raportul de incident Microsoft spune că o scanare de securitate internă, autorizată, a declanșat un defect latent în Host Agent de pe fiecare server. Conform designului, platforma a scos apoi serverele offline ca să protejeze datele, până au putut fi verificate. Microsoft spune că datele clienților nu au fost în pericol. Mashable, citând GeekWire, scrie că IndiGo a anulat peste 260 de zboruri.

Concluzia mea de junior pentru NOC: un mecanism de siguranță poate fi el însuși defecțiunea, iar o scanare e tot o schimbare. Procedurile ar trebui să acopere și „protecția e problema".

Ați avut vreodată o funcție de protecție care a provocat incidentul?

#Azure #Outage #Cloud #Microsoft #SRE #Incident

## Primul comentariu / First comment
Surse / Sources:
Microsoft Azure Post Incident Review (13-14 Dec 2026): https://azure.status.microsoft/status/history/?trackingId=YG6T-SK8
SecurityWeek: https://www.securityweek.com/microsoft-security-scan-triggered-major-azure-outage/
Mashable: https://mashable.com/tech/microsoft-explains-azure-outage-dec-2026
