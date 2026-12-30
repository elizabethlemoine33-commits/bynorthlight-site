---
layout: post
title: "Implementing AI Without Breaking Canadian Privacy Law"
description: "What Canadian businesses need to know about PIPEDA, Quebec's Law 25, and data residency before deploying AI — with a practical compliance checklist."
og_title: "Implementing AI Without Breaking Canadian Privacy Law: A PIPEDA Guide for Business Owners"
og_description: "What Canadian businesses need to know about PIPEDA, Quebec's Law 25, and data residency before deploying AI — with a practical compliance checklist."
date: 2026-07-11
date_modified: "2026-12-30"
published_time: "2026-07-11T00:00:00.000Z"
permalink: /blog/pipeda-privacy-first-ai-canada
source_label: "Blog · Guide"
source_class: source-guide
read_time: 10
tags:
  - PIPEDA
  - Canadian privacy law
  - AI compliance Canada
  - Quebec Law 25
  - data privacy AI
  - AI governance
  - Canadian AI regulation
  - privacy-first AI
related_reading:
  - title: "Shadow AI Is the New Shadow IT: What Leaders Need to Know"
    url: /blog/shadow-ai-is-the-new-shadow-it
  - title: "Your Agents Need a Chain of Command"
    url: /blog/your-agents-need-a-chain-of-command
  - title: "How We Built Northlight Vault: Privacy-First Thinking"
    url: /blog/how-we-built-northlight-vault-privacy-first
faq:
  - q: "Does PIPEDA apply to AI systems in Canada?"
    a: "Yes. PIPEDA applies to any AI system that collects, uses, or discloses personal information in the course of commercial activity. If your AI system processes names, contact details, behavioural data, purchase history, employee records, or any other information about an identifiable individual, PIPEDA applies. The law does not distinguish between AI-powered and traditional data processing."
  - q: "What is the difference between PIPEDA and Quebec's Law 25?"
    a: "PIPEDA is the federal Canadian privacy law governing private-sector organisations. Quebec's Law 25 applies specifically to organisations doing business in Quebec and is significantly stricter: it requires a Privacy Impact Assessment for projects to acquire, develop or redesign an information system that involves personal information, requires people to switch on any tool that profiles or tracks them, gives people a right to data portability, requires you to tell the Commission d'accès à l'information (CAI) about any privacy incident that carries a risk of serious harm, and requires you to tell people when a decision is made about them only by automated processing. Businesses operating in Quebec must comply with both."
  - q: "Where does data go when I use AI tools like ChatGPT, Microsoft Copilot, or Google Gemini in my Canadian business?"
    a: "It depends on the tool and subscription tier. Most AI tools route data through US servers by default. Under PIPEDA, transferring personal data outside Canada requires comparable protection and customer notification. Enterprise tiers of Microsoft Azure OpenAI Service, Google Cloud, and AWS offer Canadian data residency — specifically Canada Central (Toronto) or Canada East (Quebec City). Consumer tiers do not."
  - q: "What is a Privacy Impact Assessment (PIA) and do I need one for AI in Canada?"
    a: "A Privacy Impact Assessment (PIA) evaluates how a new system handles personal information — what it collects, why, how it's stored, who can access it, and what risks it creates. Quebec's Law 25 requires one for any project to acquire, develop or redesign an information system that involves personal information, which in practice covers most AI tools that handle personal data, and before personal information is disclosed outside Quebec. PIPEDA doesn't explicitly require one, but the Office of the Privacy Commissioner recommends it as best practice."
  - q: "What AI tools can Canadian businesses use safely for processing personal data?"
    a: "Tools with Canadian data residency options include Microsoft Azure OpenAI Service (Canada Central region), Google Cloud Vertex AI (Montreal region), and AWS Bedrock (Canada West). These enterprise services allow you to keep personal data within Canada's borders. Consumer AI tools (ChatGPT, Claude.ai, Gemini consumer) should not be used to process identifiable personal information about customers or employees without specific data processing agreements and explicit consent."
  - q: "What is Bill C-36 and does it affect how I use AI?"
    a: "Bill C-36 is a federal privacy bill, the Protecting Privacy and Consumer Data Act, introduced in the House of Commons on June 15, 2026. It does not regulate AI by name, but some of its rules would reach how businesses use AI, such as the right to ask for deletion and the rules on automated decision systems. It would replace the privacy part of PIPEDA. As of December 30, 2026 it is at second reading in the House of Commons, so it is not law. PIPEDA and Quebec's Law 25 remain the laws in force today. Canada does not have a federal AI law right now: the Artificial Intelligence and Data Act was part of Bill C-27, which did not pass before Parliament's session ended in January 2025."
