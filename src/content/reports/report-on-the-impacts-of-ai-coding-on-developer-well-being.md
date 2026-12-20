---
authors: ['miranda']
category: 'maintainer-well-being'
title: "Report on the Impacts of AI Coding on Developer Well-Being"
date: "2026-12-30"
description: "An analysis of nearly 1,000 developers' thoughts and feelings on how AI coding is affecting their mental health and well-being."
featured: true
featuredOnHomepage: true
hidden: true
useToc: true
---

<h2 id="introduction" class="visually-hidden">Introduction</h2>

This report is a summary of developers’ testimony on the impact of AI coding on their mental well-being, and what needs to be done differently to protect it.

More and more developers are using AI in their work. A recent survey by [Devographics (2026)](https://state-of-devs-2026.onrender.com/en-US/ai/) found 65% of developers used AI to write upwards of half of their code. 10% used AI to write all of it.

This represents a huge transformation of working practices, with equally huge implications for developer well-being. And amidst excitement about AI’s capabilities, [many](https://news.ycombinator.com/item?id=50808749) [developers](https://isellsoap.net/articles/ai-made-me-quit-my-developer-career/) [are](https://evilmartians.com/chronicles/ai-assisted-engineers-are-burning-out-is-this-fine) [reporting](https://43081j.com/2026/08/humanity-in-open-source) decreases in job satisfaction, and increases in stress, anxiety, fatigue and burnout.

We cannot afford to ignore their testimony. Doing so puts developers at risk of enduring psychological harm. It undermines software teams and companies that rely on developers having the capacity to do good work in order to function. It increases the risk of unsafe and unreliable code making it into our digital infrastructure.

Concerned with the impact of AI coding on developer well-being, Scott Tolinski, co-host of popular web development podcast Syntax, ran an online survey on mental health and AI coding. This comprised scale questions on topics ranging from prompt addiction to impact on sleep. At the end of the survey was a free text box, simply labelled *'other thoughts (optional)'*.

Of the 3,593 developers that responded, 998 chose to leave their thoughts on AI coding and mental health, despite having no obligation to do so. AI coding is changing the nature of development work, and developers want to talk about it: the good, the bad, and the ugly.

For this report, I read and analysed every response, identifying seven areas in which AI coding is having an impact on developer well-being. In the results section, I discuss these areas in detail, alongside quotes from respondents and insights from occupational psychology and research on developer communities. The seven areas are as follows:

1. *[Feeling the pressure](#1-feeling-the-pressure):* the rise of AI coding has been accompanied by pressure to be more and more productive, putting developers at risk of stress and burnout
2. *[The changing nature of work](#2-the-changing-nature-of-work):* developers are spending less time writing code, and more time reviewing AI-generated code, which make work more fatiguing and less rewarding
3. *[The changing nature of free time](#3-the-changing-nature-of-free-time):* the feeling of possibility AI creates is leading developers to reframe free time as wasted time, making it hard to switch off
4. *[Identity, meaning and value](#4-identity-meaning-and-value):* developers’ identity is under threat; many fear losing their craft, their profession and their value to others
5. *[Working with less friction](#5-working-with-less-friction):* AI removes some of the friction associated with programming, with both positive and negative impacts on motivation and learning
6. *[Attention and focus](#6-attention-and-focus):* AI coding taxes developers’ attention and focus in new ways, creating a risk of ‘prompt addiction’ and ‘AI brainfry’
7. *[Instability and insecurity](#7-instability-and-insecurity):* the rise of AI coding has left developers feeling insecure about the job market, token prices, whether their bosses have lost sight of what is realistically achievable with AI, whether anyone understands their codebases anymore, and where their profession and society are headed

In the discussion section, I identify three pathways through which negative well-being impacts occurred: the interaction between AI and tech industry culture, the interaction between AI and the human mind, and the impact of AI on identity. I recommend strategies for reducing the negative impacts of AI coding in each of these areas.

<div class="alert">
   <h3>Acknowledgements</h3>

   <p>
      Many thanks to
      <a href="https://tolin.ski/" target="_blank">Scott Tolinski</a> of
      <a href="https://www.youtube.com/@syntaxfm" target="_blank">Syntax</a>,
      who created the survey and collected the data used in this research for his video
      <a href="https://www.youtube.com/watch?v=iPUn1Fnfn0k" target="_blank">‘Is AI Addictive’</a>.
      Without access to this data and the insightful conversation we had, this research would not have been possible. I
      would also like to thank
      <a href="https://fastwonder.com/" target="_blank">Dawn Foster</a> and
      <a href="https://mikemcquaid.com/" target="_blank">Mike McQuaid</a>
      for their editorial feedback, and
      <a href="https://vlad.website" target="_blank">Vlad Miricioiu</a>,
      who not only helped edit and prepare the report for publication, but also supported me tirelessly throughout
      writing it so I did not burn myself out in the process.
      This research was funded by
      <a href="https://sentry.io/welcome/" target="_blank">Sentry</a>
      as part of their
      <a href="https://opensourcepledge.com/" target="_blank">Open Source Pledge</a>
      initiative, to whom I am deeply grateful.
   </p>
</div>

---

## Methodology

### Data

The data analysed in this report come from a survey promoted to people working in software development through Syntax and Scott Tolinski’s social media channels between the 31st July and the 28th August 2026\. While demographic information was not explicitly sought, some can be inferred. Syntax has a broad reach; at the time of the survey, their YouTube channel had half a million subscribers. They are US-based, web development-focussed, and their content is published in English. As such, survey respondents are likely to comprise mostly web developers working in the US and Western Europe. Respondents that volunteered information regarding their roles included junior developers, senior developers, engineers, designers, managers and leaders.

### Analysis

Responses were analysed using the framework method of thematic analysis. This entails first reading each response closely and sorting them according to the topics they describe, then analysing the responses in each topic area to look for underlying themes that characterise respondents' experiences. For an accessible, in-depth introduction to the framework method, see [Smith and Firth (2011)](https://link-gale-com.eux.idm.oclc.org/apps/doc/A248263371/AONE?u=googlescholar&sid=bookmark-AONE&xid=1079a3ca). This report discusses the main underlying themes identified in developers' responses using this method, giving examples from the dataset for each.

The analysis was conducted by Miranda Heath, a qualitative social science researcher with expertise in the field of mental health among software developers. The findings were presented and discussed at two developer community meetings to provide feedback on whether they fairly represented developers’ experiences and were not overly influenced by the preconceptions and assumptions of the researcher. Multiple community members remarked on how thoroughly they felt the research covered the range of experiences they have had following the rise of AI coding, and none raised any concerns.

---

## 1. Feeling the Pressure

Developers are feeling increased pressure, both to *use AI* at work, and to be *more productive* simply because AI assistance is available. This is fuelling stress, fatigue and anxiety.

### Pressure to use AI

Many respondents reported *explicit pressure* from management to use AI in their workflows, backed-up by measures like AI usage quotas and leaderboards.

> *‘I try heavily to avoid AI usage, but I am pressured daily to use it as part of every aspect of my job by peers and supervisors, and my company just rolled out a usage leaderboard, which has made things particularly acute’*

They also commonly felt *implicit pressure* to use AI — like they had little to no choice but to use AI, even without anyone explicitly telling them to do so. This was due to production speed and quantity expectations being unachievable *without* AI, peer pressure resulting from colleagues’ use of AI, and anxiety about being laid off for failing to keep up.

> *'It sucks. I miss coding. My leadership has not explicitly said that we have to use AI tools to write code, but everyone is doing it and you don't want to be producing less than others. I don't want to review AI slop by colleagues anymore. I don't want to work in tech anymore.'*

The **fear of missing out** or being left behind also left developers feeling *pressure to stay at the frontier* of developments in AI coding. Given the rapid pace at which the field changes, this was seen to be especially challenging, leading to exhaustion and anxiety and feelings of overwhelm.

> *'AI fatigue is real, I have been in the field for more than 25 years. And ever since AI became a big part of the industry, I've felt like I'm constantly trying to catch up.'*

Respondents who did not feel pressure to use AI at work tended to describe it more positively than those that did. The *freedom to explore* whether, how and how much to integrate AI into their workflows allowed them to identify ways of using AI that were exciting and useful to them, rather than fatiguing. This tracks with psychological research, which has long identified **agency** and **autonomy** as important factors in preventing stress and burnout at work ([Karasek, 1979](https://www-jstor-org.eux.idm.oclc.org/stable/2392498), [Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)).

> *'I work at a company and on a team that values quality contributions. Good handwritten code is 100% preferred over fast slop. That means I can use AI as a TOOL for research, troubleshooting, or tedious tasks instead of as the only way to move at the required speed. I'm fortunate in that way. ... For those that get pressured at work, it's gotta be the complete opposite experience.'*

### In the Grip of Productivity Culture

In economic terms, productivity refers to the ratio of goods or services produced to resources (time, people, money etc.) required to produce them. Developers’ responses painted a picture of an industry gripped by ‘**productivity culture**’, a culture fixated on increasing the volume of output (code, PRs, features etc.) an individual can produce in a given period of time.

Productivity, and whether or not AI had made them more productive, was one of the topics respondents talked about the most. Many described being able to *do more in the time available* with AI, moving forward with projects and ideas they previously could not make time for. This was one way in which AI could be a source of joy and renewed excitement in programming.

> *‘I'm 20 years into my career as a software engineer. I can make all of the changes that I never had time for before. There's a lot of joy in having a breadth of impact.’*

However, many saw their AI-enabled productivity gains as a double-edged sword, allowing them to produce more, but at the cost of feeling more tired and enjoying work less.

> *‘I think the fast pace of building took the joy of craftsmanship out of my activities. I don't feel I resent it because it allows me to build things I wouldn't have in the past. But I don't enjoy building as much as I used to.’*

Others felt apparent productivity gains with AI were somewhat illusory, offset by problems further down the line. For example, some described how, the more heavily AI is used in production, the less familiar developers are with the codebase. As a result, it takes longer to spot, diagnose and fix bugs and to  make critical decisions.

> *‘With AI involved in every corner of production, it's hard to keep track of what was done by who and how. You end up estranged from “your own work” if you are not careful. That lack of intimacy with the codebase can add real delays when you need to make critical decisions because you'd have to catch yourself up. A lot of people might then ask AI to help catch them up, and once again, you'd only think you know, not gained any real intimacy with the code, and end up in the same boat later. Instant temporary solution at best.’*

This left some developers feeling like their work is ineffectual. This has implications both for developer well-being: *feeling ineffective or incompetent* at work can contribute to burnout ([Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)).

> *‘It's just not quite the same anymore. A different kind of grind that's relentless. You build more yet somehow feel like you're getting less done.’*

### Pressure to be Productive

As well as feeling the pressure to use AI, developers also reported being under increased pressure to produce more, at greater speeds, simply because AI is available to help them do so. This raises the possibility that productivity gains associated with AI are not merely to do with the technology itself, but also with *how much harder management expects developers to work* in the post-AI world.

> *'...my job is certainly significantly more stressful than it was before. I am able to get things done faster, but the baseline expectation is so much higher now that it just means I'm so much more busy now than I was initially and I think the quality of the code I'm shipping is lower due to not being able to review code sufficiently.'*

Some described how their teams were downsized with the introduction of AI, leaving them personally responsible for more work across more domains, often for the same pay as before.

> *'My entire team got laid off in a restructuring this February. I am now doing the work that used to take a 7-person team to finish. Crazy thing is that I am able to finish the tasks in even a short time compared to a year ago when I had support from the team, yet my energy level is never the same. Decided to quit the job and take a reset.'*

Many cited the speed and volume at which their managers now expect them to ship as a big source of stress, misery and burnout. This tracks with a recent study of developer well-being: Devographics’ [State of Devs (2026)](https://state-of-devs-2026.onrender.com/en-US/workplace/#workplace_difficulties) survey found poor management and company culture to be major sources of unhappiness at work. It also tracks with psychological research: there is a well-established link between heavy and unrealistic job demands and burnout ([Demerouti et al., 2001](https://doi.apa.org/doi/10.1037/0021-9010.86.3.499), [Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)).

> *‘Unrealistic expectations driven down from executives, fuelled by the hype around AI, have pushed many people toward burnout as they try to live up to those expectations. In a way, it's almost making AI appear as capable as the hype suggests* — *not because AI itself is delivering everything that was promised, but because engineers are working themselves to exhaustion to deliver at the pace executives now expect.’*

Increased expectations of productivity often led respondents to compare their own performance to that of their peers. Fearing others are achieving more with AI, some respondents described working longer hours, and struggling with feelings of **imposter syndrome** and **low self-esteem**.

> *'It's the work pressure for me. I feel as if the company is expecting about triple my normal output. It's increasing my impostor syndrome because it seems as if my team is able to build faster but I need to work weekends to keep up.'*

### Role Conflict

Developers explained how it can be difficult to maintain expected quality standards given the speeds at which they are required to deliver, leaving them struggling to relax and feeling they might have missed issues in their code that they will get in trouble for later.

> *‘Lately, because of pressure from management to just use AI and get things done fast, I have been increasingly just accepting LLM generated and LGTM PR reviews. The worst parts are the production bugs and getting blamed by management saying I am still responsible. The ironic catch 22 that it brings and that everyone sees except my employer is affecting my mental health. I don’t eat, can't sleep, constantly worrying about prod bugs.’*

A major source of burnout is **role conflict**: when job demands that have to be met are at odds with one another ([Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)). Developers who are under pressure to both produce at speed and maintain code quality are being given conflicting demands, and are therefore at risk of burning out.

### AI Buck-Passing

AI-fuelled productivity culture seemed to be giving rise to a workplace dynamic of **AI buck-passing**. Respondents described their colleagues producing more and more agentic output, and checking this output less and less. This left the people who care the most about code quality — or who were the most likely to be held accountable for it — to bear the burden of reviewing the large volumes of declining quality code their colleagues generate.

> *‘From other engineers I've talked with including myself. I find there is more of a burden on engineers who care about quality and have high standards for the software they ship. For those that treat software as just a 9-5 I've noticed they put up a lot more PRs (a lot of the time without ever reviewing the work) then it falls on us engineers who care about quality to review this work therefore spending a lot more time code reviewing. Unfortunately a lot of the time this code gets through the PR process and makes it into production and because the engineers have no context of how the code works and the design/architecture of the system they've built is often poor because this step was skipped then when it comes time to extend on it it increases the mental overhead.’*

The well-being of the people left holding the code review bag is at risk. *Heavy responsibility*, especially over factors that are not entirely within your control, contribute to stress and burnout ([Demerouti et al., 2001](https://doi.apa.org/doi/10.1037/0021-9010.86.3.499), [Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)).

---

## 2. The Changing Nature of Work

Another big topic was how AI is changing the nature of development work. Respondents noted that they are now spending many more hours each working day reviewing code generated by agents, and fewer hours writing code themselves. This tracks with findings from Devographics’ [State of Devs (2026)](https://state-of-devs-2026.onrender.com/en-US/ai/) survey, which found that roughly a third of developers use AI to generate more than half of their code, and 1 in 10 use AI to generate all of it.

> *'I wonder whether the biggest shift isn't coding speed, but how much time we now spend designing systems and reviewing AI-generated work instead of writing code ourselves'*

### I'm Tired, Boss

This change was often associated with a feeling that work is more fatiguing than it used to be. Respondents described how reading and reviewing AI-generated code, issues and documentation can take extra effort, time and willpower. Agents' output is often verbose, and this verbosity can conceal hard to spot problems. This is corroborated by a recent survey commissioned by [Sourcegraph (2026)](https://sourcegraph.com/resources/whitepapers/big-code-report-2026), in which 60% of the people working in development they surveyed reported that AI-generated output needs significant human rework before it ships.

> *'PRs these days are 2000 lines and comments and descriptions are so verbose and there's an expectation to review them even with very less context as everyone is moving so fast. ... I am so exhausted even if I haven't written any code or actually debugged something, AI does it all. Everyone keeps talking about this and yet everyone feels the need to keep pushing through because the other option would be to lose the job. It's a very scary situation.'*

Diagnosing and fixing these problems might entail retroactively figuring out what the agent did and why, which can be unclear and time-consuming. This is also tracks with [Sourcegraph’s (2026)](https://sourcegraph.com/resources/whitepapers/big-code-report-2026) survey: 65% of respondents said their teams spend more than a quarter of their time trying to understand existing code now that so much of it is generated by agents.

> *'The code they write is ridiculously bad most of the time and the codebase can quickly become a black box. If you need to fix something an AI agent made in a day, you would have to learn everything it did and why, so it's easier to just ask the AI agent to fix it, and so you continue the loop where nobody wants to touch that code ever again. Thinking and reviewing are more mentally demanding than implementing and writing code. So for me this is the embodiment of hell and suffering, I really wish it could just disappear.'*

On top of this, because AI makes it possible to open issues and PRs faster than ever before, and because its rise has been accompanied by a pressure to produce more, faster, developers are now expected to review *greater volumes* of code each working day than they used to.

> *‘I burned out since my employer forced the use of AI. I can't get in flow state, tons of technical documents and PRs are created everyday with AI and you can't keep up, at this point I'm rubber stamping my way through between Claude output and PRs reviews like a zombie’*

Accompanying this shift from writing to reviewing code, developers talked about how their work now involves more *managing, architecting, and overseeing the creation of code* than it used to. They also noted working across more and less familiar domains than they used to. Developers who enjoy bigger-picture, system-level thinking seemed the most able to navigate this change, and to find enjoyment in this new approach to working.

> *‘AI coding has me more excited about software development than ever. I have become more of a generalist architect with my day to day shifting towards being a systems designer rather than my old role as a frontend code specialist….’*

However, developers who enjoy creating, problem-solving and close proximity to the code often resented it, and found work *more superficial*, *less rewarding* and *less intellectually stimulating* than it used to be.

> *‘AI, which is mandatory to use for me as I'd otherwise fall into the 'low performer' category, took away what made my job enjoyable in the first place. I get more done, even produce less bugs, but my job turned from problem solving to relaying instructions.’*

Developers often talked about how these shifts towards reviewing and architecting meant they were spending more of their working day making *critical decisions*, which can be mentally draining, and less of it in a **flow state**, which can be energising. This further added to the feeling that development work is more fatiguing than it used to be before the explosion in AI usage. _(For more on the impact of AI coding on flow, see [section 6](#cognitive-overload).)_

> '*... the whole job is now judgment. You are paid to judge what needs to be done and is it done correctly? And that was the hardest part of the job and you used to do it maybe twice a week. Now it's like three, four times a day I'm doing the hardest part of the job. And it's so tiring…'*

Taken together, many developers are finding their workloads are *heavier, more tiring and less rewarding* than they used to be.

> *'AI has increased the amount of code that can be produced in a short amount of time, which adds to the burden of PR code reviews. That was never the part of the job I particularly enjoyed anyway but now it makes it even worse. I've also found colleagues generating big technical documents or PR descriptions which sound very AI generated, adding to the review burden. With some people it also feels like you're essentially prompting their AI, where you give some feedback, they paste it into their chat and then copy and paste the AI response back to you, which isn't very enjoyable to work with.'*

When the demands of work are greater than the rewards associated with it in this way, the risk of burnout is greater ([Demerouti et al., 2001](https://doi.apa.org/doi/10.1037/0021-9010.86.3.499), [Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)).

### 'Babysitting Idiots'

Another change in the nature of development work was that respondents described spending less time interacting directly with human colleagues and more time interacting with agents — both directing their own, and responding to the output of others'. These interactions were often experienced as *frustrating* and draining.

> *'I get furious, irritated, disappointed in sessions with AI like I've never been with any colleagues for 26 years' professional life. The emotional rollercoaster in the world of product development with AI is draining, my emotional swings from excitement to feeling I want to throw the computer out the window or smash the keyboard is unprecedented in my life.'*

Existing research has shown frustration to be a common emotion when using agents for software development, especially when they produce flawed or incorrect output ('hallucinate') or fail to follow developers' stated preferences ([Montes & Khojah, 2025](https://dl.acm.org/doi/10.1145/3756681.3756951)). These were also common sources of AI frustration among the respondents in our study. Respondents were additionally frustrated by agents' apparent dishonesty, their sycophantic tone and how difficult it can be understanding their output.

> *‘The agent not following instructions, forgetting things and lying is a drain*  — *even more when people online tell you there's a magic prompt to solve this (there is not)'*

Part of the experience of AI frustration seemed to stem from the fact that communication with agents takes place through natural language. This makes working with agents feel a bit like working with a human colleague, but one that routinely violates expectations of how a colleague should behave: lying, ignoring specific instructions, failing to retain information that has been given repeatedly, all while cheerfully acting like nothing is wrong. Respondents variously described their agents as *untrustworthy, disappointing, stupid, manipulative and sycophantic*. They personified them, at best, as talented but inexperienced junior developers with blind spots, at worst, as accident prone children in need of babysitting.

> *'My stress levels are through the roof all the time because AI pretends it knows what it’s doing but it's just constantly lying. I want it to be good so badly it hurts, but it’s worse than a junior dev as they will at least ask for help. I truly worry AI is going to lead me to a heart attack, I recently had to up my blood pressure meds and I am sure it’s related.'*

Unable to fully trust their new agentic colleagues, respondents described having to expend extra time and energy closely supervising, interrogating and correcting their output. They also discussed their attempts to address the problem by contriving *ways of working with agents* that minimise the likelihood of them producing problematic output.

> *'I tried letting the LLM steer, that only caused frustration. Now I'm much more focused on understanding the core concepts and design. The LLM is now my translator, it knows the coding language better, I know better to steer the direction.'*

Many developers found this change in the nature of work, from collaborating with trusted human colleagues to closely managing unpredictable agents, deeply unrewarding.

> *'The nature of "work" has changed from something akin to an artisan task, to babysitting idiots and constantly fixing mistakes made by a machine'*

Additionally, some respondents felt AI is eroding their *connection to their human colleagues*, leaving them feeling lonely and like a meaningful part of their work is vanishing. This was partly attributed to the ease of reaching for your agent when you are struggling rather than puzzling it out with your coworkers, and partly to coworkers increasingly using agents to do their communication for them, writing not only PRs but also issue discussions, emails, and even performance reviews.

> *'I'm starting to despise my teammates and colleagues for being a meat proxy for Claude in every interaction that I have with them. AI has single handed removed the joy of my work and I don't know what to do anymore'*

We are social beings, and collaborating with, learning from and teaching others can be a source of joy and purpose in our work. Devographics [State of Devs (2026)](https://state-of-devs-2026.onrender.com/en-US/workplace/#job_happiness) report found that relationships with colleagues is one of the things most developers enjoy about their work. If the proliferation of AI is undermining these relationships, developers may enjoy their work less, find it less energising, and be at greater risk of burnout.

---

## 3. The Changing Nature of Free Time

Philosopher Theodor Adorno noted that the concepts of free time and work are inextricably linked, since we define one in opposition to the other ([Adorno, 1991/1977](https://xenopraxis.net/readings/adorno_freetime.pdf)). Perhaps this is why the rise of AI coding not only brought about changes to the nature of work, but also to how developers think about and utilise their free time, in many cases making it harder to switch off and relax.

### The Tyranny of Possibility

The pressure respondents felt to be more productive with AI did not come just from management. Respondents also reported feeling a kind of internally generated pressure to produce more, *simply because AI makes it possible to do so*.

AI was sometimes likened to a superpower, enabling developers to do things they previously lacked the time and cross-domain expertise to do on their own. However, this expanded horizon of possibility had a darker side. Under the influence of a culture that valourises production speed and profit, respondents often described feeling that if they *can* do more in the time available thanks to AI, then they *should*. As one respondent put it, *'If my agents aren't running I'm wasting time'*, and time, after all, is money. Further, some felt that if they don’t make efficient use of the possibilities created by AI, someone else will, leaving them anxious about falling behind or **missing out**.

Feeling increasingly like downtime is unproductive and unprofitable, some respondents *struggled to switch off*, running agents on the backseat of their cars while driving home, on their phones after work, and throughout the night —  even waking in the middle of the night to check on their progress.

> ‘*Due to demanding job and family with kids I have limited time* — *but I use it all to do something* — *even when I drive to work, my laptop is open and some agents are running in the background ... This feeling of being able to build without the need to convince or motivate somebody to help me, and at the same time almost immediately see results and do corrections, propels me to the next level. Sometimes I have strong FOMO that I don't do enough. Sometimes I am blaming myself that I did not have energy and went to sleep instead of burning the tokens to hit the usage limit before the next reset. Somehow we need to have self-regulation in order to stay sane. But knowing that some smart kids on the other side of the planet don't sleep while you do* — *this hyper competition* — *makes me sick’*

This anxiousness to continually exploit the possibilities offered by AI was heightened by the costs associated with using it. Several respondents talked about the phenomenon of '**token anxiety**', a preoccupation with making the most of token allocation and discounted model subscriptions while they are still available.

> *‘Desire to use unspent allocation otherwise it is wasted money and wasted potential’*

### More Free Time, or Less?

Technological advancement and automation has long carried with it the promise of greater leisure time. In line with this promise, some respondents felt they had *more free time* to spend on their own projects and with family and friends now they can offload tasks to AI.

> '*A positive is that I can now use AI to earn twice as much, in half the time. I've picked up several new hobbies and spend more time with family, sleep better and generally have more energy.'*

On the other hand, many described feeling too *fatigued* after a day spent wrangling agents and working with AI generated code to find the energy to engage in their own projects or leisure activities they previously enjoyed.

> *'Since I've had to start using it for coding, I told myself I'd just clock in, do what they are paying me to do, then clock out at the end of the day and work on my own projects without AI. But now I'm feeling so burnt out at the end of the day, I don't have any desire to work on my personal projects anymore either.'*

Additionally, several respondents (particularly junior developers) reported finding it hard to learn on the job when they are expected to use AI heavily and ship quickly. This left them having to *use their free time to learn* and stay competitive in an increasingly precarious job market. _(For more effects of AI coding on learning, see [section 5](#5-working-with-less-friction).)_

> *'The big one for me was the whole "if you don't learn it you'll be left behind" narrative. Instead of up-skilling at my own pace (which fit around the shifting context of home/family life), I suddenly found myself having to learn on top of work and family. Because if I didn't learn I wouldn't have the work. It's fuckin' bonkers.'*

### The Puzzle of Agent Downtime

Another interesting way in which AI was changing how developers relate to downtime was the question of *what to do while their agents are running*.

Sometimes driven by boredom, sometimes by the guilt of sitting idle on the clock, developers described juggling *multiple tasks with multiple agents* in parallel. Multitasking and **task switching** creates mental strain, and this kind of workflow often left developers feeling drained. _(For more on the cognitive effects of multitasking with AI, see [section 6](#multitasking-and-task-switching).)_

Respondents with greater freedom over how, where and when they work seemed better able to make use of the time it takes for their agents to finish running. While office-based developers found themselves juggling more agents than they could effectively supervise, or idly scrolling social media, two home-based developers described using this time to finish household chores so they could properly relax and reset after work.

> *'...I use agentic coding to keep things getting done while I deal with life logistical items like washing dishes, laundry, etc.'*

Respondents' struggles with how to effectively use agent downtime raises an interesting question: is the stop-start nature of agentic coding a bad fit for traditional models of office-based shift work? Would freedom over when and where to work help developers make healthier use of their downtime? In turn, would this help them to engage more effectively when at work?

---

## 4. Identity, Meaning and Value

### AI Identity Threat

The changes to the nature of development work and the expectations associated with the role brought about by AI left many respondents feeling like they are *losing their craft*, watching it transform into something unrecognisable, less enjoyable and less personally meaningful.

> *'Coding was my little temple for 15 years and AI took this place. And I'm happy for all the side projects that can be finished and I'm sad that this short term dopamine will affect my expertise and the pleasure I had. I'm the craftsman you put in a line assembly. It's not how you would do it, but it works and people are buying way more than when you were the pilot.'*

Some found this change profoundly sad, describing it in terms of *loss, grief and mourning*; this particularly seemed to be the case for developers that value close proximity to, and intimate knowledge of, the code.

> *‘AI has killed the love of what I do. I think those who only wanted to solve a business or product problem and saw coding as a required evil, don't feel this pain. However, I loved writing code as a craft, adding a new feature easily because my tests were well written … The feeling of just writing some nice code that works. It's just gone now. Even though I have refused to pay for AI for my personal projects. I feel like I'm wasting time hand writing the code. I have lost a craft, and doing that craft feels pointless.'*

Our work is often bound up with our *identity*; think how often we arrive at the question *‘what do you do for a living?’* in conversation with strangers. Identities are also a source of *meaning*: identifying as a developer entails a conceptualisation of *what it means to be* a developer [(Petriglieri, 2011](https://www.jstor.org/stable/41318089?seq=1)). The feeling that their craft and their profession had been transformed left some respondents reappraising what it means to be a developer and whether they still identify with the role.

> *'Going through a complete identity crisis at the moment. Writing software gave me satisfaction and formed part of my identity as an engineer. That has now gone and I am wondering what the future holds.'*

This matches a phenomenon in the field of occupational psychology known as **identity threat**. Identity threat is defined as a perceived risk of harm to the *value, meanings, or enactment* of one's identity ([Petriglieri, ibid.](https://www.jstor.org/stable/41318089?seq=1)). Respondents identified the rise of AI coding as a potential threat to each of these three factors. They feared AI undermining the *value of their skills*, creating the impression that anyone with an agent can do the work that they do.

> *‘I feel like both my coding and my creative skills have been devalued to 5% of the original value, what I could do before seemed like magic to most people, now anyone can do 95% of what I can do.'*

They felt aspects of *what it means to be a developer* — someone who writes and understands code — were being erased.

> *'I don't have time to understand my projects anymore. As a programmer I believe my job is to understand the logic and build on it, but being forced by schedules to move faster than I can grasp destroys the whole identity of the job.'*

Finally, many feared *losing their developer jobs altogether* as companies increase lay-offs and decrease new hires in anticipation that AI will enable them to do the same amount of work with fewer employees.

> *‘My answers made it seem like it's not affecting my mental health a lot, but I am constantly worried about being replaced because AI is improving at doing everything I have to offer faster than I am able to learn new things to gain an edge over it.’*

[Mirbabaie et al., (2022)](https://link-springer-com.eux.idm.oclc.org/content/pdf/10.1007/s12525-021-00496-x.pdf) found multiple links between AI and identity threat among IT workers. Our report corroborates and extends this by indicating that AI identity threat is prevalent among software developers and engineers.

Unresolved identity threat has consequences for mental well-being. It can cause *psychological distress*, undermine *self-esteem*, and lead to people *leaving their profession* ([Petriglieri, 2011](https://www.jstor.org/stable/41318089?seq=1)). This was evident in many developers’ responses.

> *'This has been a nightmare. It is increasing my impostor syndrome to unimaginable limits, while I am pushing myself to do more and more and more. It's scaring me and I don't have an identity in anything I am doing. I am no longer anything. If I am fired, I am done. I don't even remember what I used to be good at.'*

Furthermore, the more strongly one identifies with the threatened role, the more likely they are to experience these negative effects ([Petriglieri, ibid.](https://www.jstor.org/stable/41318089?seq=1)). AI identity threat left respondents who reported caring deeply about the craft of programming feeling devalued, demotivated, questioning their worth to others and wondering whether they want to continue working in software in the future. This seemed to be particularly acute among participants who identified as **autistic**, and described programming as a special interest or an important way in which they can be valuable to others without requiring strong social skills.

> *‘...There are many ways to contribute to somebody's life … Like "being present", "being emotionally supportive", "being a good person to somebody". Everything of which spins around the skills I don't have. Social fucking skills. Coding is the only thing I have. I sit in my room, never leave, scared and have no idea about how to talk to people and make contributions into society. ... I have no way to connect with people as everybody else does. Coding is my special interest and I genuinely saw myself doing it all my life to achieve everything else. To be of use to society. But if it's taken away, what's left?'*

### Diminishing Pride

Alongside feeling AI is a threat to their identity as developers, some respondents also expressed that they *identify less with their work* when AI is involved in creating it. They described feeling a diminished sense of ownership over their code. This, in turn, diminished their feelings of accomplishment, pride in their work, and the extent to which they felt their work to be representative of their capabilities as a developer.

> *‘This craft that I spent years learning, honing, mastering is slipping through my fingers. It’s like sitting in front of a block of marble instructing a sculptor with my hands tied behind my back, understanding that technically nothing would have been created without my input but that I didn’t **really** do it. It wasn’t **really** me, and it would almost be hubristic and inappropriate to derive any sense of achievement from the end result.’*

Some felt this way despite being capable of more technical work with AI than without.

> *'I miss coding. I miss the rush of solving a problem. I like that more technical ability is within my reach, but is it really "my' reach?'*

Respondents also described *caring less* about AI-generated code and feeling *less attached* to it — both their own, and that created by others. Two respondents likened it to plastic: cheap to mass produce, comparably low quality, disposable, and with lasting effects on the environment.

> *‘Knowing that AI coded something significantly reduces the perceived value of the code. It's like a throwaway cheap plastic toy instead of the wooden cow that grandfather made where you glue the legs back on for the 10th time because you care about it* — *equivalent of code handwritten in the zone.’*

This decline in care was often accompanied by a feeling of apathy or disinterest in work.

> *'I find coding to be far more enjoyable if I don't involve AI and find myself feeling very apathetic toward projects with code produced/written by AI.'*

This could have knock-on effects for both developer well-being and performance. Several studies show a link between finding work mundane, unhappiness and decreased performance among software developers ([Graziotin et al., 2017](https://dl-acm-org.eux.idm.oclc.org/doi/10.1145/3084226.3084242); [Graziotin et al., 2015](https://peerj.com/articles/cs-18/), [Khan et al., 2011](https://link.springer.com/article/10.1007/s10111-010-0164-1)).

### Value Shift in the Tech Industry

Some respondents felt AI is accelerating a *shift in tech industry values*: away from collaboration, quality and craftsmanship, and towards production speed and profit. As one developer put it, their work no longer feels like engineering, but *‘the worst parts of startup culture amplified to the limit’*. Not only is this putting developers under pressure to be ever more productive, fuelling stress and burnout (see [section 1](#pressure-to-be-productive)), it is also leaving some developers questioning whether their values still align with those of their profession.

> *‘Today I do not recognize the tech community anymore. Everywhere I look, it's been invaded by people obsessed with the business product side of technology, always looking to "ship" the next useless hype that will allow them to exit. I know there are still good folks out there, but it's getting harder to find them, and many of the ones I knew are falling into this trap. ... I'll be signing off soon ... I'll grieve the loss of something beautiful for a while, but I'm also hopeful about my future away from tech.'*

If AI is widening the gulf between the values of the tech industry, and the values of the people it employs, this is bad news for developer well-being. Psychological research has shown that **value misalignment** — when one's values are at odds with those of their employer — can make work feel less meaningful, leading to cynicism, indifference and decreased feelings of accomplishment. It can also be a source of workplace conflict. These factors all make work more exhausting, increasing the risk of stress and burnout ([Hossli et al., 2024](https://www.ssoar.info/ssoar/bitstream/handle/document/108559/ssoar-2025-3-hossli_et_al-On_the_importance_of_congruence.pdf?sequence=1), [Leiter and Maslach, 1999](https://pubmed.ncbi.nlm.nih.gov/10621016/); [Mehjabin et al, 2026](https://arxiv.org/html/2609.19556v1#S3)).

Additionally, the more *idealistic* one is, the greater the negative impact of value misalignment ([Leiter and Maslach, ibid.](https://pubmed.ncbi.nlm.nih.gov/10621016/)). This was also observable in our dataset; people who had strong ideals regarding code quality and the human value of their contributions were powerfully affected by this perceived shift in industry values.

> *'...How can I share my excitement with people and say now "look at what I've built\!\! Isn't it beautiful?" about the thing I only barely participated in creation of? … How can I share something with people and ask them to give their attention to something of mine? When I have not even a faintest idea how it's working under the hood? What does it mean to create if creation doesn't imply effort anymore? Realistically everything just becomes about consumption and ownership. like "how can I own more? Who can own more projects? Who owns more resources?" These are the values now. How do I live with that?'*

If AI is accelerating a culture shift in tech work towards quick profit rather than human value, the industry may be at risk of driving away some of its most idealistic and conscientious programmers.

---

## 5. Working With Less Friction

Respondents reported that AI removed some of the *friction* associated with writing and building things with code. It helped them circumvent gaps in their skills and knowledge. It enabled them to find answers quicker when they got stuck, without spending hours combing through documentation and forums. It also allowed them to automate tasks they found tedious. This had both positive and negative effects on motivation, joy and learning.

### Friction and Motivation

Removing these sources of friction left some participants feeling *more creative*, with more ideas for projects or the directions their projects could take.

> *'Soooo many ideas now pop into my head than before as the usual barriers aren't there. I'm loving the throughput and productivity though and enjoying coding way more'*

This was often accompanied by a feeling of *increased confidence, ambition and drive* to translate those ideas into reality, knowing an agent would be on hand if they ran into barriers.

> *'Agentic coding cured my video game addiction and helped me get started on a side project I'd been wanting to start for years.'*

By helping respondents move forward with more projects — and more ambitious projects — than before, AI could be a source of *renewed motivation and excitement* in programming among developers who felt they were stagnating.

For others, AI-driven decreases in friction were *demotivating*, and made work *less enjoyable*. More often than not, respondents felt like working with agents made it harder to get into a **flow state** — a state of total, energising and joyful absorption in a task, when intrinsic motivation is at its peak ([APA, n.d.](https://dictionary.apa.org/flow)). _(For more on the effects of AI coding on flow, see [section 6](#cognitive-overload).)_

They also reported feeling *apathetic* and *less like creating* when confronted with the thought that any idea they choose to work on could be executed by AI with less effort.

> *'AI has made it less fun. You don't create anymore, and you don't feel like creating, because an AI could do what you can in less than a second, so it's a waste of time to try and do it yourself'*

Some described how, with AI, work had ceased to be intrinsically motivating (*i.e., rewarding as an end in itself*) and that they were now only motivated by extrinsic factors, like making money and retaining the benefits that come with employment.

> *'I lost my spark, my passion, now it's just money, for however long I'll be able to do it.'*

This suggests that, for some developers, overcoming friction — solving problems and figuring out how to execute a vision — is part of what drives them to code. For others, friction is just a demotivating obstacle to getting things done.

In the psychological literature on motivation, a distinction is often made between **outcome-driven motivation** (when one is motivated by the outcome of their work) and **process-driven motivation** (when one finds the work process itself motivating) ([Touré-Tillery & Fischbach, 2014](https://compass-onlinelibrary-wiley-com.eux.idm.oclc.org/doi/epdf/10.1111/spc3.12110)). By removing some of the friction associated with programming, AI seemed to *decrease* motivation and enjoyment among process-driven developers, who relish immersion in the code and the intellectual challenges of working with it.

> *‘I feel demotivated to write and explore code, reason being, if AI can produce the same, if not better at times, what’s the point of learning and then come up with a novel cool out of the box solution hiding in plain sight? I feel AI has sucked the joy out of programming, the very reason I started with this profession. People said pre-AI, work with what you love and you will never find it a chore, but this doesn't hold for programming as of today for me. People counter the above saying that with AI we can build a lot of things but BUILDING is the end goal, how we build and get there was the fun and it's sadly GONE.’*

However, it sometimes seemed to *increase* motivation and enjoyment among outcome-driven developers, who find joy in seeing their ideas come to life.

> *'I'm more of a software architect and was slowed down by my ability to write code that matched my kernel ideas. I'm loving the freedom of not worrying about the curly branches and being able to focus on the beauty in my kernel design \- realizing the concepts, implementing the abstractions, to make a clean engine.'*

This suggests work in the post-AI era is more draining for process-driven developers, putting them at greater risk of burnout. Process-driven developers may also be at greater risk of the negative psychological effects of **identity threat** when encouraged to let AI take over the code writing process in which they find value and meaning.
_(For more on AI identity threat, see [section 4](#ai-identity-threat).)_

### Friction and Learning

Removing friction also had both positive and negative effects on learning and skill development. Some developers talked about how much more they were able to learn thanks to AI, and how *empowering* this could feel.

> *‘I feel both exhausted and happier. I have learned so much. I'm not a dev, but in a matter of weeks I've learnt about Git, GitHub, node, react, squad, design engineering and so much more. I'm not becoming an expert of course, but I feel so empowered that it's worth the few hours of sleep I lost. This gives me so many tools to realize visions of product, tools, news uses or even the way I see the future\!’*

This was often credited to AI making it quicker and easier to find relevant information and providing a conversation partner that is always available to answer questions, rather than having to fight through forums and patchy documentation.

> *'Never expected my daily job to change so drastically. But I enjoy it. The getting-stuck at a stupid mistake or the long searches for obscure answers are gone. And that was never the nicest part about coding. I learn more, quicker, and am more goal oriented. Tech debt finally gets picked up at a serious pace.'*

However, there was a sense among respondents that, while AI could help them develop a broader skillset and feel more confident working across unfamiliar domains, their learning was somewhat *superficial*, lacking in depth.

> *'Picking up a lot more "skill areas" than I would've in the past e.g. as a mobile engineer I deal now with terraform, databases, cloud, web, high level system architecture. However, it doesn't mean I would be able to design system like these myself.'*

The majority of respondents who discussed the impact of AI on learning felt it was having a negative impact on their hand-coding skills. This was partly because pressure to be productive with AI led to them *working too fast*, across too many topic areas, to acquire in-depth understanding.

> *'I feel that I'm not learning just executing but I can't stop because we don't have time for it'*

Another contributing factor was that, given AI's capabilities, respondents were unsure *which skills were still valuable* to put time into learning,

> *'AI has made developers more interchangeable and has made it easier for companies to replace us. I'm no longer as inclined to master a subject completely.'*

But most of all, respondents felt they were losing their skills because AI keeps them at arms' distance from the code. Less proximity to the code made it harder to build a mental model of the codebase. Less time writing code led to a decay in hand-coding skills. In short, they described *losing the skills they did not use*.

> *'I can feel my skills atrophy the more I use AI. I have to refresh my memory much more frequently and I feel just overall less aware of the state of any of my projects because of it. I don't look forward to work and I'm considering walking away after 20 years in the profession.'*

Moreover, using AI more made respondents less tolerant of the friction of getting stuck, or running up against the boundaries of their understanding. They described a creeping temptation to reach for AI instead of taking the time to work out the information they were missing, and a sense they were 'becoming lazy'.

> *'AI is making me lazy to the point that I don't even want to think about a solution and I just start prompting the problem to get the solution, even for easy things'*

Consequently, respondents reported feeling the rush of successful problem-solving less when working with AI. This made work less rewarding, and less likely to lead to feelings of accomplishment.

> *'I've been thinking about this for a while myself as a manager and how work \[can be\] motivating to people when they don't get the "I figured out the puzzle\!" dopamine hit we used to have. We definitely need studies on this.'*

This temptation to use AI to sidestep friction, instead of grappling with problems directly, could explain why developers felt their learning with AI was shallow. **Transformative learning** is learning that goes beyond surface-level memorisation of facts, allowing one to analyse and synthesise information to make complex decisions, or to think critically about existing practices and adapt them for new purposes ([Frenk et al., 2010](https://www-sciencedirect-com.eux.idm.oclc.org/science/article/pii/S0140673610618545)). Pedagogical research shows that friction,  including the negative emotions that result from struggling against your own ignorance — is necessary for transformative learning [(Neve et al., 2020](https://www-tandfonline-com.eux.idm.oclc.org/doi/pdf/10.1080/14739879.2020.1819170?needAccess=true)). In removing the friction of coding by hand, AI may also be removing the conditions that foster transformative learning, making it harder to develop into a truly exceptional and autonomous programmer.

The temptation to reach for an agent when stuck could also be reducing opportunities for developers to acquire **threshold concepts**. These are concepts that are troublesome to grasp, but when they are grasped, they irreversibly transform your understanding of a topic — like a missing piece of a puzzle that helps you connect the dots between the pieces of knowledge you already possess ([Meyer and Land, 2006](https://research-ebsco-com.eux.idm.oclc.org/c/ncuzv4/search/details/sgembv4fbj?request-context=plink&db=nlebk&db=nlabk)). Proposed examples in computer science include objection-orientation and pointer arithmetic in C ([Bousted et al., 2007](https://dl-acm-org.eux.idm.oclc.org/doi/pdf/10.1145/1227310.1227482); [McSkimming et al., 2023](https://ieeexplore-ieee-org.eux.idm.oclc.org/document/10343211)). Threshold concepts are associated with a rewarding 'ah-hah\!' moment where everything clicks. Respondents described experiencing this sensation less and less when working with agents instead of wrestling with troublesome problems directly. This raises the possibility that AI assistance disrupts the process of acquiring threshold concepts. Developers also found that it made work less rewarding, and less likely to lead to feelings of accomplishment.

> *'I've been thinking about this for a while myself as a manager and how work \[can be\] motivating to people when they don't get the "I figured out the puzzle\!" dopamine hit we used to have. We definitely need studies on this.'*

Feeling incompetent at work is a risk factor for burnout ([Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)), and developers who feel their learning is shallow, whose skills are decaying, or who rarely experience the confidence boost of problem-solving without AI as a crutch, may be especially vulnerable.

Aware of the risk of deskilling, many developers tried to find ways of working with AI that retain opportunities for learning. These clustered around using AI as a *tool for understanding* (e.g., using it for code review suggestions, having it explain the principles behind its output then implementing it yourself), and consciously *shaping AI tools* to suit your own purposes.

> *'One thing I spend time on these days is the meta-work* — *refining my strategy of working with AI to improve efficiency or proficiency ... I think that is part of what keeps us sharp and in control as top developers. Don't just use the tools, write the tools\!'*

Others were unconcerned about their AI use leading to a loss of hand-coding skills as they felt they were gaining skills in other areas like architecting, higher-level problem solving and managing.

> *'My coding skills are diminishing, but my problem solving and management skills are improving. I am okay with that, because coding was never my identity, problem solving was.'*

This could be a response to **AI identity threat**; these developers may be refocussing their identity on skills they believe will continue to be valued in the post-AI landscape.
_(For more on AI identity threat, see [section 4](#ai-identity-threat).)_

---

## 6. Attention and Focus

Another way that AI was affecting respondents psychologically was through its effects on attention. Respondents described AI capturing their attention, sucking them into prompt addiction; demanding too much of their attention, leading to fatigue; and fragmenting their attention, leaving them struggling to focus on a single task or see tasks through to completion.

### Prompt Addiction

The initial drive for Syntax's survey on AI coding and mental health was a concern that **prompting can feel addictive**. Respondents often described agents capturing their attention, making it an act of will to stop prompting.

> *'I find the process of agentic coding very addictive, I think if I didn't have my kids and wife to interrupt me I could lose myself in prompting all day and night'*

One reason for this seemed to be that AI makes it possible to build quickly, leading to a sense of *instant gratification*. Seeing ideas immediately come to life kept respondents prompting longer than they planned.

> *‘...Compare it to raking leaves. If you have a normal size rake and a large yard you'll do it section by section, maybe over a day or two. But AI is like having a giant rake which is so exciting that all you do is rake leaves into massive piles and you don't want to stop, so you rake the neighbors' yards and even the park down by the river, but by the time you're finished it's dark and the kids are in bed and dinner is cold and your wife is pissed off and on the phone to her mother.’*

Another reason respondents identified was the feeling that the desired output could always be one more well-structured prompt away. Prompting was often likened to a slot machine, and prompting like pulling the level again and again and hoping that, this time, you will hit the jackpot.

> *'It's just that the next idea, bug resolution, feature request is one more prompt away from getting solved, but then the agent doesn't one shot it and then you're stuck and prompt again, and again and again.'*

A longstanding and robust finding in behavioural psychology is that, if a behaviour leads to a rewarding outcome some, but not all of the time, *and* the likelihood of it leading to a rewarding outcome is variable, making it hard to predict, then we are more likely to repeat that behaviour. This phenomenon, known as the **variable ratio of reinforcement**, is exploited in slot machine design to make them more addicting. Similarly, slot machines are engineered to produce **near misses**, since there is evidence near misses encourage people to keep playing (e.g., [Barton et al., 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5663799/); [Palmer et al., 2024](https://psycnet.apa.org/fulltext/2024-81139-001.html)).

Developers' responses suggest that, owing to their stochastic nature, agents produce desired output unpredictably, and often produce output that is *nearly* good enough, but not quite there. If this is the case, then agents may be inadvertently reproducing the variable ratio of reinforcement and the **near miss effect**, making it hard to stop prompting. This could have negative consequences for developers' well-being: several respondents blamed the compulsion to keep prompting for them working longer hours, sleeping less, taking worse care of themselves, spending less time with their family, feeling more fatigued, and risking burnout.

> *‘I feel lucky that the increased use of AI in my workflow came along at a time when I was very aware of the importance of improving my work-life balance. I fear that if it had been available when I was earlier in my career and doing more late nights with strict deadlines I would have burned out big time.’*

Interestingly, a pattern could be discerned in some respondents' prompting behaviour. When they first started using AI, they felt a surge of excitement at the possibilities it could bring. During these early days and weeks, they *fell down the rabbit hole*, using AI heavily and spending long hours prompting — often at the expense of sleep. Some described their level of absorption in the tools as '**AI psychosis**' or 'AI mania', implying they believed their behaviour at this time to be irrational or against their best interests. This state would prove unsustainable, leading to burnout. After this they would go on to develop healthier, less addictive ways of working with AI, and more realistic expectations of its capabilities.

> *'I've seen impact on my sleep and had a burnout during initial exploration in Nov-Feb. But things are under control, I'm not getting a kick off slot machine anymore, it's just a tool now.'*

This suggests there is a period during initial adoption of AI tools where developers are at increased risk of prompt addiction, and all the negative consequences that come with being unable to will oneself to stop working.

### Cognitive Overload

Working with agents and reviewing agent-generated code can be extremely **cognitively demanding** (i.e., it uses a lot of the brain’s information processing capacity). Respondents described having to keep on top of more code than they could comfortably hold in their heads, heavily taxing their attentional resources.

> *'...the volume of code that goes through now is exponential and I have a hard time even holding the domain model and logic in my head anymore.'*

Additionally, several stated that they experience **flow** less when working with AI than when coding by hand. Flow is a state of total and joyful absorption and focus on a task ([APA, n.d.](https://dictionary.apa.org/flow)). Long hours spent in a flow state can feel energising. By contrast, respondents often felt long hours spent coding with agents was exhausting. Some attributed this reduction in flow to the time agents take to respond. Others blamed decreased immersion in the code itself.

> *'I think when I would hand-code 100%, the flow would be unmatched by my experiences with AI. Using AI means waiting for prompts, which breaks flow pretty fast.'*

Unlike machines, humans cannot keep processing information non-stop without tiring. Working at machine-pace, with large volumes of AI-generated code, across an increasingly broad array of topics, left respondents feeling a special kind of *fatigued*.

> *'The type of tired that I feel at the end of the day is different. I don't have a word or phrase for it, but I feel different after a day full of agentic coding vs. a day of coding on my own, or writing docs, or even being stuck in meetings which (since our company works remotely and are via screens are especially tiring for me). Part of it is feeling less able to make decisions, although that's not quite it. I also notice less motivation to read or watch educational or productive content and much more of a pull to pure entertainment in the evenings.'*

The sensation of cognitive overload associated with agentic coding is both common enough, and distinct enough from similar experiences, that it is spawning neologisms. One respondent referred to it as 'Claude brain'. Elsewhere in the tech world it has been labelled ‘vibe coding paralysis’ ([@francedot, 2026](https://x.com/francedot/status/2017858253439345092)), ‘AI burnout’ ([Chepurin & Turner, 2026](https://evilmartians.com/chronicles/ai-assisted-engineers-are-burning-out-is-this-fine)), and ‘**AI brainfry**’ ([Bedard et al., 2026](https://hbr.org/2026/03/when-using-ai-leads-to-brain-fry)).

### Multitasking and Task-Switching

With AI, respondents found themselves working on multiple tasks at the same time more often. This was partly due to the increased pressure to be productive with AI (see [section 1](#1-feeling-the-pressure)), and partly due to respondents trying to make the best use of the downtime while their agents are running (see [section 3](#3-the-changing-nature-of-free-time)). Working on multiple different projects in parallel can be excessively mentally taxing. Moreover, psychological research reliably indicates that switching between parallel tasks can make us slower, and more prone to mistakes ([APA, 2006](https://www.apa.org/topics/research/multitasking)). Respondents identified the challenge of multitasking — and task switching in particular — as contributing to **AI brainfry**.

> *'After 3-4 hours of running multiple agents, when I stop it feels like my brain is literally on fire. Like actually burning hot in a way I have never experienced. I am 100% 50/50 on if this will have negative long term effects, or if I will be sharp as a tack at 120 years old'*

### Easy to Start, Hard to Finish

Respondents discussed another interesting effect of AI on attention and focus; with AI, projects can feel easy to start, but hard to finish. Some described diminishing returns when using AI on a project, in which things progress rapidly at first, but the final hurdles take longer to surmount

> *'...what I didn't realize at first was that these results were subject to serious diminishing returns... meaning that at first it seems like AI had the potential to "accomplish great things quickly", but the truth is more like AI has the potential to "start great things quickly".'*

Others described losing focus as projects neared completion, struggling to know when to stop adding new features (since AI lowers the bar to doing so) and to instead sharpen existing ones, or move towards a release.

> *'It has enabled me to focus more on being an architect for my own projects and to try ideas out easily, but actually have resulted in me shipping less open source stuff as I feel less inclined to pull the trigger to release it, instead taking one more turn of review that gets an accidental additional feature in, and then tokens run out or one of my other agents takes my focus and I forget about the first one etc'*

### AI and ADHD

There was also interesting discussion among respondents with ADHD about how AI interacts with their condition. **ADHD** is associated with impairments in planning and attention. Some found that AI helped them organise and plan work better, for example, by helping them talk through the implications of their ideas before implementing them.

> *'Using AI has made it easier for my ADHD brain to keep track. More has to be written down. I'm forced to be more clear in my thinking before I start. I try more things before I implement a full solution'*

Others found it helped them put their plans into action by removing stumbling blocks that previously would have undermined their motivation.
_(For more on how AI can remove demotivating barriers, see [section 5](#friction-and-motivation).)_

> *'Personally, I find that AI helps me overcome ADHD. Roadblocks that would previously stop me dead in the tracks and kill all my motivation can now be bypassed.'*

However, still others found that AI coding interfaced badly with their ADHD. They reported struggles with directing attention, for example, getting overly fixated on prompting, or losing focus while attempting too many tasks at once.

> *'You can now code at the speed of thought* — *which is a bad thing, especially for people with ADHD who hyperfocus.'*

This suggests that AI can be a boon or a burden to developers who have difficulty focussing, such as those with ADHD. It may be helpful to use agents to assist with planning, organising and unsticking, but using multiple agents simultaneously could prove a hindrance. The tendency to hyperfocus could also pose an increased risk of prompt addiction.

---

## 7. Instability and Insecurity

Finally, one big theme running through developers' responses was that the arrival of AI has ushered in a period of great instability and uncertainty. While this instability could be exciting, bringing with it new possibilities, it was also a source of great insecurity, leaving respondents anxious about what will happen in the future, and whether they are prepared to cope with it.

### Job Insecurity

Many respondents associated the rise of AI coding with increased job insecurity. They described a constant background anxiety that AI will lead to layoffs, as companies come to believe they can get more work done with fewer employees if their employees use AI. This added to the feeling of increased pressure to be productive described in [section 1](#1-feeling-the-pressure), driving them to work harder and faster in order to avoid being next in line.

> *'I hate relying on AI so much, but I'm basically forced to use it or else I won't produce as much (or as quickly) at my day job. The company has done a couple layoff rounds this year, so I can't slow down without risking my employment.'*

Some feared being replaced — being made literally redundant by AI reaching a point where it is able to do whatever they can do, faster and cheaper. This seemed to contribute to the feeling of **identity threat** discussed in [section 4](#ai-identity-threat)., leaving respondents fearing their programming skills are of declining value, and that soon they may be unable to work as a developer at all.

> *'I am constantly worried about being replaced because AI is improving at doing everything I have to offer faster than I am able to learn new things to gain an edge over it.'*

Junior respondents in particular described struggling to skill up and demonstrate their value in the job market after leaving formal education. They attributed this to the expectation that they use AI at work, rather than engage directly with code or receive mentorship from their seniors.

> *'I'm a junior-mid level developer, and using AI for speed is really hindering my learning. I hate relying on AI so much, but I'm basically forced to use it or else I won't produce as much (or as quickly) at my day job. The company has done a couple layoff rounds this year, so I can't slow down without risking my employment. I'm spending more time outside of work to lock-in and learn at a more reasonable pace, but I feel like learning on the job is hard with how fast we move. My seniors are all too busy writing tech reviews and tackling their own tickets with multiple agents, and picking up the slack from recent layoffs to mentor me properly. It sucks being a junior right now, at least in a startup-type environment.'*

More seasoned developers were also affected by job insecurity fears, describing a reluctance to leave jobs they are unhappy with (often because of changes to their role brought about by AI), for fear of being unable to find a suitable alternative.

> *'Used to overall enjoy coding and my job. Now I hate it and dread going to work. Would seriously consider switching industries if I could find something that paid near the same'*

This suggests developers are becoming increasingly tolerant of working conditions they are unsatisfied with out of a fear that this is as good as it gets.

Several respondents reported having lost their job in AI-related layoffs. Others described struggling more to find work since the AI boom. Psychological research suggests unemployment increases the risk of mental health problems ([Sterud et al., 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12505101/)). Among respondents struggling to find work in the post-AI world, self-esteem and mental well-being was sometimes remarkably low; two even indicated they were having suicidal thoughts.

> *'I used to have a CV that got me instant calls back but now there's nothing. Adapt or die they say. How true that might be for me.'*

> *'you know what's worse than all this? Is looking at this from the outside, not having a job and seeing people get all this experience you don't have and feeling useless. Another level of burnout is when all you can think all day long is how to kill yourself while causing the least harm to the people you love. I know, I've done both.'*

Job insecurity can undermine people’s belief that their relationship with their employer is characterised by fair reciprocal exchange (e.g., that their time, effort and skills will be rewarded with career opportunities and a stable income). This feeling of being treated unfairly increases the risk of burnout ([Maslach & Schaufeli 2001](https://www.researchgate.net/publication/228079161_Job_Burnout)).

### AI Pricing Insecurity

Another source of insecurity for respondents was the cost of using agents. Several respondents shared anxieties about the affordability of tokens, if AI companies will increase prices in the future, and whether their workflows will continue to be sustainable if this happens.

> *'One important realization is that we are currently in the subsidized area of AI, where big companies (Anthropic, OpenAI) take large investment rounds and put that money into subscriptions ... I need to be productive with the subscriptions right now to set my tools up, so that when they decide to charge properly for the AI consumption, I can stop consuming so many tokens and instead only use the tools that I build.'*

Adding to the anxiety, two respondents shared that, while they are pressured by clients and companies into using AI, they are also expected to pay for their own token consumption.

> *'...clients and companies are cutting budgets and projects but asking for more and management expects more with less now more than ever and provides no internal budget to use these tools but expects us to use them'*

This uncertainty about token and subscription prices contributed to **token anxiety** (a stressful preoccupation with trying to achieve as much as possible within model usage limits) discussed in [section 3](#the-tyranny-of-possibility).

> *'All of this is because of the limited usage and the thought of running behind. I don't want to pay and then not completely use it. Because it's damn costly.'*

Uncertainty about token prices also left some developers concerned about inequality of token access, fearing a future where development entails using AI, and only the well-off can afford to do so.

> *'Worst of all, my craft was one of open source, freedom and sharing our creations with one another. I could write code in a browser and make something wonderful in codepen. Now it feels like the new floor is a walled garden, where only those with no worries about the cost can programme now. Time is money, but it feels like we are moving to a world where we are expected to rent a skill we already had.'*

This could compound AI **identity threat** (discussed in more detail in [section 4](#4-identity-meaning-and-value)) by increasing developers' perception that AI is a threat to their ability to continue to be a developer into the future.

### Losing Control

For many respondents, the rise of AI coding was accompanied by a feeling of loss of control over their code and what they are building. They reported feeling that fewer and fewer people are taking the time to read and understand their code, and that AI-generated code is being added to their projects faster than anyone can build a mental model of the codebase. They described a slippery slope, where the more people use AI to contribute, the less they understand the codebase, the more they are dependent on AI to work with it. Some respondents felt this had reached a point where neither they, nor anyone they work with, fully understands the code or what it is doing. This tracks [Sourcegraph’s (2026)](https://sourcegraph.com/resources/whitepapers/big-code-report-2026) report on code understanding, which found 62% of respondents reported moderate to significant amounts of production code that were not understood by anyone on the team. Losing control over codebases in this way left respondents feeling anxious and insecure about bugs, breakages and security issues, and whether they would be independently capable of addressing them.

> *'I've been consistently losing ownership of the codebase. Bugs have increased, and I don't even know how to touch the code without AI'*

For some respondents, this anxiety around loss of control over their codebases was compounded by the feeling that *no one else seemed to be concerned* about it. Seeing peers and people they looked up to abandon norms around reading, understanding and shipping quality code was disorientating. Continuing to worry about the consequences of this could be lonely, exhausting and exasperating.

> *'We can't work like this. We're building systems we don't understand and expected to stand behind them.'*

Roles with **ambiguous expectations**, and that leave employees feeling incompetent, undermine motivation to engage with work ([Lee et al., 2024](https://www-sciencedirect-com.eux.idm.oclc.org/science/article/pii/S1029313223000775?via%3Dihub)) and increase the risk of mental health problems like burnout ([Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)) and depression ([Schmidt et al., 2012](https://www-tandfonline-com.eux.idm.oclc.org/doi/full/10.1080/1359432X.2012.711523#d1e316)). Working every day with code neither they nor their colleagues understand could undermine developers' feelings of competence and make it less clear what they are expected to do or how to achieve it, making these negative outcomes more likely.

> *'I most certainly had a very severe case of intense burnout around March from using TUI coding agents for months and realising I don't understand what's happening, my skills are severely hampered in actually being able to take over at this point due to the amount of code that's being introduced...'*

For many, this problem of losing control over what is being built and why seemed to start at the top. Respondents often talked about how their management and leadership (especially those without technical backgrounds) had unrealistic expectations of AI, and that their ideas about how quickly things can be produced while still maintaining acceptable quality standards were ill-informed. This was a big cause of stress and workplace conflict. It left some respondents feeling disrespected, and like their expertise was being disregarded in favour of fantastical ideas of productivity and profitability.

> *'you talk to a director and it's so obvious they don't understand how any of this works, they are also hanging on by a thread but they see AI like a magic pill or a bean that you put in your repo and a giant beanstalk would come out. Oh, why is this work hard? Can't AI do it? Who do you think needs to teach AI how to do it and then verify if it did it right?\!'*

It was not uncommon for respondents to describe their bosses as in the grip of '**AI psychosis**', a metaphor that frames their expectations as delusional, rather than just a little out of touch. To make matters worse, some respondents felt that part of the dream management has for AI is to be able to get by with fewer employees.

> *'I think it's more than the AI Psychosis, it's the CEO got the psychosis, promised unrealistic productivity outputs to our owner, and now is now threatening to fire engineers if they aren't able to deliver—worse, warning them the will not be able to find another job, once he fires them. I've never felt such a toxic loss of agency as this "Revolution."'*

Other research into developer well-being suggests clashes with management and leadership are not uncommon in the age of AI. Devographic's [State of Devs (2026)](https://state-of-devs-2026.onrender.com/en-US/workplace/#workplace_difficulties) report found the biggest workplace issue developers reported that year was poor management, and developers with poor managers were more likely to be unhappy with their job.

Bosses who have unrealistic or delusional ideas about what is possible with AI put the well-being of their employees at risk. A review of the psychological literature on leadership and employee well-being found that, when leaders are inconsiderate, unsupportive or **unclear in their expectations**, job satisfaction is lower and the risk of stress, burnout and anxiety is higher ([Skakon et al., 2010](https://www.tandfonline.com/doi/full/10.1080/02678373.2010.495262?needAccess=true#abstract)).

### Ethics and Existential Concerns

For some, the insecurity brought about by AI extended beyond its impact on their work and profession, creating a general and pervasive atmosphere of uncertainty about society and what it will look like in the future.

> *'I think the end of the world is around the corner every day.'*

Respondents worried about: the consequences for our infrastructure of building software on a bog of AI slop, what happens to the economy and the people that depend on it if the AI bubble bursts, the impact of the proliferation of AI on the climate, erosion of the concept of intellectual property to provide AI models with more training data, and the exacerbation of existing inequalities in wealth and power. These concerns left some feeling morally conflicted about their own AI use.

> *‘I'm very conflicted on the ethical and environmental aspects of AI use. In some ways using AI feels like it might be the morally wrong position. The environmental impacts are real, training was done on content without consent or compensation. I know the technology has some utility, but at what cost?’*

Succumbing to pressure to use AI despite it running counter to one’s values constitutes another instance of **value misalignment**. Multiple studies ([Leiter and Maslach, 1999](https://pubmed.ncbi.nlm.nih.gov/10621016/); [Mehjabin et al, 2026](https://arxiv.org/html/2609.19556v1#S3)) have shown that value misalignment can lead to feelings of cynicism, indifference and meaninglessness in work.
_(For more on the phenomenon of value misalignment and its psychological consequences, see [section 4](#value-shift-in-the-tech-industry).)_

### Navigating the Transition

Respondents sometimes described their strategies for facing up to the uncertainty and insecurity brought about by the sudden arrival of AI. Some coped through *acceptance*, focussing on changing the difficulties brought about by AI coding that they control instead of fighting to reject AI wholesale.

> *'Accepting the creep in of mediocrity in software. There's no way around this, probably this will change in the future. But way too many junior devs/below average senior devs have the PR machine now and you literally can't fight it. So let it go. Make your boundaries clear with your TL or Manager. You can't review slop, so say it for what it is.'*

Some had a hopeful, '*wait and see*' attitude, concluding that it's too early to tell the effect AI will have on the development landscape, and having faith that we will find healthy ways of working with it.

> *'We're in a phase transition. It'll get sorted.'*

Some tried to focus on the positives, while at the same time allowing themselves to feel sad and angry about the negatives.

> *'I mourn the old days. I've adapted and I'm glad I did, for my own peace of mind. And there is actual joy in accomplishing things I couldn't before. But it's not a universally positive experience either.'*

Several emphasised the value of staying curious and alert for new opportunities and new skills they can develop to adapt to the post AI landscape. For example, experimenting with tools for working with AI, or focusing on broader topics like architecture and security.

> *'...I feel it's too early to assess given something new and emergent is definitely forming within the practice. If I was stepping back and just pulling the slot-machine wheel, I'd almost certainly be at risk of falling into a cognitive debt hole. But it's kind of like it's always been* — *curious and disciplined mind was "always" finding ways to use whatever the environment was to outsmart the environment. This feels like just an environment shift (a bloody exciting one at that)\!'*

Finally, people who had worked in software for a long time took comfort from their experience of previous disruptive innovations, framing AI as just another tool developers will learn to adapt to, rather than a threat to the profession and to programmers' identities.

> *'In the long term, I don't think AI will replace software engineers, like everybody is inclined to think. It’s just another tool, like Intellisense once was. But this tool had the biggest impact on the IT world yet, in my humble opinion.'*

---

## Discussion

In some ways, AI had a positive impact on developer well-being. Developers found renewed creativity, motivation and excitement in programming. They became more confident working across unfamiliar domains. They moved forward with projects they previously lacked the time and bandwidth to pursue.

However, the majority of well-being impacts discussed were negative. There were three main pathways through which these negative impacts occurred: through the interaction between AI and the dominant tech industry culture, through the interaction between AI and our human psychology, and through the impact of AI on developers’ sense of identity. I will discuss each of these pathways in turn, and make recommendations for how to respond to them. Disrupting these pathways may help us move towards a landscape in which developers are free to explore whether and how AI could have positive effects on their well-being, without suffering so many negatives.

### AI Coding and Industry Culture

Many of the ways in which the rise of AI coding negatively impacted developer well-being could be attributed to its interaction with broader cultural attitudes towards productivity, i.e., the ratio of goods or services produced to resources (time, people, money etc.) required to produce them.

Developers' described their working culture as one in which productivity is highly valued. In this cultural context, AI tended to be valued because it enables developers to produce a greater quantity of output (code, PRs, features etc.) in the same period of time. Developers were incentivised to use AI as a means of achieving the goal of increased output — sometimes implicitly, through expectations that are unattainable without it, and sometimes explicitly through usage quotas and leaderboards. This attitude towards AI coding was the source of many of its negative well-being impacts:

* Pressure to produce more, faster, made work more demanding and led to conflicting job demands (e.g., to maintain quality while producing more output than it is possible to meaningfully review). On top of this, developers feared they could be fired for failing to keep up with these increased demands. High job demands, conflicting job demands, and job insecurity are all big risk factors for stress and burnout ([Schmidt et al., 2012](https://www-tandfonline-com.eux.idm.oclc.org/doi/full/10.1080/1359432X.2012.711523#d1e316), [Lee et al., 2024](https://www-sciencedirect-com.eux.idm.oclc.org/science/article/pii/S1029313223000775?via%3Dihub) [Leiter and Maslach, 1999](https://pubmed.ncbi.nlm.nih.gov/10621016/); [Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)).
* Pressure to use AI to keep up with productivity demands undermined developers' agency and autonomy (i.e., their freedom to choose how to approach work). Decreasing agency and autonomy increases the risk of stress and burnout, particularly in high-responsibility roles like software development (see [Karasek, 1979](https://www.jstor.org/stable/2392498?origin=crossref), for the origin of this theory).
* Developers became anxious about how their own productivity gains with AI compared to others’. They described working to the point of exhaustion to remain competitive, feelings of inadequacy, like they are constantly falling behind their peers and new developments in the field, and a stressful preoccupation with maximising output from every available minute and token.
* Developers described not having the time to engage with AI in ways that are conducive to deep learning. This made work less rewarding, and undermined their sense of competence and value to others — all factors which increase the likelihood of burnout ([Demerouti et al., 2001](https://doi.apa.org/doi/10.1037/0021-9010.86.3.499), [Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)).
* Developers described having neither the time nor the capacity to review and comprehend all the code being added to their codebases. Some were anxious about their team's ability to respond to bugs and vulnerabilities. Those that do try to read and comprehend it risk 'AI brainfry' from the cognitive demandingness of the task ([Chepurin & Turner, 2026](https://evilmartians.com/chronicles/ai-assisted-engineers-are-burning-out-is-this-fine)).
* Finally, pressure to be more productive with AI left some developers feeling the priorities of the wider tech industry no longer align with their own personal values (e.g., making well-designed software, being part of a community solving problems with code). When employees' values are misaligned with their employers', cynicism, meaninglessness, workplace conflict, stress and burnout may result ([Hossli et al., 2024](https://www.ssoar.info/ssoar/bitstream/handle/document/108559/ssoar-2025-3-hossli_et_al-On_the_importance_of_congruence.pdf?sequence=1), [Leiter and Maslach, 1999](https://pubmed.ncbi.nlm.nih.gov/10621016/); [Mehjabin et al, 2026](https://arxiv.org/html/2609.19556v1#S3)).

It is safe to assume companies want to produce products and services that people will pay for at a competitive rate. By making it possible to ship more code, faster, the rise of AI coding demonstrates that cultural value systems focussed solely on output quantity — and using AI to increase output quantity — may be too restrictive to sustainably achieve this goal.

Pushing developers to ship more, faster, without taking time to understand how this impacts their well-being and their work, pushes them towards stress, unhappiness and burnout. In turn, they become less motivated, less efficient, and more likely to quit altogether, taking their expertise and product-specific knowledge with them ([Graziotin et al., 2017](https://dl-acm-org.eux.idm.oclc.org/doi/10.1145/3084226.3084242); [Graziotin et al., 2015](https://peerj.com/articles/cs-18/); [Maslach, 2003](https://www-annualreviews-org.eux.idm.oclc.org/docserver/fulltext/psych/52/1/annurev.psych.52.1.397.pdf?expires=1797350988&id=id&accname=ar-371202&checksum=8270C2D6BAD251AA310DC562981922BD); [Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)). It also pushes developers to ship code they do not understand. Research suggests nearly two thirds of teams now have moderate to significant amounts of production code nobody understands ([Sourcegraph, 2026](https://sourcegraph.com/resources/whitepapers/big-code-report-2026)). This increases the risk of bugs, vulnerabilities and poor design implementations that impact customer experience ([Jyn, 2026](https://jyn.dev/open-source-is-about-interface-design/)).

If your role entails management or leadership, you are in a position to broaden your organisation’s cultural value system, avoiding a narrow focus on output volume that threatens developer well-being and, with it, your organisation’s ability to sustainably produce quality products and services. Here are some recommendations for achieving this.

#### Do not mandate AI use

Giving developers the autonomy to choose whether, how and how much to integrate AI into their workflows enables them to work in ways they find the most effective given their working style, expertise and personal preferences. In high responsibility roles, autonomy increases job satisfaction and protects against burnout.

#### Avoid restrictive metrics for assessing performance

Measures that focus exclusively on AI usage and output quantity might incentivise developers to ship more code, but they
do not necessarily incentivise ways of working that are creative, enjoyable, encourage skill development or add value to
the product.

Try a broader focus, for example, including measures of developer retention, burnout, user trust, and code stability and
security.

Whatever metrics you use, make time to reflect and explore what they are actually optimising for, and whether this is
helping or undermining the team/companies’ broader goals.

Finally, be mindful that there are tradeoffs when choosing which measures to prioritise, for example, pursuing
production speed may lead to a decline in production quality, and expecting developers to achieve both may push them
towards stress and burnout.

#### Encourage open discussion and reflection

Create space for honest and open conversations about the impacts of AI coding, in which hierarchy is disregarded and people are free to question and seek justification for existing practices. This could improve developer well-being because it entails valuing and respecting them for their expertise on what is and isn’t realistically achievable with AI. It allows developers to see they are not alone in their anxieties about AI coding. Finally, it creates opportunities to collaborate on working practices that are effective, achievable, rewarding and sustainable in the post-AI landscape.

#### Be alert to value capture

If you are a developer working in a culture that valourises productivity, try not to lose sight of your own sense of what is meaningful or valuable about your work. In his book ‘The Score’, philosopher Thi [Nguyen (2026)](https://www.penguin.co.uk/books/457380/the-score-by-nguyen-c-thi/9780241653975) describes a phenomenon he calls ‘**value capture**’: when we come to judge our own value against overly simplified institutional systems, to the neglect of our own richer, more complex personal value systems. This can hollow out activities we once enjoyed, making their pursuit feel meaningless. For example, Nguyen describes finding joy in how it feels in his body when he climbs. But the more he engages with the sport, the more he becomes fixated on climbing routes with higher and higher community difficulty rankings. This ultimately makes climbing frustrating and joyless, because he forgets to focus on what he found joyful about it in the first place: how it feels.

There is a risk that the cultural emphasis on AI-driven productivity might make you come to see your own worth in terms of how much more output you can produce with AI, neglecting aspects of the work you used to find meaningful and joyful. In the [final section](#ai-coding-and-identity) of the discussion, I give 3 prompts for identifying and pursuing the things you personally value about being a developer and how to continue to pursue them despite the changes brought about by AI.

---

### AI Coding and Psychology

Some negative effects of AI coding on well-being were consequences of how AI interacts with the limitations and tendencies of the human mind. Respondents described new ‘pathologies’ of the mind-in-interaction-with-AI, from AI psychosis and AI mania, to AI brainfry and prompt addiction. To reduce these negative impacts, we need to make our practices for working with AI more compatible with human psychology. Here are some ways in which AI creates problems for the human mind, and recommendations for how to adapt to them.

#### Manage exposure to AI output

AI output is verbose, can contain hard-to-spot errors, and may not follow a process of reasoning that is intuitive to
humans. This makes working with it cognitively demanding, putting developers at risk of fatigue and AI brainfry.

One way to reduce the risk is to be mindful of how much AI output you engage with in a working day. Approaches to this
could include restricting automated/programmatic creation of PRs/issues and restricting the number of PRs that can be
opened at a time.

Our work affects others, so it is also important to be mindful about how much AI output we make our colleagues and
collaborators engage with. Possible approaches to this include signing [the Contributor
Pledge](https://contributorpledge.com/) (a set of guidelines for respecting people’s time and capacity when contributing
to their projects), and avoiding agent use for tasks like issue discussion, where economy of information is important.

#### Normalise breaks while agents are running

Agentic responses take time to compute, and developers are often tempted to start multiple tasks in parallel while
waiting for a response to [avoid the perception that they are not working](https://xkcd.com/303/). There are limitations
to how many tasks the human brain can juggle effectively at the same time ([APA,
2006](https://www.apa.org/topics/research/multitasking)), and running multiple agents in parallel seems to be a key
ingredient in AI brainfry ([Chepurin & Turner,
2026](https://evilmartians.com/chronicles/ai-assisted-engineers-are-burning-out-is-this-fine)).

This could be avoided if companies encourage a cultural shift in working practices. Companies could normalise spending
time on non-work tasks and taking longer or more frequent breaks during office hours, or give developers more freedom to
work from home. This would liberate developers from the dilemma of ‘sit idle and feel guilty’ or ‘start a new process
and risk brainfry’. Developers could instead choose to use their agent downtime to complete cognitively undemanding
tasks that impinge on their free time, like household chores. Alternatively, they could engage in activities that are
actively restorative rather than mentally draining, like a social lunch outside the office, exercise, or time in nature.

#### Protect yourself against prompt addiction

Agents produce exciting output, but unpredictably. The human brain is sensitive to unpredictable rewards, so it can be
hard for developers to stop prompting and switch off. This puts them at risk of burnout.

Watch for signs of prompt addiction in yourself and others, particularly during initial adoption when the initial
excitement of seeing what AI can do appears to make the risk more acute. Pay attention to how many hours you are working
each day. Consider keeping agents off your phone, reducing the temptation to prompt outside working hours.

#### Remember that learning takes friction

Getting stuck on a problem can generate unpleasant feelings of friction. AI can remove that friction. However, friction
aids deep and transformative learning ([Neve et al.,
2020](https://www-tandfonline-com.eux.idm.oclc.org/doi/pdf/10.1080/14739879.2020.1819170?needAccess=true)). Developers
are relying on AI more when they are stuck, becoming less accustomed to friction, struggling to gain a deep
understanding of the problems they encounter, and feeling inadequate and disempowered as a consequence.

One way to escape this cycle and find ways to learn and grow despite the temptation to reach for AI is to teach others.
Informal mentoring and assistance helps developers consolidate their programming skills, and feel rewarded and connected
to others ([Feng et al., 2024a](https://dl-acm-org.eux.idm.oclc.org/doi/10.1145/3540250.3549167);
[2024b](https://www-sciencedirect-com.eux.idm.oclc.org/science/article/pii/S0950584924000752)). It may be needed now
more than ever, as junior developers’ reported struggling to find opportunities for human mentorship in the post AI-era.

---

### AI Coding and Identity

Finally, AI coding negatively impacted developer well-being through its effects on identity. With AI, it is possible to build without writing or fully understanding code — skills that were once essential to the role. This threatened developers’ identity, leaving them wondering [what it means to be a developer anymore](https://ky.fyi/posts/ai-burnout), what they will be valued and esteemed for in the post-AI world, and whether the role as they know it will continue to exist. This led to profound feelings of loss, reduced self-worth, detachment from work, and meaninglessness. These feelings were particularly acute among developers who found joy and purpose in the process of writing and solving problems with code.

Professor of organisational behaviour Jennifer [Petriglieri (2011)](https://www.jstor.org/stable/41318089?seq=1) identified one of the most effective responses to identity threat as emphasising what is *positively distinct* about the threatened identity, i.e. what remains valuable about it despite the threat. This suggests developers can meet the challenge of AI identity threat by introspecting on the aspects of work that they find meaning and value in, and identifying roles in which these continue to be valuable to others. If you are a developer, try asking yourself the following:

1. Do you value proximity to the code? The process of writing and solving problems with code? Low-level programming? If so, it might be damaging for you to be in a role where AI comes between you and the code. Consider fields like embedded systems, where intimate and low-level knowledge of the code is valued. Look for communities and events that share these passions with you and know that they are important regardless of the wider tech industry’s current focus on using agents to work at higher levels of abstraction.
2. Are you motivated by seeing your ideas come to life? Do you enjoy architecting, planning, and systems-level thinking? Then you might find joy in roles that allow you to use agents to build rapidly and work across multiple, unfamiliar domains. You should also be mindful of whether the speed and quality of your output is creating code review burdens for others.
3. Do you find meaning in managing, mentoring, teaching and collaborating with others? Then roles that involve interacting with and via agents may be unrewarding for you. Look for opportunities to work with other humans. Community and developer relations, mentorship and advocacy roles may be more important than ever in the face of the changes wrought by AI.

If you are a manager, take time to find out what the members of your team value, and make sure no one is left in a role that is especially draining for them given their identity and values.

---

### Limitations

There are some limitations to bear in mind when using this report to draw general conclusions about the state of developer mental health in the age of AI.

Firstly, the topic of the survey was AI and mental health. People experiencing effects of AI coding on their mental health — both positive and negative — may have been more likely to fill out the survey and to respond to the free text question asking for their thoughts. This means that the views of developers who feel neutral about the impact of AI on their mental health may not be as well represented in this report as those of developers who feel strongly about it.

Secondly, survey questions were presented in the same order for all participants, with the free text question at the end after respondents had seen all of the other survey questions. This means that the topics developers chose to discuss were likely shaped by the topics of the preceding survey questions (you can read the survey questions in full in the [appendix](#appendix-ai-coding-and-mental-health-survey-questions)).

Thirdly, on August 14th, Syntax released a [YouTube video](https://www.youtube.com/watch?v=iPUn1Fnfn0k&t=76s) discussing the results of the survey so far. This also featured discussion by the researchers Scott Tolinski and Miranda Heath, an interview with a psychologist, and interviews with developers regarding their views on AI coding and mental health. The video linked to the survey and invited viewers to take part. This means that responses to the survey after the release of the YouTube video may have been influenced by the topics discussed in the video. For example, in the video, the analogy of a slot machine is used to talk about the potentially addictive effects of prompting. Responses after the release of the video often drew on this slot machine analogy.

Finally, since survey respondents were most likely web developers based in the US and Western Europe, the experiences of developers outside this group may not be as well represented in this report.

---

## References

- Adorno, T  (1991) Free Time. In Bernstein, J. (Ed.) *The culture industry: Selected essays on mass culture* (pp. 162–170). Routledge. [https\://philpapers.org/rec/ADOFT](https://philpapers.org/rec/ADOFT)
- American Psychological Association. (n.d.). Flow. In *APA dictionary of psychology*. Retrieved November 24, 2026, from [https\://dictionary.apa.org/flow](https://dictionary.apa.org/flow)
- American Psychological Association. (2006). Multitasking: Switching costs. Retrieved November 18, 2026, from [https\://www\.apa.org/topics/research/multitasking](https://www.apa.org/topics/research/multitasking)
- Barton, K. R., Yazdani, A., Ayer, N., Kalvapalle, S., Brown, S., Stapleton, J., Brown, D. G., & Harrigan, K. A. (2017) The effect of losses disguised as wins and near misses in electronic gaming machines: A systematic review. *Journal of Gambling Studies*, *33*(4), 1241–1260. [https\://doi.org/10.1007/s10899-017-9688-0](https://doi.org/10.1007/s10899-017-9688-0).
- Bedard, J., Kropp, M., Tsu, M., Karaman, O. T., Hawes, J., & Kellerman, G. R. (2026). When using AI leads to “brain fry”. *Harvard Business Review*. Retrieved November 24, 2026, from [https\://hbr.org/2026/03/when-using-ai-leads-to-brain-fry](https://hbr.org/2026/03/when-using-ai-leads-to-brain-fry)
- Boustedt, J., Eckerdal, A., McCartney, R., Moström, J. E., Ratcliffe, M., Sanders, K., & Zander, C. (2007). Threshold concepts in computer science: Do they exist and are they useful? *Proceedings of the 38th SIGCSE Technical Symposium on Computer Science Education*, 504–508. [https\://doi.org/10.1145/1227310.1227482](https://doi.org/10.1145/1227310.1227482)
- Brynjolfsson, E., Chandar, B., & Chen, R. (2026). Canaries in the coal mine? Six facts about the recent employment effects of artificial intelligence. *Stanford Digital Economy Lab*. Retrieved November 25, 2026, from [https\://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/](https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/)
- Chepurin, I. & Turner, T. (2026). AI-assisted engineers are burning out, is this fine? *Evil Martians*. Retrieved November 24, 2026, from [https\://evilmartians.com/chronicles/ai-assisted-engineers-are-burning-out-is-this-fine](https://evilmartians.com/chronicles/ai-assisted-engineers-are-burning-out-is-this-fine)
- Demerouti, E., Bakker, A. B., Nachreiner, F., & Schaufeli, W. B. (2001). The job demands-resources model of burnout. *Journal of Applied Psychology, 86*(3), 499–512. [https\://doi.org/10.1037/0021-9010.86.3.499](https://doi.org/10.1037/0021-9010.86.3.499)
- Department for Science, Innovation and Technology (2026). A snapshot of entry-level hiring in the UK. Retrieved November 25, 2026, from [https\://www\.gov.uk/government/publications/entry-level-hiring-in-the-uk-a-snapshot/a-snapshot-of-entry-level-hiring-in-the-uk](https://www.gov.uk/government/publications/entry-level-hiring-in-the-uk-a-snapshot/a-snapshot-of-entry-level-hiring-in-the-uk)
- Devographics (2026). *The State of Devs 2026*. [https\://state-of-devs-2026.onrender.com/en-US/](https://state-of-devs-2026.onrender.com/en-US/)
- @francedot (2026). Vibe coding paralysis: When infinite productivity breaks your brain. *X*. Retrieved November 24, 2026, from [https\://x.com/francedot/status/2017858253439345092](https://x.com/francedot/status/2017858253439345092)
- Feng, Z., Kimura, K., Trinkenreich, B., Sarma, A., & Steinmacher, I. (2024). Guiding the way: A systematic literature review on mentoring practices in open source software projects. *Information and Software Technology*, *171*, 107470\. [https\://doi.org/10.1016/j.infsof.2024.107470](https://doi.org/10.1016/j.infsof.2024.107470)
- Feng, Z., Steinmacher, I., Gerosa, M., Menezes, T., Serebrenik, A., Milewicz, R., & Sarma, A. (2025). The Multifaceted Nature of Mentoring in OSS: Strategies, Qualities, and Ideal Outcomes. *2025 IEEE/ACM 18th International Conference on Cooperative and Human Aspects of Software Engineering (CHASE)*, 203–214. [https\://doi.org/10.1109/CHASE66643.2025.00031](https://doi.org/10.1109/CHASE66643.2025.00031)
- Frenk, J., Chen, L., Bhutta, Z. A., Cohen, J., Crisp, N., Evans, T., Fineberg, H., Garcia, P., Ke, Y., Kelley, P., Kistnasamy, B., Meleis, A., Naylor, D., Pablos-Mendez, A., Reddy, S., Scrimshaw, S., Sepulveda, J., Serwadda, D., & Zurayk, H. (2010). Health professionals for a new century: Transforming education to strengthen health systems in an interdependent world. *The Lancet*, *376*(9756), 1923–1958. [https\://doi.org/10.1016/S0140-6736(10)61854-5](https://doi.org/10.1016/S0140-6736\(10\)61854-5)
- Graziotin, D., Fagerholm, F., Wang, X., & Abrahamsson, P. (2017). On the unhappiness of software developers. In Proceedings of the 21st International Conference on Evaluation and Assessment in Software Engineering (EASE '17). *Association for Computing Machinery*, 324–333. [https\://doi-org.eux.idm.oclc.org/10.1145/3084226.3084242](https://doi-org.eux.idm.oclc.org/10.1145/3084226.3084242)
- Graziotin D, Wang X, & Abrahamsson P. (2015). How do you feel, developer? An explanatory theory of the impact of affects on programming performance. *PeerJ Computer Science,* 1:e18. [https\://doi.org/10.7717/peerj-cs.18](https://doi.org/10.7717/peerj-cs.18)
- Hossli, N., Natter, M., & Algesheimer, R. (2024). On the importance of congruence between personal and work values; How value incongruence affects job satisfaction: A multiple mediation model. *International Journal of Wellbeing*, *14*(3), 1–18. [https\://doi.org/10.5502/ijw.v14i3.2905](https://doi.org/10.5502/ijw.v14i3.2905)
- jyn. (2026). *Open Source is about design work*. Jyn.dev. Retrieved 15 December 2026, from https\://jyn.dev/open-source-is-about-interface-design/
- Karasek, R. A. (1979). Job demands, job decision latitude, and mental strain: Implications for job redesign. *Administrative Science Quarterly*, *24*(2), 285–308. [https\://doi.org/10.2307/2392498](https://doi.org/10.2307/2392498)
- Khan, I. A., Brinkman, W. P. & Hierons, R. M. (2011) Do moods affect programmers’ debug performance?. *Cognition, Technology and Work,* *13*, 245–258. [https\://doi.org/10.1007/s10111-010-0164-1](https://doi.org/10.1007/s10111-010-0164-1)
- Lee, M. C. C., Sim, B. Y. H., & Tuckey, M. R. (2024). Comparing effects of toxic leadership and team social support on job insecurity, role ambiguity, work engagement, and job performance: A multilevel mediational perspective. *Asia Pacific Management Review*, *29*(1), 115-126, [https\://doi.org/10.1016/j.apmrv.2023.09.002](https://doi.org/10.1016/j.apmrv.2023.09.002)
- Leiter, M. P, & Maslach, C. (1999). Six areas of worklife: A model of the organizational context of burnout. Journal of Health and Human Services Administration, 21(4), 472-489. [https\://pubmed.ncbi.nlm.nih.gov/10621016/](https://pubmed.ncbi.nlm.nih.gov/10621016/)
- Maslach, C., Schaufeli, W.B, & Leiter, M.P. (2001). Job Burnout. *Annual Review of Psychology* *52*, 397–422. [https\://doi-org.eux.idm.oclc.org/10.1146/annurev.psych.52.1.397](https://doi-org.eux.idm.oclc.org/10.1146/annurev.psych.52.1.397)
- Maslach, C. (2003). Job Burnout: New Directions in Research and Intervention. Current Directions in Psychological Science, 12(5), 189–192. [https\://doi.org/10.1111/1467-8721.01258](https://doi.org/10.1111/1467-8721.01258)
- McSkimming, B. M., Mackay, S., & Decker, A. (2023). Identification of Threshold Concepts for Intermediate Computer Science Students. *2023 IEEE Frontiers in Education Conference (FIE)*, 1–5. [https\://doi.org/10.1109/FIE58773.2023.10343211](https://doi.org/10.1109/FIE58773.2023.10343211)
- Meyer, J., & Land, R. (2006). Overcoming barriers to student understanding: Threshold concepts and troublesome knowledge. *Routledge*.
- Montes, C. M., & Khojah, R. (2025). Emotional strain and frustration in LLM interactions in software engineering. In Proceedings of the 29th International Conference on Evaluation and Assessment in Software Engineering (EASE '25), *Association for Computing Machinery*, 193–204. [https\://doi-org.eux.idm.oclc.org/10.1145/3756681.3756951](https://doi-org.eux.idm.oclc.org/10.1145/3756681.3756951)
- Neve, H., Hanks, S., Heath, M. & Smith, W. (2020). ‘Today’s shook me up a lot inside…it’s definitely changed me’: Emotional responses and transformative learning through working with disadvantaged communities. *Education for Primary Care, 31*(6), 358–364. [https\://doi-org.eux.idm.oclc.org/10.1080/14739879.2020.1819170](https://doi-org.eux.idm.oclc.org/10.1080/14739879.2020.1819170)
- Nguyen, C. T. (2026). *The Score*. Penguin. [https\://www\.penguin.co.uk/books/457380/the-score-by-nguyen-c-thi/9780241653975](https://www.penguin.co.uk/books/457380/the-score-by-nguyen-c-thi/9780241653975)
- Palmer, L., Ferrari, M. A., & Clark, L. (2024). The near-miss effect in online slot machine gambling: A series of conceptual replications. *Psychology of Addictive Behaviors, 38*(6), 716–727. [https\://doi.org/10.1037/adb0000999](https://doi.org/10.1037/adb0000999)
- Petriglieri, J. L. (2011). Under threat: Responses to and the consequences of threats to individuals’ identities. *The Academy of Management Review*, *36*(4), 641–662. [https\://doi.org/10.5465/amr.2009.0087](https://doi.org/10.5465/amr.2009.0087)
- Schmidt, S., Roesler, U., Kusserow, T., & Rau, R. (2014). Uncertainty in the workplace: Examining role ambiguity and role conflict, and their link to depression—a meta-analysis. *European Journal of Work and Organizational Psychology*, *23*(1), 91–106. [https\://doi-org.eux.idm.oclc.org/10.1080/1359432X.2012.711523](https://doi-org.eux.idm.oclc.org/10.1080/1359432X.2012.711523)
- Skakon, J., Nielsen, K., Borg, V., & Guzman, J. (2010). Are leaders’ well-being, behaviours and style associated with the affective well-being of their employees? A systematic review of three decades of research. *Work & Stress*, *24*(2), 107–139. [https\://doi.org/10.1080/02678373.2010.495262](https://doi.org/10.1080/02678373.2010.495262)
- Smith, J., & Firth, J. (2011). Qualitative data analysis: The framework approach. *Nurse Researcher*, *18*(2), 52–62. [https\://doi.org/10.7748/nr2011.01.18.2.52.c8284](https://doi.org/10.7748/nr2011.01.18.2.52.c8284)
- Sterud, T., Lunde, L. K., Berg, R., Proper, K. I., & Aanesen, F. (2025) Mental health effects of unemployment and re-employment: A systematic review and meta-analysis of longitudinal studies. *Occupational and Environmental Medicine*, *82*(7), 343–353. [https\://doi.org/10.1136/oemed-2025-110194](https://doi.org/10.1136/oemed-2025-110194)
- Touré-Tillery, M., & Fishbach, A. (2014). How to measure motivation: A guide for the experimental social psychologist. *Social and Personality Psychology Compass*, *8*, 328–341. [https\://doi-org.eux.idm.oclc.org/10.1111/spc3.12110](https://doi-org.eux.idm.oclc.org/10.1111/spc3.12110)

---

## Index

- **ADHD**
  - 3.6. Attention and Focus: AI and ADHD
- **Agency**
  - 3.1. Feeling the Pressure: Pressure to use AI
  - Discussion: AI Coding and Industry Culture
- **AI buck-passing**
  - 3.1. Feeling the Pressure: AI buck-passing
  - Discussion: AI Coding and Psychology
- **AI psychosis**
  - 3.6. Attention and Focus: Prompt Addiction
  - 3.7. Instability and Insecurity: losing control
  - Discussion: AI Coding and Psychology
- **AI brainfry**
  - 3.6. Attention and Focus: Cognitive Overload, Multitasking and Task Switching
  - Discussion: AI Coding and Industry Culture
  - Discussion: AI Coding and Psychology
- **Autism**
  - 3.4. Identity, Meaning and Value: AI Identity Threat
- **Autonomy**
  - 3.1. Feeling the Pressure: Pressure to use AI
  - 3.7. Instability and Insecurity: Losing Control
  - Discussion: AI Coding and Industry Culture
- **Cognitive demand**
  - 3.2. The Changing Nature of Work: ‘I’m Tired, Boss’
  - 3.3. The Changing Nature of Free Time: The Puzzle of Agent Downtime
  - 3.6. Attention and Focus: Cognitive Overload
  - Discussion: AI Coding and Industry Culture
  - Discussion: AI Coding and Psychology
- **Fear of Missing Out (FOMO)**
  - 3.1. Feeling the Pressure: Pressure to use AI
  - Discussion: AI Coding and Industry Culture
- **Flow state**
  - 3.2. The Changing Nature of Work: ‘I’m Tired, Boss’;* *3.5. Working with Less Friction: Friction and Motivation
  - 3.6. Attention and Focus: Cognitive Overload
- **Imposter syndrome**
  - 3.1. Feeling the Pressure: Pressure to be Productive
  - 3.4. Identity, Meaning and Value: AI Identity Threat
- **Job insecurity**
  - 3.7. Instability and Insecurity: Job Insecurity
  - Discussion: AI Coding and Industry Culture
- **Near-miss effect**
  - 3.6. Attention and Focus: Prompt Addiction
- **Outcome-driven motivation**
  - 3.5. Working With Less Friction: Friction and Motivation
  - Discussion: AI Coding and Identity
- **Prompt addiction**
  - 3.6. Attention and Focus: Prompt Addiction, AI and ADHD
  - Discussion: AI Coding and Psychology
- **Productivity culture**
  - 3.1. Feeling the Pressure: In the Grip of Productivity Culture,  Pressure to be Productive, AI Buck-Passing
  - 3.2. The Changing Nature of Work: ‘I’m Tired, Boss’
  - 3.3. The Changing Nature of Free Time: The Tyranny of Possibility
  - 3.4. Identity, Meaning and Values: A Value Shift in the Tech Industry
  - 3.5. Working with Less Friction: Friction and Learning
  - 3.6. Attention and Focus: Multi-tasking and Task-Switching
  - 3.7. Instability and Insecurity: Job Insecurity, Losing Control
  - Discussion: AI Coding and Industry Culture
- **Process-driven motivation**
  - 3.5. Working With Less Friction: Friction and Motivation
  - Discussion: AI Coding and Identity
- **Role ambiguity**
  - 3.7. Instability and Insecurity: Losing Control
- **Role conflict**
  - 3.1. Feeling the Pressure: Role Conflict
  - Discussion: AI Coding and Industry Culture
- **Self-esteem/self-worth**
  - 3.1. Feeling the Pressure: Pressure to be Productive
  - 3.4. Identity, Meaning and Value: AI Identity Threat
  - Discussion: AI Coding and Industry Culture
  - Discussion: AI Coding and Identity
- **Task switching**
  - 3.3. The Changing Nature of Free Time: The Puzzle of Agent Downtime
  - 3.6. Attention and Focus: Multitasking and Task Switching
  - Discussion: AI Coding and Psychology
- **Threshold concepts**
  - 3.5. Working with Less Friction: Friction and Learning
  - Discussion: AI Coding and Industry Culture
  - Discussion: AI Coding and Psychology
- **Token anxiety**
  - 3.3. The Changing Nature of Free Time: The Tyranny of Possibility
  - 3.7. Instability and Insecurity: AI Pricing Insecurity
  - Discussion: AI Coding and Industry Culture
- **Transformative learning**
  - 3.5. Working with Less Friction: Friction and Learning
  - Discussion: AI Coding and Industry Culture
  - Discussion: AI Coding and Psychology
- **Tyranny of possibility**
  - 3.3. The Changing Nature of Free Time: The Tyranny of Possibility
  - 3.6. Attention and Focus: Prompt Addiction
- **Value capture**
  - Discussion: AI Coding and Industry Culture
- **Value misalignment**
  - 3.4. Identity, Meaning and Values: A Value Shift in the Tech Industry
  - 3.7. Instability and Insecurity: Ethics and Existential Concerns
  - Discussion: AI Coding and Industry Culture
- **Variable ratio of reinforcement**
  - 3.6. Attention and Focus: Prompt Addiction
  - Discussion: AI Coding and Psychology

---

## Appendix: AI Coding and Mental Health Survey Questions

1. How often do you find yourself continuing to prompt or 'just one more prompt'-ing past when you meant to stop? (1. never \- 5\. daily)
2. How much genuine enjoyment or flow do you get from coding now compared to before you started using AI heavily? (1. less \- 5\. more)
3. How often do you feel you should be producing more because AI makes it possible, even when you don't want to? (1. never \- 5\. daily)
4. Do you feel your actual coding skills are sharpening, holding steady, or diminishing?❗Note❗1 is sharpening, 5 is diminishing. (1. sharpening \- 5\. diminishing)
5. Has your sleep changed since you started using AI heavily for coding? (later bedtimes, racing thoughts on waking) (1. no changes \- 5\. significant changes)
6. How many coding agents are you typically running at once? \* (1. one \- 5\. five or more)
7. Other thoughts (optional)

