<!-- markdownlint-disable -->

# Hardening Report: cloudposse--github-action-matrix-outputs-read/0.1.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cloudposse--github-action-matrix-outputs-read/0.1.1** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite steps whose refs are tags, not full commit SHAs: 'uses: dcarbone/install-jq-action@v1.0.0' (line 19) and 'uses: actions/download-artifact@v3' (line 24). Pin each one to a 40-character commit SHA.

Locations:

- `action.yml:19`
- `action.yml:24`

### script-injection (severity: high)

Rule (a): the 'context' step puts an expression straight into its run script: 'result="$(find . -name ${{ inputs.matrix-step-name }} -maxdepth 2 ...)"'. The input is also unquoted. Move it into an env var (e.g. MATRIX_STEP_NAME: ${{ inputs.matrix-step-name }}) and use it double-quoted as "$MATRIX_STEP_NAME".

Locations:

- `action.yml:29`

### github-env-injection (severity: high)

The 'context' step writes 'echo "result=${result}" >> $GITHUB_OUTPUT'. $result comes from the inputs.matrix-step-name input and from the contents of downloaded artifact files. Nothing passes it through printf '%s' ... | tr -d '\n\r' before the write, and no random heredoc delimiter is used.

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
index 86f21c1..fb04cf5 100644
--- a/action.yml
+++ b/action.yml
@@ -15,16 +15,36 @@ outputs:
 runs:
   using: "composite"
   steps:
     - name: 'Setup jq'
       uses: dcarbone/install-jq-action@v1.0.0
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

Pinned both steps to full commit SHAs, with the tag kept as a comment: dcarbone/install-jq-action@b75e140f… (v1.0.0) and actions/download-artifact@9bc31d5c… (v3). Moved inputs.matrix-step-name into the step's env as MATRIX_STEP_NAME and passed it to find -name in double quotes. The result is now stripped of newlines with printf | tr -d '\n\r' before it is written to the output file, and $GITHUB_OUTPUT is quoted. This re-applies the previous harden's patch. Nothing was run to test these changes.

