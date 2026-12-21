# Home-Services AI Front Desk

Interactive demo of an AI front-desk system for HVAC and plumbing companies: answer calls 24/7, recover missed callers, book jobs, follow up estimates, capture website chat leads and request reviews.

**Live demo:** https://rutvik793.github.io/home-services-ai-front-desk/
**Upwork:** https://www.upwork.com/freelancers/~01949c6bbb8f21609c

RapidFlow Heating & Plumbing is a fictional demo company and every conversation in the demo is a scripted simulation. No client results are claimed. A production deployment connects this flow to voice AI, SMS, calendar/booking and CRM.

## Problem

Home-service companies lose jobs when calls go to voicemail, estimates are not followed up and happy customers are never asked for reviews.

## Five playable demo scenarios

Press **Play** on each scenario — the customer conversation animates step by step while the owner/dispatch view updates live.

1. **After-hours emergency AC call** — the AI answers at 11:42 pm, qualifies the job, flags urgency and books an emergency visit.
2. **Missed-call SMS recovery** — an instant text-back turns a missed call into a booked same-day plumbing job.
3. **Estimate follow-up, day 3** — a polite follow-up surfaces the price objection, shares financing/warranty info and books an owner call.
4. **Website chat lead capture** — a lunchtime visitor books an AC tune-up through chat in under two minutes.
5. **Review request** — a post-job text earns a 5-star review and delivers a referral prompt.

Each scenario shows the owner/dispatch view: customer, job type, urgency, appointment, address, lead source, workflow progress and a final status badge.

## Also in the demo

- **ROI calculator** — sliders for missed calls/week, average job value and booking rate, with live estimated recovered jobs and revenue per month (labelled as an estimate).
- **What gets installed** — voice receptionist, missed-call text-back, calendar/CRM booking, website chat, estimate follow-up, review requests.
- **Safety & human escalation** — emergencies go to humans, no diagnosis or unsafe advice, SMS consent/opt-out built in.
- **Founding pilot pricing** — $997 setup + $497/month founding; $1,500 setup + $750/month standard.
- **FAQ** — CRM compatibility, emergencies, AI disclosure, onboarding, and who builds it.

## System flow

Caller → AI front desk → qualification → calendar/CRM → owner notification → SMS confirmation → follow-up automation → monthly report

## Safety and human escalation

- The AI does not diagnose faults or give unsafe instructions
- True emergencies are escalated to a human
- Uncertain answers are captured for callback instead of invented
- Customers can opt out of SMS follow-up

## Tech

Single self-contained `index.html` — no external assets, fonts or CDNs. Responsive, accessible tabs (arrow-key navigation), typing indicators, animated dispatch timeline, live ROI calculator, FAQ accordion, reduced-motion support.

## Contact

- Upwork: https://www.upwork.com/freelancers/~01949c6bbb8f21609c
- LinkedIn: https://www.linkedin.com/in/rutvik-thummar-75a617187/
- Location: Ahmedabad, India — working with clients in the US, Canada and Australia
