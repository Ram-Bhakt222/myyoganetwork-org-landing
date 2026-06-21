# My Yoga Network — Teacher Onboarding Sequence

Welcome flow for a yoga teacher or therapist who joins through **myyoganetwork.org** (the supply side).
First person, from Ram. Warm, short, human. Sender: **Ram Bhakt / My Yoga Network**.

**Trigger:** the "Join the movement" form is submitted (GHL tag `new-teacher` added).
**Merge fields:** `{{FIRST_NAME}}`, `{{CITY}}`, `{{ROLE}}` (teacher / therapist / studio owner / supporter / partner).
**Goal of the sequence:** make them feel seen, show what the network does, get one small first action (complete profile + book an intake call).

---

## Email #1 — instant (subject: You're in. Here's what happens next 🌿)

Hi {{FIRST_NAME}},

Welcome — I'm really glad you're here. I'm Ram, the founder, and I read these myself.

My Yoga Network exists for one reason: so good teachers don't get left behind just because they didn't have a marketing team. You teach; we help you get found and get paid.

Three quick things you can do today:

1. **Finish your teacher profile** (2 minutes) so we can match you with the right work → {{PROFILE_LINK}}
2. **Ask the network anything** — our chatbot is free → {{CHATBOT_LINK}}
3. **Grab time with me or my team** for a 15-minute intake call → {{BOOK_LINK}}

More soon. You're not doing this alone anymore.

— Ram
*You'll get a few short welcome notes this week, then only what's useful. Unsubscribe anytime.*

---

## SMS #1 — day 0 (only with phone + consent)

Hi {{FIRST_NAME}}, it's Ram from My Yoga Network 🌿 Welcome in. I sent you an email with your first steps — reply here anytime, I actually read these.

---

## Email #2 — day 2 (subject: Why I left the "pure yogi" path to build this)

Hi {{FIRST_NAME}},

Quick story. I spent years deep in practice — India, teacher trainings, the whole renunciate dream. Then I came home, because I wanted to actually make a living doing this.

What I learned: business isn't the opposite of yoga. It's the same muscles — empathy, holding space, beginner's mind — pointed at helping people find you. The teachers using today's tools are going to pass by the ones who don't, the same way a website passed the business card.

So that's what the network gives you:

- **Research & strategy** — who to serve, where the work is
- **Marketing & a real website** — written to sound like you
- **Outreach** — to clinics, schools, hotels and workplaces, done with you
- **A community** of teachers doing exactly what you do

Your one job this week: tell me what you want help with first. Just reply to this email.

— Ram

---

## Email #3 — day 4 (subject: How one teacher turned "I hate marketing" into a pipeline)

Hi {{FIRST_NAME}},

Meet Satyavathi. She spent years in IT, then trained as a yoga teacher and therapist. Brilliant in the room — but she did not want to spend her nights learning SEO and CRM software.

So the network built it for her: an SEO site, a measured program with an HR-readable scorecard, a CRM with a welcome sequence, and an outreach list for the big employers near her. Now she sells outcomes — "less stress, sharper focus" — instead of begging HR to buy "yoga classes." The pipeline runs while she teaches.

That's the whole idea. If you want your own version, let's map it on a quick call → {{BOOK_LINK}}

— Ram

---

## Email #4 — day 7 (subject: Ready when you are — two easy next steps)

Hi {{FIRST_NAME}},

Whenever you're ready:

- **Book your intake call** so we can point you at the right tools and any work that fits → {{BOOK_LINK}}
- **Drop into the community** and introduce yourself → {{COMMUNITY_LINK}}

And if now's not the moment, no pressure — you're on the list, and I'll reach out when something in {{CITY}} comes through that's a fit for you.

Breathe easy,
Ram

---

## Branch — therapist / clinical (tag `role-therapist`)

Insert after Email #1. Subject: **The clinical side — where I think the real frontier is**

Hi {{FIRST_NAME}}, because you marked yourself as a **yoga therapist**, you should know about the clinical work specifically: the Mental Health Bridge, the VA / military vertical, the senior & oncology track, and the wearables research study. These are the initiatives where credentialed therapists are leading. Want me to plug you into one? Just reply with which one catches your eye. — Ram

---

## Branch — healthcare / corporate partner (tag `role-partner`)

Route internally to Ram + the partner pipeline. Auto-reply:

Hi {{FIRST_NAME}}, thanks for raising your hand as a partner. I'll follow up shortly with how the network places teachers into clinics, schools, hotels and workplaces, and what a simple first pilot looks like. — Ram, My Yoga Network

---

## Notes for setup
- Keep cadence: day 0 (×2), 2, 4, 7. Stop the main flow once an intake call is booked; move them to a "booked" list.
- Every link is a placeholder — wire `{{PROFILE_LINK}}`, `{{CHATBOT_LINK}}`, `{{BOOK_LINK}}`, `{{COMMUNITY_LINK}}` to live URLs in GoHighLevel.
- Tone rule: short, first person, one ask per email. No hype, no jargon.