---

<div class="at-a-glance">
<h2>At a glance</h2>
<ul>
<li><a href="https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/" target="_blank" rel="noopener">PIPEDA</a> applies to any AI system that processes personal information about identifiable individuals in the course of commercial activity</li>
<li>Quebec's <a href="https://www.cai.gouv.qc.ca/protection-renseignements-personnels/sujets-et-domaines-dinteret/principaux-changements-loi-25" target="_blank" rel="noopener">Law 25</a> is stricter than PIPEDA — a Privacy Impact Assessment is required for projects that acquire, develop or redesign information systems involving personal information</li>
<li>Most AI tools route data through US servers by default — this creates cross-border transfer obligations under PIPEDA</li>
<li>Consumer AI tools (ChatGPT, Gemini, Claude.ai) should not process identifiable customer or employee data without specific agreements</li>
<li>Enterprise tiers of major platforms offer Canadian data residency — this is the cleanest path to compliance</li>
<li>This post includes a PIPEDA AI compliance checklist you can use before your next AI rollout</li>
</ul>
</div>

Implementing AI in your Canadian business triggers [PIPEDA](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/){:target="_blank" rel="noopener"} obligations the moment the system processes any personal information — customer names, email addresses, employee records, purchase history, behavioural data. Before you deploy: identify the purpose, confirm you have meaningful consent for it, establish a data processing agreement with your AI vendor, and verify where the data is stored. If you operate in Quebec, add a Privacy Impact Assessment to that list. The checklist at the end of this post walks through each step.

This is not legal advice — for your specific situation you need a privacy lawyer. What follows is a practitioner's plain-language explanation of the landscape, written for Canadian business operators who need to understand the terrain before they start building on it.

<div class="callout-block">
<p><strong>The question before the compliance question:</strong> Before you think about PIPEDA or Law 25, ask something more fundamental: <em>Why are you collecting this information?</em> Not whether you can justify it — why do you actually collect it, what do you do with it, and do you genuinely need it? This isn't a legal question. It's a design question. PIPEDA tells you how you must handle data you've decided to collect. This question is about whether you should be collecting it at all. Most privacy problems — and most compliance headaches — are downstream of not asking this first. If you can't answer "why" clearly for every data category your AI system touches, stop there before you build anything else.</p>
</div>

## What is PIPEDA and does it apply to your AI use?

<div class="answer-block">
<p>PIPEDA — Canada's federal private-sector privacy law — applies to any AI system that processes personal information about identifiable individuals: names, emails, purchase history, employee records, location data, IP addresses. It doesn't distinguish between AI-powered and traditional data processing. The test is simple: does your AI system see, process, or store information about any identifiable person? If yes, PIPEDA applies.</p>
</div>

The [Personal Information Protection and Electronic Documents Act (PIPEDA)](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/){:target="_blank" rel="noopener"} is Canada's federal private-sector privacy law. It governs how organizations collect, use, and disclose personal information in the course of commercial activity.

**Personal information under PIPEDA** is any information about an identifiable individual. That includes names, email addresses, phone numbers, purchase history, behavioural data, location data, employee performance records, financial information, health information, and IP addresses. It is a deliberately broad definition.

If your AI system touches any of that — and most AI systems do — PIPEDA applies. The law does not distinguish between AI-powered and traditional data processing. The question is not whether you're using AI. The question is what data you're putting through it and whether your handling of that data meets PIPEDA's requirements.

<div class="callout-block">
<p><strong>The PIPEDA test:</strong> Ask yourself — does the AI system see, process, or store information about any identifiable person? If yes, PIPEDA applies. Work backward from that answer.</p>
</div>

## What does PIPEDA actually require when you use AI?

<div class="answer-block">
<p>PIPEDA requires: accountability for personal data even after handing it to an AI vendor (you can't contract out of PIPEDA by pointing at a vendor's terms); disclosed purposes at or before collection; meaningful consent (not buried in paragraph 14 of a 3,000-word policy); collection limited to what you need for the stated purpose; appropriate security safeguards including vendor certifications; and individual access rights including AI-generated data about them.</p>
</div>

