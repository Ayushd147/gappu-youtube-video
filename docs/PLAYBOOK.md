# Channel Playbook

Read this when planning content, titles, thumbnails, growth or money. It is not needed for coding tasks.

## 1. Positioning
- **Channel promise:** "Gappu aur Chiku ke saath seekho" (learn good habits, numbers, words and stories with friends)
- **Audience:** kids 2–7, but **parents choose what plays**. Titles and thumbnails must look safe, educational and high-quality to parents.
- **Language:** start with Hindi. It is less crowded than English kids' content, and the audience is huge. Add English versions later by reusing the same visuals with a new voice track (the cheapest way to double output).

## 2. Content pillars (rotate weekly)
| Pillar | Example | Why it works |
|---|---|---|
| Good habits story | "Gappu brushing nahi karta" | Parents search for these and they get rewatched |
| Learning | Numbers 1–10, colours, fruits, Hindi varnamala, shapes | Evergreen search traffic |
| Original song | "Haath dho lo" song | Highest rewatch rate for kids |
| Quiz / guess | "Kaun sa janwar hai?" | Interactive, good retention |
| Festival special | Diwali, Holi, Raksha Bandhan | Seasonal spikes. Publish 7–10 days early |

## 3. Episode formula (story)
1. **0–5s:** character + problem ("Gappu ka daant dard kar raha hai!")
2. **Setup:** why it happened (bad habit)
3. **Attempt:** tries the wrong way, funny failure
4. **Help:** Chiku or Bhaiya teaches the right way, with the catchphrase
5. **Success:** happy ending, the lesson repeated in one line
6. **End card:** short song or recap, then the next episode

Repeat the key word or lesson 3+ times. Kids learn by repetition and parents notice it.

## 4. Titles and thumbnails
- **Title:** `[Character] + [problem/topic] | [benefit] | Hindi Kids Story`
  Example: `Gappu Ne Daant Saaf Nahi Kiye 🦷 | Good Habits | Hindi Cartoon for Kids`
- **Thumbnail:** one character's big face with a clear emotion, one object, max 3 words, bright saturated background, the same layout every time (a recognizable brand)
- Make 2 thumbnail options per video and use YouTube's thumbnail test when available

## 5. Publishing rhythm
- 2 long videos/week (fixed days, e.g. Tue + Fri) plus 3–5 Shorts/week cut from them
- Build playlists by pillar. Kids' viewing is autoplay-driven, so playlists and series matter more than subscribers
- After 20+ videos, upload compilations (e.g. "Gappu ki 5 kahaniyan – 20 min"). Long watch time with no new work.

## 6. Money (in order of when it starts)
1. **YouTube Partner Program.** Check the current requirements on YouTube's help pages. Kids' ad rates are low, so volume and watch time matter.
2. **Printables.** Colouring pages and worksheets with your characters (sell on your own site or Instamojo/Gumroad). Claude can generate the content.
3. **Compilations and longer videos.** More watch hours, more ad revenue.
4. **Licensing.** Once the characters are known: books, merch, preschool apps or school content.
Note: "Made for Kids" disables comments, memberships, end screens and personalized ads. Plan income beyond ads from day one.

## 7. YouTube rules (protect the channel)
- Mark every video "Made for Kids"
- Avoid "inauthentic/mass-produced" content: every episode has a real story, a real lesson, and varies in content
- No famous characters, copyrighted songs, or modern versions of others' rhymes
- Nothing scary, violent, dangerous to imitate, or misleading in thumbnails (YouTube enforces kids' quality rules strictly)
- AI voice and AI visuals are fine. Keep a human in the loop for story quality.

## 8. Metrics to watch (weekly)
- **Avg view duration / retention graph:** where kids drop off. Fix the hook and pacing there.
- **CTR:** below ~4% means a weaker thumbnail or title
- **Which pillar wins:** make more of the winners and drop the losers after 8–10 videos
- Ignore subscriber count early. Kids rarely subscribe.

## 9. Monthly batch workflow (lowest effort)
1. One Claude chat: "Give 8 episode ideas for next month across the pillars" → pick 8
2. Per idea: "Write episode JSON for [idea] following CLAUDE.md format" → save to `episodes/`
3. `npm run episode` for each → review the MP4 at 1.5x speed → fix only what's wrong
4. Write titles, descriptions and thumbnail text in one batch prompt
5. Schedule everything in YouTube Studio

## 10. Saving Claude Code tokens (habits)
- Start each task fresh with `/clear`. Use `/compact` in long sessions.
- Give one clear task per message: "Add a Quiz scene", not "improve the video".
- Point to exact files: "edit src/scenes/Quiz.tsx".
- Write episode scripts in claude.ai chat (cheaper). Use Claude Code only for code and running commands.
- Use a lighter model for routine edits and the strongest model only for new features or bugs.
- Once the pipeline works, a new episode needs 0 code changes: just a JSON file.

## 11. 90-day plan
- **Weeks 1–2:** finish the pipeline + 3 characters + 2 pilot episodes
- **Weeks 3–6:** 2 videos/week + Shorts. Test all 5 pillars.
- **Weeks 7–10:** double down on the top 2 pillars, start playlists, first compilation
- **Weeks 11–13:** launch the first printable pack, start English versions of the top videos