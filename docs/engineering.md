# Engineering notes | Commr

[Back to the case study](../README.md)

## What the API has to preserve

Consider a post announcing a promotion. A direct comment might congratulate the author. A reply to someone asking how the author prepared for the role should address that question. Sending the same post to the model in both cases loses the conversational distinction.

I treat the post, optional parent comment and preferred tone as separate inputs. The user sees three suggestions and can ask for another set. This describes product behaviour without exposing the private API schema or prompt.

## When repeating a request has a cost

Commr supports subscriptions and credit top-ups. A slow response creates an important distinction between a deliberate request for more ideas and a retry after a network interruption. The first represents new work. The second may repeat work that already succeeded.

For a future reliability review, I would test a dropped response immediately after generation and compare the number of model calls, visible results and credit changes. A useful acceptance criterion is that a transport retry of the same logical request should not charge the user twice. This is a proposed test, not a verified billing guarantee.

## Release checks I would run

| Scenario | What I would check | Why it matters |
| --- | --- | --- |
| The model returns fewer than three usable drafts | The screen handles the incomplete response without showing blank choices. | An HTTP success alone says little about reply quality. |
| An older app calls a revised API | The earlier build can still display and copy suggestions. | Mobile and backend releases happen independently. |
| A deletion step is interrupted | The journal identifies unfinished work and a retry reaches a consistent final state. | One service can succeed while another fails. |
| A signed-in user requests another account's data in an isolated test environment | The API denies access and returns no private content. | Signing in establishes identity. Resource access needs a separate check. |

These are review scenarios. The aggregate test count does not establish coverage of individual cases.

## Reading operational evidence

A CloudFormation resource list shows what a particular stack contains at capture time. To establish deployment parity, I would also match the deployed artifact to the reviewed revision and run a smoke test against that environment.

A Lambda duration chart measures function execution. It excludes parts of the mobile experience. To diagnose a slow request, I would compare client timing, API latency, function duration and model-call timing for the same request. Those intervals overlap, so adding them together would overstate the wait.

## Cost and quality

I would compare the cost of successful generation requests with how often users ask for another set of ideas. A rise in repeat requests could mean poor relevance, or simply that people enjoy exploring options. I would pair that signal with voluntary feedback before changing the model or reducing the number of drafts. Copying a reply is also only a proxy for usefulness. Commr does not observe the final publication through the manual posting flow.
