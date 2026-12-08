---
title: QuickyHug HUD Manual
sidebar: home_sidebar
permalink: quickyhug-manual.html
keywords: quickyhug, hug hud, couple, manual, help, partner, pose
toc: true
---

QuickyHug is a hug HUD for two. You wear it, pick a pose and a partner nearby, and both of you are animated together. Your avatar follows your partner, so you can hug anywhere without furniture. The arrows of the HUD fine-tune your position; the HUD remembers it for every partner and pose.

{% include note.html content="Draft. Screens and numbers follow HUD version 1.1." %}

{% include important.html content="Before your first hug, set one debug setting in your viewer: <b>AvatarRotateThresholdSlow = 2</b> (default 60). Without it, small turns only show after several clicks, and you and your partner don't face each other exactly. Press <b>Ctrl + Alt + Shift + S</b>, type <b>Rotate</b> and change the value to <b>2</b>. Your partner should set it too. Step by step and RLV: <a href='quickyhug-viewer-settings.html'>Recommended viewer settings</a>." %}

## Wearing the HUD

1. Find **QuickyHug HUD** in your inventory and choose **Add** (or **Wear**). It attaches as a HUD.
2. A new HUD starts switched off: you only see one round button with the hug symbol (two figures with a heart).
3. Click it to switch the HUD on. The button row appears, and a chat line tells you the next step.

## Starting a hug

1. Click the menu button **☰** (13 in the picture below). Without a hug it opens the main menu:
   - **[PARTNER]**: start a hug. The list of people within 20 m opens: choose your partner. Then the pose menu opens. A name marked **(allowed)** has already allowed the animation, so the hug starts without asking again.
   - **[WALK]**: walk beside someone. Choose the person in the list; while they walk, you walk next to them, and when they stop, you stop. Your arrow keys pause it, so you can still step aside. With RLV you also accept their teleports. While it runs, the button is called **[STOP WALK]**. A hug ends it.
   - **[ADD POSE]**: rezzes the Hug Box in front of you right away (see [Poses](quickyhug-poses.html)).
   - **[FAST HUG]**: only when an animation whose name starts with `Standing@OpenHug` is in the HUD. You walk up to the nearest person and hug them from the front; they are not asked and not animated. With a distance in the name, like `Standing@OpenHug@80`, the two of you stand side by side instead of one above the other. The HUD panel appears: the arrows adjust the position and the HUD saves it like in a hug. **☰** opens the pose menu: choosing a pose asks the person for a real hug. The person and settings corners offer **End Hug** and **Reset Pos**, the off button ends the FastHug. Swap and Resync have no effect, the person plays no animation.
   - **[SETTINGS]**: PG and **[POSES]** (edit, sort and load poses, see [Poses](quickyhug-poses.html)). **[HELP]** and **[CANCEL]**.

   Each dialog opened from here has **[BACK]** to return to the main menu. During a hug, ☰ opens the pose menu directly.
2. In the pose menu, choose the pose. It names your partner ("Choose a pose to hug ..."). To hug someone else, close it and use **[PARTNER]** in the main menu again.
3. Your partner gets a permission request to be animated. Only once they accept does the hug start: following, lowering, camera and both animations, and the full HUD opens. If they decline or do not answer within about a minute (they get one reminder), there is no hug.

Each of you plays one animation of the pose: you play yours (the one you marked as yours when adding the pose, or the one that fits your avatar), your partner the other one. **Swap** (4) trades them any time. Hugs between any two avatars work the same way.

Your partner does not need a HUD. If they don't answer the request, they get a short reminder after 20 seconds.

{% include tip.html content="When the hug starts, your partner gets a chat hint: they can type <code>/11 pose</code> to choose a pose themselves, <code>/11 adjust</code> to adjust the position and <code>/11 stop</code> to end the hug." %}

## The button row

The button row is always visible while the HUD is switched on, with or without a hug.

<figure class="hud-map" style="max-width:600px;margin:1.5rem auto">
<svg width="100%" viewBox="0 0 600 190" role="img" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<title>QuickyHug button row</title>
<desc>The four buttons of the QuickyHug button row with numbered callouts.</desc>
<image href="images/QuickyHug-block.png" xlink:href="images/QuickyHug-block.png" x="44" y="50" width="512" height="128"/>
<g stroke="#5b6b7e" stroke-width="1.2">
<line x1="108" y1="32" x2="108" y2="54"/>
<line x1="236" y1="32" x2="236" y2="54"/>
<line x1="364" y1="32" x2="364" y2="54"/>
<line x1="492" y1="32" x2="492" y2="54"/>
</g>
<g font-family="Arial,Helvetica,sans-serif" font-size="13" text-anchor="middle">
<circle cx="108" cy="20" r="12" fill="#1f80c0"/><text x="108" y="20" fill="#fff" dominant-baseline="central">12</text>
<circle cx="236" cy="20" r="12" fill="#1f80c0"/><text x="236" y="20" fill="#fff" dominant-baseline="central">13</text>
<circle cx="364" cy="20" r="12" fill="#1f80c0"/><text x="364" y="20" fill="#fff" dominant-baseline="central">14</text>
<circle cx="492" cy="20" r="12" fill="#1f80c0"/><text x="492" y="20" fill="#fff" dominant-baseline="central">15</text>
</g>
</svg>
<figcaption>Button row</figcaption>
</figure>

