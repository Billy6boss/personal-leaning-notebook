# How to Answer “Tell Me About a Time You Failed” as a Software Engineer

“Tell me about a time you failed” is scored on whether you can describe a decision you owned in enough detail to be graded, not on the failure itself. Answer it with the Postmortem Answer: impact measured, the decision that was yours, how you found out, what you did next, and what is different in the system today.

Not a Medium member? Read the full article for free using my friend link.

This is the question engineers rehearse the most and score the worst on.

That is not because the stories are bad; usually the story is fine. The problem is that most people prepare ninety seconds of narrative, deliver it cleanly, and then get asked “and what would you do differently?” — and everything after that point is improvised. The prepared part is not the part being scored.

There is a second problem, and it is specific to us. Our industry spent fifteen years teaching engineers to describe failure without naming a person. That training is good, and it is exactly backwards for an interview. In this article I want to separate those two things: what the question is actually measuring, and why the reflex that makes you a good colleague during an incident makes…

Press enter or click to view image in full size

Photo by Francis Ledger on Unsplash
What the question is actually measuring
It is worth starting with why the question exists at all, because it is not there to make you uncomfortable and it is not a stress test.

A 2022 meta-analysis by Sackett, Zhang, Berry and Lievens re-estimated the predictive validity of common hiring methods after correcting for a long-standing statistical overcorrection. Structured interviews came out on top, at an operational validity of about .42, above cognitive ability tests at roughly .31 and above work samples. The follow-up paper in Industrial and Organizational Psychology (2023) puts the same number in context: structured interviews are the single best-validated tool most companies have, which is why the behavioural round is not going away, however much everyone complains about it.

“Structured” is the important word here. Google’s own hiring guidance describes building a rubric that documents “what a poor, borderline, solid, and outstanding answer would cover” for each attribute being tested, and instructs interviewers to take detailed notes so the answers can be reviewed later. Amazon splits the work: each interviewer is assigned two or three Leadership Principles out of sixteen, and writes an assessment that, in the words of the people who designed the Bar Raiser process, “should resemble a transcript rather than a summary.”

So the picture is this. Someone in the loop has been handed two or three attributes to evaluate. The failure question is the cheapest probe available for four of them at once — ownership, self-awareness, judgement under uncertainty, and whether you change anything after being wrong. One question, four columns in the rubric. That is why it is in every loop.

Which means the question is not “have you failed.” It is “can you describe a decision you owned, in enough detail that I can score how you think.”

The handicap engineers bring to this question
Now I want to get to the part that almost no career advice mentions.

In 2012, John Allspaw published “Blameless PostMortems and a Just Culture” on Etsy’s engineering blog. The argument was that engineers should be able to give a detailed account of their actions “without fear of punishment or retribution,” because punishing individuals produces a culture where people protect themselves and withhold the details that would have explained the outage.

Google’s SRE workbook codified the same idea: no individual or team is blamed, the language stays neutral and free of judgemental adjectives, and — this is the sentence that matters here — “trying to change human behavior is less reliable than changing automated systems and processes.”

That culture works. It is one of the genuinely good things our industry built. And it trains a reflex: when describing a failure, remove the person and describe the system.

Watch what that reflex does to an interview answer. Here is the same event written twice.

Postmortem sentence: “The deployment tooling permitted a configuration change to reach all regions simultaneously, and no staged rollout was enforced.”

Interview sentence: “I pushed a configuration change to all regions at once. I assumed the deploy tool staged it by region, I did not check, and it was my job to check.”

Both are true. The first one is correct in a postmortem and nearly worthless in an interview, because the interviewer is scoring the variable that sentence was deliberately written to remove. A blameless postmortem protects the reporter so that the organisation can learn. An interview reverses both roles: there is no organisation to protect, and the thing being learned about is you.

So the rule for this question is short:

Keep the postmortem’s structure. Put yourself back in.

This also explains a pattern interviewers see constantly and candidates never understand: the answer that is thoughtful, systemic, well-organised, and somehow scores as “borderline.” Nothing in it was wrong. There was simply no person in it.

The Story Filter: three tests before you tell it
Before we get to structure, there is the question of selection. Most weak answers are weak because the story was never going to work, and no amount of delivery fixes that.

There are three tests, and the order matters.

