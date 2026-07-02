# Riffle — a pre-visit brief for clinicians

I'm Nathan Luttenegger, a nurse practitioner in Minnesota. I was an RN for seven years in hospital and urgent care settings, and this September I start a primary care NP role.

## The idea

In most clinics, a nurse rooms the patient and writes a quick triage note before the provider ever walks in. Providers usually only have a few seconds to skim it.

I want to build a tool that reads that triage note and gives the provider a simple one-screen brief:

- The relevant info from the note, pulled out and organized cleanly
- Anything that looks like a red flag, highlighted
- Questions worth asking that the note doesn't answer yet — for example, if the patient says abdominal pain: last bowel movement? blood in stool? worst pain of your life?

That last part is the heart of it. Every provider knows these questions. Remembering all of them at hour seven of a busy shift is the hard part.

## What it's not

It's not a diagnosis tool. It doesn't tell the provider what the patient has. This is about empowering clinicians, not taking over — the goal is that the provider walks into the room prepared, and the patient gets asked the questions that matter.

## The plan for the week

- Build the core loop with Claude: triage note in → brief out (summary / flags / questions)
- Write question checklists for the top ~10 urgent care complaints, based on standard references and my own experience — I'll review every line myself
- Demo with made-up notes only. No real patient data, period.

## Why me

I'm not a software engineer. I'm the person who's written thousands of these triage notes and is about to spend every workday consuming them. I know exactly what's useful in that hallway moment because I live in it.

GitHub: NL1910
