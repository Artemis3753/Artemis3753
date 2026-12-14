# Jihwan Oh

Junior full-stack developer who automates real workflows with Claude Code, shipping a live site and editor tooling for a 70K-follower magazine.

## Work

**[FarmDelve](https://github.com/Artemis3753/farmdelve)** ([play it](https://farmdelve.fyi) · [devlog](https://github.com/Artemis3753/farmdelve#-devlog-2-december-2026))

A browser game where farming feeds gear upgrades and a timed dungeon, on React,
Express and PostgreSQL. Every write runs in one transaction with row locks taken
in one fixed order, to avoid double-spends and deadlocks. Playable now on AWS
(EC2 behind CloudFront), with CI that tests every pull request: I typed the
Docker setup and GitHub Actions workflow and deployed it myself, and Claude Code
converted the server to strict TypeScript under my direction.

<a href="https://farmdelve.fyi"><img src="https://github.com/user-attachments/assets/5a7719c7-7165-47e1-b80f-6904b697e060" width="270" alt="Harvesting a crop"></a>
<a href="https://farmdelve.fyi"><img src="https://github.com/user-attachments/assets/1741f8ef-ba9d-4a4d-a6b8-3a1f67b03e86" width="270" alt="Upgrading gear at the smithy"></a>
<a href="https://farmdelve.fyi"><img src="https://github.com/user-attachments/assets/5ab48f2d-e067-4040-8fd6-36dc939bd19c" width="270" alt="Fighting the boss"></a>

<sub>Harvesting, upgrading and the boss fight, recorded in the game.</sub>

**[Trend Portal](https://github.com/Artemis3753/trendportal-newsletter#automation-with-claude-code)** ([live site](https://trendportal.kr))

A site and weekly newsletter that let a client's two-person trend magazine reach
readers outside Instagram: about 1,500 site views a week, and an issue every
Friday since October 23, 2026. Claude Code routines run the editors' schedule,
trend feed and card-news drafts; reminder mail goes through a script that refuses
any address off an allowlist and sends each id once.
[How it is built](https://github.com/Artemis3753/trendportal-newsletter/blob/main/docs/TRANSIS.md)

<a href="https://trendportal.kr">
  <img src="images/trendportal-home.png" width="500" align="top" alt="The Trend Portal home page: the latest weekly roundup, interview and news cards, in Korean.">
</a>
<a href="https://github.com/Artemis3753/trendportal-newsletter/blob/main/docs/TRANSIS.md">
  <img src="https://raw.githubusercontent.com/Artemis3753/trendportal-newsletter/main/docs/img/transis-schedule-email.png" width="320" align="top" alt="The Transis morning reminder email, built from sample appointments. UI text translated from Korean.">
</a>

<sub>Left: the live home page. Right: the morning reminder email, from sample data with the UI translated (the shipped email is in Korean).</sub>

**[Minecraft Server Companion](https://github.com/Artemis3753/minecraft-companion-Jihwan)** ([demo video](https://youtu.be/STs8S6lfzRQ))

A React + Express dashboard for running a Minecraft server without sitting at its
PC. RCON reports every failure as a success reply, so the API translates replies
into 404 and 409. Changes need a token, and the stop button and whitelist removal
ask for a second confirmation.

<a href="https://youtu.be/STs8S6lfzRQ">
  <img src="images/minecraft-thumbnail.png" width="420" alt="Minecraft Server Companion dashboard asking to confirm before stopping the server. Opens the demo video.">
</a>

## How I work with Claude Code

- **Tests:** in FarmDelve, Claude Code writes the tests. I approved most case lists before they were written, and [docs/test-plan.md](https://github.com/Artemis3753/farmdelve/blob/main/docs/test-plan.md) marks what I have not reviewed. A ruleset blocks merging until CI passes.
- **Design decisions:** [CLAUDE.md in FarmDelve](https://github.com/Artemis3753/farmdelve/blob/main/CLAUDE.md): before offering options on a combat or stat decision, Claude Code looks up how WoW and Fellowship solved it and puts the comparison into the options.
- **Client work:** the requirements and decisions for Trend Portal are mine, and I check the results by hand on a phone and a desktop.
- **Routine instructions and their limits:** [transis/PROMPT.md](https://github.com/Artemis3753/trendportal-newsletter/blob/main/transis/PROMPT.md) and [docs/TRANSIS.md](https://github.com/Artemis3753/trendportal-newsletter/blob/main/docs/TRANSIS.md), which list what code enforces and what rests only on the instructions.
- **Project rules:** [CLAUDE.md in Minecraft Server Companion](https://github.com/Artemis3753/minecraft-companion-Jihwan#how-i-work-with-claude-code): no credentials in the repo, destructive actions confirmed, no whole features unprompted.
- No hooks or custom commands.

[LinkedIn](https://www.linkedin.com/in/jihwan-oh-dev/) · yd30421@gmail.com