12. **Turn left**: turns you 10° to the left. Works with and without a hug.
13. **Poses**: opens the pose menu. Without a hug, choosing a pose starts one (see above).
14. **Turn right**: turns you 10° to the right.
15. **Power**: switches the HUD off. A running hug ends, and only one round button with the hug symbol stays. Click it to switch the HUD on again.
{: start="12"}

## The HUD during a hug

While you hug, the control cross opens below the button row. The numbers match the list that follows.

<figure class="hud-map" style="max-width:640px;margin:1.5rem auto">
<svg width="100%" viewBox="0 0 760 430" role="img" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<title>QuickyHug HUD control map</title>
<desc>The HUD during a hug with numbered callouts pointing to each control.</desc>
<defs><marker id="qharrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" stroke="context-stroke" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<image href="images/QuickyHug-HUD.png" xlink:href="images/QuickyHug-HUD.png" x="118" y="24" width="500" height="386"/>
<g stroke="#5b6b7e" stroke-width="1.2" fill="none">
<line x1="52" y1="81" x2="150" y2="81" marker-end="url(#qharrow)"/>
<line x1="52" y1="211" x2="150" y2="211" marker-end="url(#qharrow)"/>
<line x1="52" y1="349" x2="150" y2="349" marker-end="url(#qharrow)"/>
<line x1="262" y1="406" x2="322" y2="312" marker-end="url(#qharrow)"/>
<line x1="262" y1="48" x2="322" y2="114" marker-end="url(#qharrow)"/>
<line x1="466" y1="16" x2="512" y2="40" marker-end="url(#qharrow)"/>
<line x1="630" y1="16" x2="592" y2="40" marker-end="url(#qharrow)"/>
<line x1="703" y1="132" x2="528" y2="132" marker-end="url(#qharrow)"/>
<line x1="703" y1="214" x2="590" y2="214" marker-end="url(#qharrow)"/>
<line x1="703" y1="302" x2="528" y2="302" marker-end="url(#qharrow)"/>
</g>
<g font-family="Arial,Helvetica,sans-serif" font-size="13" text-anchor="middle">
<circle cx="422" cy="217" r="11" fill="#1f80c0"/><text x="422" y="217" fill="#fff" dominant-baseline="central">1</text>
<circle cx="40" cy="81" r="12" fill="#1f80c0"/><text x="40" y="81" fill="#fff" dominant-baseline="central">3</text>
<circle cx="40" cy="211" r="12" fill="#1f80c0"/><text x="40" y="211" fill="#fff" dominant-baseline="central">6</text>
<circle cx="40" cy="349" r="12" fill="#1f80c0"/><text x="40" y="349" fill="#fff" dominant-baseline="central">4</text>
<circle cx="250" cy="415" r="12" fill="#1f80c0"/><text x="250" y="415" fill="#fff" dominant-baseline="central">2</text>
<circle cx="250" cy="40" r="12" fill="#1f80c0"/><text x="250" y="40" fill="#fff" dominant-baseline="central">8</text>
<circle cx="455" cy="12" r="12" fill="#1f80c0"/><text x="455" y="12" fill="#fff" dominant-baseline="central">10</text>
<circle cx="642" cy="12" r="12" fill="#1f80c0"/><text x="642" y="12" fill="#fff" dominant-baseline="central">11</text>
<circle cx="715" cy="132" r="12" fill="#1f80c0"/><text x="715" y="132" fill="#fff" dominant-baseline="central">7</text>
<circle cx="715" cy="214" r="12" fill="#1f80c0"/><text x="715" y="214" fill="#fff" dominant-baseline="central">5</text>
<circle cx="715" cy="302" r="12" fill="#1f80c0"/><text x="715" y="302" fill="#fff" dominant-baseline="central">9</text>
</g>
</svg>
<figcaption>QuickyHug HUD during a hug</figcaption>
</figure>

