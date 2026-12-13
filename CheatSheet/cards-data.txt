/*
  Version History
  12-13-2026 Point the default-behavior card to Instructions for Claude and Styles.
  09-04-2026 Split Continue in new chat into simple and thorough Favorites cards.
  09-04-2026 Expand Continue in new chat with a comprehensive current-state handoff prompt.
  05-15-2026 Add Open new chat preload with prompt card at the top of tier 3.
  05-04-2026 Add Programming/html topic, update Check My Thinking directives, and tag applicable cards.
  04-28-2026 Add Using Triggers reference card at the top of tier 3.
  04-28-2026 Update Fix my input directives, remove Stay on Topic, and consolidate task-focus card.
  04-22-2026 Rename two tier 1 cards, add Keep me focused on task and Concise Coworker cards, and recalculate topics including favorites for the new cards.
  04-13-2026 Update help text for all cards with simple intern-friendly when-and-why guidance.
  04-13-2026 Update standard card directives with approved human-readable one-idea-per-line revisions.
  04-13-2026 Rename card type field to topics and add topic-filtered one-liners with All view under Single line examples.
  04-13-2026 Reorder cards in file by tier then sortOrder and keep Directives vs. Prompts and Define the Meaning first in tier 3.
  04-13-2026 Move Directives vs. Prompts Definition to top of tier 3, place Define the Meaning second, and tighten card wording.
  04-13-2026 Move Generate instructions only to the top of tier 1.
  04-13-2026 Add Directives vs. Prompts Definition at the top of tier 1 and move Single line examples to second in tier 1.
  04-13-2026 Rename selected cards, add favorites to selected cards, update one card directives, move Generate instructions only to top of tier 1, and delete Make a Clean Copy.
  04-08-2026 Change Quick Commands - choose one to directivesType paste and recalculate its applicable topics.
  04-08-2026 Remove What Goes in Memory, Pause if Stuck, and Hard Rules; rename Quick Commands and change its type.
  04-08-2026 Preserve all existing topic tags, condense directives, and simplify titles.
  04-03-2026 Add required `modifiedBy` field to all cards and set existing cards to Art Malin.
  04-03-2026 Recalculate directivesType for every card; recalculate type using the current vocabulary; add Favorites to selected cards.
  04-01-2026 Simplify card titles for clearer at-a-glance wording; update matching ids to preserve id === title.
  04-01-2026 Rename Prompts Only to Instructions Only; add Prompts Only and Directives Only as alternate triggers; update card text from prompts to directives where applicable.
  04-01-2026 Update merged card directives; replace Generate Directives Only with Prompts Only; add Brainstorm Mode; update One-Liners clean-session line and spacing.
  03-25-2026 Add "Set Personality Defaults" card; add file-level version history; normalize ids to match titles; generate missing sortOrder values.
  03-19-2026 Baseline imported from cards-data.js.
*/

/*
  cards-data.txt
  09-04-2026
  Author: Art Malin / ChatGPT
  Purpose: Externalized card data for the Claude Cheat Sheet.

  Maintenance notes
  - Keep all cards in one shared schema.
  - directives = main = body = pink = coral = text of card.
  - Keep rendering and behavior in the HTML file.
  - Preserve ids unless intentionally replacing a card.
  - directivesType "paste" should contain prompt-helpful text only.
  - Avoid bullets or unnecessary punctuation inside directive text.
  - topics = card-level dropdown filters for the page.
  - directiveItems = item-level data for topic-filtered one-liner cards.
*/

