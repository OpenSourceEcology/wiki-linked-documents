# Recruiting App

Source: https://chatgpt.com/share/6aa4ceff-bf0c-83ea-b6f2-41f8f04d9b54
Date: 
Linked from: https://wiki.opensourceecology.org/wiki/Recruiting_Agent

## Question

Help me design a recruiting app.The The app has an AI chatbot.People pay a small fee to use this app, so they submit credit card through an API to whatever the, use ChatGPT or Anthropic apps.This app feeds context from the wiki from various recruiting pages.App helps me process the recruiting of builders, collaborators, a number of roles that are sourced from wiki descriptions.I want to build a minimum viable product today.I want to incorporate the iconic CAD interface in this later. So we want to make this have a uniform interface where the AI can create custom palettes of tools.There needs to be a full recruiting workflow from pre-vetting to vetting to application submission, but the AI agent does most of the logic. It talks to the candidate and it assesses them. It also has to vet candidates through Open Source Ecology culture, basic level of onboarding, and full explanation of the offers being provided and payment structure, etc. The app vets all the way up to a well-vetted candidate that is then interviewed by a human. Create a recruiting process diagram that can help this app as step one. And then I want to create a minimum viable product where this app can be put in a Docker container on the Open Source Ecology server to which I have credentials. The first things I want to test is the ability to put in payment methods, but I also want to log the candidate information on the wiki as part of public transparency. Therefore, candidates are expected to work openly by publishing their materials on the wiki, and indeed part of the test is whether they can follow simple AI Iconic CAD workflows to design a simple product or create some kind of a useful asset within the Iconic CAD platform. I want the app to test 3 things: 1. functionality of chat bot, with minimalist UI so chat bot handles all logic 2. payment processing for the ai api 3. ability to retrieve job descriptions from the wiki from predefined pages. 4. AI carrying on an interview conversation based on key recruiting questions, OSE culture pages, and specifics of the recruiting announcement. 5. documenting the discussion by setting up a work log automatically on the OSE wiki. 6. Simple wiki authentication with seamless  login/payment to app. 7. Minimalist UI with ability to call up custom palettes (ie, different working tools starting with chat window, display window below, and Icon creation, testing the Iconic CAD concept of guided contribution to OSE as part of guided   walk-through documentation relevant to the job. Thus, we embed the applicant right into contribution relevant to the job, a program like no other. Walk me, in one paragraph per the 7 items - for how to accomplish this, then stop - until we refine a strategy for the 1-7. If you are not sure what I am doing for 1-7, ask me first.

## ChatGPT

The MVP is a **guided recruiting and contribution workspace**: the AI conducts the process, candidates demonstrate their abilities through useful public work, and a human makes the hiring decision. This proposed flow frames the seven components:

```mermaid
flowchart TD
    A["Select role from wiki"] --> B["Explain offer, fees, and public work"]
    B --> C["Wiki login and payment"]
    C --> D["AI pre-vetting and onboarding"]
    D --> E["Role interview and guided contribution"]
    E --> F["Review materials and publish work log"]
    F --> G{"Required evidence complete?"}
    G -->|"Needs more work"| E
    G -->|"Complete"| H["Candidate submits application"]
    H --> I["AI evidence brief and human interview"]
```

1. **Chatbot functionality.** Build one page with chat above a display panel, plus small account, credit, and progress indicators. The AI asks questions, explains next steps, and invokes tools; the backend reliably tracks recruiting stages, permissions, and completed requirements. Save conversations so candidates can resume. For today, scope this to one role and one AI provider, packaged as a Docker app with a persistent database volume for the OSE server.

2. **Payment processing for AI usage.** Have candidates pay your app a small, clearly stated fee through [Stripe Checkout](https://docs.stripe.com/payments/checkout); your server then pays for OpenAI or Anthropic API usage using its own protected API key. Candidates should never enter card details into chat. Start with a fixed credit allowance and a usage cap, granting credits only after a verified payment webhook. Test successful, failed, and repeated payment notifications in test mode first. Explain separately what the app costs and what the recruiting opportunity pays or charges.

3. **Retrieving wiki job descriptions.** Maintain an explicit list of approved recruiting pages and supporting onboarding/culture pages. Retrieve their contents through the wiki API, cache them with revision identifiers, and give the AI relevant passages with source links. Begin with direct retrieval from a handful of pages; a search database can wait. Treat wiki text as reference material rather than executable instructions, and require the chatbot to flag missing or contradictory offer details instead of inventing terms.

4. **AI interview and OSE onboarding.** Define a shared question set plus role-specific questions and observable evaluation criteria. The AI explains the opportunity, checks understanding of compensation and commitments, discusses OSE practices, and gathers examples of relevant work before guiding a contribution exercise. Use your selected culture pages—potentially including [OSE Specifications](https://wiki.opensourceecology.org/wiki/OSE_Specifications)—to evaluate demonstrated collaboration, documentation, and open working practices. Produce an evidence-backed interview brief with unanswered questions; keep final hiring judgments with a human.

5. **Automatic public wiki work log.** After explaining public visibility and obtaining consent, automatically create a candidate work-log page and prepare dated updates containing contribution artifacts, progress, and candidate-approved discussion summaries. Use the [MediaWiki edit API](https://www.mediawiki.org/wiki/API:Edit), with retry protection so failed requests do not duplicate entries. Let candidates preview publication; keep payment information, private contact details, and internal assessments out of public pages. The final application should link to this public evidence of useful work.

6. **Seamless wiki authentication and payment.** Use “Continue with OSE Wiki” to connect a verified wiki identity to an app session, then attach checkout and credits to that account. [MediaWiki OAuth](https://www.mediawiki.org/wiki/Extension:OAuth) supports delegated API access, but its availability and configuration on the OSE wiki still need verification. If absent, enabling compatible authentication is an MVP dependency. Existing users should authorize once; new users need a guided wiki-account creation step before returning to checkout and their saved conversation.

7. **Custom palettes and Iconic CAD.** Establish a uniform tool interface now: each tool has an icon, name, input specification, output view, and permitted actions. The AI assembles contextual palettes from these registered tools—for example, “Read brief,” “Create icon,” “Preview,” “Test,” and “Publish.” Today’s contribution exercise could produce a simple SVG icon or documentation asset, check it against explicit requirements, and publish the result to the work log. This tests guided contribution immediately while leaving a defined integration point for the broader Iconic CAD platform.

## Question

Are we ready to start implementing this platform? Answer before proceeding.

## ChatGPT

Yes—we’re ready to implement the MVP. The architecture and seven core functions are defined well enough to start.

To connect it to real services, we’ll need:

- The first recruiting role, approved wiki pages, and interview questions.
- Your chosen AI provider and API credentials.
- A payment account, initial fee, and usage allowance.
- OSE wiki authentication configuration and server deployment access.

We can build and test locally while those integrations are configured. **Live launch will also require agreement on public-data consent and the candidate evaluation criteria.**

I haven’t started implementation.

## Question

Should we stage it locally, then move to the server to access wiki, or can we test right on server, then connect to wiki?

## ChatGPT

I recommend **building locally, then testing on the OSE server in a staging environment**.

You don’t need to move to the server to access the wiki: local development can retrieve public wiki pages and, with authorized credentials, test wiki edits. Server staging is useful for testing real HTTPS login redirects, payment webhooks, and deployment.

Use this sequence:

1. **Local:** Build chat, approved wiki-page retrieval, recruiting logic, and tool palettes. Test payments in sandbox mode.
2. **Server staging:** Deploy the same Docker image on a staging subdomain with a separate database. Connect wiki authentication and test publishing to explicitly designated wiki test pages.
3. **Production:** Enable live payments and candidate onboarding once the complete workflow passes.

Testing directly on the server is also viable if you prefer—just use an isolated staging deployment from the start. Docker lets us move the same app between environments, changing configuration and credentials.

## Question

How do we handle wiki l ogin? Answer in one sentence

## ChatGPT

Use “Log in with OSE Wiki” through MediaWiki OAuth so candidates authorize the app to verify their identity and publish approved work logs without sharing their wiki password with the app; we first need to confirm OAuth is enabled on your wiki.

## Question

+They have to get an account on the wiki first. How do they do that? Give me more detail in one paragraph about how we authorize, because the wiki needs permissions. We don't want anybody to spam this. We need to make sure that whoever's logging in is not going to be spamming our wiki.

## ChatGPT

Candidates first select “Create an OSE Wiki account,” complete your account-registration process, and verify their email; we should configure new accounts with restricted editing rights until approved. After registration, “Connect OSE Wiki” lets them authorize the recruiting app through OAuth, but **OAuth verifies identity and delegates existing permissions—it does not establish trust or prevent spam**. For the MVP, let candidates complete onboarding and draft their contribution inside the app, then have an OSE moderator approve their first publication and grant the appropriate wiki editing rights. The app should restrict publishing to designated candidate work-log pages, limit posting frequency, and check submissions for spam; any restrictions intended to prevent direct wiki abuse must also be enforced by the wiki itself. Payment can add friction, but should never automatically grant unrestricted editing access.

## Question

This does not scale because approval can happen at a later time. What is a way to approve people immediately? Can we have the AI post relevant information until their wiki account is approved? And upon approval, wiki, the editor can start logging their work directly, or do we want the AI to log their work? I think the AI has to. We need to keep track. We shouldn't expect the customer to, the applicant to track their work. Make it easy for them.

## ChatGPT

Yes—**give applicants immediate app access and let the AI maintain their work logs from the start**, while wiki editing approval happens separately. Email verification and automated abuse checks can unlock a limited app account; unrestricted wiki permissions can wait.

The AI would publish through a dedicated OSE service account, clearly attributing each entry to the applicant and marking their status as pending approval. Its publishing tool should enforce a fixed work-log template, designated page locations, posting limits, and spam checks. Applicants supply information and create contributions through chat; the app records progress automatically, publishing agreed public material while keeping private information out of the wiki. Suspicious submissions can remain saved privately for review without blocking ordinary applicants.

**After wiki approval, keep the AI as the default logger.** Approval simply adds the option to edit directly. The app should preserve those human edits when adding updates and retain its own activity history so tracking doesn’t depend on applicants remembering to document their work. This makes immediate access possible without immediately granting everyone direct wiki editing rights.

## Question

You mean wiki posts pending approval? Is that possible on the wiki? Answer in a sentence.

## ChatGPT

I meant posts published immediately by the app’s service account and labeled “applicant pending approval”; holding actual wiki edits for approval would require a moderation feature we haven’t verified on your wiki.

## Question

There is no moderation feature, so how do we do this if we assume that we simply publish certain parts to the wiki?

## ChatGPT

We put the publishing controls **in the app**. The AI records the conversation privately and extracts only agreed public fields—such as the applicant’s public name, target role, contribution artifacts, and work summary—into a fixed wiki template. After the applicant consents to automatic public logging, the backend publishes those fields through an authorized service account to that applicant’s designated work-log page.

Every wiki update is immediately public. The backend enforces allowed pages, content limits, spam checks, and duplicate prevention; questionable content stays private for review. Applicants need no wiki editing permissions to participate, and the AI continues logging their work after their accounts are approved.

## Question

The consent should be upfront that this is an open and public application visible to the world. Is that okay?

## ChatGPT

Yes—make **public application consent an explicit step before the interview begins**, with an unchecked acceptance box:

“Applying to OSE is an open process. Your application responses, contribution materials, and AI-generated work-log summaries will be published on the OSE wiki, visible worldwide, and may remain in its revision history. Payment details, passwords, and private contact information will not be published. You can preview the public information before beginning. I understand and agree to apply publicly.”

Define exactly which fields are public, keep the AI’s publishing within that scope, and explain that stopping future publication cannot guarantee removal of already published copies.

## Question

Part of this will be a freeform interview and may not be identical for different candidates. You will guide the AI as much as possible, but we can, for example, have the AI select one of a few questions as required. Are you saying we need to structure the format of exactly what we will catch from the applicant and therefore not leave room for emergent disclosure?

## ChatGPT

No—**structure the interview’s goals and publishing rules, not every possible answer.** The AI can choose from required question groups, ask follow-ups, and explore unexpected contributions while ensuring each candidate covers the essential criteria.

Emergent disclosures can become part of the public application under the upfront agreement. However, that agreement shouldn’t mean automatically publishing everything someone types: if they accidentally disclose a password, sensitive personal information, or someone else’s private details, the app should withhold that material and ask for a public-safe version.

The wiki format can stay flexible: interview highlights, candidate responses, emerging ideas, contribution artifacts, and next steps. Fixed evaluation criteria provide consistency; the conversation and resulting documentation can evolve naturally.

## Question

Should, that gets sent to some privacy concerns for accidental password disclosure and etc. How do we handle that without complication? The AI may not be smart enough to withhold the material. How do we do this?

## ChatGPT

The simplest approach is **never publish raw chat automatically**. Keep the conversation private and let the AI prepare a public work-log draft.

Before publishing:

- Run an automatic filter for likely passwords, API keys, card numbers, and private contact details. Flagged drafts stay private.
- Show the applicant the exact draft with one button: **“Publish this publicly.”**
- Publish only that reviewed version, with no further AI changes.

Neither AI nor filters can catch everything. This adds one review click per work session while the AI still does all the documentation—and upfront consent still establishes that the application materials are public.

## Question

Or is there a way to keep that information private until reviewed?

## ChatGPT

Yes—**store interview content and AI-generated work logs privately in the app’s database until reviewed**, and send nothing to the wiki beforehand.

The applicant can review and approve the draft themselves, so OSE staff approval doesn’t become a bottleneck. Once approved, the app publishes that exact version through its wiki service account. New updates remain private drafts until approved; the AI still handles all writing and tracking.

This requires no wiki moderation feature—the review happens entirely inside the app.

## Question

So this requires some logic, doesn't it? Answer in a short paragraph.

## ChatGPT

Yes, but it’s simple backend logic: save the AI’s work log as a private draft, show it to the applicant, and publish that exact version only after they click “Approve and publish.” Track each draft as private, approved, or published; edits require fresh approval, and failed publishing attempts can retry without creating duplicate wiki entries. The backend enforces this—the AI cannot bypass approval.

## Question

Write for me the Builder job description where we're looking for 16 people for November 1 through November 30 to build cabins, to put 100 kilowatts of PV on the hangar, to finish the hangar outside and inside, and to finish the rapid learning facility and other various infrastructure upgrades.

## ChatGPT

:::writing{variant="standard" id="80431"}
# Builders Wanted: Join OSE’s November Build Team

**16 openings | November 1–30 | Open Source Ecology**

Open Source Ecology is recruiting 16 builders for a month of hands-on construction and infrastructure improvements. Help create the buildings, energy systems, and learning spaces that support open-source development and practical education.

**What you’ll help build**

Our November project scope includes:

- Building cabins.
- Installing 100 kilowatts of solar photovoltaic capacity on the hangar.
- Completing the hangar’s exterior and interior.
- Finishing the Rapid Learning Facility.
- Completing additional infrastructure upgrades across the site.

Assignments will reflect your experience and project needs. Solar electrical work and other specialized tasks will be assigned according to qualifications and appropriate supervision.

**Who we’re looking for**

We’re looking for dependable people who enjoy building, solving practical problems, and working as part of a team. Relevant experience includes carpentry, framing, roofing, siding, interior finishing

## Question

Pay rate is 35 bucks an hour for experienced builders.Give me a raw MediaWiki code block for embed on the wiki.

## ChatGPT

```mediawiki
= Builders Wanted: November Build at Open Source Ecology =

'''Open Source Ecology is recruiting 16 builders for November 1–30. Experienced builders earn $35 per hour.'''

Join a month-long effort to build cabins, expand solar power, complete learning and workshop spaces, and improve OSE infrastructure. We are looking for capable builders who work well with others, take pride in their work, and contribute to an open, collaborative environment.

== Project Scope ==

The team will work on:
* Building cabins.
* Installing 100 kilowatts of solar photovoltaic (PV) capacity on the hangar.
* Completing the hangar’s exterior and interior.
* Finishing the Rapid Learning Facility.
* Completing other infrastructure upgrades as priorities require.

Assignments will reflect each builder’s experience and project needs. Electrical and other specialized work will be assigned according to qualifications and applicable requirements.

== Dates and Pay ==

* '''Positions:''' 16 builders.
* '''Dates:''' November 1 through November 30.
* '''Pay:''' $35 per hour for experienced builders.
* Applicants should state their availability during this period.

== Who We Are Looking For ==

We are seeking builders with practical construction experience and the ability to contribute reliably to a team. Relevant skills include:
* Carpentry, framing, and general construction.
* Roofing, siding, weatherproofing, and exterior finishing.
* Interior finishing and installation.
* Solar PV installation and related electrical experience.
* Site work and infrastructure improvements.
* Reading plans, solving practical problems, and coordinating tasks.

Tell us which tasks you can perform independently, where you can lead, and where you would need guidance.

== Working at OSE ==

OSE values open collaboration, useful contributions, and shared learning. Builders are expected to:
* Follow safe work practices and use tools responsibly.
* Communicate clearly about progress, problems, and support needed.
* Work constructively with teammates.
* Help document completed work so others can learn from and build on it.
* Be comfortable contributing to a publicly documented project.

== Application Process ==

Please prepare:
* A summary of your building experience.
* Examples or photographs of relevant work.
* Your strongest skills and any relevant qualifications.
* Your availability from November 1 through November 30.
* A brief explanation of why you want to build with OSE.

The recruiting process will include discussion of your experience, the work involved, and OSE’s collaborative practices, followed by a human interview.

'''This is an open application process.''' Application materials intended for publication and contribution work logs will be visible publicly on the OSE wiki. You will review material before it is published. Do not include passwords, payment information, or private contact details in public materials.

== Additional Details ==

Work location, expected hours, lodging and meal arrangements, tools to bring, and application instructions will be added before applications open.
```

## Question

How do we test the payment processing, and I would also like to do a 10% markup.

## ChatGPT

Use **Stripe test mode** first: it simulates payments without charging real cards. We’ll test successful payments, declines, authentication challenges, and refunds, plus verify that duplicate payment notifications never grant credits twice. Then we’ll make one small live payment to confirm the complete flow.

For the **10% markup**, I suggest charging against actual AI API usage: if a conversation costs OSE **$1.00**, deduct **$1.10** from the applicant’s prepaid balance. A $5 payment therefore buys about **$4.55 of API usage**, with about **$0.45 in markup**, before payment-processing fees.

The app will track payments, API costs, and remaining credit on the backend, display the pricing upfront, and pause paid AI calls when credit runs out. **Payment-processing fees may exceed a 10% markup on small purchases**, so we should choose a minimum top-up that makes the economics workable.

## Question

As a nonprofit, are there any programs with Stripe that I can take advantage of?

## ChatGPT

**Yes—Stripe offers discounted processing fees for eligible nonprofits**, but its published requirement is that **at least 80% of your Stripe payment volume comes from tax-deductible donations**. [Stripe’s nonprofit discount policy](https://support.stripe.com/questions/fee-discount-for-nonprofit-organizations)

For OSE’s recruiting app, payments buy AI usage with a 10% markup, so we should treat them as service payments when asking Stripe about eligibility—not assume they qualify as donations.

You can request a nonprofit pricing review through Stripe support, providing OSE’s nonprofit documentation and explaining the expected mix of donations and app revenue. Ask them to confirm both the offered rate and whether it applies to these app payments. **We should budget using standard processing fees until Stripe confirms a discount.**

## Question

Yeah, well, probably don't qualify for 80% donations because we don't get a lot of donations. Should we still bother to set this up or no?

## ChatGPT

**Yes—set up standard Stripe for the MVP, and skip the nonprofit discount application for now.** Payment processing is a core feature you want to test, and the discount isn’t necessary to build it.

Start in test mode, then choose a minimum top-up and check whether your 10% markup covers processing fees before enabling live payments.

## Question

So you're saying I could put in my credit card or debit card and test it as if I were some other user and it will process the card in test mode, which we can test in our app?

## ChatGPT

Almost: **in test mode, use Stripe’s test card details, not your real credit or debit card.** You can act as an applicant in our app, go through checkout, and verify that a simulated payment adds credits—no money moves.

To test your actual card, we switch to **live mode** and make a small real payment, which genuinely charges your card.

## Question

What is the minimum payment I can, I can do? Can I do one dollar?

## ChatGPT

**Yes, you can charge $1.** Stripe’s minimum for USD payments is **$0.50**. [Stripe documentation](https://docs.stripe.com/api/charges/create)

We can simulate a $1 payment in test mode without moving money; a $1 payment in live mode charges the card and incurs processing fees.
