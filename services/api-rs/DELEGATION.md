# Delegated coding sessions

The optional Agents caller uses a random bearer held by the external coordinator.
Set only its SHA-256 verifier (64 hex characters) in the API environment as
`AGENTS_API_KEY_SHA256`. Keep this field encrypted in the deployment secret
store. No other bot needs the bearer. Unset the verifier and roll the API to
revoke this integration.

Before enrollment, create a dedicated iron-control principal with foreign ID
`agents-delegation`. Limit it to the selected repository and the approved OMP
model. Exclude platform posting, deployment, administration, unrelated repo
access and credential management. Verify scope with a disposable session.

The ingress only supports `agents:` threads. It can create an OMP session,
append messages, execute, read that execution's events and interrupt it. The
server selects the existing principal and refuses caller-supplied overrides.
The coordinator owns user approval, branch selection and result verification.
A session namespace does not grant repository access.
