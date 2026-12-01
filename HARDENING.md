<!-- markdownlint-disable -->

# Hardening Report: cloudposse--github-action-matrix-outputs-read/1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cloudposse--github-action-matrix-outputs-read/1.0.0** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Composite action steps reference actions by mutable tag instead of a full 40-character commit SHA: 'uses: dcarbone/install-jq-action@v2.1.0' (line 19) and 'uses: actions/download-artifact@v4' (line 24).

Locations:

- `action.yml:19`
- `action.yml:24`

### script-injection (severity: high)

Rule (a): the expression ${{ inputs.matrix-step-name }} is placed straight into the run: script, unquoted: 'result="$(find . -name ${{ inputs.matrix-step-name }} -maxdepth 2 -exec cat {} \; | jq ...)"'. Shell metacharacters in the input run as commands. Fix: pass the input through an env: variable (for example MATRIX_STEP_NAME) and quote it as "$MATRIX_STEP_NAME".

Locations:

- `action.yml:29`

### github-env-injection (severity: high)

The 'context' step writes 'echo "result=${result}" >> $GITHUB_OUTPUT'. The value of $result comes from untrusted data: the user-supplied input inputs.matrix-step-name and the contents of downloaded artifacts. No printf '%s' ... | tr -d '\n\r' step runs before the write, and no random heredoc delimiter is used.

Locations:

- `action.yml:30`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.matrix-step-name }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:29`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index faea24b..0ed7382 100644
--- a/action.yml
+++ b/action.yml
@@ -15,16 +15,36 @@ outputs:
 runs:
   using: "composite"
   steps:
     - name: 'Setup jq'
       uses: dcarbone/install-jq-action@v2.1.0
       with:
         version: 1.6
         force: 'true'
 
     - uses: actions/download-artifact@v4
 
     - id: context
       shell: bash
+      env:
+        MATRIX_STEP_NAME: ${{ inputs.matrix-step-name }}
       run: |
-        result="$(find . -name ${{ inputs.matrix-step-name }} -maxdepth 2 -exec cat {} \; | jq -c --slurp 'map(to_entries | map(.key as $matrix_key | .value | map_values({($matrix_key): .}))) | flatten | reduce .[] as $item ({}; . * $item)' )"
-        echo "result=${result}" >> $GITHUB_OUTPUT
+        raw="$(find . -name "$MATRIX_STEP_NAME" -maxdepth 2 -exec cat {} \; | jq -c --slurp 'map(to_entries | map(.key as $matrix_key | .value | map_values({($matrix_key): .}))) | flatten | reduce .[] as $item ({}; . * $item)' )"
+        result="$(printf '%s' "$raw" | tr -d '\n\r')"
+        echo "result=${result}" >> "$GITHUB_OUTPUT"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, static-inline-injection, prior-fix

**Notes:**

Pinned dcarbone/install-jq-action (v2.1.0) and actions/download-artifact (v4) to commit SHAs. Moved inputs.matrix-step-name into env MATRIX_STEP_NAME, quoted in find. Captured the jq output into raw first (pipefail preserved under shell: bash), stripped newlines into result, then wrote it to the quoted $GITHUB_OUTPUT. This re-applies the previous harden's patch.