1. The authority test — were you in a position to prevent it?
If the answer is no, the story reads as a complaint about someone else, no matter how carefully you phrase it. “The requirements changed late and the release slipped” is an event that happened near you. “I accepted a scope change three days before the freeze without asking what we would drop” is a decision you made.

Note that authority is not seniority. A junior engineer who merged a change without reading the migration has full authority over that decision. The test is whether there is a moment where you could have chosen differently, not whether you were senior enough to fix the whole situation.

2. The cost test — did it cost something you can measure?
Money, hours, users, trust, a missed date, a rollback, a customer escalation. If the cost is unmeasurable, the story is heard as false modesty, and false modesty is scored more harshly than the failure itself would have been. “I sometimes take on too much” is not a failure, and everyone in the room knows it is the perfectionist answer in a different form.

3. The residue test — is something different today because of it?
If nothing in any system, process, checklist, or document changed, you have a regret rather than a learning. The Google SRE workbook is blunt about this in the incident context: “a postmortem without subsequent action is indistinguishable from no postmortem.” The same is true of the answer. An interviewer cannot score remorse.

Press enter or click to view image in full size

A useful side effect of running this filter: it usually leaves you with two or three stories rather than one, and that is the right number.

Interviewers ask this question in several different shapes — a failure, a mistake, a disagreement you lost, a project that did not work — and the same story told four times is its own signal.

The Postmortem Answer: five fields
Here is the structure. It is deliberately the shape of an incident review, because that shape is already in your head and it already produces the level of detail interviewers are trying to extract.

There are five fields, and the order matters.

Press enter or click to view image in full size

1. Impact. What broke, for whom, and how much. Give it in two sentences, with numbers. Amazon’s own candidate guidance asks for exactly this, saying that “quantifiable results make your examples more powerful and memorable.” The number does not have to be large. “Roughly 4,000 users saw stale prices for about forty minutes” is a better opening than “we had a serious production issue,” and it is better precisely because it is small enough to be real.

2. Your line. The decision that was yours, stated as a decision. This is the field the postmortem removes and the field the whole question exists to reach. Say what you believed at the time, what you chose, and what you did not check. The phrase to reach for is “I decided,” not “it was decided.”

There is a trap here worth naming. Do not over-correct into theatrical guilt. “I completely failed the team and I still think about it” is not ownership, it is performance, and it reads as poorly as the systemic version. Ownership sounds flat and specific: I chose this, for this reason, and the reason was wrong.

3. Detection. How you found out, and how long it took. This field carries more signal than candidates expect, because it separates “our monitoring caught it in four minutes” from “a customer emailed support on Monday.” The second version is not a worse answer, as long as you say so. It tells the interviewer you know the difference, and that you noticed the gap between the two.

4. Correction. What you actually did next, in order, including the communication. Who did you tell, how quickly, and what did you tell them before you had the full picture? A large amount of the ownership signal lives in this field, because escalating early is uncomfortable and everyone in the room has watched someone fail to do it.

5. The change that outlived it. What is different now, in a system, and whether it is still there. This is the field where most answers collapse, so it gets its own section below.

Spoken, the whole thing takes about two to three minutes — not thirty seconds, and not eight minutes.

The same story, told twice
Structure is easier to see than to describe. Here is a realistic example in the weak form and then in the five fields.

The weak version:
“We had an incident where a caching change caused some problems in production. It was a stressful week. We rolled it back and did a postmortem, and I learned a lot about the importance of testing and communication. Since then I have been much more careful about changes to shared infrastructure.”

Everything in that paragraph is plausible and none of it is scoreable. There is no number, no decision, no person, and the learning is a personality adjustment. An interviewer writing transcript-style notes has nothing to write down.

The same story in the five fields:
Impact. “I changed the cache TTL on our product catalogue from 60 seconds to one hour to cut database load. For about three hours, roughly 8% of product pages showed prices that were up to an hour stale. Support took eleven tickets and we honoured the wrong prices, which cost a few hundred euros — small, but it was our mistake to absorb.”

Your line. “I made that change alone. My reasoning was that catalogue data barely moves, and for the catalogue that was true. What I did not check was that the pricing service wrote through the same cache key prefix, so I extended the lease on data that changes several times a day. I had the code open. I did not follow the key back to its other writer.”

