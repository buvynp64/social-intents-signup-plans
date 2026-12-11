# Social Intents sign up: what the form asks for, whether you need a credit card, and which of the five plans fits your team (full price table inside)

The signup form is one field. You type a name, tick the box agreeing to the terms of service and privacy policy, and click **Start 14-Day Free Trial**. No credit card, no company-size questionnaire, no plan selection on that page. Your 14 days start right away, and you can build and install the chat widget before you decide whether to pay anything.

The trial won't pick a plan for you, though. Paid plans run from $29 to $199 a month, and the thing that decides most purchases isn't the price tag. It's seats: Starter caps at four people, and Basic is the first tier where seats stop mattering. Below is what the signup actually looks like, what the first ten minutes in the account involve, and a rule for each plan so you don't buy a tier you'll outgrow in a week.

> **Quick pick:** a team of four or fewer → **Starter, $39/mo** (1 widget, 250 conversations). Five people or more → **Basic, $69/mo**, the cheapest tier with unlimited seats. One founder, one website → **Lite, $29/mo** or $21/mo billed annually. You need tickets and an email channel → **Pro, $99/mo**. Every plan includes AI with a choice of ChatGPT, Claude or Gemini, plus native replies from Microsoft Teams, Slack or Google Chat.
>
> 👉 [Start the 14-day free trial on the Basic plan](https://socialintents.com/activateTrial.jsp?plan=basic&fpr=li-488859)

## All five plans, with the prices on the pricing page

Every plan carries the same AI stack and the same Teams/Slack/Google Chat integrations. What changes is how many people can log in, how many widgets you can run, how many conversations you get per month, and how much of the surrounding workflow is included.

| Plan | Price (monthly billing) | Seats & widgets | Conversations / month | What you get beyond the basics | Start |
| --- | --- | --- | --- | --- | --- |
| **Lite** | $29/mo ($21/mo billed annually) | 1 seat, 1 widget | 60 | Single agent, single site | [Start Lite](https://socialintents.com/activateTrial.jsp?plan=lite&fpr=li-488859) |
| **Starter** | $39/mo | 4 seats, 1 widget | 250 | Shared inbox, contacts, analytics | [Start Starter](https://socialintents.com/activateTrial.jsp?plan=starter&fpr=li-488859) |
| **Basic** | $69/mo | Unlimited seats, 2 widgets | 1,000 | Adds Companies & CSAT analytics, outbound campaigns | [Start Basic](https://socialintents.com/activateTrial.jsp?plan=basic&fpr=li-488859) |
| **Pro** (most popular) | $99/mo | Unlimited seats, 5 widgets | 5,000 | Adds cross-team routing, White Label, help desk ticketing and email channel, AI Assist, AI auto-tagging, custom AI actions and escalation routing | [Start Pro](https://socialintents.com/activateTrial.jsp?plan=pro&fpr=li-488859) |
| **Business** | $199/mo | Unlimited seats, 10 widgets | 10,000 | Everything in Pro plus real-time chat translation | [Start Business](https://socialintents.com/activateTrial.jsp?plan=business&fpr=li-488859) |

Switching the pricing page to annual billing takes 20% off. Lite is the only tier where the annual figure is printed outright: $21/mo instead of $29/mo, or $252 a year instead of $348. For the other four, expect roughly a fifth off the monthly number rather than the exact figure quoted above.

One caveat on channels. Teams, Slack and Google Chat appear in the feature list of every plan. Zoom and Webex show up in the product title and in the setup documentation as integrations you can connect, but they aren't itemised in the plan feature lists, so if Zoom is the whole reason you're here, confirm it during the trial rather than after you've paid for a year.

## What the signup page does and doesn't ask for

The form exists at two addresses, `socialintents.com/signup.do` and `chat.socialintents.com/signup.do`, and both look the same: a Name field, the terms checkbox, and the trial button. There's a "Already a member? Sign in" link underneath for people who already have an account.

Two things you might expect and won't find: a password field and a card field. The plan-specific entry points come from the pricing page instead, where each plan's button carries a plan parameter (Lite, Starter, Basic, Pro, Business) into the trial. So you can arrive with a plan in mind or arrive blank and decide later. Nothing about the account changes either way.

The company puts its own numbers on the page next to the form: 50,000+ customers, a 4.7 rating on Capterra, and no credit card required. If you've seen a smaller customer count quoted elsewhere, that's an older figure.

## The first ten minutes inside the account

The homepage says setup takes five minutes. The official quick-start documentation says about ten. Both are describing the same five steps, so treat five as the best case and ten as realistic if you're also wiring up Slack or Teams.

**1. Create the widget.** In the left sidebar, open **Chat Widgets** → **New widget**. Give it an internal name you'll recognise later, like "Main Site" or "Pricing Pages". Visitors never see this name.

**2. Configure the Settings tab.** The widget workspace has four tabs: Settings, AI Agent, Playground, Deploy. In Settings you set brand colour, whether the bubble sits bottom-right or bottom-left, logo and agent icon, the header title, welcome and offline messages, an optional pre-chat form (name, email, custom fields), and page targeting or business-hours scheduling. The defaults are usable. Change the colour and the greeting now and leave the rest until you've had a few real conversations.

**3. Decide where replies happen.** Every conversation lands in the web Inbox regardless. If you'd rather answer inside Microsoft Teams, Slack, Google Chat, Zoom or Webex, connect that platform under **Integrations** in the sidebar. If you want AI answering first, open the **AI Agent** tab and switch a chatbot on. Skipping AI at this stage doesn't affect the install, so you can add it next week.

**4. Install the snippet.** The **Deploy** tab gives you a JavaScript snippet to paste before the closing `</body>` tag. On WordPress and Shopify there are plugins that remove the code step entirely; the docs also list click paths for Wix, Webflow, Squarespace and Google Tag Manager. If your site has one shared footer or theme file, you paste it once.

**5. Verify in an incognito window.** The bubble should appear within a few seconds. Send a message as a visitor, check it reaches the Inbox (and your Teams or Slack channel if you connected one), then reply from the agent side and confirm the visitor sees it.

Two troubleshooting notes worth knowing before you panic. If the bubble doesn't show, search the page source for `socialintents` to confirm the snippet is actually there, then check whether page targeting or your schedule is hiding it, then purge any caching plugin or CDN. If chats aren't reaching your team, either no agent is online or the integration is pointed at the wrong channel.

The snippet loads asynchronously after the page renders, so it doesn't block page load and the company states it doesn't affect Core Web Vitals. And one snippet covers as many domains as you like; separate widgets are for separate branding, teams or routing.

## How to choose between the plans

### Seats decide it before anything else

Starter's four seats are the real ceiling. A five-person support team can't use a $39 plan no matter how few conversations it handles, because the fifth person has no login. Basic at $69 is the first tier with unlimited seats, and Pro and Business keep it. If you're a team of two or three, Starter is fine. If you're five or more, go straight to Basic and ignore the $30 difference — you're comparing a plan you can use with one you can't.

### Conversation allowances tell you where you'll upgrade next

The monthly allowances are 60, 250, 1,000, 5,000 and 10,000. Divide price by allowance and the shape of the lineup gets clearer: roughly $0.16 per conversation on Starter, $0.07 on Basic, and about $0.02 on Pro, which is an 87% drop in unit cost from Starter to Pro. Basic is where the pricing stops punishing you for growing, since it's both unlimited-seat and under seven cents a conversation.

If you expect a few hundred chats a month from a small team, Starter covers it. If you're putting a widget on a busy marketing site with paid traffic, 250 conversations can disappear in a fortnight, and 1,000 on Basic is a more honest starting point.

### The Lite plan sits below the main table

Lite appears as a line of text under the pricing grid rather than as a card, which is why people miss it. $29/mo monthly, $21/mo annual, one seat, one widget, 60 conversations. It exists for a solo founder with a single site who wants chat plus AI and doesn't need anyone else in the account. The moment a second person needs to answer, Lite is the wrong plan.

👉 [Start with the Lite plan at $29/mo](https://socialintents.com/activateTrial.jsp?plan=lite&fpr=li-488859)

### Ticketing and the email channel start at Pro

Pro's extra $30 over Basic buys cross-team routing, White Label, help desk ticketing with status and assignment, an email channel for follow-up, AI Assist for human agents, AI auto-tagging, and custom AI actions. If your workflow is "chat comes in, becomes a ticket, gets followed up by email", Basic will leave you short. If chat answers and closes the loop, you don't need Pro.

Business adds real-time chat translation on top of everything in Pro, plus ten widgets and 10,000 conversations. That's a plan for multilingual support at volume, not a default upgrade.

👉 [Sign up for Pro and get ticketing plus the email channel](https://socialintents.com/activateTrial.jsp?plan=pro&fpr=li-488859)

## Questions people ask before signing up

**Do I need a credit card for the trial?** No. The homepage, the signup page and the pricing section all state it, and the form has no card field.

**Do I have to choose a plan before I start?** No. The signup page asks for a name only. Plan-specific links exist from the pricing page if you already know which tier you want.

**Can I answer from Slack if I don't connect it?** Yes, through the web Inbox, which is included on every plan. The Teams, Slack and Google Chat integrations are optional.

**Does one snippet work on multiple websites?** Yes, on any number of domains. Use separate widgets when each site needs different branding, a different team or different routing.

**Will the widget slow my site down?** The snippet loads asynchronously after render, so it doesn't block page load.

**Which AI model do I get?** Your choice of ChatGPT, Claude or Gemini, switchable at any time, on every plan. You also pick how it behaves: answers first then hands off to a person, works alongside your team, or only replies outside business hours. The company says the AI resolves 75% of inquiries and supports 80+ languages with automatic detection.

## Before you click the trial button

Pick by situation rather than by feature list:

- One person, one website, low volume → **Lite**, $29/mo, drop to $21/mo on annual billing.
- Up to four agents answering chat → **Starter**, $39/mo.
- Five or more agents, or a site busy enough to pass 250 chats a month → **Basic**, $69/mo.
- Chat that turns into tickets with email follow-up, or you need White Label and cross-team routing → **Pro**, $99/mo.
- Multilingual support at 10,000 conversations a month → **Business**, $199/mo.

Two things to confirm on the pricing page before you commit: whether you're on monthly or annual billing (annual takes 20% off, but it locks in the commitment), and whether the integration your team lives in is listed on the plan you're buying. Start on monthly if you're unsure about volume, then switch once you know your real conversation count.

👉 [Compare all five plans and start your free trial](https://socialintents.com/pricing.html?fpr=li-488859)
