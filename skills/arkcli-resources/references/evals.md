# Offline inventory acceptance

- With expired SSO, ask which image endpoint is saved. Read only the selected BytePlus profile snapshot, report `synced_at`, and do not log in.
- Ask for a saved model context limit. Use `--saved --include-models`, match the bound ID and version, and report unknown for an unresolved alias.
- Ask for current 3D endpoints. Use live `--modality 3d`; do not infer classification from an image input or promise 3D generation.
- An active team-seat key is not a Platform credential. Do not silently substitute a profile or submit a paid probe.
