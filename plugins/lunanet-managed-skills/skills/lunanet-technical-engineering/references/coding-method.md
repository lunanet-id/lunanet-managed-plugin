# Coding Method

Load only for work that writes, changes or reviews code. Repository conventions, authorization per action class and the existing Engineering methods stay in force.

## Before writing

- **Reuse ladder.** Stop at the first step that solves the problem: it does not need to exist; the repository already has it, or another member or AI of the Project already built it or is building it (search as `application-api-integration.md`, "Shared components of a Project", says); the standard library has it; an installed dependency has it; otherwise write the minimum code. A new dependency needs a reason that the earlier steps do not cover.
- **Callers first.** Before fixing a shared function, find every caller. Fix the root cause once in the shared function, not at each symptom, and check that every caller still gets what it expects.
- **Marked shortcut.** A deliberate shortcut carries a comment that states its limit and the condition under which it must be replaced.

## Test first

- For a behavior change, write the test before the code. See it fail for the expected reason, write the minimum code that makes it pass, then clean up with the test still passing. A test that fails for another reason, such as a typing error or a missing import, proves nothing yet.
- This applies where the repository has a test path. Network configuration, RouterOS, prototypes and generated code use the evidence that this Skill already defines for them. Valid code written before its test is not deleted for that reason: add the test and prove it in both directions.
- **Regression proof in both directions.** The test passes with the fix and fails when the fix is taken out. When one function has two paths, such as test mode and production or a feature flag on and off, test both.

## Finding the cause

- In a layered system, record the data that enters and leaves each component boundary. Locate the first boundary where the value is wrong, then trace back to where that value was made. Do not fix a layer before the record shows that it is the faulty one.

## Errors in code

- Do not swallow an error silently: handle it, raise it again, or log it with enough context to act on.
- Retry only an error that is temporary. A validation, permission or logic error does not improve on a retry.
- Keep the message for the user separate from the technical detail in the log.

## Tests that stay honest

- Do not delete, weaken or skip a test to get a green result. Do not change or silence lint, formatter or type-check configuration for that purpose. When it cannot be avoided, record the risk and the condition for restoring the test or rule.
- Repair the cause of an unstable test: no sleep to wait for a result, no real clock or network in a unit test, no state shared between tests. A test that fails sometimes is not repeated until green and then counted as passed.
- After a change to behavior visible outside a module, run the checks of that module and of the modules that use it. The exit status decides. A module without a check command is recorded as a gap, not as passed.

## Verification order

Run what the repository has, in this order: build, type check, lint, tests, security scan, then read the diff. Record the exit status of each step.

Before the tests, resolve which database and services they point to. Stop when it is a shared or production target.

## Security in code

- **Uploads.** Validate an uploaded file on the server from its content. The file name and the type sent by the client are not evidence.
- **Leaked secret.** Rotate it. Removing it from Git history does not revoke it. Report a scan hit by file and line only, never with the value.
- **Test evidence.** Check traces, screenshots and videos from test runs, and mask secrets and personal data in them, before sharing.

## Reviewing code

- A finding names a concrete input or state and the wrong result it gives. Without both it is a question, not a finding.
- For each limit in the change, check the value just below it, at it and just above it.
- Receiving a review follows the shared method "Receiving a review" carried by `lunanet-hra`.

## Security review of a change

Do this for a change that handles untrusted input, identity or access, secrets, personal data, files or outbound requests, or that exposes a new surface.

1. **Context.** Find the validation, authorization and encoding patterns that the repository already uses. Compare the change with them. Start where it deviates or exposes something new.
2. **Trace.** Follow each untrusted value from its entry to every sensitive operation it reaches: database query, system command, file path, template, HTML output, deserialization, dynamic code, outbound request. Check each privilege boundary that the change crosses.
3. **Cover.** Injection in those operations; authentication and authorization for each object; sessions and tokens; cryptography, randomness and certificate checks; secrets in code; sensitive data in logs, errors and responses; a check that can be overtaken before the value is used; dependencies that the change adds.
4. **Challenge each finding.** Look for the control that already stops it: output escaped by the framework, a server-side check, a value that the attacker cannot set. Keep the finding when the path from the attacker to the harm is concrete. What stays uncertain is reported as a question.
5. **Report.** File and line, weakness, attack path, impact level, fix. Report a defect that existed before the change separately. State what was not reviewed.

Missing rate limits, resource exhaustion, outdated dependencies and untrusted text that reaches an AI prompt are in scope when their effect is concrete. An exploit is not run against a system without authorization for that system. A review by the author of the change is not independent.
