# The piece that could not become eight slides

On 14 August 2026 the first commit of this repository did not contain a working animation. It contained a rule. The scene would be built once, and the act modules could only transform what already existed. An act could not mint a new page, so the piece could not decay into eight slides. The [commit message](https://github.com/blackmath88/paratext-demo/commit/b4e1e25322a5c0bf9757f349f9890915a7126f1a) says the architecture should enforce the idea, not rely on discipline.

The earliest surviving source is [`reference/prototype.html`](reference/prototype.html), added in that same commit. It is a concept essay called *When Conversation Becomes the Interface*, and it carries the question that came before the code. How can one conversation acquire structure and still stay recognisably the same material? I can't date the thought itself. The repository starts on that day.

## Why I noticed

I work in change management at a university. A lot of that work is watching people hold together what their tools leave apart: this document belongs with that channel, that decision lives in a mail thread. The person becomes the integration layer. When AI chat arrived, I saw the same thing again, this time inside one window. The thread keeps every message in order, and the person keeps the structure in their head. That reading is mine, not something the repository proves.

The historical frame came from asking whether text had ever been "just text". [The retrospective](docs/retrospective.md) lists what the piece walks through: page, marginalia, print apparatus, editorial composition, hypertext, application views, fragmented tools, then the chat tube. Its argument is that chat works as input and does not have to be the output as well. *Language may become the universal input. It does not have to become the universal interface.*

## What changed along the way

Paratext was built mostly in a few days. Acts 1 to 3 landed on 14 August, and Part II (AI enters, failure, recovery, projections, cost, open) was built between 15 and 16 August. The history shows it honestly: a long run of commits on 16 and 17 August carries messages like "dfdf", and later commits say "fix finally?". Its first form was scroll-scrubbed, with smooth scrolling added on 16 August. By 7 September a "build autoplay narration milestone" commit replaced scrubbing with authored pauses and Play, Pause, Back and Next. The retrospective names what still didn't work: late scenes are denser and lower-contrast than the paper sequence, and a stale SVG selector survived the build and was caught only by looking at screenshots.

On 25 September the argument turned from history into a proposal. [Semantic UI Systems](docs/vision-semantic-ui-systems.md) separates state from frame: *state belongs to the thing, form belongs to the projection*. [The future of AI UI](docs/future-of-ai-ui.md) puts the product idea into one line: a thread may begin as conversation and does not have to remain one. Both are concepts, not implemented features, and the documents say so.

## Where it went

The same day, the vision document recorded that [Observstory](https://github.com/blackmath88/observstory) "independently arrived at this architecture". I want to keep that wording. Observstory's own history doesn't show it being derived from Paratext. The two met on that day and recognised each other: evidence becomes a typed snapshot, and a map is one projection of it. Next came [Blackboard](https://github.com/blackmath88/blackboard-nextgenui), where a conversation grows the workspace it needs, then [Teenage Wasteland](https://github.com/blackmath88/foldkit-teenage-wasteland), which gives that workspace instruments. Blackboard's [research chronology](https://github.com/blackmath88/blackboard-nextgenui/blob/main/pilot/teenage-wasteboard/CLAUDE-REVIEW.md) tells the later part of the story, so I won't repeat it here.

Paratext shows a frame changing while the material stays the same. It has no viewer who changes the frame by asking something, apart from the closing scene, where the viewer picks. The question it leaves is the one the later repositories try to answer. If a person's gesture can say what the next frame should be, who decides when the frame was wrong?

---

*Last revised 2026-12-15. History gives context; it does not approve plans or authorise actions. Links point only to sources this repository's audience can open.*
