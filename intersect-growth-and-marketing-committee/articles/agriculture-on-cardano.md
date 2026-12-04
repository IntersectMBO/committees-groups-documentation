# Agriculture on Cardano

## 1 Purpose and key findings

This paper helps delegated representatives (DReps) understand agriculture proposals for Cardano treasury funding. It explains the opportunities, what project evidence can show, and the main uncertainties. Readers can use that background to form their own assessment without needing specialist knowledge of agriculture, finance, or technology. Funding priorities and voting decisions remain with DReps.

**Agriculture connects several of Cardano’s 2030 priorities.** Traceability, payments and finance linked to agricultural assets connect to the strategy’s focus on supply chains, payments and real-world assets. This makes agriculture relevant to the network’s ambition for recurring use in the wider economy. [\[S01\]](https://product.cardano.intersectmbo.org/vision/strategy-2030/)

**Cardano already has practical agricultural examples to build on.** Published case studies describe wine traceability involving more than 30 Georgian wineries and the registration of more than 100,000 farms through the Syngenta Foundation India initiative. These illustrate two distinct uses: tracking goods and maintaining reusable farm information. [\[S20\]](https://www.cardanofoundation.org/case-studies/bolnisi) [\[S23\]](https://cardanofoundation.org/case-studies/syngenta-india)

**Other ecosystems highlight the importance of operational partners.** Santander’s Agrotoken pilot explored loans secured by grain-linked tokens; Etherisc and ACRE Africa tested weather-triggered insurance. Together, these cases suggest that reliable agricultural data, acceptance by service providers and support for users are central to adoption. [\[S24\]](https://www.santander.com/en/press-room/press-releases/2022/03/santander-and-agrotoken-join-forces-to-offer-loans-secured-by-cryptoassets) [\[S25\]](https://medium.com/mercy-corps-social-venture-fund/pilot-insights-driving-climate-resilience-for-smallholder-farmers-in-kenya-through-smart-1084d9e24cb5)

**How to use the guide**\
Section 5 offers six main questions covering need, fit, credibility, funding, risk and accountability. Use the information in the proposal and this paper to identify what is clear and what remains uncertain. The guide does not expect DReps to audit records, reconstruct budgets or independently verify field operations. The significance of any uncertainty depends on the project stage, funding requested and possible consequences.

## How to read this paper

For a quick proposal review, use section 5. Sections 2 to 4 provide agricultural context and examples; section 7 explains the governance context. Appendix D is an optional worksheet for brief notes. The project catalog, technical and regulatory reference, measurement guidance and glossary in Appendices A, B, C and E are available when useful. They are not additional review steps. Click any source reference to open its website; Appendix F gives the full source list.

## 2 Agriculture context

**Scope and Method**\
This paper reviews published material about agriculture projects, accounts from project teams and partners, standards, official governance, regulatory sources, and selected research. The cases illustrate different problems and approaches. They are not a complete project inventory or a systematic estimate of market size. The review did not include interviews, code audits or independent measurements in the field.

The Food and Agriculture Organization (FAO) and International Telecommunication Union (ITU) describe possible blockchain uses in agricultural supply chains, finance and risk management. [\[S17\]](https://www.itu.int/hub/publication/d-str-e_agricult-03-2018/) Agricultural services connect goods, information and payments. Farmers, cooperatives, warehouses, processors, buyers and lenders may each need different records. A proposal is easier to understand when it identifies the particular part of that process it would improve.

| **Use case**                 | **Problem to examine**                                                                    | **A useful result**                                                                                    |
| ---------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Traceability and compliance  | Following origin, handling and certification across organizations.                        | A buyer or verifier can match a batch to its records and use them in the actual process.               |
| Trade and finance            | Coordinating delivery, payment and stock, and access to money needed to run the business. | Payments or loans work on the agreed terms, with enforceable rights and manageable total costs.        |
| Farm records and credentials | Reusing reliable information about a farm, producer or qualification.                     | The intended service provider accepts the record, and the farmer can correct or control relevant data. |
| Agricultural insurance       | Paying for covered risks through reliable triggers and accessible payment channels.       | The insured person understands the cover and receives the payment due under the policy.                |

Agricultural processes differ. A proposal may need to handle seasonal harvests, perishable goods, changing quality, or batches that are mixed or split. A farm plot and the legal rights over that plot also need to be distinguished. Stored grain, processed coffee and livestock therefore raise different questions. Use these examples to identify the relevant issues; not every project faces all of them.

People also need the means and a reason to use a service. FAO identifies internet access, electricity, digital skills and finance as barriers to agricultural automation. A study of 245 Ugandan barley farmers examines their intention to adopt blockchain; it does not demonstrate higher incomes. Devices, data entry and support can affect whether a service is practical. Continued use after incentives end is a different result from initial registration. [\[S26\]](https://www.fao.org/family-farming/detail/en/c/1613700/) [\[S18\]](https://www.frontiersin.org/journals/sustainable-food-systems/articles/10.3389/fsufs.2025.1552637/full)

This paper includes environmental credits where they relate directly to farming or land management. Their measurement methods and registry rules need their own review. Activity in the wider carbon market should not be counted as agricultural adoption.

## 3 When blockchain fits

A blockchain can provide a shared history of transactions and records that participants can check. Its relevance depends on whether this helps solve a problem with coordination or trust. A plain-language comparison of the benefit against the existing process or a simpler alternative is enough to orient a DRep. A technical design assessment is a separate task.

| **Approach**                         | **Basic arrangement**                                                                 | **Why it may fit**                                                     |
| ------------------------------------ | ------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Existing software or shared database | One operator maintains records and controls access.                                   | Participants accept that operator and can use the service effectively. |
| Permissioned ledger                  | Known organizations share records under agreed participation rules.                   | Organizations need a common record with controlled access.             |
| Public blockchain such as Cardano    | Participants can check shared records or use programmed transfers.                    | Those capabilities provide a useful benefit for the service.           |
| Combination of systems               | Existing systems hold working data while selected records or transactions are shared. | Different parts of a service have different data and access needs.     |

## What a blockchain record can show

A digitally signed record can help show who submitted the information and whether it was later changed. It cannot, by itself, show that a harvest happened, a sensor was accurate or a warehouse holds the stated amount of grain. Research on connected devices, known as the Internet of Things (IoT), and blockchain in food supply chains highlights this reliance on input quality. The reliability of agricultural claims therefore also depends on checks and correction processes outside the blockchain. [\[S19\]](https://www.sciencedirect.com/science/article/pii/S2452414X21000595)

A digital token can represent a record or a contractual claim linked to goods. The rights it gives its holder depend on applicable law and arrangements outside the token. UNIDROIT Principle 4 leaves the existence and legal effect of that link to other law. Token ownership alone does not establish ownership of grain or land. A proposal relying on such rights needs an understandable explanation of them and any relevant specialist assessment. [\[S15\]](https://www.unidroit.org/wp-content/uploads/2024/01/Principles-on-Digital-Assets-and-Private-Law-linked-1.pdf)

## What Cardano contributes

Cardano supports native tokens, digital assets handled directly by its ledger. It also supports metadata, meaning descriptive information, and scripts that enforce programmed conditions. CIP-25 and CIP-68 are standards for linking information to assets, and managing updates. A proposer should explain how the chosen design helps deliver the service. Appendix B provides the technical detail. [\[S09\]](https://cips.cardano.org/cip/CIP-0068) [\[S10\]](https://cips.cardano.org/cip/CIP-0025) [\[S11\]](https://developers.cardano.org/docs/developers/curriculum/native-tokens/overview/)

Agricultural applications also need to exchange information with existing systems. GS1 EPCIS is an established standard for sharing supply-chain events, such as a shipment or change of custody. [\[S16\]](https://ref.gs1.org/standards/epcis/) Connecting systems, checking data, storage and user support all contribute to the cost of a service alongside Cardano fees. A low blockchain fee therefore does not establish a low total service cost. [\[S14\]](https://developers.cardano.org/docs/learn/core-concepts/fees/)

## 4.1 Evidence from Cardano

These examples summarize what project teams and partners report. They are not independent certifications of project quality. When applying a lesson to a new proposal, consider whether the users, commodity, location, and mode of operation are similar.

### Tracking goods through an existing business process

**Bolnisi**\
The Cardano Foundation describes wine traceability and inventory tools used with more than 30 Georgian wineries. This is a named example of digital records linked to physical goods. Its relevance is the connection to an existing business process. Labels, batch identifiers and physical checks still matter to the reliability of traceability. This case alone cannot establish total agricultural transaction activity or financial returns. [\[S20\]](https://www.cardanofoundation.org/case-studies/bolnisi)

**ZenGate and Palmyra**\
Palmyra is a product of zenGate. The provider describes wholesale commodity trading, traceability and escrow, where funds are held until agreed conditions are met. The Cardano Foundation reports that more than 3,000 farmers joined through a Zambian beekeeping network. This shows reported reach. [\[S28\]](https://www.zengate.global/products/palmyra-platform) [\[S29\]](https://cardanofoundation.org/case-studies/palmyra)

### Using farm records to support other services

**5am and Syngenta Foundation India**\
This initiative records farm information, including boundaries checked with satellite data, for reuse by services such as lenders and insurers. The Cardano Foundation reports more than 100,000 registered farms. Registration is a starting point; it does not establish that farmers received loans or insurance, or improved their income. [\[S23\]](https://cardanofoundation.org/case-studies/syngenta-india) The full 5am treasury proposal separates reported existing activity, targets for the funded period, and longer-term projections. This helps a DRep distinguish what exists from what funding is intended to achieve. [\[S50\]](https://adastat.net/governances/aaa6d9ccb72639c77db46b73bec2eaff9e5fcdfa04909cf1a0f7855a4d31485a00) Appendix A records the different registration figures and their limits.

**DigiFarm and EcoMandala**\
These projects illustrate different uses of farm and environmental data, at different stages. DigiFarm describes services that detect field boundaries and analyze farm data. Its Fund 14 passport proposal aims to create at least 100 farmer identities; that proposal is marked Not approved. The EcoMandala v2 Fund 14 proposal is also marked Not approved and describes earlier prototype work. These statuses apply to the named proposals, not to every activity or funding source of the organizations. [\[S30\]](https://projectcatalyst.io/funds/14/cardano-use-cases-concepts/ecomandala-v2-on-chain-environmental-intelligence) [\[S31\]](https://projectcatalyst.io/funds/14/cardano-use-cases-concepts/digifarm-credit-and-climate-passport) [\[S32\]](https://digifarm.io/)

### Issuing tokens and maintaining shared software

**fWHEAT and Agrow Labs**\
The Cardano Foundation’s Q3 2025 report records the launch of fWHEAT and Agrow Labs becoming a joint maintainer of software for product origin and certification. Launching an asset and maintaining software are different contributions. Neither account, on its own, shows the value still locked, what an audit checked, or whether agricultural users continue to use the service. [\[S21\]](https://www.cardano.foundation/blog/quarterly-q3-2025)

What this means for a review. One project may use another project’s identity, token, or data service. Several organizations may therefore report the same farmers or transactions. Those figures cannot simply be added together. The relevant distinction is between building a component and showing that people or other services use it.

### Agriculture’s potential contribution to Cardano’s 2030 goals

Cardano’s 2030 Strategy identifies goals for transaction activity, monthly active users and total value locked. Agriculture could contribute through services such as traceability, payments and commodity finance. The size of that contribution remains uncertain. These network-wide goals provide strategic context; they are not funding requirements for individual agriculture proposals.

The initial research recorded the agriculture figures below. They are retained as preliminary, unverified estimates. The available supporting material does not yet provide enough detail to reproduce the totals or establish that they use the same definitions as the network targets.

| **Measure**          | **Network-wide 2030 target**                | **Figure recorded in the initial research**                                                                                  | **How to interpret the figure**                                                                                                                                       |
| -------------------- | ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Monthly transactions | At least 27 million                         | **Approximately 35,000 per month**, attributed in the initial research to documentation from Bolnisi, 5am.earth and Palmyra. | The reporting period and combined calculation remain unconfirmed. This is not an established total for agricultural activity on Cardano.                              |
| Monthly active users | 1 million, measured through wallet activity | **Approximately 12,000 decentralized identifiers (DIDs)**, described as active in the initial research.                      | The meaning of “active” and the reporting period remain unconfirmed. Identifiers cannot be treated as equivalent to monthly active wallets or people using a service. |
| Total value locked   | $3 billion                                  | **Approximately $4.5 million**, attributed in the initial research to tokenized agricultural assets and fWHEAT pools.        | The assets included, valuation date and calculation remain unconfirmed. Token market value and the value of physical crops do not, by themselves, establish TVL.      |

These estimates do not support a reliable calculation of agriculture’s share of Cardano activity or its progress toward the network targets. For DReps, the useful connection is whether a proposal explains its expected contribution and presents understandable evidence of progress. A project’s relevance to a strategic goal does not establish its delivery prospects or value for money.

Appendix A contains the project evidence reviewed for this paper. Appendix C explains the differences between the measures.

## 4.2 Evidence from other ecosystems

These examples include public blockchains, permissioned ledgers, and conventional software providers that have used blockchain. They may compete in some parts of a service and work together in others. Their chain names alone do not make their users, transaction counts, costs or business results comparable.

### Financing trade and completing payments

**Agrotoken and Santander**\
Santander’s March 2022 announcement describes a pilot that tested the technology and operations needed to use grain-linked tokens as loan collateral. Collateral is an asset a lender can claim if a borrower fails to repay. The useful precedent is a lender taking part in a defined financing process. The pilot is not evidence of the loans outstanding today. Lending against physical goods also depends on stock, legal rights and arrangements for default; these require expertise beyond checking a token record. [\[S24\]](https://www.santander.com/en/press-room/press-releases/2022/03/santander-and-agrotoken-join-forces-to-offer-loans-secured-by-cryptoassets)

**AgriDex**\
The project’s 2024 release describes an agricultural marketplace built on Solana. Its website describes trade and payment settlement. Its risk notice explains dependencies on stablecoins, available liquidity, custody and outside providers. A recipient’s experience includes the time and cost of obtaining usable funds, beyond the blockchain transaction itself. These sources do not establish a cost or speed advantage in every situation. [\[S33\]](https://agridex.com/) [\[S34\]](https://agridex.com/risk-notice) [\[S49\]](https://chainwire.org/2024/12/04/rwa-marketplace-agridex-launches-agri-token-to-decentralise-and-transform-the-agricultural-industry/)

### Insurance with an operational partner

**Etherisc and ACRE Africa**\
Mercy Corps Ventures reports a Kenyan weather-index insurance pilot involving more than 12,500 farmers, with faster claims processing across successive phases. The account comes from a program partner and covers 2021–2022. It suggests useful questions about how farmers obtain the insurance, understand it and receive payments. It does not show that blockchain caused every improvement or establish how many farmers are covered today. [\[S25\]](https://medium.com/mercy-corps-social-venture-fund/pilot-insights-driving-climate-resilience-for-smallholder-farmers-in-kenya-through-smart-1084d9e24cb5)

### Sharing data and keeping services available

OriginTrail’s 2022 report describes food supply-chain projects, including Church of Oak, and the use of GS1 standards. TE-FOOD describes TrustChain as public-permissioned: records can be read publicly, while permission is needed to write or validate them. These examples show why data exchange and participation rules matter. Their wider network activity cannot be treated as comparable counts of agricultural users. [\[S37\]](https://origintrail.io/blog/origintrail-yearly-report-2022-towards-ai-grade-knowledge-assets) [\[S38\]](https://te-food.com/solution/blockchain/)

Service providers and their arrangements can change. Agridence announced its acquisition of farmer connect in August 2025. IBM’s January 2025 notice about withdrawing cloud services refers to IBM Food Trust and Blockchain Transparent Supply. An older deployment is therefore evidence of past activity, not necessarily of a service still available on the same terms. Continuity for users and their records is part of the wider service. [\[S36\]](https://agridence.com/press-releases/acquisition-farmerconnect) [\[S35\]](https://www.ibm.com/support/pages/cloud-service-program-withdrawal-ibm-supply-chain-intelligence-suite-and-ibm-blockchain-transparent-supply-and-select-parts-withdrawal-ibm-sterling-order-management)

AgriDigital describes grain-management software and, separately, a 2017 blockchain pilot. Activity across its software business should not be counted as use of a public blockchain today. Appendix A also covers GrainChain, AgriLedger, Dimitra and carbon-market services linked to agriculture. [\[S41\]](https://www.agridigital.io/) [\[S42\]](https://medium.com/www-blog-agridigital-io/certified-fraudulent-4c8551a51fab)

What the comparison suggests. Agricultural services depend on buyers or lenders accepting them, information moving between systems, reliable input data and continuing operations. Blockchain features address only part of that picture. This is our interpretation of the cases. It is not a ranking of ecosystems or proof that the same model will work elsewhere.

## 5 Reviewing a proposal

Use these six questions to read a proposal alongside the background in this paper. Match your expectations to the project stage. Where an important claim needs specialist assurance, consider the review supplied; DReps are not expected to repeat that work. An unanswered question can remain an uncertainty in your judgment.

### Step 1 Understand the need

**What problem would the project solve, and for whom?**

A clear explanation connects a specific group, place or commodity with a practical problem. The farmer, user, buyer and person paying may be different. Consider whether the proposed benefit makes sense for the people concerned.

### Step 2 Understand the role of Cardano

**Why is Cardano useful for this service?**

The proposal should explain what shared records or transactions improve compared with the existing process. Focus on the benefit for users and the contribution to Cardano; a list of technical features alone does not explain that benefit.

### Step 3 Consider the evidence of delivery

**What supports the team’s ability to deliver this stage?**

Consider the experience, partner roles and results presented. A pilot needs a credible plan for learning; an expansion needs evidence from earlier work. A named partner or demonstration does not by itself establish a firm commitment or regular use.

### Step 4 Understand the funding request

**Is it clear what the requested funding will deliver?**

Look for an understandable connection between the amount, main activities and expected results, including the benefit of Treasury support. A clear budget supports assessment without proving value for money. Unexplained assumptions can remain an uncertainty.

### Step 5 Recognize the main risks

**Does the proposal explain the main risks to its promised benefit?**

Focus on the risks most relevant to this service. Software may work while farm information is unreliable or a buyer does not accept the records. Consider the explanation of how these risks will be handled and any relevant specialist findings.

### Step 6 Understand how progress will be shown

**How will the team show meaningful progress?**

Look for understandable results, a time frame and progress reporting. Registrations show that records were created; service use shows something further. A pilot can provide useful learning, while expansion needs evidence of continued use. Targets and demonstrated results have different meanings.

Record the main reason for your assessment and any uncertainty that matters. Seek clarification if it could change your judgment. Appendix D offers optional notes; there is no automatic score or voting instruction.

## 6 Understanding common agricultural claims

The explanations below help interpret different kinds of proposals. Read the ones relevant to the service being considered. They are background for the six questions, not an additional checklist. Appendix B holds optional detail for specialist review.

### Traceability and compliance

Traceability follows goods and their records as they move, are processed or are mixed. A consumer QR code alone does not establish that the history is complete. A compliance claim also concerns particular products, countries and responsibilities. The EU Deforestation Regulation (EUDR) covers specified commodities and products; blockchain records do not replace its required checks. Appendix B retains the dated regulatory guidance. [\[S05\]](https://environment.ec.europa.eu/topics/forests/deforestation/regulation-deforestation-free-products_en) [\[S06\]](https://eur-lex.europa.eu/legal-content/en/LSU/?uri=CELEX%3A32023R1115) [\[S07\]](https://green-forum.ec.europa.eu/nature-and-biodiversity/deforestation-regulation-implementation/information-system-deforestation-regulation_en) [\[S08\]](https://eudr.webcloud.ec.europa.eu/tracesnt/help/eudr-documentation/operator/faq.html)

### Commodity trade and finance

A token linked to grain or another commodity does not, by itself, establish rights to the goods or protect against loss. Lending and trade still depend on arrangements outside the blockchain. For payments, a fast transaction is different from a recipient receiving usable money after conversion and fees. A DRep can assess whether the proposal explains these distinctions without valuing collateral or reviewing lending contracts. [\[S15\]](https://www.unidroit.org/wp-content/uploads/2024/01/Principles-on-Digital-Assets-and-Private-Law-linked-1.pdf) [\[S34\]](https://agridex.com/risk-notice)

### Farm records and credentials

A person, a land parcel, a farm business, and a qualification are each different things to record. Creating a record does not show that a lender, buyer or insurer accepts it. A map does not establish legal ownership. The practical benefit comes from reliable records that people can use, with appropriate privacy and correction arrangements. [\[S12\]](https://www.w3.org/TR/2022/REC-did-core-20220719/) [\[S15\]](https://www.unidroit.org/wp-content/uploads/2024/01/Principles-on-Digital-Assets-and-Private-Law-linked-1.pdf)

### Agricultural insurance

Index insurance pays when an agreed indicator, such as rainfall, reaches a trigger. It does not assess every farmer’s loss. The indicator may not reflect the farmer’s actual experience; this is called basis risk. Understanding that limitation helps a DRep interpret a claim about automated payouts without evaluating the insurance model. [\[S27\]](https://www.ifc.org/en/what-we-do/sector-expertise/financial-institutions/financial-inclusion/insurance)

### Environmental credits connected to agriculture

Environmental credits depend on evidence of an environmental benefit. Measurement limits, how long the benefit lasts and the rules of the relevant registry matter separately from the token. Microsoft’s soil-carbon account and Toucan’s registry documentation illustrate these distinctions. DReps can consider the explanation and verification supplied without assessing a carbon-measurement model themselves. [\[S43\]](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/microsoft-carbon-removal-lessons-from-an-early-corporate-purchase-january-2021.pdf) [\[S45\]](https://docs.toucan.earth/toucan/carbon-bridge)

## 7 Governance and public value

### Governance requirements and review guidance

The Cardano Constitution sets requirements for treasury withdrawals. The cited text requires a purpose, delivery period, costs, conditions for returning funds, disclosure of treasury ADA received in the previous 24 months, named administrators and funding for independent audits and oversight. Withdrawals must stay within the applicable Net Change Limit. These are governance requirements, separate from this paper’s review suggestions. [\[S03\]](https://cardano.org/constitution/)

Treasury withdrawals require DRep and Constitutional Committee approval. The Constitutional Committee assesses constitutionality; administering funds is a separate role from voting. The review guide does not assign DReps the administrator’s or auditor’s work. Apply the Constitution and governance rules in force when the action is submitted. Appendix B preserves further detail on administration and evidence. [\[S03\]](https://cardano.org/constitution/) [\[S04\]](https://cardano.org/governance/treasury/)

### Treasury revenue and broader value

Project revenue, network fees, treasury income and voluntary contributions are different measures. The official treasury explanation describes transaction fees and ADA released from reserves entering a reward pot, with 20% going to the treasury; donations are a separate route. A project earning revenue does not mean that revenue is paid into the treasury. Any forecast or promised payment needs a clear explanation of its assumptions and mechanism. [\[S04\]](https://cardano.org/governance/treasury/)

Shared tools, connections to existing standards and useful knowledge can also benefit Cardano. The relevant question is whether the proposal makes that benefit understandable, including who can use the result. DReps can weigh this alongside the amount requested, other uses of the funds and ongoing responsibilities. Public infrastructure can have value beyond a direct cash return.

## 8 Conclusion

The findings support agriculture as a credible area of opportunity for Cardano’s real-world adoption. Traceability and farm-record initiatives provide a base to build on. Examples from other ecosystems show how blockchain can connect to agricultural lending and insurance. Together, they suggest scope to extend Cardano’s use across production, trade and financial services. [\[S20\]](https://www.cardanofoundation.org/case-studies/bolnisi) [\[S23\]](https://cardanofoundation.org/case-studies/syngenta-india) [\[S24\]](https://www.santander.com/en/press-room/press-releases/2022/03/santander-and-agrotoken-join-forces-to-offer-loans-secured-by-cryptoassets) [\[S25\]](https://medium.com/mercy-corps-social-venture-fund/pilot-insights-driving-climate-resilience-for-smallholder-farmers-in-kenya-through-smart-1084d9e24cb5)

Agriculture could contribute to the 2030 goals through recurring transactions, participation by farmers and businesses, and capital used in agricultural finance. The contribution to monthly active wallets and total value locked depends on how services operate and where activity and assets are recorded. Continued service use is the foundation for those contributions. [\[S01\]](https://product.cardano.intersectmbo.org/vision/strategy-2030/)

Requirements such as the EU Deforestation Regulation reinforce the importance of reliable information about the origin of covered products. They give businesses a practical reason to improve supply-chain records. Adoption of Cardano will depend on whether a service provides useful, affordable and trustworthy results within the processes those businesses follow. [\[S05\]](https://environment.ec.europa.eu/topics/forests/deforestation/regulation-deforestation-free-products_en)

The reviewed cases highlight the role of reliable data, acceptance by agricultural and financial service providers, and practical support for users. Shared tools and reusable records could help benefits extend across projects and regions.

For DReps, this makes agriculture a relevant area to consider alongside other uses of treasury funding. A pilot, shared component and expansion can each offer value appropriate to their stage. The six questions in this paper help connect a proposal’s intended benefit with its evidence, funding and uncertainties. Strategic relevance and clear communication support a review; funding priorities and decisions remain with DReps.

Agriculture’s long-term importance for Cardano will depend on services becoming useful in everyday production and trade. If services are being used continuously because they improve records, payments or access to finance, the vertical could become a durable contributor to Cardano’s 2030 ambitions.

**Limits of the research**

This review does not establish reliable totals for the whole agriculture sector or show that blockchain caused better results than conventional systems. Further evidence may strengthen or change the conclusions.

## Appendix A

### Cardano project catalog

This catalog brings together project descriptions, funding proposals and published case studies, including Cardano Foundation reports. It shows the range of agricultural activity connected to Cardano and the different stages represented. The final column explains what each example contributes to understanding the vertical.

| **Project or product** | **Evidence available**                                                                                                                                                                                                                                                                                                                                                                                                                                                    | **What this example illustrates**                                                                                                                                                                             |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| zenGate and Palmyra    | Provider describes a Cardano commodity platform. The Cardano Foundation reports more than 3,000 Zambian farmers joining it. [\[S28\]](https://www.zengate.global/products/palmyra-platform) [\[S29\]](https://cardanofoundation.org/case-studies/palmyra)                                                                                                                                                                                                                 | Producer-to-buyer trade as a use case for commodity records, traceability and payment coordination.                                                                                                           |
| Bolnisi                | The Cardano Foundation describes Georgian wine traceability with more than 30 wineries. [\[S20\]](https://www.cardanofoundation.org/case-studies/bolnisi)                                                                                                                                                                                                                                                                                                                 | Traceability within an established wine supply chain, linking digital records with physical products.                                                                                                         |
| 5am and Syngenta India | The Cardano Foundation reports more than 100,000 registered farms. The 5am summary reports 10,500 registered farmers and expansion targets. The full treasury proposal dates its 10,500 farmer/farm registration baseline to 5 May 2026. [\[S22\]](https://5am.earth/cardano-proposal) [\[S23\]](https://cardanofoundation.org/case-studies/syngenta-india) [\[S50\]](https://adastat.net/governances/aaa6d9ccb72639c77db46b73bec2eaff9e5fcdfa04909cf1a0f7855a4d31485a00) | Farm records designed for reuse by lenders, insurers and other service providers. The proposal also illustrates the distinction between existing activity, funded-period targets and longer-term projections. |
| DigiFarm               | Provider describes field mapping and data analysis. Its Fund 14 passport proposal is Not approved and targets at least 100 farmer identities. [\[S31\]](https://projectcatalyst.io/funds/14/cardano-use-cases-concepts/digifarm-credit-and-climate-passport) [\[S32\]](https://digifarm.io/)                                                                                                                                                                              | Field mapping and data analysis as foundations for proposed farmer identities and agricultural services.                                                                                                      |
| EcoMandala             | The Fund 14 v2 proposal is Not approved. It reports earlier work to test the concept. [\[S30\]](https://projectcatalyst.io/funds/14/cardano-use-cases-concepts/ecomandala-v2-on-chain-environmental-intelligence)                                                                                                                                                                                                                                                         | Environmental data and early concept development as inputs to proposed agricultural information services.                                                                                                     |
| Agrow Labs             | The Cardano Foundation’s Q3 2025 report names Agrow Labs as a joint maintainer of a repository. [\[S21\]](https://www.cardano.foundation/blog/quarterly-q3-2025)                                                                                                                                                                                                                                                                                                          | Shared software maintenance as an ecosystem contribution that supports the development of agricultural tools.                                                                                                 |
| fWHEAT                 | The Cardano Foundation’s Q3 2025 report records the launch of a wheat-linked token. [\[S21\]](https://www.cardano.foundation/blog/quarterly-q3-2025)                                                                                                                                                                                                                                                                                                                      | A wheat-linked token as an example of representing agricultural assets on Cardano.                                                                                                                            |

### Other ecosystem applications

Each description below reflects the cited source. It does not mean that every transaction of the company takes place on that chain, or that an older technical design remains in use.

| **Project**              | **Evidence available**                                                                                                                                                                                                                                                                                                                 | **Limits and lessons for review**                                                                                                     |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Agrotoken                | Santander’s March 2022 pilot account describes grain-linked loan collateral. [\[S24\]](https://www.santander.com/en/press-room/press-releases/2022/03/santander-and-agrotoken-join-forces-to-offer-loans-secured-by-cryptoassets)                                                                                                      | Historical partner evidence. Check lender acceptance, stock, legal rights, redemption and what happens on default.                    |
| Etherisc and ACRE Africa | Mercy Corps Ventures reports a Kenyan weather-index insurance pilot in 2021–2022. [\[S25\]](https://medium.com/mercy-corps-social-venture-fund/pilot-insights-driving-climate-resilience-for-smallholder-farmers-in-kenya-through-smart-1084d9e24cb5)                                                                                  | Pilot participants are not a count of users today. Examine basis risk, the insurer’s ability to pay and access to payments.           |
| AgriDex                  | A project release identifies Solana. Its website and risk notice describe trade payments and dependencies. [\[S33\]](https://agridex.com/) [\[S34\]](https://agridex.com/risk-notice) [\[S49\]](https://chainwire.org/2024/12/04/rwa-marketplace-agridex-launches-agri-token-to-decentralise-and-transform-the-agricultural-industry/) | There is no independent total-cost comparison here. Examine the whole payment journey and the parties responsible for it.             |
| OriginTrail              | The project’s 2022 report describes food traceability using a decentralized knowledge graph, which links records, and GS1 standards. [\[S37\]](https://origintrail.io/blog/origintrail-yearly-report-2022-towards-ai-grade-knowledge-assets)                                                                                           | Project-reported evidence. Counts of linked data records are not counts of agricultural users or market share.                        |
| TE-FOOD                  | Provider describes TrustChain as public-permissioned: public reading, with permission needed to write and validate. [\[S38\]](https://te-food.com/solution/blockchain/)                                                                                                                                                                | Check participation, access and links to other systems. Define the time period and unit before comparing reported activity.           |
| GrainChain               | Provider describes software combining agricultural operations, blockchain and connected devices (IoT). [\[S39\]](https://www.grainchain.com/)                                                                                                                                                                                          | Older profile figures do not verify its technical design or scale today. Check how the full process works and who does what.          |
| AgriLedger               | Provider case material describes fruit supply-chain work in Haiti. [\[S40\]](https://agriledger.com/case-studies/)                                                                                                                                                                                                                     | The account is promotional and was read through indexed text. Income and transaction-performance claims need supporting measurements. |

### Software and environmental examples

| **Project**     | **Evidence available**                                                                                                                                                                                                                                                                                                                           | **Limits and lessons for review**                                                                                                                    |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| IBM Food Trust  | IBM’s January 2025 notice about withdrawing cloud services refers to Food Trust and Blockchain Transparent Supply. [\[S35\]](https://www.ibm.com/support/pages/cloud-service-program-withdrawal-ibm-supply-chain-intelligence-suite-and-ibm-blockchain-transparent-supply-and-select-parts-withdrawal-ibm-sterling-order-management)             | Historical example. Check service availability and arrangements for moving users and data. The notice does not establish daily activity.             |
| farmer connect  | Agridence’s acquisition announcement describes a combined agricultural compliance and traceability service. [\[S36\]](https://agridence.com/press-releases/acquisition-farmerconnect)                                                                                                                                                            | Assess the combined service and responsible provider. Check its design, evidence from customers and plans to keep it available.                      |
| AgriDigital     | Grain-management software description and the provider’s account of its 2017 CBH blockchain pilot. [\[S41\]](https://www.agridigital.io/) [\[S42\]](https://medium.com/www-blog-agridigital-io/certified-fraudulent-4c8551a51fab)                                                                                                                | Separate activity in the wider software business from blockchain activity. The pilot does not establish on-chain volume today.                       |
| Dimitra and OMA | Provider describes an initiative linking digital assets to avocado farming in Kenya. [\[S47\]](https://dimitra.io/oma-rwa/)                                                                                                                                                                                                                      | Targets do not verify planting, yields or investor returns. Examine rights, farming results and benefits to participants.                            |
| Regen Network   | Microsoft’s January 2021 buyer report includes Australian soil-carbon projects with Regen Network. [\[S43\]](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/microsoft-carbon-removal-lessons-from-an-early-corporate-purchase-january-2021.pdf)                                   | Historical buyer evidence, not a registry total for today. Assess carbon measurement and how long storage lasts separately from token operation.     |
| Toucan          | Documentation explains links between tokens and carbon registries, and a May 2025 open-source transition. It says new Verra tokenization has not been eligible since 2022. [\[S44\]](https://docs.toucan.earth/resources/frequently-asked-questions/faq-for-transition-to-open-source) [\[S45\]](https://docs.toucan.earth/toucan/carbon-bridge) | Registry and product rules have changed. Check which credits are eligible, who maintains and controls the service, and how credits are retired.      |
| Klima Protocol  | Provider describes infrastructure on Base for permanently retiring voluntary carbon credits. [\[S46\]](https://www.klimaprotocol.com/)                                                                                                                                                                                                           | This is a related carbon-market example, not a broad measure of agricultural activity. Distinguish its functions from earlier KlimaDAO descriptions. |

## Appendix B

### Technical reference

This appendix explains technical and regulatory claims and the scope of more detailed reviews. Consult a topic when it matters to a particular proposal. DReps are not expected to complete these checks or study every topic. Where specialist assurance is important, its scope, findings and limits should be understandable to the reader.

**Information linked to tokens and control of transfers**

CIP-68 links a user token to a reference NFT. That NFT is held in a transaction output with a datum, which stores the associated information. The script controlling it can allow updates or keep the data unchanged. CIP-25 links information to an asset through transactions that mint tokens. It also supports updates where the minting policy allows them. Assess the design against the service’s needs for updates, access and verification. Using a standard does not replace testing the implementation. [\[S09\]](https://cips.cardano.org/cip/CIP-0068) [\[S10\]](https://cips.cardano.org/cip/CIP-0025)

A basic transfer of Cardano native tokens does not require a smart contract to run. Adding a compliance label to token information does not, by itself, restrict every wallet transfer. If a proposal promises transfer controls, ask how the asset is held, how transfers are approved and which tests show that the controls work. [\[S11\]](https://developers.cardano.org/docs/developers/curriculum/native-tokens/overview/)

**Identity and privacy**

A decentralized identifier (DID) can identify a person, organization or thing. The W3C DID Core standard allows different systems underneath it; an identifier does not have to be recorded on a public blockchain. The standard also cautions against placing personal information in public DID documents. Ask who issues and controls records, why that issuer should be trusted, and how permissions, corrections, revocation and recovery work. Specify which information stays outside public records. [\[S12\]](https://www.w3.org/TR/2022/REC-did-core-20220719/)

**Handling more activity and assessing total costs**

Hydra Heads are one option for handling more activity outside Cardano’s base chain. They involve a known group of participants and assumptions about cooperation and access to data, with settlement or dispute processes involving Cardano. Assess whether those arrangements fit how the service will actually be used. Choosing Hydra does not, by itself, show demand from agricultural users or better results. [\[S13\]](https://hydra.family/head-protocol/docs/faqs)

Cardano fees depend on transaction size and, where relevant, script execution and reference-script costs. A fee calculated in ADA is not a fixed cost in euros or dollars. Include other costs where relevant: minimum balances or locked funds, wallet operations, organizing transaction data for retrieval, private storage, outside data, connections between systems and field support. [\[S14\]](https://developers.cardano.org/docs/learn/core-concepts/fees/)

**Evidence that matches the claim**

Different evidence supports different claims. A transaction hash can show that an event was recorded; a repository can show that code was published. A security review concerns what was examined, its findings and whether problems were fixed. Agricultural claims need evidence from the real process, and physical assets also raise questions of rights and custody. These checks may be carried out by relevant specialists and summarized for DReps. [\[S15\]](https://www.unidroit.org/wp-content/uploads/2024/01/Principles-on-Digital-Assets-and-Private-Law-linked-1.pdf) [\[S19\]](https://www.sciencedirect.com/science/article/pii/S2452414X21000595)

### Regulatory reference

**EU Deforestation Regulation**

EUDR covers specified products linked to cattle, cocoa, coffee, oil palm, rubber, soy and wood. Duties depend on the product and the organization’s role. Check the product’s commodity code and the relevant operator category; the regulation does not cover all agriculture. [\[S06\]](https://eur-lex.europa.eu/legal-content/en/LSU/?uri=CELEX%3A32023R1115)

As checked on 2 November 2026, the European Commission lists application from 30 December 2026 for large and medium operators, and 30 June 2027 for micro and small operators. Micro and small operators already covered by the EU Timber Regulation have a 30 December 2026 date. Products newly added under Delegated Regulation 2026/2102 have a 30 December 2027 date. Recheck the applicable legal text before publication or a proposal review. [\[S05\]](https://environment.ec.europa.eu/topics/forests/deforestation/regulation-deforestation-free-products_en)

The official information system accepts location data and submissions through its user interface and an API, a way for software systems to exchange information. It supports GeoJSON, a format for geographic data. The technical guidance explains ways to represent plots and make simplified declarations. It does not require farmer data or compliance records to be placed in a public blockchain datum. [\[S07\]](https://green-forum.ec.europa.eu/nature-and-biodiversity/deforestation-regulation-implementation/information-system-deforestation-regulation_en) [\[S08\]](https://eudr.webcloud.ec.europa.eu/tracesnt/help/eudr-documentation/operator/faq.html)

For a proposal promising compliance, ask the team to show how it will meet each claimed obligation. Identify the required data, responsible party, checks and submission process. Establish whether buyers or regulated operators accept the result. A provider calling its tool “compliant” should explain which requirements and implementation that claim covers.

**Rights over physical goods and land**

Ask how the digital record connects to the rights it represents. Review the contracts, applicable law, custody duties, ways to enforce a claim and any competing claims. UNIDROIT’s principles do not create a universal rule that holding a token gives ownership of a physical asset. [\[S15\]](https://www.unidroit.org/wp-content/uploads/2024/01/Principles-on-Digital-Assets-and-Private-Law-linked-1.pdf)

**Other questions that depend on local law**

Lending, insurance, payments and investment services may need different permissions and disclosures from a traceability tool. A proposal should identify what services it performs, the countries involved and who is responsible for checking the applicable requirements. Privacy and consent also depend on the information processed and who handles it. Review the arrangement itself; its blockchain does not establish whether it is lawful.

This paper does not determine whether the listed projects comply with the law in a particular country. If a proposal relies on such an assessment, DReps should be able to see who prepared it, when, what it covers and which assumptions it makes.

### Optional detail for SMEs

The material below describes what a more detailed review may cover. It is available for agriculture specialists, technical reviewers and other readers who choose to go deeper. It is not an additional DRep checklist. A DRep can use a clear summary of relevant findings and note any unresolved uncertainty.

**System choices**

| **Approach**                         | **When to consider it**                                                                    | **What to check**                                                                      |
| ------------------------------------ | ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| Existing software or shared database | Participants accept one operator maintaining the records and granting access.              | Trust in that operator, ability to export data, control of access and recovery.        |
| Permissioned ledger                  | Known organizations need a shared record with controlled participation.                    | Who can write and validate records, change rules and resolve disputes.                 |
| Public blockchain such as Cardano    | Public checks or transfers with programmed conditions add value for the participants.      | Privacy, transaction design, access keys, connections to services and ongoing support. |
| Combination of systems               | Working data stays in existing systems while selected evidence or transactions are shared. | Whether linked information stays accessible and records can be matched across systems. |

**Demand and delivery evidence**

A detailed assessment may use interviews or observations, the current process and a starting measure of the problem. The user, beneficiary and payer can differ. The source and sample determine whose experience is represented; small or team-reported samples leave uncertainty about wider demand. Relevant delivery evidence includes dated pilots, agricultural and technical experience, earlier funded work, partner responsibilities and acceptance by the intended user. A service commitment, an expression of interest, a demonstration and regular use support different conclusions. Limited evidence may justify a smaller learning exercise, without deciding the funding outcome.

**Implementation and ongoing costs**

An implementation review can examine how data and payments move, alternatives, system connections and total operating costs. It can distinguish public and private records, update rights, error correction and recovery of lost access. Untested connections, assumed access to data and components not yet built are dependencies to explain. Data compatibility, privacy and user access can affect whether the design meets the need; added complexity does not establish suitability.

**Funding assumptions and dependencies**

A detailed budget review can connect costs with activities, identify prior or overlapping funding, and distinguish newly funded work from commercial activity already paid for elsewhere. It may cover user and price assumptions, outside-provider costs, maintenance, ownership of software or data, and terms for reuse by other teams. The request alone does not establish which business model is appropriate.

Field operations, training, verification, customer acquisition and user support can cost more than blockchain fees. A financial reviewer may examine the effect of fewer users, delays in connecting systems or a different ADA price, together with dependence on additional funding. Payment dates can be compared with expected delivery and the need for working capital. This is SME context, not a modeling task assigned to DReps.

**Operational safeguards**

Relevant reviews can cover data checks, security responsibilities, privacy and consent, legal rights, custody, insurance or responsibility for losses, and backup arrangements. They can identify who is responsible for each material risk and what remains uncertain. Security and legal findings apply within their stated scope; agricultural operations need evidence of their own. For a shared service, access to usable exports and a transition plan can help users continue if a provider stops operating.

**Evidence and administration**

Detailed milestone records can specify the deliverable, intended user, starting position, acceptance conditions, time period, evidence source and verifier. Claims about people or physical goods may need operational records alongside blockchain evidence. Sampling, permissions and privacy affect what can be checked. Delivery arrangements can name who accepts work, manages changes, holds and releases payments, and handles unused funds. These are responsibilities for the relevant delivery and oversight parties.

**Examples of evidence for project milestones**

| **Project stage**     | **Example milestone**                                                | **Evidence for accepting the work**                                                                                         |
| --------------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Exploration           | Test whether a buyer needs the proposed traceability service.        | Document interviews, the process and costs. Have the buyer review findings. Explain reasons to proceed, change or stop.     |
| Pilot                 | Run a defined process for one commodity with named participants.     | Check a sample of batches or payments against the records. Record errors and user acceptance. Explain the test’s limits.    |
| Expansion             | Extend a service with demonstrated results to a new group or region. | Show repeat use, how well connected systems work, support costs and results over a suitable period.                         |
| Shared infrastructure | Enable another team to use the component.                            | Provide documentation and usable interfaces. Have an independent team demonstrate the intended process using the component. |

These examples describe evidence that delivery teams, users or reviewers may provide. They do not require DReps to conduct interviews, inspect samples or test software. If payment depends on milestones, the actual arrangement must define who holds the funds and how they are released; the table itself creates no payment mechanism.

The cited Constitution also requires funds held by administrators before payment to recipients to be kept in separate, auditable accounts. Those funds must not be delegated to stake pool operators, and their voting stake must use the predefined abstain option. These are requirements for administration, not extra operational tasks for DReps. [\[S03\]](https://cardano.org/constitution/)

**Detail by agricultural use case**

The following examples describe the subject of an SME review. Only the topics relevant to the proposed service need consideration.

**Traceability and compliance**

A specialist traceability review can test whether records follow real batches as goods are combined, split, processed or sold, and how missing or conflicting information is handled. Sample matching or a recall demonstration can show whether the records are usable. Acceptance by the buyer or verifier matters. A consumer QR code alone does not demonstrate the full custody history. Compliance review concerns the specific product, jurisdiction, responsible party and obligation. EUDR duties and application dates vary, and official systems support maps and software connections. [\[S05\]](https://environment.ec.europa.eu/topics/forests/deforestation/regulation-deforestation-free-products_en) [\[S06\]](https://eur-lex.europa.eu/legal-content/en/LSU/?uri=CELEX%3A32023R1115) [\[S07\]](https://green-forum.ec.europa.eu/nature-and-biodiversity/deforestation-regulation-implementation/information-system-deforestation-regulation_en) [\[S08\]](https://eudr.webcloud.ec.europa.eu/tracesnt/help/eudr-documentation/operator/faq.html)

**Commodity trade and finance**

A specialist review of token-linked goods can examine the underlying rights, who holds the goods, competing creditor claims, stock checks, quality, valuation and redemption. It can also cover spoilage, borrower default and delivery disputes. Payment-cost comparisons include currency conversion, access to usable money and all fees. These questions concern legal and financial arrangements beyond confirming a blockchain transaction. [\[S15\]](https://www.unidroit.org/wp-content/uploads/2024/01/Principles-on-Digital-Assets-and-Private-Law-linked-1.pdf) [\[S34\]](https://agridex.com/risk-notice)

**Farm records and credentials**

Detailed review can establish whether a record identifies a person, parcel, business or qualification; who confirms it; and how correction, reuse and access work. A lender, buyer or insurer may accept a record only on particular terms. Personal information needs suitable access and privacy controls. A plot map by itself does not establish ownership. [\[S12\]](https://www.w3.org/TR/2022/REC-did-core-20220719/) [\[S15\]](https://www.unidroit.org/wp-content/uploads/2024/01/Principles-on-Digital-Assets-and-Private-Law-linked-1.pdf)

**Agricultural insurance**

Index insurance pays when an agreed indicator reaches a trigger, rather than assessing each farmer’s individual loss. Basis risk is the possibility that the indicator does not reflect that loss. An insurance specialist can assess local design and testing, policy exclusions, who pays premiums, the insurer’s ability to pay claims, access to payments and complaints. Automating payments does not fix a poorly chosen trigger. [\[S27\]](https://www.ifc.org/en/what-we-do/sector-expertise/financial-institutions/financial-inclusion/insurance)

**Environmental credits**

Specialist environmental review concerns how an improvement is measured and checked, the starting position, how long the benefit lasts, farmers’ share of the value and consistency with registry records. Microsoft’s soil-carbon account highlights measurement limits and the risk of stored carbon being released. Toucan explains links to credits locked or retired in registries. Token transfers do not replace environmental verification or registry checks. [\[S43\]](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/microsoft-carbon-removal-lessons-from-an-early-corporate-purchase-january-2021.pdf) [\[S45\]](https://docs.toucan.earth/toucan/carbon-bridge)

## Appendix C Measures that help assess progress

These definitions help readers interpret reported figures; they do not require DReps to reproduce the underlying calculations. Useful reporting states what is counted, the group and period covered, the source and the starting position where known. Observed results, estimates and forecasts have different meanings. A missing measure can remain a limitation of the evidence.

| **Measure**                 | **Definition and evidence needed**                                                                                                                              | **What it does not establish**                                                 |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Registered farms or farmers | Count unique records. Distinguish people, plots and businesses. State the date and how duplicates are removed.                                                  | Active customers, unique wallets or demonstrated access to financial services. |
| Active service users        | Count users completing a defined, useful action within a stated period. Report how many return where relevant.                                                  | Registrations alone, or every address signing a transaction.                   |
| Blockchain transactions     | Provide a repeatable query, addresses or asset policies included, dates and whether this is the live network or a test network. Distinguish L1 and L2.          | One transaction for every bottle, farmer, batch or event in an application.    |
| TVL and asset value         | Name the assets locked, where they are held, ownership or claims, valuation date and how double counting is avoided.                                            | Token market value, total commodity value or all trade over time.              |
| Business results            | For example, time until funds can be used, record-matching errors, returning buyers or net service cost. Compare with the starting position.                    | Technical processing speed or a forecast.                                      |
| Farmer results              | For example, actual net income or access to a service that accepts the farmer’s records. State the sample, period and other factors that could explain changes. | A project’s ambition or a token’s value.                                       |
| Benefit to Cardano          | Report reusable work, verified connections between services, activity, fees and actual treasury donations separately.                                           | One return figure that combines money with benefits that have no stated price. |

### Making fair comparisons and explaining results

Fair comparisons use equivalent periods, commodities and tasks. Relevant costs can include joining and running a service, currency conversion and field checks. A comparison with an earlier process may indicate improvement without proving that blockchain alone caused it. Independent analysis can help interpret these claims; DReps do not need to construct the comparison themselves.

The 2030 Strategy sets targets for the network as a whole and measures monthly active users through wallet activity. Using an agricultural service is a different measure. Explain how a proposal’s measures relate to the strategic goal and where the comparison has limits. [\[S01\]](https://product.cardano.intersectmbo.org/vision/strategy-2030/) [\[S48\]](https://product.cardano.intersectmbo.org/vision/vision-2030/)

## Appendix D Proposal review worksheet

Optional notes for a proposal review. Use the same six questions as section 5 and write only what helps explain your judgment. “Not clear from the proposal” is a valid note. You do not need to complete every line, investigate every gap or assign a score.

Proposal title and link:

Reviewer and date:

Service and project stage:

Requested amount and delivery period:

### 1 Need

What problem would the project solve, and for whom?

Brief note:

### 2 Role of Cardano

Why is Cardano useful for this service?

Brief note:

### 3 Evidence of delivery

What supports the team’s ability to deliver this stage?

Brief note:

### 4 Funding request

Is it clear what the requested funding will deliver?

Brief note:

### 5 Main risks

Does the proposal explain the main risks to its promised benefit?

Brief note:

### 6 Progress

How will the team show meaningful progress?

Brief note:

### Reasons for the assessment

Main reason for my assessment and any uncertainty that matters:

## Appendix E Plain language glossary

| **Term**               | **Meaning in this paper**                                                                                                                                                                                               |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Blockchain and ledger  | A shared transaction record maintained under network rules. It does not observe physical events itself.                                                                                                                 |
| On chain and off chain | Recorded or carried out on the blockchain, or stored or performed elsewhere, including in the physical world.                                                                                                           |
| Native token and NFT   | A native token is a digital asset handled by the ledger. An NFT is a non-fungible token used as a distinct asset or identifier. Neither term establishes legal rights.                                                  |
| Metadata and datum     | Metadata describes an asset or transaction. A datum is data attached to, or referenced by, a Cardano transaction output and usable by a script.                                                                         |
| Smart contract         | Code that enforces specified conditions in the system where it runs. Its results still depend on its design and input data.                                                                                             |
| Oracle                 | A way to supply outside information to a blockchain application. The source and checks on that information still matter.                                                                                                |
| DID and credential     | A decentralized identifier has defined ways to control it. A credential is a statement issued about someone or something. Trust depends on the issuer and supporting evidence.                                          |
| Tokenization and RWA   | Tokenization represents an asset or claim with a digital token. RWA means real-world asset. Check the backing and enforceable rights separately.                                                                        |
| Interoperability       | The ability of systems and organizations to exchange information and use it with compatible meanings and rules.                                                                                                         |
| L1 and L2              | Layer 1 is the base blockchain. Layer 2 moves some processing to another system that relies on the base chain in defined ways.                                                                                          |
| TVL                    | Total value locked, calculated using a stated method. It differs from token prices, trading volume and the total value of represented commodities.                                                                      |
| Basis risk             | In index insurance, the risk that the trigger measure differs from the insured person’s actual loss. [\[S27\]](https://www.ifc.org/en/what-we-do/sector-expertise/financial-institutions/financial-inclusion/insurance) |
| MRV                    | Monitoring, reporting and verification of an environmental claim. The measurement method and checks are separate from recording a token.                                                                                |
| Net Change Limit       | The maximum allowed treasury withdrawal amount or percentage for a period. Use the applicable constitutional rules and governance action.                                                                               |

## Appendix F Sources

Standards and official documents support the points within their stated scope. Project and partner claims remain attributed to their sources. For pages without a publication date, the access period is recorded instead.

* **\[S01]** Intersect Product Committee. [Cardano 2030 Strategy](https://product.cardano.intersectmbo.org/vision/strategy-2030/)\
  Network targets and definitions of the measures; the page displays a Draft label.
* **\[S02]** Intersect. [Cardano 2030 - An info action to validate shared direction](https://intersectmbo.org/news/cardano-2030-an-info-action-to-validate-shared-direction)\
  Explains that the framework is advisory and DReps decide how to use it.
* **\[S03]** Cardano. [Current enacted Cardano Constitution](https://cardano.org/constitution/)\
  Article II sections 6 and 7, and Article III section 1 of the text consulted. Use the Constitution in force for the action being reviewed.
* **\[S04]** Cardano. [The Cardano treasury](https://cardano.org/governance/treasury/)\
  Explains withdrawal approval, sources of treasury funds and donations.
* **\[S05]** European Commission. [Regulation on Deforestation-free Products](https://environment.ec.europa.eu/topics/forests/deforestation/regulation-deforestation-free-products_en)\
  Application dates and exceptions checked on 2 November 2026. Recheck before publication or proposal review.
* **\[S06]** EUR-Lex. [Summary of Regulation (EU) 2023/1115](https://eur-lex.europa.eu/legal-content/en/LSU/?uri=CELEX%3A32023R1115)\
  Official summary incorporating amendments; updated 17 February 2026. Full product classification requires the applicable legal text.
* **\[S07]** European Commission. [The Information System of the EU Deforestation Regulation](https://green-forum.ec.europa.eu/nature-and-biodiversity/deforestation-regulation-implementation/information-system-deforestation-regulation_en)\
  Submissions through TRACES, geographic data and connections through an API.
* **\[S08]** European Commission. [EUDR Information System Operator API FAQ](https://eudr.webcloud.ec.europa.eu/tracesnt/help/eudr-documentation/operator/faq.html)\
  Official guidance on geographic data and simplified declarations; text retrieved through the search index.
* **\[S09]** Cardano Improvement Proposals. [CIP-68 Datum Metadata Standard](https://cips.cardano.org/cip/CIP-0068)\
  Explains reference tokens and the conditions under which their linked information can change.
* **\[S10]** Cardano Improvement Proposals. [CIP-25 Media Token Metadata Standard](https://cips.cardano.org/cip/CIP-0025)\
  Explains how information links to tokens and can be updated; the specification was marked active.
* **\[S11]** Cardano Developer Portal. [What Are Native Tokens](https://developers.cardano.org/docs/developers/curriculum/native-tokens/overview/)\
  Explains native transfers and the difference between controls on issuing tokens and transferring them.
* **\[S12]** W3C. [Decentralized Identifiers v1.0](https://www.w3.org/TR/2022/REC-did-core-20220719/)\
  19 July 2022 recommendation; architecture and section 10 privacy considerations.
* **\[S13]** Hydra Head protocol documentation. [Frequently asked questions](https://hydra.family/head-protocol/docs/faqs)\
  Explains assumptions about participants, cooperation, data availability and operation.
* **\[S14]** Cardano Developer Portal. [Transaction Fees](https://developers.cardano.org/docs/learn/core-concepts/fees/)\
  Explains costs for size, script execution and reference scripts; parameters can change.
* **\[S15]** UNIDROIT. [Principles on Digital Assets and Private Law](https://www.unidroit.org/wp-content/uploads/2024/01/Principles-on-Digital-Assets-and-Private-Law-linked-1.pdf)\
  2023 principles. Principle 4 addresses links between digital and other assets. It does not decide ownership under a particular country’s law.
* **\[S16]** GS1. [EPCIS Standard Release 2.0](https://ref.gs1.org/standards/epcis/)\
  Ratified June 2022; a standard for sharing supply-chain event information between organizations.
* **\[S17]** FAO and ITU. [E-Agriculture in Action: Blockchain for Agriculture](https://www.itu.int/hub/publication/d-str-e_agricult-03-2018/)\
  Publisher overview of the report; used to explain the topic, not to establish deployment statistics.
* **\[S18]** Ninsiima and colleagues. [Determinants of smallholder barley farmers’ intentions to adopt blockchain technology](https://www.frontiersin.org/journals/sustainable-food-systems/articles/10.3389/fsufs.2025.1552637/full)\
  19 March 2025; original research with 245 respondents. Sections 3 to 5 and limitations.
* **\[S19]** Powell and colleagues. [Garbage in garbage out: The precarious link between IoT and blockchain in food supply chains](https://www.sciencedirect.com/science/article/pii/S2452414X21000595)\
  2022 article based on a beef supply-chain project. The indexed abstract and introduction were inspected; full-text access was restricted.
* **\[S20]** Cardano Foundation. [Traceability from grape to glass](https://www.cardanofoundation.org/case-studies/bolnisi)\
  Partner case study describing winery deployment; not an independent assessment of results.
* **\[S21]** Cardano Foundation. [Quarterly Q3 2025](https://www.cardano.foundation/blog/quarterly-q3-2025)\
  17 October 2025; reports the fWHEAT launch and Agrow Labs’ role in maintaining a repository.
* **\[S22]** 5am.earth. [Cardano proposal executive summary](https://5am.earth/cardano-proposal)\
  The proposer reports 10,500 registered farmers and sets expansion targets.
* **\[S23]** Cardano Foundation. [Verifiable farm data for inclusive agricultural markets](https://cardanofoundation.org/case-studies/syngenta-india)\
  Partner case study reports more than 100,000 registered farms. Planned benefits should be distinguished from demonstrated results.
* **\[S24]** Santander. [Santander and Agrotoken join forces to offer loans secured by cryptoassets](https://www.santander.com/en/press-room/press-releases/2022/03/santander-and-agrotoken-join-forces-to-offer-loans-secured-by-cryptoassets)\
  7 March 2022; Santander’s account of a pilot using grain-linked tokens as collateral.
* **\[S25]** Mercy Corps Ventures. [Pilot Insights Driving Climate Resilience for Smallholder Farmers in Kenya Through Smart Contract Weather Index Insurance](https://medium.com/mercy-corps-social-venture-fund/pilot-insights-driving-climate-resilience-for-smallholder-farmers-in-kenya-through-smart-1084d9e24cb5)\
  29 June 2022; a delivery partner’s account of the 2021 and 2021/22 insurance pilot phases.
* **\[S26]** FAO. [The State of Food and Agriculture 2022](https://www.fao.org/family-farming/detail/en/c/1613700/)\
  2022; publisher summary of 27 case studies on agricultural automation and barriers to adoption.
* **\[S27]** IFC. [Insurance and index insurance FAQ](https://www.ifc.org/en/what-we-do/sector-expertise/financial-institutions/financial-inclusion/insurance)\
  Explains index insurance and the risk that its trigger differs from a farmer’s actual loss.
* **\[S28]** zenGate. [Palmyra Platform](https://www.zengate.global/products/palmyra-platform)\
  Provider description of markets, traceability, trading and escrow features.
* **\[S29]** Cardano Foundation. [Bolstering supply chain sustainability](https://cardanofoundation.org/case-studies/palmyra)\
  Partner case study reports farmers joining a Zambian honey supply chain.
* **\[S30]** Project Catalyst. [EcoMandala v2 - On-chain Environmental Intelligence](https://projectcatalyst.io/funds/14/cardano-use-cases-concepts/ecomandala-v2-on-chain-environmental-intelligence)\
  Fund 14 proposal marked Not approved. Claims and targets are those of the proposal.
* **\[S31]** Project Catalyst. [DigiFarm Credit and Climate Passport](https://projectcatalyst.io/funds/14/cardano-use-cases-concepts/digifarm-credit-and-climate-passport)\
  Fund 14 proposal marked Not approved. The 100-farmer target describes proposed activity.
* **\[S32]** DigiFarm. [The Earth Intelligence Engine](https://digifarm.io/)\
  Provider description of field-boundary mapping and agricultural analysis services.
* **\[S33]** AgriDex. [A digital marketplace built by farmers for farmers](https://agridex.com/)\
  Provider description of agricultural trade and settlement services.
* **\[S34]** AgriDex. [Risk notice](https://agridex.com/risk-notice)\
  Provider explains dependencies on settlement, stablecoins and outside parties.
* **\[S35]** IBM. [Cloud service program withdrawal notice](https://www.ibm.com/support/pages/cloud-service-program-withdrawal-ibm-supply-chain-intelligence-suite-and-ibm-blockchain-transparent-supply-and-select-parts-withdrawal-ibm-sterling-order-management)\
  14 January 2025; notice refers to IBM Food Trust. The linked detailed announcement could not be accessed.
* **\[S36]** Agridence. [Acquisition of farmer connect](https://agridence.com/press-releases/acquisition-farmerconnect)\
  The release text is dated 19 August 2025 and the page header 6 November 2025. This is the buyer’s account of the acquisition.
* **\[S37]** OriginTrail. [OriginTrail yearly report 2022](https://origintrail.io/blog/origintrail-yearly-report-2022-towards-ai-grade-knowledge-assets)\
  Project report on food supply chains, Church of Oak and using GS1 standards to exchange data.
* **\[S38]** TE-FOOD. [Blockchain](https://te-food.com/solution/blockchain/)\
  Provider describes public reading, with permission needed to write and validate records on TrustChain.
* **\[S39]** GrainChain. [GrainChain platform](https://www.grainchain.com/)\
  Provider describes software combining agricultural operations, blockchain and connected devices (IoT).
* **\[S40]** AgriLedger. [Case studies](https://agriledger.com/case-studies/)\
  Provider account of fruit supply chains in Haiti. Indexed text was inspected; direct retrieval timed out.
* **\[S41]** AgriDigital. [Agri commodity supply chain platform](https://www.agridigital.io/)\
  Product description. The changing numerical counters on the homepage were not used.
* **\[S42]** AgriDigital. [Certified fraudulent](https://medium.com/www-blog-agridigital-io/certified-fraudulent-4c8551a51fab)\
  Provider account referring to its 2017 organic oats pilot with CBH.
* **\[S43]** Microsoft. [Carbon removal lessons from an early corporate purchase](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/microsoft-carbon-removal-lessons-from-an-early-corporate-purchase-january-2021.pdf)\
  January 2021; a buyer’s account of Regen Network soil-carbon projects and limits to measurement.
* **\[S44]** Toucan. [FAQ for transition to Open Source](https://docs.toucan.earth/resources/frequently-asked-questions/faq-for-transition-to-open-source)\
  Explains the May 2025 open-source transition, changes in control of products and restrictions on new Verra tokenization.
* **\[S45]** Toucan. [Bridging](https://docs.toucan.earth/toucan/carbon-bridge)\
  Protocol documentation on locking credits in a registry, removing their token representation and retiring credits.
* **\[S46]** Klima Protocol. [Open infrastructure for carbon markets](https://www.klimaprotocol.com/)\
  Provider description of infrastructure on Base for permanently retiring carbon credits.
* **\[S47]** Dimitra. [Real World Assets](https://dimitra.io/oma-rwa/)\
  Project account of the OMA avocado initiative. Planting and return targets are not verified results.
* **\[S48]** Intersect Product Committee. [Cardano 2030 Vision](https://product.cardano.intersectmbo.org/vision/vision-2030/)\
  Strategic mission and vision; the source page displays Draft in its navigation.
* **\[S49]** AgriDex via Chainwire. [RWA marketplace AgriDex launches AGRI token](https://chainwire.org/2024/12/04/rwa-marketplace-agridex-launches-agri-token-to-decentralise-and-transform-the-agricultural-industry/)\
  4 December 2024; the project’s press release identifies Solana. It is not an independent performance assessment.
* **\[S50]** 5am.earth Foundation. [Full treasury proposal and governance action](https://adastat.net/governances/aaa6d9ccb72639c77db46b73bec2eaff9e5fcdfa04909cf1a0f7855a4d31485a00)\
  Submitted May 2026.
