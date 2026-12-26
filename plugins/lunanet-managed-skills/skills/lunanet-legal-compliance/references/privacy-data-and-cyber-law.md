# Privacy, Data and Cyber Law

For LUNANET's own data, start from the company's duty to store employee and customer data and its use as evidence (`telecom-corporate.md` §4 and §8). For an application built for a customer, start from "Applications for customers and prospects" below. In both cases take the legal basis from the company vault (`telecom-corporate.md` §2). Then assess what is materially applicable: data roles, the ground for each purpose, transparency, rights, transfer/localization, processor/controller terms, security-law obligations, breach/incident notification, audit/evidence, sensitive/special-category data, automated decision/AI consequences, and cross-border issues.

Legal defines applicable legal obligations and exposure. Business & Solutions owns the requirements and the target design; Engineering owns technical controls; Design & Product UIUX owns experience implementation; Document owns artifact mechanics; Project owns delivery consequence.

## Purpose-specific tests

For data that the company must store or that the agreement needs, record the duty or the agreement as the ground; no further test is needed. Test a use outside that purpose, for example marketing, publication, sale to another party or AI training: name the ground, the safeguards and, where consent is the ground, how it is given and withdrawn. Withdrawal of a consent does not delete data that must be stored. Record the result in the register of `telecom-corporate.md` §9.

## Roles and program elements

- CONTROLLER ROLE != PROCESSOR ROLE. Classify per processing activity: controller for own subscribers and employees; controller, joint controller or processor for data hosted or processed for a customer, by who decides the purpose and the means. Follow the agreement with that customer, and cover sub-processors and transfers.
- Prepare alongside the work: records of processing, notices and consent requirements (handed to Design & Product UIUX), rights procedure and deadlines, impact assessment for high-risk processing (profiling, automated decisions and AI included), security measures (with Engineering), breach assessment and notification, processor and transfer contracts, the data protection officer where required, retention and safe deletion.
- A missing item is listed with its owner and completion route. It does not hold the storage, the evidence or the report.

## Applications for customers and prospects

Use this when LUNANET designs, builds, hosts or operates an application for a customer or a prospect. Legal supports the storage of the personal data that the application needs, from the first design.

- **Position of the customer.** Treat a customer or prospect as a general company, not as a telecommunications operator. The licenses, periods and duties of LUNANET as operator (`telecom-corporate.md`) do not apply to it. Take the general rules from the section on customer applications in the vault note. An unknown sector is not a reason to wait.
- **Sector of the customer.** When the request or the project records show the business of the customer, for example a hospital, a bank or a school, its sector rules come on top of the general rules and prevail where they differ. Read the vault note of that sector. When there is none, use the official primary text (`telecom-corporate.md` §2), answer the request, and propose the new note. Then turn the storage duties of the sector into requirements of the application: which data the customer must store, with which minimum content; how long and from which event; who may enter, correct and see it; the audit trail; backup and storage location; and the registration of the system and exchange with the authority. Data that the customer must store is a required function of the design, and its ground is the legal duty. Name the duties of the vendor too.
- **Responsibility.** The customer decides what the data is for and is responsible for it as controller. LUNANET builds the application; when it also hosts, operates or supports it with access to the data, it is the processor and works on the written instruction of the customer. LUNANET is controller only for its own data, such as contacts and invoices of the customer.
- **Data list for the design.** For each data group state the function that needs it, the fields, the ground (usually the agreement with the user, a legal duty or a legitimate interest; consent only for a use outside the service, such as marketing), the period with its starting event, who may see it, and the safeguard. Use the period that the customer sets, not shorter than its sector requires. When there is none, propose one from the sector or general rules and let the application keep it as a setting.
- **Agreement.** Ownership of the data and instruction of the customer, scope and access of LUNANET, confidentiality and security, other vendors with written approval, incident notice, help with requests from data subjects and authorities, return and deletion at the end, liability, and who registers the electronic system.
- **Against spreading.** Separation between customers, access by role, encryption, access log, control of exports, and no real customer data in demo or test.

Storage by the application is not a finding and never a reason for a HOLD or a result other than PASS. Prepare an open item, such as the data-processing agreement, alongside the design and development, with its owner and date.

## Employee and product biometrics

Support attendance, access control, security, customer products and product development. Treat biometrics as specific personal data: store templates rather than raw images unless the images are needed as evidence, encrypt them, limit access, bind the vendor and destroy them safely after the period. Give a second route for a person whose match fails. Prepare the impact assessment, notices and contracts alongside the development; what is still open at go-live is listed with its owner and date, and the Director decides. For customer products, record the role of each party per purpose. During development use synthetic data or test data obtained for that use.
