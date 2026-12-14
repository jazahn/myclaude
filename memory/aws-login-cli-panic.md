---
name: aws-login-cli-panic
description: HUIT aws-login SAML CLI 2.0.3 `login_all` panicked after the Okta push on 2026-10-26 (nil map in okta.KeepMeSignedIn) but worked on 2026-11-25; intermittent, so try it and fall back to `aws login` console-attach
metadata:
  type: reference
---

On 2026-10-26, `aws-login login_all` (HUIT aws-login-saml-cli 2.0.3, built
from `~/workshop/aws-login-saml-cli`) got through "Waiting for user to ack"
and then crashed:

```
panic: interface conversion: interface {} is nil, not map[string]interface {}
aws-login/okta.KeepMeSignedIn(...) okta/okta.go:177
```

So the "one push refreshes every `*-login` profile" path is broken until the
CLI is fixed (Okta's keep-me-signed-in response shape presumably changed, or
the push timed out and the code does not check). The `aws login`
console-attach path (branch B in the `huit-aws:aws-login` skill) worked
fine for `admints-prod` and `admints-dev`, one console session each; console
multi-session lets both coexist without logging out.

**Update 2026-11-25:** `aws-login login_all` on the same 2.0.3 binary completed
normally ("Logged in!") and refreshed the `*-login` profiles, so the panic is
intermittent (possibly a push that timed out), not a permanent break.

**Which profile is live (2026-11-27):** the two paths fill *different*
profiles and expire independently. `aws-login login_all` writes static keys
into the `*-login` profiles (`admints-prod-login`, `admints-dev-login`,
`atsshared-*-login`); `aws login` console-attach fills the un-suffixed
`admints-prod` / `admints-dev` / `atsshared-dev` profiles via `login_session`.
When the user says they ran `login_all`, use `AWS_PROFILE=admints-prod-login`;
`admints-prod` answered "Your session has expired. Please reauthenticate using
'aws login'" the same minute. Check with a quick `sts get-caller-identity`
loop over the profiles before diagnosing anything.

**How to apply:** branch A is worth trying when static `*-login` keys are
needed (for example Docker tools whose old botocore cannot read an `aws login`
session). If it panics, fall back to branch B.
