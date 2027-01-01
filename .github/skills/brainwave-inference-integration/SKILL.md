---
name: brainwave-inference-integration
description: Design and validate inference requests to an explicitly configured Brainwave/FPGA endpoint, including request contracts, authentication boundaries, timeouts, retries, and fallback behavior. Use when integrating or troubleshooting inference for an already-trained model; never assume an endpoint, runner, protocol, or credential exists.
---

# Brainwave Inference Integration

## Purpose

Design, review, and validate the contract and operational behavior for sending inference requests to a specifically configured Brainwave/FPGA target using an already-trained model. Treat Brainwave as an inference target—not as a GPU training environment. Training takes place on Zenith locally; this skill only guides integration and must not start training, incur compute costs, or initiate endpoint activity unless the user explicitly requests it.

## Use this skill when

- Defining or reviewing the request/response contract for an explicitly identified Brainwave inference endpoint.
- Connecting an application to that endpoint, or diagnosing contract, authentication, timeout, retry, or fallback behavior.
- Planning a safe validation procedure for an endpoint whose availability and capabilities have been confirmed.

Do not use this skill to select or invent an endpoint, discover credentials, provision hardware, deploy services, train or convert models, or assume that any Zenith runner or Brainwave service exists.

## Required configuration

Before proposing a concrete request or any live test, obtain the relevant configuration and authoritative endpoint documentation from the user or project. At minimum, establish:

1. The endpoint identity and environment, and confirmation that it is intended and available for this task.
2. The documented transport/protocol and request/response schema, including model identifier or version, input representation, output representation, and any size or batching constraints.
3. The authentication mechanism and its approved source/boundary (for example, which component supplies credentials); never request or expose secret values in chat or logs.
4. The client and endpoint timeout expectations, retryable failure conditions, idempotency semantics, and any rate or concurrency limits.
5. The required behavior when inference cannot complete, including whether a fallback is allowed, to what approved target, and how to represent degraded results.
6. Whether the user authorizes a live call, and the permitted data, environment, and scope for that call.

If any essential item is unknown, ask for it and limit work to a clearly labeled design checklist or contract review. Do not infer field names, URLs, headers, status codes, SDKs, commands, hardware details, or local paths.

## Procedure

1. **Confirm scope and authorization.** Identify the caller, the intended already-trained model, the target environment, and whether the request is design-only, a code/configuration review, or an explicitly authorized live validation. Keep Zenith local training separate; do not invoke training or any cost-bearing operation.
2. **Read the source of truth.** Use only supplied project configuration and endpoint documentation. Record which facts are confirmed and which remain unknown. If the configured endpoint cannot be established or its availability is uncertain, stop before sending traffic.
3. **Specify the contract.** Document the request and response according to the provided schema: required and optional fields, types, units/encoding, model/version selection, input constraints, output semantics, and error representation. Describe validation at the caller boundary and how incompatible or malformed responses are handled. Do not fill gaps with guessed API details.
4. **Define the security boundary.** Identify where authentication is performed and how credentials are supplied securely by the authorized runtime. Keep secrets out of source, prompts, test fixtures, telemetry, and error messages. Minimize sensitive input/output exposure and confirm that data may be sent to this environment before use.
5. **Set bounded execution behavior.** Agree on finite connection and response deadlines using the actual client and endpoint constraints. Retry only documented transient failures, within a bounded attempt/time budget, and only when duplicate inference is safe or idempotency is assured. Do not retry authentication, validation, or other permanent failures by default. Avoid retry amplification and honor documented rate/concurrency limits.
6. **Specify fallback explicitly.** Use only a user-approved fallback. Define its activation conditions, compatibility with the requested model/output, and how fallback or degraded results are surfaced. If no fallback is configured, report failure clearly rather than silently substituting another model, service, or local runner. Do not assume Zenith hosts a runnable inference path.
7. **Validate in increasing risk order.** First review the contract and configuration statically. Then use a mock or non-live validation only if available and authorized. Make a live request only after explicit authorization, endpoint confirmation, and agreement on safe test data and scope. Use a minimal, non-sensitive test input; avoid load, concurrency, or cost-bearing tests unless separately authorized.
8. **Report results and hand off.** Separate verified observations from assumptions and unresolved questions. Provide the contract summary, security and resilience decisions, validation evidence, and remaining risks. Escalate missing endpoint/platform details to the Brainwave service or platform owner; escalate model semantics or model/version questions to the model owner; escalate app integration changes to the application owner. Do not claim an endpoint or runner works without direct evidence.

## Validation and expected outputs

A completed design or review should leave a concise record of:

- Confirmed endpoint/environment and documentation source, or an explicit statement that they are not yet known.
- Request/response contract and model/version selection, with all unresolved schema details called out.
- Authentication owner and secret-handling boundary, without including secrets.
- Finite timeout policy, eligible retry conditions and bounds, idempotency basis, and rate/concurrency constraints where documented.
- Fallback policy or explicit absence of one, including how failure/degraded output is reported.
- Validation performed, whether it was static, mocked, or live, authorization and data scope for any live test, observed outcome, and limitations.

For a live test, verify only against the documented contract: request acceptance, response shape and model/version where exposed, expected output properties, and documented error behavior. Do not invent numeric tolerances or claim model-quality validation unless the owner supplied acceptance criteria. A test result proves only the tested endpoint/configuration and scope; it does not establish general availability or production readiness.

## Safety limits

- Never presume a Zenith runner, Brainwave service/endpoint, network route, request format, credential, or FPGA capability exists.
- Never send a request to a guessed or unconfirmed target, or perform a live call without explicit authorization.
- Never disclose, solicit, or place secret values in chat, logs, examples, or generated artifacts. Ask for the approved credential mechanism, not the credential itself.
- Never send sensitive or production data without explicit approval for that environment and purpose.
- Never trigger training, model conversion, deployment, provisioning, load tests, or other cost-bearing work without a separate explicit request and authorization.
- Never silently fall back, broaden endpoint scope, weaken authentication, or retry indefinitely.
- If safety-critical configuration is missing or contradictory, stop and request clarification rather than guessing.
