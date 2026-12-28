# Grok Imagine — production prompt pack

Project: Я-Зарядка AI overview film  
Target: 16:9, 1080p, 30 fps, 10 clips × 12–15 seconds. Generate silent clips where possible; final Russian narration, subtitles, music and CTA are added in the edit. Do not rely on Grok to render legible Russian text or exact URLs.

## Shared visual bible (paste into every prompt)

Original family-friendly 2D/2.5D cutout animation, combining editorial paper-cut illustration and bold high-contrast vector infographic design. Rich teal, leaf green, warm yellow, coral and clean cream palette; rounded expressive shapes, layered paper depth, subtle paper grain, soft directional shadows, smooth deliberate camera moves, polished educational explainer. Consistent recurring cast in every shot: one school-age child with short dark hair, teal hoodie and mustard trousers; one caring adult parent in a coral sweater; one small friendly turquoise-and-yellow floating robot assistant named Pico, rounded compact body, expressive digital eyes, tiny arms, no resemblance to known copyrighted characters. Warm, optimistic, inclusive, calm, safe for children. Keep character design, clothing, proportions, palette and rendering style identical across all clips. No logos copied from other brands, no watermarks, no gibberish text, no legible UI text, no random letters, no extra fingers, no distorted anatomy. Compose important subjects in the center-safe area for 16:9.

## Clip 01 — Hook: many things become one journey (15 s)

A school-age child stands in a bright, uncluttered room, looking at separate floating symbols for movement, learning, drawing, helping at home and saving toward a goal. The symbols swirl together into one colorful illustrated adventure map beneath the child's feet. Camera starts close on the child's curious face, then smoothly pulls back and arcs over the map as its paths light up. End with the child taking the first step onto the map. No text.

## Clip 02 — The whole project (15 s)

The same child and the same small turquoise-and-yellow robot Pico explore a large floating circular world made of connected colorful islands. Each island clearly depicts a different activity: exercise mat and sneakers; number puzzle and geometric shapes; savings jar and goal star; paints and sketchbook; helping hands and a growing plant. The adult parent appears warmly in the background, joining the child. Camera makes one smooth orbit, revealing all islands as parts of one family platform. No text, no readable interface.

## Clip 03 — Movement and Pico (15 s)

The same child performs simple safe warm-up movements on a soft exercise mat in a sunny room: gentle arm raises, side stretch and marching in place. Pico floats nearby, encouraging with friendly animated eyes and small gestures. A subtle translucent motion outline follows the child's movement, with a few abstract count markers but no numerals. Camera tracks gently from medium-wide to a closer side angle. Safe, age-appropriate movement; no risky stunts or medical claims.

## Clip 04 — Mathematics and logic (12 s)

The same child sits at a bright table solving a playful visual puzzle. Colorful geometric shapes and number tiles form a sequence; the child moves one piece into the missing space and the whole pattern blossoms into a satisfying animated structure. Pico reacts with a cheerful nod. Camera glides over the tabletop, then rises to show the child's focused, happy expression. No readable text or digits.

## Clip 05 — Financial literacy and goals (15 s)

The same child chooses a personal goal represented by a small model bicycle inside a glowing glass savings jar. Around it, four clear visual metaphors appear: a goal star, a simple plan path, coins being saved one by one, and a thoughtful choice between needs and wants. The child places one token into the jar; the goal model becomes a little brighter. Adult watches supportively. Educational metaphor only; no bank logos, no real currency promises, no automated payout imagery. No text.

## Clip 06 — Family motivation and reward agreement (15 s)

The same adult parent and child sit together at a table. The adult places a simple illustrated task card showing watering a plant, then places a separate reward card showing a family outing. The child completes the task by watering the plant; the child marks the task card as done; the adult checks and confirms it with a warm nod. Only then a small symbolic star token moves toward the child's goal jar. Make it unmistakable that the adult chooses and confirms the task and reward; the platform does not pay money automatically. No readable text, no currency symbols.

## Clip 07 — Creativity (12 s)

The same child paints at a large sheet of paper. Bright brush strokes rise into the air and transform into playful paper-cut creatures, a colorful landscape and a handmade paper rocket, then settle back into the child's artwork. Pico watches, delighted. Camera sweeps across the artwork and returns to the child's proud expression. Show creativity as an expressive activity, not a specific app feature or interface. No text.

## Clip 08 — Good deeds and healthy routines (12 s)

A gentle sequence in one continuous illustrated environment: the child helps an adult carry groceries, waters a small plant, then prepares a glass of water and places a book beside the bed. Each action leaves a small warm heart-shaped spark that joins a growing garden of good deeds. The adult participates naturally. Keep it grounded, everyday and non-preachy; no medical claims. Camera pans smoothly between actions. No text.

## Clip 09 — Family growing together (12 s)

The same child and adult stand together on the colorful adventure map from clip 02. They choose the next path together while Pico floats beside them. The islands representing movement, learning, money skills, creativity and helping others connect into one continuous route. Camera slowly rises into a wide view, showing the family at the center of a welcoming world. Warm sense of shared progress, no competition, no leaderboard, no text.

## Clip 10 — Brand end card background (12 s)

Create a clean, premium end-card background in the same original paper-cut/vector style. The child, adult and Pico stand together on the lower-right side, smiling toward the viewer. Leave a large completely empty cream-colored area on the left and center for later-added title, website, Android download and crowdfunding links. Soft teal and yellow shapes frame the edges; subtle floating paper confetti, restrained motion, stable camera, high contrast, uncluttered. Absolutely no generated words, letters, logos, QR codes or URLs.

## Generation and editing notes

1. Generate each clip separately at 16:9, 1080p if available, 12–15 seconds. If the interface caps a clip at a shorter duration, generate multiple shots per scene and keep the same reference images.
2. First generate a clean character reference still for the child, adult and Pico. Reuse those exact reference images for every clip using Grok's reference-image feature when available. If available, use the same voice reference only if a character speaks; preferred workflow is silent clips plus one consistent Russian voiceover added in post.
3. Keep the clips silent (set generate_audio=false in the API) to avoid inconsistent dialogue/music. The Russian narration in narration.txt remains the single source of truth.
4. Do not ask the model to draw Russian captions, URLs, app screens or logos. Add verified typography and exact links in post-production.
5. Assemble clips in the storyboard order, trim to narration, add Russian subtitles, gentle licensed music and restrained sound effects. Final CTA must show:
   - https://я-зарядка.рф
   - https://rustore.ru/catalog/app/app.vercel.yazaryadka
   - https://planeta.ru/campaigns/ya-zaryadkaai
6. Review every generated clip for character consistency, malformed hands/faces, factual implications, safe movement, and accidental text before accepting it.

## Execution status

This file is a production prompt pack, not a rendered video. No Grok account session or xAI API key is connected to this repository workflow. Do not commit API keys to GitHub. To automate generation through the xAI API, configure XAI_API_KEY as a local environment variable or an encrypted CI secret only after the account owner authorizes that use.
