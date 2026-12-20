# Changelog

What's new with the grope.dev Discord bot, newest first.

## 2026-12-20

### Added

- **#commands channel:** staff and moderators get their own channel in Staff for running bot commands, so they stay out of chat.
- **Vanity invite:** the server invite is now discord.gg/gropes. People removed for not verifying get it to rejoin, and it can be posted in chat without the invite filter blocking it.
- **#boosts channel:** a new channel in Community where the bot thanks everyone who boosts the server.

### Changed

- **Calmer messages:** bot messages are near-black now, and red is kept for warnings, moderation actions and errors. Buttons and titles lost their emoji, the ticket button says Close ticket, and error replies say what to do next.
- **3D banner:** bot messages, old ones included, now show the new 3D grope.dev banner.
- **Old posts get the new look:** changelog posts, giveaways and other messages the bot sent before the rename now show the grope.dev name, red colour, logo and banner.
- **Red look:** bot messages now use the grope.dev red and the new red banner.
- **New name:** the bot is now the grope.dev bot. Every message, button and link points to grope.dev.

## 2026-12-19

### New

- **Nitro and Booster badges on your page:** the bot now passes on your Nitro (from verifying) and whether you boost the illegal.photos server, so your page's Discord card can show those badges too.
- **Discord badges on your page:** the bot now reads your Discord profile badges, so the Discord card on your illegal.photos page can show them next to your name.
- **Request a feature:** new #request-a-feature channel with a button that opens a short form. Each request gets its own channel in a new staff-only Feature requests category. One request per person every 10 minutes.
- **Giveaways:** staff can run giveaways with /giveaway. Press Enter on one to join (again to leave); the bot picks the winners when time runs out, pings them, and staff can reroll.
- **Giveaway host:** giveaways show the host's name and profile picture at the top.
- **Giveaway end time:** giveaways can end at a date and time you pick, like 2026-12-25 6pm, in Eastern, Central, Mountain, Pacific or UTC time.

### Changed

- **No more waitlist:** /waitlist is gone. Site admins still send one person an invite code by DM with /invite user. #site-feed shows signups and DM invites.

## 2026-12-18

### Fixed

- **Clearer bot log:** the bot now prints a one-line summary after it syncs live status and after each verify check, so a quiet log never looks stuck.

### New

- **Pick your pings:** new #get-roles channel with buttons for Announcement, Changelog and Giveaway pings. Tap to turn one on or off. New changelog posts ping Changelog Pings, and there's a new #giveaways channel.
- **Invites by DM:** /waitlist joins the Discord waitlist and shows your place in line. Site admins send invite codes by DM with /invite, to one person or the next few in line.
- **Feeds:** new changelog entries for the site and the bot post to #changelog, and new GitHub issues show up in #bugs tagged From GitHub. Staff see signups and waitlist joins in #site-feed.
- **Bot status:** the bot's status now rotates through pages made, total views, the latest change and illegal.photos.
- **Tickets:** Open ticket makes a private #ticket-yourname channel with staff, one per person. Close saves a transcript to #ticket-logs and removes the channel.
- **Moderation:** /warn, /timeout, /kick, /ban, /unban, /case and /cases for Staff and Moderators. Every action is a numbered case in #mod-log, including bans, kicks and timeouts done from Discord's own menus.
- **Roles from your page:** linking Discord gives you Member, Premium gets Premium, site admins get Staff, all within a minute. Boosting the server gives your page the Booster badge.
- **/page and /stats:** show anyone's page as a card, or your own last 7 days of views and clicks.
- **/admin:** site admins can look people up, make invites, give or take badges and reset pages from Discord. Every use is logged in #mod-log.
- **New look for bot messages:** every embed now has the illegal.photos logo tile at the top and an animated banner at the bottom. Welcome messages keep your avatar at the top.
- **Preview your Discord status:** the bot keeps your live status for the editor as soon as Discord is linked, so you see it before you save. Your page only shows it once you turn it on.
- **#welcome:** the bot welcomes each person by name in #welcome when they verify, instead of one welcome message in #general.
- **Help and bug forums:** #help and #bugs are forums now, so every question, bug or idea gets its own post with tags (Question, Solved, Bug, Feature request).
- **Live status on your page:** the bot now shares your Discord status, activity, Spotify song and Discord avatar with your illegal.photos page, so you no longer need the Lanyard server.
- **Verify to get in:** new members verify with their illegal.photos account at illegal.photos/verify, and the server unlocks within seconds. Discord accounts under 7 days old wait until they are 7 days old. People who don't verify within 8 days are removed, and can rejoin any time.
- **The bot is born:** it builds the whole illegal.photos Discord server (channels, roles, permissions, AutoMod and the welcome, rules, verify and ticket messages) and keeps it in shape.
