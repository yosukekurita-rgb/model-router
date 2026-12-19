# Optional TypeSafe/Jev integration

Model Router chooses the execution arrangement. Jev is an optional source of evidence for a narrow semantic judgment while forming the route or within the selected workflow.

## When to consider it

First define the outcome and verification, reduce exact work to code, and state the remaining judgment in provider-neutral terms. Jev is a candidate when the judgment fits a bounded question over eligible state. Use [Noul](https://docs.typesafe.ai/primitives/noul) for the probability of yes, [Choice](https://docs.typesafe.ai/primitives/choice) to select among known options, or [Score](https://docs.typesafe.ai/primitives/score) for a position on an ordered scale.

When forming a route, the host applies its routing policy to the validated judgment and other evidence. Skip the call when deterministic evidence settles the question or the result would leave the route unchanged.

Keep exact extraction, arithmetic, schemas, policy rules, and tests in code. Use ground truth or source-based checks to verify correctness and preserve the host's authority checks. Choose a runtime with the required generation or reasoning capabilities when the task calls for them.

## Resolve and execute

1. Check the current [TypeSafe documentation](https://docs.typesafe.ai/llms.txt) and confirm the request and answer schemas for the question type. A TypeSafe skill can supply usage guidance. Execution needs an invocable SDK or HTTP client, credentials, and network access.
2. Check host and user authorization for the external request and the minimized state. Supply credentials through the host's secret mechanism at execution time and keep them out of source, arguments, and logs. Where supported, a host-specific wrapper can supply `TYPESAFE_API_KEY` to the client process. Use the authenticated [List models operation](https://docs.typesafe.ai/api/list-models) to confirm the model name or alias available to the account.
3. Call the SDK or send `application/json` with `model`, `state`, and a map of named `questions` to `POST https://api.typesafe.ai/v1/systemone` with bearer authentication. Give each question a `type` and complete `instructions`. Choice `criteria` map option names to descriptions. Score `criteria` list the level descriptions in order. Noul `criteria` are optional and can describe when the answer is `true` or `false`. [System One API reference](https://docs.typesafe.ai/api/system-one)
4. Require a successful response with the documented `model`, `usage`, and `answers` fields. Match the answer IDs and `type` values to the request and check the primitive-specific payload. A Choice returns `choice`, `probabilities`, and `confidence`. A Score returns `score`, `probabilities`, `confidence`, and `legend`. A Noul returns a single yes probability in `noul`. Check that probabilities are finite and in `[0, 1]`. For Choice, require `choice` to name a defined option and `probabilities` to cover exactly the criteria keys and sum to one within rounding tolerance. [TypeSafe confidence guidance](https://docs.typesafe.ai/confidence)
5. Apply acceptance rules calibrated on representative cases. For Choice, use the probability of the option the host would act on. Treat a no-match answer or a result below the acceptance threshold as inconclusive. Check outcomes against labeled cases or other ground truth where available.
6. If preflight fails, skip the judgment and record the reason. On call failure, malformed response, or an inconclusive result, proceed without using the answer. Follow [failure and degradation](../policies/failure-and-degradation.md) to choose an eligible fallback that meets the same quality target, or explain the blocker.

## Example body for a routing judgment

This synthetic Choice scopes the question to three plausible constraints. Use a model name or alias confirmed for the execution account.

```json
{
  "model": "jev-latest",
  "state": {"task_summary": "Compare two approaches that share a migration constraint. The relevant material fits in one working context."},
  "questions": {
    "task_shape": {
      "type": "choice",
      "instructions": "Which of these constraints most limits the work described in task_summary?",
      "criteria": {
        "depth": "The work hinges on a coupled judgment requiring deeper analysis.",
        "breadth": "The work hinges on covering several independent scopes.",
        "context": "The amount of relevant material exceeds the usable working context.",
        "no_match": "The evidence is insufficient or another constraint dominates."
      }
    }
  }
}
```

Read `answers.task_shape`. If the result passes the checks, use it as evidence for the host's routing decision. Handle `no_match` through the fallback. It is a question option outside the canonical `limiting_shape` enum.

## Route record

Keep the canonical route fields provider-neutral. Record the status of the overall route in `runtime_resolution.status`. Use `runtime_resolution.notes` to record which Jev checks actually passed, whether the call ran, whether the response validated, and whether the host used the judgment. Record the response's reported `model` when available. Keep authorized question, result, and evaluation details in the run artifact when one exists.