PIPEDA is built around ten principles. The ones most directly implicated by AI implementation are:

### Accountability

Your organization is responsible for personal information under your control — including data you've handed to a third-party AI vendor. If you use a US-based AI platform to process Canadian customer data, you remain accountable for how that platform handles the data. You cannot contract your way out of PIPEDA accountability by pointing to a vendor's terms of service.

### Identifying purposes

You must identify the purpose for which you're collecting and using personal information at or before the time of collection. "We use AI to analyze customer interactions" is a purpose. If you later want to use that same data to train a custom AI model, that's a new purpose — and you likely need fresh consent.

### Consent

You need meaningful consent to collect, use, or disclose personal information. For most AI use cases involving customer data, that means your privacy policy must describe the AI processing, and the description must be clear enough that a reasonable person would understand what they're consenting to. Burying "we use third-party AI tools to process your data" in paragraph 14 of a 3,000-word privacy policy is not meaningful consent.

### Limiting collection and use

You should collect only what you need, and use it only for the purpose you identified. Running customer support emails through an AI summarizer to improve response times is a reasonable, proportionate use. Running those same emails through an AI model to build customer profiles for advertising targeting is a different purpose — and probably requires explicit opt-in consent.

### Safeguards

You must protect personal information with appropriate security measures. This includes understanding how your AI vendor secures the data you send them. A vendor with no data processing agreement, no SOC 2 report, and servers in a jurisdiction with weak privacy protections is a safeguards problem under PIPEDA.

### Individual access

Individuals have the right to access their personal information and correct inaccuracies. If your AI system generates outputs or decisions based on personal information — a credit score, a risk rating, a customer segment — individuals may request access to that information and challenge its accuracy.

## What is Quebec's Law 25 and how is it different from PIPEDA?

<div class="answer-block">
<p>Quebec's Law 25 applies to any organisation doing business in Quebec — including those based outside Quebec with Quebec customers or employees. It is stricter than PIPEDA in several ways: a Privacy Impact Assessment is required for projects that acquire, develop or redesign information systems involving personal information (which covers most AI rollouts); tools that can profile or track people must be switched on by the person, not on by default; data portability rights apply; and you must tell Quebec's Commission d'accès à l'information (CAI) about any privacy incident that carries a risk of serious harm. Businesses with Quebec operations must comply with both laws.</p>
</div>

Quebec's [Act respecting the protection of personal information in the private sector](https://www.cai.gouv.qc.ca/protection-renseignements-personnels/sujets-et-domaines-dinteret/principaux-changements-loi-25){:target="_blank" rel="noopener"} (commonly called Law 25 or Bill 64) applies to organizations doing business in Quebec — including businesses based outside Quebec that have Quebec customers or employees. It is stricter than PIPEDA in several important ways.

<table class="law-table" aria-label="PIPEDA vs Quebec Law 25 comparison">
  <thead>
    <tr>
      <th style="width:30%">Requirement</th>
      <th style="width:35%">PIPEDA</th>
      <th>Quebec Law 25</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Privacy Impact Assessment</td>
      <td>Recommended best practice</td>
      <td>Required for projects to acquire, develop or redesign an information system that involves personal information, and before disclosing personal information outside Quebec</td>
    </tr>
    <tr>
      <td>Automated decision-making</td>
      <td>Right to challenge decisions made solely by automated means</td>
      <td>You must tell the person when a decision is based only on automated processing, and give them a chance to present their observations to someone who can review it</td>
    </tr>
    <tr>
      <td>Data portability</td>
      <td>Not explicitly required</td>
      <td>Individuals have the right to receive their data in a structured, commonly used format</td>
    </tr>
    <tr>
      <td>Breach notification</td>
      <td>Notify the OPC "as soon as feasible"</td>
      <td>Notify the CAI and the people affected of any incident that carries a risk of serious harm, and keep a register of incidents</td>
    </tr>
    <tr>
      <td>Profiling and targeting</td>
      <td>Consent required; opt-out acceptable in some cases</td>
      <td>Tools that can identify, locate or profile people must be switched on by the person, not on by default</td>
    </tr>
    <tr>
      <td>Privacy officer</td>
      <td>Designate someone responsible</td>
      <td>Publish the name and contact information of your privacy officer publicly</td>
    </tr>
  </tbody>
