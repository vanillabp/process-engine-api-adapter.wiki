Your workflow aggregate shares values, and something has to store them. This is the one adapter which cannot tell
you what. The Process-Engine-API carries a payload and says nothing about how an engine behind it keeps one, so the
honest answer here is shorter than elsewhere and it ends with a test you have to run yourself.

The four questions below are the ones every adapter wiki answers, in the same order, so you can lay two BPMS next
to each other: [Camunda 7](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/What-becomes-of-a-shared-value)
and [Camunda 8](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/What-becomes-of-a-shared-value).

1. [What the platform decided before the BPMS sees anything](#what-the-platform-decided-before-the-bpms-sees-anything)<br>
   The flattening every adapter is handed the result of, and the shapes which are left after it.
1. [What this BPMS stores as itself](#what-this-bpms-stores-as-itself)<br>
   What the API promises about a payload, which is nothing, and what the in-memory mock does.
1. [What your application can say about it](#what-your-application-can-say-about-it)<br>
   Why there is no property here, and where the answer lives instead.
1. [What it costs to configure nothing](#what-it-costs-to-configure-nothing)<br>
   What you cannot learn from this page, and the cheapest way to find it out.

This page is about the way out. What a `@TaskParam` of your method reads back is the way in, and it is written down
in [What a `@TaskParam` receives](https://github.com/vanillabp/process-engine-api-adapter/blob/main/README.md#what-a-taskparam-receives).
When the values are handed over is [What reaches the engine](Configuration#what-reaches-the-engine).

## What the platform decided before the BPMS sees anything

Sharing does not hand your objects to the engine. VanillaBP flattens what your aggregate exposes first, so the
payload this adapter sends is already a map of numbers, texts, booleans, lists and maps: enums, a `UUID` and the
`java.time` values as text, a nested object as a map of its own readable attributes. That rule is written down
once, with its examples, in [What is shared, and when](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#what-is-shared-and-when).

That map is the payload of every command this adapter sends, and it leaves again exactly as it arrived.

## What this BPMS stores as itself

The Process-Engine-API has no variable types. A payload is a `Map<String, Object>` from the start command through
to the delivery of a task, and this adapter puts the flattened values into it and converts nothing. There is no
serialization format to choose, because nothing in this API is a format.

What happens next is the engine's business, and the API does not describe it. An implementation backed by Camunda 7
stores what that engine has no variable type for as an object variable in its own serialization format, and one
backed by Camunda 8 keeps its variables as JSON in the broker and loses the scale of a decimal there. Both are
documented in those adapters' wikis, linked at the top of this page, and neither statement is a promise of this
adapter.

The **in-memory mock** shipped with this adapter is the one case which is pinned down: it keeps the map it was
given and hands back the same objects, so a `BigDecimal` of `120.50` is still a `BigDecimal` of `120.50` when a
task is delivered. That is what makes the mock useful for tests, and it is also why a test against the mock proves
nothing about the engine you will run on.

### What this adapter tells the startup check

Since VanillaBP 2 the platform looks at the TYPE of every value which travels, while your application starts, and refuses a value whose type may not arrive as what it was unless you declared it. The rule and the property are on [Which types may travel](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#which-types-may-travel).

This adapter gives the shortest answer of the three, and it is the honest one. The Process-Engine-API names no engine and no serialization, so a text, a boolean and an enum survive and everything else is answered with "cannot say". That never ends a startup. It does cost you a warning, and the way out of the warning is a test against the engine you really run.

The same check has a second half, about the expressions in your models, and this is the one adapter which answers it with nothing. The Process-Engine-API hands over no BPMN model and names no expression language, so the adapter can neither tell an expression from a literal nor know which places the engine behind the API evaluates. Camunda 7 marks an expression with `${...}` or `#{...}` and Camunda 8 marks one with a leading `=`, and guessing which of the two your engine means would make a startup message say things which are not true. So nothing is reported, no message appears, and `accept-expressions-in-the-model` works here as everywhere but never has anything to accept. What an engine would have to say about itself for this to change is entry 29 of [GAPS.md](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md).

## What your application can say about it

Nothing through VanillaBP. There is no property here, because there would be nothing for it to decide: this
adapter has no serializer to configure and no client whose mapper it could be handed.

Where the engine behind the API does need to be told something, tell that engine. You provide its beans yourself
(see [Which engine does it talk to?](Configuration#which-engine-does-it-talk-to)), so whatever it offers for
storing values is configured where those beans are built, not under `vanillabp.adapters.<id>.*`.

**Jackson annotations on a shared class never run**, wherever the payload ends up. A getter annotated
`@JsonProperty("renamedByJackson")` travels under its bean name, because the platform builds the map from readable
properties and Jackson is never asked. That is the flattening of the first section rather than anything an engine
does, so it is the same answer on every BPMS.

## What it costs to configure nothing

It costs you the certainty the other two pages give. The engines behind this API differ in exactly the places
numbers and nested values differ, and this adapter cannot warn you about a loss it never sees.

So measure it once, against the engine you actually run on, before your models depend on it. Share a decimal whose
scale matters and a whole number larger than a `long`, start a workflow, and read back what that engine holds. Add a
nested object if your models navigate one, and look at it the way an operator would. What comes back is the answer
for your setup, and it is worth writing down where the next person finds it.

Until then, the advice which holds everywhere holds here too. Share less: a workflow aggregate shares the results a
model decides on and the values an operator reads, and an attribute your models never read is one
`@NoSyncWithBPMS` away from being nobody's problem. And where the digits of a number carry meaning of their own,
share that value as a `String`, which every engine stores as itself.
