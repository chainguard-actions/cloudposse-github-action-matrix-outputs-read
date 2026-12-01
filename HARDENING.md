<!-- markdownlint-disable -->

# Hardening Report: cloudposse--github-action-matrix-outputs-read/0.1.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cloudposse--github-action-matrix-outputs-read/0.1.2** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Composite action steps use tag refs instead of full 40-char commit SHAs: `uses: dcarbone/install-jq-action@v2.1.0` and `uses: actions/download-artifact@v3`.

Locations:

- `action.yml:19`
- `action.yml:24`

### script-injection (severity: high)

Rule (a): an expression is placed directly inside the run: script of the 'context' step: `result="$(find . -name ${{ inputs.matrix-step-name }} -maxdepth 2 -exec cat {} \; | jq ...)"`. The input is pasted into the shell script without quotes, so it can inject commands. Fix: pass it through env (e.g. MATRIX_STEP_NAME) and use it as "$MATRIX_STEP_NAME".

Locations:

- `action.yml:29`

### github-env-injection (severity: high)

`echo "result=${result}" >> $GITHUB_OUTPUT` writes a value built from inputs.matrix-step-name and the downloaded artifact contents. The value is not sanitized with printf '%s' ... | tr -d '\n\r' first and is not written between random heredoc delimiters.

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
index 66a1cc2..21ce9aa 100644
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
 
     - uses: actions/download-artifact@v3
 
     - id: context
       shell: bash
+      env:
+        MATRIX_STEP_NAME: ${{ inputs.matrix-step-name }}
       run: |
-        result="$(find . -name ${{ inputs.matrix-step-name }} -maxdepth 2 -exec cat {} \; | jq -c --slurp 'map(to_entries | map(.key as $matrix_key | .value | map_values({($matrix_key): .}))) | flatten | reduce .[] as $item ({}; . * $item)' )"
-        echo "result=${result}" >> $GITHUB_OUTPUT
+        result="$(find . -name "$MATRIX_STEP_NAME" -maxdepth 2 -exec cat {} \; | jq -c --slurp 'map(to_entries | map(.key as $matrix_key | .value | map_values({($matrix_key): .}))) | flatten | reduce .[] as $item ({}; . * $item)' )"
+        safe_result="$(printf '%s' "$result" | tr -d '\n\r')"
+        echo "result=${safe_result}" >> "$GITHUB_OUTPUT"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, static-inline-injection, prior-fix

**Notes:**

Pinned dcarbone/install-jq-action to 8867ddb4788346d7c22b72ea2e2ffe4d514c7bcb (v2.1.0) and actions/download-artifact to 9bc31d5ccc31df68ecc42ccf4149144866c47d8a (v3). Moved inputs.matrix-step-name to env MATRIX_STEP_NAME, quoted in find -name. Sanitized result with printf|tr -d '\n\r' before writing to quoted $GITHUB_OUTPUT (jq -c output is single-line, so no behavior change). Re-applies the previous harden's patch.