1. **Poses**: opens the pose menu to change the pose (same as 13). The menu opens on the page of the current pose.
2. **Partner**: **End Hug** ends the hug, **New Partner** picks someone else nearby with the same pose, **Stop Partner** stops only your partner's animation.
3. **Resync**: restarts both animations at the same moment. The HUD does this once by itself, 3 seconds after a hug starts or the pose changes, and after your partner allows the animation. Use it when the two of you drift apart later, which happens over time on looped animations.
4. **Swap**: you and your partner trade animations.
5. **Move**: moves you forward, back, left and right, as seen from your camera. The three arrows per direction move 1 cm, 5 cm and 10 cm (the outer arrow moves furthest).
6. **Up / down**: raises or lowers you in the same three steps.
7. **End hug**: ends the hug. The HUD stays switched on.
8. **Help**: opens the help dialog, see [Help](#help).
9. **Settings**: see [Settings dialog](#settings-dialog).
10. **Size + / −**: makes the whole HUD bigger or smaller on your screen.
11. **Minimize**: folds the HUD to a small round button with the hug symbol. The hug keeps running; click the button to open the HUD again.

<figure style="max-width:120px;margin:1rem auto;text-align:center">
<img src="images/QuickyHug-minimized.png" alt="Minimized HUD" width="96" height="96"/>
<figcaption>Minimized</figcaption>
</figure>

## Help

The **?** on the HUD (8), the **Help** button in the settings dialog and in the pose edit dialog all open the same help dialog:

| Button | What it does |
|---|---|
| Manual | opens this manual in your browser |
| Marketplace | opens the QuickyHug page on the Second Life Marketplace |
| Support | opens the Quicky support group. Join it to ask questions. |
| Info | lists the HUD's scripts and versions in chat. Add these lines when you ask for support. |

<!-- TODO: Marketplace-Button erscheint erst, wenn HELP_URL_MP in hudcontrol gesetzt ist. -->

## Adjusting your position

Every move with the arrows (5, 6) and every turn (12, 14) is saved automatically, a moment after your last click:

- **For this partner and this pose.** Next time you hug the same person with the same pose, you are right back in place.
- **As your own start position** for this pose. With a partner you haven't hugged in this pose before, the HUD starts from your last adjustment.

**Settings > Reset Pos** forgets both and goes back to the creator's default for this pose.

{% include note.html content="Positions are stored for the animation you play. When you swap (4), the HUD works out the matching position for the other animation." %}

## Settings dialog

| Button | What it does |
|---|---|
| [POSES] | edit, sort and load poses, see [Poses](quickyhug-poses.html) |
| Reset Pos | back to the default position for this pose (see above) |
| Switch Lead | your partner leads and you follow them, or back (see below) |
| PG | hides the menu named **Adult** and everything in it, for you and your partner. The button shows the state: `PG: on` or `PG: off`. |

Without a hug, open it with **[SETTINGS]** in the main menu. It then shows **[POSES]** and PG; **[BACK]** in the pose editor returns here.

## Switch Lead: let your partner walk

Normally you follow your partner: they can walk, and you stay in your pose with them. **Switch Lead** turns this around: you walk freely and your partner follows you.

1. Your partner wears the **QuickyHug partner attachment**. You can give it to them; it is copy and transfer.
2. During a hug, choose **Settings > Switch Lead**. Your partner gets a dialog and agrees.
3. To switch back, choose **Switch Lead** again, or your partner clicks their attachment.

## Your partner's commands

Your partner types in local chat:

| Command | What it does |
|---|---|
| `/11 pose` | opens the pose menu for them. It stays open after each choice, so they can try several poses; **[CANCEL]** closes it. |
| `/11 adjust` | opens the adjust menu for them |
| `/11 stop` | ends the hug |

Only your current partner can use them; anyone else saying them is ignored.

### Adjust menu for your partner

Your partner can fine-tune the hug position themselves, with `/11 adjust` or the **[ADJUST]** button in their pose menu. You get a chat note when they do.

It is laid out like a control pad, the same as the adjust pad of QuickySitter:

| | | |
|---|---|---|
| ○ Small step | ● Middle step | ○ Large step |
| ⇑ Up | ▲ Fwd | ⇓ Down |
| ◄ Left | ⟳ Resync | Right ► |
| ↺ Turn + | ▼ Back | Turn - ↻ |

- **Arrows** move relative to your partner's camera, like the arrows on the HUD. The first time, SL asks your partner to allow camera tracking. Without it, the arrows follow the way your partner is facing.
- **Steps**: small 1 cm, middle 5 cm, large 10 cm. Turning is always 10 degrees, like the turn buttons of the HUD.
- **Resync** restarts both animations in sync.

The pad stays open after each click. It closes with the viewer's **Ignore** button, after 60 seconds without a click or when the hug ends. Changes are kept for this partner, just like your own adjustments.

## Sitting

When you start a hug while sitting, the HUD only plays the animations: no following, no turning. Stand up first for the full function.

## Troubleshooting

| What you see | What to do |
|---|---|
| The hug does not start | Your partner has to accept the permission request. Start the hug again with the same person to ask once more. |
| Small turns only show after several clicks | Set the debug setting from [Recommended viewer settings](quickyhug-viewer-settings.html). |
| You are pushed away from your partner | Move up a few centimetres (6). Very tall avatars can still bump into each other. |
| "Can't reach the hug position" in chat | Something is in the way, for example a low ceiling or a tall partner avatar. The HUD holds you where you are instead of pushing. Move to a free spot or adjust with the arrows. |
| The animations drift apart | Click Resync (3). |
| Anything else | Click **Help (8) > Info** and send the chat lines with your question. |