</table>

If you operate in Quebec — including if you have Quebec-based customers, employees, or collect data from Quebec residents — Law 25 applies to your AI implementation. If your AI project involves a new or redesigned information system that handles personal information, a Privacy Impact Assessment is required.

## Where does your data actually go when you use AI tools?

<div class="answer-block">
<p>By default, most AI tools route data through US servers. Under PIPEDA, you must inform individuals their data may go to a foreign jurisdiction, ensure comparable protection, and remain accountable after transfer. Most consumer AI tool terms of service don't include the data processing agreements PIPEDA requires. Enterprise tiers of Azure Canada Central, Google Cloud Vertex AI (Montréal), and AWS Bedrock (Canada West) offer Canadian data residency.</p>
</div>

This is the question most Canadian businesses haven't asked, and the answer often surprises them. By default, most consumer and small-business AI tools route data through US-based servers. That creates a cross-border data transfer under PIPEDA.

PIPEDA does not prohibit cross-border data transfers, but it requires:

- That you inform individuals their data may be transferred to a foreign jurisdiction
- That the data receive comparable protection in that jurisdiction
- That you remain accountable for the data even after transfer

The practical consequence: your privacy policy must disclose that customer data is processed by AI tools in the US (or wherever), and your vendor contracts must include appropriate data processing terms. Most consumer AI tool terms of service do not include the data processing agreements that PIPEDA accountability requires.

### Tools with Canadian data residency options

If you need to keep personal data within Canada, these enterprise-tier options offer Canadian data residency:

- **Microsoft Azure OpenAI Service** — deployable in Canada Central (Toronto) region. Requires an Azure enterprise account.
- **Google Cloud Vertex AI** — deployable in the Montréal (northamerica-northeast1) region.
- **AWS Bedrock** — deployable in Canada West (Calgary) region. Amazon Q and other AWS AI services also support Canadian regions.
- **Anthropic Claude via AWS / Azure** — available through the above enterprise platforms with their regional controls.

<div class="callout-block">
<p><strong>The consumer vs. enterprise distinction:</strong> Consumer tiers of ChatGPT, Claude.ai, Gemini, and Copilot are designed for individuals. They generally do not include data processing agreements, do not offer data residency controls, and may use your inputs to improve their models (depending on your settings). Enterprise tiers — with proper data processing agreements and Canadian residency options — are a different product with different compliance profiles.</p>
</div>

## What about automated decision-making under Canadian law?

<div class="answer-block">
<p>Under PIPEDA, individuals can challenge decisions made solely by automated means — even decisions made by a licensed AI model, not one you built. Under Quebec's Law 25, you must tell individuals when a decision about them is based only on automated processing, and give them the chance to present their observations to someone who can review that decision. Practically: high-stakes automated decisions (hiring, loan denials, account terminations) need a human review pathway, and you must be able to explain how the AI reached its conclusion.</p>
</div>

If your AI system makes or significantly influences decisions about individuals — routing a customer service ticket to "low priority," flagging a job application for rejection, setting a credit limit — Canadian privacy law has specific requirements.

Under [PIPEDA](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/){:target="_blank" rel="noopener"}, individuals have the right to challenge decisions made solely by automated means. That right exists even if the decision was made by an AI model you licensed, not one you built. You are responsible for the decisions your AI makes.

Under Quebec's Law 25, this goes further: you must tell individuals when a decision about them is based only on automated processing, and give them the chance to present their observations to a staff member who can review it. This applies to any AI system that makes decisions about employees, customers, or job applicants based on personal information.

Practically, this means:

- Fully automated high-stakes decisions (hiring rejections, loan denials, account terminations) need a human review pathway
- Individuals must be told a decision was made automatically if they ask
- You need to be able to explain, in general terms, how the AI reached its conclusion

## What is the PIPEDA AI compliance checklist before you deploy?

<div class="answer-block">
<p>Before deploying any AI that touches personal information: map what data the system uses and why, confirm consent exists for that stated purpose, confirm a Data Processing Agreement with every AI vendor, verify vendor security certifications, confirm data residency meets your obligations, establish a human review pathway for automated decisions, and update your privacy policy to describe AI processing specifically. Quebec operators: add a completed Privacy Impact Assessment.</p>
</div>

