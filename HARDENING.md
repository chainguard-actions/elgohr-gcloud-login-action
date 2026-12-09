<!-- markdownlint-disable -->

# Hardening Report: elgohr--gcloud-login-action/v1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **elgohr--gcloud-login-action/v1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 0b7909c..4b339af 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -7,4 +7,5 @@ echo "::set-output name=username::oauth2accesstoken"
 TOKEN=$(gcloud auth print-access-token)
 echo "::add-mask::${TOKEN}"
 echo "::set-output name=password::${TOKEN}"
-echo "password=${TOKEN}" >> "$GITHUB_ENV"
\ No newline at end of file
+safe_token=$(printf '%s' "${TOKEN}" | tr -d '\n\r')
+echo "password=${safe_token}" >> "$GITHUB_ENV"
\ No newline at end of file

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

I re-applied the previous harden's fix to entrypoint.sh. The access token is now stripped of newlines and carriage returns (printf | tr -d '\n\r') before it is written to $GITHUB_ENV, so a line break in the value can't add extra environment entries. The rest of the script is unchanged. Nothing was run after the edit. The token is still captured on its own first (TOKEN=$(gcloud auth print-access-token)), so under set -e a failing gcloud call still stops the script.

