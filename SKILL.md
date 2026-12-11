---
name: ai-website-prompt-playbook
description: "Practical prompts and checklists for an AI website builder"
---

Made by the team behind [Maker99](https://maker99.com)

# AI Website Briefing Skill

Use this skill to turn a plain-language business idea into a clear website brief, page plan, content outline, and implementation checklist. It is designed for an AI website builder, but the process also works with a designer or developer.

## 1. Collect the minimum useful context

Before writing a website prompt, gather these details:

- **Business:** name, industry, location, and years in operation
- **Audience:** who needs the product or service and what they care about
- **Goal:** calls, quote requests, bookings, purchases, email signups, or visits
- **Offer:** the main services, products, packages, or differentiators
- **Proof:** testimonials, certifications, client logos, statistics, awards, or case studies
- **Brand:** preferred tone, colors, fonts, visual references, and words to avoid
- **Pages:** required pages and any legal or utility pages
- **Functionality:** forms, booking, payments, maps, galleries, menus, filters, or integrations
- **Ownership:** whether the customer needs editable content and exported website code

If information is missing, label it as an assumption instead of inventing a fact.

## 2. Write a focused generation prompt

Use this structure:

```text
Create a responsive website for [BUSINESS NAME], a [BUSINESS TYPE] serving [LOCATION].

Primary goal: [ONE ACTION].
Target audience: [AUDIENCE].

Offer:
1. [SERVICE OR PRODUCT]: [SHORT BENEFIT]
2. [SERVICE OR PRODUCT]: [SHORT BENEFIT]
3. [SERVICE OR PRODUCT]: [SHORT BENEFIT]

Brand direction: [TONE], [COLOR DIRECTION], [IMAGE STYLE].
Avoid: [WORDS, COLORS, VISUAL STYLES, OR CLAIMS TO AVOID].

Pages:
- Home
- About
- Services
- [OTHER REQUIRED PAGES]
- Contact

Home page sections, in order:
1. Hero with a specific value proposition and primary call to action
2. Trust signal or proof
3. Service or product overview
4. Process explained in three steps
5. Testimonials or results
6. Frequently asked questions
7. Final call to action

Requirements:
- Mobile-first responsive layout
- Clear heading hierarchy
- Accessible color contrast
- Descriptive image alt text
- Form validation and useful error messages
- SEO title and meta description for every page
- Reusable components and easy-to-edit content
- Provide website code that can be reviewed and exported

Do not make unsupported claims. Use concise copy and mark missing business details as placeholders.
```

## 3. Improve the first result with targeted passes

Do not rewrite the whole prompt after every preview. Ask for one controlled change at a time:

- “Make the hero headline more specific to homeowners in Austin.”
- “Reduce the number of colors to one primary and two supporting colors.”
- “Move the booking call to action above the fold on mobile.”
- “Replace generic stock imagery with visuals related to residential plumbing.”
- “Show the price range without making a promise the business cannot support.”

Save each accepted change in a short decision log. This prevents the layout and tone from drifting.

## 4. Review content before publishing

Check every page for:

- A clear audience and next action
- Specific, believable benefits
- Consistent business name, address, phone, and hours
- Accurate services, prices, policies, and availability
- Testimonials with permission to publish
- No placeholder text, invented reviews, or unsupported statistics
- Page titles, descriptions, headings, and image alt text
- Contact forms that identify where submissions are sent

Read the copy aloud on a phone-sized screen. Remove filler phrases and place the most important information near the beginning of each section.

## 5. Review the build

Test the website in a current desktop browser and on a real mobile device. Confirm that navigation, forms, buttons, links, menus, images, maps, and booking flows work. Check keyboard navigation, visible focus states, contrast, text scaling, loading behavior, and error states.

If code is available, inspect the exported project for:

- Clear component names
- Repeated content stored in a sensible data structure
- No exposed secrets or private keys
- Useful environment variable documentation
- Working build and start instructions
- Compressed images and sensible asset names
- A license and a short README

## 6. Publish with a small launch checklist

Before launch, connect the domain, add analytics only with appropriate consent, create a backup, submit the sitemap to search tools, and record the date of the last content review. After launch, watch form submissions, search queries, broken links, and the questions customers ask. Use those findings to improve one page at a time.

The best AI website workflow is specific, iterative, and reviewable. Give the generator enough business context to make useful decisions, then keep a person responsible for facts, accessibility, privacy, and the final publication.
