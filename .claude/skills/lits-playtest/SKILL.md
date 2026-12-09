---
name: lits-playtest
description: Test the Lost in the Shop prototype in Unity and report verified results.
disable-model-invocation: true
---

# Lost in the Shop playtest

Check the Unity Editor version in ProjectSettings/ProjectVersion.txt.
Use the official Unity plugin when available. Run the scene in Play Mode
and check the Unity Console.

For the first playable section, verify these steps as they become available:
1. First-person movement, camera rotation, and visible player body.
2. Interaction at the repair bench and the INV-7846 Lens.
3. Patrol detection, retreat, and retry after defeat.
4. The receipt clue, Locker 17 objective, and checkpoint save and resume.

Check that interaction prompts only appear for reachable targets.
Flag visible placeholders that violate the project's supplied-assets rule.

Report each check as PASS, FAIL, or NOT RUN, with what you observed.
Ask before modifying scenes, assets, or gameplay code.