Run through this before putting any AI system into production that touches personal information.

### Data inventory and purpose

- For every data category: ask why you collect it, what you actually do with it, and whether you genuinely need it — before anything else
- Identify every category of personal information the AI system will access, process, or generate
- Document the specific purpose for which each data category is being used
- Confirm that purpose was disclosed to individuals at or before the time of collection
- Confirm you have meaningful consent for that purpose (not just buried terms)

### Vendor and data residency

- Identify which AI platform(s) will process the data and where their servers are located
- Confirm you have a Data Processing Agreement (DPA) with each AI vendor covering personal data
- If data will leave Canada, confirm your privacy policy discloses cross-border transfer
- If data residency is required, confirm you're on an enterprise tier with Canadian region support

### Safeguards

- Confirm the AI vendor has appropriate security certifications (SOC 2 Type II, ISO 27001, or equivalent)
- Confirm access to the AI system is appropriately restricted (not every employee should have access to tools processing sensitive data)
- Confirm you have a data breach response plan that includes AI vendor incidents

### Automated decisions

- Identify whether the AI system makes or significantly influences decisions about individuals
- If yes, confirm there is a human review pathway for affected individuals who request it
- Confirm you can explain, in general terms, how the AI makes those decisions
- If you're in Quebec or have Quebec customers: confirm a Privacy Impact Assessment has been completed

### Individual rights

- Confirm individuals can request access to their personal information including any AI-generated data about them
- Confirm you have a process for correcting inaccurate AI-generated information about individuals
- If Law 25 applies: confirm you can fulfill data portability requests

### Privacy policy and disclosures

- Update your privacy policy to describe AI processing specifically — what tools you use and for what purposes
- If data is transferred outside Canada, disclose the jurisdiction(s) and the type of protection in place
- If Law 25 applies: publish the name and contact information of your privacy officer

## What does privacy-first AI actually look like in a Canadian business?

<div class="answer-block">
<p>Privacy-first AI means being deliberate about what data goes where and why before anyone asks. PII is stripped before AI processing where possible. Enterprise tiers are used for anything involving personal data. The privacy policy describes AI tools and their purpose in plain language — updated before deployment, not after. And anyone in the organisation can answer 'where is our customer data stored?' within the hour. That specificity is also a competitive differentiator: most small businesses can't make that claim credibly yet.</p>
</div>

Privacy-first AI doesn't mean avoiding AI — it means being deliberate about which data goes where and why. The businesses getting this right tend to share a few habits:

**They started with "why."** Before building anything, they answered — specifically and honestly — why they needed each piece of data, what they'd do with it, and what they'd do without it. Some data categories didn't survive that question. That's the point.

**They separate what AI gets to see.** Customer PII (names, emails, addresses) is stripped or anonymized before it reaches AI processing where that's possible. The AI sees the pattern without seeing the person.

**They use enterprise tiers for anything sensitive.** Consumer ChatGPT for drafting marketing copy is one risk profile. Consumer ChatGPT processing your customer CRM data is a different one. The separation is deliberate and documented.

**They've updated their privacy policy before they deployed.** Not after someone asked. The policy describes the AI tools, their general purpose, and the data they access — in language a reasonable person can understand.

**They know where their data is.** If you ask them "where is our customer data stored when we use [AI tool]?" they can answer — or they know who to call to find out within the hour. This sounds basic. It's less common than it should be.

<div class="callout-block">
<p><strong>The competitive advantage angle:</strong> PIPEDA and Law 25 compliance is a genuine differentiator in markets where clients share sensitive information with their advisors, consultants, and service providers. The ability to say — accurately and specifically — "we handle your data this way, it stays in Canada, here's our DPA" is a trust signal that most small businesses can't match yet. It's worth building.</p>
</div>

## What happened to Canada's proposed AI Act (AIDA), and what is Bill C-36?

<div class="answer-block">
<p>Canada does not have a federal AI law right now. The <a href="https://ised-isde.canada.ca/site/innovation-better-canada/en/artificial-intelligence-and-data-act" target="_blank" rel="noopener">Artificial Intelligence and Data Act</a> (AIDA) was part of <a href="https://www.parl.ca/legisinfo/en/bill/44-1/c-27" target="_blank" rel="noopener">Bill C-27</a>, and that bill did not pass before the parliamentary session ended on January 6, 2025. <a href="https://www.parl.ca/legisinfo/en/bill/45-1/c-36" target="_blank" rel="noopener">Bill C-36</a>, introduced in June 2026, is a privacy bill that does not regulate AI by name, but some of its rules would reach how businesses use AI. It is still being debated. PIPEDA and Quebec's Law 25 are the laws with real obligations today.</p>
</div>