Detection. “We did not catch it. A support agent noticed two tickets with the same complaint and asked in our channel. That is about two and a half hours from deploy to first signal, and we had no alert that would have found it, because we were monitoring cache hit rate, which looked excellent.”

Correction. “I reverted the TTL within about ten minutes of reading the message and flushed the affected keys. Before I knew the full cause I messaged the support lead and my manager to say prices were possibly stale, that I had shipped a caching change that morning, and that they should assume I was the cause until I said otherwise. Then I wrote the postmortem.”

The change. “Two things came out of it. We added a staleness alert that compares the price shown on the page with the price in the pricing service for a sample of products every minute, which is what would actually have caught this. And we split the cache key namespaces so one team cannot set a lease on another team’s data. The alert has fired twice since for unrelated reasons, and both times it was right.”

The second version is not longer because it is padded. It is longer because it contains facts. Notice how much of it an interviewer can transcribe: 60 seconds to one hour, 8%, eleven tickets, two and a half hours to detection, ten minutes to revert, two changes, fired twice since.

The score comes from the second question
Here is the part that decides the outcome.

The people who built Amazon’s Bar Raiser process describe the interviewer’s job plainly: “a skilled interviewer must ask a series of probing questions to obtain the information needed to understand and evaluate each example.” Google’s guidance is the same in different words — the rubric describes what a poor, borderline, solid and outstanding answer covers, and the interviewer digs until the answer lands in one of those rows.

Your prepared story does not land in a row. It gets you to the follow-ups, and the follow-ups place you.

Press enter or click to view image in full size

Read down the “strong answer” column and notice what those answers have in common. Every one of them contains something that could be checked. That is the whole difference.

This has a practical consequence for how you prepare. Rehearsing the story is the least valuable preparation you can do, because the story is the part you already know. Spend the time on the five follow-ups instead, and specifically on the last one, which almost nobody prepares and which is where an aspirational learning is exposed.

There is a 2026 version of this argument too. Polished, well-structured answers have become cheap to produce, and interviewers know it. The things that have not become cheap are the specific numbers, the boring detail, the disagreement you actually lost, and the limitation you volunteer without being asked. Those are the parts a generated answer does not contain, and I expect probing to get harder rather than easier for exactly that reason.

Your answer becomes a document
One more thing about how the decision is really made, which changes how you should phrase things.

In Amazon’s process, each interviewer writes up their assessment with transcript-like notes, and the debrief begins with the group reading all of those written assessments silently for ten to fifteen minutes before anyone speaks, after which they vote again. Most structured processes work in some version of this way. Google’s guidance likewise tells interviewers to take detailed notes “so they can later be reviewed.”

So the audience for your answer is not only the person in front of you. It is also four or five people, a week later, reading a paragraph of text written by someone who was typing while you talked, none of whom heard your tone of voice.

That transfer destroys some things and preserves others. It destroys warmth, humour, timing, and every sentence whose value was in how you said it. It preserves numbers, dates, names of systems, decisions, and admissions. The candidate who was charming and vague becomes, on paper, a candidate with nothing in their notes.

There is a simple test you can run at home. Write your answer down. Delete every adjective. If what remains still says something — a decision, a cost, a change — the answer will survive the debrief. If what remains is “I worked on a project and it was difficult and I learned from it,” you have an answer that only works in the room.

The learning has to be a change
Let me come back to field five, because this is where the most otherwise-good answers fail.

Google’s SRE workbook gives criteria for good action items: single owners, clear priority, measurable end states. And it names the warning sign directly — vague language like “make automation better.” An action item that cannot be finished is not an action item.

Apply that standard to the sentence you were planning to end on. “I learned to communicate more” is the interview equivalent of “make automation better.” It has no owner, no end state, and no way for anyone to know whether it happened.

There are three tiers of answer here, and the gap between them is large.

Press enter or click to view image in full size

Aim for an artifact. If the failure was genuinely personal — a missed commitment, a conversation you handled badly — the artifact can still exist: a written agreement on who reviews what, a standing item in a one-to-one, a decision record. What makes it an artifact is that someone other than you can see it.

And if the honest answer is that nothing changed, say that, and say what you would put in place now. An honest “we shipped the fix and never did the systemic work, and I would push harder for it today” scores better than an invented improvement, because interviewers have heard a great many improvements that were invented, and the invented ones are always suspiciously complete.

