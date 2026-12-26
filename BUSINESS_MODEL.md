# Business Model: FUTMinna Campus Transit OSS

A campus shuttle tracking API and mobile client for Nigerian universities. Students could see where shuttles are, and transport staff could manage routes.

## 1. The Two Business Models
**Open-Core:** the basic software is open source and free, while some advanced features, such as analytics and fleet management, are paid. Free users help spread and test the software, and universities that need more pay for the extras.

**Managed SaaS:** the software is open source, and we host and maintain it as a service. Universities pay for hosting, maintenance, technical support or customization. They are paying for our work and reliability, not for access to the code.

## 2. Advantages and Disadvantages
**Open-Core advantages**
- A university can start for free, which lowers the risk of trying it.
- Paid features give a clear source of income.

**Open-Core disadvantages**
- Contributors may distrust a project that locks useful features or rejects free versions of them.
- Free and paid parts must both be maintained.
- Self-hosting universities need staff to run servers and fix faults.

**Managed SaaS advantages**
- All features remain open, so contributors and users are treated equally.
- Universities avoid managing servers, updates and backups.
- Subscriptions provide regular income for maintenance.

**Managed SaaS disadvantages**
- Hosting and support must be paid for even when few universities have subscribed.
- Outages or data problems are our responsibility.
- Another company could host the same open code and compete with us.

## 3. Suitability for Nigerian Universities
- **Budgets:** Open-Core is cheaper at the start. SaaS is suitable only if the fee is lower or easier to manage than running the system internally.
- **Technical staff:** SaaS is better where a university has no one dedicated to maintaining the system.
- **Internet and power:** online hosting protects the server from campus power cuts, but users and shuttles still need connectivity. The app should show the last known location and the time it was updated.
- **Procurement:** yearly or semester billing can fit planned university budgets better than monthly payment.

## 4. Recommendation
We recommend **Managed SaaS**. A tracking system is only useful if it stays running and accurate. Managed SaaS gives one team clear responsibility for this, while keeping every feature open. We accept the higher responsibility and hosting cost, and will reduce the risk by starting with one pilot at FUTMinna. Universities with capable IT teams may still self-host for free.

## 5. Revenue and Sustainability
**Revenue sources**
- Subscriptions for hosting, maintenance and support.
- One-time setup and customization fees.
- Staff training.

**Pricing:** a low basic plan based on the number of shuttles, so smaller universities pay less.

**Sustainability:** total income must cover hosting, maintenance, security updates and support. During the pilot we will record these costs before fixing prices. If income is too low, we will reduce costs, seek grants or sponsorship, or review the model. Community contributions can improve the software, but they do not replace paid operations.

## 6. IP Protection and Community Trust
**IP protection**
- AGPL-3.0 keeps modifications open: if someone modifies the software and users interact with it over a network, those users must be offered the modified version's source code. It does not stop others from selling a service based on it.
- Trademark registration can protect the project name and logo, so competitors cannot present their service as ours.

**Community trust**
- Free features stay free, so contributors know their work will remain available.
- Major decisions are discussed publicly.
- Universities can export their data or self-host, so they are not locked in.
- Location data is handled in line with the Nigeria Data Protection Act 2023: collect only what is needed and restrict who can see it.