AIDA was Part 3 of [Bill C-27](https://www.parl.ca/legisinfo/en/bill/44-1/c-27){:target="_blank" rel="noopener"}. The Parliament of Canada's bill page shows C-27 stopped at committee stage in the House of Commons, and its session ended on January 6, 2025. The Government of Canada's page on AIDA is now [archived](https://ised-isde.canada.ca/site/innovation-better-canada/en/artificial-intelligence-and-data-act){:target="_blank" rel="noopener"}, so it is a record, not a current plan.

The bill that is moving now is [Bill C-36](https://www.parl.ca/legisinfo/en/bill/45-1/c-36){:target="_blank" rel="noopener"}, the Protecting Privacy and Consumer Data Act. It was introduced on June 15, 2026, and the Parliament of Canada page shows it at second reading in the House of Commons as of December 30, 2026, so it is not law. It is a privacy bill. [The bill text](https://www.parl.ca/DocumentViewer/en/45-1/bill/C-36/first-reading){:target="_blank" rel="noopener"} uses the words "artificial intelligence" only in the title of the minister who sponsors it, so it does not regulate AI by name. In the [second reading debate on November 30, 2026](https://www.ourcommons.ca/DocumentViewer/en/45-1/house/sitting-175/hansard){:target="_blank" rel="noopener"}, the minister, Evan Solomon, called the bill technology-neutral and principle-based, and described it as part of the first pillar, trust, of the government's AI for all strategy. That is his description, not the text of the law.

Several rules in the bill text would reach how a business uses AI:

- **Deletion.** Section 54 says an organization must dispose of personal information on a written request in certain cases, for example when the person has withdrawn consent or the information is no longer needed for the product or service. The minister linked this right to harmful deepfakes that use someone's likeness.
- **Appropriate purposes.** Section 12 says an organization may collect, use, or disclose personal information only for purposes a reasonable person would consider appropriate. The minister said this would stop surveillance pricing, meaning charging a person more because of what their personal information suggests, and would not affect loyalty programs. That is his reading of the rule.
- **Automated decision systems.** Section 63 says that if an organization used an automated decision system to make a decision about you that could have a legal or similarly significant effect, you can ask for an explanation, including the type and source of the personal information used and the main reasons for the decision. You can also make written representations to an employee who can review it. The minister gave a job, a mortgage, and an apartment as examples.
- **Enforcement.** Section 114 sets the maximum administrative penalty for one investigation at the greater of $10 million and 3% of the organization's gross global revenue. The bill also sets fines for certain offences, on indictment, of up to the greater of $25 million and 5%. Section 132 gives individuals a right to sue for damages in some circumstances. A commission would oversee the Act.

Not everyone thinks it goes far enough. Conservative MP Leslyn Lewis said in the same debate that clause 63 lets people ask questions and raise concerns, but is not a right to meaningful human review and correction. The text matches her description: it gives a right to explanation and a chance to put your case in writing to an employee who can review the decision, and it does not use the words human review. She also said the bill is silent on foreign laws such as the U.S. CLOUD Act, and that data residency is not the same as data sovereignty. Section 57 does require a privacy impact assessment before personal information is disclosed or transferred outside Canada, and I did not find a section on foreign-law access. A [Canadian law firm's explainer](https://www.blg.com/en/insights/2026/04/data-sovereignty-and-the-cloud-act-what-canadian-organizations-should-know){:target="_blank" rel="noopener"} makes a related point: storing data in Canada does not by itself prevent access under foreign laws, and who controls the data matters more than where it sits. These are her claims, not the government's position.

Bills can change or stall before they pass, so check the Parliament page before you plan around it.

For now: PIPEDA and Law 25 are the laws in force. Don't wait for new legislation to deal with privacy. The obligations under existing law are real today. For the written side of this, see my [AI policy template for Canadian small business](/blog/ai-policy-template-canadian-small-business), and for how unapproved tools slip in, [shadow AI and how to audit it](/blog/shadow-ai-is-the-new-shadow-it).
