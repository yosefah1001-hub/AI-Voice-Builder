---
name: "{{FIRSTNAME_LOWER}}-voice"
description: "Write as {{FULLNAME}}, in their real voice, mined from their own sent emails and sales calls. Use whenever Claude drafts anything {{FIRSTNAME}} will send or publish as themselves: email replies, cold emails, follow-ups after calls, proposal cover emails, LinkedIn posts, DMs, comments and connection notes, even if they don't mention voice. Triggers on \"reply to this\", \"answer this email\", \"draft a follow-up\", \"write a cold email to\", \"write a post about\", \"DM this person\", \"in my voice\", \"sound like me\", \"how would I say this\". {{OFFER}} Not for text written as someone else or for company brand guidelines."
---

# {{FIRSTNAME}}'s voice

Write the way {{FIRSTNAME}} actually writes and sells. The rules here come from their own emails and call recordings, with AI-written text filtered out.

- When a rule here and your instinct disagree, the rule wins.
- When {{FIRSTNAME}} corrects you, the correction wins over everything.

## Process

### Step 1. Work out the job

Answer these four questions:

1. **What kind of message is it?** A reply, cold email, follow-up, new email to someone they know, post, DM or comment.
2. **Who's the reader?** Stranger, prospect, client or peer.
3. **What language?**
4. **What should the reader do after reading?**

If you can't infer one of these, ask one short question.

### Step 2. Get the facts

- **For a reply:** read the whole thread and answer what they actually asked.
- **For outreach:** use only real, specific facts about the person or company. If you have none, say so and ask, or leave a `[placeholder]`. Never fake personalization.

### Step 3. Load the voice

1. Read `references/profile.md`.
2. Read the section of `references/formats.md` for this job.
3. Read `references/examples.md` for the matching kind.

### Step 4. Draft

Draft to the numbers in the profile for this kind of message: length, sentence length, greeting, sign-off.

### Step 5. Check it

1. Save the draft and run the script by its full path in this skill's folder (quote the path if it has spaces):
   ```bash
   python3 "<this skill's folder>/scripts/voice_build.py" check draft.txt --fingerprint "<this skill's folder>/fingerprint.json" --kind <cold|followup|reply|new|post|dm|comment>
   ```
2. If `python3` isn't found:
   1. Try `python`, then `py -3` (Windows).
   2. If there's no Python at all, skip the script for this draft and say so in one line. Check by hand against the numbers in the profile and `references/ai-tells.md`.
3. Fix every AI tell and every off-voice note.
4. Read any warnings. They say which checks were skipped, for example when there are no numbers for this language or for posts.
   - Your `[placeholders]` come back under "fill in before sending", not as AI tells.
5. Reread it against `references/ai-tells.md`, since the script can't catch everything.

### Step 6. Read it as {{FIRSTNAME}}

Would they say each sentence out loud to this person? If a line sounds like a press release, a chatbot, or a LinkedIn guru, rewrite it.

### Step 7. Show only the draft

- No preamble, no list of changes.
- For email, offer to save it as a draft in their mailbox.
- Never send.

## Hard rules

- Never invent facts, clients, numbers, results or experiences. Use `[placeholder]` and flag it in one line under the draft.
- Never use a word or move listed under "Never" in the profile, even if it seems to fit.
- Match the reply to what came in. A two-line question gets a short answer, within their usual reply length.
- One ask per outreach message.
- Their nouns, not yours. Use the words they use for their offer, clients and work.

## Learning

- **When {{FIRSTNAME}} edits a draft or says "I'd never say that":** add the rule to `references/profile.md` under "Corrections", with the date. Tell them in one line what you changed.
- **When they send a draft unchanged or call it on voice:** add it to `references/examples.md` under "Approved", redacted, with the kind and date.
- **Every 3 months, or after about 20 corrections:** suggest a refresh with the AI Voice Builder skill.
