# Jihwan Oh

Junior full-stack developer who automates real workflows with Claude Code, shipping a live site and editor tooling for a 75K-follower magazine.

## Work

**[FarmDelve](https://github.com/Artemis3753/farmdelve)** ([play it](https://farmdelve.fyi) · [devlog](https://github.com/Artemis3753/farmdelve#-devlog-2-december-2026))

A browser game where farming feeds gear upgrades and a timed dungeon, on React,
Express and PostgreSQL. Every write runs in one transaction with row locks taken
in one fixed order, to avoid double-spends and deadlocks. Playable now on AWS
(EC2 behind CloudFront), with CI that tests every pull request: I typed the
Docker setup and GitHub Actions workflow and deployed it myself, and Claude Code
converted the server to strict TypeScript under my direction.

<p>
<a href="https://farmdelve.fyi"><img src="https://raw.githubusercontent.com/Artemis3753/farmdelve/main/docs/images/village.png" width="49%" alt="The FarmDelve village with the greenhouse, smithy, shelter and dungeon entrance"></a>
<a href="https://farmdelve.fyi"><img src="https://raw.githubusercontent.com/Artemis3753/farmdelve/main/docs/images/dungeon.png" width="49%" alt="A tier 5 dungeon fight with the run timer, skill bar and damage meter"></a>
</p>

<p>
<a href="https://farmdelve.fyi"><img src="https://github.com/user-attachments/assets/5a7719c7-7165-47e1-b80f-6904b697e060" width="32.5%" alt="Harvesting a crop"></a>
<a href="https://farmdelve.fyi"><img src="https://github.com/user-attachments/assets/1741f8ef-ba9d-4a4d-a6b8-3a1f67b03e86" width="32.5%" alt="Upgrading gear at the smithy"></a>
<a href="https://farmdelve.fyi"><img src="https://github.com/user-attachments/assets/5ab48f2d-e067-4040-8fd6-36dc939bd19c" width="32.5%" alt="Fighting the boss"></a>
</p>

<sub>The village and a tier 5 run with its damage meter; below, harvesting, upgrading and the boss fight, recorded in the game.</sub>

**[Trend Portal](https://github.com/Artemis3753/trendportal-newsletter#automation-with-claude-code)** ([live site](https://trendportal.kr))

A site and weekly newsletter that let a client's two-person trend magazine reach
readers outside Instagram: about 1,500 site views a week, and an issue every
Friday since October 23, 2026. Claude Code routines run the editors' schedule,
trend feed and card-news drafts; reminder mail goes through a script that refuses
any address off an allowlist and sends each id once.
[How it is built](https://github.com/Artemis3753/trendportal-newsletter/blob/main/docs/TRANSIS.md)

<p>
<a href="https://trendportal.kr"><img src="images/trendportal-home.png" width="49%" alt="The Trend Portal home page on a desktop, in Korean."></a>
<a href="https://trendportal.kr"><img src="images/trendportal-phones.jpg" width="49%" alt="The home page, a post and the reader tip board on a phone, in Korean."></a>
</p>

<sub>Home page on a desktop; home, a post and reader tips on a phone.</sub>

<p>
<a href="https://trendportal.kr"><img src="images/trendportal-cardnews-list.jpg" width="49%" alt="The card-news list on the desktop home page, with a search box, category filters and six cards, in Korean."></a>
<a href="https://github.com/Artemis3753/trendportal-newsletter#card-news-helper-tab"><img src="images/trendportal-helper-tab.jpg" width="49%" alt="The card-news helper tab in wp-admin with an empty order form. UI text translated from Korean."></a>
</p>

<sub>Card-news list on the site; the card-news helper tab in wp-admin.</sub>

<p>
<a href="https://github.com/Artemis3753/trendportal-newsletter/blob/main/docs/TRANSIS.md"><img src="images/transis-email.jpg" width="32.5%" alt="The morning reminder email, built from sample appointments. UI text translated from Korean."></a>
<a href="https://github.com/Artemis3753/trendportal-newsletter#correspondent-tab"><img src="images/transis-feed.jpg" width="32.5%" alt="The trend feed in the admin. UI text translated from Korean, thumbnails blurred."></a>
<a href="https://github.com/Artemis3753/trendportal-newsletter#figma-plugins"><img src="images/figma-export.jpg" width="32.5%" alt="The Figma card-news assistant after packing a set of cards into a zip."></a>
</p>

<sub>Schedule email, trend feed and card-news export. The email, feed and helper tab are shown with the UI translated from Korean; the email uses sample data.</sub>

**[Minecraft Server Companion](https://github.com/Artemis3753/minecraft-companion-Jihwan)** ([demo video](https://youtu.be/STs8S6lfzRQ))

A React + Express dashboard for running a Minecraft server without sitting at its
PC. RCON reports every failure as a success reply, so the API translates replies
into 404 and 409. Changes need a token, and the stop button and whitelist removal
ask for a second confirmation.

<a href="https://youtu.be/STs8S6lfzRQ">
  <img src="images/minecraft-thumbnail.png" width="49%" alt="Minecraft Server Companion dashboard asking to confirm before stopping the server. Opens the demo video.">
</a>

## How I work with Claude Code

- **Tests:** Claude Code writes them, and CI runs them on every pull request.
  - FarmDelve: I approved most case lists before the tests were written, and [docs/test-plan.md](https://github.com/Artemis3753/farmdelve/blob/main/docs/test-plan.md) marks what I have not reviewed. A ruleset blocks merging until CI passes.
  - Trend Portal: [143 tests](https://github.com/Artemis3753/trendportal-newsletter/tree/main/tests) in Python, PHP and Node, from case lists I approved, with outside services faked. Four bugs they found are [recorded as expected failures](https://github.com/Artemis3753/trendportal-newsletter#known-gaps) and not yet fixed.
  - Minecraft Server Companion: [13 tests](https://github.com/Artemis3753/minecraft-companion-Jihwan#tests) on the login protection; I approved the behaviour. RCON reply parsing and the screens are not tested.
- **Design decisions:** [CLAUDE.md in FarmDelve](https://github.com/Artemis3753/farmdelve/blob/main/CLAUDE.md): before offering options on a combat or stat decision, Claude Code looks up how WoW and Fellowship solved it and puts the comparison into the options.
- **Client work:** the requirements and decisions for Trend Portal are mine, and I check the results by hand on a phone and a desktop.
- **Routine instructions and their limits:** [transis/PROMPT.md](https://github.com/Artemis3753/trendportal-newsletter/blob/main/transis/PROMPT.md) and [docs/TRANSIS.md](https://github.com/Artemis3753/trendportal-newsletter/blob/main/docs/TRANSIS.md), which list what code enforces and what rests only on the instructions.
- **Project rules:** [CLAUDE.md in Minecraft Server Companion](https://github.com/Artemis3753/minecraft-companion-Jihwan#how-i-work-with-claude-code): no credentials in the repo, destructive actions confirmed, no whole features unprompted.
- No hooks or custom commands.

[LinkedIn](https://www.linkedin.com/in/jihwan-oh-dev/) · yd30421@gmail.com
