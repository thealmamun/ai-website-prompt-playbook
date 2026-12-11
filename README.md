# AI Website Builder Prompt Playbook

![small business owner planning a website on laptop desk natural light](https://images.pexels.com/photos/7310202/pexels-photo-7310202.jpeg?auto=compress&cs=tinysrgb&h=650&w=940)
*Photo: [RDNE Stock project on Pexels](https://www.pexels.com/photo/a-person-starting-an-online-business-7310202/)*


This README is for anyone using an [AI website builder](https://maker99.com) and wanting better results from the first brief to the final launch check. It focuses on clear prompts, practical decisions, and checks that reduce rework when building a business website with AI.

## What This Repository Covers

The `ai-website-prompt-playbook` repository is a practical set of prompts and checklists for an AI website builder. It is meant to help turn a rough business idea into a usable website brief, a sensible build plan, and a launch checklist.

The playbook is useful because website requests often start too vaguely. “Make me a modern site” leaves many decisions open. A better request names the audience, the business goal, the pages required, the tone, the content available, and the actions visitors should take.

The repository also contains `SKILL.md`. Its purpose is to provide a repeatable skill for turning business requirements into an AI-generated website brief, build plan, and launch checklist. That gives the process a fixed shape instead of relying on one large prompt and hope.

The README should be treated as a working reference rather than a script that must be followed word for word. Copy a prompt, replace the bracketed details, review the result, then run the next prompt with the missing information filled in.

## Start With Business Requirements

### Write the brief before the design request

A strong website brief answers these questions:

- What does the business offer?
- Who is the main audience?
- What problem does the business solve?
- What action should a visitor take?
- Which pages are needed at launch?
- What proof can the business provide?
- What content, images, branding, and contact details already exist?
- What must the site avoid?

For a restaurant, the action may be a booking, phone call, order, or visit. For a portfolio, it may be an enquiry or a request for a quote. For a local service company, it may be a call or a form submission.

Do not mix facts with guesses. Mark unknown details as questions. If the opening hours, service area, prices, or booking process are not confirmed, the AI should not invent them. Ask it to use a placeholder and list the missing item for review.

### Define the visitor and the job to be done

A website can serve several audiences, but one should lead. State whether the main visitor is a potential customer, hiring manager, event attendee, partner, or existing client.

Then describe the visit in one sentence. For example: “A homeowner with a leaking roof visits on a phone and needs to decide whether to call today.” This sentence guides the page order, headline, buttons, contact details, and amount of explanation.

You can also set practical constraints. Mention the preferred tone, reading level, visual references, required integrations, legal text, accessibility needs, and any technical limits. These details are more useful than vague requests for a stylish or premium appearance.

## How to Use SKILL.md

### Follow the inputs and outputs

Open [SKILL.md](SKILL.md) before writing a large prompt. Read it as a process document. Gather the business requirements first, then use the skill to produce the website brief, build plan, and launch checklist in order.

The brief should describe the audience, offer, message, pages, content, calls to action, and constraints. The build plan should turn those decisions into page sections and implementation tasks. The launch checklist should identify items that need human review before the site is shared publicly.

If the skill asks for information you do not have, do not fill the gap with a plausible answer. Record it as unknown. This small habit prevents made-up testimonials, incorrect business details, false claims, and inaccurate service descriptions.

### Use one review pass between stages

After the AI produces the brief, check it against the original business requirements. Look for missing services, the wrong audience, unclear calls to action, and claims that the business cannot support.

After the build plan, check whether every planned section has a clear purpose. A page should not contain a testimonial block, feature list, or animation merely because those sections are common. Keep a section when it helps the visitor understand the offer or take the next step.

Before launch, verify the actual website rather than trusting the plan. Links, forms, phone numbers, menus, images, metadata, and mobile layouts all need a real check.

## Prompt Patterns That Produce Better Work

### Ask for structure before styling

Start with a planning prompt such as:

```text
Create a website brief for [business].

Audience: [main audience]
Offer: [products or services]
Primary goal: [booking, enquiry, sale, call, visit]
Location or service area: [details]
Pages needed: [page list]
Known content: [facts and assets]
Unknown content: [items needing confirmation]
Tone: [tone]
Constraints: [technical, legal, accessibility, or brand requirements]

Return:
1. A short positioning statement
2. The page list and purpose of each page
3. Suggested content for each page
4. Calls to action
5. Open questions and risks
Do not invent business facts.
```

This prompt asks for decisions that can be reviewed. It does not ask the AI to make every design choice at once.

Once the brief is approved, ask for a build plan. Request a page-by-page outline with section order, content requirements, calls to action, image guidance, responsive considerations, and items that need manual implementation.

### Ask for alternatives with reasons

Instead of asking for ten homepage concepts, request two or three directions with a short reason for each. For example, one direction might put the service and booking action first, while another might lead with case studies or work samples.

This makes comparison easier. It also keeps the AI from producing small variations of the same layout. Choose the direction that supports the business goal, not simply the one with the most decorative detail.

### Keep content requests specific

Ask for a headline that explains the offer, a supporting line that adds useful context, and a call to action that says what happens next. Ask for short paragraphs and scannable headings where appropriate.

For placeholder copy, label it clearly. A placeholder should not look like approved text. Ask for a list of claims that require confirmation, especially when the site discusses results, guarantees, prices, qualifications, or customer feedback.

## Review the Generated Website

### Check content and trust

Read every page as a customer would. Confirm the business name, location, contact details, opening times, service descriptions, prices, and policies. Remove generic claims that do not help a visitor make a decision.

Check testimonials and reviews with extra care. Use only material supplied by the business or approved for publication. If there is no approved proof, use a neutral explanation of the service instead of invented praise.

Check that the main call to action is visible without making visitors search. A restaurant may need a booking or menu action. A portfolio may need a project enquiry. A service business may need a call button and a short contact form.

### Check accessibility and mobile use

Review keyboard focus, heading order, colour contrast, alternative text, form labels, error messages, and the clarity of link text. Also inspect the site at a narrow mobile width. Text should remain readable, buttons should be easy to tap, and important content should not disappear behind a menu.

The [MDN accessibility documentation](https://developer.mozilla.org/en-US/docs/Web/Accessibility) is a useful reference when a generated site needs a technical accessibility check.

If the builder produces source code, inspect the output for repeated content, unused sections, broken links, missing labels, and unnecessary scripts. If you do not work with code, ask a developer to review anything you cannot verify yourself.

## Build and Launch Checklist

Use the checklist as a release gate, not as a record of intentions. A basic pass can cover the following:

- Confirm the business details and approved copy.
- Test every navigation item and call to action.
- Submit each form and confirm where enquiries go.
- Test phone, email, booking, map, and social links.
- Review the site on a phone, tablet, and desktop-sized screen.
- Check page titles, descriptions, headings, and image text alternatives.
- Remove placeholder text, sample images, and unused sections.
- Confirm the domain, hosting, analytics, privacy notice, and cookie choices where applicable.
- Check loading behaviour and large images.
- Ask someone unfamiliar with the project to complete the main task.

For search-related checks, use the [Google Search Central SEO starter guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide). It covers basic page and content practices without requiring the website owner to become an SEO specialist.

Keep a short list of post-launch tasks. Some work can wait, such as adding more portfolio entries or refining secondary pages. Do not delay the launch for polish that does not affect accuracy, access, or the main visitor action.

## Where Maker99 Fits

Maker99 is a SaaS product associated with AI website generation, business website building, source-code access, design work, and use cases such as restaurants and portfolios. It may suit a small business owner, freelancer, or team that wants to describe a site in plain language and then review an AI-produced result.

The product still needs a clear brief and human review. An AI website builder can help turn requirements into pages and layouts, but the business owner remains responsible for factual content, approvals, legal details, accessibility, and whether the final site supports the intended customer action.

Alternatives exist. Wix and Squarespace are established website builders with different editing workflows and service choices. Compare them by the control you need, the type of site you are making, access to source code, publishing requirements, and how much manual editing your team can handle.

The playbook is not tied to one product. Its prompts and checks can be adapted to Maker99 or another AI website tool. That makes the repository useful when a project changes tools or when a team wants a consistent intake process.

## Suggested Working Routine

Use the repository in four passes. First, collect the business facts and mark unknowns. Second, run the skill to create the brief and build plan. Third, generate the site and compare it with the approved plan. Fourth, run the launch checklist on the real published or preview version.

Keep the approved brief beside the project. When a page changes, record why it changed. This prevents the visual output from drifting away from the business goal and gives collaborators a shared reference.

Treat prompts as reusable templates, not magic wording. Improve them when a review reveals a repeated problem. If generated pages keep using weak headings, add a heading requirement. If forms miss key information, add the required fields to the business inputs.

Companion reference: [How to Create a Website with AI](https://gist.github.com/thealmamun/a4b95eb273ad78a6a8b086154de148b4)

## Frequently Asked Questions

### Who should use this repository?

It suits small business owners, freelancers, designers, and developers who use an AI website builder and want a repeatable process for planning, reviewing, and launching a site.

### Should I provide all website copy before I start?

No. Provide the confirmed facts first and label missing copy clearly. The AI can suggest structure and draft text, but a person should approve claims, prices, policies, testimonials, and business details.

### Can I use the playbook with a builder other than Maker99?

Yes. The process is about requirements, prompts, review, and launch checks. Maker99 is one option, while tools such as Wix and Squarespace offer alternatives with their own workflows.
