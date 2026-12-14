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

<a href="https://farmdelve.fyi"><img src="https://raw.githubusercontent.com/Artemis3753/farmdelve/main/docs/images/village.png" width="600" alt="The FarmDelve village with the greenhouse, smithy, shelter and dungeon entrance"></a>

<a href="https://farmdelve.fyi"><img src="https://github.com/user-attachments/assets/5a7719c7-7165-47e1-b80f-6904b697e060" width="270" alt="Harvesting a crop"></a>
<a href="https://farmdelve.fyi"><img src="https://github.com/user-attachments/assets/1741f8ef-ba9d-4a4d-a6b8-3a1f67b03e86" width="270" alt="Upgrading gear at the smithy"></a>
<a href="https://farmdelve.fyi"><img src="https://github.com/user-attachments/assets/5ab48f2d-e067-4040-8fd6-36dc939bd19c" width="270" alt="Fighting the boss"></a>

<a href="https://farmdelve.fyi"><img src="https://raw.githubusercontent.com/Artemis3753/farmdelve/main/docs/images/dungeon.png" width="600" alt="A tier 5 dungeon fight with the run timer, skill bar and damage meter"></a>

<sub>The village; harvesting, upgrading and the boss fight, recorded in the game; a tier 5 run with its damage meter.</sub>

**[Trend Portal](https://github.com/Artemis3753/trendportal-newsletter#automation-with-claude-code)** ([live site](https://trendportal.kr))

A site and weekly newsletter that let a client's two-person trend magazine reach
readers outside Instagram: about 1,500 site views a week, and an issue every
Friday since October 23, 2026. Claude Code routines run the editors' schedule,
trend feed and card-news drafts; reminder mail goes through a script that refuses
any address off an allowlist and sends each id once.
[How it is built](https://github.com/Artemis3753/trendportal-newsletter/blob/main/docs/TRANSIS.md)

<table>
<tr><td align="center" valign="top" colspan="3"><a href="https://trendportal.kr"><img src="images/trendportal-home.png" width="600" alt="The Trend Portal home page on a desktop, in Korean."></a><br><sub>Home page, desktop</sub></td></tr>
<tr><td align="center" valign="top" colspan="3"><a href="https://trendportal.kr"><img src="images/trendportal-cardnews.jpg" width="600" alt="The card-news list on the desktop home page, with a search box, category filters and six cards, in Korean."></a><br><sub>Card-news list, desktop</sub></td></tr>
<tr><td align="center" valign="top"><a href="https://trendportal.kr"><img src="https://raw.githubusercontent.com/Artemis3753/trendportal-newsletter/main/docs/img/site/phone-home.jpg" width="150" alt="The home page on a phone."></a><br><sub>Home, phone</sub></td><td align="center" valign="top"><a href="https://trendportal.kr"><img src="https://raw.githubusercontent.com/Artemis3753/trendportal-newsletter/main/docs/img/site/phone-post.jpg" width="150" alt="The top of a post on a phone."></a><br><sub>A post</sub></td><td align="center" valign="top"><a href="https://trendportal.kr"><img src="https://raw.githubusercontent.com/Artemis3753/trendportal-newsletter/main/docs/img/site/phone-board.jpg" width="150" alt="The reader tip board on a phone."></a><br><sub>Reader tips</sub></td></tr>
<tr><td align="center" valign="top"><a href="https://github.com/Artemis3753/trendportal-newsletter/blob/main/docs/TRANSIS.md"><img src="https://raw.githubusercontent.com/Artemis3753/trendportal-newsletter/main/docs/img/transis-schedule-email.png" width="184" alt="The morning reminder email, built from sample appointments. UI text translated from Korean."></a><br><sub>Schedule email</sub></td><td align="center" valign="top"><a href="https://github.com/Artemis3753/trendportal-newsletter#correspondent-tab"><img src="https://raw.githubusercontent.com/Artemis3753/trendportal-newsletter/main/docs/img/transis-feed.jpg" width="243" alt="The trend feed in the admin. UI text translated from Korean, thumbnails blurred."></a><br><sub>Trend feed</sub></td><td align="center" valign="top"><a href="https://github.com/Artemis3753/trendportal-newsletter#figma-plugins"><img src="https://raw.githubusercontent.com/Artemis3753/trendportal-newsletter/main/docs/img/figma/cardnews-assistant.jpg" width="249" alt="The Figma card-news assistant after packing a set of cards into a zip."></a><br><sub>Card-news export</sub></td></tr>
<tr><td align="center" valign="top" colspan="3"><a href="https://github.com/Artemis3753/trendportal-newsletter#card-news-helper-tab"><img src="https://raw.githubusercontent.com/Artemis3753/trendportal-newsletter/main/docs/img/transis-order-form.jpg" width="600" alt="The card-news helper tab in wp-admin with an empty order form. UI text translated from Korean."></a><br><sub>Card-news helper tab, wp-admin</sub></td></tr>
</table>

<sub>The schedule email, trend feed and helper tab are shown with the UI translated from Korean; the email uses sample data.</sub>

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
