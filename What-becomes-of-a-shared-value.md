Your workflow aggregate shares values, and this cluster has to store them. There is no serialization format to
choose here and no dataformat to put on the classpath: Camunda 8 keeps variables as JSON, and a nested value is
JSON like every other. Instead there is a short list of values the cluster changes on the way in, and one it
refuses outright.

The four questions below are the ones every adapter wiki answers, in the same order, so you can lay two BPMS next
to each other: [Camunda 7](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/What-becomes-of-a-shared-value)
and the [Process-Engine-API](https://github.com/vanillabp/process-engine-api-adapter/wiki/What-becomes-of-a-shared-value).

1. [What the platform decided before the BPMS sees anything](#what-the-platform-decided-before-the-bpms-sees-anything)<br>
   The flattening whose result every adapter is handed, and the shapes which are left after it.
1. [What this BPMS stores as itself](#what-this-bpms-stores-as-itself)<br>
   What the broker keeps, the decimal place it drops and the whole number it refuses.
1. [What your application can say about it](#what-your-application-can-say-about-it)<br>
   Why there is no property here, why Jackson annotations do not help, and what does.
1. [What it costs to configure nothing](#what-it-costs-to-configure-nothing)<br>
   What each of those losses costs you, and what the boot says about them, which is nothing.

This page is about the way out, from your application to the cluster. The way in, what a `@TaskParam` of your
method reads back, is on [What a `@TaskParam` receives](Configuration#what-a-taskparam-receives). When the values
are handed over is on [What reaches the cluster](Configuration#what-reaches-the-cluster).

## What the platform decided before the BPMS sees anything

Sharing does not hand your objects to the cluster. VanillaBP flattens what your aggregate exposes first, so what
this adapter is handed is already a map of numbers, texts, booleans, lists and maps: enums, a `UUID` and the
`java.time` values as text, a nested object as a map of its own readable attributes. That rule is written down
once, with its examples, in [What is shared, and when](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#what-is-shared-and-when).

The adapter passes that map to the Camunda client, which writes it as the JSON of the command. Nothing in between
converts anything.

## What this BPMS stores as itself

A text stays a text, a boolean stays a boolean, a list stays a list and a map stays a map. Nesting costs nothing
here, because a nested value is an ordinary JSON object which FEEL navigates and Operate displays.

Numbers are where the cluster has a say. The broker, the part of the cluster which runs the engine, keeps its
variables as MessagePack, a binary format similar to JSON. MessagePack has one integer type, one floating point
type and no decimal type at all, so a number is stored as the nearest of those two. We measured what that does to
the values a Java aggregate holds on 2026-09-12. The cluster was `camunda/camunda:8.9.19` with secondary storage
in the RDBMS mode of the 8.9 line, and the values were read back through the cluster's own variable search, not
through a user interface:

| what your aggregate shares | what the cluster holds | what is gone |
| --- | --- | --- |
| `new BigDecimal("120.50")` | `120.5` | the scale, two decimal places become one |
| `new BigInteger("9007199254740993")` | `9007199254740993` | nothing; a `long` still holds it |
| `new BigInteger("12345678901234567890123456789")` | refused, HTTP 400 | the whole write |
| `Float.valueOf(0.1f)` | `0.1` | the type, not the digits |
| `UUID.fromString("1f1c8b5a-…")` | `"1f1c8b5a-…"` | nothing, it is a text before it leaves |

The same values inside a nested object behave the same way, so the table holds at every level.

**The scale of a decimal is dropped by the broker.** Not by this adapter, and not by the client. A client may keep the
value a `BigDecimal` all the way into the request and write it as the JSON number `120.50`. It still arrives as
`120.5`. Only a value sent as a JSON string keeps its scale, and nothing below the cluster decides that. Where
the number of decimal places carries meaning of its own, such as an amount of money you format for a person, share
that value as a `String` and keep the `BigDecimal` in your aggregate.

**A whole number above 2^64-1 is refused rather than rounded.** The cluster answers HTTP 400 and says why itself:

```
Failed with code 400: 'Bad Request'. Details: 'class ProblemDetail {
    detail: MessagePack cannot serialize BigInteger larger than 2^64-1
    instance: /v2/element-instances/.../variables
}'
```

A `BigInteger` which fits into a `long` travels exactly, 2^53+1 included. So this limit is for a value which is
genuinely huge. It is not a rounding error waiting to happen.

### What this adapter tells the startup check

Since VanillaBP 2, the platform looks at the TYPE of every value which travels while your application starts. It refuses a value whose type might not arrive unchanged, unless you declared it. The rule and the property are on [Which types may travel](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#which-types-may-travel).

The platform asks this adapter what Camunda 8 does with a type. A text, a boolean, an enum and the numbers a JSON value carries survive. A `BigDecimal` and a `BigInteger` are reported as changed in both directions, because the broker holds a number and not the way it was written: `120.50` comes back as `120.5`. Everything else is answered with "cannot say", which costs a warning and never a failed start. That matters here more than anywhere else. What a cluster really does with a value only shows in a round trip through a running cluster, and an application whose cluster is unreachable while it boots still has to boot.

The same check has a second half, and that one is about the expressions in your models rather than the values which travel. Camunda 8 evaluates FEEL, and FEEL marks an expression with a leading `=`. Everything after the sign is the expression. A value without the sign is a plain value, so a timer written as `PT1H` or a collection written as a JSON list is not reported at all.

The adapter reads the places this cluster has: the condition of a sequence flow, the definition of a timer, the collection and the completion condition of a multi-instance element, and the correlation key of a message. The correlation key is the one place Camunda 7 does not have, because this cluster correlates a message by a value the model names. Each one goes to the core, together with the element it sits in and the text FEEL evaluates. The core says what it costs. It warns about an expression which walks a path or calls a function, and it notes one which computes something. An expression which names a single variable is what VanillaBP recommends, and it is quoted nowhere. A process whose expressions are all of that last kind says nothing at all. The pattern the message asks for is [Decoupling BPMN from the data model](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#decoupling-bpmn-from-the-data-model), and `accept-expressions-in-the-model` is how you say that a process means its expressions the way they are written.

What names a target rather than reading data is left out: the job type of a task, the process of a call activity, the decision of a business rule task and the form of a user task. The cluster resolves those for itself, and a getter on the workflow aggregate is no answer for them.

The check reads the model which this version of your application deploys, before the adapter writes anything of its own into it. The cluster still holds the older versions, and workflows are still running on them, but those models are not read for this. A model in the cluster cannot be edited any more, so a message about it would ask for work nobody can do.

## What your application can say about it

Nothing, on purpose, and it is worth knowing why before you go looking for the property.

The adapter names no `ObjectMapper` of yours and builds the Camunda client itself, so there is nowhere to hand one
in. What such a mapper could buy is exactly the two rows above: written as JSON strings, a scale survives and an
oversized `BigInteger` gets in. What it could not buy is everything else. It cannot bring a scale back that the
broker dropped, because the broker drops it after the client is done. And while the adapter talks REST, which is its
default, a mapper changes nothing about what a job hands your handler. The REST transport of the client reads an
activated job's variables with a mapper of its own, which no configuration reaches.

**Jackson annotations on a shared class never run.** A getter annotated `@JsonProperty("renamedByJackson")` reaches
the cluster under its bean name all the same, because the platform builds the map from readable properties and
Jackson is never asked. That is the flattening of the section above rather than anything this adapter does, so it
is the same answer on every BPMS.

What does work is the shape of the value in your aggregate: a `String` where the digits matter, and a `long` where
the number fits one. An attribute your models never read is better left out of the sharing altogether with
`@NoSyncWithBPMS`.

## What it costs to configure nothing

Since there is nothing to configure, what remains is the price of the losses above.

The expensive one is the whole number the cluster refuses, because it costs the start. That 400 is classified as
permanent, so the outbox blocks the entry after the first attempt instead of repeating it for hours. Your aggregate
is committed and its workflow does not exist. The cluster's own sentence is in the log, `vanillabp.outbox.blocked`
counts the entry. [When a start is refused for good](Configuration#when-a-start-is-refused-for-good) shows what a
blocked entry looks like and how it is run again.

The other two cost nothing you can see. `120.50` is `120.5` in the cluster, `120.5` in a FEEL expression and
`BigDecimal("120.5")` in a `@TaskParam`, so an amount rendered from it has quietly lost its cent digit. A `Float`
keeps its digits and loses its type: a `@TaskParam` declaring `Float` still reads `0.1f`, while FEEL and every other
reader see the cluster's own kind of floating point number.

The startup check warns you in advance about the first two only by type: a `BigDecimal` or a `BigInteger` is
reported, as [What this adapter tells the startup check](#what-this-adapter-tells-the-startup-check) says, but no
value is looked at. Camunda 7 measures its serialization format while your application boots and warns per
attribute. This adapter has no equivalent, on purpose: the answer here does not depend on your configuration or on
your cluster. Every cluster drops a scale and every cluster refuses above 2^64-1. So the place to say it is this
page, and the place to act on it is the type your aggregate shares.