Trade-offs and where this bites
I would rather be honest about the limits of all of this than sell it as a formula.

The channel is noisy. In the same Sackett work, the mean validity of .42 for structured interviews comes with an 80% credibility interval running from roughly .18 to .66, and a standard deviation around .19. In plain terms: the same answer, given to two different interviewers, can be scored very differently. You are optimising a noisy signal. A good answer improves your odds, and it does not remove the variance, and it is worth remembering that on the days when a strong answer does not get you the offer.

Structure can turn into a script. The five fields are a checklist for what your answer must contain, not an order you announce out loud. Nobody should hear you say “and now, detection.” If it starts sounding recited, drop the framing and keep the content.

Some failures cannot be told. Confidential incidents, anything under legal review, anything where the honest account would expose a named colleague. You can abstract these — change the domain, remove the identifying detail, keep the shape and the numbers — but there is a real limit, and past that limit you should pick a different story rather than tell a hollow version of this one.

If you are early in your career, the scale will be small. That is fine, and interviewers calibrate for it. A failure with a cost of two days and one annoyed teammate, told with real specificity, beats a borrowed story about a large outage. Do not invent scale. Invented stories are recognisable because they have no boring details in them, and real ones always do.

Not every room is safe. Blameless culture is not universal, and there are interviewers who will hear ownership as weakness. You cannot fully protect against that, but you can notice it, because it is also information about the place you are considering joining.

One story is not enough, and one story told four times is worse. If the loop asks about failure, a mistake, a disagreement you lost, and a project that did not go well, and all four answers are the same incident, the notes will say so.

Frequently asked questions
How do I answer “tell me about a time you failed”?
Pick one failure you could have prevented, that cost something measurable, and that changed something outside you. Then tell it in five fields: the impact with numbers, the decision that was yours, how you found out and how long that took, what you did next including who you told, and what is different in the system today. Spoken, this takes two to three minutes.

Should I pick a technical failure or a people failure?
Either works, because the three selection tests do not care about the domain. The story has to be a decision you owned, it has to have a cost you can state, and something has to be different because of it. A personal failure still passes the third test if the result is a written agreement, a standing item in a one-to-one, or a decision record that someone other than you can see.

Why does my thoughtful, well-structured answer keep scoring as borderline?
Most likely because there is no person in it. Blameless postmortems train engineers to describe the failure and deliberately remove the individual, and that is correct during an incident. In an interview the individual is the variable being scored, so an answer written in postmortem language removes exactly what the interviewer needs. Keep the postmortem structure and put yourself back in.

What should I say when the interviewer asks “what would you do differently?”
Give something specific enough that it could be checked. “Communicate more and test more” scores as decorative. “Grep for every writer of a cache key prefix before changing its lease, and treat a shared key prefix as a shared API” scores as a real learning. This second question is where the score is set, so prepare the follow-ups rather than rehearsing the story you already know.

What if I am junior and my failure was small?
That is fine, and interviewers calibrate for it. A failure that cost two days and one annoyed teammate, told with real specificity, beats a borrowed story about a large outage. Do not invent scale. Invented stories are recognisable because they contain no boring details, and real ones always do. Ownership over a small decision is still ownership.

What if nothing actually changed after the failure?
Say so, and say what you would put in place now. An honest “we shipped the fix and never did the systemic work, and I would push harder for it today” scores better than an invented improvement, because interviewers have heard many invented improvements and those are always suspiciously complete. A failure with no residue at all is usually a sign you should choose a different story.

Key takeaways
“Tell me about a time you failed” measures whether you can describe a decision you owned in enough detail to be scored, not whether you have failed.
One question covers four rubric columns at once: ownership, self-awareness, judgement under uncertainty, and whether being wrong changed anything.
Blameless postmortem language removes the person, which is correct during an incident and costs you points in a behavioural interview.
A story is worth telling only if you could have decided differently, it cost something measurable, and something is different today because of it.
The five fields of the Postmortem Answer are impact, your line, detection, correction, and the change that outlived it.
Your score is set by the follow-up questions, so prepare the five probes rather than rehearsing the story itself.
Structured interviews have a mean validity of about .42 with an 80% credibility interval from roughly .18 to .66, so a strong answer improves your odds without removing the variance.