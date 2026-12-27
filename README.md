[< Back to Profile](https://github.com/RLineham/RLineham)
# Security Audit
An example security audit completed as part of the Google Cybersecurity Certificate.

## Scenario
*This scenario is based on a fictional company:*

Botium Toys is a small U.S. business that develops and sells toys. The business has a single physical location, which serves as their main office, a storefront, and warehouse for their products. However, Botium Toy’s online presence has grown, attracting customers in the U.S. and abroad. As a result, their information technology (IT) department is under increasing pressure to support their online market worldwide. 

The manager of the IT department has decided that an internal IT audit needs to be conducted. She's worried about maintaining compliance and business operations as the company grows without a clear plan. She believes an internal audit can help better secure the company’s infrastructure and help them identify and mitigate potential risks, threats, or vulnerabilities to critical assets. The manager is also interested in ensuring that they comply with regulations related to internally processing and accepting online payments and conducting business in the European Union (E.U.).   

The IT manager starts by implementing the National Institute of Standards and Technology Cybersecurity Framework (NIST CSF), establishing an audit scope and goals, listing assets currently managed by the IT department, and completing a risk assessment. The goal of the audit is to provide an overview of the risks and/or fines that the company might experience due to the current state of their security posture.

## Scope and Goals of Audit
**Scope:** The scope is defined as the entire security program at Botium Toys. This means all assets
need to be assessed alongside internal processes and procedures related to the implementation of
controls and compliance best practices.

**Goals:** Assess existing assets and complete the controls and compliance checklist to determine
which controls and compliance best practices need to be implemented to improve Botium Toys’
security posture.

## Cureent Assests 

*Assets managed by the IT Department include:*
- On-premises equipment for in-office business needs
- Employee equipment: end-user devices (desktops/laptops, smartphones), remote workstations, headsets, cables, keyboards, mice, docking stations, surveillance cameras, etc.
- Storefront products available for retail sale on site and online; stored in the company’s adjoining warehouse
- Management of systems, software, and services: accounting, telecommunication, database, security, ecommerce, and inventory management
- Internet access
- Internal network
- Data retention and storage
- Legacy system maintenance: end-of-life systems that require human monitoring

## Risk assessment

### Risk description
Currently, there is inadequate management of assets. Additionally, Botium Toys does not have all
of the proper controls in place and may not be fully compliant with U.S. and international
regulations and standards.

### Control best practices
The first of the five functions of the NIST CSF is Identify. Botium Toys will need to dedicate
resources to identify assets so they can appropriately manage them. Additionally, they will need
to classify existing assets and determine the impact of the loss of existing assets, including
systems, on business continuity.

### Risk score
On a scale of 1 to 10, the risk score is 8, which is fairly high. This is due to a lack of controls and
adherence to compliance and best practices.

### Additional comments
The potential impact from the loss of an asset is rated as medium, because the IT department
does not know which assets would be at risk. The risk to assets or fines from governing bodies is
high because Botium Toys does not have all of the necessary controls in place and is not fully
adhering to best practices related to compliance regulations that keep critical data private/secure.

Review the following bullet points for specific details:
- Currently, all Botium Toys employees have access to internally stored data and may beable to access cardholder data and customers’ PII/SPII.
- Encryption is not currently used to ensure confidentiality of customers’ credit card information that is accepted, processed, transmitted, and stored locally in the company’s internal database.
- Access controls pertaining to least privilege and separation of duties have not been implemented.
- The IT department has ensured availability and integrated controls to ensure data integrity.
- The IT department has a firewall that blocks traffic based on an appropriately defined set of security rules.
- Antivirus software is installed and monitored regularly by the IT department.
- The IT department has not installed an intrusion detection system (IDS).
- There are no disaster recovery plans currently in place, and the company does not have backups of critical data.
- The IT department has established a plan to notify E.U. customers within 72 hours if there is a security breach. Additionally, privacy policies, procedures, and processes have been developed and are enforced among IT department members/other employees, to properly document and maintain data.
- Although a password policy exists, its requirements are nominal and not in line with current minimum password complexity requirements (e.g., at least eight characters, a combination of letters and at least one number; special characters).
- There is no centralized password management system that enforces the password policy’s minimum requirements, which sometimes affects productivity when employees/vendors submit a ticket to the IT department to recover or reset a password.
- While legacy systems are monitored and maintained, there is no regular schedule in place for these tasks and intervention methods are unclear.
- The store’s physical location, which includes Botium Toys’ main offices, store front, and warehouse of products, has sufficient locks, up-to-date closed-circuit television (CCTV) surveillance, as well as functioning fire detection and prevention systems

## Controls Assessment Checklist

| **Control** | **Yes/No** |
| --- | --- |
| Least Privilege | N |
| Disaster recovery plans | N |
| Password policies | N |
| Separation of duties | N |
| Firewall | Y |
| Intrusion detection system (IDS) | N |
| Backups | N |
| Antivirus software | Y |
| Manual monitoring, maintenance, and intervention for legacy systems | N |
| Encryption | N |
| Password management system | N |
| Locks (offices, storefront, warehouse) | Y |
| Closed-circuit television (CCTV) surveillance | Y |
| Fire detection/prevention (fire alarm, sprinkler system, etc.) | Y |

## Compliance Assessment Checklist

### *Payment Card Industry Data Security Standard (PCI DSS)*
| **Best Practice** | **Yes/No** |
| --- | --- |
| Only authorized users have access to customers’ credit card information. | N |
| Credit card information is stored, accepted, processed, and transmitted internally, in a secure environment. | N |
| Implement data encryption procedures to better secure credit card transaction touchpoints and data. | N |
| Adopt secure password management policies. | N |

### *General Data Protection Regulation (GDPR)*
| **Best Practice** | **Yes/No** |
| --- | --- |
| E.U. customers’ data is kept private/secured. | N |
| There is a plan in place to notify E.U. customers within 72 hours if their data is compromised/there is a breach. | Y |
| Ensure data is properly classified and inventoried. | N |
| Enforce privacy policies, procedures, and processes to properly document and maintain data. | Y |

### *System and Organizations Controls (SOC type 1, SOC type 2)*
| **Best Practice** | **Yes/No** |
| --- | --- |
| User access policies are established. | N |
| Sensitive data (PII/SPII) is confidential/private. | N |
| Data integrity ensures the data is consistent, complete, accurate, and has been validated. | Y |
| Data is available to individuals authorized to access it. | N |

## Recommendations

This secuirty audit had identified that Botium Toys' existing security policies and infrastructure fails to meet regulatory compliance with regards to PCI DSS, GDPR and SOC. Thus, the business is at high risk of incuring financial losses such as damages and fines. User data such as PII and SPII is at risk of unauthorized access which poses a reputational risk to the business.

To improve Botium Toys' security posture and ensure confidentiality of sensitive data, it is recommended to introduce and enforce further administrative controls such as:
- Access controls pertaining to least privilege and separation of duties;
- Industry standard secure password policies and effective account management systems;
- Business continuity plans and preparation such as diaster recovery plans and playbooks;
- Proper classification and management of assests, including legacy systems, including correct documentation and development of policies and interventions.

In addition to implementing these administrative controls, it is also recommended to introduce and monitor the following technical controls to enhance the secuirty teams ability to identify, monitor, respond to and recover from security events:
- Intrusion detection system as well as SIEM to identify unauthorized access and monitor the operational capability of systems;
- Backup of critical business data to ensure business continuity and recover from security events;
- Encyprtion of sensitive data to meet regulatory compliance.

Security teams should continue to maintain physical controls to ensure continuous security of physical assets.