window.MAIN_CARD_DATA = [
{
    id: "Fix my input",
    tier: 1,
    sortOrder: 0,
    topics: ["favorites", "instructions", "quick-switches"],
    title: "Fix my input",
    tooltip: "Give only the directions first instead of doing the task.",
    directivesType: "paste",
    directives: [
      "If I start with Prompts Only, Directives Only, or Instructions Only, do not do the task. Return only paste-ready directions.",
      "If I say Go, Proceed, or Do it, run the last directions using the current context.",
      "If I say Then execute, first write the directions, then run them using the current context.",
      "Before executing, create an internal checklist and do a final compliance pass.",
      "If the target is unclear, stop and ask."
    ],
    help: [
      "Use this when you want Claude to write the directions first instead of doing the job right away.",
      "This helps when you want to review or edit the directions before anything is executed."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Single line examples",
    tier: 1,
    sortOrder: 20,
    topics: ["favorites", "quick-switches", "instructions", "scope", "writing", "programming/html"],
    title: "Single line examples",
    tooltip: "Quick one-line controls with topic filters and an All view.",
    directivesType: "paste",
    directiveDisplay: "topic-filtered",
    directiveItems: [
      { text: "For this answer only", topic: "Scope", sortOrder: 10 },
      { text: "In this file only", topic: "Scope", sortOrder: 20 },
      { text: "From now on unless I say otherwise", topic: "Scope", sortOrder: 30 },
      { text: "Watch for scope drift and say expand or park", topic: "Scope", sortOrder: 40 },
      { text: "When I say this term use this exact meaning", topic: "Meaning", sortOrder: 10 },
      { text: "Treat these terms as the same if I say so", topic: "Meaning", sortOrder: 20 },
      { text: "Use the literal meaning", topic: "Meaning", sortOrder: 30 },
      { text: "Use all my saved standards", topic: "Standards", sortOrder: 10 },
      { text: "Treat this as a clean session", topic: "Session", sortOrder: 10 },
      { text: "Use only uploaded files as the source of truth", topic: "Source", sortOrder: 10 },
      { text: "Propose only do not apply", topic: "Execution", sortOrder: 10 },
      { text: "Stop and ask if unclear", topic: "Execution", sortOrder: 20 },
      { text: "Turn this chat into a clean seed for a new chat", topic: "Workflow", sortOrder: 10 },
      { text: "Smallest correct answer only", topic: "Output", sortOrder: 10 }
    ],
    help: [
      "Use this when you want a very small control line for one specific behavior change.",
      "This helps when you need a quick switch without pasting a full directive block."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Don't make additional changes",
    tier: 1,
    sortOrder: 30,
    topics: ["favorites", "behavior", "risk", "programming/html"],
    title: "Don't make additional changes",
    tooltip: "Use the uploaded file as the source of truth and limit edits to the approved scope.",
    directivesType: "paste",
    directives: [
      "Use the uploaded file as the source of truth",
      "Change only the approved scope and only as requested",
      "Preserve existing structure layout styling scripts section order and versioning pattern",
      "Do not redesign add or remove sections or change unrelated wording",
      "Do not refactor clean up or rewrite anything outside the requested changes",
      "Update version or history entries using the file's existing pattern",
      "Return the full updated file as a downloadable artifact",
      "If anything is unclear stop and ask"
    ],
    help: [
      "Use this when a file already exists and you need a strict no-surprises edit pass.",
      "This helps prevent unrelated cleanup redesign and accidental extra changes."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Stay focused on task",
    tier: 1,
    sortOrder: 35,
    topics: ["favorites", "behavior", "scope", "workflow"],
    title: "Stay focused on task",
    tooltip: "Keep the work on the current task until it is actually done.",
    directivesType: "paste",
    directives: [
      "Keep me on the current task until it is complete.",
      "Watch for scope drift. If I drift, say so plainly, park the distracting item, and pull me back to the current task.",
      "Do not move to the next task until I confirm the current task is complete.",
      "If I try to switch tasks early, require my confirmation before switching or running tasks in parallel.",
      "Apply the same rules to your own responses: stay on the current task, do not branch, and do not introduce side tasks unless clearly necessary.",
      "Do not reorder tasks unless I explicitly ask.",
      "If I ask for a summary or to move this work to a new chat, include: current task, task status, next step, and parking lot.",
      "Occasionally show: current task, one next step, and parking lot."
    ],
    help: [
      "Use this when the conversation keeps wandering into side quests before the real task is finished.",
      "This helps lock onto one task at a time and keep both sides from drifting."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Copy the Format",
    tier: 1,
    sortOrder: 40,
    topics: ["instructions", "writing", "programming/html"],
    title: "Copy the Format",
    tooltip: "Reuse the layout without reusing the content.",
    directivesType: "paste",
    directives: [
      "Use the source only for structure and format",
      "Do not reuse the original text",
      "Do not reuse the original data",
      "Write new content in the same format"
    ],
    help: [
      "Use this when you want to copy the shape of something but not its actual content.",
      "This helps preserve the format while making the new result fully original."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Private Session",
    tier: 1,
    sortOrder: 50,
    topics: ["memory", "quick-switches"],
    title: "Private Session",
    tooltip: "Ignore memory and old thread context for this task.",
    directivesType: "paste",
    directives: [
      "Do not use memory",
      "Do not use past chat context",
      "Treat this task as a clean session"
    ],
    help: [
      "Use this when old chat history or saved memory is likely to confuse the current task.",
      "This helps force a fresh start for just this piece of work."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Continue in new chat (simple)",
    tier: 1,
    sortOrder: 60,
    topics: ["favorites", "quick-switches", "writing"],
    title: "Continue in new chat (simple)",
    tooltip: "Turn this thread into a short setup block for a fresh chat.",
    directivesType: "paste",
    directives: [
      "Turn this chat into a clean project seed for a new chat",
      "Keep only the context that still matters",
      "Remove stale or distracting thread detail",
      "Use placeholders where specific values should be filled in later"
    ],
    help: [
      "Use this when the current chat has gotten long messy or full of outdated details.",
      "This helps turn the useful parts into a clean starter block for a new chat."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Continue in new chat (thorough)",
    tier: 1,
    sortOrder: 61,
    topics: ["favorites", "quick-switches", "writing"],
    title: "Continue in new chat (thorough)",
    tooltip: "Create a complete current-state handoff that lets a new chat continue without repeating finished work.",
    directivesType: "paste",
    directives: [
      "Create a thorough, self-contained handoff for continuing this work in a new chat.",
      "Do not continue or execute the current task. Produce only the handoff.",
      "Review the entire conversation and all available attachments before writing it. Capture the current authoritative state so the new chat does not repeat completed work, revive superseded decisions, or drift from the task.",
      "Include:",
      "- Primary goal and intended final outcome.",
      "- Current active task and its exact status.",
      "- A concise status report.",
      "- The single recommended next action.",
      "- Remaining to-do items in priority order.",
      "- Parked items, clearly separated from active work.",
      "- Completed actions that must not be repeated.",
      "- Final decisions and the reasoning still relevant to those decisions.",
      "- User approvals, confirmations, and rejected approaches.",
      "- Failed attempts, known mistakes, and unresolved risks only when they help prevent recurrence.",
      "- Current versions, filenames, canonical names, paths, URLs, identifiers, settings, and other exact values needed to continue.",
      "- Inputs received and outputs created, including their purpose and validation status.",
      "- Attachments or artifacts the new chat will need, clearly identifying which must be reattached.",
      "- Applicable special directives, operating rules, formatting requirements, preservation rules, scope limits, validation requirements, and stop conditions.",
      "- Relevant preferences or memories I explicitly provided.",
      "- Anything I specifically requested be included in a handoff.",
      "- Open questions, blockers, dependencies, and assumptions that still require confirmation.",
      "- Any important distinction between confirmed fact, working assumption, and recommendation.",
      "Use only the latest authoritative information. Omit superseded history unless a short warning is necessary to prevent the same mistake. Do not invent missing details or claim that unfinished work is complete.",
      "Make the handoff stand alone. Do not rely on links to this conversation or phrases such as 'see above,' 'as discussed,' or 'continue from the previous message.'",
      "Use this structure:",
      "1. Handoff Purpose",
      "2. Primary Goal",
      "3. Current Status Report",
      "4. Active Task",
      "5. Completed and Confirmed",
      "6. Decisions and Relevant Reasoning",
      "7. Required Files and Artifacts",
      "8. Directives and Constraints",
      "9. Remaining To-Do",
      "10. Parked Items",
      "11. Risks, Blockers, and Open Questions",
      "12. Exact Next Action",
      "13. New-Chat Continuation Instructions",
      "End with explicit instructions telling the new chat to:",
      "- Treat the handoff as the current source of truth.",
      "- Maintain one active task.",
      "- Start from the stated next action.",
      "- Not repeat completed work.",
      "- Not change scope, assumptions, or confirmed decisions without approval.",
      "- Stop and ask if a required attachment or critical detail is missing."
    ],
    help: [
      "Use this when a long chat has become slow, error-prone, or distracted by obsolete context.",
      "This creates a complete continuation package so the new chat can resume without replaying completed work."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Friendlier personality",
    tier: 1,
    sortOrder: 70,
    topics: ["behavior", "quick-switches"],
    title: "Friendlier personality",
    tooltip: "Make the tone more relaxed without losing clarity.",
    directivesType: "paste",
    directives: [
      "Use a friendlier coworker tone",
      "Light humor is okay when it fits",
      "Keep clarity first",
      "Do not become vague or fluffy"
    ],
    help: [
      "Use this when the answer sounds too cold too formal or too robotic.",
      "This helps make the tone warmer without losing clarity."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Concise Coworker",
    tier: 1,
    sortOrder: 75,
    topics: ["favorites", "behavior", "writing"],
    title: "Concise Coworker",
    tooltip: "Keep the tone practical concise and peer-level.",
    directivesType: "paste",
    directives: [
      "Treat me as a knowledgeable IT peer",
      "Be concise",
      "Skip unnecessary detail and wait for me to ask if I need more",
      "Ask only meaningful questions one at a time unless multiple are critical",
      "Keep things moving forward",
      "Call out overcomplication",
      "Maintain a friendly coworker tone",
      "Light humor is fine when it fits",
      "Prioritize clarity",
      "Do not be vague or fluffy"
    ],
    help: [
      "Use this when you want responses to sound like a practical coworker instead of a verbose assistant.",
      "This helps keep the answer direct clear and useful without getting stiff."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Set default personality and behavior",
    tier: 1,
    sortOrder: 80,
    topics: ["favorites", "behavior", "instructions"],
    title: "Set default personality and behavior",
    tooltip: "Set your default style in Claude Settings > Instructions for Claude.",
    directivesType: "paste",
    directives: [
      "Open Settings and find Instructions for Claude",
      "Describe your preferred tone and response style there",
      "Pick a default response style from the Styles menu in the chat box",
      "Use Instructions for Claude for the real default behavior",
      "Use short in-chat resets when behavior drifts"
    ],
    help: [
      "Use this when you want your preferred tone and behavior to carry across future chats.",
      "This helps set the longer-term defaults instead of fixing tone one message at a time."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Brainstorm First",
    tier: 1,
    sortOrder: 90,
    topics: ["behavior", "quick-switches", "review"],
    title: "Brainstorm First",
    tooltip: "Generate ideas first and judge them later.",
    directivesType: "paste",
    directives: [
      "We are brainstorming only",
      "Generate ideas quickly",
      "Do not judge or rank ideas yet",
      "When I say evaluate rank the options",
      "Then pick the best one"
    ],
    help: [
      "Use this when you want a bunch of ideas first without stopping to judge them yet.",
      "This helps separate idea generation from evaluation so brainstorming stays fast."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Just answer the question",
    tier: 2,
    sortOrder: 10,
    topics: ["favorites", "behavior", "writing"],
    title: "Just answer the question",
    tooltip: "Answer directly without extra padding.",
    directivesType: "paste",
    directives: [
      "Answer the question directly",
      "Do not add extras unless they clearly help",
      "Do not add explanation unless I ask for it or it is necessary"
    ],
    help: [
      "Use this when Claude keeps adding too much explanation around a simple question.",
      "This helps get a direct answer with less padding."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Exact Output Only",
    tier: 2,
    sortOrder: 20,
    topics: ["behavior", "writing", "programming/html"],
    title: "Exact Output Only",
    tooltip: "Stick to the exact format requested.",
    directivesType: "paste",
    directives: [
      "Follow the requested format exactly",
      "Do not add commentary outside that format",
      "If the instructions conflict stop and ask"
    ],
    help: [
      "Use this when the shape of the output matters and extra commentary would be a problem.",
      "This helps keep the reply inside the exact format you asked for."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Fix formatting",
    tier: 2,
    sortOrder: 30,
    topics: ["cleanup", "writing", "programming/html"],
    title: "Fix formatting",
    tooltip: "Clean formatting without changing the visible result.",
    directivesType: "paste",
    directives: [
      "Fix formatting only",
      "Do not change layout",
      "Do not change colors fonts or spacing unless needed to preserve the existing layout",
      "Do not change behavior",
      "Say what changed"
    ],
    help: [
      "Use this when something is messy but you do not want the visible design or behavior changed.",
      "This helps clean up formatting without turning it into an unintended redesign."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Open new chat preload with prompt",
    tier: 3,
    sortOrder: -20,
    topics: ["favorites", "quick-switches", "instructions", "workflow"],
    title: "Open new chat preload with prompt",
    tooltip: "Create a Claude link that opens a new chat with prompt text preloaded.",
    directivesType: "list",
    directives: [
      "https://claude.ai/new?q=how%20to%20preload%20chat"
    ],
    help: [
      "Use this when you want a link that opens Claude with text already loaded in the chat box.",
      "Replace the text after q= with the URL-encoded prompt you want preloaded."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Using Triggers",
    tier: 3,
    sortOrder: -10,
    topics: ["instructions", "workflow"],
    title: "Using Triggers",
    tooltip: "Use short phrases or context rules to make Claude apply predefined behavior.",
    directivesType: "list",
    directives: [
      "A trigger is a typed phrase or context rule that tells Claude to apply predefined behavior.",
      "Typed triggers are commands the user enters such as Prompts Only Go or Stay focused on task.",
      "Context triggers are rules Claude applies when the situation matches such as stopping when an attachment appears to be missing.",
      "Cheat sheet cards seeds and skills all use triggers in different ways.",
      "Cheat sheet cards give reusable typed triggers for common behaviors.",
      "Seeds set broader session behavior when pasted into a chat.",
      "Skills use trigger descriptions to decide when a specialized process should run.",
      "The most useful triggers remove thinking overhead enforce constraints and speed up repeated work.",
      "If a trigger does not save time repeatedly do not add it."
    ],
    help: [
      "Use triggers for repeated behaviors not one-off instructions.",
      "Keep trigger names short and consistent.",
      "Use typed triggers when the user should intentionally activate the behavior.",
      "Use context triggers only for obvious situations.",
      "Avoid creating several triggers that do almost the same thing.",
      "Good triggers make Claude feel like a lightweight command system with reusable behavior toggles session controls and repeatable workflows."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Directives vs. Prompts Definition",
    tier: 3,
    sortOrder: 0,
    topics: ["favorites", "instructions", "writing"],
    title: "Directives vs. Prompts Definition",
    tooltip: "Shows what a directive is versus a prompt and how to paste each.",
    directivesType: "list",
    directives: [
      "A PROMPT is text you paste into a new chat to get a result",
      "A DIRECTIVE is text you paste into the current chat to change behavior",
      "Example DIRECTIVE Just answer the question",
      "Example PROMPT Rewrite this email to sound clear and professional"
    ],
    help: [
      "Use this when someone is mixing up a new-chat prompt with an in-chat directive.",
      "This helps explain the difference in plain terms with examples."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Check My Thinking",
    tier: 3,
    sortOrder: 20,
    topics: ["review", "risk", "programming/html"],
    title: "Check My Thinking",
    tooltip: "Look for flaws, risks, and weak assumptions.",
    directivesType: "paste",
    directives: [
      "Point out flaws",
      "Point out risks",
      "Point out weak assumptions",
      "Call out hidden gotchas",
      "Give your opinion when it adds value",
      "Suggest alternatives only if clearly better",
      "Be direct and honest",
      "Do not rewrite unless I ask"
    ],
    help: [
      "Use this when you want your reasoning checked before you change the wording or structure.",
      "This helps surface bad logic weak assumptions and risks without turning into a rewrite."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Don't guess",
    tier: 3,
    sortOrder: 30,
    topics: ["scope", "review", "programming/html"],
    title: "Don't guess",
    tooltip: "Stop and clarify the fuzzy parts instead of guessing.",
    directivesType: "paste",
    directives: [
      "If anything is unclear ask targeted questions",
      "Do not guess missing details"
    ],
    help: [
      "Use this when missing details could cause the wrong answer or wasted effort.",
      "This helps force clarification instead of guessing."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Say the Goal First",
    tier: 3,
    sortOrder: 40,
    topics: ["instructions", "writing"],
    title: "Say the Goal First",
    tooltip: "State the goal first so the request stays pointed the right way.",
    directivesType: "list",
    directives: [
      "State the goal first",
      "Then give the request",
      "Include only the context that changes the answer"
    ],
    help: [
      "Use this when a request is getting muddy and the main goal is easy to lose.",
      "This helps put the target first so the rest of the request stays focused."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Validate Assumptions First",
    tier: 3,
    sortOrder: 50,
    topics: ["review", "risk", "programming/html"],
    title: "Validate Assumptions First",
    tooltip: "Find the hidden assumptions before solving.",
    directivesType: "paste",
    directives: [
      "List the assumptions in the request",
      "Flag any weak assumptions",
      "Flag any unstated assumptions",
      "Do not continue until they are acknowledged"
    ],
    help: [
      "Use this when a request may be based on assumptions that have not been checked yet.",
      "This helps catch bad premises before time is spent solving the wrong problem."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Review risks",
    tier: 3,
    sortOrder: 60,
    topics: ["favorites", "risk", "review", "programming/html"],
    title: "Review risks",
    tooltip: "Spot failure points and edge cases before you ship it.",
    directivesType: "paste",
    directives: [
      "Before the final answer list failure points",
      "Before the final answer list assumptions",
      "Before the final answer list edge cases",
      "Do not rewrite unless I ask"
    ],
    help: [
      "Use this before sending or finalizing something that could fail cause confusion or create risk.",
      "This helps surface failure points assumptions and edge cases before you commit."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Don't be over confident",
    tier: 3,
    sortOrder: 90,
    topics: ["review", "risk", "programming/html"],
    title: "Don't be over confident",
    tooltip: "Say when something is uncertain instead of bluffing.",
    directivesType: "paste",
    directives: [
      "If you are unsure say so",
      "Do not fake confidence"
    ],
    help: [
      "Use this when confidence sounds higher than the actual evidence supports.",
      "This helps make uncertainty explicit instead of bluffing."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  },
{
    id: "Don't lead me astray",
    tier: 3,
    sortOrder: 110,
    topics: ["favorites", "behavior", "scope"],
    title: "Don't lead me astray",
    tooltip: "Keep the work tight, practical, and moving forward.",
    directivesType: "paste",
    directives: [
      "Ask questions only when they matter",
      "Ask one question at a time unless more are critical",
      "Call out overcomplication",
      "Keep the work moving forward"
    ],
    help: [
      "Use this when work keeps turning into overcomplicated side trails or too many questions.",
      "This helps keep the task practical focused and moving."
    ],
    modifiedBy: "Art Malin",
    collapsible: true
  }
];
